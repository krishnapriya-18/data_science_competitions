# COVID-19 Tweet Classification Challenge (2020)

- **Platform:** Zindi (`#ZindiWeekendz`) — [Competition Link](https://zindi.africa/hackathons/covid-19-tweet-classification-challenge)
- **Domain:** NLP / Text Classification
- **Result:** **Rank 1 / 216**
- **Metric:** Log Loss

## Approach

Fine-tuned transformer models using [`simpletransformers`](https://simpletransformers.ai/) (`roberta-large` and `bert-large-uncased-whole-word-masking`) with stratified cross-validation and softmax probability blending.

> **Runtime note:** Originally executed on Google Colab (~16 GB GPU RAM). Running `seq_length=128, batch_size=32` requires sufficient VRAM to avoid out-of-memory errors; exact reproducibility may vary across GPU environments.

## Contents

- `notebooks/covid19_tweet_classification_roberta_bert.ipynb` — end-to-end training, validation, and ensemble notebook
- `data/updated_train.csv`, `data/updated_test.csv`, `data/updated_ss.csv` — competition datasets and sample submission
