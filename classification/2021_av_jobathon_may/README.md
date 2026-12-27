# Analytics Vidhya JOB-A-THON (May 2021)

- **Platform:** Analytics Vidhya — [Competition Link](https://datahack.analyticsvidhya.com/contest/job-a-thon-2/?utm_source=datahack&utm_medium=Navbar&utm_campaign=Jobathon#LeaderBoard)
- **Domain:** Classification (Binary)
- **Metric:** ROC-AUC
- **Scores:**
  - `jobathon_may_v3.ipynb` (with feature engineering): **Private LB 0.8734**
  - `jobathon_may_v3.ipynb` (without feature engineering): **Private LB 0.8733** *(equivalent to Rank 20 on LB)*

## Approach

Stratified / grouped cross-validation experiments comparing CatBoost, LightGBM, XGBoost, Logistic Regression, and Decision Trees with and without engineered features.

## Contents

- `notebooks/jobathon_may_baseline.ipynb` — baseline modeling notebook
- `notebooks/jobathon_may_v3.ipynb` — feature engineering and CatBoost/GBDT iterations
