# Machine Learning for Detecting Personally Identifiable Information (PII) in Educational Texts

This project explores a variety of machine learning models to detect **Personally Identifiable Information (PII)** in educational documents. The work was inspired by [Kaggle’s Learning Agency Lab PII Detection Competition](https://www.kaggle.com/competitions/pii-detection-removal-from-educational-data) and focuses on binary classification—determining **whether a document contains PII or not**.

---

## 🧩 Problem Overview

With the widespread use of **Large Language Models (LLMs)** such as GPT, Gemini, and PaLM, sensitive educational data scraped from online portfolios and submissions faces privacy risks. The goal of this project is to identify and mitigate these risks by automatically detecting documents that include PII such as:

- Names  
- Usernames  
- Addresses  
- Phone numbers  
- Identifiers (e.g., student ID, SSN)

Accurate PII detection enables researchers to safely use educational datasets while protecting individuals’ privacy.

---

## 🧠 Models Implemented

We implemented and compared several supervised learning algorithms:

| Model | Vectorization Method |
|--------|----------------------|
| **Logistic Regression** | Bag-of-Words |
| **Support Vector Machine (SVM)** | Bag-of-Words |
| **Random Forest Classifier** | Bag-of-Words |
| **Naive Bayes** | Bag-of-Words |
| **Fully-Connected Neural Network** | Word2Vec |

All models were evaluated both **with and without 5-fold cross-validation** to compare direct test performance against averaged cross-validated results.

---

## ⚙️ Methodology

### 1. **Custom Tokenization**
- Retains punctuation and symbols (important for URLs, emails, etc.).  
- Collapses numbers into `<NUM>` tokens.  
- Converts all text to lowercase.  
- Preserves sequences like `://` for URL detection.  

### 2. **Text Vectorization**
- **Bag-of-Words (BoW):** Frequency-based vector representation.  
- **Word2Vec:** Contextual word embeddings capturing semantic similarity.  

### 3. **Evaluation Metrics**
Because the dataset is imbalanced (≈3.3k PII vs. 5.8k non-PII):
- **Primary focus:** Recall (minimizing false negatives)  
- **Secondary metrics:** Precision, F1-score, Accuracy  
- Visualized using **Confusion Matrices** and **Precision-Recall Curves**  

Each model was evaluated **both on a held-out test set and through 5-fold cross-validation** to ensure consistent performance and assess robustness across different subsets of data.

---

## 📊 Results Summary

All reported metrics are averaged over **5-fold cross-validation** to ensure reliable generalization across the dataset.

| Model | Accuracy | Precision | Recall | Notes |
|--------|-----------|------------|--------|-------|
| Logistic Regression | 73% | 99.9% | 26% | Conservative; prioritizes precision over recall |
| SVM | 75% | 67.8% | 68.9% | Balanced performance and generalization |
| Random Forest | 89.8% | 99.9% | 71.5% | Excellent overall accuracy and stability |
| Naive Bayes | 89% | 98% | 71% | Most consistent and robust classical model |
| Neural Network | 89.9% | 99% | 72% | Deep model maintaining strong balance across metrics |

**Naive Bayes**, **Random Forest**, and **Neural Network** achieved the best overall trade-off between accuracy, precision, and recall.

---

## 📚 Datasets

1. **Kaggle Learning Agency Lab PII Dataset**  
2. **Hugging Face ai4privacy/PII-masking-43k Dataset**  

---

## 🚀 Future Work

- Expand dataset for better class balance  
- Apply **hyperparameter tuning** (e.g., RandomizedSearchCV)  
- Explore **deep learning architectures** such as BERT or LSTMs  
- Implement **data augmentation** (SMOTE, ADASYN, synonym replacement)  
- Fine-tune models for real-world deployment  
