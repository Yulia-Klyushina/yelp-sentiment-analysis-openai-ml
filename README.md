# yelp-sentiment-analysis-openai-ml
Sentiment analysis using OpenAI GPT-4.1-mini vs Logistic Regression
This project compares two approaches to sentiment analysis using real Yelp review data:

1. **Traditional ML pipeline** (TF-IDF + Logistic Regression)  
2. **OpenAI GPT-4.1-mini model** for AI-powered sentiment classification  

**Business Problem**

Companies with large volumes of customer feedback (Yelp reviews, Google Reviews, call center logs, surveys) need to understand customer sentiment at scale:

How many reviews are Positive / Neutral / Negative?

What themes dominate negative reviews?

How does customer sentiment change over time?

Which locations or products receive the most complaints?

Manual review is slow and expensive.

📂 2. Data

Dataset: Yelp Academic Dataset (Review subset)
Source: https://www.yelp.com/dataset

Used fields:

Column	Description
review_id	Review ID
user_id	User ID
business_id	Business ID
stars	Rating (1–5)
text	Review text
date	Timestamp

Dataset sample size used in this project: 10,000 reviews (filtered from full dataset for speed).
The goal is to demonstrate how modern LLMs outperform classical NLP models on real-world, messy text data.

---

## 🧠 Why Use AI for Sentiment Analysis?

Traditional NLP models require:

- text preprocessing  
- tokenization  
- stopwords removal  
- TF-IDF feature engineering  
- classifier training  
- manual tuning
Even with significant preparation, they still struggle with:

- sarcasm  
- mixed sentiment  
- long context  
- subtle tone differences  
- unseen vocabulary

  *LLMs remove all these limitations:**

✔ Zero preprocessing  
✔ Understand context and nuance  
✔ Produce highly accurate sentiment labels  
✔ Handle long reviews  
✔ Explain reasoning (optional)  
✔ Perform robustly on small datasets  
✔ Adapt easily to new domains (restaurants, products, services)

This matches current industry practice:  
**AI-powered text analysis replaces traditional NLP pipelines.**
## ⚖️ Traditional ML vs OpenAI API

### 🔷 **1. Traditional ML (TF-IDF + Logistic Regression)**

**Pros**
- Fast and inexpensive  
- Easy to train  
- Baseline for comparison  

**Cons**
- Fails with Neutral class  
- Sensitive to data imbalance  
- Cannot understand sarcasm or mixed tone  
- Requires preprocessing  
- Quality heavily depends on training data  

**Observed findings in this project:**
- Model reached ~72% accuracy  
- But predicted almost all reviews as *Positive*  
- Completely failed to classify *Neutral* and *Negative*

This demonstrates the limitations of feature-based models on real text.

---

### 🔶 **2. OpenAI GPT-4.1-mini**

**Pros**
- Accurately identifies Positive, Negative, and Neutral sentiment  
- Handles context, nuance, and mixed opinions  
- No training or preprocessing needed  
- Works well even on small datasets  
- Robust to noisy / slang-heavy text  

**Cons**
- API cost (but extremely low for this task)  
- Needs internet access and API key  

**Observed performance:**
- Correctly identifies tone even for ambiguous reviews  
- Handles sentences like:  
  *“The food was amazing, but the service was painfully slow…”*  
- Recognizes subtle positive/negative shifts  
- Ideal for production use

---

## 💰 Cost Analysis — How Much Does OpenAI Actually Cost?

Model used: **gpt-4.1-mini**  
Price: **$0.15 per 1 million tokens**

### 📘 Average Yelp review length:
50–120 tokens  
Let’s take **100 tokens per review** for estimation.

### 📊 Cost to process 10,000 reviews:
10,000 reviews × 100 tokens = 1,000,000 tokens
1,000,000 tokens = $0.15
### ✅ **Total cost for 10K reviews: $0.15**  
(15 cents!)

### 📌 Cost for this entire project:
Processing ~300–500 reviews costs **less than $0.01**.

### Conclusion:
**Sentiment analysis at scale with OpenAI API is dramatically cheaper than training and maintaining ML models.**

---

## 🏢 Business Use Cases

### ✔ Customer Feedback Analysis
Automatically classify sentiment in:
- product reviews  
- app reviews  
- restaurant feedback  
- support tickets  

### ✔ Brand Monitoring
Track sentiment shifts in:
- social media posts  
- comments  
- user discussions  
- NPS follow-up text  

### ✔ Voice of Customer (VoC)
Identify:
- recurring complaints  
- praise  
- trends in customer satisfaction  
- emerging issues  

### ✔ Quality Assurance & Support
Analyze tone in:
- chat logs  
- call transcripts  
- email support conversations  

### ✔ Marketing Insights
Measure customer reaction to:
- campaigns  
- new features  
- product changes  

**LLMs allow companies to extract insights from text at scale with minimal engineering.**

---

# 🧪 Methods Used

- Python / Pandas  
- TF-IDF Vectorization  
- Logistic Regression  
- OpenAI GPT-4.1-mini  
- WordCloud  
- Seaborn / Matplotlib  
- tqdm  
- Jupyter Notebook  

---

## ✨ Summary

- Traditional ML worked as a baseline but struggled with real-world text and class imbalance.  
- OpenAI GPT-4.1-mini delivered far superior accuracy, nuance, and generalization.  
- API cost is extremely low — large-scale sentiment analysis is affordable even for startups.  
- LLM-powered sentiment analysis is now the preferred approach in modern data workflows.

---

