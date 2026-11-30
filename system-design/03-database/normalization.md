# System Design: Normalization

> Part of the [System Design](../index.md) series.

---

## What Normalization Is

Normalization is the process of organizing a relational database schema to reduce redundancy and prevent update anomalies. It works by decomposing tables until each table stores facts about exactly one thing.

**Update anomaly:** a user's city stored in 100 order rows — updating it requires 100 UPDATEs. Miss one and the data is inconsistent.

**Deletion anomaly:** deleting the last order for a customer deletes the customer's city too, if city lived only in the order table.

**Insertion anomaly:** you can't record a supplier's details until they have at least one supplied product, if supplier info lives in the product table.

Normalization fixes these by putting data in one canonical place.

---

## Normal Forms

### First Normal Form (1NF)

**Rule:** no repeating groups; each cell holds a single atomic value.

**Violation:**
```
orders: id | products
        1  | "laptop, mouse, keyboard"   ← comma-separated list in one cell
```

**1NF:**
```
order_items: order_id | product
             1        | laptop
             1        | mouse
             1        | keyboard
```

Each cell holds one value. Queries can now filter on individual products.

### Second Normal Form (2NF)

**Rule:** in 1NF, plus every non-key column depends on the **whole** primary key — not just part of it.

Applies only when the primary key is composite (multiple columns).

**Violation:** `order_items(order_id, product_id, product_name)` — `product_name` depends only on `product_id`, not on `order_id`. Partial dependency.

**2NF:** split into `order_items(order_id, product_id, qty)` and `products(product_id, product_name)`.

### Third Normal Form (3NF)

**Rule:** in 2NF, plus no non-key column depends on another non-key column (no transitive dependency).

**Violation:**
```
employees(emp_id, dept_id, dept_name)
```
`dept_name` depends on `dept_id`, which depends on `emp_id`. Transitive dependency — `dept_name` doesn't directly depend on the PK.

**3NF:** split into `employees(emp_id, dept_id)` and `departments(dept_id, dept_name)`.

**Mnemonic:** a non-key column must depend on "the key, the whole key, and nothing but the key."

### Boyce-Codd Normal Form (BCNF)

A stricter version of 3NF. Every determinant must be a candidate key. Handles edge cases with overlapping composite candidate keys that 3NF misses.

**Practical rule:** if you're in 3NF and you have no overlapping composite candidate keys, you're automatically in BCNF. BCNF is relevant mainly for tables with multiple candidate keys that share columns.

### 4NF and 5NF

4NF deals with multi-valued dependencies (independent repeating attributes). 5NF deals with join dependencies. Rarely applied in practice.

---

## Normal Forms Summary

| Normal Form | What It Eliminates |
|---|---|
| 1NF | Repeating groups, non-atomic cells |
| 2NF | Partial dependencies (on part of composite key) |
| 3NF | Transitive dependencies (non-key → non-key) |
| BCNF | All non-trivial dependencies where the LHS isn't a superkey |

---

## When to Denormalize

Normalization optimizes for data integrity. But fully normalized schemas can be slow to query — JOINs are expensive at scale.

**Denormalization** deliberately introduces redundancy to improve read performance:

- **Pre-computed aggregates:** store `order_count` on the user row instead of counting on every request.
- **Materialized views:** a database-maintained denormalized snapshot of a complex query.
- **Embedding in NoSQL:** document databases often embed related data (address in the user document) to avoid joins entirely.
- **Read replicas with derived columns:** add denormalized columns to the replica schema for reporting workloads.

**Rule of thumb:** normalize first, denormalize where profiling shows it's needed. Premature denormalization creates correctness bugs.

---

## Keys

**Primary key:** unique identifier for each row. Can be:
- **Auto-increment integer:** simple, small, sequential (friendly to B+tree indexes). Can expose record counts (enumerable). Bad for distributed systems (conflicts when merging shards).
- **UUID (v4):** random, globally unique, no central coordination needed. 128 bits → larger indexes, random insertion causes B+tree page splits (write amplification). UUID v7 adds timestamp prefix for sortable sequential UUIDs.

**Natural key:** a key from the real world (SSN, email, ISBN). Avoid — they change (email changes, ISBN gets reprinted), which cascades to foreign keys.

**Surrogate key:** a meaningless generated identifier (auto-increment, UUID). Stable — the domain can change without touching the key.

**Composite key:** multiple columns as the PK. Meaningful in join tables (`user_id + post_id` as PK of a `likes` table). Triggers 2NF analysis.

**Foreign key:** a column that references a primary key in another table. The database enforces referential integrity — you can't insert a row with a foreign key value that doesn't exist in the referenced table, and you can't delete a referenced row without handling the dependents (CASCADE, SET NULL, RESTRICT).
