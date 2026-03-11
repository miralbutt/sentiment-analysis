# 💬 Sentiment Analysis — Product Review NLP

**Author:** Miral Butt | Data Analyst | MPhil Statistics, LCWU Lahore

---

## 🎯 Project Overview

E-commerce companies receive thousands of reviews daily. Manually reading them is impossible. This project builds an **NLP pipeline** to automatically classify customer reviews as **Positive**, **Negative**, or **Neutral** — helping businesses understand customer satisfaction at scale.

---

## 📁 Project Structure

```
sentiment-analysis/
│
├── Sentiment_Analysis_NLP.ipynb   # Main analysis notebook
├── eda_sentiment.png              # EDA visualizations
├── model_comparison.png           # Model results
└── README.md                      # Project documentation
```

---

## 🔍 What's Inside

### Pipeline
```
Raw Text → Cleaning → TF-IDF Vectorization → ML Model → Prediction
```

### Models Compared
| Model | Accuracy |
|---|---|
| Naive Bayes | ~75% |
| Logistic Regression | ~82% |
| Random Forest | ~84% ✅ Best |

### Key Features
- Text cleaning & preprocessing (stopword removal, normalization)
- **TF-IDF with bigrams** (ngram_range 1-2)
- 3 ML models compared with full evaluation
- **Live prediction** on new reviews
- Business recommendations

---

## 🛠️ Tools & Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-blueviolet?style=flat)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

- **Python** — Core language
- **Scikit-learn** — TF-IDF + ML models
- **Pandas & NumPy** — Data handling
- **Matplotlib & Seaborn** — Visualization

---

## 🚀 How to Run

```bash
git clone https://github.com/miralbutt/sentiment-analysis.git
pip install pandas scikit-learn matplotlib seaborn jupyter
jupyter notebook Sentiment_Analysis_NLP.ipynb
```

---

## 🔮 Live Prediction Example

```python
predict("This product is absolutely amazing! Best purchase ever.")
# ✅ Positive

predict("Terrible quality. Broke after one day.")
# ❌ Negative
```

---

## 📬 Contact

**Miral Butt**
📧 miralb246@gmail.com
🔗 [GitHub Profile](https://github.com/miralbutt)
