# 2.3 LINQ: Deferred Execution, IEnumerable vs IQueryable

> **Module:** [02 – C# & Runtime](README.md) · **Prev:** [GC & Memory](02-gc-memory-disposable-span.md)

## Deferred execution

Most LINQ operators (`Where`, `Select`, `OrderBy`, `Skip`, `Take`) do **not run** when you write them. They build a query. The query runs when you **enumerate** it:

- `foreach`, `ToList()`, `ToArray()`, `ToDictionary()`, `Count()`, `First()`, `Any()`, `Sum()`…

```csharp
var nums = new List<int> { 1, 2, 3 };
var query = nums.Where(n => n > 1);   // nothing runs yet
nums.Add(4);
Console.WriteLine(query.Count());     // 3  (2,3,4) – runs now, sees the new item
```

**Multiple enumeration** problem: each enumeration re-runs the query (and for EF, hits the DB again).

```csharp
IEnumerable<Order> orders = db.Orders.Where(o => o.Total > 100);
if (orders.Any())                      // DB call #1
    foreach (var o in orders) { }      // DB call #2
// Fix: var list = await ... .ToListAsync(); then use list
```

## IEnumerable vs IQueryable

![IEnumerable vs IQueryable](images/ienumerable-vs-iqueryable.png)

<sub>Diagram source: [images/ienumerable-vs-iqueryable.mmd](images/ienumerable-vs-iqueryable.mmd)</sub>

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| Namespace | `System.Collections.Generic` | `System.Linq` |
| Works on | In-memory objects | A query provider (EF Core → SQL) |
| Lambdas are | Compiled delegates `Func<T,bool>` | **Expression trees** `Expression<Func<T,bool>>` |
| Filtering happens | In your app's memory | In the database |

```csharp
// ❌ Loads ALL orders, then filters in memory
IEnumerable<Order> all = db.Orders;
var big = all.Where(o => o.Total > 1000).ToList();

// ✔️ WHERE Total > 1000 runs in SQL
IQueryable<Order> q = db.Orders;
var big2 = await q.Where(o => o.Total > 1000).ToListAsync();
```

Once you call `AsEnumerable()` or `ToList()`, everything after runs in memory.

## Other LINQ points seniors get asked

- `First()` throws if empty; `FirstOrDefault()` returns default; `Single()` throws if not exactly one (and in SQL it fetches 2 rows to check).
- `Any()` vs `Count() > 0`: `Any()` stops at the first match (`EXISTS` in SQL); prefer it.
- `Select` vs `SelectMany`: `SelectMany` flattens nested collections.
- `GroupBy` in EF Core: translated when followed by aggregates; otherwise may fail or be client-side.
- **Projection** (`Select(o => new OrderDto(...))`) reduces columns fetched and avoids tracking.
- `yield return` creates a lazy iterator (also deferred). (+)

## Frequently asked interview questions

**Q1. What is deferred execution? Give an example of a bug it causes.**
<details><summary>Show answer</summary>

The query runs when enumerated, not when defined. Bug: enumerating an EF query twice hits the DB twice, or the source collection changes between definition and enumeration, or `DbContext` is disposed before enumeration ("ObjectDisposedException").
</details>

**Q2. Difference between IEnumerable and IQueryable?**
<details><summary>Show answer</summary>

IEnumerable runs in memory with delegates; IQueryable builds expression trees that a provider translates (e.g., to SQL). Returning IEnumerable from a repository and then filtering means filtering in memory.
</details>

**Q3. Should a repository return IQueryable?**
<details><summary>Show answer</summary>

Debatable. Pro: flexible composition. Con: leaks persistence details, callers can create untranslatable or slow queries, harder to test. Many teams return materialized lists/DTOs or use the Specification pattern.
</details>

**Q4. What are expression trees?** (+)
<details><summary>Show answer</summary>

Data structures describing code (`Expression<Func<T,bool>>`) that can be inspected and translated at runtime, which is how EF Core turns C# lambdas into SQL.
</details>

## ✏️ Common mistakes / corrections

- ❌ Calling a C# method inside an EF `Where` (e.g., `Where(o => IsVip(o))`). ✔️ EF Core 3+ throws because it can't translate it (no silent client evaluation except in the final `Select`).
- ❌ `ToList()` early "to be safe". ✔️ It loads everything; filter/project first, materialize last.
- ❌ `Count() > 0` to check existence. ✔️ `Any()`.

## ❓ Scenario questions

**S1. An endpoint is slow; SQL Profiler shows `SELECT * FROM Orders` without WHERE, but the code has `.Where(o => o.CustomerId == id)`. Why?**
<details><summary>Show answer</summary>

The query was converted to `IEnumerable` before `Where` (repository returns `IEnumerable<Order>`, or `AsEnumerable()`/`ToList()` was called earlier). Keep it `IQueryable` until filtered, or add the filter in the repository.
</details>

**S2. You get "ObjectDisposedException: Cannot access a disposed context" when the view renders. Why?**
<details><summary>Show answer</summary>

A deferred query was returned and enumerated after the DbContext scope ended. Materialize with `ToListAsync()` inside the scope.
</details>
