# IAIP Internship — Task 2: Customer Segmentation

## Project Overview

This project focuses on customer segmentation using K-Means clustering. The objective is to group customers based on their purchasing behavior and identify different customer segments that can help businesses make better marketing and customer-retention decisions.

## Dataset

The project uses the **Online Retail Dataset**, which contains transactional data from an online retail store.

Key columns used in the analysis include:

- CustomerID
- InvoiceNo
- Quantity
- Revenue

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading & Cleaning

The dataset was loaded and prepared for analysis by handling missing values and preparing the required customer-level information.

### 2. Customer-Level Aggregation

Customer purchasing behavior was summarized using:

- Total Revenue
- Total Quantity Purchased
- Number of Orders

### 3. Feature Scaling

The customer-level features were standardized before applying clustering to ensure that features with larger numerical values did not dominate the analysis.

### 4. Finding the Optimal Number of Clusters

The Elbow Method and Silhouette Score were used to evaluate different numbers of clusters and determine a suitable value for K.

### 5. K-Means Clustering

K-Means clustering was applied to divide customers into distinct behavioral segments.

### 6. Segment Analysis

The resulting clusters were analyzed based on customer count, average revenue, average quantity purchased, and average number of orders.

## Customer Segments

The analysis identified four major customer segments:

| Cluster | Segment | Customers | Avg Revenue | Avg Quantity | Avg Orders |
|---|---|---:|---:|---:|---:|
| 0 | Low-Value Customers | 3964 | 982.81 | 591.36 | 2.81 |
| 1 | VIP Customers | 6 | 195271.03 | 95131.67 | 67.33 |
| 2 | High-Value Customers | 24 | 51652.50 | 34592.04 | 57.42 |
| 3 | Regular Customers | 345 | 7548.54 | 4163.91 | 16.30 |

## Key Insights

- **Cluster 0** represents the largest customer group but has relatively low purchasing activity.
- **Cluster 3** represents regular customers with higher purchasing frequency.
- **Cluster 2** contains high-value customers with significantly higher revenue and order activity.
- **Cluster 1** represents a very small VIP segment with exceptionally high purchasing activity and revenue.

## Business Recommendations

1. Provide personalized offers and promotions to low-value customers to encourage repeat purchases.
2. Develop loyalty programs for regular customers to increase retention.
3. Give high-value customers exclusive offers and premium services.
4. Provide VIP customers with personalized rewards and priority benefits.
5. Use customer segmentation to create targeted marketing campaigns instead of using the same strategy for all customers.

## Conclusion

K-Means clustering successfully identified distinct customer groups based on purchasing behavior. These segments can help businesses understand their customers better, personalize marketing strategies, improve customer retention, and focus resources on high-value customer groups.

## Files

- `customer_segmentation.ipynb` — Complete analysis and clustering implementation.
- `Online Retail.xlsx` — Dataset used for the analysis.
- `README.md` — Project documentation.

## Author

**Vishal Rawat**

Data Analytics Intern  
IAIP Internship