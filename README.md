# Customer-Segmentation-RFM-Analytics
# CUSTOMER SEGMENTATION RFM ANALYTICS

## 1. Project Introduction

Customer Segmentation RFM Analytics is a data analytics project designed to analyze customer purchasing behaviour and divide customers into different groups based on their transaction history.

The project uses RFM analysis, which stands for Recency, Frequency and Monetary Value, to understand customer activity and purchasing patterns.

## 2. Project Objectives

- Analyze customer purchasing behaviour.
- Identify valuable and frequent customers.
- Calculate RFM scores.
- Segment customers into different groups.
- Understand customer purchasing patterns.
- Generate useful marketing insights.
- Visualize customer segmentation results.

## 3. Main Modules

### A. Data Collection
- Import customer transaction datasets.
- Read CSV and Excel files.
- Understand dataset structure.
- Identify important customer information.

### B. Data Cleaning
- Handle missing values.
- Remove duplicate records.
- Correct date formats.
- Handle inconsistent transaction data.
- Prepare clean data for analysis.

### C. Recency Analysis
- Calculate the time since the last purchase.
- Identify recently active customers.
- Analyze customer purchase activity.

### D. Frequency Analysis
- Calculate the number of purchases.
- Identify frequent customers.
- Compare customer purchasing frequency.

### E. Monetary Analysis
- Calculate total customer spending.
- Identify high-value customers.
- Compare customer spending patterns.

### F. RFM Scoring
- Calculate Recency scores.
- Calculate Frequency scores.
- Calculate Monetary scores.
- Combine scores to create customer segments.

### G. Customer Segmentation
- Group customers based on RFM scores.
- Identify high-value customers.
- Identify regular customers.
- Identify inactive or less-active customers.

### H. Data Visualization
- Create customer segmentation charts.
- Display RFM score distributions.
- Compare customer groups.
- Present analytical insights.

## 4. Project Architecture

The project follows a Data Analytics Workflow:

- Data Collection: Import customer transaction data.
- Data Cleaning: Prepare accurate data.
- Data Processing: Calculate customer-level metrics.
- RFM Analysis: Calculate Recency, Frequency and Monetary values.
- Segmentation: Group customers based on scores.
- Visualization: Present analytical results.

## 5. Suggested Project Folder Structure

```text
Customer_Segmentation_RFM/
│
├── dataset/
│   └── customer_data.csv
│
├── notebooks/
│   └── rfm_analysis.ipynb
│
├── src/
│   ├── data_cleaning.py
│   ├── rfm_calculation.py
│   ├── segmentation.py
│   └── visualization.py
│
├── outputs/
│   ├── cleaned_data.csv
│   └── customer_segments.csv
│
└── README.md
```

## 6. Dataset Components

- Customer ID
- Invoice Number
- Invoice Date
- Product ID
- Quantity
- Unit Price
- Total Amount

## 7. RFM Analysis

### Recency
Measures how recently a customer made a purchase.

### Frequency
Measures how often a customer makes purchases.

### Monetary
Measures how much money a customer spends.

### RFM Scoring
Assigns scores to customers based on their purchasing behaviour and helps identify different customer segments.

## 8. Technologies Used

- Python – Main programming language.
- Pandas – Data manipulation.
- NumPy – Numerical calculations.
- Matplotlib – Data visualization.
- Seaborn – Statistical visualization.
- Jupyter Notebook – Data analysis environment.
- Scikit-learn – Clustering, if implemented.

## 9. Project Workflow

Customer Dataset → Data Cleaning → RFM Calculation → RFM Scoring → Customer Segmentation → Visualization → Business Insights.

## 10. Key Features

- Customer purchasing analysis.
- Recency calculation.
- Frequency calculation.
- Monetary value calculation.
- RFM scoring.
- Customer segmentation.
- Customer group visualization.
- Marketing insights.

## 11. Project Benefits

- Helps understand customer behaviour.
- Identifies valuable customers.
- Supports customer retention strategies.
- Helps businesses understand purchasing patterns.
- Improves customer analysis.
- Supports data-driven marketing decisions.

## 12. Conclusion

Customer Segmentation RFM Analytics transforms customer transaction data into meaningful business insights. It demonstrates the use of Python, Pandas, data cleaning, statistical analysis and customer segmentation techniques.
