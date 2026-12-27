# Chartbusters — Foretell the Popularity of Songs (2020)

- **Platform:** MachineHack
- **Domain:** Regression (Tabular + Text Features)
- **Result:** **All India Rank 5 / 600**
- **Metric:** RMSE

## Approach

Combined text vectorization (`TfidfVectorizer` / `CountVectorizer` with NLTK tokenization and stopwords) with tabular features selected using mean CV feature importances from XGBoost and target correlation. Final predictions ensemble `XGBRegressor` and `GradientBoostingRegressor`.

## Contents

- `notebooks/chartbusters_song_popularity.ipynb` — feature selection, XGBoost, Gradient Boosting, and ensemble notebook
- `data/Data_Train.csv`, `data/Data_Test.csv`, `data/Sample_Submission.xlsx` — competition datasets
