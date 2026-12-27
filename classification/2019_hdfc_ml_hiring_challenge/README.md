# HDFC Bank ML Hiring Challenge (2019)

- **Host:** HDFC Bank
- **Domain:** Classification (Imbalanced Binary — Behavioral Scorecard for Internal Liability Customers)
- **Result:** **All India Rank 33 / 4,330**
- **Metrics:** ROC-AUC, F1, Log Loss, Accuracy

## Approach

End-to-end imbalanced classification workflow featuring ADASYN oversampling, Bayesian and randomized hyperparameter search, early-stopped XGBoost, CatBoost, AdaBoost, Gradient Boosting, Random Forest, and `VotingClassifier` ensembling.

## Contents

- `notebooks/hdfc_behavioral_scorecard.ipynb` — full EDA, resampling, tuning, and ensemble notebook
