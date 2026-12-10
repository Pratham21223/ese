---
growlog_id: 01a260a7-46cb-76d9-8913-ed7898d307af
title: "04 Normalization and FDs"
scope: dbms
created_at: 2026-12-10T15:51:45.099Z
updated_at: 2026-12-10T15:51:45.099Z
archived: false
---


# Chapter 4 — Functional Dependencies and Normalization

> **Syllabus:** Pitfalls in relational-database design, concept of normalization, functional dependencies, normal forms — 1NF, 2NF, 3NF, BCNF.
>
> **What the lectures emphasise:** why bad designs cause anomalies, what a functional dependency means, and how 1NF → 2NF → 3NF → BCNF remove different kinds of redundancy.

---

## 4.1 Why normalization?

A badly designed table stores the same fact many times. That causes three classic anomalies.

**Example — one big `Student_Course` table:**

| roll_no | student_name | dept | course_id | course_name | instructor | grade |
|---|---|---|---|---|---|---|
| 101 | Aarav | IT | C1 | DBMS | Neha | A |
| 101 | Aarav | IT | C2 | OS | Sweedle | B |
| 102 | Diya | IT | C1 | DBMS | Neha | A |
| 103 | Kabir | CO | C3 | CN | Ravi | B |

| Anomaly | What goes wrong |
|---|---|
| **Update anomaly** | Rename the DBMS instructor; you must update every row where C1 appears, or the table becomes inconsistent. |
| **Insertion anomaly** | Cannot add a new course until at least one student enrols in it. |
| **Deletion anomaly** | Delete the last student of CO and you lose the fact that C3/CN/Ravi existed. |
| **Redundancy** | `student_name`, `dept`, `course_name`, `instructor` repeat. |

**Normalization** decomposes such a table into smaller relations, each about one thing, without losing information.

---

## 4.2 Functional dependencies

### Definition

A **functional dependency (FD)** `X → Y` means:

> Whenever two tuples agree on all attributes of `X`, they must also agree on all attributes of `Y`.

`X` is the **determinant**; `Y` is the **dependent**.

Example: `roll_no → student_name` means one roll number maps to exactly one student name. The reverse is not necessarily true: two students can have the same name.

### Types of FD

| Type | Definition | Example |
|---|---|---|
| **Trivial** | `Y ⊆ X`; always true | `{A,B} → A` |
| **Non-trivial** | `Y ⊄ X` | `A → B` |
| **Completely non-trivial** | `X ∩ Y = ∅` | `roll_no → name` |
| **Full functional dependency** | `X → Y`, but no proper subset of `X` determines `Y` | `{roll_no, course_id} → grade` |
| **Partial dependency** | A non-prime attribute depends on part of a candidate key | `{roll_no, course_id} → student_name` because `roll_no → student_name` |
| **Transitive dependency** | `X → Y` and `Y → Z`, so `X → Z`, with `Y` not a candidate key | `emp_id → dept_id`, `dept_id → dept_name` |
| **Multivalued dependency (MVD)** | `X →→ Y`: one `X` is associated with a set of `Y` values, independent of other attributes | 4NF; beyond this syllabus but useful for interviews |

### Armstrong's axioms

These inference rules generate all FDs implied by a set `F`.

1. **Reflexivity:** if `Y ⊆ X`, then `X → Y`.
2. **Augmentation:** if `X → Y`, then `XZ → YZ`.
3. **Transitivity:** if `X → Y` and `Y → Z`, then `X → Z`.

Derived rules:

4. **Union:** if `X → Y` and `X → Z`, then `X → YZ`.
5. **Decomposition:** if `X → YZ`, then `X → Y` and `X → Z`.
6. **Pseudo-transitivity:** if `X → Y` and `WY → Z`, then `WX → Z`.

### Attribute closure

The **closure** `X⁺` is the set of all attributes functionally determined by `X` under `F`.

**Algorithm:**

```text
closure(X, F):
    result = X
    repeat:
        for each FD A → B in F:
            if A ⊆ result and B ⊄ result:
                result = result ∪ B
    until result stops changing
    return result
```

`X` is a **superkey** if `X⁺` contains every attribute of the relation. It is a **candidate key** if it is a superkey and no proper subset is a superkey.

**Numerical — closure:**

`R(A,B,C,D,E)`, `F = {AB→C, C→D, D→E}`.

```text
(AB)⁺ = AB
      → ABC        (AB→C)
      → ABCD       (C→D)
      → ABCDE      (D→E)
```

`AB` determines all attributes, so `AB` is a superkey. `A⁺ = A`, `B⁺ = B`, so no proper subset determines all; **AB is the only candidate key**.

**Numerical — more than one candidate key:**

`R(A,B,C,D)`, `F = {AB→C, C→D, D→A}`.

```text
(AB)⁺ = ABCD     → AB is a candidate key
(BC)⁺ = BCDA     → BC is a candidate key
(BD)⁺ = BDAC     → BD is a candidate key
(C)⁺  = CDA      → not a key (missing B)
(D)⁺  = DA       → not a key
(A)⁺  = A        → not a key
```

Candidate keys: **AB, BC, BD**. Prime attributes: **A, B, C, D** (every attribute appears in at least one candidate key). There are no non-prime attributes.

---

## 4.3 Normal forms

### 1NF — atomic values

**Rule:** every attribute contains only atomic (indivisible) values; no repeating groups, no lists, no sets.

**Violation:**

| roll_no | name | phone |
|---|---|---|
| 101 | Aarav | 98765, 91234 |

**Fix:** separate `Student_Phone(roll_no, phone)` table.

### 2NF — no partial dependency

**Rule:** the relation is in 1NF and every non-prime attribute is **fully functionally dependent** on every candidate key. No non-prime attribute depends on part of a composite candidate key.

2NF only matters when the candidate key is composite. If the primary key is a single attribute, there cannot be a partial dependency on a proper subset (the only proper subset is empty).

**Violation:** `Enroll(roll_no, course_id, student_name, grade)` with `roll_no → student_name`.

`student_name` depends on `roll_no` alone, not on the full key `(roll_no, course_id)`.

**Fix:**

```text
Student(roll_no, student_name)
Enroll(roll_no, course_id, grade)
```

### 3NF — no transitive dependency

**Rule:** the relation is in 2NF and no non-prime attribute is transitively dependent on a candidate key. Equivalently, for every non-trivial FD `X → A`:

- `X` is a superkey, **or**
- `A` is a prime attribute (part of some candidate key).

**Violation:** `Employee(emp_id, dept_id, dept_name)` with `emp_id → dept_id` and `dept_id → dept_name`.

`dept_name` depends on `dept_id`, which is not a key. `emp_id → dept_name` is transitive.

**Fix:**

```text
Employee(emp_id, dept_id)
Department(dept_id, dept_name)
```

### BCNF — every determinant is a superkey

**Rule:** for every non-trivial FD `X → Y`, `X` is a superkey.

BCNF is stricter than 3NF: it does not allow the “or `A` is prime” escape.

**Violation:** `R(A,B,C)` with `AB → C` and `C → A`.

Candidate keys: `AB`, `BC`. `C → A` has determinant `C`, which is not a superkey, so the relation is in 3NF (A is prime) but **not BCNF**.

**Fix (one possible decomposition):**

```text
R1(C, A)
R2(B, C)
```

Check lossless: common attribute `C`; `C → A` holds, so the join is lossless. But `AB → C` is not preserved (A and B are now in different tables), so this decomposition is **not dependency-preserving**.

### 4NF — multivalued dependencies (brief)

**Rule:** for every non-trivial MVD `X →→ Y`, `X` is a superkey.

Example: `Employee(emp_id, skill, language)` where an employee has multiple skills and multiple languages, independent of each other. `emp_id →→ skill` and `emp_id →→ language`; decompose into `Employee_Skill(emp_id, skill)` and `Employee_Language(emp_id, language)`.

---

## 4.4 Summary of normal forms

| Normal form | Removes | Test |
|---|---|---|
| **1NF** | Repeating groups, non-atomic values | Every cell is atomic |
| **2NF** | Partial dependencies | No non-prime attribute depends on part of a candidate key |
| **3NF** | Transitive dependencies | For every `X → A`, `X` is a superkey or `A` is prime |
| **BCNF** | Remaining anomalies from overlapping candidate keys | Every determinant is a superkey |
| **4NF** | Multivalued dependencies | Every MVD determinant is a superkey |

**Memory aid:** 1NF = atomic; 2NF = whole key; 3NF = nothing but the key; BCNF = every determinant is a key.

---

## 4.5 Decomposition: lossless join and dependency preservation

A good decomposition must satisfy two properties.

### Lossless-join decomposition

If `R` is decomposed into `R1` and `R2`, the decomposition is **lossless** if:

```text
R1 ∩ R2 → R1   or   R1 ∩ R2 → R2
```

That is, the common attributes must be a superkey of at least one of the two relations. Then `R1 ⋈ R2 = R` exactly (no spurious tuples).

**Numerical — lossless test:**

`R(A,B,C)`, `F = {A→B}`. Decompose into `R1(A,B)` and `R2(A,C)`.

- Common attribute: `A`.
- `A → B` holds, and `A` is a key of `R1`.
- Therefore the decomposition is **lossless**.

If instead `R1(B,C)` and `R2(A,C)`, common `C`; neither `C→B` nor `C→A` holds, so the decomposition is **lossy**.

### Dependency-preserving decomposition

A decomposition is **dependency-preserving** if every FD in `F` can be checked within one of the decomposed relations. Some BCNF decompositions lose dependencies; 3NF can always be made dependency-preserving.

**Numerical — dependency preservation:**

`R(A,B,C)`, `F = {AB→C, C→A}`. Decompose into `R1(C,A)` and `R2(B,C)`.

- `C→A` is preserved in `R1`.
- `AB→C` requires A, B, C together; A is in `R1`, B and C in `R2`. It cannot be checked without a join.
- Therefore the decomposition is **lossless but not dependency-preserving**.

---

## 4.6 Worked numericals

### Numerical 1 — find candidate keys and highest normal form

**Problem:** `R(A,B,C,D)`, `F = {AB→C, C→D, D→A}`.

**Step 1 — candidate keys.**

```text
(AB)⁺ = ABCD
(BC)⁺ = BCDA
(BD)⁺ = BDAC
(C)⁺  = CDA   (missing B)
(D)⁺  = DA    (missing B,C)
(A)⁺  = A
```

Candidate keys: **AB, BC, BD**.

**Step 2 — prime attributes.** A, B, C, D all appear in at least one candidate key. All attributes are prime.

**Step 3 — 2NF.** A partial dependency requires a **non-prime** attribute depending on part of a key. There are no non-prime attributes, so 2NF holds.

**Step 4 — 3NF.** Check each FD:

| FD | Determinant superkey? | Dependent prime? | 3NF? |
|---|---|---|---|
| `AB→C` | Yes (AB is a key) | Yes | OK |
| `C→D` | No | Yes (D is prime) | OK |
| `D→A` | No | Yes (A is prime) | OK |

So the relation is in **3NF**.

**Step 5 — BCNF.** `C→D` and `D→A` have non-superkey determinants, so **not BCNF**.

**Highest normal form: 3NF.**

**Step 6 — BCNF decomposition.**

- Take `C→D`: `R1(C,D)`.
- Remaining `R2(A,B,C)`. FDs: `AB→C`, and `C→A` (implied by `C→D` and `D→A`).
- `C→A` violates BCNF in `R2`; decompose into `R3(C,A)` and `R4(B,C)`.

**Final:** `R1(C,D)`, `R3(C,A)`, `R4(B,C)`.

**Lossless?** Each split uses a common attribute that is a key of one side (`C→D`, `C→A`), so yes. **Dependency-preserving?** `AB→C` is lost, so no.

---

### Numerical 2 — 2NF vs 3NF

**Problem:** `R(A,B,C,D,E)`, `F = {AB→C, C→D, D→E}`.

**Candidate key:** `(AB)⁺ = ABCDE`; `A⁺ = A`, `B⁺ = B`, so **AB** is the only candidate key.

**Prime attributes:** A, B. **Non-prime:** C, D, E.

| FD | Partial? | Why |
|---|---|---|
| `AB→C` | No | C depends on the full key AB |
| `C→D` | No (but transitive) | C is non-prime; D depends on C |
| `D→E` | No (but transitive) | D is non-prime; E depends on D |

**2NF:** no non-prime attribute depends on A alone or B alone → **2NF holds**.

**3NF:** `C→D` has a non-superkey determinant and a non-prime dependent → violates 3NF. `D→E` also violates.

**Highest normal form: 2NF.**

**3NF decomposition:**

```text
R1(C,D)     from C→D
R2(D,E)     from D→E
R3(A,B,C)   from AB→C
```

All three are BCNF (each determinant is the key of its table), the decomposition is lossless (common C, D), and dependency-preserving.

---

### Numerical 3 — transitive chain

**Problem:** `R(A,B,C,D)`, `F = {A→B, B→C, C→D}`.

**Candidate key:** `A⁺ = ABCD`, so **A** is the only key. Prime: A. Non-prime: B, C, D.

**2NF:** A is a single attribute, so there is no proper non-empty subset of the key; **2NF holds**.

**3NF:** `B→C` and `C→D` have non-superkey determinants and non-prime dependents → **not 3NF**.

**Highest normal form: 2NF.**

**3NF decomposition:**

```text
R1(B,C)
R2(C,D)
R3(A,B)
```

Each determinant is a key of its table → all BCNF. Lossless and dependency-preserving.

---

### Numerical 4 — student/course table

**Problem:** `Student_Course(StudentID, StudentName, CourseID, CourseName, Instructor, Grade)`.

**FDs:**

- `StudentID → StudentName`
- `CourseID → CourseName, Instructor`
- `{StudentID, CourseID} → Grade`

**Candidate key:** `{StudentID, CourseID}`. Prime: StudentID, CourseID. Non-prime: StudentName, CourseName, Instructor, Grade.

**1NF:** all values are atomic → yes.

**2NF:** `StudentID → StudentName` is a partial dependency (StudentID is part of the key); `CourseID → CourseName, Instructor` is another partial dependency → **not 2NF**.

**2NF decomposition:**

```text
Student(StudentID, StudentName)
Course(CourseID, CourseName, Instructor)
Enroll(StudentID, CourseID, Grade)
```

**3NF check:**

- `Student`: key StudentID; `StudentID → StudentName` → BCNF.
- `Course`: key CourseID; `CourseID → CourseName, Instructor` → BCNF.
- `Enroll`: key `(StudentID, CourseID)`; `{StudentID, CourseID} → Grade` → BCNF.

All three are BCNF; the decomposition is lossless and dependency-preserving.

---

### Numerical 5 — BCNF with a prime dependent

**Problem:** `R(A,B,C,D)`, `F = {AB→CD, D→A}`.

**Candidate keys:**

```text
(AB)⁺ = ABCD  → AB is a candidate key
(DB)⁺ = DBAC  → DB is a candidate key
```

Prime: A, B, D. Non-prime: C.

**2NF:** candidate keys are composite, but C depends on the full `AB` (via `AB→CD`), not on A or B alone. **2NF holds.**

**3NF:** `AB→CD`: AB is a key → OK. `D→A`: D is not a key, but A is prime → OK. **3NF holds.**

**BCNF:** `D→A` has a non-superkey determinant → **not BCNF**.

**BCNF decomposition:**

```text
R1(D, A)      from D→A
R2(B, C, D)   remaining; key BD, FD DB→C
```

Lossless because the common attribute D is a key of R1. But `AB→CD` is not preserved (A is in R1, B/C/D in R2), so the decomposition is **not dependency-preserving**.

---

### Numerical 6 — lossless join check

**Problem:** `R(A,B,C,D)`, `F = {A→B, C→D}`. Decompose into `R1(A,B)` and `R2(A,C,D)`.

- Common attribute: `A`.
- `A→B` holds, so `A` is a key of `R1`.
- Therefore `R1 ⋈ R2` is lossless.

If we decomposed into `R1(A,B)` and `R2(C,D)`, the common set is empty. The join would be a Cartesian product and would create spurious tuples; that decomposition is **lossy**.

---

### Numerical 7 — dependency preservation check

**Problem:** `R(A,B,C)`, `F = {A→B, B→C}`. Decompose into `R1(A,B)` and `R2(B,C)`.

- `A→B` is preserved in `R1`.
- `B→C` is preserved in `R2`.
- The implied `A→C` can be reconstructed by transitivity across the two tables, so the decomposition is dependency-preserving.

If we decomposed into `R1(A,C)` and `R2(B,C)`, `A→B` would be lost; that decomposition would not be dependency-preserving.

---

## 4.7 Normalization vs denormalization

| Point | Normalization | Denormalization |
|---|---|---|
| Goal | Remove redundancy and anomalies | Improve read performance |
| Tables | More, smaller tables | Fewer, wider tables |
| Joins | More joins | Fewer joins |
| Writes | Fast, consistent | Risk of update anomalies |
| Reads | May be slower | Faster for analytics |
| Use | OLTP | OLAP / reporting / caching |

**Placement answer:** “Normalize until it hurts, denormalize until it works.” Start at 3NF/BCNF for transactional systems; denormalize deliberately in data warehouses or read-heavy caches, and document the redundancy.

---

## 4.8 Chapter in one screen

| Idea | Must-remember answer |
|---|---|
| FD `X → Y` | Same X implies same Y |
| Partial dependency | Non-prime depends on part of a composite key; violates 2NF |
| Transitive dependency | Non-prime depends on another non-prime; violates 3NF |
| Candidate key | Minimal superkey |
| Prime attribute | Belongs to some candidate key |
| 1NF | Atomic values |
| 2NF | 1NF + no partial dependency |
| 3NF | 2NF + no transitive dependency; `X` superkey or `Y` prime |
| BCNF | Every determinant is a superkey |
| Lossless join | Common attributes form a superkey of one side |
| Dependency preservation | Every FD checkable inside one decomposed relation |
| 3NF vs BCNF | 3NF may allow a prime dependent; BCNF does not |
| BCNF cost | May lose dependency preservation |

### Placement traps

1. **2NF only matters with a composite candidate key.** A single-attribute key cannot have a partial dependency.
2. **“Non-prime” is relative to all candidate keys**, not just the primary key.
3. **3NF allows `X → A` when A is prime**, even if X is not a superkey; BCNF does not.
4. **A lossless join is not the same as dependency preservation.** You can have one without the other.
5. **Decomposition is not just splitting columns**; every new relation must have a key and a clear FD.
6. **More normalization is not always better for reads.** Too many joins can hurt analytics.
7. **A relation can be in 3NF but not BCNF**; the classic example is `AB→C, C→A`.

### Quick self-check

- [ ] Explain the three anomalies with one table.
- [ ] Define FD, partial dependency, transitive dependency.
- [ ] Compute `X⁺` for a given FD set.
- [ ] Find all candidate keys of a relation.
- [ ] Test 1NF, 2NF, 3NF, BCNF in order.
- [ ] Decompose a 2NF violation and a 3NF violation.
- [ ] Check lossless join using the common-attribute rule.
- [ ] Check dependency preservation.
- [ ] Explain why BCNF can lose dependencies.
- [ ] Decide when to denormalize.
