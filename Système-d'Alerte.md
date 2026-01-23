Le cœur du système d'alerte est intégré au script Python exécuté sur le Raspberry Pi, qui agit comme un "chien de garde" (Watchdog) lors du traitement des données.

À chaque réception d'une trame de données (toutes les 30 secondes), le script effectue les opérations suivantes :
1. Récupération des seuils : Il interroge la base de données pour connaître les bornes (_min__ et _max__) définies spécifiquement pour la plante associée au capteur.
2. Vérification de l'activation : Il vérifie dans la table Settings si le système d'alerte est globalement activé (_alerts_enabled_ = true).
3. Comparaison : Si une mesure sort de la plage définie (ex: humidité sol < _min_soil_moist_), une procédure d'alerte est déclenchée.

Quand le Raspberry Pi ne reçoit pas de données d'un capteur dans 180 secondes à partir de _last_seen_ qui est mise à jour chaque réception réussie, ce capteur est "mort" et la procédure d'alerte est aussi déclenchée.

Les préférences (URL du webhook, adresse e-mail, états d'activation) sont persistées dans la table _Settings_ de la base de données.

## 🔔 Configuration des Services de Notification

L'envoi des alertes repose sur l'utilisation des protocoles **SMTP** pour les e-mails et des **Webhooks** pour Discord.

### 1. Service Gmail (SMTP)

Pour permettre au système d'envoyer des alertes par e-mail, l'expéditeur doit utiliser un "Mot de passe d'application" afin de sécuriser le compte principal.

**Prérequis** : Un compte Gmail avec la validation en deux étapes activée.

**Configuration :**
1.  Accédez à Google My Account.
2.  Générez un **App Password** (ex: `abcd efgh ijkl mnop`).
3.  Renseignez les variables suivantes dans le fichier `.env` :

```bash
EMAIL=votre_email@gmail.com
EMAIL_PASSWORD=votre_app_password
```
### 2. Service Discord

Deux méthodes sont disponibles pour intégrer les alertes Discord :

#### Méthode 1 : Webhook Manuel (Simple)
1.  Dans les paramètres du salon Discord : **Modifier le salon > Intégrations > Créer un Webhook**.
2.  Copiez l'URL du Webhook générée pour l'utiliser dans l'application.

#### Méthode 2 : Authentification OAuth2 (Automatisée)
*Architecture : Utilisation d'un serveur local exposé via `ngrok` pour recevoir les retours de Discord.*

**1. Configuration Developer Portal**
* Créer une application sur le [Discord Developer Portal](https://discord.com/developers/applications).
* Récupérer le `Client ID` et le `Client Secret`.
* Configurer les scopes : `identify` et `webhook.incoming`.

**2. Configuration de l'environnement**
Renseignez les variables suivantes dans le fichier `.env` :

```bash
DISCORD_CLIENT_ID=votre_client_id
DISCORD_CLIENT_SECRET=votre_client_secret
DISCORD_REDIRECT_URI=http://localhost:8000/alerts/callback
```

### 3. Processus d'autorisation

L'utilisateur est redirigé vers l'URL OAuth2 (incluant le `USER_ID` dans le paramètre `state`) pour lier automatiquement le Webhook au salon de son choix.

> **Note technique**
> L'URL générée pour cette méthode respecte le format suivant :
> `https://discord.com/oauth2/authorize?client_id=clientID&response_type=code&redirect_uri=...&scope=identify+webhook.incoming&state=USER_ID`