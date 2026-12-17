# Loan Approval Classification | Educational ML Prototype

**Python · NumPy · scikit-learn · Streamlit**

An interactive classifier demo that translates an applicant form into model features and displays a model-predicted binary label. It demonstrates model integration, not credit underwriting or eligibility advice.

[Open educational demo](https://loan-prediction-app-l9r4zphkqtjrndxwe3xtfa.streamlit.app/) · [Source code](app.py)

![Application preview](app.png.png)

## Input contract (from app.py)

| Feature group | Input / encoding |
|---|---|
| Applicant demographics | Gender, marital status, education and self-employment mapped to 0/1 |
| Household | Dependents (0–3) |
| Income | Applicant and coapplicant income (non-negative values) |
| Loan | Amount and term (non-negative values) |
| Credit history | Binary indicator |
| Property area | Rural 0, Semiurban 1, Urban 2 |

The exact eleven-feature order is defined in [app.py](app.py). The app loads a saved model named `loan_model.pkl` and calls its predict method. The existing project documentation identifies Logistic Regression, but the saved model's training and validation provenance is not independently established.

## Architecture

Applicant form → deterministic numerical encoding → eleven-feature NumPy array → saved classifier → predicted approval/rejection label.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

Only load a trusted pickle artifact. The application is a training prototype; do not enter real applicant information.

## Runtime verification — 17 Dec 2026

The existing hosted app was awakened and tested with fictional inputs only: applicant income 5,000, coapplicant income 1,500, loan amount 120, term 360 and default categorical values (including credit-history indicator 0). It returned a binary model label. This confirms the prediction pathway, not model accuracy or a real loan decision.

## Evaluation plan before real-world use

- Verify the model's training dataset, feature order, units, missing-value handling and target encoding.
- Use a stratified holdout and report confusion matrix, precision, recall, F1 and ROC-AUC where probabilities are available.
- Compare against a simple baseline and evaluate across legally relevant groups; demographic attributes may introduce unfairness.
- Validate data ranges and add an explicit human review process. Never deploy this prototype as an automated lending decision system.

No verified holdout results are claimed here. The original app and model were preserved.

**Author:** [Mahesh S](https://github.com/maheshmk30061999-ai)
