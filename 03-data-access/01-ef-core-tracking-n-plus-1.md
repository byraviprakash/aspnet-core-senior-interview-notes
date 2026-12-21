# 3.1 EF Core: Tracking, Loading & the N+1 Problem

> **Module:** [03 – Data Access](README.md) · **Next:** [Transactions, Concurrency & Migrations](02-ef-core-transactions-concurrency-migrations.md)

## Change tracking

When you query entities with a `DbContext`, EF Core **tracks** them: it keeps a snapshot and, on `SaveChanges()`, compares and generates `UPDATE` statements for what changed.

Entity states: `Added`, `Unchanged`, `Modified`, `Deleted`, `Detached`.

```csharp
var order = await db.Orders.FirstAsync(o => o.Id == id);   // tracked, Unchanged
order.Status = OrderStatus.Shipped;                          // now Modified
await db.SaveChangesAsync();                                 // UPDATE Orders SET Status=... WHERE Id=...
```

### No-tracking queries

For **read-only** queries, tracking is wasted work and memory.

```csharp
var list = await db.Orders.AsNoTracking()
    .Where(o => o.CustomerId == customerId)
    .Select(o => new OrderDto(o.Id, o.Total, o.Status))     // projection: even better
    .ToListAsync();
```

- `AsNoTracking()` – no tracking, no identity resolution (same row twice = two objects).
- `AsNoTrackingWithIdentityResolution()` – no tracking but de-duplicates instances.
- Projections to DTOs are **not tracked** anyway and fetch only needed columns.
- Can set `QueryTrackingBehavior.NoTracking` as the default for read-heavy contexts.

## Loading related data

| Strategy | How | SQL |
|---|---|---|
| **Eager** | `.Include(o => o.Items)` | JOIN in same query (or split queries) |
| **Explicit** | `db.Entry(order).Collection(o => o.Items).LoadAsync()` | Separate query on demand |
| **Lazy** | Proxies (`UseLazyLoadingProxies`) + `virtual` navigation | Query on first access – risk of N+1 |
| **Projection** | `.Select(o => new { o.Id, Items = o.Items.Count })` | Exactly what you ask |

## The N+1 problem (very frequently asked)

1 query to get N parents + **N** queries to get each parent's children.

![N+1 problem](images/n-plus-1.png)

<sub>Diagram source: [images/n-plus-1.mmd](images/n-plus-1.mmd)</sub>

```csharp
// ❌ N+1 with lazy loading (or explicit loading in a loop)
var customers = await db.Customers.ToListAsync();          // 1 query
foreach (var c in customers)
    Console.WriteLine(c.Orders.Count);                     // N queries

// ✔️ Fix 1: Include
var customers2 = await db.Customers.Include(c => c.Orders).ToListAsync();

// ✔️ Fix 2: projection (best for read endpoints)
var data = await db.Customers
    .Select(c => new { c.Name, OrderCount = c.Orders.Count() })
    .ToListAsync();                                        // 1 query with sub-select
```

### Cartesian explosion & split queries (+)

Including **multiple collections** (`Include(a => a.Items).Include(a => a.Payments)`) in one JOIN multiplies rows (Items × Payments). Use `.AsSplitQuery()` to run one query per collection. Trade-off: more round trips, and without a transaction the data can be inconsistent between queries.

## Performance checklist for EF Core

- `AsNoTracking`/projection for reads.
- Avoid `SELECT *`: project to DTOs.
- Paginate (`Skip/Take` or better **keyset pagination** `WHERE Id > @lastId`).
- Bulk ops (EF Core 7+): `ExecuteUpdateAsync`, `ExecuteDeleteAsync` – one SQL statement, no loading.
- `DbContext` pooling: `AddDbContextPool<T>()`.
- Compiled queries (`EF.CompileAsyncQuery`) for very hot queries. (+)
- Log generated SQL (`LogTo`, or `Microsoft.EntityFrameworkCore.Database.Command` log level Information) and check execution plans.

## Frequently asked interview questions

**Q1. What is change tracking? When would you disable it?**
<details><summary>Show answer</summary>

EF keeps snapshots of loaded entities to detect changes on `SaveChanges`. Disable (`AsNoTracking`) for read-only queries to save CPU/memory.
</details>

**Q2. What is the N+1 problem and how do you fix it in EF Core?**
<details><summary>Show answer</summary>

One query for the list plus one per item for related data. Fix with `Include`, projections, or batching; avoid lazy loading in loops. Detect it by logging SQL / using MiniProfiler or APM.
</details>

**Q3. Eager vs lazy vs explicit loading?**
<details><summary>Show answer</summary>

Eager: `Include`, loaded up front. Lazy: loaded on first access via proxies (convenient but N+1 risk, and fails after context disposal). Explicit: you call `Load` when needed.
</details>

**Q4. How do you update 1 million rows efficiently?**
<details><summary>Show answer</summary>

Don't load them. Use `ExecuteUpdateAsync` (single UPDATE), raw SQL, or a bulk library (e.g., EFCore.BulkExtensions, SqlBulkCopy for inserts). Process in batches to keep locks/log small.
</details>

**Q5. What is `AsSplitQuery` and when to use it?** (+)
<details><summary>Show answer</summary>

Loads each included collection in its own SQL query, avoiding cartesian explosion when including several collections. Use when one JOIN produces too many duplicated rows.
</details>

## ✏️ Common mistakes / corrections

- ❌ Using `Include` and then `Select` into a DTO. ✔️ `Include` is ignored when you project; the projection already decides what's loaded.
- ❌ Enabling lazy loading globally "for convenience". ✔️ It hides N+1 queries in production.
- ❌ Long-lived `DbContext` (singleton or reused for hours). ✔️ Short-lived unit of work per request/operation; the change tracker grows otherwise.

## ❓ Scenario questions

**S1. An orders page with 50 rows makes 51 SQL queries. Explain and fix.**
<details><summary>Show answer</summary>

N+1: lazy loading `order.Customer` per row. Use a projection that selects `CustomerName` in the main query, or `Include(o => o.Customer)`.
</details>

**S2. A dashboard query with 3 `Include`s returns 2 million rows for 500 orders. Why?**
<details><summary>Show answer</summary>

Cartesian explosion from joining several collections. Use `AsSplitQuery()`, or better, project only needed aggregates.
</details>
