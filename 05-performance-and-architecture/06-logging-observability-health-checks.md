# 5.6 Logging, Observability & Health Checks

> **Module:** [05 – Performance & Architecture](README.md) · **Prev:** [Resilience & Idempotency](05-resilience-idempotency.md)

## Three pillars of observability

| Pillar | Answers | .NET tools |
|---|---|---|
| **Logs** | What happened? | `ILogger`, Serilog, NLog |
| **Metrics** | How much / how fast? (counts, latency, CPU) | `System.Diagnostics.Metrics`, Prometheus, Azure Monitor |
| **Traces** | Where did time go across services? | `Activity`/`ActivitySource`, OpenTelemetry, Jaeger, App Insights |

![Observability](images/observability.png)

<sub>Diagram source: [images/observability.mmd](images/observability.mmd)</sub>

## Structured logging

Log **message templates** with named properties, not string concatenation. Properties become searchable fields.

```csharp
// ✔️ structured
logger.LogInformation("Order {OrderId} placed by {CustomerId} total {Total}", order.Id, customerId, order.Total);

// ❌ string interpolation – loses structure, allocates even when level is disabled
logger.LogInformation($"Order {order.Id} placed");
```

High-performance logging with the source generator (+):

```csharp
public static partial class Log
{
    [LoggerMessage(Level = LogLevel.Warning, Message = "Payment {PaymentId} failed: {Reason}")]
    public static partial void PaymentFailed(this ILogger logger, Guid paymentId, string reason);
}
```

### Serilog setup

```csharp
builder.Host.UseSerilog((ctx, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)
    .Enrich.FromLogContext()
    .WriteTo.Console(new Serilog.Formatting.Compact.CompactJsonFormatter()));

app.UseSerilogRequestLogging();   // one summary log line per request
```

Log levels: Trace < Debug < Information < Warning < Error < Critical. Production usually Information (Warning for noisy framework categories).

**Never log** passwords, tokens, full card numbers, or unnecessary personal data.

## OpenTelemetry

Vendor-neutral standard for traces, metrics and logs. Export via **OTLP** to any backend.

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-api"))
    .WithTracing(t => t.AddAspNetCoreInstrumentation()
                       .AddHttpClientInstrumentation()
                       .AddSource("Orders")                // your own ActivitySource
                       .AddOtlpExporter())
    .WithMetrics(m => m.AddAspNetCoreInstrumentation()
                       .AddRuntimeInstrumentation()
                       .AddOtlpExporter());
builder.Logging.AddOpenTelemetry(o => o.AddOtlpExporter());
```

**Distributed tracing**: a **trace id** travels across services in the W3C `traceparent` header. `HttpClient` and ASP.NET Core propagate it automatically. Each unit of work is a **span** (`Activity`).

## Health checks

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddSqlServer(connStr, tags: ["ready"])                 // AspNetCore.HealthChecks.* packages
    .AddRedis(redisConn, tags: ["ready"]);

app.MapHealthChecks("/health/live",  new() { Predicate = c => c.Tags.Contains("live") });
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

| Probe | Question | If it fails |
|---|---|---|
| **Liveness** | Is the process alive (not deadlocked)? | Kubernetes **restarts** the container |
| **Readiness** | Can it serve traffic now (DB reachable, warmed up)? | Removed from load balancer, **not** restarted |
| **Startup** | Has it finished starting? | Delays other probes |

Don't put external dependencies in **liveness**: if the DB is down, restarting all pods won't help and causes a restart storm.

## Frequently asked interview questions

**Q1. What is structured logging and why use it?**
<details><summary>Show answer</summary>

Logs as events with named properties (JSON) instead of plain text, so you can query/filter (`OrderId = 42`) in tools like Seq, Elastic, App Insights.
</details>

**Q2. How do you trace a request across 5 microservices?**
<details><summary>Show answer</summary>

Distributed tracing with OpenTelemetry: W3C trace context propagated in headers, spans exported to a backend (Jaeger/Tempo/App Insights); include trace id in logs to correlate.
</details>

**Q3. Liveness vs readiness?**
<details><summary>Show answer</summary>

Liveness = restart me if broken; readiness = don't send me traffic right now. Dependencies belong to readiness.
</details>

**Q4. What metrics would you alert on for an API?** (+)
<details><summary>Show answer</summary>

The "golden signals": latency (p95/p99), traffic (RPS), errors (5xx rate), saturation (CPU, memory, thread-pool queue, DB connections). Alert on symptoms (SLO burn), not every cause.
</details>

## ✏️ Common mistakes / corrections

- ❌ String interpolation in log calls. ✔️ Message templates.
- ❌ Logging the entire request body/headers in production. ✔️ Leaks secrets/PII and costs money.
- ❌ DB check in the liveness probe. ✔️ Put it in readiness.

## ❓ Scenario questions

**S1. A customer says checkout failed at 10:42. You have 20 services. How do you find the cause?**
<details><summary>Show answer</summary>

Search logs by customer/order id → get trace id → open the distributed trace → find the failing span and its logs/exception. Without tracing, use a correlation id propagated through headers.
</details>

**S2. During a DB outage, Kubernetes kept restarting all API pods. Why?**
<details><summary>Show answer</summary>

The liveness probe checked the database. Move DB checks to readiness so pods are taken out of rotation but not restarted.
</details>
