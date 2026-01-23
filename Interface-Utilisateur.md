# 6. Interface Utilisateur

## Vue d'ensemble (React / Vite)

L'interface utilisateur permet la visualisation et le contrôle du système. Elle est développée comme une **Single Page Application (SPA)** moderne, axée sur la performance et le temps réel.

### Stack Technique

*   **Framework Principal** : **[React Router v7](https://reactrouter.com/)** (anciennement Remix). Il gère le routage et le chargement des données.
*   **Build Tool** : **Vite** (Compilation ultra-rapide).
*   **Langage** : **TypeScript** strict.
*   **Composants UI** : **[shadcn/ui](https://ui.shadcn.com/)** (Basé sur Radix UI et Tailwind CSS).
*   **Gestion d'État Serveur** : **[TanStack Query](https://tanstack.com/query/latest)** (Mise en cache, invalidation automatique).
*   **Gestion d'État Global** : **Zustand** (pour des états simples comme l'authentification).
*   **Graphiques** : **Recharts**.
*   **Communication** : **Fetch API** (REST) et **WebSockets**.



## Structure du Projet (`frontend/`)

L'architecture suit les conventions de React Router v7, favorisant la localité du code :

```text
frontend/
├── app/
│   ├── components/
│   │   ├── ui/          # Composants atomiques Shadcn (Boutons, Cards, Inputs...)
│   │   ├── layout/      # Sidebar, Header, wrappers de mise en page
│   │   └── other/       # Composants spécifiques (ThemeProvider, ErrorBoundary)
│   ├── lib/
│   │   ├── hooks/       # Hooks personnalisés (useAuth, useWebSocket...)
│   │   ├── types/       # Définitions TypeScript partagées
│   │   ├── api-client.ts # Wrapper Fetch avec interception JWT
│   │   └── constants.ts  # URLs de l'API, configuration WebSocket
│   ├── routes/          # Définition des pages (Système de fichiers/Config)
│   │   ├── app/         # Routes protégées (Dashboard, Plants...)
│   │   └── public/      # Routes publiques (Login)
│   ├── app.css          # Styles globaux (Tailwind directives)
│   ├── root.tsx         # Point d'entrée de l'application (HTML shell)
│   └── routes.ts        # Configuration du routage (Route Config)
├── public/              # Assets statiques
├── vite.config.ts       # Configuration Vite
└── package.json         # Dépendances NPM
```

### Installation et Démarrage

Le projet utilise `npm`.

1.  **Installation** : `npm install`
2.  **Configuration** : Copier `.env.example` vers `.env` (si présent) pour définir les variables.
3.  **Développement** : `npm run dev` (Démarre sur `http://localhost:5173`)
4.  **Production** : `npm run build` puis `npm run start`



## Architecture de Données

Le flux de données est conçu pour minimiser la latence perçue par l'utilisateur.

### 1. API Client (`lib/api-client.ts`)
Toutes les requêtes HTTP passent par une fonction wrapper `apiRequest` centralisée.
*   **Authentification Automatique** : Récupère le token JWT via le hook `useAuth` et l'injecte dans le header `Authorization`.
*   **Gestion des Erreurs** :
    *   Intercepte les erreurs `401 Unauthorized` pour déconnecter l'utilisateur si la session expire.
    *   Lève des `ApiError` typées pour une gestion fine des messages d'erreur dans l'UI (via form hooks ou toasts).
*   **Base URL** : Configurée dynamiquement (localhost ou production) via `constants.ts`.

### 2. État "Serveur" avec TanStack Query
Nous n'utilisons pas Redux pour stocker les données de l'API. TanStack Query gère le cache :
*   **Stratégie "WebSocket-First"** : Contrairement aux approches classiques, les mutations locales (création/suppression) **n'invalident pas manuellement** le cache via `onSuccess`.
*   **Stale Time Infini** : Les données sont considérées comme toujours valides (`staleTime: Infinity`) jusqu'à ce qu'un événement WebSocket dise le contraire. Cela évite les appels API redondants lors du changement de page ou de focus.

### 3. Synchronisation Temps Réel (`useWebSocket`)
Le hook `useSystemWebSocket` maintient une connexion permanente avec le backend (`/ws`). C'est le **moteur principal de mise à jour de l'interface**.

*   Event `PLANT_METRICS` $\rightarrow$ `queryClient.setQueryData(...)`
    *   Injecte directement les nouvelles mesures dans le cache des plantes existantes.
    *   *Résultat* : Animation fluide des graphiques sans aucune requête HTTP supplémentaire.

*   Event `MODULE_CONNECTIVITY` $\rightarrow$ `queryClient.setQueryData(...)`
    *   Met à jour le statut (`isOnline`) et le `lastSeen` d'un module dans le cache.
    *   Met également à jour la plante associée si le module est couplé, pour indiquer une potentielle perte de données.

*   Event `ENTITY_CHANGE` $\rightarrow$ `queryClient.invalidateQueries(...)`
    *   Déclenché par le backend après une opération CRUD réussie.
    *   C'est cet événement qui demande à React Query de recharger la liste des plantes ou des modules.
    *   *Avantage* : Cohérence totale. Le client qui a fait l'action et **tous les autres clients connectés** voient la mise à jour simultanément.



## Organisation des Routes

Les routes sont définies dans `app/routes.ts` et suivent une hiérarchie stricte :

1.  **Publiques** :
    *   `/` $\to$ Redirige vers `/dashboard` si connecté, ou `/signin` sinon.
    *   `signin.tsx` : Page de connexion simple.

2.  **Protégées (`/app`)** :
    *   Contenu dans le wrapper `layout.tsx` (Sidebar + Header + Auth Guard).
    *   **Dashboard** : Vue synthétique des alertes et plantes favorites.
    *   **Modules** (`/app/modules`) : Liste des ESP32, état de connexion, appairage.
    *   **Plants** (`/app/plants`) :
        *   `/plants` : Grille principale des plantes avec résumé météo.
        *   `/plants/:id` : Paramètres de configuration (seuils d'alerte).
        *   `/plants/:id/monitoring` : Vue détaillée temps réel des capteurs.
        *   `/plants/:id/history` : Graphiques historiques.



## Composants UI Clés

L'interface repose sur une librairie de composants interne (`components/ui`).

*   **Shadcn UI** : Les composants (Boutons, Dialogues, Inputs, Sheets) sont importés directement dans le code source. Ils sont hautement personnalisables via Tailwind CSS.
*   **Thème** : Gestion native du mode Sombre/Clair via `ThemeProvider`.
*   **Toaster (Sonner)** : Utilisé pour les notifications non-intrusives (succès de sauvegarde, erreurs API, déconnexion socket).
