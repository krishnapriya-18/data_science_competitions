# LTFS Data Science FinHack 3 (2021)

- **Platform:** Analytics Vidhya / LTFS — [Competition Link](https://datahack.analyticsvidhya.com/contest/ltfs-data-science-finhack-3/#LeaderBoard)
- **Domain:** Classification (Multiclass — Next Top-Up Month Prediction)
- **Result:** **Private Rank 13 / 500** | Public Rank 14 / 500
- **Metric:** F1 Score

## Approach

Single **LightGBM** (`LGBMClassifier`) trained with Stratified K-Fold cross-validation focused on domain feature engineering, including **RFM (Recency, Frequency, Monetary)** features.

### Learnings
- Model was trained on the full training set; outlier handling should be tested as a next improvement.

## Contents

- `notebooks/ltfs_finhack3_lightgbm.ipynb` — feature engineering and LightGBM training notebook
