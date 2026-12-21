# 5.3 CQRS, MediatR & Repository Pattern

> **Module:** [05 – Performance & Architecture](README.md) · **Prev:** [Clean Architecture & SOLID](02-clean-architecture-solid.md) · **Next:** [Microservices & Messaging](04-microservices-gateway-messaging.md)

## CQRS (Command Query Responsibility Segregation)

Separate **writes (commands)** from **reads (queries)**.

- **Command**: changes state (`PlaceOrder`), returns little (id/result).
- **Query**: returns data (`GetOrderDetails`), no side effects.

![CQRS](images/cqrs.png)

<sub>Diagram source: [images/cqrs.mmd](images/cqrs.mmd)</sub>

Levels of CQRS:
1. **Logical** – separate handler classes, same database (most common).
2. Separate **read models** (EF for writes, Dapper/views for reads).
3. Separate **read database**, updated by events → eventual consistency. Only when really needed.

CQRS ≠ Event Sourcing. They are often used together but are independent.

## Mediator pattern / MediatR

MediatR sends a request object to exactly one handler, and supports **pipeline behaviors** (cross-cutting concerns: validation, logging, transactions).

```csharp
public record PlaceOrder(Guid CustomerId, List<OrderLine> Lines) : IRequest<Guid>;

public class PlaceOrderHandler(AppDbContext db) : IRequestHandler<PlaceOrder, Guid>
{
    public async Task<Guid> Handle(PlaceOrder cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd.CustomerId, cmd.Lines);
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);
        return order.Id;
    }
}

public class ValidationBehavior<TReq, TRes>(IEnumerable<IValidator<TReq>> validators)
    : IPipelineBehavior<TReq, TRes> where TReq : notnull
{
    public async Task<TRes> Handle(TReq req, RequestHandlerDelegate<TRes> next, CancellationToken ct)
    {
        var failures = (await Task.WhenAll(validators.Select(v => v.ValidateAsync(req, ct))))
                       .SelectMany(r => r.Errors).ToList();
        if (failures.Count > 0) throw new ValidationException(failures);
        return await next();
    }
}

// Controller
[HttpPost] public async Task<IActionResult> Post(PlaceOrder cmd, ISender sender)
    => CreatedAtAction(nameof(Get), new { id = await sender.Send(cmd) }, null);
```

**Current state (good to mention)**: MediatR (and AutoMapper, MassTransit) moved to a **commercial license** in 2025 (free tiers exist for small companies/non-commercial use). Many teams now use alternatives (Wolverine, Mediator source generator, Brighter) or simple handler interfaces registered in DI – CQRS does **not** need MediatR. (+)

### MediatR pros and cons

| Pros | Cons |
|---|---|
| Thin controllers, one class per use case | Indirection: "Go to definition" doesn't find the handler |
| Pipeline behaviors for cross-cutting concerns | Can become a "magic" service locator |
| Easy to test handlers | Extra dependency/licensing; small runtime overhead |

## Repository pattern (and the EF Core debate)

A repository hides data access behind a collection-like interface.

```csharp
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct);
    void Add(Order order);
}
public interface IUnitOfWork { Task<int> SaveChangesAsync(CancellationToken ct); }
```

**The debate**: `DbContext` is already a Unit of Work and `DbSet<T>` is already a repository.

| Use a repository when | Skip it when |
|---|---|
| DDD aggregates: one repository per aggregate root, enforcing loading rules | Simple CRUD app |
| You need to hide persistence from the domain (Clean Architecture purity) | You'd just wrap every `DbSet` method 1:1 (generic repository adds no value) |
| Multiple data sources | You need EF features like `Include`, projections everywhere |

Senior answer: "**Generic repository over EF Core is mostly an anti-pattern**; aggregate-specific repositories can be useful in DDD; for reads I query directly with projections."

## Frequently asked interview questions

**Q1. What is CQRS and when should you NOT use it?**
<details><summary>Show answer</summary>

Separating commands and queries into different models/handlers. Don't use full CQRS (separate DBs, events) for simple CRUD: it adds complexity and eventual consistency.
</details>

**Q2. What problem does MediatR solve? Do you need it for CQRS?**
<details><summary>Show answer</summary>

Decouples senders from handlers and gives a pipeline for cross-cutting concerns. Not needed; plain interfaces + DI or decorators work.
</details>

**Q3. Is the repository pattern needed with EF Core?**
<details><summary>Show answer</summary>

DbContext already implements Repository + Unit of Work. Add repositories for aggregate boundaries/testability/abstraction, not as generic wrappers.
</details>

**Q4. How do you handle transactions with MediatR?** (+)
<details><summary>Show answer</summary>

A `TransactionBehavior` for commands that begins a transaction, calls `next()`, saves and commits; or call `SaveChanges` once in the handler (already atomic). Combine with the Outbox to publish events reliably.
</details>

## ✏️ Common mistakes / corrections

- ❌ Queries that change data, or commands that return big DTOs. ✔️ Keep the separation clear.
- ❌ Handlers calling other handlers via `Send` (handler chains). ✔️ Extract shared logic into domain/services; use notifications/events for side effects.
- ❌ `IRepository<T>` with `IQueryable<T> GetAll()`. ✔️ Leaky abstraction; you get all of EF's complexity plus another layer.

## ❓ Scenario questions

**S1. Reports on the orders DB slow down order placement. How could CQRS help?**
<details><summary>Show answer</summary>

Move reads to a separate read model: read replica or a denormalized reporting DB updated by events/CDC. Writes stay on the primary. Accept slight lag for reports.
</details>

**S2. Every handler repeats logging, validation and try/catch. Fix?**
<details><summary>Show answer</summary>

Pipeline behaviors (MediatR) or decorators (Scrutor) for logging/validation; global exception handler for errors.
</details>
