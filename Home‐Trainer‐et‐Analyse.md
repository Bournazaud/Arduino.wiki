# Intégration Home Trainer & Analyse Critique

---

## 1. Projet Home Trainer : Intégration & Adaptations

### Comment notre montage s'intègre-t-il dans le projet global ?
Dans le cadre de l'écosystème global du Home Trainer connecté, notre prototype remplit deux rôles complémentaires :
- **Identification de l'utilisateur (lecteur RFID)** : Le badge permettrai d'identifier le cycliste au début de son entraînement. Dans le système global, cette identification permet de charger son profil (zones cibles de fréquence cardiaque, âge, historique d'entraînement) et d'armer l'enregistrement de la séance.
- **Télémétrie physiologique en direct (capteur BPM)** : Le suivi de la fréquence cardiaque en temps réel permet de surveiller l'effort de l'athlète et de retransmettre ces données au tableau de bord central (Node-RED).
- **Gestion des priorités / alertes** : Le mode d'alerte (sirène et signalisation lumineuse) peut être détourné dans le Home Trainer pour signaler un dépassement de zone critique (fréquence cardiaque dangereusement élevée) ou un sprint prioritaire lors d'une session multijoueur.

### Dans quelle mesure doit-il être adapté pour le banc réel ?
Pour passer de notre banc de test sur platine à une intégration mécanique sur le Home Trainer :
1. **Ergonomie du capteur cardiaque** : Le capteur optique à pince/doigt n'est pas utilisable en pédalant. Il doit être remplacé soit par des électrodes de contact intégrées directement aux poignées du guidon, soit par une ceinture thoracique / brassard optique connecté.
2. **Alimentation autonome** : Remplacer le câble USB par une batterie rechargeable (ex. Li-ion avec module de charge) ou utiliser l'énergie produite par le cycliste (dynamo / génératrice du frein du Home Trainer) avec un régulateur de tension adapté.
3. **Protection mécanique (boîtier)** : Concevoir et imprimer en 3D un boîtier hermétique (indice IP54 minimum) pour protéger l'Arduino UNO R4 WiFi, les connectiques et les composants électroniques de la transpiration, de la poussière et des vibrations continues causées par le pédalage.

---

## 2. Ouverture : Perspectives d'évolution & Défis

### Améliorations futures possibles
- **Compatibilité native Bluetooth BLE (FTMS & HRS)** : La carte Arduino UNO R4 WiFi embarque le Bluetooth. En implémentant les profils standards *Heart Rate Service* (HRS) et *Fitness Machine Service* (FTMS), le montage pourrait directement communiquer sans fil avec des applications d'entraînement populaires (comme Zwift, Kinomap ou Garmin) sans passer obligatoirement par un broker MQTT.
- **Asservissement de la résistance à l'effort** : Utiliser la valeur du rythme cardiaque pour moduler automatiquement la résistance de freinage du Home Trainer (mode *Ergocycle / Cardio-training*), afin de forcer le cycliste à rester dans une zone cible (endurance fondamentale, seuil aérobie).
- **Affichage déporté sur écran du guidon** : Remplacer ou compléter l'écran OLED par un grand afficheur lisible pendant l'effort avec des jauges de couleur indiquant l'intensité de la zone cardiaque.

### Défis techniques à relever
- **Artefacts de mouvement** : Les secousses mécaniques et la sueur faussent facilement les relevés des capteurs optiques. Il faudra développer un algorithme de lissage logiciel (filtre moyenne glissante ou filtre de Kalman) pour éliminer les bruits parasites.
- **Interférences électromagnétiques (CEM)** : La proximité du moteur de freinage, des aimants ou de l'électronique de puissance du Home Trainer peut perturber les bus de communication (I2C et SPI). Un blindage des câbles et une masse soignée seront indispensables.

---

## 3. Analyse Critique & Limites du Système

### Ce qui aurait pu être fait autrement
- **Éviter les délais bloquants (`delay()`)** : Dans le code actuel, le déclenchement de la sirène (`delay(300)`) et le scan du badge (`delay(800)`) bloquent brièvement l'exécution de la boucle `loop()`. Cela retarde temporairement le traitement des messages MQTT (`mqtt.loop()`). L'utilisation d'une machine à états finis basée exclusivement sur des compteurs temporels (`millis()`) aurait rendu le système 100 % réactif à chaque instant.
- **Harmonisation des trames MQTT** : Le pouls est envoyé sous forme de texte brut sur `LR-ambulance/bpm`, alors que les autres paramètres sont groupés en JSON sur `LR-ambulance/etat`. Envoyer toutes les données dans un unique payload JSON aurait simplifié la configuration des nœuds de parsing dans Node-RED.
- **Cohérence des seuils d'alerte :** Les seuils de déclenchement doivent rester cohérents entre le programme Arduino et le dashboard Node-RED. Si ces valeurs sont définies indépendamment dans les deux systèmes, une modification effectuée d'un seul côté peut entraîner des alertes contradictoires. Une amélioration consisterait à centraliser la configuration du seuil ou à synchroniser explicitement sa valeur via MQTT.


### Limites actuelles du prototype
- **Dépendance totale à la connexion Wi-Fi** : Si le réseau local ou la connexion internet est interrompue, l'Arduino ne dispose d'aucune mémoire tampon (buffer FIFO local en mémoire Flash). Toutes les mesures cardiaques prises pendant la coupure sont perdues et ne sont pas retransmises après reconnexion.
- **Initialisation et sensibilité du capteur cardiaque :** Au démarrage, le capteur peut nécessiter une phase de stabilisation pendant laquelle les mesures ne sont pas encore fiables. Une valeur de 0 BPM ne signifie donc pas nécessairement une situation critique : elle peut correspondre à une mesure invalide ou à une absence de contact avec le capteur. Il serait nécessaire de distinguer les mesures invalides des dépassements réels du seuil cardiaque, puis de valider plusieurs mesures cohérentes avant de déclencher une alarme.
