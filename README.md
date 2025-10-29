# 📰 Fake News Detection using Machine Learning

> An **AI-driven fake news detection system** that analyzes online articles to identify false or misleading information.  
> Built with **machine learning** and **natural language processing (NLP)** to promote accuracy, transparency, and trust in digital media.

---

## 📘 Project Overview
This project aims to combat misinformation in online media by developing an intelligent model that can distinguish **real news** from **fake news**.  
It leverages NLP and machine learning techniques to detect linguistic and structural patterns that correlate with credibility or deception.  

With a clean training pipeline and multiple algorithm comparisons, this project demonstrates how AI can improve digital information integrity.

---

## ⚡ Key Highlights
- **Dataset:** 6,335 balanced news articles (3,171 real, 3,164 fake)  
- **Feature Engineering:** TF-IDF vectorization  
- **Top Model:** Passive Aggressive Classifier — **94.47% accuracy**  
- **Libraries:** scikit-learn, NLTK, BeautifulSoup, pandas, NumPy  
- **Platform:** Google Colab (no local setup required)

---

## 🧠 Workflow
1. **Data Cleaning:** Remove HTML tags, punctuation, and special characters using `BeautifulSoup` and regex.  
2. **Preprocessing:** Lowercasing, stopword removal, and token normalization using NLTK.  
3. **Feature Extraction:** Convert text to numerical features via **TF-IDF vectorizer**.  
4. **Model Training:** Compare algorithms — k-NN, Random Forest, Decision Tree, Gradient Boosting, and Passive Aggressive.  
5. **Evaluation:** Compute accuracy, precision, recall, F1-score, and training time.  

---

## 🏆 Model Performance

| Rank | Algorithm | Accuracy | Notes |
|------|------------|-----------|-------|
| 🥇 | Passive Aggressive | **94.47%** | Best accuracy & scalable |
| 🥈 | Gradient Boosting | 93.00% | Strong generalization |
| 🥉 | Random Forest | 91.08% | Fastest training |
| 4️⃣ | Decision Tree | **89.25%** | Reliable baseline model |
| 5️⃣ | k-NN (K=1) | 83.03% | High computation time |

---

## 🚀 How to Run
You can run this notebook directly in **Google Colab** — no installation needed.

1. Click **“Open in Colab”** at the top of this notebook.  
2. Run all cells sequentially to:
   - Preprocess the dataset  
   - Train the models  
   - Evaluate accuracy and visualize results  

---

## 🔍 Insights
- Balanced dataset ensures fair model performance  
- Fake news titles usually have **50–100 characters**, real ones **40–80**  
- TF-IDF provides the best feature representation for textual classification  
- Passive Aggressive algorithm achieves high speed and accuracy balance  

---

## 🧩 Challenges & Solutions

| Challenge | Solution |
|------------|-----------|
| Unstructured and noisy text | Applied advanced text preprocessing with HTML cleaning, normalization, and stopword removal |
| Feature representation | Used TF-IDF vectorization to retain meaningful linguistic patterns |
| Model generalization | Tested multiple algorithms to optimize both accuracy and computational cost |

---

## 📊 Dataset Summary
- **Total Articles:** 6,335  
- **Real News:** 3,171  
- **Fake News:** 3,164  
- **Balanced Distribution** ✅  
- **Patterns Observed:**  
  - Fake titles: 50–100 characters  
  - Real titles: 40–80 characters  
  - Real articles: typically ≤10,000 characters  

---

## 🧩 Technologies Used

| Category | Tools |
|-----------|-------|
| Language | Python |
| Libraries | scikit-learn, pandas, numpy, nltk, BeautifulSoup4 |
| NLP & Feature Extraction | TF-IDF Vectorizer |
| Visualization | matplotlib, seaborn |
| Dataset | Kaggle Fake News dataset (6,335 articles) |

---

## 🧾 Future Enhancements
- Incorporate **LSTM** or **BERT** for deep contextual understanding  
- Add **web interface** for real-time fake news detection  
- Explore **ensemble stacking** for better generalization  

---
