# Sales Data Analysis – B2B vs B2C (SQL Project)

## Project Overview
In this project, I analyze sales transaction data to understand which customer segments generate the highest revenue and why.
The focus is on comparing B2B, SMB, and Enterprise customers using SQL-based analysis.

## Tools & Technologies
- PostgreSQL
- SQL (JOIN, GROUP BY, CASE, Aggregations)
- pgAdmin

## Dataset Description
The dataset contains sales transactions with the following attributes:
- Order date
- Customer name
- Product and category
- Quantity and price
- Country

Additional tables were created to enrich the analysis:
- customers (customer segmentation)
- products (product categories)

## Analysis Steps
1. Created relational tables in PostgreSQL
2. Joined sales data with customer segmentation data
3. Calculated total revenue, average order value, and unit prices
4. Classified orders into High / Medium / Low value using CASE
5. Compared revenue performance across customer segments

## Key Insights
- B2B customers generate the highest total revenue
- All high-value orders come from the B2B segment
- B2B performance is driven by higher average unit prices, not higher sales volume
- Other segments place more orders but with lower revenue per order

## Example SQL Query
```sql
SELECT
  c.segment,
  COUNT(*) AS orders,
  SUM(s.quantity) AS total_units,
  ROUND(AVG(s.price), 2) AS avg_unit_price,
  SUM(s.quantity * s.price) AS revenue,
  ROUND(AVG(s.quantity * s.price), 2) AS avg_order_value
FROM sales s
JOIN customers c
  ON s.customer = c.customer_name
GROUP BY c.segment
ORDER BY revenue DESC;
