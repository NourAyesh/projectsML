# projectsML
# Machine Learning Projects

## Overview
This repository contains three practical Machine Learning projects developed using Python and Scikit-learn. The projects demonstrate three main types of machine learning: Classification, Regression, and Clustering.

Each project includes data preparation, model training, experiments, evaluation, and visualizations.

## Projects

### 1. Wine Classification
**Type:** Classification

**Objective:**  
Build a machine learning model that classifies wine samples into three different categories based on their chemical properties.

**Dataset:**
- 178 wine samples.
- 13 chemical features.
- 3 target classes.

**Methods:**
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- StandardScaler

**Best Model:** SVM with RBF kernel (C=1).

**Final Test Results:**
- Accuracy: 97.22%
- Macro Precision: 0.9792
- Macro Recall: 0.9630
- Macro F1-score: 0.9696

### 2. California Housing Value Estimation
**Type:** Regression

**Objective:**  
Develop a model to estimate median housing values across residential areas in California using demographic and geographical features.

**Dataset:**
- 20,640 records.
- 8 input features.
- Target: Median House Value (MedHouseVal).

**Methods:**
- Mean Baseline
- Ridge Regression
- Random Forest Regressor

**Best Model:** Random Forest Regressor with 100 trees and no maximum depth limit.

**Final Test Results:**
- MAE: 0.3428 (approximately $34,283.67)
- RMSE: 0.5235
- R²: 0.8002

### 3. Wholesale Customer Segmentation
**Type:** Clustering

**Objective:**  
Identify groups of wholesale customers based on their annual spending patterns across different product categories. The goal is to support more targeted marketing strategies.

**Dataset:**
- 440 customers.
- 6 spending features:
  - Fresh
  - Milk
  - Grocery
  - Frozen
  - Detergents_Paper
  - Delicassen

**Methods:**
- Log Transformation
- StandardScaler
- K-Means Clustering
- Agglomerative Clustering
- Principal Component Analysis (PCA)

**Best Model:** K-Means with 2 clusters.

**Final Results:**
- Silhouette Score: 0.2903
- Cluster 0: 252 customers (57.3%)
- Cluster 1: 188 customers (42.7%)

The two segments show different spending patterns, which can help the business design more relevant product offers.

## Technologies and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Repository Structure

```text
Machine-Learning-Projects/
│
├── README.md
├── NourAyesh_ML_Projects.ipynb
│
└── data/
    ├── California Housing Dataset — Scikit-learn CSV Expo.zip
    └── wholesale+customers.zip
```

*Note: The Wine dataset is loaded directly from Scikit-learn, so it does not require a separate data file.*

## How to Run

1. Open the Jupyter Notebook using Google Colab.
2. Upload or make the required dataset ZIP files available.
3. Make sure the dataset paths in the notebook match their uploaded locations.
4. Run all notebook cells from top to bottom.
5. Review the experiment results, evaluation metrics, and visualizations.

## Conclusion
These three projects demonstrate how machine learning techniques can solve different practical problems:

- Classification for predicting known categories.
- Regression for estimating numerical values.
- Clustering for discovering hidden patterns and customer groups.

The projects provide practical experience in data preprocessing, model selection, evaluation, and interpreting results for business decision-making.

---

**Author:** Nour Ayesh  
**Date:** November 26, 2026
