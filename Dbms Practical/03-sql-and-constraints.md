---
growlog_id: 01a260a7-46c8-722d-8f74-cc37ab92d44c
title: "03 SQL and Constraints"
scope: dbms
created_at: 2026-12-10T15:51:45.096Z
updated_at: 2026-12-10T15:51:45.096Z
archived: false
---


# Chapter 3 — SQL, Constraints, Views, Triggers and Security

> **Syllabus:** SQL overview, DDL, DML, integrity constraints (key, domain, referential, check), DCL, TCL, set and string operations, aggregate functions, `GROUP BY`, `HAVING`, views, joins, nested and complex queries, triggers, security and authorization.
>
> **What the lectures emphasise:** SQL command families, table creation with constraints, `SELECT ... FROM ... WHERE`, set operators, aggregate/group functions, subqueries, triggers, and `GRANT`/`REVOKE`.

---

## 3.1 SQL at a glance

SQL is a **declarative** language: you state the result you want, and the DBMS decides how to compute it.

| Family | Full form | Commands | What it does |
|---|---|---|---|
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | Defines/changes schema objects |
| **DML** | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE` | Changes rows |
| **DQL** | Data Query Language | `SELECT` | Retrieves rows |
| **DCL** | Data Control Language | `GRANT`, `REVOKE` | Controls privileges |
| **TCL** | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Controls transaction boundaries |

**Lecture wording:** DDL provides commands for creating schemas, deleting relations, and modifying relations; changes made are permanent. DML is used for queries and data changes. DCL is `GRANT`/`REVOKE`.

### Data types (lecture list)

| Type | Meaning |
|---|---|
| `CHAR(n)` | Fixed-length string of exactly `n` characters; padded with spaces |
| `VARCHAR(n)` / `VARCHAR2(n)` | Variable-length string up to `n` characters |
| `INTEGER` / `INT` | Whole number |
| `NUMBER(p,d)` | Fixed-point number with `p` total digits and `d` after the decimal |
| `DATE` | Calendar date (and sometimes time, depending on DBMS) |
| `TIMESTAMP` | Date + time with fractional seconds |
| `BOOLEAN` | True/false (not universal; MySQL uses `TINYINT(1)`) |

**Placement trap:** `CHAR(10)` always stores 10 characters (padded); `VARCHAR(10)` stores only what you insert plus a length prefix. Use `CHAR` for fixed codes, `VARCHAR` for names.

---

## 3.2 DDL: creating and changing tables

### CREATE TABLE

```sql
CREATE TABLE Department (
    dept_id     INT PRIMARY KEY,
    dept_name   VARCHAR(50) NOT NULL UNIQUE,
    location    VARCHAR(50) DEFAULT 'Mumbai'
);

CREATE TABLE Employee (
    emp_id      INT PRIMARY KEY,
    emp_name    VARCHAR(50) NOT NULL,
    salary      DECIMAL(10,2) CHECK (salary >= 0),
    hire_date   DATE,
    dept_id     INT,
    manager_id  INT,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE,
    FOREIGN KEY (manager_id) REFERENCES Employee(emp_id)
);
```

### ALTER TABLE

```sql
ALTER TABLE Employee ADD COLUMN email VARCHAR(100);
ALTER TABLE Employee MODIFY COLUMN salary DECIMAL(12,2);   -- MySQL
ALTER TABLE Employee DROP COLUMN email;
ALTER TABLE Employee ADD CONSTRAINT chk_salary CHECK (salary <= 1000000);
```

### DROP vs TRUNCATE vs DELETE

| Command | Removes | Rollback? | Resets identity? | Speed |
|---|---|---|---|---|
| `DELETE FROM t` | Rows matching `WHERE` (or all rows) | Yes (transactional) | No | Slow, row-by-row, triggers fire |
| `TRUNCATE TABLE t` | All rows | Usually no (DDL) | Yes | Fast, deallocates pages |
| `DROP TABLE t` | Rows + table structure | Usually no | — | Removes the object |

**Placement trap:** `DELETE` can have a `WHERE`; `TRUNCATE` cannot. `TRUNCATE` is DDL in many DBMSs and cannot be rolled back.

### RENAME

```sql
ALTER TABLE Employee RENAME TO Staff;   -- PostgreSQL/MySQL 8+
RENAME TABLE Employee TO Staff;         -- MySQL
```

---

## 3.3 DML: INSERT, UPDATE, DELETE

```sql
INSERT INTO Department (dept_id, dept_name, location)
VALUES (10, 'IT', 'Mumbai');

INSERT INTO Department VALUES (20, 'HR', 'Pune');

UPDATE Employee
SET salary = salary * 1.10
WHERE dept_id = 10;

DELETE FROM Employee
WHERE hire_date < '2020-01-01';
```

**Safe update habit:** run the `WHERE` as a `SELECT` first, then convert it to `UPDATE`/`DELETE`.

---

## 3.4 The SELECT statement

### Logical clause order

Write it in this order:

```sql
SELECT   columns
FROM     tables
WHERE    row_conditions
GROUP BY group_columns
HAVING   group_conditions
ORDER BY sort_columns
LIMIT    n;
```

**Execution order (placement favourite):**

```text
FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

This is why you cannot use a `SELECT` alias in `WHERE` in most DBMSs (the alias is created after `WHERE`), but you can use it in `ORDER BY`.

### Basic examples

```sql
-- all columns
SELECT * FROM Employee;

-- projection + alias
SELECT emp_name AS name, salary * 12 AS annual_salary
FROM Employee;

-- filter
SELECT emp_name, salary
FROM Employee
WHERE salary > 50000 AND dept_id = 10;

-- pattern matching
SELECT emp_name
FROM Employee
WHERE emp_name LIKE 'A%';       -- starts with A

-- range and list
SELECT emp_name
FROM Employee
WHERE salary BETWEEN 40000 AND 70000
  AND dept_id IN (10, 20);

-- NULL checks
SELECT emp_name
FROM Employee
WHERE manager_id IS NULL;       -- not = NULL
```

**NULL rules:**

- `NULL = NULL` is **unknown**, not true.
- Use `IS NULL` / `IS NOT NULL`.
- `NULL` in arithmetic or comparison usually yields `NULL`.
- `COUNT(*)` counts rows; `COUNT(column)` skips NULLs.
- `AVG(column)` ignores NULLs; this can surprise you.

### DISTINCT

```sql
SELECT DISTINCT dept_id FROM Employee;
```

`DISTINCT` applies to the whole selected row, not to one column.

### ORDER BY

```sql
SELECT emp_name, salary
FROM Employee
ORDER BY salary DESC, emp_name ASC;
```

`ASC` is the default. `NULL` ordering is DBMS-specific (PostgreSQL puts NULLs last for `ASC` by default; MySQL puts them first).

### LIMIT / TOP / FETCH

```sql
-- MySQL/PostgreSQL
SELECT * FROM Employee ORDER BY salary DESC LIMIT 5;

-- SQL Server
SELECT TOP 5 * FROM Employee ORDER BY salary DESC;

-- standard SQL
SELECT * FROM Employee ORDER BY salary DESC FETCH FIRST 5 ROWS ONLY;
```

---

## 3.5 Aggregate functions and grouping

| Function | Returns |
|---|---|
| `COUNT(*)` | Number of rows |
| `COUNT(col)` | Number of non-NULL values in `col` |
| `SUM(col)` | Sum of non-NULL values |
| `AVG(col)` | Average of non-NULL values |
| `MIN(col)` / `MAX(col)` | Smallest/largest non-NULL value |

```sql
SELECT dept_id, COUNT(*) AS employees, AVG(salary) AS avg_salary
FROM Employee
GROUP BY dept_id
HAVING AVG(salary) > 50000;
```

**Rules:**

1. Every column in `SELECT` that is not inside an aggregate must appear in `GROUP BY`.
2. `WHERE` filters **rows before grouping**; `HAVING` filters **groups after grouping**.
3. You cannot use `WHERE COUNT(*) > 5`; use `HAVING COUNT(*) > 5`.

---

## 3.6 Joins

### Sample schema

```text
Department(dept_id, dept_name, location)
Employee(emp_id, emp_name, dept_id, salary, manager_id)
Project(project_id, project_name, dept_id, budget)
WorksOn(emp_id, project_id, hours)
```

### Inner join

Returns only matching rows.

```sql
SELECT e.emp_name, d.dept_name
FROM Employee e
JOIN Department d ON e.dept_id = d.dept_id;
```

### Left / right / full outer join

```sql
-- all employees, even those with no department
SELECT e.emp_name, d.dept_name
FROM Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id;

-- all departments, even those with no employees
SELECT e.emp_name, d.dept_name
FROM Employee e
RIGHT JOIN Department d ON e.dept_id = d.dept_id;

-- both sides
SELECT e.emp_name, d.dept_name
FROM Employee e
FULL OUTER JOIN Department d ON e.dept_id = d.dept_id;
```

### Cross join

Every row of A paired with every row of B. Useful for generating combinations; dangerous on large tables.

```sql
SELECT e.emp_name, d.dept_name
FROM Employee e CROSS JOIN Department d;
```

### Self join

Join a table to itself. Classic use: employee → manager.

```sql
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM Employee e
LEFT JOIN Employee m ON e.manager_id = m.emp_id;
```

### Non-equi join

```sql
SELECT e.emp_name, g.grade
FROM Employee e
JOIN SalaryGrade g ON e.salary BETWEEN g.low_sal AND g.high_sal;
```

---

## 3.7 Subqueries

### Single-row subquery

```sql
SELECT emp_name, salary
FROM Employee
WHERE salary > (SELECT AVG(salary) FROM Employee);
```

### Multi-row subquery with IN / ANY / ALL

```sql
SELECT emp_name
FROM Employee
WHERE dept_id IN (SELECT dept_id FROM Department WHERE location = 'Mumbai');

SELECT emp_name
FROM Employee
WHERE salary > ALL (SELECT salary FROM Employee WHERE dept_id = 20);
```

### Correlated subquery

The inner query references the outer row; it is evaluated per outer row.

```sql
-- employees earning more than their own department's average
SELECT e.emp_name, e.salary
FROM Employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```

### EXISTS / NOT EXISTS

```sql
-- departments that have at least one employee
SELECT d.dept_name
FROM Department d
WHERE EXISTS (
    SELECT 1 FROM Employee e WHERE e.dept_id = d.dept_id
);

-- departments with no employees
SELECT d.dept_name
FROM Department d
WHERE NOT EXISTS (
    SELECT 1 FROM Employee e WHERE e.dept_id = d.dept_id
);
```

**Placement trap:** `NOT IN` behaves unexpectedly when the subquery returns NULL. Prefer `NOT EXISTS` or add `WHERE col IS NOT NULL`.

---

## 3.8 Set operators

```sql
SELECT dept_id FROM Employee
UNION
SELECT dept_id FROM Project;

SELECT dept_id FROM Employee
UNION ALL
SELECT dept_id FROM Project;

SELECT dept_id FROM Employee
INTERSECT
SELECT dept_id FROM Project;

SELECT dept_id FROM Employee
MINUS          -- Oracle; EXCEPT in PostgreSQL/SQL Server
SELECT dept_id FROM Project;
```

| Operator | Duplicates? | Meaning |
|---|---|---|
| `UNION` | Removed | All rows from both queries |
| `UNION ALL` | Kept | All rows, including duplicates |
| `INTERSECT` | Removed | Rows in both |
| `MINUS` / `EXCEPT` | Removed | Rows in first but not second |

Requirements: same number of columns and compatible data types.

---

## 3.9 Views

A **view** is a stored query that behaves like a virtual table. It does not store data by itself (unless materialized).

```sql
CREATE VIEW IT_Employees AS
SELECT emp_id, emp_name, salary
FROM Employee
WHERE dept_id = 10;

SELECT * FROM IT_Employees;
```

**Uses:**

1. **Simplify complex queries** — hide joins and calculations.
2. **Security** — expose only selected rows/columns.
3. **Logical data independence** — change base tables while keeping the view.
4. **Consistency** — centralize a business definition.

**Updatable views:** simple views on one table can often be updated; views with `DISTINCT`, `GROUP BY`, aggregates, `UNION`, or multiple tables are usually read-only.

**Materialized view:** stores the result physically and must be refreshed; good for expensive analytical queries.

---

## 3.10 Integrity constraints in SQL

| Constraint | Purpose | Column-level | Table-level |
|---|---|---|---|
| `NOT NULL` | No NULLs | Yes | No |
| `UNIQUE` | No duplicate values (NULLs usually allowed) | Yes | Yes |
| `PRIMARY KEY` | Unique + NOT NULL; one per table | Yes | Yes |
| `FOREIGN KEY` | Referential integrity | Yes | Yes |
| `CHECK` | Row/column predicate | Yes | Yes (MySQL 8+) |
| `DEFAULT` | Value when omitted | Yes | No |

```sql
CREATE TABLE Student (
    roll_no   INT PRIMARY KEY,
    name      VARCHAR(50) NOT NULL,
    email     VARCHAR(100) UNIQUE,
    cgpa      DECIMAL(4,2) CHECK (cgpa BETWEEN 0 AND 10),
    dept_id   INT,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

### Referential actions

| Action | On delete/update of parent |
|---|---|
| `NO ACTION` / `RESTRICT` | Reject if child rows exist |
| `CASCADE` | Delete/update child rows |
| `SET NULL` | Set child FK to NULL (column must be nullable) |
| `SET DEFAULT` | Set child FK to its default |

**Placement trap:** `UNIQUE` allows NULLs, but the count depends on the DBMS: PostgreSQL/Oracle/MySQL allow multiple NULLs, while SQL Server allows only one. `PRIMARY KEY` never allows NULL.

---

## 3.11 String functions (lecture list)

The slides mix Oracle and SQL Server functions; the table below states the dialect.

| Function | Purpose | Example | Result |
|---|---|---|---|
| `SUBSTR(str, start, len)` | Extract substring | `SUBSTR('abcdefg', 3, 2)` | `cd` |
| `ASCII(ch)` | ASCII code | `ASCII('C')` | `67` |
| `CHR(n)` / `CHAR(n)` | Character from code | `CHR(65)` | `A` |
| `CONCAT(a,b)` | Join strings | `CONCAT('abc','def')` | `abcdef` |
| `STUFF(str, pos, delete, insert)` | Replace/insert (SQL Server) | `STUFF('abcdefg',3,2,'123')` | `ab123efg` |
| `CHARINDEX(sub, str)` | Position of substring (SQL Server) | `CHARINDEX('c','abcdefg')` | `3` |
| `LEN(str)` | Length (SQL Server) | `LEN('Supercalifragilisticexpialidocious')` | `34` |
| `LTRIM` / `RTRIM` | Trim leading/trailing spaces (or characters) | `RTRIM('Nishaaa','a')` | `Nish` |
| `UPPER` / `LOWER` | Change case | `UPPER('sql')` | `SQL` |
| `REPLACE(str, old, new)` | Replace substring | `REPLACE('This is DBMS','DBMS','DSA')` | `This is DSA` |
| `LPAD(str, n, pad)` | Pad left to length `n` | `LPAD('oracle',10,'@')` | `@@@@oracle` |
| `RPAD(str, n, pad)` | Pad right to length `n` | `RPAD('oracle',10,'@')` | `oracle@@@@` |

Oracle and PostgreSQL also support the double-pipe concatenation operator: `'ORACLE' || ' ' || 'QUERIES'` → `ORACLE QUERIES`.

**Note:** Oracle uses `SUBSTR`, `LENGTH`, `NVL`; SQL Server uses `SUBSTRING`, `LEN`, `ISNULL`; PostgreSQL uses `SUBSTRING`, `LENGTH`, `COALESCE`. Know the dialect.

---

## 3.12 Triggers

**Lecture definition:**

> A trigger is a statement that the system executes automatically as a side effect of a modification to the database. Triggers are stored in the database as database objects. A database with associated triggers is called an **active database**.

### E-C-A model

| Part | Meaning |
|---|---|
| **Event** | The SQL statement that fires the trigger: `INSERT`, `UPDATE`, `DELETE` |
| **Condition** | A predicate that must be true for the action to run |
| **Action** | The code executed when the condition holds |

### Row-level vs statement-level

| Type | Fires | Clause |
|---|---|---|
| **Row-level** | Once per affected row | `FOR EACH ROW` |
| **Statement-level** | Once per statement, even if zero rows | Default (no `FOR EACH ROW`) |

### Example (Oracle syntax)

```sql
CREATE OR REPLACE TRIGGER trg_salary_audit
BEFORE UPDATE OF salary ON Employee
FOR EACH ROW
WHEN (OLD.salary != NEW.salary)
BEGIN
    INSERT INTO Salary_Audit (emp_id, old_salary, new_salary, changed_on)
    VALUES (:OLD.emp_id, :OLD.salary, :NEW.salary, SYSDATE);
END;
/
```

**Uses:** audit logging, derived values, enforcing complex business rules, synchronous replication, security checks.

**Placement trap:** triggers are not a substitute for constraints. Use constraints for simple integrity; use triggers for cross-row or cross-table logic and auditing.

---

## 3.13 Security and authorization

**Objectives (CIA):**

- **Confidentiality** — only authorized users can read data.
- **Integrity** — only authorized users can modify data.
- **Availability** — authorized users can access data when needed.

### Security levels

1. **Database system** — privileges on tables, views, columns, rows.
2. **Operating system** — login passwords, file permissions.
3. **Network** — firewalls, TLS, VPN.
4. **Human** — social engineering, insider threats.

### Authorization commands

```sql
GRANT SELECT, INSERT ON Employee TO hr_user;
GRANT UPDATE(salary) ON Employee TO payroll_user;
GRANT ALL PRIVILEGES ON Employee TO admin WITH GRANT OPTION;

REVOKE INSERT ON Employee FROM hr_user;
REVOKE GRANT OPTION FOR SELECT ON Employee FROM admin;
```

| Privilege | Allows |
|---|---|
| `SELECT` | Read |
| `INSERT` | Add rows |
| `UPDATE` | Modify existing rows |
| `DELETE` | Remove rows |
| `DROP` | Remove the relation |
| `GRANT OPTION` | Pass the privilege to others |

**Authorization graph:** nodes are users; an edge `A → B` means A granted a privilege to B. A user has the privilege iff there is a path from the root (DBA/owner). Revoking an edge can cascade.

**Authentication vs authorization:**

- **Authentication** proves *who you are* (password, token, biometric, certificate).
- **Authorization** decides *what you may do*.

---

## 3.14 Worked numericals and output prediction

### Numerical 1 — `GROUP BY` and `HAVING`

**Table `Employee`:**

| emp_id | emp_name | dept_id | salary |
|---:|---|---:|---:|
| 1 | Aarav | 10 | 60000 |
| 2 | Diya | 10 | 40000 |
| 3 | Kabir | 20 | 70000 |
| 4 | Meera | 20 | 80000 |
| 5 | Rohan | 30 | 50000 |
| 6 | Sara | 30 | NULL |

**Query:**

```sql
SELECT dept_id, COUNT(*) AS cnt, AVG(salary) AS avg_sal
FROM Employee
GROUP BY dept_id
HAVING COUNT(*) >= 2
ORDER BY avg_sal DESC;
```

**Step-by-step:**

1. `GROUP BY dept_id` creates three groups: 10, 20, 30.
2. `COUNT(*)`: dept 10 = 2, dept 20 = 2, dept 30 = 2.
3. `AVG(salary)`: dept 10 = `(60000+40000)/2 = 50000`; dept 20 = `(70000+80000)/2 = 75000`; dept 30 = `50000/1 = 50000` (NULL ignored, count of non-NULL values is 1).
4. `HAVING COUNT(*) >= 2` keeps all three.
5. `ORDER BY avg_sal DESC`: dept 20 (75000), then dept 10 and 30 (50000 each; tie order unspecified).

**Result:**

| dept_id | cnt | avg_sal |
|---:|---:|---:|
| 20 | 2 | 75000 |
| 10 | 2 | 50000 |
| 30 | 2 | 50000 |

**Key observation:** `COUNT(*)` counts Sara's row even though `salary` is NULL; `AVG(salary)` ignores it. This is a common interview question.

---

### Numerical 2 — employees earning more than their department average

```sql
SELECT e.emp_name, e.salary, e.dept_id
FROM Employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```

Using the table above:

| Department | Average | Employees above average |
|---|---:|---|
| 10 | 50000 | Aarav (60000) |
| 20 | 75000 | Meera (80000) |
| 30 | 50000 | none (Rohan = 50000, not >) |

**Result:** Aarav, Meera.

---

### Numerical 3 — second-highest salary

**Method A — subquery:**

```sql
SELECT MAX(salary)
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

**Method B — `LIMIT`/`OFFSET`:**

```sql
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

With salaries `60000, 40000, 70000, 80000, 50000, NULL`, the highest is `80000`, the second-highest is `70000`.

**Trap:** if duplicates exist, `LIMIT 1 OFFSET 1` without `DISTINCT` returns the same salary twice. Use `DISTINCT` or a ranking function.

---

### Numerical 4 — departments with no employees

```sql
SELECT d.dept_name
FROM Department d
LEFT JOIN Employee e ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

Or:

```sql
SELECT d.dept_name
FROM Department d
WHERE NOT EXISTS (
    SELECT 1 FROM Employee e WHERE e.dept_id = d.dept_id
);
```

Both return departments with zero matching employees. The `LEFT JOIN ... IS NULL` pattern is called an **anti-join**.

---

### Numerical 5 — count duplicate values

```sql
SELECT dept_id, COUNT(*) AS occurrences
FROM Employee
GROUP BY dept_id
HAVING COUNT(*) > 1;
```

If dept 10 has 2 employees, it appears with `occurrences = 2`.

---

### Numerical 6 — SQL execution order

Given:

```sql
SELECT dept_id, COUNT(*) AS cnt
FROM Employee
WHERE salary > 30000
GROUP BY dept_id
HAVING COUNT(*) > 1
ORDER BY cnt DESC
LIMIT 1;
```

Order of evaluation:

1. `FROM Employee`
2. `WHERE salary > 30000` — removes Sara (NULL) and anyone ≤ 30000.
3. `GROUP BY dept_id`
4. `HAVING COUNT(*) > 1`
5. `SELECT dept_id, COUNT(*)`
6. `ORDER BY cnt DESC`
7. `LIMIT 1`

You cannot write `WHERE cnt > 1` because `cnt` does not exist until after `GROUP BY`.

---

### Numerical 7 — join cardinality

`Department` has 5 rows; `Employee` has 20 rows; every employee has a valid `dept_id`.

- **Inner join** on `dept_id` returns **20 rows** (one per employee).
- **Left join** `Department LEFT JOIN Employee` returns **20 rows** if every department has at least one employee; if one department has no employees, it returns **21 rows** (20 matches + 1 NULL-extended row).
- **Cross join** returns `5 × 20 = 100` rows.
- **Department with no employees** returns 1 row via anti-join.

This is a favourite placement question: the row count depends on **matches**, not on the number of tables.

---

## 3.15 Chapter in one screen

| Idea | Must-remember answer |
|---|---|
| SQL families | DDL, DML, DQL, DCL, TCL |
| `DELETE` vs `TRUNCATE` vs `DROP` | Rows (filterable) vs all rows (fast, no `WHERE`) vs table structure |
| Logical order | `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT` |
| `WHERE` vs `HAVING` | Row filter before grouping vs group filter after grouping |
| `COUNT(*)` vs `COUNT(col)` | Counts rows vs non-NULL values |
| `NULL` | Unknown; use `IS NULL`; `NULL = NULL` is not true |
| Join types | Inner, left, right, full, cross, self, non-equi |
| `UNION` vs `UNION ALL` | Removes duplicates vs keeps duplicates |
| Subquery types | Single-row, multi-row, correlated, `EXISTS` |
| View | Stored query; security + simplification |
| Constraint types | `NOT NULL`, `UNIQUE`, `PK`, `FK`, `CHECK`, `DEFAULT` |
| Referential actions | `CASCADE`, `SET NULL`, `SET DEFAULT`, `RESTRICT` |
| Trigger | Event–Condition–Action; row vs statement |
| `GRANT`/`REVOKE` | Give/remove privileges; `WITH GRANT OPTION` passes them on |
| Authentication vs authorization | Who you are vs what you may do |

### Placement traps

1. **`NULL` is not equal to anything**, including itself.
2. **`NOT IN` with NULLs** can return no rows; use `NOT EXISTS`.
3. **`COUNT(*)` includes rows with NULLs**; `COUNT(col)` does not.
4. **`WHERE` cannot use aggregate functions**; use `HAVING`.
5. **A `LEFT JOIN` can duplicate rows** if the right side has multiple matches.
6. **`UNION` is slower than `UNION ALL`** because it sorts/removes duplicates.
7. **`CHAR` pads, `VARCHAR` does not**; this affects comparisons and storage.
8. **A view is not a copy** unless it is materialized.
9. **`TRUNCATE` usually cannot be rolled back** and resets identity in many DBMSs.
10. **`PRIMARY KEY` = unique + not null**; `UNIQUE` alone allows NULLs.

### Quick self-check

- [ ] Write `CREATE TABLE` with all five constraint types.
- [ ] Explain `DELETE` vs `TRUNCATE` vs `DROP`.
- [ ] Write a query with `GROUP BY` + `HAVING` + `ORDER BY`.
- [ ] Write inner, left, self, and anti-joins.
- [ ] Write a correlated subquery for “above department average”.
- [ ] Find the second-highest salary two ways.
- [ ] Explain `UNION` vs `UNION ALL` vs `INTERSECT` vs `EXCEPT`.
- [ ] Create a view and explain why it helps security.
- [ ] Write a row-level trigger for salary auditing.
- [ ] Explain `GRANT`, `REVOKE`, and `WITH GRANT OPTION`.
- [ ] Predict the output of a query with NULLs and aggregates.
