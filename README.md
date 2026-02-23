# Emotion Detection using NLTK & VADER

A simple Python project that performs **emotion detection** using sentiment analysis with the VADER (Valence Aware Dictionary and sEntiment Reasoner) model from the NLTK library.

This script analyzes input text, calculates sentiment polarity scores, and classifies the overall emotion into predefined categories such as Joy, Sadness, Anger, Neutral, or Mixed emotions.

---

## 📌 Features

* Uses VADER Sentiment Analyzer
* Calculates polarity scores (positive, negative, neutral, compound)
* Classifies emotion based on compound score thresholds
* Lightweight and beginner-friendly implementation

---

## 🛠️ Technologies Used

* Python 3
* NLTK (Natural Language Toolkit)
* VADER Sentiment Analyzer

---

## 📦 Installation

1. Clone the repository:

```bash
git clone https://github.com/AbdullahAli2005/sentiment_analyzer.git
cd sentiment_analyzer
```

2. Install dependencies:

```bash
pip install nltk
```

3. Run the script:

```bash
python main.py
```

---

## 📥 NLTK Resource Downloads

The script automatically downloads required NLTK datasets:

* vader_lexicon
* stopwords
* punkt

If needed manually, run:

```python
import nltk
nltk.download("vader_lexicon")
nltk.download("stopwords")
nltk.download("punkt")
```

---

## 🧠 How It Works

1. The `SentimentIntensityAnalyzer` calculates four sentiment scores:

   * **Positive (pos)**
   * **Negative (neg)**
   * **Neutral (neu)**
   * **Compound (overall sentiment score between -1 and +1)**

2. Emotion is classified based on the compound score:

| Compound Score       | Emotion        |
| -------------------- | -------------- |
| ≥ 0.5                | Joy            |
| ≤ -0.5               | Sadness        |
| High Negative (>0.5) | Anger          |
| High Neutral (>0.7)  | Neutral        |
| Otherwise            | Mixed Emotions |

---

## 🧪 Example

Input Text:

```
I am so happy today! The weather is beautiful, and everything is going well. I feel very positive and motivated!
```

Output:

```
Sentiment Scores: {'neg': 0.0, 'neu': 0.45, 'pos': 0.55, 'compound': 0.93}
Detected Emotion: Joy
```

---


## 📜 License

This project is open-source and free to use for educational purposes.


Feel free to fork, contribute, and improve this project!
