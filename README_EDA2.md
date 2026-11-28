# Analyse exploratoire des données (EDA) — Régularité mensuelle du Transilien

> Analyse statistique de la ponctualité des lignes Transilien entre 2013 et 2026, destinée à préparer la modélisation prédictive du projet **`transilien-predict`**.

---

## Sommaire

- [1. Présentation de l’étude](#1-présentation-de-létude)
- [2. Données et périmètre](#2-données-et-périmètre)
- [3. Résultats de l’analyse exploratoire](#3-résultats-de-lanalyse-exploratoire)
  - [3.1. Comparaison entre les lignes](#31-comparaison-entre-les-lignes)
  - [3.2. Évolution annuelle et ruptures historiques](#32-évolution-annuelle-et-ruptures-historiques)
  - [3.3. Saisonnalité mensuelle](#33-saisonnalité-mensuelle)
  - [3.4. Fiabilité par rapport au seuil de 90 %](#34-fiabilité-par-rapport-au-seuil-de-90-)
- [4. Limites méthodologiques](#4-limites-méthodologiques)
- [5. Recommandations pour le Machine Learning](#5-recommandations-pour-le-machine-learning)
- [6. Conclusion](#6-conclusion)

---

## 1. Présentation de l’étude

Cette analyse exploratoire des données (*Exploratory Data Analysis*, ou EDA) étudie l’évolution de la ponctualité des lignes Transilien. Elle vise à :

- comparer les performances des différentes lignes ;
- repérer les évolutions annuelles et les ruptures historiques ;
- identifier les variations saisonnières ;
- mesurer la fréquence à laquelle chaque ligne atteint un objectif de ponctualité de **90 %** ;
- dégager des recommandations pour construire un modèle de prédiction dans le cadre du projet **`transilien-predict`**.

## 2. Données et périmètre

| Élément | Description |
|---|---|
| Source | Portail Open Data Île-de-France |
| Jeu de données | « Régularité mensuelle Transilien » |
| Lignes étudiées | H, J, K, L, N, P, R et U |
| Période | 2013–2026 |
| Fréquence | Mensuelle |
| Indicateur principal | `taux_de_ponctualite` (en %) |

### Définition de l’indicateur

Le `taux_de_ponctualite` mesure la ponctualité **du point de vue des voyageurs** : il représente la part des voyageurs arrivant à destination à l’heure ou avec un retard inférieur à cinq minutes.

Il ne s’agit donc pas d’une mesure du retard brut de chaque train. Les circulations sont pondérées en fonction de leur fréquentation réelle.

> **Attention :** l’année 2026 est partiellement renseignée dans le fichier source. Sa moyenne ne doit pas être comparée directement à celles des années complètes.

## 3. Résultats de l’analyse exploratoire

### 3.1. Comparaison entre les lignes

Sur l’ensemble de la période étudiée, les performances des huit lignes se situent autour d’une moyenne globale de **91,31 %**, avec un écart-type inter-lignes de **2,05 points**. Cette moyenne masque toutefois des différences importantes.

| Indicateur | Résultat |
|---|---:|
| Moyenne globale | **91,31 %** |
| Écart-type inter-lignes | **2,05 points** |
| Meilleure ligne | **H : 94,14 %** |
| Ligne la moins ponctuelle | **R : 87,71 %** |
| Écart entre H et R | **6,43 points** |

- **Ligne H :** elle affiche la meilleure ponctualité moyenne, avec **94,14 %**, et constitue la référence du réseau dans cette analyse.
- **Ligne R :** elle présente la moyenne la plus faible, avec **87,71 %**. Cette performance est notamment associée à la longueur de son parcours et aux conflits de circulation avec d’autres trafics.

### 3.2. Évolution annuelle et ruptures historiques

L’observation des données année par année fait ressortir plusieurs événements et trajectoires spécifiques.

#### Période Covid-19 — 2020

Les mois de **janvier, avril et mai 2020** sont absents du jeu de données, dans le contexte des mouvements sociaux puis du confinement strict.

Sur les mois renseignés, notamment juillet et novembre, les taux de ponctualité atteignent des niveaux particulièrement élevés. Un maximum de **99,41 %** est notamment relevé pour la ligne U en mars 2020.

La baisse de fréquentation pendant cette période a pu réduire les retards liés à l’affluence des voyageurs en gare.

#### Anomalies observées en 2022

L’année 2022 constitue un point de rupture pour certaines lignes :

- **Ligne U :** elle est la seule ligne du réseau à passer sous le seuil de **80 %** sur cette période.
- **Ligne K :** elle amorce une trajectoire décroissante marquée.

> **Précaution méthodologique :** les données de 2026 étant incomplètes, cette année doit être traitée séparément dans les comparaisons annuelles.

### 3.3. Saisonnalité mensuelle

L’agrégation des taux par mois calendaire met en évidence des variations saisonnières.

#### Période la plus favorable : août et septembre

Les taux de ponctualité les plus élevés sont observés pendant les vacances d’été, particulièrement en **août**.

Cette amélioration peut s’expliquer par la baisse de fréquentation du réseau : les congés d’été allègent le trafic, notamment aux heures de pointe, ce qui peut limiter les retenues de portes et fluidifier les échanges en gare.

#### Périodes plus difficiles : printemps et automne-hiver

La ponctualité tend à diminuer :

- **au printemps**, notamment entre mai et juin, période marquée par les grands travaux d’infrastructure et parfois par de fortes chaleurs précoces ;
- **à l’automne et en hiver**, en raison notamment des feuilles mortes sur les rails et de conditions météorologiques dégradées.

### 3.4. Fiabilité par rapport au seuil de 90 %

Pour mesurer la fréquence à laquelle chaque ligne atteint l’objectif de ponctualité, la part des mois présentant un taux supérieur ou égal à **90 %** a été calculée.

| Ligne | Part des mois ≥ 90 % | Niveau de fiabilité | Observation |
|:---:|---:|---|---|
| H | **95,7 %** | Très élevée | Référence du réseau : plus de 19 mois sur 20 sont conformes. |
| U | **90,4 %** | Élevée | Très régulière hors incident majeur, comme en 2022. |
| N | **85,2 %** | Satisfaisante | Conforme plus de 8 mois sur 10. |
| K | **69,1 %** | Intermédiaire | Performances contrastées et dégradation récente. |
| J | **63,0 %** | Intermédiaire | Sous le seuil de 90 % pendant plus d’un tiers des mois. |
| L | **60,5 %** | Intermédiaire | Moyenne correcte, mais forte variabilité mensuelle. |
| P | **56,8 %** | Fragile | À peine plus d’un mois sur deux atteint l’objectif. |
| R | **27,8 %** | Critique | Moins de 3 mois sur 10 atteignent au moins 90 %. |

La ligne H se distingue par une conformité presque constante. À l’inverse, la ligne R présente une difficulté structurelle à atteindre le seuil de 90 %.

## 4. Limites méthodologiques

Cette analyse repose sur un indicateur agrégé à l’échelle mensuelle et par ligne. Plusieurs limites doivent être prises en compte lors de l’interprétation des résultats.

### Pondération par le flux de voyageurs

L’indicateur reflète la ponctualité vécue par les voyageurs et tient compte de la fréquentation des circulations. En conséquence, les retards survenant en heures creuses ou le week-end peuvent avoir un poids plus faible lorsque les trains sont moins fréquentés.

### Agrégation mensuelle et par ligne

Les données agrégées ne permettent pas d’observer :

- les différences de performance entre les branches d’une même ligne ;
- les incidents ponctuels à l’échelle d’une journée ;
- les variations fines à l’échelle d’un train ou d’une circulation.

Ces éléments peuvent masquer certaines situations locales.

## 5. Recommandations pour le Machine Learning

Les recommandations suivantes concernent la préparation des données et la modélisation du projet **`transilien-predict`**.

### 5.1. Encodage de la ligne et choix de la métrique

- Encoder la variable `ligne` à l’aide d’un **`OneHotEncoder`**. Les différences observées entre les lignes indiquent que cette variable possède un pouvoir discriminant important.
- Privilégier la **MAE** (*Mean Absolute Error*) comme métrique d’évaluation de la régression, plutôt que la RMSE, afin de limiter la pénalisation des écarts exceptionnels, par exemple lors de mois marqués par des grèves.

### 5.2. Découpage temporel et gestion des données manquantes

- Effectuer un découpage **chronologique** entre les ensembles d’entraînement et de test (`shuffle=False`), sans mélange aléatoire des observations.
- Éviter toute fuite de données du futur (*data leakage*).
- Construire les variables décalées, comme `lag_1`, `lag_12` et les moyennes glissantes, après avoir réindexé les données sur un calendrier mensuel complet.
- Traiter explicitement les mois manquants de 2020 (**janvier, avril et mai**) afin de ne pas fausser les décalages temporels.

### 5.3. Encodage de la saisonnalité

Transformer le mois en deux variables cycliques :

- `mois_sin` : transformation sinus ;
- `mois_cos` : transformation cosinus.

Cette représentation permet de conserver la continuité entre décembre et janvier, contrairement à un encodage numérique classique du mois.

### 5.4. Classification et déséquilibre des classes

Dans le cas d’une déclinaison en classification binaire, la cible pourrait être définie ainsi :

- classe positive : `taux_de_ponctualite >= 90` ;
- classe négative : `taux_de_ponctualite < 90`.

Dans ce contexte, privilégier le **F1-score** ou le **ROC-AUC** plutôt que l’accuracy seule. Les taux de conformité sont en effet très différents selon les lignes : **95,7 % pour H**, contre **27,8 % pour R**.

## 6. Conclusion

L’analyse met en évidence des écarts durables de ponctualité entre les lignes Transilien, une saisonnalité liée notamment à la fréquentation du réseau, ainsi que des ruptures ponctuelles dans certaines trajectoires annuelles.

La ligne H constitue la référence de l’étude, tandis que la ligne R apparaît comme la plus fragile au regard du seuil de 90 %. Ces différences justifient notamment l’intégration de la variable `ligne` dans les modèles prédictifs.

Pour le projet **`transilien-predict`**, les points de vigilance majeurs sont la chronologie des données, le traitement des mois manquants, l’encodage de la saisonnalité et le choix de métriques adaptées à l’objectif de prédiction.
