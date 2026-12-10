---
growlog_id: 01a260a7-46d3-74be-9c50-8fa73e0136fd
title: "06 Indexing and B Trees"
scope: dbms
created_at: 2026-12-10T15:51:45.107Z
updated_at: 2026-12-10T15:51:45.107Z
archived: false
---


# Chapter 6 — Indexing, B-Trees and B+ Trees

> **Syllabus:** Types of indexes — single-level ordered indexes, multilevel indexes, overview of B-trees and B+ trees.
>
> **What the lectures emphasise:** why indexing is needed, dense vs sparse, primary/clustered/secondary indexes, multilevel indexes, the block calculations, and the B-tree/B+ tree structure.

---

## 6.1 Why indexing?

A table is stored in **data blocks** on disk. Without an index, finding one row may require scanning every block — a full table scan.

An **index** is a small auxiliary structure that maps a **search key** to the location of the matching row(s). It trades extra storage and write cost for much faster reads.

**Lecture framing:** indexing concerns the organization of data inside a database. A block pointer is maintained for each block along with the ordered key values.

```text
Data file:      [block 1: rows 1–4] [block 2: rows 5–8] [block 3: rows 9–12]
Index:          key 1 → block 1
                key 5 → block 2
                key 9 → block 3
```

---

## 6.2 Index terminology

| Term | Meaning |
|---|---|
| **Search key** | The attribute(s) used to look up records |
| **Index entry** | A pair `(search key, pointer)` |
| **Data block** | The unit of disk I/O (e.g., 512 B, 4 KB, 8 KB) |
| **Fan-out** | Number of pointers/children per index node |
| **Dense index** | One index entry for **every** search-key value |
| **Sparse index** | One index entry for **some** values, usually one per block |
| **Primary index** | Index on the ordered key field of the data file |
| **Clustered index** | Index on a non-key field that determines the physical order |
| **Secondary index** | Index on a non-ordering field; usually dense |
| **Single-level index** | One index file |
| **Multilevel index** | An index over an index |
| **Composite index** | Index on two or more columns |
| **Covering index** | Index that contains all columns needed by a query |

### Dense vs sparse

| Dense | Sparse |
|---|---|
| One entry per record/search-key value | One entry per block (or per distinct value) |
| Larger index | Smaller index |
| Can answer existence without touching data | Usually must fetch the block |
| Common for secondary indexes | Common for primary/clustered indexes |

**Sparse index requirement:** the data file must be **ordered** on the search key; otherwise “one entry per block” cannot guarantee the key is in that block.

### Primary vs secondary

| Point | Primary index | Secondary index |
|---|---|---|
| Data order | File sorted on the key | File not sorted on this key |
| Entries | Usually sparse (one per block) | Usually dense (one per record/value) |
| Lookup | Index → block → scan | Index → record pointer |
| Count | Number of blocks | Number of records (or distinct values) |

**Clustered index:** the physical order of rows matches the index order. A table can have at most one clustered index (in SQL Server/MySQL InnoDB) because rows can be physically sorted only one way.

---

## 6.3 Index block calculations (lecture example)

**Given:**

- Record size = 128 B.
- Block size = 512 B.
- Index entry = key (10 B) + pointer (6 B) = 16 B.

**Step 1 — records per data block:**

```text
records/block = floor(512 / 128) = 4
```

**Step 2 — data blocks for 100 records:**

```text
data blocks = ceil(100 / 4) = 25
```

**Step 3 — index entries per block:**

```text
entries/block = floor(512 / 16) = 32
```

**Step 4 — index blocks for 100 records (dense index):**

```text
index blocks = ceil(100 / 32) = ceil(3.125) = 4
```

If the index is **sparse** (one entry per data block), only 25 entries are needed:

```text
index blocks = ceil(25 / 32) = 1
```

**Step 5 — scale to 1,000 records:**

```text
data blocks      = ceil(1000 / 4)  = 250
dense index blocks = ceil(1000 / 32) = 32
```

**Step 6 — multilevel index:**

```text
Level 1 (base index): 32 blocks
Level 2: ceil(32 / 32) = 1 block
Total index levels = 2
```

A search now costs about `2 index reads + 1 data read = 3 block accesses`, instead of scanning up to 250 data blocks.

---

## 6.4 Multilevel indexing

When a single-level index is too large to fit in memory, build an index over the index.

```text
Level 2:        [ 1, 33, 65, ... ]       (sparse over level 1)
                  │
Level 1:   [1→B1] [33→B33] [65→B65] ...  (sparse over data)
                  │
Data:      block 1 ... block 33 ... block 65 ...
```

**Why it helps:** each level reduces the number of blocks; the top level is small enough to stay in memory. The height is logarithmic in the number of entries.

**Numerical — three-level index:**

- Data blocks = 10,000.
- Index entries per block = 100.
- Level 1 = `ceil(10,000/100) = 100` blocks.
- Level 2 = `ceil(100/100) = 1` block.
- Search cost ≈ `2 index reads + 1 data read = 3` accesses.

If the top level is cached, the cost drops to `1 index read + 1 data read = 2` accesses.

---

## 6.5 B-trees

A **B-tree** is a balanced multi-way search tree. It is designed for disk pages, so each node holds many keys and children.

**Properties of a B-tree of order `m`:**

1. Every node has at most `m` children (and `m−1` keys).
2. Every node except the root has at least `ceil(m/2)` children.
3. The root has at least 2 children unless it is a leaf.
4. A node with `k` children has `k−1` keys, stored in sorted order.
5. All leaves are at the same level.
6. Keys are stored in **both internal nodes and leaves**.
7. Search, insert, delete are `O(log n)`.

**Node shape:**

```text
[ P0 | K1 | P1 | K2 | P2 | ... | K(n-1) | P(n-1) ]
```

`P0` points to keys `< K1`; `P1` points to keys between `K1` and `K2`; and so on.

**Search:** compare the target with the keys in the node, follow the appropriate child pointer, repeat until found or a leaf is reached.

**Insertion:** insert into the correct leaf; if it overflows, split around the median and promote the median to the parent; splits can propagate to the root.

**Deletion:** remove the key; if a node underflows, borrow from a sibling or merge with a sibling; the root may shrink.

---

## 6.6 B+ trees

A **B+ tree** is a variant optimized for range queries and sequential access.

**Differences from a B-tree:**

| Point | B-tree | B+ tree |
|---|---|---|
| Where keys are stored | Internal nodes and leaves | **All keys in leaves**; internal nodes only route |
| Duplicate keys | Each key appears once | A key may appear in an internal node and again in a leaf |
| Leaf links | None | Leaves are linked in a sequence |
| Range query | Tree traversal + backtracking | Find first leaf, then follow leaf links |
| Search path | May stop at an internal node | Always reaches a leaf |
| Fan-out | Slightly lower (keys + pointers in internal nodes) | Higher (internal nodes hold only separator keys) |
| Use | General index | Database indexes, range scans |

**B+ tree properties (order `p` = max children):**

- Internal node: at most `p` pointers and `p−1` separator keys.
- Leaf node: at most `p−1` key-pointer pairs (plus a next-leaf pointer).
- Every node except root is at least half full.
- All leaves are at the same level.
- The root is the only node allowed to have fewer than `ceil(p/2)` children.

**Search:** traverse from root to leaf using separator keys; then scan the leaf (and possibly the linked leaves).

---

## 6.7 B+ tree capacity and height (numerical)

**Given:**

- Block size `B = 512 B`.
- Key size `K = 10 B`.
- Pointer size `P = 6 B`.
- One next-leaf pointer in each leaf.

**Internal node capacity:**

```text
P·p + K·(p−1) ≤ B
6p + 10(p−1) ≤ 512
16p ≤ 522
p ≤ 32.6 → p = 32
```

So an internal node has at most **32 children** and **31 keys**.

**Leaf capacity:**

```text
(K + P)·L + P ≤ B
16L + 6 ≤ 512
L ≤ 31.6 → L = 31
```

So a leaf holds at most **31 key-pointer pairs**.

**Height for 1,000,000 keys:**

```text
Leaf blocks      = ceil(1,000,000 / 31) = 32,259
Level above      = ceil(32,259 / 32) = 1,009
Next level       = ceil(1,009 / 32) = 32
Root             = 1
```

The tree has **4 levels** (root + 3 internal levels) above the leaves. A lookup costs at most `4 index reads + 1 data read = 5` block accesses; with the root cached, 4.

**Placement insight:** high fan-out is why B+ trees are shallow. A 4-level B+ tree can index millions of rows, which is why databases use them instead of binary search trees.

---

## 6.8 B+ tree insertion example

**Order 4** (max 4 children, max 3 keys per node). Insert `10, 20, 30, 40, 50`.

```text
Insert 10, 20, 30:
[10 | 20 | 30]

Insert 40 → overflow [10,20,30,40]
Split: left [10,20], right [30,40], copy up 30:
        [30]
       /    \
 [10,20]  [30,40]

Insert 50 → right leaf [30,40,50] fits:
        [30]
       /    \
 [10,20]  [30,40,50]
```

**Search 40:** root `30` → right child → leaf `[30,40,50]` → found.

**Range query 20–40:** find 20 in the left leaf, then follow the leaf link to the right leaf, collecting `20, 30, 40`.

---

## 6.9 Hashing indexes (placement extension)

A **hash index** computes `bucket = h(key)`. It is excellent for equality lookups (`WHERE id = 42`) but poor for range queries (`WHERE id BETWEEN 10 AND 20`) because hashing destroys order.

| Index | Equality | Range | Ordered scan |
|---|---|---|---|
| B+ tree | Good | **Excellent** | Yes |
| Hash | **Excellent** (O(1) average) | Poor | No |
| Bitmap | Good for low-cardinality columns | Poor | No |

**Static hashing:** fixed number of buckets; overflow chains grow as data grows.
**Dynamic hashing:** extendible/linear hashing grows the bucket count gradually.

**Collision resolution:** chaining (linked list per bucket), open addressing (linear/quadratic probing, double hashing).

**Load factor:** `α = n / m` (entries / buckets). Keep `α` low (e.g., ≤ 0.75) to avoid long chains.

---

## 6.10 SQL indexes in practice

```sql
-- basic index
CREATE INDEX idx_emp_dept ON Employee(dept_id);

-- unique index
CREATE UNIQUE INDEX idx_emp_email ON Employee(email);

-- composite index (order matters)
CREATE INDEX idx_emp_dept_salary ON Employee(dept_id, salary);

-- drop
DROP INDEX idx_emp_dept;
```

**Composite index rule (leftmost prefix):** an index on `(dept_id, salary)` helps queries filtering on `dept_id`, or `dept_id + salary`, but not on `salary` alone.

**Covering index:** if the index contains every column in the `SELECT` and `WHERE`, the DBMS can answer from the index alone (index-only scan).

**When indexes hurt:**

- Every `INSERT`/`UPDATE`/`DELETE` must maintain the index.
- Low-selectivity columns (e.g., `gender`) often do not benefit.
- Too many indexes bloat storage and slow writes.
- Functions on indexed columns (`WHERE YEAR(hire_date) = 2024`) can prevent index use; use a range or a computed column.

---

## 6.11 Worked numericals

### Numerical 1 — records, blocks and index size

**Given:** record = 200 B, block = 1024 B, key = 12 B, pointer = 4 B, 50,000 records.

```text
records/block = floor(1024 / 200) = 5
data blocks   = ceil(50,000 / 5) = 10,000

index entry   = 12 + 4 = 16 B
entries/block = floor(1024 / 16) = 64
dense index blocks = ceil(50,000 / 64) = 782
sparse index blocks = ceil(10,000 / 64) = 157
```

**Multilevel (sparse):**

```text
Level 1 = 157 blocks
Level 2 = ceil(157 / 64) = 3 blocks
Level 3 = ceil(3 / 64) = 1 block
Total = 3 index levels
```

Search cost ≈ `3 index reads + 1 data read = 4` block accesses.

---

### Numerical 2 — index selectivity

A table has 100,000 rows. Column `status` has 4 distinct values; column `email` has 100,000 distinct values.

- `status` selectivity = `4 / 100,000 = 0.00004` (low). An index on `status` may still scan 25% of the table for one value; the optimizer may prefer a full scan.
- `email` selectivity = `100,000 / 100,000 = 1` (high). A unique index is very effective.

**Rule:** high selectivity (many distinct values) is better for B-tree indexes. Low-cardinality columns are better for bitmap indexes or partitioning.

---

### Numerical 3 — composite index usage

Index: `idx(dept_id, salary)`.

| Query | Uses index? | Why |
|---|---|---|
| `WHERE dept_id = 10` | Yes | Leftmost prefix |
| `WHERE dept_id = 10 AND salary > 50000` | Yes | Both columns |
| `WHERE salary > 50000` | No (usually) | Skips the leftmost column |
| `WHERE dept_id = 10 ORDER BY salary` | Yes | Index provides order |

---

### Numerical 4 — B+ tree order

**Given:** block = 4096 B, key = 8 B, pointer = 4 B, leaf next-pointer = 4 B.

```text
Internal: 4p + 8(p−1) ≤ 4096
          12p ≤ 4104 → p = 342 children

Leaf: (8+4)L + 4 ≤ 4096
      12L ≤ 4092 → L = 341 entries
```

A B+ tree with order 342 and leaf capacity 341 can index about `341 × 342³ ≈ 13.6 billion` keys at height 4 — a good “why B+ trees scale” answer.

---

### Numerical 5 — hash table

Hash table size 10, `h(k) = k mod 10`, linear probing. Insert `12, 22, 32, 42`.

| Key | `h(k)` | Probe | Slot |
|---|---:|---|---:|
| 12 | 2 | free | 2 |
| 22 | 2 | 2→3 | 3 |
| 32 | 2 | 2→3→4 | 4 |
| 42 | 2 | 2→3→4→5 | 5 |

Total extra probes = `0 + 1 + 2 + 3 = 6`. Load factor = `4/10 = 0.4`.

**Placement trap:** linear probing causes **primary clustering**; all four keys form one cluster. Quadratic probing or double hashing reduces clustering.

---

## 6.12 Chapter in one screen

| Idea | Must-remember answer |
|---|---|
| Index | Auxiliary `(key, pointer)` structure for fast lookup |
| Dense vs sparse | Entry per record vs entry per block |
| Primary index | On ordered key field; usually sparse |
| Secondary index | On non-ordered field; usually dense |
| Clustered index | Physical row order matches index order; one per table |
| Multilevel index | Index over an index; reduces disk reads |
| B-tree | Keys in internal nodes and leaves; balanced |
| B+ tree | All keys in leaves; leaves linked; better range scans |
| B+ tree fan-out | High; tree is shallow |
| Hash index | O(1) equality; no range support |
| Composite index | Leftmost prefix rule |
| Covering index | Answers query from index alone |
| Selectivity | Distinct values / total rows; high is better for B-tree |
| Index cost | Extra storage + slower writes |

### Placement traps

1. **A primary index is not always the primary key.** It is an index on the ordered key field; the primary key may or may not be the ordering field.
2. **A table can have only one clustered index** because rows have one physical order.
3. **Sparse indexes require ordered data.**
4. **B+ tree stores all keys in leaves**, so a search always reaches a leaf.
5. **B-tree range queries are less efficient** because leaves are not linked.
6. **Hash indexes cannot answer `ORDER BY` or range queries** efficiently.
7. **An index on a low-cardinality column may be ignored** by the optimizer.
8. **Composite index order matters**; `(a,b)` is not the same as `(b,a)`.
9. **Indexes slow down writes**; do not index every column.
10. **A covering index avoids table access**, but it can be large.

### Quick self-check

- [ ] Explain dense vs sparse with a diagram.
- [ ] Explain primary, clustered, and secondary indexes.
- [ ] Compute records/block, index entries/block, and index blocks.
- [ ] Compute the number of levels in a multilevel index.
- [ ] List five B-tree properties.
- [ ] List five differences between B-tree and B+ tree.
- [ ] Compute B+ tree fan-out from block/key/pointer sizes.
- [ ] Insert keys into a small B+ tree.
- [ ] Explain why hash indexes are bad for range queries.
- [ ] Apply the leftmost-prefix rule.
- [ ] Decide when an index hurts performance.
