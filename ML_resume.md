# Modélisation Machine Learning — Régularité mensuelle Transilien

## 1. Objectif et périmètre
Dans le cadre du projet **Transilien Predict**, l'objectif de la partie Machine Learning est de modéliser la ponctualité mensuelle des voyageurs sur les 8 lignes Transilien du périmètre (**H, J, K, L, N, P, R et U**) à partir des données nettoyées (`data/data_nettoyees.csv`), puis d'estimer et classer les mois de **2027** du moins ponctuel au plus ponctuel pour chaque ligne[cite: 1, 2].

## 2. Méthodologie mise en œuvre (`notebooks/02-model.ipynb`)
- **Variables d'entrée (`X`) :** le `mois` et la `ligne` ferroviaire encodée en variables binaires (`pd.get_dummies`) afin d'éviter un ordre artificiel entre les lignes[cite: 1, 2].
- **Variable cible (`y`) :** `taux_de_ponctualite` (sans aucune variable dérivée de la cible pour éviter toute fuite de données)[cite: 1, 3].
- **Séparation chronologique :** découpage strictement temporel entre l'historique passé (entraînement) et la période récente de test, sans mélange aléatoire[cite: 1, 2].
- **Modèle retenu :** un seul arbre de décision (`DecisionTreeRegressor(max_depth=4, random_state=42)`) à profondeur limitée afin de capter la structure saisonnière tout en limitant le surapprentissage[cite: 1, 2].

## 3. Évaluation et résultats
- **Métrique d'évaluation :** erreur absolue moyenne (**MAE**), choisie pour sa lisibilité directe en points de pourcentage et sa robustesse face aux anomalies ponctuelles historiques (grèves, période Covid-19 en 2020, rupture de 2022)[cite: 1, 2].
- **Performance obtenue :** MAE de **`X.XX` points** sur la période de test (soit un écart moyen absolu de `X.XX` points de pourcentage entre la prédiction et le taux observé)[cite: 1, 2].
- **Prédictions 2027 (`data/predictions.csv`) :** après réentraînement sur l'ensemble de l'historique disponible, les 12 mois de 2027 ont été prédits et classés du moins ponctuel (rang 1) au plus ponctuel (rang 12) pour chacune des 8 lignes[cite: 1, 2].

## 4. Limites et pistes d'amélioration
- **Variables explicatives limitées :** le modèle ne s'appuie que sur `mois` et `ligne` ; il reproduit une saisonnalité moyenne mais ne peut anticiper ni les incidents d'exploitation, ni les travaux, ni les mouvements sociaux, ni la météo[cite: 1].
- **Effet de discrétisation de l'arbre :** avec `max_depth=4`, certaines lignes ou groupes de mois partagent une même feuille et reçoivent une prédiction identique, ce qui reflète le niveau moyen de la ligne plutôt qu'une variation fine mois par mois.
- **Données historiques :** l'année 2020 comporte des mois manquants et l'année 2026 est partielle dans la source, tandis que le taux mesure une ponctualité pondérée par la fréquentation voyageurs[cite: 1].