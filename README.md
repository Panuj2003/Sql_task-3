SQL Sales Data Analysis — Task 3

This project contains a complete SQL-based analysis of a retail sales dataset.
Using SQLite, multiple business insights were generated — including total revenue, top-selling products, best city, and monthly performance.

 Dataset Description 

The dataset contains retail sales transaction details with the following columns:

c1 → Order ID

c2 → Product Name

c3 → Quantity Ordered

c4 → Price of each item

c5 → Order Date

c6 → Purchase Address



 Tools Used

SQLite (sqliteonline.com / extendsclass.com)

CSV dataset uploaded manually

SQL queries for analysis

PDF containing all SQL outputs and screenshots

 SQL Queries Performed
Preview of Dataset
SELECT * FROM sales_data LIMIT 5;

Total Revenue Calculation
SELECT SUM(c3 * c4) AS total_revenue
FROM sales_data;

Top Selling Products
SELECT c2 AS product,
       SUM(c3) AS total_sold
FROM sales_data
GROUP BY product
ORDER BY total_sold DESC;

Revenue Per Product
SELECT c2 AS product,
       SUM(c3 * c4) AS revenue
FROM sales_data
GROUP BY product
ORDER BY revenue DESC;

Monthly Revenue
SELECT SUBSTR(c5, 1, 2) AS month,
       SUM(c3 * c4) AS revenue
FROM sales_data
GROUP BY month
ORDER BY month;

Best Month for Sales
SELECT month, revenue
FROM (
    SELECT SUBSTR(c5, 1, 2) AS month,
           SUM(c3 * c4) AS revenue
    FROM sales_data
    GROUP BY month
)
ORDER BY revenue DESC
LIMIT 1;

City-wise Orders
SELECT city, COUNT(*) AS total_orders
FROM (
  SELECT 
    CASE
      WHEN instr(after1, ',') > 0
      THEN TRIM(substr(after1, 1, instr(after1, ',') - 1))
      ELSE TRIM(after1)
    END AS city
  FROM (
    SELECT c6,
           substr(c6, instr(c6, ',') + 1) AS after1
    FROM sales_data
  )
)
GROUP BY city
ORDER BY total_orders DESC;

Creating a View
DROP VIEW IF EXISTS product_revenue;

CREATE VIEW product_revenue AS
SELECT c2 AS product,
       SUM(c3 * c4) AS total_revenue,
       SUM(c3) AS units_sold
FROM sales_data
GROUP BY product;

Report

All SQL outputs and screenshots have been combined into a PDF named:

sql task3

This PDF contains:

Each query

Clean output screenshots

All steps required in Task 3

Conclusion

This SQL Project demonstrates:

Data understanding

Sales performance analytics

Identifying best month and best city

Revenue insights

SQL views for further insights
