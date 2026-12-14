# Project Documentation

## 1. Business Problem
The objective of this project (detailed in `Business Problem  Document.pdf`) is to understand customer purchasing behavior across demographics, product categories, seasons, and payment/shipping preferences to support data-driven retail decisions.

## 2. Dataset
- **Source file**: `customer_shopping_behavior.csv`
- Contains customer-level transaction records including demographics, purchased items, categories, purchase amounts, seasons, review ratings, subscription status, and discount/promo usage.

## 3. Analytical Workflow

### 3.1 Python Exploratory Data Analysis (`Customer_Shopping_Behavior_Analysis.ipynb`)
- Data loading, inspection, and cleaning (handling missing values, data types, and standardization).
- Exploratory Data Analysis (EDA) across customer segments, categories, and seasonal trends.
- Feature engineering and preparation for downstream SQL and BI reporting.

### 3.2 SQL Business Analysis (`customer_behavior_sql_queries.sql`)
- Structured SQL queries answering key business questions:
  - Revenue and average spend by gender, age group, and subscription status.
  - Top-performing products, categories, and discount impact.
  - Customer segmentation and repeat-purchase behavior.

### 3.3 Power BI Dashboard (`customer_behavior_dashboard.pbix`)
- Interactive visual dashboard summarizing:
  - Total revenue, average purchase amount, and customer counts.
  - Category, seasonal, and demographic breakdowns.
  - Slicers for dynamic filtering.

### 3.4 Reporting & Presentation
- `Customer Shopping Behavior Analysis.pdf`: Comprehensive written report of findings.
- `Customer-Shopping-Behavior-Analysis.pptx`: Slide deck summarizing key insights and recommendations.
