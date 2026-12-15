# **SQL Interview Prep: Top 100 Questions for SDE Interviews (MySQL 8.0)**

**Goal:** Questions are sorted by interview importance and split into four tiers with no repeats between tiers.

---

## **How to read this file**

| Tier | Questions | Priority | Meaning |
|---|---|---|---|
| 🔴 **Top 10** | Q1 to Q10 | **Must know** | Asked in almost every SQL / SDE round |
| 🟠 **Top 25** (continuation) | Q11 to Q25 | **Very important** | Asked very frequently |
| 🟡 **Top 50** (continuation) | Q26 to Q50 | **Important** | Common in mid/senior rounds and deeper follow-ups |
| 🟢 **Top 100** (continuation) | Q51 to Q100 | **Good to know** | Differentiators, advanced and scenario questions |

**Formatting legend (Markdown has no real font colors, so emoji markers are used as color highlights):**

- 🔴🟠🟡🟢 = priority tier of the question
- 🟦 **Polished answer**, 🟩 **TL;DR**, 🟨 **Key mappings**
- `inline code` = SQL keywords, functions and identifiers
- ⚠️ = common trap or gotcha, 💡 = interview tip

> **Version note:** All code targets **MySQL 8.0+** (window functions, CTEs, `JSON_TABLE`, hash joins, etc.). Where a feature needs a newer minor version (for example `INTERSECT`/`EXCEPT` in 8.0.31), it is mentioned.

---

## **Common sample schema (used by most questions)**

Run this once in MySQL 8.0 to practice every query in this file.

```sql
CREATE DATABASE IF NOT EXISTS interview_db;
USE interview_db;

CREATE TABLE departments (
  dept_id   INT PRIMARY KEY AUTO_INCREMENT,
  dept_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE employees (
  emp_id     INT PRIMARY KEY AUTO_INCREMENT,
  emp_name   VARCHAR(100) NOT NULL,
  salary     DECIMAL(10,2) NOT NULL,
  dept_id    INT NULL,
  manager_id INT NULL,
  hire_date  DATE NOT NULL,
  FOREIGN KEY (dept_id)    REFERENCES departments(dept_id),
  FOREIGN KEY (manager_id) REFERENCES employees(emp_id)
);

CREATE TABLE customers (
  customer_id INT PRIMARY KEY AUTO_INCREMENT,
  name        VARCHAR(100) NOT NULL,
  email       VARCHAR(150) UNIQUE,
  city        VARCHAR(50),
  created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
  product_id   INT PRIMARY KEY AUTO_INCREMENT,
  product_name VARCHAR(100) NOT NULL,
  category     VARCHAR(50),
  price        DECIMAL(10,2) NOT NULL
);

CREATE TABLE orders (
  order_id    INT PRIMARY KEY AUTO_INCREMENT,
  customer_id INT NOT NULL,
  order_date  DATE NOT NULL,
  amount      DECIMAL(10,2) NOT NULL,
  status      ENUM('PLACED','SHIPPED','DELIVERED','CANCELLED') DEFAULT 'PLACED',
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
  order_id   INT,
  product_id INT,
  quantity   INT NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (order_id, product_id),
  FOREIGN KEY (order_id)   REFERENCES orders(order_id),
  FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE TABLE logins (
  user_id    INT,
  login_date DATE,
  PRIMARY KEY (user_id, login_date)
);

-- Tiny seed data
INSERT INTO departments (dept_name) VALUES ('Engineering'),('Sales'),('HR'),('Finance');

INSERT INTO employees (emp_name, salary, dept_id, manager_id, hire_date) VALUES
('Asha',   150000, 1, NULL, '2019-01-10'),
('Bala',   120000, 1, 1,    '2020-03-15'),
('Charan', 120000, 1, 1,    '2021-07-01'),
('Divya',   90000, 2, 1,    '2020-11-20'),
('Esha',    95000, 2, 4,    '2022-02-14'),
('Farhan',  60000, 3, 1,    '2023-05-05'),
('Gita',   130000, NULL, 1, '2018-09-09');

INSERT INTO customers (name, email, city) VALUES
('Ravi','ravi@x.com','Hyderabad'),('Sneha','sneha@x.com','Chennai'),
('Kiran','kiran@x.com','Pune'),('Lata','lata@x.com','Delhi');

INSERT INTO products (product_name, category, price) VALUES
('Laptop','Electronics',60000),('Phone','Electronics',30000),
('Desk','Furniture',8000),('Chair','Furniture',5000);

INSERT INTO orders (customer_id, order_date, amount, status) VALUES
(1,'2026-01-05',60000,'DELIVERED'),(1,'2026-02-11',30000,'DELIVERED'),
(2,'2026-02-15',8000,'SHIPPED'),(2,'2026-03-02',5000,'PLACED'),
(3,'2026-03-20',90000,'CANCELLED');

INSERT INTO order_items VALUES
(1,1,1,60000),(2,2,1,30000),(3,3,1,8000),(4,4,1,5000),(5,1,1,60000),(5,2,1,30000);

INSERT INTO logins VALUES
(1,'2026-03-01'),(1,'2026-03-02'),(1,'2026-03-03'),(1,'2026-03-07'),
(2,'2026-03-01'),(2,'2026-03-03');
```

---
---

# 🔴 **TOP 10: MUST-KNOW QUESTIONS**

---

### **🔴 Q1: Explain all types of SQL JOINs (INNER, LEFT, RIGHT, FULL OUTER, CROSS, SELF). How do you emulate FULL OUTER JOIN in MySQL, and what is the difference between putting a condition in `ON` vs `WHERE`?**

**🟦 Polished answer:**

A JOIN combines rows from two or more tables based on a related column. The type decides **which unmatched rows survive**.

**🔹 Types of joins**

- **`INNER JOIN`**: only rows with a match in **both** tables.
- **`LEFT JOIN`** (`LEFT OUTER`): all rows from the left table, plus matching right rows. Right columns are `NULL` when there is no match.
- **`RIGHT JOIN`**: mirror of `LEFT JOIN`. Most teams just swap table order and use `LEFT JOIN`.
- **`FULL OUTER JOIN`**: all rows from both sides. ⚠️ **MySQL does not support it.**
- **`CROSS JOIN`**: Cartesian product (every row with every row). Rows = m × n.
- **`SELF JOIN`**: a table joined to itself using aliases (for example employee to manager).

**🔹 Examples**

```sql
-- INNER: employees that have a department
SELECT e.emp_name, d.dept_name
FROM employees e
INNER JOIN departments d ON d.dept_id = e.dept_id;

-- LEFT: all employees, even those without a department (Gita)
SELECT e.emp_name, d.dept_name
FROM employees e
LEFT JOIN departments d ON d.dept_id = e.dept_id;

-- SELF: employee with their manager's name
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM employees e
LEFT JOIN employees m ON m.emp_id = e.manager_id;

-- FULL OUTER JOIN emulation in MySQL
SELECT e.emp_name, d.dept_name
FROM employees e LEFT JOIN departments d ON d.dept_id = e.dept_id
UNION
SELECT e.emp_name, d.dept_name
FROM employees e RIGHT JOIN departments d ON d.dept_id = e.dept_id;
```

**🔹 `ON` vs `WHERE` in outer joins**

- `ON` filters rows **during** the join. Unmatched left rows are still kept (with `NULL`s).
- `WHERE` filters **after** the join. A condition on the right table in `WHERE` silently turns a `LEFT JOIN` into an `INNER JOIN`.

```sql
-- Keeps ALL departments, only counts employees earning > 100000
SELECT d.dept_name, COUNT(e.emp_id)
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id AND e.salary > 100000
GROUP BY d.dept_name;
-- Moving "e.salary > 100000" to WHERE would drop departments with no such employee.
```

⚠️ Use `UNION ALL` plus an anti-join (`WHERE d.dept_id IS NULL`) if you want a faster, duplicate-safe full outer join.

**🟩 TL;DR:** `INNER` = intersection, `LEFT` = all left + matches, `FULL` = `LEFT UNION RIGHT` (MySQL has no native one), `CROSS` = m × n, `SELF` = alias the same table. Right-table filters of an outer join go in `ON`, not `WHERE`.

**🟨 Key mappings:**

- `INNER JOIN` → matched rows only
- `LEFT JOIN` → keep all left rows, `NULL` for no match
- `FULL OUTER JOIN` → `LEFT JOIN UNION RIGHT JOIN` in MySQL
- `CROSS JOIN` → Cartesian product (m × n)
- `ON` → join-time filter; `WHERE` → post-join filter

---

### **🔴 Q2: What is the difference between `WHERE` and `HAVING`? Explain `GROUP BY`, aggregate functions and the logical order of query execution.**

**🟦 Polished answer:**

- **`WHERE`** filters **individual rows before** grouping. It cannot use aggregate functions.
- **`HAVING`** filters **groups after** `GROUP BY` and aggregation. It can use aggregates.
- **`GROUP BY`** collapses rows with the same key into one row per group, so every selected column must be either in `GROUP BY` or inside an aggregate (MySQL enforces this by default via `ONLY_FULL_GROUP_BY`).

**🔹 Aggregate functions:** `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP_CONCAT`. All of them ignore `NULL` except `COUNT(*)`.

**🔹 Logical order of execution (not the written order):**

1. `FROM` / `JOIN`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT` (aliases and window functions are computed here)
6. `DISTINCT`
7. `ORDER BY`
8. `LIMIT` / `OFFSET`

This is why a column alias defined in `SELECT` cannot be used in `WHERE` (it does not exist yet). MySQL does allow aliases in `GROUP BY`, `HAVING` and `ORDER BY` as an extension.

```sql
-- Departments with more than 1 employee earning above 80000, avg salary above 100000
SELECT dept_id,
       COUNT(*)    AS emp_cnt,
       AVG(salary) AS avg_sal
FROM employees
WHERE salary > 80000          -- row filter (before grouping)
GROUP BY dept_id
HAVING COUNT(*) > 1           -- group filter (after grouping)
   AND AVG(salary) > 100000
ORDER BY avg_sal DESC;
```

💡 Put as many conditions as possible in `WHERE`. It reduces rows before grouping, so it is faster than filtering in `HAVING`.

**🟩 TL;DR:** `WHERE` = filter rows before `GROUP BY`; `HAVING` = filter groups after aggregation. Order: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

**🟨 Key mappings:**

- `WHERE` → row-level, no aggregates
- `HAVING` → group-level, aggregates allowed
- `GROUP BY` → one output row per key
- `ONLY_FULL_GROUP_BY` → forbids non-aggregated, non-grouped columns
- Execution order → `FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT`

---

### **🔴 Q3: How do you find the Nth highest salary? (Handle ties, and return NULL when N does not exist.)**

**🟦 Polished answer:**

There are four standard approaches. Interviewers usually expect the `DENSE_RANK` solution first and then a non-window alternative.

**🔹 1. `DENSE_RANK()` (best, handles ties)**

```sql
SELECT DISTINCT salary AS nth_highest
FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
) t
WHERE rnk = 2;      -- change 2 to N
```

**🔹 2. `LIMIT OFFSET` with `DISTINCT` (return `NULL` if missing)**

```sql
SELECT (
  SELECT DISTINCT salary
  FROM employees
  ORDER BY salary DESC
  LIMIT 1 OFFSET 1         -- OFFSET = N - 1
) AS second_highest;       -- scalar subquery gives NULL when no row exists
```

**🔹 3. Correlated subquery (no window function, works everywhere)**

```sql
SELECT DISTINCT e1.salary
FROM employees e1
WHERE 2 = (SELECT COUNT(DISTINCT e2.salary)
           FROM employees e2
           WHERE e2.salary >= e1.salary);
```

This reads: "the salary that has exactly N distinct salaries greater than or equal to it". It is O(n²).

**🔹 4. Reusable stored function**

```sql
DELIMITER $$
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
  SET N = N - 1;
  RETURN (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET N);
END$$
DELIMITER ;

SELECT getNthHighestSalary(2);
```

⚠️ Without `DISTINCT` (or `DENSE_RANK`), two people with the top salary make "second highest" wrong. Decide with the interviewer whether ties count once or separately. `ROW_NUMBER` would count them separately.

**🟩 TL;DR:** Use `DENSE_RANK() OVER (ORDER BY salary DESC)` and filter `rnk = N`. Alternative: `SELECT DISTINCT ... ORDER BY ... LIMIT 1 OFFSET N-1` wrapped in a scalar subquery for `NULL` safety.

**🟨 Key mappings:**

- Ties count once → `DENSE_RANK` or `DISTINCT`
- Ties count separately → `ROW_NUMBER`
- No Nth value → wrap in scalar subquery to get `NULL`
- `OFFSET` → N − 1
- Correlated subquery → `COUNT(DISTINCT higher) = N − 1` pattern (O(n²))

---

### **🔴 Q4: Explain window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, and aggregate windows (`SUM() OVER`). How do they differ from `GROUP BY`?**

**🟦 Polished answer:**

A **window function** calculates a value for each row using a set of related rows (the "window") **without collapsing rows**. `GROUP BY` returns one row per group; a window function keeps every row and adds a computed column.

**🔹 Syntax**

```sql
function() OVER (
  PARTITION BY col      -- optional: restart per group
  ORDER BY col          -- ordering inside the partition
  ROWS BETWEEN ...      -- optional frame
)
```

**🔹 Ranking functions** (salaries 120000, 120000, 90000):

| Function | Output | Behavior with ties |
|---|---|---|
| `ROW_NUMBER()` | 1, 2, 3 | Unique, arbitrary among ties |
| `RANK()` | 1, 1, 3 | Same rank, **gaps** after ties |
| `DENSE_RANK()` | 1, 1, 2 | Same rank, **no gaps** |

**🔹 Value functions:** `LAG(col, n)` reads a previous row; `LEAD(col, n)` reads a following row; `FIRST_VALUE`, `LAST_VALUE`, `NTILE(k)` split rows into k buckets.

```sql
SELECT emp_name, dept_id, salary,
       ROW_NUMBER() OVER w AS rn,
       RANK()       OVER w AS rnk,
       DENSE_RANK() OVER w AS drnk,
       LAG(salary)  OVER w AS prev_salary,
       salary - AVG(salary) OVER (PARTITION BY dept_id) AS diff_from_dept_avg
FROM employees
WINDOW w AS (PARTITION BY dept_id ORDER BY salary DESC);
```

⚠️ Window functions cannot be used directly in `WHERE`. Wrap the query in a CTE or derived table and filter there (see Q10).

**🟩 TL;DR:** Windows add a calculated column while **keeping all rows**. `ROW_NUMBER` = unique, `RANK` = gaps on ties, `DENSE_RANK` = no gaps, `LAG`/`LEAD` = previous/next row.

**🟨 Key mappings:**

- `PARTITION BY` → "per group" (like `GROUP BY` without collapsing)
- `ORDER BY` inside `OVER` → ranking/running order
- `RANK` → 1,1,3; `DENSE_RANK` → 1,1,2; `ROW_NUMBER` → 1,2,3
- `LAG` → previous row; `LEAD` → next row
- Filtering on window results → needs CTE/subquery

---

### **🔴 Q5: How do you find duplicate rows and delete them while keeping one copy?**

**🟦 Polished answer:**

**🔹 Step 1: find duplicates** with `GROUP BY ... HAVING COUNT(*) > 1`.

```sql
CREATE TABLE emails (id INT PRIMARY KEY AUTO_INCREMENT, email VARCHAR(100));
INSERT INTO emails (email) VALUES ('a@x.com'),('b@x.com'),('a@x.com'),('a@x.com');

SELECT email, COUNT(*) AS cnt
FROM emails
GROUP BY email
HAVING COUNT(*) > 1;
```

**🔹 Step 2: delete, keeping the smallest id** (three common ways):

```sql
-- A) Self join delete (classic, fast with an index on email)
DELETE e1
FROM emails e1
JOIN emails e2
  ON e1.email = e2.email AND e1.id > e2.id;

-- B) ROW_NUMBER in a derived table (clear and flexible)
DELETE FROM emails
WHERE id IN (
  SELECT id FROM (
    SELECT id,
           ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM emails
  ) x
  WHERE rn > 1
);

-- C) Keep MIN(id) per group
DELETE FROM emails
WHERE id NOT IN (
  SELECT keep_id FROM (SELECT MIN(id) AS keep_id FROM emails GROUP BY email) k
);
```

⚠️ MySQL error 1093 ("can't specify target table for update in FROM clause") happens when you subquery the same table directly. Wrapping in a derived table (`x`, `k`) avoids it.

**🔹 Prevention:** add a constraint so duplicates cannot return.

```sql
ALTER TABLE emails ADD CONSTRAINT uq_email UNIQUE (email);
```

💡 For a very large table, copy distinct rows into a new table and swap names instead of a huge `DELETE`.

**🟩 TL;DR:** Find with `GROUP BY ... HAVING COUNT(*) > 1`; delete with a self-join (`e1.id > e2.id`) or `ROW_NUMBER() ... rn > 1`; prevent with a `UNIQUE` constraint.

**🟨 Key mappings:**

- Detect → `GROUP BY key HAVING COUNT(*) > 1`
- Keep first → `ROW_NUMBER() OVER (PARTITION BY key ORDER BY id)`; delete `rn > 1`
- Error 1093 → wrap subquery in a derived table
- Prevent → `UNIQUE` index

---

### **🔴 Q6: What is an index? How does it work internally (B+ Tree), what are the types, and when should you (not) create one?**

**🟦 Polished answer:**

An **index** is a separate sorted data structure that lets the database find rows **without scanning the whole table**. In MySQL InnoDB it is a **B+ Tree**: balanced, with sorted keys, and leaf nodes linked for fast range scans. Lookup cost is O(log n) instead of O(n).

**🔹 Types**

- **Clustered index**: in InnoDB the **primary key** *is* the table; leaf nodes hold the full row. One per table.
- **Secondary (non-clustered) index**: leaf nodes store the indexed columns plus the **primary key**, so a lookup may need a second hop to the clustered index ("bookmark lookup").
- **Unique**, **Composite (multi-column)**, **Full-text**, **Spatial**, **Prefix** (`name(10)`), and **Descending / functional** indexes in 8.0.

**🔹 Create and verify**

```sql
CREATE INDEX idx_emp_dept_salary ON employees (dept_id, salary);

EXPLAIN SELECT * FROM employees WHERE dept_id = 1 AND salary > 100000;
-- Look for type = range/ref and key = idx_emp_dept_salary
```

**🔹 When indexes help:** columns in `WHERE`, `JOIN ... ON`, `ORDER BY`, `GROUP BY`; high-selectivity columns (many distinct values).

**🔹 When they hurt:**

- Every `INSERT`/`UPDATE`/`DELETE` must also maintain the indexes (write cost, extra disk).
- Low-selectivity columns (for example `gender`, a boolean) rarely help.
- Tiny tables: a full scan is cheaper.

⚠️ Too many indexes slow writes and bloat the buffer pool. Index for real query patterns, not "just in case".

**🟩 TL;DR:** An index is a B+ Tree that turns O(n) scans into O(log n) lookups. InnoDB's primary key is the clustered index; secondary indexes point back to the PK. It speeds reads and slows writes.

**🟨 Key mappings:**

- B+ Tree → balanced, sorted, linked leaves (range scans)
- Clustered → PK = table data (one per table)
- Secondary → stores PK as the row pointer
- Index benefit → `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`
- Cost → slower writes, more storage

---

### **🔴 Q7: Explain keys and constraints: PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, DEFAULT. What is the difference between PRIMARY KEY and UNIQUE?**

**🟦 Polished answer:**

**Constraints** enforce data integrity at the database level.

- **`PRIMARY KEY`**: uniquely identifies a row. Implies `UNIQUE` + `NOT NULL`. **Only one** per table (can be composite). In InnoDB it becomes the clustered index.
- **`UNIQUE`**: values must be distinct, **multiple allowed** per table, and MySQL permits **multiple `NULL`s**.
- **`FOREIGN KEY`**: links a child column to a parent's key, ensuring referential integrity. Supports `ON DELETE` / `ON UPDATE` actions (`CASCADE`, `SET NULL`, `RESTRICT`).
- **`NOT NULL`**: value is mandatory.
- **`CHECK`**: custom condition. ✅ Enforced from MySQL **8.0.16** (silently ignored in 5.7).
- **`DEFAULT`**: value used when none is given.

**🔹 Related key terms:** super key (any set of columns that identifies a row), **candidate key** (minimal super key), **composite key** (more than one column), **surrogate key** (artificial, such as `AUTO_INCREMENT`), **natural key** (real-world value, such as an email).

```sql
CREATE TABLE accounts (
  account_id INT PRIMARY KEY AUTO_INCREMENT,
  email      VARCHAR(150) NOT NULL UNIQUE,
  balance    DECIMAL(12,2) NOT NULL DEFAULT 0,
  CONSTRAINT chk_balance CHECK (balance >= 0)
);

CREATE TABLE transactions (
  txn_id     BIGINT PRIMARY KEY AUTO_INCREMENT,
  account_id INT NOT NULL,
  amount     DECIMAL(12,2) NOT NULL,
  CONSTRAINT fk_txn_account FOREIGN KEY (account_id)
    REFERENCES accounts(account_id) ON DELETE RESTRICT
);
```

**🟩 TL;DR:** PK = unique + not null, one per table, becomes the clustered index. `UNIQUE` = distinct, many per table, `NULL`s allowed. FK = referential integrity. `CHECK` works from MySQL 8.0.16.

**🟨 Key mappings:**

- `PRIMARY KEY` → `UNIQUE` + `NOT NULL`, one per table
- `UNIQUE` → many per table, multiple `NULL`s allowed
- `FOREIGN KEY` → parent-child integrity + cascade rules
- `CHECK` → business rule (8.0.16+)
- Candidate key → minimal super key

---

### **🔴 Q8: Explain ACID properties, transactions, and the four isolation levels with the anomalies each prevents. What is MySQL's default?**

**🟦 Polished answer:**

A **transaction** is a group of statements that succeed or fail **as a unit**.

**🔹 ACID**

- **Atomicity**: all or nothing (rollback on failure, via the undo log).
- **Consistency**: moves the DB from one valid state to another (constraints hold).
- **Isolation**: concurrent transactions do not see each other's partial work.
- **Durability**: once committed, data survives crashes (redo log / WAL).

**🔹 Anomalies**

- **Dirty read**: reading another transaction's **uncommitted** data.
- **Non-repeatable read**: the same row read twice returns different values (someone updated it).
- **Phantom read**: the same range query returns different **rows** (someone inserted).

**🔹 Isolation levels**

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| `READ UNCOMMITTED` | ✅ possible | ✅ possible | ✅ possible |
| `READ COMMITTED` | ❌ | ✅ possible | ✅ possible |
| `REPEATABLE READ` (**MySQL InnoDB default**) | ❌ | ❌ | mostly ❌ (next-key locks) |
| `SERIALIZABLE` | ❌ | ❌ | ❌ |

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

START TRANSACTION;
UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
COMMIT;          -- or ROLLBACK;
```

💡 Higher isolation = fewer anomalies but more locking and lower concurrency. Mention the trade-off in the interview.

**🟩 TL;DR:** ACID = Atomic, Consistent, Isolated, Durable. Isolation levels trade correctness for concurrency. InnoDB defaults to `REPEATABLE READ`.

**🟨 Key mappings:**

- Atomicity → undo log / rollback
- Durability → redo log (WAL)
- Dirty read → `READ UNCOMMITTED`
- Non-repeatable read → prevented from `REPEATABLE READ`
- Phantom → prevented by `SERIALIZABLE` (InnoDB mostly handles it at `REPEATABLE READ`)

---

### **🔴 Q9: What are subqueries (scalar, row, table, correlated) and CTEs? When should you use each?**

**🟦 Polished answer:**

A **subquery** is a query nested inside another query.

- **Scalar subquery**: returns exactly one value (used in `SELECT`/`WHERE`).
- **Row / column subquery**: returns one row or a list (`IN`, `ANY`, `ALL`).
- **Table (derived) subquery**: appears in `FROM` and acts as a temporary table (must have an alias).
- **Correlated subquery**: references the outer query, so it is **re-evaluated per outer row** (potentially slow).

A **CTE** (`WITH`) names a subquery so it can be referenced like a temporary view for the duration of one statement. It improves **readability**, allows **reuse** within the same statement, and supports **recursion** (see Q26).

```sql
-- Scalar subquery: employees above company average
SELECT emp_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Correlated: employees above THEIR department average
SELECT e.emp_name, e.salary, e.dept_id
FROM employees e
WHERE e.salary > (SELECT AVG(e2.salary)
                  FROM employees e2
                  WHERE e2.dept_id = e.dept_id);

-- CTE version: clearer and computed once
WITH dept_avg AS (
  SELECT dept_id, AVG(salary) AS avg_sal
  FROM employees
  GROUP BY dept_id
)
SELECT e.emp_name, e.salary, d.avg_sal
FROM employees e
JOIN dept_avg d ON d.dept_id = e.dept_id
WHERE e.salary > d.avg_sal;
```

💡 In MySQL 8.0 the optimizer can transform many correlated `IN`/`EXISTS` subqueries into semijoins. A CTE is **not** automatically faster than a subquery; choose it for clarity.

**🟩 TL;DR:** Scalar → one value; table → in `FROM`; correlated → depends on the outer row (re-run per row). A CTE is a named, reusable, readable (and optionally recursive) subquery.

**🟨 Key mappings:**

- Scalar subquery → single value
- Derived table → subquery in `FROM` with alias
- Correlated → references outer query
- CTE → `WITH name AS (...)`
- Rewrite correlated → `JOIN` to pre-aggregated CTE or window function

---

### **🔴 Q10: How do you get the Top N records per group (for example, top 3 highest-paid employees in each department)?**

**🟦 Polished answer:**

This is the most common "window function in practice" question. Rank rows **within each group**, then filter on the rank in an outer query (window functions cannot be used in `WHERE`).

```sql
WITH ranked AS (
  SELECT d.dept_name,
         e.emp_name,
         e.salary,
         DENSE_RANK() OVER (PARTITION BY e.dept_id ORDER BY e.salary DESC) AS rnk
  FROM employees e
  JOIN departments d ON d.dept_id = e.dept_id
)
SELECT dept_name, emp_name, salary
FROM ranked
WHERE rnk <= 3
ORDER BY dept_name, salary DESC;
```

**🔹 Choosing the function**

- `DENSE_RANK` → top 3 **distinct salary values** (ties all included). This is LeetCode 185.
- `RANK` → ties included, but skips ranks.
- `ROW_NUMBER` → exactly N rows per group (ties broken arbitrarily; add a tie-breaker in `ORDER BY`).

**🔹 Without window functions (correlated subquery)**

```sql
SELECT d.dept_name, e.emp_name, e.salary
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id
WHERE (SELECT COUNT(DISTINCT e2.salary)
       FROM employees e2
       WHERE e2.dept_id = e.dept_id AND e2.salary > e.salary) < 3;
```

**🔹 Simple "highest per group" variant:** `WHERE (dept_id, salary) IN (SELECT dept_id, MAX(salary) FROM employees GROUP BY dept_id)`.

⚠️ `LIMIT` applies to the whole result, not per group. Per-group limits always need ranking.

**🟩 TL;DR:** `DENSE_RANK() OVER (PARTITION BY group ORDER BY metric DESC)` in a CTE, then `WHERE rnk <= N` outside. Use `ROW_NUMBER` for exactly N rows.

**🟨 Key mappings:**

- Per-group ranking → `PARTITION BY group_col`
- Ties included → `RANK` / `DENSE_RANK`
- Exactly N rows → `ROW_NUMBER`
- Filter on rank → outer query / CTE
- `LIMIT` → global, not per group

---

# 🟠 **TOP 25 (CONTINUATION): Q11 to Q25**

---

### **🟠 Q11: What is normalization? Explain 1NF, 2NF, 3NF and BCNF. When would you denormalize?**

**🟦 Polished answer:**

**Normalization** organizes tables to **reduce redundancy** and avoid **update, insert and delete anomalies** by storing each fact once.

- **1NF**: every column holds **atomic** (single) values; no repeating groups or comma-separated lists; each row is identifiable.
- **2NF**: 1NF + **no partial dependency**. Every non-key column depends on the **whole** composite key (relevant only for composite keys).
- **3NF**: 2NF + **no transitive dependency**. Non-key columns depend **only on the key**, not on other non-key columns.
- **BCNF**: stricter 3NF. For every functional dependency `X → Y`, `X` must be a super key.

**🔹 Example (violating 3NF):** `orders(order_id, customer_id, customer_city)` has `order_id → customer_id → customer_city`. Fix: move `customer_city` into `customers`.

**🔹 Denormalization** deliberately adds redundancy for **read performance**: pre-computed totals, copied columns, summary tables. Typical in reporting, OLAP, and read-heavy systems where JOINs are the bottleneck.

**🔹 Trade-off**

- Normalized → clean writes, consistent data, more JOINs.
- Denormalized → fast reads, more storage, risk of inconsistency, harder updates.

💡 Say: "Normalize by default (3NF), denormalize only after measuring a real bottleneck."

**🟩 TL;DR:** 1NF = atomic values, 2NF = no partial dependency, 3NF = no transitive dependency, BCNF = every determinant is a super key. Denormalize only for measured read-performance needs.

**🟨 Key mappings:**

- 1NF → atomic columns
- 2NF → whole key dependency
- 3NF → "the key, the whole key, nothing but the key"
- BCNF → determinant must be a super key
- Denormalization → speed up reads, accept redundancy

---

### **🟠 Q12: What is the difference between `DELETE`, `TRUNCATE` and `DROP`?**

**🟦 Polished answer:**

| Feature | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| Category | DML | DDL | DDL |
| Removes | Selected rows (or all) | All rows | Table structure + data + indexes |
| `WHERE` clause | ✅ Yes | ❌ No | ❌ No |
| Rollback | ✅ Yes (inside a transaction) | ❌ Implicit commit | ❌ Implicit commit |
| Triggers | Row triggers fire | Do **not** fire | Do not fire |
| `AUTO_INCREMENT` | Not reset | **Reset** to 1 | Gone with the table |
| Speed | Slow (row by row, logged) | Very fast (drops and recreates the table) | Fast |
| Table remains | ✅ | ✅ (empty) | ❌ |

```sql
DELETE FROM orders WHERE status = 'CANCELLED';   -- selective, transactional
TRUNCATE TABLE logins;                           -- wipe all rows quickly
DROP TABLE IF EXISTS logins;                     -- remove the table itself
```

⚠️ In InnoDB, `TRUNCATE` fails on a table that is **referenced by a foreign key** (even if the child is empty). You must drop the FK or use `DELETE`.

💡 Use `DELETE` when you need filtering, triggers or rollback; use `TRUNCATE` to reset staging tables; `DROP` to remove an object permanently.

**🟩 TL;DR:** `DELETE` = rows, with `WHERE`, rollbackable, slow. `TRUNCATE` = all rows, DDL, fast, resets `AUTO_INCREMENT`, no rollback. `DROP` = removes the whole table.

**🟨 Key mappings:**

- `DELETE` → DML, `WHERE`, rollback, fires triggers
- `TRUNCATE` → DDL, no `WHERE`, resets `AUTO_INCREMENT`
- `DROP` → deletes structure and data
- FK-referenced table → `TRUNCATE` blocked in InnoDB

---

### **🟠 Q13: What is the difference between `UNION` and `UNION ALL`? How do `INTERSECT` and `EXCEPT` work in MySQL?**

**🟦 Polished answer:**

- **`UNION`** combines result sets and **removes duplicates** (needs a sort/temporary table, so it is slower).
- **`UNION ALL`** combines result sets and **keeps duplicates** (faster; no dedupe step).

**Rules:** same number of columns, compatible data types, and column names come from the **first** `SELECT`. `ORDER BY` applies to the whole combined result at the end.

```sql
SELECT city FROM customers
UNION                      -- distinct cities from both
SELECT 'Hyderabad';

SELECT customer_id FROM orders WHERE status = 'DELIVERED'
UNION ALL                  -- keeps duplicates, cheaper
SELECT customer_id FROM orders WHERE status = 'SHIPPED';
```

**🔹 `INTERSECT` / `EXCEPT`:** supported from **MySQL 8.0.31**.

```sql
-- Customers who have BOTH a delivered and a shipped order
SELECT customer_id FROM orders WHERE status = 'DELIVERED'
INTERSECT
SELECT customer_id FROM orders WHERE status = 'SHIPPED';

-- Customers with delivered but NOT shipped orders
SELECT customer_id FROM orders WHERE status = 'DELIVERED'
EXCEPT
SELECT customer_id FROM orders WHERE status = 'SHIPPED';
```

**🔹 Emulation on older versions**

```sql
-- INTERSECT
SELECT DISTINCT o1.customer_id
FROM orders o1
WHERE o1.status = 'DELIVERED'
  AND EXISTS (SELECT 1 FROM orders o2
              WHERE o2.customer_id = o1.customer_id AND o2.status = 'SHIPPED');
-- EXCEPT = same with NOT EXISTS
```

💡 Default to `UNION ALL` unless you really need to remove duplicates.

**🟩 TL;DR:** `UNION` dedupes (slower), `UNION ALL` doesn't (faster). `INTERSECT`/`EXCEPT` arrive in MySQL 8.0.31; otherwise emulate with `EXISTS` / `NOT EXISTS`.

**🟨 Key mappings:**

- `UNION` → distinct rows
- `UNION ALL` → all rows, faster
- Column names → taken from the first query
- `INTERSECT` → common rows (8.0.31+)
- `EXCEPT` → left minus right (8.0.31+)

---

### **🟠 Q14: How does SQL handle `NULL`? Explain three-valued logic, `IS NULL`, `COALESCE`/`IFNULL`/`NULLIF`, and the `NOT IN` trap.**

**🟦 Polished answer:**

`NULL` means **unknown or missing**, not zero or empty string. Any comparison with `NULL` gives **`UNKNOWN`** (shown as `NULL`), and `WHERE` keeps only rows that evaluate to `TRUE`.

- `NULL = NULL` → `NULL` (not true). Use **`IS NULL`** / **`IS NOT NULL`**.
- MySQL's NULL-safe equality operator: **`<=>`** (`NULL <=> NULL` is `1`).
- Arithmetic with `NULL` → `NULL` (`5 + NULL` is `NULL`).
- Aggregates ignore `NULL`s (`AVG`, `SUM`, `COUNT(col)`), but `COUNT(*)` counts rows.

**🔹 Handling functions**

```sql
SELECT emp_name,
       COALESCE(dept_id, 0)    AS dept_or_zero,   -- first non-NULL of many (ANSI)
       IFNULL(manager_id, -1)  AS mgr,            -- MySQL two-argument version
       NULLIF(salary, 0)       AS safe_divisor    -- returns NULL if both equal
FROM employees;

SELECT 100 / NULLIF(0, 0);                        -- NULL instead of divide-by-zero
```

**🔹 The `NOT IN` trap**

```sql
-- If the subquery returns even ONE NULL, NOT IN returns NO rows!
SELECT * FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);

-- Safe versions
SELECT c.* FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

⚠️ `NULL` sorts **first** in `ASC` and **last** in `DESC` in MySQL. `GROUP BY` and `DISTINCT` treat all `NULL`s as one group. A `UNIQUE` index allows multiple `NULL`s.

**🟩 TL;DR:** `NULL` = unknown, so comparisons give `UNKNOWN`. Use `IS NULL`, `<=>`, `COALESCE`, `IFNULL`, `NULLIF`. Prefer `NOT EXISTS` over `NOT IN` when `NULL`s are possible.

**🟨 Key mappings:**

- `= NULL` → never true; use `IS NULL`
- `<=>` → NULL-safe equal (MySQL)
- `COALESCE(a,b,c)` → first non-NULL
- `NULLIF(a,b)` → NULL if `a = b`
- `NOT IN` + `NULL` → returns nothing

---

### **🟠 Q15: How do you analyze and optimize a slow query? Explain `EXPLAIN` and what to look for.**

**🟦 Polished answer:**

**Process:** (1) find the slow query (slow query log, `performance_schema`), (2) run `EXPLAIN` (or `EXPLAIN ANALYZE`), (3) fix indexes / query shape, (4) re-measure.

```sql
EXPLAIN
SELECT o.order_id, c.name
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_date >= '2026-02-01' AND o.status = 'DELIVERED'
ORDER BY o.order_date DESC
LIMIT 20;

EXPLAIN ANALYZE SELECT ...;   -- MySQL 8.0.18+: actual timings and row counts
```

**🔹 Important `EXPLAIN` columns**

- **`type`** (access method, best → worst): `system` / `const` → `eq_ref` → `ref` → `range` → `index` → **`ALL`** (full table scan ❌).
- **`key`**: the index actually used; **`possible_keys`**: candidates.
- **`rows`**: estimated rows examined (lower is better).
- **`Extra`**: `Using index` ✅ (covering), **`Using filesort`** ⚠️, **`Using temporary`** ⚠️, `Using where`.

**🔹 Optimization checklist**

1. Add or adjust indexes for `WHERE` / `JOIN` / `ORDER BY` columns (composite order matters, see Q19).
2. Select only needed columns (avoid `SELECT *`) to enable covering indexes.
3. Avoid functions on indexed columns in `WHERE` (not sargable).
4. Filter early, and join on indexed, same-type columns.
5. Replace correlated subqueries with joins or windows; avoid `OFFSET` pagination on big offsets (Q29).
6. Refresh statistics: `ANALYZE TABLE`.
7. Consider caching, read replicas, partitioning for huge data (not first resort).

💡 MySQL 8.0 **removed the query cache**; do not mention it as a tuning tool.

**🟩 TL;DR:** Find the slow query → `EXPLAIN` → avoid `type = ALL`, `Using filesort`, `Using temporary` → add the right composite/covering index → re-test.

**🟨 Key mappings:**

- `type = ALL` → full scan (bad)
- `key` → chosen index
- `rows` → estimated rows scanned
- `Using filesort` / `Using temporary` → extra sort/temp work
- `EXPLAIN ANALYZE` → real execution stats (8.0.18+)

---

### **🟠 Q16: Find employees who earn more than their manager.**

**🟦 Polished answer:**

This is the classic **self-join**. Join the employees table to itself: one alias plays the employee, the other plays the manager.

```sql
SELECT e.emp_name  AS employee,
       e.salary    AS emp_salary,
       m.emp_name  AS manager,
       m.salary    AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

With the seed data only **Esha** (95,000) is returned, because her manager **Divya** earns 90,000. Everyone else earns less than their manager.

**🔹 Variants**

- Employees with **no manager** (top of the hierarchy): `WHERE manager_id IS NULL`.
- Managers with the **count of direct reports**:

```sql
SELECT m.emp_name AS manager, COUNT(*) AS direct_reports
FROM employees e
JOIN employees m ON m.emp_id = e.manager_id
GROUP BY m.emp_id, m.emp_name
HAVING COUNT(*) >= 2;
```

⚠️ Use `INNER JOIN` here: employees without a manager have no one to compare with. A `LEFT JOIN` would only add `NULL` rows that `WHERE` then discards.

**🟩 TL;DR:** Self-join `employees e` with `employees m` on `e.manager_id = m.emp_id`, then filter `e.salary > m.salary`.

**🟨 Key mappings:**

- Self-join → same table, two aliases
- `e.manager_id = m.emp_id` → employee-to-manager link
- Top of hierarchy → `manager_id IS NULL`
- Direct reports → `GROUP BY manager` + `COUNT(*)`

---

### **🟠 Q17: Find customers who have never placed an order (anti-join). Compare `LEFT JOIN ... IS NULL`, `NOT EXISTS` and `NOT IN`.**

**🟦 Polished answer:**

An **anti-join** returns rows from table A that have **no match** in table B.

```sql
-- 1) LEFT JOIN ... IS NULL
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;

-- 2) NOT EXISTS (usually the safest and clearest)
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- 3) NOT IN (only safe if the subquery column can never be NULL)
SELECT c.customer_id, c.name
FROM customers c
WHERE c.customer_id NOT IN (SELECT customer_id FROM orders);
```

With the seed data the answer is **Lata** (customer 4).

| Approach | NULL safe | Notes |
|---|---|---|
| `LEFT JOIN ... IS NULL` | ✅ | Check a **non-nullable** column of B (like its PK) in `IS NULL` |
| `NOT EXISTS` | ✅ | Short-circuits; MySQL 8 turns it into an anti-join |
| `NOT IN` | ❌ | A single `NULL` in the subquery returns **zero rows** |

💡 In MySQL 8.0.17+ all three are typically optimized to the same anti-join plan. Prefer `NOT EXISTS` for clarity and safety.

**🟩 TL;DR:** Use `NOT EXISTS` or `LEFT JOIN ... WHERE b.pk IS NULL`. Avoid `NOT IN` when `NULL`s are possible.

**🟨 Key mappings:**

- Anti-join → rows with no match
- `LEFT JOIN` + `IS NULL` on B's PK → unmatched rows
- `NOT EXISTS` → NULL-safe, short-circuits
- `NOT IN` → breaks with `NULL`

---

### **🟠 Q18: What are DDL, DML, DQL, DCL and TCL? Give commands for each.**

**🟦 Polished answer:**

| Category | Full form | Purpose | Commands |
|---|---|---|---|
| **DDL** | Data Definition Language | Define/alter structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| **DML** | Data Manipulation Language | Change data | `INSERT`, `UPDATE`, `DELETE` (and `REPLACE`) |
| **DQL** | Data Query Language | Read data | `SELECT` |
| **DCL** | Data Control Language | Permissions | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language | Manage transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION` |

```sql
CREATE TABLE t (id INT PRIMARY KEY);                  -- DDL
INSERT INTO t VALUES (1);                             -- DML
SELECT * FROM t;                                      -- DQL
GRANT SELECT ON interview_db.* TO 'analyst'@'%';      -- DCL
START TRANSACTION; UPDATE t SET id = 2; ROLLBACK;     -- TCL
```

⚠️ In MySQL, **DDL statements cause an implicit commit** (and cannot be rolled back), even inside a transaction. (MySQL 8.0 DDL is atomic per statement, but not part of your transaction.)

**🟩 TL;DR:** DDL = structure, DML = data change, DQL = `SELECT`, DCL = permissions, TCL = transactions. DDL auto-commits in MySQL.

**🟨 Key mappings:**

- DDL → `CREATE / ALTER / DROP / TRUNCATE`
- DML → `INSERT / UPDATE / DELETE`
- DQL → `SELECT`
- DCL → `GRANT / REVOKE`
- TCL → `COMMIT / ROLLBACK / SAVEPOINT`

---

### **🟠 Q19: Explain composite indexes, the leftmost-prefix rule, covering indexes and what makes a query "sargable".**

**🟦 Polished answer:**

**🔹 Composite index:** one index on multiple columns, for example `(dept_id, salary, hire_date)`. Entries are sorted by the first column, then the second within it, and so on.

**🔹 Leftmost-prefix rule:** the index can be used only for a query that filters on a **leading** part of the columns.

```sql
CREATE INDEX idx_emp ON employees (dept_id, salary, hire_date);

-- Uses the index
WHERE dept_id = 1
WHERE dept_id = 1 AND salary > 100000
WHERE dept_id = 1 AND salary = 120000 AND hire_date > '2020-01-01'

-- Cannot use it efficiently (skips the leading column)
WHERE salary > 100000
WHERE hire_date = '2020-01-01'
```

**Column order guideline:** equality columns first, then the range column, then columns for sorting. After a **range** condition, later columns cannot be used for seeking.

**🔹 Covering index:** the index contains **every column the query needs**, so InnoDB never touches the table (`Extra: Using index`).

```sql
EXPLAIN SELECT dept_id, salary FROM employees WHERE dept_id = 1;  -- covered by idx_emp
```

**🔹 Sargable (Search ARGument ABLE):** the predicate lets the optimizer use an index. Applying functions or expressions to the **column** breaks it.

```sql
-- ❌ Not sargable
WHERE YEAR(order_date) = 2026
WHERE amount + 10 > 100
WHERE name LIKE '%kumar'            -- leading wildcard
WHERE varchar_col = 12345           -- implicit type conversion

-- ✅ Sargable rewrites
WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01'
WHERE amount > 90
WHERE name LIKE 'kumar%'
WHERE varchar_col = '12345'
```

💡 MySQL 8.0.13+ also supports **functional indexes**: `CREATE INDEX idx_y ON orders ((YEAR(order_date)));`.

**🟩 TL;DR:** Composite index order matters (leftmost prefix; equality, then range, then sort). A covering index avoids table lookups. Never wrap an indexed column in a function; rewrite the predicate to be sargable.

**🟨 Key mappings:**

- Leftmost prefix → index works from its first column onward
- Range column → stops use of later index columns
- Covering → `Using index` in `EXPLAIN`
- Sargable → no function on the indexed column, no leading `%`, matching types
- Functional index → `((expr))` in 8.0.13+

---

### **🟠 Q20: `IN` vs `EXISTS` vs `JOIN`: what is the difference and which should you use?**

**🟦 Polished answer:**

All three can express "rows in A that relate to rows in B", but they differ in semantics and edge cases.

- **`IN (subquery)`**: compares a value against a **list** returned by the subquery.
- **`EXISTS (subquery)`**: returns `TRUE` as soon as the subquery finds **one** row (short-circuit). It never cares about the selected columns (`SELECT 1`).
- **`JOIN`**: combines columns from both tables, so it can **multiply rows** if the match is one-to-many.

```sql
-- Customers who have at least one delivered order
-- IN
SELECT * FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders WHERE status = 'DELIVERED');

-- EXISTS
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o
              WHERE o.customer_id = c.customer_id AND o.status = 'DELIVERED');

-- JOIN (needs DISTINCT, otherwise a customer repeats per order)
SELECT DISTINCT c.*
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id AND o.status = 'DELIVERED';
```

**🔹 Guidance**

- Existence check only → **`EXISTS`** (or `IN`). They are usually optimized as a **semijoin** in MySQL 8.
- Need columns from both tables → `JOIN`.
- Negation → **`NOT EXISTS`** (NULL-safe) rather than `NOT IN` (see Q14).
- Old folklore ("`IN` for small lists, `EXISTS` for large outer tables") is mostly obsolete with the modern optimizer. Always confirm using `EXPLAIN`.

**🟩 TL;DR:** `EXISTS` = existence test with short-circuit; `IN` = list membership; `JOIN` = brings columns and can duplicate rows. Prefer `NOT EXISTS` over `NOT IN`.

**🟨 Key mappings:**

- Existence only → `EXISTS` / `IN` (semijoin)
- Columns from both → `JOIN`
- `JOIN` one-to-many → duplicates, needs `DISTINCT` or aggregation
- Negation → `NOT EXISTS`

---

### **🟠 Q21: How do you calculate a running total and a moving average?**

**🟦 Polished answer:**

Use an **aggregate window function** with an `ORDER BY` and an explicit **frame**.

```sql
-- Running (cumulative) revenue overall
SELECT order_id, order_date, amount,
       SUM(amount) OVER (
         ORDER BY order_date, order_id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM orders;

-- Running total per customer
SELECT customer_id, order_date, amount,
       SUM(amount) OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS cust_running_total
FROM orders;

-- 3-order moving average
SELECT order_id, order_date, amount,
       ROUND(AVG(amount) OVER (
         ORDER BY order_date, order_id
         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ), 2) AS moving_avg_3
FROM orders;
```

**🔹 Frame details**

- `ROWS` counts **physical rows**. `RANGE` groups rows with equal `ORDER BY` values as **peers**.
- ⚠️ The **default frame** when `ORDER BY` is present is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, so rows with the same date get the **same** running total. Add a tie-breaker (`order_id`) and use `ROWS` for a true row-by-row total.

**🔹 Pre-8.0 alternative:** a self-join (`ON t2.id <= t1.id`) or user variables. Both are slower or fragile.

**🟩 TL;DR:** `SUM(x) OVER (ORDER BY d ROWS UNBOUNDED PRECEDING)` for running totals; `AVG(x) OVER (ORDER BY d ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` for moving averages. Prefer `ROWS` plus a tie-breaker.

**🟨 Key mappings:**

- Running total → `SUM() OVER (ORDER BY ...)`
- Per group → add `PARTITION BY`
- Moving avg → `ROWS BETWEEN n PRECEDING AND CURRENT ROW`
- `ROWS` vs `RANGE` → physical rows vs peer groups
- Ties → add unique tie-breaker

---

### **🟠 Q22: Find consecutive records: numbers appearing at least 3 times in a row, and users who logged in on 3+ consecutive days ("gaps and islands").**

**🟦 Polished answer:**

**🔹 Pattern A: fixed run length with `LAG` / `LEAD`** (LeetCode 180)

```sql
CREATE TABLE seq_log (id INT PRIMARY KEY, num INT);
INSERT INTO seq_log VALUES (1,1),(2,1),(3,1),(4,2),(5,1),(6,2),(7,2);

SELECT DISTINCT num AS consecutive_num
FROM (
  SELECT num,
         LAG(num)  OVER (ORDER BY id) AS prev1,
         LEAD(num) OVER (ORDER BY id) AS next1
  FROM seq_log
) t
WHERE num = prev1 AND num = next1;
```

**🔹 Pattern B: variable-length streaks (gaps and islands)**

Idea: for consecutive dates, `date - ROW_NUMBER()` is **constant within an island**. That constant becomes the group key.

```sql
WITH islands AS (
  SELECT user_id, login_date,
         DATE_SUB(login_date,
                  INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
  FROM logins
)
SELECT user_id,
       MIN(login_date) AS streak_start,
       MAX(login_date) AS streak_end,
       COUNT(*)        AS streak_days
FROM islands
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;          -- user 1: 2026-03-01 to 2026-03-03 (3 days)
```

⚠️ Remove duplicates first (`SELECT DISTINCT user_id, login_date`) if one user can log in more than once a day; otherwise `ROW_NUMBER` breaks the pattern.

**🔹 Pattern C: ids without gaps** → `id - ROW_NUMBER() OVER (ORDER BY id)` works the same way.

**🟩 TL;DR:** Fixed length → compare with `LAG`/`LEAD`. Any length → "date minus `ROW_NUMBER`" gives an island key; `GROUP BY` it and use `COUNT`, `MIN`, `MAX`.

**🟨 Key mappings:**

- Fixed N in a row → `LAG` / `LEAD` comparisons
- Variable streaks → `value - ROW_NUMBER()` = island id
- Streak length → `COUNT(*)` per island
- Dedupe first → one row per user per day

---

### **🟠 Q23: How do you use `CASE` and conditional aggregation to pivot data (rows to columns)?**

**🟦 Polished answer:**

`CASE WHEN ... THEN ... ELSE ... END` is SQL's if/else. Combined with aggregates it gives **conditional aggregation**, the standard way to **pivot** in MySQL (there is no `PIVOT` keyword).

```sql
-- Order amount per customer split by status (columns)
SELECT customer_id,
       SUM(CASE WHEN status = 'DELIVERED' THEN amount ELSE 0 END) AS delivered_amt,
       SUM(CASE WHEN status = 'SHIPPED'   THEN amount ELSE 0 END) AS shipped_amt,
       SUM(CASE WHEN status = 'CANCELLED' THEN amount ELSE 0 END) AS cancelled_amt,
       COUNT(CASE WHEN status = 'PLACED' THEN 1 END)              AS placed_cnt
FROM orders
GROUP BY customer_id;

-- Monthly revenue pivot
SELECT YEAR(order_date) AS yr,
       SUM(CASE WHEN MONTH(order_date) = 1 THEN amount END) AS jan,
       SUM(CASE WHEN MONTH(order_date) = 2 THEN amount END) AS feb,
       SUM(CASE WHEN MONTH(order_date) = 3 THEN amount END) AS mar
FROM orders
GROUP BY YEAR(order_date);

-- CASE for bucketing and custom ordering
SELECT emp_name, salary,
       CASE WHEN salary >= 130000 THEN 'High'
            WHEN salary >= 90000  THEN 'Mid'
            ELSE 'Low' END AS band
FROM employees
ORDER BY salary DESC;
```

**🔹 Other uses:** `UPDATE ... SET col = CASE ... END` (conditional updates, see Q47), `COUNT(CASE WHEN ... THEN 1 END)` for filtered counts, and `AVG(CASE ...)` for conditional averages.

⚠️ `COUNT(CASE WHEN cond THEN 1 END)` works because unmatched rows produce `NULL`, which `COUNT` ignores. `COUNT(CASE WHEN cond THEN 1 ELSE 0 END)` counts **every** row (a classic bug).

**🟩 TL;DR:** Pivot with `SUM(CASE WHEN col = value THEN metric END)` per output column plus `GROUP BY`. Use `COUNT(CASE ... THEN 1 END)` for filtered counts.

**🟨 Key mappings:**

- Pivot → `CASE` inside an aggregate
- Filtered count → `COUNT(CASE WHEN c THEN 1 END)`
- Bucketing → `CASE WHEN ... ELSE ... END`
- Dynamic columns → build SQL with a prepared statement

---

### **🟠 Q24: What are views, stored procedures, stored functions and triggers? How do they differ?**

**🟦 Polished answer:**

- **View**: a **saved `SELECT`** that behaves like a virtual table. It stores no data (MySQL has no materialized views). Used for simplification, reuse and column-level security.
- **Stored procedure**: named block of SQL/logic run with **`CALL`**. Supports `IN` / `OUT` / `INOUT` parameters, transactions, loops, and can return result sets. Does not have to return a value.
- **Stored function**: returns **exactly one value** and can be used **inside a `SELECT`**. Must be declared `DETERMINISTIC` / `READS SQL DATA` etc. Cannot start transactions.
- **Trigger**: runs **automatically** `BEFORE`/`AFTER` an `INSERT`, `UPDATE` or `DELETE` on a table (audit logs, validation, derived columns).

```sql
-- VIEW
CREATE OR REPLACE VIEW v_dept_salary AS
SELECT d.dept_name, COUNT(*) AS headcount, AVG(e.salary) AS avg_salary
FROM employees e JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_name;

DELIMITER $$

-- PROCEDURE with OUT parameter
CREATE PROCEDURE sp_dept_headcount(IN p_dept INT, OUT p_count INT)
BEGIN
  SELECT COUNT(*) INTO p_count FROM employees WHERE dept_id = p_dept;
END$$

-- FUNCTION
CREATE FUNCTION fn_annual(p_monthly DECIMAL(10,2)) RETURNS DECIMAL(12,2)
DETERMINISTIC
BEGIN
  RETURN p_monthly * 12;
END$$

-- TRIGGER: audit salary changes
CREATE TABLE salary_audit (emp_id INT, old_salary DECIMAL(10,2), new_salary DECIMAL(10,2),
                           changed_at DATETIME DEFAULT CURRENT_TIMESTAMP)$$
CREATE TRIGGER trg_salary_audit
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
  IF OLD.salary <> NEW.salary THEN
    INSERT INTO salary_audit (emp_id, old_salary, new_salary) VALUES (OLD.emp_id, OLD.salary, NEW.salary);
  END IF;
END$$

DELIMITER ;

CALL sp_dept_headcount(1, @cnt);  SELECT @cnt;
SELECT emp_name, fn_annual(salary) FROM employees;
```

💡 Trade-off to mention: logic in the database is fast and centralized but harder to version, test and scale than application code. Hidden triggers can surprise developers.

**🟩 TL;DR:** View = saved query; procedure = `CALL`, flexible, can use transactions; function = returns one value, usable in `SELECT`; trigger = auto-fires on `INSERT`/`UPDATE`/`DELETE`.

**🟨 Key mappings:**

- View → virtual table, no stored data
- Procedure → `CALL`, `IN`/`OUT` params
- Function → single return value, used inside queries
- Trigger → `BEFORE`/`AFTER` + `INSERT`/`UPDATE`/`DELETE`, uses `OLD` / `NEW`

---

### **🟠 Q25: How do you compute month-over-month (MoM) growth using `LAG`?**

**🟦 Polished answer:**

Aggregate to the month level, then compare each month with the previous one using `LAG()`.

```sql
WITH monthly AS (
  SELECT DATE_FORMAT(order_date, '%Y-%m') AS ym,
         SUM(amount)                      AS revenue
  FROM orders
  WHERE status <> 'CANCELLED'
  GROUP BY DATE_FORMAT(order_date, '%Y-%m')
)
SELECT ym,
       revenue,
       LAG(revenue) OVER (ORDER BY ym)                              AS prev_revenue,
       revenue - LAG(revenue) OVER (ORDER BY ym)                    AS abs_change,
       ROUND(100 * (revenue - LAG(revenue) OVER (ORDER BY ym))
                 / NULLIF(LAG(revenue) OVER (ORDER BY ym), 0), 2)   AS mom_growth_pct
FROM monthly
ORDER BY ym;
```

**🔹 Details**

- `NULLIF(..., 0)` prevents divide-by-zero. The first month has `NULL` growth (no previous month).
- ⚠️ `LAG` looks at the **previous row**, not the previous *calendar month*. If a month has **no sales** it disappears, so the comparison skips it. Generate a month calendar and `LEFT JOIN` revenue onto it (see Q32).
- **Year-over-year:** `LAG(revenue, 12)` on monthly data, or join the table to itself on `ym - 1 year`.
- **Per-group growth** (for example per category): add `PARTITION BY category` to the `LAG`.

**🟩 TL;DR:** Group by month, then `(revenue - LAG(revenue)) / NULLIF(LAG(revenue), 0) * 100`. Fill missing months with a calendar table first.

**🟨 Key mappings:**

- Previous period → `LAG(metric) OVER (ORDER BY period)`
- Growth % → `(curr - prev) / NULLIF(prev, 0) * 100`
- Year-over-year → `LAG(metric, 12)` over months
- Missing months → calendar `LEFT JOIN`
- Per segment → `PARTITION BY segment`

---

# 🟡 **TOP 50 (CONTINUATION): Q26 to Q50**

---

### **🟡 Q26: What is a recursive CTE? Show how to traverse an employee hierarchy and generate a number sequence.**

**🟦 Polished answer:**

A **recursive CTE** (MySQL 8.0+, `WITH RECURSIVE`) has two parts joined by `UNION ALL`:

1. **Anchor member**: the starting rows (non-recursive).
2. **Recursive member**: references the CTE itself and runs repeatedly on the rows produced by the previous step, until it returns no rows.

```sql
-- Org chart: level and full reporting path for every employee
WITH RECURSIVE org AS (
  SELECT emp_id, emp_name, manager_id,
         0 AS lvl,
         CAST(emp_name AS CHAR(500)) AS path
  FROM employees
  WHERE manager_id IS NULL                       -- anchor: the CEO

  UNION ALL

  SELECT e.emp_id, e.emp_name, e.manager_id,
         o.lvl + 1,
         CONCAT(o.path, ' > ', e.emp_name)
  FROM employees e
  JOIN org o ON e.manager_id = o.emp_id          -- recursive step
)
SELECT emp_id, CONCAT(REPEAT('  ', lvl), emp_name) AS indented_name, lvl, path
FROM org
ORDER BY path;

-- Number sequence 1..10
WITH RECURSIVE nums AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM nums WHERE n < 10
)
SELECT n FROM nums;
```

**🔹 Safety points**

- Always include a **termination condition** (`WHERE n < 10`).
- MySQL limits depth with **`cte_max_recursion_depth`** (default **1000**): `SET SESSION cte_max_recursion_depth = 10000;`.
- For graphs that can contain **cycles**, carry a path of visited ids in the CTE and stop when the next id is already in that path.

**🔹 Use cases:** org charts, category trees, bill of materials, threaded comments, date series (Q32).

**🟩 TL;DR:** `WITH RECURSIVE cte AS (anchor UNION ALL recursive_part)` walks hierarchies. Add a stop condition and watch `cte_max_recursion_depth`.

**🟨 Key mappings:**

- Anchor → starting rows
- Recursive member → joins back to the CTE
- `UNION ALL` → required glue
- Depth limit → `cte_max_recursion_depth = 1000`
- Cycle protection → track the path

---

### **🟡 Q27: Explain locking in InnoDB: shared vs exclusive locks, row/gap/next-key locks, `SELECT ... FOR UPDATE`, deadlocks, and pessimistic vs optimistic locking.**

**🟦 Polished answer:**

**🔹 Lock types**

- **Shared (S) lock**: many readers allowed, blocks writers. `SELECT ... FOR SHARE` (`LOCK IN SHARE MODE` in older syntax).
- **Exclusive (X) lock**: one writer, blocks readers/writers that take locks. Taken by `UPDATE`, `DELETE` and `SELECT ... FOR UPDATE`.
- **Intention locks (IS/IX)**: table-level signals that row locks exist inside.

**🔹 InnoDB row-level lock flavors**

- **Record lock**: locks one index record.
- **Gap lock**: locks the **gap between** index records (prevents inserts, so avoids phantoms under `REPEATABLE READ`).
- **Next-key lock**: record lock + gap lock before it. This is the default in `REPEATABLE READ`.

**🔹 Pessimistic locking (lock first, then change)**

```sql
START TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 1 FOR UPDATE;   -- X lock on the row
UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
COMMIT;
```

**🔹 Optimistic locking (no lock held; detect conflicts with a version column)**

```sql
ALTER TABLE accounts ADD COLUMN version INT NOT NULL DEFAULT 0;

UPDATE accounts
SET balance = balance - 500, version = version + 1
WHERE account_id = 1 AND version = 7;        -- 7 = version read earlier
-- ROW_COUNT() = 0 means someone else changed it, so retry
```

**🔹 Deadlock:** two transactions wait for each other's locks. InnoDB detects it, **rolls back one victim** and returns error **1213**. Prevent it by: accessing rows in a **consistent order**, keeping transactions **short**, using **indexes** (so fewer rows get locked), and **retrying** on error 1213. Inspect with `SHOW ENGINE INNODB STATUS`.

⚠️ A `FOR UPDATE` on a non-indexed `WHERE` can lock **many rows or the whole table**.

**🟩 TL;DR:** S = shared reads, X = exclusive writes. InnoDB uses record, gap and next-key locks. Pessimistic = `SELECT ... FOR UPDATE`; optimistic = version column. Deadlocks → one transaction is rolled back (1213); retry.

**🟨 Key mappings:**

- `FOR UPDATE` → exclusive row lock
- `FOR SHARE` → shared row lock
- Gap / next-key lock → phantom prevention
- Error 1213 → deadlock victim, retry
- Optimistic → `WHERE version = ?` and check `ROW_COUNT()`

---

### **🟡 Q28: How does MVCC work in InnoDB? Explain undo log, redo log, read views and the buffer pool.**

**🟦 Polished answer:**

**MVCC (Multi-Version Concurrency Control)** lets readers see a consistent **snapshot** without blocking writers.

**🔹 How it works**

- Every clustered-index row carries hidden fields: **transaction id** (`DB_TRX_ID`) and a **roll pointer** (`DB_ROLL_PTR`) to its previous version in the **undo log**.
- A **consistent (non-locking) read** (`plain SELECT`) uses a **read view**: the set of transactions committed at snapshot time. InnoDB walks the undo chain until it finds a version visible to that view.
- `REPEATABLE READ` → snapshot taken at the **first read** of the transaction. `READ COMMITTED` → a **new snapshot per statement**.
- **Locking reads** (`FOR UPDATE`) and writes always see the **latest committed** data.

**🔹 Related components**

- **Undo log**: before-images of changed rows. Used for **rollback** and **MVCC**.
- **Redo log** (write-ahead log): records changes so committed data can be **replayed after a crash** (the **D** in ACID).
- **Buffer pool**: in-memory cache of data and index pages (the most important tuning parameter: `innodb_buffer_pool_size`, commonly 50 to 75 percent of RAM on a dedicated DB server).
- **Doublewrite buffer**: protects against torn page writes.
- **Purge**: background thread removes old undo versions that no read view needs.

⚠️ A **long-running transaction** keeps old versions alive, so undo space grows and performance degrades.

**🟩 TL;DR:** MVCC gives each transaction a snapshot using row versions in the undo log. Readers don't block writers. Redo log = durability, undo log = rollback + old versions, buffer pool = memory cache.

**🟨 Key mappings:**

- Undo log → rollback + MVCC old versions
- Redo log → crash recovery / durability
- Read view → defines which versions are visible
- `REPEATABLE READ` → one snapshot per transaction
- `READ COMMITTED` → snapshot per statement

---

### **🟡 Q29: Why is `LIMIT ... OFFSET` pagination slow on large tables, and what is the alternative (keyset / seek pagination)?**

**🟦 Polished answer:**

`LIMIT 20 OFFSET 100000` forces MySQL to **read and discard 100,000 rows** before returning 20. The cost grows linearly with the page number. Results can also shift when rows are inserted or deleted between page requests.

**🔹 Keyset (seek) pagination:** remember the **last seen key** and ask for rows after it. The index jumps straight there, so the cost is constant.

```sql
-- Page 1
SELECT order_id, order_date, amount
FROM orders
ORDER BY order_date DESC, order_id DESC
LIMIT 20;

-- Next page: pass the last row's (order_date, order_id)
SELECT order_id, order_date, amount
FROM orders
WHERE (order_date, order_id) < ('2026-02-15', 3)
ORDER BY order_date DESC, order_id DESC
LIMIT 20;
```

Supporting index: `CREATE INDEX idx_orders_date_id ON orders (order_date, order_id);`

**🔹 Other techniques**

- **Deferred join**: page over the index only, then join for the full rows.

```sql
SELECT o.*
FROM orders o
JOIN (SELECT order_id FROM orders ORDER BY order_date DESC, order_id DESC LIMIT 20 OFFSET 100000) p
  ON p.order_id = o.order_id;
```

- Always include a **unique tie-breaker** column in `ORDER BY`, or pages will overlap or skip rows.

**🔹 Trade-off:** keyset pagination cannot jump to "page 500" directly; it works best for "next / previous" and infinite scroll.

**🟩 TL;DR:** `OFFSET` scans and discards rows, so deep pages are slow. Use keyset pagination: `WHERE (sort_col, id) < (last_sort, last_id) ORDER BY ... LIMIT n` with a matching index.

**🟨 Key mappings:**

- `OFFSET N` → reads N + page rows (O(N))
- Keyset → `WHERE key < last_key LIMIT n` (O(log n))
- Stable ordering → unique tie-breaker
- Deferred join → paginate the index first
- Limitation → no random page jumps

---

### **🟡 Q30: How do you calculate the median salary in MySQL (overall and per department)?**

**🟦 Polished answer:**

MySQL has no built-in `MEDIAN()`. Number the rows in sorted order and pick the **middle one or two**.

```sql
-- Overall median
SELECT AVG(salary) AS median_salary
FROM (
  SELECT salary,
         ROW_NUMBER() OVER (ORDER BY salary) AS rn,
         COUNT(*)     OVER ()                AS cnt
  FROM employees
) t
WHERE rn IN (FLOOR((cnt + 1) / 2), CEIL((cnt + 1) / 2));

-- Median per department
SELECT dept_id, AVG(salary) AS median_salary
FROM (
  SELECT dept_id, salary,
         ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary) AS rn,
         COUNT(*)     OVER (PARTITION BY dept_id)                 AS cnt
  FROM employees
  WHERE dept_id IS NOT NULL
) t
WHERE rn IN (FLOOR((cnt + 1) / 2), CEIL((cnt + 1) / 2))
GROUP BY dept_id;
```

**🔹 Why it works**

- Odd count (7): `(7+1)/2 = 4` → floor and ceil both give row 4 → `AVG` of one value.
- Even count (6): `(6+1)/2 = 3.5` → rows 3 and 4 → `AVG` of the two middle values.

**🔹 Alternative:** `PERCENT_RANK()` or `CUME_DIST()` and pick the value closest to 0.5 (see Q83). `NTILE(2)` approximates but is not exact.

⚠️ `ROW_NUMBER` (not `RANK`) is required here so every row gets a distinct position even with tied salaries.

**🟩 TL;DR:** `ROW_NUMBER()` + `COUNT() OVER()`, keep `rn IN (FLOOR((cnt+1)/2), CEIL((cnt+1)/2))`, then `AVG`. Add `PARTITION BY` for per-group medians.

**🟨 Key mappings:**

- No `MEDIAN()` in MySQL → emulate
- Middle position → `(cnt + 1) / 2`
- Odd → one middle row; even → average of two
- Must use → `ROW_NUMBER`, not `RANK`

---

### **🟡 Q31: Explain window frames (`ROWS` / `RANGE`), the `LAST_VALUE` trap, `FIRST_VALUE`, `NTH_VALUE` and `NTILE`.**

**🟦 Polished answer:**

A **frame** decides which rows of the partition each calculation sees: `ROWS | RANGE BETWEEN <start> AND <end>`, where bounds are `UNBOUNDED PRECEDING`, `n PRECEDING`, `CURRENT ROW`, `n FOLLOWING`, `UNBOUNDED FOLLOWING`.

**🔹 The default frame trap:** with `ORDER BY` and no frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. So `LAST_VALUE` just returns the **current row's** value (or its peers' value), not the last row of the partition.

```sql
SELECT emp_name, dept_id, salary,
       FIRST_VALUE(emp_name) OVER w AS top_earner,
       LAST_VALUE(emp_name)  OVER w AS lowest_earner,        -- correct because of full frame
       NTH_VALUE(emp_name, 2) OVER w AS second_earner,
       NTILE(2) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS half
FROM employees
WHERE dept_id IS NOT NULL
WINDOW w AS (PARTITION BY dept_id ORDER BY salary DESC
             ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING);
```

**🔹 Function recap**

- `FIRST_VALUE(x)` / `LAST_VALUE(x)` → first / last in the frame.
- `NTH_VALUE(x, n)` → nth in the frame.
- `NTILE(k)` → splits ordered rows into `k` roughly equal buckets (quartiles = `NTILE(4)`).
- `ROWS` is by row position. `RANGE` is by value distance and treats equal values as peers.
- A named `WINDOW w AS (...)` clause removes repetition.

**🟩 TL;DR:** For `LAST_VALUE` (and `NTH_VALUE`) set the frame to `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`; the default frame ends at the current row.

**🟨 Key mappings:**

- Default frame (with `ORDER BY`) → `RANGE UNBOUNDED PRECEDING ... CURRENT ROW`
- `LAST_VALUE` trap → needs the full frame
- `NTILE(4)` → quartiles
- `ROWS` → positions; `RANGE` → value peers
- `WINDOW w AS (...)` → reusable definition

---

### **🟡 Q32: How do you fill in missing dates (generate a date series) so reports show zero for days/months with no data?**

**🟦 Polished answer:**

An aggregate only returns groups that **exist**. To show **zero-sales days**, build a **calendar** and `LEFT JOIN` the facts onto it.

```sql
SET SESSION cte_max_recursion_depth = 10000;

WITH RECURSIVE calendar AS (
  SELECT DATE('2026-01-01') AS dt
  UNION ALL
  SELECT dt + INTERVAL 1 DAY
  FROM calendar
  WHERE dt < '2026-03-31'
)
SELECT c.dt,
       COALESCE(SUM(o.amount), 0) AS revenue,
       COUNT(o.order_id)          AS orders_cnt
FROM calendar c
LEFT JOIN orders o ON o.order_date = c.dt
GROUP BY c.dt
ORDER BY c.dt;
```

**🔹 Month-level calendar**

```sql
WITH RECURSIVE months AS (
  SELECT DATE('2026-01-01') AS m
  UNION ALL
  SELECT m + INTERVAL 1 MONTH FROM months WHERE m < '2026-06-01'
)
SELECT DATE_FORMAT(m.m, '%Y-%m') AS ym, COALESCE(SUM(o.amount), 0) AS revenue
FROM months m
LEFT JOIN orders o
  ON o.order_date >= m.m AND o.order_date < m.m + INTERVAL 1 MONTH
GROUP BY m.m;
```

**🔹 Production alternative:** a permanent `dim_date` table (one row per day, with week, month, quarter, holiday flag). It is indexed, reusable and avoids recursion limits.

⚠️ Put filters on the fact table inside `ON`, not `WHERE`, or the `LEFT JOIN` loses the empty days.

**🟩 TL;DR:** Generate the dates with a recursive CTE (or a `dim_date` table) and `LEFT JOIN` the data, using `COALESCE(SUM(...), 0)`.

**🟨 Key mappings:**

- Missing periods → calendar `LEFT JOIN`
- Series generator → `WITH RECURSIVE` (+ `cte_max_recursion_depth`)
- Zero-fill → `COALESCE(SUM(x), 0)`
- Fact filters → in `ON`
- Production → `dim_date` table

---

### **🟡 Q33: How do you calculate DAU/MAU and day-1 retention using SQL?**

**🟦 Polished answer:**

**🔹 DAU / MAU:** count **distinct** users per day or month.

```sql
-- Daily active users
SELECT login_date, COUNT(DISTINCT user_id) AS dau
FROM logins
GROUP BY login_date;

-- Monthly active users
SELECT DATE_FORMAT(login_date, '%Y-%m') AS ym, COUNT(DISTINCT user_id) AS mau
FROM logins
GROUP BY DATE_FORMAT(login_date, '%Y-%m');
```

The **stickiness** ratio is `DAU / MAU`.

**🔹 Cohort day-1 retention:** of the users who **first appeared** on date X, what share came back on X + 1?

```sql
WITH first_login AS (
  SELECT user_id, MIN(login_date) AS first_date
  FROM logins
  GROUP BY user_id
)
SELECT f.first_date                                   AS cohort_date,
       COUNT(*)                                       AS cohort_size,
       COUNT(l.user_id)                               AS retained_d1,
       ROUND(100 * COUNT(l.user_id) / COUNT(*), 2)    AS d1_retention_pct
FROM first_login f
LEFT JOIN logins l
  ON l.user_id = f.user_id
 AND l.login_date = f.first_date + INTERVAL 1 DAY
GROUP BY f.first_date;
```

**🔹 Generalize:** use `DATEDIFF(l.login_date, f.first_date) AS day_n` and group by `(cohort_date, day_n)` to build a full retention triangle.

⚠️ Define "active" clearly (any login? a purchase?) and the time zone used for "day". Retention is **per cohort**, not "users active both days overall".

**🟩 TL;DR:** DAU/MAU = `COUNT(DISTINCT user_id)` by day/month. Retention = find each user's first date (`MIN`), then `LEFT JOIN` activity at `first_date + N days` and divide by cohort size.

**🟨 Key mappings:**

- DAU / MAU → `COUNT(DISTINCT user_id)` per day / month
- Cohort → `MIN(date)` per user
- Retained → `LEFT JOIN` at `first_date + INTERVAL n DAY`
- Retention % → retained / cohort size
- Retention triangle → group by cohort and `DATEDIFF`

---

### **🟡 Q34: InnoDB vs MyISAM: what are the differences, and which should you use?**

**🟦 Polished answer:**

| Feature | **InnoDB** (default since 5.5) | **MyISAM** |
|---|---|---|
| Transactions (ACID) | ✅ Yes | ❌ No |
| Locking | **Row-level** | Table-level |
| Foreign keys | ✅ Yes | ❌ No |
| Crash recovery | ✅ Redo log, automatic | ❌ Poor, repair needed |
| MVCC | ✅ | ❌ |
| Clustered index | ✅ PK clustered | ❌ Heap + separate indexes |
| `COUNT(*)` without `WHERE` | Scans an index (slower) | Stored row count (instant) |
| Full-text search | ✅ (5.6+) | ✅ |
| Typical use today | **Everything** (OLTP) | Legacy / read-only |

```sql
SELECT table_name, engine FROM information_schema.tables WHERE table_schema = 'interview_db';
CREATE TABLE t (id INT PRIMARY KEY) ENGINE = InnoDB;
```

**🔹 Other engines:** `MEMORY` (volatile, hash indexes), `ARCHIVE` (compressed, insert/select only), `CSV`, `NDB` (MySQL Cluster).

💡 The answer in an interview is almost always **InnoDB**: concurrency (row locks), integrity (FKs, transactions) and reliability (crash recovery). In MySQL 8.0 even the system tables use InnoDB.

**🟩 TL;DR:** InnoDB = transactions, row locks, FKs, crash-safe, MVCC. MyISAM = table locks, no transactions, legacy. Use InnoDB.

**🟨 Key mappings:**

- InnoDB → ACID, row-level locks, FKs, clustered PK
- MyISAM → table locks, no transactions
- Default engine → InnoDB
- Special → `MEMORY`, `ARCHIVE`, `NDB`

---

### **🟡 Q35: What is the difference between partitioning and sharding? How does MySQL partitioning work?**

**🟦 Polished answer:**

- **Partitioning**: splits **one table** into smaller physical pieces **inside one MySQL server**. The application still sees a single table. Benefits: **partition pruning** (queries touch fewer partitions), fast **drop of old data** (`DROP PARTITION`), easier maintenance.
- **Sharding**: splits data **across multiple servers**, each holding a subset (**shard**), chosen by a **shard key**. It scales **writes and storage** horizontally but adds complexity (routing, cross-shard joins, rebalancing).

**🔹 Partition types:** `RANGE`, `LIST`, `HASH`, `KEY` (+ subpartitions).

```sql
CREATE TABLE sales_log (
  id        BIGINT NOT NULL AUTO_INCREMENT,
  sale_date DATE   NOT NULL,
  amount    DECIMAL(10,2),
  PRIMARY KEY (id, sale_date)                  -- PK must include the partition key
)
PARTITION BY RANGE (YEAR(sale_date)) (
  PARTITION p2024 VALUES LESS THAN (2025),
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

ALTER TABLE sales_log DROP PARTITION p2024;    -- instant archive/purge
EXPLAIN SELECT * FROM sales_log WHERE sale_date >= '2025-01-01';  -- check "partitions" column
```

**🔹 Restrictions and cautions**

- Every unique key (including the PK) **must include the partition column**.
- InnoDB partitioned tables **do not support foreign keys**.
- Queries without the partition key in `WHERE` scan **all** partitions.

**🔹 Sharding strategies:** range-based, **hash-based** (`hash(user_id) % N`, or consistent hashing), directory/lookup-based. Pick a shard key with **high cardinality and even distribution**; avoid hot shards.

**🟩 TL;DR:** Partitioning = one table split inside one server (pruning, easy purges). Sharding = data spread across servers (horizontal scale) and brings routing and cross-shard complexity.

**🟨 Key mappings:**

- Partitioning → single server, partition pruning
- Sharding → multiple servers, shard key
- PK in partitioned table → must include partition column
- `DROP PARTITION` → fast data retention
- Shard key → high cardinality, even spread

---

### **🟡 Q36: Explain MySQL replication and high availability (source/replica, binlog, GTID, semi-sync, Group Replication, replication lag).**

**🟦 Polished answer:**

**Replication** copies changes from a **source** (primary) server to one or more **replicas**.

**🔹 How it works**

1. The source writes every change to the **binary log (binlog)**.
2. The replica's **I/O thread** copies the binlog into its **relay log**.
3. The replica's **SQL (applier) thread** replays the events.

**🔹 Modes and features**

- **Asynchronous** (default): the source commits without waiting for replicas (fast, but a replica may lag or lose data on failover).
- **Semi-synchronous**: the source waits for at least one replica to **acknowledge receipt** (better durability, slightly slower).
- **GTID** (global transaction ID): easy failover and consistent positioning, no manual binlog coordinates.
- **Binlog formats:** `STATEMENT`, `ROW` (recommended and default), `MIXED`.
- **Group Replication / InnoDB Cluster**: multi-node, Paxos-based consensus with automatic failover (single-primary or multi-primary).

```sql
-- On a replica (MySQL 8.0.23+ syntax)
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = 'primary.db.local', SOURCE_USER = 'repl',
  SOURCE_PASSWORD = '***', SOURCE_AUTO_POSITION = 1;   -- GTID
START REPLICA;
SHOW REPLICA STATUS\G      -- check Seconds_Behind_Source
```

**🔹 Why use it:** read scaling (send reads to replicas), high availability / failover, backups from a replica, analytics without loading the primary.

⚠️ **Replication lag** means a replica can serve stale data. A user who writes and immediately reads from a replica may not see their change ("read-your-writes" problem; see Q77).

**🟩 TL;DR:** Source writes the binlog → replicas pull it into a relay log and apply it. Async is fast, semi-sync is safer, GTID simplifies failover, Group Replication gives automatic HA. Watch lag.

**🟨 Key mappings:**

- Binlog → change log on the source
- Relay log → replica's copy
- GTID → global transaction identifiers
- Semi-sync → wait for replica ACK
- Replica reads → eventual consistency / lag

---

### **🟡 Q37: How do you choose MySQL data types? (`INT` vs `BIGINT`, `DECIMAL` vs `FLOAT`, `CHAR` vs `VARCHAR` vs `TEXT`, `DATETIME` vs `TIMESTAMP`, UUIDs)**

**🟦 Polished answer:**

**Rule:** choose the **smallest type that safely fits** the data. Smaller types give smaller indexes, more rows per page and faster scans.

**🔹 Numbers**

- `TINYINT` (1 byte), `SMALLINT` (2), `INT` (4, up to about 2.1 billion signed, 4.29 billion `UNSIGNED`), `BIGINT` (8).
- **Money → `DECIMAL(p, s)`**, never `FLOAT`/`DOUBLE` (binary rounding errors: `0.1 + 0.2 <> 0.3`).
- Booleans → `TINYINT(1)` / `BOOLEAN`.

**🔹 Strings**

- `CHAR(n)`: fixed length, padded (good for fixed codes such as country code).
- `VARCHAR(n)`: variable length plus a 1 to 2 byte length prefix.
- `TEXT` / `BLOB`: large values, stored off-page, **cannot have a default** in older versions, and are limited in indexing (need a prefix).
- Use **`utf8mb4`** (real UTF-8 including emoji), not `utf8` (alias for 3-byte `utf8mb3`).

**🔹 Dates**

| | `DATETIME` | `TIMESTAMP` |
|---|---|---|
| Range | 1000 to 9999 | **1970 to 2038** |
| Time zone | Stored as-is | Stored in **UTC**, converted to the session time zone |
| Size | 5 to 8 bytes | 4 to 7 bytes |

**🔹 Others:** `ENUM` for a small fixed set (stored as a small int), `JSON` for semi-structured data, **UUID** as `BINARY(16)` (not `CHAR(36)`), and preferably **time-ordered** UUIDs (v7 or `UUID_TO_BIN(UUID(), 1)`) to avoid random-insert fragmentation of the clustered index.

```sql
CREATE TABLE payments (
  payment_id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  amount     DECIMAL(12,2) NOT NULL,
  currency   CHAR(3)       NOT NULL,
  created_at TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**🟩 TL;DR:** Smallest fitting type; `DECIMAL` for money; `VARCHAR` over `CHAR` unless fixed length; `utf8mb4`; `TIMESTAMP` (UTC, to 2038) vs `DATETIME` (wide range); UUID → `BINARY(16)` and time-ordered.

**🟨 Key mappings:**

- Money → `DECIMAL`
- Text → `VARCHAR` / `utf8mb4`
- Fixed code → `CHAR(n)`
- 2038 problem → `TIMESTAMP`; use `DATETIME` for far dates
- UUID → `BINARY(16)`

---

### **🟡 Q38: What is SQL injection and how do you prevent it? Explain prepared statements.**

**🟦 Polished answer:**

**SQL injection** happens when **untrusted input is concatenated into SQL text**, so the attacker's input changes the query's structure.

```sql
-- Vulnerable pattern: "SELECT * FROM customers WHERE email = '" + input + "'"
-- Input:  ' OR '1'='1
-- Result: SELECT * FROM customers WHERE email = '' OR '1'='1'      -- returns everything
-- Worse:  '; DROP TABLE customers; --   (if multi-statements are enabled)
```

**🔹 Prevention (defense in depth)**

1. **Prepared statements / parameterized queries**: SQL and data are sent **separately**, so data can never be parsed as SQL.
2. **Least privilege**: the app's DB user has only the grants it needs (no `DROP`, no `FILE`).
3. **Validate input** (type, length, allow-lists) and **allow-list identifiers** (table or column names and `ORDER BY` columns cannot be parameters).
4. Do not build SQL dynamically inside stored procedures with string concatenation (use `PREPARE` there too).
5. Hide DB error messages from users; use an ORM or query builder correctly.

```sql
-- Server-side prepared statement in MySQL
PREPARE stmt FROM 'SELECT customer_id, name FROM customers WHERE email = ?';
SET @e = 'ravi@x.com';
EXECUTE stmt USING @e;
DEALLOCATE PREPARE stmt;
```

```python
# Application code (Python, mysql-connector): the %s placeholder is parameterized
cur.execute("SELECT customer_id, name FROM customers WHERE email = %s", (email,))
```

**🔹 Bonus:** prepared statements are also **faster for repeated queries** (parsed once, executed many times).

⚠️ Manual escaping (`addslashes`) is **not** a reliable defense. Use parameters.

**🟩 TL;DR:** Never concatenate user input into SQL. Use **prepared statements**, least-privilege DB accounts, and allow-lists for identifiers.

**🟨 Key mappings:**

- Injection → input treated as SQL code
- Fix → parameterized queries (`?` / `%s`)
- Identifiers → cannot be parameters; allow-list them
- Least privilege → minimal `GRANT`s

---

### **🟡 Q39: What is the difference between `COUNT(*)`, `COUNT(1)`, `COUNT(column)` and `COUNT(DISTINCT column)`?**

**🟦 Polished answer:**

- **`COUNT(*)`**: counts **all rows**, including those with `NULL`s.
- **`COUNT(1)`** (or `COUNT(any_constant)`): same result as `COUNT(*)` and the **same performance**. The optimizer treats them identically.
- **`COUNT(column)`**: counts rows where `column` is **not `NULL`**.
- **`COUNT(DISTINCT column)`**: counts **unique non-`NULL`** values.

```sql
SELECT COUNT(*)                  AS all_rows,         -- 7
       COUNT(1)                  AS also_all_rows,    -- 7
       COUNT(dept_id)            AS rows_with_dept,   -- 6 (Gita has NULL)
       COUNT(DISTINCT dept_id)   AS distinct_depts    -- 3
FROM employees;

-- Count rows meeting a condition
SELECT COUNT(*) FROM employees WHERE salary > 100000;
SELECT SUM(salary > 100000) AS high_earners FROM employees;   -- MySQL boolean-as-int trick
```

**🔹 Performance notes**

- InnoDB has **no stored row count**, so `COUNT(*)` without `WHERE` scans the **smallest secondary index** (or the clustered index). It is slow on huge tables.
- Alternatives for big tables: a maintained **counter table**, a cached value, or approximate `information_schema.tables.table_rows` (only an estimate).
- `COUNT(DISTINCT ...)` is expensive (needs a temp structure). Use it deliberately.

**🟩 TL;DR:** `COUNT(*)` = `COUNT(1)` = all rows. `COUNT(col)` skips `NULL`s. `COUNT(DISTINCT col)` = unique non-`NULL` values. InnoDB must scan to count.

**🟨 Key mappings:**

- `COUNT(*)` / `COUNT(1)` → all rows (same speed)
- `COUNT(col)` → non-`NULL` only
- `COUNT(DISTINCT col)` → unique non-`NULL`
- InnoDB big tables → use counters or estimates

---

### **🟡 Q40: Explain `GROUP BY ... WITH ROLLUP` (subtotals/grand totals) and the `ONLY_FULL_GROUP_BY` SQL mode.**

**🟦 Polished answer:**

**🔹 `WITH ROLLUP`** adds **subtotal and grand-total rows** to a grouped result. Rolled-up values appear as `NULL`; the **`GROUPING()`** function (MySQL 8.0) tells a rollup `NULL` apart from a genuine `NULL`.

```sql
SELECT IF(GROUPING(d.dept_name), 'ALL DEPTS', COALESCE(d.dept_name, 'No Dept')) AS dept,
       COUNT(*)      AS headcount,
       SUM(e.salary) AS total_salary
FROM employees e
LEFT JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_name WITH ROLLUP;
```

With two grouping columns (for example `category, product`), you also get a subtotal per category, then a grand total.

**🔹 `ONLY_FULL_GROUP_BY` (default ON since 5.7)**

Every selected non-aggregated column must be in `GROUP BY` or be **functionally dependent** on it (for example grouping by the PK allows selecting other columns of that table).

```sql
-- ❌ Error 1055 under ONLY_FULL_GROUP_BY
SELECT dept_id, emp_name, MAX(salary) FROM employees GROUP BY dept_id;

-- ✅ Fixes
SELECT dept_id, ANY_VALUE(emp_name), MAX(salary) FROM employees GROUP BY dept_id;  -- arbitrary row
-- or use a window function / join to get the real "highest earner" (see Q10)
```

⚠️ Do **not** turn off `ONLY_FULL_GROUP_BY` to "fix" such errors; it hides logic bugs because MySQL would return an arbitrary row's value.

**🟩 TL;DR:** `WITH ROLLUP` adds subtotals and a grand total (use `GROUPING()` to label them). `ONLY_FULL_GROUP_BY` forbids ambiguous non-grouped columns; fix the query instead of disabling the mode.

**🟨 Key mappings:**

- `WITH ROLLUP` → subtotals and grand total
- `GROUPING(col)` → 1 on rollup rows
- `ONLY_FULL_GROUP_BY` → no ambiguous columns
- `ANY_VALUE()` → explicit "I don't care which"

---

### **🟡 Q41: How do you do an "upsert" in MySQL? Compare `INSERT ... ON DUPLICATE KEY UPDATE`, `REPLACE` and `INSERT IGNORE`.**

**🟦 Polished answer:**

An **upsert** inserts a row, or updates it if it already exists (detected through a `PRIMARY KEY` or `UNIQUE` index).

```sql
CREATE TABLE page_stats (
  page_id    INT,
  stat_date  DATE,
  views      INT NOT NULL DEFAULT 0,
  PRIMARY KEY (page_id, stat_date)
);

-- ✅ Preferred: atomic upsert (row-alias syntax, MySQL 8.0.19+)
INSERT INTO page_stats (page_id, stat_date, views)
VALUES (1, CURDATE(), 1) AS new
ON DUPLICATE KEY UPDATE views = page_stats.views + new.views;

-- Older syntax (VALUES() is deprecated since 8.0.20)
INSERT INTO page_stats (page_id, stat_date, views) VALUES (1, CURDATE(), 1)
ON DUPLICATE KEY UPDATE views = views + VALUES(views);
```

| Statement | Behavior on conflict | Gotchas |
|---|---|---|
| **`INSERT ... ON DUPLICATE KEY UPDATE`** | Updates the existing row in place | Best choice. Affected rows: 1 = insert, 2 = update. With several unique keys it may match a different row than expected |
| **`REPLACE INTO`** | **Deletes** the old row, then **inserts** a new one | New `AUTO_INCREMENT`, fires `DELETE` triggers, cascades FK deletes, loses columns you did not specify |
| **`INSERT IGNORE`** | Silently **skips** the row | Also downgrades **other errors** (type conversion, truncation) to warnings |

💡 Upserts are the cleanest way to get **idempotent writes**, which are needed for safe retries and counters (`views = views + 1` is atomic).

**🟩 TL;DR:** Use `INSERT ... ON DUPLICATE KEY UPDATE`. `REPLACE` = delete + insert (dangerous side effects). `INSERT IGNORE` = skip silently (also hides other errors).

**🟨 Key mappings:**

- Upsert → `INSERT ... ON DUPLICATE KEY UPDATE`
- Conflict detection → PK or `UNIQUE` index
- `REPLACE` → delete + insert
- `INSERT IGNORE` → skip, may hide errors
- Atomic counter → `col = col + 1`

---

### **🟡 Q42: How do you `UPDATE` or `DELETE` using a `JOIN`? What safety practices apply to bulk changes?**

**🟦 Polished answer:**

MySQL supports multi-table `UPDATE` / `DELETE` with join syntax.

```sql
-- Give a 10% raise to everyone in the Sales department
UPDATE employees e
JOIN departments d ON d.dept_id = e.dept_id
SET e.salary = e.salary * 1.10
WHERE d.dept_name = 'Sales';

-- Delete cancelled orders of customers from Delhi
DELETE o
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE c.city = 'Delhi' AND o.status = 'CANCELLED';

-- Update from an aggregate (derived table)
UPDATE customers c
JOIN (SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id) t
  ON t.customer_id = c.customer_id
SET c.name = CONCAT(c.name, ' (VIP)')
WHERE t.total > 50000;
```

**🔹 Safety checklist for bulk changes**

1. **Write the `SELECT` first** with the same `JOIN`/`WHERE`, and check the row count.
2. Wrap in a **transaction**: `START TRANSACTION; ... check ...; COMMIT / ROLLBACK`.
3. Use `sql_safe_updates` in client sessions to block `UPDATE`/`DELETE` without a key-based `WHERE`/`LIMIT`.
4. For millions of rows, **batch** the work (`LIMIT 1000` in a loop) to avoid long locks, huge undo logs and replication lag.
5. Take a **backup / copy** of affected rows first.

```sql
-- Batched delete loop (run repeatedly until ROW_COUNT() = 0)
DELETE FROM orders WHERE status = 'CANCELLED' AND order_date < '2025-01-01' LIMIT 5000;
```

⚠️ A multi-table `UPDATE` with `ORDER BY` / `LIMIT` is **not allowed**; those work only for single-table updates.

**🟩 TL;DR:** `UPDATE a JOIN b ON ... SET a.col = ... WHERE ...` and `DELETE a FROM a JOIN b ...`. Preview with `SELECT`, use transactions, and batch large changes.

**🟨 Key mappings:**

- Update with join → `UPDATE a JOIN b ... SET`
- Delete with join → `DELETE a FROM a JOIN b ...`
- Safety → `SELECT` first + transaction + `sql_safe_updates`
- Big changes → batch with `LIMIT`

---

### **🟡 Q43: Relational division: find customers who bought **all** products of a category.**

**🟦 Polished answer:**

"Who did X for **every** Y?" is **relational division**. The standard trick: **count the distinct Y each candidate has and compare with the total number of Y**.

```sql
-- Customers who bought ALL Electronics products (non-cancelled orders)
SELECT o.customer_id
FROM orders o
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products    p  ON p.product_id  = oi.product_id
WHERE p.category = 'Electronics'
  AND o.status <> 'CANCELLED'
GROUP BY o.customer_id
HAVING COUNT(DISTINCT p.product_id) = (SELECT COUNT(*)
                                       FROM products
                                       WHERE category = 'Electronics');
```

With the seed data this returns **customer 1** (bought the Laptop and the Phone).

**🔹 Alternative: double `NOT EXISTS`** ("there is no product that this customer did not buy")

```sql
SELECT c.customer_id
FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM products p
  WHERE p.category = 'Electronics'
    AND NOT EXISTS (
      SELECT 1
      FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
      WHERE o.customer_id = c.customer_id
        AND oi.product_id = p.product_id
        AND o.status <> 'CANCELLED'
    )
);
```

⚠️ Use `COUNT(DISTINCT ...)`. Without `DISTINCT`, buying the same product twice would falsely satisfy the count. The counting method also assumes the "all items" set is non-empty.

**🟩 TL;DR:** `GROUP BY candidate HAVING COUNT(DISTINCT item) = (SELECT COUNT(*) FROM required_items)`. Alternative: double `NOT EXISTS`.

**🟨 Key mappings:**

- "for all" → relational division
- Counting method → `COUNT(DISTINCT) = total required`
- Logical method → `NOT EXISTS ... NOT EXISTS`
- Always → `DISTINCT` in the count

---

### **🟡 Q44: How do you design a relational schema (for example an e-commerce system)? Explain 1:1, 1:N and M:N relationships and key design decisions.**

**🟦 Polished answer:**

**🔹 Design steps:** (1) list entities and use cases, (2) define attributes and **keys**, (3) define **relationships** and cardinality, (4) normalize to 3NF, (5) add **constraints and indexes** from the query patterns, (6) consider growth (partitioning, archiving).

**🔹 Relationship patterns**

- **1:1** (user to profile): FK with `UNIQUE` on the child, or share the PK.
- **1:N** (customer to orders): FK on the **"many"** side.
- **M:N** (products to tags, students to courses): a **junction (bridge) table** with a composite PK.

```sql
-- 1:N (already in our schema): orders.customer_id → customers
-- M:N: products <-> tags via a junction table
CREATE TABLE tags (
  tag_id   INT PRIMARY KEY AUTO_INCREMENT,
  tag_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE product_tags (
  product_id INT NOT NULL,
  tag_id     INT NOT NULL,
  PRIMARY KEY (product_id, tag_id),
  FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE,
  FOREIGN KEY (tag_id)     REFERENCES tags(tag_id)         ON DELETE CASCADE,
  INDEX idx_tag_product (tag_id, product_id)            -- reverse lookup
);

-- Payments: 1 order → many payment attempts
CREATE TABLE payments (
  payment_id  BIGINT PRIMARY KEY AUTO_INCREMENT,
  order_id    INT NOT NULL,
  amount      DECIMAL(12,2) NOT NULL,
  method      ENUM('CARD','UPI','COD') NOT NULL,
  paid_at     DATETIME NULL,
  idempotency_key VARCHAR(64) NOT NULL UNIQUE,         -- safe retries
  FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

**🔹 Key design decisions**

- **Snapshot prices** in `order_items.unit_price` (do not read the live product price for history). This is deliberate denormalization.
- Use **surrogate keys** for tables and **unique constraints** on natural keys (email).
- Store money as `DECIMAL`, use `created_at` / `updated_at`, and consider **soft deletes** (`deleted_at`).
- Keep **order status history** in a separate table for auditing.
- Index foreign keys and common filters (for example `orders(customer_id, order_date)`).

**🟩 TL;DR:** FK on the many side for 1:N, junction table with composite PK for M:N. Normalize, snapshot historical values (prices), add constraints and indexes driven by queries.

**🟨 Key mappings:**

- 1:N → FK in the child table
- M:N → junction table, composite PK
- 1:1 → FK + `UNIQUE`
- History → snapshot values at purchase time
- Idempotency → unique key on request id

---

### **🟡 Q45: SQL vs NoSQL: when do you choose each? Explain the CAP theorem and BASE.**

**🟦 Polished answer:**

| | **SQL (relational)** | **NoSQL** |
|---|---|---|
| Model | Tables, rows, fixed schema | Document, key-value, wide-column, graph |
| Consistency | Strong (ACID) | Often eventual (tunable) |
| Joins | Rich, native | Limited / modeled by denormalization |
| Scaling | Vertical first; read replicas; sharding is harder | Designed for **horizontal** scaling |
| Best for | Transactions, complex queries, integrity (banking, orders, inventory) | Huge scale, flexible schema, high write throughput, caching (feeds, sessions, IoT, catalogs) |
| Examples | MySQL, PostgreSQL | MongoDB, Cassandra, Redis, DynamoDB, Neo4j |

**🔹 CAP theorem:** in a **distributed** system, when a **Partition** happens you must choose between **Consistency** (every read sees the latest write) and **Availability** (every request gets a response). You cannot have all three at once. So the real choice is **CP vs AP** during partitions.

- **CP**: refuse/wait to stay consistent (for example HBase, MongoDB in default config, etcd).
- **AP**: stay available, possibly stale (for example Cassandra, DynamoDB default).

**🔹 BASE** (the NoSQL counterpart of ACID): **B**asically **A**vailable, **S**oft state, **E**ventually consistent.

**🔹 Practical answer:** many systems are **polyglot**: MySQL as the source of truth, Redis for caching, Elasticsearch for search, a column store for analytics. Choose based on **access patterns, consistency needs and scale**, not on fashion. Note that modern relational databases also scale far (replicas, partitioning, sharding) and support `JSON`.

**🟩 TL;DR:** SQL = strong consistency, joins, transactions. NoSQL = horizontal scale and flexible schema, often eventual consistency. CAP: during a partition choose consistency (CP) or availability (AP).

**🟨 Key mappings:**

- SQL → ACID, joins, fixed schema
- NoSQL → BASE, scale-out, flexible schema
- CAP → pick C or A when a partition (P) occurs
- Polyglot persistence → right store per workload

---

### **🟡 Q46: Which date and string functions are most useful in MySQL interviews? Show typical date-range and text-manipulation queries.**

**🟦 Polished answer:**

**🔹 Date / time**

```sql
SELECT NOW(), CURDATE(), CURTIME();                         -- current date/time
SELECT DATE_ADD('2026-01-31', INTERVAL 1 MONTH);            -- 2026-02-28 (clamped)
SELECT DATEDIFF('2026-03-01', '2026-01-01');                -- 59 days
SELECT TIMESTAMPDIFF(YEAR, '1995-06-10', CURDATE()) AS age;
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s'), STR_TO_DATE('15-12-2026', '%d-%m-%Y');
SELECT EXTRACT(YEAR_MONTH FROM '2026-03-20'), YEAR(d), MONTH(d), DAYNAME(d), WEEK(d);
SELECT LAST_DAY('2026-02-10');                              -- 2026-02-28
SELECT DATE_FORMAT(CURDATE(), '%Y-%m-01') AS first_of_month;
```

**Safe date range pattern (sargable, covers the whole last day):**

```sql
-- Orders in February 2026
SELECT * FROM orders
WHERE order_date >= '2026-02-01' AND order_date < '2026-03-01';

-- Last 30 days
SELECT * FROM orders WHERE order_date >= CURDATE() - INTERVAL 30 DAY;
```

**🔹 Strings**

```sql
SELECT CONCAT(name, ' <', email, '>'), CONCAT_WS('-', 'a', NULL, 'c');   -- 'a-c' (skips NULL)
SELECT UPPER(name), LOWER(name), TRIM(name), LENGTH(name), CHAR_LENGTH(name);
SELECT SUBSTRING(email, 1, LOCATE('@', email) - 1) AS username;
SELECT SUBSTRING_INDEX(email, '@', -1) AS domain;                         -- text after the last '@'
SELECT REPLACE(name, 'a', '*'), LPAD(order_id, 6, '0'), REVERSE(name);
SELECT * FROM customers WHERE name REGEXP '^[A-K]';
```

⚠️ `LENGTH()` counts **bytes**; `CHAR_LENGTH()` counts **characters** (differs for multi-byte `utf8mb4` text). `BETWEEN` on `DATETIME` with a date upper bound misses most of the last day; use `< next day`.

**🟩 TL;DR:** Know `DATE_ADD`, `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_FORMAT`, `STR_TO_DATE`, `LAST_DAY`; `CONCAT(_WS)`, `SUBSTRING(_INDEX)`, `LOCATE`, `TRIM`, `REPLACE`. Use half-open ranges (`>= start AND < next_start`) for dates.

**🟨 Key mappings:**

- Date arithmetic → `DATE_ADD` / `INTERVAL`
- Difference → `DATEDIFF` (days), `TIMESTAMPDIFF` (any unit)
- Parse / format → `STR_TO_DATE` / `DATE_FORMAT`
- Split strings → `SUBSTRING_INDEX`
- Date ranges → `>= start AND < next_start`
- Bytes vs chars → `LENGTH` vs `CHAR_LENGTH`

---

### **🟡 Q47: How do you write conditional `UPDATE`s with `CASE`, and why does `SET a = b, b = a` not swap two columns in MySQL?**

**🟦 Polished answer:**

**🔹 Conditional update in one pass** (swap values: classic "swap gender" question, LeetCode 627)

```sql
CREATE TABLE people (id INT PRIMARY KEY, name VARCHAR(50), sex CHAR(1), salary INT);
INSERT INTO people VALUES (1,'A','m',2500),(2,'B','f',1500),(3,'C','m',5500),(4,'D','f',500);

UPDATE people
SET sex = CASE sex WHEN 'm' THEN 'f' ELSE 'm' END;          -- one statement, no temp table

-- Tiered raise in a single pass
UPDATE employees
SET salary = CASE
               WHEN salary < 70000  THEN salary * 1.15
               WHEN salary < 120000 THEN salary * 1.08
               ELSE salary * 1.03
             END;
```

**🔹 Why `SET a = b, b = a` fails to swap**

MySQL evaluates **single-table `UPDATE` assignments left to right**, using already-updated values (the standard says "all at once"). So `a = b` runs first, then `b = a` copies the *new* `a` (which is the old `b`). Both columns end up with the old `b`.

```sql
-- Does NOT swap in MySQL
UPDATE t SET a = b, b = a;

-- Correct swap: read old values from a materialized snapshot
-- (DISTINCT stops MySQL from merging the derived table into the UPDATE, which would raise error 1093)
UPDATE t
JOIN (SELECT DISTINCT id, a AS old_a, b AS old_b FROM t) s ON s.id = t.id
SET t.a = s.old_b, t.b = s.old_a;
```

**🔹 Extras:** `UPDATE ... ORDER BY ... LIMIT n` (single-table only), and `UPDATE ... SET col = COALESCE(new_value, col)` to update only when a new value is supplied.

⚠️ Always make sure your `CASE` has an `ELSE`; otherwise unmatched rows are set to `NULL`.

**🟩 TL;DR:** Use `SET col = CASE ... END` for conditional updates in one statement. In MySQL, `SET a = b, b = a` doesn't swap because assignments are evaluated left to right; swap through a joined snapshot.

**🟨 Key mappings:**

- Conditional update → `SET col = CASE ... ELSE col END`
- Missing `ELSE` → sets `NULL`
- MySQL assignment order → left to right
- Swap columns → join to a derived snapshot

---

### **🟡 Q48: CTE vs derived table vs temporary table vs view: how do they differ and when do you use each?**

**🟦 Polished answer:**

| Construct | Lifetime | Stored? | Indexable | Reusable in same query | Typical use |
|---|---|---|---|---|---|
| **Derived table** (`FROM (SELECT ...) t`) | One statement | No (may be merged) | No | ❌ Written again if needed twice | One-off inline step |
| **CTE** (`WITH x AS (...)`) | One statement | No (may be materialized) | No | ✅ Reference several times; **recursion** | Readability, multi-step logic, hierarchies |
| **View** | Permanent definition | Query only (no data) | Uses base table indexes | ✅ Across queries | Reusable logic, security (column/row exposure) |
| **Temporary table** | Session / connection | ✅ Real data | ✅ Yes | ✅ Across many statements | Large intermediate results, repeated reuse, add indexes |

```sql
-- Temp table: materialize once, index it, reuse many times
CREATE TEMPORARY TABLE tmp_cust_totals AS
SELECT customer_id, SUM(amount) AS total
FROM orders
GROUP BY customer_id;

ALTER TABLE tmp_cust_totals ADD PRIMARY KEY (customer_id);

SELECT c.name, t.total FROM customers c JOIN tmp_cust_totals t USING (customer_id);
```

**🔹 Practical rules**

- Prefer a **CTE** for readability; do not expect it to be faster.
- MySQL may **merge** a derived table or CTE into the outer query, or **materialize** it (a temp table) when it has `GROUP BY`, `DISTINCT`, `LIMIT` or window functions.
- A **CTE referenced more than once** is typically materialized once (can be an advantage).
- Use a **temporary table** when the intermediate result is large and reused, or needs an index. Temp tables are **private to the session** and dropped on disconnect.

**🟩 TL;DR:** Derived table = inline, one-off. CTE = named and readable (and recursive). View = saved query. Temp table = real, indexable, session-scoped storage for heavy intermediate results.

**🟨 Key mappings:**

- Derived table → inline subquery in `FROM`
- CTE → `WITH`, recursion supported
- View → permanent saved `SELECT`
- Temp table → session-scoped, indexable
- Merge vs materialize → optimizer's choice

---

### **🟡 Q49: How do you find the department(s) with the highest average salary (handling ties), and departments with no employees?**

**🟦 Polished answer:**

This is an **aggregate-of-aggregates** problem: first compute the average per department, then pick the maximum of those averages.

```sql
-- Option 1: HAVING + scalar subquery (returns all tied departments)
SELECT d.dept_name, AVG(e.salary) AS avg_salary
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name
HAVING AVG(e.salary) = (
  SELECT MAX(avg_sal)
  FROM (SELECT AVG(salary) AS avg_sal FROM employees WHERE dept_id IS NOT NULL GROUP BY dept_id) x
);

-- Option 2: window function (clean and tie-safe with RANK)
WITH dept_avg AS (
  SELECT d.dept_name, AVG(e.salary) AS avg_salary
  FROM employees e JOIN departments d ON d.dept_id = e.dept_id
  GROUP BY d.dept_id, d.dept_name
)
SELECT dept_name, avg_salary
FROM (SELECT *, RANK() OVER (ORDER BY avg_salary DESC) AS rnk FROM dept_avg) r
WHERE rnk = 1;

-- Option 3: simple, ties not handled (picks one)
SELECT d.dept_name, AVG(e.salary) AS avg_salary
FROM employees e JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name
ORDER BY avg_salary DESC
LIMIT 1;
```

**🔹 Departments with no employees** (anti-join)

```sql
SELECT d.dept_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;           -- 'Finance' in the seed data
```

⚠️ `ORDER BY ... LIMIT 1` silently drops ties. If the question says "department(s)", use `RANK` or the `HAVING = MAX` pattern.

**🟩 TL;DR:** Compute per-group aggregates in a CTE/subquery, then take the max with `RANK() = 1` (or `HAVING AVG = (SELECT MAX(...))`). Empty departments → `LEFT JOIN ... WHERE e.emp_id IS NULL`.

**🟨 Key mappings:**

- Aggregate of aggregates → CTE or nested subquery
- Ties → `RANK()` / `HAVING = MAX`
- `LIMIT 1` → loses ties
- No children → `LEFT JOIN ... IS NULL`

---

### **🟡 Q50: How do you calculate each group's percentage of the total (share of revenue) and a cumulative percentage (Pareto)?**

**🟦 Polished answer:**

Combine a **group aggregate** with a **window aggregate over the whole result** (`SUM(SUM(x)) OVER ()`), because window functions are evaluated **after** `GROUP BY`.

```sql
-- Revenue share per product category
SELECT p.category,
       SUM(oi.quantity * oi.unit_price)                                         AS revenue,
       ROUND(100 * SUM(oi.quantity * oi.unit_price)
                 / SUM(SUM(oi.quantity * oi.unit_price)) OVER (), 2)            AS pct_of_total
FROM order_items oi
JOIN orders   o ON o.order_id   = oi.order_id AND o.status <> 'CANCELLED'
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC;

-- Cumulative percentage (Pareto / 80-20 analysis)
WITH cat AS (
  SELECT p.category, SUM(oi.quantity * oi.unit_price) AS revenue
  FROM order_items oi
  JOIN orders o   ON o.order_id = oi.order_id AND o.status <> 'CANCELLED'
  JOIN products p ON p.product_id = oi.product_id
  GROUP BY p.category
)
SELECT category, revenue,
       ROUND(100 * SUM(revenue) OVER (ORDER BY revenue DESC
                                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
                 / SUM(revenue) OVER (), 2) AS cumulative_pct
FROM cat
ORDER BY revenue DESC;
```

**🔹 Variants**

- Share **within a group**: `SUM(x) OVER (PARTITION BY group_col)` as the denominator.
- Without windows: a scalar subquery `(SELECT SUM(...) FROM ...)` as the denominator (needs the same filters repeated).

⚠️ Multiply by `100.0` (or `100`, since `DECIMAL` is exact) *before* dividing, and use `NULLIF` on the denominator if it can be zero. Integer-only expressions may lose precision depending on column types.

**🟩 TL;DR:** `100 * SUM(x) / SUM(SUM(x)) OVER ()` gives each group's share. Add `SUM(x) OVER (ORDER BY x DESC ROWS UNBOUNDED PRECEDING)` for a cumulative percentage.

**🟨 Key mappings:**

- Share of total → `SUM(x) / SUM(SUM(x)) OVER ()`
- Share within a group → window with `PARTITION BY`
- Cumulative % → running `SUM() OVER` / total
- Windows run after `GROUP BY` → can wrap aggregates

---

# 🟢 **TOP 100 (CONTINUATION): Q51 to Q100**

---

### **🟢 Q51: What are index cardinality, selectivity and statistics? How does the MySQL optimizer choose an index? (histograms, `ANALYZE TABLE`, invisible indexes)**

**🟦 Polished answer:**

- **Cardinality**: the number of **distinct values** in an indexed column.
- **Selectivity**: `distinct values / total rows`. Close to 1 = highly selective (good index, for example email); close to 0 = poor (for example gender).
- MySQL's optimizer is **cost-based**: it estimates the cost of each plan from **table and index statistics** (sampled pages) and picks the cheapest. If a predicate matches a large share of the table (roughly 20 to 30 percent or more), a **full scan beats an index** because random lookups are expensive.

```sql
SHOW INDEX FROM employees;                         -- Cardinality is an estimate
ANALYZE TABLE employees;                           -- refresh statistics after big data changes

-- 8.0: histograms for NON-indexed columns (helps row-count estimates for filters/joins)
ANALYZE TABLE employees UPDATE HISTOGRAM ON salary WITH 32 BUCKETS;

-- Test whether an index is needed before dropping it (safe, reversible)
ALTER TABLE employees ALTER INDEX idx_emp INVISIBLE;
ALTER TABLE employees ALTER INDEX idx_emp VISIBLE;
```

**🔹 Practical points**

- **Stale statistics** are a common cause of a bad plan. Run `ANALYZE TABLE` after bulk loads.
- A composite index's **leading column** should usually be the more selective equality column.
- **Invisible indexes** (8.0) let you check the impact of dropping an index without actually losing it.
- Histograms do **not** make queries use an index; they only improve estimates.

**🟩 TL;DR:** Selectivity = distinct / total. The cost-based optimizer uses statistics; stale stats give bad plans (`ANALYZE TABLE`). Low-selectivity indexes are often skipped. Use invisible indexes to test removal safely.

**🟨 Key mappings:**

- Cardinality → distinct values
- Selectivity → cardinality / row count
- Stale stats → `ANALYZE TABLE`
- Histogram → better estimates for non-indexed columns
- Invisible index → test impact of dropping

---

### **🟢 Q52: How does text search work in MySQL? Compare `LIKE`, `REGEXP` and `FULLTEXT` (`MATCH ... AGAINST`).**

**🟦 Polished answer:**

| Method | Index usable? | Notes |
|---|---|---|
| `LIKE 'abc%'` | ✅ Prefix match uses a B-tree index | Fast |
| `LIKE '%abc%'` | ❌ Full scan | Leading wildcard |
| `REGEXP` | ❌ | Powerful but slow, scans rows |
| **`FULLTEXT`** | ✅ Inverted index | Word-based search with relevance ranking |

```sql
CREATE FULLTEXT INDEX ft_products ON products (product_name, category);

-- Natural language mode (ranked by relevance)
SELECT product_name, MATCH(product_name, category) AGAINST ('laptop electronics') AS score
FROM products
WHERE MATCH(product_name, category) AGAINST ('laptop electronics' IN NATURAL LANGUAGE MODE)
ORDER BY score DESC;

-- Boolean mode: + must have, - must not have, * wildcard, "exact phrase"
SELECT * FROM products
WHERE MATCH(product_name) AGAINST ('+desk -chair' IN BOOLEAN MODE);
```

**🔹 Limitations**

- Minimum word length (`innodb_ft_min_token_size`, default 3) and a **stopword list** ignore short/common words.
- No typo tolerance, limited language analysis, and relevance tuning is basic.
- For serious search (fuzzy matching, facets, autocomplete) use **Elasticsearch / OpenSearch** and keep MySQL as the source of truth.

**🟩 TL;DR:** `LIKE 'x%'` can use an index; `LIKE '%x%'` and `REGEXP` cannot. Use `FULLTEXT` + `MATCH ... AGAINST` for word search, and a search engine for advanced needs.

**🟨 Key mappings:**

- Prefix `LIKE` → index OK
- Leading `%` → full scan
- `FULLTEXT` → inverted index, relevance scoring
- Boolean mode → `+ - * "..."`
- Advanced search → Elasticsearch

---

### **🟢 Q53: How do you find and diagnose slow queries in production MySQL? (slow query log, `performance_schema`, `sys` schema)**

**🟦 Polished answer:**

**🔹 Slow query log**

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;                    -- seconds
SET GLOBAL log_queries_not_using_indexes = 'ON';   -- noisy; use temporarily
```

Analyze it with `mysqldumpslow` or **`pt-query-digest`** (Percona Toolkit): it groups similar queries and ranks by total time.

**🔹 `performance_schema` / `sys` schema** (no log parsing needed)

```sql
-- Top statements by total latency
SELECT DIGEST_TEXT, COUNT_STAR, ROUND(SUM_TIMER_WAIT/1e12, 2) AS total_sec,
       ROUND(AVG_TIMER_WAIT/1e9, 2) AS avg_ms, SUM_ROWS_EXAMINED, SUM_ROWS_SENT
FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;

SELECT * FROM sys.statements_with_full_table_scans LIMIT 10;
SELECT * FROM sys.schema_unused_indexes;           -- candidates to drop
SHOW FULL PROCESSLIST;                             -- what is running now
```

**🔹 Diagnosis workflow**

1. Rank by **total time** (frequency × duration), not just the slowest single query.
2. Compare **rows examined vs rows sent**; a large gap signals a missing index.
3. `EXPLAIN` / `EXPLAIN ANALYZE` the top offenders and fix.
4. Check locks: `sys.innodb_lock_waits`, `SHOW ENGINE INNODB STATUS`.
5. Check system resources (CPU, I/O, buffer pool hit ratio, connections).

**🟩 TL;DR:** Enable the slow query log or use `performance_schema` digests, rank by total time, compare rows examined to rows sent, then `EXPLAIN` and fix indexes or query shape.

**🟨 Key mappings:**

- `long_query_time` → slow threshold
- `pt-query-digest` → log analyzer
- `events_statements_summary_by_digest` → top queries
- Rows examined ≫ rows sent → missing or poor index
- `sys.schema_unused_indexes` → cleanup candidates

---

### **🟢 Q54: Explain foreign key actions (`CASCADE`, `SET NULL`, `RESTRICT`, `NO ACTION`) and the performance/operational trade-offs of foreign keys.**

**🟦 Polished answer:**

When a parent row is deleted or updated, the FK action decides what happens to child rows.

| Action | Behavior |
|---|---|
| `RESTRICT` / `NO ACTION` (default) | Reject the parent change if children exist |
| `CASCADE` | Delete / update the children automatically |
| `SET NULL` | Set the child FK to `NULL` (column must be nullable) |
| `SET DEFAULT` | Parsed but **not supported by InnoDB** |

```sql
CREATE TABLE order_notes (
  note_id  INT PRIMARY KEY AUTO_INCREMENT,
  order_id INT NOT NULL,
  note     VARCHAR(255),
  CONSTRAINT fk_note_order FOREIGN KEY (order_id) REFERENCES orders(order_id)
    ON DELETE CASCADE ON UPDATE RESTRICT
);
```

**🔹 Trade-offs**

- ✅ Guarantee integrity in the DB, document relationships, prevent orphans.
- ❌ Each write checks the parent (extra lookups and locks), a risk of **lock contention**, and `CASCADE` can delete a huge number of rows in one transaction.
- ❌ InnoDB cascaded actions **do not fire triggers**.
- ❌ Not supported on **partitioned tables**, and hard to use in **sharded** systems (cross-shard references), so some large companies enforce integrity in application code.
- Child FK columns need an **index** (MySQL creates one automatically if missing).
- `SET foreign_key_checks = 0` speeds up bulk loads but can leave orphans, so re-verify afterwards.

**🟩 TL;DR:** `RESTRICT` blocks, `CASCADE` propagates, `SET NULL` detaches. FKs give integrity at the cost of write overhead and sharding/partitioning limits.

**🟨 Key mappings:**

- Default → `RESTRICT` / `NO ACTION`
- `CASCADE` → child follows parent
- `SET NULL` → needs a nullable column
- Cost → extra checks and locks
- Limits → partitioning, sharding

---

### **🟢 Q55: How does `AUTO_INCREMENT` behave (gaps, resets, overflow)? What are the alternatives for distributed ID generation (UUID, Snowflake)?**

**🟦 Polished answer:**

**🔹 `AUTO_INCREMENT` behavior**

- **Gaps are normal**: rolled-back transactions, failed inserts, `INSERT ... ON DUPLICATE` and bulk inserts (`innodb_autoinc_lock_mode = 2`) all consume values. **Never rely on gap-free IDs.**
- `DELETE` does not reset the counter; `TRUNCATE` does; `ALTER TABLE t AUTO_INCREMENT = 1000;` sets it (cannot go below `MAX(id) + 1`).
- Since **8.0** the counter is **persisted** across restarts (earlier versions recomputed it).
- **Overflow:** signed `INT` max is 2,147,483,647 and `INT UNSIGNED` 4,294,967,295. At the limit, inserts fail with a duplicate key error. Use `BIGINT UNSIGNED` for high-volume tables.
- Pros: compact, **monotonic inserts append at the right edge** of the clustered B+ tree (no page splits). Cons: predictable (enumeration risk), reveals volume, and is a single-writer bottleneck across multiple primaries.

**🔹 Distributed alternatives**

| Option | Pros | Cons |
|---|---|---|
| **UUID v4** | No coordination | 16 bytes, random inserts cause page splits and fragmentation |
| **UUID v7 / ULID** | Time-ordered, index friendly | Larger than an int |
| **Snowflake ID** (timestamp + machine id + sequence, 64 bit) | Sortable, compact, no central DB | Needs a clock and unique worker ids |
| **Ticket server / ID ranges** | Simple | Extra component, a possible bottleneck |

```sql
CREATE TABLE files (
  file_id BINARY(16) PRIMARY KEY,                  -- UUID stored compactly
  name    VARCHAR(200)
);
INSERT INTO files VALUES (UUID_TO_BIN(UUID(), 1), 'report.pdf');   -- swap flag = time-ordered
```

**🟩 TL;DR:** `AUTO_INCREMENT` can have gaps, grows monotonically, and can overflow (`INT`). For distributed systems use time-ordered IDs (UUIDv7, Snowflake) and store UUIDs as `BINARY(16)`.

**🟨 Key mappings:**

- Gaps → rollbacks, failed inserts, bulk inserts
- `TRUNCATE` → resets counter; `DELETE` doesn't
- Overflow → use `BIGINT UNSIGNED`
- Random UUID → index fragmentation
- Snowflake → timestamp + worker + sequence

---

### **🟢 Q56: How do you validate data and handle errors inside triggers and stored procedures? (`SIGNAL`, `DECLARE HANDLER`, `RESIGNAL`)**

**🟦 Polished answer:**

**🔹 Raise your own error with `SIGNAL`** (custom SQLSTATE `'45000'` = generic user-defined error)

```sql
DELIMITER $$
CREATE TRIGGER trg_emp_salary_check
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
  IF NEW.salary <= 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Salary must be positive';
  END IF;
END$$
DELIMITER ;
```

**🔹 Handle errors with `DECLARE ... HANDLER`**

```sql
DELIMITER $$
CREATE PROCEDURE sp_safe_raise(IN p_dept INT, IN p_pct DECIMAL(5,2))
BEGIN
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    RESIGNAL;                       -- re-raise the original error to the caller
  END;

  START TRANSACTION;
    UPDATE employees SET salary = salary * (1 + p_pct / 100) WHERE dept_id = p_dept;
    IF ROW_COUNT() = 0 THEN
      SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No employees in department';
    END IF;
  COMMIT;
END$$
DELIMITER ;
```

**🔹 Handler types:** `EXIT` (leave the block) vs `CONTINUE` (resume after the failing statement); conditions: `SQLEXCEPTION`, `SQLWARNING`, `NOT FOUND`, a specific `SQLSTATE` or error code (for example `1062` duplicate key). Use `GET DIAGNOSTICS` to read error details.

**🔹 Trigger limits:** cannot start/commit transactions, cannot modify the table that fired them in a conflicting way, are not fired by cascaded FK actions, and add hidden cost to every write.

**🟩 TL;DR:** `SIGNAL SQLSTATE '45000'` raises custom errors (validation). `DECLARE EXIT HANDLER FOR SQLEXCEPTION` + `ROLLBACK` + `RESIGNAL` gives safe transactional procedures.

**🟨 Key mappings:**

- `SIGNAL` → raise an error
- `RESIGNAL` → re-raise
- `EXIT` / `CONTINUE` handler → stop vs resume
- `GET DIAGNOSTICS` → inspect the error
- Triggers → no transaction control

---

### **🟢 Q57: What are cursors in MySQL, and why should you avoid them when possible?**

**🟦 Polished answer:**

A **cursor** lets a stored program **iterate over a result set row by row**. MySQL cursors are **read-only, non-scrollable and forward-only**, and can be used only inside stored programs.

```sql
DELIMITER $$
CREATE PROCEDURE sp_total_payroll(OUT p_total DECIMAL(14,2))
BEGIN
  DECLARE v_salary DECIMAL(10,2);
  DECLARE v_done   INT DEFAULT 0;
  DECLARE cur CURSOR FOR SELECT salary FROM employees;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_done = 1;

  SET p_total = 0;
  OPEN cur;
  read_loop: LOOP
    FETCH cur INTO v_salary;
    IF v_done = 1 THEN LEAVE read_loop; END IF;
    SET p_total = p_total + v_salary;
  END LOOP;
  CLOSE cur;
END$$
DELIMITER ;
```

**Order matters:** `DECLARE` variables, then cursors, then handlers.

**🔹 Why avoid them:** row-by-row ("RBAR": row by agonizing row) processing is **far slower** than **set-based** SQL, uses more memory and holds locks longer. The loop above is just `SELECT SUM(salary) FROM employees`.

**🔹 Legitimate uses:** per-row calls to another procedure, administrative scripts, or logic that truly cannot be expressed as set-based SQL (often possible with window functions or recursive CTEs).

**🟩 TL;DR:** Cursor = row-by-row loop (`DECLARE`, `OPEN`, `FETCH`, `CLOSE`, `NOT FOUND` handler). Prefer set-based SQL.

**🟨 Key mappings:**

- Cursor lifecycle → `DECLARE → OPEN → FETCH loop → CLOSE`
- End detection → `DECLARE CONTINUE HANDLER FOR NOT FOUND`
- MySQL cursors → read-only, forward-only
- Alternative → set-based SQL / window functions

---

### **🟢 Q58: Explain `autocommit`, `SAVEPOINT`, partial rollback and statements that cause an implicit commit.**

**🟦 Polished answer:**

- **`autocommit = 1`** (default): every statement is its own transaction and commits immediately. `START TRANSACTION` (or `BEGIN`) suspends autocommit until `COMMIT` / `ROLLBACK`.
- **`SAVEPOINT name`** marks a point inside a transaction; **`ROLLBACK TO name`** undoes only the work after it; **`RELEASE SAVEPOINT name`** removes it. MySQL has **no true nested transactions**; savepoints emulate partial rollback.

```sql
START TRANSACTION;
  INSERT INTO orders (customer_id, order_date, amount) VALUES (1, CURDATE(), 1000);
  SAVEPOINT after_order;

  INSERT INTO order_items VALUES (LAST_INSERT_ID(), 1, 1, 1000);
  -- something goes wrong with the item...
  ROLLBACK TO SAVEPOINT after_order;     -- order insert kept, item insert undone

  INSERT INTO order_items VALUES (LAST_INSERT_ID(), 2, 1, 1000);
COMMIT;
```

**🔹 Statements that cause an implicit commit (cannot be rolled back):** all DDL (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`), `LOCK TABLES` / `UNLOCK TABLES`, `START TRANSACTION` issued inside another open transaction, `SET autocommit = 1`, and administrative statements such as `GRANT`.

**🔹 Practical advice**

- Keep transactions **short**; never wait for user input inside one.
- Use `ROW_COUNT()` and error handling to decide between commit and rollback.
- Be careful with connection pools: a leaked open transaction holds locks and pins old MVCC versions.

**🟩 TL;DR:** Autocommit is on by default. Use `START TRANSACTION ... COMMIT` for multi-statement atomicity, savepoints for partial rollback. DDL silently commits.

**🟨 Key mappings:**

- `autocommit = 1` → each statement commits
- `SAVEPOINT` / `ROLLBACK TO` → partial rollback
- Implicit commit → DDL, `LOCK TABLES`, etc.
- No nested transactions → savepoints instead

---

### **🟢 Q59: Compare the binlog, redo log and undo log. How does two-phase commit keep them consistent, and which settings control durability?**

**🟦 Polished answer:**

| Log | Layer | Content | Purpose |
|---|---|---|---|
| **Redo log** | InnoDB | Physical page changes | **Crash recovery** (durability) |
| **Undo log** | InnoDB | Previous row versions | **Rollback + MVCC** |
| **Binlog** | MySQL server | Logical events (`ROW`/`STATEMENT`) | **Replication + point-in-time recovery** |

**🔹 Two-phase commit (internal XA between InnoDB and the binlog)**

1. **Prepare**: InnoDB writes redo and marks the transaction *prepared*.
2. The server writes the transaction to the **binlog** and flushes it.
3. **Commit**: InnoDB marks the transaction committed.

On crash recovery, a prepared transaction **found in the binlog is committed**, otherwise it is rolled back. This keeps the primary's data and the binlog (and so the replicas) consistent.

**🔹 Durability settings (the "double 1" for maximum safety)**

```sql
SET GLOBAL innodb_flush_log_at_trx_commit = 1;   -- flush redo to disk at every commit (ACID durable)
SET GLOBAL sync_binlog = 1;                      -- fsync the binlog at every commit
```

Values `0` / `2` (or `sync_binlog` greater than 1) trade **durability for speed**: you can lose up to about 1 second (or N transactions) of committed data on a crash.

**🔹 Write-ahead logging idea:** a change is recorded in the sequential log **before** the data pages are written (random I/O), so commits are fast and crash-safe.

**🟩 TL;DR:** Redo = crash recovery; undo = rollback and MVCC; binlog = replication and PITR. 2PC makes redo and binlog agree. Full durability needs `innodb_flush_log_at_trx_commit = 1` and `sync_binlog = 1`.

**🟨 Key mappings:**

- Redo → durability (InnoDB)
- Undo → atomicity + MVCC (InnoDB)
- Binlog → replication / PITR (server layer)
- 2PC → prepare → binlog → commit
- "Double 1" → strongest durability

---

### **🟢 Q60: How do you back up and restore MySQL, including point-in-time recovery (PITR)?**

**🟦 Polished answer:**

**🔹 Backup types**

- **Logical** (SQL text): `mysqldump` / `mysqlpump`. Portable, slower to restore on big data.
- **Physical** (copy data files): **Percona XtraBackup**, **MySQL Enterprise Backup**, the **Clone plugin**. Fast for large databases, supports incremental backups.
- **Snapshots** (LVM/EBS): fast, but need a consistent flush.
- **Binary logs**: continuous change stream for PITR.

```bash
# Consistent logical backup of InnoDB without locking tables
mysqldump --single-transaction --routines --triggers --events --source-data=2 \
          --all-databases > full_backup.sql

# Restore
mysql < full_backup.sql
```

**🔹 Point-in-time recovery** (for example someone ran `DELETE` without `WHERE` at 14:05)

1. Restore the **last full backup**.
2. Replay binlogs **up to just before** the mistake:

```bash
mysqlbinlog --start-position=<pos_from_backup> --stop-datetime="2026-12-15 14:04:59" \
            binlog.000042 binlog.000043 | mysql
```

**🔹 Principles**

- Know your **RPO** (how much data loss is acceptable) and **RTO** (how fast you must recover).
- **Test restores** regularly; an untested backup is not a backup.
- Replication is **not a backup** (a bad `DELETE` replicates instantly). A delayed replica helps.
- Store backups off-host and encrypted.

**🟩 TL;DR:** Full backup (logical with `mysqldump --single-transaction`, or physical with XtraBackup) + binlogs for PITR. Test restores; replication is not a backup.

**🟨 Key mappings:**

- Logical → `mysqldump`
- Physical → XtraBackup / Clone
- PITR → full backup + `mysqlbinlog` replay
- `--single-transaction` → consistent InnoDB snapshot
- RPO / RTO → data-loss / recovery-time targets

---

### **🟢 Q61: When is a view updatable? What do `WITH CHECK OPTION`, `ALGORITHM` and `SQL SECURITY` do?**

**🟦 Polished answer:**

A view is **updatable** (you can `INSERT`/`UPDATE`/`DELETE` through it) only when each view row maps to **one underlying row**. It is **not** updatable if it uses `DISTINCT`, `GROUP BY`, `HAVING`, aggregates, window functions, `UNION`, or certain subqueries.

```sql
CREATE VIEW v_high_earners AS
SELECT emp_id, emp_name, salary, dept_id
FROM employees
WHERE salary >= 100000
WITH CHECK OPTION;

UPDATE v_high_earners SET salary = 50000 WHERE emp_id = 1;
-- ❌ Error: CHECK OPTION failed. The new row would disappear from the view.
```

**🔹 `WITH [CASCADED | LOCAL] CHECK OPTION`** blocks changes that would make a row **invisible** to the view. It enforces the view's `WHERE` on writes.

**🔹 `ALGORITHM`**

- `MERGE`: the view's SQL is merged into the outer query (usually faster, allows updates).
- `TEMPTABLE`: the view result is materialized first (needed for aggregates; not updatable).
- `UNDEFINED` (default): MySQL chooses.

**🔹 `SQL SECURITY`**

- `DEFINER` (default): runs with the **creator's** privileges. Useful to expose limited data to users who lack table access.
- `INVOKER`: runs with the **caller's** privileges.

```sql
CREATE SQL SECURITY DEFINER VIEW v_public_emp AS
SELECT emp_id, emp_name, dept_id FROM employees;       -- hides the salary column
GRANT SELECT ON interview_db.v_public_emp TO 'analyst'@'%';
```

**🟩 TL;DR:** Simple one-to-one views are updatable; aggregates and `DISTINCT` break that. `WITH CHECK OPTION` enforces the view filter on writes. `SQL SECURITY DEFINER` lets views act as a column/row-level access layer.

**🟨 Key mappings:**

- Updatable → no aggregates / `DISTINCT` / `GROUP BY` / `UNION`
- `WITH CHECK OPTION` → rejects writes that leave the view
- `MERGE` vs `TEMPTABLE` → inline vs materialized
- `DEFINER` / `INVOKER` → whose privileges apply

---

### **🟢 Q62: How do you work with `JSON` in MySQL (extraction, modification, `JSON_TABLE`, indexing)?**

**🟦 Polished answer:**

MySQL has a native **`JSON`** type (validated, stored in a binary format with fast access).

```sql
CREATE TABLE events (
  event_id INT PRIMARY KEY AUTO_INCREMENT,
  payload  JSON NOT NULL
);
INSERT INTO events (payload) VALUES
 ('{"user": "ravi", "device": {"os": "android", "ver": 14}, "tags": ["new", "promo"]}');

SELECT payload->'$.user'            AS user_json,       -- returns JSON (quoted)
       payload->>'$.user'           AS user_text,       -- unquoted text (JSON_UNQUOTE(JSON_EXTRACT()))
       payload->>'$.device.os'      AS os,
       JSON_EXTRACT(payload,'$.tags[0]') AS first_tag
FROM events
WHERE JSON_CONTAINS(payload->'$.tags', '"promo"');

-- Modify
UPDATE events SET payload = JSON_SET(payload, '$.device.ver', 15, '$.seen', TRUE) WHERE event_id = 1;

-- JSON array to rows (8.0.4+)
SELECT e.event_id, t.tag
FROM events e,
     JSON_TABLE(e.payload, '$.tags[*]' COLUMNS (tag VARCHAR(30) PATH '$')) AS t;
```

**🔹 Indexing JSON:** you cannot index a JSON column directly. Index a **generated column** or use a **multi-valued index** (8.0.17+) for arrays.

```sql
ALTER TABLE events
  ADD COLUMN os VARCHAR(20) GENERATED ALWAYS AS (payload->>'$.device.os') STORED,
  ADD INDEX idx_os (os);

CREATE INDEX idx_tags ON events ((CAST(payload->'$.tags' AS CHAR(30) ARRAY)));
```

**🔹 When to use JSON:** sparse or variable attributes, API payload snapshots. ⚠️ Not a replacement for proper columns: you lose constraints, types and efficient joins/aggregation on hot fields.

**🟩 TL;DR:** Use `->` / `->>`, `JSON_SET`, `JSON_CONTAINS`, `JSON_TABLE`. Index JSON fields through generated columns or multi-valued indexes. Keep frequently queried fields as real columns.

**🟨 Key mappings:**

- `->` → JSON value; `->>` → unquoted text
- `JSON_SET` / `JSON_REMOVE` → modify
- `JSON_TABLE` → JSON to rows
- Index → generated column / multi-valued index

---

### **🟢 Q63: What are generated (virtual/stored) columns and when are they useful?**

**🟦 Polished answer:**

A **generated column** is computed from other columns of the same row.

- **`VIRTUAL`** (default): computed **on read**, uses no storage; can be indexed (InnoDB secondary index).
- **`STORED`**: computed **on write** and physically stored (faster reads, more space).

```sql
CREATE TABLE invoice_lines (
  line_id    INT PRIMARY KEY AUTO_INCREMENT,
  qty        INT NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  tax_pct    DECIMAL(5,2)  NOT NULL DEFAULT 18.00,
  line_total DECIMAL(12,2) GENERATED ALWAYS AS (qty * unit_price * (1 + tax_pct/100)) STORED,
  email      VARCHAR(150),
  email_lc   VARCHAR(150) GENERATED ALWAYS AS (LOWER(email)) VIRTUAL,
  INDEX idx_email_lc (email_lc)
);
```

**🔹 Typical uses**

- **Index an expression** (case-insensitive lookup, a JSON attribute, an extracted date part).
- Keep derived values **always consistent** (no application drift).
- Simple **computed fields** without views.

**🔹 Rules:** cannot be written directly; expressions must be deterministic and cannot use subqueries or stored functions that are non-deterministic. In 8.0.13+ a **functional index** (`CREATE INDEX i ON t ((LOWER(email)))`) achieves the same without a visible extra column.

**🟩 TL;DR:** Generated columns are auto-computed columns. `VIRTUAL` = computed when read, `STORED` = materialized. They are mainly used to index expressions or JSON attributes.

**🟨 Key mappings:**

- `VIRTUAL` → no storage, computed on read
- `STORED` → saved on disk
- Use case → indexing expressions
- Alternative → functional index (8.0.13+)

---

### **🟢 Q64: What are character sets and collations? How can they cause bugs (case sensitivity, `utf8` vs `utf8mb4`, mismatched collations, index length)?**

**🟦 Polished answer:**

- **Character set** = which characters can be stored and how they are encoded (`utf8mb4` = full UTF-8, 1 to 4 bytes/char, supports emoji).
- **Collation** = rules for **comparing and sorting** (case, accents).

**🔹 Defaults in MySQL 8.0:** `utf8mb4` with **`utf8mb4_0900_ai_ci`** (`ai` = accent-insensitive, `ci` = case-insensitive). So `WHERE name = 'ravi'` also matches `'RAVI'`.

```sql
SELECT 'a' = 'A';                                  -- 1 (case-insensitive collation)
SELECT 'a' = 'A' COLLATE utf8mb4_0900_as_cs;       -- 0 (accent- and case-sensitive)
SELECT * FROM customers WHERE name = 'Ravi' COLLATE utf8mb4_bin;   -- binary, exact match

SHOW CREATE TABLE customers;
ALTER TABLE customers CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

**🔹 Common pitfalls**

- **`utf8` ≠ UTF-8**: in MySQL `utf8` is `utf8mb3` (3 bytes), so emoji fail. Use `utf8mb4`.
- **Mismatched collations** between joined columns give error 1267 ("Illegal mix of collations"), or force conversions that **disable index use**.
- **Case-sensitive uniqueness:** a `UNIQUE` index on an `_ci` column treats `'A'` and `'a'` as duplicates.
- **Index key limit:** InnoDB max index key is **3072 bytes**, so a `VARCHAR(1000)` in `utf8mb4` (4 bytes/char) cannot be fully indexed (use a prefix index or hash column).
- Sorting results differ between collations (language rules).

**🟩 TL;DR:** Use `utf8mb4`. The default collation is case- and accent-insensitive. Keep collations consistent across joined columns, and use `COLLATE ..._bin` or `_cs` when exact matching is required.

**🟨 Key mappings:**

- `utf8mb4` → real UTF-8 (emoji OK)
- `_ci` / `_cs` → case-insensitive / sensitive
- `_ai` / `_as` → accent-insensitive / sensitive
- Mismatch → error 1267 / lost index
- Index limit → 3072 bytes

---

### **🟢 Q65: Describe MySQL's architecture and what happens when you run a `SELECT` (parser, optimizer, executor, storage engine).**

**🟦 Polished answer:**

MySQL is a **layered** system: a **server layer** shared by all engines and a **pluggable storage-engine layer**.

**🔹 Lifecycle of `SELECT * FROM orders WHERE customer_id = 1`**

1. **Connection layer**: authentication, a thread per connection (or thread pool in Enterprise), privilege check.
2. **Parser**: lexical and syntax analysis into a parse tree. Syntax errors appear here.
3. **Preprocessor / resolver**: validates that tables and columns exist and resolves names and views.
4. **Optimizer** (cost-based): rewrites the query (subquery to semijoin, constant folding), chooses **indexes, join order and join algorithm**, and produces an execution plan (`EXPLAIN`).
5. **Executor**: runs the plan by calling the storage-engine handler API row by row, checking privileges again.
6. **Storage engine (InnoDB)**: reads pages from the **buffer pool** (or disk), applies **MVCC** visibility, returns rows. Writes go through redo/undo logs.
7. Rows stream back to the client (after sort/aggregate steps as needed).

**🔹 Notes**

- The old **query cache was removed in 8.0**. Caching now happens in the InnoDB **buffer pool** and in the application layer.
- Writes also pass through the **binlog** (server layer) and **InnoDB logs** (engine layer): see Q59.
- The same SQL can run with different plans as data and statistics change.

**🟩 TL;DR:** Client → connection → parser → resolver → **optimizer** → executor → storage engine (InnoDB buffer pool + MVCC) → result. Server layer is engine-independent.

**🟨 Key mappings:**

- Parser → syntax tree
- Optimizer → picks the plan (cost-based)
- Executor → runs the plan via the handler API
- InnoDB → buffer pool, MVCC, logs
- Query cache → removed in 8.0

---

### **🟢 Q66: Which join algorithms does MySQL use (nested loop, block nested loop, hash join)? How does join order matter?**

**🟦 Polished answer:**

- **(Index) Nested Loop Join**: for each row in the outer (driving) table, look up matches in the inner table. **Fast when the inner join column is indexed** (`type = ref` / `eq_ref`). Cost is roughly outer rows × lookup cost.
- **Block Nested Loop (BNL)**: older fallback for non-indexed inner tables, buffering rows in blocks. ❌ **Removed in MySQL 8.0.20**.
- **Hash Join** (**8.0.18+**): for **equi-joins without a usable index**, builds an in-memory hash table on the smaller input, then probes it. Replaced BNL.
- MySQL has **no sort-merge join**.

```sql
EXPLAIN FORMAT=TREE
SELECT o.order_id, c.name
FROM orders o JOIN customers c ON c.customer_id = o.customer_id;
-- Look for "Nested loop inner join" or "Inner hash join"
```

**🔹 Join order**

The optimizer chooses the order by cost: it prefers a **small, filtered table as the driving table** and then does index lookups on larger tables. You can force it with `STRAIGHT_JOIN` or the `JOIN_ORDER` hint, but only when you have proven the optimizer is wrong.

**🔹 Practical rules**

1. **Index the join columns** of the inner table (foreign keys).
2. Join columns should have the **same type and collation** (otherwise the index is not used).
3. Filter **early** (selective `WHERE`) so fewer rows drive the loop.
4. Watch for accidental **cross joins** (missing `ON` condition).

**🟩 TL;DR:** MySQL uses nested-loop joins (great with indexes) and hash joins (8.0.18+, for non-indexed equi-joins). Index the inner table's join column and keep types identical.

**🟨 Key mappings:**

- Index nested loop → outer scan + inner index lookup
- BNL → removed in 8.0.20
- Hash join → equi-join without an index (8.0.18+)
- No merge join in MySQL
- `STRAIGHT_JOIN` → force join order

---

### **🟢 Q67: When and how do you use index hints and optimizer hints (`USE INDEX`, `FORCE INDEX`, `/*+ ... */`)?**

**🟦 Polished answer:**

The optimizer is usually right, but sometimes stale statistics, skewed data or complex predicates lead to a bad plan. **Hints** let you override it, **as a last resort**.

```sql
-- Index hints (per table)
SELECT * FROM orders USE    INDEX (idx_orders_date_id) WHERE order_date > '2026-01-01';  -- suggestion
SELECT * FROM orders FORCE  INDEX (idx_orders_date_id) WHERE order_date > '2026-01-01';  -- strongly prefer
SELECT * FROM orders IGNORE INDEX (idx_orders_customer) WHERE customer_id = 1;           -- avoid

-- Optimizer hints (8.0, comment syntax)
SELECT /*+ INDEX(o idx_orders_date_id) */ * FROM orders o WHERE order_date > '2026-01-01';
SELECT /*+ JOIN_ORDER(c, o) */ c.name, o.amount
FROM customers c JOIN orders o ON o.customer_id = c.customer_id;
SELECT /*+ SET_VAR(sort_buffer_size = 4194304) */ * FROM orders ORDER BY amount;
SELECT /*+ MAX_EXECUTION_TIME(2000) */ * FROM orders;     -- abort a SELECT after 2 seconds
```

**🔹 Fix the root cause first**

1. Update statistics: `ANALYZE TABLE` (and histograms).
2. Check that the predicate is **sargable** and types/collations match.
3. Create a better **composite or covering index**.
4. Rewrite the query (join vs subquery, split `OR` into `UNION ALL`).
5. Only then hint.

⚠️ Hints are **brittle**: data changes can make a forced plan terrible later, and renamed indexes make the query fail. Document every hint and revisit it.

**🟩 TL;DR:** `USE`/`FORCE`/`IGNORE INDEX` and `/*+ ... */` hints override the optimizer. Fix statistics, indexes and query shape first; hints are a last resort and need monitoring.

**🟨 Key mappings:**

- `USE INDEX` → suggestion
- `FORCE INDEX` → strong preference
- `IGNORE INDEX` → exclude
- `/*+ JOIN_ORDER */`, `/*+ MAX_EXECUTION_TIME */` → 8.0 optimizer hints
- First → statistics, index, rewrite

---

### **🟢 Q68: How do you safely delete, archive or backfill millions of rows in a live table?**

**🟦 Polished answer:**

One giant statement = one giant transaction: **long locks, huge undo log, replication lag, possible rollback that takes hours**. Work in **small batches**.

**🔹 Batched delete (re-run until 0 rows affected)**

```sql
DELETE FROM orders
WHERE status = 'CANCELLED' AND order_date < '2025-01-01'
ORDER BY order_id          -- deterministic order, uses PK
LIMIT 5000;
```

**🔹 Chunk by primary-key range (better for backfills, no `OFFSET`)**

```sql
-- app loop: process ids in windows, commit each, sleep briefly, monitor replica lag
UPDATE orders SET amount_inr = amount * 83.0
WHERE order_id BETWEEN 100001 AND 105000 AND amount_inr IS NULL;
```

**🔹 Archive pattern**

```sql
INSERT INTO orders_archive
SELECT * FROM orders WHERE order_date < '2024-01-01' AND order_id BETWEEN 1 AND 50000;
DELETE FROM orders WHERE order_date < '2024-01-01' AND order_id BETWEEN 1 AND 50000;
```

**🔹 Better structural options**

- **Partition by date** and `DROP PARTITION` (instant purge, see Q35).
- **`pt-archiver`** (Percona Toolkit) handles batching, throttling and archiving.
- To keep a small part of a huge table: copy the rows to keep into a new table, then `RENAME TABLE old TO old_bak, new TO old;` (atomic swap).

**🔹 Rules of thumb:** batch size 1,000 to 10,000, one short transaction per batch, **throttle** based on replica lag and load, make jobs **idempotent and resumable**, and add an index that supports the `WHERE` first.

**🟩 TL;DR:** Never do one huge `DELETE`/`UPDATE`. Batch by PK range or `LIMIT`, commit per batch, throttle on replica lag, or use partitions / table swap for purges.

**🟨 Key mappings:**

- Big transaction → locks, undo growth, replica lag
- Batching → `LIMIT` or PK ranges
- Instant purge → `DROP PARTITION`
- Atomic swap → `RENAME TABLE a TO b, c TO a`
- Resumable and idempotent jobs

---

### **🟢 Q69: How do you change the schema of a huge table without downtime (online DDL, `INSTANT`, `pt-osc`, `gh-ost`, expand-contract)?**

**🟦 Polished answer:**

**🔹 Native MySQL 8.0 Online DDL algorithms**

- **`ALGORITHM=INSTANT`**: metadata-only change, milliseconds regardless of table size (for example **add a column**, 8.0.12+; anywhere in the table since 8.0.29; change a default; rename a column).
- **`ALGORITHM=INPLACE`**: rebuilds in place while allowing concurrent DML (for example add an index).
- **`ALGORITHM=COPY`**: copies the table and **blocks writes**.

```sql
ALTER TABLE orders ADD COLUMN coupon_code VARCHAR(20) NULL, ALGORITHM=INSTANT;
ALTER TABLE orders ADD INDEX idx_status (status), ALGORITHM=INPLACE, LOCK=NONE;
-- If the requested ALGORITHM/LOCK is not possible, MySQL errors instead of silently blocking.
```

**🔹 External tools** (when native DDL isn't enough or you need throttling/pausing): **`pt-online-schema-change`** (triggers keep a shadow table in sync) and **`gh-ost`** (reads the binlog; no triggers, pausable). Both copy rows in chunks and then swap tables atomically.

**🔹 Zero-downtime deployment: the expand-contract pattern**

1. **Expand**: add the new nullable column / table (backward compatible).
2. Deploy code that **writes both** old and new, and backfill old rows in batches.
3. Switch reads to the new column.
4. **Contract**: stop writing the old column, then drop it later.

⚠️ **Metadata lock trap:** an `ALTER` waits for a long-running transaction holding a metadata lock, and **all later queries queue behind the waiting `ALTER`**, causing an outage. Set `lock_wait_timeout`, check for long transactions first, and run DDL in low-traffic windows.

**🟩 TL;DR:** Prefer `ALGORITHM=INSTANT` / `INPLACE`, use `gh-ost` or `pt-osc` for heavy changes, deploy with expand-contract, and beware metadata lock pile-ups.

**🟨 Key mappings:**

- `INSTANT` → metadata only
- `INPLACE` → concurrent DML allowed
- `COPY` → blocks writes
- `gh-ost` → binlog-based, triggerless
- Expand-contract → backward-compatible migrations
- Danger → metadata lock queue

---

### **🟢 Q70: How do you handle hot rows and high-contention counters (likes, inventory, page views)?**

**🟦 Polished answer:**

A **hot row** is updated by many transactions at once. Each `UPDATE` takes an **exclusive row lock**, so updates **serialize**, latency rises and deadlocks and timeouts appear.

**🔹 Techniques**

1. **Make the update atomic and short**: `UPDATE ... SET cnt = cnt + 1` (no read-modify-write in the app). Commit immediately; do not hold the row lock while doing other work.
2. **Sharded (striped) counters**: spread updates over N slot rows and `SUM` on read.

```sql
CREATE TABLE like_counters (
  post_id INT, slot TINYINT, cnt INT NOT NULL DEFAULT 0,
  PRIMARY KEY (post_id, slot)
);

-- write: random slot (0..9)
INSERT INTO like_counters (post_id, slot, cnt) VALUES (42, FLOOR(RAND() * 10), 1)
ON DUPLICATE KEY UPDATE cnt = cnt + 1;

-- read
SELECT SUM(cnt) FROM like_counters WHERE post_id = 42;
```

3. **Buffer and batch**: increment in **Redis** or a queue and flush aggregated deltas to MySQL every few seconds.
4. **Append-only events**: insert one row per action (no contention) and aggregate periodically into a summary table.
5. **Inventory**: a conditional atomic update avoids overselling without a long lock.

```sql
UPDATE stock SET qty = qty - 1 WHERE sku = 'A1' AND qty > 0;
-- ROW_COUNT() = 1 → reserved; 0 → out of stock
```

**🔹 Trade-offs:** sharded counters and batching give **eventual** accuracy; strict exact real-time counts need serialized updates.

**🟩 TL;DR:** Keep hot-row updates atomic and tiny; spread contention with striped counters, buffer in Redis, or log events and aggregate. Use `UPDATE ... WHERE qty > 0` for inventory.

**🟨 Key mappings:**

- Hot row → serialized by X lock
- Atomic increment → `cnt = cnt + 1`
- Striped counter → N slots, `SUM` on read
- Buffer → Redis / queue then batch
- Inventory → `WHERE qty > 0` + `ROW_COUNT()`

---

### **🟢 Q71: What is the "lost update" problem and how do you prevent it?**

**🟦 Polished answer:**

A **lost update** occurs when two transactions **read the same value, compute a new value in the application, and both write back**, so one overwrites the other.

| Time | Txn A | Txn B |
|---|---|---|
| t1 | `SELECT balance` → 1000 | `SELECT balance` → 1000 |
| t2 | app computes 1000 - 100 = 900 | app computes 1000 - 200 = 800 |
| t3 | `UPDATE SET balance = 900` | |
| t4 | | `UPDATE SET balance = 800` → **A's change is lost** (correct = 700) |

**🔹 Prevention options**

1. **Atomic update in SQL** (best when possible): the database applies the change to the current value.

```sql
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1 AND balance >= 100;
```

2. **Pessimistic locking**: `SELECT ... FOR UPDATE` inside the transaction, so the second transaction waits.
3. **Optimistic locking**: version column and `WHERE version = ?`; retry when `ROW_COUNT() = 0` (see Q27).
4. **`SERIALIZABLE`** isolation (blocks or aborts conflicting transactions).
5. A **unique/conditional constraint** where the invariant can be expressed.

⚠️ In MySQL's default `REPEATABLE READ`, a plain `SELECT` reads a **snapshot**, while `UPDATE`/`DELETE` act on the **latest committed** row. That is why the atomic `balance = balance - 100` is safe, but "read in app, write computed value" is **not**.

**🟩 TL;DR:** Lost update = read-modify-write race. Fix with atomic `col = col ± x`, `SELECT ... FOR UPDATE`, or optimistic version checks.

**🟨 Key mappings:**

- Lost update → two read-modify-writes overwrite each other
- Best fix → atomic SQL update
- Pessimistic → `FOR UPDATE`
- Optimistic → version column + retry
- Snapshot read ≠ current read in InnoDB

---

### **🟢 Q72: What is write skew / the phantom problem, and when do you need `SERIALIZABLE` or locking reads?**

**🟦 Polished answer:**

**Write skew:** two transactions **read overlapping data**, then each **writes different rows**, together violating an invariant that each check passed individually.

**Classic example (on-call doctors, at least one must stay on call):**

```sql
-- Both Dr. A and Dr. B run this at the same time, each sees 2 on call, each goes off call
START TRANSACTION;
SELECT COUNT(*) FROM on_call WHERE shift = 'night' AND is_on_call = 1;   -- sees 2
UPDATE on_call SET is_on_call = 0 WHERE doctor = 'A';                    -- A
COMMIT;
-- Result: 0 doctors on call → invariant broken (no row was written by both, so no lost update)
```

**🔹 Why it happens:** under `REPEATABLE READ` the plain `SELECT` reads a snapshot and takes **no locks**, so the two transactions don't conflict.

**🔹 Fixes**

1. **Lock the rows/range that the decision depends on**: `SELECT ... FROM on_call WHERE shift='night' FOR UPDATE;` (next-key locks also block phantom inserts).
2. Use **`SERIALIZABLE`**: InnoDB converts plain `SELECT` into `SELECT ... FOR SHARE`, so such conflicts block or deadlock (and you retry).
3. **Materialize the conflict**: add a single row that both transactions must update (for example a `shift_lock` row) to force serialization.
4. Express the invariant as a **constraint** where possible (`UNIQUE`, FK).

**🔹 Related:** the **phantom** problem (new rows appearing in a repeated range query) is what gap/next-key locks prevent.

💡 Whenever a rule says "check, then act" across multiple rows, ask whether concurrency can break it.

**🟩 TL;DR:** Write skew = check-then-write across different rows breaks an invariant. Use locking reads (`FOR UPDATE`), `SERIALIZABLE`, a materialized lock row, or constraints.

**🟨 Key mappings:**

- Write skew → disjoint writes, shared read assumption
- Snapshot `SELECT` → no locks
- Fix → `FOR UPDATE` / `SERIALIZABLE` / lock row / constraint
- Phantoms → gap and next-key locks

---

### **🟢 Q73: How do you design idempotent writes and safe retries (idempotency keys, state machines, conditional updates)?**

**🟦 Polished answer:**

Networks fail and clients **retry**, so the same request may arrive twice. An operation is **idempotent** if repeating it has the same effect as doing it once. The database is the natural place to enforce it.

**🔹 1. Idempotency key + unique constraint**

```sql
CREATE TABLE payments_idem (
  idempotency_key VARCHAR(64) PRIMARY KEY,
  order_id        INT NOT NULL,
  amount          DECIMAL(12,2) NOT NULL,
  status          VARCHAR(20) NOT NULL,
  created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO payments_idem (idempotency_key, order_id, amount, status)
VALUES ('req-7f3a', 101, 2500.00, 'CREATED')
ON DUPLICATE KEY UPDATE idempotency_key = idempotency_key;   -- no-op on retry

-- ROW_COUNT() = 1 → first time: do the charge; 0 → duplicate: return the stored result
```

**🔹 2. State machine with conditional updates** (only legal transitions succeed)

```sql
UPDATE orders SET status = 'SHIPPED'
WHERE order_id = 5 AND status = 'PLACED';      -- ROW_COUNT() = 0 means already moved on
```

**🔹 3. Naturally idempotent operations:** `SET col = value` (not `col = col + 1`), upserts, `DELETE WHERE id = ?`.

**🔹 4. Retry rules:** retry only transient errors (deadlock 1213, lock wait timeout 1205, connection loss) with **exponential backoff and jitter**, and ensure the whole transaction is re-executed from the start.

⚠️ Idempotency keys need an **expiry/cleanup policy** and should be stored in the **same transaction** as the side effect so "key saved but effect lost" cannot happen.

**🟩 TL;DR:** Use a unique idempotency key, conditional state transitions (`WHERE status = 'X'`) and upserts so retries are harmless. Retry only transient errors with backoff.

**🟨 Key mappings:**

- Idempotency key → `PRIMARY KEY` / `UNIQUE`
- Conditional update → `WHERE status = old_state`
- Detect duplicate → `ROW_COUNT()` / error 1062
- Transient errors → 1213, 1205
- Backoff → exponential + jitter

---

### **🟢 Q74: How do you handle transactions across services/databases (2PC/XA, saga, transactional outbox)?**

**🟦 Polished answer:**

A local ACID transaction covers **one database**. Across services you need other patterns.

**🔹 Two-Phase Commit (2PC / XA)**: a coordinator asks all participants to **prepare**, then to **commit**. MySQL supports XA (`XA START`, `XA END`, `XA PREPARE`, `XA COMMIT`). It gives atomicity but is **blocking** (a coordinator failure leaves locks held), slow, and rarely used between microservices.

**🔹 Saga**: a sequence of **local transactions**, each with a **compensating action** if a later step fails (for example "reserve stock" → "charge card" → on failure "release stock"). Gives **eventual consistency**, orchestrated centrally or by choreography through events.

**🔹 Transactional Outbox** (solves the "update DB **and** publish event" dual-write problem)

```sql
CREATE TABLE outbox (
  id           BIGINT PRIMARY KEY AUTO_INCREMENT,
  aggregate_id INT NOT NULL,
  event_type   VARCHAR(50) NOT NULL,
  payload      JSON NOT NULL,
  created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  published    TINYINT(1) NOT NULL DEFAULT 0,
  INDEX idx_unpublished (published, id)
);

START TRANSACTION;
  UPDATE orders SET status = 'PLACED' WHERE order_id = 7;
  INSERT INTO outbox (aggregate_id, event_type, payload)
  VALUES (7, 'OrderPlaced', JSON_OBJECT('order_id', 7, 'amount', 2500));
COMMIT;                                  -- both happen or neither happens
-- A relay (poller or CDC such as Debezium reading the binlog) publishes rows to Kafka
-- and marks them published. Consumers must be IDEMPOTENT (at-least-once delivery).
```

**🔹 Consumer side:** keep an **inbox / processed-message table** with a unique message id to deduplicate.

💡 Say: "I avoid distributed transactions; I use local transactions + outbox + idempotent consumers + sagas for compensation."

**🟩 TL;DR:** 2PC is atomic but blocking; sagas use compensations for eventual consistency; the outbox pattern atomically stores the DB change and the event, and idempotent consumers handle duplicates.

**🟨 Key mappings:**

- 2PC / XA → prepare then commit, blocking
- Saga → local transactions + compensations
- Outbox → event row in the same transaction
- CDC → binlog-based event publishing
- Consumers → idempotent (inbox table)

---

### **🟢 Q75: How do you choose a shard key, and what is consistent hashing? What breaks when you shard?**

**🟦 Polished answer:**

**🔹 Good shard key properties**

- **High cardinality** and **even distribution** (avoid hot shards).
- Matches the **dominant query pattern** (most queries include the key, so they hit one shard).
- **Immutable** (changing it means moving rows).
- Co-locates related data (all of a user's orders on the same shard as the user).

Example: shard `users`, `orders` and `order_items` by **`user_id`** so most transactions stay on one shard. Sharding by `created_at` would make the latest shard a **hot spot**.

**🔹 Strategies**

- **Range-based**: simple, but risks hot ranges.
- **Hash-based**: `shard = hash(key) % N`, which spreads evenly but **adding a shard remaps almost everything**.
- **Consistent hashing**: keys and nodes are placed on a **ring**; a key goes to the next node clockwise. Adding or removing a node moves only about **1/N of keys**. **Virtual nodes** smooth the distribution.
- **Directory / lookup table**: flexible, but the lookup is a dependency and a bottleneck.

**🔹 What gets harder**

- **Cross-shard joins, aggregates and transactions** (need scatter-gather, 2PC or sagas).
- **Global unique IDs** (Snowflake / UUIDv7, Q55) and global uniqueness constraints.
- **Resharding** and rebalancing with no downtime.
- Operational load: backups, schema changes and monitoring per shard.
- Secondary-index queries that don't include the shard key hit **all** shards.

**🔹 Before sharding:** optimize queries and indexes, add read replicas and caching, partition tables, and scale up hardware. Sharding is a last resort. Middleware options: **Vitess**, ProxySQL, ShardingSphere.

**🟩 TL;DR:** Pick a high-cardinality, evenly distributed, immutable key that matches query patterns. Use consistent hashing (with virtual nodes) to minimize data movement. Sharding costs you cross-shard joins/transactions.

**🟨 Key mappings:**

- Shard key → cardinality, distribution, locality, immutability
- `hash % N` → full remap on resize
- Consistent hashing → ring + virtual nodes
- Cross-shard → scatter-gather / saga
- Tools → Vitess, ProxySQL

---

### **🟢 Q76: What are the common caching strategies with a database (cache-aside, write-through, write-behind) and how do you handle invalidation?**

**🟦 Polished answer:**

A cache (Redis, Memcached) in front of MySQL cuts read load and latency, but it creates a **second copy of the data** that can become stale.

| Strategy | Read path | Write path | Trade-off |
|---|---|---|---|
| **Cache-aside (lazy loading)** | App checks the cache, on miss reads the DB and fills the cache | App writes the DB, then **deletes/invalidates** the cache key | Most common and simple; first read is slow; small staleness window |
| **Read-through** | Cache library loads from the DB on miss | Same as cache-aside | Cleaner app code |
| **Write-through** | Reads hit the cache | Write goes to cache **and** DB synchronously | Consistent, slower writes |
| **Write-behind (write-back)** | Reads hit the cache | Write to cache, DB updated **asynchronously** | Fast writes, **risk of data loss** |

```text
Cache-aside pseudo-flow
GET user:42  → hit? return
             → miss: SELECT * FROM customers WHERE customer_id = 42
                     SET user:42 <row> EX 300      (TTL)
UPDATE customers ... ; DEL user:42                 (invalidate after the DB commit)
```

**🔹 Problems to mention**

- **Invalidate, don't update, the cache** on writes (avoids race conditions that write old values).
- **Cache stampede (thundering herd)**: a hot key expires and thousands of requests hit the DB. Use request coalescing/locks, **jittered TTLs** and early refresh.
- **Cache penetration**: requests for non-existent keys always miss. Cache negative results or use a Bloom filter.
- **Staleness**: always set a **TTL** as a safety net; for strict consistency read from the DB.

**🟩 TL;DR:** Default to cache-aside: read from cache, fall back to the DB, and delete the key after writes. Add TTLs with jitter, protect against stampedes, and accept brief staleness.

**🟨 Key mappings:**

- Cache-aside → app manages the cache; invalidate on write
- Write-through → sync write to both
- Write-behind → async, may lose data
- Stampede → locks / jittered TTL
- Penetration → negative caching / Bloom filter

---

### **🟢 Q77: What is replication lag and the "read-your-writes" problem? How do you design around it?**

**🟦 Polished answer:**

With asynchronous replication, a replica applies changes **after** the source. A user who writes to the source and immediately reads from a replica may **not see their own change**. This violates **read-your-writes consistency** and causes bugs such as "I saved my profile but the old value is shown".

**🔹 Detecting lag:** `SHOW REPLICA STATUS` → `Seconds_Behind_Source`, or heartbeat tables (`pt-heartbeat`) for accurate measurement.

**🔹 Design options**

1. **Read from the primary after a write**: route a user's reads to the primary for a short window (for example 5 to 10 seconds, tracked in a cookie or session).
2. **Sticky routing for critical reads**: read-after-write paths, balances, checkout and anything money-related always use the primary.
3. **GTID-based waiting**: record the GTID of the write, and make the replica wait until it has applied it.

```sql
-- On the primary: with session_track_gtids = OWN_GTID the server reports the GTID of your write
-- back to the client (or read it with @@GLOBAL.gtid_executed). Remember it.

-- On the replica before reading
SELECT WAIT_FOR_EXECUTED_GTID_SET('3E11FA47-...:1-5', 1);   -- wait up to 1 second; 0 = applied
```

4. **Semi-synchronous / Group Replication** reduces (but does not eliminate) lag effects.
5. Accept **eventual consistency** for non-critical reads (feeds, analytics, counts).

**🔹 Related anomalies:** **monotonic reads** (user sees newer data, then older data from a different replica) and **consistent prefix** violations. Pin a user to one replica to avoid them.

**🟩 TL;DR:** Replicas lag, so a read right after a write may be stale. Route post-write and critical reads to the primary, or wait for the GTID on the replica; tolerate staleness elsewhere.

**🟨 Key mappings:**

- Lag → `Seconds_Behind_Source`
- Read-your-writes → read from the primary briefly after a write
- GTID wait → `WAIT_FOR_EXECUTED_GTID_SET`
- Monotonic reads → stick a user to one replica
- Non-critical reads → eventual consistency is fine

---

### **🟢 Q78: What is the difference between OLTP and OLAP? Explain star schema, fact tables and dimension tables.**

**🟦 Polished answer:**

| | **OLTP** (Online Transaction Processing) | **OLAP** (Online Analytical Processing) |
|---|---|---|
| Purpose | Run the business (orders, payments) | Analyze the business (reports, BI) |
| Queries | Many short reads/writes by key | Few heavy scans, aggregations, joins |
| Schema | Normalized (3NF) | **Denormalized** (star/snowflake) |
| Data | Current, detailed | Historical, aggregated |
| Storage | Row-oriented (MySQL, PostgreSQL) | Often **columnar** (ClickHouse, BigQuery, Redshift, Snowflake) |
| Concurrency | Thousands of small transactions | Few analysts / jobs |

**🔹 Star schema:** one central **fact table** surrounded by **dimension tables**.

- **Fact table**: measurable events with numeric **measures** (quantity, revenue) and foreign keys to dimensions. Very large, append-mostly, defined by its **grain** (for example "one row per order line").
- **Dimension tables**: descriptive attributes used to filter and group (date, product, customer, store). Smaller, denormalized.
- **Snowflake schema**: dimensions further normalized (less redundancy, more joins).

```sql
CREATE TABLE dim_date    (date_key INT PRIMARY KEY, full_date DATE, month_no TINYINT, quarter_no TINYINT, year_no SMALLINT);
CREATE TABLE dim_product (product_key INT PRIMARY KEY, product_name VARCHAR(100), category VARCHAR(50));
CREATE TABLE fact_sales  (
  date_key INT, product_key INT, customer_key INT,
  quantity INT, revenue DECIMAL(12,2),
  INDEX (date_key), INDEX (product_key)
);

SELECT d.year_no, p.category, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_date d    ON d.date_key = f.date_key
JOIN dim_product p ON p.product_key = f.product_key
GROUP BY d.year_no, p.category;
```

💡 Do not run heavy analytics on the OLTP primary. Use a replica, or an ETL/ELT pipeline into a warehouse.

**🟩 TL;DR:** OLTP = many small transactions on normalized data. OLAP = heavy analytics on denormalized star schemas (facts + dimensions), usually in columnar stores.

**🟨 Key mappings:**

- OLTP → normalized, row store, short transactions
- OLAP → star schema, columnar, aggregations
- Fact → measures + foreign keys (defined by grain)
- Dimension → descriptive attributes
- ETL / ELT → move data from OLTP to the warehouse

---

### **🟢 Q79: What are Slowly Changing Dimensions (SCD Types 1, 2, 3)? Show how to implement SCD Type 2 in SQL.**

**🟦 Polished answer:**

A **Slowly Changing Dimension** handles attributes that change over time (a customer's city, an employee's department).

- **Type 1**: **overwrite** the old value. Simple, **no history**.
- **Type 2**: **add a new row** per change with validity dates and a current flag. **Full history** (the most common).
- **Type 3**: keep **previous value in an extra column** (`prev_city`). Limited history.

**🔹 SCD Type 2 table**

```sql
CREATE TABLE dim_customer_scd2 (
  customer_sk BIGINT PRIMARY KEY AUTO_INCREMENT,   -- surrogate key (one per version)
  customer_id INT NOT NULL,                        -- natural/business key
  city        VARCHAR(50),
  valid_from  DATE NOT NULL,
  valid_to    DATE NOT NULL DEFAULT '9999-12-31',
  is_current  TINYINT(1) NOT NULL DEFAULT 1,
  INDEX idx_cust_current (customer_id, is_current)
);

-- Customer 1 moves to Bengaluru: close the current row, insert the new version (one transaction)
START TRANSACTION;
UPDATE dim_customer_scd2
SET valid_to = CURDATE() - INTERVAL 1 DAY, is_current = 0
WHERE customer_id = 1 AND is_current = 1 AND city <> 'Bengaluru';

INSERT INTO dim_customer_scd2 (customer_id, city, valid_from)
SELECT 1, 'Bengaluru', CURDATE()
WHERE NOT EXISTS (SELECT 1 FROM dim_customer_scd2 WHERE customer_id = 1 AND is_current = 1);
COMMIT;

-- Point-in-time lookup: where did the customer live on 2025-06-01?
SELECT city FROM dim_customer_scd2
WHERE customer_id = 1 AND '2025-06-01' BETWEEN valid_from AND valid_to;
```

Facts should reference the **surrogate key** that was current at the event time, so history reports stay correct.

**🟩 TL;DR:** Type 1 overwrites, Type 2 versions rows with `valid_from` / `valid_to` / `is_current` (full history), Type 3 stores only the previous value.

**🟨 Key mappings:**

- Type 1 → overwrite, no history
- Type 2 → new row per change
- Type 3 → previous-value column
- Surrogate key → identifies a version
- Point-in-time → `date BETWEEN valid_from AND valid_to`

---

### **🟢 Q80: Soft delete vs hard delete: how do you design for auditing, history and data retention?**

**🟦 Polished answer:**

**🔹 Hard delete:** the row is physically removed. Simple and small, but **irreversible** and breaks history and audit trails.

**🔹 Soft delete:** mark the row as deleted (`deleted_at TIMESTAMP NULL` or `is_deleted`). Allows undo, auditing and referential history.

```sql
ALTER TABLE customers ADD COLUMN deleted_at DATETIME NULL, ADD INDEX idx_deleted (deleted_at);

UPDATE customers SET deleted_at = NOW() WHERE customer_id = 4;       -- soft delete
CREATE VIEW v_active_customers AS SELECT * FROM customers WHERE deleted_at IS NULL;
```

**🔹 Pitfalls of soft delete**

- Every query must remember `WHERE deleted_at IS NULL` (use a **view** or ORM default scope).
- **Unique constraints** conflict: a deleted email still blocks re-registration. Fix with a generated column or composite unique `(email, deleted_at)` (note: multiple `NULL` values are allowed in a unique index, so use a sentinel or generated "active email" column).
- Tables grow forever; indexes include dead rows. Plan **archiving/purging**.
- **Privacy laws** (GDPR "right to erasure") may require **real deletion** or anonymization.

**🔹 Audit / history alternatives**

- **Audit table + trigger** (see Q24): log old and new values, user and time.
- **History (temporal) table**: copy the old row version on each change (similar to SCD Type 2).
- **Event log / CDC**: capture changes from the binlog.

**🔹 Retention:** define per-table retention, partition by date, and purge or archive expired data automatically.

**🟩 TL;DR:** Soft delete (`deleted_at`) enables undo and audit but needs filtered views, careful unique constraints and an archiving plan; hard delete when law or storage requires it. Use audit/history tables for change tracking.

**🟨 Key mappings:**

- Soft delete → `deleted_at IS NULL` = active
- Unique key problem → deleted rows still occupy the key
- History → audit table, history table, CDC
- Compliance → real deletion / anonymization
- Retention → partition + purge

---

### **🟢 Q81: How do you detect overlapping date ranges (double bookings)?**

**🟦 Polished answer:**

Two ranges **overlap** when **each starts before the other ends**: `a.start < b.end AND b.start < a.end` (use `<=` if the end day is inclusive).

```sql
CREATE TABLE bookings (
  booking_id INT PRIMARY KEY AUTO_INCREMENT,
  room_id    INT NOT NULL,
  check_in   DATE NOT NULL,
  check_out  DATE NOT NULL,           -- exclusive checkout day
  INDEX idx_room_dates (room_id, check_in, check_out)
);
INSERT INTO bookings (room_id, check_in, check_out) VALUES
 (1,'2026-03-01','2026-03-05'),(1,'2026-03-04','2026-03-08'),(1,'2026-03-10','2026-03-12');

-- 1) Find all conflicting pairs (each pair once)
SELECT a.booking_id AS booking_a, b.booking_id AS booking_b, a.room_id
FROM bookings a
JOIN bookings b
  ON a.room_id = b.room_id
 AND a.booking_id < b.booking_id
 AND a.check_in  < b.check_out
 AND b.check_in  < a.check_out;                      -- returns (1, 2)

-- 2) Check before inserting a new booking (2026-03-06 to 2026-03-09 for room 1)
SELECT COUNT(*) AS conflicts
FROM bookings
WHERE room_id = 1 AND check_in < '2026-03-09' AND check_out > '2026-03-06';
```

**🔹 Concurrency warning:** "check then insert" is a **race** (write skew, Q72). Two requests can both see zero conflicts. Fix it by **locking the room row** (`SELECT ... FROM rooms WHERE room_id = 1 FOR UPDATE`) inside the transaction before checking, or by using a **slot table** with a unique `(room_id, night)` row per day so the database rejects duplicates.

**🔹 Also useful:** merging overlapping intervals (gaps-and-islands with a running `MAX(end)` and `LAG`).

**🟩 TL;DR:** Overlap test = `a.start < b.end AND b.start < a.end`. Use a self-join to list conflicts, and lock a parent row or use per-day unique slots to prevent concurrent double bookings.

**🟨 Key mappings:**

- Overlap condition → `a.start < b.end AND b.start < a.end`
- Pair once → `a.id < b.id`
- Check-then-insert → race condition
- Prevention → row lock or unique `(room_id, night)` slots

---

### **🟢 Q82: How do you find missing numbers (gaps) in a sequence of IDs?**

**🟦 Polished answer:**

**🔹 Method 1: `LEAD` to find where a gap starts**

```sql
CREATE TABLE invoices (invoice_no INT PRIMARY KEY);
INSERT INTO invoices VALUES (1),(2),(3),(6),(7),(10);

SELECT invoice_no + 1       AS gap_start,
       next_no - 1          AS gap_end,
       next_no - invoice_no - 1 AS missing_count
FROM (
  SELECT invoice_no, LEAD(invoice_no) OVER (ORDER BY invoice_no) AS next_no
  FROM invoices
) t
WHERE next_no - invoice_no > 1;
-- gaps: 4-5 and 8-9
```

**🔹 Method 2: anti-join against a generated number series** (lists each missing id)

```sql
WITH RECURSIVE seq AS (
  SELECT MIN(invoice_no) AS n FROM invoices
  UNION ALL
  SELECT n + 1 FROM seq WHERE n < (SELECT MAX(invoice_no) FROM invoices)
)
SELECT s.n AS missing_no
FROM seq s
LEFT JOIN invoices i ON i.invoice_no = s.n
WHERE i.invoice_no IS NULL;
```

**🔹 Method 3: self-join, with no window functions**

```sql
SELECT a.invoice_no + 1 AS missing_start
FROM invoices a
LEFT JOIN invoices b ON b.invoice_no = a.invoice_no + 1
WHERE b.invoice_no IS NULL AND a.invoice_no < (SELECT MAX(invoice_no) FROM invoices);
```

⚠️ Remember the recursion depth limit (`cte_max_recursion_depth`) for big ranges. Method 1 needs no series and is the most scalable.

**🟩 TL;DR:** Use `LEAD(id) OVER (ORDER BY id)` and report rows where `next - id > 1`. To list every missing id, anti-join against a recursive number series.

**🟨 Key mappings:**

- Gap detection → `LEAD(id) - id > 1`
- Gap range → `id + 1` to `next - 1`
- Every missing value → series `LEFT JOIN ... IS NULL`
- Depth limit → `cte_max_recursion_depth`

---

### **🟢 Q83: How do you compute percentiles and "top X percent" with `PERCENT_RANK`, `CUME_DIST` and `NTILE`?**

**🟦 Polished answer:**

- **`PERCENT_RANK()`** = `(rank - 1) / (rows - 1)`, ranging 0 to 1 (the first row is 0).
- **`CUME_DIST()`** = share of rows with a value **less than or equal to** the current one (the last row is 1).
- **`NTILE(n)`** = splits rows into `n` equal buckets (quartiles `NTILE(4)`, deciles `NTILE(10)`).

```sql
-- Customer spending percentile
WITH spend AS (
  SELECT customer_id, SUM(amount) AS total
  FROM orders WHERE status <> 'CANCELLED'
  GROUP BY customer_id
)
SELECT customer_id, total,
       ROUND(PERCENT_RANK() OVER (ORDER BY total), 2) AS pct_rank,
       ROUND(CUME_DIST()    OVER (ORDER BY total), 2) AS cume_dist,
       NTILE(4)             OVER (ORDER BY total DESC) AS quartile      -- 1 = top spenders
FROM spend;

-- Top 10 percent of employees by salary
SELECT emp_name, salary
FROM (SELECT emp_name, salary, CUME_DIST() OVER (ORDER BY salary DESC) AS cd FROM employees) t
WHERE cd <= 0.10;

-- 90th percentile (nearest-rank method): smallest value where cume_dist >= 0.9
SELECT MIN(salary) AS p90_salary
FROM (SELECT salary, CUME_DIST() OVER (ORDER BY salary) AS cd FROM employees) t
WHERE cd >= 0.90;
```

⚠️ `NTILE` puts ties in **different buckets** and uneven group sizes get the extra rows in the first buckets. `CUME_DIST` keeps ties together. MySQL has no built-in `PERCENTILE_CONT`, so emulate with the nearest-rank method above or interpolate manually.

**🟩 TL;DR:** `PERCENT_RANK` = relative position (0 to 1), `CUME_DIST` = fraction at or below, `NTILE(n)` = equal-size buckets. Percentile value = `MIN(value) WHERE CUME_DIST >= p`.

**🟨 Key mappings:**

- `PERCENT_RANK` → (rank - 1) / (rows - 1)
- `CUME_DIST` → rows ≤ current / total rows
- `NTILE(4)` → quartiles
- Percentile value → smallest value with `cume_dist >= p`
- No `PERCENTILE_CONT` in MySQL

---

### **🟢 Q84: How do you sessionize events (group a user's events into sessions after 30 minutes of inactivity)?**

**🟦 Polished answer:**

Idea: flag the **start of a new session** when the gap from the user's previous event exceeds 30 minutes, then take a **running sum of the flags** as the session number.

```sql
CREATE TABLE events_log (user_id INT, event_time DATETIME, page VARCHAR(50));
INSERT INTO events_log VALUES
 (1,'2026-03-01 10:00:00','home'),(1,'2026-03-01 10:10:00','search'),
 (1,'2026-03-01 11:30:00','home'),(1,'2026-03-01 11:35:00','cart'),
 (2,'2026-03-01 09:00:00','home');

WITH flagged AS (
  SELECT user_id, event_time, page,
         CASE WHEN TIMESTAMPDIFF(MINUTE,
                    LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time),
                    event_time) > 30
                OR LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time) IS NULL
              THEN 1 ELSE 0 END AS is_new_session
  FROM events_log
),
sessions AS (
  SELECT *, SUM(is_new_session) OVER (PARTITION BY user_id ORDER BY event_time
                                      ROWS UNBOUNDED PRECEDING) AS session_no
  FROM flagged
)
SELECT user_id, session_no,
       MIN(event_time) AS session_start,
       MAX(event_time) AS session_end,
       COUNT(*)        AS events,
       TIMESTAMPDIFF(MINUTE, MIN(event_time), MAX(event_time)) AS duration_min
FROM sessions
GROUP BY user_id, session_no;
```

User 1 gets two sessions (10:00 to 10:10 and 11:30 to 11:35).

**🔹 Pattern name:** "flag + running sum", the same technique used for gaps-and-islands (Q22) and any "start a new group when condition X" problem.

⚠️ `LAG` returns `NULL` for the first event, so the first event must be flagged as a new session explicitly. Use `TIMESTAMPDIFF` on the same time zone for all events.

**🟩 TL;DR:** `LAG(event_time)` gap > threshold → flag = 1; `SUM(flag) OVER (...)` gives the session number; then `GROUP BY user_id, session_no`.

**🟨 Key mappings:**

- New session → gap > 30 min or first event
- Session id → running `SUM` of flags
- Pattern → flag + cumulative sum
- First event → `LAG` is `NULL`, flag it

---

### **🟢 Q85: How do you build a conversion funnel analysis (step-by-step drop-off)?**

**🟦 Polished answer:**

A funnel shows how many users reach each step (view → cart → purchase) and the **drop-off** between steps. Count **distinct users per step**, ideally with a rule that steps occur **in order**.

```sql
CREATE TABLE funnel_events (user_id INT, step VARCHAR(20), event_time DATETIME);
INSERT INTO funnel_events VALUES
 (1,'view','2026-03-01 10:00'),(1,'cart','2026-03-01 10:05'),(1,'purchase','2026-03-01 10:20'),
 (2,'view','2026-03-01 11:00'),(2,'cart','2026-03-01 11:10'),
 (3,'view','2026-03-01 12:00'),(4,'cart','2026-03-01 13:00');

-- Per user: first time reaching each step
WITH u AS (
  SELECT user_id,
         MIN(CASE WHEN step = 'view'     THEN event_time END) AS t_view,
         MIN(CASE WHEN step = 'cart'     THEN event_time END) AS t_cart,
         MIN(CASE WHEN step = 'purchase' THEN event_time END) AS t_purchase
  FROM funnel_events
  GROUP BY user_id
)
SELECT COUNT(t_view)                                                              AS viewed,
       SUM(t_cart     IS NOT NULL AND t_cart     >= t_view)                        AS carted,
       SUM(t_purchase IS NOT NULL AND t_purchase >= t_cart AND t_cart >= t_view)   AS purchased,
       ROUND(100 * SUM(t_cart IS NOT NULL AND t_cart >= t_view) / COUNT(t_view), 1)   AS view_to_cart_pct,
       ROUND(100 * SUM(t_purchase IS NOT NULL AND t_purchase >= t_cart AND t_cart >= t_view)
                 / NULLIF(SUM(t_cart IS NOT NULL AND t_cart >= t_view), 0), 1)     AS cart_to_buy_pct
FROM u;
-- viewed = 3 (users 1,2,3), carted = 2 (1,2), purchased = 1 (user 1)
```

**🔹 Notes**

- Pivot with `MIN(CASE ...)` (Q23) to get one row per user, then compare timestamps for **ordering**.
- User 4 (cart without view) is excluded because the funnel starts at `view`.
- Add a **time window** (`t_purchase <= t_view + INTERVAL 7 DAY`) for conversion within 7 days.
- Segment by cohort (campaign, device) with `GROUP BY`.

**🟩 TL;DR:** Pivot each user's first timestamp per step with `MIN(CASE ...)`, enforce order with timestamp comparisons, count users per step, then compute step-to-step percentages.

**🟨 Key mappings:**

- One row per user → `MIN(CASE WHEN step = ...)`
- Order check → `t_next >= t_prev`
- Step count → `SUM(condition)`
- Conversion % → next step / previous step
- Time window → `<= t_start + INTERVAL n DAY`

---

### **🟢 Q86: How do you find each customer's first and second purchase, time between orders, and repeat customers?**

**🟦 Polished answer:**

```sql
-- First order per customer
SELECT order_id, customer_id, order_date, amount
FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS rn
  FROM orders o
) t
WHERE rn = 1;

-- Second order (customers who bought at least twice)
SELECT customer_id, order_date AS second_order_date
FROM (
  SELECT customer_id, order_date,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS rn
  FROM orders
) t
WHERE rn = 2;

-- Days since the previous order, and the average gap per customer
SELECT customer_id, order_id, order_date,
       DATEDIFF(order_date, LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date, order_id)) AS days_since_prev
FROM orders;

-- Repeat-customer rate
SELECT ROUND(100 * SUM(order_cnt >= 2) / COUNT(*), 1) AS repeat_customer_pct
FROM (SELECT customer_id, COUNT(*) AS order_cnt FROM orders GROUP BY customer_id) c;

-- Customers whose FIRST order was in January 2026 and who came back within 30 days
WITH f AS (
  SELECT customer_id, MIN(order_date) AS first_dt FROM orders GROUP BY customer_id
)
SELECT f.customer_id
FROM f
WHERE f.first_dt BETWEEN '2026-01-01' AND '2026-01-31'
  AND EXISTS (SELECT 1 FROM orders o
              WHERE o.customer_id = f.customer_id
                AND o.order_date > f.first_dt
                AND o.order_date <= f.first_dt + INTERVAL 30 DAY);
```

💡 Always include a **tie-breaker** (`order_id`) in `ORDER BY` so `ROW_NUMBER` is deterministic when a customer has two orders on the same date.

**🟩 TL;DR:** `ROW_NUMBER() OVER (PARTITION BY customer ORDER BY date, id)` → `rn = 1` first, `rn = 2` second. `LAG` + `DATEDIFF` gives the gap between orders. Repeat rate = share with `COUNT(*) >= 2`.

**🟨 Key mappings:**

- Nth purchase → `ROW_NUMBER() ... WHERE rn = N`
- Time between → `DATEDIFF(date, LAG(date))`
- Repeat customer → `COUNT(*) >= 2`
- Determinism → add `order_id` to `ORDER BY`

---

### **🟢 Q87: How do you compute a rolling 7-day total/average by calendar days (using `RANGE` with `INTERVAL`)?**

**🟦 Polished answer:**

A `ROWS` frame counts **rows**, which is wrong if some days have no data or several rows. A **`RANGE` frame with `INTERVAL`** works on **actual date values**, so it is correct for irregular data (MySQL 8.0 supports this for temporal `ORDER BY` columns).

```sql
-- Daily revenue first (one row per day)
WITH daily AS (
  SELECT order_date, SUM(amount) AS revenue
  FROM orders
  WHERE status <> 'CANCELLED'
  GROUP BY order_date
)
SELECT order_date, revenue,
       SUM(revenue) OVER (
         ORDER BY order_date
         RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW
       ) AS rolling_7d_revenue,
       ROUND(AVG(revenue) OVER (
         ORDER BY order_date
         RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW
       ), 2) AS rolling_7d_avg_of_active_days
FROM daily;
```

**🔹 Alternatives and notes**

- **Calendar-correct average** (days with no sales count as zero): left-join the daily data to a calendar first (Q32), then use `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.
- Without windows: a self-join `ON d2.order_date BETWEEN d1.order_date - INTERVAL 6 DAY AND d1.order_date`.
- "Rolling 7-day active users" needs `COUNT(DISTINCT user_id)` over a date window, which window functions do **not** support. Use a self-join or a pre-built calendar join:

```sql
SELECT c.dt, COUNT(DISTINCT l.user_id) AS wau
FROM calendar c
LEFT JOIN logins l ON l.login_date BETWEEN c.dt - INTERVAL 6 DAY AND c.dt
GROUP BY c.dt;
```

**🟩 TL;DR:** Use `RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW` for date-based windows. Use calendar + `ROWS` frame if empty days must count as zero. `COUNT(DISTINCT)` windows need a self-join.

**🟨 Key mappings:**

- `ROWS n PRECEDING` → n physical rows
- `RANGE INTERVAL n DAY PRECEDING` → n calendar days
- Empty days as zero → calendar `LEFT JOIN` first
- Rolling distinct count → self-join on date range

---

### **🟢 Q88: How do you detect trends (values increasing for N consecutive periods) using `LAG`?**

**🟦 Polished answer:**

**Goal:** find customers whose **monthly spend increased 3 months in a row**.

```sql
WITH monthly AS (
  SELECT customer_id,
         DATE_SUB(order_date, INTERVAL DAYOFMONTH(order_date) - 1 DAY) AS month_start,   -- a real DATE
         SUM(amount) AS spend
  FROM orders
  WHERE status <> 'CANCELLED'
  GROUP BY customer_id, month_start
),
flags AS (
  SELECT customer_id, month_start, spend,
         CASE WHEN spend > LAG(spend)       OVER w
               AND month_start = LAG(month_start) OVER w + INTERVAL 1 MONTH   -- consecutive month
              THEN 1 ELSE 0 END AS is_up
  FROM monthly
  WINDOW w AS (PARTITION BY customer_id ORDER BY month_start)
),
streaks AS (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY month_start)
       - SUM(is_up)   OVER (PARTITION BY customer_id ORDER BY month_start) AS grp
  FROM flags
)
SELECT customer_id, MIN(month_start) AS streak_start_month, COUNT(*) AS up_months
FROM streaks
WHERE is_up = 1
GROUP BY customer_id, grp
HAVING COUNT(*) >= 2;           -- 2 consecutive increases = 3 months rising
```

**🔹 Simpler fixed-length version (exactly "3 months up")**

```sql
SELECT DISTINCT customer_id
FROM (
  SELECT customer_id, spend,
         LAG(spend, 1) OVER w AS p1, LAG(spend, 2) OVER w AS p2
  FROM monthly WINDOW w AS (PARTITION BY customer_id ORDER BY month_start)
) t
WHERE spend > p1 AND p1 > p2;
```

⚠️ Confirm that months are **consecutive** (use a calendar join, or compare dates as above); otherwise missing months silently join non-adjacent rows.

**🟩 TL;DR:** Fixed N: compare `LAG(x, 1)` and `LAG(x, 2)`. Any length: flag increases, then use the `ROW_NUMBER() - running SUM(flag)` trick to label streaks.

**🟨 Key mappings:**

- Compare with previous → `LAG(metric)`
- Fixed streak → chain of `LAG(n)` comparisons
- Variable streak → `row_number - SUM(flag)` as group id
- Missing periods → calendar join or date check

---

### **🟢 Q89: How do you aggregate rows into a string or JSON array (`GROUP_CONCAT`, `JSON_ARRAYAGG`)? What are the limits?**

**🟦 Polished answer:**

```sql
-- Comma-separated list of employees per department, ordered
SELECT d.dept_name,
       GROUP_CONCAT(e.emp_name ORDER BY e.salary DESC SEPARATOR ', ') AS employees,
       GROUP_CONCAT(DISTINCT YEAR(e.hire_date) ORDER BY YEAR(e.hire_date)) AS hire_years
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_id, d.dept_name;

-- JSON array / object per group (8.0)
SELECT d.dept_name,
       JSON_ARRAYAGG(e.emp_name)                                AS names_json,
       JSON_OBJECTAGG(e.emp_name, e.salary)                      AS salary_map
FROM departments d
JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_name;
```

**🔹 Limits and gotchas**

- **`group_concat_max_len`** (default **1024 bytes**) silently **truncates** the result. Increase it: `SET SESSION group_concat_max_len = 1000000;`.
- `NULL` values are skipped by `GROUP_CONCAT`; if all are `NULL` the result is `NULL`.
- `DISTINCT` and `ORDER BY` can be placed **inside** the function.
- Concatenated strings are **not first normal form**; use them only for **presentation or reporting**, never to store lists in a column.
- For huge groups, return rows and let the application build the list.

**🔹 Typical interview use:** "list all products in each order", "students per course", "find departments whose employee list contains X" (better done with a join).

**🟩 TL;DR:** `GROUP_CONCAT(col ORDER BY x SEPARATOR ', ')` builds strings per group; `JSON_ARRAYAGG` / `JSON_OBJECTAGG` build JSON. Raise `group_concat_max_len` to avoid silent truncation.

**🟨 Key mappings:**

- `GROUP_CONCAT` → string per group
- `JSON_ARRAYAGG` → JSON array per group
- Default limit → 1024 bytes (`group_concat_max_len`)
- `NULL`s → ignored
- Not for storage → violates 1NF

---

### **🟢 Q90: How do you split a comma-separated string into rows (and why is storing CSV in a column a bad idea)?**

**🟦 Polished answer:**

Storing `'java,sql,python'` in one column breaks **1NF**: you cannot index, join or constrain individual values. The proper design is a **child table** (`user_skills`). But legacy data happens, and interviewers ask how to **split it**.

**🔹 Method 1: `JSON_TABLE` (clean, 8.0.4+)**

```sql
CREATE TABLE candidates (candidate_id INT PRIMARY KEY, name VARCHAR(50), skills VARCHAR(200));
INSERT INTO candidates VALUES (1,'Ravi','java,sql,python'),(2,'Sneha','sql,spark');

SELECT c.candidate_id, c.name, TRIM(j.skill) AS skill
FROM candidates c,
     JSON_TABLE(
       CONCAT('["', REPLACE(c.skills, ',', '","'), '"]'),
       '$[*]' COLUMNS (skill VARCHAR(50) PATH '$')
     ) AS j;
```

**🔹 Method 2: numbers table / recursive CTE with `SUBSTRING_INDEX`**

```sql
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 20)
SELECT c.candidate_id, c.name,
       SUBSTRING_INDEX(SUBSTRING_INDEX(c.skills, ',', n.i), ',', -1) AS skill
FROM candidates c
JOIN n ON n.i <= 1 + LENGTH(c.skills) - LENGTH(REPLACE(c.skills, ',', ''));   -- number of tokens
```

**🔹 Reverse operation:** rows to string → `GROUP_CONCAT` (Q89).

**🔹 Fix the design**

```sql
CREATE TABLE candidate_skills (
  candidate_id INT, skill VARCHAR(50),
  PRIMARY KEY (candidate_id, skill),
  FOREIGN KEY (candidate_id) REFERENCES candidates(candidate_id)
);
```

⚠️ `FIND_IN_SET('sql', skills)` works for lookup but **cannot use an index** (full scan).

**🟩 TL;DR:** Split with `JSON_TABLE` (convert the CSV to a JSON array) or a number series + `SUBSTRING_INDEX`. Better: normalize into a child table.

**🟨 Key mappings:**

- CSV in a column → violates 1NF
- Split → `JSON_TABLE` or numbers + `SUBSTRING_INDEX`
- Token count → `LENGTH(s) - LENGTH(REPLACE(s, ',', '')) + 1`
- `FIND_IN_SET` → no index
- Proper fix → child table

---

### **🟢 Q91: `DISTINCT` vs `GROUP BY`: what is the difference, and what are the pitfalls?**

**🟦 Polished answer:**

- **`DISTINCT`** removes duplicate **rows** from the final select list.
- **`GROUP BY`** forms **groups** so you can apply **aggregates** per group (and, as a side effect, returns one row per group).

```sql
SELECT DISTINCT dept_id FROM employees;           -- unique departments
SELECT dept_id FROM employees GROUP BY dept_id;   -- same result (MySQL 8 usually uses the same plan)
SELECT dept_id, COUNT(*) FROM employees GROUP BY dept_id;   -- DISTINCT cannot do this

SELECT COUNT(DISTINCT dept_id, manager_id) FROM employees;  -- distinct combinations (rows with NULL are ignored)
```

**🔹 Key points**

- Without aggregates, both give the same result and are generally the same speed.
- `DISTINCT` applies to the **whole row** of the select list, not just the first column: `SELECT DISTINCT a, b` is unique `(a, b)` pairs.
- Both treat `NULL`s as equal (one group of `NULL`).
- Since MySQL 8.0 `GROUP BY` **no longer sorts implicitly**; add `ORDER BY` if you need order (in 5.7 it sorted by the group columns).
- Both can require a **temporary table or filesort**, so an index on the grouped column helps (`Using index for group-by`).

**🔹 The biggest pitfall:** using `DISTINCT` to **hide duplicates caused by a bad join** (a fan-out; see Q92). It makes the output look right while the underlying aggregates (`SUM`, `COUNT`) are already wrong, and it costs performance.

**🟩 TL;DR:** `DISTINCT` = de-duplicate output rows; `GROUP BY` = group for aggregation. Without aggregates they are equivalent. Do not use `DISTINCT` as a band-aid for join duplication.

**🟨 Key mappings:**

- `DISTINCT` → whole select-list uniqueness
- `GROUP BY` → groups + aggregates
- 8.0 → no implicit sort after `GROUP BY`
- `NULL`s → treated as one group
- Anti-pattern → `DISTINCT` to mask join duplicates

---

### **🟢 Q92: What is a join "fan-out" (double counting) and how do you avoid wrong totals when joining one-to-many tables?**

**🟦 Polished answer:**

When you join a table to **two one-to-many tables** (or one-to-many and then aggregate the "one" side), each row is **repeated** per matching child, so `SUM` and `COUNT` are **inflated**.

```sql
-- Wrong: orders.amount is repeated once per order item
SELECT c.customer_id,
       SUM(o.amount) AS total_spent,          -- ❌ inflated when an order has several items
       COUNT(oi.product_id) AS items
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
GROUP BY c.customer_id;
-- Customer 3's order #5 has 2 items, so its 90000 is counted twice (180000)
```

**🔹 Fix 1: aggregate each child table to the join grain before joining**

```sql
SELECT c.customer_id,
       COALESCE(o.total_spent, 0) AS total_spent,
       COALESCE(i.items, 0)       AS items
FROM customers c
LEFT JOIN (SELECT customer_id, SUM(amount) AS total_spent
           FROM orders GROUP BY customer_id) o ON o.customer_id = c.customer_id
LEFT JOIN (SELECT o2.customer_id, SUM(oi.quantity) AS items
           FROM orders o2 JOIN order_items oi ON oi.order_id = o2.order_id
           GROUP BY o2.customer_id) i ON i.customer_id = c.customer_id;
```

**🔹 Fix 2: use `COUNT(DISTINCT ...)`** where valid, or **window/ordering tricks**, but they do not fix `SUM`.
**🔹 Fix 3: use correlated subqueries or `EXISTS`** when you only need a flag.

**🔹 Detection habit:** compare `COUNT(*)` before and after each join and check the **grain** (one row per what?) of every table. Also verify that totals equal a simple aggregate over the base table.

⚠️ Adding `DISTINCT` to the outer `SELECT` does **not** fix the inflated `SUM`.

**🟩 TL;DR:** Joining several one-to-many tables multiplies rows and inflates `SUM`/`COUNT`. Pre-aggregate each child to the parent's grain in subqueries or CTEs, then join.

**🟨 Key mappings:**

- Fan-out → one-to-many join repeats parent values
- Fix → aggregate before joining
- `DISTINCT` → does not fix inflated sums
- Check → row counts and grain at each join

---

### **🟢 Q93: Write a bank-transfer stored procedure that is atomic, safe from deadlocks and retry-friendly.**

**🟦 Polished answer:**

Requirements: **debit and credit succeed together**, no negative balance, no lost updates, and **no deadlock** when two transfers cross (A→B and B→A at the same time).

Key tricks: wrap in a transaction, **lock both rows in a consistent order** (lowest id first) with `FOR UPDATE`, validate, then update; roll back on any error.

```sql
DELIMITER $$
CREATE PROCEDURE sp_transfer(IN p_from INT, IN p_to INT, IN p_amount DECIMAL(12,2))
BEGIN
  DECLARE v_balance DECIMAL(12,2);
  DECLARE v_other   DECIMAL(12,2);

  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    RESIGNAL;
  END;

  IF p_amount <= 0 OR p_from = p_to THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Invalid transfer';
  END IF;

  START TRANSACTION;

  -- Lock BOTH rows in a fixed order (smaller id first) to prevent deadlocks
  IF p_from < p_to THEN
    SELECT balance INTO v_balance FROM accounts WHERE account_id = p_from FOR UPDATE;
    SELECT balance INTO v_other   FROM accounts WHERE account_id = p_to   FOR UPDATE;
  ELSE
    SELECT balance INTO v_other   FROM accounts WHERE account_id = p_to   FOR UPDATE;
    SELECT balance INTO v_balance FROM accounts WHERE account_id = p_from FOR UPDATE;
  END IF;

  IF v_balance IS NULL OR v_other IS NULL THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Account not found';
  END IF;

  IF v_balance < p_amount THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient funds';
  END IF;

  UPDATE accounts SET balance = balance - p_amount WHERE account_id = p_from;
  UPDATE accounts SET balance = balance + p_amount WHERE account_id = p_to;

  INSERT INTO transactions (account_id, amount) VALUES (p_from, -p_amount), (p_to, p_amount);  -- ledger table from Q7
  COMMIT;
END$$
DELIMITER ;

CALL sp_transfer(1, 2, 500);
```

**🔹 Why each piece**

- `FOR UPDATE` on both rows (taken one at a time, in id order) → no concurrent change between check and write.
- **Consistent lock order** → removes the classic deadlock cycle.
- `EXIT HANDLER` + `ROLLBACK` + `RESIGNAL` → no partial transfer.
- The app should still **retry on error 1213 / 1205** and pass an **idempotency key** (Q73) so a retry never double-charges.
- The `CHECK (balance >= 0)` constraint (Q7) is a last-line safety net.

**🟩 TL;DR:** Transaction + lock both accounts in id order with `SELECT ... FOR UPDATE` + validate + two updates + ledger insert, with an `EXIT HANDLER` that rolls back. Retry on deadlock and use idempotency keys.

**🟨 Key mappings:**

- Atomicity → `START TRANSACTION ... COMMIT` + rollback handler
- Deadlock avoidance → lock in consistent order
- No lost update → `FOR UPDATE`
- Safety net → `CHECK (balance >= 0)`
- Retries → handle 1213 / 1205 + idempotency key

---

### **🟢 Q94: How do you build a safe job queue or seat/ticket allocation in MySQL with `SELECT ... FOR UPDATE SKIP LOCKED`?**

**🟦 Polished answer:**

Multiple workers must claim **different** jobs without blocking each other or processing the same job twice. MySQL 8.0 provides **`SKIP LOCKED`** (skip rows locked by others) and **`NOWAIT`** (fail immediately instead of waiting).

```sql
CREATE TABLE jobs (
  job_id     BIGINT PRIMARY KEY AUTO_INCREMENT,
  payload    JSON NOT NULL,
  status     ENUM('PENDING','RUNNING','DONE','FAILED') NOT NULL DEFAULT 'PENDING',
  locked_by  VARCHAR(50) NULL,
  locked_at  DATETIME NULL,
  INDEX idx_status_id (status, job_id)
);

-- Worker claims up to 5 jobs atomically
START TRANSACTION;
SELECT job_id FROM jobs
WHERE status = 'PENDING'
ORDER BY job_id
LIMIT 5
FOR UPDATE SKIP LOCKED;                     -- other workers skip these rows instead of waiting

UPDATE jobs SET status = 'RUNNING', locked_by = 'worker-7', locked_at = NOW()
WHERE job_id IN (/* ids returned above */);
COMMIT;                                     -- short transaction: lock held only while claiming

-- ... process the jobs outside the transaction, then:
UPDATE jobs SET status = 'DONE' WHERE job_id = ?;
```

**🔹 Seat / ticket allocation:** `SELECT seat_id FROM seats WHERE event_id = 9 AND status = 'FREE' LIMIT 1 FOR UPDATE SKIP LOCKED;`, then mark it `HELD` (with an expiry) in the same transaction.

**🔹 Reliability details**

- Keep the claim transaction **tiny**, and process work **after commit**.
- Add a **visibility timeout**: a reaper resets `RUNNING` jobs whose `locked_at` is older than N minutes (worker crashed).
- Make job handlers **idempotent** (Q73); delivery is at-least-once.
- An index on `(status, job_id)` is essential, or the lock scan touches many rows.
- At high scale use a real queue (Kafka, SQS, RabbitMQ).

**🟩 TL;DR:** `SELECT ... ORDER BY id LIMIT n FOR UPDATE SKIP LOCKED` lets workers claim distinct rows without blocking. Commit fast, add a timeout reaper, and keep handlers idempotent.

**🟨 Key mappings:**

- `SKIP LOCKED` → ignore rows locked by others
- `NOWAIT` → error instead of waiting
- Claim → short transaction
- Crash recovery → visibility timeout / reaper
- Index → `(status, id)`

---

### **🟢 Q95: Design a social "follow" system and write queries for followers, mutual follows and friend suggestions.**

**🟦 Polished answer:**

A follow is a **directed many-to-many** relationship between users, stored as an **edge table**.

```sql
CREATE TABLE users (user_id INT PRIMARY KEY AUTO_INCREMENT, username VARCHAR(50) UNIQUE NOT NULL);

CREATE TABLE follows (
  follower_id INT NOT NULL,
  followee_id INT NOT NULL,
  created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (follower_id, followee_id),            -- prevents duplicate follows; serves "who do I follow"
  INDEX idx_followee (followee_id, follower_id),     -- serves "who follows me"
  CONSTRAINT chk_no_self CHECK (follower_id <> followee_id),
  FOREIGN KEY (follower_id) REFERENCES users(user_id),
  FOREIGN KEY (followee_id) REFERENCES users(user_id)
);

-- Followers and following counts
SELECT u.user_id,
       (SELECT COUNT(*) FROM follows WHERE followee_id = u.user_id) AS followers,
       (SELECT COUNT(*) FROM follows WHERE follower_id = u.user_id) AS following
FROM users u;

-- Mutual follows (friends): A follows B AND B follows A (each pair once)
SELECT f1.follower_id AS user_a, f1.followee_id AS user_b
FROM follows f1
JOIN follows f2 ON f2.follower_id = f1.followee_id AND f2.followee_id = f1.follower_id
WHERE f1.follower_id < f1.followee_id;

-- Friend suggestions for user 1: people followed by the people user 1 follows (friends of friends)
SELECT f2.followee_id AS suggested_user, COUNT(*) AS mutual_connections
FROM follows f1
JOIN follows f2 ON f2.follower_id = f1.followee_id
WHERE f1.follower_id = 1
  AND f2.followee_id <> 1
  AND NOT EXISTS (SELECT 1 FROM follows x WHERE x.follower_id = 1 AND x.followee_id = f2.followee_id)
GROUP BY f2.followee_id
ORDER BY mutual_connections DESC
LIMIT 10;
```

**🔹 Scaling notes**

- Store **denormalized counters** (`followers_count`) updated asynchronously, since `COUNT(*)` over millions of edges is slow.
- **Celebrity problem**: users with millions of followers cause hot rows and fan-out on write. Use hybrid feed generation (fan-out on read for celebrities).
- Very graph-heavy workloads (multi-hop traversals) may justify a graph database.
- Shard the `follows` table by `follower_id`, with a second copy by `followee_id` for reverse lookups.

**🟩 TL;DR:** Edge table `follows(follower_id, followee_id)` with the PK for "following" lookups and a reverse index for "followers". Mutual = self-join on the swapped columns; suggestions = friends of friends minus existing follows.

**🟨 Key mappings:**

- Directed M:N → edge table with composite PK
- Reverse index → `(followee_id, follower_id)`
- Mutual → join on swapped columns, `a < b`
- Suggestions → 2-hop join + `NOT EXISTS`
- Scale → denormalized counters, hybrid fan-out

---

### **🟢 Q96: How do you store hierarchical data (trees) in SQL? Compare adjacency list, materialized path, nested sets and closure table.**

**🟦 Polished answer:**

| Model | Structure | Read subtree | Move subtree | Notes |
|---|---|---|---|---|
| **Adjacency list** | `parent_id` column | Recursive CTE | Easy (change one parent) | Simplest, works well with MySQL 8 recursive CTEs |
| **Materialized path** | `path = '/1/4/9/'` | `LIKE '/1/4/%'` (index prefix) | Update all descendants' paths | Easy reads, cheap breadcrumbs |
| **Nested sets** | `lft`, `rgt` numbers | `lft BETWEEN ...` (very fast) | Expensive (renumber many rows) | Read-heavy, rarely changing trees |
| **Closure table** | Separate table of all ancestor-descendant pairs with depth | Simple join | Moderate | Flexible, fast queries, extra storage |

```sql
-- Adjacency list (categories)
CREATE TABLE categories (
  category_id INT PRIMARY KEY AUTO_INCREMENT,
  name        VARCHAR(50) NOT NULL,
  parent_id   INT NULL,
  FOREIGN KEY (parent_id) REFERENCES categories(category_id)
);

-- All descendants of category 1 (recursive CTE)
WITH RECURSIVE tree AS (
  SELECT category_id, name, parent_id, 0 AS depth FROM categories WHERE category_id = 1
  UNION ALL
  SELECT c.category_id, c.name, c.parent_id, t.depth + 1
  FROM categories c JOIN tree t ON c.parent_id = t.category_id
)
SELECT * FROM tree;

-- Closure table
CREATE TABLE category_closure (
  ancestor_id   INT, descendant_id INT, depth INT,
  PRIMARY KEY (ancestor_id, descendant_id),
  INDEX idx_desc (descendant_id)
);
-- All descendants of 1:   SELECT descendant_id FROM category_closure WHERE ancestor_id = 1 AND depth > 0;
-- All ancestors of 9:     SELECT ancestor_id  FROM category_closure WHERE descendant_id = 9 AND depth > 0;
```

**🔹 Choosing:** default to the **adjacency list + recursive CTE** in MySQL 8. Use a **closure table** for frequent subtree/ancestor queries on large trees, **materialized path** for simple breadcrumbs, and **nested sets** only for read-mostly trees.

**🟩 TL;DR:** Adjacency list (`parent_id` + recursive CTE) is the simple default. Closure table gives the fastest flexible queries; materialized path and nested sets are read-optimized with costlier updates.

**🟨 Key mappings:**

- Adjacency list → `parent_id`, recursive CTE
- Materialized path → `LIKE 'path%'`
- Nested sets → `lft` / `rgt`, expensive moves
- Closure table → all ancestor/descendant pairs
- Default choice → adjacency list in MySQL 8

---

### **🟢 Q97: How do you secure a MySQL database (users, `GRANT`, roles, least privilege, encryption, auditing)?**

**🟦 Polished answer:**

**🔹 Authentication and privileges**

```sql
-- Least privilege: separate accounts per application and purpose
CREATE USER 'app_rw'@'10.0.%' IDENTIFIED BY 'Str0ng!Pass' PASSWORD EXPIRE INTERVAL 90 DAY
       FAILED_LOGIN_ATTEMPTS 5 PASSWORD_LOCK_TIME 1;
GRANT SELECT, INSERT, UPDATE, DELETE ON interview_db.* TO 'app_rw'@'10.0.%';     -- no DDL, no GRANT, no FILE

-- Roles (8.0): group privileges and assign to many users
CREATE ROLE 'analyst_ro';
GRANT SELECT ON interview_db.* TO 'analyst_ro';
GRANT 'analyst_ro' TO 'maya'@'%';
SET DEFAULT ROLE 'analyst_ro' TO 'maya'@'%';

SHOW GRANTS FOR 'app_rw'@'10.0.%';
REVOKE DELETE ON interview_db.* FROM 'app_rw'@'10.0.%';
```

**🔹 Hardening checklist**

1. **Least privilege**: the application never uses `root`; avoid `GRANT ALL` and `WITH GRANT OPTION`. Column- and view-level restrictions for sensitive data (Q61).
2. **Network**: bind to private interfaces, firewall port 3306, no public exposure; restrict by host in `'user'@'host'`.
3. **Encryption in transit**: require TLS (`REQUIRE SSL`, `require_secure_transport = ON`).
4. **Encryption at rest**: InnoDB tablespace encryption (`ENCRYPTION='Y'`) and encrypted backups and binlogs.
5. **Passwords**: use `caching_sha2_password` (8.0 default), password policies (`validate_password` component), rotation, secrets in a vault.
6. **Injection defense**: parameterized queries (Q38).
7. **Auditing and monitoring**: audit plugin / general log selectively, alert on failed logins and privilege changes.
8. **Patching and backups**: keep the server updated, test restores (Q60); remove anonymous/test accounts.
9. **Sensitive data**: hash passwords **in the application** with bcrypt/argon2 (never store plaintext or reversible values); tokenize or encrypt PII and card data (PCI scope).

**🟩 TL;DR:** Least-privilege accounts and roles, TLS in transit, encryption at rest, strong auth policies, parameterized queries, network isolation, auditing and tested backups.

**🟨 Key mappings:**

- `CREATE USER` / `GRANT` / `REVOKE` → access control
- Roles → privilege bundles (8.0)
- TLS → `REQUIRE SSL`
- At rest → tablespace encryption
- Passwords → app-side bcrypt/argon2 hashing; strong DB auth plugin

---

### **🟢 Q98: What is the N+1 query problem in ORMs, and how do you fix it? When should you use raw SQL instead of an ORM?**

**🟦 Polished answer:**

**N+1 problem:** the code runs **1 query** to load N parent rows, then **N more queries** (one per parent) to load each parent's children. 100 customers produce 101 round trips instead of 1 or 2.

```text
-- Pseudo-ORM code
customers = Customer.all()              -- 1 query:  SELECT * FROM customers
for c in customers:
    print(c.orders)                     -- N queries: SELECT * FROM orders WHERE customer_id = ?
```

**🔹 Fixes**

1. **Join fetch / eager loading** (one query with a `JOIN`):

```sql
SELECT c.customer_id, c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id;
```

2. **Batch loading** (two queries total, "select-in" loading):

```sql
SELECT * FROM customers;
SELECT * FROM orders WHERE customer_id IN (1, 2, 3, 4);   -- IDs collected from the first result
```

3. **Aggregate in SQL** if you only need counts/sums, instead of loading entities.
4. **Project only needed columns** (DTOs / `SELECT col1, col2`), avoid `SELECT *`.
5. **Detect it**: enable the ORM's SQL logging, count queries per request, use APM tools or the `performance_schema` digest counts.

**🔹 Framework names:** Hibernate/JPA → `JOIN FETCH`, `@EntityGraph`, `@BatchSize`; Django → `select_related` (joins) and `prefetch_related` (batch); Rails → `includes`; SQLAlchemy → `joinedload` / `selectinload`.

**🔹 ORM vs raw SQL:** ORMs speed up CRUD and keep code consistent, but generate inefficient SQL for **complex reporting, window functions, bulk updates and tuned queries**. Use **raw/native SQL** (or the query builder) for those hot paths, always **parameterized**.

**🟩 TL;DR:** N+1 = one query for parents plus one per child. Fix with eager loading (`JOIN`), batched `IN` queries, or SQL aggregation; log queries to catch it. Use raw parameterized SQL for complex or hot paths.

**🟨 Key mappings:**

- N+1 → 1 parent query + N child queries
- Fix → join fetch / `IN` batch loading
- Detect → SQL logging, query counts
- Django → `select_related` / `prefetch_related`
- Hibernate → `JOIN FETCH` / `@BatchSize`

---

### **🟢 Q99: Why do applications need connection pooling, and how do you size and configure it (`max_connections`, timeouts, pool size)?**

**🟦 Polished answer:**

Opening a MySQL connection is **expensive** (TCP + TLS + authentication + a server thread and memory). Without pooling, every request pays that cost and traffic spikes can **exhaust `max_connections`**. A **connection pool** (HikariCP, pgbouncer-like proxies such as ProxySQL, SQLAlchemy pool) keeps a fixed set of **reusable connections**.

**🔹 How to size the pool**

- A database can only do useful parallel work up to roughly its **CPU cores / disk capability**. A common starting rule: `pool_size ≈ (core_count × 2) + effective_spindle_count`, then **load test**. A pool of 10 to 30 per app instance is typical, **not hundreds**.
- **Total connections** = pool size × number of app instances (and workers/pods). Make sure the sum stays **below `max_connections`** with headroom for admin access.
- More connections ≠ more throughput; beyond saturation they only add **context switching, memory use and lock contention**.

```sql
SHOW VARIABLES LIKE 'max_connections';                 -- default 151
SHOW STATUS LIKE 'Threads_connected';
SHOW STATUS LIKE 'Max_used_connections';
SHOW VARIABLES LIKE 'wait_timeout';                    -- idle connection kill time
```

**🔹 Important settings and pitfalls**

- **Max lifetime** of pooled connections shorter than `wait_timeout` (and any proxy/firewall idle timeout), otherwise the app gets "MySQL server has gone away".
- **Connection leak**: forgetting to close or return a connection (or leaving a transaction open) starves the pool. Always release in `finally` / `with`.
- **Validation query / keepalive** to detect dead connections.
- **Timeouts:** connection acquisition timeout in the pool, `innodb_lock_wait_timeout` (default 50 s) and query timeouts (`MAX_EXECUTION_TIME`) so slow queries cannot pile up.
- Pool + **session state**: `SET` variables or temp tables on a pooled connection leak to the next user; reset on return.
- Many microservices → use a **proxy (ProxySQL, Vitess, RDS Proxy)** to multiplex connections.

**🟩 TL;DR:** Pool connections to avoid connect overhead and protect `max_connections`. Keep pools small (tens, not hundreds), make sure total connections across instances fit the server, set lifetimes and timeouts, and never leak connections.

**🟨 Key mappings:**

- Pool → reuse of connections
- Total → pool size × app instances ≤ `max_connections`
- Lifetime < `wait_timeout` → avoids "gone away"
- Leak → unreleased connection / open transaction
- Many services → connection proxy

---

### **🟢 Q100: What is a reliable step-by-step approach to solving SQL interview problems and debugging queries that return wrong results?**

**🟦 Polished answer:**

**🔹 A. Problem-solving framework (say it out loud)**

1. **Clarify**: Which tables and columns? What is the **grain** (one row per what)? How should **ties, `NULL`s, duplicates, empty groups and time zones** be handled? What is the expected output?
2. **Pick the pattern** (this maps almost every question):
   - Existence / "never" → `EXISTS` / `NOT EXISTS`, anti-join (Q17)
   - "Nth", "top N per group" → window ranking (Q3, Q10)
   - "Compared with previous/next" → `LAG` / `LEAD` (Q25)
   - "Running total / moving average" → window frames (Q21)
   - "Consecutive / streaks / sessions" → flag + running sum (Q22, Q84)
   - "For all" → relational division (Q43)
   - "Hierarchy" → recursive CTE (Q26)
   - "Percent of total" → `SUM() OVER ()` (Q50)
   - "Pivot" → conditional aggregation (Q23)
   - "Missing dates / zero rows" → calendar + `LEFT JOIN` (Q32)
3. **Build incrementally**: start with the base `SELECT`, add one join/CTE at a time, and **check row counts** at each step.
4. **Test with edge cases**: empty table, one row, ties, `NULL`s, duplicates, boundary dates.
5. **Then optimize**: indexes, sargable predicates, avoid correlated subqueries, check `EXPLAIN` (Q15, Q19).

**🔹 B. Debugging a query that returns wrong results**

| Symptom | Likely cause | Check |
|---|---|---|
| Too many rows / inflated sums | Join fan-out, missing join condition | `COUNT(*)` after each join (Q92) |
| Missing rows | `INNER JOIN` instead of `LEFT JOIN`, or filter on the right table in `WHERE` | Move the condition to `ON` (Q1) |
| `NOT IN` returns nothing | `NULL` in the subquery | Use `NOT EXISTS` (Q14) |
| Wrong ranking | `ROW_NUMBER` vs `RANK` vs `DENSE_RANK`, no tie-breaker | Q4 |
| Off-by-one dates | `BETWEEN` on `DATETIME`, inclusive vs exclusive end | Use `>= start AND < next_start` (Q46) |
| Average ignoring rows | `NULL`s skipped by `AVG`/`COUNT(col)` | `COALESCE` or `COUNT(*)` (Q14, Q39) |
| Integer / rounding surprises | Division of integers, `FLOAT` | `DECIMAL`, multiply first (Q37, Q50) |
| Non-deterministic output | Missing `ORDER BY`, `LIMIT` without ordering | Add a unique tie-breaker |
| Case/space mismatches | Collation, trailing spaces | Q64 |

**🔹 C. Communication tips**

- State assumptions, explain the **logical execution order** (Q2), mention complexity and indexes, and offer an alternative (window vs subquery).
- Write **readable SQL**: consistent aliases, CTEs for each logical step, explicit `JOIN ... ON`, no `SELECT *`.
- If stuck, solve a **smaller version** first (one group, one customer) and generalize.

**🟩 TL;DR:** Clarify grain and edge cases → recognize the pattern → build step by step while checking row counts → test edge cases → optimize with indexes and `EXPLAIN`. Wrong results usually come from join fan-out, outer-join filters, `NULL`s, ties or date boundaries.

**🟨 Key mappings:**

- Grain first → decide "one row per what"
- Pattern → ranking, `LAG`, flag + sum, `NOT EXISTS`, calendar join
- Debug → row counts after each step
- Top 5 bugs → fan-out, `WHERE` on outer join, `NOT IN` + `NULL`, ties, date boundaries
- Finish → readable SQL + `EXPLAIN`

---

## **✅ End of the 100 questions**

**Suggested study plan:**

1. **Week 1:** Q1 to Q25 (the core every interview needs). Run every query against the sample schema.
2. **Week 2:** Q26 to Q50 (patterns, transactions, performance). Re-implement the solutions from memory.
3. **Week 3:** Q51 to Q75 (internals, operations, concurrency, distributed systems).
4. **Week 4:** Q76 to Q100 (system design with databases plus advanced analytics queries). Do a timed mock interview.

**Last-minute checklist:**

- ✅ Joins and `ON` vs `WHERE`
- ✅ Window functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, running totals)
- ✅ Nth salary, top N per group, duplicates
- ✅ Indexes, `EXPLAIN`, sargability, composite index order
- ✅ ACID, isolation levels, locks, deadlocks
- ✅ Normalization and schema design
- ✅ `NULL` behavior (`NOT IN` trap)
- ✅ Pagination, caching, replication lag, sharding basics

**Good luck with your SDE interviews! 🚀**
