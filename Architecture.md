# Architecture

## Vue d'ensemble
Capteurs → Contrôleur de vol (Raspberry Pi + Pixhawk) → Moteurs, avec liaison radio vers la station au sol.

## Composants
| Composant | Rôle |
|---|---|
| Pixhawk | Stabilisation et contrôle des moteurs |
| Raspberry Pi | Calcul embarqué, évitement d'obstacles |
| GPS | Positionnement |
| Capteur ultrason / lidar | Détection d'obstacles |
| Module radio / Wi-Fi | Télémétrie |

## Schéma
![Architecture](images/architecture.png)