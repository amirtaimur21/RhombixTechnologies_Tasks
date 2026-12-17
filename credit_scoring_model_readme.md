# Credit Scoring Model

## Overview
This project is part of **Month 2** of the Machine Learning Internship at **Rhombix Technologies**. It builds a machine learning classification model to predict whether a loan applicant is **Creditworthy (Approved)** or **High Risk (Review)** based on key financial features.

## Features Used
- **Income (`income`)**: Annual income of the applicant.
- **Debt (`debt`)**: Total current debt of the applicant.
- **Credit History (`credit_history_years`)**: Number of years of credit history.
- **Late Payments (`late_payments`)**: Count of past late payments.
- **Target (`creditworthy`)**: Binary label (`1` = Creditworthy, `0` = High Risk).

## Files
- `credit_scoring.ipynb`: Jupyter Notebook containing synthetic dataset generation, train/test splitting, `RandomForestClassifier` training, evaluation metrics, and a sample new-applicant prediction.
- `credit_data.csv`: Generated dataset (500 applicants) used to train and evaluate the model.
- `README.md`: Project overview, features, and run instructions.

## How to Run
1. Open `credit_scoring.ipynb` in Jupyter Notebook.
2. Run all cells from top to bottom.
3. View the model accuracy, classification report, and sample creditworthiness prediction.