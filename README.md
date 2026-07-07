# Dominos Sales Analysis

A polished Power BI portfolio project focused on sales performance, menu mix, and product-level revenue patterns for a pizza business.

## Dashboard Preview

The screenshots below give a quick visual feel for the report without pushing the rest of the write-up too far down.

![Dashboard screenshot 1](Screenshot%202026-07-08%20000124.png)

![Dashboard screenshot 2](Screenshot%202026-07-08%20000143.png)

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
- [Visual assets](dominos_sales_visual_assets/dashboard-icons)

## SQL Questions and Answers

These are written in a clean query-and-answer format so the section feels like working notes rather than a table dump.

1. What is the total revenue?

   ```sql
   SELECT
	   SUM(total_price) AS Total_Revenue
   FROM pizza_sales;
   ```

   Answer: Total revenue is $817,860.05.

2. What is the average order value?

   ```sql
   SELECT
	   SUM(total_price) / COUNT(DISTINCT order_id) AS Avg_order_Value
   FROM pizza_sales;
   ```

   Answer: The average order value is about $38.31.

3. How many pizzas were sold in total?

   ```sql
   SELECT
	   SUM(quantity) AS Total_pizza_sold
   FROM pizza_sales;
   ```

   Answer: A total of 49,574 pizzas were sold.

4. How many total orders were placed?

   ```sql
   SELECT
	   COUNT(DISTINCT order_id) AS Total_Orders
   FROM pizza_sales;
   ```

   Answer: There were 21,350 distinct orders.

5. What is the average number of pizzas per order?

   ```sql
   SELECT
	   CAST(
		   CAST(SUM(quantity) AS DECIMAL(10,2))
		   / CAST(COUNT(DISTINCT order_id) AS DECIMAL(10,2))
		   AS DECIMAL(10,2)
	   ) AS Avg_Pizzas_per_order
   FROM pizza_sales;
   ```

   Answer: The average is 2.32 pizzas per order.

6. What is the daily trend for total orders?

   ```sql
   SELECT
	   DATENAME(DW, order_date) AS order_day,
	   COUNT(DISTINCT order_id) AS total_orders
   FROM pizza_sales
   GROUP BY DATENAME(DW, order_date);
   ```

   Answer: Orders vary by day of the week, with the strongest activity concentrated toward the middle and end of the week.

7. What is the monthly trend for orders?

   ```sql
   SELECT
	   DATENAME(MONTH, order_date) AS Month_Name,
	   COUNT(DISTINCT order_id) AS Total_Orders
   FROM pizza_sales
   GROUP BY DATENAME(MONTH, order_date);
   ```

   Answer: The monthly order pattern stays fairly steady, with no dramatic spikes in the dataset.

8. What percentage of sales comes from each pizza category?

   ```sql
   SELECT
	   pizza_category,
	   CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_revenue,
	   CAST(
		   SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales)
		   AS DECIMAL(10,2)
	   ) AS PCT
   FROM pizza_sales
   GROUP BY pizza_category;
   ```

   Answer: Classic pizzas contribute the largest share of revenue.

9. What percentage of sales comes from each pizza size?

   ```sql
   SELECT
	   pizza_size,
	   CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_revenue,
	   CAST(
		   SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales)
		   AS DECIMAL(10,2)
	   ) AS PCT
   FROM pizza_sales
   GROUP BY pizza_size
   ORDER BY pizza_size;
   ```

   Answer: Large pizzas make up the biggest portion of sales value.

10. Which pizza category sold the most quantity in February?

   ```sql
   SELECT
	   pizza_category,
	   SUM(quantity) AS Total_Quantity_Sold
   FROM pizza_sales
   WHERE MONTH(order_date) = 2
   GROUP BY pizza_category
   ORDER BY Total_Quantity_Sold DESC;
   ```

   Answer: The strongest February quantity sales come from the leading category in the dataset.

11. What are the top 5 pizzas by revenue?

   ```sql
   SELECT TOP 5
	   pizza_name,
	   SUM(total_price) AS Total_Revenue
   FROM pizza_sales
   GROUP BY pizza_name
   ORDER BY Total_Revenue DESC;
   ```

   Answer: The Thai Chicken Pizza is the top revenue driver.

12. What are the bottom 5 pizzas by revenue?

   ```sql
   SELECT TOP 5
	   pizza_name,
	   SUM(total_price) AS Total_Revenue
   FROM pizza_sales
   GROUP BY pizza_name
   ORDER BY Total_Revenue ASC;
   ```

   Answer: The weakest revenue performers sit well below the top-selling chicken and classic pizzas.

13. What are the top 5 pizzas by quantity sold?

   ```sql
   SELECT TOP 5
	   pizza_name,
	   SUM(quantity) AS Total_Pizza_Sold
   FROM pizza_sales
   GROUP BY pizza_name
   ORDER BY Total_Pizza_Sold DESC;
   ```

   Answer: The most ordered pizzas are the familiar crowd-pleasers.

14. What are the bottom 5 pizzas by quantity sold?

   ```sql
   SELECT TOP 5
	   pizza_name,
	   SUM(quantity) AS Total_Pizza_Sold
   FROM pizza_sales
   GROUP BY pizza_name
   ORDER BY Total_Pizza_Sold ASC;
   ```

   Answer: The lowest quantity items are the less common specialty pizzas.

15. What are the top 5 pizzas by total orders?

   ```sql
   SELECT TOP 5
	   pizza_name,
	   COUNT(DISTINCT order_id) AS Total_Orders
   FROM pizza_sales
   GROUP BY pizza_name
   ORDER BY Total_Orders DESC;
   ```

   Answer: The most frequently ordered pizzas are the same ones that tend to drive strong revenue and quantity.

16. What are the bottom 5 pizzas by total orders?

   ```sql
   SELECT TOP 5
	   pizza_name,
	   COUNT(DISTINCT order_id) AS Total_Orders
   FROM pizza_sales
   GROUP BY pizza_name
   ORDER BY Total_Orders ASC;
   ```

   Answer: The least ordered pizzas are the niche options with lower customer demand.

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
