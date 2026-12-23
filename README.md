# 🎬 Anime Data Analysis & Recommendation System

**👤 Prepared by:** Rana Yasser Younis
Data Analyst | Ain Shams University Graduate

## 🚀 Project Overview
This project explores a dataset of 17,562 anime titles to understand what is associated with higher scores and popularity, predict scores, and recommend similar shows.

## 🛠️ Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn (Gradient Boosting)
- **Text Processing & Similarity:** TfidfVectorizer, Cosine Similarity

## 📊 Key Features

### 1. Exploratory Data Analysis
- **Source Impact:** Compared average scores across source materials.
- **Studio Performance:** Ranked studios with more than 30 scored titles.
- **Audience & Trends:** Analyzed content ratings, scores over the years, and genre popularity.

### 2. Score Prediction
- Built a Gradient Boosting regression pipeline.
- Used only information known before release: type, source, rating, studio and episode count.
- Test R²: **0.48**.

### 3. Recommendation System
- Content-based filtering on genres using TF-IDF and cosine similarity.

## 📈 Key Insights
- Light novel (7.06), Manga (6.92) and Novel (6.86) adaptations have the highest average scores.
- Wit Studio, Bones and White Fox lead the studio ranking, with small gaps.
- 72% of the most-followed quarter of scored anime score above 7.
- About 71% of rated titles are PG-13 or G.

## 🧹 Data Notes
29% of titles have no score and are excluded from score-based analysis and modeling.

## ▶️ How to Run
1. Download `anime.csv` and place it in the same folder as the notebook.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Open the notebook and run all cells.





