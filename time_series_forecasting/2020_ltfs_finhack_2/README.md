# LTFS Data Science FinHack 2 (2020)

- **Platform:** Analytics Vidhya / LTFS
- **Domain:** Time Series Forecasting (No External Data — Regression Approach)
- **Result:** **Public Leaderboard: 24 / 6,300** | **Private Leaderboard: 32 / 6,300**
- **Metric:** MAPE
- **Best Individual Notebook:** `notebooks/ltfs_v32_rf_best.ipynb` — **22.85 private score** *(equivalent to ~8th rank overall)*

## Learnings

- Feeding **Prophet** features into LightGBM led to overfitting.
- A simpler **Random Forest** pipeline with date and lag features outperformed the Prophet + LightGBM experiment and achieved 22.85 on the private leaderboard.

## Contents

- `notebooks/ltfs_v30_prophet_lgbm.ipynb` — Prophet + LightGBM baseline
- `notebooks/ltfs_v31_bagging.ipynb` — Bagging / Random Forest / GBDT experiments
- `notebooks/ltfs_v32_rf_best.ipynb` — best-scoring Random Forest notebook (22.85 private)
- `notebooks/ltfs_v33_rf_mean.ipynb` — Random Forest / GBR with `TimeSeriesSplit`
- `notebooks/ltfs_ensemble.ipynb` — prediction blending notebook
- `data/train_fwYjLYX.csv`, `data/test_1eLl9Yf.csv`, `data/sample_submission_IIzFVsf.csv` — competition datasets
