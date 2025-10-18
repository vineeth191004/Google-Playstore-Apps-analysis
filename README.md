# 📊 Google Play Store Apps & Reviews Analysis

## 🧠 Overview
This project performs **data cleaning, exploratory data analysis (EDA), and sentiment aggregation** on two related datasets:
- **`google_playstore.csv`** — App metadata (ratings, installs, genres, size, etc.)
- **`google_playstore_reviews.csv`** — User reviews with sentiment scores and polarity

The goal is to understand the relationship between app performance metrics (like installs and ratings) and user sentiment, while producing key insights such as:
- Average rating per app category  
- Top 10 most installed apps  
- Top 5 most common genres  

---

## 📁 Dataset Description

### 1. `google_playstore.csv`
| Column | Description |
|:--|:--|
| **App** | Name of the application |
| **Category** | App category (e.g., ART_AND_DESIGN, GAME, etc.) |
| **Rating** | Average user rating (0–5) |
| **Reviews** | Number of user reviews |
| **Size** | App size (in MB or KB) |
| **Installs** | Number of installs |
| **Type** | Free or Paid |
| **Price** | Price of the app |
| **Content Rating** | Target audience rating |
| **Genres** | App genres (can include multiple separated by `;`) |
| **Last Updated**, **Current Ver**, **Android Ver** | Metadata fields |

### 2. `google_playstore_reviews.csv`
| Column | Description |
|:--|:--|
| **App** | App name (for linking with main dataset) |
| **Translated_Review** | Cleaned user review text |
| **Sentiment** | Sentiment label (Positive, Neutral, Negative) |
| **Sentiment_Polarity** | Polarity score (range: -1 to +1) |
| **Sentiment_Subjectivity** | Subjectivity score (range: 0–1) |

---

## ⚙️ Features of the Notebook

The notebook includes:

1. **Data Cleaning**
   - Fixes invalid ratings (e.g., >5)
   - Converts numeric columns (`Reviews`, `Price`, `Installs`, `Size`)
   - Handles missing values in categorical and numeric features
   - Fills missing ratings based on average rating of the same installs category

2. **Data Transformation**
   - Converts `Size` to MB
   - Converts `Installs` to integer and creates install-level categories
   - Removes duplicates and corrupted rows

3. **Sentiment Aggregation**
   - Cleans review text data and removes nulls
   - Aggregates average polarity and subjectivity by app
   - Merges sentiment information into main dataset

4. **Exploratory Data Analysis (EDA)**
   - Distribution plots for ratings, installs, and reviews
   - Correlation analysis between installs and reviews
   - Boxplots and scatter plots to visualize relationships

5. **Expected Outputs**
   - ✅ Average rating per app category  
   - ✅ Top 10 most installed apps  
   - ✅ Top 5 most common genres  

---

## 📈 Expected Outputs

### 1️⃣ Average Rating by Category
Displays a sorted list of the mean rating per app category.

### 2️⃣ Top 10 Most Installed Apps
Lists the most downloaded apps with their category and rating.

### 3️⃣ Top 5 Most Common Genres
Counts the five most frequent genres (split by `;`).

---

## 🧰 Requirements

You can install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn scipy
