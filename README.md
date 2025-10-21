# 🏪 Retail Sales Analysis — Complete Project README

## 📘 Project Overview
This project analyzes retail sales performance across brands, categories, stores, and staff using **cleaned CSV data** loaded into **SQLite** and visualized in **Power BI**.  
It demonstrates the full workflow from **data loading → SQL analysis → Power BI modeling → KPI dashboards**.

---

## 🧩 Step-by-Step Process

### 1️⃣ Load Cleaned Data
All cleaned CSVs were loaded into pandas DataFrames and verified:
```python
import pandas as pd

brands = pd.read_csv("brands.csv")
categories = pd.read_csv("categories.csv")
customers = pd.read_csv("customers.csv")
order_items = pd.read_csv("order_items.csv")
orders = pd.read_csv("orders.csv")
products = pd.read_csv("products.csv")
staffs = pd.read_csv("staffs.csv")
stocks = pd.read_csv("stocks.csv")
stores = pd.read_csv("stores.csv")
```

### 2️⃣ Create SQLite Database
```python
import sqlite3

conn = sqlite3.connect("retail_sales.db")

brands.to_sql("brands", conn, if_exists="replace", index=False)
categories.to_sql("categories", conn, if_exists="replace", index=False)
customers.to_sql("customers", conn, if_exists="replace", index=False)
order_items.to_sql("order_items", conn, if_exists="replace", index=False)
orders.to_sql("orders", conn, if_exists="replace", index=False)
products.to_sql("products", conn, if_exists="replace", index=False)
staffs.to_sql("staffs", conn, if_exists="replace", index=False)
stocks.to_sql("stocks", conn, if_exists="replace", index=False)
stores.to_sql("stores", conn, if_exists="replace", index=False)

print("✅ All tables loaded successfully into retail_sales.db")
```

---

## 🧮 SQL Queries for Analysis

### 1️⃣ Row Counts
```sql
SELECT 'brands' AS table_name, COUNT(*) AS row_count FROM brands
UNION ALL SELECT 'categories', COUNT(*) FROM categories
UNION ALL SELECT 'customers', COUNT(*) FROM customers
UNION ALL SELECT 'order_items', COUNT(*) FROM order_items
UNION ALL SELECT 'orders', COUNT(*) FROM orders
UNION ALL SELECT 'products', COUNT(*) FROM products
UNION ALL SELECT 'staffs', COUNT(*) FROM staffs
UNION ALL SELECT 'stocks', COUNT(*) FROM stocks
UNION ALL SELECT 'stores', COUNT(*) FROM stores;
```

### 2️⃣ Relationships Check
```sql
SELECT o.order_id, c.first_name || ' ' || c.last_name AS customer_name, s.store_name, o.order_date
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN stores s ON o.store_id = s.store_id
LIMIT 10;
```

### 3️⃣ Total Orders, Customers, Revenue
```sql
SELECT COUNT(DISTINCT o.order_id) AS total_orders,
       COUNT(DISTINCT o.customer_id) AS total_customers,
       ROUND(SUM(oi.quantity * oi.list_price * (1 - oi.discount)), 2) AS total_revenue
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id;
```

### 4️⃣ Sales by Brand
```sql
SELECT b.brand_name, ROUND(SUM(oi.quantity * oi.list_price * (1 - oi.discount)), 2) AS total_sales
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN brands b ON p.brand_id = b.brand_id
GROUP BY b.brand_name
ORDER BY total_sales DESC;
```

### 5️⃣ Sales by Category
```sql
SELECT c.category_name, ROUND(SUM(oi.quantity * oi.list_price * (1 - oi.discount)), 2) AS total_sales
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_name
ORDER BY total_sales DESC;
```

### 6️⃣ Average Discount by Brand
```sql
SELECT b.brand_name, ROUND(AVG(oi.discount * 100), 2) AS avg_discount_percent
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN brands b ON p.brand_id = b.brand_id
GROUP BY b.brand_name
ORDER BY avg_discount_percent DESC;
```

### 7️⃣ Staff Performance
```sql
SELECT s.first_name || ' ' || s.last_name AS staff_name, st.store_name,
       ROUND(SUM(oi.quantity * oi.list_price * (1 - oi.discount)), 2) AS total_sales
FROM order_items oi
JOIN orders o ON oi.order_id = o.order_id
JOIN staffs s ON o.staff_id = s.staff_id
JOIN stores st ON s.store_id = st.store_id
GROUP BY staff_name, st.store_name
ORDER BY total_sales DESC;
```

---

## 📊 Power BI Integration Steps

### 1️⃣ Connect to SQLite Database
- Open **Power BI Desktop → Get Data → ODBC**  
- Choose DSN: **SQLite3 Datasource**
- Select database: `retail_sales.db`  
- Load all 9 tables

### 2️⃣ Data Model Setup
- Relationship: `orders[customer_id] → customers[customer_id]`
- Relationship: `orders[store_id] → stores[store_id]`
- Relationship: `order_items[order_id] → orders[order_id]`
- Relationship: `products[product_id] → order_items[product_id]`
- Relationship: `products[brand_id] → brands[brand_id]`
- Relationship: `products[category_id] → categories[category_id]`

### 3️⃣ DAX Measures (in `_Measures` Table)
```DAX
Total Revenue = SUMX(order_items, order_items[quantity] * order_items[list_price] * (1 - order_items[discount]))
Total Orders = COUNTROWS(orders)
Total Customers = DISTINCTCOUNT(orders[customer_id])
Average Discount % = AVERAGE(order_items[discount]) * 100
Revenue YoY % =
VAR PrevYearRevenue =
    CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
RETURN DIVIDE([Total Revenue] - PrevYearRevenue, PrevYearRevenue)
```

---

## 📈 Power BI Dashboard Insights

### Dashboard KPIs:
- **Total Orders:** 1,445  
- **Total Customers:** 1,445  
- **Total Revenue:** $6,662,615  
- **Revenue YoY%:** +1.37%

### Visualizations:
- 📊 **Bar Chart:** Sales by Brand  
- 📈 **Column Chart:** Sales by Category  
- 💰 **Pie Chart:** Sales by Store  
- 🧍‍♂️ **Table:** Top 10 Customers by Spending  
- 👩‍💼 **Stacked Column:** Staff Sales Performance  
- 🕒 **Line Chart:** Orders by Month-Year

---

## 📦 Deliverables
- `retail_sales.db` — SQLite Database  
- `retail_cleaned.xlsx` — Combined Excel Backup  
- `Retail_Sales_Report.docx` — Word Report  
- `Retail_Sales_Presentation.pptx` — Presentation  
- `README.md` — This file

---

## ✅ Summary
You have successfully:
1. Loaded 9 cleaned retail tables.  
2. Created `retail_sales.db` SQLite database.  
3. Performed SQL-based EDA with brand, category, store, and staff insights.  
4. Integrated with Power BI through ODBC.  
5. Created DAX measures and final KPIs.  
6. Designed interactive dashboards and exported results.  

This marks **project completion** 🎯

---
© 2025 | Retail Sales Analytics Project
