# Imagerie mentale — Conservation des propriétés spatiales

Projet expérimental collectif · L3 MIASHS, parcours psychologie cognitive · Décembre 2026

## Question de recherche

Les représentations mentales conservent-elles les distances entre les lieux d'un environnement mémorisé ? L’étude s’inspire de Kosslyn et al. (1978). L’hypothèse était que les temps de réponse augmenteraient avec la distance séparant les lieux.

## Protocole et préparation des données

- 28 participants ont mémorisé une carte composée de sept lieux.
- Tâche informatisée de jugement de trajets possibles ou impossibles avec OpenSesame.
- 84 essais par participant, dont 42 trajets possibles et 42 impossibles.
- Préparation sous Excel des 1 176 essais possibles : exclusion des temps de réponse supérieurs à 9 000 ms, puis filtrage au-delà de deux écarts-types de la moyenne individuelle.
- 1 090 observations conservées après filtrage.

## Analyse statistique (R)

| Analyse | Résultat |
| --- | --- |
| Corrélation de Pearson sur les 21 distances | r = 0,15 ; p = 0,519 |
| Modèle linéaire mixte avec intercept aléatoire par participant | β = 8,01 ms/cm ; p = 0,306 |

## Conclusion

La relation observée est positive, mais aucune des deux analyses ne montre d'effet statistiquement significatif de la distance sur le temps de réponse. L'hypothèse initiale n'est donc pas confirmée. Une limite possible du protocole est la stratégie de reconnaissance du lieu cible, qui peut éviter un déplacement mental.

## Compétences mobilisées

OpenSesame · Excel · R · Prétraitement des données · Corrélation de Pearson · Modélisation linéaire mixte (lme4, lmerTest) · Interprétation et rédaction scientifique

## Référence

Kosslyn, S. M., Ball, T. M., & Reiser, B. J. (1978). Visual images preserve metric spatial information: Evidence from studies of image scanning. *Journal of Experimental Psychology: Human Perception and Performance, 4*(1), 47–60.

Cette synthèse présente les résultats agrégés du projet collectif. Les fichiers de consentement et données individuelles ne sont pas publiés.
