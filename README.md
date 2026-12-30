# Predicting Customer Personality Using Machine Learning

**An Individual AI/ML Project by SITIJ KARAR**

## Project Overview

Customer Personality Analysis is a machine learning project designed to understand customer demographics, purchasing behaviour, spending patterns, and responses to marketing campaigns.

The project focuses on identifying meaningful customer segments using exploratory data analysis and unsupervised machine learning techniques. These insights can help businesses develop personalised marketing strategies, improve customer engagement, and make informed business decisions.

## Project Objectives

- Analyse customer demographics and purchasing behaviour.
- Explore relationships between income, spending, age, and conversion rate.
- Engineer meaningful features to improve customer analysis.
- Identify distinct customer segments using K-Means clustering.
- Evaluate clustering performance using the Elbow Method and Silhouette Score.
- Develop data-driven marketing recommendations for each customer segment.

## Dataset

The project uses the **Customer Personality Analysis** dataset, containing customer demographic information, purchasing records, product spending, and marketing campaign responses.

- Original records: 2,240
- Original features: 29
- Records after data cleaning: 2,237

## Methodology

1. **Data Preparation:** Missing value treatment, duplicate checking, data type correction, and outlier handling.
2. **Feature Engineering:** Creation of customer age, age groups, total spending, total transactions, membership duration, campaign acceptance, and conversion rate.
3. **Exploratory Data Analysis:** Statistical analysis and visualisation of customer characteristics and purchasing patterns.
4. **Feature Preprocessing:** Feature selection, standardisation, and Principal Component Analysis (PCA).
5. **Customer Segmentation:** Application of the K-Means clustering algorithm.
6. **Model Evaluation:** Elbow Method and Silhouette Score.
7. **Business Insights:** Customer profiling and segment-specific marketing recommendations.

## Clustering Results

The K-Means algorithm identified four distinct customer segments:

| Cluster | Customer Segment |
|---|---|
| Cluster 0 | Premium and Campaign-Responsive Customers |
| Cluster 1 | Deal-Seeking and Frequent Website Visitors |
| Cluster 2 | Low-Spending and Less-Engaged Customers |
| Cluster 3 | Affluent Regular Customers |

**Number of clusters:** 4

**Silhouette Score:** 0.2141

## Key Business Insights

Cluster 0 was identified as the most valuable customer segment based on its highest average income, total spending, transaction frequency, and campaign acceptance.

The analysis provides a foundation for personalised marketing, customer retention strategies, improved campaign targeting, and better allocation of marketing resources.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Author

**SITIJ KARAR**

Contribution: Individual Project

## Repository

[Predicting Customer Personality – GitHub](https://github.com/justsitbob55-prog/Predicting-Customer-Personality-ML)
