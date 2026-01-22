# 3. Installation & Déploiement

Ce chapitre décrit les procédures nécessaires à l'installation de l'infrastructure logicielle.

## 3.1. Prérequis et Environnement

L'installation nécessite la préparation de plusieurs environnements distincts :

### Matériel requis
* **Hub Central :** Un Raspberry Pi (3B+ ou supérieur) avec Raspberry Pi OS (64-bit recommandé).
* **Nœuds Capteurs :** Un ou plusieurs modules ESP32 (acquisition de données).
* **Passerelle (Gateway) :** Un module ESP32 dédié à la réception radio et à la transmission série.

### Logiciels et Outils
#### Sur Raspberry Pi :  
* Docker
```bash
curl -sSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```
* Python 3.10+ avec les bibliothèques `pyserial` et `requests` 
```bash
pip install pyserial
pip install requests
```
* Configuration en ipv6 : 
> Ouvrez le fichier de configuration d'Avahi : 
```bash
sudo nano /etc/avahi/avahi-daemon.conf
```
> Changez-la en `no` : 
```ini
use-ipv6=no
```
> Redémarrez le service Avahi pour appliquer le changement :
```bash
sudo systemctl restart avahi-daemon
```
* Augmentez la mémoire virtuelle de votre Raspberry Pi si nécessaire (recommandé) :
```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```
#### Sur Ordianteur : Arduino IDE ou PlatformIO avec les gestionnaires de cartes ESP32 installés.
 
---
## 3.2. Configuration des ESP32

La communication entre les capteurs et la passerelle utilise le protocole ESP-NOW, minimisant la consommation énergétique.

Clonez le dépôt sur votre machine :
```bash
git clone https://github.com/qingfengxulai68/SIR_Monitore_ta_verdure.git
```

### Identification de la Gateway
Chaque nœud capteur doit connaître l'adresse matérielle MAC de la Gateway : 
1. Connectez l'ESP32 "Gateway" à votre PC.
2. Téléversez le code de récupération d'adresse MAC (fourni dans tools/get_mac.ino).
3. Notez l'adresse affichée dans le moniteur série (ex: 78:21:84:8F:A2:CC).
4. Téléversez notre code pour réception de données via ESP-NOW disponible dans : 
```bash
SIR_Monitore_ta_verdure/firmware-gateway/
```
5. Déconnecter l'ESP32 "Gateway" et brancher le au Raspberry Pi comme expliqué dans la page 2 "Matérielles et assemblage".

### ESP32 pour les capteurs
Chaque ESP32 nœud capteur être traité pour être prêt à envoyer des données : 
1. Brancher le noeud ESP32 à ses capteurs (voir page 2 "Matérielles et assemblage").
2. Connecter l'ESP32 à votre PC.
3. Cette étape dépend de votre inventaire : 
#### Si vous disposez de tous les capteurs nécessaires,  téléversez le code de lecture et d'envoi de données disponnible dans le dossier :
```bash
SIR_Monitore_ta_verdure/firmware-sensors/
```
> Bien vérifier que l'adresse MAC dans le fichier "firmware-sensors.ino" est celle de votre ESP32 "Gateway".
#### Sinon téléversez le code de simulation de données et d'envoi disponnible dans le dossier :
```bash
SIR_Monitore_ta_verdure/simulation/firmware-sensors-fake/
```
---
## 3.3. Configuration du Hub (Raspberry Pi)

Le Raspberry Pi centralise l'intelligence du système via une architecture en micro-services.
Clonez le dépôt officiel et lancer le ficher d'exécution :
```bash
git clone https://github.com/qingfengxulai68/SIR_Monitore_ta_verdure.git
chmod +x SIR_Monitore_ta_verdure/central-hub/setup_run.sh
./SIR_Monitore_ta_verdure/central-hub/setup_run.sh
```

## 3.4 Lancement
Une fois les ESP32 connectés et le Raspberry Pi configuré, vous pouvez accéder à votre application de supervision de plantes via l'adresse : [myraspberrypi.local](http://myraspberrypi.local/)


