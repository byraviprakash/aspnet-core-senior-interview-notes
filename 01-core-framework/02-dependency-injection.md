# 1.2 Dependency Injection (DI)

> **Module:** [01 – Core Framework](README.md) · **Prev:** [Middleware](01-middleware-pipeline.md) · **Next:** [Routing, Filters & Request Lifecycle](03-routing-filters-request-lifecycle.md)

## Simple idea

Instead of a class creating its own dependencies (`new EmailService()`), it **asks for them** in the constructor. The **DI container** (`IServiceProvider`) creates and gives them. Benefits: loose coupling, easy testing (swap with mocks), central control of object lifetime.

```csharp
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();

public class OrderService(IOrderRepository repo, IClock clock) { ... }   // constructor injection
```

## The three lifetimes (most asked)

| Lifetime | One instance per… | Typical use |
|---|---|---|
| **Singleton** | Whole application | Config, caches, `HttpClient` handlers, stateless thread-safe services |
| **Scoped** | HTTP request (scope) | `DbContext`, unit of work, current user info |
| **Transient** | Every time it is requested | Lightweight, stateless helpers |

![DI lifetimes](images/di-lifetimes.png)

<sub>Diagram source: [images/di-lifetimes.mmd](images/di-lifetimes.mmd)</sub>

## Captive dependency (the classic senior question)

A **longer-lived** service holds a **shorter-lived** one. Example: a singleton takes a scoped `DbContext` in its constructor. That `DbContext` is now "captured" and lives forever → shared across threads, stale data, memory growth, `ObjectDisposedException`.

Rule: a service can depend only on services with **equal or longer** lifetime.

| Consumer → depends on | Singleton | Scoped | Transient |
|---|---|---|---|
| Singleton | ✅ | ❌ captive | ⚠️ captive (lives as long as the singleton) |
| Scoped | ✅ | ✅ | ✅ |
| Transient | ✅ | ✅ | ✅ |

In Development, ASP.NET Core turns on **scope validation** (`ValidateScopes`), which throws if a scoped service is resolved from the root provider. Turn on `ValidateOnBuild` too so errors appear at startup.

```csharp
builder.Host.UseDefaultServiceProvider(o => { o.ValidateScopes = true; o.ValidateOnBuild = true; });
```

### Fix: create a scope inside the singleton

```csharp
public class CleanupWorker(IServiceScopeFactory scopeFactory) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            using var scope = scopeFactory.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
            await db.Sessions.Where(s => s.Expired).ExecuteDeleteAsync(ct);
            await Task.Delay(TimeSpan.FromMinutes(5), ct);
        }
    }
}
```

## Other things seniors are expected to know

- **Multiple registrations**: resolving `IEnumerable<INotifier>` gives all; resolving `INotifier` gives the **last** registered.
- **`TryAdd*`**: register only if not already registered (used by libraries).
- **Keyed services (.NET 8+)**:
  ```csharp
  builder.Services.AddKeyedSingleton<IStorage, S3Storage>("s3");
  builder.Services.AddKeyedSingleton<IStorage, AzureBlobStorage>("azure");
  public class Uploader([FromKeyedServices("azure")] IStorage storage) { }
  ```
- **Open generics**: `services.AddScoped(typeof(IRepository<>), typeof(EfRepository<>));`
- **Disposal**: the container disposes `IDisposable`/`IAsyncDisposable` services it created, at the end of their scope. It does **not** dispose instances you passed in yourself (`AddSingleton(new Foo())`).
- **Service locator anti-pattern**: injecting `IServiceProvider` everywhere and calling `GetService` hides dependencies. Acceptable only in factories/infrastructure.
- Built-in container has no property injection or interception. Use Scrutor (decorators/scanning) or Autofac if needed. (+)

## Frequently asked interview questions

**Q1. Explain Singleton, Scoped and Transient with real examples.**
<details><summary>Show answer</summary>

Singleton: one for the app (e.g., `IMemoryCache`, configuration wrapper). Scoped: one per request (`DbContext`, so all repositories in a request share one unit of work). Transient: new each time (small stateless mapper/validator).
</details>

**Q2. What is a captive dependency and how do you detect/fix it?**
<details><summary>Show answer</summary>

A long-lived service holding a short-lived one (singleton → scoped). Detect with `ValidateScopes`/`ValidateOnBuild`. Fix by changing lifetimes, or injecting `IServiceScopeFactory` and creating a scope per unit of work, or using a factory (`IDbContextFactory<T>`).
</details>

**Q3. Is `DbContext` thread-safe? Which lifetime should it have?**
<details><summary>Show answer</summary>

No. It must not be used by two operations at the same time. Default `AddDbContext` registers it as **scoped**. For parallel work or singletons, use `IDbContextFactory<T>` and create one per operation.
</details>

**Q4. What happens if a transient `IDisposable` is resolved from the root provider many times?** (+)
<details><summary>Show answer</summary>

The root container tracks it for disposal until the app shuts down → memory leak. Resolve disposable transients from a scope.
</details>

**Q5. How would you register two implementations of one interface and choose at runtime?**
<details><summary>Show answer</summary>

Keyed services (.NET 8+), a factory delegate (`services.AddScoped<IPayment>(sp => ...)`), or inject `IEnumerable<IPayment>` and pick by a property (strategy pattern).
</details>

## ✏️ Common mistakes / corrections

- ❌ "Transient is safest, use it everywhere." ✔️ Transient inside a singleton is still captured; and creating heavy objects per resolve costs performance.
- ❌ Registering `HttpClient` as transient with `new HttpClient()`. ✔️ Use `IHttpClientFactory` (`AddHttpClient<T>()`), which pools handlers and avoids socket exhaustion and stale DNS.
- ❌ Storing per-user data in a singleton field. ✔️ Shared by all users and threads → data leak between users.

## ❓ Scenario questions

**S1. After deploying, users sometimes see another user's cart. The `CartService` is singleton and keeps `CurrentUserId` in a field. Explain and fix.**
<details><summary>Show answer</summary>

Singleton is shared across all requests, so concurrent requests overwrite the field. Make it scoped, or keep no per-user state in it and pass the user id per call (read from `HttpContext.User`).
</details>

**S2. A `BackgroundService` throws "Cannot consume scoped service from singleton". Why?**
<details><summary>Show answer</summary>

Hosted services are singletons. Inject `IServiceScopeFactory` and create a scope for each iteration (see code above).
</details>
