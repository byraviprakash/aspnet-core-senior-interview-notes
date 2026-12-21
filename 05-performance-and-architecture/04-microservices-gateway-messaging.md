# 5.4 Microservices, API Gateway & Messaging

> **Module:** [05 – Performance & Architecture](README.md) · **Prev:** [CQRS & Repository](03-cqrs-mediatr-repository.md) · **Next:** [Resilience & Idempotency](05-resilience-idempotency.md)

## Monolith vs microservices (quick)

| | Monolith (incl. modular monolith) | Microservices |
|---|---|---|
| Deploy | One unit | Each service independently |
| Data | One DB | **Database per service** |
| Complexity | In code | In network, ops, consistency |
| Good for | Most teams/products at start | Large orgs, independent teams, different scaling needs |

Senior view: start with a **modular monolith**; split out services when there's a clear reason (team autonomy, scaling, deployment cadence).

## Architecture overview

![Microservices overview](images/microservices-overview.png)

<sub>Diagram source: [images/microservices-overview.mmd](images/microservices-overview.mmd)</sub>

## API Gateway

Single entry point for clients. Handles **routing, authentication, rate limiting, SSL termination, request aggregation, caching, logging**.

.NET options: **YARP** (Microsoft reverse proxy library), Ocelot (less active), cloud: **Azure API Management**, AWS API Gateway. **BFF** = a gateway per client type (web BFF, mobile BFF).

```csharp
// YARP in Program.cs
builder.Services.AddReverseProxy().LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
app.MapReverseProxy();
```

## Communication: sync vs async

| | Synchronous (HTTP/gRPC) | Asynchronous (messages/events) |
|---|---|---|
| Coupling | Temporal coupling: both must be up | Decoupled in time |
| Response | Immediate | Later (eventual consistency) |
| Failure | Cascading failures | Queue buffers load |
| Use | Queries needing an answer now | Commands/events, workflows, integrations |

**gRPC**: HTTP/2 + Protobuf, fast, contract-first, great for internal service-to-service calls; not directly usable from browsers (needs gRPC-Web).

## Message brokers

| | RabbitMQ | Apache Kafka | Azure Service Bus |
|---|---|---|---|
| Model | Queues + exchanges (routing) | Distributed **log**, partitions, consumer groups | Queues + topics/subscriptions (managed) |
| Messages after consume | Removed (acked) | **Kept** for retention period, can replay | Removed (completed) |
| Ordering | Per queue (with one consumer) | Per partition | Sessions (FIFO per session) |
| Best for | Task queues, routing, RPC | Event streaming, high throughput, analytics, replay | Enterprise workflows on Azure, DLQ, scheduled msgs |

**Queue (point-to-point)**: one consumer processes each message. **Topic/pub-sub**: every subscriber gets a copy.

**Delivery guarantees**: most brokers give **at-least-once** → duplicates happen → consumers must be **idempotent**. "Exactly-once" end-to-end is effectively at-least-once + idempotency.

**Dead-letter queue (DLQ)**: messages that fail after N retries go there for inspection.

## Distributed transactions: Saga + Outbox

You can't use one DB transaction across services.

- **Saga**: a sequence of local transactions; if one step fails, run **compensating actions** (refund, release stock).
  - **Choreography**: services react to each other's events (simple, harder to follow).
  - **Orchestration**: a central orchestrator tells each service what to do (clear flow, one more component).
- **Transactional Outbox**: problem – you save to DB and publish a message; one can fail. Fix – write the event into an **Outbox table in the same DB transaction**, and a background process publishes it to the broker. Pair with an **Inbox**/processed-message table on the consumer side for idempotency.

![Outbox pattern](images/outbox-pattern.png)

<sub>Diagram source: [images/outbox-pattern.mmd](images/outbox-pattern.mmd)</sub>

```csharp
// Same transaction: business data + outbox message
db.Orders.Add(order);
db.OutboxMessages.Add(new OutboxMessage
{
    Id = Guid.NewGuid(), Type = nameof(OrderPlaced),
    Payload = JsonSerializer.Serialize(new OrderPlaced(order.Id, order.Total)),
    OccurredAt = DateTime.UtcNow
});
await db.SaveChangesAsync();     // atomic
// OutboxPublisher (BackgroundService) reads unsent rows → publishes → marks as sent
```

Libraries: MassTransit (commercial from v9), NServiceBus (commercial), Wolverine, Brighter, or Azure SDKs directly. (+)

## Other microservice topics often asked (+)

Service discovery (Kubernetes DNS), distributed tracing (OpenTelemetry), config per environment, API versioning, contract testing (Pact), .NET Aspire for local orchestration and service defaults.

## Frequently asked interview questions

**Q1. When would you NOT choose microservices?**
<details><summary>Show answer</summary>

Small team, unclear domain boundaries, early product, no DevOps maturity. Distributed systems add network failures, data consistency and operational cost. A modular monolith is often better.
</details>

**Q2. What does an API gateway do?**
<details><summary>Show answer</summary>

Single entry point: routing, auth, rate limiting, TLS termination, aggregation, caching, observability. Examples: YARP, Azure APIM.
</details>

**Q3. RabbitMQ vs Kafka?**
<details><summary>Show answer</summary>

RabbitMQ: message broker with smart routing; messages removed after ack; good for work queues. Kafka: durable partitioned log with retention and replay; high throughput event streaming. Choose by use case.
</details>

**Q4. How do you keep data consistent across services?**
<details><summary>Show answer</summary>

Saga (choreography/orchestration) with compensations, Outbox for reliable publishing, idempotent consumers, eventual consistency accepted by the business.
</details>

**Q5. What is the Outbox pattern?**
<details><summary>Show answer</summary>

Save the event in the same DB transaction as the business change, then publish asynchronously. Prevents "saved but not published" or "published but not saved".
</details>

## ✏️ Common mistakes / corrections

- ❌ Shared database between microservices. ✔️ Creates hidden coupling; each service owns its data.
- ❌ Long chains of synchronous HTTP calls (A→B→C→D). ✔️ Latency adds up and one failure breaks all; use async events or aggregate data.
- ❌ Assuming exactly-once delivery. ✔️ Design idempotent consumers.

## ❓ Scenario questions

**S1. Order service saves an order, then publishing `OrderPlaced` to RabbitMQ fails. Inventory never reserves stock. Fix?**
<details><summary>Show answer</summary>

Transactional Outbox: persist the event with the order in one transaction and publish from a background worker with retries.
</details>

**S2. Payment succeeded but shipping failed permanently. What happens in a saga?**
<details><summary>Show answer</summary>

The orchestrator (or events) trigger compensations: refund payment, release stock, mark order cancelled, notify the customer.
</details>
