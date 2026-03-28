# AMR Forecasting using LightGBM (Improved Model)

## Project Overview

This project develops an improved **LightGBM classification model** to predict **Antimicrobial Resistance (AMR)** in bacterial samples.

The model predicts whether bacteria are **Resistant or Susceptible** to antibiotics using genomic and MIC (Minimum Inhibitory Concentration) data.

This improved version focuses on:

- Better data cleaning
- MIC-based label recovery
- Leak-safe encoding
- Threshold tuning
- Optimized model performance

---

## Understanding MIC

**MIC (Minimum Inhibitory Concentration)** represents the lowest amount of antibiotic required to stop bacterial growth.

- **Low MIC → Susceptible**
- **High MIC → Resistant**

MIC values are one of the most important predictors of antimicrobial resistance.

---

## Data Preprocessing

The raw dataset contained missing values and inconsistent formats. The following steps were applied:

- Cleaned MIC values
- Converted MIC to numeric format
- Applied **log transformation** to MIC
- Created MIC availability indicators
- Removed duplicate entries
- Dropped irrelevant columns
- Standardized feature formats

---

## MIC-Based Label Rescue

Some rows were missing resistance labels but had MIC values.

Instead of removing those rows:

MIC thresholds were used to assign resistance labels.

This step helped:

- Recover missing labels
- Increase usable data
- Improve model learning

---

## Feature Engineering

Several new features were created to improve model performance.

Key engineered features include:

- `mic_value` — cleaned numeric MIC value  
- `mic_log` — log-transformed MIC value  
- `has_mic` — indicator for MIC availability  
- Resistance-rate features based on:
  - Antibiotic
  - Genus
  - Taxon combinations

These features help capture historical resistance patterns.

---

## Leak-Safe Target Encoding (5-Fold)

Categorical variables such as:

- Antibiotic
- Genus
- Species

were encoded using **5-fold cross-validation target encoding**.

This method prevents **data leakage**, ensuring:

- Realistic model learning
- Reliable evaluation results

---

## Model Training — LightGBM

The model uses **LightGBM**, a fast and efficient gradient boosting algorithm designed for structured datasets.

Training included:

- Train / Validation / Test split
- Early stopping to prevent overfitting
- Hyperparameter tuning
- Threshold tuning

LightGBM was selected because:

- It trains faster than traditional boosting models
- It handles large datasets efficiently
- It provides strong predictive performance

---

## Threshold Tuning

Instead of using the default classification threshold (0.5):

Multiple thresholds were tested.

The threshold producing the **best F1-score** was selected.

This improved classification accuracy.

---

## Model Evaluation

Performance was evaluated using:

- **AUC-ROC Score**
- **F1 Score**
- **Precision**
- **Recall**

These metrics measure the model’s ability to correctly identify resistant and susceptible cases.

---

## Files Included

This repository contains:

- `LightGBM_Model_Improved.ipynb` — Full model development notebook  
- `model.joblib` — Trained LightGBM model  
- `encoder.joblib` — Encoding object  
- `requirements.txt` — Required Python libraries  
- `README.md` — Project documentation  

---

## Technologies Used 
Python
Pandas
NumPy
LightGBM
Scikit-learn
Joblib


## Project explanation video:
https://www.loom.com/share/5c1eb8835e40406cb59d2b53749904de
