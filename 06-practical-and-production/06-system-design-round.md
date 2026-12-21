# 6.6 System Design Round (URL Shortener & Order System)

> **Module:** [06 – Practical & Production](README.md) · **Prev:** [Docker, CI/CD & Azure](05-docker-cicd-azure.md)

## How to approach any design question (framework)

1. **Clarify requirements** – functional (what it does) and non-functional (scale, latency, availability, consistency).
2. **Estimate** – users, requests/sec, read:write ratio, storage per year.
3. **API design** – main endpoints.
4. **Data model** – entities, SQL vs NoSQL, keys/indexes.
5. **High-level design** – diagram: clients, gateway, services, DB, cache, queue.
6. **Deep dive** – bottlenecks, scaling, failure handling, consistency.
7. **Trade-offs** – say what you chose and why.

For foundations (load balancing, caching, sharding, CAP), see the System Design notes in `../../system-design-complete-notes/`.

---

## Design 1: URL Shortener

**Requirements**: create short URL, redirect fast, optional expiry and custom alias, analytics. Read-heavy (e.g., 100:1).

**Estimates**: 100M new URLs/month ≈ 40 writes/s; ~4,000 redirects/s average (peaks higher). 5 years ≈ 6B rows × ~500 bytes ≈ 3 TB.

**API**

```
POST /api/urls        { "longUrl": "...", "customAlias": null, "expiresAt": null } → 201 { "shortCode": "aZ3k9Qx" }
GET  /{shortCode}     → 301/302 Location: longUrl
```

- **301** (permanent) is cached by browsers → less load but loses analytics. **302** keeps analytics.

**Short code generation**

| Option | Notes |
|---|---|
| Hash (MD5/SHA) of URL, take 7 chars | Collisions must be handled |
| **Counter/ID + Base62** | Unique, short; use a distributed ID generator (Snowflake-style) or pre-allocated ranges per instance |
| Random 7 chars Base62 (62⁷ ≈ 3.5 trillion) | Check uniqueness via unique index |

```csharp
static string ToBase62(long n)
{
    const string chars = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    var sb = new StringBuilder();
    do { sb.Insert(0, chars[(int)(n % 62)]); n /= 62; } while (n > 0);
    return sb.ToString();
}
```

![URL shortener](images/url-shortener.png)

<sub>Diagram source: [images/url-shortener.mmd](images/url-shortener.mmd)</sub>

**Deep dive**: Redis cache for hot codes (cache-aside), key-value/NoSQL store (Cosmos DB/DynamoDB/Cassandra) or sharded SQL keyed by short code, analytics events sent async to a queue (don't slow redirects), rate limit creation, malware URL checks, CDN/edge for redirects.

---

## Design 2: E-commerce Order System

**Requirements**: place order, pay, reserve stock, notify; no overselling; handle payment failures; high traffic in sales.

![Order system](images/order-system.png)

<sub>Diagram source: [images/order-system.mmd](images/order-system.mmd)</sub>

**Key decisions**

| Concern | Solution |
|---|---|
| Duplicate orders on retry | **Idempotency key** on `POST /orders` |
| Overselling | Atomic conditional update (`Qty >= @n`) or reservation with TTL; optimistic concurrency |
| Order + payment + stock consistency | **Saga** (orchestrated) with compensations; **Outbox** for events |
| Payment gateway slow/down | Timeout, retries with idempotency, circuit breaker; order stays `PendingPayment`, webhook confirms |
| Flash sale spikes | Queue-based load leveling, rate limiting, cache product catalog, autoscaling |
| Read load (order history) | Read replicas / CQRS read model |
| Observability | Trace id across services, order state history table |

**Order states**: `Created → PendingPayment → Paid → StockReserved → Shipped → Delivered`, with `Cancelled` / `Refunded` branches.

## Frequently asked interview questions

**Q1. How would you generate unique short codes at scale across many servers?**
<details><summary>Show answer</summary>

Base62 of a unique 64-bit ID from a Snowflake-style generator, or each instance reserves ID ranges from a central counter (Redis INCRBY / DB sequence). Avoids collisions without checking the DB each time.
</details>

**Q2. How do you prevent overselling during a flash sale?**
<details><summary>Show answer</summary>

Atomic DB update with condition and check rows affected, or Redis atomic decrement (Lua script) as a gate before the DB, plus reservation expiry for unpaid orders; queue requests to smooth spikes.
</details>

**Q3. What do you do if payment succeeds but the order service crashes before saving it?**
<details><summary>Show answer</summary>

Payment provider webhooks + idempotency key reconcile the state; order created first as `PendingPayment` before calling payment; a reconciliation job compares payment records with orders.
</details>

**Q4. SQL or NoSQL for the URL shortener?** (+)
<details><summary>Show answer</summary>

Simple key→value lookups at very high scale fit a key-value/NoSQL store well; SQL also works with sharding and a unique index. Justify by scale, team skills and analytics needs.
</details>

## ✏️ Common mistakes in the interview itself

- ❌ Jumping into the diagram without asking requirements. ✔️ Spend the first minutes clarifying.
- ❌ Adding Kafka, Kubernetes and microservices for a small system. ✔️ Match the design to the scale.
- ❌ Never mentioning failure cases. ✔️ Talk about what happens when each component fails.

## ❓ Scenario questions

**S1. Your URL shortener's redirect latency rises because the DB is overloaded by reads. What do you do first?**
<details><summary>Show answer</summary>

Add/verify Redis cache for hot short codes (most traffic is a small set of links), then read replicas, then sharding by short code.
</details>

**S2. During a sale, the inventory service is slow and order placement times out. How do you keep accepting orders?**
<details><summary>Show answer</summary>

Accept the order asynchronously (202 + `Pending`), put it on a queue, process reservations at the rate inventory can handle, notify the user when confirmed; circuit breaker protects the inventory service.
</details>
