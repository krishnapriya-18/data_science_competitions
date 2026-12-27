# Fault Impact Analysis — ITU AI/ML in 5G Challenge (2023)

- **Host / Platform:** ITU AI/ML in 5G Challenge / Zindi (*Towards Service-Oriented Network Operation & Maintenance*)
- **Source Repo:** [`ITU-AI-ML-in-5G-Challenge/Fault-Impact-Analysis-Solution-Krishna-Priya`](https://github.com/ITU-AI-ML-in-5G-Challenge/Fault-Impact-Analysis-Solution-Krishna-Priya)
- **Domain:** Classification (Binary — predict whether a telecom Network Element's average data rate decreases in the first hour after a fault occurs)
- **Metric:** F1 Score
- **Validation:** 10-fold `StratifiedKFold`

## Approach

- **Data preparation:** Concatenated chunked train/test CSVs (7,256 train NEs, 1,932 test NEs), sorted chronologically by `NE ID` and timestamp to use full historical context, engineered time-delta features for irregular observation gaps, and dropped KPI columns on fault rows in train to match test availability.
- **Feature sets:**
  1. Lagged KPI & data rate values (`T-1, T-2, T-3, T-24, T-48, T-72`), lag time deltas, calendar features, and cyclical `sin`/`cos` hour encoding.
  2. Set 1 + categorical time features (`month`, `day`, `hour`, `weekday`).
  3. Set 1 + per-(`NE ID`, `hour`) aggregate statistics (`mean`, `std`, `min`, `max`, `skew`).
  4. Sets 1 + 2 + per-(`NE ID`, `hour - 1`) aggregate statistics.
- **Models & tuning:** LightGBM, CatBoost, HistGradientBoosting, and XGBoost (16 models total) with early stopping, L1 regularization, feature fraction tuning, custom F1 eval metrics, and `scale_pos_weight` optimization (no manual probability thresholding).
- **Ensembling:** Harmonic mean (`scipy.stats.hmean`) within each model set and across the 4 ensembles.

## Results (from [report](./docs/Fault%20Impact%20Analysis%20-%20Report.pdf))

| Model | Local CV (F1) | Private LB (F1) |
|---|---:|---:|
| LightGBM (Feature Set 1+2+3 — best single model) | 0.7354 | **0.7661** |
| XGBoost (Feature Set 1+2+3) | 0.7323 | 0.7639 |
| LightGBM (Feature Set 1+2) | **0.7379** | 0.7598 |
| HistGradientBoosting (Feature Set 1+2+3) | 0.7259 | 0.7596 |
| CatBoost (Feature Set 1+2+3) | 0.7286 | 0.7591 |
| Final Submitted Ensemble (`hmean` of 4 ensembles) | — | 0.7545 |

## Contents

- `notebooks/`
  - `fia_data_creation.ipynb` — chunk concatenation and preprocessing
  - `fia_v4_feature_set_1.ipynb` — Model set 1 (Feature Set 1)
  - `fia_v5_feature_set_1_cat.ipynb` — Model set 2 (Feature Set 1 + categorical features)
  - `fia_v6_feature_set_1_2.ipynb` — Model set 3 (Feature Sets 1 + 2)
  - `fia_v7_feature_set_1_2_3.ipynb` — Model set 4 (Feature Sets 1 + 2 + 3)
  - `fia_ensemble.ipynb` — harmonic mean ensembling
- `docs/`
  - `Fault Impact Analysis - Report.pdf` — full technical write-up & benchmarks
  - `Readme_ How to run.pdf` — reproduction guide (Kaggle environment)
- `data/`
  - `ensemble_all_V_ENSEMBLE.csv` — final submission predictions *(raw competition dataset not redistributed in the source repo)*
