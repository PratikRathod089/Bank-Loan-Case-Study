# Loan Default Risk Analysis (Case Study)

## 1. Project Objective

This project is an exploratory data analysis (EDA) of loan application data to solve a critical business challenge: **identifying patterns in loan applications to reduce the risk of default.**

The analysis simulates a real-world scenario for a finance company specializing in urban lending. It focuses on minimizing two key risks: incorrectly rejecting qualified applicants and mistakenly accepting high-risk ones. By examining customer and loan characteristics, this project aims to uncover data-driven insights that could help a business optimize its lending practices, reduce financial losses, and ensure fair treatment of applicants.

## 2. Tech Stack

*   **Data Manipulation & Analysis:** Microsoft Excel
*   **Data Visualization:** Microsoft Excel (Pivot Charts, Scatter Plots, Bar Charts)

## 3. Methodology

1.  **Data Cleaning & Preparation:**
    *   Identified and handled missing values using appropriate imputation methods (mean, mode).
    *   Detected and treated outliers in key numerical columns like `AMT_INCOME_TOTAL` and `AMT_CREDIT` using the Interquartile Range (IQR) method.
    *   Assessed and quantified the significant data imbalance between defaulting and non-defaulting customers.

2.  **Exploratory Data Analysis (EDA):**
    *   **Univariate Analysis:** Analyzed the distribution of individual variables (e.g., age groups, income types) to understand the dataset's composition.
    *   **Segmented Univariate Analysis:** Compared variable distributions for different loan repayment outcomes (default vs. paid) to spot key differences.
    *   **Bivariate Analysis:** Explored relationships between pairs of variables, such as income class vs. gender and education type vs. repayment status.

3.  **Correlation Analysis:**
    *   Calculated correlations between key numerical variables (`AMT_CREDIT`, `AMT_INCOME_TOTAL`, etc.) to identify the strongest indicators of loan default.

## 4. Key Findings & Insights

*   **Strong Positive Correlation:** A very strong positive linear relationship (approx. 0.98) was found between the goods price (`AMT_GOODS_PRICE`) and the credit amount (`AMT_CREDIT`).
*   **Data Imbalance:** The dataset is heavily imbalanced, with ~92% of applicants having no payment difficulties, a crucial factor for building predictive models.
*   **Demographic Patterns:** The 31-40 age range represents the largest group of applicants, and distinct default patterns were observed across different age segments.
*   **Risk Indicators:** The analysis successfully identified several customer and loan attributes that correlate with a higher probability of default, providing a foundation for a more robust risk assessment framework.

## 5. Repository Structure

*   **/data:** Contains the raw `Bank-Loan-Data.xlsx` file used for the analysis.
*   **/report:** Includes the final project report `Bank-Loan-Case-Study.pdf`, which details the analysis and key visualizations.
*   `README.md`: This summary file.

## 6. Conclusion

This project demonstrates how data analysis techniques in Excel can be used to extract actionable insights from a complex loan dataset. The findings on data imbalance, outlier treatment, and key variable correlations provide a solid, data-driven foundation for refining a loan approval process. By focusing on the identified risk indicators, a business could better assess applicants, minimize default-related losses, and improve overall profitability.
