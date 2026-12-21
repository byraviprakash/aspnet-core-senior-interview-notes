# 1.5 Configuration & Options Pattern

> **Module:** [01 – Core Framework](README.md) · **Prev:** [Model Binding & Validation](04-model-binding-validation.md)

## Simple idea

Configuration in ASP.NET Core is a set of **key/value pairs** loaded from many **providers**. Later providers **override** earlier ones.

Default order (last wins):

1. `appsettings.json`
2. `appsettings.{Environment}.json`
3. User secrets (Development only)
4. Environment variables
5. Command-line arguments

![Configuration providers](images/configuration-providers.png)

<sub>Diagram source: [images/configuration-providers.mmd](images/configuration-providers.mmd)</sub>

Nested keys use `:` in code (`"Jwt:Issuer"`) and `__` (double underscore) in environment variables (`Jwt__Issuer`).

## Options pattern

Bind a config section to a strongly typed class.

```csharp
public class JwtOptions
{
    public const string Section = "Jwt";
    [Required] public string Issuer { get; init; } = "";
    [Required] public string Audience { get; init; } = "";
    [Range(1, 1440)] public int ExpiryMinutes { get; init; } = 15;
}

builder.Services.AddOptions<JwtOptions>()
    .BindConfiguration(JwtOptions.Section)
    .ValidateDataAnnotations()
    .ValidateOnStart();             // fail at startup, not at first request

public class TokenService(IOptions<JwtOptions> options)
{
    private readonly JwtOptions _jwt = options.Value;
}
```

## `IOptions` vs `IOptionsSnapshot` vs `IOptionsMonitor` (most asked)

| | Lifetime | Picks up changes at runtime? | Use when |
|---|---|---|---|
| `IOptions<T>` | Singleton | ❌ Read once | Settings that never change while running |
| `IOptionsSnapshot<T>` | Scoped | ✅ Re-read **per request** | Per-request consistent value; **cannot** be injected into singletons |
| `IOptionsMonitor<T>` | Singleton | ✅ Always current value + `OnChange` callback | Singletons/background services that must see changes |

All three support **named options** except `IOptions<T>` (snapshot and monitor have `Get(name)`).

```csharp
public class FeatureWorker(IOptionsMonitor<FeatureOptions> monitor) : BackgroundService
{
    protected override Task ExecuteAsync(CancellationToken ct)
    {
        monitor.OnChange(o => Console.WriteLine($"Feature flag changed: {o.NewCheckout}"));
        ...
    }
}
```

## Secrets

- Never put secrets in `appsettings.json` in source control.
- Development: **User Secrets** (`dotnet user-secrets set "Jwt:Key" "..."`).
- Production: **Azure Key Vault** / AWS Secrets Manager / environment variables from a secret store; prefer **Managed Identity** over connection strings with passwords.

```csharp
builder.Configuration.AddAzureKeyVault(new Uri(vaultUrl), new DefaultAzureCredential());
```

## Environments

`ASPNETCORE_ENVIRONMENT` (or `DOTNET_ENVIRONMENT`) = `Development` / `Staging` / `Production`. Default when not set is **Production**. Use `app.Environment.IsDevelopment()`.

## Frequently asked interview questions

**Q1. Explain the configuration provider order. If a key is in appsettings.json and an environment variable, which wins?**
<details><summary>Show answer</summary>

Environment variable wins because it is added later. Command-line args win over everything in the default setup.
</details>

**Q2. Difference between `IOptions`, `IOptionsSnapshot`, `IOptionsMonitor`?**
<details><summary>Show answer</summary>

See table: IOptions = singleton, no reload; Snapshot = scoped, reload per request; Monitor = singleton, live value + change notifications.
</details>

**Q3. How do you validate configuration at startup?**
<details><summary>Show answer</summary>

`AddOptions<T>().BindConfiguration(...).ValidateDataAnnotations().ValidateOnStart()` or `.Validate(o => ..., "message")`, or implement `IValidateOptions<T>`. (+) .NET 8 has a source-generated options validator (`[OptionsValidator]`) that is AOT friendly.
</details>

**Q4. How do you store secrets safely?**
<details><summary>Show answer</summary>

User Secrets locally; Key Vault/secret manager in production, accessed with Managed Identity; never commit secrets; rotate them.
</details>

## ✏️ Common mistakes / corrections

- ❌ Injecting `IOptionsSnapshot<T>` into a singleton. ✔️ Fails (scoped into singleton). Use `IOptionsMonitor<T>`.
- ❌ Reading `IConfiguration["Some:Key"]` all over the code. ✔️ Use typed options; easier to test and validate.
- ❌ Using `:` in environment variable names on Linux. ✔️ Use `__`.
- ❌ "User Secrets are encrypted." ✔️ They are a plain JSON file outside the repo; for dev only.

## ❓ Scenario questions

**S1. You changed a feature flag in appsettings.json in production but the background worker still uses the old value. Why?**
<details><summary>Show answer</summary>

The worker uses `IOptions<T>` (read once) or the file has no `reloadOnChange`. Use `IOptionsMonitor<T>` (file providers reload on change by default), or a feature management service like Azure App Configuration.
</details>

**S2. The app started fine but crashed on the first login because the JWT key was missing. How to prevent?**
<details><summary>Show answer</summary>

Validate options with `ValidateOnStart()` so deployment fails fast at startup instead of at first use.
</details>
