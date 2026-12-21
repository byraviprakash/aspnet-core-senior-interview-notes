# 2.2 GC, Memory, IDisposable & Span<T>

> **Module:** [02 – C# & Runtime](README.md) · **Prev:** [async/await](01-async-await.md) · **Next:** [LINQ, IEnumerable vs IQueryable](03-linq-ienumerable-iqueryable.md)

## Stack vs heap (simple)

- **Value types** (`int`, `struct`) live where they are declared: on the stack for locals, inline inside objects.
- **Reference types** (`class`, `string`, arrays) live on the **managed heap**; variables hold a reference.
- The **Garbage Collector (GC)** frees heap objects that are no longer reachable.

## Generations

![GC generations](images/gc-generations.png)

<sub>Diagram source: [images/gc-generations.mmd](images/gc-generations.mmd)</sub>

| Gen | Contains | Collected |
|---|---|---|
| **Gen 0** | New, short-lived objects | Very often, cheap |
| **Gen 1** | Survived one GC (buffer) | Often |
| **Gen 2** | Long-lived objects (caches, singletons) | Rarely, expensive (full GC) |
| **LOH** (Large Object Heap) | Objects ≥ **85,000 bytes** | With Gen 2; not compacted by default → fragmentation |

Why it matters: lots of short-lived allocations are cheap, but **objects that live "a bit too long"** get promoted to Gen 2 and make full GCs expensive.

**Server GC vs Workstation GC**: ASP.NET Core uses **Server GC** by default (one heap per core, higher throughput, more memory). In containers with small memory limits you may tune it (`DOTNET_GCHeapHardLimit`, or `GCHeapAffinitizeMask`; .NET 8+ has **DATAS** dynamic adaptation, on by default for Server GC since .NET 9). (+)

## IDisposable and `using`

GC handles **memory**. It does **not** promptly release **unmanaged resources** (file handles, sockets, DB connections). For those we use `IDisposable`.

```csharp
await using var conn = new SqlConnection(cs);   // DisposeAsync at end of scope
await conn.OpenAsync();

using var stream = File.OpenRead(path);
```

### Dispose pattern (+)

```csharp
public sealed class NativeBuffer : IDisposable
{
    private IntPtr _ptr = Marshal.AllocHGlobal(1024);
    private bool _disposed;

    public void Dispose()
    {
        if (_disposed) return;
        Marshal.FreeHGlobal(_ptr);
        _disposed = true;
        GC.SuppressFinalize(this);       // only matters if a finalizer exists
    }
    ~NativeBuffer() => Dispose();        // finalizer: safety net only if you own unmanaged memory
}
```

In modern code, wrap native handles in `SafeHandle` instead of writing finalizers.

## Span<T> and Memory<T>

`Span<T>` is a **view** over contiguous memory (array, stack, native) **without copying**.

```csharp
ReadOnlySpan<char> line = "2026-12-19,ORDER-42,999.50";
int first = line.IndexOf(',');
ReadOnlySpan<char> date = line[..first];        // no new string allocated
var amount = decimal.Parse(line[(line.LastIndexOf(',') + 1)..]);
```

| | `Span<T>` | `Memory<T>` |
|---|---|---|
| Kind | `ref struct` (stack only) | Normal struct |
| Can be field of class / used across `await` | ❌ | ✅ |
| Use | Fast synchronous parsing | Async APIs, storing buffers |

Related: `ArrayPool<T>.Shared.Rent/Return` to reuse big buffers, `stackalloc` for small temporary buffers, `StringBuilder` for many string concatenations.

## Common memory leaks in .NET apps

1. **Static/singleton collections** that only grow (e.g., a `Dictionary` cache without eviction).
2. **Event handlers** not unsubscribed (publisher keeps subscriber alive).
3. **Captive dependencies** (DbContext inside a singleton tracks entities forever).
4. `IMemoryCache` without size limits/expiration.
5. Creating `HttpClient` per request (socket exhaustion, not exactly memory, but similar symptom).
6. Large strings / byte arrays on the LOH (reading whole files into memory).

Tools: `dotnet-counters`, `dotnet-gcdump`, `dotnet-dump` + `dumpheap -stat`, Visual Studio diagnostics, PerfView. (+)

## Frequently asked interview questions

**Q1. Explain GC generations and why they exist.**
<details><summary>Show answer</summary>

Most objects die young. Collecting only Gen 0 is fast because it's small. Survivors move up; Gen 2 holds long-lived data and is collected rarely.
</details>

**Q2. What is the LOH and why can it cause issues?**
<details><summary>Show answer</summary>

Objects ≥ 85,000 bytes go to the LOH, which is collected with Gen 2 and not compacted by default → fragmentation and high memory. Use `ArrayPool`, streaming, chunking.
</details>

**Q3. Difference between `Dispose` and a finalizer?**
<details><summary>Show answer</summary>

`Dispose` is called deterministically by your code (`using`). A finalizer runs non-deterministically on the finalizer thread when GC finds the object, and it delays collection (the object survives one more GC). Use finalizers only as a safety net for unmanaged resources (prefer `SafeHandle`).
</details>

**Q4. What is `Span<T>` and why can't it be used in async methods?**
<details><summary>Show answer</summary>

A stack-only `ref struct` view over memory for zero-copy slicing. It can't live on the heap, and async state machines store locals on the heap across `await`, so it isn't allowed across awaits. Use `Memory<T>`.
</details>

**Q5. Should you call `GC.Collect()`?**
<details><summary>Show answer</summary>

Almost never. The GC tunes itself; forcing collections hurts performance. Only rare cases like benchmarks or after a huge one-time load.
</details>

**Q6. `struct` vs `class` – when to use struct?** (+)
<details><summary>Show answer</summary>

Small (≈16 bytes or less), immutable, value-like data (Point, Money) that is created a lot. Large or mutable structs cause copying bugs and cost. `record struct` and `readonly struct` help.
</details>

## ✏️ Common mistakes / corrections

- ❌ "Value types always live on the stack." ✔️ A value-type field of a class lives on the heap inside that object; boxed values are on the heap too.
- ❌ "GC means no memory leaks in .NET." ✔️ Anything still referenced (static, events, caches) never gets collected.
- ❌ Calling `Dispose` on a `DbContext` you got from DI. ✔️ The container owns it and disposes it at end of scope.

## ❓ Scenario questions

**S1. Memory in your API pod grows slowly until it is OOM-killed every 2 days. How do you investigate?**
<details><summary>Show answer</summary>

Watch `dotnet-counters` (GC heap size, Gen 2 size, LOH). Take two `dotnet-gcdump`s some hours apart and compare which types grow. Look for static caches without limits, event subscriptions, captured DbContext. Also check container memory limit vs Server GC settings.
</details>

**S2. A CSV import endpoint allocates many strings and GC pauses are high. How to improve?**
<details><summary>Show answer</summary>

Stream the file (`StreamReader`/`PipeReader`) instead of loading it all, parse with `ReadOnlySpan<char>`, reuse buffers with `ArrayPool`, and batch DB inserts.
</details>
