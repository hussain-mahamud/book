# 📘 Volume 6 — Database

> Databases dominate written exams and viva for IT/AP posts. Normalization, joins, ACID, and keys are guaranteed. This volume also delivers **100 practice SQL questions** with answers.

## Table of Contents
1. [DBMS & RDBMS](#1-dbms--rdbms)
2. [Data Models & Architecture](#2-data-models--architecture)
3. [Keys](#3-keys)
4. [ER Diagram & Relationships](#4-er-diagram--relationships)
5. [Relational Model & Algebra](#5-relational-model--algebra)
6. [Normalization](#6-normalization)
7. [SQL Overview (DDL/DML/DCL/TCL)](#7-sql-overview)
8. [SQL Queries in Depth](#8-sql-queries-in-depth)
9. [Joins](#9-joins)
10. [Group By, Having, Aggregates, Subqueries](#10-group-by-having-aggregates-subqueries)
11. [Views, Indexes, Stored Procedures, Functions, Triggers](#11-views-indexes-procedures-functions-triggers)
12. [Transactions & ACID](#12-transactions--acid)
13. [Concurrency, Locks & Deadlock](#13-concurrency-locks--deadlock)
14. [Query Optimization & Execution Plan](#14-query-optimization--execution-plan)
15. [NoSQL, CAP, Replication, Sharding](#15-nosql-cap-replication-sharding)
16. [PostgreSQL / MySQL / MongoDB](#16-postgresql--mysql--mongodb)
17. [100 Practice SQL Questions](#-100-practice-sql-questions)
18. [Chapter Question Bank](#-chapter-question-bank)
19. [Cheat Sheet](#-cheat-sheet)
20. [Revision Notes](#-revision-notes)

---

## 1. DBMS & RDBMS

- **Database:** an organized collection of related data.
- **DBMS (Database Management System):** software to store, retrieve, and manage data (MySQL, Oracle, MongoDB).
- **RDBMS (Relational DBMS):** stores data in **tables (relations)** with rows and columns, enforcing relationships and constraints; based on E.F. Codd's relational model (MySQL, PostgreSQL, Oracle, SQL Server).

**File system vs DBMS:**
| File System | DBMS |
|-------------|------|
| Data redundancy | Controlled redundancy |
| No relationships | Relationships enforced |
| Weak security | Strong security & access control |
| No concurrency control | Concurrency, transactions |
| Hard to query | Powerful query language (SQL) |

**DBMS vs RDBMS:** RDBMS stores in tables with keys/relationships and follows **Codd's rules**; DBMS may store data as files with no relations. RDBMS supports normalization & ACID.

---

## 2. Data Models & Architecture

**Data models:** Hierarchical (tree), Network (graph), **Relational (tables)**, Object-oriented, Document (NoSQL).

**Three-Schema (ANSI-SPARC) Architecture:**
```
┌──────────────────────────────┐
│ External / View level (users)│  what each user sees
├──────────────────────────────┤
│ Conceptual / Logical level   │  overall structure, tables, relationships
├──────────────────────────────┤
│ Internal / Physical level    │  how data is stored on disk
└──────────────────────────────┘
```
- **Data independence:** logical (change conceptual without changing views) & physical (change storage without changing logical).
- **Schema** = structure (design); **Instance** = actual data at a moment.

---

## 3. Keys

| Key | Definition |
|-----|-----------|
| **Super key** | Any set of attributes that **uniquely** identifies a row |
| **Candidate key** | A **minimal** super key (no redundant attribute) |
| **Primary key** | The chosen candidate key; **unique + NOT NULL** |
| **Alternate key** | Candidate keys not chosen as primary |
| **Foreign key** | Attribute referencing the primary key of another table (enforces referential integrity) |
| **Composite key** | Primary key made of ≥2 columns |
| **Unique key** | Unique values but **allows one NULL** |

> **Exam hierarchy:** Super key ⊇ Candidate key ⊇ Primary key. Primary key: **unique + NOT NULL**; Unique key allows a NULL.

**Integrity constraints:**
- **Entity integrity:** primary key can't be NULL.
- **Referential integrity:** foreign key must match an existing primary key (or be NULL).
- **Domain integrity:** values must be of the correct type/range.

---

## 4. ER Diagram & Relationships

**Entity-Relationship** model — visualizes the database design.
- **Entity** (rectangle) — a real-world object (Student).
- **Attribute** (ellipse) — a property (name). Types: simple, composite, derived (dashed), multivalued (double), key (underlined).
- **Relationship** (diamond) — association between entities (enrolls).

**Cardinality:**
```
1:1   one-to-one    (Person — Passport)
1:N   one-to-many   (Department — Employees)
M:N   many-to-many  (Students — Courses)  → resolved with a junction table
```
- **Weak entity** (double rectangle): can't be uniquely identified without a parent (identifying relationship).

---

## 5. Relational Model & Algebra

- **Relation** = table; **Tuple** = row; **Attribute** = column; **Degree** = number of columns; **Cardinality** = number of rows; **Domain** = allowed values.

**Relational algebra operators (procedural):**
| Operator | Symbol | Meaning |
|----------|--------|---------|
| Selection | σ | Filter rows (WHERE) |
| Projection | π | Choose columns |
| Union | ∪ | Combine (same schema) |
| Intersection | ∩ | Common rows |
| Difference | − | Rows in A not in B |
| Cartesian product | × | All combinations |
| Join | ⋈ | Combine on condition |
| Rename | ρ | Rename relation/attribute |

---

## 6. Normalization

**Definition:** organizing tables to **reduce redundancy** and avoid **anomalies** (insertion, deletion, update).

**Functional dependency (FD):** A → B means B is determined by A.
- **Partial dependency:** non-key attribute depends on **part** of a composite key.
- **Transitive dependency:** non-key attribute depends on another non-key attribute.

| Form | Rule |
|------|------|
| **1NF** | Atomic values, no repeating groups (each cell single value) |
| **2NF** | 1NF + **no partial dependency** (full dependence on the whole primary key) |
| **3NF** | 2NF + **no transitive dependency** (non-key attrs depend only on the key) |
| **BCNF** | 3NF + every determinant is a candidate key (stricter 3NF) |
| **4NF** | BCNF + no multivalued dependency |
| **5NF** | 4NF + no join dependency |

**Memory trick:** *"1 = atomic, 2 = no partial, 3 = no transitive, BCNF = every determinant is a key."*

**Anomalies avoided:**
- **Insertion anomaly:** can't add data without unrelated data.
- **Deletion anomaly:** deleting a row loses unintended data.
- **Update anomaly:** must update the same value in many places.

**Denormalization:** deliberately adding redundancy for **read performance** (fewer joins), at the cost of write complexity.

> **Exam:** 2NF removes **partial**, 3NF removes **transitive** dependency. BCNF handles edge cases 3NF misses.

---

## 7. SQL Overview

**SQL (Structured Query Language)** — standard language for RDBMS. Sub-languages:

| Category | Purpose | Commands |
|----------|---------|----------|
| **DDL** (Data Definition) | Define structure | `CREATE, ALTER, DROP, TRUNCATE, RENAME` |
| **DML** (Data Manipulation) | Modify data | `INSERT, UPDATE, DELETE, SELECT`* |
| **DCL** (Data Control) | Permissions | `GRANT, REVOKE` |
| **TCL** (Transaction Control) | Transactions | `COMMIT, ROLLBACK, SAVEPOINT` |
| **DQL** (Data Query) | Retrieve | `SELECT` |

> **Exam classic:** `DELETE` vs `TRUNCATE` vs `DROP`:
> | | DELETE | TRUNCATE | DROP |
> |-|--------|----------|------|
> | Type | DML | DDL | DDL |
> | Removes | Rows (with WHERE) | All rows | Whole table |
> | Rollback | Yes | No (auto-commit) | No |
> | WHERE | Yes | No | No |
> | Speed | Slow | Fast | Fast |
> | Structure | Kept | Kept | Removed |

---

## 8. SQL Queries in Depth

```sql
-- CREATE
CREATE TABLE Student (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    age INT CHECK (age > 0),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Department(id)
);

-- INSERT
INSERT INTO Student (id, name, age) VALUES (1, 'Karim', 20);

-- SELECT with clauses (logical order matters!)
SELECT name, age FROM Student
WHERE age > 18
ORDER BY age DESC
LIMIT 10;

-- UPDATE / DELETE
UPDATE Student SET age = 21 WHERE id = 1;
DELETE FROM Student WHERE id = 1;

-- ALTER
ALTER TABLE Student ADD COLUMN cgpa FLOAT;
```
**Logical query execution order (NOT the written order):**
```
FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```
> **Exam gold:** `WHERE` filters **rows before** grouping; `HAVING` filters **groups after** aggregation. Aggregate functions can't be used in `WHERE`.

**Constraints:** `PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, DEFAULT`.

---

## 9. Joins

Combine rows from two or more tables based on a related column.

```
Table A        Table B
   ⭕ INNER: matching rows in both
   ◐  LEFT:  all A + matching B (NULL if none)
   ◑  RIGHT: all B + matching A
   ⬤  FULL:  all rows from both
   ⨯  CROSS: Cartesian product (every combination)
   ↺  SELF:  table joined with itself
```
| Join | Result |
|------|--------|
| **INNER JOIN** | Only matching rows |
| **LEFT (OUTER) JOIN** | All left + matched right (NULLs for unmatched) |
| **RIGHT (OUTER) JOIN** | All right + matched left |
| **FULL (OUTER) JOIN** | All rows from both, matched where possible |
| **CROSS JOIN** | Every combination (m × n rows) |
| **SELF JOIN** | Table with itself (e.g., employee → manager) |

```sql
SELECT s.name, d.dept_name
FROM Student s
INNER JOIN Department d ON s.dept_id = d.id;
```

---

## 10. Group By, Having, Aggregates, Subqueries

**Aggregate functions:** `COUNT(), SUM(), AVG(), MIN(), MAX()`.

```sql
SELECT dept_id, COUNT(*) AS total, AVG(age) AS avg_age
FROM Student
GROUP BY dept_id
HAVING COUNT(*) > 5
ORDER BY total DESC;
```

**Subqueries (nested queries):**
```sql
-- scalar subquery
SELECT name FROM Student WHERE age > (SELECT AVG(age) FROM Student);
-- IN subquery
SELECT name FROM Student WHERE dept_id IN (SELECT id FROM Department WHERE name='CSE');
-- correlated subquery (references outer query)
SELECT name FROM Student s WHERE age > (SELECT AVG(age) FROM Student WHERE dept_id = s.dept_id);
```
- **EXISTS**, **ANY**, **ALL** operators; **CTE** (`WITH`); **window functions** (`ROW_NUMBER() OVER(...)`).

---

## 11. Views, Indexes, Procedures, Functions, Triggers

- **View:** a virtual table from a stored query. Simplifies complex queries, adds security. `CREATE VIEW v AS SELECT ...;` (Materialized views store the result physically.)
- **Index:** a data structure (usually **B-tree**, or hash) that speeds up lookups. Trade-off: faster reads, **slower writes** + extra space. Types: clustered (defines physical order, one per table) vs non-clustered.
- **Stored Procedure:** precompiled reusable SQL block; can take parameters, no required return; reduces network traffic.
- **Function (UDF):** returns a single value; usable in queries.
- **Trigger:** SQL that runs automatically on `INSERT/UPDATE/DELETE` (BEFORE/AFTER). Used for auditing, enforcing rules, cascading actions.

> **Exam:** An index speeds up SELECT but slows down INSERT/UPDATE/DELETE. Clustered index = physical sort order (one per table).

---

## 12. Transactions & ACID

A **transaction** is a logical unit of work — a sequence of operations that succeed or fail **together** (all-or-nothing).

**ACID properties (guaranteed viva/MCQ):**
| Property | Meaning |
|----------|---------|
| **Atomicity** | All operations complete or none do (all-or-nothing) |
| **Consistency** | DB moves from one valid state to another (constraints preserved) |
| **Isolation** | Concurrent transactions don't interfere (as if serial) |
| **Durability** | Committed changes survive crashes (persisted) |

**Transaction states:** Active → Partially committed → Committed / Failed → Aborted.
**Commands:** `BEGIN/START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

**Example (bank transfer):**
```sql
BEGIN;
UPDATE acct SET bal = bal - 100 WHERE id = 1;
UPDATE acct SET bal = bal + 100 WHERE id = 2;
COMMIT;   -- both succeed together (Atomicity)
```

---

## 13. Concurrency, Locks & Deadlock

**Concurrency problems** (without control):
- **Dirty read:** reading uncommitted data.
- **Non-repeatable read:** same query gives different results within a transaction.
- **Phantom read:** new rows appear in repeated queries.
- **Lost update:** two writes overwrite each other.

**Isolation levels (weak → strong):**
| Level | Prevents |
|-------|----------|
| Read Uncommitted | Nothing (allows dirty reads) |
| Read Committed | Dirty reads |
| Repeatable Read | Dirty + non-repeatable reads |
| Serializable | All (strongest, slowest) |

**Locks:** Shared (read) vs Exclusive (write); **2-Phase Locking (2PL)** guarantees serializability (growing then shrinking phase).

**Deadlock:** two transactions each hold a lock the other needs → wait forever. Handled by **prevention, avoidance, detection (wait-for graph) + rollback**, or **timeouts**. (Deadlock's 4 conditions covered in Vol 7 OS.)

---

## 14. Query Optimization & Execution Plan

- **Query optimizer:** chooses the cheapest execution plan (join order, index usage).
- **Execution plan (`EXPLAIN`)**: shows how the DB will run a query (scans, joins, cost).
- **Optimization tips:** use indexes on WHERE/JOIN columns, avoid `SELECT *`, filter early, avoid functions on indexed columns, use appropriate joins, analyze with `EXPLAIN`, use `LIMIT`.
- **Full table scan** vs **index scan/seek** — indexes turn O(n) scans into O(log n) seeks.

---

## 15. NoSQL, CAP, Replication, Sharding

**NoSQL** — "Not Only SQL"; non-relational, schema-flexible, horizontally scalable.
| Type | Example | Data |
|------|---------|------|
| Document | MongoDB | JSON/BSON documents |
| Key-Value | Redis, DynamoDB | key → value |
| Column-family | Cassandra, HBase | wide columns |
| Graph | Neo4j | nodes & edges |

**SQL vs NoSQL:**
| SQL | NoSQL |
|-----|-------|
| Relational, tables | Documents/KV/graph |
| Fixed schema | Flexible schema |
| Vertical scaling | Horizontal scaling |
| ACID | Often BASE (eventual consistency) |
| Complex joins | Denormalized |

**CAP Theorem:** a distributed system can guarantee only **2 of 3**:
- **C**onsistency (all nodes see the same data),
- **A**vailability (every request gets a response),
- **P**artition tolerance (works despite network splits).
> Since partitions are unavoidable, real systems choose **CP** (e.g., MongoDB, HBase) or **AP** (e.g., Cassandra, DynamoDB). **BASE** = Basically Available, Soft state, Eventual consistency.

**Replication:** copying data across servers (master-slave / primary-replica) for availability & read scaling.
**Sharding:** horizontally partitioning data across servers by a **shard key** for scalability.

---

## 16. PostgreSQL / MySQL / MongoDB

| Feature | PostgreSQL | MySQL | MongoDB |
|---------|-----------|-------|---------|
| Type | Object-relational | Relational | Document (NoSQL) |
| Standards | Highly compliant | Popular, fast | Schema-less |
| ACID | Full | Full (InnoDB) | Multi-doc (4.0+) |
| Best for | Complex queries, integrity | Web apps, reads | Flexible/big data |
| Query | SQL | SQL | MQL/JSON |

- **MongoDB terms:** database → **collection** (≈table) → **document** (≈row, JSON/BSON) → field (≈column). Operations: `find()`, `insertOne()`, `updateOne()`, `aggregate()`.

---

# 🧪 100 Practice SQL Questions

> Schema used: `Employee(emp_id, name, salary, age, dept_id, manager_id, hire_date)`, `Department(dept_id, dept_name, location)`.
> Write the query, then check the answer.

### A. Basics (1–20)
1. Select all employees. → `SELECT * FROM Employee;`
2. Select names only. → `SELECT name FROM Employee;`
3. Distinct department ids. → `SELECT DISTINCT dept_id FROM Employee;`
4. Employees older than 30. → `SELECT * FROM Employee WHERE age > 30;`
5. Employees named 'Karim'. → `SELECT * FROM Employee WHERE name = 'Karim';`
6. Salary between 30000 and 50000. → `... WHERE salary BETWEEN 30000 AND 50000;`
7. Names starting with 'A'. → `... WHERE name LIKE 'A%';`
8. Names ending with 'n'. → `... WHERE name LIKE '%n';`
9. Names with exactly 4 letters. → `... WHERE name LIKE '____';`
10. Employees in dept 1 or 2. → `... WHERE dept_id IN (1,2);`
11. Employees NOT in dept 3. → `... WHERE dept_id NOT IN (3);`
12. Null manager (top boss). → `... WHERE manager_id IS NULL;`
13. Order by salary descending. → `... ORDER BY salary DESC;`
14. Top 5 highest paid. → `... ORDER BY salary DESC LIMIT 5;`
15. Count all employees. → `SELECT COUNT(*) FROM Employee;`
16. Max salary. → `SELECT MAX(salary) FROM Employee;`
17. Min age. → `SELECT MIN(age) FROM Employee;`
18. Average salary. → `SELECT AVG(salary) FROM Employee;`
19. Total salary. → `SELECT SUM(salary) FROM Employee;`
20. Employees hired in 2023. → `... WHERE YEAR(hire_date) = 2023;`

### B. Grouping & Having (21–40)
21. Count employees per department. → `SELECT dept_id, COUNT(*) FROM Employee GROUP BY dept_id;`
22. Average salary per department. → `SELECT dept_id, AVG(salary) FROM Employee GROUP BY dept_id;`
23. Departments with >5 employees. → `... GROUP BY dept_id HAVING COUNT(*) > 5;`
24. Max salary per department. → `SELECT dept_id, MAX(salary) FROM Employee GROUP BY dept_id;`
25. Departments with avg salary > 40000. → `... GROUP BY dept_id HAVING AVG(salary) > 40000;`
26. Number of distinct departments. → `SELECT COUNT(DISTINCT dept_id) FROM Employee;`
27. Total salary per department, ordered. → `... GROUP BY dept_id ORDER BY SUM(salary) DESC;`
28. Count of employees per age. → `SELECT age, COUNT(*) FROM Employee GROUP BY age;`
29. Departments having exactly 1 employee. → `... GROUP BY dept_id HAVING COUNT(*) = 1;`
30. Min & max salary per department. → `SELECT dept_id, MIN(salary), MAX(salary) FROM Employee GROUP BY dept_id;`
31. Employees hired per year. → `SELECT YEAR(hire_date), COUNT(*) FROM Employee GROUP BY YEAR(hire_date);`
32. Avg age per department >25. → `... GROUP BY dept_id HAVING AVG(age) > 25;`
33. Departments where total salary > 200000. → `... GROUP BY dept_id HAVING SUM(salary) > 200000;`
34. Count employees with a manager. → `SELECT COUNT(*) FROM Employee WHERE manager_id IS NOT NULL;`
35. Group by dept, count and avg. → `SELECT dept_id, COUNT(*), AVG(salary) FROM Employee GROUP BY dept_id;`
36. Highest-paid employee's salary. → `SELECT MAX(salary) FROM Employee;`
37. Second highest salary. → `SELECT MAX(salary) FROM Employee WHERE salary < (SELECT MAX(salary) FROM Employee);`
38. Nth highest (subquery/window). → `SELECT DISTINCT salary FROM Employee e WHERE N-1 = (SELECT COUNT(DISTINCT salary) FROM Employee WHERE salary > e.salary);`
39. Departments ordered by headcount. → `... GROUP BY dept_id ORDER BY COUNT(*) DESC;`
40. Average salary rounded. → `SELECT ROUND(AVG(salary),2) FROM Employee;`

### C. Joins (41–60)
41. Employee names + department names. → `SELECT e.name, d.dept_name FROM Employee e JOIN Department d ON e.dept_id=d.dept_id;`
42. All employees incl. those with no dept (LEFT). → `... LEFT JOIN Department d ON e.dept_id=d.dept_id;`
43. All departments incl. empty ones (RIGHT). → `... RIGHT JOIN Department d ON e.dept_id=d.dept_id;`
44. Employees & their managers (self join). → `SELECT e.name, m.name AS manager FROM Employee e LEFT JOIN Employee m ON e.manager_id=m.emp_id;`
45. Departments with no employees. → `SELECT d.* FROM Department d LEFT JOIN Employee e ON d.dept_id=e.dept_id WHERE e.emp_id IS NULL;`
46. Count employees per department name. → `SELECT d.dept_name, COUNT(e.emp_id) FROM Department d LEFT JOIN Employee e ON d.dept_id=e.dept_id GROUP BY d.dept_name;`
47. Employees in 'Dhaka' departments. → `... JOIN Department d ON e.dept_id=d.dept_id WHERE d.location='Dhaka';`
48. Cross join (all combinations). → `SELECT * FROM Employee CROSS JOIN Department;`
49. Highest paid per department name. → `SELECT d.dept_name, MAX(e.salary) FROM Employee e JOIN Department d ON e.dept_id=d.dept_id GROUP BY d.dept_name;`
50. Employees earning more than their manager. → `SELECT e.name FROM Employee e JOIN Employee m ON e.manager_id=m.emp_id WHERE e.salary > m.salary;`
51–60: *(variations)* multi-table joins, joins with GROUP BY + HAVING, LEFT JOIN to find unmatched rows, joining 3 tables, join + ORDER BY, filtering on the joined table, aggregate after join, INNER vs LEFT differences, join on multiple columns, anti-join with NOT EXISTS.

### D. Subqueries (61–80)
61. Employees earning above average. → `SELECT name FROM Employee WHERE salary > (SELECT AVG(salary) FROM Employee);`
62. Employees in the same dept as 'Karim'. → `... WHERE dept_id = (SELECT dept_id FROM Employee WHERE name='Karim');`
63. Departments with above-avg salary. → correlated subquery per dept.
64. Employees with the max salary. → `... WHERE salary = (SELECT MAX(salary) FROM Employee);`
65. Employees whose dept is in 'Dhaka'. → `... WHERE dept_id IN (SELECT dept_id FROM Department WHERE location='Dhaka');`
66. Employees with no department (NOT IN). → `... WHERE dept_id NOT IN (SELECT dept_id FROM Department);`
67. Using EXISTS: depts with employees. → `SELECT * FROM Department d WHERE EXISTS (SELECT 1 FROM Employee e WHERE e.dept_id=d.dept_id);`
68. Correlated: above dept average. → `... WHERE salary > (SELECT AVG(salary) FROM Employee x WHERE x.dept_id=e.dept_id);`
69. Salary > ALL in dept 3. → `... WHERE salary > ALL (SELECT salary FROM Employee WHERE dept_id=3);`
70. Salary > ANY in dept 2. → `... WHERE salary > ANY (SELECT salary FROM Employee WHERE dept_id=2);`
71–80: *(variations)* nested subqueries, subquery in FROM (derived table), subquery in SELECT (scalar), IN vs EXISTS, NOT EXISTS anti-join, subquery with aggregation, top-N per group, using CTE (`WITH`), window `ROW_NUMBER()`, `RANK()` for duplicates.

### E. DDL/DML/Advanced (81–100)
81. Create the Employee table with constraints.
82. Add a `bonus` column. → `ALTER TABLE Employee ADD bonus INT;`
83. Drop the `bonus` column. → `ALTER TABLE Employee DROP COLUMN bonus;`
84. Rename table. → `ALTER TABLE Employee RENAME TO Staff;`
85. Insert a new employee.
86. Update all salaries by 10%. → `UPDATE Employee SET salary = salary * 1.1;`
87. Delete employees older than 60. → `DELETE FROM Employee WHERE age > 60;`
88. Truncate the table. → `TRUNCATE TABLE Employee;`
89. Create an index on salary. → `CREATE INDEX idx_sal ON Employee(salary);`
90. Create a view of high earners. → `CREATE VIEW HighEarners AS SELECT * FROM Employee WHERE salary > 50000;`
91. Grant SELECT to a user. → `GRANT SELECT ON Employee TO user1;`
92. Revoke it. → `REVOKE SELECT ON Employee FROM user1;`
93. Transaction: transfer salary, commit.
94. Rollback example with SAVEPOINT.
95. Case statement: label salary bands. → `SELECT name, CASE WHEN salary>50000 THEN 'High' ELSE 'Low' END FROM Employee;`
96. COALESCE for null manager. → `SELECT name, COALESCE(manager_id, 0) FROM Employee;`
97. String function: uppercase names. → `SELECT UPPER(name) FROM Employee;`
98. Date diff: years of service. → `SELECT name, YEAR(CURDATE())-YEAR(hire_date) FROM Employee;`
99. Window: rank by salary. → `SELECT name, RANK() OVER (ORDER BY salary DESC) FROM Employee;`
100. Delete duplicate rows keeping one (using ROW_NUMBER / GROUP BY).

---

# 📝 Chapter Question Bank

## ✅ 50 Multiple Choice Questions

**1.** RDBMS stores data as:
A) Files B) Tables C) Documents D) Graphs
**Ans: B.**

**2.** Who proposed the relational model?
A) Codd B) Ritchie C) Turing D) Boole
**Ans: A.** E.F. Codd.

**3.** A primary key is:
A) Unique only B) NOT NULL only C) Unique + NOT NULL D) Nullable
**Ans: C.**

**4.** A unique key allows:
A) No NULL B) One NULL C) Duplicates D) Multiple NULLs (impl-dependent)
**Ans: B.** (Commonly one NULL.)

**5.** A minimal super key is a:
A) Foreign key B) Candidate key C) Composite key D) Alternate key
**Ans: B.**

**6.** Referential integrity is enforced by:
A) Primary key B) Foreign key C) Index D) View
**Ans: B.**

**7.** 1NF requires:
A) No transitive dep B) Atomic values C) No partial dep D) BCNF
**Ans: B.**

**8.** 2NF removes:
A) Transitive dependency B) Partial dependency C) Multivalued dep D) Nulls
**Ans: B.**

**9.** 3NF removes:
A) Partial B) Transitive C) Join D) Multivalued
**Ans: B.**

**10.** Which SQL command is DDL?
A) INSERT B) UPDATE C) CREATE D) SELECT
**Ans: C.**

**11.** GRANT and REVOKE are:
A) DDL B) DML C) DCL D) TCL
**Ans: C.**

**12.** COMMIT and ROLLBACK are:
A) DDL B) DCL C) TCL D) DML
**Ans: C.**

**13.** TRUNCATE is:
A) DML B) DDL C) DCL D) TCL
**Ans: B.**

**14.** Which can be rolled back?
A) TRUNCATE B) DROP C) DELETE D) None
**Ans: C.**

**15.** WHERE filters:
A) Groups B) Rows before grouping C) Columns D) Indexes
**Ans: B.**

**16.** HAVING filters:
A) Rows B) Columns C) Groups after aggregation D) Tables
**Ans: C.**

**17.** Which join returns only matching rows?
A) LEFT B) RIGHT C) INNER D) FULL
**Ans: C.**

**18.** LEFT JOIN returns:
A) Only matches B) All left + matched right C) All right D) Cartesian
**Ans: B.**

**19.** CROSS JOIN produces:
A) Matches B) Cartesian product C) Union D) Difference
**Ans: B.**

**20.** ACID 'A' stands for:
A) Availability B) Atomicity C) Access D) Aggregation
**Ans: B.**

**21.** Durability means:
A) Isolation B) Committed data survives crashes C) Atomic D) Consistent
**Ans: B.**

**22.** Reading uncommitted data is a:
A) Phantom read B) Dirty read C) Lost update D) Deadlock
**Ans: B.**

**23.** Strongest isolation level:
A) Read Uncommitted B) Read Committed C) Repeatable Read D) Serializable
**Ans: D.**

**24.** An index primarily improves:
A) Inserts B) Reads/searches C) Deletes D) Storage
**Ans: B.**

**25.** Indexes are typically implemented with:
A) Stack B) B-tree C) Queue D) Linked list
**Ans: B.**

**26.** A view is a:
A) Physical table B) Virtual table C) Index D) Trigger
**Ans: B.**

**27.** A trigger executes:
A) Manually B) Automatically on DML events C) On SELECT D) Never
**Ans: B.**

**28.** Which returns a single value usable in queries?
A) Procedure B) Trigger C) Function D) View
**Ans: C.**

**29.** CAP theorem lets you guarantee at most:
A) 1 B) 2 C) 3 D) all
**Ans: B.**

**30.** MongoDB is a ___ database.
A) Relational B) Document C) Graph D) Key-value
**Ans: B.**

**31.** BASE stands for Basically Available, Soft state, ___ consistency.
A) Strong B) Eventual C) Strict D) Immediate
**Ans: B.**

**32.** Sharding is:
A) Vertical scaling B) Horizontal partitioning C) Indexing D) Replication
**Ans: B.**

**33.** Replication improves:
A) Consistency only B) Availability & read scaling C) Writes D) Normalization
**Ans: B.**

**34.** Number of rows in a relation is its:
A) Degree B) Cardinality C) Domain D) Tuple
**Ans: B.**

**35.** Number of columns is the:
A) Cardinality B) Degree C) Domain D) Key
**Ans: B.**

**36.** σ (sigma) in relational algebra is:
A) Projection B) Selection C) Join D) Union
**Ans: B.**

**37.** π (pi) is:
A) Selection B) Projection C) Rename D) Join
**Ans: B.**

**38.** M:N relationships are resolved with a:
A) Trigger B) Junction/bridge table C) View D) Index
**Ans: B.**

**39.** COUNT(*) counts:
A) Non-null only B) All rows C) Distinct D) Columns
**Ans: B.**

**40.** A correlated subquery references the:
A) Same table twice B) Outer query C) Index D) View
**Ans: B.**

**41.** DELETE without WHERE removes:
A) One row B) All rows C) The table D) Nothing
**Ans: B.**

**42.** Which is fastest to empty a table?
A) DELETE B) TRUNCATE C) DROP+CREATE D) UPDATE
**Ans: B.**

**43.** Entity integrity means:
A) FK not null B) PK not null C) Domain valid D) Unique index
**Ans: B.**

**44.** BCNF requires every determinant to be a:
A) Foreign key B) Candidate key C) Index D) View
**Ans: B.**

**45.** Denormalization is done to:
A) Reduce redundancy B) Improve read performance C) Add constraints D) Normalize
**Ans: B.**

**46.** Which prevents dirty reads but not non-repeatable reads?
A) Read Uncommitted B) Read Committed C) Serializable D) None
**Ans: B.**

**47.** A clustered index defines:
A) Logical view B) Physical row order C) A trigger D) A foreign key
**Ans: B.**

**48.** SELECT execution logically starts with:
A) SELECT B) FROM C) WHERE D) ORDER BY
**Ans: B.**

**49.** MongoDB's equivalent of a table is a:
A) Document B) Collection C) Field D) Row
**Ans: B.**

**50.** Which is NOT ACID?
A) Atomicity B) Consistency C) Availability D) Durability
**Ans: C.** (Availability is CAP, not ACID.)

---

## ✍️ 20 Short Questions
1. DBMS vs RDBMS.
2. File system vs DBMS.
3. Explain all key types with the super⊇candidate⊇primary hierarchy.
4. Entity, referential, and domain integrity.
5. ER model components and cardinalities.
6. Explain 1NF, 2NF, 3NF, BCNF with the dependency each removes.
7. Insertion/deletion/update anomalies.
8. DDL vs DML vs DCL vs TCL.
9. DELETE vs TRUNCATE vs DROP.
10. WHERE vs HAVING.
11. Explain all join types.
12. Aggregate functions and GROUP BY.
13. Correlated vs non-correlated subquery.
14. View, index, stored procedure, trigger — one line each.
15. Clustered vs non-clustered index.
16. Explain ACID properties.
17. Isolation levels and the anomalies each prevents.
18. Explain deadlock and how it's handled in DBMS.
19. SQL vs NoSQL; CAP theorem.
20. Replication vs sharding.

## 🧾 10 Long Questions
1. Explain the relational model, keys, and integrity constraints.
2. Explain ER modeling with all components and convert an ER diagram to tables.
3. Explain normalization (1NF→BCNF) with a fully worked example.
4. Explain all SQL sub-languages with commands and DELETE/TRUNCATE/DROP.
5. Explain all join types with diagrams and queries.
6. Explain GROUP BY, HAVING, aggregates, and subqueries (all types).
7. Explain transactions and ACID with a bank-transfer example.
8. Explain concurrency problems, isolation levels, locks, and deadlock.
9. Explain indexes, views, procedures, functions, and triggers with use cases.
10. Explain NoSQL, CAP theorem, replication, and sharding; SQL vs NoSQL.

## 🎤 20 Viva Questions (answers)
1. **DBMS vs RDBMS?** RDBMS stores in related tables with keys; follows Codd's rules.
2. **Primary key?** Unique + NOT NULL identifier.
3. **Candidate key?** Minimal super key.
4. **Foreign key?** References another table's PK (referential integrity).
5. **Normalization?** Reduce redundancy & anomalies.
6. **2NF removes?** Partial dependency.
7. **3NF removes?** Transitive dependency.
8. **BCNF?** Every determinant is a candidate key.
9. **DDL vs DML?** Structure vs data.
10. **DELETE vs TRUNCATE?** DML (rollback, WHERE) vs DDL (fast, no rollback).
11. **WHERE vs HAVING?** Rows before grouping vs groups after aggregation.
12. **INNER vs LEFT join?** Matches only vs all-left + matched right.
13. **ACID?** Atomicity, Consistency, Isolation, Durability.
14. **Index trade-off?** Faster reads, slower writes.
15. **View?** Virtual table from a query.
16. **Trigger?** Auto-executes on DML events.
17. **Deadlock?** Two txns each waiting on the other's lock.
18. **CAP theorem?** Pick 2 of Consistency/Availability/Partition-tolerance.
19. **SQL vs NoSQL?** Relational/fixed schema/ACID vs flexible/horizontal/BASE.
20. **Sharding?** Horizontal partitioning across servers.

## 💻 SQL Coding Exercises
See the **100 Practice SQL Questions** above. Additionally:
1. Design a normalized schema (up to 3NF) for a library.
2. Write a query for the 2nd/Nth highest salary (two ways).
3. Find duplicate rows and delete them keeping one.
4. Write a self-join to list employees with their managers.
5. Write a correlated subquery for above-department-average earners.
6. Create a trigger that logs every DELETE on Employee.
7. Write a transaction that transfers money with rollback on failure.
8. Use a window function to rank employees per department.

## 🧩 Interview Questions
- When would you denormalize a schema?
- Why can an index slow down writes?
- Explain how you'd debug a slow query (`EXPLAIN`).
- How does CAP influence your choice between MongoDB and Cassandra?
- Difference between `WHERE id IN (subquery)` and `EXISTS` — performance?

---

# 📄 Cheat Sheet
```
DBMS<RDBMS: RDBMS=tables+keys+relations+ACID (Codd)
KEYS: Super⊇Candidate⊇Primary(unique+NOTNULL); Unique(1 NULL); Foreign(ref integrity)
INTEGRITY: entity(PK≠null) referential(FK match) domain(type)
NORMAL: 1NF atomic | 2NF no-partial | 3NF no-transitive | BCNF determinant=key
ANOMALIES: insertion/deletion/update
SQL: DDL(create/alter/drop/truncate) DML(insert/update/delete/select) DCL(grant/revoke) TCL(commit/rollback/savepoint)
DEL vs TRUNC vs DROP: DML-rollback-WHERE | DDL-fast-norollback | DDL-remove table
EXEC ORDER: FROM→WHERE→GROUPBY→HAVING→SELECT→ORDERBY→LIMIT
WHERE(rows before group) vs HAVING(groups after aggregate)
JOINS: INNER(match) LEFT(all left) RIGHT(all right) FULL(both) CROSS(cartesian) SELF
AGG: COUNT SUM AVG MIN MAX + GROUP BY
ACID: Atomicity Consistency Isolation Durability
ISOLATION: ReadUncommitted<ReadCommitted<RepeatableRead<Serializable
ANOMALIES: dirty/non-repeatable/phantom read, lost update
INDEX: B-tree; faster read, slower write; clustered=physical order(1/table)
VIEW(virtual) TRIGGER(auto on DML) PROC(reusable) FUNC(returns value)
NoSQL: doc(Mongo) KV(Redis) column(Cassandra) graph(Neo4j); BASE
CAP: Consistency+Availability+Partition → pick 2 (CP or AP)
SCALE: replication(copies) sharding(partition by key)
```

# 🔁 Revision Notes
- Key hierarchy: Super ⊇ Candidate ⊇ Primary (unique+NOT NULL).
- Normalization: 1NF atomic, 2NF no partial, 3NF no transitive, BCNF determinant=key.
- SQL categories + DELETE vs TRUNCATE vs DROP table (guaranteed question).
- WHERE (before grouping) vs HAVING (after aggregation).
- All join types with diagrams; practice the 100 SQL questions.
- ACID cold; isolation levels & their anomalies.
- Index = fast read/slow write; view=virtual; trigger=auto.
- CAP: pick 2; SQL vs NoSQL; replication vs sharding.
- Do the 100 SQL practice set until every query is instant.

---
*End of Volume 6. Next: Volume 7 — Operating Systems.*
