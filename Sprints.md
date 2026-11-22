# Sprints

| Sprint | Durée | Objectif | Stories | Points | Résultat |
|---|---|---|---|---|---|
| Sprint 1 | 2 semaines | Vol stable et perception des obstacles | [US-01](US-01), [US-02](US-02), [US-03](US-03), [US-04](US-04) | 21 | Terminé |
| Sprint 2 | 2 semaines | Navigation, télémétrie et journalisation | [US-05](US-05), [US-06](US-06), [US-07](US-07), [US-08](US-08) | 21 | Terminé |

## Sprint 1 : Vol stable et obstacles
**Objectif :** obtenir un drone qui décolle, se stabilise, atterrit et évite un obstacle simple.

**Cérémonies :**
- Planification : choix des stories et estimation en points.
- Point hebdomadaire : avancement, blocages.
- Revue : démonstration en simulation puis en vol.
- Rétrospective : points à améliorer.

**Bilan :**
- Réglage PID plus long que prévu (US-01).
- Le lidar fonctionne bien en intérieur, mais se dégrade au soleil direct (voir [Test US-03](Tests#test-us-03)).

## Sprint 2 : Navigation et supervision
**Objectif :** réaliser une mission GPS complète avec retour automatique et suivi au sol.

**Bilan :**
- Mission de 3 points validée en simulation, puis en réel.
- Télémétrie et journal de vol opérationnels.

Détail des stories : [Sprint Backlog](Sprint-Backlog)
