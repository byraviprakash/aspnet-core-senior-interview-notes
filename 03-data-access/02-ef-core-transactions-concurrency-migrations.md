# 3.2 EF Core: Transactions, Concurrency & Migrations

> **Module:** [03 – Data Access](README.md) · **Prev:** [Tracking & N+1](01-ef-core-tracking-n-plus-1.md) · **Next:** [Dapper vs EF & SQL Performance](03-dapper-vs-ef-sql-performance.md)

## Transactions

`SaveChanges()` is **already atomic**: all changes in one call run in one transaction. You need an explicit transaction only when you call `SaveChanges` more than once or mix EF with raw SQL.

```csharp
await using var tx = await db.Database.BeginTransactionAsync();
try
{
    db.Orders.Add(order);
    await db.SaveChangesAsync();

    await db.Database.ExecuteSqlInterpolatedAsync(
        $"UPDATE Stock SET Qty = Qty - {order.Qty} WHERE ProductId = {order.ProductId}");

    await tx.CommitAsync();
}
catch
{
    await tx.RollbackAsync();   // also happens automatically on dispose without commit
    throw;
}
```

- With **retrying execution strategies** (`EnableRetryOnFailure`), wrap the transaction in `db.Database.CreateExecutionStrategy().ExecuteAsync(...)`, or EF throws.
- `TransactionScope` can span multiple connections but may escalate to a distributed transaction; avoid across services. Across microservices use **Saga** + **Outbox** instead (see Module 05).

### Isolation levels (quick)

| Level | Prevents |
|---|---|
| Read Uncommitted | Nothing (dirty reads possible) |
| Read Committed (SQL Server default) | Dirty reads |
| Repeatable Read | + non-repeatable reads |
| Serializable | + phantom rows (most locking) |
| Snapshot / RCSI | Readers don't block writers (row versioning) |

## Concurrency control

Two users edit the same row; the last save silently overwrites the first ("lost update").

![Optimistic concurrency](images/optimistic-concurrency.png)

<sub>Diagram source: [images/optimistic-concurrency.mmd](images/optimistic-concurrency.mmd)</sub>

### Optimistic concurrency (default choice in web apps)

Add a **concurrency token**. EF adds it to the `WHERE` of UPDATE/DELETE; if 0 rows are affected, it throws `DbUpdateConcurrencyException`.

```csharp
public class Product
{
    public int Id { get; set; }
    public decimal Price { get; set; }
    [Timestamp] public byte[] RowVersion { get; set; } = [];   // SQL Server rowversion
}

try { await db.SaveChangesAsync(); }
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync();
    // Options: client wins (refresh original values and retry), store wins (reload), or return 409 Conflict to the user
    return Results.Conflict("Product was changed by someone else. Reload and try again.");
}
```

For APIs, send the row version to the client (as an ETag) and require it back with `If-Match` → return **409 Conflict** or **412 Precondition Failed** on mismatch. (+)

### Pessimistic concurrency

Lock the row (`SELECT ... WITH (UPDLOCK)` / `FOR UPDATE`) so others wait. EF has no API for it; use raw SQL inside a transaction. Use for short, high-contention operations (e.g., seat booking) – but it reduces throughput and can deadlock.

## Migrations

```bash
dotnet ef migrations add AddOrderStatus
dotnet ef database update
dotnet ef migrations script --idempotent -o migrate.sql   # for production review
dotnet ef migrations bundle                               # self-contained exe for CI/CD
```

Production best practices:

- Don't call `db.Database.Migrate()` at app startup in multi-instance deployments (race conditions, app needs DDL rights). Run migrations as a **separate CI/CD step** (idempotent script or bundle).
- Review generated SQL; watch for **data loss** warnings (renames detected as drop + add).
- **Expand–contract** for zero downtime: add new column → deploy code that writes both → backfill → switch reads → remove old column later.

## Frequently asked interview questions

**Q1. Is `SaveChanges` transactional?**
<details><summary>Show answer</summary>

Yes, one `SaveChanges` call is wrapped in a transaction (if the provider supports it). Explicit transactions are needed for multiple `SaveChanges` or mixed raw SQL.
</details>

**Q2. Optimistic vs pessimistic concurrency?**
<details><summary>Show answer</summary>

Optimistic: no locks; detect conflicts at save time with a version column, then retry or report 409. Good for low-conflict web apps. Pessimistic: lock rows upfront; safe for high contention but reduces concurrency and risks deadlocks.
</details>

**Q3. How do you deploy EF migrations safely to production?**
<details><summary>Show answer</summary>

Generate idempotent scripts or migration bundles in CI, review them, run as a separate pipeline step before/with deployment, use expand–contract for breaking schema changes, and backup first.
</details>

**Q4. What happens when two requests decrement stock at the same time?** (+)
<details><summary>Show answer</summary>

Read-modify-write races cause overselling. Fix: atomic SQL `UPDATE Stock SET Qty = Qty - 1 WHERE Id=@id AND Qty >= 1` and check rows affected, or a concurrency token with retry.
</details>

## ✏️ Common mistakes / corrections

- ❌ Wrapping every `SaveChanges` in `BeginTransaction`. ✔️ Unneeded overhead.
- ❌ `Database.Migrate()` on startup with 10 pods. ✔️ Pods race; run once in the pipeline.
- ❌ Using distributed transactions (2PC) across microservices. ✔️ Use Saga + Outbox and accept eventual consistency.

## ❓ Scenario questions

**S1. Two admins edit the same product price; the first admin's change disappears. How do you prevent it?**
<details><summary>Show answer</summary>

Add a `RowVersion` concurrency token; on conflict return 409 and let the user reload/merge.
</details>

**S2. A migration renamed a column but EF generated DROP + ADD and data was lost. How to avoid?**
<details><summary>Show answer</summary>

Review migrations; edit to use `RenameColumn`; always generate and review the SQL script before production, and test on a copy of prod data.
</details>
