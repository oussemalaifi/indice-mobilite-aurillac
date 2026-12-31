# Indice de mobilité, Aurillac

Un score sur 100 qui résume les conditions de déplacement à Aurillac, calculé dans le navigateur à partir d'API ouvertes.

> Projet étudiant, sans lien avec la Ville d'Aurillac.

## Calcul du score

| Composante | Points | Source |
|---|---|---|
| Météo | 30 | Open-Meteo |
| Qualité de l'air | 25 | Open-Meteo Air Quality |
| Transports publics | 20 | Arrêts de bus, OpenStreetMap (Overpass) |
| Vélo | 15 | Aménagements cyclables, OpenStreetMap |
| Trafic | 10 | Estimé selon l'heure de la journée |

## Limites

- Le trafic est une hypothèse horaire, sans mesure réelle
- Si l'API de qualité de l'air ou Overpass ne répond pas, des valeurs par défaut prennent le relais
- Les pondérations sont un choix de conception et n'ont pas été validées

## Lancer le projet

Ouvrir `indice.html` dans un navigateur, avec une connexion internet.

**Stack** : JavaScript, API REST, HTML/CSS
