# Modélisation de la susceptibilité aux inondations à Kinshasa

Ce projet présente un workflow complet de modélisation spatiale de la susceptibilité aux inondations à Kinshasa à partir de points d’occurrence et de variables environnementales raster.  
L’analyse est implémentée principalement dans le notebook `Flood_vf.ipynb` et combine :

- préparation et harmonisation spatiale des données
- génération de pseudo-absences
- sélection et diagnostic des variables explicatives
- validation croisée spatiale par blocs
- modélisation avec `MaxEnt`, `Random Forest` et `BRT`
- production de cartes de susceptibilité
- comparaison spatiale entre modèles
- analyse zonale et priorisation des zones à risque

## Objectif

L’objectif est de produire des cartes de susceptibilité aux inondations à haute résolution spatiale, d’évaluer la performance de plusieurs modèles prédictifs, puis d’identifier les zones prioritaires à l’échelle administrative.

## Zone d’étude

- Ville de Kinshasa, République Démocratique du Congo
- Système de coordonnées de travail : `EPSG:32733`
- Résolution cible : `30 m`

## Données utilisées

### Données d’entrée

- `points.shp` : inventaire des points de présence d’inondation
- rasters explicatifs stockés dans `resultats/`

### Variables explicatives retenues dans le notebook

- `slope`
- `NDVI`
- `Built_ap`
- `River_proximity`
- `BSI`
- `Pop`
- `TRI`
- `TWI`
- `SPI_log`
- `HAND`
- `Flowaccum`
- `Elevation`

Le notebook inclut également une étape de filtrage des variables pour exclure les prédicteurs problématiques, notamment en lien avec la multicolinéarité.

## Méthodologie

Le workflow implémenté dans `Flood_vf.ipynb` suit les étapes suivantes :

### 1. Prétraitement spatial

- chargement des points de présence
- définition d’une grille cible commune
- reprojection et resampling des rasters explicatifs
- construction du stack raster

### 2. Génération du jeu de données

- extraction des valeurs raster aux points de présence
- génération de pseudo-absences
- concaténation des présences et absences
- nettoyage des valeurs manquantes et infinies

### 3. Diagnostic des variables

Le notebook comprend :

- un calcul du `VIF` et de la tolérance
- un calcul du `InGR` (Information Gain Ratio)
- des graphiques comparatifs et radars pour l’analyse des variables

### 4. Validation croisée spatiale

Une validation croisée par blocs spatiaux est implémentée afin de limiter l’autocorrélation spatiale entre données d’entraînement et de test.

Cette étape comprend :

- création de blocs spatiaux à partir des coordonnées `x` et `y`
- affectation des observations aux folds spatiaux
- utilisation de `StratifiedGroupKFold` ou `GroupKFold` selon la disponibilité

### 5. Modélisation

Trois modèles principaux sont entraînés :

- `MaxEnt` via une régression logistique standardisée
- `Random Forest`
- `Boosted Regression Trees (BRT)`

Chaque modèle produit :

- des prédictions out-of-fold
- un modèle final ajusté sur l’ensemble des données
- une carte raster finale de probabilité

### 6. Évaluation des performances

L’évaluation combine :

- `AUC`
- `Accuracy`
- `Precision`
- `Recall`
- `Specificity`
- `F1-score`
- `PPV`
- `NPV`
- `TSS`

Les seuils optimaux sont déterminés par maximisation du `TSS`.

### 7. Comparaison spatiale des cartes

Le notebook inclut des comparaisons entre cartes de susceptibilité :

- corrélation entre rasters
- divergence entre modèles
- différences absolues entre cartes
- accord spatial entre modèles
- accord total des trois modèles
- analyse de sensibilité des métriques d’accord au seuil de binarisation

### 8. Interprétation des modèles

L’interprétation repose notamment sur :

- les importances internes des variables
- les figures `SHAP` par modèle

Les figures SHAP sont interprétées avec prudence compte tenu des différences d’architecture entre modèles.

### 9. Analyse zonale

Les cartes finales sont croisées avec les zones administratives afin de calculer :

- la proportion d’inondation par zone
- la surface inondée par zone
- le score de priorité
- les zones critiques
- la courbe de Pareto

## Structure du projet

Organisation principale du dépôt :

- [`resultats/`](./resultats/) : rasters explicatifs d’entrée
- [`outputs/`](./outputs/) : exports du notebook, cartes, tableaux et figures
- [`dash_dashboard/`](./dash_dashboard/) : dashboard interactif Dash
- [`python_dashboard/`](./python_dashboard/) : version HTML/dashboard complémentaire
- [`dashboard_pro_maxent_35_zones.py`](./dashboard_pro_maxent_35_zones.py) : script de dashboard statique
- [`modele_4_modeles_jupyter.py`](./modele_4_modeles_jupyter.py) : script Python d’un workflow connexe

Le cœur analytique correspondant à la version finale du projet est porté par le notebook :

- `Flood_vf.ipynb`

## Principales sorties produites

Le dossier [`outputs/`](./outputs/) contient notamment :

### Cartes et rasters

- cartes de susceptibilité `MaxEnt`, `RF` et `BRT`
- carte moyenne d’ensemble
- carte de divergence entre modèles
- carte d’accord total entre modèles
- cartes par zone

### Résultats de performance

- tableaux synthétiques de performances au seuil optimal
- figures publication des performances
- courbes ROC comparatives

### Comparaison spatiale

- corrélations raster
- accords spatiaux pairwise
- accords totaux des trois modèles
- analyses de sensibilité aux seuils
- heatmaps des métriques d’accord

### Analyse territoriale

- proportion d’inondation par zone
- score de priorité des 35 zones
- figures Pareto
- cartes de priorisation

## Exemples de figures

### Cartes de susceptibilité

![Cartes de susceptibilité](./outputs/cartes_susceptibilite_modeles.png)

### Figure de performance des modèles

![Performance des modèles](./outputs/figure_publication_performances_modeles.png)

### Dashboard synthétique

![Dashboard](./outputs/dashboard_pro_maxent_35_zones.png)

## Exécution du projet

### Option 1 : Notebook Jupyter

Le flux principal est conçu pour être exécuté dans :

```text
Flood_vf.ipynb
```

Ouvrir le notebook dans Jupyter Lab ou Jupyter Notebook, puis exécuter les cellules dans l’ordre.

### Option 2 : Dashboard Dash

L’application interactive peut être lancée avec :

```bash
python dash_dashboard/app.py
```

Puis ouvrir dans le navigateur :

```text
http://127.0.0.1:8050
```

## Dépendances principales

Le projet utilise principalement :

- `numpy`
- `pandas`
- `geopandas`
- `rasterio`
- `scipy`
- `matplotlib`
- `scikit-learn`
- `joblib`
- `shap`
- `dash`
- `plotly`
- `openpyxl`

Installation type :

```bash
pip install numpy pandas geopandas rasterio scipy matplotlib scikit-learn joblib shap dash plotly openpyxl
```

## Points forts du projet

- workflow spatial complet depuis les données brutes jusqu’à la priorisation des zones
- validation croisée spatiale intégrée
- comparaison multi-modèles
- évaluation au seuil optimal
- analyse de sensibilité au seuil
- articulation entre analyse raster et analyse zonale
- sortie sous forme de figures, tableaux, rasters et dashboard interactif

## Limites et précautions d’interprétation

- les cartes représentent une susceptibilité modélisée et non une simulation hydraulique
- les métriques dépendantes du seuil varient selon la règle de binarisation choisie
- les importances internes des variables sont à privilégier pour une interprétation intra-modèle
- les résultats SHAP doivent être interprétés avec prudence entre architectures différentes

## Auteur

Christian

## Remarque

Ce dépôt contient à la fois :

- des résultats finaux
- des exports intermédiaires
- des scripts de travail
- des dashboards et prototypes

Pour une lecture rapide du projet, commencer par :

1. `Flood_vf.ipynb`
2. le dossier `outputs/`
3. le dossier `dash_dashboard/`
