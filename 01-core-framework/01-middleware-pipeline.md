# 1.1 Middleware Pipeline

> **Module:** [01 – Core Framework](README.md) · **Next:** [Dependency Injection](02-dependency-injection.md)

## Simple idea

Every HTTP request in ASP.NET Core goes through a **chain of middleware**. Each middleware can:

1. Do some work **before** the next one runs (look at the request, short-circuit it).
2. Call `next()` to pass the request on.
3. Do some work **after** the next one returns (change the response, log the time).

The response travels back through the same chain in **reverse order**. That's why we call it a pipeline (or "Russian doll" model).

![Middleware pipeline](images/middleware-pipeline.png)

<sub>Diagram source: [images/middleware-pipeline.mmd](images/middleware-pipeline.mmd)</sub>

## `Use`, `Run`, `Map`

| Method | What it does | Calls next? |
|---|---|---|
| `app.Use(...)` | Adds a middleware that can call the next one | Yes (optional) |
| `app.Run(...)` | Terminal middleware: ends the pipeline | No |
| `app.Map("/path", ...)` | Branches the pipeline by **path** | Branch has its own chain |
| `app.MapWhen(cond, ...)` | Branches by any condition; branch does **not** rejoin | Branch only |
| `app.UseWhen(cond, ...)` | Branches by condition and **rejoins** the main pipeline | Yes |

```csharp
var app = builder.Build();

app.Use(async (context, next) =>
{
    var sw = Stopwatch.StartNew();
    await next(context);                       // go to next middleware
    sw.Stop();
    app.Logger.LogInformation("{Path} took {Ms} ms", context.Request.Path, sw.ElapsedMilliseconds);
});

app.Map("/health-lite", branch => branch.Run(ctx => ctx.Response.WriteAsync("OK")));

app.Run(async ctx => await ctx.Response.WriteAsync("End of pipeline"));
```

## Recommended order (most asked)

```csharp
app.UseExceptionHandler();      // 1. catch everything below it
app.UseHsts();                  // (production)
app.UseHttpsRedirection();
app.UseStaticFiles();           // short-circuits for files – no auth cost
app.UseRouting();               // picks the endpoint
app.UseCors();                  // after routing, before auth
app.UseAuthentication();        // who are you?
app.UseAuthorization();         // are you allowed?
app.UseRateLimiter();
app.UseOutputCache();
app.MapControllers();           // endpoints
```

Rule of thumb: **exception handler first**, **authentication before authorization**, **CORS before auth**, **endpoints last**. (In .NET 6+ minimal hosting, `UseRouting`/`UseEndpoints` are added for you if you don't call them, but if you call `UseCors`/`UseAuthorization` you should know where routing happens.)

## Custom middleware (class style)

```csharp
public class CorrelationIdMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context, ILogger<CorrelationIdMiddleware> logger)
    {
        var id = context.Request.Headers["X-Correlation-Id"].FirstOrDefault() ?? Guid.NewGuid().ToString();
        context.Response.Headers["X-Correlation-Id"] = id;

        using (logger.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = id }))
        {
            await next(context);
        }
    }
}

// Program.cs
app.UseMiddleware<CorrelationIdMiddleware>();
```

Convention-based middleware is created **once** (singleton-like). So inject **scoped** services (like `DbContext`) into `InvokeAsync` parameters, **not** into the constructor.

### Factory-based middleware (+)

Implement `IMiddleware` and register it in DI. It is resolved **per request**, so constructor injection of scoped services is safe.

```csharp
public class AuditMiddleware(AppDbContext db) : IMiddleware
{
    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        await next(ctx);
        db.Audits.Add(new Audit(ctx.Request.Path, ctx.Response.StatusCode));
        await db.SaveChangesAsync();
    }
}
builder.Services.AddScoped<AuditMiddleware>();
app.UseMiddleware<AuditMiddleware>();
```

## Middleware vs Filters

| | Middleware | Filters (MVC) |
|---|---|---|
| Runs for | Every request (static files too) | Only MVC/Razor/minimal-API endpoints (endpoint filters) |
| Knows about | `HttpContext` only | Action, controller, model binding result, `ModelState` |
| Good for | Logging, CORS, auth, compression, correlation IDs | Validation, action-level caching, per-action rules |

## Frequently asked interview questions

**Q1. What is middleware and how does the request/response flow?**
<details><summary>Show answer</summary>

Middleware is a component in the request pipeline. Each one gets `HttpContext` and a `next` delegate. Request flows top-down; response flows bottom-up in reverse order. A middleware can short-circuit by not calling `next` (e.g., static files, auth failure).
</details>

**Q2. Difference between `Use`, `Run` and `Map`?**
<details><summary>Show answer</summary>

`Use` can call next; `Run` is terminal; `Map` branches by path prefix. `MapWhen` branches by predicate and does not rejoin; `UseWhen` rejoins.
</details>

**Q3. Why does order matter? Give an example of a wrong order.**
<details><summary>Show answer</summary>

Middleware runs in the order registered. `UseAuthorization()` before `UseAuthentication()` means the user is never authenticated when authorization runs → everything returns 401/403. `UseExceptionHandler()` placed late won't catch exceptions from middleware registered before it.
</details>

**Q4. How do you inject a scoped service into custom middleware?**
<details><summary>Show answer</summary>

Add it as a parameter of `InvokeAsync` (resolved per request), or implement `IMiddleware` and register it as scoped/transient. Injecting a scoped service into the constructor of convention-based middleware makes it a captive dependency.
</details>

**Q5. Can you modify response headers after calling `next()`?** (+)
<details><summary>Show answer</summary>

Only if the response has **not started** yet. Once the body begins streaming, headers are sent. Check `context.Response.HasStarted`, or use `context.Response.OnStarting(...)` to set headers just before they are sent.
</details>

## ✏️ Common mistakes / corrections

- ❌ "Middleware and filters are the same." ✔️ Filters run **inside** the MVC/endpoint layer and know about actions and model state; middleware doesn't.
- ❌ Writing to the response and then calling `next()`. ✔️ This can throw "headers already sent" errors. If you write, usually don't call next.
- ❌ Putting `UseStaticFiles()` after `UseAuthorization()` without reason. ✔️ Static files then pay auth cost (or get blocked). Put it early unless files must be protected.

## ❓ Scenario questions

**S1. Your API returns 401 for every request even with a valid JWT. The token validates fine in jwt.io. What do you check first?**
<details><summary>Show answer</summary>

Middleware order: `UseAuthentication()` must be before `UseAuthorization()`, and both after `UseRouting()` (if called explicitly). Then check the `Authority`/`Audience`/`Issuer` settings and the default scheme.
</details>

**S2. You need to measure total request time including exceptions. Where do you put the timing middleware?**
<details><summary>Show answer</summary>

At the very top (before `UseExceptionHandler`), and wrap `await next()` in try/finally so the time is logged even if something throws. Or use built-in OpenTelemetry/`http.server.request.duration` metrics.
</details>
