# Credit Card Fraud Detection using KNN + PCA

## Overview
This project implements a **Credit Card Fraud Detection** system using the **K-Nearest Neighbors (KNN)** algorithm.  
The dataset contains features that are **pre-transformed using Principal Component Analysis (PCA)** to preserve privacy and reduce feature correlation.
-Dataset -> "https://drive.google.com/file/d/1pj5zH17kpQgRqpXKB-AkGiihMrNGEYc8/view?usp=sharing"

## Key Concepts Used
- Principal Component Analysis (PCA)
- Distance-based classification (KNN)
- Feature scaling and model evaluation

## Why PCA?
- Original transaction features are anonymized using PCA
- PCA removes multicollinearity and produces orthogonal components
- Improves efficiency of distance-based models like KNN
- Transformed features (V1–V28) represent principal components, not original variables

## Model
- Algorithm: K-Nearest Neighbors (KNN)
- Input Features: PCA-transformed components (V1–V28) + Amount
- Target Variable: Class (Fraud / Non-Fraud)

## Evaluation
- Performance evaluated using appropriate metrics for imbalanced data
- Focus on detecting fraudulent transactions with minimal false negatives

## Tech Stack
- Python
- NumPy, Pandas
- Scikit-learn
