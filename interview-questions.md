# SQL Scenario-Based Interview Questions

21 practice questions, each framed as a real business scenario. Every answer uses standard ANSI SQL (window functions, CTEs) that works on PostgreSQL and SQL Server with minor syntax tweaks (see the [engine differences table](README.md#engine-differences) in the main cheat sheet).

---

### Q1. Customers with zero orders

**Scenario:** Marketing wants a list of signed-up customers who have never placed an order.

**Tables:** `customers(customer_id, name, signup_date)`, `orders(order_id, customer_id, order_date, amount)`

**Task:** Return `customer_id` and `name` for customers with no order records.

```sql
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

---

### Q2. Second-highest salary per department

**Scenario:** HR needs the second-highest distinct salary in each department, including ties.

**Tables:** `employees(emp_id, name, dept_id, salary)`, `departments(dept_id, dept_name)`

**Task:** Return employees whose salary rank is 2 within their department.

```sql
WITH r AS (
    SELECT e.*, DENSE_RANK() OVER (
        PARTITION BY dept_id ORDER BY salary DESC
    ) AS dr
    FROM employees e
)
SELECT dept_id, emp_id, name, salary
FROM r
WHERE dr = 2;
```

---

### Q3. Top 3 products by category revenue

**Scenario:** An e-commerce team wants best sellers by category based on revenue, not quantity.

**Tables:** `products(product_id, product_name, category)`, `order_items(order_id, product_id, qty, unit_price)`

**Task:** Find the top 3 products per category by total revenue.

```sql
WITH rev AS (
    SELECT p.category, p.product_id,
           SUM(oi.qty * oi.unit_price) AS revenue
    FROM order_items oi
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.category, p.product_id
),
r AS (
    SELECT *, DENSE_RANK() OVER (
        PARTITION BY category ORDER BY revenue DESC
    ) AS rk
    FROM rev
)
SELECT category, product_id, revenue
FROM r
WHERE rk <= 3;
```

---

### Q4. Duplicate customer emails

**Scenario:** A CRM table has duplicate emails because users signed up multiple times.

**Tables:** `customers(customer_id, email, name, updated_at)`

**Task:** Identify duplicate rows to remove, keeping the newest record per email.

```sql
WITH x AS (
    SELECT customer_id, email,
        ROW_NUMBER() OVER (
            PARTITION BY LOWER(email)
            ORDER BY updated_at DESC, customer_id DESC
        ) AS rn
    FROM customers
    WHERE email IS NOT NULL
)
SELECT customer_id, email
FROM x
WHERE rn > 1;
```

---

### Q5. Month-over-month sales growth

**Scenario:** Finance wants monthly sales and the percentage growth from the previous month.

**Tables:** `orders(order_id, order_date, amount)`

**Task:** Calculate monthly sales and MoM growth percentage.

```sql
WITH m AS (
    SELECT DATE_TRUNC('month', order_date) AS month, SUM(amount) AS sales
    FROM orders
    GROUP BY 1
)
SELECT month, sales,
    ROUND(100.0 * (sales - LAG(sales) OVER (ORDER BY month)) /
        NULLIF(LAG(sales) OVER (ORDER BY month), 0), 2) AS mom_pct
FROM m;
```

---

### Q6. Running total per customer

**Scenario:** A payments team wants cumulative spend after each payment.

**Tables:** `payments(payment_id, customer_id, payment_date, amount)`

**Task:** Show each payment with the customer-level running total.

```sql
SELECT customer_id, payment_date, amount,
    SUM(amount) OVER (
        PARTITION BY customer_id
        ORDER BY payment_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM payments;
```

---

### Q7. 7-day rolling average sales

**Scenario:** Leadership tracks short-term trend smoothing using a 7-day rolling average.

**Tables:** `daily_sales(sale_date, sales_amount)` — assume one row per day.

**Task:** Calculate the rolling average for the current day and the previous 6 days.

```sql
SELECT sale_date, sales_amount,
    AVG(sales_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS avg_7d
FROM daily_sales;
```

---

### Q8. Orders shipped late

**Scenario:** Operations considers an order late if it ships more than 2 days after the order date.

**Tables:** `orders(order_id, order_date)`, `shipments(order_id, shipped_date, status)`

**Task:** Return late-shipped order IDs and shipped dates.

```sql
SELECT o.order_id, s.shipped_date
FROM orders o
JOIN shipments s ON s.order_id = o.order_id
WHERE s.shipped_date > o.order_date + INTERVAL '2 day';
```

---

### Q9. Employees earning more than their manager

**Scenario:** HR wants to flag employees whose salary exceeds their direct manager's salary.

**Tables:** `employees(emp_id, name, manager_id, salary)`

**Task:** Return employee, manager, and both salaries.

```sql
SELECT e.name AS employee, e.salary,
       m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON m.emp_id = e.manager_id
WHERE e.salary > m.salary;
```

---

### Q10. Customers who bought every product in a category

**Scenario:** A category manager wants customers who bought every product in Electronics.

**Tables:** `customers`, `orders(order_id, customer_id)`, `order_items(order_id, product_id)`, `products(product_id, category)`

**Task:** Find customers who purchased every Electronics product at least once.

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM products p
    WHERE p.category = 'Electronics'
    AND NOT EXISTS (
        SELECT 1
        FROM orders o
        JOIN order_items oi ON oi.order_id = o.order_id
        WHERE o.customer_id = c.customer_id
        AND oi.product_id = p.product_id
    )
);
```

This is the classic "relational division" pattern: no Electronics product exists that this customer *hasn't* bought.

---

### Q11. 7-day repeat purchase retention

**Scenario:** Growth wants users who placed another order within 7 days of their first order.

**Tables:** `orders(order_id, customer_id, order_date)`

**Task:** Return retained customers based on a second purchase within 7 days.

```sql
WITH f AS (
    SELECT customer_id, MIN(order_date) AS first_date
    FROM orders
    GROUP BY customer_id
)
SELECT DISTINCT f.customer_id
FROM f
JOIN orders o ON o.customer_id = f.customer_id
WHERE o.order_date > f.first_date
  AND o.order_date <= f.first_date + INTERVAL '7 day';
```

---

### Q12. 3+ consecutive login days

**Scenario:** Product wants to identify highly engaged users with login streaks.

**Tables:** `logins(user_id, login_date)`

**Task:** Find users with at least 3 consecutive login dates.

```sql
WITH d AS (
    SELECT DISTINCT user_id, login_date::date AS dt
    FROM logins
),
g AS (
    SELECT user_id, dt,
        dt - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY dt))::int AS grp
    FROM d
)
SELECT user_id, MIN(dt) AS start_date, MAX(dt) AS end_date, COUNT(*) AS days
FROM g
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

This is the "gaps and islands" technique: subtracting a sequential row number from a date gives the same value for every date in a consecutive run, so grouping by that value finds each streak.

---

### Q13. Salary above department average

**Scenario:** HR needs employees whose salary is higher than their department's average.

**Tables:** `employees(emp_id, name, dept_id, salary)`

**Task:** Return employees with salary greater than the department average.

```sql
SELECT emp_id, name, dept_id, salary FROM (
    SELECT e.*, AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
    FROM employees e
) x
WHERE salary > dept_avg;
```

---

### Q14. Cancellation rate by city

**Scenario:** A rides team wants the cancellation percentage per city across all requested trips.

**Tables:** `trips(trip_id, city_id, status, request_date)`

**Task:** Calculate total trips and cancellation rate percentage for each city.

```sql
SELECT city_id, COUNT(*) AS total_trips,
    ROUND(100.0 * SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) / COUNT(*), 2) AS cancel_pct
FROM trips
GROUP BY city_id;
```

---

### Q15. Latest order per customer

**Scenario:** Support wants the latest order for every customer; ties break on the highest order_id.

**Tables:** `orders(order_id, customer_id, order_date, amount)`

**Task:** Return one latest-order row per customer.

```sql
WITH x AS (
    SELECT o.*, ROW_NUMBER() OVER (
        PARTITION BY customer_id
        ORDER BY order_date DESC, order_id DESC
    ) AS rn
    FROM orders o
)
SELECT order_id, customer_id, order_date, amount
FROM x
WHERE rn = 1;
```

---

### Q16. Products never sold

**Scenario:** Inventory wants products listed in the catalog but never present in any order item.

**Tables:** `products(product_id, product_name)`, `order_items(order_id, product_id, qty)`

**Task:** Find products with zero sales records.

```sql
SELECT p.product_id, p.product_name
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE oi.order_id IS NULL;
```

---

### Q17. High-value customers

**Scenario:** CRM wants customers with at least 3 orders and total spend above 10,000.

**Tables:** `orders(order_id, customer_id, amount)`

**Task:** Return qualifying customers with order count and total spend.

```sql
SELECT customer_id,
    COUNT(DISTINCT order_id) AS orders_count,
    SUM(amount) AS total_spend
FROM orders
GROUP BY customer_id
HAVING COUNT(DISTINCT order_id) >= 3 AND SUM(amount) > 10000;
```

---

### Q18. Overlapping room bookings

**Scenario:** A hotel system must detect booking conflicts for the same room.

**Tables:** `room_bookings(booking_id, room_id, start_time, end_time)`

**Task:** Find booking pairs that overlap in time.

```sql
SELECT a.room_id, a.booking_id, b.booking_id AS conflicting_booking
FROM room_bookings a
JOIN room_bookings b
    ON a.room_id = b.room_id
    AND a.booking_id < b.booking_id
    AND a.start_time < b.end_time
    AND b.start_time < a.end_time;
```

The `a.booking_id < b.booking_id` condition avoids comparing a booking with itself and avoids listing each conflicting pair twice.

---

### Q19. Average rating per product (active reviewers only)

**Scenario:** Trust & safety wants ratings counted only from active reviewers with at least 5 reviews.

**Tables:** `reviews(review_id, customer_id, product_id, rating, review_date)`

**Task:** Return `product_id` and average rating, counting only reviews from customers with 5+ total reviews.

```sql
WITH active AS (
    SELECT customer_id FROM reviews
    GROUP BY customer_id HAVING COUNT(*) >= 5
)
SELECT product_id, ROUND(AVG(rating), 2) AS avg_rating
FROM reviews
WHERE customer_id IN (SELECT customer_id FROM active)
GROUP BY product_id;
```

---

### Q20. Page visits before first purchase

**Scenario:** Marketing wants to know how many pages users visited before making their first purchase.

**Tables:** `page_views(user_id, view_time)`, `orders(order_id, user_id, order_time)`

**Task:** For each user, count page views that occurred before their first purchase.

```sql
WITH first_order AS (
    SELECT user_id, MIN(order_time) AS first_time
    FROM orders
    GROUP BY user_id
)
SELECT p.user_id, COUNT(*) AS page_views_before_purchase
FROM page_views p
JOIN first_order f ON f.user_id = p.user_id
WHERE p.view_time < f.first_time
GROUP BY p.user_id;
```

---

### Q21. Top customers by profit

**Scenario:** Sales wants the top 5 customers by profit (revenue minus discount) in the last 6 months.

**Tables:** `orders(order_id, customer_id, order_date)`, `order_items(order_id, qty, unit_price, discount)` — discount is per item.

**Task:** Return the top 5 customers by total profit in the last 6 months.

```sql
WITH item_profit AS (
    SELECT o.customer_id,
        SUM(oi.qty * oi.unit_price) AS revenue,
        SUM(oi.discount) AS discount
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_date >= CURRENT_DATE - INTERVAL '6 month'
    GROUP BY o.customer_id
)
SELECT customer_id, (revenue - discount) AS profit
FROM item_profit
ORDER BY profit DESC
LIMIT 5;
```

---

*Back to [main cheat sheet](README.md)*
