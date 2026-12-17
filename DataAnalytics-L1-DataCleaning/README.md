# Data Cleaning and Exploratory Data Analysis on Cafe Sales

**Oasis Infobyte Data Analytics Internship**  
**Level 1 – Task 3**

## 1. Project Overview

This project focuses on cleaning and analysing a dirty cafe sales dataset containing 10,000 transaction records and 8 columns.

The dataset contains missing values, invalid entries, inconsistent data types, and other data quality issues. The goal was to improve data quality and prepare the dataset for further analysis.

## 2. Dataset Information

- **Dataset:** Cafe Sales – Dirty Data for Cleaning Training
- **Author:** Ahmed Mohamed
- **Source:** Kaggle
- **Records:** 10,000
- **Columns:** 8
- **License:** CC BY-SA 4.0

## 3. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 4. Data Cleaning Process

The following steps were performed:

- Inspected the dataset and identified data quality issues.
- Replaced invalid `ERROR` and `UNKNOWN` entries with missing values.
- Handled missing categorical values by assigning an Unknown category.
- Filled missing quantities using the median.
- Used the cafe menu price mapping to fill missing prices where possible, with the median as a fallback.
- Recalculated Total Spent using Quantity × Price Per Unit.
- Converted numerical and date columns to appropriate data types.
- Standardised text values by removing extra spaces.
- Checked for duplicate records and duplicate transaction IDs.
- Used the IQR method to identify potential outliers.

## 5. Data Quality Summary

| Measure | Before Cleaning | After Cleaning |
|---|---:|---:|
| Number of Rows | 10,000 | 10,000 |
| Number of Columns | 8 | 8 |
| Missing Values | 6,826 | 460 |
| Duplicate Rows | 0 | 0 |

The original missing-value count represents actual null values. Invalid `ERROR` and `UNKNOWN` entries were also identified and handled separately.

The 460 remaining missing values are in the Transaction Date column because their actual dates could not be reliably determined.

## 6. Exploratory Data Analysis and Key Findings

The analysis produced the following findings:

- Salad generated the highest sales among the identified cafe items.
- Cookie recorded the lowest sales.
- Digital Wallet was the leading payment method, although sales across payment methods were very similar.
- In-store purchases generated slightly more sales than Takeaway purchases.
- June recorded the highest monthly sales, while February recorded the lowest.

The sales summaries exclude records with unknown categories. Monthly analysis excludes records with missing transaction dates.

## 7. Outlier Analysis

The IQR method identified 256 potential outliers in Total Spent.

These records were retained because inspection showed that they represented valid transactions based on the quantity and unit price.

## 8. Project Limitations

- Some transactions had unknown item, payment method, or location information.
- Missing transaction dates were not guessed or replaced.
- The median price was used as a fallback for records where the item and unit price were unavailable.
- The dataset contains synthetic transaction records.

## 9. Project Files

- `DataAnalytics-L1-DataCleaning.ipynb` – Notebook containing the cleaning process and analysis.
- `cleaned_cafe_sales.csv` – Final cleaned dataset.
- `charts/` – Visualisations generated during the analysis.

## 10. Conclusion

This project improved my practical understanding of data cleaning, data quality assessment, missing-value handling, outlier analysis, and data visualisation using Python.

It also demonstrated the importance of checking and preparing data before performing further analysis.

## 11. Dataset Credit

Dataset created by Ahmed Mohamed and obtained from Kaggle: **Cafe Sales – Dirty Data for Cleaning Training**.

The dataset is licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. Adaptations should retain appropriate attribution and comply with the share-alike terms.
