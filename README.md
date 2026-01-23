# 📊 Data Analytics Portfolio

### Welcome to my Statistical Learning Lab.

This repository documents my work in **Data Science and Predictive Modeling**, focusing on the rigorous application of statistical methods to solve real-world problems. 

The philosophy behind these projects is that "clean data beats complex algorithms." Therefore, you will find a strong emphasis not just on the final models, but on the end-to-end workflow: from handling missing biomedical data and detecting outliers to feature engineering and validating assumptions. Whether exploring unlabelled clusters in healthcare or predicting market trends, this portfolio demonstrates the transition from raw observations to actionable insights using **R**.

---

## 📂 Project Index

### 1. [🫀 CardioMetric: Heart Disease Analysis](./CardioMetric)
**Domain:** Healthcare | **Type:** Unsupervised Learning & Clustering
* **The Challenge:** Patient data is often noisy and unlabelled. How do we find hidden risk groups without a target variable?
* **Goal:** Identify natural patterns in physiological markers to detect heart disease risks.
* **Key Tech:** `Mclust` (EM Algorithm), PAM Clustering, Biomedical Imputation (`mice`), Advanced Feature Engineering with **Principal Component Analysis (PCA)**.
* **Highlight:** Biological validation of outliers (e.g., correcting impossible cholesterol readings based on clinical thresholds). In addition to having utilised PCA for **Dimensionality Reduction** to project complex physiological data into interpretable 2D biplots, validating the separation of risk clusters.

### 2. [📱 CellularPricing: Mobile Market Prediction](./CellularPricing)
**Domain:** Tech Market | **Type:** Supervised Learning (Regression & Classification)
* **The Challenge:** Hardware specs are highly correlated. How do we isolate the features that truly drive market value?
* **Goal:** Predict smartphone pricing tiers based on hardware specifications.
* **Key Tech:** Random Forest, Gradient Boosting (GBM), SVM, Lasso/Ridge Regression.
* **Highlight:** Smart imputation of missing camera sensors using intra-brand regression ratios (e.g., predicting front-camera quality based on rear-camera specs).

---

## 🛠️ Global Tech Stack
* **Languages:** R (Markdown/Notebooks)
* **Libraries:** `tidyverse`, `caret`, `ggplot2`, `plotly`, `randomForest`, `mice`

---
*Created by [Agustín Dorado Sánchez](https://github.com/agustindorado)*