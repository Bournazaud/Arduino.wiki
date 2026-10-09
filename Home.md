# Système Télémétrique Embarqué : Suivi Cardiaque (BPM) & Alerte Prioritaire via MQTT

<img width="512" height="288" alt="20261002_090625" src="https://github.com/user-attachments/assets/5cf3bf6e-9a0f-4926-9ce2-f7e5923813c9" />


*Figure 1: Prototype complet basé sur une Arduino UNO R4 WIFI intégrant un capteur de pouls optique I2C, un module RFID RC522, un écran OLED, un buzzer et des indicateurs lumineux.*

Ce projet présente un nœud connecté basé sur une carte **Arduino UNO R4 WiFi**. Il combine l'acquisition de données physiologiques (fréquence cardiaque BPM via bus I2C) et un mode de signalisation d'urgence ("Ambulance / Passage Prioritaire"), synchronisé en temps réel avec un tableau de bord **Node-RED** grâce au protocole **MQTT**.

---

## 1. Aperçu du projet

Le système assure une liaison bidirectionnelle entre le prototype physique et le réseau :
1. **Identification & Contrôle d'accès** : Le badgeage RFID (RC522) arme ou désarme la session d'enregistrement biométrique.
2. **Acquisition & Rétroaction locale** : Enregistrement continu de la fréquence cardiaque (I2C) avec pulsation sonore (buzzer) et alertes visuelles (LEDs).
3. **Double mode opératoire** : Bascule locale (bouton poussoir) ou distante (Node-RED) entre le suivi médical (*Mode BPM*) et la signalisation prioritaire sonore/lumineuse (*Mode Ambulance*).
4. **Communication MQTT** : Télémétrie en temps réel publiée sur un broker distant (`broker.emqx.io`) et souscription aux ordres de télécommande.

```mermaid
graph TD
    CP["Capteur de Pouls (Grove I2C)"] -->|I2C : SDA / SCL| MCU["Arduino UNO R4 WiFi"]
    RFID["Lecteur RFID RC522"] -->|Bus SPI : D9-D13| MCU
    
    MCU <--> PERIPH["Périphériques locaux<br>(OLED, Buzzer, LEDs, Boutons)"]
    
    MCU -->|WiFi / MQTT| BROKER["Broker MQTT (broker.emqx.io)"]
    BROKER -->|Topics LR-ambulance/...| NR["Node-RED Dashboard"]
```



*Figure 2 : Architecture globale des flux matériels et logiciels.*

---

## 2. Prérequis & Liens utiles

- [Documentation officielle Node-RED](https://nodered.org/docs/)
- [Prise en main du Dashboard Node-RED](https://flows.nodered.org/node/node-red-dashboard)
- [Guide de configuration MQTT Mosquitto](https://mosquitto.org/documentation/)
- [Simulateurs de circuits : Wokwi](https://wokwi.com/) & [Cirkit Designer](https://app.cirkitdesigner.com/)

---

## 3. Composants nécessaires

| Composant | Référence / Spécification | Rôle dans le montage |
| :--- | :--- | :--- |
| **Microcontrôleur** | Arduino UNO R4 WiFi | Unité de calcul et communication WiFi / MQTT |
| **Capteur cardiaque** | Capteur de pouls optique I2C (Grove / adresse `0x50` / `0xA0 >> 1`) | Mesure continue de la fréquence cardiaque (BPM) |
| **Lecteur RFID** | Module RC522 (13.56 MHz, SPI) | Démarrage / Arrêt de la session d'enregistrement |
| **Afficheur** | Écran OLED I2C 128x64 (SSD1306) | Affichage local des états et des métriques |
| **Actionneur sonore**| Buzzer piézoélectrique | Bip cardiaque rythmé et sirène deux-tons |
| **LED Bleue** | LED 5mm standard | Témoin BPM normal / Alternat sirène |
| **LED Rouge** | LED 5mm standard | Témoin BPM anormal (ou arrêt) / Alternat sirène |
| **LED Verte** | LED 5mm standard | Rétroaction d'accès badge RFID valide |
| **Résistances** | 3x 560 $\Omega$ | Limitation de courant pour les LEDs |
| **Résistance** | 1x 10 k$\Omega$ | Tirage (Pull-down) pour bouton poussoir |
| **Boutons-poussoirs**| 2x Micro-switch momentanés | Bouton sirène (D2) et bascule de mode (D4) |
| **Connectique** | 2x Breadboards + Câbles Dupont | Câblage et bus d'interconnexion |

---

## 4. Schémas Électriques & Câblage

### Schéma de câblage
Le circuit complet a été modélisé sur Tinkercad :

<img width="512" height="396" alt="schema-tikercard" src="https://github.com/user-attachments/assets/a43e49e8-df6d-4fe6-9d11-7fc32e721f02" />

*Figure 3 : Schéma structurel issu de Tinkercad.*

<img width="512" height="307" alt="circuit-tikercad" src="https://github.com/user-attachments/assets/d272554d-21f3-46a2-aff1-1bac797ae3cc" />

*Figure 4 : Implantation breadboard du prototype.*

### Tableau des broches

| Périphérique | Broche Arduino | Type de signal | Rôle |
| :--- | :--- | :--- | :--- |
| **RFID SDA (SS)** | D10 | Digital OUT | Sélection d'esclave SPI (Slave Select) |
| **RFID SCK** | D13 | Digital OUT | Horloge SPI |
| **RFID MOSI** | D11 | Digital OUT | Entrée maître / sortie esclave |
| **RFID MISO** | D12 | Digital IN | Sortie maître / entrée esclave |
| **RFID RST** | D9 | Digital OUT | Reset matériel du module RC522 |
| **Capteur Pouls & OLED** | SDA / SCL | Bus I2C | Communication données et horloge I2C |
| **Bouton Sirène (S1)** | D2 | Digital IN | Déclenchement sirène ambulance |
| **Bouton Mode (S2)** | D4 | Digital IN (Pull-up) | Bascule entre mode BPM et mode Ambulance |
| **Buzzer** | D3 | Sortie PWM (`tone`) | Génération acoustique des alertes et battements |
| **LED Rouge** | D5 | Digital OUT | Alerte anomalie cardiaque / Sirène |
| **LED Verte** | D6 | Digital OUT | Flash de validation lors du scan RFID |
| **LED Bleue** | D7 | Digital OUT | Rythme cardiaque standard / Sirène |

---

## 5. Flow & Dashboard Node-RED

La supervision et le pilotage du banc d'essai s'effectuent via un flux Node-RED connecté au broker MQTT `broker.emqx.io`.

### Architecture du flux (Flow)
Le flux structure la réception des trames, l'analyse des seuils d'alerte, la commande bidirectionnelle et l'affichage temps réel :

<img width="1191" height="647" alt="Capture d&#39;écran 2026-10-09 180649" src="https://github.com/user-attachments/assets/f47cb85e-03ee-4cbf-9d0d-8bffd1dae74b" />

*Figure 5 : Flux Node-RED structuré en 4 zones : Réception MQTT, Décision/Seuils, Dashboard UI et Commandes sortantes vers l'Arduino.*

### Interface utilisateur (Dashboard & Jumeau numérique)
Le tableau de bord reproduit en direct l'état matériel (jumeau numérique de l'écran OLED, des LEDs et du buzzer), permet de tracer les courbes d'évolution du rythme cardiaque et propose des commandes de forçage (sirène, bascule de mode) :

<img width="1896" height="637" alt="Capture d&#39;écran 2026-10-02 101740" src="https://github.com/user-attachments/assets/6d1688f0-310c-4103-bf00-ef1b009aa090" />

*Figure 6 : Tableau de bord de supervision en fonctionnement nominal (72 BPM, carte en ligne, état du jumeau numérique et commandes distantes).*

---

### Topics MQTT utilisés

| Direction | Topic | Payload / Format | Rôle |
| :--- | :--- | :--- | :--- |
| **Arduino $\rightarrow$ Node-RED** | `LR-ambulance/bpm` | Nombre entier (`45`-`200`) | Fréquence cardiaque brute instantanée |
| **Arduino $\rightarrow$ Node-RED** | `LR-ambulance/etat` | JSON `{"mode":...,"rec":...,"siren":...,"badge":...}` | État consolidé de la machine |
| **Arduino $\rightarrow$ Node-RED** | `LR-ambulance/en_ligne`| `"on"` / `"off"` | Statut de connexion (géré avec Last Will) |
| **Node-RED $\rightarrow$ Arduino** | `LR-ambulance/mode` | `"ambulance"` ou `"bpm"` | Commande de bascule de mode |
| **Node-RED $\rightarrow$ Arduino** | `LR-ambulance/bouton1`| `"on"` / `"off"` | Déclenchement à distance de la sirène |
| **Node-RED $\rightarrow$ Arduino** | `LR-ambulance/rec` | `"on"` / `"off"` | Démarrage / Arrêt de la session de mesure |

---
## 6. Code Source & Fonctionnement
Le code complet est disponible dans le dépôt : [[`Accéder au code`](https://github.com/Bournazaud/Arduino/blob/main/sketch_sep28a.ino)].

### Bibliothèques utilisées (PlatformIO)
```ini
lib_deps =
    knolleary/PubSubClient
    miguelbalboa/MFRC522
    olikraus/U8g2
```


---

👉 **Page suivante :** [[Home Trainer et Analyse](https://github.com/Bournazaud/Arduino/wiki/Home%E2%80%90Trainer%E2%80%90et%E2%80%90Analyse)]
