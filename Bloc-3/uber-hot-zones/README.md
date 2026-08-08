# Uber, Bloc 3 : identifier les hot zones par apprentissage non supervisé

## Consignes (résumé)

Les utilisateurs annulent leur course au delà de 5 à 7 minutes d'attente. Uber veut donc
recommander aux chauffeurs les zones chaudes des grandes villes à chaque moment de la
journée, à partir des données de prises en charge.

Livrables attendus : une carte des hot zones, décrites au minimum par jour de la semaine,
et la comparaison d'au moins deux algorithmes non supervisés, par exemple KMeans et
DBSCAN.

## Ce que contient le projet

- notebooks/01_uber_hot_zones.ipynb : préparation, KMeans (méthode du coude et silhouette), DBSCAN, cartes
- livrables : la carte interactive des hot zones, le détail par jour en CSV et les figures de sélection des clusters
- outputs : les sorties générées par le notebook
- data : les données brutes Uber et quelques figures intermédiaires

## Données non versionnées

Les fichiers uber-raw-data (environ 270 Mo, d'avril 2014 à juin 2015) viennent du dataset
public Uber Pickups in New York City, publié par FiveThirtyEight. Ils sont exclus du
versionnement.
