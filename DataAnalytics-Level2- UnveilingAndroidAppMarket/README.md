# Unveiling the Android App Market - Data Analytics Project

## Overview
This project is a comprehensive data analytics analysis of the Google Play Store Android application market. It combines app metadata and user review data to uncover insights about app performance, pricing strategies, user sentiment, and market trends.

**Project Level:** OIBSIP Data Analytics Level 2  
**Focus:** Data Cleaning, Exploratory Data Analysis (EDA), Statistical Analysis, Sentiment Analysis

---

## 📊 Project Objectives

1. **Data Cleaning & Preprocessing**
   - Handle missing values and outliers
   - Standardize data types (string conversions, date formatting)
   - Clean categorical variables

2. **Market Analysis**
   - Identify top-performing genres and categories by total installations
   - Analyze pricing patterns between free and paid applications
   - Study app ratings distribution and performance metrics

3. **User Sentiment Analysis**
   - Extract sentiment polarity from user reviews
   - Correlate user sentiment with app installation metrics
   - Identify relationships between review sentiment and app success

4. **Performance Metrics**
   - Analyze relationships between app ratings and installations
   - Study temporal trends in app updates and releases
   - Compare paid vs. free app ratings

---

## 📁 Dataset Description

### `apps.csv`
**Main Google Play Store dataset** containing metadata for Android applications.

**Key Columns:**
- `App` - Application name
- `Category` - App category (e.g., Games, Productivity, Social)
- `Rating` - Average user rating (1-5 stars)
- `Reviews` - Number of reviews
- `Installs` - Total number of installations
- `Type` - App type (Free or Paid)
- `Price` - Price in USD (for paid apps)
- `Content Rating` - Age rating (e.g., Teen, Everyone)
- `Genres` - Associated genres
- `Last Updated` - Date of last update
- `Android Ver` - Minimum Android version required

### `user_reviews.csv`
**User review dataset** containing detailed review information for apps.

**Key Columns:**
- `App` - Application name (links to apps.csv)
- `Translated_Review` - User review text (translated to English)
- `Sentiment_Polarity` - Sentiment score (-1 to 1)
- `Sentiment` - Sentiment classification (Positive, Neutral, Negative)

---

## 🔧 Data Preprocessing Steps

### 1. Data Type Conversions
- **Installs**: Removed commas and '+' symbols, converted to integer
- **Price**: Removed '$' symbol, converted to float
- **Categorical Variables**: Type, Content Rating, Genres, Category converted to category dtype
- **Dates**: Last Updated converted to datetime format

### 2. Missing Value Handling
- Filled missing Rating values with median
- Filled missing Size values with median
- Removed rows with missing Android version and current version
- Dropped rows with all null values in review dataset
- Removed rows missing translated review text

### 3. Data Standardization
- Converted all column names to lowercase with underscores
- Standardized categorical variable format

---

## 📈 Key Analyses Performed

### 1. Genre & Category Analysis
- **Pie Charts**: Share of total installs by top 5 genres and categories
- **Findings**: Identifies which app categories dominate the market by download volume

### 2. Rating Distribution
- **Histogram**: Distribution of app ratings with kernel density estimation
- **Box Plot**: Identification of rating outliers

### 3. Pricing Analysis
- **Free vs. Paid**: Price distribution comparison
- **Outlier Detection**: Identified expensive apps (>$10)
- **Category Pricing**: Average price by app category for paid apps
- **Rating Correlation**: Impact of price on app ratings

### 4. Installation Metrics
- **Box Plot Analysis**: Installation distribution (log scale for clarity)
- **Correlation Study**: Relationship between rating and installations
- **Sentiment Impact**: How user review sentiment correlates with app success

### 5. Temporal Analysis
- **Update Trends**: App update frequency by year
- **Time Series**: Identify trends in app development and maintenance

### 6. Sentiment Analysis
- **TextBlob Integration**: Automated sentiment polarity extraction
- **Sentiment Groups**: Categorization into Negative, Neutral, Positive
- **Performance Metrics**: Average installations by sentiment group
- **Correlation Analysis**: Statistical relationship between sentiment and installs

---

## 🛠️ Technologies & Libraries

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **TextBlob** - Sentiment analysis and natural language processing

---

## 🚀 How to Use

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn textblob
```

### Running the Analysis
1. Open `Project2.ipynb` in Jupyter Notebook or VS Code
2. Ensure `apps.csv` and `user_reviews.csv` are in the same directory
3. Execute cells sequentially from top to bottom
4. Visualizations will display inline

### Notebook Structure
- **Cells 1-8**: Import libraries and load data
- **Cells 9-23**: Data type conversions and preprocessing
- **Cells 24-35**: Initial data exploration and cleaning
- **Cells 36-45**: Genre and category analysis with visualizations
- **Cells 46-60**: Rating and price distribution analysis
- **Cells 61-62**: Temporal analysis of app updates
- **Cells 63-end**: Sentiment analysis and correlation studies

---

## 💡 Key Findings

### Market Insights
- **Top Genres**: Games and Communication dominate by installation volume
- **Pricing**: ~97% of apps are free; paid apps average $3.99
- **Ratings**: Most apps are rated 4.0-4.5 stars
- **Updates**: Active development correlates with higher ratings

### Sentiment & Performance
- **Positive Sentiment**: Apps with positive reviews show higher installations
- **Rating-Install Correlation**: Strong correlation between app rating and download success
- **Review Impact**: High-quality reviews drive user acquisition

---

## 📊 Visualizations Generated

- Pie charts: Market share by genre and category
- Histograms: Rating and price distributions
- Box plots: Outlier detection for installations and prices
- Scatter plots: Rating vs. Installs, Sentiment vs. Installs
- Bar charts: Category pricing, sentiment impact analysis
- Time series: App update trends over years

---

## 🔍 Potential Applications

1. **App Publishers**: Optimize pricing and update strategies
2. **Market Researchers**: Understand app market dynamics
3. **Investors**: Identify high-performing app categories
4. **Data Scientists**: Practice EDA and sentiment analysis techniques

---

## 📝 Notes

- File paths in the notebook may reference original internship task location (`C:\Internship_task2\`)
- Update paths as needed for your local environment
- TextBlob provides basic sentiment analysis; consider advanced NLP models for production use
- Data is based on Google Play Store snapshot; real-time data may vary

---

## 👤 Project Information

**Course:** OIBSIP Data Analytics Level 2  
**Type:** Exploratory Data Analysis (EDA) Project  
**Status:** Complete Analysis

---

## 📚 References

- Google Play Store Dataset
- TextBlob Documentation: https://textblob.readthedocs.io/
- Pandas Documentation: https://pandas.pydata.org/
- Seaborn Documentation: https://seaborn.pydata.org/

---

**Last Updated:** 2026-01-14
