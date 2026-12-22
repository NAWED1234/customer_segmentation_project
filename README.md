
# Customer Segmentation Using Machine Learning

## Project Overview

Customer Segmentation is a Machine Learning project that divides customers into different groups based on their purchasing behaviour.

This project uses the UCI Online Retail II dataset and applies clustering algorithms to identify different types of customers, helping businesses understand customer behaviour and improve marketing strategies.

## Project Objectives

- Identify different customer groups based on purchasing behaviour.
- Perform RFM (Recency, Frequency, Monetary) analysis.
- Apply K-Means clustering for customer segmentation.
- Compare clustering results using evaluation metrics.
- Identify high-value, loyal, at-risk and lost customers.
- Build a reusable customer segmentation pipeline.

## Dataset

Dataset Used: Online Retail II Dataset

File Name: `online_retail_II.xlsx`

The dataset contains two sheets:
- Year 2009-2010
- Year 2010-2011

Dataset Features:
- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- Price
- Customer ID
- Country

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy
- PCA
- K-Means Clustering
- Hierarchical Clustering
- Random Forest
- SHAP (Optional)

## Project Workflow

### 1. Data Loading
Load the Online Retail II dataset using Pandas.

### 2. Data Cleaning
- Handle missing customer IDs.
- Remove duplicate records.
- Remove invalid prices.
- Separate cancelled transactions from valid sales.

### 3. Feature Engineering
Create customer-level features:
- Recency
- Frequency
- Monetary
- Products
- Basket
- Return Rate
- Country Information

### 4. Data Preprocessing
- Log Transformation
- Outlier Handling
- Correlation Filtering
- Feature Scaling using StandardScaler
- Principal Component Analysis (PCA)

### 5. Optimal Cluster Selection
Use:
- Elbow Method
- Silhouette Score

### 6. Customer Clustering
Apply:
- K-Means Clustering
- Agglomerative Hierarchical Clustering

### 7. Model Evaluation
Evaluate clustering performance using:
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index
- Adjusted Rand Index

### 8. Customer Segmentation

Customers are divided into four descriptive groups:

- Champions
- Loyal Regulars
- At-Risk
- Lost / One-time Customers

### 9. Model Explainability
Use Random Forest as a surrogate model to understand important features.

SHAP is optionally used for model explainability.

### 10. Model Validation
Use:
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

### 11. Deployment
Save the trained segmentation pipeline using Pickle.

Predict the segment of new customers using the saved model components.

Population Stability Index (PSI) is also calculated for a basic data drift check.

## Dataset Download

The dataset used in this project is Online Retail II.

[Download Online Retail II Dataset](https://docs.google.com/spreadsheets/d/1bGPOX6xD0EoOg_CKWIeeaEj_momBWnuw/edit?usp=drive_link)

Download the dataset and keep the file in the same folder as `customer_segmentation.py`.

## Installation

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib scikit-learn scipy openpyxl
```

Optional SHAP installation:

```bash
pip install shap
```

## How to Run the Project

1. Clone or download the repository.
2. Keep the Python file and Excel dataset in the same folder.
3. Open the project in VS Code.
4. Install the required libraries.
5. Run the following command:

```bash
python customer_segmentation.py
```

## Project Structure

```text
Customer-Segmentation/
│
├── customer_segmentation.py
├── online_retail_II.xlsx
├── README.md
│
└── results/
    ├── metrics.txt
    ├── table1_data_profile.csv
    ├── table_segment_profile.csv
    ├── fig1_elbow_silhouette.png
    ├── fig2_dendrogram.png
    ├── fig3_clusters_pca.png
    ├── fig4_roc.png
    ├── fig5_importance.png
    ├── fig6_shap.png
    └── segmentation_pipeline.pkl
```

*Note: The results folder and its files are generated automatically when the Python script runs. The SHAP plot is optional.*

## Expected Results

The project generates:
- Customer segmentation groups.
- Customer behaviour analysis.
- Clustering evaluation metrics.
- PCA visualization.
- Elbow and Silhouette plots.
- Feature importance visualization.
- Saved machine learning pipeline.
- New customer segment predictions.

## Applications

- Targeted Marketing
- Customer Retention
- Customer Relationship Management
- Business Analytics
- Customer Behaviour Analysis
- Identifying High-Value Customers

## Future Improvements

- Develop an interactive dashboard using Streamlit.
- Deploy the model as a web application.
- Add real-time customer segmentation.
- Improve prediction consistency and model monitoring.
- Integrate additional customer behaviour features.

## Author

**Nawed Raza Khan**

Project: Customer Segmentation Using Machine Learning

---
