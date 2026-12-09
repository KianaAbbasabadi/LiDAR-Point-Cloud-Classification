# LiDAR Point Cloud Classification

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python) ![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab) ![GeoAI](https://img.shields.io/badge/GeoAI-Machine%20Learning-238636)

A comparative study of supervised and unsupervised machine learning for urban 3D LiDAR point clouds.

## Explore the notebooks

| Experiment | Source | Run in Colab |
|---|---|---|
| Unsupervised — K-Means & GMM | [Notebook](notebooks/LiDAR_KMeans_GMM.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianaAbbasabadi/LiDAR-Point-Cloud-Classification/blob/main/notebooks/LiDAR_KMeans_GMM.ipynb) |
| Supervised — Random Forest & XGBoost | [Notebook](notebooks/LiDAR_Supervised_RF_XGBoost.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianaAbbasabadi/LiDAR-Point-Cloud-Classification/blob/main/notebooks/LiDAR_Supervised_RF_XGBoost.ipynb) |

## Repository structure

```text
LiDAR-Point-Cloud-Classification/
├── notebooks/
│   ├── LiDAR_KMeans_GMM.ipynb
│   └── LiDAR_Supervised_RF_XGBoost.ipynb
├── results/
│   └── figures/  # Original notebook plots
├── requirements.txt
├── .gitignore
└── README.md
```

## Methodology

```mermaid
flowchart TD
 A[LAS point cloud] --> B[Feature extraction]
 B --> C[Low-level features]
 B --> D[Combined geometric features]
 C --> E[Machine learning]
 D --> E
 E --> F[Random Forest and XGBoost]
 E --> G[K-Means and GMM]
 F --> H[Holdout evaluation]
 G --> I[Clustering evaluation]
```

Three classes: sloped roofs, flat roofs and trees. Ground is not modeled separately. Four low-level features (Z, intensity, return number, number of returns) and six geometric features (normal tilt, planarity, linearity, sphericity, normal dispersion, local Z range) are evaluated. Local geometry uses covariance eigendecomposition over 30 nearest neighbors.

## Experimental visualizations

The following figures are extracted directly from the executed unsupervised notebook (1,423,625 points), without rerunning or altering the plots.

### Spatial clustering maps

![Clustering maps](results/figures/clustering_maps.png)

### Model selection

![K-Means elbow and silhouette](results/figures/kmeans_selection.png)

![GMM BIC and AIC](results/figures/gmm_selection.png)

### Cluster populations

![Cluster histogram](results/figures/cluster_histogram.png)

### Local surface normals

| Low-level features | Combined features |
|---|---|
| ![K-Means low](results/figures/kmeans_low_normals.png) | ![K-Means combined](results/figures/kmeans_combined_normals.png) |
| ![GMM low](results/figures/gmm_low_normals.png) | ![GMM combined](results/figures/gmm_combined_normals.png) |

## Recorded results

| Model | Features | Accuracy | Kappa | Macro F1 |
|---|---|---:|---:|---:|
| Random Forest | Low-level | 98.46% | 0.9758 | 0.9824 |
| XGBoost | Low-level | 98.26% | 0.9728 | 0.9803 |
| Random Forest | Combined | 99.98% | 0.9997 | 0.9998 |
| XGBoost | Combined | 99.99% | 0.9999 | 0.9999 |

| Clustering model | Features | Silhouette | Davies–Bouldin | Calinski–Harabasz |
|---|---|---:|---:|---:|
| K-Means | Low-level | 0.5213 | 0.9133 | 5642.0959 |
| GMM | Low-level | 0.3855 | 1.1610 | 3744.0990 |
| K-Means | Combined | 0.2783 | 1.3297 | 2637.5530 |
| GMM | Combined | 0.2421 | 5.8708 | 1260.2081 |

Unsupervised results are verified against the published executed notebook. Supervised metrics are verified against the supplied executed notebook outputs (not independently rerun). Supervised evaluation uses a stratified 70/30 point-level split; spatial correlation may inflate scores. Independent spatial validation is recommended. Clustering scores are not semantic accuracy.

## Supervised classification — detailed results

The full cloud contains 1,423,625 points. Of these, 48,573 are labeled: 10,535 sloped roof, 22,342 flat roof and 15,696 tree points. The stratified split contains 34,001 training and 14,572 test points.

[Download supervised evaluation metrics (CSV)](results/supervised_metrics.csv).

Combined geometric features improved both models on the held-out points. XGBoost achieved the highest recorded accuracy (99.99%). These results should not be interpreted as independent spatial generalization.

## Supervised classification visualizations

Original plots extracted from the executed Random Forest and XGBoost notebook.

### Spatial classification maps

![Supervised classification maps](results/figures/classification_maps.png)

### Confusion matrices

![Confusion matrices](results/figures/confusion_matrices.png)

### Feature importance

| Model | Low-level features | Combined features |
|---|---|---|
| Random Forest | ![RF low](results/figures/importance_rf_low.png) | ![RF combined](results/figures/importance_rf_combined.png) |
| XGBoost | ![XGB low](results/figures/importance_xgb_low.png) | ![XGB combined](results/figures/importance_xgb_combined.png) |

### Surface normals

| Model | Low-level features | Combined features |
|---|---|---|
| Random Forest | ![RF low normals](results/figures/normals_rf_low.png) | ![RF combined normals](results/figures/normals_rf_combined.png) |
| XGBoost | ![XGB low normals](results/figures/normals_xgb_low.png) | ![XGB combined normals](results/figures/normals_xgb_combined.png) |

![Normal analysis](results/figures/normals_analysis.png)

### Class distribution and points of interest

![Class histogram](results/figures/class_histogram.png)

![POI map](results/figures/poi_map.png)

## Getting started

Install dependencies with `pip install -r requirements.txt`. The notebooks are Colab-oriented; check the input paths in each notebook before running. Required LAS inputs include `Data1.las`, `Slope.las`, `flat.las`, `tree.las`. Raw data is not distributed.

## Author

**Kiana AbbasAbadi**

Research interests: GIS, Remote Sensing, GeoAI and Machine Learning.
