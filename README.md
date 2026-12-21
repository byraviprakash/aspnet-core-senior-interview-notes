# Senior ASP.NET Core Engineer – Interview Notes

Notes for the topics asked most often in **senior ASP.NET Core / .NET backend** interviews. Each topic explains the idea in simple English, shows C# / ASP.NET Core code, and ends with frequently asked questions and scenario questions (answers hidden).

Code targets modern .NET (**.NET 8 / .NET 10 LTS**, works on .NET 11). Where behavior differs by version, the note says so.

## How these notes are organised

```
aspnet-core-senior-interview-notes/
├── README.md                     ← you are here (index)
├── 01-core-framework/
│   ├── README.md                 ← module index
│   ├── 01-....md                 ← one file per topic
│   └── images/                   ← diagrams (.png) + Mermaid source (.mmd)
├── 02-csharp-and-runtime/
├── 03-data-access/
├── 04-security/
├── 05-performance-and-architecture/
└── 06-practical-and-production/
```

Every topic file has: **simple notes**, **diagrams**, **C# code**, **❓ frequently asked interview questions**, **✏️ common mistakes / corrections** and **❓ scenario questions**.

## Legend

| Mark | Meaning |
|------|---------|
| (+) | Extra / deeper content added beyond the basics: advanced points, newer .NET features, interview tips |
| ✏️ **Common mistakes / corrections** | Wrong or outdated ideas you often hear, with the correct version |
| ❓ **Questions** | Interview-style practice. Answers are hidden – click **Show answer** |

## Roadmap

![Roadmap](images/roadmap.png)

<sub>Diagram source: [images/roadmap.mmd](images/roadmap.mmd)</sub>

## Table of contents

| Module / Topic | What you'll be asked |
|---|---|
| **[01 – Core Framework](01-core-framework/README.md)** | |
| 1.1 [Middleware Pipeline](01-core-framework/01-middleware-pipeline.md) | Order, `Use`/`Run`/`Map`, custom middleware |
| 1.2 [Dependency Injection](01-core-framework/02-dependency-injection.md) | Lifetimes, captive dependency, keyed services |
| 1.3 [Request Lifecycle, Routing & Filters](01-core-framework/03-routing-filters-request-lifecycle.md) | Endpoint routing, filter order |
| 1.4 [Model Binding & Validation](01-core-framework/04-model-binding-validation.md) | Binding sources, `[ApiController]`, over-posting |
| 1.5 [Configuration & Options](01-core-framework/05-configuration-options-pattern.md) | Provider order, `IOptions` vs Snapshot vs Monitor |
| **[02 – C# & Runtime](02-csharp-and-runtime/README.md)** | |
| 2.1 [async/await](02-csharp-and-runtime/01-async-await.md) | Deadlocks, thread-pool starvation, `ValueTask` |
| 2.2 [GC, Memory, IDisposable & Span](02-csharp-and-runtime/02-gc-memory-disposable-span.md) | Generations, LOH, Dispose, `Span<T>` |
| 2.3 [LINQ, IEnumerable vs IQueryable](02-csharp-and-runtime/03-linq-ienumerable-iqueryable.md) | Deferred execution, expression trees |
| **[03 – Data Access](03-data-access/README.md)** | |
| 3.1 [EF Core: Tracking, Loading & N+1](03-data-access/01-ef-core-tracking-n-plus-1.md) | `AsNoTracking`, `Include`, N+1, split queries |
| 3.2 [Transactions, Concurrency & Migrations](03-data-access/02-ef-core-transactions-concurrency-migrations.md) | Isolation, optimistic concurrency, safe migrations |
| 3.3 [Dapper vs EF & SQL Performance](03-data-access/03-dapper-vs-ef-sql-performance.md) | Indexes, execution plans, pagination |
| **[04 – Security](04-security/README.md)** | |
| 4.1 [JWT & Refresh Tokens](04-security/01-jwt-and-refresh-tokens.md) | Validation, rotation, revocation |
| 4.2 [OAuth 2.0 & OpenID Connect](04-security/02-oauth2-openid-connect.md) | Auth Code + PKCE, client credentials |
| 4.3 [Authorization Policies](04-security/03-authorization-policies.md) | Policies, resource-based auth, IDOR |
| 4.4 [CORS, CSRF & Rate Limiting](04-security/04-cors-csrf-rate-limiting.md) | Preflight, CSRF, 429, distributed limits |
| **[05 – Performance & Architecture](05-performance-and-architecture/README.md)** | |
| 5.1 [Caching](05-performance-and-architecture/01-caching.md) | Memory vs Redis vs HybridCache, output caching |
| 5.2 [Clean Architecture & SOLID](05-performance-and-architecture/02-clean-architecture-solid.md) | Layers, dependency inversion, SOLID examples |
| 5.3 [CQRS, MediatR & Repository](05-performance-and-architecture/03-cqrs-mediatr-repository.md) | Pipeline behaviors, repository debate |
| 5.4 [Microservices, API Gateway & Messaging](05-performance-and-architecture/04-microservices-gateway-messaging.md) | YARP, RabbitMQ vs Kafka, Saga, Outbox |
| 5.5 [Resilience & Idempotency](05-performance-and-architecture/05-resilience-idempotency.md) | Polly v8, circuit breaker, idempotency keys |
| 5.6 [Logging, Observability & Health Checks](05-performance-and-architecture/06-logging-observability-health-checks.md) | Serilog, OpenTelemetry, liveness vs readiness |
| **[06 – Practical & Production](06-practical-and-production/README.md)** | |
| 6.1 [Exception Handling & ProblemDetails](06-practical-and-production/01-exception-handling-problemdetails.md) | `IExceptionHandler`, RFC 9457 |
| 6.2 [API Versioning](06-practical-and-production/02-api-versioning.md) | Strategies, Asp.Versioning |
| 6.3 [Background Jobs](06-practical-and-production/03-background-jobs.md) | `BackgroundService`, Hangfire |
| 6.4 [Unit & Integration Testing](06-practical-and-production/04-testing.md) | `WebApplicationFactory`, Testcontainers |
| 6.5 [Docker, CI/CD & Azure](06-practical-and-production/05-docker-cicd-azure.md) | Multi-stage builds, deployment strategies |
| 6.6 [System Design Round](06-practical-and-production/06-system-design-round.md) | URL shortener, order system |

## Top 10 "must be ready" questions (+)

If you have only one evening, make sure you can answer these out loud:

1. Explain the middleware pipeline and the correct order of auth middleware.
2. Singleton vs Scoped vs Transient, and what a captive dependency is.
3. Why `.Result` is bad in ASP.NET Core even without deadlocks.
4. `IEnumerable` vs `IQueryable` and the N+1 problem in EF Core.
5. Optimistic concurrency with a `RowVersion`.
6. JWT validation, refresh token rotation and logout.
7. How you would cache data across multiple instances and invalidate it.
8. Outbox pattern and idempotent consumers.
9. Circuit breaker + retries with jitter, and why POST needs an idempotency key.
10. How you'd find the cause of a production slowdown (logs, metrics, traces, dumps).

## Tips for the interview (+)

- Answer with **"what, why, trade-off, example from my project"**.
- Seniors are expected to say **"it depends"** and then explain **on what**.
- Mention version-specific details only when sure (e.g., "from .NET 8 we have `IExceptionHandler`").
