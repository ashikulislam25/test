# 🛒 Super Store Sales Analysis

## Project Overview

**Project Title:** Super Store Sales Analysis
**Level:** Intermediate
**Database:** super_store
**Tool:** MySQL

This project demonstrates SQL skills and techniques used by data analysts to explore and analyze a retail super store dataset. The project covers database exploration, advanced SQL queries, window functions, and customer segmentation using RFM analysis and Cohort Analysis. It is ideal for those looking to strengthen their SQL skills with real-world business scenarios.

---

## 📁 Database Schema

The project uses the `super_store` database with 4 tables:

| Table      | Description                          |
|------------|--------------------------------------|
| `customer`  | Customer information (name, city, etc.) |
| `employee`  | Employee details (name, department, etc.) |
| `orders`    | Order transactions (date, amount, quantity, etc.) |
| `product`   | Product catalog (name, category, price, etc.) |

---

## 🎯 Objectives

- Explore and understand the super store dataset
- Perform sales trend analysis (monthly, yearly, running totals)
- Analyze customer behavior and segmentation
- Evaluate employee and department performance
- Identify top products and categories by revenue

---

## 📊 Project Structure & SQL Queries

### 1. 🔍 Data Exploration

```sql
SELECT * FROM customer;
SELECT * FROM employee;
SELECT * FROM orders;
SELECT * FROM product;
```

---

### 2. 💰 Sales Analysis

#### Total Revenue
```sql
SELECT SUM(total_amount)
FROM orders;
```

#### Best-Selling Category
```sql
SELECT 
    p.Category,
    SUM(total_amount)
FROM orders o
LEFT JOIN product p ON o.product_id = p.Product_ID
GROUP BY 1;
```

#### Monthly / Yearly Sales
```sql
SELECT 
    DATE_FORMAT(order_date, '%b') AS Month,
    DATE_FORMAT(order_date, '%Y') AS Year,
    SUM(total_amount) AS total_sales
FROM orders
GROUP BY 1, 2
ORDER BY 1, 2;
```

#### Sales Running Total & Percent of Annual Total
```sql
SELECT  
    DATE_FORMAT(order_date, '%m') AS Month,
    DATE_FORMAT(order_date, '%Y') AS Year,
    COUNT(*) AS total_order,
    SUM(quantity) AS quantity,
    SUM(total_amount) AS total_amount,
    SUM(SUM(total_amount)) OVER (
        PARTITION BY DATE_FORMAT(order_date, '%Y') 
        ORDER BY DATE_FORMAT(order_date, '%m')
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total,
    ROUND(SUM(SUM(total_amount)) OVER (
        PARTITION BY DATE_FORMAT(order_date, '%Y') 
        ORDER BY DATE_FORMAT(order_date, '%m')
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) / SUM(SUM(total_amount)) OVER (
        PARTITION BY DATE_FORMAT(order_date, '%Y')
    ) * 100, 1) AS percent_of_annual_total
FROM orders
GROUP BY 1, 2
ORDER BY 2, 1;
```

#### Sales Moving Average (3-Month)
```sql
SELECT
    MONTH(order_date) AS month,
    YEAR(order_date) AS year, 
    COUNT(*) AS total_order,
    SUM(quantity) AS quantity,
    SUM(total_amount) AS total_amount,
    ROUND(AVG(SUM(total_amount)) OVER (
        ORDER BY YEAR(order_date), MONTH(order_date)
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ), 1) AS moving_average
FROM orders
GROUP BY 1, 2
ORDER BY 2, 1;
```

#### Sales Growth Rate vs Previous Month
```sql
SELECT 
    MONTH(order_date) AS month,
    YEAR(order_date) AS year,
    SUM(total_amount) AS total_amount,
    LAG(SUM(total_amount)) OVER (
        ORDER BY YEAR(order_date), MONTH(order_date)
    ) AS previous_month,
    ROUND((SUM(total_amount) - LAG(SUM(total_amount)) OVER (
        ORDER BY YEAR(order_date), MONTH(order_date)
    )) / LAG(SUM(total_amount)) OVER (
        ORDER BY YEAR(order_date), MONTH(order_date)
    ) * 100, 1) AS growth_rate
FROM orders
GROUP BY 1, 2
ORDER BY 2, 1;
```

#### Average Order Value
```sql
SELECT 
    MONTH(order_date) AS month,
    YEAR(order_date) AS year,
    SUM(total_amount) AS total_amount,
    ROUND(AVG(total_amount), 1) AS avg_order_value
FROM orders
GROUP BY 1, 2
ORDER BY 2, 1;
```

---

### 3. 👥 Customer Analysis

#### City with Most Orders
```sql
SELECT city, SUM(total_amount)
FROM customer c 
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY 1
ORDER BY 2 DESC;
```

#### Top 5 Customers by Revenue
```sql
SELECT o.customer_id, customer_name, SUM(total_amount)
FROM customer c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY 1, 2
ORDER BY 3 DESC
LIMIT 5;
```

#### Largest Region by Customer Base
```sql
SELECT 
    city,
    COUNT(DISTINCT c.customer_id),
    SUM(total_amount)
FROM customer c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY 1
ORDER BY 3 DESC;
```

#### Customer Lifetime Value (CLV)
```sql
SELECT 
    customer_id,
    COUNT(DISTINCT order_id) AS total_order,
    SUM(quantity) AS total_quantity,
    AVG(total_amount) AS avg_order_value,
    SUM(total_amount) AS total_spent
FROM orders
GROUP BY 1
ORDER BY 5 DESC;
```

#### New vs Returning Customers
```sql
SELECT 
    customer_id,
    COUNT(order_id) AS total_order,
    SUM(total_amount) AS total_amount,
    IF(COUNT(order_id) > 1, 'Returning', 'New') AS customer_status
FROM orders
GROUP BY 1;
```

#### Customers with No Orders in Last 20+ Days
```sql
WITH ref_da AS (
    SELECT MAX(order_date) AS ref_date FROM orders
)
SELECT
    customer_id,
    MIN(order_date) AS first_order,
    MAX(order_date) AS last_order,
    DATEDIFF(ref_da.ref_date, MAX(order_date)) AS date_diff
FROM orders
CROSS JOIN ref_da
GROUP BY 1, ref_da.ref_date
HAVING date_diff >= 20
ORDER BY 4 DESC;
```

---

### 4. 👨‍💼 Employee Analysis

#### Employee with Most Orders Handled
```sql
SELECT 
    employee_id,
    (SELECT employee_name FROM employee e WHERE e.employee_id = o.employee_id) AS employee_name,
    COUNT(DISTINCT order_id) AS total_order,
    SUM(total_amount) AS total_amount,
    ROUND(AVG(total_amount), 1) AS avg_order_value
FROM orders o
GROUP BY 1;
```

#### Department Revenue Contribution
```sql
SELECT 
    e.department,
    COUNT(DISTINCT order_id) AS total_order,
    SUM(total_amount) AS total_amount,
    ROUND(AVG(total_amount), 1) AS avg_order_value
FROM orders o
LEFT JOIN employee e ON o.employee_id = e.employee_id
GROUP BY 1;
```

#### Employee Sales Performance Ranking
```sql
SELECT 
    employee_id,
    COUNT(DISTINCT order_id) AS total_order,
    SUM(total_amount) AS total_amount,
    ROW_NUMBER() OVER (ORDER BY SUM(total_amount) DESC) AS sales_rank
FROM orders o
GROUP BY 1;
```

#### Monthly Employee Sales Comparison
```sql
SELECT 
    MONTH(order_date) AS month,
    YEAR(order_date) AS year,
    employee_id,
    COUNT(DISTINCT order_id) AS total_order,
    SUM(total_amount) AS total_amount,
    LAG(SUM(total_amount)) OVER (
        ORDER BY YEAR(order_date), MONTH(order_date)
    ) AS previous_month
FROM orders
GROUP BY 1, 2, 3
ORDER BY 2, 1;
```

---

### 5. 📦 Product Analysis

#### Average Product Price
```sql
SELECT 
    *,
    ROUND(AVG(Price) OVER(), 1) AS avg_product_price
FROM product;
```

#### Top 5 Products by Revenue
```sql
SELECT 
    o.product_id,
    product_name,
    SUM(quantity),
    SUM(total_amount) AS amount
FROM orders o
JOIN product p ON o.product_id = p.product_id
GROUP BY 1, 2
ORDER BY 4 DESC
LIMIT 5;
```

#### Bottom 5 Products (Least Sold)
```sql
SELECT 
    o.product_id,
    product_name,
    SUM(quantity),
    SUM(total_amount) AS amount
FROM orders o
JOIN product p ON o.product_id = p.product_id
GROUP BY 1, 2
ORDER BY 4 ASC
LIMIT 5;
```

#### Category Revenue Share (%)
```sql
SELECT 
    Category,
    SUM(quantity),
    SUM(total_amount) AS amount
FROM orders o
JOIN product p ON o.product_id = p.product_id
GROUP BY 1
ORDER BY 3 DESC;
```

---

### 6. 🧠 Advanced Analysis

#### RFM Analysis (Customer Segmentation)

RFM stands for **Recency**, **Frequency**, and **Monetary** — a proven model for customer segmentation.

```sql
WITH ref_table AS (
    SELECT MAX(order_date) AS ref_date FROM orders
),
rfm AS (
    SELECT 
        customer_id,
        DATEDIFF(r.ref_date, MAX(order_date)) AS recency,
        COUNT(DISTINCT order_id) AS frequency,
        SUM(total_amount) AS monetary
    FROM orders o
    CROSS JOIN ref_table r
    GROUP BY 1, r.ref_date
),
final_rfm AS (
    SELECT 
        customer_id, recency, frequency, monetary,
        NTILE(5) OVER (ORDER BY recency DESC) AS r_recency,
        NTILE(5) OVER (ORDER BY frequency ASC) AS r_frequency,
        NTILE(5) OVER (ORDER BY monetary ASC) AS r_monetary
    FROM rfm
),
rfm_combination AS (
    SELECT 
        r.*,
        r_recency + r_frequency + r_monetary AS total_rfm_score,
        CONCAT_WS('', r_recency, r_frequency, r_monetary) AS rfm_combination 
    FROM final_rfm r
)
SELECT
    customer_id, recency, frequency, monetary,
    total_rfm_score, rfm_combination,
    CASE
        WHEN rfm_combination IN (455,515,542,544,552,553,452,545,554,555) THEN 'Champions'
        WHEN rfm_combination IN (344,345,353,354,355,443,451,342,351,352,441,442,444,445,453,454,541,543,551) THEN 'Loyal Customers'
        WHEN rfm_combination IN (513,413,511,411,512,341,412,343,514) THEN 'Potential Loyalists'
        WHEN rfm_combination IN (414,415,214,211,212,213,241,251,312,314,311,313,315,243,245,252,253,255,242,244,254) THEN 'Promising Customers'
        WHEN rfm_combination IN (141,142,143,144,151,152,155,145,153,154,215) THEN 'Needs Attention'
        WHEN rfm_combination IN (113,111,112,114,115) THEN 'About to Sleep'
        ELSE 'Other'
    END AS customer_segment
FROM rfm_combination;
```

#### Cohort Analysis (Customer Retention)

Tracks how many customers return month after month since their first purchase.

```sql
WITH base_data AS (
    SELECT
        customer_id,
        order_date,
        MIN(order_date) OVER (PARTITION BY customer_id) AS first_transaction_date
    FROM orders
),
cohort_calc AS (
    SELECT 
        DATE_FORMAT(first_transaction_date, '%Y-%m-01') AS cohort,
        customer_id,
        CONCAT('Month_', 
            (YEAR(order_date) - YEAR(first_transaction_date)) * 12 + 
            (MONTH(order_date) - MONTH(first_transaction_date))
        ) AS cohort_month
    FROM base_data
)
SELECT
    cohort,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_0'  THEN customer_id END) AS Month_0,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_1'  THEN customer_id END) AS Month_1,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_2'  THEN customer_id END) AS Month_2,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_3'  THEN customer_id END) AS Month_3,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_4'  THEN customer_id END) AS Month_4,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_5'  THEN customer_id END) AS Month_5,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_6'  THEN customer_id END) AS Month_6,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_7'  THEN customer_id END) AS Month_7,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_8'  THEN customer_id END) AS Month_8,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_9'  THEN customer_id END) AS Month_9,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_10' THEN customer_id END) AS Month_10,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_11' THEN customer_id END) AS Month_11,
    COUNT(DISTINCT CASE WHEN cohort_month = 'Month_12' THEN customer_id END) AS Month_12
FROM cohort_calc
GROUP BY cohort
ORDER BY cohort;
```

---

## 📌 Key Findings

- **Sales Trends:** Monthly and yearly breakdowns reveal peak sales seasons and growth patterns.
- **Customer Segmentation:** RFM analysis identifies Champions, Loyal, At-Risk, and Dormant customers.
- **Cohort Retention:** Cohort analysis tracks how well the business retains customers over time.
- **Top Performers:** Identified top 5 customers, best-selling products, and highest-revenue categories.
- **Employee Insights:** Department-wise and individual employee performance ranked by revenue.
- **Growth Tracking:** Month-over-month growth rate and 3-month moving average highlight sales momentum.

---

## 🚀 How to Use

1. **Clone the Repository**
   ```bash
   git clone https://github.com/ashikulislam25/super-store-sales-analysis.git
   ```

2. **Set Up the Database**
   - Import your dataset into MySQL
   - Run `USE super_store;` to select the database

3. **Run the Queries**
   - Execute queries section by section from the SQL file
   - Each section is clearly labeled with comments

4. **Explore Further**
   - Modify filters, date ranges, or groupings to uncover new insights

---

## 🛠️ Tools & Technologies

- **Database:** MySQL
- **Concepts Used:** Joins, Aggregations, Window Functions (LAG, RANK, NTILE, SUM OVER), CTEs, Date Functions, CASE statements, Subqueries

---

## ✍️ Author

**ashikulislam25**

This project is part of my data analyst portfolio, showcasing practical SQL skills for real-world business analysis.

- 🔗 GitHub: [github.com/ashikulislam25](https://github.com/ashikulislam25)

---

## ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub — it means a lot!
