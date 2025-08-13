## 🍽️ README: Identify Zomato Customers Who Ordered Only on Weekends (Last 3 Months)

### 📌 Objective

This SQL program identifies Zomato customers who placed **orders exclusively on weekends** (Saturday or Sunday) within the **last 3 months**. This insight is valuable for designing **targeted weekend promotions** or understanding customer behavior patterns.

### 🗃️ Table Structure: `zomato_orders`

| Column Name     | Data Type     | Description                          |
|-----------------|---------------|--------------------------------------|
| `order_id`      | `INT`         | Unique identifier for each order     |
| `customer_id`   | `INT`         | Unique identifier for each customer  |
| `customer_name` | `VARCHAR(50)` | Name of the customer                 |
| `order_date`    | `DATE`        | Date the order was placed            |

### 📥 Sample Data

```sql
INSERT INTO zomato_orders VALUES
(1, 1001, 'Gowtham', '2025-04-05'), -- Saturday
(2, 1001, 'Gowtham', '2025-04-06'), -- Sunday
(3, 1001, 'Gowtham', '2025-04-12'); -- Saturday
```

### 🧠 Logic Breakdown

- **Step 1:** Use `DAYOFWEEK(order_date)` to classify each order:
  - `1` = Sunday
  - `7` = Saturday
  - `2–6` = Monday to Friday (weekdays)
- **Step 2:** Use a Common Table Expression (CTE) to:
  - Flag customers who placed **any weekday orders** (`weekday_order = 1`)
  - Flag customers who placed **any weekend orders** (`weekend_order = 1`)
- **Step 3:** Filter for customers who:
  - Ordered on weekends (`weekend_order = 1`)
  - Did **not** order on weekdays (`weekday_order = 0`)

### 🧮 SQL Query

```sql
WITH order_days AS (
  SELECT customer_id,
    MAX(CASE WHEN DAYOFWEEK(order_date) BETWEEN 2 AND 6 THEN 1 ELSE 0 END) AS weekday_order,
    MAX(CASE WHEN DAYOFWEEK(order_date) IN (1,7) THEN 1 ELSE 0 END) AS weekend_order
  FROM zomato_orders
  WHERE order_date >= DATE_SUB(CURDATE(), INTERVAL 3 MONTH)
  GROUP BY customer_id
)
SELECT customer_id
FROM order_days
WHERE weekend_order = 1 AND weekday_order = 0;
```
### ✅ OUTPUT:
Returns a list of customer IDs who:
- Placed **at least one order** on a weekend.
- Placed **no orders** on weekdays in the last 3 months.
---

### 📌 Use Cases
- 🎯 Weekend-only discount campaigns
- 📊 Behavioral segmentation for time-based ordering
- 📈 Optimizing delivery resources for weekend peaks
---


