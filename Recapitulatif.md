# Récapitulatif du projet

## Résumé
Réalisation d'un quadricoptère autonome basé sur un Pixhawk (ArduCopter) et un Raspberry Pi 4, capable de voler de façon stable, de détecter et contourner des obstacles, de suivre une mission GPS, de revenir seul à son point de départ et de transmettre sa télémétrie. Projet mené en 2 sprints de 2 semaines par 4 membres.

## Avancement

| Indicateur | Valeur |
|---|---|
| User Stories terminées | 8 / 8 |
| Points livrés | 42 / 42 |
| Tests validés | 8 / 8 |
| Sprints | 2 / 2 |

## Stories par membre

| Membre | Stories | Thème |
|---|---|---|
| Abdelkader Abbes | [US-01](US-01), [US-02](US-02) | Contrôle de vol |
| Kaouther Beghernaout | [US-03](US-03), [US-04](US-04) | Perception et évitement |
| Ziad Mahieddine Adjal | [US-05](US-05), [US-06](US-06) | Navigation |
| Sarah Moulai | [US-07](US-07), [US-08](US-08) | Supervision et données |

## Liens utiles
- [Présentation](Presentation) · [Architecture](Architecture) · [Sprints](Sprints) · [Sprint Backlog](Sprint-Backlog) · [Tests](Tests) · [Veille](Veille)
- Dépôt de code : https://github.com/abdelkaderabbes/tp3-wiki
- Contributions individuelles : [Abdelkader Abbes](Contribution-Abdelkader-Abbes), [Kaouther Beghernaout](Contribution-Kaouther-Beghernaout), [Ziad Mahieddine Adjal](Contribution-Ziad-Mahieddine-Adjal), [Sarah Moulai](Contribution-Sarah-Moulai)

## Difficultés et solutions

| Difficulté | Solution |
|---|---|
| Vol instable au premier essai | Recalibration des capteurs et réduction du gain proportionnel |
| Mesures lidar erratiques au soleil | Filtre médian sur 5 mesures |
| Risque de casse lors des tests | Validation systématique en simulation SITL avant le vol réel |
| Coordination du code à 4 | Une branche par story et relecture croisée avant fusion |

## Perspectives
- Évitement d'obstacles en 3 dimensions.
- Caméra embarquée et reconnaissance d'objets.
- Autonomie accrue (batterie plus grande, atterrissage sur base de recharge).
