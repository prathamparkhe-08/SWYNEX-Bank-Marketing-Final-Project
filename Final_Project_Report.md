# FINAL DATA ANALYTICS PROJECT
## Bank Marketing Analysis

**Internship Organization:** SWYNEX  
**Project Domain:** Data Analytics  
**Dataset:** Bank Marketing Dataset

---

## 1. Project Overview

This project focuses on analyzing customer information and marketing campaign performance using the Bank Marketing dataset.

The objective is to understand customer subscription behaviour, identify important patterns and generate useful business insights through data analytics.

This project was completed as part of my Data Analytics Internship at SWYNEX.

## 2. Problem Statement

Banks conduct marketing campaigns to encourage customers to subscribe to term deposit products. However, customer responses differ based on various demographic, financial and campaign-related factors.

The purpose of this project is to analyze these factors and understand which customer segments show higher subscription rates.

## 3. Dataset Information

The dataset contains 11,162 records and 17 columns.

Important attributes include:

- Age
- Job
- Marital Status
- Education
- Account Balance
- Housing Loan
- Personal Loan
- Contact Method
- Campaign
- Previous Campaign Outcome
- Deposit Subscription

The target variable is `deposit`, which contains Yes and No subscription categories.

## 4. Data Cleaning and Preparation

The cleaned dataset was examined and prepared for analysis.

The following data-quality checks were considered:

1. Dataset inspection.
2. Column name verification.
3. Data type examination.
4. Missing value checking.
5. Duplicate record checking.
6. Numerical and categorical column identification.
7. Preparation of the target variable.

### Data Quality Summary

| Parameter | Result |
|---|---:|
| Total Records | 11,162 |
| Total Columns | 17 |
| Missing Values | 0 |
| Duplicate Records | 0 |

## 5. Exploratory Data Analysis

Exploratory Data Analysis was conducted to identify patterns and relationships in the dataset.

The analysis covered:

- Customer age distribution.
- Job category analysis.
- Education and marital status.
- Account balance distribution.
- Housing and personal loan status.
- Subscription distribution.
- Marketing contact methods.
- Previous campaign outcomes.

### Subscription Distribution

| Subscription Status | Customers |
|---|---:|
| Yes | 5,289 |
| No | 5,873 |
| Total | 11,162 |

Overall subscription rate: **47.38%**

### Subscription by Job Category

| Job Category | Subscription Rate |
|---|---:|
| Student | 74.72% |
| Retired | 66.32% |
| Unemployed | 56.58% |
| Management | 50.70% |
| Blue-collar | 36.42% |

### Previous Campaign Outcome

| Previous Outcome | Subscription Rate |
|---|---:|
| Success | 91.32% |
| Other | 57.17% |
| Failure | 50.33% |
| Unknown | 40.67% |

## 6. Interactive Dashboard

An interactive dashboard was developed using Microsoft Power BI.

### Key Performance Indicators

- Total Customers
- Subscribed Customers
- Not Subscribed Customers
- Average Customer Age
- Average Account Balance

### Visualizations

- Subscription Distribution
- Subscription by Job
- Subscription by Education
- Subscription by Marital Status
- Subscription by Previous Campaign Outcome

### Interactive Filters

- Job
- Education
- Marital Status
- Contact Method

The dashboard provides an interactive way to explore customer subscription patterns.

## 7. Key Business Insights

1. The dataset contains 11,162 customer records, with 5,289 successful subscriptions.

2. The overall subscription rate is 47.38%.

3. Students recorded the highest subscription rate among job categories at 74.72%.

4. Retired customers showed a subscription rate of 66.32%.

5. Customers with a previous successful campaign outcome recorded a subscription rate of 91.32%.

6. Single customers showed a subscription rate of 54.35%.

7. Customers contacted through cellular recorded a subscription rate of 54.33%.

8. Customers without housing loans showed a subscription rate of 57.03%.

## 8. Business Recommendations

- Focus on customer segments with higher subscription rates.
- Use previous successful campaign information to identify potentially interested customers.
- Explore cellular contact as an effective engagement channel.
- Develop targeted marketing strategies for different occupational groups.
- Monitor customer responses and evaluate campaign performance.
- Use data-driven approaches to improve future marketing campaigns.

## 9. Conclusion

The Bank Marketing Analysis project provided valuable insights into customer behaviour and term deposit subscription patterns.

Through data cleaning, exploratory data analysis and interactive dashboard development, the project demonstrated how data analytics can help identify trends and support business decisions.

It also provided practical experience in Python, Power BI, data visualization and analytical thinking.

## 10. Tools and Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Microsoft Power BI
- GitHub

## 11. Acknowledgement

I would like to thank **SWYNEX** for providing me with the opportunity to learn and gain practical experience through this Data Analytics Internship.

This project has helped me strengthen my analytical skills and understand the importance of data-driven decision-making.

**Project Status: Completed**
