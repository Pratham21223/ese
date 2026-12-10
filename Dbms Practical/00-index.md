---
growlog_id: 01a260a7-46b2-746a-9708-a7d0a2bc2356
title: "00 Index"
scope: dbms
created_at: 2026-12-10T15:51:45.074Z
updated_at: 2026-12-10T15:51:45.074Z
archived: false
---


# DBMS Book — Index and Study Plan

**Course:** Database Management System — `DJS23IPC202`  
**Programme:** S.Y. B.Tech IT, Semester III (DJS23)  
**Purpose:** a readable, placement-oriented book built from the DJS23 syllabus, the uploaded DBMS lecture decks, the existing PYQ bank, and standard DBMS references (Korth/Silberschatz, Elmasri/Navathe).

---

## 1. Files

| File | What it covers | Read when |
|---|---|---|
| [01_Introduction_and_Architecture.md](01_Introduction_and_Architecture.md) | DBMS vs file system, views, schema/instance, data independence, languages, users, DBA, 3-tier architecture | First pass; Unit 1 revision |
| [02_ER_Model_and_Relational_Model.md](02_ER_Model_and_Relational_Model.md) | Entities, attributes, relationships, weak entities, EER, keys, relational model, mapping, relational algebra | Unit 2; schema-design interviews |
| [03_SQL_and_Constraints.md](03_SQL_and_Constraints.md) | DDL/DML/DQL/DCL/TCL, constraints, joins, subqueries, set ops, views, triggers, string functions, security | Unit 3; SQL practical rounds |
| [04_Normalization_and_FDs.md](04_Normalization_and_FDs.md) | Anomalies, FDs, closures, candidate keys, 1NF–BCNF, lossless join, dependency preservation, worked numericals | Unit 4; most-asked theory |
| [05_Transactions_Concurrency_and_Recovery.md](05_Transactions_Concurrency_and_Recovery.md) | ACID, states, schedules, serializability, 2PL, timestamps, deadlock, logs, checkpoints, shadow paging | Unit 5; core DBMS interviews |
| [06_Indexing_and_B_Trees.md](06_Indexing_and_B_Trees.md) | Dense/sparse, primary/secondary/clustered, multilevel indexes, B-tree, B+ tree, hashing, block calculations | Unit 6; performance interviews |
| [Placement_QA.md](Placement_QA.md) | 45 theory questions, 24 SQL practical queries, output traps, analogies, 35 MCQs, design scenarios | Interview week |
| [07_Placement_Extras.md](07_Placement_Extras.md) | Query processing, join algorithms, NoSQL/CAP, OLAP, schema-design patterns, optimization checklist, extra numericals | After the core chapters |
| [Rapid_Revision.md](Rapid_Revision.md) | One-file recall sheet: definitions, formulas, normal-form answers, traps, 60-second answers | Night before |

---

## 2. How to read this book

### First pass (concepts)

Read chapters 1 → 6 in order. Each chapter has:

- a **lecture-style definition** near the top,
- plain-English explanation,
- diagrams/tables,
- **worked numericals** where the topic needs them,
- **placement traps** and a chapter checklist.

Do not memorise the tables on the first pass. Understand the “why” first; the tables become recall triggers.

### Second pass (placement)

1. Read `Placement_QA.md` section 1 (theory).
2. Write the SQL queries in section 2 without looking, then compare.
3. Do the MCQs in section 5.
4. Read the design scenarios and practise saying the answer aloud.

### Last night

Read `Rapid_Revision.md` only. Then redo one numerical from each unit:

- one FD/normal-form problem,
- one precedence graph,
- one index block calculation,
- one SQL query,
- one B+ tree insertion.

---

## 3. Syllabus coverage

| Unit | Syllabus topics | Chapter |
|---|---|---|
| 1 | Introduction, characteristics, file system vs DBMS, users, schema/instance, data independence, architecture, DBA | 1 |
| 2 | ER model, weak/strong entities, attributes, keys, cardinality/participation, EER, relational model, mapping, relational algebra | 2 |
| 3 | SQL, DDL, DML, constraints, DCL, TCL, set/string operations, aggregates, views, joins, nested queries, triggers, security | 3 |
| 4 | Design pitfalls, normalization, FDs, 1NF, 2NF, 3NF, BCNF | 4 |
| 5 | Transactions, ACID, states, atomicity/durability, concurrency, serializability, lock/timestamp/validation protocols, deadlock, recovery, shadow paging | 5 |
| 6 | Indexing, single-level/multilevel, B-tree, B+ tree | 6 |

**Placement extras included:** OLTP vs OLAP, CAP/BASE, NoSQL, query optimization, covering/composite indexes, isolation levels, ARIES, schema-design scenarios.

---

## 4. Source basis

- **Lecture decks:** `DBMS/INTRODUCTION.ppt`, `ENTITY RELATIONSHIP MODEL.pptx`, `ER to relations.pptx` + `Rules for Mapping ER to Relations.pdf`, `INTEGRITY CONSTRAINTS.pptx`, `SQL.pptx`, `STRING FUNCTIONS.pptx`, `INDEXING MECHANISM.pptx`, `TRANSACTIONS.ppt`, `CONCURRENCY CONTROL.ppt`, `RECOVERY.ppt`, `SECURITY AND AUTHORIZATION.ppt`, `TRIGGERS.ppt`.
- **Syllabus:** `DJS23 SY B. Tech IT Version 2 Scheme and Syllabus (14 weeks).pdf`.
- **Past-paper bank:** `ESE_PYQs/DBMS/` (used for exam phrasing, numerical styles, and discrepancy checks).
- **Standard references:** Korth/Silberschatz/Sudarshan, *Database System Concepts*; Elmasri/Navathe, *Fundamentals of Database Systems*.

Where the slides are terse, the book expands them in the same vocabulary. Where the slides contain a simplification (e.g., calling a B-tree a “balanced binary search tree”), the book states the correct definition and notes the simplification.

---

## 5. Numerical index

| Numerical type | Where |
|---|---|
| Candidate keys / attribute closure | Chapter 4 §4.2, §4.6 |
| Tables/rows after ER mapping | Chapter 2 §2.12 |
| 2NF/3NF/BCNF decomposition | Chapter 4 §4.6 |
| Lossless join / dependency preservation | Chapter 4 §4.5, §4.6 |
| Precedence graph / conflict serializability | Chapter 5 §5.4 |
| Recoverability / cascadeless | Chapter 5 §5.5 |
| 2PL check | Chapter 5 §5.6 |
| Timestamp ordering | Chapter 5 §5.7 |
| Checkpoint redo/undo | Chapter 5 §5.10 |
| Records/block, index blocks, levels | Chapter 6 §6.3, §6.11 |
| B+ tree fan-out/height | Chapter 6 §6.7 |
| B+ tree insertion | Chapter 6 §6.8 |
| Hash table probing | Chapter 6 §6.11 |
| SQL output/grouping | Chapter 3 §3.14 |
| Join cardinality | Chapter 3 §3.14 |
| Query cost / join algorithm / sharding | `07_Placement_Extras.md` §10 |

---

## 6. The 10 topics that matter most for placements

1. **ACID + transaction states** — every DBMS interview starts here.
2. **Normalization to 3NF/BCNF** — be able to find keys and decompose.
3. **SQL joins + `GROUP BY`/`HAVING` + subqueries** — practical rounds.
4. **Indexes: clustered vs non-clustered, B+ tree vs B-tree** — performance questions.
5. **Serializability + 2PL** — theory and schedule questions.
6. **Deadlock: wait-die/wound-wait** — compare and apply.
7. **ER-to-relational mapping** — schema-design rounds.
8. **Primary/candidate/super/foreign key** — warm-up questions.
9. **`WHERE` vs `HAVING`, `UNION` vs `UNION ALL`, `DELETE`/`TRUNCATE`/`DROP`** — SQL traps.
10. **Query optimization basics** — “why is this slow?”.

---

## 7. Study schedule (7 days)

| Day | Focus | Output |
|---|---|---|
| 1 | Chapters 1–2 | Draw the 3-level architecture; map an ER diagram |
| 2 | Chapter 3 | Write 15 SQL queries from memory |
| 3 | Chapter 4 | Solve 5 FD/normalization problems |
| 4 | Chapter 5 | Draw 3 precedence graphs; apply 2PL |
| 5 | Chapter 6 | Compute 3 index/B+ tree numericals |
| 6 | Placement Q&A | Answer 45 theory questions aloud |
| 7 | Rapid Revision + MCQs | 35 MCQs; redo weak numericals |

---

## 8. Note on discrepancies

The existing PYQ bank documents paper-level discrepancies (e.g., an impossible hash table, a misprinted sum, an OCR error). This book follows the corrected/standard definition, not the misprint. If an exam answer key conflicts with a standard textbook, the book states the standard rule and, where useful, the alternative reading.
