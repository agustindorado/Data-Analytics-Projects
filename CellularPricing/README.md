# 📱 CellularPricing: Smartphone Market Prediction

> **A supervised learning project that predicts smartphone pricing tiers by analyzing technical specifications through advanced regression and classification techniques.**

[![R](https://img.shields.io/badge/Made%20with-R-blue?style=for-the-badge&logo=R)](https://www.r-project.org/)
[![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)]()

## 📖 Overview

**CellularPricing** investigates the determinants of smartphone value in the Indian market (converted to Euros). Using a dataset of real-world device specifications, this project applies statistical rigor to clean noisy data, handle missing technical information (like absent front-facing cameras), and build predictive models.

The core objective is to determine if a device's hardware specifications (RAM, Battery, Screen Resolution, etc.) can accurately predict its market price, classifying devices into "Budget" and "Premium" segments while also performing regression analysis for exact price estimation.

## ⚙️ Key Features & Methodology

### 1. Advanced Data Preprocessing
* **Noise Reduction:** Removal of non-predictive high-cardinality string features (Model names).
* **Smart Imputation:** * Handled "0" values in camera sensors not as missing data, but as featureless budget phones.
    * Imputed specific missing camera values for Samsung and Oppo devices based on intra-brand regression ratios (Rear vs. Front camera correlation).
* **Outlier Management:** Applied **3-Sigma** and **IQR** rules to identify hardware anomalies while preserving genuine high-end outliers (e.g., 5000mAh batteries).
* **Normalization:** Min-Max scaling applied to numerical features for uniform model weight distribution.

### 2. Exploratory Data Analysis (EDA)
* **Market Segmentation:** Visualized brand dominance (Samsung, Intex, Micromax) and OS distribution.
* **Feature Correlation:** Analysis of the relationship between *4G LTE* capability and *Price*, revealing the "connectivity tax" on budget devices.
* **Hardware Trends:** Investigated the density distribution of Battery Capacity and the linear relationship between Rear and Front camera megapixel counts.

### 3. Machine Learning Models
* **Classification (Cheap vs. Expensive):**
    * **Logistic Regression:** Baseline probabilistic modeling.
    * **Random Forest & Gradient Boosting (GBM):** Ensemble methods to capture non-linear hardware interactions.
    * **Support Vector Machines (SVM):** For defining high-dimensional decision boundaries.
* **Regression (Price Prediction):**
    * **Lasso & Ridge Regression:** Regularized linear models to prevent overfitting on correlated hardware specs.

## 🛠️ Technologies & Libraries

* **Core:** `tidyverse`, `dplyr`, `reshape2`
* **Visualization:** `ggplot2`, `plotly`, `gridExtra`, `GGally`
* **Modeling:** `caret`, `randomForest`, `gbm`, `xgboost`, `glmnet`, `e1071`
* **Imputation:** `mice`, `VIM`

## 🚀 Getting Started

1.  **Clone the repo**
    ```bash
    git clone [https://github.com/agustindorado/CellularPricing.git](https://github.com/agustindorado/CellularPricing.git)
    ```
2.  **Install dependencies** in R:
    ```r
    install.packages(c("tidyverse", "caret", "randomForest", "gbm", "xgboost", "plotly"))
    ```
3.  **Run the Notebook**: Open `Mobile Phone Market Analysis Prediction.Rmd` in RStudio or download the HTML file with the project already run.

## 👥 Author

* **Agustín Dorado Sánchez**

---
*This project utilizes the NDTV Mobile Phone dataset from Kaggle.*