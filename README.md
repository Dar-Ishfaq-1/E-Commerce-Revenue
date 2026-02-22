
# 📊 Revenue Intelligence & Customer Retention Analytics

## 🔎 Project Overview

This project analyzes a real-world e-commerce dataset to uncover insights about:

* Revenue growth drivers
* Customer behavior patterns
* Retention performance
* High-value customer segments

The objective is to simulate how a data analyst would support business decision-making using SQL, Python, and data visualization.

---

## 🎯 Business Problem

An e-commerce company observed slowing revenue growth and declining customer retention.

Leadership wanted answers to:

* What drives revenue growth?
* Who are the most valuable customers?
* What factors influence repeat purchases?
* How can retention and marketing ROI be improved?

This project addresses these questions using structured data analysis.

---

## 🗂 Dataset

Brazilian E-Commerce Public Dataset (Kaggle)

The dataset includes:

* Customers
* Orders
* Order Items
* Products
* Payments

It simulates real business transaction data with over 100k records.

---

## 🛠 Tools & Technologies

* Python (Pandas, NumPy)
* SQL (via pandasql in Jupyter Notebook)
* Jupyter Notebook (.ipynb)
* Matplotlib / Seaborn (for visualization)
* GitHub (version control)

---

## 📌 Project Workflow

### Phase 1 — Data Preparation

* Loaded multiple CSV files
* Handled missing values
* Converted timestamps to datetime format
* Merged multiple tables into a single analytical dataset
* Created derived features (year, month, etc.)

---

### Phase 2 — SQL-Based Business Analysis

Performed business-driven queries including:

* Total revenue calculation
* Revenue by year and month
* Top customers by revenue
* Average Order Value (AOV)
* Product category revenue
* Customer purchase frequency
* Ranking customers using window functions

---

## 📈 Key Insights

* A small percentage of customers contribute a significant portion of total revenue.
* Sales show seasonal patterns across certain months.
* High-value customers place multiple repeat orders.
* Certain product categories drive higher revenue performance.
* Customer purchase frequency is a strong indicator of lifetime value.

---

## 💡 Business Recommendations

* Implement loyalty programs for high-value customers.
* Target repeat-purchase segments with personalized offers.
* Focus marketing efforts on high-performing product categories.
* Analyze low-performing categories for pricing or positioning improvements.
* Develop retention strategies for one-time buyers.

---

## 📊 Example Business Metrics Calculated

* Total Revenue
* Average Order Value (AOV)
* Revenue by Year / Month
* Customer Purchase Frequency
* Revenue by Product Category
* Customer Revenue Ranking

---

## 📂 Project Structure

```
revenue-intelligence-project/
│
├── data/
│   ├── raw_data.csv
│   ├── cleaned_data.csv
│
├── notebooks/
│   ├── Phase1_Data_Preparation.ipynb
│   ├── Phase2_SQL_Analysis.ipynb
│
├── sql/
│   ├── business_queries.sql
│
├── images/
│   ├── charts.png
│
├── requirements.txt
├── README.md
```

---

## ▶️ How to Run This Project

1. Clone the repository
2. Install required libraries:

   ```
   pip install -r requirements.txt
   ```
3. Open Jupyter Notebook
4. Run Phase1 notebook first
5. Then run Phase2 notebook

---

## 📬 Contact

If you would like to discuss this project:

* LinkedIn: https://www.linkedin.com/in/ishfaq-dar-aaa277240/
* GitHub: https://github.com/Dar-Ishfaq-1
* Email: moeedkamraan1125@gmail.com



