
# Transilien Predict

## Présentation du projet

Transilien Predict est un projet de Machine Learning réalisé dans le cadre du Bachelor 2 Intelligence Artificielle à l'ECE Paris, durant l'année universitaire 2026-2027.

Utilisant quotidiennement les transports en commun en Île-de-France, nous avons souhaité étudier une problématique qui nous concerne directement : le manque de ponctualité des trains.

Notre projet consiste à exploiter les données historiques de ponctualité des Transiliens afin d'identifier les tendances saisonnières et d'anticiper les périodes les moins ponctuelles à l'aide du Machine Learning.

## Problématique

**Peut-on prédire les mois durant lesquels les Transiliens risquent d'être les moins ponctuels ?**

## Objectifs du projet

- Collecter et exploiter des données publiques réelles.
- Préparer et structurer un dataset exploitable.
- Identifier les tendances historiques et saisonnières.
- Comparer la ponctualité des différentes lignes Transilien.
- Entraîner et évaluer un modèle de Machine Learning.
- Anticiper les périodes présentant les plus faibles taux de ponctualité.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Développement du projet |
| Pandas | Manipulation et traitement des données |
| Matplotlib | Visualisation des données |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Analyse et expérimentation |
| Git | Gestion des versions |
| GitHub | Collaboration et partage du code |

## Source des données

Les données utilisées proviennent du portail Open Data d'Île-de-France Mobilités.

[Consulter le dataset officiel](https://data.iledefrance.fr/explore/dataset/regularite-mensuelle-transilien/information/)

Le dataset contient des informations historiques sur la ponctualité mensuelle des lignes ferroviaires en Île-de-France.

Notre étude se concentre sur les huit lignes Transilien suivantes :

**H, J, K, L, N, P, R et U.**

## Méthodologie

Le projet a été organisé autour de quatre grandes phases.

### 1. Collecte des données — Data Collection

La première étape a consisté à identifier et récupérer un dataset public, fiable et pertinent par rapport à notre problématique.

Le dataset original a été téléchargé au format CSV depuis le portail Open Data d'Île-de-France Mobilités.

Une première inspection des données a permis de comprendre leur structure, les différentes variables disponibles et leur pertinence pour le projet.

### 2. Traitement des données — Data Engineering

Cette phase a consisté à nettoyer, transformer et structurer les données afin de les rendre exploitables pour l'analyse et le Machine Learning.

Les principales opérations réalisées sont :

- Inspection de la structure du dataset.
- Uniformisation des noms de colonnes.
- Vérification des valeurs manquantes et des doublons.
- Filtrage des lignes Transilien.
- Sélection des variables pertinentes.
- Conversion des dates et des taux de ponctualité.
- Vérification de la cohérence des données.
- Création de nouvelles variables temporelles : année, mois et trimestre.
- Organisation chronologique des observations.
- Exportation du dataset nettoyé.

#### Bilan du traitement

| Indicateur | Résultat |
|---|---:|
| Nombre d'observations initial | 2 100 |
| Nombre d'observations final | 1 290 |
| Nombre de lignes Transilien étudiées | 8 |
| Valeurs manquantes après nettoyage | 0 |
| Doublons après nettoyage | 0 |
| Ponctualité moyenne | 91,3 % |

Le dataset final constitue la base commune utilisée pour les phases suivantes du projet.

### 3. Analyse des données — Data Analysis

L'analyse exploratoire des données permet de mieux comprendre le comportement de la ponctualité des Transiliens avant l'entraînement du modèle.

Cette phase s'articule autour de plusieurs axes :

- Étude des statistiques descriptives.
- Analyse de la ponctualité moyenne.
- Comparaison des différentes lignes ferroviaires.
- Identification des tendances mensuelles.
- Recherche de comportements saisonniers.
- Visualisation et interprétation des données.

Les graphiques permettent de rendre les informations plus accessibles et de mieux comprendre les différences de ponctualité selon les lignes et les périodes de l'année.

### 4. Entraînement du modèle — Machine Learning

La dernière phase technique consiste à exploiter les données préparées afin d'entraîner un modèle capable d'estimer le taux de ponctualité mensuel.

Notre problématique correspond à une tâche de régression supervisée, puisque la variable à prédire est une valeur numérique.

Le modèle envisagé est un arbre de décision (Decision Tree Regressor), choisi pour sa simplicité, son interprétabilité et sa capacité à identifier des relations non linéaires.

#### Étapes de modélisation

- Sélection des variables explicatives.
- Définition de la variable cible.
- Préparation des données pour le modèle.
- Séparation des données d'entraînement et de test.
- Entraînement du modèle.
- Évaluation des performances.
- Génération et interprétation des prédictions.

#### Évaluation du modèle

La métrique retenue est la MAE (Mean Absolute Error), qui mesure l'écart absolu moyen entre les valeurs réelles et les valeurs prédites.

Elle permet d'interpréter l'erreur du modèle en points de pourcentage lorsque les taux sont exprimés sur une échelle de 0 à 100.

L'objectif final est d'identifier les périodes durant lesquelles la ponctualité risque d'être la plus faible.

## Organisation du travail

Le projet a été réalisé en équipe de quatre étudiants, avec une répartition des responsabilités selon les différentes étapes du cycle de Machine Learning.

| Membre | Domaine | Responsabilités |
|---|---|---|
| Omar | Data Engineering | Collecte, traitement et validation des données |
| William | Data Analysis | Analyse exploratoire et visualisation |
| Mehdi | Machine Learning | Entraînement et évaluation du modèle |
| Rayan | Intégration et restitution | Interprétation, documentation et présentation |

Chaque membre a travaillé sur une branche Git dédiée afin de faciliter le développement collaboratif.

GitHub a permis de centraliser le travail, de gérer les différentes versions du projet et de faciliter l'intégration des contributions.

## Installation et utilisation

Cloner le dépôt :

    git clone https://github.com/Hamkoura/Transilien-Predict.git

Accéder au dossier du projet :

    cd Transilien-Predict

Installer les bibliothèques nécessaires :

    pip install pandas matplotlib scikit-learn jupyter

Lancer Jupyter Notebook :

    jupyter notebook

Les notebooks doivent être exécutés dans l'ordre des différentes phases du projet : préparation des données, analyse et modélisation.

## Limites du projet

Bien que le Machine Learning permette d'identifier certaines tendances historiques, plusieurs facteurs limitent la précision des prédictions :

- Absence de données météorologiques.
- Impossibilité d'anticiper les grèves.
- Absence d'informations sur les futurs incidents techniques.
- Évolution possible des infrastructures ferroviaires.
- Dépendance aux données historiques.
- Granularité mensuelle des observations.

Le modèle ne cherche donc pas à prédire le retard d'un train précis, mais à estimer des tendances mensuelles de ponctualité.

## Perspectives d'amélioration

Plusieurs pistes pourraient permettre d'approfondir le projet :

- Intégrer des données météorologiques.
- Exploiter les données relatives aux incidents ferroviaires.
- Ajouter des informations sur les périodes de travaux.
- Comparer plusieurs algorithmes de Machine Learning.
- Développer une interface interactive de prédiction.
- Automatiser la récupération et l'actualisation des données.

## Conclusion

Transilien Predict constitue une application concrète du Machine Learning à une problématique du quotidien.

Ce projet nous a permis de mettre en pratique les différentes étapes d'un projet de Data Science, depuis la collecte des données jusqu'à l'entraînement d'un modèle prédictif.

Il nous a également permis de développer nos compétences en programmation Python, en manipulation de données, en analyse statistique, en Machine Learning et en développement collaboratif.

---
