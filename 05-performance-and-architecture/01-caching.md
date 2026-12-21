# 5.1 Caching: In-Memory, Distributed (Redis), Output & HybridCache

> **Module:** [05 – Performance & Architecture](README.md) · **Next:** [Clean Architecture & SOLID](02-clean-architecture-solid.md)

## Options in ASP.NET Core

| Type | Where data lives | Shared across servers? | Use |
|---|---|---|---|
| `IMemoryCache` | Process memory | ❌ | Single instance, small hot data |
| `IDistributedCache` (Redis, SQL) | External store | ✅ | Multi-instance, sessions, shared data |
| `HybridCache` (.NET 9+) | L1 memory + L2 distributed | ✅ | Best default for new code: stampede protection, tags |
| **Output caching** (.NET 7+) | Server stores full HTTP responses | Per instance by default (Redis store available) | Cache whole GET responses, with tag-based eviction |
| **Response caching** | Uses HTTP cache headers (client/proxy) | Clients/CDN | Public, cacheable responses |

![Cache layers](images/cache-layers.png)

<sub>Diagram source: [images/cache-layers.mmd](images/cache-layers.mmd)</sub>

## Cache-aside with HybridCache

```csharp
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = builder.Configuration.GetConnectionString("redis"));
builder.Services.AddHybridCache(o => o.DefaultEntryOptions = new() { Expiration = TimeSpan.FromMinutes(10), LocalCacheExpiration = TimeSpan.FromMinutes(1) });

public class ProductService(HybridCache cache, AppDbContext db)
{
    public ValueTask<ProductDto?> GetAsync(int id, CancellationToken ct) =>
        cache.GetOrCreateAsync($"product:{id}",
            async token => await db.Products.Where(p => p.Id == id)
                                 .Select(p => new ProductDto(p.Id, p.Name, p.Price))
                                 .FirstOrDefaultAsync(token),
            tags: ["products"], cancellationToken: ct);

    public async Task UpdatePriceAsync(int id, decimal price, CancellationToken ct)
    {
        await db.Products.Where(p => p.Id == id).ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, price), ct);
        await cache.RemoveAsync($"product:{id}", ct);         // invalidate
    }
}
```

## Output caching

```csharp
builder.Services.AddOutputCache(o => o.AddPolicy("products", b => b.Expire(TimeSpan.FromMinutes(5)).Tag("products")));
app.UseOutputCache();

app.MapGet("/api/products", GetProducts).CacheOutput("products");
// after a change:
await outputCacheStore.EvictByTagAsync("products", ct);
```

Unlike old response caching, output caching is controlled by the **server**, not by client headers, and supports eviction and locking (stampede protection). (+)

## Cache problems (classic)

| Problem | What happens | Fix |
|---|---|---|
| Stale data | DB updated, cache old | Invalidate on write, short TTL |
| Stampede | Hot key expires, everyone hits DB | Single-flight lock (HybridCache does it), early refresh |
| Penetration | Requests for missing keys always hit DB | Cache "not found" briefly, Bloom filter |
| Avalanche | Many keys expire together | TTL jitter |
| Memory pressure | Unlimited in-memory cache | `SizeLimit`, eviction, expirations |

## Frequently asked interview questions

**Q1. IMemoryCache vs IDistributedCache – when to use which?**
<details><summary>Show answer</summary>

Memory cache: single instance, fastest, lost on restart, not shared. Distributed: shared across instances, survives app restarts, needs serialization and network. Many systems use both (L1+L2), which is what HybridCache provides.
</details>

**Q2. How do you keep cache and DB consistent?**
<details><summary>Show answer</summary>

Cache-aside: write DB first, then delete the cache key (not update it, to avoid races). Add TTL as a safety net. For cross-service updates, publish an event that invalidates caches. Accept short staleness where business allows.
</details>

**Q3. Output caching vs response caching?**
<details><summary>Show answer</summary>

Response caching follows HTTP cache headers and clients can bypass it. Output caching stores responses on the server, configurable per endpoint, with tags/eviction and stampede protection.
</details>

**Q4. What is a cache stampede and how does HybridCache help?** (+)
<details><summary>Show answer</summary>

Many concurrent misses for the same key all run the expensive factory. HybridCache ensures only one caller executes the factory per key; others await the same result.
</details>

## ✏️ Common mistakes / corrections

- ❌ Caching per-user data with a global key (`"cart"`). ✔️ Include user/tenant in the key; never output-cache authenticated responses without varying by user.
- ❌ Updating the cache value on write (race between two writers). ✔️ Delete the key; next read repopulates.
- ❌ Caching EF entities with navigation properties. ✔️ Cache DTOs (serializable, no lazy-load surprises).

## ❓ Scenario questions

**S1. You run 4 instances with `IMemoryCache`. After a price update, some users see the old price and others the new. Why?**
<details><summary>Show answer</summary>

Each instance has its own memory cache; only one instance invalidated its entry. Use a distributed cache/HybridCache, or broadcast invalidation (Redis pub/sub, HybridCache tag invalidation).
</details>

**S2. Product catalog API gets 50k RPS, data changes a few times per day. Design caching.**
<details><summary>Show answer</summary>

CDN for public GETs with short TTL, output cache with tags at the API, HybridCache L1/L2 for product lookups, invalidate by tag on change, TTL jitter, warm-up after deploy.
</details>
