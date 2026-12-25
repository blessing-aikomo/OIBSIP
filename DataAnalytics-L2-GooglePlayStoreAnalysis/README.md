# Google Play Store Analysis

## Oasis Infobyte Data Analytics Internship
**Track:** Data Analytics  
**Level:** Level 2  
**Task:** Task 4 – Google Play Store Analysis

## Project Overview
This project analyses Google Play Store applications and user reviews to identify patterns in app categories, ratings, installations, pricing, sizes, content ratings and user sentiment.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Datasets
- Google Play Store Apps Dataset
- Google Play Store User Reviews Dataset

## Data Cleaning
- Removed duplicate records.
- Handled missing values.
- Converted numeric columns to appropriate data types.
- Cleaned app prices and installation counts.
- Converted app sizes to megabytes.
- Converted update dates to datetime format.
- Corrected one malformed app record using plausible field mappings.
- Removed review records with missing essential analysis values.

## Exploratory Data Analysis
The project explored:
- App categories and ratings.
- Free versus paid applications.
- Most installed applications.
- Average ratings by category.
- Paid app prices.
- User review sentiment.
- Sentiment polarity and subjectivity.
- App sizes and content ratings.
- App update years.
- Total installations by category.

## Key Findings
- Family had the highest number of apps.
- Average app rating was approximately 4.19.
- Free apps significantly outnumbered paid apps.
- Game apps had the highest total installations.
- Positive reviews were the largest group, with 19,015 reviews.
- Average app size was approximately 21.29 MB.
- Everyone was the most common content rating.
- Most apps were last updated in 2018.

## Project Structure
- `DataAnalytics-L2-GooglePlayStoreAnalysis.ipynb` – Analysis notebook.
- `cleaned_googleplaystore.csv` – Cleaned apps dataset.
- `cleaned_googleplaystore_reviews.csv` – Cleaned reviews dataset.
- `charts/` – Contains 13 visualisations.

## Limitations
- Some app ratings and sizes were missing.
- Some reviews were removed due to missing essential information.
- The dataset is historical, with most updates recorded up to 2018.
- One malformed record was manually corrected using plausible field mappings.

## Conclusion
This project provided practical experience in data cleaning, exploratory data analysis, sentiment analysis and data visualisation using Python.
