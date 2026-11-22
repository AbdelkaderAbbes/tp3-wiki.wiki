# Note de contribution : Kaouther Beghernaout

## Rôle dans le projet
Responsable de la perception : capteurs d'obstacles et algorithme d'évitement.

## Réalisations
- **User Stories :** [US-03](US-03), [US-04](US-04)
- **Commits principaux :** [Lecture du lidar](https://github.com/USER/REPO/commit/SHA-US03-A), [Filtre médian](https://github.com/USER/REPO/commit/SHA-US03-B), [Algorithme de contournement](https://github.com/USER/REPO/commit/SHA-US04-B)
- **Pages du wiki rédigées :** Architecture, US-03, US-04, partie capteurs de la page Tests

## Difficultés rencontrées
Les mesures du lidar étaient perturbées par le soleil direct. Il a fallu ajouter un filtre médian et définir des seuils robustes. Le cas où les deux côtés sont bloqués a demandé une logique d'arrêt dédiée.

## Compétences acquises
Lecture de capteurs en série et GPIO, filtrage de signal, algorithmes d'évitement, tests en simulation SITL.

## Temps investi
Environ 40 heures sur les 4 semaines du projet.

## Traçabilité
Mes contributions sont visibles dans l'historique des pages du wiki et dans les commits du dépôt (`git log --author="Kaouther Beghernaout"`).

Retour : [Récapitulatif](Recapitulatif)
