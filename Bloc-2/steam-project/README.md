# Steam, Bloc 2 : analyse exploratoire sur données massives avec Spark

## Consignes (résumé)

Pour Ubisoft, mener une analyse globale du marché du jeu vidéo sur Steam afin de
comprendre les facteurs de popularité et de ventes : analyse macro (éditeurs, notes,
années de sortie, prix, langues, restrictions d'âge), analyse par genres et analyse par
plateformes.

Livrables attendus : un ou plusieurs notebooks PySpark avec des visualisations dans le
dashboarding de Databricks, et la publication des notebooks pour que le jury puisse les
consulter. Le bouton publish n'étant disponible que sur l'offre payante de Databricks,
les notebooks sont fournis en export HTML et le dashboard en PDF, directement dans le
repo.

## Ce que contient le projet

- notebooks : les cinq notebooks PySpark, de l'exploration du JSON brut à l'analyse par plateformes (00 à 04)
- html : les exports HTML des notebooks, lisibles dans un navigateur sans Databricks
- livrables : l'export PDF du dashboard, sa définition (fichier lvdash.json) et un fichier liens.txt qui explique le choix de l'export local
- data : steam_game_output.json, environ 55 000 jeux

## Données non versionnées

Le fichier steam_game_output.json (61 Mo) dépasse la taille recommandée par GitHub. Il
est fourni par JEDHA sur le bucket S3 du cours et exclu du versionnement.
