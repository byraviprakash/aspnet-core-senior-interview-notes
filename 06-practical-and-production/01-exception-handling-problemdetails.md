# 6.1 Global Exception Handling & ProblemDetails

> **Module:** [06 – Practical & Production](README.md) · **Next:** [API Versioning](02-api-versioning.md)

## Goal

- Catch **all** unhandled exceptions in one place.
- Return a **consistent** error format (RFC 9457 **ProblemDetails**, which replaced RFC 7807).
- Log the details; **never** return stack traces to clients in production.

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "detail": "Order 42 was not found.",
  "instance": "/api/orders/42",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

## Modern approach (.NET 8+): `IExceptionHandler`

```csharp
public class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> log, IProblemDetailsService pds) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        var (status, title) = ex switch
        {
            NotFoundException   => (StatusCodes.Status404NotFound, "Not Found"),
            ValidationException => (StatusCodes.Status400BadRequest, "Validation failed"),
            ConflictException   => (StatusCodes.Status409Conflict, "Conflict"),
            _                   => (StatusCodes.Status500InternalServerError, "Server error")
        };

        if (status >= 500) log.LogError(ex, "Unhandled exception");
        else log.LogWarning(ex, "Handled {Status}", status);

        ctx.Response.StatusCode = status;
        return await pds.TryWriteAsync(new()
        {
            HttpContext = ctx,
            ProblemDetails = { Status = status, Title = title, Detail = status < 500 ? ex.Message : null }
        });
    }
}

builder.Services.AddProblemDetails(o => o.CustomizeProblemDetails = c =>
    c.ProblemDetails.Extensions["traceId"] = Activity.Current?.Id ?? c.HttpContext.TraceIdentifier);
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

app.UseExceptionHandler();      // first in the pipeline
app.UseStatusCodePages();       // ProblemDetails for empty 404/405 etc.
```

![Exception handling flow](images/exception-handling.png)

<sub>Diagram source: [images/exception-handling.mmd](images/exception-handling.mmd)</sub>

Multiple `IExceptionHandler`s run in registration order until one returns `true`.

## Exceptions vs Result pattern (senior discussion)

Exceptions are for **exceptional** situations. Using them for normal flow (validation failures, "not found") is slower and hides control flow. Many teams use a **Result** type for expected failures:

```csharp
public async Task<Result<OrderDto>> GetAsync(Guid id) =>
    await db.Orders.FindAsync(id) is { } o ? Result.Success(o.ToDto()) : Result.Failure<OrderDto>(Errors.OrderNotFound);

// endpoint maps Result → TypedResults.Ok / TypedResults.Problem
```

Both approaches are fine if consistent. Mention the trade-off. (+)

## Frequently asked interview questions

**Q1. How do you implement global exception handling in ASP.NET Core?**
<details><summary>Show answer</summary>

`UseExceptionHandler()` + `IExceptionHandler` implementations (.NET 8+) + `AddProblemDetails()`. Older: custom middleware with try/catch around `next()`, or `UseExceptionHandler("/error")` with an error endpoint.
</details>

**Q2. What is ProblemDetails?**
<details><summary>Show answer</summary>

A standard JSON format for HTTP API errors (RFC 9457): `type`, `title`, `status`, `detail`, `instance`, plus extensions. `[ApiController]` uses it for validation errors (`ValidationProblemDetails`).
</details>

**Q3. Middleware vs exception filter for global errors?**
<details><summary>Show answer</summary>

Middleware/IExceptionHandler catches everything in the pipeline; exception filters only cover MVC actions. Use middleware for global handling.
</details>

**Q4. Exceptions or Result pattern for business errors?**
<details><summary>Show answer</summary>

Result for expected outcomes (validation, not found, business rule violations); exceptions for unexpected failures. Global handler as a safety net either way.
</details>

## ✏️ Common mistakes / corrections

- ❌ try/catch in every controller action. ✔️ One global handler.
- ❌ Returning `ex.ToString()` to clients. ✔️ Information disclosure; log it, return a trace id.
- ❌ `catch (Exception) { }` swallowing errors. ✔️ Log, rethrow with `throw;` (not `throw ex;`, which resets the stack trace).

## ❓ Scenario questions

**S1. Clients receive HTML error pages from the API in production. Why and fix?**
<details><summary>Show answer</summary>

Default/IIS error pages or developer exception page config. Add `AddProblemDetails`, `UseExceptionHandler`, `UseStatusCodePages` so all errors return JSON ProblemDetails.
</details>

**S2. Support can't connect a user's error to the logs. What do you add?**
<details><summary>Show answer</summary>

Include `traceId` in every ProblemDetails response and in every log entry (OpenTelemetry/Activity), so support can search logs by it.
</details>
