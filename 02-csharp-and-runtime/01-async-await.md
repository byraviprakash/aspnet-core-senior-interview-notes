# 2.1 async/await, Deadlocks, ConfigureAwait, Task vs ValueTask

> **Module:** [02 – C# & Runtime](README.md) · **Next:** [GC, Memory, IDisposable & Span](02-gc-memory-disposable-span.md)

## Simple idea

`async/await` lets a thread **go back to the thread pool** while waiting for I/O (DB, HTTP, file). The thread is not blocked, so the server can handle **more requests with fewer threads**. Async is about **scalability**, not making one request faster.

## What the compiler does

An `async` method is turned into a **state machine**. At each `await`:

1. If the task is already complete → continue synchronously (no thread switch).
2. If not → register the rest of the method as a **continuation**, return an incomplete `Task` to the caller, and free the thread.
3. When the I/O completes, a thread-pool thread runs the continuation.

![Async flow](images/async-await-flow.png)

<sub>Diagram source: [images/async-await-flow.mmd](images/async-await-flow.mmd)</sub>

## Deadlocks and `.Result` / `.Wait()`

Classic deadlock (old ASP.NET, WinForms, WPF): the code blocks the UI/request thread with `.Result`, and the continuation needs **that same thread** (captured `SynchronizationContext`) → both wait forever.

```csharp
// ❌ Sync-over-async
public string Get() => _client.GetStringAsync(url).Result;
```

**ASP.NET Core has no `SynchronizationContext`**, so this exact deadlock doesn't happen there. But `.Result`/`.Wait()` is **still bad**: it blocks a thread-pool thread → under load you get **thread-pool starvation** (requests queue, latency explodes, health checks time out).

✔️ Rule: **async all the way**. Never block on async code in a request path.

## `ConfigureAwait(false)`

- Tells `await` not to resume on the captured context.
- **In ASP.NET Core app code**: no context exists, so it has no real effect. Not needed.
- **In library code** (NuGet packages that might run in WPF/old ASP.NET): still recommended, to avoid deadlocks for callers.

## `Task` vs `ValueTask`

| | `Task` | `ValueTask` |
|---|---|---|
| Type | Class (heap allocation) | Struct (can avoid allocation) |
| Best when | Normal async methods | Method **often completes synchronously** (cache hit) and is on a hot path |
| Rules | Await many times, `WhenAll`, store it | Await **only once**, don't await concurrently, don't call `.Result` before it completes |

```csharp
public ValueTask<Product?> GetAsync(int id)
{
    if (_cache.TryGetValue(id, out Product? p)) return ValueTask.FromResult(p);   // no allocation
    return new ValueTask<Product?>(LoadFromDbAsync(id));
}
```

Default to `Task`. Use `ValueTask` only after measuring.

## Other must-knows

- **`async void`**: only for event handlers. Exceptions can't be caught by the caller and can crash the process.
- **Concurrency**: `await Task.WhenAll(a, b)` runs independent I/O in parallel. Exceptions: `await` throws the first; check `task.Exception` for all.
- **`CancellationToken`**: accept and pass it down (`HttpContext.RequestAborted` is bound automatically to action parameters of type `CancellationToken`).
- **`Task.Run` in ASP.NET Core**: don't wrap I/O in `Task.Run`. It just moves work to another pool thread. Use it only for CPU-bound work you must offload (and even then often not in web requests).
- **Fire-and-forget** in a request (`_ = DoWorkAsync();`): work dies or fails silently; scoped services get disposed. Use a background queue/`Channel<T>` + `BackgroundService`, or a job system.
- `IAsyncEnumerable<T>` + `await foreach` for streaming results. (+)

## Frequently asked interview questions

**Q1. Does async make code faster?**
<details><summary>Show answer</summary>

Not for a single request (there's small overhead). It improves **throughput/scalability** by freeing threads during I/O waits.
</details>

**Q2. Why does `.Result` deadlock in WinForms/old ASP.NET but not in ASP.NET Core? Is it OK then?**
<details><summary>Show answer</summary>

Old ASP.NET/UI have a single-threaded `SynchronizationContext`; the continuation waits for the blocked thread. ASP.NET Core has none, so no deadlock, but blocking still causes thread-pool starvation. Not OK.
</details>

**Q3. Should you use `ConfigureAwait(false)` in ASP.NET Core controllers?**
<details><summary>Show answer</summary>

Not needed in app code (no context). Use it in reusable libraries.
</details>

**Q4. When would you use `ValueTask`?**
<details><summary>Show answer</summary>

Hot paths that usually complete synchronously (cached values, buffered reads). Follow the "await once" rules.
</details>

**Q5. What is thread-pool starvation and how do you detect it?** (+)
<details><summary>Show answer</summary>

Pool threads are blocked (sync-over-async, `Thread.Sleep`, long locks), so new work waits while the pool slowly injects threads. Symptoms: high latency with low CPU. Detect with `dotnet-counters` (ThreadPool Queue Length, Thread Count growing), `dotnet-dump`/`dotnet-stack` to see blocked stacks.
</details>

**Q6. What happens to an exception in `async void`?**
<details><summary>Show answer</summary>

It's raised on the SynchronizationContext/thread pool, not to the caller; in ASP.NET Core it can crash the process.
</details>

## ✏️ Common mistakes / corrections

- ❌ "async creates a new thread." ✔️ No. For I/O there is often **no thread** at all while waiting.
- ❌ `Task.Run(() => db.SaveChangesAsync())` in a controller. ✔️ Just `await db.SaveChangesAsync()`.
- ❌ `foreach (var x in items) await CallAsync(x);` when calls are independent. ✔️ Use `Task.WhenAll` or `Parallel.ForEachAsync` with a limit (careful: `DbContext` is not thread-safe).
- ❌ Calling `.Result` in a constructor or DI factory. ✔️ Use async factory methods or `IHostedService` initialization.

## ❓ Scenario questions

**S1. At 200 RPS, your API latency jumps from 50 ms to 20 s but CPU is 15%. What is the likely cause?**
<details><summary>Show answer</summary>

Thread-pool starvation from blocking calls (`.Result`, `.Wait()`, sync DB calls). Confirm with dotnet-counters/dumps; fix by making the call chain async.
</details>

**S2. You call 3 independent microservices sequentially (300 ms each). How to reduce latency?**
<details><summary>Show answer</summary>

Start all three, then `await Task.WhenAll(t1, t2, t3)` → ~300 ms total. Add timeouts and cancellation.
</details>

**S3. A developer sends emails with `_ = SendEmailAsync()` inside the controller. Sometimes emails are lost. Why?**
<details><summary>Show answer</summary>

Fire-and-forget: scoped services are disposed when the request ends, exceptions are swallowed, and an app restart loses the work. Use an outbox/queue + background worker.
</details>
