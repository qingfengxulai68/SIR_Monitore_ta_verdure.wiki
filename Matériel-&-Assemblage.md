# Liste de matériels
Le tableau ci-dessous récapitule les principaux composants matériels utilisés dans notre projet. 
<p align="center">
   <img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/8b1f8a77-2773-4970-8a22-1d097fdc3b79" />
</p>

# Câblage

## Schéma du Nœud Capteur
Le schéma ci-dessous illustre le câblage du nœud capteur basé sur un ESP32.
Il montre les connexions entre le microcontrôleur, les capteurs.
<p align="center">
   <img width="50%" height="50%" alt="屏幕截图 2026-01-22 225533" src="https://github.com/user-attachments/assets/fe828a4a-6acd-47d6-9ef3-2a034225fcad" />
</p>

## Schéma de la Passerelle
Le schéma suivant présente la connexion entre l’ESP32 configuré en tant que passerelle et le Raspberry Pi 3.
<p align="center">
    <img width="40%" height="40%" alt="schema_passerelle" src="https://github.com/user-attachments/assets/a8ebbc13-bdc4-44c0-bf30-99c9a8b80c03" />
</p>

# Alimentation
L’alimentation des nœuds capteurs est assurée par une batterie lithium-ion 18650 associée à un module Battery Expansion Shield 18650 V3.
Ce shield permet à la fois l’alimentation du microcontrôleur ESP32 et la gestion de la charge de la batterie.

Le Battery Shield intègre un circuit de protection et de recharge, permettant de recharger la batterie via une alimentation externe tout en garantissant un fonctionnement sécurisé.
Un interrupteur physique est également présent sur le module, facilitant la mise sous tension et l’arrêt manuel du système, ce qui est particulièrement utile lors des phases de déploiement et de maintenance.

Dans notre architecture, cette solution d’alimentation est utilisée exclusivement pour les nœuds capteurs basés sur l’ESP32.
Le Raspberry Pi 3, en raison de ses besoins énergétiques plus élevés et de son fonctionnement continu, est alimenté séparément via une alimentation dédiée (5 V), et ne dépend pas du Battery Shield.

Afin de réduire la consommation énergétique et d’augmenter l’autonomie des nœuds capteurs, nous avons implémenté le mode Deep Sleep de l’ESP32, comme détaillé dans la section 3.4.
Le fonctionnement est cyclique : l’ESP32 se réveille, lit les valeurs de ses capteurs, transmet les données, configure un timer de réveil, puis entre en mode Deep Sleep.

Dans le cadre de notre projet, nous avons choisi un intervalle d’envoi de 30 secondes, offrant un bon compromis entre consommation énergétique et visualisation quasi temps réel des données pour l’utilisateur.

La communication repose sur le protocole ESP-NOW, qui utilise un mode de transmission unicast.
L’émetteur doit uniquement connaître l’adresse MAC du récepteur pour envoyer les données.
Lors de la réception d’un paquet, un accusé de réception (ACK) est renvoyé à l’émetteur.
En l’absence d’ACK, l’ESP32 entre en mode Deep Sleep et attend le prochain cycle de réveil pour tenter une nouvelle transmission.

Cette stratégie permet de limiter le temps d’activité du microcontrôleur et de réduire significativement la consommation globale du système, contribuant ainsi à une meilleure autonomie des nœuds capteurs.

