# Flood Susceptibility Mapping in Kinshasa

This repository presents a geospatial workflow for flood susceptibility mapping in Kinshasa, Democratic Republic of the Congo. The main analysis is implemented in `Flood_vf.ipynb` and combines environmental raster data, flood occurrence points, machine learning models, spatial validation, map comparison, and zonal prioritization.

## Objectives

- map flood susceptibility at 30 m resolution
- compare the predictive performance of multiple models
- evaluate spatial agreement and divergence between susceptibility maps
- identify high-priority flood-risk zones
- communicate results through maps, tables, and dashboards

## Main Models

The final workflow focuses on three models:

- MaxEnt
- Random Forest
- Boosted Regression Trees (BRT)

## Data

### Inputs

- `points.shp`: flood occurrence points
- raster predictors stored in `resultats/`

### Main predictor variables

- slope
- NDVI
- built-up area
- river proximity
- BSI
- population
- TRI
- TWI
- SPI log
- HAND
- flow accumulation
- elevation

## Workflow

The notebook follows these main steps:

1. load flood occurrence points and raster predictors
2. reproject all raster layers to a common grid (`EPSG:32733`, 30 m)
3. extract raster values at flood points
4. generate pseudo-absence points
5. build the final modelling dataset
6. assess predictor quality using `InGR`, `VIF`, and tolerance
7. perform spatial block cross-validation
8. train MaxEnt, RF, and BRT
9. produce flood susceptibility maps
10. evaluate model performance at optimal thresholds
11. compare maps using correlation, divergence, and spatial agreement
12. compute zonal flood proportions and rank priority areas

## Validation and Performance Assessment

The project includes:

- spatial block cross-validation
- ROC curves and AUC
- accuracy
- precision and recall
- specificity
- F1-score
- PPV and NPV
- TSS-based optimal threshold selection

## Main Outputs

The `outputs/` folder contains:

- susceptibility maps for MaxEnt, RF, and BRT
- ensemble mean maps
- ROC curves
- performance tables
- model comparison figures
- spatial agreement and divergence maps
- zonal flood proportion maps
- priority ranking of 35 zones
- dashboard figures

## Repository Structure

- [`Flood_vf.ipynb`](./Flood_vf.ipynb): main notebook workflow
- [`resultats/`](./resultats/): raster inputs
- [`outputs/`](./outputs/): exported figures, tables, rasters, and summaries
- [`dash_dashboard/`](./dash_dashboard/): interactive Dash dashboard
- [`dashboard_pro_maxent_35_zones.py`](./dashboard_pro_maxent_35_zones.py): static dashboard script

## Example Outputs

### Susceptibility maps

![Susceptibility maps](./outputs/cartes_susceptibilite_modeles.png)

### Model performance summary

![Performance summary](./outputs/figure_publication_performances_modeles.png)

### Dashboard

![Dashboard](./outputs/dashboard_pro_maxent_35_zones.png)

## How to Run

### Notebook workflow

Open and run:

```text
Flood_vf.ipynb
```

### Interactive dashboard

```bash
python dash_dashboard/app.py
```

Then open:

```text
http://127.0.0.1:8050
```

## Main Python Dependencies

- numpy
- pandas
- geopandas
- rasterio
- scipy
- matplotlib
- scikit-learn
- joblib
- shap
- dash
- plotly

Example installation:

```bash
pip install numpy pandas geopandas rasterio scipy matplotlib scikit-learn joblib shap dash plotly openpyxl
```

## Notes

- the maps represent flood susceptibility, not hydraulic simulation outputs
- threshold-dependent metrics may vary with the binarization rule
- SHAP-based interpretation should be compared cautiously across different model architectures

## Authors

- Dav Ebengo M
- Christian Ibolobolo M
