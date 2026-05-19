# Diabetes Prediction System using Machine Learning

An end-to-end Machine Learning project for predicting diabetes using medical and lifestyle-related features. The project includes data preprocessing, feature engineering, classification, regression, clustering, ensemble learning, hyperparameter tuning, and Streamlit deployment.

---

## Features

- Data Cleaning & Preprocessing
- Feature Engineering
- Feature Selection
- SMOTE for Imbalanced Data
- Multiple ML Algorithms
- Hyperparameter Tuning
- Model Evaluation
- Streamlit Web App Deployment

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Imbalanced-learn
- Flask
- HTML
- CSS
- Joblib

---

## Project Structure

```bash
DIABETES_DATASET_PREDICTION/

│
├── app/
│   └── app.py
│
├── data/
│   ├── diabetes_cleaned.csv
│   ├── diabetes_original_encoded.csv
│   └── diabetes_prediction_dataset.csv
│
├── models/
│   ├── best_model_random_forest.pkl
│   ├── best_polynomial_model.pkl
│   ├── polynomial_transformer.pkl
│   └── scaler.pkl
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   ├── 03_Classification.ipynb
│   ├── 04_Regression.ipynb
│   ├── 05_clustering.ipynb
│   ├── 06_ensemble_learning.ipynb
│   └── classification_prediction.ipynb
│
├── outputs/
│   └── results/
│
├── requirements.txt
│
└── README.md
