# 5. Protocole de communication

Ce chapitre détaille les spécificités techniques des échanges de données entre les nœuds capteurs et la gateway, garantissant une transmission robuste et une consommation énergétique minimale.

## 5.1. Topologie du réseau

Le système utilise une **topologie en étoile**, optimisée pour la collecte de données environnementales.

* **Nœuds (Capteurs) :** plusieurs terminaux ESP32 agissent comme des clients émetteurs. Ils sont configurés pour envoyer leurs données à une adresse physique unique.
* **Gateway (Passerelle) :** un ESP32 central configuré en mode récepteur. Il écoute les messages entrants, valide l'intégrité des trames et les transmet au Raspberry Pi via une liaison série (UART).
<img width="480" height="310" alt="topologie esp-now" src="https://github.com/user-attachments/assets/08ff73bd-5840-48b5-9450-69bbff61130c" />

---

## 5.2. Détails techniques ESP-NOW

Le protocole **ESP-NOW** a été choisi pour remplacer le Wi-Fi traditionnel pour plusieurs raisons :
1.  **Vitesse :** connexion quasi instantanée (pas de handshake TCP/IP ou d'attribution IP).
2.  **Consommation :** réduction drastique du temps d'éveil de la radio.
3.  **Indépendance :** le système fonctionne sans routeur Wi-Fi, les appareils communiquent directement via leurs adresses MAC.

---

## 5.3. Structure de la trame

Pour optimiser l'occupation spectrale et la mémoire, les données sont transmises via une structure binaire compacte. L'utilisation de types de données de taille fixe permet de supprimer toute ambiguïté lors de la désérialisation par la Gateway.

### Définition de la structure (`struct_message`)

```cpp
typedef struct struct_message {
    uint8_t id ;    // Identifiant unique du module (0-255)
    int8_t temp ;   // Température signée (-128 à 127°C)
    uint8_t hum ;    // Humidité de l'air (0-100%)
    uint8_t mois ;   // Humidité du sol (0-100%)
    uint light ;     // Luminosité en lux (32 bits pour couvrir une large plage)
    bool battery ;   // État de la batterie (OK/Faible)
} struct_mes
```

### Analyse de l'optimisation
| Champ | Type | Taille | Avantage |
| :--- | :--- | :--- | :--- |
| **id** | `uint8_t` | 1 octet | Capacité de 256 modules sur une seule gateway. |
| **temp** | `int8_t` | 1 octet | Type signé permettant de gérer les températures négatives. |
| **hum / mois**| `uint8_t` | 1 octet | Suffisant pour des valeurs de 0 à 100%. |
| **light** | `uint`| 4 octets | Compromis idéal entre précision et taille de trame. |
| **battery** | `bool` | 2 octets | Indicateur binaire simple pour la maintenance. |

---

## 5.4. Gestion de l'énergie

L'autonomie du système repose sur la mise en sommeil profond (**Deep Sleep**) des nœuds entre chaque mesure.

### Séquence de fonctionnement (Intervalle de 30s)
Le logiciel suit un cycle de vie strict pour préserver la batterie :

1.  **Réveil :** sortie du sommeil profond après 30 secondes via le timer RTC.
2.  **Mesure :** lecture des capteurs analogiques et numériques.
3.  **Envoi :** initialisation du protocole ESP-NOW et émission de la `struct_message`.
4.  **Deep Sleep :** mise hors tension immédiate des périphériques et du processeur.

### Configuration logicielle
```cpp
#define TIME_TO_SLEEP  30        /* Durée du sommeil en secondes */
#define uS_TO_S_FACTOR 1000000   /* Conversion en microsecondes */

// Programmation du réveil et entrée en sommeil
esp_sleep_enable_timer_wakeup(TIME_TO_SLEEP * uS_TO_S_FACTOR);
esp_deep_sleep_start();
```
<img width="872" height="875" alt="Diagram sequence" src="https://github.com/user-attachments/assets/cbb26e49-5041-4fec-abd2-516c0ffd99cc" />

> **Note technique :** Durant le Deep Sleep, la consommation de l'ESP32 chute à environ **10µA**, permettant une utilisation sur batterie plus longue.