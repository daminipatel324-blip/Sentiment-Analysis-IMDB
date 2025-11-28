# Sentiment Analysis on IMDB Reviews (LSTM)

## Overview
This project predicts whether a movie review is **positive** or **negative** using an LSTM-based neural network on the IMDB dataset.

- Dataset: 50,000 IMDB movie reviews
- Model: Embedding + Bidirectional LSTM + Dense layers
- Test Accuracy: **86.5%**

## Tech Stack
- Python
- TensorFlow / Keras
- LSTM, Embedding Layer
- Google Colab

## What I Did
- Loaded and preprocessed IMDB reviews
- Padded sequences to fixed length (200 tokens)
- Built a Bidirectional LSTM model
- Trained for 3 epochs with batch size 128
- Evaluated performance on test data

## What I Learned
- Basic NLP pipeline for sentiment analysis
- How to use embeddings and LSTM for text
- Handling variable-length text using padding

## Future Ideas
- Try GRU / deeper LSTM
- Use 1D CNN for text
- Fine-tune a BERT-based model for higher accuracy

