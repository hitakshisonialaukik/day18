# Day 18 — Advanced SQL

## Learning Objective

Understand advanced SQL concepts used in real-world data analysis. Learn window functions, ranking, running totals, moving calculations, month-over-month analysis, customer segmentation, and basic SQL optimization.

The objective is to write efficient and analytical SQL queries that help businesses make data-driven decisions.

---

## 1. Window Functions

### What are Window Functions?

Window Functions perform calculations across a set of related rows without combining them into a single output row.

Unlike GROUP BY, window functions preserve individual records while calculating values across a group of rows.

They are useful for:
- Ranking employees or products.
- Calculating running totals.
- Comparing current and previous records.
- Analysing monthly sales.
- Identifying top-performing customers.

### Basic Syntax

```sql
SELECT
    column_name,
    window_function() OVER (
        PARTITION BY column_name
        ORDER BY column_name
    )
FROM table_name;
```

### Important Components

- **OVER():** Defines the window over which the calculation is performed.
- **PARTITION BY:** Divides records into separate groups.
- **ORDER BY:** Defines the order in which records are analysed.
- **Frame:** Defines which rows around the current row participate in a calculation.

---

## 2. ROW_NUMBER()

### What is ROW_NUMBER()?

ROW_NUMBER() assigns a unique sequential number to each row within a specified window.

The numbering starts from 1.

Even when two records have the same value, they receive different row numbers.

### Example

```sql
SELECT
    employee_name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

### Explanation

1. Records are divided by department.
2. Employees are sorted by salary in descending order.
3. Each employee receives a unique row number within their department.

### Business Use

- Find the latest transaction for each customer.
- Identify the first purchase made by each customer.
- Remove duplicate
