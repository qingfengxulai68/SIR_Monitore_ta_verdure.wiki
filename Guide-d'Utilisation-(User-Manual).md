# Connexion

- Création de compte  

Définir un nom d’utilisateur et un mot de passe.

# Gestion des Plantes
- Comment ajouter une plante ？

Sélectionner l’icône verte **Add** en haut à droite, saisir le nom de la plante, choisir le module utilisé par cette plante, définir les seuils minimum et maximum des capteurs (humidité du sol, humidité de l’air, température, intensité lumineuse), puis cliquer sur **Create**.

# Configuration des Alertes

Cliquer sur l’icône utilisateur en bas à gauche de la page, sélectionner **Settings**, puis dans la fenêtre qui s’ouvre, cliquer sur **Alerts**, activer **Enable Alerts** et saisir l’URL de votre webhook Discord afin de recevoir les notifications d’alerte.

# Paramètres d'apparence
Cliquez sur l'icône utilisateur en bas à gauche de la page, sélectionnez **Settings**, puis dans la fenêtre qui s'ouvre, cliquez sur **Appearance**. Vous pouvez choisir un thème Light (blanc), Dark (noir) ou System (identique aux réglages de votre système).

# Tutoriel : Récupérer un Webhook Discord
Étapes pour créer et copier un Webhook Discord.


1. Ouvrir Discord et se rendre sur le serveur où vous souhaitez recevoir les alertes.
2. Cliquer sur le nom du serveur en haut à gauche, puis sélectionner **Paramètres du serveur**.
3. Aller dans la section **Intégrations**, puis cliquer sur **Webhooks**.
4. Cliquer sur **Nouveau Webhook** pour en créer un.
5. Donner un nom au Webhook et choisir le salon dans lequel les notifications seront envoyées.
6. Cliquer sur **Copier l’URL du Webhook**.
7. Coller cette URL dans le champ prévu à cet effet dans l’interface de l’application.

# Tutoriel : Configurer l'email SMTP avec Gmail
- Configuration SMTP avec Gmail  
- Utilisation d’un **Gmail App Password**

Pour pouvoir envoyer des mails via un client ou un programme tiers, vous devez d'abord activer **IMAP** et générer un **mot de passe spécifique à l'application**. Voici les étapes détaillées.

## 1. Activer le service IMAP

1. **Se connecter à Gmail**  
   Accédez à [https://mail.google.com](https://mail.google.com) et connectez-vous avec votre compte Gmail.

2. **Accéder aux paramètres**  
   Cliquez sur l’icône d’engrenage en haut à droite → **Voir tous les paramètres**.

3. **Activer IMAP**  
   Dans l’onglet **Transfert et POP/IMAP**, trouvez **Accès IMAP**, sélectionnez **Activer IMAP**, puis cliquez sur **Enregistrer les modifications**.

## 2. Générer un mot de passe spécifique à l'application

1. **Accéder aux paramètres de sécurité du compte Google**  
   Ouvrez [https://myaccount.google.com](https://myaccount.google.com) et sélectionnez **Sécurité** dans la barre de navigation à gauche.

2. **Activer la validation en deux étapes**  
   Si ce n’est pas déjà fait, liez un numéro de téléphone et complétez la validation en deux étapes, sinon vous ne pourrez pas générer de mot de passe spécifique.

3. **Créer un mot de passe spécifique à l'application**  
   Dans la section **Mots de passe spécifiques à l'application**, sélectionnez le type d’appareil (par exemple, **Mail**), cliquez sur **Générer**, obtenez un mot de passe de 16 caractères, puis copiez-le et conservez-le précieusement.

## 3. Informations de configuration du serveur SMTP

Dans votre client tiers ou votre code, configurez les paramètres suivants :

- **Adresse du serveur SMTP** : `smtp.gmail.com`
- **Port SSL** : `465`
- **Port TLS/STARTTLS** : `587`
- **Nom d’utilisateur** : votre adresse Gmail complète
- **Mot de passe** : le mot de passe spécifique généré à l’étape précédente
- **Authentification requise** : Oui

---

## Accéder à la sécurité du compte Google

- Ouvrez votre compte Google.
- Cliquez sur l’option « Sécurité » dans la barre de navigation à gauche.
- Dans la section « Connexion à Google », sélectionnez « Validation en deux étapes ».