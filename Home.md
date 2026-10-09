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
| **Capteur cardiaque** | Grove – Finger-clip Heart Rate Sensor with shell (Seeed Studio, puce PAH8001EI-2G), bus I2C, adresse 0x50 (0xA0 en notation 8 bits) | Mesure de la fréquence cardiaque : 1 octet (BPM) lu toutes les 500 ms |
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

| Périphérique | Broche Arduino | Type | Rôle / câblage |
|---|---|---|---|
| RFID RC522 – SDA (SS) | D10 | Digital OUT | Sélection d'esclave SPI |
| RFID RC522 – SCK | D13 | Digital OUT | Horloge SPI |
| RFID RC522 – MOSI | D11 | Digital OUT | Maître → esclave |
| RFID RC522 – MISO | D12 | Digital IN | Esclave → maître |
| RFID RC522 – RST | D9 | Digital OUT | Reset matériel |
| RFID RC522 – VCC / GND | **3,3 V** / GND | Alimentation | Le RC522 s'alimente en 3,3 V, **jamais en 5 V** |
| Capteur Grove pouls + OLED – SDA / SCL | SDA / SCL | Bus I2C | Bus partagé : capteur en 0x50, OLED en 0x3C (pas de conflit d'adresse) |
| Capteur Grove pouls – VCC / GND | [5 V ou 3,3 V : à préciser] / GND | Alimentation | |
| OLED SSD1306 – VCC / GND | [3,3 V ou 5 V selon le module] / GND | Alimentation | |
| Bouton sirène S1 | D2 | Digital IN | **Pull-down externe 10 kΩ** vers GND : repos = LOW, appui = HIGH (l'autre patte du bouton va au 5 V) |
| Bouton mode S2 | D4 | Digital IN | **`INPUT_PULLUP` interne** : repos = HIGH, appui = LOW (l'autre patte du bouton va à GND) |
| Buzzer | D3 | Sortie `tone()` | Bip cardiaque, alarme et sirène (l'autre patte à GND) |
| LED rouge | D5 | Digital OUT | Résistance 560 Ω en série vers GND |
| LED verte | D6 | Digital OUT | Résistance 560 Ω en série vers GND |
| LED bleue | D7 | Digital OUT | Résistance 560 Ω en série vers GND |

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

### 6.1 Réception des commandes : le callback MQTT
```cpp
void surMessage(char* topic, byte* payload, unsigned int len) {
  // ... copie du payload dans msg ...
  if (strcmp(topic, T_MODE) == 0)         changerMode(strcmp(msg, "ambulance") == 0 ? 0 : 1);
  else if (strcmp(topic, T_BOUTON1) == 0) sireneWeb = (strcmp(msg, "on") == 0);
  else if (strcmp(topic, T_REC) == 0)     changerEnregistrement(strcmp(msg, "on") == 0, "WEB");
}
```
`mqtt.loop()` appelle cette fonction à chaque message reçu sur les 3 topics de commande. Les ordres du dashboard passent par les **mêmes fonctions** que les boutons physiques (`changerMode`, `changerEnregistrement`) : le comportement est identique, d'où qu'il vienne.

### 6.2 Publication de l'état : `publierEtat()`
```cpp
snprintf(buf, sizeof(buf), "{\"mode\":\"%s\",\"rec\":%s,\"siren\":%s,\"badge\":%u}", ...);
mqtt.publish(T_ETAT, buf, true);   // true = message retenu par le broker
```
L'état est publié **uniquement quand il change** (drapeau `etatModifie`), au format **JSON**. Le paramètre `retain` permet à Node-RED de recevoir immédiatement le dernier état dès qu'il se connecte, même s'il a démarré après l'Arduino.

### 6.3 Détection de déconnexion : le Last Will
```cpp
mqtt.connect(id, NULL, NULL, T_ENLIGNE, 0, true, "off");  // testament : "off"
mqtt.publish(T_ENLIGNE, "on", true);                       // une fois connecté
```
Si l'Arduino disparaît sans se déconnecter proprement (coupure du courant, du WiFi), le **broker publie lui-même « off »** sur `LR-ambulance/en_ligne`. Le dashboard affiche alors « Carte non connectée » et remet les interrupteurs à zéro.

### 6.4 Fonction de décision Node-RED (« État & décisions »)
```js
const SEUIL_BAS = 50, SEUIL_HAUT = 80;
const bpmStatus = () => {
  if (!S.rec) return 'none';        // pas de session : pas d'alarme
  if (!S.got) return 'acq';         // en attente de la 1re mesure
  if (S.bpm <= 0) return 'arret';
  if (S.bpm < SEUIL_BAS) return 'bas';
  if (S.bpm > SEUIL_HAUT) return 'haut';
  return 'normal';
};
```

## 7. Logique de l'alarme

**Conditions d'armement (rôle des boutons).** L'alarme cardiaque n'est évaluée que si :
1. une **session est active** (badge RFID ou interrupteur « Enregistrement » du dashboard) ;
2. le **mode BPM** est sélectionné (bouton S2 ou interrupteur « Mode Ambulance » désactivé) ;
3. *(côté Node-RED)* la carte est **en ligne**.

En mode Ambulance, l'alarme cardiaque est volontairement désactivée : l'écran, les LED et le buzzer sont réservés à la sirène.

**Seuils.** Une mesure hors de 45–200 BPM est considérée comme « pas de rythme » (0).

| Mesure | Statut | Arduino | Dashboard |
|---|---|---|---|
| 50 à 80 BPM | Normal | LED bleue pulsée à chaque battement, bip 500 Hz | Carte verte, jauge verte |
| < 50 BPM | Trop bas | LED **rouge** pulsée, bip 500 Hz | Carte rouge, notification, alerte comptée |
| > 80 BPM | Trop élevé | LED **rouge** pulsée, bip 500 Hz | Carte rouge, notification, alerte comptée |
| 0 (pas de rythme) | **Arrêt cardiaque** | OLED « ARRET CARDIAQUE », LED rouge fixe, buzzer **continu 300 Hz** | Carte rouge clignotante, notification, entrée au journal |

L'Arduino et Node-RED évaluent les mêmes seuils **en parallèle** à partir de la même mesure. L'Arduino réagit donc même si le réseau tombe, et le dashboard affiche l'alarme dès qu'il reçoit le BPM.

## 8. Commande des LED de l'Arduino depuis le dashboard

L'interrupteur **« Sirène (bouton 1) »** du dashboard commande les LED **bleue (D7)** et **rouge (D5)** de la carte :

`Dashboard (switch) → MQTT LR-ambulance/bouton1 "on"/"off" → callback Arduino → variable sireneWeb → LED D7/D5 alternées toutes les 300 ms + buzzer 587/440 Hz`

La commande agit comme le bouton physique S1 : la sirène est active si **le mode Ambulance est sélectionné ET (S1 appuyé OU interrupteur dashboard activé)**. L'état du bouton de mode est donc pris en compte dans la logique.

**Démonstration :**
1. Activer l'interrupteur « Mode Ambulance » : l'OLED affiche « Passage Prioritaire ».
2. Activer « Sirène » : les LED rouge et bleue clignotent en alternance et le buzzer émet la sirène.
3. Désactiver « Sirène » : tout s'éteint.

Autres commandes distantes : « Enregistrement BPM » (équivalent au badge) et « Mode Ambulance » (équivalent à S2). La LED verte (D6) ne s'allume que lors d'un scan de badge réel.


## 9. Références

**Matériel**
- Capteur : [Grove – Finger-clip Heart Rate Sensor with shell (Seeed Studio Wiki)](https://wiki.seeedstudio.com/Grove-Finger-clip_Heart_Rate_Sensor_with_shell/)
- Lecteur RFID : [Datasheet NXP MFRC522](https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf)
- Écran : [Datasheet SSD1306](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf)
- Carte : [Arduino UNO R4 WiFi (documentation officielle)](https://docs.arduino.cc/hardware/uno-r4-wifi/)

**Bibliothèques**
- [PubSubClient](https://github.com/knolleary/pubsubclient) (MQTT)
- [MFRC522](https://github.com/miguelbalboa/rfid) (RFID)
- [U8g2](https://github.com/olikraus/u8g2) (OLED)

**Logiciels et protocole**
- [Node-RED](https://nodered.org/docs/) et [Dashboard 2.0 (FlowFuse)](https://dashboard.flowfuse.com)
- [MQTT 3.1.1 (spécification OASIS)](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html)
- [Broker public EMQX](https://www.emqx.com/en/mqtt/public-mqtt-broker)

**Inspiration**
- [ESP32 MQTT Publish/Subscribe – Random Nerd Tutorials](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
- Schémas : Tinkercad


---

👉 **Page suivante :** [[Home Trainer et Analyse](https://github.com/Bournazaud/Arduino/wiki/Home%E2%80%90Trainer%E2%80%90et%E2%80%90Analyse)]
