# ZS Data Science Challenge (2019)

- **Host:** ZS Associates
- **Domain:** Classification (Tabular Binary + NLP Text Classification)
- **Result:** **All India Rank 11 / 8,000+ participants**
- **Metrics:** ROC-AUC, Accuracy (plus Log Loss / MAE diagnostics)

## Problem Statements

1. **Round 1 (Tabular Classification):** Predict the probability of Cristiano Ronaldo scoring a goal in a football match.  
   Models: CatBoost, XGBoost, Gradient Boosting, AdaBoost, Random Forest, SVC, `VotingClassifier`.
2. **Round 2 (NLP / Text Classification):** Predict whether a tweet was posted by a healthcare professional.  
   Models: NLTK text preprocessing (stopwords, Porter stemming) + sparse feature stacking with `LinearSVC`, Logistic Regression, SVM, and XGBoost.

## Contents

- `notebooks/round1_ronaldo_goal_prediction.ipynb` — Round 1 EDA, feature engineering, and modeling
- `notebooks/round2_healthcare_tweet_classification.ipynb` — Round 2 NLP preprocessing and classification
- `data/` — `data.csv`, `train.csv`, `testComplete.csv`, `sample_submission.csv`, `submission.csv`
- `slides/ZS_ppt.odp` — solution presentation deck
