# Dominos Sales Analysis

A polished Power BI portfolio project focused on sales performance, menu mix, and product-level revenue patterns for a pizza business.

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

## Dashboard Screenshots

These are the screenshots included in the workspace, and they show the dashboard in a more natural way than the old preview image.

![Dashboard screenshot 1](Screenshot%202026-07-08%20000124.png)

![Dashboard screenshot 2](Screenshot%202026-07-08%20000143.png)

## SQL Questions and Answers

Here are the queries in a simpler format, with each one written the way you would normally reference it during analysis.

1. Total revenue

	```sql
	SELECT SUM(total_price) AS Total_Revenue FROM pizza_sales;
	```

2. Average order value

	```sql
	SELECT (SUM(total_price) / COUNT(DISTINCT order_id)) AS Avg_order_Value FROM pizza_sales;
	```

3. Total pizzas sold

	```sql
	SELECT SUM(quantity) AS Total_pizza_sold FROM pizza_sales;
	```

4. Total orders placed

	```sql
	SELECT COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales;
	```

5. Average pizzas per order

	```sql
	SELECT CAST(CAST(SUM(quantity) AS DECIMAL(10,2)) / CAST(COUNT(DISTINCT order_id) AS DECIMAL(10,2)) AS DECIMAL(10,2)) AS Avg_Pizzas_per_order FROM pizza_sales;
	```

6. Daily order trend

	```sql
	SELECT DATENAME(DW, order_date) AS order_day, COUNT(DISTINCT order_id) AS total_orders FROM pizza_sales GROUP BY DATENAME(DW, order_date);
	```

7. Monthly order trend

	```sql
	SELECT DATENAME(MONTH, order_date) AS Month_Name, COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales GROUP BY DATENAME(MONTH, order_date);
	```

8. Sales share by category

	```sql
	SELECT pizza_category, CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_revenue, CAST(SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales) AS DECIMAL(10,2)) AS PCT FROM pizza_sales GROUP BY pizza_category;
	```

9. Sales share by size

	```sql
	SELECT pizza_size, CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_revenue, CAST(SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales) AS DECIMAL(10,2)) AS PCT FROM pizza_sales GROUP BY pizza_size ORDER BY pizza_size;
	```

10. Best-selling category in February

	```sql
	SELECT pizza_category, SUM(quantity) AS Total_Quantity_Sold FROM pizza_sales WHERE MONTH(order_date) = 2 GROUP BY pizza_category ORDER BY Total_Quantity_Sold DESC;
	```

11. Top 5 pizzas by revenue

	```sql
	SELECT TOP 5 pizza_name, SUM(total_price) AS Total_Revenue FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Revenue DESC;
	```

12. Bottom 5 pizzas by revenue

	```sql
	SELECT TOP 5 pizza_name, SUM(total_price) AS Total_Revenue FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Revenue ASC;
	```

13. Top 5 pizzas by quantity sold

	```sql
	SELECT TOP 5 pizza_name, SUM(quantity) AS Total_Pizza_Sold FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Pizza_Sold DESC;
	```

14. Bottom 5 pizzas by quantity sold

	```sql
	SELECT TOP 5 pizza_name, SUM(quantity) AS Total_Pizza_Sold FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Pizza_Sold ASC;
	```

15. Top 5 pizzas by total orders

	```sql
	SELECT TOP 5 pizza_name, COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Orders DESC;
	```

16. Bottom 5 pizzas by total orders

	```sql
	SELECT TOP 5 pizza_name, COUNT(DISTINCT order_id) AS Total_Orders FROM pizza_sales GROUP BY pizza_name ORDER BY Total_Orders ASC;
	```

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
