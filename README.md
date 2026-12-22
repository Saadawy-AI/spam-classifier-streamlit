<div align="center">

# ✉️ Spam Message Classifier

### Natural Language Processing · TF-IDF · Multinomial Naive Bayes

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/NLP-NLTK-154F5B?style=for-the-badge" alt="NLTK">
  <img src="https://img.shields.io/badge/Scikit--learn-TF--IDF%20%7C%20Naive%20Bayes-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

**An end-to-end text classification application that identifies whether a message is Spam or Ham.**

</div>

---

## 🎯 Project overview

This repository demonstrates a practical NLP workflow: clean raw text, convert messages into numerical features, train a text classifier, and expose predictions through a Streamlit interface.

Users can enter a message and receive a **Spam** or **Ham** classification.

## 🧠 NLP and machine-learning pipeline

```mermaid
flowchart TD
    A[Raw text message] --> B[Text cleaning and normalization]
    B --> C[Tokenization]
    C --> D[Stop-word handling and lemmatization]
    D --> E[TF-IDF vectorization]
    E --> F[Multinomial Naive Bayes]
    F --> G[Spam / Ham prediction]
    G --> H[Streamlit interface]
```

### Core components

| Component | Purpose |
|---|---|
| Text preprocessing | Normalize and prepare message text |
| NLTK | Tokenization and language-processing utilities |
| TF-IDF | Convert messages into weighted numerical features |
| Multinomial Naive Bayes | Classify the vectorized message |
| Joblib | Persist and reload the trained model artifacts |
| Streamlit | Provide an interactive prediction interface |

## 📂 Repository structure

```text
spam-classifier-streamlit/
├── Notebook/                   # EDA, preprocessing, training and evaluation
├── app.py                      # Streamlit application
├── spam_classifier_model.pkl   # Trained classifier
├── tfidf_vectorizer.pkl        # Fitted TF-IDF transformer
├── requirements.txt            # Python dependencies
├── runtime.txt                 # Runtime configuration
└── README.md
```

## 🚀 Run locally

### 1. Clone the repository

```bash
git clone https://github.com/Saadawy-AI/spam-classifier-streamlit.git
cd spam-classifier-streamlit
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the Streamlit app

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit (usually `http://localhost:8501`), enter a message, and run the prediction.

## 📊 Model evaluation

The training notebook contains the model evaluation workflow. Review its outputs for the actual experiment scores, including:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

This README intentionally avoids publishing an unverified headline score. The saved model and vectorizer should be used together so that inference applies the same feature representation used during training.

## 🛠️ Technology stack

| Area | Tools |
|---|---|
| Language | Python |
| Data handling | Pandas, NumPy |
| NLP | NLTK |
| Feature extraction | scikit-learn TF-IDF |
| Classifier | Multinomial Naive Bayes |
| Model persistence | Joblib |
| User interface | Streamlit |

## 🔭 Potential extensions

- Compare Naive Bayes with Logistic Regression and linear SVM.
- Add prediction confidence and class-probability visualization.
- Add automated tests for text preprocessing and inference.
- Track model quality on newly collected messages.
- Document dataset provenance and class distribution alongside evaluation results.

## 👤 Author

**Muhammad Mostafa Saadawy**  
[GitHub](https://github.com/Saadawy-AI) · [LinkedIn](https://www.linkedin.com/in/muhammad-saadawy) · [Portfolio](https://saadawy-portfolio.vercel.app)

---

<p align="center"><sub>Applied NLP · Text classification · Interactive machine-learning demo</sub></p>

<!-- Profile repository ordering refresh: position 12 of 14 -->
