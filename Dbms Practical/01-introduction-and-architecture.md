---
growlog_id: 01a260a7-46c0-770d-8a0d-904baacdc393
title: "01 Introduction and Architecture"
scope: dbms
created_at: 2026-12-10T15:51:45.088Z
updated_at: 2026-12-10T15:51:45.088Z
archived: false
---


# Chapter 1 — Introduction to Databases and DBMS Architecture

> **Syllabus:** Introduction, characteristics of databases, file system vs database system, users of a database system, schema and instance, data independence, DBMS system architecture, database administrator.
>
> **What the lectures emphasise:** the file-system problems that motivate a DBMS, the three views of data, schema vs instance, the two kinds of data independence, database languages, users, the DBA, and the three-level architecture.

---

## 1.1 What is a database and a DBMS?

**Lecture definition (close to the slide wording):**

> A **database** is a collection of data that contains information relevant to an enterprise.
>
> A **Database Management System (DBMS)** is a collection of interrelated data and a set of programs to access those data. The DBMS contains information about a particular enterprise.

In plain English:

- The **database** is the data itself — the tables, rows, relationships, and metadata.
- The **DBMS** is the software layer that stores, protects, queries, and updates that data.
- The **database system** usually means the database + DBMS + the applications and users around it.

Examples of DBMS software: Oracle, MySQL, PostgreSQL, Microsoft SQL Server, SQLite, MongoDB (document store), Redis (key-value store).

### Why not just use files?

A file system stores bytes. It does not understand rows, relationships, constraints, concurrent users, or recovery. The lecture lists the standard problems:

| File-system problem | What it means | What a DBMS provides |
|---|---|---|
| No multi-user support | Two users editing the same file can overwrite each other | Concurrency control, transactions, isolation |
| Redundancy | The same fact is stored in several files | Controlled redundancy, normalization, foreign keys |
| Weak security | File permissions are coarse | Users, roles, privileges, views, auditing |
| Poor consistency | Copies of the same fact disagree | Constraints, triggers, transactions |
| Difficult data access | Every new question needs a new program | Query language (SQL), ad-hoc queries |
| No atomicity | A crash can leave half a update on disk | Atomic transactions, logging, recovery |
| Program-data dependence | Changing a file layout breaks programs | Data abstraction and independence |

**Placement one-liner:** “A DBMS is not a file system with SQL on top; it is a concurrency-control, recovery, and integrity system wrapped around persistent data.”

---

## 1.2 Characteristics and advantages of a DBMS

A DBMS is expected to provide:

1. **Persistence** — data survives program termination and power loss.
2. **Controlled redundancy** — the same fact is stored once, or deliberately duplicated for performance.
3. **Data consistency and integrity** — domain, key, entity, and referential constraints.
4. **Concurrent access** — many users can read/write without corrupting the database.
5. **Atomicity** — a transaction is all-or-nothing.
6. **Recovery** — after a crash, the database returns to a consistent state.
7. **Security** — authentication and authorization.
8. **Data independence** — changing storage or logical design does not break applications.
9. **Efficient access** — indexes, query optimization, buffering.
10. **Backup and restore** — planned copies and point-in-time recovery.

The lecture slide summarises the advantages as: supports multi-user access, maintains atomicity, is highly secured, has less redundancy, provides back-up and recovery, and gives ease of data access.

### Common applications

- **Banking** — all transactions, accounts, loans.
- **Airlines** — reservations, schedules, seat inventory.
- **Sales** — customers, products, purchases.
- **Human resources** — employee records, salaries, tax deductions.
- **Education** — students, courses, enrolment, results.
- **Social media / e-commerce** — users, posts, orders, inventory.

---

## 1.3 Views of data: the three-level architecture

The lecture describes three views:

1. **Physical view** — *how the data is actually stored*: files, blocks, pages, indexes, compression, disk layout.
2. **Logical view** — *what data is stored*: tables, attributes, relationships, constraints. This is what a database designer sees.
3. **View level** — *only the relevant data shown to each user*: a tailored window that hides the rest.

These views are the basis of the **three-schema architecture**:

```text
External level   (views)        what each user/application sees
      ↑
Conceptual level (logical)      tables, relationships, constraints
      ↑
Internal level   (physical)     files, pages, indexes, storage layout
      ↑
Stored database on disk
```

### Schema vs instance

**Lecture definition:**

> **Schema** — the overall design of the database.
>
> **Instance** — the actual content of the database at a particular point in time.

Example:

- Schema: `Student(roll_no, name, dept, cgpa)`.
- Instance: `(101, 'Aarav', 'IT', 8.4)`, `(102, 'Diya', 'CO', 9.1)`.

The schema is the blueprint; the instance is the snapshot. The schema changes rarely; the instance changes with every insert, update, and delete.

---

## 1.4 Data independence

**Data independence** is the ability to change one level of the architecture without changing the level above it.

### Logical data independence

> The conceptual schema can be changed without affecting the existing external schemas.

Example: add a `phone` attribute to `Student`, or split `Student` into `Student` and `Address`. Existing views and applications that do not use the new attribute continue to work.

Logical data independence is harder to achieve than physical data independence because views and queries may depend on the logical structure.

### Physical data independence

> The physical storage structures or devices can be changed without affecting the conceptual schema.

Example: move a table to a different disk, add an index, change the file organization from heap to clustered, or compress a column. The SQL schema and queries remain the same.

| Independence | Change made | Level protected |
|---|---|---|
| **Logical** | Conceptual schema changes | External views/applications |
| **Physical** | Storage/index/file changes | Conceptual schema |

**Placement trap:** logical independence is about *what* is stored; physical independence is about *how* it is stored. Do not reverse them.

---

## 1.5 Database languages

The lecture groups languages into four practical categories:

| Language | Purpose | Examples |
|---|---|---|
| **DDL** — Data Definition Language | Define and change the schema | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| **DML** — Data Manipulation Language | Insert, update, delete, retrieve data | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| **DQL** — Data Query Language | Query data (often treated as part of DML) | `SELECT` |
| **DCL** — Data Control Language | Grant and revoke privileges | `GRANT`, `REVOKE` |
| **TCL** — Transaction Control Language | Control transaction boundaries | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

Two kinds of DML:

- **Procedural DML** — says *how* to get the data (e.g., relational algebra, cursors).
- **Non-procedural / declarative DML** — says *what* data is wanted; the DBMS chooses the execution plan (e.g., SQL `SELECT`).

---

## 1.6 Users of a database system

The lecture lists four user types:

| User | Who they are | What they do |
|---|---|---|
| **Naïve users** | End users with no database knowledge | Use forms, reports, apps; e.g., a bank teller |
| **Application programmers** | Software professionals | Write programs that embed SQL / call APIs |
| **Sophisticated users** | Analysts, scientists, DB-savvy staff | Write ad-hoc queries, reports, analytical SQL |
| **Specialized users** | Build specialized database applications | CAD, GIS, expert systems, data-mining tools |

A fifth important role is the **DBA**.

### Database Administrator (DBA)

**Lecture definition:**

> A person who has central control to the data and the programs that access the data.

Functions of a DBA:

1. **Schema definition** — create tables, constraints, views.
2. **Storage structure and access-method definition** — choose file organizations and indexes.
3. **Schema and physical-organization modification** — evolve the design as needs change.
4. **Granting user authority** — create users, roles, privileges.
5. **Routine maintenance** — backups, recovery, performance tuning, space management, monitoring.

**Placement distinction:** the DBA operates the database; the **data architect** designs the overall data model; the **data engineer** builds pipelines; the **data analyst** queries data. Small companies often combine these roles.

---

## 1.7 DBMS system architecture

### Three-tier architecture

```text
┌──────────────┐      ┌──────────────────┐      ┌──────────────┐
│   Client     │─────▶│  Application     │─────▶│   Database   │
│ (browser/app)│      │  server / API    │      │   server     │
└──────────────┘      └──────────────────┘      └──────────────┘
   presentation            business logic           data storage
```

- **1-tier:** the user works directly on the database machine (e.g., a local SQLite file). Simple, not scalable, weak security.
- **2-tier:** client application talks directly to the database server (e.g., a desktop app with a JDBC connection). Faster for small systems, but business logic sits on the client.
- **3-tier:** client → application server → database. Better security, scalability, and separation of concerns. This is the standard web architecture.

### Inside the DBMS

```text
                 ┌──────────────────────────────┐
   SQL query ───▶│  Query processor             │
                 │  • DDL interpreter           │
                 │  • DML compiler              │
                 │  • Query evaluation engine   │
                 └──────────────┬───────────────┘
                                │
                 ┌──────────────▼───────────────┐
                 │  Storage manager             │
                 │  • Authorization/integrity   │
                 │  • Transaction manager       │
                 │  • Buffer manager            │
                 │  • File manager              │
                 └──────────────┬───────────────┘
                                │
                 ┌──────────────▼───────────────┐
                 │  Disk storage                │
                 │  data files, data dictionary │
                 │  indexes, log files          │
                 └──────────────────────────────┘
```

**Query processor:** parses SQL, checks semantics, rewrites the query, chooses an execution plan, and evaluates it.

**Storage manager:** moves data between disk and memory, manages buffers, enforces locks, logs changes, and handles recovery.

**Transaction manager:** guarantees ACID properties; coordinates `BEGIN`, `COMMIT`, `ROLLBACK`, and recovery.

**Buffer manager:** keeps frequently used pages in RAM; decides which page to evict.

**Data dictionary / system catalog:** metadata about tables, columns, types, constraints, users, indexes, and statistics.

---

## 1.8 Data models and keys (preview)

A **data model** is a collection of concepts for describing data, relationships, constraints, and operations.

| Model | Structure | Typical use |
|---|---|---|
| **Relational** | Tables (relations) with rows and columns | Most business databases |
| **Entity–Relationship** | Entities, attributes, relationships | Conceptual design |
| **Object-oriented / object-relational** | Objects, classes, inheritance | Complex data, CAD, multimedia |
| **Semi-structured** | Self-describing documents (JSON, XML) | Web APIs, logs, NoSQL |
| **Key-value / document / graph** | Pairs, documents, nodes/edges | Caching, content, social graphs |

### Keys in one line each

| Key | Definition |
|---|---|
| **Super key** | Any set of attributes that uniquely identifies a tuple |
| **Candidate key** | A minimal super key (no redundant attribute) |
| **Primary key** | The candidate key chosen to identify rows |
| **Alternate key** | A candidate key not chosen as primary |
| **Composite key** | A key made of two or more attributes |
| **Foreign key** | An attribute that references a primary/candidate key in another relation |
| **Surrogate key** | A system-generated identifier (e.g., auto-increment ID) |
| **Natural key** | A real-world identifier (e.g., email, Aadhaar, ISBN) |

Keys are covered in detail in Chapter 2.

---

## 1.9 OLTP vs OLAP (placement lens)

| Point | OLTP | OLAP |
|---|---|---|
| Workload | Many short reads/writes | Few large analytical reads |
| Users | Clerks, apps | Analysts, BI tools |
| Design | Normalized (3NF/BCNF) | Star/snowflake schema, denormalized |
| Indexes | Many small indexes for point lookups | Fewer, columnar, bitmap, covering |
| Transactions | High concurrency, strict ACID | Often read-only, batch loads |
| Example | Banking transaction | Monthly sales dashboard |

**Placement answer:** “OLTP optimizes write correctness and concurrency; OLAP optimizes read throughput and aggregation. That is why operational databases are normalized and warehouses are denormalized.”

---

## 1.10 Chapter in one screen

| Idea | Must-remember answer |
|---|---|
| DBMS | Software that stores, manages, and provides controlled access to interrelated data |
| Database | Organized collection of related data |
| File system vs DBMS | File system lacks concurrency, integrity, recovery, querying, and fine-grained security |
| Three views | Physical (storage), logical (schema), external (user views) |
| Schema vs instance | Blueprint vs snapshot |
| Logical independence | Change conceptual schema without breaking external views |
| Physical independence | Change storage/indexes without changing conceptual schema |
| DDL / DML / DCL / TCL | Define / manipulate / control / transaction commands |
| Users | Naïve, application programmer, sophisticated, specialized |
| DBA | Schema, storage, modification, authorization, maintenance |
| 3-tier | Client → application server → database server |

### Placement traps

1. **DBMS vs database** — the database is data; the DBMS is software.
2. **Schema vs instance** — schema is design; instance is current content.
3. **Logical vs physical independence** — logical protects views from schema changes; physical protects schema from storage changes.
4. **DDL is auto-commit in most DBMSs** — a `CREATE`/`ALTER`/`DROP` usually commits the current transaction.
5. **A primary key is not just “unique”** — it is unique **and** `NOT NULL`, and there is only one per table.
6. **A foreign key can be NULL** unless declared `NOT NULL`; it can also reference a candidate key, not only a primary key.

### Quick self-check

- [ ] Define DBMS and database in one line each.
- [ ] List six file-system problems and the DBMS feature that solves each.
- [ ] Draw the three-level architecture and label each level.
- [ ] Explain schema vs instance with an example.
- [ ] Explain logical vs physical data independence without reversing them.
- [ ] List DDL, DML, DCL, TCL commands.
- [ ] List the five DBA functions.
- [ ] Explain 1-tier, 2-tier, 3-tier architecture.
- [ ] Name the query-processor and storage-manager components.
- [ ] Give the OLTP vs OLAP difference in two lines.
