# 🍽️ Zomato Restaurant Data Analysis

> A complete Exploratory Data Analysis (EDA) project on the Zomato Restaurant Dataset using Python, Pandas, Matplotlib, and Seaborn to uncover customer preferences, restaurant trends, pricing patterns, and business insights.

---

## 📌 Project Overview

The restaurant industry generates massive amounts of data every day through customer reviews, ratings, pricing, cuisines, and restaurant features. This project analyzes the **Zomato Restaurant Dataset** to understand what factors contribute to restaurant success and customer satisfaction.

The dataset contains over **211,944 restaurant records** collected from the Zomato platform. Before analysis, the data was thoroughly cleaned and transformed to improve its quality and reliability.

The objective of this project is to convert raw restaurant data into meaningful business insights through data cleaning, exploratory data analysis (EDA), and visualization.

---

# 🎯 Objectives

- Analyze restaurant ratings
- Identify factors affecting restaurant success
- Study customer preferences
- Analyze cuisine popularity
- Compare restaurant pricing
- Explore city-wise restaurant distribution
- Understand relationships between important variables
- Generate business insights for restaurants and customers

---

# 📊 Dataset Information

| Feature | Details |
|---------|---------|
| Dataset | Zomato Restaurant Dataset |
| Records | 211,944+ |
| Columns | 26 |
| Data Type | Restaurant Information |
| Source | Zomato |

The dataset contains information such as:

- Restaurant Name
- City
- Country
- Cuisines
- Ratings
- Votes
- Price Range
- Average Cost for Two
- Online Delivery
- Table Booking
- Timings
- Address
- Zipcode
- Restaurant Features

---

# 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 📂 Project Workflow

```
Raw Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Data Preprocessing
      │
      ▼
Exploratory Data Analysis (EDA)
      │
      ▼
Data Visualization
      │
      ▼
Business Insights
```

---

# 🧹 Data Cleaning

The raw dataset contained several inconsistencies that were cleaned before analysis.

### Missing Values

Handled missing values in columns like:

- Zipcode
- Address
- Timings
- OpenTable Support

### Duplicate Records

- Identified duplicate rows
- Removed duplicate entries

### Data Standardization

- Standardized cuisines
- Standardized timing format
- Corrected inconsistent values
- Converted appropriate data types

---

# 📈 Exploratory Data Analysis

The project includes multiple visualizations to better understand restaurant trends.

## 📊 Rating Distribution

- Most restaurants have ratings between **3.0 – 4.2**
- Very few restaurants exceed **4.8**
- Many restaurants remain unrated

---

## 🍛 Most Popular Cuisines

Top cuisines include:

1. North Indian
2. Chinese
3. Fast Food
4. Desserts
5. Beverages
6. South Indian

North Indian cuisine dominates the restaurant market.

---

## ⭐ Cuisine Count vs Rating

Analysis shows:

- Restaurants offering more cuisines tend to receive slightly better ratings.
- However, cuisine variety alone does not guarantee success.

---

## 💰 Price Range Analysis

Findings include:

- Higher price range restaurants have higher average costs.
- Premium restaurants show greater price variation.
- Budget restaurants have more consistent pricing.

---

## 🏙️ Top Cities

Cities with the highest number of restaurants:

- Bangalore
- Mumbai
- Pune
- Chennai

These metropolitan cities dominate the restaurant ecosystem.

---

## 🔥 Correlation Analysis

A correlation heatmap was used to identify relationships among numerical features.

Key findings:

- Strong positive correlation between **Average Cost** and **Price Range**
- Weak positive relationship between Ratings and Votes
- Restaurant success depends on multiple factors rather than one single feature

---

# 📊 Key Insights

✅ Most restaurants receive ratings between **3.0 and 4.5**

✅ North Indian cuisine is the most popular cuisine.

✅ Bangalore has the highest number of restaurants.

✅ Premium restaurants generally have better ratings.

✅ Customer votes positively influence ratings.

✅ Offering multiple cuisines slightly improves customer satisfaction.

✅ Pricing alone does not determine restaurant success.

✅ Customer engagement plays an important role in restaurant popularity.

---

# 📉 Visualizations Included

- Rating Distribution Histogram
- Top Cuisines Bar Chart
- Cuisine Count vs Rating Scatter Plot
- Cost Distribution Box Plot
- Top Cities Bar Chart
- Correlation Heatmap

---

# 💼 Business Recommendations

Based on the analysis:

- Improve customer engagement to receive more ratings and reviews.
- Offer diverse cuisines where feasible.
- Focus on service quality rather than pricing alone.
- Expand restaurant presence in high-demand metropolitan cities.
- Encourage customers to leave reviews for better visibility.
- Optimize pricing according to market demand.

---

# 📚 Learning Outcomes

This project strengthened my understanding of:

- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis
- Data Visualization
- Statistical Analysis
- Correlation Analysis
- Business Insight Generation
- Real-world Data Analytics

---

# 🚀 Future Improvements

- Build an interactive Power BI Dashboard
- Create Tableau Dashboard
- Predict restaurant ratings using Machine Learning
- Restaurant Recommendation System
- Customer Sentiment Analysis using NLP
- Interactive Streamlit Web App

---

# 📁 Project Structure

```
Zomato-Analysis/
│
├── Dataset/
│   └── zomato.csv
│
├── Notebook/
│   └── Zomato_Analysis.ipynb
│
├── Images/
│   ├── rating_distribution.png
│   ├── top_cuisines.png
│   ├── cuisine_vs_rating.png
│   ├── price_distribution.png
│   ├── top_cities.png
│   └── correlation_heatmap.png
│
├── Report/
│   └── Zomato_Analysis_Report.pdf
│
├── README.md
└── requirements.txt
```

---

# 📌 Conclusion

This project demonstrates how data analytics can transform raw restaurant data into meaningful business insights. By performing comprehensive data cleaning, exploratory data analysis, and visualization, the project reveals patterns in customer behavior, cuisine preferences, pricing strategies, and restaurant performance.

The insights generated from this analysis can help restaurant owners optimize business decisions, improve customer satisfaction, and better understand market trends. It also serves as a practical example of applying Python for real-world data analytics projects.


If you found this project helpful, consider giving it a ⭐ on GitHub!

---
