# Module 01 – Core Framework

> [⬅ Back to main index](../README.md)

How ASP.NET Core itself works: the request pipeline, DI, routing, filters, binding and configuration. These are asked in almost **every** senior interview.

| # | Topic | Key interview points |
|---|---|---|
| 1.1 | [Middleware Pipeline](01-middleware-pipeline.md) | Order, `Use`/`Run`/`Map`, custom middleware, middleware vs filters |
| 1.2 | [Dependency Injection](02-dependency-injection.md) | Lifetimes, captive dependency, keyed services, scopes in background services |
| 1.3 | [Request Lifecycle, Routing & Filters](03-routing-filters-request-lifecycle.md) | Endpoint routing, filter order, endpoint filters |
| 1.4 | [Model Binding & Validation](04-model-binding-validation.md) | Binding sources, `[ApiController]`, over-posting, FluentValidation |
| 1.5 | [Configuration & Options](05-configuration-options-pattern.md) | Provider order, `IOptions` vs Snapshot vs Monitor, secrets |
