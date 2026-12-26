# E-commerce A/B Testing Analysis

## Project Overview
This project analyzes an e-commerce A/B testing experiment to compare the performance of an existing landing page (Control Group) with a redesigned landing page (Treatment Group).

The objective is to determine whether the new landing page improves the website's conversion rate using Python and statistical hypothesis testing.

## Business Objective
To evaluate whether the new landing page generates a higher conversion rate than the old landing page and support data-driven business decisions.

## Dataset Information
The original dataset contains **294,478 records and 5 columns**.

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| timestamp | Date and time of user activity |
| group | Control or Treatment group |
| landing_page | Old or New landing page |
| converted | 1 = Converted, 0 = Not Converted |

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

## Project Workflow

1. Data Loading and Exploration
2. Data Quality Checks
3. Handling Duplicate User IDs
4. Data Cleaning and Preprocessing
5. Exploratory Data Analysis (EDA)
6. Conversion Rate Calculation
7. Control vs Treatment Comparison
8. Two-Proportion Z-Test
9. 95% Confidence Interval Calculation
10. Business Insights and Conclusion

## Data Cleaning

- Original dataset: 294,478 rows
- Duplicate user IDs identified: 3,894
- Removed all records belonging to duplicated user IDs.
- Final cleaned dataset: 286,690 rows
- Remaining duplicate user IDs: 0
- Missing values: 0

The analysis also verified that control users received the old landing page and treatment users received the new landing page.

## Key Results

| Metric | Control Group | Treatment Group |
|---|---:|---:|
| Total Users | 143,293 | 143,397 |
| Total Conversions | 17,220 | 17,025 |
| Conversion Rate | 12.02% | 11.87% |

### Statistical Hypothesis Testing

- Z-statistic: -1.1945
- P-value: 0.2323
- Significance level: 0.05
- 95% Confidence Interval: [-0.3821, +0.0927] percentage points

### Business Insights

- The control group's conversion rate was 12.02%.
- The treatment group's conversion rate was 11.87%.
- The new landing page showed an approximately 1.20% lower relative conversion rate.
- The p-value was greater than 0.05.
- The confidence interval included zero.

## Final Conclusion

The experiment does not provide sufficient statistical evidence that the new landing page improves or reduces the conversion rate compared with the old landing page.

Therefore, the business should not conclude that the new landing page is better based on this experiment alone.

## Project Files

- `Ecommerce_AB_Testing_Analysis.ipynb` – Complete Python analysis.
- `AB_testing_file.pdf` – Project analysis report.
- `ab_cleaned.csv` – Cleaned dataset (include only if redistribution is permitted).

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Data Manipulation using Pandas
- Data Visualization
- Conversion Rate Analysis
- Statistical Hypothesis Testing
- Business Interpretation
- Data-Driven Decision Making

## Author

**Komal Bansode**

GitHub: [Komalbansode165](https://github.com/Komalbansode165)
