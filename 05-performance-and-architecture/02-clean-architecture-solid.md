# 5.2 Clean Architecture & SOLID

> **Module:** [05 – Performance & Architecture](README.md) · **Prev:** [Caching](01-caching.md) · **Next:** [CQRS, MediatR & Repository](03-cqrs-mediatr-repository.md)

## Clean Architecture (simple)

Code is organized in layers where **dependencies point inward**. The business core knows nothing about databases, web frameworks or external services.

![Clean architecture](images/clean-architecture.png)

<sub>Diagram source: [images/clean-architecture.mmd](images/clean-architecture.mmd)</sub>

| Layer (project) | Contains | Depends on |
|---|---|---|
| **Domain** | Entities, value objects, domain events, business rules | Nothing |
| **Application** | Use cases (commands/queries), interfaces (`IOrderRepository`, `IEmailSender`), DTOs, validation | Domain |
| **Infrastructure** | EF Core `DbContext`, repositories, email, file storage, message bus | Application, Domain |
| **Presentation / API** | Controllers/minimal APIs, DI wiring (composition root) | Application (+ Infrastructure only for DI registration) |

The key trick is **Dependency Inversion**: Application defines `IOrderRepository`; Infrastructure implements it.

Related styles: **Onion**, **Hexagonal (Ports & Adapters)** – same idea, different names. **Vertical Slice Architecture** organizes by feature (each feature folder has its endpoint, handler, validator) instead of by technical layer; very popular now and often combined with Clean Architecture ideas. (+)

## SOLID with C# examples

| Principle | Meaning | Smell when broken |
|---|---|---|
| **S** – Single Responsibility | A class has one reason to change | `OrderService` that validates, saves, emails and generates PDF |
| **O** – Open/Closed | Open for extension, closed for modification | Big `switch` on payment type that you edit for every new type |
| **L** – Liskov Substitution | Subtypes must work wherever the base type is expected | `ReadOnlyRepository : Repository` throwing `NotSupportedException` on `Add` |
| **I** – Interface Segregation | Many small interfaces > one fat interface | `IRepository` with 30 methods, most clients use 2 |
| **D** – Dependency Inversion | Depend on abstractions, not concrete classes | `new SqlOrderRepository()` inside business logic |

```csharp
// Open/Closed with strategy + DI
public interface IPaymentProvider { string Method { get; } Task<PaymentResult> PayAsync(Order o); }
public class CardPayment : IPaymentProvider { public string Method => "card"; ... }
public class UpiPayment  : IPaymentProvider { public string Method => "upi";  ... }

public class CheckoutService(IEnumerable<IPaymentProvider> providers)
{
    public Task<PaymentResult> PayAsync(Order o, string method) =>
        providers.Single(p => p.Method == method).PayAsync(o);   // add a new provider without editing this class
}
```

## Also asked: DRY, KISS, YAGNI, composition over inheritance

- **KISS / YAGNI**: don't build 4 layers and 10 abstractions for a 5-endpoint CRUD service.
- **Composition over inheritance**: inject behaviors instead of deep class hierarchies.

## Frequently asked interview questions

**Q1. Explain Clean Architecture. Why would you use it?**
<details><summary>Show answer</summary>

Layers with inward dependencies; the domain and use cases are independent of frameworks/DB. Benefits: testability, replaceable infrastructure, clear boundaries. Costs: more projects and mapping; overkill for small apps.
</details>

**Q2. Where does EF Core's DbContext belong?**
<details><summary>Show answer</summary>

Infrastructure. (Pragmatic variant: Application exposes an `IAppDbContext` interface with `DbSet`s – common but leaks EF into Application; know the trade-off.)
</details>

**Q3. Give a real example of each SOLID principle from your project.**
<details><summary>Show answer</summary>

Prepare your own! Example: SRP – split `InvoiceService` into calculator, repository, PDF generator; OCP – strategy for payment providers; LSP – avoid throwing in overridden methods; ISP – separate `IReadRepository`/`IWriteRepository`; DIP – depend on `IEmailSender`, implemented in Infrastructure.
</details>

**Q4. Clean Architecture vs Vertical Slice?** (+)
<details><summary>Show answer</summary>

Clean groups by technical layer; Vertical Slice groups by feature to reduce cross-layer changes. Slices can share a domain core. Choose based on team size and domain complexity.
</details>

## ✏️ Common mistakes / corrections

- ❌ Domain entities with data annotations for EF and JSON. ✔️ Keep persistence config in Infrastructure (Fluent API `IEntityTypeConfiguration`).
- ❌ "Anemic" domain: entities are only getters/setters and all logic is in services. ✔️ Put invariants inside entities (`order.AddItem()` checks rules).
- ❌ Applying every pattern everywhere. ✔️ Architecture should match complexity.

## ❓ Scenario questions

**S1. The team wants to switch from SQL Server to PostgreSQL. In a Clean Architecture app, what changes?**
<details><summary>Show answer</summary>

Only Infrastructure: EF provider, migrations, some raw SQL. Domain and Application stay the same.
</details>

**S2. Every new discount type requires editing a 300-line `if/else` in `PriceCalculator`. Which principle is broken and how do you refactor?**
<details><summary>Show answer</summary>

Open/Closed (and SRP). Extract an `IDiscountRule` interface, one class per rule, inject `IEnumerable<IDiscountRule>` and apply them.
</details>
