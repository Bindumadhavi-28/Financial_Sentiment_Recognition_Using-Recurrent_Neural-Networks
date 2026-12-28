# Financial Sentiment Analysis using Deep Learning

## Project Overview
This project uses Natural Language Processing (NLP) and deep learning to classify financial sentences into three sentiment categories: Positive, Negative, and Neutral.

## Objective
To understand the sentiment expressed in financial text and automatically classify it using a deep learning model.

## Dataset
The project uses 5,836 labelled financial sentence records.

## Text Preprocessing
The following preprocessing steps were applied:
- Removed URLs and unwanted symbols.
- Removed duplicate records.
- Tokenization.
- Stopword removal.
- Lemmatization.
- Used GloVe embeddings to represent text.
- Applied class weights to handle class imbalance.

## Model Development
Compared three recurrent neural network architectures:
- LSTM
- Bidirectional LSTM (BiLSTM)
- GRU

After comparing their performance, LSTM was selected and tuned using different units, dropout values, and learning rates.

## Model Performance

| Metric | Score |
|---|---:|
| Test Accuracy | 72.6% |
| Macro F1-score | 0.689 |

## Model Inference
Saved the trained model, tokenizer, and label encoder for making predictions on new financial sentences.

## Technologies Used
Python, NLP, LSTM, GloVe Embeddings, Streamlit.

## Future Improvements
- Increase the size and diversity of the dataset.
- Experiment with Transformer-based models.
- Improve classification of difficult sentiment examples.
- Evaluate the model on additional financial text sources.

## Disclaimer
This project is intended for educational purposes and does not provide financial advice.
