# Part 3: NLP and Sequence Modeling Mini Project

## Objective
The goal of this project is to understand how Natural Language Processing (NLP) models work by comparing traditional text vectorization methods with sequence-based deep learning models.

The project includes:
- Text preprocessing
- Text vectorization
- Baseline ML model
- Sequence modeling concepts using LSTM/RNN
- Reflection on attention and transformers

---

# Dataset

Dataset Used:
`customer_support_text_classification.csv`




# Task 1: Dataset Understanding

Performed:
- Loaded dataset
- Checked shape and missing values
- Explored class distribution
- Calculated average text length
- Displayed sample records

Insights:
- Dataset contains customer support conversations
- Text lengths vary significantly
- Classes are reasonably balanced

---

# Task 2: Text Preprocessing

Preprocessing steps:
1. Lowercasing
2. Removing punctuation and special characters
3. Tokenization
4. Stopword removal
5. Sequence padding (for LSTM model)

Why preprocessing is important:
- Removes noise
- Standardizes text
- Improves model learning



# Task 3: Text Vectorization

Used:
- TF-IDF Vectorization
- Tokenizer Sequences

Why vectorization is needed:
Machine learning models cannot understand raw text directly.
Text must be converted into numerical vectors before training.

TF-IDF:
- Measures word importance
- Reduces effect of common words

Tokenizer Sequences:
- Converts words into integer sequences
- Useful for deep learning sequence models


# Task 4: Baseline Model

Model Used:
- Logistic Regression with TF-IDF

Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Observation:
The baseline model performs well for simple sentiment classification tasks.



# Task 5: Sequence Model (LSTM)

Architecture:
1. Input Layer
2. Embedding Layer
3. LSTM Layer
4. Dense Output Layer

Why LSTM?
- Captures word order
- Learns contextual relationships
- Handles sequential text better than traditional models

Loss Function:
- Sparse Categorical Crossentropy

Evaluation Metric:
- Accuracy

---

# Task 6: Attention and Transformer Reflection

## Why RNNs struggle
RNNs suffer from vanishing gradients, making it difficult to remember information from earlier words in long sequences.

## How LSTMs help
LSTMs use memory cells and gates to retain important information over longer text sequences.

## What attention solves
Attention allows the model to focus on the most relevant words while generating predictions.

## Why transformers matter
Transformers process sequences in parallel and use self-attention, making them faster and more powerful for modern NLP and Generative AI tasks like ChatGPT.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn

---

# Conclusion

Traditional NLP methods like TF-IDF are simple and effective for basic classification tasks.

Sequence models such as LSTMs better understand context and word order, making them more suitable for advanced NLP applications.

Transformers represent the modern state-of-the-art approach in NLP and Generative AI.