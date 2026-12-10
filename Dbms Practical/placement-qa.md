---
growlog_id: 01a260a7-46ec-71bb-94f7-41fc9759abec
title: "Placement QA"
scope: dbms
created_at: 2026-12-10T15:51:45.132Z
updated_at: 2026-12-10T15:51:45.132Z
archived: false
---


# DBMS — Placement Q&A and Practical Round

> **How to use this file:** read the chapter first, then use this for interview drilling. Each answer is written as a spoken answer: a one-line definition, two or three supporting points, and the trap the interviewer is usually testing.

---

## 1. Top theory questions

### 1. What is a DBMS?

A DBMS is software that stores, manages, and provides controlled access to interrelated data. It adds concurrency control, recovery, integrity constraints, security, and a query language on top of raw files.

**Trap:** “DBMS” is the software; “database” is the data.

### 2. DBMS vs file system?

| File system | DBMS |
|---|---|
| Stores bytes/files | Stores structured records with relationships |
| No concurrency control | Transactions and isolation |
| Redundancy and inconsistency | Controlled redundancy, constraints |
| No query language | SQL / declarative queries |
| Weak recovery | Logs, checkpoints, backups |
| Coarse permissions | Users, roles, views, column/row privileges |

### 3. DBMS vs RDBMS?

A DBMS is the general term. An RDBMS is a DBMS based on the relational model: data is stored in relations (tables), accessed with relational algebra/SQL, and constrained by keys. Most modern “DBMS” products are RDBMSs.

### 4. Explain the three-level architecture.

- **External level:** views tailored to users.
- **Conceptual level:** the logical schema — tables, relationships, constraints.
- **Internal level:** physical storage — files, pages, indexes.

It provides **data independence**: changes at a lower level do not break the level above.

### 5. Logical vs physical data independence?

- **Logical:** change the conceptual schema (add/split a table) without breaking external views.
- **Physical:** change storage/indexes without changing the conceptual schema.

**Trap:** logical is about *what* is stored; physical is about *how*.

### 6. Schema vs instance?

Schema is the design/blueprint; instance is the data at a particular time. Schema changes rarely; instance changes on every DML operation.

### 7. Primary key vs unique key?

| Primary key | Unique |
|---|---|
| One per table | Many per table |
| `NOT NULL` | Allows NULL (usually) |
| Creates the main row identity | Enforces uniqueness only |
| Can be referenced by FKs | Can be referenced if unique + not null |

### 8. Super key vs candidate key vs primary key?

- **Super key:** any set that uniquely identifies a row.
- **Candidate key:** a minimal super key.
- **Primary key:** the candidate key chosen by the designer.
- **Alternate key:** a candidate key not chosen.

### 9. What is a foreign key?

An attribute (or set) in one table that references a candidate/primary key in another table. It enforces referential integrity; it may be NULL unless declared `NOT NULL`.

### 10. Explain cardinality and participation.

- **Cardinality:** how many entities can participate — 1:1, 1:N, N:1, M:N.
- **Participation:** whether every entity must participate — total (double line) or partial (single line).

### 11. What is a weak entity?

An entity with no primary key of its own. It is identified by its owner’s primary key plus a partial key (discriminator). Example: `Payment(loan_id, payment_no)`.

### 12. Specialization vs generalization vs aggregation?

- **Specialization:** top-down subgrouping (Person → Student, Employee).
- **Generalization:** bottom-up common superclass (Car, Truck → Vehicle).
- **Aggregation:** treat a relationship as an entity so it can participate in another relationship.

### 13. Relational algebra vs relational calculus?

Relational algebra is **procedural** (how to compute); relational calculus is **declarative** (what to compute). SQL is declarative and is translated into an algebra plan.

### 14. Natural join vs equijoin?

- **Equijoin:** join with an explicit equality predicate; both join columns appear.
- **Natural join:** equijoin on **all** common attribute names; duplicate columns are removed.

**Trap:** natural join can join on more columns than you intended.

### 15. Why normalization?

To remove redundancy and insertion/update/deletion anomalies by decomposing relations based on functional dependencies. It improves consistency and saves storage, at the cost of more joins.

### 16. 2NF vs 3NF vs BCNF?

- **2NF:** 1NF + no partial dependency (non-prime attribute depends on part of a composite key).
- **3NF:** 2NF + no transitive dependency; for every `X → A`, X is a superkey or A is prime.
- **BCNF:** every determinant is a superkey.

### 17. Lossless join vs dependency preservation?

- **Lossless:** joining the decomposed tables reconstructs exactly the original relation; common attributes must be a superkey of one side.
- **Dependency-preserving:** every FD can be checked inside one decomposed table.

A decomposition can be lossless but not dependency-preserving (common with BCNF).

### 18. What is denormalization?

Deliberately reintroducing redundancy (fewer joins, precomputed columns) to improve read performance. Common in data warehouses, reporting, and caches; it risks update anomalies.

### 19. Explain ACID.

- **Atomicity:** all or nothing.
- **Consistency:** moves the database from one valid state to another.
- **Isolation:** concurrent transactions do not see each other’s uncommitted work.
- **Durability:** committed changes survive crashes.

### 20. Transaction states?

Active → partially committed → committed, or active → failed → aborted. Aborted transactions can be restarted or killed.

### 21. What is conflict serializability?

A schedule is conflict serializable if it is equivalent to a serial schedule after swapping non-conflicting instructions. Test with a precedence graph: acyclic = conflict serializable.

### 22. 2PL vs strict 2PL?

- **2PL:** growing phase (acquire) then shrinking phase (release); guarantees conflict serializability.
- **Strict 2PL:** hold all **exclusive** locks until commit/abort; avoids cascading rollback.
- **Rigorous 2PL:** hold **all** locks until commit/abort.

### 23. Wait-die vs wound-wait?

| | Wait-die | Wound-wait |
|---|---|---|
| Older requests younger’s resource | Waits | Wounds (rolls back) younger |
| Younger requests older’s resource | Dies (rolls back) | Waits |
| Type | Non-preemptive | Preemptive |

### 24. Timestamp ordering rules?

- Read: reject if `TS(Ti) < WTS(Q)`.
- Write: reject if `TS(Ti) < RTS(Q)` or `TS(Ti) < WTS(Q)`.
- Otherwise update RTS/WTS.

**Thomas write rule:** if `TS(Ti) < WTS(Q)`, ignore the write instead of rolling back.

### 25. What is WAL?

Write-ahead logging: the log record must reach stable storage **before** the corresponding data page is written. It makes undo/redo possible after a crash.

### 26. Immediate vs deferred modification?

- **Immediate:** write data pages before commit; log old + new values; undo uncommitted, redo committed.
- **Deferred:** write only after partial commit; log new values; redo committed only.

### 27. What is a checkpoint?

A point where the DBMS flushes dirty pages and writes a checkpoint record. Recovery only needs to scan from the last checkpoint, not the whole log.

### 28. Shadow paging?

Updates go to new pages; the shadow page table keeps the old version. Commit switches the `db-pointer` atomically. No undo/redo log for page writes, but copying overhead and poor concurrency.

### 29. Isolation levels?

`READ UNCOMMITTED` → dirty reads possible; `READ COMMITTED` → no dirty reads; `REPEATABLE READ` → no non-repeatable reads; `SERIALIZABLE` → no phantom reads. Higher isolation = less concurrency.

### 30. Clustered vs non-clustered index?

- **Clustered:** physical row order matches the index; one per table; great for range scans.
- **Non-clustered:** separate index structure with row pointers; many per table; good for point lookups.

### 31. Dense vs sparse index?

Dense = one entry per search-key value/record. Sparse = one entry per block (requires ordered data). Sparse is smaller; dense can answer existence without fetching the block.

### 32. B-tree vs B+ tree?

| B-tree | B+ tree |
|---|---|
| Keys in internal nodes and leaves | All keys in leaves; internal nodes route |
| No leaf links | Leaves linked |
| Range query needs backtracking | Range query follows leaf links |
| Lower fan-out | Higher fan-out, shallower |

### 33. Hash index vs B+ tree?

Hash gives O(1) average equality lookup but cannot support range queries or `ORDER BY`. B+ tree supports equality, range, and ordered scans.

### 34. What is a covering index?

An index that contains all columns required by a query, so the DBMS answers from the index without reading the table (index-only scan).

### 35. `WHERE` vs `HAVING`?

`WHERE` filters rows **before** grouping; `HAVING` filters groups **after** `GROUP BY`. Aggregates cannot appear in `WHERE`.

### 36. `UNION` vs `UNION ALL`?

`UNION` removes duplicates (sort/hash); `UNION ALL` keeps all rows and is faster.

### 37. `DELETE` vs `TRUNCATE` vs `DROP`?

- `DELETE`: removes rows, can use `WHERE`, transactional, triggers fire.
- `TRUNCATE`: removes all rows, fast, usually cannot roll back, resets identity.
- `DROP`: removes the table structure and data.

### 38. View vs materialized view?

A view is a stored query (virtual table). A materialized view stores the result physically and must be refreshed; used for expensive analytical queries.

### 39. Trigger vs constraint?

Constraints are declarative, simple, and enforced by the DBMS. Triggers are procedural code fired by DML; use them for cross-row logic, auditing, and complex rules.

### 40. Stored procedure vs function?

A function returns a value and is often usable inside SQL; a procedure performs actions, may return multiple result sets, and is called with `CALL`/`EXEC`. Both are stored in the database.

### 41. OLTP vs OLAP?

OLTP: many short transactions, normalized, high concurrency. OLAP: few large analytical queries, denormalized star schema, columnar storage.

### 42. CAP theorem?

Under a network partition, a distributed system can guarantee at most two of **Consistency**, **Availability**, and **Partition tolerance**. Since partitions happen, real systems choose CP or AP.

### 43. ACID vs BASE?

ACID prioritizes strong consistency and transactions. BASE (Basically Available, Soft state, Eventually consistent) prioritizes availability and scale, common in NoSQL systems.

### 44. How does a query optimizer work?

It parses the SQL, rewrites it, enumerates access paths (index scan, table scan, join order/algorithm), estimates costs from statistics, and chooses the cheapest plan.

### 45. Why can an index make a query slower?

Every write must maintain the index; low-selectivity indexes may not be used; too many indexes increase storage and update cost; functions on indexed columns can prevent index use.

---

## 2. SQL practical round

### Schema

```sql
Department(dept_id, dept_name, location)
Employee(emp_id, emp_name, dept_id, salary, hire_date, manager_id, email)
Project(project_id, project_name, dept_id, budget)
WorksOn(emp_id, project_id, hours)
```

### Q1. Employees earning more than 50,000

```sql
SELECT emp_id, emp_name, salary
FROM Employee
WHERE salary > 50000;
```

### Q2. Employee name with department name

```sql
SELECT e.emp_name, d.dept_name
FROM Employee e
JOIN Department d ON e.dept_id = d.dept_id;
```

### Q3. Employees with no department

```sql
SELECT e.emp_name
FROM Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```

### Q4. Departments with no employees

```sql
SELECT d.dept_name
FROM Department d
WHERE NOT EXISTS (
    SELECT 1 FROM Employee e WHERE e.dept_id = d.dept_id
);
```

### Q5. Second-highest salary

```sql
SELECT MAX(salary)
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

### Q6. Nth-highest salary (MySQL/PostgreSQL)

```sql
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
LIMIT 1 OFFSET 2;   -- 3rd highest; OFFSET = n-1
```

### Q7. Department-wise average salary, only departments above 60,000

```sql
SELECT dept_id, AVG(salary) AS avg_salary
FROM Employee
GROUP BY dept_id
HAVING AVG(salary) > 60000;
```

### Q8. Top 3 salaries per department

```sql
SELECT *
FROM (
    SELECT e.*,
           DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
    FROM Employee e
) t
WHERE rnk <= 3;
```

### Q9. Employees working on more than two projects

```sql
SELECT emp_id, COUNT(DISTINCT project_id) AS projects
FROM WorksOn
GROUP BY emp_id
HAVING COUNT(DISTINCT project_id) > 2;
```

### Q10. Projects with no employees

```sql
SELECT p.project_name
FROM Project p
WHERE NOT EXISTS (
    SELECT 1 FROM WorksOn w WHERE w.project_id = p.project_id
);
```

### Q11. Employees who work on every project

```sql
SELECT e.emp_name
FROM Employee e
WHERE NOT EXISTS (
    SELECT 1
    FROM Project p
    WHERE NOT EXISTS (
        SELECT 1
        FROM WorksOn w
        WHERE w.emp_id = e.emp_id
          AND w.project_id = p.project_id
    )
);
```

This is the SQL version of relational division: “no project exists that the employee has not worked on”.

### Q12. Employee and manager name

```sql
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM Employee e
LEFT JOIN Employee m ON e.manager_id = m.emp_id;
```

### Q13. Running total of salaries by employee id

```sql
SELECT emp_id, salary,
       SUM(salary) OVER (ORDER BY emp_id) AS running_total
FROM Employee;
```

### Q14. Rank employees by salary

```sql
SELECT emp_name, salary,
       RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM Employee;
```

`RANK` leaves gaps after ties; `DENSE_RANK` does not; `ROW_NUMBER` always gives unique numbers.

### Q15. Employees hired in 2024

```sql
SELECT emp_name, hire_date
FROM Employee
WHERE hire_date >= '2024-01-01'
  AND hire_date <  '2025-01-01';
```

Use a range, not `YEAR(hire_date) = 2024`, so an index on `hire_date` can be used.

### Q16. Duplicate emails

```sql
SELECT email, COUNT(*) AS occurrences
FROM Employee
GROUP BY email
HAVING COUNT(*) > 1;
```

### Q17. Delete duplicate rows, keep the smallest id

```sql
DELETE e
FROM Employee e
JOIN Employee keep
  ON e.email = keep.email
 AND e.emp_id > keep.emp_id;
```

This self-join deletes every row that has a smaller-id twin.

### Q18. Give a 10% raise to the IT department

```sql
UPDATE Employee
SET salary = salary * 1.10
WHERE dept_id = (SELECT dept_id FROM Department WHERE dept_name = 'IT');
```

### Q19. Create a view for IT employees

```sql
CREATE VIEW IT_Employees AS
SELECT emp_id, emp_name, salary
FROM Employee
WHERE dept_id = (SELECT dept_id FROM Department WHERE dept_name = 'IT');
```

### Q20. Create an index for department + salary

```sql
CREATE INDEX idx_emp_dept_salary
ON Employee(dept_id, salary);
```

### Q21. Trigger to audit salary changes

```sql
CREATE TABLE Salary_Audit (
    emp_id INT,
    old_salary DECIMAL(10,2),
    new_salary DECIMAL(10,2),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TRIGGER trg_salary_audit
AFTER UPDATE ON Employee
FOR EACH ROW
INSERT INTO Salary_Audit (emp_id, old_salary, new_salary)
VALUES (OLD.emp_id, OLD.salary, NEW.salary);
```

Syntax varies by DBMS (Oracle uses `:OLD`/`:NEW` and `BEGIN ... END;`).

### Q22. Find the department with the highest average salary

```sql
SELECT dept_id, AVG(salary) AS avg_salary
FROM Employee
GROUP BY dept_id
ORDER BY avg_salary DESC
LIMIT 1;
```

For ties, use `RANK()`:

```sql
SELECT dept_id, avg_salary
FROM (
    SELECT dept_id, AVG(salary) AS avg_salary,
           RANK() OVER (ORDER BY AVG(salary) DESC) AS rnk
    FROM Employee
    GROUP BY dept_id
) t
WHERE rnk = 1;
```

### Q23. Employees whose salary is above their department average

```sql
SELECT e.emp_name, e.salary, e.dept_id
FROM Employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```

### Q24. Pivot: count employees per department per location

```sql
SELECT d.location,
       SUM(CASE WHEN d.dept_name = 'IT' THEN 1 ELSE 0 END) AS IT_count,
       SUM(CASE WHEN d.dept_name = 'HR' THEN 1 ELSE 0 END) AS HR_count
FROM Employee e
JOIN Department d ON e.dept_id = d.dept_id
GROUP BY d.location;
```

---

## 3. Query-output traps

### Trap 1 — NULL in aggregates

Table: `salary = 100, 200, NULL`.

- `COUNT(*) = 3`
- `COUNT(salary) = 2`
- `SUM(salary) = 300`
- `AVG(salary) = 150` (not 100)
- `AVG(COALESCE(salary,0)) = 100`

### Trap 2 — `NOT IN` with NULL

```sql
SELECT * FROM Employee
WHERE dept_id NOT IN (SELECT dept_id FROM Department);
```

If the subquery returns a NULL, the result is **empty**, because `x <> NULL` is unknown. Use `NOT EXISTS`.

### Trap 3 — `LEFT JOIN` duplicates

If one employee has three projects, joining `Employee LEFT JOIN WorksOn` returns three rows for that employee, not one. Use `COUNT(DISTINCT ...)` or a subquery.

### Trap 4 — `HAVING` without `GROUP BY`

```sql
SELECT COUNT(*) FROM Employee HAVING COUNT(*) > 10;
```

This is legal in many DBMSs: the whole table is one group.

### Trap 5 — `SELECT` alias in `WHERE`

```sql
SELECT salary * 12 AS annual FROM Employee WHERE annual > 600000;  -- error
```

Use the expression or a subquery/CTE, because `WHERE` runs before `SELECT`.

### Trap 6 — `UNION` column count

```sql
SELECT emp_name FROM Employee
UNION
SELECT emp_name, salary FROM Employee;  -- error: different column counts
```

### Trap 7 — `DELETE` without `WHERE`

`DELETE FROM Employee;` deletes every row. `TRUNCATE` is faster but usually not rollback-able.

---

## 4. Real-world analogies

| Concept | Analogy | Why it works |
|---|---|---|
| DBMS | Library with a catalog and librarian | Stores books, finds them, controls who borrows |
| Schema vs instance | Building blueprint vs people inside | Design vs current contents |
| Primary key | Aadhaar / roll number | Unique identity |
| Foreign key | “Reference: your manager’s employee ID” | Points to an existing record |
| Normalization | Separate drawers for shirts, socks, documents | One fact in one place |
| Denormalization | Keeping a duplicate shopping list on the fridge | Faster to read, risks being stale |
| Index | Book index | Jump to the page instead of scanning |
| B+ tree | Library shelf directory | Sorted, hierarchical, range-friendly |
| Hash index | Dictionary keyed by exact word | Fast exact lookup, no “range of words” |
| Transaction | Bank transfer | Debit and credit must both happen |
| 2PL | One key to a meeting room, returned at the end | Mutual exclusion; can deadlock |
| WAL | Write the plan in a diary before changing the machine | Recover after a crash |
| Checkpoint | Game save point | Restart from there, not the beginning |
| Isolation | Private scratch copy of a document | Others do not see your unfinished edits |
| Deadlock | Four cars at a 4-way stop | Each waits for the other |
| Query optimizer | GPS choosing a route | Many paths; pick the cheapest |

---

## 5. Rapid-fire MCQs

**Choose one answer.**

1. Which is **not** an ACID property?  
   (a) Atomicity (b) Consistency (c) Isolation (d) **Normalization**

2. 3NF removes:  
   (a) Partial dependency (b) **Transitive dependency** (c) Multivalued dependency (d) All joins

3. BCNF requires:  
   (a) Every attribute prime (b) **Every determinant is a superkey** (c) No NULLs (d) No foreign keys

4. `COUNT(*)` counts:  
   (a) Non-NULL values (b) **All rows** (c) Distinct rows (d) Only primary keys

5. `NULL = NULL` evaluates to:  
   (a) TRUE (b) FALSE (c) **UNKNOWN** (d) Error

6. `WHERE` filters:  
   (a) **Rows before grouping** (b) Groups after grouping (c) Columns (d) Indexes

7. `UNION ALL`:  
   (a) Removes duplicates (b) **Keeps duplicates** (c) Is always slower (d) Requires no columns

8. `TRUNCATE` normally:  
   (a) Can use `WHERE` (b) Fires row triggers (c) **Removes all rows quickly** (d) Removes the table structure

9. A primary key:  
   (a) Allows one NULL (b) **Is unique and NOT NULL** (c) Can appear many times (d) Is always an integer

10. A foreign key can reference:  
    (a) Only a primary key (b) **A primary or candidate key** (c) Any column (d) Only an integer column

11. A weak entity is identified by:  
    (a) Its own primary key (b) **Owner PK + partial key** (c) A foreign key only (d) A surrogate key only

12. An M:N relationship maps to:  
    (a) A foreign key on one side (b) **A junction table** (c) A view (d) A trigger

13. A 1:N relationship maps to:  
    (a) A junction table (b) **A foreign key on the many side** (c) A separate table always (d) A view

14. A natural join joins on:  
    (a) One chosen column (b) **All common attribute names** (c) Primary keys only (d) No columns

15. Relational division answers:  
    (a) “At least one” (b) **“For all”** (c) “None” (d) “Count”

16. Conflict serializability is tested by:  
    (a) A hash table (b) **A precedence graph** (c) A B+ tree (d) A trigger

17. 2PL guarantees:  
    (a) No deadlocks (b) **Conflict serializability** (c) No cascading rollback (d) High throughput

18. Strict 2PL holds:  
    (a) All locks until commit (b) **Exclusive locks until commit** (c) Shared locks until commit (d) No locks

19. In wait-die, an **older** transaction requesting a younger one’s resource:  
    (a) **Waits** (b) Dies (c) Wounds the younger (d) Aborts both

20. In wound-wait, an **older** transaction requesting a younger one’s resource:  
    (a) Waits (b) Dies (c) **Wounds the younger** (d) Aborts both

21. Timestamp read rule rejects when:  
    (a) `TS > WTS` (b) **`TS < WTS`** (c) `TS = RTS` (d) `TS > RTS`

22. WAL means:  
    (a) Write data before log (b) **Write log before data** (c) Write both together (d) No log

23. A checkpoint:  
    (a) Deletes the log (b) **Limits how far recovery scans** (c) Commits all transactions (d) Removes indexes

24. Shadow paging commits by:  
    (a) Deleting the log (b) **Switching the db-pointer** (c) Truncating the table (d) Dropping the index

25. A dense index has:  
    (a) One entry per block (b) **One entry per search-key value/record** (c) No entries (d) Only NULLs

26. A sparse index requires:  
    (a) Unsorted data (b) **Ordered data** (c) A hash table (d) A view

27. A table can have how many clustered indexes?  
    (a) 0 (b) **1** (c) 2 (d) Unlimited

28. In a B+ tree, all keys are in:  
    (a) The root (b) Internal nodes (c) **Leaves** (d) A hash table

29. A hash index is worst for:  
    (a) Equality lookup (b) **Range queries** (c) Exact match (d) Primary key lookup

30. A covering index:  
    (a) Covers the whole table (b) **Contains all columns needed by the query** (c) Is always clustered (d) Cannot be unique

31. OLTP schemas are usually:  
    (a) Denormalized star schemas (b) **Normalized (3NF/BCNF)** (c) Columnar only (d) Schema-less

32. OLAP schemas are usually:  
    (a) **Star/snowflake, denormalized** (b) 6NF only (c) Graph only (d) Key-value only

33. CAP theorem says a partitioned system can guarantee at most:  
    (a) One of three (b) **Two of three** (c) All three (d) None

34. BASE is associated with:  
    (a) Strict ACID (b) **Eventually consistent NoSQL systems** (c) Only relational databases (d) Only file systems

35. The leftmost-prefix rule applies to:  
    (a) Hash indexes (b) **Composite B-tree indexes** (c) Views (d) Triggers

### Answer key

1-d, 2-b, 3-b, 4-b, 5-c, 6-a, 7-b, 8-c, 9-b, 10-b, 11-b, 12-b, 13-b, 14-b, 15-b, 16-b, 17-b, 18-b, 19-a, 20-c, 21-b, 22-b, 23-b, 24-b, 25-b, 26-b, 27-b, 28-c, 29-b, 30-b, 31-b, 32-a, 33-b, 34-b, 35-b.

---

## 6. Scenario / design questions

### Scenario 1 — design a library database

**Entities:** `Book`, `Member`, `Loan`, `Author`, `Publisher`.

**Relationships:**

- `Book` M:N `Author` → `Book_Author(isbn, author_id)`.
- `Publisher` 1:N `Book`.
- `Member` 1:N `Loan`; `Book` 1:N `Loan` (a physical copy can be loaned many times over time).

**Tables:**

```text
Publisher(publisher_id PK, name, address)
Book(isbn PK, title, publisher_id FK, year, category)
Author(author_id PK, name)
Book_Author(isbn FK, author_id FK, PRIMARY KEY(isbn, author_id))
Member(member_id PK, name, email UNIQUE, phone)
Loan(loan_id PK, isbn FK, member_id FK, loan_date, due_date, return_date)
```

**Indexes:** `Loan(member_id, return_date)` for “current loans”; `Book(title)` for search; `Book_Author(author_id)` for “books by author”.

### Scenario 2 — design an e-commerce schema

**Entities:** `Customer`, `Product`, `Order`, `OrderItem`, `Payment`, `Address`.

**Key decisions:**

- `Order` 1:N `OrderItem`; `OrderItem` stores `quantity`, `unit_price` (price at purchase time).
- `Product` M:N `Category` if a product can be in multiple categories.
- `Payment` 1:N `Order` or 1:1; store `status`, `method`, `transaction_id`.
- Use a surrogate `order_id`; keep `order_number` as a human-readable unique key.

**Why store `unit_price` in `OrderItem`?** Product prices change; the order must preserve the price actually paid.

### Scenario 3 — why is this query slow?

```sql
SELECT * FROM Orders WHERE YEAR(order_date) = 2024;
```

**Problems:** `SELECT *` fetches unnecessary columns; `YEAR(order_date)` prevents a normal index on `order_date` from being used.

**Fix:**

```sql
SELECT order_id, customer_id, total
FROM Orders
WHERE order_date >= '2024-01-01'
  AND order_date <  '2025-01-01';
```

Add an index on `order_date`; consider a covering index for the selected columns.

### Scenario 4 — duplicate rows in a join

`Employee LEFT JOIN WorksOn` returns more rows than employees because one employee has many projects. Use `COUNT(DISTINCT project_id)` or pre-aggregate `WorksOn` in a subquery before joining.

### Scenario 5 — transaction deadlock in production

Two transactions update rows in opposite order:

```text
T1: UPDATE A; UPDATE B;
T2: UPDATE B; UPDATE A;
```

**Fix:** enforce a consistent lock order (e.g., always update the lower ID first), keep transactions short, use a lower isolation level if business rules allow, and add retry logic with exponential backoff.

---

## 7. Last-minute interview checklist

- [ ] DBMS vs file system in 30 seconds.
- [ ] 3-tier architecture and the components of a DBMS.
- [ ] Primary/candidate/super/foreign key differences.
- [ ] ER cardinality vs participation; weak entity.
- [ ] 1:N and M:N mapping rules.
- [ ] Natural join vs equijoin; relational division.
- [ ] 2NF/3NF/BCNF definitions and one example each.
- [ ] Lossless join and dependency preservation.
- [ ] ACID with the bank-transfer example.
- [ ] Conflict serializability and precedence graph.
- [ ] 2PL, strict 2PL, wait-die, wound-wait.
- [ ] Timestamp ordering rules.
- [ ] WAL, checkpoint, immediate vs deferred, shadow paging.
- [ ] Clustered vs non-clustered, dense vs sparse, B-tree vs B+ tree.
- [ ] `WHERE` vs `HAVING`, `UNION` vs `UNION ALL`, `DELETE`/`TRUNCATE`/`DROP`.
- [ ] Second-highest salary and top-N per group.
- [ ] One schema-design scenario (library or e-commerce).
- [ ] One “why is this query slow?” answer with an index fix.
