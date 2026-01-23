# Premier démarrage : Connexion

Nous disposons actuellement d’un seul compte administrateur et mot de passe, définis dans le fichier .env avec les variables **ADMIN_USERNAME** et **ADMIN_PASSWORD**, que vous pouvez modifier vous-même.

Le compte par défaut est **admin** et le mot de passe est **demo1234**.

# Ajout d'une plante : 
Processus d'association (Pairing) avec un module.

1. Accéder aux plantes

Dans la barre latérale gauche de la page web, cliquez sur **Plantes**.

2. Ajouter une nouvelle plante

Cliquez sur l’icône verte **Add** en haut à droite.

3. Saisir les informations de la plante

   - Entrez le nom de la plante.  
   - Choisissez le module utilisé par cette plante.

4. Définir les seuils des capteurs

Configurez les seuils minimum et maximum pour :  
   - Humidité du sol  
   - Humidité de l’air  
   - Température  
   - Intensité lumineuse

5. Créer la plante

Cliquez sur **Create** pour enregistrer la nouvelle plante.

# Réglages des seuils d'alerte personnalisés

Différentes plantes (ex : Fougère vs Cactus) s’adaptent à des températures, humidités et intensités lumineuses variées. Pour cela, nous pouvons définir de manière personnalisée les seuils à partir desquels des alertes sont déclenchées.

1. Accéder aux modules
   
Dans la barre latérale gauche de la page web, cliquez sur **Modules**.

2. Sélectionner un module
   
Choisissez le module dont vous souhaitez modifier les seuils.

3. Modifier les seuils des capteurs 
   
Changez les seuils minimum et maximum pour les capteurs suivants :  
   - Humidité du sol  
   - Humidité de l’air  
   - Température  
   - Intensité lumineuse

# Paramètres d'apparence
Cliquez sur l'icône utilisateur en bas à gauche de la page, sélectionnez **Settings**, puis dans la fenêtre qui s'ouvre, cliquez sur **Appearance**. Vous pouvez choisir un thème Light (blanc), Dark (noir) ou System (identique aux réglages de votre système).

# Configuration des notifications : activer les alertes Discord et Mail

Cliquez sur l’icône utilisateur en bas à gauche de la page, sélectionnez **Settings**, puis, dans la fenêtre qui s’ouvre, cliquez sur **Alerts**.

Vous pouvez choisir **Discord** ou **Gmail** afin de recevoir les notifications d’alerte.

## Tutoriel : Récupérer un Webhook Discord
Étapes pour créer et copier un Webhook Discord.

1. Ouvrir Discord et se rendre sur le serveur où vous souhaitez recevoir les alertes.
2. Cliquer sur le nom du serveur en haut à gauche, puis sélectionner **Paramètres du serveur**.
3. Aller dans la section **Intégrations**, puis cliquer sur **Webhooks**.
4. Cliquer sur **Nouveau Webhook** pour en créer un.
5. Donner un nom au Webhook et choisir le salon dans lequel les notifications seront envoyées.
6. Cliquer sur **Copier l’URL du Webhook**.
7. Coller cette URL dans le champ prévu à cet effet dans l’interface de l’application.