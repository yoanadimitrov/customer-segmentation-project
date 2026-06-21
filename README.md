# Customer Segmentation Analysis

A data science project applying RFM analysis and K-means clustering to segment e-commerce customers, with business recommendations for targeted retention marketing.

## Business Problem

How should an online retailer prioritize marketing spend across different customer types to increase retention and revenue? This project segments customers based on purchasing behavior and translates the resulting clusters into actionable, prioritized recommendations.

## Key Finding

Customers in the "Champions" segment make up only ~18% of the customer base but generate over **60% of total revenue** — while a separate "At-Risk" segment, worth 9.3% of historical revenue, has gone quiet for over a year on average, representing a high-value win-back opportunity.

## Dataset

[Online Retail II](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) — ~1 million UK e-commerce transactions (2009–2011), cleaned down to ~805K valid customer purchases.

## Methodology

1. **Data Cleaning** — removed guest checkouts, cancelled orders, and invalid quantity/price entries
2. **RFM Feature Engineering** — calculated Recency, Frequency, and Monetary value per customer
3. **Outlier Handling** — removed top 1% outliers (likely wholesale accounts); log-transformed Frequency and Monetary to address skew
4. **Clustering** — K-means (k=5), with cluster count selected using the elbow method and silhouette score analysis
5. **Segment Profiling** — translated clusters into business-relevant segments (Champions, Loyal Customers, At-Risk, Low-Engagement, Lost)
6. **Business Recommendations** — prioritized retention/marketing actions per segment with revenue impact estimates

## Segments Identified

| Segment | % of Customers | % of Revenue | Recommended Action |
|---|---|---|---|
| Champions | 17.7% | 60.5% | Loyalty/VIP program |
| Loyal Customers | 27.5% | 23.6% | Cross-sell/upsell campaigns |
| At-Risk | 14.6% | 9.3% | Targeted win-back campaign |
| Low-Engagement | 21.7% | 4.3% | Low-cost automated re-engagement |
| Lost | 18.5% | 2.3% | Deprioritize |

## Tools Used

Python, pandas, scikit-learn, matplotlib, seaborn

## Files

- `01_data_cleaning.ipynb` — full analysis notebook: data cleaning, RFM feature engineering, clustering, segment profiling, and business recommendation memo

## Future Work

- Train a classifier to predict segment membership for new customers
- Build an interactive Streamlit app for real-time segment lookup
