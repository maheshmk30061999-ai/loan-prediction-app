# Loan Approval Prediction App

## Overview
An interactive machine learning classification demo that predicts loan approval or rejection from applicant information using a saved model and Streamlit.

## Business Objective
Explore how applicant and financial attributes can be transformed into model inputs for a loan eligibility prediction prototype.

## Features
- Eleven inputs covering applicant demographics, employment, income, loan amount, term, credit history and property area.
- Numerical encoding of categorical inputs.
- Instant predicted approval or rejection.

## Technology Stack
Python, NumPy, Streamlit, scikit-learn, pandas and pickle.

## Workflow
Applicant details → categorical encoding → NumPy feature array → saved model prediction → displayed outcome.

The existing project documentation identifies the model as Logistic Regression. Training methodology and evaluation metrics are not independently verified from the application code.

## Run Locally
```bash
git clone https://github.com/maheshmk30061999-ai/loan-prediction-app.git
cd loan-prediction-app
pip install -r requirements.txt
streamlit run app.py
```
The application expects a trusted saved model named `loan_model.pkl` in the working directory.

## Demo
![Application screenshot](app.png.png)

## Limitations and Future Work
This is an educational prototype, not a lending decision system. Demographic variables may introduce unfairness; evaluate feature suitability, fairness, validation metrics and regulatory requirements before any real-world use. Document the training dataset and preprocessing pipeline and report held-out evaluation results.

## Author
Mahesh S
