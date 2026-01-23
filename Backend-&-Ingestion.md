# 5. Backend & Ingestion

## Structure et Outillage

### Organisation du Dossier Backend
Le code source de l'API se situe dans `central-hub/iot-platform/backend`. Voici l'arborescence clé :

```text
backend/
├── app/
│   ├── auth/          # Logique d'authentification (JWT, Hachage)
│   ├── common/        # Utilitaires partagés (Email, Discord, Constantes)
│   ├── models/        # Définitions des tables Base de Données (SQLAlchemy)
│   ├── routers/       # Endpoints de l'API (Routes HTTP)
│   ├── schemas/       # Modèles de validation de données (Pydantic)
│   ├── tasks/         # Tâches d'arrière-plan (Heartbeat)
│   ├── database.py    # Configuration de la connexion PostgreSQL
│   ├── main.py        # Point d'entrée de l'application FastAPI
│   └── websocket.py   # Gestionnaire de connexions WebSocket
├── pyproject.toml     # Fichier de dépendances et métadonnées du projet
├── .python-version    # Version de Python fixée pour le projet
└── Dockerfile         # Configuration pour la conteneurisation
```

### Gestion des Dépendances : UV
Ce projet utilise **[uv](https://github.com/astral-sh/uv)**, un gestionnaire de paquets et de projets Python extrêmement rapide, écrit en Rust. Il remplace avantageusement le couple `pip` + `venv` ou `poetry`.

**Pourquoi UV ?**
*   **Vitesse** : Résolution et installation des dépendances quasi-instantanées.
*   **Reproductibilité** : Utilise un fichier `uv.lock` (s'il est généré) et respecte scrupuleusement les versions définies dans `pyproject.toml`.
*   **Simplicité** : Gère automatiquement l'environnement virtuel.

**Commandes utiles pour le développeur :**
*   `uv sync` : Installe les dépendances définies dans `pyproject.toml` et crée l'environnement virtuel (`.venv`).
*   `uv run uvicorn app.main:app --reload` : Lance le serveur de développement.
*   `uv add <package>` : Ajoute une nouvelle librairie au projet.



## Le cerveau du système (Python/FastAPI)

Le Backend est développé en Python avec le framework **FastAPI**. Il constitue le cœur de la plateforme, centralisant la logique métier, la persistance des données et la communication temps réel.

### Architecture Technique

L'application suit une architecture modulaire classique pour une API RESTful :

*   **Framework** : FastAPI (Python 3.11+).
*   **Base de Données** : PostgreSQL, interrogée via l'ORM **SQLAlchemy**.
*   **Validation** : Pydantic est utilisé pour la validation stricte des données (entrantes et sortantes).
*   **Gestionnaire de Tâches** : AsyncIO est utilisé pour les tâches d'arrière-plan (Heartbeat).

### Persistance et Modèles de Données

Les données sont structurées autour de modèles SQLAlchemy définis dans `app/models/` :

*   **`User`** : Stocke les informations des administrateurs (username et hash de mot de passe).
*   **`Plant`** : Représente une entité "Plante" avec ses métadonnées (nom, espèce, image) et ses seuils de configuration spécifiques.
*   **`Module`** : Représente un capteur physique (ESP32). Il possède un état "couplé" ou non à une plante, et un horodatage `last_seen`.
*   **`Metrics`** : Table historique stockant toutes les mesures reçues (température, humidité, etc.), liées à une plante.
*   **`Settings`** : Table singleton contenant la configuration globale du système.

Au démarrage, le script `app/database.py` initialise automatiquement les tables.

### API REST : Organisation des Routeurs

L'API est découpée en plusieurs routeurs spécialisés (`app/routers/`), chacun gérant un domaine précis :

#### 1. Authentification (`/auth`)
Gère l'accès sécurisé pour les utilisateurs frontend.
*   **POST** `/auth/login` : Vérifie les identifiants et retourne un token JWT.
*   Implémente la création de tokens d'accès avec une durée de validité définie.

#### 2. Gestion des Plantes (`/plants`)
Le cœur de la gestion métier.
*   **GET** `/plants` : Liste toutes les plantes avec leurs dernières mesures et le statut de leur module.
*   **POST** `/plants` : Crée une nouvelle plante et l'associe optionnellement à un module libre.
*   **GET** `/plants/{id}/history` : Récupère l'historique des métriques (graphiques) avec support de plages de dates.
*   **PUT** `/plants/{id}` : Met à jour les informations ou les seuils d'alerte.

#### 3. Gestion des Modules (`/modules`)
Permet l'inventaire du matériel.
*   **GET** `/modules` : Liste tous les modules connus, leur état de connexion (Online/Offline) et s'ils sont déjà assignés à une plante.
*   **DELETE** `/modules/{id}/coupling` : Dissocie un module d'une plante (le module redevient libre).

#### 4. Ingestion des Données (`/ingestion`)
Point d'entrée exclusif pour le Hardware.
*   **POST** `/ingestion/` : Reçoit les données brutes des capteurs.
    *   Vérifie l'existence du module.
    *   Si le module est lié à une plante, enregistre les métriques en base (`Metrics`).
    *   Diffuse immédiatement un événement WebSocket `PLANT_METRICS`.

#### 5. Paramètres (`/settings`)
*   **GET/PUT** `/settings` : Permet de lire ou modifier la configuration globale (ex: seuils par défaut, clés API).

### Sécurité

Une approche duale est mise en place pour répondre aux contraintes techniques différentes des clients :

1.  **Frontend (Utilisateurs Humains)** : **Authentification JWT**
    *   Standard de l'industrie pour les SPA (Single Page Applications).
    *   Le token est transmis dans l'en-tête `Authorization: Bearer <token>`.
    *   Un middleware injecte l'utilisateur courant dans les routes protégées via `verify_jwt_user`.

2.  **Hardware (Modules/Data Bridge)** : **Authentification par API-KEY**
    *   Simple et robuste pour des systèmes embarqués sans interface.
    *   L'en-tête `X-API-KEY` est obligatoire pour le routeur d'ingestion.
    *   La clé est stockée côté serveur (variables d'environnement) et vérifiée à chaque requête d'ingestion.


## Data Bridge (Ingestion)

Le script **`data-bridge.py`** agit comme une passerelle entre le monde physique (liaison série) et le monde web (API HTTP). Il est conçu pour s'exécuter sur la Raspberry Pi (ou la machine hôte connectée aux capteurs).

1.  **Lecture du Port Série** :
    *   Le script écoute en permanence sur un port série (ex: `/dev/ttyS0` ou `COMx`) à une vitesse de **115200 bauds**.
    *   Il attend des lignes de texte formatées spécifiquement, préfixées par `DATA|`.

2.  **Parsing des Données** :
    *   Format attendu : `DATA|ID|TEMP|HUM|SOIL|LIGHT`
    *   Le script extrait les valeurs : ID du module, Température, Humidité, Humidité du sol, Luminosité.
    *   Il reconstruit l'identifiant complet du module (ex: transformation de `1` en `ESP32-001`).

3.  **Envoi vers l'API** :
    *   Pour chaque ligne valide reçue, le script construit une charge utile JSON.
    *   Il effectue une requête **HTTP POST** vers l'endpoint d'ingestion de l'API (ex: `http://localhost/api/ingestion/`).
    *   Il inclut l'en-tête de sécurité `X-API-KEY`.



## WebSockets : Gestion du Temps Réel

Les WebSockets permettent à l'interface utilisateur de se mettre à jour instantanément sans avoir besoin de recharger la page.

### Endpoint WebSocket
L'endpoint est accessible via `/ws`. La connexion est initiée par le client (Frontend) et gérée par le `WebSocketManager` (`app/websocket.py`).

### Diffusion des Événements
Le Backend "pousse" (broadcast) des messages à tous les clients connectés lors d'événements spécifiques :

1.  **`PLANT_METRICS`** :
    *   Déclenché lorsqu'une nouvelle donnée est reçue via l'ingestion.
    *   Contenu : L'ID de la plante et les nouvelles valeurs (température, humidité, etc.).
    *   Permet aux graphiques et jauges du Frontend de s'animer en temps réel.

2.  **`MODULE_CONNECTIVITY`** :
    *   Déclenché lorsque l'état de connexion d'un module change (devient en ligne ou hors ligne).
    *   Contenu : L'ID du module, son statut (`isOnline`) et la date de dernière vue (`lastSeen`).

3.  **`ENTITY_CHANGE`** :
    *   Déclenché lors d'une opération CRUD (Création, Mise à jour, Suppression) sur une entité.
    *   Contenu : Le type d'entité (`plant` ou `module`), l'action (`create`, `update`, `delete`) et l'ID de l'objet.
    *   Permet de rafraîchir les listes sans recharger la page.



## Tâches de Fond : Le Heartbeat

Une tâche d'arrière-plan critique assure la surveillance de la santé du système : le **Module Heartbeat Checker**.

Démarré au lancement de l'application (via le cycle de vie `lifespan` dans `main.py`), ce service s'exécute en boucle à intervalle régulier (**30 secondes** par défaut, intervalle modifiable).

1.  **Vérification** : Il parcourt la liste de tous les modules enregistrés.
2.  **Détection** : Il compare la date de dernière communication (`last_seen`) de chaque module avec l'heure actuelle.
3.  **Décision** :
    *   Si `(Maintenant - LastSeen) > Seuil` (**90 secondes** par défaut, 3x l'intervalle), le module est considéré comme **Hors Ligne**.
    *   Si le module passe de l'état "En ligne" à "Hors ligne", le système réagit.
4.  **Actions** :
    *   Mise à jour du statut en base de données.
    *   Diffusion d'un événement `MODULE_CONNECTIVITY` via WebSocket pour alerter l'interface.
    *   Envoi potentiel de notifications (Email, Discord) aux administrateurs si configuré.
