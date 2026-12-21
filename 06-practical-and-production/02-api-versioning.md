# 6.2 API Versioning

> **Module:** [06 – Practical & Production](README.md) · **Prev:** [Exception Handling](01-exception-handling-problemdetails.md) · **Next:** [Background Jobs](03-background-jobs.md)

## Why

Clients (mobile apps especially) can't all update at once. A **breaking change** (removing a field, renaming, changing types or behavior) needs a **new version** while the old one keeps working.

Non-breaking (no new version needed): adding optional fields, adding new endpoints.

## Strategies

| Strategy | Example | Pros | Cons |
|---|---|---|---|
| **URL path** | `/api/v2/orders` | Very visible, easy to route/cache | URL changes per version |
| **Query string** | `/api/orders?api-version=2.0` | Simple | Easy to forget, caching nuances |
| **Header** | `X-Api-Version: 2.0` | Clean URLs | Not visible, harder to test in browser |
| **Media type** | `Accept: application/vnd.shop.v2+json` | RESTful purist | Complex |

URL path is the most common choice for public APIs.

## Asp.Versioning (the current library)

`Microsoft.AspNetCore.Mvc.Versioning` is old; use **`Asp.Versioning.Http`** (minimal APIs) / **`Asp.Versioning.Mvc`** (controllers).

```csharp
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.ReportApiVersions = true;                         // api-supported-versions header
    o.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"));
}).AddMvc().AddApiExplorer(o => { o.GroupNameFormat = "'v'VVV"; o.SubstituteApiVersionInUrl = true; });

[ApiController]
[ApiVersion("1.0", Deprecated = true)]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/orders")]
public class OrdersController : ControllerBase
{
    [HttpGet("{id}"), MapToApiVersion("1.0")] public IActionResult GetV1(int id) => Ok(/* old shape */);
    [HttpGet("{id}"), MapToApiVersion("2.0")] public IActionResult GetV2(int id) => Ok(/* new shape */);
}
```

![Versioning flow](images/api-versioning.png)

<sub>Diagram source: [images/api-versioning.mmd](images/api-versioning.mmd)</sub>

## Versioning lifecycle (senior point) (+)

1. Release v2, mark v1 **deprecated** (`Deprecation`/`Sunset` headers, docs, changelog).
2. Monitor v1 traffic per client.
3. Communicate the sunset date; remove v1 after it.
4. Keep the number of live versions small (2 is ideal).

## Frequently asked interview questions

**Q1. What strategies exist for API versioning and which do you prefer?**
<details><summary>Show answer</summary>

URL, query string, header, media type. URL segment is the most common for public APIs because it's explicit and cache/routing friendly; header for internal APIs if clean URLs matter.
</details>

**Q2. What counts as a breaking change?**
<details><summary>Show answer</summary>

Removing/renaming fields or endpoints, changing types, making optional inputs required, changing status codes or semantics, changing auth requirements.
</details>

**Q3. How do you version Swagger/OpenAPI docs?**
<details><summary>Show answer</summary>

Use `AddApiExplorer` from Asp.Versioning and generate one OpenAPI document per version group (Swashbuckle or built-in `Microsoft.AspNetCore.OpenApi` with `AddOpenApi("v1")`, `AddOpenApi("v2")`).
</details>

**Q4. How do you retire an old version?** (+)
<details><summary>Show answer</summary>

Deprecate with headers and docs, track usage, notify clients, set a sunset date, then remove.
</details>

## ✏️ Common mistakes / corrections

- ❌ Creating a new version for every small change. ✔️ Only for breaking changes.
- ❌ Copy-pasting entire controllers per version. ✔️ Share application logic; version only the contract (DTOs, mapping).
- ❌ Assuming Swashbuckle is in the .NET 9+ template. ✔️ The template now uses `Microsoft.AspNetCore.OpenApi` (`AddOpenApi`/`MapOpenApi`); add Swagger UI or Scalar yourself if needed.

## ❓ Scenario questions

**S1. You must rename `customerName` to `fullName` in the order response, and 30% of users use an old mobile app. What do you do?**
<details><summary>Show answer</summary>

Release v2 with `fullName`; keep v1 returning `customerName` (both map from the same domain model); mark v1 deprecated; force/encourage app updates; remove v1 after traffic drops.
</details>
