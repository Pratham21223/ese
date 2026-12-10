---
growlog_id: 01a260a7-46c4-74de-acbf-ae368cb91951
title: "02 ER Model and Relational Model"
scope: dbms
created_at: 2026-12-10T15:51:45.092Z
updated_at: 2026-12-10T15:51:45.092Z
archived: false
---


# Chapter 2 — ER Model, Relational Model and Relational Algebra

> **Syllabus:** Entity–Relationship model — entity types, weak and strong entity sets, attributes, keys, relationship constraints (cardinality and participation); EER — generalization, specialization, aggregation; relational model — relational schema, keys; mapping ER/EER to relational; relational algebra — unary and set operations, queries.
>
> **What the lectures emphasise:** entity sets and attributes, relationship degree and cardinality, total vs partial participation, weak entities, specialization/generalization/aggregation, and the standard mapping rules from ER to tables.

---

## 2.1 Why a conceptual model first?

A database designer first models the **real world**, then converts that model into tables. The ER model is the sketching language for that first step.

Think of it as three questions:

1. **What things exist?** → entities (Student, Course, Employee).
2. **What properties do they have?** → attributes (name, roll number, salary).
3. **How are they connected?** → relationships (enrols, teaches, works_for).

The relational model then turns this picture into tables with keys and foreign keys.

---

## 2.2 Entities and entity sets

**Lecture definition:**

> An **entity** is a “thing” or “object” that exists in the real world and is distinguishable from other objects. Examples: a specific person, company, event, plant.
>
> Every entity has a set of properties — the **attributes** and values for those properties. Example: people have names and addresses.
>
> An **entity set** is a set of entities of the same type that share the same properties. Example: the set of all persons, companies, trees, holidays.

Example:

- Entity: *Riya Sharma*, roll number 101.
- Entity set: **Student** — all students.
- Attributes: `roll_no`, `name`, `dept`, `cgpa`.

### Strong vs weak entity set

| Type | Definition | Example |
|---|---|---|
| **Strong entity** | Has its own primary key; existence does not depend on another entity | `Student(roll_no)` |
| **Weak entity** | Has no primary key of its own; depends on an owner entity for identification | `Dependent` of an `Employee` |

A weak entity has:

- an **owner entity set** (also called the identifying entity set),
- an **identifying relationship** (double diamond),
- a **partial key / discriminator** (dotted underline) — unique only within one owner.

Example: `Loan_Payment(payment_no, date, amount)` is weak with respect to `Loan(loan_id)`. `payment_no` is unique within a loan, not globally. The full key is `(loan_id, payment_no)`.

**ER notation:** weak entity = double rectangle; identifying relationship = double diamond; partial key = dotted underline.

---

## 2.3 Attributes

| Type | Meaning | Example |
|---|---|---|
| **Simple** | Cannot be divided further | `age`, `cgpa` |
| **Composite** | Made of several simple attributes | `name` → `first`, `middle`, `last`; `address` → `street`, `city`, `pin` |
| **Multivalued** | Holds a set of values for one entity | `phone_no`, `email`, `hobbies` |
| **Derived** | Computed from other attributes | `age` from `date_of_birth`; `total` from `quantity × price` |
| **Key attribute** | Uniquely identifies an entity in its set | `roll_no` |
| **Partial key** | Identifies a weak entity within its owner | `payment_no` |

**ER notation:** simple = ellipse; composite = ellipse with child ellipses; multivalued = double ellipse; derived = dashed ellipse; key = underlined.

**Placement trap:** a multivalued attribute violates 1NF if stored in one column as a comma-separated list. It should become a separate table.

---

## 2.4 Relationships

**Lecture definition:**

> A **relationship** is an association among several entities. Example: CUSTOMER HAS ACCOUNT.
>
> The **degree** of a relationship set is the number of entity sets that participate in it. A relationship involving two entity sets is **binary** (degree two). Most relationship sets in a database are binary.

| Degree | Name | Example |
|---|---|---|
| 1 | Unary / recursive | `Employee manages Employee` |
| 2 | Binary | `Student enrolls Course` |
| 3 | Ternary | `Supplier supplies Part to Project` |
| n | n-ary | Rare; usually decomposed |

A relationship can have **attributes**. Example: `Enroll(Student, Course)` has `semester` and `grade`. These attributes belong to the relationship, not to either entity alone.

### Cardinality

**Mapping cardinality** expresses how many entities of one set can be associated with one entity of another set.

| Cardinality | Meaning | Example |
|---|---|---|
| **One-to-one (1:1)** | One A relates to at most one B, and vice versa | `Person ↔ Passport` |
| **One-to-many (1:N)** | One A relates to many B; each B relates to at most one A | `Department → Employees` |
| **Many-to-one (N:1)** | Many A relate to one B | `Employees → Department` |
| **Many-to-many (M:N)** | Many A relate to many B | `Students ↔ Courses` |

**Memory aid:** read the left-to-right arrow as “one A can have how many B?” The arrow direction in Chen notation is often confusing; always state the rule in words.

### Participation

| Participation | Meaning | Notation |
|---|---|---|
| **Total** | Every entity in the set must participate in at least one relationship | Double line |
| **Partial** | Some entities may not participate | Single line |

Example: every `Loan` must belong to a `Customer` via `Borrower` → total participation of `Loan`. Not every customer has a loan → partial participation of `Customer`.

**Placement trap:** cardinality and participation are different. Cardinality says “how many”; participation says “must every entity take part?”.

---

## 2.5 Keys in the ER model

| Key | Definition |
|---|---|
| **Super key** | A set of attributes whose values uniquely determine each entity |
| **Candidate key** | A minimal super key — remove any attribute and it is no longer unique |
| **Primary key** | The candidate key chosen by the designer |
| **Alternate key** | Any candidate key not chosen as primary |
| **Composite key** | A key made of two or more attributes |
| **Partial key** | A discriminator for a weak entity, unique only within its owner |

Example: `Student(roll_no, email, aadhaar)`.

- `{roll_no}`, `{email}`, `{aadhaar}` are candidate keys.
- Choose `roll_no` as primary.
- `email` and `aadhaar` are alternate keys.
- `{roll_no, name}` is a super key but not a candidate key (name is redundant for uniqueness).

---

## 2.6 EER: specialization, generalization, aggregation

### Specialization

**Lecture definition:**

> Specialization is the process of designating subgroupings within an entity set. It is depicted by a triangle labeled **ISA** (e.g., customer “is a” person).
>
> **Attribute inheritance:** a lower-level entity set inherits all the attributes and relationship participation of the higher-level entity set. The ISA relationship is also called the superclass–subclass relationship.

Example: `Person` → `Student`, `Employee`, `Customer`. A `Student` *is a* `Person`, so it inherits `name`, `address`, `dob`.

### Generalization

Generalization is the reverse direction: combine several entity sets that share common attributes into a higher-level superclass. Example: `Car`, `Truck`, `Bus` → `Vehicle`.

Specialization is **top-down**; generalization is **bottom-up**. The final diagram is the same; only the design direction differs.

### Disjoint vs overlapping

| Constraint | Meaning |
|---|---|
| **Disjoint** | An entity can belong to at most one subclass |
| **Overlapping** | An entity can belong to more than one subclass |
| **Total specialization** | Every superclass entity must belong to some subclass (double line) |
| **Partial specialization** | Some superclass entities may not belong to any subclass (single line) |

### Aggregation

**Lecture definition:**

> Aggregation is an abstraction concept in ER modeling that allows a relationship set to be treated as a higher-level entity set.

Use it when a relationship itself participates in another relationship.

Example: `Employee works_on Project` is a relationship; `Manager manages` that work assignment. The pair `(Employee, Project, works_on)` is aggregated into an entity, and `Manager` relates to it.

**Placement trap:** aggregation is not the same as a ternary relationship. Aggregation says “treat this relationship as one object”; a ternary relationship says “this relationship involves three entity sets at once”.

### Union type / category

A subclass can be a **union** of more than one superclass, often of different entity types. Example: `Owner` is either a `Person` or a `Company`; both can own a `Vehicle`.

---

## 2.7 A worked ER diagram: university

**Requirements:**

- A student has a unique `roll_no`, a name, and one department.
- A department has a unique `dept_id` and a name.
- A course has a unique `course_id`, a title, and credits; each course belongs to one department.
- A student can enroll in many courses; a course can have many students. The enrolment stores `semester` and `grade`.
- A faculty member has a unique `faculty_id`, a name, and belongs to one department.
- A faculty member can teach many courses; each course is taught by at most one faculty.

**Entities and relationships:**

```text
Department 1 ──── N Student
Department 1 ──── N Course
Department 1 ──── N Faculty
Student    M ──── N Course        (Enroll: semester, grade)
Faculty    1 ──── N Course        (Teaches)
```

**Chen-style sketch:**

```text
[Department]──1──<employs>──N──[Student]
     │ 1
   <offers>
     │ N
  [Course]──1──<taught_by>──N──[Faculty]
     │ M
   <enrolls>  (semester, grade)
     │ N
  [Student]
```

**Tables after mapping:**

```text
Department(dept_id PK, dept_name)
Student(roll_no PK, name, dept_id FK → Department)
Faculty(faculty_id PK, name, dept_id FK → Department)
Course(course_id PK, title, credits, dept_id FK → Department, faculty_id FK → Faculty)
Enroll(roll_no FK → Student, course_id FK → Course, semester, grade,
       PRIMARY KEY (roll_no, course_id, semester))
```

The `Enroll` table is the **junction table** for the M:N relationship. Its primary key includes the two foreign keys; adding `semester` allows a student to retake a course in a different semester.

---

## 2.8 The relational model

### Basic terms

| Term | Meaning | Example |
|---|---|---|
| **Relation / table** | A set of tuples with the same attributes | `Student` |
| **Tuple / row** | One record | `(101, 'Aarav', 'IT', 8.4)` |
| **Attribute / column** | A named property | `name` |
| **Domain** | The set of allowed values for an attribute | `cgpa` ∈ [0, 10] |
| **Degree** | Number of attributes | 4 |
| **Cardinality** | Number of tuples | 250 |
| **Relational schema** | Table name + attributes + domains | `Student(roll_no: int, ...)` |
| **Relational instance** | The current set of tuples | the 250 rows |
| **NULL** | Unknown / missing / not applicable | `phone = NULL` |

A relation is a **set**, so duplicate tuples are not allowed in the formal model. SQL tables are bags (duplicates allowed unless constrained).

### Properties of a relation

1. Each cell is atomic (1NF).
2. Attribute names are unique within a relation.
3. The order of tuples is irrelevant.
4. The order of attributes is irrelevant (but SQL `SELECT *` exposes it).
5. No duplicate tuples (in the formal relational model).

---

## 2.9 Integrity constraints

| Constraint | Rule | Example |
|---|---|---|
| **Domain constraint** | Every value must belong to the attribute's domain | `cgpa BETWEEN 0 AND 10` |
| **Key constraint** | A candidate key is unique | `roll_no` unique |
| **Entity integrity** | Primary key cannot be NULL | `roll_no NOT NULL` |
| **Referential integrity** | A foreign key must match an existing primary/candidate key, or be NULL | `Student.dept_id` must exist in `Department` |
| **Semantic / business rule** | Domain-specific rule | “A student cannot enroll in more than 30 credits” |

**Referential integrity actions** when a parent row is deleted/updated:

- `NO ACTION` / `RESTRICT` — reject the operation.
- `CASCADE` — delete/update the child rows too.
- `SET NULL` — set the child foreign key to NULL.
- `SET DEFAULT` — set the child foreign key to its default.

---

## 2.10 Mapping ER/EER to relations

These are the standard rules, matching the lecture handout “Rules for Mapping ER to Relations”.

### 2.10.1 Strong entity

Create one table containing all **simple attributes** (including the simple components of composite attributes). Choose one key as the primary key.

```text
Student(roll_no PK, name, dept_id, cgpa)
```

### 2.10.2 Weak entity

Create a table with:

- all simple attributes of the weak entity,
- the primary key of the owner entity as a foreign key,
- the partial key.

The primary key is `(owner PK, partial key)`.

```text
Loan(loan_id PK, amount, ...)
Payment(loan_id FK, payment_no, date, amount,
        PRIMARY KEY (loan_id, payment_no))
```

### 2.10.3 Multivalued attribute

Create a separate table with:

- the attribute value,
- the primary key of the entity.

```text
Student_Phone(roll_no FK, phone,
              PRIMARY KEY (roll_no, phone))
```

### 2.10.4 Binary 1:1 relationship

Look at participation:

- If one side is **total**, put the foreign key on the **total** side.
- If both are total, either side can hold the foreign key (prefer the side with fewer NULLs).
- If both are partial, choose the side that is queried more often, or create a separate table.

```text
Person(person_id PK, name, passport_no FK UNIQUE)
Passport(passport_no PK, issue_date)
```

### 2.10.5 Binary 1:N relationship

Put the primary key of the **one** side into the table of the **many** side as a foreign key.

```text
Department(dept_id PK, dept_name)
Employee(emp_id PK, name, dept_id FK → Department)
```

### 2.10.6 Binary M:N relationship

Create a **junction table** containing:

- the primary keys of both entities as foreign keys,
- any relationship attributes.

The primary key is usually the combination of both foreign keys (plus a discriminator if needed).

```text
Enroll(roll_no FK, course_id FK, semester, grade,
       PRIMARY KEY (roll_no, course_id, semester))
```

### 2.10.7 Specialization / generalization

Three common strategies:

| Strategy | Tables | When to use |
|---|---|---|
| **Single table** | One table with all superclass + subclass attributes and a type discriminator | Few subclass-specific attributes; simple queries |
| **Table per subclass** | One table for the superclass, one per subclass with the superclass PK as FK | Cleaner, avoids NULLs; joins needed |
| **Table per concrete class** | One table per subclass containing all attributes | No shared superclass table; duplication |

**Example:** `Person(person_id, name)`; `Student(person_id, cgpa)`; `Employee(person_id, salary)`. `person_id` is both PK and FK in the subclass tables.

### 2.10.8 Aggregation

Treat the aggregated relationship as an entity, then map it like a strong entity with foreign keys to its participants.

```text
Works_On(emp_id FK, project_id FK, hours, PRIMARY KEY (emp_id, project_id))
Manages(emp_id FK, project_id FK, manager_id FK)
```

---

## 2.11 Relational algebra

Relational algebra is a **procedural query language**: each expression describes a sequence of operations that produces a relation. SQL is declarative, but the optimizer translates it into relational algebra.

### 2.11.1 Unary operators

| Operator | Symbol | Meaning | Example |
|---|---|---|---|
| **Selection** | `σ` (sigma) | Choose rows satisfying a predicate | `σ_cgpa > 8.5(Student)` |
| **Projection** | `π` (pi) | Choose columns; duplicates removed | `π_name(Student)` |
| **Rename** | `ρ` (rho) | Rename a relation or attributes | `ρ_S(Student)` |

**Selection vs projection:** selection filters **rows**; projection filters **columns**. `σ` is horizontal, `π` is vertical.

### 2.11.2 Set operators

For `∪`, `∩`, `−`, the two relations must be **union-compatible**: same number of attributes and compatible domains.

| Operator | Meaning |
|---|---|
| `R ∪ S` | All tuples in R or S (duplicates removed) |
| `R ∩ S` | Tuples in both R and S |
| `R − S` | Tuples in R but not in S |

`R × S` is the Cartesian product: every tuple of R paired with every tuple of S. If R has `m` tuples and S has `n`, the result has `m × n` tuples.

### 2.11.3 Joins

| Join | Meaning |
|---|---|
| **Theta join** `R ⋈_θ S` | Cartesian product followed by selection `σ_θ` |
| **Equijoin** | Theta join with `=` |
| **Natural join** `R ⋈ S` | Equijoin on all common attribute names; duplicate columns removed |
| **Left outer join** `R ⟕ S` | All R tuples; matching S or NULL |
| **Right outer join** `R ⟖ S` | All S tuples; matching R or NULL |
| **Full outer join** `R ⟗ S` | All tuples from both sides |
| **Semijoin** `R ⋉ S` | Tuples of R that have a match in S (no S columns) |

**Natural join trap:** it joins on **all** common attributes, not just the one you intended. If two tables share `dept_id` and `location`, a natural join uses both.

### 2.11.4 Division

`R ÷ S` answers “for all” queries. If `R(x, y)` and `S(y)`, the result contains every `x` in R that is paired with **every** `y` in S.

Example: students who enrolled in **all** courses offered by the IT department:

```text
π_roll_no, course_id(Enroll) ÷ π_course_id(σ_dept_id = 'IT'(Course))
```

### 2.11.5 Worked queries

Schema:

```text
Student(roll_no, name, dept_id, cgpa)
Department(dept_id, dept_name)
Course(course_id, title, credits, dept_id)
Enroll(roll_no, course_id, semester, grade)
```

1. **Students with CGPA above 8.5**

```text
σ_cgpa > 8.5(Student)
```

2. **Names of IT students**

```text
π_name(σ_dept_name = 'IT'(Student ⋈ Department))
```

3. **Names of students enrolled in ‘DBMS’**

```text
π_name(Student ⋈ Enroll ⋈ σ_title = 'DBMS'(Course))
```

4. **Students who have enrolled in at least one 4-credit course**

```text
π_name(Student ⋈ Enroll ⋈ σ_credits = 4(Course))
```

5. **Students who have not enrolled in any course**

```text
π_roll_no(Student) − π_roll_no(Enroll)
```

6. **Students enrolled in all IT courses**

```text
π_roll_no, course_id(Enroll) ÷ π_course_id(σ_dept_id = 'IT'(Course))
```

7. **Pairs of students in the same department**

```text
ρ_S1(Student) ⋈_S1.dept_id = S2.dept_id ∧ S1.roll_no < S2.roll_no ρ_S2(Student)
```

8. **Department with the highest average CGPA** — requires aggregation, which basic relational algebra does not provide; use `γ` (aggregation) if your course extends the algebra, otherwise use SQL.

---

## 2.12 Numerical — tables and rows after mapping

**Given:**

- `Department` has 1,000 rows.
- `Employee` has 50,000 rows; each employee belongs to exactly one department.
- `Student` has 10,000 rows.
- `Course` has 500 rows.
- Each student enrolls in at most 5 courses; a course can have many students.

**How many tables?**

| Construct | Mapping | Tables added |
|---|---|---:|
| Department (strong) | `Department` | 1 |
| Employee (strong, N side of 1:N) | `Employee` with `dept_id` FK | 1 |
| Student (strong) | `Student` | 1 |
| Course (strong) | `Course` | 1 |
| Student–Course (M:N) | `Enroll` junction table | 1 |
| **Total** | | **5** |

**How many rows?**

- `Department` = 1,000.
- `Employee` = 50,000; `dept_id` is an FK, not a new row.
- `Student` = 10,000.
- `Course` = 500.
- `Enroll` ≤ `10,000 × 5 = 50,000` (because each student takes at most 5 courses). If every student could take every course, the upper bound would be `10,000 × 500 = 5,000,000`, but the business rule limits it.

**Lesson:** a 1:N relationship adds a **column**, not a table; an M:N relationship adds a **table**. The junction table's maximum row count is the product of the participating entity cardinalities, capped by the business rule.

---

## 2.13 Chapter in one screen

| Idea | Must-remember answer |
|---|---|
| Entity vs entity set | One object vs the set of similar objects |
| Strong vs weak entity | Own key vs owner’s key + partial key |
| Attribute types | Simple, composite, multivalued, derived |
| Relationship degree | Number of participating entity sets |
| Cardinality | 1:1, 1:N, N:1, M:N |
| Participation | Total (double line) vs partial (single line) |
| Specialization | Top-down subgrouping; ISA; inheritance |
| Generalization | Bottom-up common superclass |
| Aggregation | Treat a relationship as an entity |
| Relation | Table with atomic values; set of tuples |
| Degree / cardinality | Number of columns / rows |
| Super key vs candidate key | Any unique set vs minimal unique set |
| Primary key | Chosen candidate key; unique and not null |
| Foreign key | References a key in another relation |
| ER mapping: 1:N | FK on the many side |
| ER mapping: M:N | Junction table with both keys |
| ER mapping: multivalued | Separate table |
| ER mapping: weak entity | Owner PK + partial key |
| Relational algebra | σ rows, π columns, ∪/∩/− sets, ⋈ joins, ÷ “for all” |

### Placement traps

1. **A weak entity is not “an entity with a foreign key”** — it has no key of its own and depends on its owner for identity.
2. **Total participation is not cardinality** — it describes mandatory membership.
3. **A natural join can lose rows** if there is no match; use an outer join when you need unmatched rows.
4. **`π` removes duplicates** in the formal algebra; SQL `SELECT` does not unless you write `DISTINCT`.
5. **`R − S` is not commutative**; `R ∪ S` and `R ∩ S` are.
6. **A foreign key may be NULL** unless the column is `NOT NULL`.
7. **A junction table can have its own attributes** (grade, semester), not just the two foreign keys.

### Quick self-check

- [ ] Draw an ER diagram with a weak entity and a multivalued attribute.
- [ ] Explain cardinality vs participation in one sentence each.
- [ ] List the three EER concepts with one example each.
- [ ] Convert a 1:N, M:N, and multivalued attribute to tables.
- [ ] Write the relational algebra for selection, projection, join, difference, and division.
- [ ] Explain why `π` removes duplicates but SQL `SELECT` may not.
- [ ] Give the difference between a natural join and an equijoin.
- [ ] Explain the three specialization-mapping strategies.
