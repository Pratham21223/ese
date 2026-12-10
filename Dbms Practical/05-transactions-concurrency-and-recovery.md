---
growlog_id: 01a260a7-46ce-755d-a81e-e1fb4006da59
title: "05 Transactions Concurrency and Recovery"
scope: dbms
created_at: 2026-12-10T15:51:45.102Z
updated_at: 2026-12-10T15:51:45.102Z
archived: false
---


# Chapter 5 — Transactions, Concurrency Control and Recovery

> **Syllabus:** Transaction concept, ACID properties, transaction states, implementation of atomicity and durability, concurrent executions, serializability, concurrency control protocols (lock-based, timestamp-based, validation-based), deadlock handling, recovery system (failure classification, log-based recovery, shadow paging).
>
> **What the lectures emphasise:** the transfer example, ACID, transaction states, conflict serializability and precedence graphs, 2PL, timestamp ordering, wait-die/wound-wait, logs, checkpoints and shadow paging.

---

## 5.1 What is a transaction?

**Lecture definition:**

> A transaction is a unit of program execution that accesses and possibly updates various data items. It is initiated by a user program written in a high-level DML or a programming language such as SQL, C++ or Java.

Example — transfer $50 from A to B:

```text
1. read(A)
2. A := A − 50
3. write(A)
4. read(B)
5. B := B + 50
6. write(B)
```

`read` brings data from the database into the transaction's local buffer; `write` transfers the local value back to the database. The transaction is not finished until `commit`.

---

## 5.2 ACID properties

| Property | Lecture definition | What it prevents |
|---|---|---|
| **Atomicity** | Either all operations of the transaction are reflected in the database, or none are | Half-completed transfers |
| **Consistency** | Execution in isolation preserves database consistency | Violating constraints |
| **Isolation** | Each transaction is unaware of other transactions executing concurrently | Dirty reads, lost updates |
| **Durability** | After a transaction commits, its changes persist even after a system failure | Lost committed work |

**Example:** if the system crashes after step 3 but before step 6, atomicity rolls back the $50 debit; the database never contains “A lost $50 but B did not receive it”.

**Placement one-liner:** “Atomicity is the undo guarantee; durability is the redo guarantee; isolation is the concurrency guarantee; consistency is the business-rule guarantee.”

---

## 5.3 Transaction states

```text
                 ┌─────────┐
                 │  Active │
                 └────┬────┘
          last statement│
                 ┌────▼────────────┐
                 │ Partially       │
                 │ committed       │
                 └────┬───────┬────┘
             commit   │       │ failure
                 ┌────▼──┐ ┌──▼─────┐
                 │Committed│ │ Failed │
                 └─────────┘ └──┬─────┘
                               │ rollback
                          ┌────▼─────┐
                          │ Aborted  │
                          └──────────┘
```

| State | Meaning |
|---|---|
| **Active** | Executing; reads/writes happening |
| **Partially committed** | Final statement executed, but changes may still be in buffers |
| **Committed** | Successfully completed; durable |
| **Failed** | Normal execution cannot continue |
| **Aborted** | Rolled back; database restored to the pre-transaction state |

After abort, the system can **restart** the transaction (if the failure was hardware/software) or **kill** it (if there was a logical error in the program).

---

## 5.4 Schedules

A **schedule** is the chronological order in which instructions of concurrent transactions execute.

- A schedule must contain all instructions of the participating transactions.
- It must preserve the order of instructions within each transaction.

### Serial schedule

Transactions run one after another; no interleaving. Example: `T1 then T2`.

### Concurrent schedule

Instructions interleave. A concurrent schedule is **serializable** if it is equivalent to some serial schedule.

### Conflict

Two instructions **conflict** if:

1. they belong to different transactions,
2. they access the same data item, and
3. at least one is a write.

| Pair | Conflict? |
|---|---|
| `R1(A), R2(A)` | No |
| `R1(A), W2(A)` | Yes |
| `W1(A), R2(A)` | Yes |
| `W1(A), W2(A)` | Yes |

### Conflict serializability

A schedule is **conflict serializable** if it can be transformed into a serial schedule by swapping **non-conflicting** adjacent instructions.

**Precedence graph method:**

1. Create one node per transaction.
2. For every conflict `Ti` before `Tj`, add edge `Ti → Tj`.
3. If the graph has a cycle, the schedule is **not** conflict serializable.
4. If acyclic, any topological order is an equivalent serial schedule.

**Numerical 1 — cycle:**

`S = R1(A), R2(A), W1(A), W2(A)`.

Conflicts:

- `R1(A)` before `W2(A)` → `T1 → T2`
- `R2(A)` before `W1(A)` → `T2 → T1`
- `W1(A)` before `W2(A)` → `T1 → T2`

Graph: `T1 ⇄ T2` → cycle → **not conflict serializable**.

**Numerical 2 — acyclic:**

`S = R1(A), W1(A), R2(A), W2(A)`.

Conflicts:

- `W1(A)` before `R2(A)` → `T1 → T2`
- `W1(A)` before `W2(A)` → `T1 → T2`

Graph: `T1 → T2` → acyclic → **conflict serializable**, equivalent to `T1, T2`.

**Numerical 3 — three transactions:**

```text
T1: R(A), W(A)
T2: R(A), R(B), W(B)
T3: R(B), W(B)

S = R1(A), W1(A), R2(A), R2(B), W2(B), R3(B), W3(B)
```

Edges:

- `W1(A)` before `R2(A)` → `T1 → T2`
- `W2(B)` before `R3(B)` → `T2 → T3`

Graph: `T1 → T2 → T3` → acyclic → serial order `T1, T2, T3`.

### View serializability

Schedules S and S' are **view equivalent** if, for every data item Q:

1. If `Ti` reads the initial value of Q in S, it also reads the initial value in S'.
2. If `Ti` reads a value written by `Tj` in S, it reads the same write in S'.
3. The transaction that performs the final write of Q in S also performs the final write in S'.

A schedule is **view serializable** if it is view equivalent to a serial schedule.

**Facts:**

- Every conflict-serializable schedule is view-serializable.
- The converse is false: some view-serializable schedules contain **blind writes** (a write without a preceding read) and are not conflict-serializable.
- Testing view serializability is NP-complete; in practice, DBMSs enforce conflict serializability.

---

## 5.5 Recoverability and cascading rollback

| Schedule type | Rule | Why |
|---|---|---|
| **Recoverable** | If `Tj` reads data written by `Ti`, `Ti` must commit before `Tj` commits | If Ti aborts after Tj commits, Tj's read was based on data that never existed |
| **Cascadeless (ACA)** | If `Tj` reads data written by `Ti`, `Ti` must commit before `Tj` **reads** | Prevents a cascade of rollbacks |
| **Strict** | A transaction cannot read or write an item until the last transaction that wrote it commits/aborts | Simplest recovery; strict 2PL gives this |

**Numerical — recoverability:**

```text
T1: W(A)
T2: R(A)
T2: commit
T1: abort
```

`T2` read uncommitted `A` and committed before `T1`. This schedule is **not recoverable**: if T1 aborts, T2's committed result is invalid.

If the order were `T1: W(A); T1: commit; T2: R(A); T2: commit`, it would be recoverable and cascadeless.

---

## 5.6 Lock-based concurrency control

### Lock modes

| Mode | Symbol | Allows |
|---|---|---|
| **Shared** | `S` / `LOCK-S` | Read only; multiple transactions can hold S on the same item |
| **Exclusive** | `X` / `LOCK-X` | Read and write; only one transaction can hold X |

**Compatibility matrix:**

| Requested → | S held | X held |
|---|---|---|
| **S** | Compatible | Not compatible |
| **X** | Not compatible | Not compatible |

**Upgrade:** S → X. **Downgrade:** X → S.

### Two-phase locking (2PL)

**Lecture definition:**

> **Growing phase:** transactions can acquire locks but cannot issue unlocks.
>
> **Shrinking phase:** transactions can issue unlock commands but cannot acquire new locks.

A transaction must obtain all its locks before releasing any. 2PL guarantees conflict serializability, but it can still deadlock and can cause cascading rollback.

| Variant | Rule |
|---|---|
| **Basic 2PL** | Growing then shrinking |
| **Strict 2PL** | Hold all exclusive locks until commit/abort |
| **Rigorous 2PL** | Hold all locks (S and X) until commit/abort |
| **Conservative 2PL** | Acquire all locks before starting; deadlock-free but less concurrent |

**Numerical — 2PL check:**

```text
T1: Lock-X(A), Read(A), Write(A), Unlock(A), Lock-X(B)
```

This **violates 2PL**: it unlocks A (shrinking) and then tries to lock B (growing again).

```text
T2: Lock-X(A), Lock-X(B), Read(A), Write(A), Unlock(B), Unlock(A)
```

This satisfies 2PL: all locks acquired first, then released.

---

## 5.7 Timestamp-based concurrency control

Each transaction `Ti` gets a timestamp `TS(Ti)` when it starts. Smaller timestamp = older transaction.

For each data item `Q`, maintain:

- **RTS(Q)** — largest timestamp of any transaction that read Q successfully.
- **WTS(Q)** — largest timestamp of any transaction that wrote Q successfully.

### Read rule

For `Ti` reading `Q`:

- If `TS(Ti) < WTS(Q)`: the read is too late; a younger transaction already overwrote Q → **reject and roll back Ti**.
- Otherwise: allow the read; `RTS(Q) = max(RTS(Q), TS(Ti))`.

### Write rule

For `Ti` writing `Q`:

- If `TS(Ti) < RTS(Q)`: a younger transaction already read the old value; Ti's write would invalidate it → **reject and roll back Ti**.
- If `TS(Ti) < WTS(Q)`: Ti is writing an obsolete value → **reject and roll back Ti**.
- Otherwise: allow the write; `WTS(Q) = TS(Ti)`.

### Thomas write rule

If `TS(Ti) < WTS(Q)`, **ignore** the write instead of rolling back Ti. This is safe for the final value but can make the schedule non-recoverable; use with care.

**Numerical 1 — timestamp ordering:**

`TS(T1)=5, TS(T2)=10, TS(T3)=15`; initially `RTS(Q)=0, WTS(Q)=0`.

| Operation | Test | Result |
|---|---|---|
| `T2 reads Q` | `10 < 0`? No | Allowed; `RTS(Q)=10` |
| `T1 writes Q` | `5 < RTS(Q)=10`? Yes | **Reject; T1 rolls back** |
| `T3 writes Q` | `15 < 10`? No; `15 < 0`? No | Allowed; `WTS(Q)=15` |

**Numerical 2 — write rejection:**

`TS(T1)=5`, `RTS(Q)=10`, `WTS(Q)=4`.

`T1 writes Q`: `5 < 10` → yes → **reject T1**. The younger transaction T2 already read Q and expects the old value.

**Numerical 3 — allowed write:**

`TS(T1)=5`, `RTS(Q)=3`, `WTS(Q)=4`.

`T1 writes Q`: `5 < 3`? No; `5 < 4`? No → **allow**, `WTS(Q)=5`.

---

## 5.8 Validation-based (optimistic) concurrency control

Three phases:

1. **Read phase** — transaction reads data into local variables and computes writes; no database writes yet.
2. **Validation phase** — check whether the transaction can be serialized with others.
3. **Write phase** — apply the local writes to the database.

Each transaction has three timestamps:

- `Start(Ti)` — when it started,
- `Validation(Ti)` — when it entered validation,
- `Finish(Ti)` — when it finished the write phase.

For `Tj` to validate, for every `Ti` with `TS(Ti) < TS(Tj)`, one of these must hold:

1. `Finish(Ti) < Start(Tj)` — Ti finished before Tj started, or
2. `Start(Tj) < Finish(Ti) < Validation(Tj)` and `WriteSet(Ti) ∩ ReadSet(Tj) = ∅` — Ti overlapped Tj but did not write anything Tj read.

Validation-based control is good for read-heavy workloads; it can abort late.

---

## 5.9 Deadlock handling in DBMS

A **deadlock** is a set of transactions where every transaction is waiting for a resource held by another transaction in the set.

### Prevention: wait-die and wound-wait

| Method | Rule | Type |
|---|---|---|
| **Wait-die** | If `Ti` requests a resource held by `Tj`: if `TS(Ti) < TS(Tj)` (Ti older), Ti waits; otherwise Ti dies (rolls back) | Non-preemptive |
| **Wound-wait** | If `TS(Ti) > TS(Tj)` (Ti younger), Ti waits; otherwise Ti wounds Tj (rolls back Tj) | Preemptive |

**Numerical:**

`TS(T1)=10`, `TS(T2)=20`.

- `T1` requests a resource held by `T2`: T1 is older → **wait-die: T1 waits**; **wound-wait: T1 wounds T2**.
- `T2` requests a resource held by `T1`: T2 is younger → **wait-die: T2 dies**; **wound-wait: T2 waits**.

**Starvation:** a transaction may be rolled back repeatedly. Use **aging** or ensure a transaction is chosen as victim only a finite number of times.

### Detection: wait-for graph

- One node per transaction.
- Edge `Ti → Tj` if Ti is waiting for a resource held by Tj.
- A cycle means deadlock.
- For multiple instances per resource, use the **resource-allocation graph** and a reduction algorithm.

### Recovery

1. **Select a victim** — minimum rollback cost (least work done, fewest locks, lowest priority).
2. **Rollback** — total (abort and restart) or partial (undo only enough to break the cycle).
3. **Prevent starvation** — include the number of rollbacks in the cost.

---

## 5.10 Recovery: logs and checkpoints

### Why recovery?

Failures:

| Type | Example | Recovery |
|---|---|---|
| **Transaction failure** | Logical error, division by zero | Roll back the transaction |
| **System crash** | Power loss, OS crash | Recover from log; redo committed, undo uncommitted |
| **Media failure** | Disk head crash | Restore from backup + redo log |

### Log records

A **log** records every change:

```text
<Ti start>
<Ti, Q, old_value, new_value>
<Ti commit>
<Ti abort>
```

The log is stored on stable storage. **Write-ahead logging (WAL):** the log record must reach stable storage **before** the corresponding data page is written.

### Immediate vs deferred modification

| Scheme | When data is written | Log contains | Recovery |
|---|---|---|---|
| **Immediate** | As soon as the write is issued, even before commit | Old and new values | Undo uncommitted, redo committed |
| **Deferred** | Only after the transaction partially commits | New value only | Redo committed; ignore uncommitted |

**Immediate** needs both old and new values because it may have to undo. **Deferred** never writes uncommitted data, so it only needs redo.

### Checkpoints

A checkpoint is a point at which the DBMS writes all dirty buffers and a `<checkpoint>` record to the log. It limits how far back recovery must scan.

**Recovery algorithm (simplified):**

1. Scan backward from the end of the log to the most recent `<checkpoint>`.
2. Find the transactions active at the checkpoint.
3. Scan forward:
   - **Redo** every transaction that committed after the checkpoint.
   - **Undo** every transaction that was active at the checkpoint or started later and did not commit.

**Numerical — checkpoint:**

```text
<T1 start>
<T1, A, 100, 90>
<T2 start>
<checkpoint>
<T3 start>
<T2 commit>
<T4 start>
<T3, B, 200, 250>
<crash>
```

At the checkpoint, active transactions: **T1, T2**. After the checkpoint: T3 and T4 start; T2 commits; T3 and T4 do not.

Recovery:

- **Redo T2** (committed after checkpoint).
- **Undo T1** (active at checkpoint, no commit).
- **Undo T3** (started after checkpoint, no commit).
- **Undo T4** (started after checkpoint, no commit).

T1's write may already be on disk; undo restores `A = 100`.

### Shadow paging

Shadow paging avoids a traditional log:

- The database has a **current page table** and a **shadow page table**.
- Updates go to new pages; the shadow table still points to the old pages.
- On commit, the `db-pointer` is switched atomically to the current table.
- On failure before the switch, the shadow table is still valid; on failure after, the new table is valid.

**Advantages:** no undo/redo log for page writes; simple atomic commit.
**Disadvantages:** page copying overhead, fragmentation, hard to support concurrent transactions.

### ARIES (placement extra)

ARIES is the standard industrial recovery algorithm:

1. **Analysis** — find the dirty pages and active transactions from the last checkpoint.
2. **Redo** — repeat history from the earliest unflushed LSN (using page LSNs to avoid duplicate work).
3. **Undo** — roll back uncommitted transactions using compensation log records (CLRs).

Key ideas: WAL, repeating history, LSNs, CLRs, fuzzy checkpoints.

---

## 5.11 Isolation levels in SQL (placement lens)

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| `READ UNCOMMITTED` | Possible | Possible | Possible |
| `READ COMMITTED` | No | Possible | Possible |
| `REPEATABLE READ` | No | No | Possible (in theory; MySQL InnoDB prevents many) |
| `SERIALIZABLE` | No | No | No |

**Placement answer:** “Higher isolation means fewer anomalies but less concurrency. Most OLTP systems default to `READ COMMITTED`; use `SERIALIZABLE` only where correctness demands it.”

---

## 5.12 Chapter in one screen

| Idea | Must-remember answer |
|---|---|
| Transaction | Unit of work; all-or-nothing |
| ACID | Atomicity, Consistency, Isolation, Durability |
| States | Active → partially committed → committed / failed → aborted |
| Conflict | Different transactions, same item, at least one write |
| Conflict serializable | Acyclic precedence graph |
| View serializable | Same reads-from and final writes; harder to test |
| Recoverable | Writer commits before reader commits |
| Cascadeless | Writer commits before reader reads |
| 2PL | Growing then shrinking; guarantees conflict serializability |
| Strict 2PL | Hold X locks until commit |
| Timestamp rules | Read rejected if `TS < WTS`; write rejected if `TS < RTS` or `TS < WTS` |
| Thomas write | Ignore obsolete write instead of rollback |
| Wait-die | Older waits, younger dies |
| Wound-wait | Older wounds, younger waits |
| WAL | Log before data |
| Immediate vs deferred | Undo+redo vs redo-only |
| Checkpoint | Limits log scan; redo committed, undo uncommitted |
| Shadow paging | Switch `db-pointer` on commit |

### Placement traps

1. **Serializable ≠ serial.** Serializable means equivalent to some serial schedule.
2. **A cycle in the precedence graph** means not conflict serializable.
3. **2PL prevents conflicts, not deadlocks.** Deadlocks still occur.
4. **Strict 2PL** holds exclusive locks until commit; rigorous 2PL holds all locks.
5. **Timestamp ordering can abort a transaction that arrives late**, even if it is “older” by timestamp.
6. **Thomas write rule** ignores the write, so the schedule may not be recoverable.
7. **Checkpoint does not mean “everything before it is committed”**; it means the DBMS has flushed enough to limit recovery.
8. **Undo uses old values; redo uses new values.**
9. **WAL is the rule**, not an optional optimization.
10. **Isolation level and concurrency control are related but not identical**; MVCC systems implement isolation differently from pure 2PL.

### Quick self-check

- [ ] Draw the transaction state diagram.
- [ ] Explain ACID with the $50 transfer.
- [ ] Build a precedence graph and decide serializability.
- [ ] Explain recoverable vs cascadeless vs strict.
- [ ] Check whether a schedule follows 2PL.
- [ ] Apply timestamp ordering to a short schedule.
- [ ] Apply wait-die and wound-wait to two transactions.
- [ ] Explain immediate vs deferred modification.
- [ ] Decide redo/undo from a checkpoint log.
- [ ] Explain shadow paging and its trade-offs.
- [ ] Compare isolation levels.
