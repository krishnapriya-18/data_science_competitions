# Data Science Competitions

A curated collection of **13 machine learning & data science competition solutions (2019–2023)**, organized by **problem domain** with the **competition year** prefixed on every folder.

> **Note:** This repository was expanded from **`COVID-19-Tweet-Classification-using-Roberta-and-Bert-Simple-Transformers`** (Rank 1 / 216). That original solution now lives in [`nlp/2020_zindi_covid19_tweet_classification/`](./nlp/2020_zindi_covid19_tweet_classification/).

---

## Competitions Index

| Year | Domain | Competition | Platform / Host | Result | Task & Metric | Primary Models |
|---:|---|---|---|---|---|---|
| 2023 | **Regression** | [5G Energy Consumption Modelling](./regression/2023_itu_5g_energy_consumption/) | ITU AI/ML in 5G Challenge / Zindi *(Team Farzi Data Scientists)* | **Private Rank 1** *(WMAPE: 0.0435)* | Regression — Cross-device generalization (WMAPE) | Keras ANN, FastAI ANN, SHAP |
| 2023 | **Classification** | [ITU Fault Impact Analysis](./classification/2023_itu_fault_impact_analysis/) | ITU AI/ML in 5G Challenge / Zindi | **Private LB F1: 0.7545** *(best single LGBM: 0.7661)* | Binary classification — RAN Fault Impact (F1) | LightGBM, CatBoost, XGBoost, HistGradientBoosting |
| 2020 | **NLP** | [COVID-19 Tweet Classification](./nlp/2020_zindi_covid19_tweet_classification/) | Zindi (`#ZindiWeekendz`) | **Rank 1 / 216** | Text classification (Log Loss) | `roberta-large`, `bert-large` (`simpletransformers`) |
| 2019 | **Classification** | [Amex Analyze This 2019](./classification/2019_amex_analyze_this/) | American Express *(Team KMAnalytica)* | **AIR 1 / 1,500+** | Multiclass classification — Fraud Risk | XGBoost, AdaBoost, GradientBoosting, VotingClassifier |
| 2019 | **Classification** | [Predicting Food Delivery Time](./classification/2019_machinehack_food_delivery_time/) | IMS Proschool / MachineHack | **AIR 2 / 1,400+** | Multiclass classification | CatBoost (Stratified 5-Fold, Max Voting) |
| 2019 | **Classification** | [ZS Data Science Challenge 2019](./classification/2019_zs_data_science_challenge/) | ZS Associates | **AIR 11 / 8,000+** | Binary + NLP tweet classification (ROC-AUC, Accuracy) | CatBoost, XGBoost, RF, LinearSVC, LogReg, NLTK |
| 2019 | **Classification** | [HDFC Bank ML Hiring Challenge '19](./classification/2019_hdfc_ml_hiring_challenge/) | HDFC Bank | **AIR 33 / 4,330** | Imbalanced binary classification (ROC-AUC, F1) | XGBoost, CatBoost, ADASYN, VotingClassifier |
| 2021 | **Classification** | [AV JOB-A-THON (Mar 2021)](./classification/2021_av_jobathon_mar/) | Analytics Vidhya | **Private 10** (Public 15) | Binary classification — Cross-Sell (ROC-AUC) | CatBoost, LightGBM, XGBoost |
| 2021 | **Classification** | [LTFS Data Science FinHack 3](./classification/2021_ltfs_finhack_3/) | LTFS / Analytics Vidhya | **Private 13 / 500** (Public 14) | Multiclass classification — Next Top-Up Month (F1) | LightGBM + RFM features |
| 2021 | **Classification** | [AV JOB-A-THON (May 2021)](./classification/2021_av_jobathon_may/) | Analytics Vidhya | **Private LB 0.8734** *(baseline ~20th: 0.8733)* | Binary classification (ROC-AUC) | CatBoost, LightGBM, XGBoost |
| 2020 | **Time Series Forecasting** | [Women in the Loop DS Hackathon](./time_series_forecasting/2020_bain_women_ds_hackathon/) | Bain & Co. / Analytics Vidhya | **Private 9** (Public 14) | Time series forecasting (RMSLE) | ExtraTrees, RF, XGBoost, GradientBoosting Ensemble |
| 2020 | **Time Series Forecasting** | [LTFS Data Science FinHack 2](./time_series_forecasting/2020_ltfs_finhack_2/) | LTFS / Analytics Vidhya | **Public 24 / Private 32 / 6,300** *(RF v32: 22.85, ~8th)* | Time series forecasting (MAPE) | Random Forest, Bagging, Prophet, LightGBM, XGBoost |
| 2020 | **Regression** | [Chartbusters Song Popularity](./regression/2020_machinehack_chartbusters_popularity/) | MachineHack | **AIR 5 / 600** | Regression + text features (RMSE) | XGBoost, GradientBoosting, TF-IDF / CountVectorizer |

---

## Repository Structure

```text
data_science_competitions/
├── nlp/
│   └── 2020_zindi_covid19_tweet_classification/
├── classification/
│   ├── 2019_amex_analyze_this/
│   ├── 2019_hdfc_ml_hiring_challenge/
│   ├── 2019_machinehack_food_delivery_time/
│   ├── 2019_zs_data_science_challenge/
│   ├── 2021_av_jobathon_mar/
│   ├── 2021_av_jobathon_may/
│   ├── 2021_ltfs_finhack_3/
│   └── 2023_itu_fault_impact_analysis/
├── time_series_forecasting/
│   ├── 2020_bain_women_ds_hackathon/
│   └── 2020_ltfs_finhack_2/
└── regression/
    ├── 2020_machinehack_chartbusters_popularity/
    └── 2023_itu_5g_energy_consumption/
```

Each competition directory contains:
- `README.md` — problem statement, result, models, and key notes
- `notebooks/` — Jupyter notebooks (cleaned filenames)
- `data/` — competition datasets / submissions *(included where originally committed)*
- `docs/` — technical reports & reproduction guides *(where applicable)*
- `slides/` — presentation decks *(where applicable)*

---

## Author

**Krishna Priya** — Data Scientist  
[LinkedIn](https://www.linkedin.com/in/krishnapriya18) · [GitHub](https://github.com/krishnapriya-18)

## License

Code and documentation in this repository are released under the [MIT License](./LICENSE). Competition datasets belong to their respective hosts and remain subject to the original competition terms.
