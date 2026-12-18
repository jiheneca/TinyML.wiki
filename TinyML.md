# TinyML — Santé et pénibilité au travail

Auteure : Jihene — ISIS Castres, FIE4 — Module TinyML (M. DJEMAA)
Thématique choisie : **Santé et pénibilité au travail**


---

## Sommaire
1. [Objectif](#1-objectif)
2. [Architecture](#2-architecture)
3. [Matériel et câblage](#3-matériel-et-câblage)
4. [Modèle 1 : mouvements (accéléromètre MPU6050)](#4-modèle-1--mouvements-accéléromètre-mpu6050)
5. [Modèle 2 : cardiaque (MAX30102)](#5-modèle-2--cardiaque-max30102)
6. [Déploiement sur les ESP32](#6-déploiement-sur-les-esp32)
7. [Node-RED : onglet « TinyML »](#7-node-red--onglet--tinyml-)
8. [Pilotage : LED d'alarme et bouton d'acquittement](#8-pilotage--led-dalarme-et-bouton-dacquittement)
9. [Scénario de démonstration](#9-scénario-de-démonstration)
10. [Difficultés rencontrées](#10-difficultés-rencontrées)
11. [Limites et améliorations](#11-limites-et-améliorations)
12. [Conformité avec l'énoncé](#12-conformité-avec-lénoncé)
13. [Références](#13-références)

---

## 1. Objectif

Détecter, directement sur des cartes ESP32 (TinyML), deux signaux liés à la pénibilité au travail :

1. **Le mouvement du travailleur** (accéléromètre MPU6050) : `Geste normal`, `Geste répétitif`, `Repos`.
2. **L'état cardiaque** (capteur de pouls MAX30102) : `repos`, `activite_legere`, `activite_soutenue`.

Chaque carte publie sa classe et sa confiance en MQTT. Node-RED les affiche et déclenche une **alarme** quand les deux signaux sont critiques en même temps : un geste répétitif **et** une activité cardiaque soutenue (donc un effort répété qui fatigue le corps).

## 2. Architecture

Un modèle par carte (autorisé par l'enseignant). Chaque modèle tourne **sur le microcontrôleur** ; la fusion des deux résultats se fait dans Node-RED, donc les longueurs de fenêtre différentes (4 s et 20 s) ne posent aucun problème.

```mermaid
flowchart LR
  A["ESP32 accéléromètre<br/>MPU6050 + modèle mouvements"] -- "esp32/tinyml/mouvement" --> B
  C["ESP32 slave<br/>MAX30102 + DHT11 + modèle cardiaque"] -- "tinyml/cardiaque" --> B
  C -- "esp32/DHT11/*  esp32/MAX30102/*" --> B
  B["Raspberry Pi 172.18.32.43<br/>Broker MQTT :1883 + Node-RED :1880"] -- "esp32/output (LED)" --> D
  D["ESP32 Pilotage<br/>LED + bouton"] -- "esp32/button" --> B
  G["ESP32 Master<br/>supervision du slave"] -- "I2C 0x55 : code d'erreur" --> C
  B --> E["Dashboard<br/>/dashboard/sante-tinyml"]
  B -- "tinyml/alarme" --> F["(autres clients MQTT)"]
```

| Carte | Rôle | Modèle embarqué |
|---|---|---|
| ESP32 accéléromètre | MPU6050, inférence, publication MQTT | Mouvements |
| ESP32 slave | MAX30102 (pouls) + DHT11 (température, humidité), inférence, publication MQTT | Cardiaque |
| ESP32 Pilotage | LED d'alarme + bouton d'acquittement | aucun |
| ESP32 Master | Supervision matérielle : lit par I2C le code d'erreur du slave et l'affiche | aucun |
| Raspberry Pi | Broker MQTT (`172.18.32.43:1883`) + Node-RED (`:1880`) | aucun |

**Topics MQTT**

| Topic | Contenu |
|---|---|
| `esp32/tinyml/mouvement` | JSON du modèle mouvements (classe, confiance, scores, temps DSP et réseau) |
| `tinyml/cardiaque` | `{"classe":"activite_soutenue","confiance":0.88}` |
| `tinyml/alarme` | état de l'alarme (publié par Node-RED) |
| `esp32/output` | commande de la LED du Pilotage (`1` allumée, `0` éteinte) |
| `esp32/button` | bouton du Pilotage (`1` appuyé, `0` relâché) |
| `esp32/DHT11/temperature`, `esp32/DHT11/humidity` | température et humidité |
| `esp32/MAX30102/heartRate`, `esp32/MAX30102/spo2` | rythme cardiaque et SpO2 mesurés |
| `esp32/error` | code d'erreur du slave |

## 3. Matériel et câblage

Cartes **DFRobot FireBeetle ESP32** (ESP32-WROOM-32). Brochage de référence : documentation DFRobot.

| Carte | Composant | Broche (GPIO) |
|---|---|---|
| Accéléromètre | MPU6050 SDA / SCL | IO21 / IO22 |
| Accéléromètre | MPU6050 VCC / GND | 3V3 / GND |
| Slave | MAX30102 (DFRobot, I2C) SDA / SCL | IO25 (D2) / IO26 (D3) |
| Slave | DHT11 (données) | IO5 (D8) |
| Slave | Liaison I2C esclave (adresse 0x55) | IO21 / IO22 |
| Pilotage | LED d'alarme | IO25 (D2) |
| Pilotage | Bouton d'acquittement (vers GND, résistance interne) | IO26 (D3) |

### Accéléromètre (MPU6050)
![MPU6050 annoté](images/cablage_mpu6050.jpg)
![ESP32 accéléromètre annoté](images/cablage_accelerometre_esp32.jpg)

### Slave (MAX30102 + DHT11)
![Slave annoté](images/cablage_slave.jpg)

### Pilotage (LED + bouton)
![Pilotage annoté](images/cablage_pilotage.jpg)

### ESP32 Master (supervision du slave)
Le Master n'exécute aucun modèle. Il **interroge le slave par I2C** (le slave est esclave I2C à l'adresse `0x55`, sur ses broches IO21/IO22) et lit **un octet : le code d'erreur** du slave. Le slave calcule ce code chaque seconde (priorité : WiFi, puis MQTT, puis MAX30102, puis DHT11) :

| Code | Signification |
|---|---|
| 0 | Aucune erreur |
| 1 | WiFi perdu |
| 2 | MAX30102 déconnecté |
| 3 | Lecture du DHT11 impossible |
| 11 | Broker MQTT injoignable |

Le Master affiche ce code et sa description dans son Serial Monitor. Le slave publie aussi le même code sur le topic MQTT `esp32/error`. Ce mécanisme surveille le **câblage et les capteurs** ; il ne dépend pas de l'IA.

![Serial Monitor du Master](images/serial_master.png)

① **Code erreur : 0 — Aucune erreur** : le slave est bien câblé, le MAX30102 et le DHT11 répondent, le WiFi et le MQTT sont connectés.

## 4. Modèle 1 : mouvements (accéléromètre MPU6050)

### 4.1 Données : collectées par moi, avec un téléphone
- Les données sont **réelles** et enregistrées par moi-même. Aucune donnée synthétique.
- Protocole : j'ai relié mon **téléphone** au projet Edge Impulse (`jcachia-project-1`) en scannant le **QR code** du projet. L'accéléromètre du téléphone a servi à enregistrer chaque mouvement, un échantillon de 10 s à la fois.
- Classes : `Geste normal`, `Geste répétitif`, `Repos` (la classe « normale » est `Geste normal`).
- Total : **4 min 23 s**, soit 27 échantillons d'environ 10 s. Découpage **78 % / 22 %** : **21 échantillons en entraînement, 6 en test** (2 par classe).

![Jeu d'entraînement](images/ei_accel_dataset.png)
![Jeu de test](images/ei_accel_dataset_test.png)

### 4.2 Chaîne Edge Impulse
| Étape | Réglage |
|---|---|
| Données temporelles | 3 axes (accX, accY, accZ), **62,5 Hz** |
| Fenêtre | **4 000 ms** (250 mesures par axe) |
| Pas entre deux fenêtres | 500 ms |
| Traitement du signal | **Spectral Analysis** : FFT de 64 points, spectre en logarithme, fenêtres FFT qui se chevauchent, sans filtre |
| Caractéristiques en entrée du réseau | 111 |
| Classifieur | Dense 20 → Dense 10 → 3 sorties |
| Entraînement | 300 cycles, learning rate 0,0005 |

![Impulse](images/ei_accel_impulse.png)
![Spectral features](images/ei_accel_spectral.png)
![Classifieur et validation](images/ei_accel_classifier.png)

Les signaux d'un geste répétitif oscillent régulièrement et concentrent leur énergie aux basses fréquences : c'est cette signature fréquentielle que le modèle reconnaît.

### 4.3 Résultats
Version **int8** (celle déployée sur l'ESP32), jeu de test de 6 échantillons :

| | Résultat |
|---|---|
| Précision en validation (int8) | 100 % |
| **Précision en test (int8)** | **100 %** (6 échantillons sur 6) |
| Précision en test (float32) | 100 % |
| Aire sous la courbe ROC | 1,00 |

![Test int8](images/ei_accel_test_int8.png)
![Matrice de confusion int8](images/ei_accel_matrice_int8.png)

**Matrice de confusion (test, int8)** : 100 % sur chaque classe, aucune confusion, aucun échantillon « UNCERTAIN ».

**Pourquoi aucune confusion, et pourquoi il faut rester prudent**
- Les trois classes sont très différentes : au repos le signal est quasi constant, un geste normal est irrégulier, un geste répétitif est périodique. Dans le *feature explorer*, les trois classes forment trois groupes bien séparés.
- En revanche, **le test ne contient que 6 échantillons**, tous enregistrés par la même personne, dans la même session, avec le même téléphone. Un 100 % sur un si petit test ne prouve pas que le modèle fonctionne pour d'autres personnes ou d'autres gestes. On le présente comme un résultat favorable mais limité.
- Le modèle a été entraîné avec les mesures du **téléphone** et déployé avec un **MPU6050** : deux capteurs différents. Le code Arduino travaille dans la même unité que le téléphone (m/s²).

### 4.4 Performances sur la cible (estimation Edge Impulse)
Temps d'inférence **1 ms**, RAM **1,4 Ko**, Flash **16,5 Ko**.

![Performances](images/ei_accel_perf.png)

## 5. Modèle 2 : cardiaque (MAX30102)

### 5.1 Source des données : jeu de données externe PMData
Aucune donnée n'est inventée : le jeu vient d'une étude publique avec des montres connectées portées au poignet.

| | |
|---|---|
| **Nom** | **PMData** (« PMData: A sports logging dataset ») |
| **Auteurs** | Vajira Thambawita, Steven A. Hicks, Hanna Borgli, Håkon K. Stensland, Debesh Jha, Martin K. Svensen, Svein-Arne Pettersen, Dag Johansen, Håvard D. Johansen, Pål Halvorsen et al. (SimulaMet, Norvège) |
| **Publication** | 11th ACM Multimedia Systems Conference (MMSys '20), 2020 |
| **Lien du jeu de données** | https://datasets.simula.no/pmdata |
| **Dépôt OSF (téléchargement)** | https://osf.io/vx4bk/files/osfstorage |
| **Lien de la publication** | https://dl.acm.org/doi/10.1145/3339825.3394926 |
| **Licence** | CC BY 4.0 |
| **Contenu** | Données de 16 personnes pendant 5 mois (montre Fitbit Versa 2, application de suivi sportif, questionnaires) |

**Participants utilisés** : `p02`, `p03`, `p04`, `p05`.

**Téléchargement** : les données viennent du dépôt OSF du jeu de données (https://osf.io/vx4bk). Je n'ai pas téléchargé l'archive complète (1,4 Go) : j'ai récupéré **fichier par fichier** les données des participants `p02` à `p05`, soit **6 fichiers par participant**. Chaque dossier `p0X` du projet contient donc ses 6 fichiers, tels qu'ils sont fournis par la source.

**Contenu de chaque dossier `p0X`** (6 fichiers JSON de la montre Fitbit) :

| Fichier | Contenu | Utilisé ? |
|---|---|---|
| `heart_rate.json` | BPM mesuré toutes les quelques secondes : c'est le signal d'entrée | **Oui** |
| `exercise.json` | séances de sport (type, début, durée) : définit les classes `activite_legere` et `activite_soutenue` | **Oui** |
| `steps.json` | nombre de pas par minute : définit la classe `repos` | **Oui** |
| `resting_heart_rate.json` | BPM de repos, une valeur par jour | Non |
| `sedentary_minutes.json` | minutes sédentaires, résumé par jour | Non |
| `very_active_minutes.json` | minutes très actives, résumé par jour | Non |

Les trois derniers fichiers sont des **résumés journaliers** (une valeur par jour, environ 8 à 11 Ko chacun). Ils sont trop grossiers pour étiqueter des fenêtres de 60 s, donc je ne les ai pas utilisés. `resting_heart_rate.json` donnerait en plus une information déduite du BPM, ce qui recréerait le problème d'étiquette circulaire décrit plus bas.

![Fichiers d'un dossier p0X](images/pmdata_fichiers.png)
![Dossiers p02 à p05](images/pmdata_dossiers.png)

> Remarque pour l'enseignant : le jeu cardiaque utilise `heart_rate.json` **et** `exercise.json` + `steps.json` (pas seulement `heart_rate.json`), pour obtenir des étiquettes **indépendantes du BPM**.

### 5.2 Les 3 classes et comment elles sont définies
Les étiquettes **ne sont pas calculées à partir du BPM**. Si on avait étiqueté avec des seuils de BPM, le modèle aurait seulement retrouvé ces seuils (étiquette circulaire). Elles viennent de sources indépendantes :

| Classe | Définition |
|---|---|
| `repos` | Heures éveillées (8 h–22 h), 0 pas pendant les 10 minutes précédentes (`steps.json`), à plus de 30 min avant et 60 min après toute séance |
| `activite_legere` | Séances **Walk** (`exercise.json`) |
| `activite_soutenue` | Séances **Run** et **Treadmill** (`exercise.json`) |

### 5.3 Construction du jeu de données (script `make_dataset_final.py`)
- Fenêtres de **60 s**, BPM rééchantillonné à **1 Hz**, fichiers CSV `timestamp,bpm`.
- On ignore les **5 premières minutes** de chaque séance (le BPM monte avec du retard).
- Mesures Fitbit gardées si la confiance est ≥ 2 ; fenêtre rejetée si un trou dépasse 15 s.
- Séances ambiguës exclues (Outdoor Bike, Sport, Hike, Weights...).
- Équilibrage : au plus 300 fenêtres par classe d'activité et 200 de repos par participant.
- **Séparation par personne** : entraînement = `p02`, `p03`, `p05` ; test = `p04`, **jamais vu à l'entraînement**.

| | repos | activité légère | activité soutenue | total |
|---|---|---|---|---|
| Entraînement | 600 | 575 | 607 | 1 782 |
| Test | 100 | 150 | 150 | 400 |

Dans Edge Impulse : **36 h 21 min** de données, **1 782** échantillons d'entraînement et **399** de test, soit un découpage **82 % / 18 %** (proche du 80/20 demandé).

BPM médian des fenêtres du participant de test `p04` : repos 70, légère 102, soutenue 152.

![Jeu de données Edge Impulse](images/ei_cardio_dataset.png)

### 5.4 Chaîne Edge Impulse
| Paramètre | Valeur |
|---|---|
| Entrée | 1 axe : `bpm` |
| Fréquence | 1 Hz |
| Fenêtre | **20 s** (20 valeurs de BPM) |
| Pas entre deux fenêtres | **5 s** |
| Traitement du signal | **Flatten** : 7 caractéristiques (moyenne, minimum, maximum, RMS, écart-type, skewness, kurtosis) |
| Classifieur | Dense 20 → Dense 10 → 3 sorties |
| Entraînement | 100 cycles, learning rate 0,0005 |

Une fenêtre de 20 s est un compromis : assez longue pour lisser les mesures bruitées, assez courte pour réagir en quelques dizaines de secondes. Le pas de 5 s veut dire qu'une nouvelle prédiction est faite toutes les 5 s sur les 20 dernières secondes.

![Impulse cardiaque](images/ei_cardio_impulse.png)
![Classifieur et validation](images/ei_cardio_classifier.png)

### 5.5 Résultats

| | Précision |
|---|---|
| Validation (int8) | 78,8 % |
| Test, participant `p04` (float32) | 85,91 % |
| **Test, participant `p04` (int8, version déployée)** | **86,61 %** |

Aire sous la courbe ROC (test, int8) : 0,97. Précision, rappel et F1 pondérés : 0,87.

![Test int8](images/ei_cardio_test_int8.png)

**Matrice de confusion sur le test (int8)** :

| Vraie classe \ prédite | activité légère | activité soutenue | repos |
|---|---|---|---|
| activité légère | **82,7 %** | 15,6 % | 1,7 % |
| activité soutenue | 4,9 % | **95,1 %** | 0 % |
| repos | 20,4 % | 0 % | **79,6 %** |

F1 : légère 0,82 ; soutenue 0,90 ; repos 0,87. Aucun échantillon « UNCERTAIN ».

![Matrice de confusion int8](images/ei_cardio_matrice_int8.png)

**Quelles classes se confondent, et pourquoi**
- **Légère ↔ soutenue** : une marche rapide et un petit jogging donnent des BPM proches. De plus, le BPM monte et redescend avec du retard, donc une fenêtre peut tomber au début ou à la fin d'un effort. Enfin, le niveau de BPM dépend de la personne : on teste sur `p04`, qui n'a pas les mêmes valeurs que les trois autres.
- **Repos → légère (20,4 %)** : une personne assise peut avoir un BPM élevé après un effort, un repas ou du stress. L'étiquette `repos` vient du nombre de pas, pas du BPM.
- **Soutenue ↔ repos** : quasiment aucune confusion, car leurs BPM sont très différents. Les erreurs ont lieu entre classes voisines.

Dans le *data explorer*, les points se superposent le long d'une même ligne (moyenne, minimum et maximum du BPM sont fortement liés) : les classes se recouvrent, ce qui explique une précision de l'ordre de 80 à 90 % et non de 100 %.

### 5.6 Performance sur la cible (estimation Edge Impulse, ESP32 240 MHz)
| | int8 | float32 |
|---|---|---|
| Temps d'inférence | 1 ms | 3 ms |
| RAM | 1,3 Ko | 1,3 Ko |
| Flash | 14,5 Ko | 12,2 Ko |

![Performances](images/ei_cardio_perf.png)

### 5.7 Pourquoi je n'ai pas utilisé de Dropout
Le **Dropout** est une technique qui éteint au hasard une partie des neurones pendant l'entraînement, pour éviter que le réseau apprenne les exemples « par cœur » (sur-apprentissage).

Je ne l'ai pas utilisé, car :
1. **Pas de signe de sur-apprentissage** : la précision sur le test (85,9 %, un participant jamais vu) est même **meilleure** que la précision de validation (78,8 %). Un modèle qui apprend par cœur ferait l'inverse.
2. **Le réseau est très petit** (7 entrées, 20 puis 10 neurones). Éteindre une partie de si peu de neurones réduirait sa capacité à apprendre et ferait probablement baisser la précision.
3. **L'erreur ne vient pas de la mémorisation**, mais du **recouvrement des classes** : le BPM d'une marche rapide ressemble à celui d'un petit jogging, et chaque personne a son propre niveau de BPM. Le Dropout ne corrige pas ce problème, seules de meilleures données le feraient.
4. Le test sur **une personne différente** (`p04`) joue déjà le rôle de contrôle de la généralisation.

Pistes si le modèle montrait un jour du sur-apprentissage : Dropout, plus de participants, ou plus de données.

## 6. Déploiement sur les ESP32

Pour les deux modèles, j'ai exporté la **bibliothèque Arduino** depuis Edge Impulse (page Deployment) en choisissant **Quantized (int8)**. Cette version est celle testée ci-dessus.

### 6.1 Accéléromètre
- Lecture I2C directe du MPU6050 à 62,5 Hz, fenêtre de 4 s (250 mesures × 3 axes).
- Bibliothèque : **`jcachia-project-1_inferencing`** (export Edge Impulse, ajoutée par *Croquis > Inclure une bibliothèque > Ajouter la bibliothèque .ZIP* ; elle apparaît ensuite dans *Fichier > Exemples*).
- Serial Monitor : classe, confiance, temps DSP et réseau en ms.
- MQTT : topic `esp32/tinyml/mouvement` (JSON).

![Bibliothèque Edge Impulse installée](images/bibliotheque_accelerometre.png)

**Serial Monitor de l'accéléromètre (115200 bauds)**

![Serial Monitor accéléromètre](images/serial_accelerometre.png)

① classe détectée et confiance (ici **Repos, 100 %** ; 0,996 dans le JSON) · ② temps de calcul : **DSP = 6 ms, réseau = 1 ms** · ③ confirmation de l'envoi MQTT · ④ JSON publié sur `esp32/tinyml/mouvement`.

**Le même Serial Monitor quand je change de geste** (Geste normal, puis Geste répétitif) :

![Serial Monitor : changement de geste](images/serial_accelerometre_gestes.png)

① Geste normal (100 %) · ② Geste répétitif (100 %), détecté à la fenêtre suivante · ③ temps de calcul identique (DSP 6 ms, réseau 1 ms) · ④ JSON avec la classe `Geste répétitif`, publié en MQTT. Les trois classes (Repos, Geste normal, Geste répétitif) sont donc reconnues sur la carte.

#### Ce que fait le code, en lien avec Edge Impulse
Les réglages choisis dans Edge Impulse ne sont pas recopiés à la main dans le code : ils viennent de la **bibliothèque exportée** (constantes `EI_CLASSIFIER_...`). Le code doit simplement fournir au modèle les mêmes données que celles de l'entraînement.

| Réglage dans Edge Impulse | Dans le code de l'ESP32 |
|---|---|
| 3 axes (accX, accY, accZ) | `static_assert(EI_CLASSIFIER_RAW_SAMPLES_PER_FRAME == 3)` : la compilation échoue si le modèle n'a pas 3 axes |
| Fréquence **62,5 Hz** | une mesure toutes les `EI_CLASSIFIER_INTERVAL_MS` = 16 ms (cadencée avec `micros()`) |
| Fenêtre de **4000 ms** | 250 mesures × 3 axes = **750 valeurs** dans `features_buffer` (`EI_CLASSIFIER_DSP_INPUT_FRAME_SIZE`) |
| Données du téléphone en **m/s²** | le MPU6050 (plage ±8 g) est converti en g puis × 9,80665 pour obtenir des m/s² |
| Spectral Analysis (FFT) + réseau Dense | `run_classifier()` exécute les deux étapes ; le Serial affiche leur durée (DSP 6 ms, réseau 1 ms, proche des 1 ms estimés par Edge Impulse pour le réseau) |
| 3 classes (Geste normal, Geste répétitif, Repos) | boucle sur `EI_CLASSIFIER_LABEL_COUNT` : la classe retenue est celle du score maximal |
| Confiance | seuil **0,60** : en dessous, le résultat est marqué « confiance faible » (`"fiable":false`) |

**Cadence.** La boucle acquiert une fenêtre complète (4 s), lance l'inférence (environ 7 ms), affiche le résultat, publie en MQTT, puis recommence. On obtient donc **un résultat toutes les ~4 secondes**. Pendant l'acquisition, `client.loop()` garde la connexion MQTT active, et si le capteur ne répond plus, la fenêtre est abandonnée et recommencée.

**Différence avec l'entraînement.** Dans Edge Impulse, les fenêtres de 4 s glissaient de 500 ms pour multiplier les exemples. Sur l'ESP32, les fenêtres se suivent **sans recouvrement** : plus simple, mais la réponse à un changement de geste peut prendre jusqu'à environ 4 à 8 s.

### 6.2 Slave (cardiaque)
- Bibliothèque : `_TinyML_cardiaque_inferencing` (projet « TinyML cardiaque »).
- Capteur : module **MAX30102 DFRobot** (bibliothèque `DFRobot_BloodOxygen_S`), qui fournit un BPM par seconde.
- Tampon des **20 dernières valeurs de BPM**. Une mesure manquante de moins de 8 s est remplacée par la dernière valeur, pour que la fenêtre ne se vide pas à chaque coupure du capteur. Sans doigt, la fenêtre repart de zéro.
- Une **inférence toutes les 5 s** quand la fenêtre est pleine (20 valeurs).
- Serial Monitor : classe, confiance, temps DSP et réseau en ms. Seuil de confiance faible : 0,60.
- MQTT : `{"classe":"activite_soutenue","confiance":0.88}` sur `tinyml/cardiaque`.
- Le slave lit aussi le DHT11 (température, humidité) toutes les 4 s.

**Serial Monitor du slave (115200 bauds)**

![Serial Monitor du slave](images/serial_slave.png)

① **20/20** : la fenêtre des 20 dernières valeurs de BPM est pleine, l'inférence peut avoir lieu (une mesure manquante de 8 s au maximum est remplacée par la dernière valeur, d'où « mesure manquante (8/8) ») · ② classe **activite_soutenue**, confiance **0,93**, avec les scores des 3 classes · ③ temps d'inférence : **DSP 0 ms, réseau 1 ms (total 1 ms)**, comme l'estimation d'Edge Impulse · ④ JSON publié en MQTT : `{"classe":"activite_soutenue","confiance":0.93}`.

Juste après, on voit « pas de doigt, fenêtre remise à zéro » : le doigt a été retiré, le capteur renvoie −1 et le modèle repart d'une fenêtre vide. Le DHT11 continue de publier (humidité 49,5 %, température 19 °C).
**MQTT Explorer (broker `172.18.32.43`)**

![MQTT Explorer](images/mqtt_explorer.png)

① `esp32/tinyml/mouvement` : le JSON complet envoyé par l'ESP32 accéléromètre (classe, confiance, scores, temps DSP et réseau) · ② `esp32/tinyml/classe` : seulement le nom de la classe · ③ `esp32/error = 0` : code d'erreur du slave, pas d'erreur. Les valeurs `heartRate = -1` et `spo2 = -1` signifient « pas de doigt sur le capteur » à ce moment-là.

**Topic du modèle cardiaque** (doigt sur le MAX30102)

![MQTT Explorer : tinyml/cardiaque](images/mqtt_explorer_cardiaque.png)

① `tinyml/cardiaque` = `{"classe":"activite_legere","confiance":0.78}` : le JSON demandé par l'énoncé, avec les clés `classe` et `confiance`.

## 7. Node-RED : onglet « TinyML »

Nouvel onglet « **TinyML** » ; les onglets Infrastructure ne sont pas modifiés. Dashboard : `http://172.18.32.43:1880/dashboard/sante-tinyml`.

### 7.1 Contenu du dashboard
- **État de l'alarme** : bandeau coloré (normal, en attente, mémorisée, acquittée, alarme) avec l'état de la LED et du bouton.
- **Modèles TinyML embarqués** : une carte pour le mouvement, une pour le cardiaque (classe, confiance en pourcentage, barre de confiance). Si aucune mesure récente, « Aucune mesure récente ».
- **Capteurs** : température, humidité, BPM, SpO2, graphique du BPM, diagnostic du slave.
- **Historique** : graphique des classes sur 3 niveaux (0, 1, 2).

| Niveau | Mouvement | Cardiaque |
|---|---|---|
| 0 | Repos | repos |
| 1 | Geste normal | activité légère |
| 2 (critique) | Geste répétitif | activité soutenue |

**Carte « Mouvement » du dashboard** : le résultat du Serial Monitor arrive bien sur le dashboard (classe en rouge car critique, confiance 98 %, barre de confiance).

![Carte mouvement du dashboard](images/dashboard_carte_mouvement.png)

① classe reçue par MQTT · ② confiance en pourcentage.

**Dashboard au repos / en attente** (page `/dashboard/sante-tinyml`)

![Dashboard au repos](images/dashboard_repos.png)

① bandeau gris « EN ATTENTE DE DONNÉES » : il s'affiche quand un modèle n'a pas publié récemment (ici le cardiaque, car aucun doigt n'est sur le capteur) ; il n'y a donc pas d'alarme · ② modèle mouvement : **Repos**, confiance 100 %, en vert · ③ carte cardiaque : « Aucune mesure récente » · ④ état de la LED du Pilotage (éteinte) et du bouton (relâché) · en dessous : température, humidité, fréquence cardiaque et SpO2 du slave.
**Les trois états de l'alarme**

*1. Alarme* : les deux modèles sont critiques en même temps (Geste répétitif + Activité soutenue), la LED du Pilotage s'allume et une notification s'affiche.

![Dashboard en alarme](images/dashboard_alarme.png)

① bandeau rouge « ALARME » · ② modèle mouvement : Geste répétitif, confiance 100 % · ③ modèle cardiaque : Activité soutenue, confiance 93 % · ④ notification « ALARME TinyML : Geste répétitif + activite_soutenue ».

*2. Alarme mémorisée* : la situation est redevenue normale, mais l'alarme reste affichée et la LED reste **allumée** tant qu'on n'a pas appuyé sur le bouton.

![Alarme mémorisée](images/dashboard_alarme_memorisee.png)

① bandeau orange « ALARME MÉMORISÉE » · ② LED du Pilotage : **ALLUMÉE**.

*3. Alarme acquittée* : après l'appui sur le bouton du Pilotage, la LED s'éteint et l'alarme est mise en silence pendant 30 s (ici, il reste 28 s).

![Alarme acquittée](images/dashboard_alarme_acquittee.png)

① bandeau bleu « ALARME ACQUITTÉE » · ② LED du Pilotage : **éteinte** · ③ compte à rebours du silence.

**Capteurs et historique**

![BPM et historique](images/dashboard_bpm_historique.png)

① diagnostic du slave : « 0 - Aucun problème » (même code d'erreur que celui lu par le Master) · ② graphique du rythme cardiaque en direct (BPM) · ③ historique des classes sur 3 niveaux (0 = repos, 1 = moyen, 2 = critique) : le mouvement passe par les niveaux 1 et 2 pendant les gestes.
**Flux Node-RED de l'onglet « TinyML »** (les onglets de l'infrastructure ne sont pas modifiés)

![Flux Node-RED TinyML](images/nodered_flux_tinyml.png)

① entrées MQTT : *Mouvement TinyML*, *Cardiaque TinyML*, *Bouton du Pilotage* · ② nœuds de fonction : *Analyse mouvement* et *Analyse cardiaque* (lecture du JSON, niveau 0/1/2, contrôle de fraîcheur), puis *Fusion et alarme mémorisée* (règle d'alarme, acquittement, silence de 30 s ; cadencé par l'*Horloge 1 s*) · ③ affichage : cartes mouvement et cardiaque, bandeau d'alarme, historique des classes · ④ sorties : *LED du Pilotage* (`esp32/output`), *Etat alarme* (`tinyml/alarme`) et notification à l'écran · ⑤ capteurs du slave : température, humidité, BPM, SpO2 et diagnostic (code d'erreur).

### 7.2 Logique de l'alarme (fusion)
L'alarme se déclenche quand **les deux** conditions sont vraies en même temps :
- mouvement = `Geste répétitif` ;
- cardiaque = `activite_soutenue` ;
- avec une **confiance ≥ 0,80** pour chacun ;
- et des données **de moins de 30 s** (un résultat périmé est ignoré).

L'alarme est **mémorisée** : une fois déclenchée, elle reste allumée même si les conditions disparaissent, jusqu'à l'acquittement. Elle allume la LED du Pilotage (`esp32/output` = `1`) et s'affiche sur le dashboard.

**Acquittement** : un appui sur le bouton du Pilotage (`esp32/button`, front montant) éteint l'alarme et la LED, puis impose **30 s de silence** avant qu'elle puisse se redéclencher.

L'ancien flux « Surveillance Patient IoT » (seuil à 100 BPM, qui commandait aussi la LED) est **désactivé** pendant la démonstration pour éviter un conflit sur `esp32/output`.

## 8. Pilotage : LED d'alarme et bouton d'acquittement
- LED sur **IO25**, bouton sur **IO26** (entrée avec résistance de rappel interne : niveau bas = appuyé).
- La carte s'abonne à `esp32/output` (`1` = LED allumée, `0` = éteinte) et publie l'état du bouton sur `esp32/button` (`1` appuyé, `0` relâché).
- Le Pilotage n'a pas de modèle : il exécute les ordres de Node-RED.

## 9. Scénario de démonstration

1. Présentation du Wiki : architecture, données, résultats (1 à 2 min).
2. Serial Monitor : classe, confiance et temps d'inférence de chaque carte (1 min).
3. Dashboard : repos, puis geste répétitif sur l'accéléromètre, puis doigt posé sur le MAX30102 avec effort ; l'alarme se déclenche, la LED s'allume (4 à 5 min).
4. Appui sur le bouton du Pilotage : acquittement, LED éteinte.
5. Questions : confusions du modèle cardiaque et limites (1 à 2 min).

## 10. Difficultés rencontrées

- **Premier essai cardiaque avec un seul participant** : 87,96 % au test, mais sur une seule personne, donc peu fiable ; élargissement à plusieurs participants avec séparation par personne.
- **Jeu de données PTT abandonné** : 22 sujets, mesures au doigt, mais marche et course avaient presque le même BPM (88,9 contre 91,7) et la validation plafonnait à 51,9 %.
- **Choix des étiquettes** : abandon des seuils de BPM (étiquette circulaire) au profit de `exercise.json` et `steps.json`.
- **Fichiers `p01`** : ses petits fichiers étaient des copies de ceux de `p05` (identiques). Un test de cohérence (hausse du BPM pendant les séances : +25,5 pour `p05` contre −1,8 pour `p01`) l'a confirmé ; `p01` est exclu.
- **Échantillons de test non étiquetés (accéléromètre)** : trois échantillons « testing » n'avaient pas de vraie classe et n'étaient pas évalués ; supprimés, le test porte maintenant sur 6 échantillons étiquetés.
- **Échantillons de 992 ms au lieu de 10 s** sur le téléphone : le champ « Length » doit être saisi en secondes (10, et non 10000), et la connexion se coupe si le téléphone change d'application.
- **Fenêtre cardiaque qui se vidait** : le MAX30102 coupe parfois ses mesures ; ajout d'une tolérance de 8 s sur la carte.
- **Téléversement ESP32 refusé** (« Unable to verify flash chip connection ») : résolu en baissant la vitesse de téléversement à 115200.
- **Conflit sur la LED** : l'ancien flux Node-RED commandait la même LED ; désactivé pour la démonstration.

## 11. Limites et améliorations

- **Poignet contre doigt** : PMData vient de montres au poignet (Fitbit) ; le MAX30102 mesure au doigt. Les valeurs peuvent différer et le BPM du capteur au repos peut paraître trop élevé, ce qui fait répondre « activité soutenue ». Au repos, le capteur a affiché environ 104 à 108 BPM pendant les essais, sans comparaison avec une mesure manuelle du pouls : c'est une limite connue du prototype, à valider avec des mesures de référence.
- Le niveau de BPM varie d'une personne à l'autre ; un seul participant de test (`p04`) et 4 participants au total.
- Le jeu mesure l'**effort physique**, pas directement la pénibilité au travail : l'effort cardiaque sert d'indicateur.
- Modèle mouvements : test de seulement 6 échantillons, d'une seule personne et enregistrés avec un téléphone.
- Améliorations : plus de participants et de personnes, enregistrement des gestes directement avec le MPU6050, étalonnage du BPM par personne.

## 12. Conformité avec l'énoncé

| Exigence | État |
|---|---|
| Données réelles, source citée (nom, lien, auteurs, licence) | Fait |
| ≥ 3 classes dont une « normale », découpage ~80/20 | Fait (78/22 et 82/18) |
| Chaîne Edge Impulse complète (fenêtre, DSP, classifieur) | Fait pour les deux modèles |
| Précision + matrice de confusion sur le test, explication des confusions | Fait pour les deux modèles |
| ESP32 : Serial Monitor (classe, confiance, ms) | Fait `[captures à ajouter]` |
| MQTT JSON `{"classe","confiance"}` | Cardiaque : fait. Mouvement : la clé du code actuel est `confidence` `[À CORRIGER ou à signaler]` |
| Node-RED : onglet « TinyML », dashboard, alarme sur seuil, LED, acquittement | Fait `[captures à ajouter]` |
| Démonstration de bout en bout | Prête, à répéter |

## 13. Références

- Thambawita V. et al., **PMData: A Sports Logging Dataset**, 11th ACM Multimedia Systems Conference (MMSys '20), 2020. Jeu de données : https://datasets.simula.no/pmdata — dépôt OSF : https://osf.io/vx4bk — publication : https://dl.acm.org/doi/10.1145/3339825.3394926 — licence CC BY 4.0.
- Edge Impulse : https://edgeimpulse.com
- DFRobot, carte FireBeetle ESP32 ; bibliothèque `DFRobot_BloodOxygen_S` (MAX30102) ; Adafruit DHT sensor library ; PubSubClient.
