
# Part 3 - NLP Sequence Modeling

## Project Overview
This project focuses on customer support sentiment classification using NLP techniques.

## Dataset Information
- Total Records: 1500
- Columns: ticket_id, channel, customer_message, sentiment_label, word_count, urgent_flag
- Average Text Length: 12.72 words

## Class Distribution
{
  "neutral": 524,
  "negative": 497,
  "positive": 479
}

## Tasks Completed
### 1. Dataset Understanding
- Loaded dataset
- Checked class distribution
- Analyzed text length
- Displayed sample records

### 2. Text Preprocessing
- Lowercasing
- Removing special characters
- Tokenization
- Stopword removal

### 3. Text Vectorization
Implemented:
- TF-IDF Vectorization

### 4. Baseline Model
- Logistic Regression with TF-IDF
- Evaluated using accuracy, precision, recall, and F1-score

### 5. Sequence Model
Designed an LSTM architecture with:
- Embedding Layer
- LSTM Layer
- Dense Output Layer

### 6. Attention & Transformer Reflection
Included explanations for:
- Long-term dependency problem in RNNs
- LSTM memory cells
- Attention mechanism
- Importance of transformers in modern NLP

## Repository Structure
```bash
part-3-nlp-sequence-modeling/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_evaluation.csv
    └── sample_predictions.txt
```

## Submission
Submit the public GitHub repository link.
