# Veille technologique

| Sujet | Source | Intérêt pour le projet |
|---|---|---|
| Firmware ArduPilot / ArduCopter (modes de vol, failsafes) | https://ardupilot.org/copter/ | Base de [US-01](US-01), [US-02](US-02), [US-06](US-06) |
| Simulation logicielle SITL | https://ardupilot.org/dev/ | Tests sans risque avant le vol réel |
| Protocole MAVLink | https://mavlink.io | Dialogue Raspberry Pi ↔ Pixhawk, [US-07](US-07) |
| Bibliothèque pymavlink | https://github.com/ArduPilot/pymavlink | Scripts Python de commande et de télémétrie |
| Station au sol QGroundControl | https://qgroundcontrol.com | Supervision et missions, [US-05](US-05), [US-07](US-07) |
| Évitement d'obstacles avec capteurs de distance | Documentation ArduPilot, section Object Avoidance | Choix du lidar et des seuils, [US-03](US-03), [US-04](US-04) |

## Points retenus
- Les failsafes d'ArduCopter (batterie, radio) évitent de réécrire une logique de sécurité à la main.
- Le mode GUIDED permet de commander la vitesse depuis le Raspberry Pi, utile pour l'arrêt et l'évitement.
- Les tests en SITL réduisent fortement le risque de casse lors des premiers vols.

## Pistes d'amélioration
- Remplacer les ultrasons par un second lidar ou une caméra de profondeur.
- Ajouter la cartographie de l'environnement et un évitement 3D.

Retour : [Accueil](Home)
