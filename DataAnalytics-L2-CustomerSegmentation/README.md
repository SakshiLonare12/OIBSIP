# Customer Segmentation Analysis

## 1. Project Overview
This project focuses on analyzing customer purchasing behaviour and dividing customers into different groups using RFM Analysis and K-Means Clustering.

The analysis helps businesses understand their customers and develop targeted marketing strategies.

## 2. Objective
- Identify different customer segments.
- Understand customer purchasing behaviour.
- Apply K-Means Clustering to group customers.
- Generate useful business insights and marketing recommendations.

## 3. Dataset Information
- **Dataset:** Online Retail Dataset
- **Source:** UCI Machine Learning Repository
- **Total Records:** 541,909
- **Total Columns:** 8
- **Customers Analyzed:** 4,338

## 4. Tools and Technologies
- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Project Workflow

1. Loaded and explored the dataset.
2. Checked missing values and inconsistent data.
3. Cleaned the dataset for analysis.
4. Performed descriptive statistical analysis.
5. Created RFM features:
   - **Recency:** How recently a customer purchased.
   - **Frequency:** How often a customer purchased.
   - **Monetary:** How much a customer spent.
6. Applied StandardScaler for data standardisation.
7. Used the Elbow Method to determine the optimal number of clusters.
8. Applied K-Means Clustering with 3 clusters.
9. Visualised customer segments using scatter plots.
10. Analysed customer groups and their distribution.

## 6. Customer Segments

The analysis identified three customer segments:

- **Regular Customers:** 3,230 customers.
- **Inactive Customers:** 1,082 customers.
- **Best Customers:** 26 customers.

## 7. Visualisations
The project includes:
- Elbow Method Graph.
- K-Means Customer Segmentation Scatter Plot.
- Customer Segment Distribution Bar Chart.
- Dataset Overview.

## 8. Business Insights and Recommendations

- **Regular Customers:** Encourage repeat purchases through loyalty programs and special offers.
- **Inactive Customers:** Use personalised offers and re-engagement campaigns to encourage purchases.
- **Best Customers:** Provide exclusive rewards, premium offers and personalised services to maintain loyalty.

## 9. Conclusion

The project successfully analysed customer purchasing behaviour and grouped 4,338 customers into 3 segments using RFM Analysis and K-Means Clustering.

The results help businesses understand customer groups and plan better marketing strategies to improve customer engagement and retention.

## 10. Project Files
- `Customer_Segmentation.ipynb` – Complete analysis and implementation.
- `README.md` – Project documentation.
- Screenshots – Graphs and visual outputs of the analysis.
