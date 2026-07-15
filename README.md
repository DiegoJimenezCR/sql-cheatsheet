# SQL Cheat Sheet

Quick SQL syntax reference, with copy-paste ready templates. The base syntax works across SQL Server, PostgreSQL, MySQL, and SQLite. Where engines differ, it's called out explicitly.

## Table of contents

- [Basic SELECT](#basic-select)
- [Filtering (WHERE)](#filtering-where)
- [Sorting and limiting](#sorting-and-limiting)
- [JOINs](#joins)
- [Grouping and aggregating](#grouping-and-aggregating)
- [Subqueries](#subqueries)
- [CTEs (WITH)](#ctes-with)
- [Window functions](#window-functions)
- [INSERT / UPDATE / DELETE](#insert--update--delete)
- [CREATE TABLE](#create-table)
- [Engine differences](#engine-differences)
- [Common gotchas](#common-gotchas)
- [Interview scenario questions](interview-questions.md) (separate file, 21 practice Q&As)
- [SQL to Pandas](sql-to-pandas.md) (separate file, translating SQL to Python)

---

## Basic SELECT

```sql
-- all columns
SELECT * FROM table_name;

-- specific columns
SELECT column1, column2 FROM table_name;

-- column alias
SELECT column1 AS alias1 FROM table_name;

-- unique values
SELECT DISTINCT column1 FROM table_name;

-- calculated column
SELECT column1, column2, column1 * column2 AS total FROM table_name;
```

## Filtering (WHERE)

```sql
SELECT * FROM table_name WHERE column1 = 'value';
SELECT * FROM table_name WHERE column1 <> 'value';
SELECT * FROM table_name WHERE column1 > 100;
SELECT * FROM table_name WHERE column1 BETWEEN 10 AND 50;
SELECT * FROM table_name WHERE column1 IN ('a', 'b', 'c');
SELECT * FROM table_name WHERE column1 IS NULL;
SELECT * FROM table_name WHERE column1 IS NOT NULL;
SELECT * FROM table_name WHERE column1 LIKE 'John%';     -- starts with John
SELECT * FROM table_name WHERE column1 LIKE '%smith%';   -- contains smith

-- combined conditions
SELECT * FROM table_name
WHERE column1 = 'value' AND column2 > 100;

SELECT * FROM table_name
WHERE column1 = 'value' OR column2 = 'other_value';
```

## Sorting and limiting

```sql
SELECT * FROM table_name ORDER BY column1 ASC;               -- smallest/earliest first
SELECT * FROM table_name ORDER BY column1 DESC;               -- largest/latest first
SELECT * FROM table_name ORDER BY column1 ASC, column2 DESC;  -- sort by column1, ties broken by column2

-- limit results (syntax varies, see engine differences table)
SELECT * FROM table_name ORDER BY column1 DESC LIMIT 10;      -- top 10 rows after sorting
```

## JOINs

The easiest way to understand a JOIN is to see it with real data. Picture two small tables:

**Table `customers`**

| id | name |
|---|---|
| 1 | Ana |
| 2 | Beto |
| 3 | Carla |

**Table `orders`**

| id | customer_id | product |
|---|---|---|
| 100 | 1 | Shoes |
| 101 | 1 | Shirt |
| 102 | 2 | Watch |
| 103 | 5 | Bag |

Notice something on purpose: Carla (id 3) has no orders. And order 103 has `customer_id = 5`, which doesn't exist in the customers table. Let's see what each type of JOIN does with this.

### INNER JOIN: only what matches in both tables

```sql
SELECT c.name, o.product
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id;
```

Result:

| name | product |
|---|---|
| Ana | Shoes |
| Ana | Shirt |
| Beto | Watch |

Carla doesn't show up (she has no orders) and order 103 doesn't show up either (its customer_id 5 doesn't exist). INNER JOIN is strict: if there's no match on both sides, that row is left out.

### LEFT JOIN: everything from the left side, matched or not

```sql
SELECT c.name, o.product
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```

Result:

| name | product |
|---|---|
| Ana | Shoes |
| Ana | Shirt |
| Beto | Watch |
| Carla | NULL |

`customers` is the left table (the one right after FROM), so all customers are brought in no matter what. Since Carla has no order, the `product` column comes back `NULL` (empty) for her, but she still shows up in the result.

### RIGHT JOIN: everything from the right side, matched or not

Same idea as LEFT JOIN but flipped: now everything in `orders` is kept, even if the customer doesn't exist.

```sql
SELECT c.name, o.product
FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id;
```

Result:

| name | product |
|---|---|
| Ana | Shoes |
| Ana | Shirt |
| Beto | Watch |
| NULL | Bag |

Order 103 (Bag) still shows up, even though its customer_id 5 doesn't exist in the customers table. That's why `name` comes back NULL.

### FULL JOIN: everything from both sides

Combines the result of LEFT and RIGHT: brings in everything, matched or not, from both tables.

```sql
SELECT c.name, o.product
FROM customers c
FULL JOIN orders o ON c.id = o.customer_id;
```

Result:

| name | product |
|---|---|
| Ana | Shoes |
| Ana | Shirt |
| Beto | Watch |
| Carla | NULL |
| NULL | Bag |

### One-line summary

- **INNER JOIN**: only what matches in both tables.
- **LEFT JOIN**: everything on the left, even without a match on the right.
- **RIGHT JOIN**: everything on the right, even without a match on the left.
- **FULL JOIN**: everything from both tables, matched or not.

### Copy-paste syntax

```sql
-- INNER JOIN
SELECT *
FROM table1 t1
INNER JOIN table2 t2 ON t1.id = t2.id;

-- LEFT JOIN
SELECT *
FROM table1 t1
LEFT JOIN table2 t2 ON t1.id = t2.id;

-- RIGHT JOIN
SELECT *
FROM table1 t1
RIGHT JOIN table2 t2 ON t1.id = t2.id;

-- FULL JOIN (SQLite and MySQL don't support it directly, see note below)
SELECT *
FROM table1 t1
FULL JOIN table2 t2 ON t1.id = t2.id;

-- joining more than two tables
SELECT *
FROM table1 t1
INNER JOIN table2 t2 ON t1.id = t2.id
INNER JOIN table3 t3 ON t2.id = t3.id;
```

> Note: SQLite and MySQL don't have a direct `FULL JOIN`. To get the same result, use a `LEFT JOIN` and a `RIGHT JOIN` (or two `LEFT JOIN`s in SQLite) combined with `UNION`.

## Grouping and aggregating

```sql
-- how many rows fall into each group
SELECT column1, COUNT(*) AS row_count
FROM table_name
GROUP BY column1;

-- total and average per group
SELECT column1, SUM(value) AS total, AVG(value) AS average
FROM table_name
GROUP BY column1;

-- HAVING filters after grouping (WHERE filters before)
-- WHERE can't reference COUNT(*) directly, HAVING can
SELECT column1, COUNT(*) AS row_count
FROM table_name
GROUP BY column1
HAVING COUNT(*) > 5;

-- common aggregate functions, all in one query
SELECT
    COUNT(*)      AS total_rows,   -- row count, including NULLs
    SUM(column1)  AS sum_value,    -- adds up the column, ignores NULLs
    AVG(column1)  AS avg_value,    -- average, ignores NULLs
    MIN(column1)  AS min_value,    -- smallest value
    MAX(column1)  AS max_value     -- largest value
FROM table_name;
```

## Subqueries

```sql
-- subquery in WHERE: filters table1 using a list of ids pulled from table2
SELECT *
FROM table1
WHERE id IN (SELECT id FROM table2 WHERE condition);

-- subquery as a table: runs the inner query first, then treats its output like a normal table
SELECT sub.column1, COUNT(*)
FROM (SELECT * FROM table_name WHERE condition) AS sub
GROUP BY sub.column1;

-- correlated subquery: the inner query re-runs once per outer row, using t1's current value each time
SELECT t1.*
FROM table1 t1
WHERE t1.value > (SELECT AVG(value) FROM table1 t2 WHERE t2.group_id = t1.group_id);
```

## CTEs (WITH)

Useful for breaking complex queries into readable steps.

```sql
-- step 1: name a temporary result set (only exists for this query)
WITH sales_by_customer AS (
    SELECT customer_id, SUM(total) AS total_spent
    FROM invoices
    GROUP BY customer_id
)
-- step 2: use it like a regular table in the main query
SELECT c.customer_id, c.first_name, s.total_spent
FROM customers c
INNER JOIN sales_by_customer s ON c.customer_id = s.customer_id
WHERE s.total_spent > 100;
```

## Window functions

```sql
-- ranking within a group: restarts the count at 1 for each group_id
SELECT
    column1,
    group_id,
    ROW_NUMBER() OVER (PARTITION BY group_id ORDER BY column1 DESC) AS rank
FROM table_name;

-- running total: adds up value from the first row up to the current one, in date order
SELECT
    date_column,
    value,
    SUM(value) OVER (ORDER BY date_column) AS running_total
FROM table_name;

-- compare to previous row: pulls the value from one row back, NULL on the first row
SELECT
    date_column,
    value,
    LAG(value) OVER (ORDER BY date_column) AS previous_value
FROM table_name;
```

Unlike `GROUP BY`, window functions (the `OVER (...)` part) don't collapse rows into one per group — every original row stays, with the calculated value attached alongside it.

## INSERT / UPDATE / DELETE

```sql
-- insert one row: column list on the left must match the values on the right, in order
INSERT INTO table_name (column1, column2)
VALUES ('value1', 'value2');

-- insert multiple rows in a single statement
INSERT INTO table_name (column1, column2)
VALUES
    ('value1', 'value2'),
    ('value3', 'value4');

-- update: without a WHERE, this updates every row in the table
UPDATE table_name
SET column1 = 'new_value'
WHERE id = 1;

-- delete: without a WHERE, this deletes every row in the table
DELETE FROM table_name
WHERE id = 1;
```

## CREATE TABLE

```sql
CREATE TABLE customers (
    id INT PRIMARY KEY,                      -- uniquely identifies each row
    name VARCHAR(100) NOT NULL,               -- required field, can't be left empty
    email VARCHAR(100) UNIQUE,                -- no two rows can share the same email
    signup_date DATE DEFAULT CURRENT_DATE     -- auto-fills with today's date if not provided
);

-- foreign key: ties customer_id in this table to id in the customers table above
CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    total NUMERIC(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

## Engine differences

| Operation | SQL Server | PostgreSQL | MySQL | SQLite |
|---|---|---|---|---|
| Limit results | `TOP 10` (before SELECT list) | `LIMIT 10` | `LIMIT 10` | `LIMIT 10` |
| Auto-increment | `IDENTITY(1,1)` | `SERIAL` / `GENERATED ALWAYS AS IDENTITY` | `AUTO_INCREMENT` | `AUTOINCREMENT` |
| String concatenation | `+` or `CONCAT()` | `\|\|` | `CONCAT()` | `\|\|` |
| Current date | `GETDATE()` | `NOW()` | `NOW()` | `DATE('now')` |
| Identifier quoting | `[brackets]` | `"double quotes"` | `` `backticks` `` | `"double quotes"` |

## Common gotchas

Things that look correct but silently give the wrong answer.

| Function / concept | Watch out for | Example |
|---|---|---|
| `STRING_AGG()` | Doesn't sort automatically | `SELECT string_agg(name, ', ' ORDER BY name) FROM users;` |
| `ARRAY_AGG()` | Order isn't guaranteed without `ORDER BY` | `SELECT array_agg(id ORDER BY id) FROM orders;` |
| `COUNT(column)` | Skips NULLs. `COUNT(*)` counts every row regardless | `SELECT COUNT(col), COUNT(*) FROM t;` |
| `AVG()`, `SUM()` | Ignore NULLs (don't treat them as 0) | `SELECT AVG(amount), SUM(amount) FROM payments;` |
| `LAST_VALUE()` | Often returns the current row's value unless you set the full window frame | `LAST_VALUE(val) OVER (PARTITION BY grp ORDER BY ts ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)` |
| `ROW_NUMBER()` | Always produces unique numbers, even for ties | `ROW_NUMBER() OVER (PARTITION BY grp ORDER BY ts)` |
| `RANK()` | Leaves gaps after ties (e.g. 1, 2, 2, 4) | `RANK() OVER (ORDER BY score DESC)` |
| `DENSE_RANK()` | No gaps after ties (e.g. 1, 2, 2, 3) | `DENSE_RANK() OVER (ORDER BY score DESC)` |
| `DISTINCT ON` (Postgres) | Always pair it with `ORDER BY`, or the "first" row is arbitrary | `SELECT DISTINCT ON (user_id) * FROM events ORDER BY user_id, created_at DESC;` |
| `LEFT JOIN` | Put right-table conditions in `ON`, not `WHERE`, or you silently turn it into an INNER JOIN | `... LEFT JOIN b ON a.id = b.a_id AND b.status = 'active'` |
| `NOT IN` | Returns zero rows if the subquery has any NULL. Prefer `NOT EXISTS` | `WHERE a.id NOT IN (SELECT col FROM b)` → use `WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.col = a.id)` instead |
| `MAX()` / `MIN()` | Only returns the max/min value, not the whole row. Use `ROW_NUMBER()` or `DISTINCT ON` to get the full row | `SELECT DISTINCT ON (customer_id) * FROM orders ORDER BY customer_id, created_at DESC;` |
| `CASE` | Without an `ELSE`, unmatched rows return NULL | `CASE WHEN amount > 0 THEN 'pos' ELSE 'non-pos' END` |
| `FILTER` (Postgres) | Lets you filter an aggregate without a subquery | `SUM(amount) FILTER (WHERE status = 'OK') AS ok_sum` |
| `BOOL_OR()` | TRUE if at least one row is TRUE | `SELECT BOOL_OR(is_active) FROM users;` |
| `BOOL_AND()` | TRUE only if every row is TRUE | `SELECT BOOL_AND(is_active) FROM users;` |
| `COALESCE()` | Returns the first non-NULL value in the list | `COALESCE(email, phone, 'no contact')` |
| `NULLIF()` | Returns NULL if both arguments are equal — handy to avoid divide-by-zero | `amount / NULLIF(cnt, 0) AS avg_amount` |

---

*Last updated: July 2026*
