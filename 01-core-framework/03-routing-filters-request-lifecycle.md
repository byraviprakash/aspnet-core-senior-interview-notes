# 1.3 Request Lifecycle, Routing & Filters

> **Module:** [01 – Core Framework](README.md) · **Prev:** [Dependency Injection](02-dependency-injection.md) · **Next:** [Model Binding & Validation](04-model-binding-validation.md)

## Request lifecycle (big picture)

1. **Kestrel** receives the request (often behind IIS, Nginx, YARP or a cloud load balancer).
2. `HttpContext` is created.
3. **Middleware pipeline** runs (exception handling, HTTPS, static files, routing, CORS, auth…).
4. **Routing** matches the URL to an **endpoint** (`UseRouting`).
5. **Endpoint** executes (`MapControllers`/`MapGet`): for MVC this runs the **filter pipeline**, model binding, the action, and result execution.
6. Response flows back through the middleware.

![Request lifecycle](images/request-lifecycle.png)

<sub>Diagram source: [images/request-lifecycle.mmd](images/request-lifecycle.mmd)</sub>

## Routing

**Endpoint routing** (since 3.0) splits routing into two steps: `UseRouting` *selects* the endpoint, and the endpoint middleware *executes* it. Anything between them (CORS, auth) can read the selected endpoint's metadata (like `[Authorize]`).

```csharp
// Attribute routing (preferred for APIs)
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    [HttpGet("{id:int}")]                   // route constraint
    public ActionResult<OrderDto> Get(int id) => ...;
}

// Minimal API
app.MapGet("/api/products/{id:guid}", (Guid id, IProductService s) => s.Get(id));

// Route groups (.NET 7+)
var orders = app.MapGroup("/api/orders").RequireAuthorization();
orders.MapGet("/", GetAll);
orders.MapPost("/", Create);
```

- **Conventional routing** (`{controller}/{action}/{id?}`) is mostly for MVC with views.
- **Constraints**: `int`, `guid`, `min(1)`, `regex(...)`. Constraints are for **matching**, not for input validation (a mismatch gives 404, not 400).

## Filters (MVC filter pipeline)

Order in which filter types run:

![Filter pipeline](images/filter-pipeline.png)

<sub>Diagram source: [images/filter-pipeline.mmd](images/filter-pipeline.mmd)</sub>

| Filter | Runs | Typical use |
|---|---|---|
| **Authorization** | First | Custom auth checks (prefer policies though) |
| **Resource** | Before model binding, after everything | Caching, short-circuit early |
| **Action** | Before/after action method | Logging, validation, changing arguments |
| **Exception** | When action/filters throw | Turn exceptions into responses (MVC only) |
| **Result** | Before/after the result executes | Add headers, wrap responses |
| **Endpoint filters** (minimal APIs, .NET 7+) | Around a minimal-API handler | Validation, logging |

```csharp
public class TimingFilter(ILogger<TimingFilter> log) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext ctx, ActionExecutionDelegate next)
    {
        var sw = Stopwatch.StartNew();
        var executed = await next();
        log.LogInformation("{Action} took {Ms} ms", ctx.ActionDescriptor.DisplayName, sw.ElapsedMilliseconds);
    }
}

builder.Services.AddControllers(o => o.Filters.Add<TimingFilter>());   // global
// or per action: [ServiceFilter(typeof(TimingFilter))] / [TypeFilter(typeof(TimingFilter))]
```

**Scope order**: Global → Controller → Action on the way in, reverse on the way out. You can change it with `Order`.

### Endpoint filter (minimal API)

```csharp
app.MapPost("/api/users", (CreateUser cmd) => Results.Ok())
   .AddEndpointFilter(async (ctx, next) =>
   {
       var cmd = ctx.GetArgument<CreateUser>(0);
       if (string.IsNullOrWhiteSpace(cmd.Email)) return Results.ValidationProblem(new() { ["Email"] = ["Required"] });
       return await next(ctx);
   });
```

## Frequently asked interview questions

**Q1. Explain the request lifecycle of an ASP.NET Core Web API request.**
<details><summary>Show answer</summary>

Kestrel → HttpContext → middleware → routing selects endpoint → (CORS/auth read endpoint metadata) → endpoint executes: filters → model binding → validation → action → result → response back through middleware.
</details>

**Q2. What is the order of filters?**
<details><summary>Show answer</summary>

Authorization → Resource → (model binding) → Action → action method → Action (after) → Result → Resource (after). Exception filters run if an action or action/result-related filter throws (not for errors in result execution itself in all cases).
</details>

**Q3. `ServiceFilter` vs `TypeFilter`?**
<details><summary>Show answer</summary>

`ServiceFilter` resolves the filter from DI (must be registered). `TypeFilter` creates it with `ActivatorUtilities`, so it doesn't need registration and can take extra constructor arguments.
</details>

**Q4. Exception filter vs exception-handling middleware: which for global errors?**
<details><summary>Show answer</summary>

Middleware (`UseExceptionHandler` + `IExceptionHandler`). Exception filters only catch errors inside MVC actions/filters; middleware catches everything, including routing and other middleware.
</details>

**Q5. Why is `UseRouting` separate from endpoint execution?** (+)
<details><summary>Show answer</summary>

So middleware in between (CORS, authorization, rate limiting, output cache) can see which endpoint was chosen and its metadata (`[Authorize]`, `[EnableCors]`, `RequireRateLimiting`) before it executes.
</details>

## ✏️ Common mistakes / corrections

- ❌ Using route constraints for validation (`{age:min(18)}`). ✔️ Bad input then gives 404, which is confusing. Validate in the model and return 400.
- ❌ "Action filters run for minimal APIs." ✔️ Minimal APIs use **endpoint filters**, not MVC filters.

## ❓ Scenario questions

**S1. Every action in a controller needs to check a tenant header and return 400 if missing. Middleware or filter?**
<details><summary>Show answer</summary>

If only these MVC actions need it: an action/resource filter on the controller (it can return `BadRequestObjectResult`). If every request in the app needs it: middleware.
</details>

**S2. You want responses of an expensive GET action cached before model binding even happens. Which filter?**
<details><summary>Show answer</summary>

A resource filter (runs before model binding and can short-circuit). In practice, use built-in output caching (`[OutputCache]`).
</details>
