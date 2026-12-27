# Bangla Social-Media Sentiment Classification (SentNoB)

CSC4233 Natural Language Processing, Midterm Project.

Classifies noisy Bangla social-media comments as Neutral, Positive or Negative. Macro-F1 is the primary metric.

## What the notebook covers

- Duplicate removal and a stratified 70/15/15 split
- Exploratory data analysis and Bangla text preprocessing
- Bag of Words, TF-IDF and averaged Word2Vec representations
- Multinomial Naive Bayes and Logistic Regression
- Test evaluation, error analysis and prediction for a new sentence

## How to run

Open `NLP_SentNoB_Sentiment_with_predictor.ipynb` in Google Colab and run all cells. The dataset is loaded from Hugging Face (`khondoker/SentNoB`).
