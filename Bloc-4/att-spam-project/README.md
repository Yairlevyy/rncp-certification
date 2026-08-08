# AT&T, Bloc 4 : détection de spam par deep learning

## Consignes (résumé)

Les utilisateurs d'AT&T sont exposés en permanence aux SMS indésirables. Après des années
de signalement manuel, l'entreprise cherche un moyen automatique de détecter les spams,
en se basant uniquement sur le contenu du message.

Livrables attendus : un notebook avec le preprocessing et l'entraînement d'un ou
plusieurs modèles de deep learning pour classer spam ou ham, avec la performance
atteinte clairement énoncée.

## Ce que contient le projet

- notebooks/01_exploration_preprocessing.ipynb : exploration du corpus et préparation du texte
- notebooks/02_modeles_from_scratch.ipynb : modèles entraînés de zéro, embedding et réseaux de neurones
- notebooks/03_transfer_learning.ipynb : modèle pré-entraîné adapté au problème
- notebooks/04_evaluation_comparaison.ipynb : comparaison des modèles sur train et validation
- livrables : le comparatif des modèles, les courbes d'entraînement, la matrice de confusion et le diaporama de soutenance
- data : le corpus de SMS nettoyé
- le dossier figures garde les sorties générées par les notebooks
