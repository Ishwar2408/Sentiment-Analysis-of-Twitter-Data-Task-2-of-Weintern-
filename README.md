# 🐦 Twitter Sentiment Analysis

A complete **Sentiment Analysis project on Twitter data** using **Python** and **VADER Sentiment Analyzer**.
This project classifies tweets into **Positive**, **Negative**, or **Neutral** sentiments and visualizes public opinion.

---

## 📌 Features

* Load Twitter data from a CSV file
* Perform sentiment analysis using NLP techniques
* Classify tweets into Positive / Negative / Neutral
* Visualize sentiment distribution using charts
* Export results to a new CSV file

---

## 🛠️ Tech Stack

* **Python**
* **Pandas** – data handling
* **NLTK (VADER)** – sentiment analysis
* **Matplotlib** – visualization

---

## 📁 Project Structure

```
Twitter-Sentiment-Analysis/
│
├── twitter_sentiment_sample.csv   # Input dataset
├── twitter_sentiment_result.csv   # Output with predicted sentiments
├── sentiment_analysis.py          # Main Python script
├── README.md                      # Project documentation
```

---

## 📄 Dataset

**File:** `twitter_sentiment_sample.csv`

**Columns:**

* `tweet_id` – Unique identifier
* `tweet_text` – Tweet content
* `sentiment` – Original sentiment label (optional)

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/twitter-sentiment-analysis.git
cd twitter-sentiment-analysis
```

### 2️⃣ Install Dependencies

```bash
pip install pandas nltk matplotlib
```

### 3️⃣ Download VADER Lexicon

```python
import nltk
nltk.download('vader_lexicon')
```

---

## ▶️ Usage

Run the sentiment analysis script:

```bash
python sentiment_analysis.py
```

After execution:

* Sentiment results are saved to `twitter_sentiment_result.csv`
* A pie chart displays sentiment distribution

---

## 🧠 Sentiment Classification Logic

VADER generates a **compound score** for each tweet:

* `compound ≥ 0.05` → **Positive**
* `compound ≤ -0.05` → **Negative**
* Otherwise → **Neutral**

---

## 📊 Sample Output

| Tweet                   | Predicted Sentiment |
| ----------------------- | ------------------- |
| "I love this airline!"  | Positive            |
| "Worst experience ever" | Negative            |

---

## 🚀 Applications

* Brand reputation monitoring
* Product review analysis
* Customer feedback analysis
* Social media opinion mining

---

## 📌 Future Improvements

* Machine Learning models (Naive Bayes, SVM)
* Deep Learning (LSTM, BERT)
* Real-time Twitter API integration
* Dashboard using Streamlit

---

## 👨‍🎓 Author

**Ishwar Nagalwad**
B.Tech – Artificial Intelligence & Data Science

---

## ⭐ Support

If you like this project, please ⭐ the repository and share it!
