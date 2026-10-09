# Système Télémétrique Embarqué : Suivi Cardiaque (BPM) & Alerte Prioritaire via MQTT

![Prototype Ambulance / BPM] (images/20261002_090625.jpg)

*Figure 1: Prototype complet basé sur une Arduino UNO R4 WIFI intégrant un capteur de pouls optique I2C, un module RFID RC522, un écran OLED, un buzzer et des indicateurs lumineux.*

Ce projet présente un nœud connecté basé sur une carte **Arduino UNO R4 WiFi**. Il combine l'acquisition de données physiologiques (fréquence cardiaque BPM via bus I2C) et un mode de signalisation d'urgence ("Ambulance / Passage Prioritaire"), synchronisé en temps réel avec un tableau de bord **Node-RED** grâce au protocole **MQTT**.

---

## 1. Aperçu du projet

Le système assure une liaison bidirectionnelle entre le prototype physique et le réseau :
1. **Identification & Contrôle d'accès** : Le badgeage RFID (RC522) arme ou désarme la session d'enregistrement biométrique.
2. **Acquisition & Rétroaction locale** : Enregistrement continu de la fréquence cardiaque (I2C) avec pulsation sonore (buzzer) et alertes visuelles (LEDs).
3. **Double mode opératoire** : Bascule locale (bouton poussoir) ou distante (Node-RED) entre le suivi médical (*Mode BPM*) et la signalisation prioritaire sonore/lumineuse (*Mode Ambulance*).
4. **Communication MQTT** : Télémétrie en temps réel publiée sur un broker distant (`broker.emqx.io`) et souscription aux ordres de télécommande.



+--------------------+        +---------------------+
|   Capteur Pouls    |        |     Module RFID     |
|    (Grove I2C)     |        |    RC522 (SPI)      |
+---------+----------+        +----------+----------+
| (SDA / SCL)                  | (MOSI/MISO/SCK/SS)
+------------+       +---------+
|       |
+-----v-------v-----+
|  Arduino UNO R4   | <---> [Boutons, LEDs, Buzzer, OLED]
|       WiFi        |
+---------+---------+
| (WiFi 802.11 b/g/n)
v
+-------------------+
|  Broker Mosquitto |
| (broker.emqx.io)  |
+---------+---------+
| (Topics MQTT /LR-ambulance/...)
v
+-------------------+
| Node-RED Dashboard|
+-------------------+