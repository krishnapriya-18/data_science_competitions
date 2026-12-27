# Amex Analyze This 2019

- **Host:** American Express (IIT Campuses & Economic Institutes) — Team **KMAnalytica**
- **Domain:** Classification (Multiclass — Fraud Risk Management)
- **Result:** **All India Rank 1 / 1,500+ teams** (Public Leaderboard)

## Approach

Multiclass classification predictive modeling for fraud risk management using iterative imputation, cross-validated hyperparameter tuning (`GridSearchCV` / `RandomizedSearchCV` with `StratifiedKFold`), and ensembles across XGBoost, AdaBoost, Gradient Boosting, and `VotingClassifier`.

## Contents

- `notebooks/amex_final.ipynb` — modeling, imputation, tuning, and ensembling workflow
- `notebooks/amex_final_submission.ipynb` — final XGBoost submission notebook
- `data/development_dataset.csv`, `data/Evaluation_dataset.csv`, `data/Data_Dictionary.xlsx` — datasets and data dictionary
- `slides/KMAnalytica_IITRoorkee.pptx` — team presentation deck
