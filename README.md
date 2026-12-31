# Loan Approval Classification Demo

**Python · NumPy · scikit-learn · Streamlit**

This educational Streamlit app turns 11 form inputs into numerical features for a saved binary classifier. Use fictional data to explore how input encoding and model inference work. The output cannot establish loan eligibility.

[Open educational demo](https://loan-prediction-app-l9r4zphkqtjrndxwe3xtfa.streamlit.app/) · [Source code](app.py)

![Application preview](app.png.png)

## How the app encodes inputs

| Feature group | Input / encoding |
|---|---|
| Applicant demographics | Gender, marital status, education and self-employment mapped to 0/1 |
| Household | Dependents (0–3) |
| Income | Applicant and coapplicant income (non-negative values) |
| Loan | Amount and term (non-negative values) |
| Credit history | Binary indicator |
| Property area | Rural 0, Semiurban 1, Urban 2 |

The exact eleven-feature order is defined in [app.py](app.py). The app loads a saved model named `loan_model.pkl` and calls its predict method. The training procedure and validation results for this saved model are unverified.

## Architecture

Applicant form → deterministic numerical encoding → eleven-feature NumPy array → saved classifier → predicted approval/rejection label.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

Only load a trusted pickle artifact. The application is a training prototype; do not enter real applicant information.

## Runtime verification — 17 Dec 2026

The hosted app was tested with fictional values of 5,000 for applicant income, 1,500 for coapplicant income, 120 for the loan amount and 360 for the term. With the default categories, the app returned a binary label. This confirms that the form can produce a prediction.

## Evaluation plan before real-world use

- Verify the model's training dataset, feature order, units, missing-value handling and target encoding.
- Use a stratified holdout and report confusion matrix, precision, recall, F1 and ROC-AUC where probabilities are available.
- Compare against a simple baseline and evaluate across legally relevant groups; demographic attributes may introduce unfairness.
- Validate data ranges and add an explicit human review process. Never deploy this prototype as an automated lending decision system.

---

[Mahesh S · Project portfolio](https://github.com/maheshmk30061999-ai) · [LinkedIn](https://www.linkedin.com/in/mahesh-s-a77529334-mr/)
