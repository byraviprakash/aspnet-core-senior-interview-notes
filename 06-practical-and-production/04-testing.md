# 6.4 Unit & Integration Testing

> **Module:** [06 – Practical & Production](README.md) · **Prev:** [Background Jobs](03-background-jobs.md) · **Next:** [Docker, CI/CD & Azure](05-docker-cicd-azure.md)

## Test pyramid

![Test pyramid](images/test-pyramid.png)

<sub>Diagram source: [images/test-pyramid.mmd](images/test-pyramid.mmd)</sub>

| Type | Tests | Speed | Tools |
|---|---|---|---|
| **Unit** | One class/method, dependencies mocked | ms | xUnit / NUnit / MSTest, Moq / NSubstitute, FluentAssertions / Shouldly |
| **Integration** | API + real DB/infra in-process | seconds | `WebApplicationFactory`, Testcontainers, Respawn |
| **End-to-end** | Whole system through UI/API | slow | Playwright, Postman/Newman |
| Contract (+) | API agreements between services | fast | Pact |

## Unit test (xUnit + NSubstitute)

```csharp
public class OrderServiceTests
{
    [Fact]
    public async Task PlaceOrder_WhenStockIsLow_ReturnsFailure()
    {
        var inventory = Substitute.For<IInventoryClient>();
        inventory.GetStockAsync("SKU-1").Returns(0);
        var sut = new OrderService(inventory, Substitute.For<IOrderRepository>());

        var result = await sut.PlaceAsync(new("SKU-1", Quantity: 2));

        Assert.False(result.IsSuccess);
        Assert.Equal("OutOfStock", result.Error.Code);
    }

    [Theory]
    [InlineData(0)] [InlineData(-1)]
    public async Task PlaceOrder_InvalidQuantity_Fails(int qty) { ... }
}
```

Pattern: **Arrange – Act – Assert**. Name: `Method_Scenario_Expected`.

Time: inject `TimeProvider` (.NET 8+) instead of using `DateTime.UtcNow`, and use `FakeTimeProvider` in tests. (+)

## Integration test with WebApplicationFactory + Testcontainers

```csharp
public class ApiFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    private readonly MsSqlContainer _db = new MsSqlBuilder().Build();

    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<DbContextOptions<AppDbContext>>();
            services.AddDbContext<AppDbContext>(o => o.UseSqlServer(_db.GetConnectionString()));
            services.AddAuthentication("Test").AddScheme<AuthenticationSchemeOptions, TestAuthHandler>("Test", _ => { });
        });

    public async Task InitializeAsync()
    {
        await _db.StartAsync();
        using var scope = Services.CreateScope();
        await scope.ServiceProvider.GetRequiredService<AppDbContext>().Database.MigrateAsync();
    }
    public new Task DisposeAsync() => _db.DisposeAsync().AsTask();
}

public class OrdersApiTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    [Fact]
    public async Task Post_Order_Returns201()
    {
        var client = factory.CreateClient();
        var res = await client.PostAsJsonAsync("/api/orders", new { sku = "SKU-1", quantity = 1 });
        Assert.Equal(HttpStatusCode.Created, res.StatusCode);
    }
}
```

For top-level statements, make `Program` visible to tests: add `public partial class Program { }` at the end of Program.cs (not needed from .NET 10, which generates it). 

## What to test where

- **Unit**: domain rules, calculations, handlers with complex logic.
- **Integration**: routing, model binding, validation, auth, EF mappings, real SQL behavior, middleware.
- Don't unit test framework code or trivial getters.

## Frequently asked interview questions

**Q1. Unit vs integration tests?**
<details><summary>Show answer</summary>

Unit: one unit in isolation with fakes, very fast. Integration: multiple real components together (API + DB), slower but catches wiring/config/SQL issues.
</details>

**Q2. How do you integration-test an ASP.NET Core API?**
<details><summary>Show answer</summary>

`WebApplicationFactory<Program>` creates an in-memory test server and `HttpClient`; override services in `ConfigureTestServices`; use a real DB in Docker via Testcontainers; reset data with Respawn; fake auth with a test scheme.
</details>

**Q3. Why not use EF Core InMemory provider for tests?**
<details><summary>Show answer</summary>

It's not a relational DB: no transactions, constraints, SQL translation differences. Tests pass while production fails. Use SQLite in-memory (closer) or better, the real DB engine with Testcontainers.
</details>

**Q4. Mock vs stub vs fake?** (+)
<details><summary>Show answer</summary>

Stub: returns canned data. Mock: also verifies interactions (was `SendAsync` called?). Fake: a working lightweight implementation (in-memory repository).
</details>

## ✏️ Common mistakes / corrections

- ❌ Mocking `DbContext`/`DbSet`. ✔️ Painful and unrealistic; test data access with a real DB.
- ❌ Tests depending on each other or on execution order. ✔️ Each test sets up its own data.
- ❌ Chasing 100% coverage. ✔️ Cover important behavior and risky code.

## ❓ Scenario questions

**S1. Unit tests all pass but production fails because a unique index is violated. What testing gap?**
<details><summary>Show answer</summary>

No integration tests against a real relational DB. Add Testcontainers-based tests for repositories/endpoints.
</details>
