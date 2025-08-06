
# 🧠 ADHD Reddit Sentiment Analysis

## 📌 Introduction
This project analyzes community sentiment around ADHD by scraping the **top 50 hot posts** from the [r/ADHD](https://www.reddit.com/r/ADHD/) subreddit using the Reddit API (PRAW). It applies sentiment analysis using the VADER model from NLTK to score each post based on emotional tone.

The goal is to understand the sentiment distribution of trending ADHD discussions and visualize the results using Power BI.

---

## 📊 Exploratory Data Analysis (EDA)
- Reddit data was collected via PRAW, extracting post **titles** and analyzing their tone using VADER.
- Each post includes four sentiment scores:
  - **Positive**
  - **Negative**
  - **Neutral**
  - **Compound** (aggregated score)
- Posts were labeled into sentiment categories:
  - **Positive**: Compound ≥ 0.2  
  - **Negative**: Compound ≤ -0.2  
  - **Neutral**: Between -0.2 and 0.2

---

## 🧪 Modeling
- The **VADER SentimentIntensityAnalyzer** was used, which is a lexicon and rule-based sentiment analysis tool optimized for social media texts.
- Only **post titles** were used for analysis due to API rate limits and simplicity.
- Sentiment labels were assigned based on compound score thresholds.

---

## 🔧 Tuning
- Default VADER lexicon and scoring logic was used with no hyperparameter tuning.
- Thresholds for classification were manually adjusted from the default:
  - VADER default: ±0.05 for neutral  
  - Custom thresholds: ±0.2 for more distinct sentiment boundaries

---

## 📈 Interpretation & Visualization
- A Power BI dashboard was created to visualize:
  - Sentiment distribution (Positive, Negative, Neutral)
  - Most positive and most negative posts
  - Compound score breakdown by post
  - Interactive filters and slicers

Dashboard File: [`ADHD Sentiment Analysis Dashboard.pbix`](./ADHD%20Sentiment%20Analysis%20Dashboard.pbix)

---

## 📁 Files Included
- `Reddit_ADHD_Sentiment_Analysis.ipynb`: Python notebook for scraping and sentiment labeling.
- `ADHD Sentiment Analysis Dashboard.pbix`: Power BI file for visual analysis and storytelling.

---

## 🚀 How to Run
1. Clone the repository and open the Jupyter notebook.
2. Run the notebook to scrape data and export sentiment scores.
3. Open the `.pbix` file in Power BI Desktop to explore the visual dashboard.
