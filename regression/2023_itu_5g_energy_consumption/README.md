# 5G Energy Consumption Modelling — ITU AI/ML in 5G Challenge (2023)

- **Host / Platform:** ITU AI/ML in 5G Challenge / Zindi — [Competition](https://zindi.africa/competitions/aiml-for-5g-energy-consumption-modelling) · [Leaderboard](https://zindi.africa/competitions/aiml-for-5g-energy-consumption-modelling/leaderboard)
- **Team:** **Farzi Data Scientists** (Krishna Priya & Rajat Ranjan)
- **Source Repo:** [`ITU-AI-ML-in-5G-Challenge/5G-Energy-Consumption-Modelling-Solution-Team-Farzi-Data-Scientists`](https://github.com/ITU-AI-ML-in-5G-Challenge/5G-Energy-Consumption-Modelling-Solution-Team-Farzi-Data-Scientists)
- **Domain:** Regression (5G Base Station Energy Consumption — cross-product & cross-configuration generalization)
- **Result:** **Private Rank 1**
- **Metric:** WMAPE (Weighted Mean Absolute Percentage Error — lower is better)

## Approach

Designed neural network models trained **only on past observations (no future values)** with raw and domain-engineered 5G configuration/traffic features to generalize across unseen base station products and configurations. Evaluated using `GroupKFold` cross-validation and explained via SHAP analysis.

## Model Benchmarks

| Model | Local `GroupKFold` OOF MAPE | Public LB (WMAPE) | Private LB (WMAPE) |
|---|---:|---:|---:|
| **Keras ANN *(Final Submission)*** | 0.0260 | **0.0434** | **0.0435** |
| Mean Weighted Ensemble | **0.0259** | 0.0474 | 0.0470 |
| FastAI ANN | 0.0290 | 0.0558 | 0.0549 |

## Contents

- `notebooks/`
  - `ecm_training_and_prediction.ipynb` — end-to-end training & prediction pipeline (Keras ANN & FastAI ANN)
  - `shap_analysis_model_explanation.ipynb` — SHAP model explainability analysis
- `docs/`
  - `Report - 5G-Energy Consumption Modelling by ITU.pdf` — full technical report
  - `Presentation - 5G-Energy Consumption - Farzi Data Scientists.pdf` — solution presentation deck
  - `Readme - How to run.pdf` — reproduction guide (Kaggle GPU P100 environment)
- `data/`
  - `ITU-5G-energy-Consumption-Dataset.zip` — competition dataset archive
  - `submission_keras.csv` — final Rank 1 submission file

## Contributors

- [Krishna Priya](https://www.linkedin.com/in/krishnapriya18/)
- [Rajat Ranjan](https://www.linkedin.com/in/rajat-ranjan24/)
