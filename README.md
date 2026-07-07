# Dominos Sales Analysis

A polished Power BI portfolio project focused on sales performance, menu mix, and product-level revenue patterns for a pizza business.

![Dashboard Preview](dominos_sales_dashboard_preview.png)

## Executive Summary

This project analyzes pizza sales data to answer core commercial questions around revenue, order volume, product performance, category mix, and customer purchasing behavior. The goal is to turn raw transactional data into a clear business story that supports operational and revenue decisions.

### Key KPI Snapshot

- Total Revenue: $817,860.05
- Total Orders: 21,350
- Total Pizzas Sold: 49,574
- Average Order Value: $38.31
- Average Pizzas per Order: 2.32

### Business Highlights

- Classic pizzas generated the highest revenue among all categories.
- Large pizzas contributed the largest share of revenue by size.
- The top revenue-driving pizza was The Thai Chicken Pizza.
- Premium chicken-based products appear repeatedly among the strongest revenue performers.

## Project Objective

The project was built as a portfolio-style business analysis case study to demonstrate how a sales dataset can be translated into executive-ready insights. It focuses on:

- Revenue performance
- Order trend analysis
- Product ranking by sales value and quantity
- Category and size contribution analysis
- Actionable commercial storytelling for decision makers

## Dataset Overview

The dataset contains transaction-level pizza sales records with fields such as order date, order time, pizza name, pizza size, pizza category, quantity, unit price, and total price.

### Main Files

- [Sales dataset](dominos_sales.csv)
- [Excel source file](dominos_sales_dataset.xlsx)
- [Power BI dashboard file](dominos_sales_dashboard.pbix)
- [SQL question set](dominos_sales_sql_queries.docx)
- [Visual assets](dominos_sales_visual_assets/dashboard-icons)

## Dashboard Preview

The image above is a clean portfolio-style preview generated from the sales data so the README presents a strong visual summary alongside the analysis.

## SQL Questions and Answers

| # | Business Question | SQL Answer |
|---|---|---|
| 1 | What is the total revenue? | `SELECT SUM(total_price) AS Total_Revenue FROM pizza_sales;` |
| 2 | What is the average order value? | `SELECT (SUM(total_price) / COUNT(DISTINCT order_id)) AS Avg_order_Value FROM pizza_sales;` |
| 3 | How many pizzas were sold in total? | `SELECT SUM(quantity) AS Total_pizza_sold FROM pizza_sales;` |
| 4 | How many total orders were placed? | `SELECT COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales;` |
| 5 | What is the average number of pizzas per order? | `SELECT CAST(CAST(SUM(quantity) AS DECIMAL(10,2)) / CAST(COUNT(DISTINCT order_id) AS DECIMAL(10,2)) AS DECIMAL(10,2)) AS Avg_Pizzas_per_order FROM pizza_sales;` |
| 6 | What is the daily trend for total orders? | `SELECT DATENAME(DW, order_date) AS order_day, COUNT(DISTINCT order_id) AS total_orders FROM pizza_sales GROUP BY DATENAME(DW, order_date);` |
| 7 | What is the monthly trend for orders? | `SELECT DATENAME(MONTH, order_date) AS Month_Name, COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales GROUP BY DATENAME(MONTH, order_date);` |
| 8 | What percentage of sales comes from each pizza category? | `SELECT pizza_category, CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_revenue, CAST(SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales) AS DECIMAL(10,2)) AS PCT FROM pizza_sales GROUP BY pizza_category;` |
| 9 | What percentage of sales comes from each pizza size? | `SELECT pizza_size, CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_revenue, CAST(SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales) AS DECIMAL(10,2)) AS PCT FROM pizza_sales GROUP BY pizza_size ORDER BY pizza_size;` |
| 10 | Which pizza category sold the most quantity in February? | `SELECT pizza_category, SUM(quantity) AS Total_Quantity_Sold FROM pizza_sales WHERE MONTH(order_date) = 2 GROUP BY pizza_category ORDER BY Total_Quantity_Sold DESC;` |
| 11 | What are the top 5 pizzas by revenue? | `SELECT TOP 5 pizza_name, SUM(total_price) AS Total_Revenue FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Revenue DESC;` |
| 12 | What are the bottom 5 pizzas by revenue? | `SELECT TOP 5 pizza_name, SUM(total_price) AS Total_Revenue FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Revenue ASC;` |
| 13 | What are the top 5 pizzas by quantity sold? | `SELECT TOP 5 pizza_name, SUM(quantity) AS Total_Pizza_Sold FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Pizza_Sold DESC;` |
| 14 | What are the bottom 5 pizzas by quantity sold? | `SELECT TOP 5 pizza_name, SUM(quantity) AS Total_Pizza_Sold FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Pizza_Sold ASC;` |
| 15 | What are the top 5 pizzas by total orders? | `SELECT TOP 5 pizza_name, COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Orders DESC;` |
| 16 | What are the bottom 5 pizzas by total orders? | `SELECT TOP 5 pizza_name, COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Orders ASC;` |

## Interpretation Notes

- Large pizzas generate the highest monetary value, but volume concentration is still spread across multiple categories.
- The top products are dominated by chicken-based and classic-style pizzas, which suggests strong customer preference for familiar, protein-rich offerings.
- The analysis can be extended further by adding store location, day-part segmentation, or promotional period analysis.

## How To Use

1. Open `dominos_sales_dashboard.pbix` in Power BI Desktop.
2. Connect the report to `dominos_sales.csv` if required.
3. Review the dashboard pages and compare them against the KPI summary in this README.
4. Use the SQL section as a reference for recreating the analysis in SQL Server or another compatible database.

## Portfolio Value

This project is structured to read like a business analyst portfolio case study:

- Clear business problem framing
- Measurable KPI outcomes
- Visual dashboard storytelling
- Reusable SQL analysis patterns
- Strong presentation for recruiters, hiring managers, and stakeholders

## Repository Name

The project has been aligned to the Dominos branding requested by the user, replacing the earlier pizza-sales naming across the core assets and documentation.
