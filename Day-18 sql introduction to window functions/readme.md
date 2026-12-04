# 📊 Introduction to SQL Window Functions

## 🎯 Overview

SQL Window Functions perform calculations across related rows without collapsing individual records.

They are widely used for ranking, cumulative calculations, group-wise analysis, and comparing values between rows.

**Objective:** Understand window function syntax, key components, common functions, and real-world business applications.

---

## 1️⃣ What Are Window Functions?

Window Functions calculate values across a set of related rows called a **window**.

Unlike traditional aggregation with GROUP BY, they preserve individual rows in the result.

### Why Use Window Functions?

- Perform ranking and running totals.
- Compare rows within groups.
- Analyze trends and performance.
- Preserve row-level information.
- Support advanced business reporting.

---

## 2️⃣ Key Components

| Component | Purpose |
|---|---|
| OVER() | Defines the window for calculations |
| PARTITION BY | Divides rows into groups |
| ORDER BY | Specifies the order within each window |

### Basic Syntax

```sql
SELECT
    column_name,
    FUNCTION() OVER (
        PARTITION BY group_column
        ORDER BY sort_column
    ) AS result
FROM table_name;
```

**Note:** PARTITION BY and ORDER BY are optional for some window functions, depending on their requirements.

---

## 3️⃣ Common Window Functions

| Function | Purpose |
|---|---|
| ROW_NUMBER() | Assigns a unique sequential number |
| RANK() | Assigns ranks with gaps after ties |
| DENSE_RANK() | Assigns ranks without gaps |
| SUM() OVER() | Calculates window or running totals |
| AVG() OVER() | Calculates window or running averages |
| LAG() | Retrieves values from previous rows |
| LEAD() | Retrieves values from following rows |

---

## 4️⃣ Sample Sales Dataset

**Table: sales_data**

| Region | Sales |
|---|---:|
| East | 90000 |
| East | 75000 |
| East | 75000 |
| West | 88000 |
| West | 70000 |

---

## 5️⃣ ROW_NUMBER()

Assigns a unique sequential number to each row.

```sql
SELECT
    region,
    sales,
    ROW_NUMBER() OVER (
        PARTITION BY region
        ORDER BY sales DESC
    ) AS row_num
FROM sales_data;
```

**Use Case:** Number records within each region.

*For ties, add a unique column to ORDER BY when deterministic numbering is required.*

---

## 6️⃣ RANK()

Assigns ranks while giving equal values the same rank.

```sql
SELECT
    region,
    sales,
    RANK() OVER (
        PARTITION BY region
        ORDER BY sales DESC
    ) AS sales_rank
FROM sales_data;
```

### Output

| Region | Sales | Rank |
|---|---:|---:|
| East | 90000 | 1 |
| East | 75000 | 2 |
| East | 75000 | 2 |
| West | 88000 | 1 |
| West | 70000 | 2 |

**Explanation:** Ranking starts again within each region.

---

## 7️⃣ DENSE_RANK()

Assigns ranks without gaps after ties.

```sql
SELECT
    region,
    sales,
    DENSE_RANK() OVER (
        PARTITION BY region
        ORDER BY sales DESC
    ) AS dense_rank
FROM sales_data;
```

### RANK vs DENSE_RANK

| Function | Example Ranking |
|---|---|
| ROW_NUMBER() | 1, 2, 3, 4 |
| RANK() | 1, 2, 2, 4 |
| DENSE_RANK() | 1, 2, 2, 3 |

**Business Application:** Ranking products, customers, or sales representatives.

---

## 8️⃣ SUM() OVER()

Calculates totals across a window.

### Running Sales Total

```sql
SELECT
    region,
    sales,
    SUM(sales) OVER (
        PARTITION BY region
        ORDER BY sales DESC
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_total
FROM sales_data;
```

**Use Case:** Track cumulative sales within each region.

For meaningful chronological totals, use a date or transaction sequence in ORDER BY.

---

## 9️⃣ AVG() OVER()

Calculates averages across related rows.

```sql
SELECT
    region,
    sales,
    AVG(sales) OVER (
        PARTITION BY region
    ) AS regional_avg
FROM sales_data;
```

### Sample Regional Averages

| Region | Average Sales |
|---|---:|
| East | 80000 |
| West | 79000 |

**Business Use Case:** Compare individual sales against regional averages.

---

## 🔟 LAG() – Previous Row

Retrieves a value from a previous row.

```sql
SELECT
    region,
    sales,
    LAG(sales) OVER (
        PARTITION BY region
        ORDER BY sales DESC
    ) AS previous_sales
FROM sales_data;
```

**Use Case:** Compare current values with preceding records.

---

## 1️⃣1️⃣ LEAD() – Next Row

Retrieves a value from a following row.

```sql
SELECT
    region,
    sales,
    LEAD(sales) OVER (
        PARTITION BY region
        ORDER BY sales DESC
    ) AS next_sales
FROM sales_data;
```

**Use Case:** Compare records with subsequent values.

*LAG and LEAD depend on the specified row order; use chronological ordering for time-based analysis.*

---

## 1️⃣2️⃣ Window Functions vs GROUP BY

| Window Functions | GROUP BY |
|---|---|
| Preserve individual rows | Combine rows into groups |
| Support ranking and comparisons | Produce grouped summaries |
| Use OVER() | Use GROUP BY |
| Useful for row-level analytics | Useful for aggregated reporting |

### GROUP BY Example

```sql
SELECT
    region,
    SUM(sales) AS total_sales
FROM sales_data
GROUP BY region;
```

### Window Function Example

```sql
SELECT
    region,
    sales,
    SUM(sales) OVER (
        PARTITION BY region
    ) AS regional_total
FROM sales_data;
```

The second query displays regional totals alongside individual sales records.

---

## 1️⃣3️⃣ Real-World Business Applications

### 🛒 Retail Analytics

Identify the top-selling products within each category.

### 👥 Customer Analytics

Rank customers according to spending.

### 📈 Sales Analytics

Calculate running revenue and regional performance.

### 📅 Performance Reporting

Compare current performance with previous periods using LAG() and LEAD().

### 📊 Business Intelligence

Build rankings, cumulative KPIs, and comparative analytical reports.

---

## 🎯 Key Takeaways

✅ Window Functions preserve individual rows.

✅ OVER() defines the calculation window.

✅ PARTITION BY separates logical groups.

✅ ORDER BY establishes row order.

✅ ROW_NUMBER(), RANK(), and DENSE_RANK() support ranking.

✅ SUM() and AVG() support window calculations.

✅ LAG() and LEAD() compare neighboring rows.

✅ Window Functions are valuable for advanced business analytics.

---

## 💡 Final Thoughts

**SQL Window Functions enable powerful row-level analytics without losing the detail of the original data.**

They help analysts perform ranking, calculate running totals, compare records, and generate meaningful insights for business reporting and decision-making.

### 🏷️ Topics

`SQL` `Window Functions` `OVER` `PARTITION BY` `ORDER BY` `ROW_NUMBER` `RANK` `DENSE_RANK` `LAG` `LEAD` `Data Analytics` `Business Analytics`
