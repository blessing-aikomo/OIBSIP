# Google Play Store Analysis

## Oasis Infobyte Data Analytics Internship
**Track:** Data Analytics  
**Level:** Level 2  
**Task:** Task 4 – Google Play Store Analysis

## 1. Project Overview
This project analyses Google Play Store applications and user reviews to identify patterns in app categories, ratings, installations, pricing, sizes, content ratings and user sentiment.

## 2. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 3. Datasets
Two datasets were used:
- Google Play Store Apps Dataset
- Google Play Store User Reviews Dataset

## 4. Data Cleaning
The cleaning process included:
- Removing duplicate records.
- Handling missing values.
- Converting numeric columns to appropriate data types.
- Cleaning app prices and installation counts.
- Converting app sizes to megabytes.
- Converting update dates to datetime format.
- Correcting one malformed app record using plausible field mappings.
- Removing review records with missing values in essential analysis columns.

Missing app ratings and sizes were retained rather than filled with invented values.

## 5. Exploratory Data Analysis
The analysis covered:
- App category distribution.
- App ratings.
- Free versus paid applications.
- Most installed applications.
- Average ratings by category.
- Paid app price distribution.
- User review sentiment.
- Sentiment polarity and subjectivity.
- App size distribution.
- Content rating distribution.
- App update years.
- Total installations by category.

## 6. Key Findings
- Family had the highest number of apps in the dataset.
- The average app rating was approximately 4.19.
- Free apps significantly outnumbered paid apps.
- Game apps recorded the highest total installations.
- Positive reviews were the largest sentiment group, with 19,015 reviews.
- The average app size was approximately 21.29 MB.
- Everyone was the most common content rating.
- Most apps were last updated in 2018.

## 7. Project Structure
- `DataAnalytics-L2-GooglePlayStoreAnalysis.ipynb` – Analysis notebook.
- `cleaned_googleplaystore.csv` – Cleaned app dataset.
- `cleaned_googleplaystore_reviews.csv` – Cleaned reviews dataset.
- `charts/` – Contains 13 data visualisations.

## 8. Limitations
- Some app ratings and sizes were missing.
- Some review records were removed due to missing information.
- The dataset is historical, with most app updates recorded up to 2018.
- One malformed record was manually corrected using plausible field mappings.

## 9. Conclusion
This project provided practical experience in data cleaning, exploratory data analysis, sentiment analysis and data visualisation using Python. It also demonstrated how app store data can be used to understand application trends and user feedback.