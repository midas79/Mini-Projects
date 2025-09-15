# Customer Segmentation Analysis

## Project Overview
This project performs customer segmentation analysis using K-Means clustering algorithm on mall customer data. The goal is to identify distinct customer groups based on their annual income and spending behavior to enable targeted marketing strategies.

## Dataset
- **Source**: Mall_Customers.csv
- **Size**: 200 customers
- **Features**: CustomerID, Gender, Age, Annual Income, Spending Score
- **Target Variables**: Annual Income and Spending Score for clustering

## Methodology
1. **Data Exploration** - Statistical analysis and visualization
2. **Data Preprocessing** - Feature scaling using StandardScaler
3. **Optimal Clusters** - Elbow Method and Silhouette Analysis
4. **K-Means Clustering** - Implementation with 5 clusters
5. **Cluster Analysis** - Customer persona development
6. **Business Recommendations** - Marketing strategies per segment

## Key Findings
- **5 distinct customer segments** identified
- **High Value customers** (22% of total) - High income, high spending
- **Budget Conscious customers** (20% of total) - Low income, low spending
- **Conservative Spenders** (21% of total) - High income, low spending
- Silhouette Score: 0.554 (Good clustering quality)

## Customer Segments
1. **Budget Conscious** - Focus on value and affordability
2. **High Value** - Target premium products and services  
3. **Conservative Spenders** - Encourage spending through promotions
4. **Average Customers** - Balanced marketing approach
5. **Potential Targets** - Monitor spending sustainability

## Tools Used
- **Python**: pandas, numpy, scikit-learn
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: K-Means clustering, StandardScaler
- **Evaluation**: Silhouette Analysis, Elbow Method

## Business Impact
- Enables targeted marketing campaigns
- Improves customer retention strategies
- Optimizes product positioning
- Enhances customer experience personalization