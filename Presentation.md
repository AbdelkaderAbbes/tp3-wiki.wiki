# Présentation

## Contexte
Les drones autonomes sont utilisés pour l'inspection, la surveillance et la cartographie. Ce projet vise à réaliser un prototype de quadricoptère autonome basé sur des composants accessibles (Pixhawk, Raspberry Pi, capteurs bas coût), afin de maîtriser toute la chaîne : contrôle de vol, perception, navigation et supervision.

## Objectifs
1. Stabiliser le vol (décollage, vol stationnaire, atterrissage).
2. Détecter les obstacles et les éviter automatiquement.
3. Suivre un parcours défini par des points GPS et revenir au point de départ.
4. Transmettre la télémétrie en temps réel et enregistrer chaque vol.

## Équipe

| Membre | Rôle | User Stories |
|---|---|---|
| Kaouther Beghernaout  | Chef de projet / Product Owner, contrôle de vol | [US-01](US-01), [US-02](US-02) |
| Abdelkader Abbes | Capteurs et évitement d'obstacles | [US-03](US-03), [US-04](US-04) |
| Ziad Mahieddine Adjal | Navigation GPS et missions | [US-05](US-05), [US-06](US-06) |
| Sarah Moulai | Télémétrie, journalisation, tests, documentation | [US-07](US-07), [US-08](US-08) |

## Méthode de travail
- **Scrum simplifié :** 2 sprints de 2 semaines, un point d'équipe par semaine.
- **Backlog :** chaque fonctionnalité est une User Story dans ce wiki ([modèle](Template-User-Story)), reliée à ses commits et à son test.
- **Code :** dépôt GitHub, une branche par User Story, fusion après relecture par un autre membre.
- **Tests :** d'abord en simulation (ArduPilot SITL), puis en vol réel avec filet de sécurité.
- **Traçabilité :** historique du wiki et des commits pour chaque contribution.

## Contraintes
- Sécurité : tests de vol en zone dégagée, hélices retirées pour les tests au sol, interrupteur d'arrêt d'urgence sur la radiocommande.
- Budget limité : composants bas coût.
- Durée : 4 semaines.
