# Customer Sales Data Cleaning & Exploratory Data Analysis (EDA)

## Overview
Cleaned and analyzed a 10,200-row customer sales dataset using **Python**, **Pandas**, and **NumPy** to standardize messy fields, handle missing values, and uncover customer spending patterns.

## Data Cleaning Steps
- Removed 15 duplicate rows.
- Standardized inconsistent text values (`Gender`, `City`, `Country`) and extracted numeric values from `Age` (including text like `"51.0 years"`).
- Converted date fields (`Signup_Date`, `Last_Purchase_Date`) to datetime format and imputed missing numeric values (`Age`, `Purchase_Amount`, `Feedback_Score`) using medians.

## Key Insights
- **Total & Average Spend:** Total purchase amount reached **291,481,373.0** with an average of **28,618.69** (median: **24,330.0**) and an average feedback score of **5.43**.
- **Gender Distribution:** Male (`133,863,892.0`) and Female (`132,221,903.0`) segments show nearly equal volume and average spend.
- **Top Cities:** **Mumbai** leads in total (`58,414,983.0`) and average (`37,565.91`) purchase amount, followed by **Bangalore** and **Kolkata**.
- **Age Group Trends:** Customers aged **36–50** and **50+** generate the highest total and average spend compared to **18–25** and **26–35**.

## Tools Used
- Python, Pandas, NumPy, Jupyter Notebook