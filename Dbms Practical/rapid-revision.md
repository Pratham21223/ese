---
growlog_id: 01a260a7-46f0-7639-8dec-62b749518bbe
title: "Rapid Revision"
scope: dbms
created_at: 2026-12-10T15:51:45.136Z
updated_at: 2026-12-10T16:03:34.647Z
archived: false
---



# DBMS — Rapid Revision Sheet

> One-file recall sheet. Read this the night before an interview or exam. The chapters explain; this file reminds.

---

## 1. The 12 sentences that cover Unit 1

1. A **database** is organized related data; a **DBMS** is the software that stores, manages, and controls access to it.
2. A file system lacks concurrency control, integrity constraints, recovery, querying, and fine-grained security.
3. The three views are **physical** (storage), **logical** (schema), and **external** (user views).
4. **Schema** = design; **instance** = data at a moment.
5. **Logical independence** = change the conceptual schema without breaking views.
6. **Physical independence** = change storage/indexes without changing the schema.
7. **DDL** defines, **DML** manipulates, **DQL** queries, **DCL** controls privileges, **TCL** controls transactions.
8. Users: naïve, application programmer, sophisticated, specialized.
9. **DBA**: schema, storage/access methods, schema modification, authorization, maintenance.
10. **3-tier**: client → application server → database server.
11. **OLTP** = many short writes, normalized; **OLAP** = large reads, denormalized.
12. A **DBMS** is not a database; the database is the data.

---

## 2. ER model — one-screen map

```text
ENTITY (rectangle)
  ├── strong: own key
  └── weak: owner key + partial key (double rectangle, double diamond)

ATTRIBUTE (ellipse)
  ├── simple
  ├── composite (name → first/middle/last)
  ├── multivalued (double ellipse)
  ├── derived (dashed ellipse)
  └── key (underlined)

RELATIONSHIP (diamond)
  ├── degree: unary, binary, ternary
  ├── cardinality: 1:1, 1:N, N:1, M:N
  └── participation: total (double line), partial (single line)

EER
  ├── specialization (top-down, ISA)
  ├── generalization (bottom-up)
  ├── aggregation (relationship as entity)
  ├── disjoint / overlapping
  └── union type / category
```

### Mapping rules

| ER construct | Relational mapping |
|---|---|
| Strong entity | Table with its simple attributes; choose a key |
| Weak entity | Table with owner PK + partial key; PK = both |
| Multivalued attribute | Separate table: entity PK + value |
| 1:1 | FK on the total-participation side |
| 1:N | FK on the **many** side |
| M:N | Junction table with both PKs + relationship attributes |
| Specialization | Single table + discriminator, or table per subclass, or table per concrete class |
| Aggregation | Treat the relationship as an entity with FKs |

---

## 3. Relational algebra — symbols

| Symbol | Name | Meaning |
|---|---|---|
| `σ` | Selection | Filter rows |
| `π` | Projection | Select columns, remove duplicates |
| `ρ` | Rename | Rename relation/attributes |
| `∪` | Union | Rows in R or S |
| `∩` | Intersection | Rows in both |
| `−` | Difference | Rows in R not S |
| `×` | Cartesian product | All pairs |
| `⋈` | Join | Theta/equi/natural |
| `⟕ ⟖ ⟗` | Outer joins | Keep unmatched rows |
| `÷` | Division | “For all” |

**Set operators require union-compatible relations:** same number of attributes, compatible domains.

---

## 4. SQL — syntax and order

### Logical order

```text
FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

### Core syntax

```sql
SELECT [DISTINCT] columns
FROM table
[JOIN table ON condition]
WHERE row_condition
GROUP BY columns
HAVING group_condition
ORDER BY columns [ASC|DESC]
LIMIT n;

INSERT INTO t (cols) VALUES (...);
UPDATE t SET col = expr WHERE condition;
DELETE FROM t WHERE condition;
```

### Constraint cheat sheet

```sql
PRIMARY KEY (col)
UNIQUE (col)
NOT NULL
CHECK (condition)
FOREIGN KEY (col) REFERENCES parent(pk)
    ON DELETE {CASCADE | SET NULL | SET DEFAULT | RESTRICT}
```

### Joins

| Join | Returns |
|---|---|
| `INNER JOIN` | Matches only |
| `LEFT JOIN` | All left + matches |
| `RIGHT JOIN` | All right + matches |
| `FULL OUTER JOIN` | All rows both sides |
| `CROSS JOIN` | Cartesian product |
| Self join | Table joined to itself |

### Aggregate rules

- `COUNT(*)` = rows; `COUNT(col)` = non-NULL values.
- `AVG(col)` ignores NULLs.
- Every non-aggregated `SELECT` column must be in `GROUP BY`.
- `WHERE` before grouping; `HAVING` after.

### Set operators

| Operator | Duplicates |
|---|---|
| `UNION` | Removed |
| `UNION ALL` | Kept |
| `INTERSECT` | Removed |
| `EXCEPT` / `MINUS` | Removed |

### String functions

`SUBSTR`, `ASCII`, `CHR`, `CONCAT`, `||`, `STUFF`, `CHARINDEX`, `LEN`, `LTRIM`, `RTRIM`, `UPPER`, `LOWER`, `REPLACE`, `LPAD`, `RPAD`.

---

## 5. Normalization — algorithm and answers

### Candidate key algorithm

```text
1. Compute closure of each attribute set.
2. If closure = all attributes, it is a superkey.
3. Remove redundant attributes until minimal → candidate key.
4. A prime attribute belongs to at least one candidate key.
```

### Normal-form test

| Form | Test |
|---|---|
| **1NF** | All values atomic |
| **2NF** | 1NF + no non-prime attribute depends on part of a candidate key |
| **3NF** | 2NF + for every `X → A`, X is a superkey **or** A is prime |
| **BCNF** | For every non-trivial `X → Y`, X is a superkey |

### Classic examples

| Relation / FDs | Highest NF | Why |
|---|---|---|
| `R(A,B,C,D)`, `AB→C, C→D, D→A` | 3NF | `C→D`, `D→A` have prime dependents; not BCNF |
| `R(A,B,C,D,E)`, `AB→C, C→D, D→E` | 2NF | `C→D`, `D→E` transitive |
| `R(A,B,C,D)`, `A→B, B→C, C→D` | 2NF | transitive chain |
| `R(A,B,C)`, `AB→C, C→A` | 3NF | C→A has prime A; not BCNF |
| `R(A,B,C,D)`, `AB→CD, D→A` | 3NF | D→A has prime A; not BCNF |

### Decomposition checks

- **Lossless:** `R1 ∩ R2 → R1` or `R1 ∩ R2 → R2`.
- **Dependency-preserving:** every FD can be checked inside one table.
- **BCNF:** may lose dependency preservation.
- **3NF:** always achievable with lossless + dependency-preserving decomposition.

---

## 6. Transactions — one-screen map

```text
ACID
├── Atomicity   : all or nothing
├── Consistency : valid state → valid state
├── Isolation   : concurrent transactions do not see uncommitted work
└── Durability  : committed changes survive crashes

States: Active → Partially committed → Committed
                 └→ Failed → Aborted
```

### Serializability

- **Conflict:** different transactions, same item, at least one write.
- **Precedence graph:** edge `Ti → Tj` for each conflict; cycle = not conflict serializable.
- **View serializable:** same reads-from and final writes; every conflict-serializable schedule is view-serializable, not vice versa.

### Recoverability

| Type | Rule |
|---|---|
| Recoverable | Writer commits before reader commits |
| Cascadeless | Writer commits before reader reads |
| Strict | No read/write of uncommitted data |

### Locking

| Mode | Read | Write | Compatible with |
|---|---|---|---|
| S | Yes | No | S |
| X | Yes | Yes | Nothing |

- **2PL:** growing then shrinking; guarantees conflict serializability.
- **Strict 2PL:** hold X locks until commit.
- **Rigorous 2PL:** hold all locks until commit.
- **Conservative 2PL:** acquire all locks before start; deadlock-free.

### Timestamp ordering

| Operation | Reject if | Else |
|---|---|---|
| Read Q | `TS(Ti) < WTS(Q)` | `RTS(Q) = max(RTS(Q), TS(Ti))` |
| Write Q | `TS(Ti) < RTS(Q)` or `TS(Ti) < WTS(Q)` | `WTS(Q) = TS(Ti)` |

**Thomas write rule:** ignore the write if `TS(Ti) < WTS(Q)`.

### Deadlock

| Method | Older requests younger’s resource | Younger requests older’s resource |
|---|---|---|
| Wait-die | Waits | Dies |
| Wound-wait | Wounds younger | Waits |

### Recovery

- **WAL:** log before data.
- **Immediate:** old + new values; undo uncommitted, redo committed.
- **Deferred:** new value only; redo committed.
- **Checkpoint:** redo committed after checkpoint; undo active/uncommitted.
- **Shadow paging:** switch `db-pointer` on commit.
- **ARIES:** analysis → redo → undo; LSN + CLR.

### Isolation levels

| Level | Dirty read | Non-repeatable | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | Yes | Yes | Yes |
| READ COMMITTED | No | Yes | Yes |
| REPEATABLE READ | No | No | Possible |
| SERIALIZABLE | No | No | No |

---

## 7. Indexing — formulas and answers

### Block calculations

```text
records/block      = floor(block_size / record_size)
data blocks        = ceil(rows / records_per_block)
index entries/block= floor(block_size / entry_size)
dense index blocks = ceil(rows / entries_per_block)
sparse index blocks= ceil(data_blocks / entries_per_block)
levels             = repeated ceil(index_blocks / entries_per_block)
```

### Lecture example

- Record 128 B, block 512 B → 4 records/block; 100 rows → 25 data blocks.
- Index entry 16 B → 32 entries/block; dense index → 4 blocks; sparse → 1 block.
- 1,000 rows → 250 data blocks; dense index → 32 blocks; level 2 → 1 block.

### B+ tree capacity

```text
internal: P·p + K·(p−1) ≤ B
leaf:     (K + P)·L + P ≤ B
```

Example: B = 512, K = 10, P = 6 → internal order 32, leaf capacity 31.

### B-tree vs B+ tree

| B-tree | B+ tree |
|---|---|
| Keys in internal + leaves | All keys in leaves |
| No leaf links | Leaves linked |
| Range query backtracks | Range query follows links |
| Lower fan-out | Higher fan-out |

### Dense vs sparse

| Dense | Sparse |
|---|---|
| One entry per record/value | One entry per block |
| Larger | Smaller |
| Secondary indexes | Primary/clustered indexes |

### Hash index

- O(1) average equality; no range/order support.
- Load factor `α = n/m`; keep α low.
- Chaining vs open addressing.

---

## 8. Must-know numerical answers

| Problem | Answer |
|---|---|
| `R(A,B,C,D)`, `AB→C, C→D, D→A` | Candidate keys AB, BC, BD; highest 3NF |
| `R(A,B,C,D,E)`, `AB→C, C→D, D→E` | Candidate key AB; highest 2NF |
| `R(A,B,C,D)`, `A→B, B→C, C→D` | Candidate key A; highest 2NF |
| `R(A,B,C)`, `AB→C, C→A` | Candidate keys AB, BC; 3NF not BCNF |
| `R(A,B,C,D)`, `AB→CD, D→A` | Candidate keys AB, BD; 3NF not BCNF |
| 1,000 rows, 128 B record, 512 B block | 25 data blocks, 4 dense index blocks |
| 50,000 rows, 200 B record, 1 KB block | 10,000 data blocks, 782 dense index blocks |
| B+ tree B=512, K=10, P=6 | order 32, leaf capacity 31 |
| Hash 10 slots, keys 12,22,32,42 | slots 2,3,4,5; 6 extra probes |

---

## 9. Top 25 traps

1. DBMS ≠ database.
2. Schema ≠ instance.
3. Logical ≠ physical independence.
4. Primary key = unique + not null; unique allows NULL.
5. Foreign key can reference a candidate key and can be NULL.
6. Weak entity key = owner PK + partial key.
7. 2NF only matters with a composite key.
8. 3NF allows a prime dependent; BCNF does not.
9. Lossless ≠ dependency-preserving.
10. Natural join uses **all** common attributes.
11. `π` removes duplicates; SQL `SELECT` does not.
12. `COUNT(*)` counts rows; `COUNT(col)` skips NULLs.
13. `WHERE` before grouping; `HAVING` after.
14. `NOT IN` with NULL can return nothing.
15. `UNION` removes duplicates; `UNION ALL` does not.
16. `DELETE` can use `WHERE`; `TRUNCATE` cannot.
17. Conflict serializability = acyclic precedence graph.
18. 2PL prevents conflicts, not deadlocks.
19. Strict 2PL holds X locks until commit.
20. Timestamp read rejects when `TS < WTS`.
21. Thomas write ignores an obsolete write.
22. Checkpoint does not mean all prior transactions are committed.
23. Dense index = per record; sparse = per block.
24. One clustered index per table.
25. B+ tree leaves are linked; B-tree leaves are not.

---

## 10. 60-second answers

**“What is normalization?”**  
Organizing relations to remove redundancy and anomalies. 1NF makes values atomic, 2NF removes partial dependencies, 3NF removes transitive dependencies, BCNF makes every determinant a superkey. The trade-off is more joins.

**“What is ACID?”**  
Atomicity — all or nothing; Consistency — valid state to valid state; Isolation — concurrent transactions don’t see uncommitted work; Durability — committed changes survive crashes.

**“How do you make a schedule serializable?”**  
Build a precedence graph; if acyclic, it is conflict serializable. Otherwise use 2PL, timestamp ordering, or validation. 2PL guarantees conflict serializability but can deadlock.

**“B-tree vs B+ tree?”**  
B-tree stores keys in internal nodes and leaves; B+ tree stores all keys in leaves and links the leaves. B+ trees have higher fan-out and better range scans, which is why databases use them.

**“Why is my query slow?”**  
Check the plan: full table scan, missing index, function on an indexed column, `SELECT *`, wrong join order, stale statistics, or too many rows returned. Fix with a selective index, a range predicate, a covering index, or a better join.

**“SQL vs NoSQL?”**  
SQL gives a fixed schema, joins, ACID transactions, and strong consistency. NoSQL gives flexible schemas and horizontal scale, often with BASE/eventual consistency. Choose based on access patterns, consistency needs, and scale.

---

## 11. Final checklist

- [ ] I can draw the three-level architecture.
- [ ] I can explain every ER symbol and mapping rule.
- [ ] I can write 20 SQL queries without looking.
- [ ] I can find candidate keys and the highest normal form.
- [ ] I can test lossless join and dependency preservation.
- [ ] I can draw a precedence graph and apply 2PL.
- [ ] I can apply timestamp ordering and wait-die/wound-wait.
- [ ] I can explain WAL, checkpoints, and shadow paging.
- [ ] I can compute index blocks and B+ tree fan-out.
- [ ] I can answer the 35 rapid-fire MCQs.
- [ ] I can design a small schema and justify the keys/indexes.
