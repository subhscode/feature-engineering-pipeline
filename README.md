# Day 3 – Feature Engineering & Preprocessing Pipeline

## Project Overview
This project builds a reusable Machine Learning preprocessing pipeline using Scikit-Learn and the Titanic dataset.

## Tasks Implemented
- Dataset loading and inspection
- Missing value imputation
- Numerical feature scaling
- Categorical feature encoding
- Train-test splitting
- ColumnTransformer
- Scikit-Learn Pipeline
- Random Forest classification
- Model evaluation
- Correlation analysis
- Feature importance analysis

## Model Performance
Accuracy: 79.33%

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

## Notebook
preprocessing_pipeline.ipynb

---

# Day 4 – Supervised Learning: Model Training & Tuning

## Project Overview
Trained and compared multiple machine learning classification models using the Titanic dataset.

## Tasks Implemented
- Trained four classification models
- Logistic Regression
- Random Forest
- Decision Tree
- Gradient Boosting
- Hyperparameter tuning using GridSearchCV
- 5-Fold Stratified Cross-Validation
- Precision, Recall and F1 Score evaluation
- ROC-AUC evaluation
- Confusion Matrix visualization
- ROC Curve comparison
- Champion model selection
- Saved trained model using Joblib

## Model Performance

| Model | ROC-AUC |
|---|---:|
| Logistic Regression | 0.842951 |
| Random Forest | 0.843676 |
| Decision Tree | 0.791765 |
| Gradient Boosting | 0.803228 |

## Champion Model
Random Forest

Best Test ROC-AUC: 0.843676

## Project Files
- `model_training_tuning.ipynb`
- `best_model.joblib`
- `model_comparison.csv`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib


