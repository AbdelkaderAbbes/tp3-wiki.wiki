# Tests et validations

<!-- IMPORTANT : les valeurs ci-dessous sont des exemples réalistes. Remplacez-les par vos mesures réelles et ajoutez vos captures dans images/ avant de présenter. -->

Chaque test est relié à sa User Story. Méthode : validation en **simulation (ArduPilot SITL)**, puis en **vol réel** quand la simulation est concluante.

## Tableau de synthèse

| Test | Story | Environnement | Résultat |
|---|---|---|---|
| [Test US-01](#test-us-01) | [US-01](US-01) | Simulation + réel | Validé |
| [Test US-02](#test-us-02) | [US-02](US-02) | Simulation + réel | Validé |
| [Test US-03](#test-us-03) | [US-03](US-03) | Banc + réel | Validé |
| [Test US-04](#test-us-04) | [US-04](US-04) | Simulation + réel | Validé |
| [Test US-05](#test-us-05) | [US-05](US-05) | Simulation + réel | Validé |
| [Test US-06](#test-us-06) | [US-06](US-06) | Simulation | Validé |
| [Test US-07](#test-us-07) | [US-07](US-07) | Réel | Validé |
| [Test US-08](#test-us-08) | [US-08](US-08) | Réel | Validé |

---

## Test US-01
**Story :** [US-01](US-01)
**Scénario :** décollage automatique à 1,5 m, maintien 30 s.
**Résultat attendu :** dérive inférieure à 30 cm, variation d'altitude inférieure à 15 cm.
**Résultat obtenu :** dérive max 18 cm, variation d'altitude max 9 cm.
**Statut :** Validé

![Altitude pendant le vol stationnaire](images/test-us-01-altitude.png)

## Test US-02
**Story :** [US-02](US-02)
**Scénario :** batterie simulée à 19 %, observation du mode et de la descente.
**Résultat attendu :** passage en LAND, vitesse de descente inférieure à 0,5 m/s au sol, désarmement automatique.
**Résultat obtenu :** passage en LAND immédiat, vitesse finale 0,3 m/s, désarmement 2 s après le contact.
**Statut :** Validé

![Descente en mode LAND](images/test-us-02-descente.png)

## Test US-03
**Story :** [US-03](US-03)
**Scénario :** panneau placé à 3 m devant le drone, approche à 1 m/s.
**Résultat attendu :** arrêt à plus de 1,5 m, aucune fausse alerte en vol libre.
**Résultat obtenu :** arrêt à 1,7 m, zéro fausse alerte sur 5 minutes. Au soleil direct, deux mesures aberrantes, filtrées par le filtre médian.
**Statut :** Validé

![Distance mesurée par le lidar](images/test-us-03-lidar.png)

## Test US-04
**Story :** [US-04](US-04)
**Scénario :** obstacle placé sur la trajectoire, côté droit dégagé puis cas des deux côtés bloqués.
**Résultat attendu :** contournement avec plus de 1 m de marge, reprise de trajectoire, arrêt si les deux côtés sont bloqués.
**Résultat obtenu :** contournement par la gauche avec 1,4 m de marge, trajectoire reprise, arrêt correct quand les deux côtés sont bloqués.
**Statut :** Validé

![Trajectoire d'évitement](images/test-us-04-trajectoire.png)

## Test US-05
**Story :** [US-05](US-05)
**Scénario :** mission de 3 points à 10 m d'altitude.
**Résultat attendu :** arrivée à moins de 3 m de chaque point.
**Résultat obtenu :** écarts de 1,2 m, 1,8 m et 2,1 m.
**Statut :** Validé

![Trajectoire GPS de la mission](images/test-us-05-mission.png)

## Test US-06
**Story :** [US-06](US-06)
**Scénario :** coupure de la radiocommande en cours de mission (simulation).
**Résultat attendu :** RTL après 3 s, montée à 15 m, retour à moins de 3 m du départ.
**Résultat obtenu :** RTL déclenché après 3 s, atterrissage à 1,6 m du point de départ.
**Statut :** Validé

![Trajectoire de retour](images/test-us-06-rtl.png)

## Test US-07
**Story :** [US-07](US-07)
**Scénario :** vol avec supervision sous QGroundControl, éloignement progressif.
**Résultat attendu :** rafraîchissement d'au moins 2 Hz, alerte batterie sous 30 %, portée supérieure à 300 m.
**Résultat obtenu :** rafraîchissement 4 Hz, alerte affichée à 30 %, liaison stable jusqu'à 420 m.
**Statut :** Validé

![Tableau de bord QGroundControl](images/test-us-07-qgc.png)

## Test US-08
**Story :** [US-08](US-08)
**Scénario :** deux vols consécutifs, vérification des fichiers produits.
**Résultat attendu :** un fichier CSV par vol, 5 Hz, toutes les colonnes présentes.
**Résultat obtenu :** deux fichiers horodatés, 5 Hz, colonnes complètes, lisibles dans un tableur.
**Statut :** Validé

![Courbes tracées depuis le journal de vol](images/test-us-08-courbes.png)

---

## Performances globales

| Indicateur | Objectif | Mesuré |
|---|---|---|
| Dérive en vol stationnaire | < 30 cm | 18 cm |
| Distance d'arrêt devant obstacle | > 1,5 m | 1,7 m |
| Marge latérale d'évitement | > 1 m | 1,4 m |
| Précision d'arrivée GPS | < 3 m | 2,1 m (max) |
| Rafraîchissement télémétrie | ≥ 2 Hz | 4 Hz |
| Portée radio | > 300 m | 420 m |

![Graphique de performance global](images/performances.png)

[Retour au Sprint Backlog](Sprint-Backlog)
