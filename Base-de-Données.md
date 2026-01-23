# 4. Base de Données

Le système assure la persistance des données via **PostgreSQL**. Ce choix garantit la fiabilité des transactions et permet des requêtes complexes sur les séries temporelles.

## 4.1 Infrastructure Docker

Le service de base de données est défini dans le fichier `docker-compose.yml`. Il utilise une image Alpine Linux pour réduire la taille du conteneur.

* **Service Docker :** `database`
* **Image :** `postgres:alpine`
* **Port interne :** 5432 (Accessible uniquement par les autres conteneurs via le réseau Docker).
* **Variables d'environnement :**
  * `POSTGRES_USER` : Nom de l'utilisateur (défini dans `.env`).
  * `POSTGRES_PASSWORD` : Mot de passe (défini dans `.env`).
  * `POSTGRES_DB` : Nom de la base de données (défini dans `.env`).
* **Volume :** `postgres_data` (Volume nommé pour la persistance des données sur l'hôte).

## 4.2 Modélisation

La structure est définie via l'ORM SQLAlchemy (`backend/app/models/`). Voici le détail exact des **5 tables** et de leurs colonnes.

<img width="70%" alt="Untitled (4)" src="https://github.com/user-attachments/assets/3ca0f2c8-772d-46f6-b2ed-6b6aad7e685c" />

### 4.2.1 Tables Techniques & Administration

Ces tables sont des "Singletons" techniques (une seule ligne autorisée par contrainte SQL `CHECK id=1`).

#### 4.2.1.1 Table `users`

Gère l'authentification de l'administrateur.

* `id` *(Integer, PK)* : Identifiant unique (Forcé à 1).
* `username` *(String 50)* : Nom d'utilisateur (Unique, Indexé).
* `password_hash` *(String 255)* : Hash sécurisé du mot de passe.

#### 4.2.1.2 Table `settings`

Stocke la configuration globale des notifications.

* `id` *(Integer, PK)* : Identifiant unique (Forcé à 1).
* `alerts_discord_enabled` *(Boolean)* : Activation/Désactivation globale des alertes Discord.
* `discord_webhook_url` *(String, Nullable)* : URL du Webhook Discord cible.
* `alerts_email_enabled` *(Boolean)* : Activation/Désactivation globale des emails.
* `receiver_email` *(String, Nullable)* : Adresse email du destinataire des alertes.

### 4.2.2 Tables Métier (Cœur du système)

#### 4.2.2.1 Table `modules`

Représente l'objet physique (Microcontrôleur ESP32).

* `id` *(String 50, PK)* : Identifiant matériel unique (ex: "ESP32-A4B8").
* `coupled` *(Boolean)* : Indique si le module est actuellement associé à une plante (Indexé).
* `last_seen` *(DateTime, Nullable)* : Horodatage de la dernière communication (Heartbeat).

#### 4.2.2.2 Table `plants`

Représente l'entité biologique surveillée et ses règles de gestion.

* `id` *(Integer, PK)* : Clé primaire auto-incrémentée.
* `name` *(String 100)* : Nom donné à la plante (ex: "Ficus du Salon").
* `module_id` *(String 50, FK)* : Clé étrangère vers `modules.id` (Unique, Non Null).
* `min_soil_moist`, `max_soil_moist` *(Float)* : Plage d'humidité du sol acceptée (%).
* `min_humidity`, `max_humidity` *(Float)* : Plage d'humidité de l'air acceptée (%).
* `min_light`, `max_light` *(Float)* : Plage de luminosité acceptée (Lux).
* `min_temp`, `max_temp` *(Float)* : Plage de température acceptée (°C).

> Note : Dans cette version du schéma, une plante doit obligatoirement être liée à un module.

#### 4.2.2.3 Table `metrics`

Stocke l'historique des mesures environnementales (Séries temporelles).

* `id` *(Integer, PK)* : Clé primaire auto-incrémentée.
* `plant_id` *(Integer, FK)* : Clé étrangère vers `plants.id` (Indexé).
* `timestamp` *(DateTime)* : Date et heure précise de la mesure.
* **Valeurs mesurées :**
* `soil_moist` *(Float)* : Humidité du sol.
* `humidity` *(Float)* : Humidité de l'air.
* `light` *(Float)* : Luminosité.
* `temp` *(Float)* : Température.

> Note : Les mesures sont liées à la plante, assurant la continuité des données même en cas de changement de module.

## 4.3 ORM (Object-Relational Mapping)

Le projet utilise **SQLAlchemy** (et non SQLModel) pour interagir avec la base de données.

* **Technologie :** SQLAlchemy avec `DeclarativeBase`.
* **Session :** Gérée via `sessionmaker` et injectée dans les routes API via la dépendance `get_session`.
* **Initialisation :**
  * Au démarrage de l'application (`main.py`), la fonction `create_tables()` est appelée pour créer les tables dans la base de données pour le premier déploiement.
  * Des données par défaut (Admin, Settings, Modules) sont injectées automatiquement pour le premier déploiement.