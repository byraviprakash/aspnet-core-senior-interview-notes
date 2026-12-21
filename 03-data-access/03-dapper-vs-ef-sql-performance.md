# 3.3 Dapper vs EF Core, Indexing & Query Optimization

> **Module:** [03 – Data Access](README.md) · **Prev:** [Transactions & Concurrency](02-ef-core-transactions-concurrency-migrations.md)

## Dapper vs EF Core

| | EF Core | Dapper |
|---|---|---|
| Type | Full ORM | Micro-ORM (maps SQL results to objects) |
| SQL | Generated from LINQ | You write it |
| Change tracking, migrations, relationships | ✅ | ❌ |
| Performance | Very good (close to Dapper for no-tracking queries in recent versions) | Slightly faster, minimal overhead |
| Best for | Writes, domain models, most CRUD | Complex reporting queries, hot read paths, stored procedures |

Common senior answer: **use both** – EF Core for commands/writes, Dapper (or EF raw SQL `SqlQuery<T>`) for complex reads (fits CQRS).

```csharp
await using var conn = new SqlConnection(cs);
var orders = await conn.QueryAsync<OrderSummary>(
    """
    SELECT o.Id, o.Total, c.Name AS CustomerName
    FROM Orders o JOIN Customers c ON c.Id = o.CustomerId
    WHERE o.CreatedAt >= @from
    ORDER BY o.CreatedAt DESC
    OFFSET @skip ROWS FETCH NEXT @take ROWS ONLY
    """,
    new { from, skip, take });                // parameters → safe from SQL injection
```

**SQL injection**: always use parameters. In EF, `FromSqlInterpolated`/`FromSql($"...")` parameterize automatically; `FromSqlRaw` with string concatenation does **not**.

## Indexes (how they work)

An index is a sorted structure (usually a **B-tree**) that lets the DB find rows without scanning the whole table.

![Clustered vs non-clustered index](images/index-types.png)

<sub>Diagram source: [images/index-types.mmd](images/index-types.mmd)</sub>

| | Clustered | Non-clustered |
|---|---|---|
| Count per table | 1 (it **is** the table order) | Many |
| Leaf level | The actual data rows | Key + pointer (row locator) to data |
| Typical | Primary key | Columns used in WHERE/JOIN/ORDER BY |

- **Covering index**: contains all columns the query needs (`INCLUDE (Total, Status)`) → no key lookup.
- **Composite index** column order matters: an index on `(CustomerId, CreatedAt)` helps `WHERE CustomerId = @c` and `WHERE CustomerId=@c AND CreatedAt > @d`, but **not** `WHERE CreatedAt > @d` alone (leftmost prefix rule).
- Indexes speed up reads but **slow down writes** and use storage.
- **SARGability**: `WHERE YEAR(CreatedAt) = 2026` can't use the index; `WHERE CreatedAt >= '2026-01-01' AND CreatedAt < '2027-01-01'` can.

```csharp
// EF Core index configuration
modelBuilder.Entity<Order>()
    .HasIndex(o => new { o.CustomerId, o.CreatedAt })
    .IncludeProperties(o => new { o.Total, o.Status });   // SQL Server provider
```

## Query optimization checklist

1. Look at the **execution plan** (scans vs seeks, key lookups, estimated vs actual rows).
2. Add/adjust indexes for real query patterns; remove unused ones.
3. Select only needed columns; avoid `SELECT *`.
4. Paginate; prefer **keyset** pagination for deep pages (`OFFSET 100000` still reads 100k rows).
5. Avoid functions on indexed columns; avoid leading-wildcard `LIKE '%abc'`.
6. Watch for **parameter sniffing** issues (plan cached for an unusual parameter). (+)
7. Batch writes; avoid chatty round trips.
8. Cache hot, rarely changing data.
9. Use read replicas for heavy reads (with replication lag in mind).

## Frequently asked interview questions

**Q1. When would you choose Dapper over EF Core?**
<details><summary>Show answer</summary>

Complex hand-tuned SQL, reporting, stored procedures, hottest read paths, or when you don't need tracking/migrations. Many teams combine them.
</details>

**Q2. Clustered vs non-clustered index?**
<details><summary>Show answer</summary>

Clustered defines the physical order of rows (one per table). Non-clustered is a separate structure with keys and pointers to rows (many allowed).
</details>

**Q3. A query is slow. How do you troubleshoot?**
<details><summary>Show answer</summary>

Reproduce, capture the actual SQL, check the execution plan, check indexes and statistics, check for N+1/over-fetching in the app, check blocking/locks, then fix (index, rewrite, cache, paginate) and measure again.
</details>

**Q4. What is a covering index?**
<details><summary>Show answer</summary>

An index that includes all columns needed by the query, so the DB answers from the index without looking up the base table.
</details>

**Q5. Why is OFFSET pagination slow for large page numbers?** (+)
<details><summary>Show answer</summary>

The DB must read and discard all skipped rows. Keyset pagination (`WHERE Id > @lastId ORDER BY Id`) uses the index to jump directly.
</details>

## ✏️ Common mistakes / corrections

- ❌ "Dapper is always much faster than EF Core." ✔️ For no-tracking queries the gap is small in modern EF Core; bad queries are slow in both.
- ❌ Adding an index on every column. ✔️ Hurts writes; index for actual query patterns.
- ❌ `FromSqlRaw($"... WHERE Name = '{name}'")`. ✔️ SQL injection. Use `FromSql($"... {name}")` (parameterized) or parameters.

## ❓ Scenario questions

**S1. `SELECT * FROM Orders WHERE CustomerId = @id ORDER BY CreatedAt DESC` does a table scan on 50M rows. What index?**
<details><summary>Show answer</summary>

Non-clustered index on `(CustomerId, CreatedAt DESC)`, with `INCLUDE` for the selected columns (and stop using `SELECT *`).
</details>

**S2. The same query is fast for most customers but very slow for one big customer, and sometimes slow for everyone after a restart. What could it be?**
<details><summary>Show answer</summary>

Parameter sniffing: the cached plan was built for a parameter value with very different data distribution. Options: `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, updated statistics, or Query Store plan forcing.
</details>
