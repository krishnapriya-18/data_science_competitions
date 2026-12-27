# Analytics Vidhya JOB-A-THON (March 2021)

- **Platform:** Analytics Vidhya — [Competition Link](https://datahack.analyticsvidhya.com/contest/job-a-thon/#LeaderBoard)
- **Domain:** Classification (Binary — Cross-Sell Prediction)
- **Result:** **Private Rank 10** | Public Rank 15
- **Metric:** ROC-AUC (with F1 / classification report diagnostics)

## Approach

Feature-heavy tabular pipeline combining encoding, binning, scaling, and aggregated features across CatBoost, LightGBM, XGBoost, Logistic Regression, and Decision Tree models.

### Notes for Productionizing
- Compute imputation, interaction, and aggregation features separately on train and test splits to prevent data leakage and handle unseen inference data.
- Add feature selection / collinearity pruning.
- Perform hyperparameter tuning on the training split and ensemble diverse model families where permitted.

## Contents

- `notebooks/jobathon_mar_cross_sell.ipynb` — feature engineering and modeling notebook
