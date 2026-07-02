# Customer Segmentation and Retail Sales Analytics

Customer segmentation for an online retail business using **RFM (Recency, Frequency, Monetary)** analysis, clustered with **K-Means** and cross-checked with **Hierarchical Clustering**.

## Overview

This project analyzes the [UCI Online Retail dataset](https://archive.ics.uci.edu/ml/datasets/online+retail) — transactions from 01/12/2010 to 09/12/2011 for a UK-based online retailer — to segment customers into actionable groups (e.g., high-value/loyal, at-risk, mid-value) that a business can target with different strategies.

## Workflow

1. **Data cleaning** — remove missing CustomerIDs, cancelled invoices, non-positive quantity/price rows, and duplicates
2. **Feature engineering** — build RFM features per customer:
   - **Recency**: days since last purchase
   - **Frequency**: number of distinct invoices
   - **Monetary**: total amount spent
3. **Outlier treatment** — IQR-based capping (5th/95th percentile) tuned for right-skewed transactional data
4. **Scaling** — standardize features before distance-based clustering
5. **Modelling**:
   - K-Means, with optimal *k* chosen via combined elbow (SSD) + silhouette score analysis
   - Hierarchical clustering (single & complete linkage) as a cross-check, compared via Adjusted Rand Index
6. **Cluster profiling** — boxplots and summary tables per cluster to translate clusters into business segments
7. **Business takeaways** — retention, win-back, and upsell recommendations by segment

## Tech Stack

- Python (pandas, numpy)
- scikit-learn (KMeans, StandardScaler, silhouette_score)
- SciPy (hierarchical clustering, dendrograms)
- matplotlib, seaborn (visualization)

## Repository Structure

```
.
├── Customer_Segmentation_and_Retail_Sales_Analytics.ipynb   # main analysis notebook
├── data/
│   └── Online_Retail.csv                                    # dataset (not included — see below)
└── README.md
```

## Dataset

Download `Online_Retail.csv` from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/online+retail) and place it in the project root (or update the path in the notebook) before running.

## Getting Started

```bash
pip install pandas numpy scikit-learn scipy matplotlib seaborn jupyter
jupyter notebook Customer_Segmentation_and_Retail_Sales_Analytics.ipynb
```

## Key Results

- Identified distinct customer segments based on purchase recency, frequency, and spend
- Validated cluster stability by comparing K-Means and Hierarchical clustering assignments
- Translated clusters into business recommendations (loyalty targeting, churn win-back, upsell opportunities)

## License

No license specified — all rights reserved by default.
