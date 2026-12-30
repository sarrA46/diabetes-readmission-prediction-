# Diabetes Readmission Prediction

## Overview

This project aims to predict hospital readmission within 30 days among diabetic patients using Machine Learning algorithms.

The main objective is to identify patients at high risk of early hospital readmission and support healthcare professionals in improving patient monitoring and follow-up strategies.

## Dataset

**Diabetes 130-US Hospitals (1999–2008)**

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296)
- 101,766 hospital encounters.
- 50 original attributes.
- Target variable: `readmit_30`.

The target variable indicates whether a patient was readmitted to the hospital within 30 days.

## Project Methodology

### 1. Exploratory Data Analysis (EDA)

- Dataset structure and missing values analysis.
- Target variable distribution and class imbalance analysis.
- Outlier detection and feature distribution analysis.
- Comparison of features according to readmission status.
- Duplicate detection and correlation analysis.

### 2. Data Preprocessing

- Exclusion of hospital stays ending in death.
- Removal of irrelevant and quasi-constant features.
- Missing values handling.
- ICD-9 diagnosis grouping.
- Feature engineering and logarithmic transformations.
- Feature scaling and categorical encoding.

### 3. Machine Learning Models

Five supervised learning algorithms were implemented:

- Logistic Regression
- Random Forest (Bagging)
- XGBoost (Boosting)
- LightGBM (Boosting)
- Stacking Classifier (Ensemble Learning)

### 4. Model Evaluation

The models were evaluated using the following metrics:

- ROC-AUC
- PR-AUC
- Precision
- Recall
- F1-score
- F2-score
- Balanced Accuracy
- Matthews Correlation Coefficient (MCC)
- Brier Score
- Log Loss

Stratified Group K-Fold cross-validation was used to reduce data leakage between hospital stays belonging to the same patient.

## Results

LightGBM was selected as the final model based on its predictive performance and computational efficiency.

### Final Test Performance

| Metric | Score |
|---|---:|
| ROC-AUC | 0.671 |
| PR-AUC | 0.221 |
| Recall | 44.6% |
| Precision | 21.2% |
| F1-score | 0.287 |

At a decision threshold of 0.55, the model identifies approximately 44.6% of early readmissions.

## Technologies and Tools

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM

## Project Structure

```text
diabetes-readmission-prediction/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── Projet_DM_ML_final.ipynb
│
├── report/
│   └── Project_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Contributors

- Farah Ben Abdallah
- Sarra Arous
- Imen Hammami
- Islem Kammoun

## Academic Project

**Course:** Data Mining and Machine Learning

**Academic Year:** 2026–2027

**Institution:** Institut International de Technologie (IIT)

## Dataset Reference

Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). Diabetes 130-US Hospitals for Years 1999–2008. UCI Machine Learning Repository.

DOI: https://doi.org/10.24432/C5230J

## Disclaimer

This project was developed for academic and educational purposes. The predictions are not intended to replace professional medical judgment.
