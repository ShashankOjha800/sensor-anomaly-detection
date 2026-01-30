# Sensor-Based Anomaly Detection

## Overview
This project predicts anomalies from multivariate sensor data using
machine learning techniques. It was developed as part of a
Kaggle-hosted competition.

## Problem Statement
Given sensor readings over time, classify whether each observation
represents an anomaly or normal behavior.

## Approach
- Exploratory Data Analysis (EDA)
- Feature engineering (rolling statistics, drift, volatility)
- Handling class imbalance
- Models used:
  - Logistic Regression
  - Random Forest
  - XGBoost
- Hyperparameter tuning & threshold optimization
- Evaluation using Accuracy and F1-score

## Results
XGBoost achieved the best balance between accuracy and anomaly F1-score
after threshold optimization.

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn

## Data Disclaimer
The dataset is not included in this repository due to Kaggle's data
usage rules. The code focuses on methodology and modeling.
