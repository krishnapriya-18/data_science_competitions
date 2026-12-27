# Women in the Loop — Data Science Hackathon by Bain & Co. (2020)

- **Platform:** Analytics Vidhya / Bain & Company — [Competition Link](https://datahack.analyticsvidhya.com/contest/women-in-the-loop-a-data-science-hackathon-by-bain/)
- **Domain:** Time Series Forecasting
- **Result:** **Private Rank 9** | Public Rank 14
- **Metric:** RMSLE

## Validation & Model Scores

Validation used the **last 2 months** of the training set per `COURSE_ID`.

| Model | Score |
|---|---:|
| Extra Trees Regressor | 112.13 |
| XGBoost Regressor | 113.28 |
| Gradient Boosting Regressor | 113.69 |
| Random Forest Regressor | 113.73 |
| **Simple Mean Ensemble (4 models)** | **Public: 109.11 · Private: 115.99** |

## Contents

- `notebooks/bain_rf_extratrees.ipynb` — Random Forest and Extra Trees training/validation
- `notebooks/bain_xgb_gb.ipynb` — XGBoost and Gradient Boosting training/validation
- `notebooks/bain_ensemble.ipynb` — simple mean ensemble of the four models
