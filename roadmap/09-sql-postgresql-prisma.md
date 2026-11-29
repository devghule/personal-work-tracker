[← Authentication & Security](08-authentication-security.md) · [← Roadmap index](README.md) · [MongoDB →](10-mongodb.md)

# 9. SQL, PostgreSQL & Prisma

*Phase 2 · Backend Core · Topic 9 of 23  ·  **Priority:** Must know*

> **About:** Every backend round has a database part. Expect a live SQL query (joins, GROUP BY), indexing, transactions and the N+1 problem.  
> **Focus:** Joins, GROUP BY, HAVING · Indexes and EXPLAIN · Transactions, isolation levels · N+1 queries · Prisma migrations and relations

### 9.1 Explain the types of JOIN.

INNER JOIN returns rows that match in both tables. LEFT JOIN returns all rows from the left table plus matches, with NULLs where there's no match. RIGHT JOIN is the mirror. FULL OUTER JOIN returns everything from both sides. Example: students LEFT JOIN applications shows students even if they never applied.

### 9.2 WHERE vs HAVING?

WHERE filters rows before grouping. HAVING filters groups after GROUP BY, so it can use aggregates. Example: SELECT company_id, COUNT(*) FROM applications GROUP BY company_id HAVING COUNT(*) > 50.

### 9.3 Write a query for the second-highest salary.

SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees). Or, more flexible for the Nth: SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1. With window functions, use DENSE_RANK() and filter rank = 2.

> [!TIP]
> Also practise: top N per group with ROW_NUMBER() OVER (PARTITION BY ...), and finding duplicates with GROUP BY ... HAVING COUNT(*) > 1.

### 9.4 What is an index and how does it work?

An index is a separate structure, usually a B-tree, that lets the database find rows without scanning the whole table, like a book's index. It speeds up reads on WHERE, JOIN and ORDER BY columns, but costs extra storage and slows writes slightly.

### 9.5 What is a composite index and does column order matter?

An index on multiple columns, like (tenant_id, created_at). Order matters: it helps queries filtering on tenant_id, or tenant_id and created_at, but not created_at alone. Put the equality-filter column first. In multi-tenant apps, tenant_id first is a common pattern.

### 9.6 How do you find out why a query is slow?

Run EXPLAIN ANALYZE to see the plan: look for sequential scans on big tables, wrong row estimates, and expensive sorts. Then add a suitable index, rewrite the query, or fetch less data. Also check for N+1 patterns in application code.

### 9.7 What is the N+1 query problem?

You fetch a list with one query, then run one more query per item, so 100 items means 101 queries. Fix it with a join or batch load; in Prisma, use include or select with relations, or one findMany with an 'in' filter.

### 9.8 What is a transaction? Example?

A group of operations that succeed or fail together. Example: creating a report and its audit log entry, or moving a student's application status and logging it. In Prisma I use prisma.$transaction so if one write fails, everything rolls back.

### 9.9 Explain isolation levels.

Read Uncommitted allows dirty reads. Read Committed, the PostgreSQL default, only sees committed data but a re-read can change. Repeatable Read keeps a consistent snapshot. Serializable behaves as if transactions ran one at a time, safest but more conflicts and retries.

### 9.10 What are optimistic and pessimistic locking?

Pessimistic locking locks the row while you work, like SELECT ... FOR UPDATE; safe but can block. Optimistic locking uses a version column: update only if the version hasn't changed, otherwise retry. Optimistic fits low-contention cases.

### 9.11 Primary key vs unique key vs foreign key?

A primary key uniquely identifies each row and can't be null; one per table. A unique key also enforces uniqueness but you can have several. A foreign key links to another table's primary key and enforces referential integrity, with options like ON DELETE CASCADE.

### 9.12 DELETE vs TRUNCATE vs DROP?

DELETE removes chosen rows, can have a WHERE, and is logged row by row. TRUNCATE removes all rows quickly and resets storage. DROP removes the whole table, including its structure.

### 9.13 What are window functions?

They compute values across related rows without collapsing them like GROUP BY does. Examples: ROW_NUMBER, RANK and DENSE_RANK for rankings, running totals with SUM() OVER (ORDER BY date), and LAG/LEAD to compare with the previous row.

### 9.14 What is Prisma and why did you use it?

Prisma is a TypeScript ORM. You define models in schema.prisma, it generates a fully typed client, and it manages migrations. I liked that query results are typed, so in ReportPilot's 22 models a schema change shows type errors everywhere it matters.

### 9.15 How do migrations work in Prisma?

You change schema.prisma and run prisma migrate dev, which creates a SQL migration file and applies it locally. In production or CI, prisma migrate deploy applies pending migrations. Migration files are committed to git so every environment stays in sync.

### 9.16 What are Prisma's limits, and how do you handle them?

Complex queries like heavy aggregations, window functions or special Postgres features can be awkward. For those, I use $queryRaw with tagged templates, which are still parameterized and safe from injection.

### 9.17 SQL vs NoSQL: when would you choose each?

SQL for structured, related data needing joins, transactions and strong consistency, like users, payments and reports. NoSQL like MongoDB for flexible or rapidly changing schemas and document-shaped data. At OneKampas we used MongoDB for the main app; for ReportPilot I chose PostgreSQL because the data was relational and I needed transactions and strong constraints.

### 9.18 What is a database view?

A saved query that behaves like a virtual table. Views simplify complex joins and restrict which columns users see. A materialized view stores the result physically for fast reads and must be refreshed.

### 9.19 How do you store JSON in PostgreSQL?

Use JSONB, which stores binary JSON, supports indexing with GIN indexes and querying keys. It's useful for flexible fields like raw API payloads from Meta Ads, while core fields stay as normal typed columns.

### 9.20 What is connection pooling and why is it needed?

Opening a DB connection is expensive and Postgres has a limit on connections. A pool keeps a set of open connections and reuses them. Prisma has a built-in pool; with many app instances or serverless, an external pooler like PgBouncer helps.

---

[← Authentication & Security](08-authentication-security.md) · [← Roadmap index](README.md) · [MongoDB →](10-mongodb.md)
