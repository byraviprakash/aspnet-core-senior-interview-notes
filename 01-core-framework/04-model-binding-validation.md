# 1.4 Model Binding & Validation

> **Module:** [01 – Core Framework](README.md) · **Prev:** [Routing & Filters](03-routing-filters-request-lifecycle.md) · **Next:** [Configuration & Options](05-configuration-options-pattern.md)

## Simple idea

**Model binding** takes data from the HTTP request (route, query, headers, body, form) and turns it into C# parameters/objects. **Validation** then checks that data (required, ranges, formats).

## Binding sources

| Attribute | Reads from | Example |
|---|---|---|
| `[FromRoute]` | URL segment | `/orders/{id}` |
| `[FromQuery]` | Query string | `?page=2` |
| `[FromBody]` | Request body (JSON) | Only **one** per action |
| `[FromForm]` | Form fields / files | `IFormFile` |
| `[FromHeader]` | Header | `X-Tenant-Id` |
| `[FromServices]` | DI container | Rarely needed now (inferred) |

With `[ApiController]`, sources are **inferred**: complex types → body, simple types → route/query, `IFormFile` → form.

## `[ApiController]` gives you

- Automatic **400** with `ValidationProblemDetails` when `ModelState` is invalid (no need for `if (!ModelState.IsValid)`).
- Binding source inference.
- Attribute routing is required.
- ProblemDetails for error status codes.

## Validation options

```csharp
public record CreateOrder(
    [Required, StringLength(50)] string CustomerId,
    [Range(1, 100)] int Quantity,
    [EmailAddress] string? NotifyEmail);
```

### FluentValidation (popular in real projects) (+)

```csharp
public class CreateOrderValidator : AbstractValidator<CreateOrder>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerId).NotEmpty().MaximumLength(50);
        RuleFor(x => x.Quantity).InclusiveBetween(1, 100);
        RuleFor(x => x.NotifyEmail).EmailAddress().When(x => x.NotifyEmail is not null);
    }
}
```

Note: FluentValidation's **automatic** ASP.NET MVC integration package is deprecated; call `validator.ValidateAsync()` yourself (in the handler, a filter or a pipeline behavior).

### Minimal APIs

Minimal APIs did not validate DataAnnotations automatically before .NET 10. From **.NET 10**, call `builder.Services.AddValidation();` and DataAnnotations on parameters/records are validated, returning a 400 ProblemDetails. On older versions use endpoint filters or FluentValidation.

## Over-posting (mass assignment) – security favourite

If you bind directly to your **EF entity**, a client can send extra fields (`"isAdmin": true`, `"price": 0`) and they get saved.

✔️ Use **DTOs/request models** with only the allowed fields, then map to the entity.

## Frequently asked interview questions

**Q1. How does ASP.NET Core decide where to bind a parameter from?**
<details><summary>Show answer</summary>

Explicit attributes first. With `[ApiController]`: complex types from body, `IFormFile` from form, names matching route params from route, other simple types from query, registered services from DI.
</details>

**Q2. Why can you have only one `[FromBody]`?**
<details><summary>Show answer</summary>

The body is a forward-only stream read once by an input formatter. Wrap multiple objects into one request DTO.
</details>

**Q3. What does `[ApiController]` do?**
<details><summary>Show answer</summary>

Auto 400 on invalid model state, binding inference, required attribute routing, ProblemDetails responses, multipart/form-data inference.
</details>

**Q4. What is over-posting and how do you prevent it?**
<details><summary>Show answer</summary>

Client sets properties you didn't intend to expose by binding directly to entities. Prevent with DTOs, explicit mapping, or `[Bind]` (MVC). DTOs are the standard answer.
</details>

**Q5. How would you write a custom model binder?** (+)
<details><summary>Show answer</summary>

Implement `IModelBinder` (and optionally `IModelBinderProvider`), read values from `bindingContext.ValueProvider`, set `bindingContext.Result = ModelBindingResult.Success(value)`. For simple cases, a type with a static `TryParse` or `BindAsync` method works in minimal APIs and is simpler.
</details>

## ✏️ Common mistakes / corrections

- ❌ Checking `ModelState.IsValid` manually in every `[ApiController]` action. ✔️ Not needed, the framework returns 400 already (unless you disable `SuppressModelStateInvalidFilter`).
- ❌ Doing business validation (e.g., "customer exists") with attributes. ✔️ Attributes are for shape/format; business rules belong in the domain/service layer.
- ❌ `int Quantity` with `[Required]` and thinking a missing value fails. ✔️ Non-nullable value types default to 0, so `[Required]` doesn't catch it. Use `int?` with `[Required]`, or `[Range]`.

## ❓ Scenario questions

**S1. A client posts an order with `"status":"Paid"` and the order is stored as paid without payment. What went wrong?**
<details><summary>Show answer</summary>

Over-posting: the action binds directly to the `Order` entity. Use a `CreateOrderRequest` DTO without `Status`; set status on the server.
</details>

**S2. A field `Quantity` is missing in JSON but no validation error is returned. Why?**
<details><summary>Show answer</summary>

`int` defaults to 0 and `[Required]` on non-nullable value types does nothing useful. Use `int?` + `[Required]` or `[Range(1, …)]`.
</details>
