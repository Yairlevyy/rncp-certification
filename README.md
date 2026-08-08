# Certification JEDHA, CDSD (RNCP35288, niveau 6)

Projets réalisés pour la certification Concepteur Développeur en Science des Données.
Chaque bloc de compétences a son dossier, tous les projets suivent la même organisation,
et pour chaque bloc un projet est présenté à l'oral avec un diaporama.

Candidat : Yair Levy

## Les blocs

- Bloc 1, infrastructure de gestion de données : Kayak (présenté à l'oral)
- Bloc 2, analyse exploratoire, descriptive et inférentielle : Speed Dating (présenté) et Steam
- Bloc 3, analyse prédictive de données structurées : Walmart (présenté), Conversion Rate et Uber Hot Zones
- Bloc 4, analyse prédictive de données non structurées : AT&T Spam Detector (présenté)
- Bloc 5, industrialisation et automatisation : GetAround (présenté), voir https://github.com/Yairlevyy/getaround-project
- Bloc 6, direction de projets data : estimateur d'empreinte carbone par SIREN (présenté), voir https://github.com/Yairlevyy/estimateur-carbone-siren

Les projets des blocs 5 et 6 ont chacun leur propre repo GitHub car leurs déploiements y
sont rattachés. Leur dossier ici contient un README de renvoi avec les liens.

## Organisation d'un projet

```
Bloc-X/nom-du-projet/
├── README.md        consignes résumées, contenu du projet, liens
├── notebooks/       notebooks numérotés dans l'ordre
├── data/            données du projet
└── livrables/       ce que le jury doit voir : diaporama, résultats, liens
```

## Dépôt sur la plateforme

Le dossier depot-plateforme contient, pour chaque bloc, le fichier texte avec le lien
GitHub à déposer sur la plateforme JEDHA.

## Données non versionnées

Certains fichiers sources dépassent les limites de GitHub et ne sont pas versionnés,
notamment les données Steam (61 Mo) et les données brutes Uber (environ 270 Mo). Le
README de chaque projet indique comment les retrouver.
