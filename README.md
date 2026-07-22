# ⚡ Electricity Demand Forecasting & Predictive Modeling

An end-to-end data mining and predictive modeling project designed to accurately forecast electricity demand using machine learning. Built using the **CRISP-DM** framework and SAS Viya, this project addresses peak-load grid instability and overproduction by modeling complex temporal and environmental variables[: 3].

---

## 📌 Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Methodology](#methodology)
- [Dataset & Variables](#dataset--variables)
- [Model Evaluation & Results](#model-evaluation--results)
- [Contributors](#contributors)
- [License](#license)

---

## 🚀 Overview

Utility companies face significant challenges predicting dynamic electricity consumption patterns. Inaccurate forecasts result in costly fuel burn during low-demand periods or potential grid failures during demand spikes. 

This repository contains the analysis, feature engineering pipeline, and machine learning models developed to segment usage behavior and supply energy providers with actionable, precise forecasting tools.

---

## ✨ Key Features

* **CRISP-DM Execution**: Structured lifecycle spanning business understanding, data cleaning, modeling, and deployment.
* **Feature Importance Analysis**: Identified key drivers of electricity demand (Temperature and Hour of Day).
* **Comprehensive Model Benchmarking**: Trained, tuned, and compared 5 distinct model architectures.
* **Imputation Pipeline**: Handles missing categorical and interval data with minimal information loss.

---

1. **Data Partitioning**: Split into **60% Training**, **30% Validation**, and **10% Test** sets.
2. **Data Imputation**: Applied **Mode/Count Imputation** for categorical variables and **Mean Imputation** for interval variables.
3. **Hyperparameter Tuning**: Automated and manual tuning across tree-based, linear, and kernel methods.

---

## 📊 Dataset & Variables

* **Source**: *Electricity Demand Historical Data* (Synthetic dataset generated via Kaggle).
* **License**: Database Contents License (DBCL v1.0).

### Feature Importance Summary
The top features contributing to electricity demand predictions:

1. **Temperature** (Relative Importance: `1.00`) – Dominant predictor.
2. **Hour** (Relative Importance: `0.57`) – Primary temporal driver.
3. **Month / Day of Week** – Moderate impact (`~0.05`).
4. **Humidity / Day of Year** – Minimal direct impact.

---

## 🏆 Model Evaluation & Results

Models were evaluated using **Root Average Squared Error (RASE)** and **Normalized RASE (NRASE)** relative to the target variable range ($10,288.8$).

| Rank | Model | Configuration Highlights | RASE | NRASE | NRASE (%) | Lead Author |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 🥇 | **Gradient Boosting** | **LightGBM (500 Trees, One-vs-Rest)** | **122.91** | **0.0120** | **1.20%** | Loh Ehung |
| 🥈 | **Ensemble Pipeline** | Combined Multi-Model Architecture | 159.53 | 0.0155 | 1.55% | Team |
| 🥉 | **Decision Tree** | F-Test Criterion, 5 Max Branches | 170.56 | 0.0166 | 1.66% | Loh Ehung |
| 4 | **Linear Regression** | Spline with Adaptive Elastic Net | 222.88 | 0.0217 | 2.17% | Lau Wei Wen |
| 5 | **Support Vector Machine** | Polynomial Kernel (Degree 3), $C=0.5$ | 316.40 | 0.0308 | 3.08% | Lau Wei Wen |

> **Conclusion**: The **LightGBM Gradient Boosting model** achieved the best predictive performance with a **1.20% error rate**, significantly outperforming both single-model alternatives and complex ensemble setups.

---

## 👥 Contributors

* **Loh Ehung** (TP079311) – *Data Science Student, APU*
* **Lau Wei Wen** (TP079439) – *Data Science Student, APU*

* **Lecturer & Supervisor**: Dr. Preethi Subramanian
* **Course Code**: CT119-3-2-DMPM (Data Mining & Predictive Modeling)
* **Institution**: Asia Pacific University of Technology & Innovation (APU)

---

## 📜 License

This project is licensed under the **DBCL v1.0** in accordance with the underlying dataset terms.





