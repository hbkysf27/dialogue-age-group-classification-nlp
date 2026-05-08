# 🗣 Dialogue NLP: Age-Group Classification (BNC2014)

This project focuses on **predicting speaker age groups from spoken dialogue data** using Natural Language Processing (NLP) and machine learning techniques.

It combines **feature extraction, exploratory analysis, clustering, and classification models** to uncover linguistic patterns across different age groups.

---

## 🚀 Overview

The objective is to classify speakers into age groups based on their language use in conversations.

### 🎯 Age Groups:

* 16–24
* 25–34
* 35–49
* 50+

---

## 🗂 Dataset

* **BNC2014 Spoken Dialogue Corpus**
* Contains real-world conversational data
* Balanced across age groups
* Includes diverse speaking styles and contexts

---

## ⚙️ NLP Pipeline

1. **Text Preprocessing**

   * Lowercasing
   * Tokenization
   * Stopword removal
   * Lemmatization

2. **Feature Extraction**

   * TF-IDF Vectorization
   * Unigrams & Bigrams

3. **Exploratory Analysis**

   * Term frequency distributions
   * Feature importance insights

4. **Clustering**

   * K-Means to explore natural groupings
   * Identifies latent dialogue patterns

5. **Modeling**

   * Logistic Regression
   * Random Forest

6. **Evaluation**

   * Accuracy
   * Precision / Recall / F1-score
   * Confusion Matrix

---

## 🤖 Models & Performance

| Model               | Accuracy | Notes                    |
| ------------------- | -------- | ------------------------ |
| Logistic Regression | ~0.79    | Strong baseline          |
| Random Forest ⭐     | ~0.86    | Best overall performance |

---

## 📊 Key Insights

* TF-IDF effectively captures **age-related linguistic patterns**
* Random Forest outperforms Logistic Regression across all metrics
* Clustering reveals **distinct conversational styles**
* Language usage varies significantly between younger and older speakers

---

## 🛠 Tech Stack

* Python
* NLP (NLTK / spaCy)
* Scikit-learn
* TF-IDF Vectorization
* Machine Learning Models

---

## 📂 Project Structure

```id="c3g9x1"
├── data/
├── notebooks/
├── src/
├── models/
├── results/
└── README.md
```

---

## 📈 Project Highlights

* End-to-end NLP pipeline
* Real-world dialogue analysis
* Feature engineering with TF-IDF
* Model comparison & evaluation
* Insight-driven exploration

---

## 📌 Future Improvements

* Use transformer models (e.g., BERT)
* Incorporate contextual embeddings
* Hyperparameter tuning (GridSearch / Optuna)
* Handle class imbalance more effectively

---

## 🤝 Acknowledgements

University coursework project
MSc Artificial Intelligence & Robotics

---

## 📬 Contact

Feel free to reach out for collaboration or discussion!
