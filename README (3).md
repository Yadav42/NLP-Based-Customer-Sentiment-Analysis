# Customer-Sentiment-Analysis-using-NLP
project
# 🐦 Customer Sentiment Analysis using NLP

A Machine Learning and Natural Language Processing (NLP) project that classifies Twitter tweets as **Positive** or **Negative**. The project uses the Sentiment140 dataset, performs text preprocessing, trains multiple machine learning models, compares their performance, and deploys the best model through an interactive **Gradio** web application. The workflow includes data cleaning, visualization, feature engineering, model training, evaluation, model saving, and deployment. :contentReference[oaicite:0]{index=0}

---

## 📌 Project Overview

This project was created to analyze customer opinions shared on Twitter. Raw tweets are cleaned using NLP techniques, converted into numerical features using TF-IDF, and classified using Machine Learning algorithms. After comparing multiple models, the best-performing model is saved and integrated into a Gradio interface where users can enter any tweet and instantly receive its predicted sentiment. :contentReference[oaicite:1]{index=1} :contentReference[oaicite:2]{index=2} :contentReference[oaicite:3]{index=3}

---

# 📂 Dataset

**Dataset:** Sentiment140

- 1.6 Million Tweets
- Binary Sentiment Classification
- Positive Tweets
- Negative Tweets

Dataset Columns:

- Target
- ID
- Date
- Flag
- User
- Tweet Text

---

# 🚀 Project Workflow

## 1. Data Collection

- Downloaded the Sentiment140 dataset from Kaggle.
- Loaded the dataset into Google Colab using Pandas.
- Selected only the required columns for sentiment analysis. :contentReference[oaicite:4]{index=4}

---

## 2. Data Preprocessing

The tweet text was cleaned before training the models.

The preprocessing pipeline includes:

- Converting text to lowercase
- Removing URLs
- Removing Twitter mentions (@username)
- Removing hashtags
- Removing numbers
- Removing punctuation
- Removing stopwords
- Lemmatization
- Removing extra spaces

This produces a clean version of every tweet for feature extraction. :contentReference[oaicite:5]{index=5}

---

## 3. Exploratory Data Analysis (EDA)

Performed data analysis to understand the dataset.

Visualizations include:

- Sentiment Distribution
- Tweet Length Distribution
- Positive Word Cloud
- Negative Word Cloud

These visualizations help understand customer opinions and frequently used words. :contentReference[oaicite:6]{index=6}

---

## 4. Feature Engineering

Text data cannot be directly used for Machine Learning.

TF-IDF Vectorization was used to convert cleaned tweets into numerical vectors.

Configuration:

- Maximum Features: 5000
- N-Grams: (1,2)

This captures both individual words and common word pairs. :contentReference[oaicite:7]{index=7}

---

## 5. Model Training

Three Machine Learning algorithms were trained and compared:

- Logistic Regression
- Multinomial Naive Bayes
- Linear Support Vector Machine (Linear SVM)

The dataset was split into:

- 80% Training Data
- 20% Testing Data

Each model was evaluated using standard classification metrics. :contentReference[oaicite:8]{index=8}

---

## 6. Model Evaluation

Performance metrics used:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

The trained models were compared to identify the best-performing classifier before deployment. :contentReference[oaicite:9]{index=9}

---

## 7. Model Deployment

The best-performing model and TF-IDF vectorizer were saved using Pickle.

Saved Files:

- model.pkl
- tfidf.pkl

These files are used later during prediction without retraining the model. :contentReference[oaicite:10]{index=10}

---

# 🌐 Gradio Web Application

An interactive Gradio interface was developed to make the model easy to use.

### Features

- User-friendly interface
- Enter any tweet
- Automatic text preprocessing
- Real-time sentiment prediction
- Displays Positive or Negative sentiment instantly

The Gradio app loads the saved model and vectorizer, preprocesses user input, performs prediction, and returns the sentiment through a simple web interface. :contentReference[oaicite:11]{index=11}

---

# 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- WordCloud
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- Multinomial Naive Bayes
- Linear SVM
- Pickle
- Gradio

---

# 📊 Machine Learning Workflow

```
Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Text Preprocessing
      │
      ▼
TF-IDF Vectorization
      │
      ▼
Train/Test Split
      │
      ▼
Model Training
      │
      ▼
Model Evaluation
      │
      ▼
Best Model Selection
      │
      ▼
Save Model
      │
      ▼
Gradio Deployment
```

---

# 💡 Future Improvements

- Multi-class sentiment classification
- Emotion Detection
- Deep Learning (LSTM/BERT)
- Real-time Twitter API integration
- Streamlit deployment
- Docker containerization
- Cloud deployment

---

# 👩‍💻 Author

**Shaily Yadav**

B.Tech CSE (AI & ML)

Aspiring Data Analyst | Machine Learning Enthusiast | NLP Enthusiast
