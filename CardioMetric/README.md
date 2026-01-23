# 🫀 CardioMetric: Statistical Learning for Heart Health

> **A comprehensive statistical learning project analyzing the UCI Heart Disease dataset through advanced preprocessing, exploratory data analysis, and clustering techniques.**

[![R](https://img.shields.io/badge/Made%20with-R-blue?style=for-the-badge&logo=R)](https://www.r-project.org/)
[![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)]()

## 📖 Overview

**CardioMetric** dives deep into the factors contributing to heart disease using the famous datasets from Cleveland, Hungary, Switzerland, and Long Beach VA. Unlike standard analysis projects, this repository places a heavy emphasis on **statistical rigor** during the preprocessing stage—arguably the most critical phase in medical data science.

The goal is to identify patterns, correct data inconsistencies (such as physiological impossibilities in cholesterol readings), and prepare the data for high-level statistical modeling and clustering.

## ⚙️ Key Features & Workflow

### 1. Robust Preprocessing (Feature Engineering)
We don't just clean data; we biologically validate it.
- **Biomedical Imputation:** Handled missing values (`NA`) using the `mice` package (Multivariate Imputation by Chained Equations) specifically for the `restecg` variable.
- **Advanced Outlier Detection:**
  - Applied **3-Sigma Rule** and **Interquartile Range (IQR)** analysis to filter physiological anomalies.
  - Corrected erroneous zero-cholesterol readings by imputing means based on age-group stratification.
  - Filtered hypertensive crises (>180 mmHg) and impossible cholesterol levels (>400 mg/dl) based on clinical thresholds.
- **Encoding & Normalization:** Converted categorical variables (e.g., chest pain type, slope) into factors and normalized numerical features for uniform scale variance.

### 2. Exploratory Data Analysis (EDA)
Visualizing the invisible links between attributes.
- **Demographic Analysis:** Investigated age and gender distributions in relation to Maximum Heart Rate and Angina.
- **Multivariate Correlation:** Generated correlation matrices to identify redundant features.
- **Clinical Deep Dives:**
  - Analyzed the relationship between *Chest Pain Type* and *Blood Pressure*.
  - Visualized the impact of *Exercise-Induced Angina* on heart rate slopes.

### 3. Statistical Learning & Dimensionality Reduction
Uncovering hidden structures in high-dimensional space.
- **Principal Component Analysis (PCA):** Reduced dimensionality (14 variables) to visualize complex patient profiles on 2D biplots, validating the separability of disease clusters and identifying dominant variance contributors.
- **Clustering Algorithms:** Implemented **EM (Expectation-Maximization)** and **PAM (Partition Around Medoids)** to group patients based on physiological similarity.
- **Model Selection:** Utilized **BIC (Bayesian Information Criterion)** to scientifically determine the optimal number of clusters.

## 🛠️ Technologies & Libraries

This project is built entirely in **R Markdown**.

* **Core:** `tidyverse`, `dplyr`, `stringr`
* **Visualization:** `ggplot2`, `GGally`, `factoextra` (PCA/Clustering Viz), `corrplot`
* **Statistical Modeling:** `mice` (Imputation), `cluster`, `mclust`
* **Geospatial:** `leaflet`, `sf`

## 📂 Dataset Information

**Source:** [Heart Disease UCI](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)
* **Creators:** Hungarian Institute of Cardiology, University Hospital Zurich, University Hospital Basel, V.A. Medical Center Long Beach, and Cleveland Clinic Foundation.
* **Attributes:** 14 subsets including `age`, `sex`, `cp` (chest pain), `trestbps` (resting blood pressure), `chol` (cholesterol), and `num` (diagnosis).

## 🚀 Getting Started

1.  **Clone the repo**
    ```bash
    git clone [https://github.com/agustindorado/CardioMetric.git](https://github.com/agustindorado/CardioMetric.git)
    ```
2.  **Install dependencies** in R:
    ```r
    install.packages(c("tidyverse", "mice", "GGally", "factoextra", "mclust", "corrplot"))
    ```
3.  **Run the Notebook**: Open `Statistical Learning applied in Cardiac Health.Rmd` in RStudio or read the HTML file with everything already run.

## 👥 Authority

* **Agustín Dorado Sánchez**