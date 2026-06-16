# 🔍 Crime Articles Recommendation System

A content-based recommendation system that suggests similar crime news article headings using NLP and cosine similarity.

---

## 📌 Overview

Given a keyword or partial heading, this system finds the most semantically similar crime news articles from a dataset of **7,000+ unique crime articles**.

It uses:
- **Bag-of-Words (CountVectorizer)** to represent article headings as vectors
- **Cosine Similarity** to measure similarity between articles
- **NLTK** for text preprocessing (stopword removal, stemming, lemmatization)

---

## 📂 Project Structure

```
crime-recommendation/
│
├── crime_articles_recommendation_system.ipynb   # Main notebook
├── requirements.txt                              # Python dependencies
└── README.md                                     # Project documentation
```

---

## 📊 Dataset

The dataset contains **7,000+ unique crime news articles** with the following columns:

| Column | Description |
|--------|-------------|
| `heading` | Title/headline of the article |
| `content_summary` | Short summary of the article |

> **Source:** [Kaggle – 7k Unique Crime Articles](https://www.kaggle.com/)  
> Download the CSV and place it in the project root as `7k Unique crime articles.csv` before running the notebook.

---

## ⚙️ How It Works

1. **Preprocessing** — HTML tag removal, punctuation removal, lowercasing
2. **Vectorization** — Top 5,000 words extracted using `CountVectorizer` (English stopwords removed)
3. **Similarity Matrix** — Pairwise cosine similarity computed across all article headings
4. **Recommendation** — Given a keyword, finds the closest matching heading and returns the top 5 similar articles

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/crime-recommendation.git
cd crime-recommendation
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add the dataset
Download the dataset from Kaggle and place it in the project folder:
```
7k Unique crime articles.csv
```

### 4. Run the notebook
```bash
jupyter notebook crime_articles_recommendation_system.ipynb
```

---

## 🧪 Example Usage

```python
recommend('murder')
# Output: Top 5 similar article headings related to murder
```

---

## 🛠 Tech Stack

- Python 3
- Pandas, NumPy
- Scikit-learn (CountVectorizer, Cosine Similarity)
- NLTK (Tokenization, Stemming, Lemmatization)
- TextBlob
- Plotly + Cufflinks (Visualization)

---

## 📈 Future Improvements

- [ ] Use TF-IDF instead of CountVectorizer for better weighting
- [ ] Include `content_summary` in similarity computation
- [ ] Deploy as a Streamlit web app
- [ ] Add similarity scores to output

---

## 👤 Author

**Your Name**  
[GitHub](https://github.com/YOUR_USERNAME) · [LinkedIn](https://linkedin.com/in/YOUR_USERNAME)
