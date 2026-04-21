# Sales Trend Analysis Using SQL

## Objective
The objective of this project is to analyze monthly revenue and order volume using SQL aggregation functions. The analysis helps identify sales trends, top-performing months, and overall business performance.

## Tools Used
- MySQL Workbench 8.0 CE
- SQL

## Dataset Information
The dataset used in this project is `online_sales`.

Columns:
- order_id: Unique order number
- order_date: Date of order
- amount: Order amount
- product_id: Product identifier

## SQL Concepts Used
- CREATE TABLE
- INSERT INTO
- SELECT
- SUM()
- AVG()
- MIN()
- MAX()
- COUNT(DISTINCT)
- GROUP BY
- ORDER BY
- LIMIT
- YEAR()
- MONTH()

## Analysis Performed
1. Created online_sales table
2. Inserted sample sales data
3. Calculated monthly revenue
4. Calculated order volume
5. Identified top 3 months by sales
6. Calculated product-wise sales
7. Calculated average order value
8. Calculated minimum and maximum order amount

## Key Findings
- Revenue increased from January to May.
- May had the highest sales revenue.
- January had the lowest sales revenue.
- Order volume remained constant across all months.
- Higher-value orders in May resulted in the highest revenue.
- March and April also showed strong sales performance.

## Files Included
- sales_trend_analysis.sql
- README.md
- Sales_Trend_Analysis_Report.pdf
- screenshots folder
