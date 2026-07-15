# SQL to Pandas Cheat Sheet

Quick reference for translating common SQL operations into Pandas. Assumes `df` is a DataFrame loaded from a SQL table, and `import pandas as pd` has already run.

| What you want to do | SQL | Pandas |
|---|---|---|
| Select columns | `SELECT name, salary FROM employees;` | `df[['name', 'salary']]` |
| Filter rows | `SELECT * FROM employees WHERE department = 'Sales';` | `df[df['department'] == 'Sales']` |
| Sort data | `SELECT * FROM employees ORDER BY salary DESC;` | `df.sort_values('salary', ascending=False)` |
| Limit rows | `SELECT * FROM employees LIMIT 10;` | `df.head(10)` |
| Aggregate (SUM, AVG, COUNT) | `SELECT department, AVG(salary) AS avg_sal, COUNT(*) AS total_emp FROM employees GROUP BY department;` | `df.groupby('department').agg(avg_sal=('salary', 'mean'), total_emp=('salary', 'count')).reset_index()` |
| Inner join | `SELECT e.name, d.department_name FROM employees e JOIN departments d ON e.department_id = d.id;` | `df.merge(departments_df, left_on='department_id', right_on='id', how='inner')` |
| Left join | `SELECT e.name, d.department_name FROM employees e LEFT JOIN departments d ON e.department_id = d.id;` | `df.merge(departments_df, left_on='department_id', right_on='id', how='left')` |
| Group by (row count) | `SELECT department, COUNT(*) FROM employees GROUP BY department;` | `df.groupby('department').size().reset_index(name='count')` |
| Distinct values | `SELECT DISTINCT department FROM employees;` | `df['department'].drop_duplicates()` |
| Having clause | `SELECT department, AVG(salary) AS avg_sal FROM employees GROUP BY department HAVING AVG(salary) > 60000;` | `df.groupby('department').filter(lambda x: x['salary'].mean() > 60000).reset_index(drop=True)` |

## A few notes worth knowing

- `df.merge()` is the pandas equivalent of a SQL JOIN. The `how` parameter controls the join type: `'inner'`, `'left'`, `'right'`, `'outer'` (full).
- `.reset_index()` after a `groupby().agg()` turns the grouped column back into a regular column instead of leaving it as the index, which is usually what you want when the result needs to look like a normal table.
- The `HAVING` equivalent (`groupby().filter()`) is slower than filtering with boolean indexing, because it evaluates the lambda per group. For large DataFrames, it's often faster to compute the aggregate first and filter on that result:

```python
agg = df.groupby('department')['salary'].mean().reset_index(name='avg_sal')
agg[agg['avg_sal'] > 60000]
```

- Unlike SQL, pandas operations don't run against a database, so there's no query planner doing the filtering before the aggregation for you. Filtering the DataFrame down early (`df[df['department'] == 'Sales']` before a `groupby`) is generally good practice for performance on large datasets, same as an indexed `WHERE` clause in SQL.

---

*Back to [main cheat sheet](README.md)*
