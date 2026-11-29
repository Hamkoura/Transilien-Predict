# Transilien Predict

## Présentation du projet

Transilien Predict est un projet de Machine Learning réalisé
dans le cadre du Bachelor 2 Intelligence Artificielle à l'ECE Paris,
durant l'année universitaire 2026-2027.

Le projet vise à analyser les données historiques de ponctualité
des Transiliens en Île-de-France afin d'identifier et de prédire
les périodes présentant les plus faibles taux de ponctualité.

## Problématique

Peut-on prédire les mois durant lesquels les Transiliens
risquent d'être les moins ponctuels, à partir de leur historique
de ponctualité ?

## Objectifs

- Analyser les données historiques de ponctualité.
- Identifier les tendances saisonnières.
- Comparer la ponctualité des différentes lignes.
- Entraîner un modèle de Machine Learning.
- Évaluer les performances du modèle.
- Estimer la ponctualité 2027 et classer les mois, du moins au plus ponctuel, par ligne.

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset

Source : Open Data Île-de-France Mobilités, dataset « Régularité mensuelle Transilien ».

Lien :
https://data.iledefrance.fr/explore/dataset/regularite-mensuelle-transilien/information/

Les données portent sur la régularité mensuelle des lignes
ferroviaires en Île-de-France.

Le projet se concentre sur les lignes Transilien H, J, K,
L, N, P, R et U.

Remarque : le taux mesure la ponctualité des voyageurs,
et non le retard individuel de chaque train.

## Méthodologie

1. Collecte et préparation des données.
2. Analyse exploratoire des données.
3. Visualisation des tendances.
4. Entraînement du modèle de Machine Learning.
5. Évaluation des performances.
6. Prédiction et interprétation des résultats.

## Approche technique

- Type : apprentissage supervisé, régression.
- Algorithme retenu : un seul arbre de décision (DecisionTreeRegressor), de profondeur limitée.
- Entrées : mois de l'année et ligne ferroviaire (encodée).
- Variable cible : taux de ponctualité mensuel.
- Séparation chronologique : entraînement sur le passé, test sur la période la plus récente.
- Métrique : MAE (erreur absolue moyenne, en points de pourcentage).
- Sortie : estimations 2027 et classement des mois par ligne.

## Hors périmètre

Pas d'application web, de deep learning, de données météo
ni de modèle supplémentaire. Aucune variable calculée à partir
du taux cible n'est utilisée comme entrée (pas de fuite de données).

## Structure du dépôt

| Fichier / dossier | Contenu | Responsable |
|-------------------|---------|-------------|
| data/data_clean.csv | Données nettoyées | Omar |
| notebooks/analyse.ipynb | Analyse et graphiques | William |
| notebooks/model.ipynb | Modèle et MAE | Mehdi |
| predictions.csv | Prédictions 2027 | Mehdi |
| notebooks/projet_final.ipynb | Notebook final intégré | Rayan |
| README.md | Documentation | Rayan |

## Installation et exécution

1. Cloner le dépôt :
   `git clone https://github.com/Hamkoura/Transilien-Predict.git`
   
    2. Installer les dépendances : 
     `pip install -r requirements.txt`
   
3. Ouvrir `notebooks/projet_final.ipynb` et exécuter toutes les cellules, dans l'ordre.

## Organisation de l'équipe

| Fichier / dossier | Contenu | Responsable |
|-------------------|---------|-------------|
| data/regularite-mensuelle-transilien(...).csv | Données brutes | Omar |
| data/data_nettoyees.csv | Données nettoyées | Omar |
| notebooks/01-preparation.ipynb | Préparation des données | Omar |
| notebooks/02-analyse.ipynb | Analyse et graphiques | William |
| notebooks/03-modele.ipynb | Modèle et MAE | Mehdi |
| predictions.csv | Prédictions 2027 | Mehdi |
| notebooks/projet_final.ipynb | Notebook final intégré | Rayan |
| requirements.txt | Dépendances Python | Rayan |
| README.md | Documentation | Rayan |

## Organisation des branches Git

- main : version stable du projet.
- preparation-data : préparation des données.
- data-analysis : analyse et visualisation.
- machine-learning : entraînement et prédictions.
- documentation : documentation et intégration.

Une branche par rôle, des commits explicites, et une fusion vers main
coordonnée après vérification.

## Résultats

Cette partie sera complétée après l'entraînement
et l'évaluation du modèle (MAE, classement des mois, prédictions 2027).

## Limites du projet

- Absence de données météorologiques.
- Impossibilité d'anticiper les grèves et les incidents imprévus.
- Dépendance aux tendances historiques.
- Un seul arbre de décision : modèle simple, sensible à la séparation des données.
- Peu de variables explicatives (mois et ligne uniquement).
- Prédictions mensuelles : estimations saisonnières, pas des prévisions d'incidents.
- Les résultats décrivent des corrélations saisonnières, pas des relations de cause à effet.

## Statut du projet

En cours