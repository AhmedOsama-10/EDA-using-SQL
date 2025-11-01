# Foundational Sales Data Analysis using SQL (EDA)

---

## 🎯 Project Objective

This project focuses on applying fundamental **SQL** queries to perform a comprehensive **Exploratory Data Analysis (EDA)** on a relational sales database. The database consists of dimension tables (like `dim_customers`, `dim_products`) and a fact table (`fact_sales`). The primary goal is to understand the data's structure, uncover its main characteristics, and extract preliminary business insights.

---

## 🛠️ Analysis Steps & Key Queries

All analysis was performed directly within a SQL Server environment using T-SQL queries.

### 1. Schema & Data Inspection
* **Objective:** Understand the database structure and available data types.
* **Queries:** Used `INFORMATION_SCHEMA.TABLES` and `INFORMATION_SCHEMA.COLUMNS` to inspect table names, column names, and data types (e.g., for `dim_customers`).

### 2. Dimension Exploration
* **Objective:** Identify the unique categorical values within key dimensions.
* **Queries:** Used `SELECT DISTINCT` to find all unique `country` values in the customer table, as well as all `category` and `subcategory` values in the product table.

### 3. Time & Demographic Analysis
* **Objective:** Define the operational timeframe of the data and understand customer demographics.
* **Queries:**
    * `MIN(order_date)`, `MAX(order_date)`: To find the first and last order dates recorded.
    * `DATEDIFF(MONTH, ...)`: To calculate the total number of months of sales data available.
    * `MIN(birthdate)`, `MAX(birthdate)`: To find the birthdates of the oldest and youngest customers.
    * `DATEDIFF(YEAR, ...)`: To calculate the approximate ages of these customers.

### 4. Core Business Metrics Calculation
* **Objective:** Quantify the overall business performance.
* **Queries:**
    * `SUM(sales_amount)`: Calculated total sales revenue.
    * `SUM(quantity)`: Calculated total items sold.
    * `AVG(price)`: Calculated the average selling price.
    * `COUNT(order_number)`: Counted the total number of orders.
    * *(Note: The script also calculates `COUNT(product_key)` and `COUNT(distinct customer_key)` and combines these metrics into a single report using `UNION ALL` for a consolidated view.)*

### 5. Performance Ranking (Top/Bottom Performers)
* **Objective:** Identify high-value entities and areas for improvement.
* **Queries:**
    * `TOP 5 ... ORDER BY total_revenue DESC`: Used to identify the **Top 5 Best-Performing Products** and **Top 5 Sub-categories** by revenue.
    * `TOP 5 ... ORDER BY total_revenue ASC`: Used to identify the **Top 5 Worst-Performing Products** by revenue.
    * `TOP 10 ... GROUP BY ... ORDER BY`: Used to identify the **Top 10 Customers** generating the most revenue, requiring an `INNER JOIN` between customer and sales tables.
    * *(Note: The script also analyzed sales by category, country, and gender using `GROUP BY`.)*

---

## 💡 Key Insights
* The full operational timeframe of the dataset was successfully defined.
* Core business metrics (total sales, total orders, etc.) were quantified to understand the scale of the business.
* Clear lists of the best and worst-performing products were generated, providing a focus for inventory and marketing.
* The top 10 most valuable customers (by revenue) were successfully identified.

---

## 🔧 Technologies Used
* **SQL (T-SQL / SQL Server)**
* **Skills:** `SELECT`, `DISTINCT`, `MIN`, `MAX`, `SUM`, `AVG`, `COUNT`, `DATEDIFF`, `GETDATE()`, `INNER JOIN`, `GROUP BY`, `ORDER BY`, `TOP N`, `UNION ALL`, `FORMAT`.
