# Kayak, Bloc 1 : construction et alimentation d'une infrastructure de gestion de données

## Consignes (résumé)

L'équipe marketing de Kayak veut une application qui recommande des destinations et des
hôtels à partir de données réelles de météo et d'hôtellerie. Aucune donnée n'existe au
départ : il faut collecter les informations sur les destinations, récupérer la météo de
chacune, scraper les hôtels, stocker le tout dans un data lake puis alimenter un data
warehouse via un ETL.

Livrables attendus : un CSV enrichi (météo et hôtels par ville française) dans un bucket
S3, une base SQL exposant les mêmes données nettoyées, et deux cartes, le top 5 des
destinations et le top 20 des hôtels.

## Ce que contient le projet

- notebooks/01_gps_meteo.ipynb : coordonnées GPS des 35 villes (Nominatim), météo à 5 jours (OpenWeather), score de belle météo et première carte
- notebooks/02_scraping_booking.ipynb : scraping de 876 hôtels sur Booking avec Playwright
- notebooks/03_datalake_etl.ipynb : envoi vers S3, ETL vers PostgreSQL sur RDS, cartes finales lues depuis la base
- data : cities_weather.csv (35 villes) et cities_hotels.csv (876 hôtels)
- livrables : les deux cartes en PNG et en HTML interactif, et le diaporama de soutenance
- le dossier maps garde les cartes générées par les notebooks

L'infrastructure AWS (bucket S3 kayak-yair-datalake-2026 et base RDS) est en dehors du
repo. Les clés d'accès (OpenWeather, AWS, base de données) sont dans un fichier .env non
versionné.
