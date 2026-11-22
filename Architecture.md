# Architecture

## Vue d'ensemble
![Architecture du drone autonome](images/architecture.png)

Le **Pixhawk** (firmware ArduCopter) assure la stabilisation et le pilotage des moteurs. Le **Raspberry Pi 4**, calculateur embarqué, lit les capteurs d'obstacles, décide des manœuvres d'évitement et envoie des commandes au Pixhawk via le protocole **MAVLink**. La télémétrie est envoyée à la station au sol par radio.

## Composants matériels

| Composant | Référence | Rôle |
|---|---|---|
| Châssis | Quadricoptère F450 | Structure |
| Contrôleur de vol | Pixhawk (ArduCopter) | Stabilisation, modes de vol, missions |
| Calculateur embarqué | Raspberry Pi 4 | Évitement d'obstacles, télémétrie, journalisation |
| GPS + boussole | u-blox NEO-M8N | Positionnement et cap |
| Lidar frontal | TFmini-S | Distance à l'obstacle devant le drone |
| Ultrasons latéraux | 2 × HC-SR04 | Distance aux obstacles à gauche et à droite |
| Liaison radio | Module SiK 433 MHz | Télémétrie vers la station au sol |
| Motorisation | 4 moteurs + ESC 30 A | Propulsion |
| Batterie | LiPo 3S 5000 mAh | Alimentation |
| Radiocommande | 6 voies | Pilotage manuel et arrêt d'urgence |

## Composants logiciels

| Brique | Technologie | Rôle |
|---|---|---|
| Firmware de vol | ArduCopter | Contrôle, modes GUIDED, AUTO, RTL, LAND |
| Dialogue Pixhawk ↔ Pi | MAVLink via pymavlink | Commandes et télémétrie |
| Évitement d'obstacles | Python (module `obstacle.py`) | Décision d'arrêt et de contournement |
| Navigation | Python (module `gps_mission.py`) | Missions par points GPS |
| Télémétrie | Python (module `telemetry.py`) | Envoi des données vers le sol |
| Journalisation | Python (module `logger.py`) | Fichiers CSV de vol |
| Station au sol | QGroundControl | Supervision et planification |
| Simulation | ArduPilot SITL + MAVProxy | Tests sans risque |

## Organisation du dépôt
```text
repo/
├── firmware/     # paramètres ArduCopter (fichiers .param)
├── companion/    # code Python du Raspberry Pi
│   ├── obstacle.py
│   ├── gps_mission.py
│   ├── telemetry.py
│   └── logger.py
├── tests/        # scripts de test et de simulation
└── docs/         # schémas et rapports
```

## Flux de données
1. Les capteurs envoient leurs mesures au Raspberry Pi (UART / GPIO).
2. Le Raspberry Pi applique les règles d'évitement et envoie les commandes MAVLink au Pixhawk.
3. Le Pixhawk pilote les moteurs et renvoie son état (position, altitude, batterie).
4. Le Raspberry Pi transmet la télémétrie à la station au sol et enregistre le vol.

Voir aussi : [Sprints](Sprints) · [Sprint Backlog](Sprint-Backlog) · [Tests](Tests)
