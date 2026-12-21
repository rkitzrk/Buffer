# **DBMS Interview Prep for SDE Roles: Top 100 Questions**

> **Scope assumed:** SDE-1 / SDE-2 interviews (product companies and startups). Covers theory, SQL, internals, concurrency, and distributed and system-design angles. Examples use standard SQL, with MySQL/PostgreSQL notes where they differ.

**How the questions are ordered:** most important first. Related questions are merged into a single question wherever possible.

| Tier | Range | Priority | Marker |
|------|-------|----------|--------|
| **Top 10** | Q1 – Q10 | Asked in almost every interview | 🔴 |
| **Top 25** | Q11 – Q25 | Very frequently asked | 🟠 |
| **Top 50** | Q26 – Q50 | Frequently asked, differentiates good from great | 🟡 |
| **Top 100** | Q51 – Q100 | Depth, edge cases, senior or system-design rounds | 🟢 |

> **A note on "color highlights":** Markdown cannot render real text colors consistently across viewers, so color coding is done with colored emoji markers (🔴🟠🟡🟢), blockquote callouts, and bold text. This renders everywhere (GitHub, VS Code, Obsidian, Notion).

**Format of each question:** `Q<Number>: Question` → **Polished answer** → **TL;DR** → **Key mappings**

---

# 🔴 **PART 1: TOP 10 (Q1 – Q10): MUST-KNOW**

---

### 🔴 **Q1: What are the ACID properties? Explain each with an example and how a DBMS implements it.**

**📘 Polished answer:**

ACID is the set of guarantees that makes a database **transaction** (a logical unit of work made of one or more operations) reliable.

**Running example:** transfer ₹500 from account A to account B.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 'A';
UPDATE accounts SET balance = balance + 500 WHERE id = 'B';
COMMIT;
```

**1. Atomicity (all or nothing)**
- Either both updates happen or neither does. If the system crashes after the debit but before the credit, the debit must be undone.
- **Implementation:** the **undo log / rollback segment** (and the write-ahead log) lets the DBMS reverse partial work.

**2. Consistency (valid state to valid state)**
- A transaction moves the database from one valid state to another. All declared rules (PK, FK, UNIQUE, CHECK, NOT NULL) hold after commit, e.g. total money is unchanged.
- **Implementation:** constraints, triggers, and cascades enforced by the DBMS, plus **application-level invariants** that the developer must write correctly. Consistency is the only ACID property the application shares responsibility for.

**3. Isolation (concurrent transactions don't interfere)**
- Concurrent transactions behave as if they ran one after another (to a degree set by the isolation level).
- **Implementation:** **locking (2PL)** or **MVCC** (multi-version concurrency control). See Q5 and Q8.

**4. Durability (committed means permanent)**
- Once `COMMIT` returns, the data survives crashes, power loss, and restarts.
- **Implementation:** **Write-Ahead Logging (WAL)**. The log record is flushed to disk (`fsync`) *before* commit is acknowledged, and data pages can be written lazily. After a crash, the **redo log** replays committed work.

> 🟡 **Interview gotchas:**
> - The **C in ACID** (the data satisfies integrity rules) is **not** the **C in CAP** (all nodes see the same data at the same time).
> - ACID is a *guarantee*; the **isolation level** decides how strong the "I" really is.
> - Many NoSQL systems give ACID only per single document or row, and some give none.

**⚡ TL;DR:** **A**tomicity = all-or-nothing (undo log); **C**onsistency = constraints stay valid; **I**solation = concurrent transactions don't see each other's partial work (locks/MVCC); **D**urability = committed data survives crashes (WAL + fsync).

**🗝️ Key mappings:**
- **Atomicity** → Undo log / Rollback
- **Consistency** → Constraints + application invariants
- **Isolation** → Locks / MVCC / isolation levels
- **Durability** → WAL / Redo log / fsync
- **Transaction** → `BEGIN … COMMIT / ROLLBACK`

---

### 🔴 **Q2: What is an index? How does a B+ Tree index work? Explain clustered vs non-clustered indexes and composite indexes.**

**📘 Polished answer:**

An **index** is a separate data structure that lets the DBMS find rows **without scanning the whole table**. It is like a book's index: it maps a key to the location of the data.

**Why B+ Tree is the default**
- A **balanced, multi-way tree** with very high **fan-out** (hundreds of keys per node, sized to a disk page, e.g. 8 KB / 16 KB).
- Millions of rows fit in just **3 to 4 levels**, so lookup is **O(log n)** with only 3 to 4 page reads.
- **Internal nodes** store only keys (for navigation). **Leaf nodes** store keys plus row pointers (or the rows themselves) and are **linked as a doubly linked list**. That makes **range queries** (`BETWEEN`, `ORDER BY`) very fast: find the start, then walk the leaves.
- Stays balanced via **node splits and merges** on insert and delete.

**Clustered index**
- The table's rows are **physically stored in index order**: the leaf level *is* the table.
- **Only one per table** (data can be sorted one way). In **InnoDB (MySQL)**, the primary key is the clustered index. In **SQL Server**, you can choose it.
- Fast for range scans on the key. Inserts of random keys cause page splits.

**Non-clustered (secondary) index**
- A **separate structure**: leaf holds the index key plus a pointer to the row (the primary key value in InnoDB, or a row ID / heap TID in PostgreSQL).
- A lookup needs a **second hop** (a "bookmark lookup" or "back to table") unless the index is **covering**, i.e. it contains all the columns the query needs.
- A table can have many, but each one slows writes and takes space.

**Composite (multi-column) index**
- Index on `(country, city, created_at)` is sorted by country, then city, then created_at.
- **Leftmost-prefix rule:** it helps `WHERE country=?`, `WHERE country=? AND city=?`, but **not** `WHERE city=?` alone.
- **Column order:** equality columns first, then range column, then sort column.

```sql
CREATE INDEX idx_orders_user_date ON orders (user_id, created_at DESC);
-- Helps: WHERE user_id = 42 ORDER BY created_at DESC LIMIT 10
```

**Costs:** extra storage, slower `INSERT/UPDATE/DELETE` (every index must be maintained), and the optimizer may ignore an index when selectivity is poor.

> 🔴 **Index is NOT used when:** you wrap the column in a function (`WHERE YEAR(dt)=2024`), use a leading wildcard (`LIKE '%abc'`), cause an implicit type cast, or the predicate is low-selectivity (e.g. boolean column).

**⚡ TL;DR:** Index = sorted auxiliary structure (usually a **B+ Tree**) giving O(log n) lookup and fast range scans. **Clustered** = the table itself, sorted (one per table). **Non-clustered** = separate structure with pointers. **Composite** = follows the leftmost-prefix rule. Indexes speed reads and slow writes.

**🗝️ Key mappings:**
- **B+ Tree leaf links** → Range queries / ORDER BY
- **Clustered index** → Data stored in key order (InnoDB PK)
- **Non-clustered index** → Pointer to row; extra lookup unless covering
- **Composite index** → Leftmost-prefix rule
- **Covering index** → No table access needed
- **Trade-off** → Faster reads, slower writes, more storage

---

### 🔴 **Q3: What is normalization? Explain 1NF, 2NF, 3NF, and BCNF. When and why would you denormalize?**

**📘 Polished answer:**

**Normalization** is organizing tables to **reduce redundancy** and avoid **insert, update, and delete anomalies**, by splitting tables according to **functional dependencies**.

**Unnormalized example**

| order_id | customer | customer_city | items |
|---|---|---|---|
| 1 | Ravi | Pune | Pen, Book |

**1NF (First Normal Form)**
- Every column holds **atomic (indivisible) values**. No repeating groups or lists in a cell. Each row is unique.
- Fix: one row per (order, item).

**2NF (Second Normal Form)**
- In 1NF **and** no **partial dependency**: no non-key attribute depends on *part* of a composite key.
- Example: `(order_id, product_id) → product_name`, but `product_id → product_name` alone. Move `product_name` to a `products` table.
- Only relevant when the key is composite.

**3NF (Third Normal Form)**
- In 2NF **and** no **transitive dependency**: non-key attributes depend *only on the key*. "The key, the whole key, and nothing but the key."
- Example: `order_id → customer_id → customer_city`. Move `customer_city` to the `customers` table.

**BCNF (Boyce–Codd Normal Form)**
- A stricter 3NF: for every non-trivial dependency **X → Y, X must be a super key**.
- Differs from 3NF only in rare cases with overlapping candidate keys.

**Denormalization:** deliberately adding redundancy for **read performance**.
- **When:** read-heavy workloads, expensive multi-table joins, dashboards and analytics, caching precomputed values (e.g. `order_total`, `likes_count`), and NoSQL or sharded systems where joins are costly.
- **Costs:** data duplication, risk of inconsistency, and more complex writes. Mitigate with triggers, materialized views, transactions, or an event-driven sync.

> 🟡 **Interview line:** "Normalize first for correctness, then denormalize selectively based on measured query patterns."

**⚡ TL;DR:** Normalization removes redundancy and anomalies. **1NF** = atomic values; **2NF** = no partial dependency; **3NF** = no transitive dependency; **BCNF** = every determinant is a super key. Denormalize deliberately when read speed matters more than write simplicity.

**🗝️ Key mappings:**
- **1NF** → Atomic values, no repeating groups
- **2NF** → No partial dependency (composite keys)
- **3NF** → No transitive dependency
- **BCNF** → Every determinant is a super key
- **Denormalization** → Speed up reads at the cost of redundancy

---

### 🔴 **Q4: Explain the different types of SQL JOINs with examples. What is the difference between ON and WHERE in outer joins?**

**📘 Polished answer:**

A **JOIN** combines rows from two or more tables based on a related column.

Sample tables: `employees(id, name, dept_id)` and `departments(id, dept_name)`.

| Join | Returns | Typical use |
|---|---|---|
| **INNER JOIN** | Only rows with a match in **both** tables | Employees with a valid department |
| **LEFT (OUTER) JOIN** | All rows from the left plus matches from the right (**NULL** if none) | All employees, even without a department |
| **RIGHT (OUTER) JOIN** | All rows from the right plus matches from the left | All departments, even empty ones |
| **FULL (OUTER) JOIN** | All rows from both; NULLs where no match | Reconciliation and diffs |
| **CROSS JOIN** | **Cartesian product** (m × n rows) | Generating combinations |
| **SELF JOIN** | A table joined to itself (use aliases) | Employee → manager hierarchy |

```sql
-- Employees and their department (keep employees without a department)
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;

-- Self join: employee and manager
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

**ON vs WHERE in outer joins (a classic trap)**
- `ON` decides **which rows match**. The outer side is preserved regardless.
- `WHERE` filters **after** the join. A condition on the right table in `WHERE` removes the NULL-extended rows and silently turns a `LEFT JOIN` into an `INNER JOIN`.

```sql
-- Keeps all employees; only joins Sales departments
... LEFT JOIN departments d ON e.dept_id = d.id AND d.dept_name = 'Sales'

-- Drops employees with no/other department (behaves like INNER JOIN)
... LEFT JOIN departments d ON e.dept_id = d.id WHERE d.dept_name = 'Sales'
```

**Other notes:** `NATURAL JOIN` joins on all same-named columns (risky; avoid it). `USING(col)` is shorthand for equi-joins. Join algorithms (nested loop, hash, sort-merge) are in Q40.

**⚡ TL;DR:** INNER = matches only; LEFT/RIGHT = keep one side fully; FULL = keep both; CROSS = all combinations; SELF = table with itself. In outer joins, put right-table filters in **ON**, not **WHERE**.

**🗝️ Key mappings:**
- **INNER** → Intersection
- **LEFT** → All left + matched right
- **FULL** → Union of both sides
- **CROSS** → m × n rows
- **SELF** → Hierarchies (employee/manager)
- **WHERE on right table** → Turns LEFT into INNER

---

### 🔴 **Q5: What are transaction isolation levels? Explain dirty read, non-repeatable read, and phantom read.**

**📘 Polished answer:**

**Isolation levels** control how much one transaction can see of another's uncommitted or concurrent changes. Stronger isolation means fewer anomalies but lower concurrency.

**The anomalies**
- 🔴 **Dirty read:** T1 reads data that T2 has **modified but not committed**. If T2 rolls back, T1 used data that never existed.
- 🟠 **Non-repeatable read:** T1 reads a row twice and gets **different values**, because T2 **updated and committed** in between.
- 🟡 **Phantom read:** T1 runs the same range query twice and gets **different sets of rows**, because T2 **inserted or deleted** matching rows.
- 🟣 **Lost update / write skew:** two transactions overwrite each other's changes or break an invariant (see Q35, Q65).

**The four SQL-standard levels**

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| **READ UNCOMMITTED** | Possible | Possible | Possible |
| **READ COMMITTED** | Prevented | Possible | Possible |
| **REPEATABLE READ** | Prevented | Prevented | Possible (standard) |
| **SERIALIZABLE** | Prevented | Prevented | Prevented |

**Real-world defaults and nuances**
- **PostgreSQL, Oracle, SQL Server:** default **READ COMMITTED**.
- **MySQL InnoDB:** default **REPEATABLE READ**. It uses MVCC snapshots plus **next-key (gap) locks**, so phantoms are largely prevented in practice.
- **PostgreSQL REPEATABLE READ** is really **snapshot isolation** (no phantoms, but write skew is possible). Its **SERIALIZABLE** uses SSI (Serializable Snapshot Isolation).
- Higher isolation means more locking or more aborts and retries. Choose the **lowest level that preserves correctness** for the use case.

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

**⚡ TL;DR:** READ UNCOMMITTED allows dirty reads; READ COMMITTED prevents them; REPEATABLE READ also prevents non-repeatable reads; SERIALIZABLE prevents phantoms too. Stronger isolation = more correctness, less concurrency.

**🗝️ Key mappings:**
- **Dirty read** → Reading uncommitted data
- **Non-repeatable read** → Same row, different value
- **Phantom** → Same query, different row set
- **MySQL default** → REPEATABLE READ
- **Postgres / Oracle / SQL Server default** → READ COMMITTED

---

### 🔴 **Q6: What are the different types of keys in a DBMS? (Super, Candidate, Primary, Alternate, Foreign, Composite, Unique.)**

**📘 Polished answer:**

A **key** is an attribute (or set of attributes) used to identify rows and enforce relationships.

| Key | Meaning | Example (`students`) |
|---|---|---|
| **Super key** | Any set of attributes that **uniquely identifies** a row (may contain extra attributes) | `{id}`, `{id, name}`, `{email}` |
| **Candidate key** | A **minimal** super key (remove any attribute and uniqueness breaks) | `{id}`, `{email}` |
| **Primary key (PK)** | The candidate key chosen as the main identifier. **Unique + NOT NULL**, only one per table | `id` |
| **Alternate key** | Candidate keys *not* chosen as PK | `email` |
| **Unique key** | Enforces uniqueness; allows NULL (behavior varies by DB); many per table | `phone` |
| **Composite key** | A key made of **2 or more columns** | `(student_id, course_id)` |
| **Foreign key (FK)** | A column referencing a PK/unique key of another table to enforce **referential integrity** | `orders.user_id → users.id` |
| **Surrogate key** | An artificial key with no business meaning (auto-increment, UUID) | `id` |
| **Natural key** | A real-world attribute used as key | `email`, `ISBN` |

**Relationships:** every candidate key is a super key, but not every super key is a candidate key. `Super ⊇ Candidate ⊇ Primary`.

**Foreign key actions** (on parent delete/update): `CASCADE`, `SET NULL`, `SET DEFAULT`, `RESTRICT / NO ACTION`.

```sql
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

**PK vs UNIQUE:** the PK cannot be NULL and there is only one per table (it usually becomes the clustered index). A UNIQUE constraint can be declared many times and may allow NULLs.

**⚡ TL;DR:** Super key = any unique identifier set; candidate = minimal super key; primary = chosen candidate (unique, not null); alternate = the other candidates; foreign = reference to another table's key; composite = multi-column key.

**🗝️ Key mappings:**
- **Super key** → Uniqueness (not necessarily minimal)
- **Candidate key** → Minimal super key
- **Primary key** → Chosen candidate (unique + NOT NULL)
- **Foreign key** → Referential integrity
- **Surrogate key** → Artificial ID

---

### 🔴 **Q7: SQL vs NoSQL: what are the differences, and how do you choose?**

**📘 Polished answer:**

| Aspect | **SQL (Relational)** | **NoSQL** |
|---|---|---|
| Data model | Tables, rows, fixed **schema** | Key-value, document, wide-column, graph; flexible schema |
| Query | Standard **SQL**, powerful joins | Store-specific APIs / query languages; limited joins |
| Transactions | Strong **ACID**, multi-row | Often per-document/row; **BASE** (eventual consistency) |
| Scaling | Traditionally **vertical**; horizontal via sharding/replicas (harder) | Designed for **horizontal scaling** |
| Consistency | Strong by default | Tunable / eventual |
| Best for | Structured data, complex relationships, reporting, financial systems | Huge scale, high write throughput, flexible/changing data, low-latency access |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server | MongoDB, Cassandra, DynamoDB, Redis, Neo4j |

**How to choose**
- Pick **SQL** when you need **joins, integrity, transactions, ad-hoc queries** (banking, orders, inventory).
- Pick **NoSQL** when you need **massive scale, simple access patterns, flexible schema, or specialized models** (caching, sessions, feeds, logs, social graphs).
- **Polyglot persistence:** real systems use several (e.g. PostgreSQL for orders, Redis for cache, Elasticsearch for search, Cassandra for events).
- **The gap is narrowing:** PostgreSQL has JSONB; MongoDB has multi-document ACID transactions; NewSQL (CockroachDB, Spanner) offers SQL plus horizontal scale (see Q84).

> 🟡 **Common wrong claim to avoid:** "NoSQL can't do transactions" or "SQL can't scale." Both are overstatements. The trade-offs are about *defaults and design goals*.

**⚡ TL;DR:** SQL = structured, ACID, joins, strong consistency. NoSQL = flexible, horizontally scalable, often eventual consistency. Choose by **access patterns, consistency needs, and scale**, not by hype.

**🗝️ Key mappings:**
- **SQL** → ACID, schema, joins
- **NoSQL** → BASE, flexible schema, scale-out
- **Key-value** → Redis, DynamoDB
- **Document** → MongoDB
- **Wide-column** → Cassandra, HBase
- **Graph** → Neo4j

---

### 🔴 **Q8: How does a DBMS achieve concurrency control? Explain locking (shared/exclusive, 2PL), optimistic control, and MVCC.**

**📘 Polished answer:**

**Concurrency control** ensures that concurrent transactions don't corrupt data while still allowing high throughput. It provides the **Isolation** in ACID.

**1. Pessimistic: Locking**
- **Shared (S) lock:** for reads; many transactions can hold it together.
- **Exclusive (X) lock:** for writes; blocks all other access to that item.
- Compatibility: S–S ✅, S–X ❌, X–X ❌.
- **Two-Phase Locking (2PL):** a transaction has a **growing phase** (acquire locks) then a **shrinking phase** (release locks, and never acquire again). This guarantees **conflict serializability**.
- **Strict 2PL:** hold all **exclusive** locks until commit/abort. This avoids **cascading rollbacks** and is what most databases use in practice.
- Drawback: blocking and **deadlocks** (Q9).

**2. Optimistic Concurrency Control (OCC)**
- Assume conflicts are rare. Phases: **read, validate, write**. At commit, check whether anything you read has changed; if yes, **abort and retry**.
- Often implemented with a **version column** (Q35).
- Good for low-contention workloads; bad when contention is high (many retries).

**3. MVCC (Multi-Version Concurrency Control)**
- Each write creates a **new version** of a row, tagged with a transaction ID or timestamp. Readers see a **consistent snapshot** as of their start time.
- **Readers don't block writers, and writers don't block readers.** Writers still conflict with other writers.
- Used by **PostgreSQL, MySQL InnoDB, Oracle**.
- Old versions are cleaned up by **VACUUM** (Postgres) or **purge** (InnoDB undo logs).

**4. Timestamp ordering:** each transaction gets a timestamp, and operations are ordered by it (Q67).

> 🟡 **Interview line:** "Modern databases combine MVCC for reads with locks for writes."

**⚡ TL;DR:** Locks (S/X + 2PL) = pessimistic, serializable but can block/deadlock. OCC = validate at commit, retry on conflict. **MVCC** = multiple row versions; reads never block writes. Most RDBMS = MVCC + row locks for writers.

**🗝️ Key mappings:**
- **S / X locks** → Read / write locks
- **2PL** → Growing then shrinking phase = serializability
- **Strict 2PL** → Hold X-locks until commit
- **OCC** → Read, validate, write; retry
- **MVCC** → Snapshots; readers don't block writers
- **Cleanup** → VACUUM / purge

---

### 🔴 **Q9: What is a deadlock? How is it detected, prevented, and handled in practice?**

**📘 Polished answer:**

A **deadlock** occurs when two or more transactions each hold a lock the other needs, so **none can proceed**.

**Example**
```
T1: lock row A  →  wants row B
T2: lock row B  →  wants row A      ← circular wait: DEADLOCK
```

**Four necessary conditions (Coffman)**
1. **Mutual exclusion:** locks are exclusive
2. **Hold and wait:** a transaction holds locks while waiting for others
3. **No preemption:** locks can't be forcibly taken
4. **Circular wait:** a cycle of waiting transactions

**Detection**
- The DBMS maintains a **wait-for graph** (node = transaction, edge T1 → T2 means "T1 waits for T2"). A **cycle** means deadlock.
- It picks a **victim** (usually the youngest or cheapest to roll back), aborts it, and the others continue. The application receives a deadlock error (e.g. MySQL error 1213, Postgres `40P01`).
- Some systems use **lock timeouts** instead.

**Prevention (timestamp-based)**
- **Wait-Die** (non-preemptive): an older transaction may *wait* for a younger one; a younger requesting a lock held by an older one *dies* (aborts).
- **Wound-Wait** (preemptive): an older transaction *wounds* (aborts) a younger lock-holder; a younger one *waits* for an older one.

**Practical mitigation (what you say in interviews)**
- Access tables and rows in a **consistent order** across the code base.
- Keep transactions **short**, and don't hold them open during user or network I/O.
- Use proper **indexes** so that fewer rows are locked (range scans can lock many rows).
- Lock everything you need up front (`SELECT … FOR UPDATE` in a fixed order).
- Use lower isolation levels where acceptable.
- **Catch deadlock errors and retry** the transaction with backoff.

**Related:** **Starvation** (a transaction waits forever) and **livelock** (transactions keep retrying without progress) are covered in Q66.

**⚡ TL;DR:** Deadlock = circular wait on locks. DBMS **detects** it via a wait-for graph and aborts a victim; it can also be **prevented** with wait-die / wound-wait. In practice: consistent lock order, short transactions, good indexes, retry on failure.

**🗝️ Key mappings:**
- **Deadlock** → Circular wait
- **Wait-for graph** → Detection (cycle = deadlock)
- **Wait-Die / Wound-Wait** → Timestamp-based prevention
- **Victim** → Transaction rolled back
- **Practical fix** → Consistent order + short transactions + retry

---

### 🔴 **Q10: How does a database execute and optimize a query? How do you read EXPLAIN, and what are the top query-optimization techniques?**

**📘 Polished answer:**

**Query processing pipeline**
1. **Parse:** syntax check and build a parse tree.
2. **Analyze / rewrite:** resolve names, expand views, simplify predicates, and rewrite subqueries into joins where possible.
3. **Optimize (cost-based):** the **query optimizer** generates candidate **execution plans** (access paths, join order, join algorithms) and picks the lowest estimated **cost** using **table statistics** (row counts, histograms, distinct counts).
4. **Execute:** the plan runs as a tree of operators (scan, filter, join, sort, aggregate).

**Reading `EXPLAIN` / `EXPLAIN ANALYZE`**
```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 10;
```
Look for:
- **Seq / Full table scan** vs **Index scan / Index-only scan** (a full scan on a big table is a red flag)
- **Estimated vs actual rows** (large gaps mean stale statistics: run `ANALYZE`)
- **Join type** (nested loop / hash / merge)
- **Sorts and temp tables** spilling to disk, `Using filesort`, `Using temporary` (MySQL)
- **Cost and time** at each node

**Top optimization techniques**
1. **Add the right indexes** on filter, join, and sort columns (composite, in the right order; Q31).
2. Write **sargable predicates**: no functions on indexed columns (`WHERE created_at >= '2024-01-01'`, not `YEAR(created_at)=2024`).
3. **Select only the needed columns** (avoid `SELECT *`); enables covering indexes.
4. **Limit result sets** and use **keyset pagination** (Q41).
5. Avoid **N+1 queries**; batch or join instead (Q42).
6. Prefer **`EXISTS`** over `IN` for large correlated checks and watch the `NOT IN` + NULL trap (Q17).
7. Keep **statistics up to date**.
8. **Denormalize / cache / materialize** hot aggregates (Q3, Q23, Q49).
9. **Partition** very large tables (Q19, Q71).
10. Use **prepared statements** so plans can be reused (Q69).

> 🟡 **Method to state in interviews:** *measure → EXPLAIN → identify bottleneck → fix (index/rewrite) → re-measure.* (See Q86 for production debugging.)

**⚡ TL;DR:** Parse → rewrite → **cost-based optimize** → execute. Use **EXPLAIN** to spot full scans, bad estimates, and big sorts. Fix with indexes, sargable predicates, fewer columns, pagination, and fresh statistics.

**🗝️ Key mappings:**
- **Optimizer** → Chooses the cheapest plan using statistics
- **EXPLAIN** → Shows the plan
- **Seq scan on large table** → Likely missing index
- **Estimated ≠ actual rows** → Stale stats (ANALYZE)
- **Sargable** → Can use an index

---

# 🟠 **PART 2: TOP 25 (Q11 – Q25): VERY FREQUENTLY ASKED** *(continuation of Top 10)*

---

### 🟠 **Q11: Explain the CAP theorem, BASE, and PACELC. Where do popular databases fit?**

**📘 Polished answer:**

**CAP theorem:** a distributed data store can guarantee at most **two of three** properties at the same time:
- **C: Consistency (linearizability):** every read sees the most recent write.
- **A: Availability:** every non-failing node answers every request (maybe with stale data).
- **P: Partition tolerance:** the system keeps working despite network splits between nodes.

**The real insight:** network partitions **will** happen in any distributed system, so P is not optional. The real choice is **during a partition**: **CP** (refuse some requests to stay consistent) or **AP** (keep answering, possibly stale).

| Type | Behavior in a partition | Examples |
|---|---|---|
| **CP** | Rejects or blocks some requests to stay consistent | HBase, etcd, ZooKeeper, MongoDB (default config), Spanner |
| **AP** | Always responds, reconciles later (eventual consistency) | Cassandra, DynamoDB (default), Couchbase, Riak |

**BASE** (the NoSQL counterpart to ACID): **B**asically **A**vailable, **S**oft state, **E**ventually consistent.

**PACELC (a more complete model):** *if there is a **P**artition, choose **A** or **C**; **E**lse (normal operation), choose **L**atency or **C**onsistency.* Example: Cassandra is PA/EL; Spanner is PC/EC. It captures the everyday latency-vs-consistency trade-off that CAP ignores.

> 🟡 CAP's "C" ≠ ACID's "C". Also, CAP is about *behavior during partitions*, not a permanent label. Many systems are tunable (e.g. Cassandra quorum settings, Q37).

**⚡ TL;DR:** Under a network partition you choose **consistency (CP)** or **availability (AP)**. BASE = available, soft state, eventual consistency. PACELC adds the latency vs consistency trade-off when there is no partition.

**🗝️ Key mappings:**
- **CP** → Consistent, may reject requests (HBase, etcd)
- **AP** → Available, eventually consistent (Cassandra, DynamoDB)
- **BASE** → Eventual-consistency philosophy
- **PACELC** → Partition: A vs C; Else: Latency vs C

---

### 🟠 **Q12: What is a DBMS and how is it better than a file system? What distinguishes an RDBMS?**

**📘 Polished answer:**

A **DBMS** (Database Management System) is software that **stores, retrieves, manages, and secures** data, and provides an interface (such as SQL) to applications.

**Problems with plain file systems → what a DBMS solves**

| File system problem | DBMS solution |
|---|---|
| Data redundancy and inconsistency | Central schema, normalization, constraints |
| Hard to query (custom code per query) | Declarative query language (SQL) |
| No concurrent access control | Transactions, locking/MVCC |
| No atomicity (crash mid-update corrupts data) | ACID, WAL recovery |
| Weak security | Authentication, authorization, roles |
| Data tied to program format | **Data independence** (Q51) |
| Manual backups | Built-in backup and recovery |

**RDBMS (Relational DBMS):** stores data in **tables (relations)** of rows and columns, with **keys** and relationships between tables, based on the **relational model** (E.F. Codd). It uses SQL and supports ACID, integrity constraints, and joins. Examples: MySQL, PostgreSQL, Oracle, SQL Server.

**DBMS vs RDBMS:** a general DBMS may use other models (hierarchical, network, file-based, e.g. early IMS, XML stores). An RDBMS is specifically relational, enforces integrity, and supports relationships through keys.

**⚡ TL;DR:** A DBMS gives organized, concurrent, secure, recoverable data access that raw files can't. An RDBMS is a DBMS built on the relational model (tables, keys, SQL).

**🗝️ Key mappings:**
- **DBMS** → Manages data + access + security + recovery
- **RDBMS** → Tables, keys, SQL, ACID
- **File system** → Redundancy, no concurrency control
- **Codd** → Father of the relational model

---

### 🟠 **Q13: What are DDL, DML, DCL, TCL, and DQL? Differentiate DELETE, TRUNCATE, and DROP.**

**📘 Polished answer:**

| Category | Purpose | Commands |
|---|---|---|
| **DDL** (Definition) | Define or alter structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| **DML** (Manipulation) | Modify data | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| **DQL** (Query) | Read data | `SELECT` |
| **DCL** (Control) | Permissions | `GRANT`, `REVOKE` |
| **TCL** (Transaction) | Control transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

**DELETE vs TRUNCATE vs DROP**

| Feature | **DELETE** | **TRUNCATE** | **DROP** |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Selected rows (`WHERE`) or all rows | **All** rows | Entire table (structure + data + indexes) |
| `WHERE` allowed | ✅ | ❌ | ❌ |
| Rollback | ✅ (logged per row) | Depends: ✅ in PostgreSQL/SQL Server; ❌ in MySQL/Oracle (implicit commit) | Usually ❌ (✅ in Postgres inside a transaction) |
| Triggers fire | ✅ | ❌ | ❌ |
| Identity/auto-increment reset | ❌ | ✅ | n/a |
| Speed | Slowest (row-by-row logging) | Fast (deallocates pages) | Fast |
| Table structure kept | ✅ | ✅ | ❌ |

```sql
DELETE FROM logs WHERE created_at < '2024-01-01';
TRUNCATE TABLE temp_staging;
DROP TABLE old_backup;
```

**⚡ TL;DR:** DELETE removes chosen rows (logged, fires triggers); TRUNCATE empties the table fast and resets identity; DROP removes the table itself.

**🗝️ Key mappings:**
- **DDL** → Structure (CREATE/ALTER/DROP/TRUNCATE)
- **DML** → Data (INSERT/UPDATE/DELETE)
- **DCL** → Permissions (GRANT/REVOKE)
- **TCL** → COMMIT/ROLLBACK/SAVEPOINT
- **TRUNCATE** → Fast, all rows, resets identity

---

### 🟠 **Q14: WHERE vs HAVING, and what is the logical order of execution of a SQL query?**

**📘 Polished answer:**

- **`WHERE`** filters **individual rows before grouping**. It cannot use aggregate functions.
- **`HAVING`** filters **groups after `GROUP BY`**. It can use aggregates.

```sql
SELECT dept_id, AVG(salary) AS avg_sal
FROM employees
WHERE status = 'ACTIVE'          -- row filter (before grouping)
GROUP BY dept_id
HAVING AVG(salary) > 50000       -- group filter (after grouping)
ORDER BY avg_sal DESC
LIMIT 5;
```

**Logical processing order** (not the written order):
1. `FROM` / `JOIN` (and `ON`)
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT` (compute expressions and aliases, window functions)
6. `DISTINCT`
7. `ORDER BY`
8. `LIMIT / OFFSET / TOP`

**Consequences interviewers love**
- You **can't use a `SELECT` alias in `WHERE`** (the alias doesn't exist yet), but you **can in `ORDER BY`**.
- Filter with `WHERE` whenever possible (it reduces rows before the expensive grouping); use `HAVING` only for aggregate conditions.
- Window functions run after `HAVING`, so they can't be used in `WHERE` (wrap in a subquery or CTE).

**⚡ TL;DR:** `WHERE` = rows before grouping; `HAVING` = groups after aggregation. Order: FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.

**🗝️ Key mappings:**
- **WHERE** → Row filter, no aggregates
- **HAVING** → Group filter, with aggregates
- **Alias in WHERE** → ❌ not allowed
- **Alias in ORDER BY** → ✅ allowed

---

### 🟠 **Q15: Write a query to find the Nth highest salary (and the second highest).**

**📘 Polished answer:**

Assume `employees(id, name, salary)`.

**Approach 1: `DENSE_RANK()` (best, handles ties and any N)**
```sql
SELECT DISTINCT salary
FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
) t
WHERE rnk = :N;
```

**Approach 2: `LIMIT/OFFSET` over distinct salaries**
```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET :N_minus_1;   -- N=2 → OFFSET 1
```

**Approach 3: second highest with a subquery (portable)**
```sql
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Approach 4: correlated subquery (classic, slow, O(n²))**
```sql
SELECT DISTINCT e1.salary FROM employees e1
WHERE :N - 1 = (SELECT COUNT(DISTINCT e2.salary)
                FROM employees e2 WHERE e2.salary > e1.salary);
```

**Edge cases to mention**
- **Ties:** use `DENSE_RANK` or `DISTINCT` (not `ROW_NUMBER`) so that "Nth highest *value*" is correct.
- **Fewer than N distinct salaries:** these queries return **no row**; wrap with `SELECT (...)` to return `NULL` if the problem needs it.
- **NULL salaries:** ordering puts NULLs first or last depending on the DB. Filter `WHERE salary IS NOT NULL`.
- **Per-department Nth:** add `PARTITION BY dept_id` to the window.

**⚡ TL;DR:** Use `DENSE_RANK() OVER (ORDER BY salary DESC)` and pick rank = N. Alternatives are `DISTINCT … LIMIT 1 OFFSET N-1` or a nested `MAX` subquery. Mind ties and NULLs.

**🗝️ Key mappings:**
- **DENSE_RANK** → Handles ties, no gaps
- **LIMIT/OFFSET** → Simple, needs DISTINCT
- **PARTITION BY** → Nth per group
- **Edge cases** → Ties, NULLs, N > count

---

### 🟠 **Q16: How do you find and delete duplicate rows in a table?**

**📘 Polished answer:**

**Find duplicates**
```sql
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

**Delete duplicates, keep one (modern: `ROW_NUMBER`)**
```sql
WITH ranked AS (
  SELECT id,
         ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
  FROM users
)
DELETE FROM users
WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
```
(In MySQL, wrap the subquery in a derived table, or use the join form below.)

**Self-join version (MySQL-friendly): keeps the smallest id**
```sql
DELETE u1 FROM users u1
JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id;
```

**Aggregate version: keep `MIN(id)`**
```sql
DELETE FROM users
WHERE id NOT IN (SELECT MIN(id) FROM users GROUP BY email);
```

**Prevention (the real answer):** add a **`UNIQUE` constraint** or unique index so duplicates can't be inserted, and use **`INSERT … ON CONFLICT / ON DUPLICATE KEY / MERGE`** (Q48). For tables without a unique id, use physical row IDs (`ctid` in Postgres, `ROWID` in Oracle), or copy distinct rows into a new table and swap.

> 🟡 Always **test the `SELECT` first** and run the delete inside a **transaction**.

**⚡ TL;DR:** Find with `GROUP BY … HAVING COUNT(*) > 1`. Delete extras using `ROW_NUMBER() OVER (PARTITION BY key)` and remove `rn > 1`. Prevent with a UNIQUE constraint.

**🗝️ Key mappings:**
- **Detect** → GROUP BY + HAVING COUNT > 1
- **Remove** → ROW_NUMBER or MIN(id) pattern
- **Prevent** → UNIQUE constraint

---

### 🟠 **Q17: Subquery vs correlated subquery vs JOIN. IN vs EXISTS. Why is NOT IN dangerous with NULLs?**

**📘 Polished answer:**

- **Subquery (non-correlated):** an independent inner query, evaluated **once**, whose result feeds the outer query.
- **Correlated subquery:** references the outer query's columns, so it is **conceptually re-evaluated per outer row** (the optimizer often rewrites it to a semi-join).
- **JOIN:** combines tables directly. Usually the most optimizer-friendly, and necessary when you need columns from both tables.

```sql
-- Non-correlated
SELECT name FROM employees
WHERE dept_id IN (SELECT id FROM departments WHERE city = 'Pune');

-- Correlated: employees earning above their department average
SELECT e.name FROM employees e
WHERE e.salary > (SELECT AVG(salary) FROM employees WHERE dept_id = e.dept_id);
```

**IN vs EXISTS**
- `IN` compares a value against a **list/set**. `EXISTS` checks **whether any row exists**, and short-circuits on the first match.
- Rule of thumb: `EXISTS` is often better when the subquery is large and correlated. `IN` is fine for small, static lists. Modern optimizers often produce the same plan.

**The NOT IN + NULL trap**
```sql
-- If the subquery returns even one NULL, this returns ZERO rows!
SELECT * FROM a WHERE id NOT IN (SELECT a_id FROM b);   -- ❌ dangerous

-- Safe alternatives
SELECT * FROM a WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id);
SELECT a.* FROM a LEFT JOIN b ON b.a_id = a.id WHERE b.a_id IS NULL;
```
Reason: `x NOT IN (1, NULL)` evaluates to `UNKNOWN` (three-valued logic, Q44), so no row passes the filter.

**⚡ TL;DR:** Correlated subqueries depend on the outer row; EXISTS short-circuits; **never use `NOT IN` on a nullable subquery. Use `NOT EXISTS` or an anti-join.**

**🗝️ Key mappings:**
- **Correlated subquery** → Refers to the outer row
- **EXISTS** → Existence test, short-circuits
- **NOT IN + NULL** → Returns nothing (UNKNOWN)
- **Anti-join** → `LEFT JOIN … IS NULL` / `NOT EXISTS`

---

### 🟠 **Q18: What are window functions? Explain ROW_NUMBER, RANK, DENSE_RANK, LAG/LEAD, and running totals.**

**📘 Polished answer:**

**Window functions** compute a value **across a set of related rows (the "window") without collapsing rows**, unlike `GROUP BY`.

**Syntax**
```sql
function() OVER (
  PARTITION BY col      -- split into groups (optional)
  ORDER BY col          -- order within the group
  ROWS BETWEEN … AND …  -- frame (optional)
)
```

**Ranking functions** (salaries 100, 100, 90):

| Function | Output | Behavior |
|---|---|---|
| `ROW_NUMBER()` | 1, 2, 3 | Unique sequence; arbitrary among ties |
| `RANK()` | 1, 1, 3 | Ties share a rank; **gaps** after |
| `DENSE_RANK()` | 1, 1, 2 | Ties share a rank; **no gaps** |
| `NTILE(n)` | buckets | Splits into n groups |

**Value functions**
- `LAG(col, n)` / `LEAD(col, n)`: previous or next row's value (e.g. day-over-day change).
- `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`.

**Aggregates as windows**
```sql
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
       amount - LAG(amount) OVER (ORDER BY order_date) AS delta
FROM sales;
```

**Top-N per group (very common)**
```sql
SELECT * FROM (
  SELECT e.*, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
  FROM employees e
) t WHERE rn <= 3;
```

**⚡ TL;DR:** Window functions calculate over a partition while keeping every row. `ROW_NUMBER` = unique, `RANK` = gaps, `DENSE_RANK` = no gaps; `LAG/LEAD` = neighbor rows; `SUM() OVER` = running totals.

**🗝️ Key mappings:**
- **PARTITION BY** → Group inside the window
- **ORDER BY (window)** → Ordering for rank/running calc
- **RANK vs DENSE_RANK** → Gaps vs no gaps
- **LAG/LEAD** → Previous / next row
- **Top-N per group** → ROW_NUMBER + filter

---

### 🟠 **Q19: What is the difference between partitioning, sharding, and replication? How do you choose a shard key?**

**📘 Polished answer:**

| Concept | What it does | Goal |
|---|---|---|
| **Partitioning** | Splits a **single table** into parts (usually inside one DB server) | Manageability, query pruning, faster maintenance |
| **Sharding** | Splits data **across multiple servers/nodes** (a *horizontal* partitioning across machines) | **Write and storage scalability** |
| **Replication** | Keeps **copies** of the same data on multiple nodes | **Availability, read scalability, fault tolerance** |

**Partitioning types:** **horizontal** (rows split by range, list, or hash; e.g. orders by month) and **vertical** (columns split; e.g. move big BLOBs to another table). *Partition pruning* lets the optimizer skip irrelevant partitions.

**Sharding strategies**
- **Range-based:** `user_id 1–1M → shard 1`. Simple, good for range scans, but prone to **hotspots**.
- **Hash-based:** `hash(user_id) % N`. Even distribution, but resharding is painful (fix: **consistent hashing**, Q39).
- **Directory/lookup-based:** a lookup service maps key → shard. Flexible but adds a dependency.
- **Geo-based:** by region, for latency and data residency.

**Choosing a shard key**
- **High cardinality and even distribution** (avoid hotspots and skew).
- **Matches the most common query pattern** (so queries hit **one shard**).
- **Stable** (rarely changes), and avoids monotonically increasing keys (timestamp, auto-increment) on range sharding.

**Costs of sharding:** cross-shard **joins**, cross-shard **transactions** (need 2PC/Saga, Q36), **rebalancing**, operational complexity, and global unique constraints.

> 🟡 Best practice: **scale up, add read replicas and caching first; shard only when needed.**

**⚡ TL;DR:** Partitioning = split a table (usually one server); sharding = split data across servers for write scale; replication = copy data for availability and read scale. Choose a shard key with high cardinality that matches query patterns.

**🗝️ Key mappings:**
- **Partitioning** → Split within a DB
- **Sharding** → Split across nodes (scale writes)
- **Replication** → Copies (scale reads, HA)
- **Hotspot** → Skewed shard key
- **Cross-shard joins/txns** → Main pain point

---

### 🟠 **Q20: Explain database replication: leader-follower, multi-leader, leaderless; sync vs async; and the problems caused by replication lag.**

**📘 Polished answer:**

**Replication** maintains copies of data on multiple nodes for **high availability, read scaling, and geographic latency**.

**Topologies**
- **Leader–Follower (primary–replica):** all writes go to the **leader**, which streams changes to **followers** that serve reads. Simple and common (MySQL, PostgreSQL).
- **Multi-leader:** multiple nodes accept writes (multi-region). Needs **conflict resolution** (last-write-wins, CRDTs, custom merge).
- **Leaderless:** any node accepts reads and writes; correctness via **quorums** (R + W > N), **read repair**, and **hinted handoff** (Dynamo, Cassandra).

**Synchronous vs Asynchronous**
- **Synchronous:** the leader waits for the follower's ack before confirming the commit. Strong durability, but higher latency and an availability risk.
- **Asynchronous:** the leader commits without waiting. Fast, but a leader crash can **lose recent writes**.
- **Semi-synchronous:** wait for at least one follower (a common compromise).

**Replication lag problems and fixes**
- **Read-your-writes violation:** a user writes, then reads from a stale replica and doesn't see their own change. *Fix:* read from the leader for recent writers, or use session tokens / LSN-based routing.
- **Monotonic reads violation:** reads bounce between replicas of different freshness, so data goes "back in time". *Fix:* pin a user to one replica.
- **Consistent prefix reads:** causally related writes appear out of order. *Fix:* keep related writes in the same partition.

**Failover:** promote a follower when the leader fails. Risks: lost writes, **split brain** (two leaders), and stale reads (Q78). Log formats (statement, row, WAL) are in Q77.

**⚡ TL;DR:** Leader–follower is the standard. Sync = safe but slow, async = fast but can lose data. Replication lag causes stale reads; fix with read-your-writes routing, pinning, or quorums.

**🗝️ Key mappings:**
- **Leader-follower** → Writes to the leader, reads from replicas
- **Multi-leader** → Needs conflict resolution
- **Leaderless** → Quorum R + W > N
- **Async risk** → Data loss on failover
- **Lag fix** → Read-your-writes routing

---

### 🟠 **Q21: How does a DBMS guarantee durability and recover from crashes? Explain Write-Ahead Logging (WAL) and checkpoints.**

**📘 Polished answer:**

**The problem:** writing every change directly to data pages on disk is slow (random I/O), and a crash mid-write leaves data inconsistent.

**Write-Ahead Logging (WAL) rule:** *a change must be written to the **log** (sequential, append-only) and flushed to disk **before** the corresponding data page is written, and before the transaction is acknowledged as committed.*

**How it works**
1. Transaction modifies pages in the **buffer pool (memory)**.
2. A **log record** (with an LSN: Log Sequence Number) describing the change is appended to the WAL.
3. At `COMMIT`, the WAL is **flushed (`fsync`)**. The commit is now durable even though data pages are still dirty in memory.
4. Dirty pages are written to disk lazily (background writer / **checkpoints**).

**Why this is fast:** sequential log writes are cheap, and **group commit** batches many transactions into one fsync.

**Checkpoint:** periodically, the DBMS flushes dirty pages and records a checkpoint in the log. After a crash, recovery starts from the **last checkpoint** instead of the beginning of the log.

**Crash recovery (ARIES-style, 3 phases)**
1. **Analysis:** find which transactions were active and which pages were dirty.
2. **Redo:** replay logged changes to restore the exact pre-crash state ("repeat history"), which guarantees **durability** of committed transactions.
3. **Undo:** roll back transactions that had not committed, which guarantees **atomicity**.

Deeper internals (steal/no-force, CLRs) are in Q62. WAL is also the basis for **replication** (shipping the log) and **point-in-time recovery** (Q50).

**⚡ TL;DR:** WAL = log the change first, flush the log at commit, write data pages later. After a crash: **redo** committed work, **undo** uncommitted work, starting from the last checkpoint.

**🗝️ Key mappings:**
- **WAL** → Log before data (durability)
- **fsync at commit** → Commit is durable
- **Checkpoint** → Limits recovery time
- **Redo / Undo** → Durability / Atomicity
- **ARIES** → Analysis → Redo → Undo

---

### 🟠 **Q22: What are SQL constraints? Explain PRIMARY KEY, FOREIGN KEY (with referential actions), UNIQUE, CHECK, NOT NULL, and DEFAULT.**

**📘 Polished answer:**

**Constraints** are rules enforced by the DBMS to maintain **data integrity** at the lowest level, regardless of which application writes the data.

| Constraint | Enforces |
|---|---|
| `NOT NULL` | Column must have a value |
| `UNIQUE` | No duplicate values (NULL handling is DB-specific) |
| `PRIMARY KEY` | UNIQUE + NOT NULL, row identity |
| `FOREIGN KEY` | Value must exist in the referenced table (**referential integrity**) |
| `CHECK` | Boolean condition on values (e.g. `price > 0`) |
| `DEFAULT` | Value used when none is supplied |

**Referential actions on FK**
- `CASCADE`: propagate the delete/update to child rows
- `SET NULL` / `SET DEFAULT`: set the child column
- `RESTRICT` / `NO ACTION`: block the operation if children exist

```sql
CREATE TABLE order_items (
  id          BIGINT PRIMARY KEY,
  order_id    BIGINT NOT NULL,
  product_id  BIGINT NOT NULL,
  qty         INT NOT NULL CHECK (qty > 0),
  status      VARCHAR(10) DEFAULT 'NEW',
  UNIQUE (order_id, product_id),
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE
);
```

**Types of integrity:** **entity** (PK, no NULL), **referential** (FK), **domain** (types, CHECK), **user-defined** (business rules via triggers/application).

**Practical notes:** FKs add write overhead and can complicate sharding, so some large systems enforce relationships in the application. Always **index FK columns** to avoid slow joins and lock-heavy deletes.

**⚡ TL;DR:** Constraints let the database itself reject bad data: NOT NULL, UNIQUE, PK, FK (with CASCADE/SET NULL/RESTRICT), CHECK, DEFAULT.

**🗝️ Key mappings:**
- **PK** → Unique + NOT NULL
- **FK** → Referential integrity
- **CASCADE / SET NULL / RESTRICT** → What happens to child rows
- **CHECK** → Domain rule
- **Index FKs** → Faster joins and deletes

---

### 🟠 **Q23: What is a view? What is a materialized view? When would you use each?**

**📘 Polished answer:**

**View:** a **saved SELECT query** presented as a virtual table. It stores **no data**; the query runs each time you read it.

```sql
CREATE VIEW active_customers AS
SELECT id, name, email FROM customers WHERE status = 'ACTIVE';
```

**Uses:** **simplify complex queries**, provide **security** (expose only certain columns or rows), offer **abstraction** (the underlying schema can change), and keep backward compatibility.

**Updatable views:** simple views (single table, no aggregates/DISTINCT/GROUP BY) can often be updated through the view; `WITH CHECK OPTION` ensures changes still satisfy the view's filter.

**Materialized view:** **stores the query result physically**. Reads are fast, but data can be **stale** until refreshed.
```sql
CREATE MATERIALIZED VIEW daily_sales AS
SELECT date(created_at) d, SUM(amount) total FROM orders GROUP BY 1;
REFRESH MATERIALIZED VIEW daily_sales;   -- PostgreSQL
```
Refresh modes: **on demand**, **scheduled**, or **incremental / on commit** (Oracle, some others). MySQL has no native materialized views (emulate with tables + jobs).

| | View | Materialized view |
|---|---|---|
| Storage | None | Stores data |
| Freshness | Always current | Stale until refresh |
| Speed | Same as underlying query | Fast reads |
| Indexable | Via base tables | ✅ can have its own indexes |

**⚡ TL;DR:** A view is a virtual, always-fresh saved query (simplicity and security). A materialized view is a stored, precomputed result (fast but needs refresh).

**🗝️ Key mappings:**
- **View** → Virtual table, no storage
- **Materialized view** → Stored result, refresh needed
- **WITH CHECK OPTION** → Keeps updates within the view filter
- **Use case (MV)** → Dashboards and heavy aggregations

---

### 🟠 **Q24: What are stored procedures, functions, and triggers? What are the differences, pros, and cons?**

**📘 Polished answer:**

**Stored procedure:** named, precompiled SQL/procedural code stored in the DB; invoked with `CALL`/`EXEC`. Can take IN/OUT parameters, run multiple statements and transactions, and may return multiple result sets.

**Function (UDF):** returns a value (scalar or table) and is **usable inside SQL expressions** (`SELECT f(col)`). Usually restricted from modifying data.

**Trigger:** code that fires **automatically** on `INSERT / UPDATE / DELETE`.
- **Timing:** `BEFORE` (validate/modify the incoming row), `AFTER` (audit, cascade), `INSTEAD OF` (on views).
- **Level:** row-level vs statement-level.

```sql
CREATE TRIGGER trg_audit AFTER UPDATE ON accounts
FOR EACH ROW
INSERT INTO audit_log(account_id, old_bal, new_bal, changed_at)
VALUES (OLD.id, OLD.balance, NEW.balance, NOW());
```

| | Procedure | Function | Trigger |
|---|---|---|---|
| Invoked | Explicit `CALL` | In a SQL expression | Automatically on events |
| Returns | Optional / OUT params | Must return a value | Nothing |
| Use in `SELECT` | ❌ | ✅ | ❌ |
| Transaction control | ✅ (often) | ❌ (often) | ❌ |

**Pros:** less network round-trips, centralized logic, security (grant EXECUTE only), reuse, precompiled plans.
**Cons:** harder to version, test, and debug; **vendor lock-in**; logic hidden from app code; triggers cause hidden side-effects and performance surprises; hard to scale horizontally.

**⚡ TL;DR:** Procedures = callable routines with side effects; functions = value-returning, usable in queries; triggers = automatic event-driven code. Powerful but easy to overuse.

**🗝️ Key mappings:**
- **Procedure** → `CALL`, can modify data
- **Function** → Returns a value, used in SQL
- **Trigger** → Auto-fires on DML (BEFORE/AFTER)
- **Risk** → Hidden logic, vendor lock-in

---

### 🟠 **Q25: Explain the ER model: entities, attributes, relationships, cardinality, and how to convert an ER diagram to relational tables.**

**📘 Polished answer:**

**ER (Entity–Relationship) model** is a conceptual design tool for describing data before building tables.

**Components**
- **Entity:** a real-world object (Student, Course). **Strong entity** has its own key. **Weak entity** depends on an owner (Q54).
- **Attribute:** property of an entity. Types: **simple/composite** (name → first + last), **single/multi-valued** (phone numbers), **derived** (age from DOB), **key attribute**.
- **Relationship:** association between entities (Student *enrolls in* Course).
- **Cardinality:** **1:1**, **1:N**, **M:N**.
- **Participation:** **total** (every entity must participate) vs **partial**.

**ER → Relational mapping rules**
1. **Strong entity** → a table; the key attribute becomes the PK.
2. **Composite attribute** → flatten into columns.
3. **Multi-valued attribute** → a separate table with an FK to the entity.
4. **1:1 relationship** → put an FK (UNIQUE) on either side (preferably the side with total participation), or merge the tables.
5. **1:N relationship** → put the **FK on the "N" side**.
6. **M:N relationship** → a **junction (associative) table** with FKs to both, whose composite PK is `(a_id, b_id)`; relationship attributes (e.g. `grade`) go here.
7. **Weak entity** → a table with PK = (owner's PK + partial key), FK to the owner.
8. **Specialization (ISA)** → table per class, a single table, or table per concrete class (Q54).

```sql
CREATE TABLE enrollment (
  student_id BIGINT REFERENCES student(id),
  course_id  BIGINT REFERENCES course(id),
  grade      CHAR(2),
  PRIMARY KEY (student_id, course_id)
);
```

**⚡ TL;DR:** ER = entities + attributes + relationships with cardinality. Map: entity → table; 1:N → FK on the many side; M:N → junction table; multi-valued attribute → separate table.

**🗝️ Key mappings:**
- **1:N** → FK on the N side
- **M:N** → Junction table
- **Multi-valued attribute** → Separate table
- **Weak entity** → PK includes the owner's key
- **Derived attribute** → Usually not stored

---

# 🟡 **PART 3: TOP 50 (Q26 – Q50): FREQUENTLY ASKED** *(continuation of Top 25)*

---

### 🟡 **Q26: UNION vs UNION ALL, and what are INTERSECT and EXCEPT?**

**📘 Polished answer:**

**Set operators** combine the results of two `SELECT`s. Both queries must return the **same number of columns with compatible types**.

| Operator | Result | Duplicates |
|---|---|---|
| `UNION` | Rows in A **or** B | **Removed** (needs sort/hash, slower) |
| `UNION ALL` | Rows in A **or** B | **Kept** (faster) |
| `INTERSECT` | Rows in **both** | Removed |
| `EXCEPT` / `MINUS` (Oracle) | Rows in A **not** in B | Removed |

```sql
SELECT email FROM customers
UNION ALL
SELECT email FROM newsletter_subscribers;
```

**Notes:** prefer `UNION ALL` when duplicates are impossible or acceptable, because it avoids a costly dedup step. `ORDER BY` applies once, at the end. MySQL added `INTERSECT/EXCEPT` only in recent versions (8.0.31+). They can be emulated with `JOIN` / `NOT EXISTS`.

**⚡ TL;DR:** `UNION` dedups (slower), `UNION ALL` doesn't (faster). `INTERSECT` = common rows, `EXCEPT` = A minus B.

**🗝️ Key mappings:**
- **UNION** → Combine + dedup
- **UNION ALL** → Combine, keep duplicates (fast)
- **INTERSECT** → Common rows
- **EXCEPT/MINUS** → Difference

---

### 🟡 **Q27: What are functional dependencies? Explain Armstrong's axioms, attribute closure, and how to find candidate keys.**

**📘 Polished answer:**

A **functional dependency (FD)** `X → Y` means: if two rows agree on X, they **must** agree on Y. (X *determines* Y.)

**Armstrong's axioms (sound and complete)**
1. **Reflexivity:** if Y ⊆ X then X → Y
2. **Augmentation:** if X → Y then XZ → YZ
3. **Transitivity:** if X → Y and Y → Z then X → Z

**Derived rules:** **Union** (X→Y, X→Z ⟹ X→YZ), **Decomposition** (X→YZ ⟹ X→Y and X→Z), **Pseudo-transitivity** (X→Y, WY→Z ⟹ WX→Z).

**Attribute closure (X+):** the set of all attributes determined by X. Algorithm: start with X, repeatedly add the right side of any FD whose left side is already in the set, until nothing changes.

**Finding candidate keys: worked example**

`R(A, B, C, D, E)` with `A → B`, `B → C`, `CD → E`
1. Attributes that **never appear on any right side** (A, D) must be in **every** key.
2. Compute **(AD)+**: start {A, D}, A → B adds B, B → C adds C, CD → E adds E, giving {A, B, C, D, E}. **All attributes.**
3. AD is minimal (A+ = {A,B,C}, D+ = {D}), so **AD is the only candidate key**.

**Uses of closure:** test whether X is a super key (X+ = all attributes), check whether an FD is implied by a set, compute a **minimal (canonical) cover**, and test normal forms (Q3, Q28).

**Types of FD:** trivial (Y ⊆ X), non-trivial, full vs partial dependency (on part of a composite key), transitive.

**⚡ TL;DR:** FD X → Y: X determines Y. Use Armstrong's axioms and **attribute closure** to find keys. If X+ contains all attributes and X is minimal, it's a candidate key.

**🗝️ Key mappings:**
- **FD** → X determines Y
- **Closure (X+)** → All attributes derivable from X
- **Candidate key** → Minimal X with X+ = all attributes
- **Attribute never on a right side** → Must be in every key
- **Canonical cover** → Minimal equivalent FD set

---

### 🟡 **Q28: What is lossless-join and dependency-preserving decomposition? Compare 3NF and BCNF.**

**📘 Polished answer:**

**Decomposition** splits a relation R into smaller relations R1, R2, … to remove anomalies. A good decomposition must satisfy:

**1. Lossless join:** joining the pieces gives back **exactly** the original rows (no spurious tuples).
- Test for a binary decomposition: **R1 ∩ R2 → R1 or R1 ∩ R2 → R2**. The common attributes must be a key of at least one piece.

**2. Dependency preservation:** every original FD can be checked **within a single decomposed table**, without joining.

**3NF vs BCNF**

| | **3NF** | **BCNF** |
|---|---|---|
| Condition | For X → A: X is a super key **or** A is a prime attribute (part of some candidate key) | For X → A: X must be a super key |
| Lossless decomposition | Always achievable | Always achievable |
| Dependency preserving | **Always achievable** | **Not always** |
| Redundancy | Slightly more possible | Minimal |

**Classic example:** `R(Student, Course, Instructor)` with `{Student, Course} → Instructor` and `Instructor → Course`. Candidate keys: `{Student, Course}` and `{Student, Instructor}`.
- `Instructor → Course` violates BCNF (Instructor is not a super key) but satisfies 3NF (Course is prime).
- BCNF decomposition: `(Instructor, Course)` and `(Student, Instructor)`. The FD `{Student, Course} → Instructor` can no longer be checked in a single table, so **dependency is lost**.

**Practical guidance:** aim for **3NF** (lossless and dependency-preserving); go to **BCNF** when you can without losing dependencies.

**⚡ TL;DR:** A good decomposition is **lossless** (common attributes form a key of one part) and ideally **dependency-preserving**. 3NF always achieves both; BCNF always achieves lossless but may lose dependencies.

**🗝️ Key mappings:**
- **Lossless test** → R1 ∩ R2 is a key of R1 or R2
- **Dependency preservation** → FDs checkable per table
- **3NF** → Lossless + preserving always possible
- **BCNF** → Stricter, may lose dependencies

---

### 🟡 **Q29: What are schedules? Explain serial vs serializable, conflict serializability (precedence graph), and recoverable/cascadeless/strict schedules.**

**📘 Polished answer:**

A **schedule** is the interleaved order in which operations of concurrent transactions execute.

- **Serial schedule:** transactions run one after another (always correct, no concurrency).
- **Serializable schedule:** an interleaved schedule whose outcome **equals some serial schedule**.

**Conflicting operations:** two operations from different transactions on the **same item**, where **at least one is a write**: R–W, W–R, W–W.

**Conflict serializability (test with a precedence graph)**
1. Create a node per transaction.
2. Add an edge Ti → Tj if an operation of Ti **conflicts with and precedes** an operation of Tj.
3. **Acyclic graph ⟹ conflict serializable** (a topological order gives an equivalent serial order). A **cycle ⟹ not** conflict serializable.

**View serializability:** a weaker, more general notion (same initial reads, same read-from relationships, same final writes). Every conflict-serializable schedule is view-serializable, but not vice versa. Testing it is NP-complete.

**Recoverability (about commit order and aborts)**
- **Recoverable:** if Tj reads data written by Ti, then Ti commits **before** Tj commits.
- **Cascadeless (ACA):** transactions read only **committed** data, so there are no cascading aborts.
- **Strict:** no read *or write* of a value until the writer commits or aborts. This is the easiest to recover and is what strict 2PL produces.

Hierarchy: **Strict ⊂ Cascadeless ⊂ Recoverable** (all schedules).

**⚡ TL;DR:** A schedule is serializable if equivalent to a serial one; test conflict serializability by checking the **precedence graph for cycles**. Recoverable ⊃ cascadeless ⊃ strict describe safe abort and commit behavior.

**🗝️ Key mappings:**
- **Conflict** → Same item, different transactions, ≥1 write
- **Precedence graph acyclic** → Conflict serializable
- **Recoverable** → Commit order respects reads-from
- **Cascadeless** → Read only committed data
- **Strict 2PL** → Produces strict schedules

---

### 🟡 **Q30: How would you approach designing a database schema for a real system (e.g., e-commerce)?**

**📘 Polished answer:**

**A repeatable approach**
1. **Clarify requirements:** entities, key use cases, scale, read/write ratio, consistency needs.
2. **Identify entities and relationships** (ER model, Q25) and cardinalities.
3. **Define primary keys** (surrogate vs natural, Q56) and **foreign keys**.
4. **Normalize to ~3NF** (Q3) for correctness.
5. **List the top queries / access patterns** and design **indexes** around them (Q2, Q31).
6. **Denormalize selectively** (counters, snapshots such as price at purchase time).
7. Add **constraints**, timestamps (`created_at`, `updated_at`), soft-delete or audit needs (Q75).
8. Plan for **growth:** partitioning, sharding keys, archiving (Q19, Q71), and **migrations** (Q72).

**E-commerce example (core tables)**
```sql
users(id PK, email UNIQUE, name, created_at)
addresses(id PK, user_id FK, line1, city, pin, is_default)
products(id PK, sku UNIQUE, name, description, price_cents, stock)
categories(id PK, parent_id FK NULL, name)          -- hierarchy (Q74)
product_categories(product_id FK, category_id FK, PRIMARY KEY (product_id, category_id))  -- M:N
orders(id PK, user_id FK, status, total_cents, placed_at, shipping_address_snapshot JSON)
order_items(id PK, order_id FK, product_id FK, qty, unit_price_cents)  -- price snapshot!
payments(id PK, order_id FK, provider_txn_id UNIQUE, status, amount_cents)
```

**Design decisions worth saying out loud**
- Store **`unit_price_cents` on `order_items`**: historical orders must not change when the product price changes.
- Store **money as integers or DECIMAL**, never FLOAT (Q73).
- **Index** `orders(user_id, placed_at DESC)` for "my orders".
- Use **`UNIQUE(provider_txn_id)`** for payment idempotency (Q48).
- Protect stock with an **atomic conditional update** (Q47).

**⚡ TL;DR:** Requirements → entities and relationships → keys → normalize → design indexes for the top queries → selectively denormalize and snapshot → constraints, audit, and growth plan.

**🗝️ Key mappings:**
- **M:N** → Junction table
- **Historical price** → Snapshot in order_items
- **Money** → Integer cents / DECIMAL
- **Access patterns** → Drive index design
- **Payments** → Unique transaction ID for idempotency

---

### 🟡 **Q31: Indexing in practice: covering indexes, sargability, selectivity, composite column order, and when indexes hurt.**

**📘 Polished answer:**

**Selectivity (cardinality):** an index is most effective when a predicate filters out **most** rows. A boolean or `status` column with 3 values is a poor lone index, whereas `email` is excellent. If a query returns more than ~10–20% of the table, a full scan may be cheaper than index lookups.

**Sargable (Search-ARGument-able) predicates:** the DB can use an index only if the indexed column is **not wrapped**:

| ❌ Non-sargable | ✅ Sargable |
|---|---|
| `WHERE YEAR(created_at) = 2024` | `WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'` |
| `WHERE LOWER(email) = 'a@b.com'` | store normalized, or create a **functional index** |
| `WHERE name LIKE '%son'` | `WHERE name LIKE 'son%'` |
| `WHERE price + 10 > 100` | `WHERE price > 90` |
| `WHERE varchar_col = 123` (implicit cast) | `WHERE varchar_col = '123'` |

**Composite index design:** order columns as **equality columns → range column → ORDER BY column**. Example: `WHERE tenant_id = ? AND status = ? AND created_at > ? ORDER BY created_at` → index `(tenant_id, status, created_at)`. Columns after a range predicate can't be used for further seeking.

**Covering index (index-only scan):** if the index contains **all** columns the query needs, the DB never touches the table. Add columns with `INCLUDE (...)` (Postgres/SQL Server) or as trailing keys.

**When indexes hurt**
- **Write-heavy tables:** each insert/update/delete maintains every index.
- **Too many or redundant indexes** (e.g. both `(a)` and `(a, b)`): wasted space and slower writes.
- **Low-selectivity columns**; **tiny tables** (full scan is cheaper).
- **Large keys** (long strings) cause deeper trees; use prefix or hashed indexes.

**Finding problems:** use `EXPLAIN`, slow query logs, and index-usage stats (`pg_stat_user_indexes`, `sys.schema_unused_indexes`).

**⚡ TL;DR:** Index high-selectivity columns, keep predicates sargable, order composite columns equality → range → sort, use covering indexes to skip table lookups, and don't over-index write-heavy tables.

**🗝️ Key mappings:**
- **Sargable** → No function on the indexed column
- **Composite order** → Equality, then range, then sort
- **Covering index** → Index-only scan
- **Low selectivity** → Index often ignored
- **Cost** → Write amplification

---

### 🟡 **Q32: Compare B-Tree, B+ Tree, Hash index, and LSM-Tree. When do you use which?**

**📘 Polished answer:**

| Structure | How it works | Strengths | Weaknesses | Used in |
|---|---|---|---|---|
| **B-Tree** | Balanced tree; keys and data in all nodes | Good point and range queries | Less fan-out than B+ | Some file systems/indexes |
| **B+ Tree** | Data only in leaves; leaves linked | **Range scans, ordering**, high fan-out, predictable reads | Random-write page splits | **MySQL InnoDB, PostgreSQL, Oracle, SQL Server** |
| **Hash index** | `hash(key)` → bucket | **O(1) equality lookup** | No range or ordering, no prefix matching | Memory tables, Postgres hash indexes, Redis |
| **LSM-Tree** | Writes go to an in-memory **memtable** + WAL, flushed as immutable sorted **SSTables**, merged by background **compaction** | **Very high write throughput** (sequential I/O), good compression | **Read amplification** (check many SSTables; mitigated by **Bloom filters**), **write amplification** from compaction, space amplification | **RocksDB, LevelDB, Cassandra, HBase, ScyllaDB** |

**Rule of thumb**
- **Read-heavy, range queries, OLTP** → B+ Tree.
- **Write-heavy, ingestion-heavy** (logs, time-series, messaging, IoT) → LSM-Tree.
- **Pure equality lookups in memory** → Hash.

**Other index types:** bitmap, full-text/inverted, spatial (R-tree), and more (Q59, Q96).

**⚡ TL;DR:** B+ Trees are the OLTP default (great for ranges). Hash is for exact match only. **LSM-Trees** trade read and compaction cost for very fast writes (RocksDB, Cassandra).

**🗝️ Key mappings:**
- **B+ Tree** → Reads and ranges (InnoDB, Postgres)
- **Hash** → O(1) equality, no range
- **LSM-Tree** → Write-optimized (memtable → SSTables → compaction)
- **Bloom filter** → Skips SSTables that can't contain the key

---

### 🟡 **Q33: Row-oriented vs column-oriented storage, and database storage engines (InnoDB vs MyISAM).**

**📘 Polished answer:**

**Row store:** all columns of a row are stored **contiguously**. Great for **OLTP**: fetching or updating a whole row (e.g. "get order 123") touches one location. Examples: MySQL, PostgreSQL, Oracle.

**Column store:** each **column** is stored contiguously.
- Great for **analytics (OLAP)**: queries read a few columns across millions of rows (`SUM(amount)`), so only those columns are read.
- **Excellent compression** (same-type values: run-length, dictionary, delta encoding) and **vectorized execution**.
- Poor for single-row inserts or updates. Examples: Redshift, BigQuery, ClickHouse, Snowflake, Parquet files.

**MySQL storage engines**

| | **InnoDB** | **MyISAM** |
|---|---|---|
| Transactions / ACID | ✅ | ❌ |
| Locking | **Row-level** | Table-level |
| Foreign keys | ✅ | ❌ |
| Crash recovery | ✅ (redo log) | Weak |
| MVCC | ✅ | ❌ |
| Clustered index | ✅ (PK) | ❌ |
| Default (MySQL 5.5+) | ✅ | |

**⚡ TL;DR:** Row stores for transactional workloads; column stores for analytical scans and aggregations. InnoDB is the modern transactional MySQL engine; MyISAM is legacy.

**🗝️ Key mappings:**
- **Row store** → OLTP, whole-row access
- **Column store** → OLAP, few columns, high compression
- **InnoDB** → ACID, row locks, FKs
- **MyISAM** → Table locks, no transactions

---

### 🟡 **Q34: OLTP vs OLAP, data warehouse, star schema, and ETL.**

**📘 Polished answer:**

| | **OLTP** | **OLAP** |
|---|---|---|
| Purpose | Day-to-day transactions | Analysis and reporting |
| Queries | Short, simple, many (point lookups, small writes) | Long, complex, few (aggregations over large data) |
| Data | Current, normalized | Historical, often denormalized |
| Optimized for | Low latency, high concurrency, ACID | Scan throughput |
| Storage | Row store | Column store |
| Examples | MySQL, PostgreSQL | Snowflake, BigQuery, Redshift, ClickHouse |

**Data warehouse:** a central repository integrating data from many sources for analytics.

**Dimensional modeling**
- **Fact table:** measurable events (sales, clicks): numeric measures plus FKs to dimensions. Very large.
- **Dimension tables:** descriptive context (customer, product, date, store).
- **Star schema:** one fact table connected directly to denormalized dimension tables (simple, fast joins).
- **Snowflake schema:** dimensions are normalized into sub-dimensions (less redundancy, more joins).

**ETL vs ELT:** **Extract → Transform → Load** (transform before loading) vs **ELT** (load raw into the warehouse, transform inside it, which is common with cloud warehouses). **HTAP** systems try to serve both workloads (Q84).

**⚡ TL;DR:** OLTP = many small transactions (normalized, row store). OLAP = big analytical scans (denormalized star schema, column store). ETL/ELT moves data from OLTP to the warehouse.

**🗝️ Key mappings:**
- **OLTP** → Transactions, normalized
- **OLAP** → Analytics, columnar
- **Fact table** → Measures + FKs
- **Dimension table** → Descriptive attributes
- **Star schema** → Fact + denormalized dimensions

---

### 🟡 **Q35: Pessimistic vs optimistic locking. What is a lost update, and how do you prevent it?**

**📘 Polished answer:**

**Lost update:** two transactions read the same value, both compute a new value, and the second write **overwrites** the first.
```
T1: read stock = 10          T2: read stock = 10
T1: write stock = 9          T2: write stock = 9     ← should be 8
```

**Pessimistic locking:** lock the row **when reading**, so others wait.
```sql
BEGIN;
SELECT stock FROM products WHERE id = 7 FOR UPDATE;   -- row locked
UPDATE products SET stock = stock - 1 WHERE id = 7;
COMMIT;
```
✅ Safe under high contention. ❌ Blocking, deadlock risk, holds locks during think-time.

**Optimistic locking:** don't lock; **detect conflicts at write time** using a **version number** (or timestamp/ETag).
```sql
UPDATE products
SET stock = :new_stock, version = version + 1
WHERE id = 7 AND version = :version_read;
-- rows affected = 0  →  someone else changed it → retry or fail
```
✅ No locks, great for low-contention and long user think-time (web forms, REST ETags). ❌ Retries under high contention.

**Other prevention techniques:** **atomic update** (`SET stock = stock - 1 WHERE stock > 0`, Q47), a higher isolation level (Serializable, Repeatable Read with first-committer-wins in Postgres), and compare-and-swap in key-value stores.

**⚡ TL;DR:** Lost update = overwrite of a concurrent change. Prevent it with **pessimistic** (`SELECT … FOR UPDATE`) for high contention, **optimistic** (version column + check rows-affected) for low contention, or atomic updates.

**🗝️ Key mappings:**
- **Pessimistic** → `SELECT … FOR UPDATE`
- **Optimistic** → Version column, retry on 0 rows affected
- **Lost update** → Read-modify-write race
- **Atomic update** → `SET x = x - 1`

---

### 🟡 **Q36: How do distributed transactions work? Explain 2PC, 3PC, and the Saga pattern.**

**📘 Polished answer:**

A **distributed transaction** spans multiple databases/services and must still be all-or-nothing.

**Two-Phase Commit (2PC)** with a **coordinator** and **participants**:
1. **Prepare (voting):** the coordinator asks all participants "can you commit?" Each durably logs its readiness and votes YES/NO.
2. **Commit/Abort:** if all vote YES, the coordinator logs the decision and tells all to **commit**; otherwise **abort**.

**Problem:** it is a **blocking protocol**. If the coordinator crashes after participants voted YES, they hold locks until it recovers. It also has high latency and low availability.

**Three-Phase Commit (3PC):** adds a **pre-commit** phase to reduce blocking, but it is complex and still fails under network partitions, so it is rarely used in practice.

**Saga pattern (microservices)**
- A sequence of **local transactions**, each with a **compensating transaction** that semantically undoes it.
- Example (order): create order → reserve stock → charge payment. If payment fails → release stock → cancel order.
- **Orchestration** (a central coordinator drives steps) vs **Choreography** (services react to events).
- ✅ No distributed locks, scalable. ❌ **Eventually consistent**, no isolation (intermediate states are visible), compensations must be idempotent and well designed.

**Related:** **XA** standard (2PC for heterogeneous resources), **Outbox pattern** for reliable event publishing (Q76), and **Paxos/Raft-based** commit in systems like Spanner.

**⚡ TL;DR:** 2PC = prepare, then commit (atomic but blocking). 3PC reduces blocking but is rarely used. **Saga** = local transactions with compensations (the microservices standard, eventually consistent).

**🗝️ Key mappings:**
- **2PC** → Prepare → Commit/Abort (blocking)
- **Coordinator failure** → Participants stuck holding locks
- **Saga** → Local txns + compensating actions
- **Orchestration / Choreography** → Central vs event-driven Sagas

---

### 🟡 **Q37: Explain consistency models (strong, eventual, causal, read-your-writes) and quorum reads/writes (R + W > N).**

**📘 Polished answer:**

**Consistency models (strongest → weakest)**
- **Linearizability (strong consistency):** operations appear instantaneous and in real-time order. Every read sees the latest write. (Spanner, etcd, single-leader with sync replication.)
- **Sequential consistency:** all nodes see operations in the same order, not necessarily real-time order.
- **Causal consistency:** causally related operations are seen in order by everyone; unrelated ones may differ.
- **Session guarantees:** **read-your-writes**, **monotonic reads**, **monotonic writes**, **writes-follow-reads**.
- **Eventual consistency:** if writes stop, all replicas **eventually converge**. No timing guarantee. (Dynamo-style systems, DNS.)

**Quorums (Dynamo / Cassandra)**
- **N** = number of replicas of an item, **W** = acks needed for a write, **R** = replicas consulted for a read.
- **If R + W > N**, read and write sets **overlap** in at least one replica, so a read sees the latest acknowledged write (strong-ish consistency).
- Examples with N = 3: **W=2, R=2** (balanced, tolerates 1 failure). **W=1, R=3** (fast writes, slow reads). **W=3, R=1** (fast reads, writes fail if any replica is down). **W=1, R=1** (fastest, eventual).
- Conflicts are reconciled by **last-write-wins**, **vector clocks**, or **CRDTs**. Anti-entropy uses **read repair** and **Merkle trees**.

> 🟡 Caveat: quorum overlap alone doesn't give linearizability in all edge cases (sloppy quorums, concurrent writes, clock skew).

**⚡ TL;DR:** Strong consistency = always read the latest; eventual = replicas converge over time; in-between models give session or causal guarantees. With quorums, **R + W > N** makes reads overlap with the latest write.

**🗝️ Key mappings:**
- **Linearizable** → Strongest
- **Eventual** → Converges later
- **Read-your-writes** → You see your own writes
- **R + W > N** → Overlapping quorums
- **Read repair / Merkle tree** → Fix stale replicas

---

### 🟡 **Q38: What are the types of NoSQL databases? Give a use case and example for each.**

**📘 Polished answer:**

| Type | Data model | Strengths | Use cases | Examples |
|---|---|---|---|---|
| **Key-Value** | key → opaque value | Extremely fast, simple, scalable | Caching, sessions, feature flags, leaderboards | Redis, DynamoDB, Memcached |
| **Document** | JSON/BSON documents | Flexible schema, rich queries, nested data | Catalogs, user profiles, CMS | MongoDB, Couchbase, Firestore |
| **Wide-Column** | Rows with dynamic columns grouped in column families; partition key + clustering key | Massive write throughput, linear scale, time-ordered data | IoT/time-series, messaging, activity feeds | Cassandra, HBase, ScyllaDB |
| **Graph** | Nodes + edges + properties | Fast multi-hop traversals | Social networks, recommendations, fraud, knowledge graphs | Neo4j, Amazon Neptune |
| **Search** (bonus) | Inverted index | Full-text, faceting, relevance | Search, logs | Elasticsearch, OpenSearch |
| **Time-series** (bonus) | Timestamped points | Compression, downsampling | Metrics, monitoring | InfluxDB, TimescaleDB |

**Key design principle:** NoSQL is **query-driven**. You model data around **access patterns** (often denormalized and duplicated), unlike relational design that starts from entities.

**⚡ TL;DR:** Key-value (cache/sessions), document (flexible entities), wide-column (huge write-heavy scale), graph (relationship traversal). Model by **access pattern**.

**🗝️ Key mappings:**
- **Key-value** → Redis / DynamoDB
- **Document** → MongoDB
- **Wide-column** → Cassandra / HBase
- **Graph** → Neo4j
- **NoSQL modeling** → Query-first, denormalized

---

### 🟡 **Q39: What is consistent hashing, and how does it help with sharding and rebalancing?**

**📘 Polished answer:**

**Problem with `hash(key) % N`:** when N changes (add or remove a node), **almost every key remaps** to a different node, causing massive data movement and cache misses.

**Consistent hashing**
- Hash both **nodes and keys** onto the same circular space (a **ring**, e.g. 0 to 2^32 − 1).
- A key is stored on the **first node found clockwise** from the key's position.
- **Adding or removing a node** only affects keys in **one arc**, so about **K/N keys move** on average instead of nearly all.

**Virtual nodes (vnodes)**
- Each physical node owns many points on the ring.
- ✅ Spreads load evenly (avoids unlucky arcs), lets **heterogeneous machines** take proportional load, and makes rebalancing smoother.

**Replication on the ring:** store each key on the next **N distinct nodes** clockwise (preference list), as in Dynamo and Cassandra.

**Where used:** Cassandra, DynamoDB, Riak, distributed caches (Memcached clients), load balancers, CDNs.

**Other sharding approaches:** fixed-slot hashing (Redis Cluster uses 16,384 hash slots), range sharding with split and merge (Bigtable, HBase, Spanner), and directory-based lookup (Q19).

**Hotspots:** a "celebrity key" can still overload one node. Mitigate by key salting or splitting, caching, and replication of hot keys.

**⚡ TL;DR:** Consistent hashing places nodes and keys on a ring so that adding or removing a node moves only about **K/N** keys. **Virtual nodes** balance the load.

**🗝️ Key mappings:**
- **hash % N** → Mass remapping on resize
- **Ring + clockwise lookup** → Minimal movement
- **Vnodes** → Even distribution
- **Redis Cluster** → 16,384 hash slots
- **Hot key** → Needs separate mitigation

---

### 🟡 **Q40: What join algorithms does a database use (nested loop, hash, sort-merge), and how does the cost-based optimizer choose?**

**📘 Polished answer:**

**Join algorithms**

| Algorithm | How it works | Complexity | Best when |
|---|---|---|---|
| **Nested Loop Join (NLJ)** | For each row in the outer table, scan the inner table | O(n × m) | Small outer set, or inner has an **index** (**Index NLJ**: O(n log m)) |
| **Block Nested Loop** | Load blocks of the outer table to reduce inner scans | Fewer I/Os than NLJ | No index, small tables |
| **Hash Join** | **Build** a hash table on the smaller input, **probe** with the larger | O(n + m) | Large unsorted inputs, **equality joins** only |
| **Sort-Merge Join** | Sort both on the join key, then merge in one pass | O(n log n + m log m) | Inputs already sorted/indexed, **range or non-equi joins**, large inputs |

**Cost-based optimization**
- The optimizer enumerates plans: **join order** (left-deep trees via dynamic programming), **access path** per table, and **join algorithm**.
- It estimates cost using **statistics** (row counts, distinct values, histograms, correlation) to estimate **cardinality** at each step, and chooses the cheapest plan in terms of I/O + CPU.
- **Bad cardinality estimates** (stale stats, correlated columns, skew) are the **#1 cause of bad plans**. Fix with `ANALYZE`, extended/multi-column statistics, or hints.
- **Join order matters hugely:** start with the most selective filters.

**Interview tip:** be ready to explain why a hash join needs equality, and why an index on the inner join column turns NLJ into a fast plan.

**⚡ TL;DR:** NLJ (great with an index on the inner), Hash join (large equality joins), Sort-merge (pre-sorted or range joins). The optimizer picks using statistics-based cost estimates, so **stale stats mean bad plans**.

**🗝️ Key mappings:**
- **NLJ + index** → Small outer set
- **Hash join** → Equality, large inputs (build + probe)
- **Merge join** → Sorted inputs
- **Statistics** → Drive cardinality and cost
- **Bad estimate** → Bad plan

---

### 🟡 **Q41: Offset pagination vs keyset (cursor) pagination: why is OFFSET slow?**

**📘 Polished answer:**

**Offset pagination**
```sql
SELECT * FROM posts ORDER BY id DESC LIMIT 20 OFFSET 100000;
```
- The DB must **read and discard** the first 100,000 rows, so cost grows linearly with the offset (**O(offset)**).
- **Unstable results:** if rows are inserted or deleted while paging, users see **duplicates or skipped items**.
- ✅ Simple; supports "jump to page N".

**Keyset (seek / cursor) pagination**
```sql
-- Next page: use the last row's sort key from the previous page
SELECT * FROM posts
WHERE id < :last_seen_id
ORDER BY id DESC
LIMIT 20;
```
- Uses an **index seek**, so cost is **O(log n + page size)** regardless of depth.
- **Stable** under concurrent inserts.
- ❌ No random page jumps; needs a **deterministic, unique sort key**.

**Multi-column sort (tie-breaker):**
```sql
WHERE (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC LIMIT 20;
```
**API design:** return an **opaque cursor token** (encoded last key) rather than page numbers. Index the sort columns.

**⚡ TL;DR:** OFFSET scans and discards rows (slow and unstable at depth). **Keyset pagination** seeks from the last seen key (fast and stable), but no random page jumps.

**🗝️ Key mappings:**
- **OFFSET N** → Reads N + page rows
- **Keyset** → `WHERE key < last_seen`
- **Tie-breaker** → Add a unique column (id)
- **Cursor token** → Encoded last key

---

### 🟡 **Q42: What is the N+1 query problem? What is connection pooling and why does it matter?**

**📘 Polished answer:**

**N+1 problem:** 1 query fetches N parent rows, then **N more queries** fetch related data one by one.
```python
orders = db.query("SELECT * FROM orders LIMIT 100")        # 1 query
for o in orders:
    o.items = db.query("SELECT * FROM items WHERE order_id = ?", o.id)  # +100 queries
```
Each query costs a network round-trip plus parse/plan time, so latency and DB load explode.

**Fixes**
- **JOIN** (`JOIN FETCH` / `select_related`).
- **Batch fetch with `IN`:** `SELECT * FROM items WHERE order_id IN (…100 ids…)` (2 queries total).
- ORM **eager loading** (`@EntityGraph`, `prefetch_related`, `includes`) or a **DataLoader** pattern (GraphQL).
- Cache where appropriate. Detect with query logs, APM, and ORM query counters in tests.

**Connection pooling**
- Opening a DB connection is **expensive** (TCP + TLS + auth + session setup), and DBs support a **limited number** of concurrent connections (each uses memory/process or thread).
- A **pool** (HikariCP, pgbouncer, ProxySQL) keeps a set of open connections and **reuses** them.
- **Sizing:** small pools often beat large ones. A common starting point is `cores × 2 + effective_spindles` for the DB, and keep total app connections under the DB's `max_connections`.
- **Pitfalls:** leaking connections (not closing), long transactions holding connections, pool exhaustion under load, and a too-large pool causing context-switching and contention. In serverless setups, use an external pooler/proxy.

**⚡ TL;DR:** N+1 = one query per child row; fix with joins, `IN` batching, or eager loading. Connection pools reuse expensive connections and cap load on the DB; size them small and release connections promptly.

**🗝️ Key mappings:**
- **N+1** → JOIN / batch IN / eager load
- **Pool** → Reuse connections (HikariCP, pgbouncer)
- **Pool exhaustion** → Leaked or long-held connections
- **Bigger pool ≠ faster** → Contention

---

### 🟡 **Q43: What is SQL injection and how do you prevent it?**

**📘 Polished answer:**

**SQL injection:** an attacker supplies input that changes the **structure** of a SQL query because the application builds SQL by **string concatenation**.

```python
# ❌ Vulnerable
query = "SELECT * FROM users WHERE name = '" + user_input + "'"
# Input:  ' OR '1'='1' --      → returns all users
# Input:  '; DROP TABLE users; --   → destructive
```
Impact: data theft, authentication bypass, data modification or deletion, and sometimes remote command execution.

**Prevention (defense in depth)**
1. ✅ **Parameterized queries / prepared statements:** the SQL structure is sent separately from the values, so input is treated strictly as **data**, never as code.
```python
cursor.execute("SELECT * FROM users WHERE name = %s", (user_input,))
```
2. ✅ **ORM / query builders** (still beware raw-SQL escape hatches).
3. ✅ **Allow-list** dynamic parts that can't be parameterized (table or column names, `ORDER BY` direction).
4. ✅ **Least privilege:** the app's DB user shouldn't have `DROP` or admin rights.
5. ✅ **Input validation**, a WAF as a secondary layer, and **don't expose raw DB errors**.
6. ✅ Escape stored procedures' dynamic SQL too (Q69), and **hash passwords** (bcrypt/argon2).

> 🔴 Manual escaping and blacklists are **not** reliable defenses. Use parameterization.

**⚡ TL;DR:** SQL injection = untrusted input altering the query. Fix with **parameterized queries**, least privilege, allow-listing, and validation.

**🗝️ Key mappings:**
- **Root cause** → String concatenation
- **Main fix** → Prepared statements
- **Extra layers** → Least privilege, allow-lists
- **Not enough** → Manual escaping / blacklists

---

### 🟡 **Q44: How does SQL handle NULL? Explain three-valued logic, COUNT(*) vs COUNT(col), and NULL gotchas.**

**📘 Polished answer:**

**NULL = unknown / missing** (not zero, not empty string). SQL uses **three-valued logic**: `TRUE`, `FALSE`, `UNKNOWN`.

- Any comparison with NULL gives **UNKNOWN**: `NULL = NULL` → UNKNOWN, `NULL <> 5` → UNKNOWN. Use **`IS NULL` / `IS NOT NULL`**.
- `WHERE` keeps only rows where the condition is **TRUE** (UNKNOWN rows are dropped).
- Logic: `TRUE AND UNKNOWN` = UNKNOWN; `FALSE AND UNKNOWN` = FALSE; `TRUE OR UNKNOWN` = TRUE.
- Arithmetic with NULL gives NULL (`5 + NULL` = NULL).

**Aggregates**
- `COUNT(*)`: counts **all rows**. `COUNT(col)`: counts **non-NULL** values. `COUNT(DISTINCT col)`: distinct non-NULLs.
- `SUM, AVG, MIN, MAX` **ignore NULLs**. `AVG` divides by the non-NULL count.
- `SUM` of zero rows returns NULL (use `COALESCE(SUM(x), 0)`).

**Gotchas**
- `NOT IN` with NULLs returns no rows (Q17).
- `GROUP BY` treats all NULLs as **one group**. `DISTINCT` treats NULLs as equal.
- `UNIQUE` constraints: PostgreSQL and MySQL allow multiple NULLs; SQL Server allows only one NULL.
- `ORDER BY`: NULL placement varies (`NULLS FIRST/LAST` in Postgres/Oracle).

**Helpers:** `COALESCE(a, b, c)`, `NULLIF(a, b)`, `IFNULL / NVL / ISNULL`, `IS DISTINCT FROM` (NULL-safe comparison).

**⚡ TL;DR:** NULL means unknown; comparisons with it yield UNKNOWN, so use `IS NULL`. `COUNT(*)` counts rows, `COUNT(col)` counts non-NULLs. Beware `NOT IN`.

**🗝️ Key mappings:**
- **NULL = NULL** → UNKNOWN
- **IS NULL** → The correct test
- **COUNT(*) vs COUNT(col)** → All rows vs non-NULLs
- **COALESCE** → First non-NULL

---

### 🟡 **Q45: Classic join-based problems: employees earning more than their manager, customers with no orders, and the semi-join / anti-join patterns.**

**📘 Polished answer:**

**1. Employees earning more than their manager (self join)**
```sql
SELECT e.name
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

**2. Customers who never ordered: anti-join (three ways)**
```sql
-- (a) LEFT JOIN … IS NULL
SELECT c.* FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;

-- (b) NOT EXISTS (safest, NULL-safe)
SELECT c.* FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

-- (c) NOT IN (only safe if the subquery column is NOT NULL)
SELECT * FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
```

**3. Semi-join (customers with at least one order)**
```sql
SELECT c.* FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```
(Better than `JOIN` + `DISTINCT`, because it doesn't multiply rows.)

**4. Highest salary per department**
```sql
SELECT d.dept_name, e.name, e.salary
FROM employees e
JOIN departments d ON d.id = e.dept_id
WHERE e.salary = (SELECT MAX(salary) FROM employees WHERE dept_id = e.dept_id);
```

**5. Departments with more than 5 employees**
```sql
SELECT d.dept_name, COUNT(*) AS cnt
FROM departments d JOIN employees e ON e.dept_id = d.id
GROUP BY d.id, d.dept_name
HAVING COUNT(*) > 5;
```

**⚡ TL;DR:** Self-joins model hierarchies; **anti-joins** (`LEFT JOIN … IS NULL` / `NOT EXISTS`) find "missing" rows; **semi-joins** (`EXISTS`) find "has at least one" without duplicating rows.

**🗝️ Key mappings:**
- **Self join** → Employee vs manager
- **Anti-join** → "No matching rows"
- **Semi-join** → "At least one matching row"
- **Safest anti-join** → `NOT EXISTS`

---

### 🟡 **Q46: What is a CTE? Explain recursive CTEs with an example (hierarchies).**

**📘 Polished answer:**

A **CTE (Common Table Expression)** is a named temporary result set defined with `WITH`, scoped to a single statement. It improves **readability**, allows **reuse** within one query, and supports **recursion**.

```sql
WITH dept_avg AS (
  SELECT dept_id, AVG(salary) AS avg_sal FROM employees GROUP BY dept_id
)
SELECT e.name, e.salary, d.avg_sal
FROM employees e JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_sal;
```

**Recursive CTE:** has an **anchor** (base) member and a **recursive** member that references the CTE itself, joined with `UNION ALL`, iterating until no new rows appear.

```sql
-- All reports (direct + indirect) under manager id = 1
WITH RECURSIVE org AS (
  SELECT id, name, manager_id, 1 AS level
  FROM employees WHERE id = 1                    -- anchor
  UNION ALL
  SELECT e.id, e.name, e.manager_id, o.level + 1
  FROM employees e
  JOIN org o ON e.manager_id = o.id              -- recursive step
)
SELECT * FROM org;
```
Other uses: category trees, bill-of-materials, graph traversal, generating number or date series.

**Notes:** a CTE is **not** always materialized (Postgres 12+ inlines it by default; use `MATERIALIZED` to force). Guard against infinite loops in cyclic data (depth limit, path tracking). More on hierarchy storage options in Q74.

**⚡ TL;DR:** CTEs = named, statement-scoped subqueries for clarity. **Recursive CTEs** (anchor + recursive member) traverse hierarchies and graphs.

**🗝️ Key mappings:**
- **CTE** → `WITH name AS (…)`
- **Recursive CTE** → Anchor + `UNION ALL` + recursive step
- **Use case** → Org charts, category trees
- **Risk** → Infinite recursion on cycles

---

### 🟡 **Q47: How do you handle concurrent updates correctly? (Inventory oversell, double booking, job queues.)**

**📘 Polished answer:**

**Scenario:** 1 item left and two users click "Buy" at the same time.

**❌ Naive (race condition):**
```sql
SELECT stock FROM products WHERE id = 7;      -- both see 1
-- app checks stock > 0
UPDATE products SET stock = stock - 1 WHERE id = 7;   -- stock = -1
```

**✅ Pattern 1: atomic conditional update (simplest and best)**
```sql
UPDATE products SET stock = stock - 1
WHERE id = 7 AND stock > 0;
-- rows_affected = 1 → success; 0 → sold out
```

**✅ Pattern 2: pessimistic lock** with `SELECT … FOR UPDATE` inside a transaction (Q35).

**✅ Pattern 3: optimistic version check** (Q35).

**✅ Pattern 4: unique constraints** for "only one allowed" rules (double booking):
```sql
UNIQUE (room_id, date)          -- second insert fails → handle the error
```
Or in Postgres, an **exclusion constraint** for overlapping time ranges.

**✅ Pattern 5: job queue / work-claiming with `SKIP LOCKED`**
```sql
SELECT id FROM jobs WHERE status = 'PENDING'
ORDER BY id LIMIT 10
FOR UPDATE SKIP LOCKED;       -- workers never block or double-take
```

**✅ Pattern 6: distributed lock** (Redis, ZooKeeper) only when logic spans systems. DB constraints are more robust.

**General rule:** push the invariant into the database (constraints and atomic statements). Don't rely on "check then act" in application code.

**⚡ TL;DR:** Use **atomic conditional updates**, **unique constraints**, `FOR UPDATE` / `SKIP LOCKED`, or version checks. Never "read, check in app, then write."

**🗝️ Key mappings:**
- **Oversell** → `UPDATE … WHERE stock > 0`
- **Double booking** → UNIQUE / exclusion constraint
- **Queue workers** → `FOR UPDATE SKIP LOCKED`
- **Anti-pattern** → Check-then-act in the app

---

### 🟡 **Q48: What is idempotency in database operations? Explain UPSERT / MERGE and how to make retries safe.**

**📘 Polished answer:**

**Idempotent operation:** running it **once or many times produces the same result**. This is essential because networks and clients **retry** (timeouts, at-least-once delivery), which would otherwise cause duplicate orders or double charges.

**UPSERT (insert or update atomically)**
```sql
-- PostgreSQL
INSERT INTO page_views (page_id, views) VALUES (1, 1)
ON CONFLICT (page_id) DO UPDATE SET views = page_views.views + 1;

-- MySQL
INSERT INTO page_views (page_id, views) VALUES (1, 1)
ON DUPLICATE KEY UPDATE views = views + 1;

-- Standard SQL / Oracle / SQL Server
MERGE INTO target t USING source s ON t.id = s.id
WHEN MATCHED THEN UPDATE SET t.val = s.val
WHEN NOT MATCHED THEN INSERT (id, val) VALUES (s.id, s.val);
```
**Why atomic:** a separate "select then insert" has a race condition; UPSERT relies on a unique index.

**Making operations retry-safe**
- **Idempotency keys:** the client sends a unique key (UUID) per logical request; store it with a **UNIQUE** constraint. A retry hits the constraint, and you return the stored result.
- **Natural idempotency:** `SET status = 'PAID'` is idempotent; `SET balance = balance + 100` is not.
- **Deduplicate consumers:** a `processed_events(event_id UNIQUE)` table checked in the same transaction as the side effect.
- `INSERT IGNORE` / `ON CONFLICT DO NOTHING` for "create if missing".

**⚡ TL;DR:** Idempotent = safe to repeat. Use **UPSERT** and **unique idempotency keys** so retries don't duplicate effects.

**🗝️ Key mappings:**
- **UPSERT** → `ON CONFLICT` / `ON DUPLICATE KEY` / `MERGE`
- **Idempotency key** → Unique per logical request
- **Safe** → `SET x = value`; **unsafe** → `x = x + 1`
- **Dedup** → Processed-events table

---

### 🟡 **Q49: How do you use caching with a database? Explain cache-aside, write-through, write-back, and cache invalidation problems.**

**📘 Polished answer:**

**Why:** a cache (Redis, Memcached) serves hot reads from memory in **sub-millisecond** time, reducing database load.

**Patterns**
- **Cache-aside (lazy loading), the most common:** the app checks the cache; on a **miss**, reads the DB, **populates** the cache, and returns. On a write, update the DB and **invalidate (delete)** the cache key.
- **Read-through:** the cache layer itself loads from the DB on a miss.
- **Write-through:** writes go to the cache **and** DB synchronously. Consistent, but higher write latency.
- **Write-back (write-behind):** write to the cache, **flush to the DB asynchronously**. Fastest writes, but **risk of data loss** if the cache dies.
- **Write-around:** write to the DB only; the cache fills on read.

**The hard problems**
- **Invalidation:** stale data after a DB change. Use **TTLs**, delete on write, or CDC-driven invalidation (Q77).
- **Cache stampede (thundering herd):** a hot key expires and many requests hit the DB at once. Fix with **request coalescing / locks**, **jittered TTLs**, **early refresh**.
- **Cache penetration:** requests for non-existent keys always miss. Fix with **negative caching** and **Bloom filters** (Q85).
- **Race in cache-aside:** a stale value can be re-cached by a slow reader after an update. Mitigate with short TTLs, versioning, or delete-after-write with delayed double delete.
- **Eviction:** LRU, LFU, TTL. **Consistency** is eventual by nature.

**⚡ TL;DR:** Use **cache-aside** with TTLs and delete-on-write. Watch for stale data, stampedes, and penetration. Write-back is fast but risky.

**🗝️ Key mappings:**
- **Cache-aside** → App manages the cache; invalidate on write
- **Write-through** → Sync to cache + DB
- **Write-back** → Async to DB (data-loss risk)
- **Stampede** → Hot key expiry; fix with locks and jitter
- **Penetration** → Missing keys; fix with Bloom filter / negative cache

---

### 🟡 **Q50: Explain database backup and recovery: backup types, PITR, RTO/RPO, and strategy.**

**📘 Polished answer:**

**Backup types**
- **Logical backup:** exports SQL or data (`mysqldump`, `pg_dump`). Portable and flexible, but **slow to restore** on large data.
- **Physical backup:** copies data files (`xtrabackup`, `pg_basebackup`, snapshots). Fast to restore, less portable.
- **Full:** everything. **Incremental:** changes since the *last backup*. **Differential:** changes since the *last full*.
- **Hot** (online) vs **cold** (offline) backups.

**Point-in-Time Recovery (PITR):** restore a **base backup**, then **replay the WAL / binary logs** up to the exact moment before the error (e.g. before an accidental `DROP TABLE`).

**Key metrics**
- **RPO (Recovery Point Objective):** the maximum acceptable **data loss** (time). Driven by backup/WAL archiving frequency and replication.
- **RTO (Recovery Time Objective):** the maximum acceptable **downtime**. Driven by restore speed and failover automation.

**Strategy checklist**
- **3-2-1 rule:** 3 copies, 2 media types, 1 offsite.
- **Automate**, **encrypt**, and **monitor** backups.
- **Test restores regularly**: *an untested backup is not a backup.*
- Combine: **replication / HA** (protects against hardware failure) + **backups** (protects against human error, corruption, and ransomware). **Replication is not a backup**, since a bad `DELETE` replicates instantly.

**⚡ TL;DR:** Full + incremental backups plus WAL/binlog archiving enable **PITR**. Define **RPO** (data loss) and **RTO** (downtime). Test restores; replication ≠ backup.

**🗝️ Key mappings:**
- **PITR** → Base backup + log replay
- **RPO** → Acceptable data loss
- **RTO** → Acceptable downtime
- **Replication ≠ backup** → Mistakes replicate too
- **3-2-1** → 3 copies, 2 media, 1 offsite

---

# 🟢 **PART 4: TOP 100 (Q51 – Q100): DEPTH, EDGE CASES & SENIOR ROUNDS** *(continuation of Top 50)*

---

### 🟢 **Q51: What is data independence and the three-schema architecture?**

**📘 Polished answer:**

**Three-schema (ANSI-SPARC) architecture** separates the database into three levels:
1. **External (view) level:** what each user or application sees (views, subsets).
2. **Conceptual (logical) level:** the whole database's logical structure: entities, relationships, constraints.
3. **Internal (physical) level:** how data is stored: files, pages, indexes, compression.

**Data independence** is the ability to change one level without changing the level above:
- **Logical data independence:** change the **conceptual schema** (add a column or table) without rewriting applications or external views. *Harder to achieve.*
- **Physical data independence:** change **storage** (add an index, move to SSD, change file organization) without changing the logical schema. *Easier, and well supported.*

**⚡ TL;DR:** Three levels (external, conceptual, internal) enable **logical** and **physical data independence**, so schema or storage changes don't break applications.

**🗝️ Key mappings:**
- **External** → Views for users
- **Conceptual** → Logical schema
- **Internal** → Physical storage
- **Physical independence** → Change storage freely
- **Logical independence** → Change schema, apps unaffected (harder)

---

### 🟢 **Q52: What are the different data models (hierarchical, network, relational, object-oriented, document)?**

**📘 Polished answer:**

| Model | Structure | Notes |
|---|---|---|
| **Hierarchical** | Tree (parent → children, 1:N) | IBM IMS; fast for tree access, rigid, no M:N |
| **Network** | Graph with multiple parents (CODASYL) | Pointer navigation; complex |
| **Relational** | Tables + keys + relational algebra | Dominant; declarative SQL; data independence |
| **Entity-Relationship** | Conceptual modeling | Design-time (Q25) |
| **Object-oriented / Object-relational** | Objects with methods, inheritance | PostgreSQL has object-relational features (custom types, inheritance) |
| **Document / Key-value / Wide-column / Graph** | NoSQL models | See Q38 |

**Why relational won:** a solid mathematical foundation, a declarative query language, data independence, and the optimizer taking responsibility for *how* to fetch data.

**⚡ TL;DR:** Hierarchical (tree) → Network (graph) → **Relational** (tables, won) → Object-oriented and NoSQL models for specialized needs.

**🗝️ Key mappings:**
- **Hierarchical** → Tree (IMS)
- **Network** → Multi-parent graph
- **Relational** → Tables + SQL
- **Object-relational** → Postgres custom types

---

### 🟢 **Q53: What is relational algebra? Explain select, project, union, join, division, and how it relates to SQL.**

**📘 Polished answer:**

**Relational algebra** is a procedural query language of operators on relations; it is the **theoretical foundation of SQL** and of optimizer plans.

| Operator | Symbol | SQL equivalent |
|---|---|---|
| **Selection** | σ (sigma), condition | `WHERE` |
| **Projection** | π (pi), columns | `SELECT col1, col2` (set semantics = `DISTINCT`) |
| **Union / Intersection / Difference** | ∪ / ∩ / − | `UNION / INTERSECT / EXCEPT` |
| **Cartesian product** | × | `CROSS JOIN` |
| **Rename** | ρ (rho) | `AS` |
| **Natural / Theta join** | ⋈ | `JOIN … ON` |
| **Division** | ÷ | "for all" queries (no direct SQL operator) |

**Division example:** "students who have taken **all** courses." Implement with double `NOT EXISTS` or `GROUP BY … HAVING COUNT(DISTINCT course) = (SELECT COUNT(*) FROM courses)`.

**Relational calculus** (tuple and domain) is **declarative** (says *what*, not *how*) and is equivalent in expressive power to relational algebra (Codd's theorem). SQL is mostly based on tuple calculus plus algebra. Real SQL uses **bag (multiset) semantics**, not pure sets.

**⚡ TL;DR:** σ = WHERE, π = SELECT, ⋈ = JOIN, ∪ = UNION, ÷ = "for all." Query plans are relational-algebra trees.

**🗝️ Key mappings:**
- **σ** → WHERE
- **π** → SELECT columns
- **⋈** → JOIN
- **÷** → "For all" queries
- **Algebra** → Procedural; **calculus** → Declarative

---

### 🟢 **Q54: What are weak entities, specialization/generalization, and aggregation (EER)? How do you map inheritance to tables?**

**📘 Polished answer:**

- **Weak entity:** has no key of its own; identified by its **owner entity's key + a partial key (discriminator)**. Total participation in an **identifying relationship**. Example: `Dependent` of `Employee`.
- **Specialization (top-down):** define subclasses from a superclass (`Vehicle` → `Car`, `Truck`). **Generalization (bottom-up):** merge common features into a superclass. Constraints: **disjoint vs overlapping**, **total vs partial**.
- **Aggregation:** treat a relationship as a higher-level entity so it can participate in another relationship.

**Mapping inheritance to relational tables**

| Strategy | Design | Pros | Cons |
|---|---|---|---|
| **Single table (table per hierarchy)** | One table + type column, many nullable columns | Fast, no joins | Sparse NULLs, weaker constraints |
| **Table per class (joined)** | Base table + subtype tables sharing the PK | Normalized | Joins needed |
| **Table per concrete class** | Each concrete class has a full table | No joins for one type | Duplication, hard polymorphic queries |

**⚡ TL;DR:** Weak entity = key borrowed from its owner. Specialization/generalization = ISA hierarchies, mapped by single-table, joined-table, or concrete-table strategies.

**🗝️ Key mappings:**
- **Weak entity key** → Owner PK + partial key
- **ISA** → Specialization / generalization
- **Single-table inheritance** → Fast, sparse
- **Joined-table** → Normalized, needs joins

---

### 🟢 **Q55: How do you implement 1:1, 1:N, and M:N relationships? When do you use a junction table with extra attributes?**

**📘 Polished answer:**

- **1:N:** FK on the **many** side. `orders.user_id → users.id`.
- **1:1:** FK with a **UNIQUE** constraint on either side (or share the same PK). Used for splitting rarely used or sensitive columns (`users` / `user_profiles`) or optional extensions.
- **M:N:** a **junction table** with FKs to both and a composite PK.

```sql
CREATE TABLE student_course (
  student_id BIGINT REFERENCES student(id),
  course_id  BIGINT REFERENCES course(id),
  enrolled_on DATE NOT NULL,
  grade CHAR(2),
  PRIMARY KEY (student_id, course_id)
);
```
Relationship **attributes** (grade, quantity, role, start date) belong in the junction table. If a relationship needs its own identity (an `order_items` row referenced by others), give it its own surrogate PK plus a UNIQUE constraint on the pair.

**Tips:** index the second FK column too (the composite PK covers lookups by the first column only), and decide cascade behavior deliberately.

**⚡ TL;DR:** 1:N → FK on the many side; 1:1 → unique FK; M:N → junction table with a composite PK and relationship attributes.

**🗝️ Key mappings:**
- **1:N** → FK on the N side
- **1:1** → Unique FK
- **M:N** → Junction table
- **Extra attributes** → Live in the junction table

---

### 🟢 **Q56: Surrogate vs natural keys, and auto-increment vs UUID vs Snowflake IDs.**

**📘 Polished answer:**

**Natural key** (email, ISBN, SSN) has business meaning, but values can **change** or be **reused**, and may be large. **Surrogate key** (auto-id, UUID) is **meaningless, stable, and compact**. Common practice: **surrogate PK + UNIQUE constraint on the natural key**.

| ID type | Pros | Cons |
|---|---|---|
| **Auto-increment / SERIAL** | Small (8 bytes), sequential (index-friendly), human-readable | Single-writer bottleneck, hard to shard or merge, **leaks business info** (order counts), guessable |
| **UUID v4 (random)** | Globally unique, generated anywhere, no coordination | 16 bytes, **random inserts fragment clustered indexes** (page splits, poor cache locality), not sortable |
| **UUID v7 / ULID** | **Time-ordered** (index-friendly) + globally unique | Slightly larger than integers, reveals creation time |
| **Snowflake-style (64-bit)** | timestamp + machine ID + sequence; sortable, compact, distributed | Needs machine-ID management and clock-sync care |

**Sharded and distributed systems** favor UUIDv7 / ULID / Snowflake. Single-node OLTP can happily use BIGINT auto-increment. Expose an **opaque public ID** externally if you don't want enumerable IDs.

**⚡ TL;DR:** Use a surrogate PK (plus UNIQUE on the natural key). Auto-increment is simple but hard to distribute; random UUIDs hurt index locality; **time-ordered IDs (UUIDv7, ULID, Snowflake)** give the best of both worlds.

**🗝️ Key mappings:**
- **Auto-increment** → Simple, single node
- **UUIDv4** → Unique but random (fragmentation)
- **UUIDv7 / ULID / Snowflake** → Sortable + distributed
- **Natural key** → Keep as UNIQUE, not as PK

---

### 🟢 **Q57: What are multivalued dependencies, 4NF, and 5NF?**

**📘 Polished answer:**

**Multivalued dependency (MVD) X ↠ Y:** for each value of X there is a **set** of Y values **independent** of other attributes.

Example: `Employee(emp, skill, language)` where skills and languages are independent. To record 3 skills and 2 languages, you need **6 rows**, which is redundant. MVDs: `emp ↠ skill` and `emp ↠ language`.

**4NF:** in BCNF and has **no non-trivial MVDs** except those where the determinant is a super key. Fix: split into `(emp, skill)` and `(emp, language)`.

**5NF (Project-Join NF):** no **join dependency** that isn't implied by candidate keys; the table can't be decomposed losslessly into smaller tables, and every decomposition is already implied by keys. Relevant for rare cyclic M:N:N relationships such as supplier–part–project.

**Practical:** most production schemas stop at **3NF/BCNF**. 4NF and 5NF are mainly theory and design-review topics.

**⚡ TL;DR:** 4NF removes independent multi-valued facts stored together (split them). 5NF removes redundancy from complex join dependencies. Rarely needed in practice.

**🗝️ Key mappings:**
- **MVD (X ↠ Y)** → Independent set of Y per X
- **4NF** → BCNF + no non-key MVDs
- **5NF** → No non-implied join dependency

---

### 🟢 **Q58: What are insertion, deletion, and update anomalies? Give examples.**

**📘 Polished answer:**

Consider an unnormalized table: `Enrollment(student_id, student_name, course_id, course_name, instructor)`.

- **Insertion anomaly:** you can't add a new course until at least one student enrolls (the key includes `student_id`), or you must insert NULLs.
- **Deletion anomaly:** deleting the last student of a course also **deletes the course's information** (name and instructor).
- **Update anomaly:** changing an instructor's name requires updating **every** row for that course. Missing one causes **inconsistency**.

**Root cause:** redundancy from mixing multiple facts in one table.
**Fix:** normalization. Split into `students`, `courses`, `enrollments`.

**⚡ TL;DR:** Redundant tables cause insert, delete, and update anomalies; normalization fixes them by storing each fact once.

**🗝️ Key mappings:**
- **Insertion anomaly** → Can't add data without unrelated data
- **Deletion anomaly** → Losing other facts on delete
- **Update anomaly** → Partial updates, inconsistency
- **Cure** → Normalize

---

### 🟢 **Q59: What specialized index types exist? (Unique, partial, functional, bitmap, spatial, hash.)**

**📘 Polished answer:**

- **Unique index:** enforces uniqueness (backs UNIQUE/PK constraints).
- **Partial / filtered index:** indexes only rows matching a predicate: smaller and faster. `CREATE INDEX ON orders(user_id) WHERE status = 'OPEN';` Also enables "unique among non-deleted rows" for soft deletes (Q75).
- **Functional / expression index:** indexes a computed value: `CREATE INDEX ON users (LOWER(email));` (makes `WHERE LOWER(email)=…` sargable).
- **Covering / INCLUDE index:** adds non-key columns to enable index-only scans (Q31).
- **Bitmap index:** a bitmap per distinct value. Great for **low-cardinality columns in read-mostly data warehouses** (Oracle); poor for OLTP writes. Postgres builds *bitmap scans* dynamically to combine multiple indexes.
- **Hash index:** equality only (Q32).
- **Spatial index (R-tree / GiST / S2/Geohash):** for geographic and range-in-space queries.
- **GIN / inverted index:** for arrays, JSONB, and full-text (Q96).
- **BRIN (block-range index, Postgres):** tiny index for huge, naturally ordered data (time-series logs).

**⚡ TL;DR:** Use partial indexes to shrink, functional indexes for computed predicates, covering for index-only scans, bitmap for low-cardinality OLAP, GIN for JSON/full-text, spatial for geo.

**🗝️ Key mappings:**
- **Partial** → Index a subset of rows
- **Functional** → Index an expression
- **Bitmap** → Low cardinality, OLAP
- **GIN** → JSONB / arrays / full-text
- **BRIN** → Huge ordered tables

---

### 🟢 **Q60: What is the buffer pool (buffer manager) and how do page replacement policies work in a DBMS?**

**📘 Polished answer:**

Disk is far slower than memory, so a DBMS caches **fixed-size pages** (4–16 KB) in a **buffer pool**.

**Operation:** a request for page P checks the pool. A **hit** returns it; a **miss** reads from disk, evicting a victim if the pool is full. If the victim is **dirty** (modified), it must be written to disk first (subject to WAL, Q21). Pages in use are **pinned** (can't be evicted); a **dirty flag** tracks modification.

**Replacement policies**
- **LRU:** evict the least recently used. Vulnerable to **sequential flooding**: a big table scan evicts the entire hot working set.
- **LRU-K / 2Q / ARC / midpoint insertion (InnoDB):** newly read pages go to a "young/old" midpoint so scans don't pollute the hot region.
- **Clock (second chance):** a cheap LRU approximation (used in many systems, e.g. PostgreSQL's clock-sweep).
- **Scan-resistant** strategies use small **ring buffers** for large sequential scans.

**Sizing:** the buffer pool is typically the single most important memory setting (`innodb_buffer_pool_size`, `shared_buffers`). **Hit ratio** should be very high (>99% for OLTP). The OS page cache may double-cache (direct I/O avoids this).

**⚡ TL;DR:** Buffer pool = in-memory page cache; evicts with LRU-like policies that are scan-resistant; dirty pages are flushed under WAL rules.

**🗝️ Key mappings:**
- **Pin** → Page in use; can't be evicted
- **Dirty page** → Needs write-back (after the log)
- **LRU weakness** → Sequential flooding
- **Fix** → Midpoint insertion / 2Q / ring buffer

---

### 🟢 **Q61: How is data physically organized? Heap files, sorted files, hashed files, and slotted pages.**

**📘 Polished answer:**

**File organizations**
- **Heap file:** unordered records; fast inserts, full scans for searches (needs indexes).
- **Sorted (sequential) file:** ordered by a key; fast range scans, slower inserts.
- **Hashed file:** `hash(key)` → bucket; O(1) equality lookup, no ranges.
- **Clustered (index-organized):** data lives inside the B+ tree (InnoDB, Q2).

**Page layout (slotted page)**
- A page has a **header**, a **slot array** (pointers/offsets to records) growing from one end, and **record data** growing from the other; free space is in the middle.
- A record is addressed by **RID = (page id, slot number)**, so records can be moved *within* a page by updating the slot offset, and **external pointers stay valid**.
- Supports **variable-length** records. **Large values** (TEXT, BLOB) go to **overflow pages** (PostgreSQL TOAST).
- **Fill factor** leaves free space for updates (Q87).

**⚡ TL;DR:** Heap = unordered, sorted = ordered, hashed = bucketed, clustered = data inside the index. Pages use slot arrays so records have stable (page, slot) IDs.

**🗝️ Key mappings:**
- **Heap** → Fast insert, scan to search
- **Slotted page** → Slot array + records
- **RID** → (page, slot)
- **Overflow / TOAST** → Large values stored aside

---

### 🟢 **Q62: Explain recovery internals: steal/no-steal, force/no-force, undo/redo, and the ARIES algorithm.**

**📘 Polished answer:**

**Buffer-management policies**
- **Steal:** a dirty page of an **uncommitted** transaction **may** be written to disk (frees buffer space) → needs **UNDO**.
- **No-steal:** uncommitted pages stay in memory (simple, but memory-hungry).
- **Force:** all of a transaction's pages must be written to disk at commit (slow random I/O).
- **No-force:** pages aren't forced at commit → needs **REDO**.

Most systems use **steal + no-force** (fastest) and therefore need **both UNDO and REDO** logging.

**ARIES (Algorithm for Recovery and Isolation Exploiting Semantics)**
- **WAL** with **LSNs**; each page stores its `pageLSN`.
- **Repeats history:** the redo phase replays everything (even loser transactions), then undo rolls back losers.
- **Compensation Log Records (CLRs)** log undo actions so that undo is itself restartable and never repeated.
- **Tables kept:** transaction table, **dirty page table**, checkpoint info.
- **Three phases:** **Analysis** (rebuild tables from the last checkpoint), **Redo** (from the earliest recLSN, applying log records whose LSN > pageLSN), **Undo** (roll back uncommitted transactions, writing CLRs).
- **Fuzzy checkpoints:** don't stop the system; log the dirty page and transaction tables.

**⚡ TL;DR:** Steal + no-force gives performance but requires undo and redo logs. ARIES: WAL + repeat history + undo losers with CLRs, in three phases (analysis, redo, undo).

**🗝️ Key mappings:**
- **Steal** → Needs UNDO
- **No-force** → Needs REDO
- **ARIES** → Analysis → Redo → Undo
- **CLR** → Logs undo actions
- **pageLSN** → Decides whether to redo

---

### 🟢 **Q63: What is lock granularity and what are intention locks (IS, IX, SIX)?**

**📘 Polished answer:**

**Granularity hierarchy:** database → table → page → row (→ column). **Fine-grained** locks (row) allow high concurrency but cost more memory and overhead; **coarse** (table) is cheap but blocks more. Systems may **escalate** many row locks to a table lock (SQL Server).

**Problem:** if T1 holds a row lock and T2 wants a **table** lock, how does T2 know without scanning every row?

**Intention locks** are set on ancestors to **signal intent** to lock descendants:
- **IS (Intention Shared):** will take S locks on some rows below.
- **IX (Intention Exclusive):** will take X locks on some rows below.
- **SIX (Shared + Intention Exclusive):** S lock on the entire table plus IX for updating some rows.

**Rule:** before locking a row in S or X, a transaction first takes **IS or IX** on the table (and ancestors). Table-level compatibility: IS and IX are compatible with each other, while S and X on the table conflict with IX. So a table X lock is rejected immediately if any IX/IS exists, **without scanning rows**.

**⚡ TL;DR:** Multi-granularity locking uses intention locks (IS, IX, SIX) on parent nodes so coarse-grained lock requests can be checked quickly against existing fine-grained locks.

**🗝️ Key mappings:**
- **IS / IX** → "I'll lock rows below in S / X"
- **SIX** → Table S + some-row X
- **Escalation** → Many row locks → one table lock
- **Trade-off** → Concurrency vs overhead

---

### 🟢 **Q64: What are gap locks and next-key locks, and how does InnoDB prevent phantoms?**

**📘 Polished answer:**

In **MySQL InnoDB (REPEATABLE READ)**, locking reads (`SELECT … FOR UPDATE`, `UPDATE`, `DELETE`) lock index ranges, not just rows:
- **Record lock:** locks an index record.
- **Gap lock:** locks the **gap between** index records, preventing inserts into the gap.
- **Next-key lock:** record lock + gap lock before it. It is the default for range scans.

**Example:** `SELECT * FROM t WHERE id BETWEEN 10 AND 20 FOR UPDATE;` locks existing rows **and** the gaps, so another transaction **cannot insert id = 15**, which prevents **phantoms** in locking reads.

**Consequences**
- Plain consistent reads use **MVCC snapshots** (no locks).
- Gap locks can cause **unexpected blocking and deadlocks** (e.g. two transactions both take a gap lock and then both insert into it).
- Without a usable index, InnoDB may lock **many rows or the whole table**. Index your predicates.
- `READ COMMITTED` disables most gap locking (fewer deadlocks, but phantoms are possible).

**⚡ TL;DR:** InnoDB's next-key locks (record + gap) block inserts into scanned ranges to prevent phantoms under REPEATABLE READ. They can cause surprising blocking; indexes limit the locked range.

**🗝️ Key mappings:**
- **Gap lock** → Blocks inserts into a gap
- **Next-key lock** → Record + preceding gap
- **Purpose** → Prevent phantoms
- **Side effect** → Extra blocking / deadlocks

---

### 🟢 **Q65: What is snapshot isolation and write skew? How does it differ from serializable?**

**📘 Polished answer:**

**Snapshot isolation (SI):** each transaction reads from a **consistent snapshot** taken at its start (MVCC). Reads never block. Writes conflict only if two concurrent transactions write the **same row**: **first-committer-wins** (the other aborts). It prevents dirty reads, non-repeatable reads, phantoms (in the snapshot), and lost updates. Used by Oracle "serializable", PostgreSQL and SQL Server snapshot, and MySQL consistent reads.

**Write skew (the anomaly SI allows):** two transactions read **overlapping data**, then write to **different rows**, together violating an invariant.

**Example:** rule "at least one doctor on call." Alice and Bob are both on call. Each transaction checks `count(on_call) ≥ 2`, then sets *themselves* off-call. Both see 2, both commit → **zero doctors**. No row was written twice, so SI doesn't detect it.

**Fixes:** use **true SERIALIZABLE** (PostgreSQL's **SSI** detects dangerous read-write dependency patterns and aborts one), **lock the rows read** (`SELECT … FOR UPDATE`), or materialize the conflict (a constraint, or a single "guard" row that both transactions update).

**⚡ TL;DR:** Snapshot isolation = MVCC snapshot reads with first-committer-wins on same-row writes, but it allows **write skew**. Use SERIALIZABLE (SSI), explicit locks, or constraints to protect cross-row invariants.

**🗝️ Key mappings:**
- **SI** → Snapshot reads, no read locks
- **Write skew** → Read overlap, disjoint writes, broken invariant
- **Fix** → SERIALIZABLE (SSI) / FOR UPDATE / guard row
- **First-committer-wins** → Same-row conflicts

---

### 🟢 **Q66: What is the difference between deadlock, starvation, and livelock? How do you prevent each?**

**📘 Polished answer:**

| | **Deadlock** | **Starvation** | **Livelock** |
|---|---|---|---|
| What happens | Circular wait; nobody progresses | A transaction waits **indefinitely** while others proceed | Transactions keep **changing state/retrying** but make no progress |
| Cause | Circular lock dependency | Unfair scheduling, priority policies, victim selection that always picks the same transaction | Repeated abort-retry cycles, or symmetric reactions |
| Detection | Wait-for graph cycle | Long waits, monitoring | Observing repeated retries |
| Fix | Detect + abort victim, ordering, timeouts (Q9) | **FIFO lock queues**, **aging** (raise priority over time), don't always abort the same victim | **Randomized backoff**, jitter, limit retries |

**Practical:** use lock timeouts (`innodb_lock_wait_timeout`, `lock_timeout`), short transactions, and exponential backoff with jitter on retry.

**⚡ TL;DR:** Deadlock = circular wait; starvation = waiting forever due to unfairness (fix with aging or FIFO); livelock = active but no progress (fix with randomized backoff).

**🗝️ Key mappings:**
- **Deadlock** → Cycle; abort a victim
- **Starvation** → Aging / fair queues
- **Livelock** → Randomized backoff
- **Timeouts** → Safety net

---

### 🟢 **Q67: Explain timestamp-based concurrency control and the Thomas write rule.**

**📘 Polished answer:**

Each transaction T gets a unique **timestamp TS(T)** at start. Each data item Q tracks **R-TS(Q)** (largest timestamp that read Q) and **W-TS(Q)** (largest timestamp that wrote Q). The protocol ensures the outcome is equivalent to running transactions in timestamp order, with **no locks and no deadlocks**.

**Rules**
- **T reads Q:** if TS(T) < W-TS(Q), T would read an overwritten value → **abort and restart T** (new timestamp). Otherwise allow it and set R-TS(Q) = max(R-TS(Q), TS(T)).
- **T writes Q:**
  - If TS(T) < R-TS(Q): a later transaction already read the old value → **abort T**.
  - If TS(T) < W-TS(Q): T's write is **obsolete** → *basic TO* aborts T.
  - Otherwise perform the write and set W-TS(Q) = TS(T).

**Thomas write rule:** in the obsolete-write case (TS(T) < W-TS(Q) but TS(T) ≥ R-TS(Q)), **ignore the write** instead of aborting, since a later transaction would overwrite it anyway. This allows more schedules (view-serializable but not conflict-serializable).

**Drawbacks:** possible **cascading aborts** and starvation of long transactions. MVCC extends this idea with multiple versions.

**⚡ TL;DR:** Order transactions by timestamps; abort operations that arrive "too late." The **Thomas write rule** skips obsolete writes rather than aborting. Deadlock-free, but may abort more.

**🗝️ Key mappings:**
- **R-TS / W-TS** → Last reader / writer timestamps
- **Late operation** → Abort and restart
- **Thomas write rule** → Ignore obsolete writes
- **Benefit** → No locks, no deadlocks

---

### 🟢 **Q68: What are database cursors? When should (and shouldn't) you use them?**

**📘 Polished answer:**

A **cursor** is a pointer that lets you **process a query result row by row**.

**Lifecycle:** `DECLARE` → `OPEN` → `FETCH` (repeat) → `CLOSE` → `DEALLOCATE`.

```sql
DECLARE cur CURSOR FOR SELECT id, salary FROM employees;
OPEN cur;
FETCH NEXT FROM cur INTO @id, @salary;
-- loop with business logic …
CLOSE cur; DEALLOCATE cur;
```

**Types:** forward-only vs scrollable; static (snapshot) vs dynamic (reflects changes); read-only vs updatable; implicit (DB-managed) vs explicit.

**Avoid when possible:** SQL is **set-based**; row-by-row ("RBAR") processing is usually **orders of magnitude slower** than a single `UPDATE … JOIN` or window function, and holds resources and locks longer.

**Legitimate uses:** calling a procedure per row, administrative scripts, or **server-side cursors / streaming** to read **huge result sets** in chunks without loading everything into the application's memory (`fetchmany`).

**⚡ TL;DR:** Cursors iterate row by row. Prefer set-based SQL; use cursors only for per-row procedural work or for streaming large results.

**🗝️ Key mappings:**
- **Lifecycle** → DECLARE, OPEN, FETCH, CLOSE
- **RBAR** → Row-by-agonizing-row (slow)
- **Better** → Set-based SQL
- **Good use** → Streaming big results

---

### 🟢 **Q69: What are prepared statements and query plan caching? What is parameter sniffing?**

**📘 Polished answer:**

**Prepared statement:** the SQL is **parsed and planned once** with placeholders (`?`, `$1`), then **executed many times** with different parameters.

```sql
PREPARE q AS SELECT * FROM users WHERE id = $1;
EXECUTE q(42);
```

**Benefits**
- ✅ **Security:** prevents SQL injection (Q43).
- ✅ **Performance:** skips repeated parsing and planning; the DB can **cache plans** (statement cache).
- ✅ Efficient binary protocol for parameters.

**Caveats**
- **Parameter sniffing (SQL Server):** the plan is built using the **first** parameter values, which may be **bad for other values** (e.g. skewed data: one value matches 5 rows, another 5 million). Fixes: `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, plan guides, or splitting queries.
- **Generic vs custom plans (PostgreSQL):** after a few executions, Postgres may switch to a **generic plan**, which can be worse for skewed data (`plan_cache_mode`).
- Poolers in transaction mode (pgbouncer) may not support server-side prepared statements without configuration.
- Avoid **dynamic SQL string concatenation**, which both risks injection and defeats plan reuse.

**⚡ TL;DR:** Prepared statements = parse and plan once, execute many times, safe from injection. Watch out for plan-cache issues like parameter sniffing with skewed data.

**🗝️ Key mappings:**
- **Prepared statement** → Placeholders + reused plan
- **Benefit** → Security + speed
- **Parameter sniffing** → Plan tuned to the first parameter
- **Fix** → RECOMPILE / OPTIMIZE FOR

---

### 🟢 **Q70: Temporary tables vs CTEs vs views vs subqueries: how do you choose?**

**📘 Polished answer:**

| Construct | Lifetime | Stored? | Indexable | Best for |
|---|---|---|---|---|
| **Subquery / derived table** | One statement | No | No | Simple inline logic |
| **CTE** | One statement | Usually inlined (or materialized) | No | Readability, recursion, reuse within a query |
| **View** | Persistent definition | No data | Via base tables | Reusable logic and security abstraction (Q23) |
| **Temp table** | Session / transaction | **Yes**, physical | ✅ Yes (and has statistics) | Multi-step ETL, big intermediate results, reused many times, when you need indexes or stats |
| **Table variable** (SQL Server) | Batch | Memory/tempdb | Limited | Small row sets |
| **Materialized view** | Persistent | Yes | ✅ | Expensive, repeated aggregations (Q23) |

**Guidance:** start with **CTEs** for clarity. Switch to a **temp table** when an intermediate result is large, referenced repeatedly, or needs an index; the optimizer lacks statistics on CTEs/subqueries and may mis-estimate. In Postgres 12+, CTEs referenced once are inlined (optimization fence removed).

**⚡ TL;DR:** CTE = readability; view = reusable abstraction; temp table = large or repeated intermediates with indexes and stats; materialized view = persisted precomputation.

**🗝️ Key mappings:**
- **CTE** → Readable, single statement
- **Temp table** → Physical, indexable, session-scoped
- **View** → Saved query
- **Materialized view** → Saved result

---

### 🟢 **Q71: How do you handle very large tables? (Partitioning, archiving, TTL, rollups, batch deletes.)**

**📘 Polished answer:**

1. **Partition** by time or key (range/hash), enabling **partition pruning** and instant `DROP PARTITION` instead of a huge `DELETE`.
2. **Archive or purge** old data to cold storage (S3, a history table, a data warehouse). Use **TTL** (Cassandra, DynamoDB, MongoDB TTL index, Redis).
3. **Summary / rollup tables:** pre-aggregate (daily, hourly) for dashboards instead of scanning raw data.
4. **Batch deletes and updates:** loop with `LIMIT 1000` + short transactions + sleeps to avoid long locks, replication lag, and undo bloat.
5. **Right indexes only** (partial/covering); drop unused indexes.
6. **Archive vs sharding:** if data is truly huge and hot, shard (Q19).
7. **Use appropriate storage:** columnar for analytics; compression.
8. **Avoid large unbounded `OFFSET`** (Q41) and `SELECT *`.
9. Monitor **table and index bloat** (Q92) and run maintenance (`VACUUM`, `ANALYZE`, `OPTIMIZE TABLE`).

```sql
-- Safe batch delete pattern
DELETE FROM events WHERE created_at < '2024-01-01' LIMIT 5000;  -- repeat until 0 rows
```

**⚡ TL;DR:** Partition by time, archive or TTL old data, precompute rollups, delete in small batches, and shard only when needed.

**🗝️ Key mappings:**
- **Partition drop** → Instant purge
- **Batch delete** → Small transactions
- **Rollups** → Pre-aggregated tables
- **TTL** → Automatic expiry

---

### 🟢 **Q72: How do you perform schema migrations with zero downtime?**

**📘 Polished answer:**

**Principle: expand → migrate → contract** (never a breaking change in one step).

**Example: rename `name` to `full_name`**
1. **Expand:** add the new nullable column `full_name` (backward compatible).
2. **Dual-write:** the application writes both columns.
3. **Backfill** old rows **in small batches** (avoid long locks and replication lag).
4. **Switch reads** to the new column; verify.
5. **Contract:** stop writing the old column, then drop it in a later release.

**Safe practices**
- **Adding a column:** nullable or with a cheap default (metadata-only in modern Postgres 11+/MySQL 8 instant DDL).
- **Adding an index:** `CREATE INDEX CONCURRENTLY` (Postgres) / online DDL; or tools like **gh-ost**, **pt-online-schema-change** (shadow table + triggers/binlog) for MySQL.
- **Adding NOT NULL / FK constraints:** add as `NOT VALID` / unvalidated, then validate separately.
- Set **`lock_timeout`** so DDL fails fast rather than queueing and blocking all traffic.
- Make migrations **backward and forward compatible** with the running app version (rolling deploys).
- Version migrations (Flyway, Liquibase, Alembic), test on production-sized data, and keep **rollback plans**.

**⚡ TL;DR:** Expand → dual-write → backfill in batches → switch reads → contract. Use online DDL or concurrent index builds, lock timeouts, and compatible rolling deploys.

**🗝️ Key mappings:**
- **Pattern** → Expand / migrate / contract
- **Online DDL** → gh-ost, pt-osc, `CONCURRENTLY`
- **Backfill** → Small batches
- **lock_timeout** → Fail fast, don't block traffic

---

### 🟢 **Q73: Choosing data types: CHAR vs VARCHAR, DATETIME vs TIMESTAMP, DECIMAL vs FLOAT for money.**

**📘 Polished answer:**

- **CHAR(n):** fixed length, padded (good for fixed codes like country codes). **VARCHAR(n):** variable length plus a length prefix. **TEXT:** large strings (may be stored off-page).
- **Money:** ❌ **never FLOAT/DOUBLE** (binary floating point can't represent 0.1 exactly: `0.1 + 0.2 ≠ 0.3`). ✅ Use **DECIMAL(p, s)** or store **integer minor units** (cents/paise) plus a currency code.
- **Date/time:** MySQL `DATETIME` has no timezone conversion; `TIMESTAMP` is stored in UTC, converted to the session timezone, and (in MySQL) limited to the year 2038. PostgreSQL `timestamptz` stores UTC. **Best practice: store UTC, convert at the edges.**
- **Integers:** choose the smallest sufficient type, but use **BIGINT** for IDs that could grow past ~2.1 billion (INT overflow is a classic outage).
- **Boolean, ENUM, JSON/JSONB:** JSONB is great for semi-structured attributes but weak for strong constraints and heavy joins.
- **Smaller types = smaller indexes = more rows per page = faster.**
- **Collation and encoding:** use **UTF-8 (utf8mb4 in MySQL)** to support emoji and all languages. Collation affects comparisons and index usage.

**⚡ TL;DR:** DECIMAL (or integer cents) for money; store timestamps in UTC; BIGINT for IDs that may grow; utf8mb4; choose the smallest suitable types.

**🗝️ Key mappings:**
- **Money** → DECIMAL / integer cents
- **Time** → UTC (`timestamptz`)
- **IDs** → BIGINT
- **Strings** → utf8mb4, VARCHAR vs CHAR
- **FLOAT** → Never for money

---

### 🟢 **Q74: How do you store hierarchical data (trees, categories, comments) in a relational database?**

**📘 Polished answer:**

| Pattern | Idea | Pros | Cons |
|---|---|---|---|
| **Adjacency list** | `parent_id` column | Simple, easy writes | Deep queries need **recursive CTEs** (Q46) |
| **Materialized path** | Store the path string `/1/4/9/` | Subtree via `LIKE '/1/4/%'`; easy depth | Moving a subtree requires rewriting paths; path length limits |
| **Nested sets** | `lft`, `rgt` numbers | **Fast subtree reads** (`lft BETWEEN`) | **Slow writes** (renumbering) |
| **Closure table** | Table of all `(ancestor, descendant, depth)` pairs | Fast arbitrary ancestor/descendant queries; flexible moves | Extra storage (O(n × depth)) |
| **Native types** | Postgres `ltree`, SQL Server `hierarchyid` | Built-in operators | Vendor-specific |

**Choice:** adjacency list + recursive CTE is enough for most apps. Use a **closure table** for read-heavy trees with frequent subtree queries and edits. Use **nested sets** for read-mostly static trees. For graph-like traversals at scale, consider a graph DB (Q82).

**⚡ TL;DR:** Adjacency list (simple, recursive CTE), materialized path (easy subtree), nested sets (fast reads, slow writes), closure table (flexible, extra storage).

**🗝️ Key mappings:**
- **Adjacency list** → `parent_id` + recursive CTE
- **Materialized path** → `LIKE 'path%'`
- **Nested set** → lft / rgt
- **Closure table** → All ancestor-descendant pairs

---

### 🟢 **Q75: Soft delete vs hard delete, audit trails, and temporal tables.**

**📘 Polished answer:**

**Hard delete:** physically removes the row. Simple, saves space, supports GDPR "right to erasure", but is irreversible.

**Soft delete:** mark the row (`deleted_at TIMESTAMP NULL` or `is_deleted`).
- ✅ Undo and history; preserves referential integrity.
- ❌ Every query must filter it (use views / ORM default scopes); **unique constraints break** (use a **partial unique index**: `UNIQUE (email) WHERE deleted_at IS NULL`); tables grow; privacy compliance needs a later hard purge.

**Audit trails:** record who changed what and when:
- **Audit table** populated by triggers or application code (`entity, entity_id, old_value, new_value, user, timestamp`).
- **CDC / event log** (Q77) as an immutable stream.
- **Event sourcing** (Q76) stores changes as the source of truth.

**Temporal tables (SQL:2011 system-versioned):** the DB automatically keeps **row history** with validity periods (`valid_from`, `valid_to`), enabling `FOR SYSTEM_TIME AS OF '2024-01-01'` "time-travel" queries (SQL Server, MariaDB, Oracle Flashback, DB2).

**⚡ TL;DR:** Soft delete = flag for recoverability (watch the filters and unique indexes). Audit via triggers, CDC, or event sourcing. Temporal tables give built-in history and time-travel.

**🗝️ Key mappings:**
- **Soft delete** → `deleted_at` + partial unique index
- **Hard delete** → Compliance and space
- **Audit** → Triggers / CDC
- **Temporal table** → Automatic row history

---

### 🟢 **Q76: What are the Outbox pattern and Event Sourcing? How do they solve the dual-write problem?**

**📘 Polished answer:**

**Dual-write problem:** a service must update its DB **and** publish an event (Kafka). If it writes the DB then the broker, a crash between them leaves them **inconsistent**. No distributed transaction is available cheaply.

**Transactional Outbox**
1. In **one local DB transaction**, write the business change **and** insert an event row into an `outbox` table.
2. A separate **relay** (a poller or **CDC** tool such as Debezium reading the WAL/binlog) publishes outbox rows to the broker and marks them sent.
3. Delivery is **at-least-once**, so consumers must be **idempotent** (Q48).

**Event Sourcing**
- Store **every state change as an immutable event** in an append-only log; the **current state = replay of events** (with **snapshots** for speed).
- ✅ Full audit trail, time travel, easy to build new read models. ❌ Complexity, schema evolution of events, and eventual consistency of projections.
- Often paired with **CQRS** (separate write model and read models).

**⚡ TL;DR:** Outbox = write data and event atomically in the DB, then publish asynchronously (via polling or CDC). Event sourcing = the event log *is* the database of record.

**🗝️ Key mappings:**
- **Dual-write** → DB and broker can diverge
- **Outbox** → Same-transaction event row + relay
- **CDC (Debezium)** → Reads the log to publish
- **Consumer** → Must be idempotent
- **Event sourcing** → State = replay of events

---

### 🟢 **Q77: Replication internals: statement vs row-based, physical vs logical replication, and change data capture (CDC).**

**📘 Polished answer:**

**What is shipped?**
- **Statement-based (MySQL SBR):** replicates the SQL text. Compact, but **non-deterministic functions** (`NOW()`, `RAND()`, `UUID()`) can diverge.
- **Row-based (RBR):** replicates the actual **row changes**. Deterministic and the modern default; larger logs.
- **Mixed:** the server chooses.
- **Physical (WAL shipping / streaming replication, Postgres):** copies **byte-level** WAL; replicas are exact binary copies (same major version, whole cluster).
- **Logical replication:** decodes the log into **row-level logical changes**; enables **selective tables, cross-version upgrades, and heterogeneous targets**.

**MySQL mechanics:** the leader writes a **binlog**; replicas run an **I/O thread** (fetches the binlog to a relay log) and a **SQL/applier thread** (replays it, optionally in parallel). **GTIDs** identify transactions for easy failover.

**CDC (Change Data Capture):** stream a database's committed changes (from the WAL/binlog) to other systems (Kafka, search indexes, caches, warehouses): Debezium, Maxwell, AWS DMS. Benefits: no dual writes, near real-time sync, low impact on the source (see Q76, Q49).

**⚡ TL;DR:** Row-based beats statement-based for determinism. Physical replication = exact binary copy; logical = selective and flexible. CDC taps the same log to feed other systems.

**🗝️ Key mappings:**
- **SBR vs RBR** → SQL text vs row changes
- **Physical vs logical** → Bytes vs logical row changes
- **Binlog / WAL** → The replication source
- **CDC** → Log-based change streaming

---

### 🟢 **Q78: How do high availability, failover, split-brain, and leader election work? (Raft / Paxos basics)**

**📘 Polished answer:**

**High availability (HA):** the system keeps serving despite failures, using **redundancy** (replicas, multiple AZs) and **automatic failover**.

**Failover steps:** detect failure (heartbeats/health checks) → **elect** a new leader (promote the most up-to-date replica) → **reroute** clients (DNS, VIP, proxy, service discovery) → reconfigure the old leader as a follower when it returns.

**Risks**
- **Split brain:** two nodes both believe they're the leader (a network partition), so both accept writes and **data diverges**. Prevent with **quorum/majority** voting, **fencing tokens** / STONITH (kill the old leader), and leases.
- **Data loss:** with async replication, the promoted replica may lack the last writes.
- **False positives:** a slow leader flagged as dead → unnecessary failover.

**Consensus (Raft / Paxos):** a cluster of 2f + 1 nodes agrees on a **replicated log** as long as a **majority** (f + 1) is alive.
- **Raft:** **terms**, **leader election** by majority vote with randomized timeouts; the leader appends entries and commits once a **majority acknowledges**; followers' logs are forced to match the leader's.
- Used in etcd, Consul, CockroachDB, TiDB; Paxos in Spanner, Chubby.

**⚡ TL;DR:** HA = redundancy + automatic failover. Prevent split brain with majority quorum and fencing. Raft/Paxos provide safe leader election and log replication across a majority.

**🗝️ Key mappings:**
- **Split brain** → Two leaders; fix with quorum + fencing
- **Quorum** → Majority (f + 1 of 2f + 1)
- **Raft** → Terms, election, majority commit
- **Fencing token** → Rejects stale leaders

---

### 🟢 **Q79: How do Cassandra, DynamoDB, and Spanner differ in architecture?**

**📘 Polished answer:**

**Cassandra (AP, leaderless, wide-column)**
- **Peer-to-peer ring** with consistent hashing and vnodes; **gossip** for membership.
- Data modeled by **partition key** (placement) + **clustering key** (sort within partition); **query-first** modeling; no joins.
- **Tunable consistency** per query (ONE, QUORUM, ALL); write path = commit log + memtable + SSTables (LSM, Q32); **hinted handoff, read repair, Merkle-tree anti-entropy**; deletes use **tombstones**.

**DynamoDB (managed key-value/document)**
- **Partition key** (+ optional sort key); **GSI / LSI** secondary indexes; auto-scaling and on-demand capacity; single-digit-ms latency.
- **Eventually consistent reads by default** (strongly consistent optional, per read); transactions supported; watch **hot partitions** (design high-cardinality keys); **single-table design** is common.

**Spanner (NewSQL, CP)**
- **Globally distributed SQL** with **strong (external) consistency** using **TrueTime** (GPS/atomic clocks) for global timestamps; data split into **Paxos-replicated** shards; supports ACID cross-region transactions at the cost of higher write latency.

| | Cassandra | DynamoDB | Spanner |
|---|---|---|---|
| Model | Wide-column | KV/document | Relational |
| Consistency | Tunable (AP) | Eventual / strong per read | Strong (external) |
| Transactions | Limited (LWT) | Yes (limited scope) | Full ACID global |
| Ops | Self-managed | Managed | Managed |

**⚡ TL;DR:** Cassandra = tunable-consistency AP ring; DynamoDB = managed, partition-key-centric KV; Spanner = globally consistent SQL using TrueTime and Paxos.

**🗝️ Key mappings:**
- **Cassandra** → Gossip + ring + tunable quorum
- **DynamoDB** → Partition key design / hot partitions
- **Spanner** → TrueTime + Paxos
- **Tombstone** → Cassandra delete marker

---

### 🟢 **Q80: How does MongoDB work? Embedding vs referencing, indexes, aggregation, and sharding.**

**📘 Polished answer:**

- **Data model:** BSON **documents** in collections; flexible schema; a document may contain nested objects and arrays.
- **Embed vs reference**
  - **Embed** when data is **read together**, has a one-to-few relationship, and is bounded in size. One read, atomic per-document updates.
  - **Reference** (store IDs) for one-to-many with large or unbounded growth, shared data, or independent updates. Needs `$lookup` or multiple queries. Documents max out at **16 MB**.
- **Indexes:** B-tree; **compound**, **multikey** (arrays), **text**, **TTL**, **geospatial**, **partial**. Use `explain()`; apply the same equality-sort-range rule (Q31).
- **Aggregation pipeline:** stages like `$match → $group → $sort → $project → $lookup`. Put `$match` early to use indexes.
- **Replica set:** one primary + secondaries with automatic election (Raft-like); **write concern** and **read concern/preference** tune durability and consistency.
- **Sharding:** `mongos` routers + config servers + shards; choose a **shard key** (hashed for even distribution, ranged for range queries); **chunks** are balanced automatically.
- **Transactions:** multi-document ACID since 4.0 (use sparingly; model to avoid needing them).

**⚡ TL;DR:** MongoDB = flexible JSON documents. Embed for data read together; reference for unbounded or shared data. Replica sets give HA; shard keys give scale.

**🗝️ Key mappings:**
- **Embed** → Read together, bounded
- **Reference** → Unbounded or shared
- **Aggregation** → `$match` first
- **Shard key** → Hashed (even) vs ranged (range queries)

---

### 🟢 **Q81: Redis: data structures, persistence (RDB vs AOF), and common use cases.**

**📘 Polished answer:**

**Redis** is an **in-memory** data-structure store (single-threaded command execution, very fast).

**Data structures → use cases**
- **String** → cache, counters (`INCR`), distributed locks (`SET NX PX`)
- **Hash** → objects/sessions
- **List** → queues, recent items
- **Set** → unique tags, social relations
- **Sorted set (ZSET)** → **leaderboards**, rate limiters, scheduling
- **Bitmap / HyperLogLog** → flags, approximate unique counts (Q95)
- **Stream** → log/event stream with consumer groups
- **Geo, Pub/Sub**

**Persistence**
- **RDB:** periodic point-in-time **snapshots**. Compact and fast restart, but can lose data since the last snapshot.
- **AOF (append-only file):** logs every write; `fsync` policy `always / everysec / no`; larger, more durable; periodically rewritten.
- **Both** are often combined. Redis is **not** a fully durable primary DB by default.

**Scaling and HA:** **replication**, **Sentinel** (failover), **Cluster** (16,384 hash slots sharding, Q39). **Eviction policies:** `allkeys-lru`, `volatile-ttl`, etc.

**⚡ TL;DR:** Redis = in-memory structures (strings, hashes, lists, sets, ZSETs) for caching, counters, queues, leaderboards. Persistence via RDB snapshots and/or AOF; HA via Sentinel or Cluster.

**🗝️ Key mappings:**
- **ZSET** → Leaderboards
- **RDB** → Snapshots (may lose recent data)
- **AOF** → Write log (more durable)
- **Cluster** → 16,384 slots

---

### 🟢 **Q82: What are graph databases and when should you use them?**

**📘 Polished answer:**

A **graph database** stores **nodes (entities)**, **edges (relationships)**, and **properties** on both. The **property graph model** is used by Neo4j (query language **Cypher**), and **RDF/SPARQL** by triple stores. With **index-free adjacency**, each node directly references its neighbors, so **traversal cost depends on the portion of the graph visited, not the total data size**.

```cypher
MATCH (u:User {name:'Asha'})-[:FRIEND]->()-[:FRIEND]->(fof)
WHERE NOT (u)-[:FRIEND]->(fof) AND fof <> u
RETURN DISTINCT fof.name;       // friends-of-friends recommendation
```

**Why not SQL:** multi-hop relationships need many **self-joins** or recursive CTEs, which get slow and unwieldy at depth.

**Use cases:** social networks, **recommendations**, **fraud rings**, knowledge graphs, network/IT topology, access-control hierarchies, route finding.

**Avoid for:** simple CRUD, heavy aggregations or analytics over entire datasets, or when relationships are shallow (a relational DB is fine). Scaling and sharding graphs is harder.

**⚡ TL;DR:** Graph DBs make deep relationship traversals fast and natural (nodes, edges, properties). Use for social, recommendation, and fraud problems; not for bulk analytics.

**🗝️ Key mappings:**
- **Node / Edge / Property** → Graph model
- **Cypher** → Neo4j query language
- **Index-free adjacency** → Fast traversals
- **Use** → Multi-hop relationship queries

---

### 🟢 **Q83: What are time-series, columnar analytical, and vector databases?**

**📘 Polished answer:**

- **Time-series DBs (TSDB):** optimized for **timestamped, append-mostly** data (metrics, IoT, finance). Features: **time-partitioned storage, high ingest rates, compression (delta-of-delta), downsampling/retention policies, time-bucket aggregations**. Examples: **TimescaleDB** (Postgres extension), InfluxDB, Prometheus, ClickHouse.
- **Columnar analytical DBs:** Snowflake, BigQuery, Redshift, ClickHouse, Parquet/ORC formats; fast aggregations over huge data (Q33, Q34).
- **Vector databases:** store **embeddings** (high-dimensional vectors from ML models) and answer **nearest-neighbor similarity search** using **ANN (approximate nearest neighbor)** indexes such as **HNSW** and **IVF**. Used for **semantic search, recommendations, RAG** for LLMs. Examples: pgvector (Postgres extension), Pinecone, Milvus, Weaviate, Qdrant. Often combined with **metadata filtering** and hybrid keyword + vector search.

**Choosing:** use the specialized engine only when workload characteristics justify it; many needs are met by Postgres + extensions (TimescaleDB, pgvector).

**⚡ TL;DR:** TSDB = timestamp-heavy ingest with retention/downsampling; columnar = analytics; vector DB = embedding similarity search (ANN, HNSW).

**🗝️ Key mappings:**
- **TSDB** → Metrics, retention, downsampling
- **Columnar** → OLAP scans
- **Vector DB** → Embeddings + ANN (HNSW)
- **pgvector / TimescaleDB** → Postgres extensions

---

### 🟢 **Q84: What are NewSQL and HTAP databases?**

**📘 Polished answer:**

**NewSQL:** relational databases that keep **SQL + ACID** but are built to **scale out horizontally** like NoSQL. They typically use **consensus replication (Raft/Paxos)**, automatic sharding, and distributed transactions. Examples: **Google Spanner, CockroachDB, TiDB, YugabyteDB, VoltDB**.

**HTAP (Hybrid Transactional/Analytical Processing):** serve **OLTP and OLAP on the same system** without a separate ETL pipeline, often by keeping a **row store** for transactions and a **column store replica** for analytics (TiDB + TiFlash, SingleStore, Oracle in-memory option).

**Trade-offs:** higher write latency for distributed consensus, operational complexity, cost; not always needed. A well-tuned single-node Postgres/MySQL with replicas covers most workloads.

**⚡ TL;DR:** NewSQL = SQL + ACID + horizontal scale (Spanner, CockroachDB, TiDB). HTAP = one system for both transactions and analytics.

**🗝️ Key mappings:**
- **NewSQL** → Distributed SQL + ACID
- **Consensus** → Raft/Paxos replication
- **HTAP** → Row store + column replica
- **Cost** → Latency and complexity

---

### 🟢 **Q85: What is a Bloom filter and how do databases use it?**

**📘 Polished answer:**

A **Bloom filter** is a compact, **probabilistic set-membership structure**: a bit array plus k hash functions. **Add:** set k bits. **Query:** if **any** bit is 0 → the item is **definitely not present**; if all are 1 → **probably present** (false positives possible).

- ✅ **No false negatives**; tiny memory; O(k) operations.
- ❌ **False positives** (tunable via size and k); standard Bloom filters **don't support deletion** (counting Bloom filters do).

**Database uses**
- **LSM-tree stores** (Cassandra, RocksDB, HBase): skip SSTables that can't contain the key, cutting read amplification (Q32).
- **Avoiding cache penetration:** quickly reject non-existent keys before hitting the DB (Q49).
- **Distributed joins:** filter rows before shipping across the network (Bloom join).
- Duplicate detection, "username taken?" pre-checks, and Postgres `bloom` indexes.

**⚡ TL;DR:** A Bloom filter answers "definitely not" or "probably yes" in tiny memory. Databases use it to avoid needless disk reads.

**🗝️ Key mappings:**
- **False negatives** → Never
- **False positives** → Possible (tunable)
- **LSM use** → Skip SSTables
- **Cache use** → Block non-existent key lookups

---

### 🟢 **Q86: A query is slow in production. Walk through how you debug and fix it step by step.**

**📘 Polished answer:**

1. **Reproduce and measure:** find it via the **slow query log** (`long_query_time`), `pg_stat_statements`, APM traces. Note frequency × latency (a fast query run 1M times can matter more than one slow query).
2. **Look at the plan:** `EXPLAIN (ANALYZE, BUFFERS)`. Check for full scans, **estimated vs actual rows** mismatch, sorts or hash spills to disk, nested loops over big sets, and many rows removed by filters.
3. **Check the basics:** missing or unused indexes, non-sargable predicates (Q31), `SELECT *`, huge `OFFSET` (Q41), N+1 patterns (Q42), implicit type casts.
4. **Statistics and maintenance:** run `ANALYZE`; check table/index **bloat** and fragmentation (Q87, Q92).
5. **Contention:** is it the query or **waiting**? Check **locks** and blocked sessions (`pg_locks`, `SHOW ENGINE INNODB STATUS`), long-running transactions, deadlocks, and replication lag if reading from replicas.
6. **Resources:** CPU, IO, memory (buffer cache hit ratio), connection saturation, noisy neighbors.
7. **Fix:** add or adjust composite/covering indexes, rewrite the query, pre-aggregate/cache, partition, denormalize, or upgrade capacity as a last resort.
8. **Verify and guard:** compare before/after; deploy index changes safely (Q72); add monitoring and alerts to prevent regression.

> 🟡 Always check the **data-volume and parameter dependence**: a query that is fast for one tenant may be slow for another.

**⚡ TL;DR:** Measure → EXPLAIN ANALYZE → fix indexes/rewrites → check stats, locks, and resources → verify and monitor.

**🗝️ Key mappings:**
- **Find** → Slow log / pg_stat_statements
- **Diagnose** → EXPLAIN ANALYZE
- **Common causes** → Missing index, non-sargable, stale stats, locks
- **Fix then verify** → Before/after metrics

---

### 🟢 **Q87: What are index fragmentation, page splits, and fill factor?**

**📘 Polished answer:**

- **Page split:** when a B+ Tree leaf page is full and a new key must go inside it, the page splits into two, moving ~half the entries. This is **expensive** (extra I/O and logging) and leaves pages **half-empty**.
- **Fragmentation:** after many splits, deletes, and updates, **logical order ≠ physical order** (hurting sequential read-ahead) and pages are sparsely filled (**wasted space**, bigger index, lower cache efficiency).
- **Random keys** (UUIDv4) into a clustered or B+ index cause frequent splits across the tree; **monotonic keys** append to the right edge (few splits, but a **hot right edge** under heavy concurrent inserts).
- **Fill factor:** the percentage of each page filled at build time. **Lower (e.g. 70–90%)** leaves room for inserts/updates (fewer splits) at the cost of a larger index. Use lower values for **update-heavy random-key indexes**, 100% for read-only/append-only.
- **Maintenance:** `REINDEX`, `ALTER INDEX … REBUILD/REORGANIZE` (SQL Server), `OPTIMIZE TABLE` (MySQL), `pg_repack`; measure fragmentation first (`pgstattuple`, `sys.dm_db_index_physical_stats`) and avoid blind nightly rebuilds.

**⚡ TL;DR:** Page splits from random inserts cause fragmentation and wasted space; tune fill factor, prefer sequential or time-ordered keys, and rebuild indexes only when measurements justify it.

**🗝️ Key mappings:**
- **Page split** → Full page divides in two
- **Fragmentation** → Sparse and out-of-order pages
- **Fill factor** → Headroom per page
- **Cause** → Random keys (UUIDv4)

---

### 🟢 **Q88: Explain GROUP BY extensions: ROLLUP, CUBE, GROUPING SETS.**

**📘 Polished answer:**

They produce **multiple levels of aggregation** (subtotals and grand totals) in one query.

```sql
SELECT region, product, SUM(amount) AS total
FROM sales
GROUP BY ROLLUP (region, product);
```
- **ROLLUP (a, b):** hierarchical subtotals: groups `(a, b)`, `(a)`, and `()` (grand total).
- **CUBE (a, b):** **all combinations**: `(a, b)`, `(a)`, `(b)`, `()`.
- **GROUPING SETS ((a, b), (a), ())**: explicitly choose the groupings.
- **`GROUPING(col)`** returns 1 when a NULL in that column is a subtotal placeholder (not real NULL data); use it to label rows (`COALESCE` alone can confuse real NULLs).
- MySQL syntax: `GROUP BY a, b WITH ROLLUP`.

**⚡ TL;DR:** ROLLUP = hierarchical subtotals, CUBE = every combination, GROUPING SETS = custom list; use `GROUPING()` to tell subtotal NULLs from real NULLs.

**🗝️ Key mappings:**
- **ROLLUP** → Subtotals up the hierarchy
- **CUBE** → All combinations
- **GROUPING SETS** → Explicit groupings
- **GROUPING()** → Detects subtotal rows

---

### 🟢 **Q89: How do you pivot data and use conditional aggregation (CASE)?**

**📘 Polished answer:**

**Conditional aggregation** works in every database and is the most portable way to **pivot** rows into columns:
```sql
SELECT product,
       SUM(CASE WHEN month = 'Jan' THEN amount ELSE 0 END) AS jan,
       SUM(CASE WHEN month = 'Feb' THEN amount ELSE 0 END) AS feb,
       COUNT(CASE WHEN status = 'RETURNED' THEN 1 END)      AS returns
FROM sales
GROUP BY product;
```
- `COUNT(CASE WHEN … THEN 1 END)` counts only matching rows (CASE returns NULL otherwise, which COUNT ignores).
- PostgreSQL also has `FILTER`: `SUM(amount) FILTER (WHERE month='Jan')`.
- SQL Server/Oracle have `PIVOT` / `UNPIVOT`. Dynamic pivots (unknown columns) need dynamic SQL.
- **Unpivot** (columns → rows): `UNION ALL`, `CROSS APPLY VALUES`, or `UNNEST`.

**CASE** is also used for custom ordering, bucketing (`CASE WHEN age < 18 THEN 'minor' …`), and safe division (`x / NULLIF(y, 0)`).

**⚡ TL;DR:** Pivot with `SUM(CASE WHEN … THEN … END)` grouped by the row key; `FILTER` and `PIVOT` are dialect-specific alternatives.

**🗝️ Key mappings:**
- **Pivot** → `SUM(CASE …) GROUP BY`
- **Count matching** → `COUNT(CASE WHEN … THEN 1 END)`
- **Postgres** → `FILTER (WHERE …)`
- **Safe divide** → `NULLIF(y, 0)`

---

### 🟢 **Q90: Solve common SQL interview patterns: top-N per group, running totals, gaps and islands (consecutive days), median, and year-over-year growth.**

**📘 Polished answer:**

**1. Top-N per group**
```sql
SELECT * FROM (
  SELECT *, DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) rk
  FROM employees) t
WHERE rk <= 3;
```

**2. Running total**
```sql
SELECT dt, amount, SUM(amount) OVER (ORDER BY dt) AS running_total FROM sales;
```

**3. Gaps and islands: users with consecutive login days**
```sql
WITH d AS (
  SELECT DISTINCT user_id, login_date FROM logins
), g AS (
  SELECT user_id, login_date,
         login_date - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) * INTERVAL '1 day' AS grp
  FROM d
)
SELECT user_id, MIN(login_date) AS start_date, MAX(login_date) AS end_date, COUNT(*) AS streak
FROM g GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```
(Idea: consecutive dates minus their row numbers yield a constant "group key".)

**4. Median**
```sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) FROM employees;  -- Postgres/Oracle
```

**5. Year-over-year / month-over-month growth**
```sql
SELECT month, revenue,
       revenue - LAG(revenue) OVER (ORDER BY month) AS change,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / NULLIF(LAG(revenue) OVER (ORDER BY month), 0), 2) AS pct_growth
FROM monthly_revenue;
```

**6. Users who purchased in two consecutive months, or the first order per user:** `ROW_NUMBER() … WHERE rn = 1`, or `MIN(order_date)` grouped by user.

**⚡ TL;DR:** Window functions (`ROW_NUMBER`, `DENSE_RANK`, `LAG`, running `SUM`) solve most patterns; for consecutive sequences use the **value minus ROW_NUMBER** trick.

**🗝️ Key mappings:**
- **Top-N per group** → `DENSE_RANK() PARTITION BY`
- **Running total** → `SUM() OVER (ORDER BY)`
- **Consecutive streak** → date − ROW_NUMBER
- **Median** → `PERCENTILE_CONT(0.5)`
- **Growth** → `LAG` + `NULLIF`

---

### 🟢 **Q91: MySQL (InnoDB) vs PostgreSQL: key architectural differences.**

**📘 Polished answer:**

| Aspect | **MySQL (InnoDB)** | **PostgreSQL** |
|---|---|---|
| Table storage | **Clustered** by primary key (index-organized) | **Heap** + separate indexes (TID pointers) |
| Secondary index points to | **Primary key** (extra lookup) | Heap tuple ID |
| MVCC | **Undo logs** store old versions; table holds the latest | **Multiple tuple versions in the heap**; cleaned by **VACUUM** |
| Default isolation | Repeatable Read (gap locks) | Read Committed |
| Serializable | Locking-based | **SSI** (optimistic, serializable snapshot isolation) |
| Features | Simpler, widely used for web OLTP | Richer: JSONB, arrays, GIN/GiST/BRIN, CTEs, window functions (since 8.0 in MySQL), extensions (PostGIS, pgvector), partial indexes, transactional DDL |
| Replication | Binlog (async/semi-sync, Group Replication) | WAL streaming (physical) + logical replication |
| Concurrency model | Threads | Process-per-connection (use pgbouncer) |

**Implications:** InnoDB's PK choice is critical (every secondary index carries it, so keep PKs small and sequential). Postgres needs **vacuum tuning**, and updates create new tuple versions (HOT updates mitigate index churn).

**⚡ TL;DR:** InnoDB = clustered PK + undo-log MVCC; PostgreSQL = heap + in-table versions + VACUUM, with a richer feature set (extensions, JSONB, SSI, transactional DDL).

**🗝️ Key mappings:**
- **InnoDB** → Clustered PK, undo logs
- **Postgres** → Heap, VACUUM, SSI
- **Secondary index (InnoDB)** → Stores the PK
- **Postgres extras** → JSONB, extensions, transactional DDL

---

### 🟢 **Q92: PostgreSQL MVCC internals: dead tuples, VACUUM, bloat, and transaction ID wraparound.**

**📘 Polished answer:**

- Each row version (**tuple**) has hidden `xmin` (the creating transaction ID) and `xmax` (the deleting/updating transaction ID). A snapshot determines which versions are visible.
- **UPDATE** = mark the old tuple dead + insert a new one. **DELETE** = set `xmax`. Dead tuples remain until cleaned up.
- **VACUUM** reclaims dead tuples for reuse (doesn't shrink the file; `VACUUM FULL` rewrites the table with an exclusive lock), updates the **visibility map** (enables index-only scans) and the **free-space map**, and freezes old tuples. **Autovacuum** runs it automatically; tune thresholds for hot tables.
- **Bloat:** dead space accumulates when vacuum can't keep up, or when **long-running transactions** / idle-in-transaction sessions / abandoned replication slots **hold back the cleanup horizon**. Result: bigger tables and indexes, slower scans.
- **HOT updates** (heap-only tuples) avoid index updates when no indexed column changes and the page has room (use a lower fillfactor).
- **Transaction ID wraparound:** XIDs are 32-bit; old tuples must be **frozen** before the counter wraps, or the database goes read-only to protect data. Monitor `age(datfrozenxid)` and make sure autovacuum isn't blocked.

**⚡ TL;DR:** Postgres keeps old row versions in the table; **VACUUM** reclaims them. Long transactions block cleanup and cause bloat; monitor autovacuum and XID age.

**🗝️ Key mappings:**
- **xmin / xmax** → Row version visibility
- **VACUUM** → Reclaim dead tuples + freeze
- **Bloat cause** → Long transactions, slow autovacuum
- **HOT update** → No index change needed

---

### 🟢 **Q93: How is database security implemented? (AuthN/AuthZ, RBAC, GRANT/REVOKE, encryption, row-level security, auditing)**

**📘 Polished answer:**

- **Authentication:** who are you (passwords with strong hashing, certificates, IAM/Kerberos/SSO, MFA for admins).
- **Authorization:** what can you do: `GRANT SELECT ON orders TO analyst;` `REVOKE …;`. Use **RBAC** (roles → privileges → users) and **least privilege** (separate users for app, migrations, read-only analytics; the app user should not be a superuser).
- **Row-level / column-level security:** Postgres **RLS policies**, views exposing only allowed rows/columns; **dynamic data masking** for sensitive fields.
- **Encryption:** **in transit** (TLS), **at rest** (TDE / disk encryption), **column-level / application-level** for highly sensitive data (cards, PII), with keys in a **KMS/HSM**, never beside the data.
- **Protect against injection:** parameterized queries (Q43).
- **Auditing and monitoring:** log logins, privilege changes, DDL and sensitive reads; alerting for anomalies.
- **Operational hygiene:** network isolation (private subnets, firewall rules), patching, secrets rotation, encrypted backups, **passwords never stored in plaintext** (bcrypt/argon2 for application users).
- **Compliance:** GDPR (erasure, consent, minimization), PCI-DSS (card data), HIPAA.

**⚡ TL;DR:** Authenticate, authorize with least-privilege roles, encrypt in transit and at rest, restrict rows/columns, audit, and parameterize queries.

**🗝️ Key mappings:**
- **GRANT/REVOKE** → Permissions
- **RBAC** → Roles bundle privileges
- **TLS / TDE** → Transit / at-rest encryption
- **RLS** → Per-row access policies
- **Least privilege** → App user isn't admin

---

### 🟢 **Q94: How do you design multi-tenancy in a database?**

**📘 Polished answer:**

| Model | Description | Pros | Cons |
|---|---|---|---|
| **Shared database, shared schema** (`tenant_id` column) | All tenants in the same tables | Cheapest, simplest ops, scales to many tenants | **Risk of data leaks** (every query must filter), noisy neighbors, hard per-tenant restore |
| **Shared DB, schema per tenant** | One schema per tenant | Better isolation, easier per-tenant customization | Migration complexity across thousands of schemas, catalog bloat |
| **Database per tenant** | A separate DB per tenant | Strongest isolation, per-tenant backup/restore, compliance, easy to move big tenants | Highest cost and ops overhead |

**Best practices:** enforce isolation **in the database**: **Row-Level Security** policies, mandatory `tenant_id` in every PK/unique/index (leading column), and ORM global filters. Make **tenant_id part of the shard key** for horizontal scale. Handle **noisy neighbors** (quotas, rate limits, dedicated shards for large customers). Hybrid is common: pooled for small tenants, siloed for enterprise customers.

**⚡ TL;DR:** Shared schema (cheap, needs strict filtering/RLS), schema-per-tenant (middle), DB-per-tenant (strongest isolation, costly). Put `tenant_id` first in indexes and enforce it with RLS.

**🗝️ Key mappings:**
- **Shared schema** → `tenant_id` + RLS
- **Schema per tenant** → Medium isolation
- **DB per tenant** → Max isolation, high cost
- **Noisy neighbor** → Quotas / dedicated shards

---

### 🟢 **Q95: How do you handle counters at scale (likes, views, inventory)? Hot rows, sharded counters, and approximate counts (HyperLogLog).**

**📘 Polished answer:**

**Problem:** `UPDATE posts SET likes = likes + 1` on a viral post creates a **hot row**: every update takes the same row lock, so writes serialize and throughput collapses.

**Solutions**
- **Atomic in-memory counters** (Redis `INCR`) with **periodic batch flush** to the DB. Accept a small loss window, or log events to a stream.
- **Sharded counters:** split one counter into N sub-counters (`counter_id, shard 0..N-1`); a write picks a random shard; a read sums them. Spreads lock contention.
- **Append-only events + async aggregation:** insert a "like" event row (cheap, no contention) and aggregate in the background / materialize counts (Q23).
- **Exact `COUNT(*)` is expensive** on huge tables (needs a scan in Postgres; InnoDB also scans). Maintain **precomputed counts**, use approximate counts (`pg_class.reltuples`, `EXPLAIN` estimates), or cache them.
- **Unique visitors:** use **HyperLogLog** (Redis `PFADD / PFCOUNT`): estimates the **cardinality of distinct elements in a few KB with ~1% error**, mergeable across nodes.
- **Dedup:** to avoid double-likes, keep `UNIQUE(user_id, post_id)` (Q48).

**⚡ TL;DR:** Avoid single hot-row counters: use Redis counters, sharded counters, or event aggregation; use HyperLogLog for approximate distinct counts; precompute rather than `COUNT(*)`.

**🗝️ Key mappings:**
- **Hot row** → Lock contention on one row
- **Sharded counter** → N sub-counters, sum on read
- **Redis INCR + flush** → Fast, eventual
- **HyperLogLog** → Approximate unique counts

---

### 🟢 **Q96: How does full-text search work in a database vs a dedicated engine like Elasticsearch?**

**📘 Polished answer:**

**Inverted index:** maps each **term → list of documents (postings)** containing it, with positions and frequencies. Pipeline: **tokenize → lowercase → remove stop words → stem/lemmatize → index**. Queries use **TF-IDF / BM25** relevance scoring, phrase and proximity search, fuzzy matching, and facets.

**In-database FTS:** PostgreSQL (`tsvector` + **GIN** index, `to_tsquery`, `ts_rank`), MySQL `FULLTEXT` indexes (`MATCH … AGAINST`), SQL Server Full-Text Search.
```sql
CREATE INDEX idx_fts ON articles USING GIN (to_tsvector('english', body));
SELECT title FROM articles WHERE to_tsvector('english', body) @@ to_tsquery('database & index');
```
`LIKE '%word%'` can't use a normal B+ tree index and is slow.

**Elasticsearch / OpenSearch / Solr (Lucene-based):** better relevance tuning, analyzers, fuzzy/typo tolerance, autocomplete, faceting, aggregations, and **horizontal scaling**. Trade-off: **another system to operate**, **eventual consistency** (data must be synced from the primary DB via CDC/outbox; Q76, Q77), and it's not a system of record.

**Choose:** in-DB FTS for modest needs and simplicity; a search engine for rich search UX at scale.

**⚡ TL;DR:** Full-text search uses an inverted index (term → documents). Postgres/MySQL have built-in FTS; Elasticsearch offers richer relevance and scale but needs sync and extra operations.

**🗝️ Key mappings:**
- **Inverted index** → Term → document list
- **Postgres FTS** → `tsvector` + GIN
- **Ranking** → TF-IDF / BM25
- **ES trade-off** → Extra system + eventual consistency

---

### 🟢 **Q97: How do you load or modify data in bulk efficiently?**

**📘 Polished answer:**

- **Use bulk loaders:** PostgreSQL `COPY`, MySQL `LOAD DATA INFILE`, SQL Server `BULK INSERT`/`bcp`, Oracle SQL*Loader; typically **10 to 100× faster** than row-by-row inserts.
- **Batch inserts:** multi-row `INSERT … VALUES (…),(…),…` (hundreds to thousands per statement), or JDBC `addBatch` / `rewriteBatchedStatements`. Avoid one transaction per row.
- **Transactions:** wrap batches in a transaction (commit every N thousand rows, not every row; not one giant transaction either).
- **Indexes and constraints:** for huge initial loads, **drop or disable secondary indexes/constraints, load, then rebuild** (faster than maintaining them per row).
- **Other tuning:** temporarily relax durability settings only for disposable loads (e.g. `UNLOGGED` tables), load **sorted by primary key** (fewer page splits), parallelize by partition, and run `ANALYZE` afterwards.
- **Large updates/deletes:** chunk with `LIMIT` and short transactions (Q71); prefer set-based statements or `MERGE`/`UPDATE … FROM` over per-row loops.
- **Streaming ingestion:** use queues and micro-batches; idempotent loads with UPSERT (Q48).

**⚡ TL;DR:** Use native bulk-load tools or multi-row batch inserts in moderately sized transactions; defer index and constraint maintenance for big loads; chunk large updates and deletes.

**🗝️ Key mappings:**
- **COPY / LOAD DATA** → Fastest ingestion
- **Batch size** → Hundreds to thousands per statement
- **Big load** → Drop indexes, load, rebuild
- **Big update** → Chunked, short transactions

---

### 🟢 **Q98: Which metrics do you monitor for a production database?**

**📘 Polished answer:**

**Golden signals for a DB**
- **Latency:** query latency **percentiles (p50/p95/p99)**, not just averages.
- **Throughput:** QPS/TPS, reads vs writes.
- **Errors:** failed queries, deadlocks, timeouts, replication errors.
- **Saturation:** CPU, memory, **disk IOPS and latency**, network, **connection count vs max_connections**, pool wait times.

**DB-specific**
- **Buffer/cache hit ratio**, disk reads vs cache reads.
- **Slow queries** and top queries by total time.
- **Locks:** lock waits, blocked sessions, long-running and idle-in-transaction sessions, deadlock count.
- **Replication lag** (seconds/bytes), replica health.
- **Storage:** disk usage and growth rate, WAL/binlog volume, table and index **bloat**, autovacuum progress and XID age.
- **Backups:** last successful backup, restore tests, PITR window.
- **Checkpoint/flush activity**, temp-file usage (sorts spilling to disk).

**Practice:** set **alerts on symptoms** (latency, errors, lag, disk-full forecast), keep dashboards (Prometheus + Grafana, CloudWatch, Datadog), and use query-level observability (`pg_stat_statements`, Performance Schema).

**⚡ TL;DR:** Watch latency percentiles, throughput, errors, saturation (CPU/IO/connections), cache hit ratio, locks, replication lag, storage growth, and backup health.

**🗝️ Key mappings:**
- **p99 latency** → User-visible slowness
- **Connections vs max** → Saturation
- **Replication lag** → Stale replicas
- **Idle-in-transaction** → Blocks cleanup and locks
- **Backups** → Verify restores, not just jobs

---

### 🟢 **Q99: ORM vs raw SQL, and how do application-level transactions work (e.g., Spring `@Transactional`, propagation, pitfalls)?**

**📘 Polished answer:**

**ORM (Hibernate/JPA, Django ORM, SQLAlchemy, Prisma)**
- ✅ Productivity, mapping, migrations, portability, built-in injection safety, change tracking.
- ❌ **N+1 problems** (Q42), hidden inefficient SQL, leaky abstractions, hard to express complex reporting queries.
- **Guideline:** use the ORM for CRUD; drop to **raw/native SQL or query builders** for complex, performance-critical queries; always **inspect generated SQL**.

**Application-level transactions (Spring example)**
- `@Transactional` on a service method wraps it in a DB transaction: **commit on success, rollback on runtime exceptions** (checked exceptions don't roll back by default; use `rollbackFor`).
- **Propagation:** `REQUIRED` (default: join the existing or create new), `REQUIRES_NEW` (suspend the current and run in a separate transaction), `NESTED` (savepoint), `SUPPORTS`, `MANDATORY`, `NEVER`, `NOT_SUPPORTED`.
- `isolation` and `readOnly = true` (hint for optimization/routing to replicas).

**Common pitfalls**
- **Self-invocation:** calling a `@Transactional` method from another method **in the same class** bypasses the proxy, so there is **no transaction**.
- `@Transactional` on **private** methods doesn't work (proxy-based).
- **Long transactions** that include remote calls or user waits: they hold connections and locks (pool exhaustion).
- **Swallowing exceptions** inside the method prevents rollback.
- **Lazy loading outside a session** (`LazyInitializationException`) and the "open session in view" anti-pattern.
- Mixing external side effects (email, Kafka) inside a DB transaction: use the Outbox pattern (Q76).

**⚡ TL;DR:** ORM for productivity, raw SQL for hot or complex queries. With declarative transactions, mind propagation, rollback rules, self-invocation, and keeping transactions short.

**🗝️ Key mappings:**
- **REQUIRED / REQUIRES_NEW** → Join vs new transaction
- **Rollback default** → Runtime exceptions only
- **Self-invocation** → Proxy bypassed, no transaction
- **ORM risk** → N+1 and hidden SQL

---

### 🟢 **Q100: How do you choose the right database for a given system? (Decision framework + worked examples)**

**📘 Polished answer:**

**Framework: ask these in order**
1. **Data shape and relationships:** relational with joins → SQL; hierarchical documents → document DB; graph traversals → graph DB; time-stamped metrics → TSDB; embeddings → vector DB.
2. **Access patterns:** point lookups by key, range scans, ad-hoc analytics, full-text, geo, multi-hop traversals?
3. **Consistency and transaction needs:** money/inventory → ACID; feeds/likes → eventual is fine (Q11, Q37).
4. **Scale:** data volume, read/write QPS, growth, **write-heavy → LSM-based stores**; **geo-distributed → NewSQL / multi-region**.
5. **Latency targets:** sub-ms cache vs 100 ms OLTP vs minutes OLAP.
6. **Operational factors:** team expertise, managed-service availability, cost, backup/HA, ecosystem, vendor lock-in.
7. **Start simple:** *PostgreSQL covers an enormous range*; add specialized stores only when a measured need arises (polyglot persistence).

**Worked examples**

| System | Choice | Why |
|---|---|---|
| **E-commerce orders/payments** | PostgreSQL/MySQL | ACID, joins, constraints (Q30) |
| **Session store / cache / rate limiter** | Redis | Sub-ms KV, TTL (Q49, Q81) |
| **Product search** | Elasticsearch (synced from the primary DB via CDC) | Relevance, facets (Q96) |
| **Chat messages / activity feed at huge scale** | Cassandra / DynamoDB | Write-heavy, partitioned by user/conversation (Q79) |
| **Social graph / fraud detection** | Neo4j (or Postgres at small scale) | Multi-hop traversal (Q82) |
| **IoT metrics / monitoring** | TimescaleDB / InfluxDB | Time-series ingest + retention (Q83) |
| **Analytics / BI** | Snowflake / BigQuery / ClickHouse | Columnar OLAP (Q34) |
| **Global financial ledger** | Spanner / CockroachDB | Strong consistency, multi-region (Q84) |
| **URL shortener** | Key-value (DynamoDB/Redis) + counter/ID service | Simple lookups by key, massive reads |

**How to present it in an interview:** state requirements and assumptions, list candidate databases, **justify with access patterns, consistency, and scale**, mention trade-offs, and say how you'd evolve the design (read replicas → cache → sharding).

**⚡ TL;DR:** Pick by data shape, access patterns, consistency, scale, and ops capacity. Default to a relational database, then add specialized stores (cache, search, TSDB, graph, OLAP) only when requirements demand it.

**🗝️ Key mappings:**
- **Transactions / joins** → PostgreSQL / MySQL
- **Cache / sessions** → Redis
- **Massive write throughput** → Cassandra / DynamoDB
- **Search** → Elasticsearch
- **Analytics** → Columnar warehouse
- **Global strong consistency** → Spanner / CockroachDB

---

# ✅ **Quick Revision Cheat Sheet (Last-Hour Review)**

| Priority | Must-nail topics |
|---|---|
| 🔴 **Top 10** | ACID · Indexing (B+ Tree, clustered, composite) · Normalization (1NF–BCNF) · Joins · Isolation levels & anomalies · Keys · SQL vs NoSQL · Locking / 2PL / MVCC · Deadlocks · EXPLAIN & optimization |
| 🟠 **11–25** | CAP/BASE · DDL/DML/TCL & DELETE vs TRUNCATE vs DROP · WHERE vs HAVING · Nth highest salary · Duplicates · EXISTS/IN/NULL trap · Window functions · Sharding vs partitioning vs replication · WAL/recovery · Constraints · Views · Triggers · ER modeling |
| 🟡 **26–50** | Set operators · Functional dependencies & decomposition · Serializability · Schema design · Index pitfalls · LSM vs B+ · OLTP/OLAP · Optimistic vs pessimistic locking · 2PC/Saga · Quorums · Consistent hashing · Join algorithms · Pagination · N+1 & pooling · SQL injection · NULL logic · Caching · Backups |
| 🟢 **51–100** | Internals (buffer pool, ARIES, gap locks, SI/write skew) · Specialized stores (Mongo, Redis, Cassandra, graph, vector) · Production topics (migrations, bloat, monitoring, multi-tenancy, security) · Advanced SQL patterns · DB selection framework |

> **Pro tip for interviews:** For every answer, state **definition → how it works → trade-offs → a real example**. Mention what you would *measure* before optimizing.

**Good luck with your interviews!** 🚀
