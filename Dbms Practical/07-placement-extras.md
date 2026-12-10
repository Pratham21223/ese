---
growlog_id: 01a260a7-46e8-77f8-92c1-431df85d7ca9
title: "07 Placement Extras"
scope: dbms
created_at: 2026-12-10T15:51:45.128Z
updated_at: 2026-12-10T15:51:45.128Z
archived: false
---


# DBMS — Placement Extras (Beyond the Six Units)

> These topics are not printed in the DJS23 six units, but they appear in placement interviews and in real projects. Read this after the core chapters.

---

## 1. Query processing pipeline

```text
SQL text
  → Parser            (syntax tree)
  → Analyzer          (semantic checks, catalog lookup)
  → Rewriter          (views, subqueries, predicates)
  → Optimizer         (enumerate plans, estimate cost)
  → Executor          (run the plan, return rows)
```

**Logical plan:** what to do (scan, join, filter, aggregate).
**Physical plan:** how to do it (index scan vs table scan, hash join vs nested loop).

---

## 2. Access paths

| Path | When the optimizer chooses it |
|---|---|
| **Full table scan** | Small table, low selectivity, or no usable index |
| **Index scan** | Selective predicate; index covers the filter |
| **Index-only scan** | Covering index has all needed columns |
| **Bitmap index scan** | Low-cardinality column, combining multiple predicates |
| **Clustered index scan** | Range query on the clustering key |

**Selectivity** ≈ fraction of rows a predicate passes. High selectivity (few rows) favors an index; low selectivity (many rows) favors a scan.

### Numerical 1 — scan vs index

Table: 1,000,000 rows, 100,000 blocks. Index on `status` with 4 distinct values.

- `WHERE status = 'ACTIVE'` matches ~25% = 250,000 rows. An index scan would touch ~250,000 row pointers plus index blocks; a full scan of 100,000 blocks is often cheaper.
- `WHERE email = 'a@b.com'` matches 1 row. A unique index touches ~3–4 blocks; clearly better.

**Rule:** an index is most useful when the predicate is selective and the table is large.

---

## 3. Join algorithms

| Algorithm | Idea | Cost (block I/O, simplified) | Best when |
|---|---|---|---|
| **Nested-loop** | For each outer row/block, scan inner | `B_R × B_S + B_R` | Small tables, indexed inner |
| **Block nested-loop** | For each outer **block**, scan inner | `B_R × B_S + B_R` (fewer buffer reads) | Small memory |
| **Index nested-loop** | For each outer row, index lookup in inner | `R × index_cost` | Inner has an index |
| **Hash join** | Build hash table on smaller relation, probe with larger | `3(B_R + B_S)` | Equijoin, enough memory |
| **Sort-merge join** | Sort both, merge | `B_R log B_R + B_S log B_S + B_R + B_S` | Already sorted / range joins |

### Numerical 2 — nested loop vs hash join

`R` = 100 blocks, `S` = 1,000 blocks.

```text
Nested loop: 100 × 1,000 + 100 = 100,100 block reads
Hash join:   3 × (100 + 1,000) = 3,300 block reads
```

Hash join is ~30× cheaper for this size, assuming enough memory for the hash table. If memory is tight, partitioned hash join spills to disk.

---

## 4. NoSQL and CAP

| Type | Model | Example | Good for |
|---|---|---|---|
| **Key–value** | `key → value` | Redis, DynamoDB | Caches, sessions, simple lookups |
| **Document** | JSON-like documents | MongoDB, CouchDB | Flexible schemas, content |
| **Column-family** | Rows with dynamic columns | Cassandra, HBase | Time-series, wide sparse data |
| **Graph** | Nodes + edges | Neo4j | Social networks, recommendations |

**CAP theorem:** under a network partition, a distributed system can guarantee at most two of:

- **Consistency** — every read sees the latest write,
- **Availability** — every request gets a response,
- **Partition tolerance** — the system keeps working despite dropped messages.

Since partitions happen, real systems choose **CP** (consistent, may reject) or **AP** (available, eventually consistent).

**BASE:** Basically Available, Soft state, Eventually consistent — the usual NoSQL trade-off.

**ACID vs BASE:**

| ACID | BASE |
|---|---|
| Strong consistency | Eventual consistency |
| Transactions | Compensating actions |
| Single-node or tightly coupled | Distributed, horizontally scaled |
| Banking, inventory | Feeds, sessions, analytics |

---

## 5. OLTP vs OLAP and warehousing

| Point | OLTP | OLAP |
|---|---|---|
| Workload | Short reads/writes | Large analytical reads |
| Schema | Normalized (3NF/BCNF) | Star/snowflake |
| Storage | Row-oriented | Column-oriented |
| Indexes | Many small B-tree indexes | Bitmap, columnar, covering |
| Transactions | Strict ACID | Batch loads, read-heavy |
| Example | Order placement | Monthly sales report |

**Star schema:** one fact table + dimension tables.
**Snowflake:** dimensions normalized into sub-dimensions.
**ETL:** extract → transform → load. **ELT:** load first, transform in the warehouse.

---

## 6. Schema-design patterns

| Pattern | Use | Trap |
|---|---|---|
| **Surrogate key** | Stable, compact PK | Keep the natural key as a unique constraint |
| **Natural key** | Meaningful identifier (email, ISBN) | Can change; avoid as PK if volatile |
| **Audit columns** | `created_at`, `updated_at`, `created_by` | Use DB defaults/time zone consistently |
| **Soft delete** | `deleted_at` instead of physical delete | Every query must filter; indexes include it |
| **Temporal/history table** | Keep versions of a row | Two-table pattern or system-versioned tables |
| **Polymorphic association** | One table links to several entity types | Hard to enforce FKs; consider separate junction tables |
| **Money** | `DECIMAL`, never `FLOAT` | Store currency code; define rounding |
| **Enum/lookup table** | Status codes | Lookup table gives referential integrity and descriptions |

### Numerical 3 — storage estimate

Table: 10 million orders. Columns: `order_id` (8 B), `customer_id` (8 B), `status` (1 B), `total` (8 B), `created_at` (8 B) = 33 B/row. Block = 8 KB, overhead 20%.

```text
row size ≈ 33 B
rows/block ≈ floor(8192 × 0.8 / 33) = 198
blocks ≈ ceil(10,000,000 / 198) = 50,506
size ≈ 50,506 × 8 KB ≈ 395 MB
```

Add indexes and TOAST/large values on top; this is a lower bound.

---

## 7. Stored procedures vs functions

| Procedure | Function |
|---|---|
| Called with `CALL`/`EXEC` | Called inside SQL expressions |
| May return multiple result sets | Returns one value/table |
| Can manage transactions | Usually cannot commit/rollback inside |
| Used for business workflows | Used for reusable calculations |

**Placement trap:** business logic in triggers/procedures is hard to test and version; keep it minimal and documented.

---

## 8. Query-optimization checklist

1. Read the **execution plan** (`EXPLAIN`, `EXPLAIN ANALYZE`).
2. Check for **full scans** on large tables.
3. Add a **selective index** on filter/join columns.
4. Avoid **functions on indexed columns** in `WHERE`.
5. Use **covering indexes** for hot queries.
6. Select only needed columns (avoid `SELECT *`).
7. Pre-aggregate or materialize expensive reports.
8. Check **statistics** freshness.
9. Avoid **N+1 queries** in application code.
10. Paginate large results; use keyset pagination instead of large `OFFSET`.

---

## 9. Ten extra interview questions

**1. Why is `SELECT *` bad?**  
It fetches unnecessary columns, increases I/O and network traffic, can break covering indexes, and makes the code fragile to schema changes.

**2. Why can an index make writes slower?**  
Every insert/update/delete must maintain the index B+ tree, causing extra page splits and I/O.

**3. What is a covering index?**  
An index that contains all columns needed by a query, so the DBMS can answer from the index alone.

**4. What is a composite index’s leftmost-prefix rule?**  
An index on `(a,b)` helps filters on `a`, or `a` and `b`, but not on `b` alone.

**5. Why use a surrogate key?**  
It is stable, compact, and independent of business data; natural keys can change and are often wider.

**6. What is a materialized view?**  
A physically stored query result that must be refreshed; good for expensive analytical queries.

**7. What is the N+1 query problem?**  
The application issues one query for a list and then one query per row for related data; fix with a join or batch fetch.

**8. What is optimistic vs pessimistic locking?**  
Pessimistic locks rows before update; optimistic checks a version/timestamp at commit and retries on conflict.

**9. What is sharding?**  
Horizontal partitioning of data across nodes by a shard key; trades cross-shard joins/transactions for scale.

**10. What is the difference between replication and partitioning?**  
Replication copies the same data for availability/read scale; partitioning splits different data for capacity/scale.

---

## 10. Extra numericals

### Numerical 4 — index cost

Table 1,000,000 rows, 100,000 blocks. Index height 3, one matching row.

```text
Index lookup: 3 index blocks + 1 data block = 4 block reads
Full scan: 100,000 block reads
```

If the predicate matches 10% of rows (100,000 rows), an index scan may touch ~100,000 data blocks plus index blocks — worse than a full scan. The optimizer uses selectivity and clustering to decide.

### Numerical 5 — hash join memory

`R` = 1,000,000 rows × 100 B = 100 MB; `S` = 100,000 rows × 100 B = 10 MB. Hash join builds on `S` (10 MB) if memory allows; probe with `R`. If the build side exceeds memory, partitioned hash join spills.

### Numerical 6 — sharding

100 million users, 16 shards. Ideal distribution = `100,000,000 / 16 = 6,250,000` users per shard. A hot shard key (e.g., a celebrity) can skew this; use a composite key or salting.

---

## 11. Final checklist

- [ ] Explain the query-processing pipeline.
- [ ] Read an `EXPLAIN` plan.
- [ ] Choose between table scan and index scan.
- [ ] Compare nested-loop, hash, and sort-merge join.
- [ ] Explain CAP, BASE, and ACID vs BASE.
- [ ] Choose SQL vs NoSQL for a scenario.
- [ ] Design a star schema.
- [ ] Choose surrogate vs natural keys.
- [ ] Avoid N+1 queries.
- [ ] Explain sharding vs replication.
