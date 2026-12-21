# 6.3 Background Jobs: IHostedService, BackgroundService, Hangfire

> **Module:** [06 – Practical & Production](README.md) · **Prev:** [API Versioning](02-api-versioning.md) · **Next:** [Testing](04-testing.md)

## Options

| Option | Good for | Persistence / retries |
|---|---|---|
| `IHostedService` | Start/stop logic (warm-up, connections) | ❌ |
| `BackgroundService` | Long-running loops, queue consumers | ❌ (you build it) |
| `Channel<T>` + `BackgroundService` | In-process work queue ("fire and forget" done right) | ❌ lost on restart |
| **Hangfire** | Scheduled/recurring/delayed jobs with dashboard | ✅ stored in SQL/Redis, retries |
| **Quartz.NET** | Complex cron scheduling, clustering | ✅ |
| Azure Functions / WebJobs / K8s CronJob | Out-of-process jobs | ✅ platform-managed |
| Message broker consumer | Work triggered by events | ✅ broker durability |

![Background jobs](images/background-queue.png)

<sub>Diagram source: [images/background-queue.mmd](images/background-queue.mmd)</sub>

## BackgroundService with a periodic timer

```csharp
public class ReportWorker(IServiceScopeFactory scopes, ILogger<ReportWorker> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(10));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                using var scope = scopes.CreateScope();                       // scoped services per run
                var svc = scope.ServiceProvider.GetRequiredService<IReportService>();
                await svc.GenerateAsync(stoppingToken);
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                log.LogError(ex, "Report generation failed");                  // don't let the loop die
            }
        }
    }
}
builder.Services.AddHostedService<ReportWorker>();
```

Since .NET 6, an unhandled exception in `ExecuteAsync` **stops the host** by default (`BackgroundServiceExceptionBehavior.StopHost`). Catch errors inside the loop.

## In-process queue with Channel<T>

```csharp
public class EmailQueue
{
    private readonly Channel<EmailMessage> _ch = Channel.CreateBounded<EmailMessage>(1000);
    public ValueTask EnqueueAsync(EmailMessage m, CancellationToken ct) => _ch.Writer.WriteAsync(m, ct);
    public IAsyncEnumerable<EmailMessage> ReadAllAsync(CancellationToken ct) => _ch.Reader.ReadAllAsync(ct);
}

public class EmailWorker(EmailQueue q, IEmailSender sender) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await foreach (var m in q.ReadAllAsync(ct))
            await sender.SendAsync(m, ct);
    }
}
```

## Hangfire

```csharp
builder.Services.AddHangfire(c => c.UseSqlServerStorage(connStr));
builder.Services.AddHangfireServer();
app.UseHangfireDashboard("/jobs");                                    // protect with authorization!

BackgroundJob.Enqueue<IInvoiceService>(s => s.SendAsync(invoiceId));            // fire-and-forget (persisted)
BackgroundJob.Schedule<IReminderService>(s => s.RemindAsync(userId), TimeSpan.FromDays(1));
RecurringJob.AddOrUpdate<ICleanupService>("cleanup", s => s.RunAsync(), Cron.Daily);
```

## Things to mention (+)

- **Multiple instances**: a `BackgroundService` runs in **every** instance. For "run once" jobs use a distributed lock, Hangfire/Quartz clustering, or a separate worker deployment.
- **Graceful shutdown**: honor `stoppingToken`; configure `HostOptions.ShutdownTimeout`.
- **Long CPU work**: move to a separate worker service, not the web API process.

## Frequently asked interview questions

**Q1. `IHostedService` vs `BackgroundService`?**
<details><summary>Show answer</summary>

`IHostedService` has `StartAsync`/`StopAsync`. `BackgroundService` is an abstract base class implementing it, giving you `ExecuteAsync` for long-running work.
</details>

**Q2. How do you use a DbContext in a BackgroundService?**
<details><summary>Show answer</summary>

Hosted services are singletons; inject `IServiceScopeFactory`, create a scope per unit of work, resolve DbContext from it (or use `IDbContextFactory`).
</details>

**Q3. When would you use Hangfire instead of BackgroundService?**
<details><summary>Show answer</summary>

When jobs must survive restarts, need retries, scheduling/cron, a dashboard, and coordination across multiple instances.
</details>

**Q4. Your API runs on 3 pods; a nightly job sends emails 3 times. Why?**
<details><summary>Show answer</summary>

Every instance runs the hosted service. Use a distributed lock, Hangfire/Quartz with shared storage, or run the job in a single dedicated worker/CronJob.
</details>

## ✏️ Common mistakes / corrections

- ❌ Long `Task.Delay` loops without cancellation. ✔️ Pass `stoppingToken`.
- ❌ Doing heavy work in `StartAsync` (blocks app startup). ✔️ Start background work in `ExecuteAsync`.
- ❌ Public Hangfire dashboard. ✔️ Add an authorization filter.

## ❓ Scenario questions

**S1. A user uploads a 500 MB file to be processed; the request times out. Redesign.**
<details><summary>Show answer</summary>

Upload to blob storage, return 202 Accepted with a status URL, enqueue a job/message, process in a worker, notify via polling, SignalR or webhook.
</details>
