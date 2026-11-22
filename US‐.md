# US-03 : Détection d'obstacle frontal

**Statut :** Terminé
**Responsable :** Kaouther Beghernaout
**Sprint :** 1
**Priorité :** Haute
**Estimation :** 5 points

## Récit
**En tant que** pilote, **je veux** que le drone détecte un obstacle devant lui et s'arrête, **afin d'** éviter une collision.

## Critères d'acceptation
- [x] Lecture du lidar TFmini-S à 20 Hz minimum
- [x] Arrêt du drone quand un obstacle est à moins de 1,5 m
- [x] Aucune fausse alerte en vol libre sur 5 minutes
- [x] Filtrage des mesures aberrantes

## Tâches techniques
- [x] Lecture série du lidar sur le Raspberry Pi
- [x] Filtre médian sur 5 mesures
- [x] Commande d'arrêt (vitesse nulle en mode GUIDED)

## Commits associés
- [Lecture du lidar](https://github.com/USER/REPO/commit/SHA-US03-A)
- [Filtre médian](https://github.com/USER/REPO/commit/SHA-US03-B)
- [Arrêt sur obstacle](https://github.com/USER/REPO/commit/SHA-US03-C)

## Test associé
[Test US-03](Tests#test-us-03)

[Retour au Sprint Backlog](Sprint-Backlog)
