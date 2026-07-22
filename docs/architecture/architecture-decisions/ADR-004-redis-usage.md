# ADR-004 — Use Redis for Product Read Cache

## Status

Accepted

## Date

2026-07-22

## Context

E-Mart uses:

- Oracle as the primary business database.
- Spring Boot as the application runtime.
- Kafka for asynchronous event processing.
- Redis for a clearly justified technical purpose.

Product information may be requested frequently by:

- Guests.
- Customers.
- Administrators.
- Cart and order display functions.

Repeatedly reading unchanged product information from Oracle may create
unnecessary database load.

However, product data includes information that may change:

- Product name.
- Unit price.
- Product-specific attributes.
- Stock quantity.
- Product evaluation.

Food and Ceramic evaluations may also depend on the current date.

Redis must therefore be used without weakening Oracle consistency or exposing
stale data in critical payment and inventory operations.

---

## Decision

E-Mart will initially use Redis as a Product read cache.

The selected pattern is:

```text
Cache-Aside
```

Redis will accelerate product-list and product-detail read operations.

Conceptual flow:

```text
Product request
→ check Redis
→ cache hit: return cached product data
→ cache miss: read Oracle
→ write Redis with TTL
→ return product data
```

Oracle remains the source of truth.

Redis must never be used as the authoritative data source for:

- Inventory deduction.
- Payment processing.
- Order creation validation.
- Payment callback idempotency.
- Product-code uniqueness.
- User authentication data.

---

## Initial Redis use case

The initial Redis use case is:

```text
Product Catalog Read Cache
```

Candidate cached operations include:

- Product detail by product ID.
- Product detail by product code.
- Product-list or product-summary queries when practical.

Suggested cache names:

```text
product-detail
product-by-code
product-list
```

Suggested key formats:

```text
emart:product:id:{productId}
emart:product:code:{productCode}
emart:product:list:{queryHash}
```

Key names must not contain:

- Passwords.
- JWT tokens.
- Database credentials.
- Sensitive customer information.

---

## Cache contents

Cached product data may include:

- Product ID.
- Product code.
- Product name.
- Product type.
- Unit price.
- Product-specific descriptive fields.
- Stock quantity for display purposes.
- Cache creation timestamp when useful.

Cached data must be represented through dedicated cache models or response
models.

JPA entities must not be serialized directly into Redis.

Reason:

- Persistence entities may contain lazy-loading proxies.
- Entity structure may change independently from the cache contract.
- Exposing JPA entities increases coupling.
- Cache serialization should remain explicit and versionable.

---

## Product evaluation

Product evaluation must remain correct for date-dependent rules.

Food evaluation depends on:

```text
expiryDate < currentDate
```

Ceramic evaluation depends on:

```text
currentDate > warehouseEntryDate.plusDays(10)
```

Therefore, the initial preferred design is:

```text
Cache stable product data
→ calculate ProductEvaluation after reading from Redis or Oracle
```

The cache must not treat a permanently stored evaluation value as
authoritative.

`ProductEvaluationService` should calculate evaluation using the current
application clock.

This prevents a Food or Ceramic product from retaining yesterday's evaluation
only because an old cache entry still exists.

---

## Stock information

Cached stock may be displayed to users, but it is not authoritative.

Critical operations must always read and validate stock from Oracle.

The following operations must not use cached stock as the final decision:

- Creating an order.
- Processing payment.
- Deducting inventory.
- Handling a successful payment callback.
- Concurrent purchase of final stock.

Required critical flow:

```text
Ignore Redis cached stock for final decision
→ load Oracle inventory
→ obtain required lock
→ recheck stock
→ deduct inside Oracle transaction
```

Redis unavailability or stale stock must not allow overselling.

---

## Cache invalidation

Cache entries must be invalidated when relevant product data changes.

Invalidation is required after:

- Product creation.
- Product update.
- Product deactivation or deletion.
- Inventory adjustment.
- Successful payment inventory deduction.

Examples:

```text
Update Product
→ commit Oracle transaction
→ evict product detail cache
→ evict product-code cache
→ evict affected product-list caches
```

```text
Deduct Inventory
→ commit Oracle transaction
→ evict affected product cache entries
```

Cache eviction should occur only after the Oracle transaction successfully
commits.

The application must not publish a new cache value representing an Oracle
transaction that later rolls back.

Spring transaction synchronization or an after-commit event may be used.

The exact implementation will be decided during coding.

---

## Cache expiration

All product cache entries must have a Time To Live.

Initial configurable default:

```text
5 minutes
```

Example configuration:

```properties
app.cache.product.ttl=5m
```

The TTL must be configurable without changing Java source code.

Reasons for TTL:

- Limit stale-data duration.
- Recover from missed cache invalidation.
- Prevent indefinite accumulation.
- Allow eventual refresh from Oracle.

Different product caches may use different TTL values later when justified.

---

## Redis failure behavior

Redis is an optimization, not a core dependency for business correctness.

When Redis is unavailable:

```text
Cache read fails
→ log a safe warning
→ read product data from Oracle
→ return the business response
```

When a Redis write fails:

```text
Oracle business transaction remains valid
→ response may still succeed
→ cache will be rebuilt later
```

Rules:

- Redis failure must not roll back a successful product read.
- Redis failure must not corrupt Oracle data.
- Redis failure must not cause negative inventory.
- Redis failure must not cause duplicate payment processing.
- The application must not return an internal Redis stack trace to clients.

---

## Cache consistency model

The selected consistency model is:

```text
Oracle: strong source-of-truth consistency
Redis: eventually consistent read optimization
```

A product response may temporarily contain stale display information within the
configured TTL or before invalidation completes.

Critical business validation always uses Oracle.

This trade-off is acceptable for product browsing but not for payment and
inventory correctness.

---

## Serialization

Redis values should use an explicit JSON representation.

Rules:

- Use dedicated cache DTOs.
- Include a schema or cache-model version when useful.
- Configure trusted serialization types.
- Do not enable unsafe generic Java deserialization.
- Do not store secrets.
- Do not serialize Spring Security authentication objects.
- Do not serialize Hibernate proxies.

Example logical cache value:

```json
{
  "cacheVersion": 1,
  "productId": 101,
  "productCode": "FOOD-001",
  "name": "Fresh Milk",
  "productType": "FOOD",
  "unitPrice": 35000.00,
  "stockQuantity": 20,
  "manufactureDate": "2026-07-20",
  "expiryDate": "2026-07-30",
  "supplier": "E-Mart Supplier"
}
```

Product evaluation may be calculated after deserialization.

---

## Cache invalidation scope

A product update should evict:

```text
emart:product:id:{productId}
emart:product:code:{productCode}
related product-list entries
```

Product-list invalidation may initially use one of these approaches:

### Option 1 — Evict all product-list cache entries

Advantages:

- Simple.
- Correct.
- Easy to test.

Disadvantages:

- More cache misses after updates.

### Option 2 — Targeted list invalidation

Advantages:

- Better cache reuse.

Disadvantages:

- More complex.
- Easy to miss affected query combinations.

The initial implementation should prefer correctness and simplicity.

Therefore, product changes may evict all related product-list cache entries.

---

## Cache stampede

A popular product may receive many requests immediately after cache expiry.

Possible mitigation techniques include:

- Short local request synchronization.
- Random TTL jitter.
- Redis distributed locking.
- Serving a stale value temporarily.

No cache-stampede solution will be introduced initially unless tests show a
real need.

A distributed Redis lock must not be introduced only because it is available.

Any future distributed-lock use requires a documented design.

---

## Redis and payment idempotency

Redis will not be the final payment-idempotency mechanism.

Critical payment idempotency remains protected by Oracle:

```sql
UNIQUE (transaction_id)
```

Redis may later accelerate an early lookup:

```text
Check Redis
→ possible duplicate found
→ confirm using Oracle when required
```

But correctness must remain valid when:

- Redis is unavailable.
- Redis data has expired.
- Redis contains stale data.
- Multiple application instances process the same callback.

Introducing Redis-based idempotency acceleration requires a later decision or
extension to this ADR.

---

## Redis and inventory locking

Redis will not be used as the primary inventory lock.

The accepted inventory strategy is defined in:

```text
ADR-002 — Inventory Concurrency Strategy
```

It uses:

- Oracle transaction.
- Pessimistic row-level locking.
- Stock recheck after lock acquisition.
- Database constraints.
- Full transaction rollback.

Reasons Redis is not selected for stock locking:

- Oracle owns the inventory records.
- A Redis lock cannot replace an Oracle transaction.
- Lock expiration can occur while business processing is still running.
- Redis and Oracle may become inconsistent.
- The project already has a suitable Oracle locking mechanism.

---

## Redis and Kafka Outbox

Redis is not required for Transactional Outbox correctness.

Outbox events are stored in Oracle because they must commit atomically with:

- Inventory deduction.
- Payment update.
- Order update.
- Processed transaction insertion.

Redis must not replace:

- The Oracle outbox table.
- Kafka delivery.
- Processed Kafka event storage.

---

## Security

Redis configuration must follow these rules:

- Redis credentials must not be committed to Git.
- Passwords must be provided through environment variables or secure
  configuration.
- Redis must not be publicly exposed in production.
- Network access must be restricted.
- Sensitive data must not be stored in cache.
- Keys and logs must not contain JWT tokens or credentials.
- Production environments should enable authentication and transport security
  where supported.

Example environment variables:

```text
REDIS_HOST
REDIS_PORT
REDIS_PASSWORD
REDIS_SSL_ENABLED
```

---

## Monitoring

Useful Redis metrics include:

- Cache hit count.
- Cache miss count.
- Cache hit ratio.
- Cache read latency.
- Cache write latency.
- Cache eviction count.
- Redis error count.
- Number of cached product keys.
- Fallback-to-Oracle count.

Logs should include safe technical information such as:

```text
cacheName
productId
operation
fallbackUsed
```

Logs must not expose:

- Redis passwords.
- Full sensitive payloads.
- JWT tokens.
- Customer-sensitive data.

No `/api/health` endpoint will be created.

Redis verification will use:

- Product business APIs.
- Application logs.
- Redis CLI or MCP key inspection.
- Automated tests.
- Load-test measurements.

---

## Considered alternatives

## Alternative 1 — Do not use Redis

Advantages:

- Simplest implementation.
- No cache consistency problem.
- Fewer infrastructure dependencies.

Disadvantages:

- Does not demonstrate the required Redis capability.
- Repeated product reads always access Oracle.
- Less opportunity to demonstrate cache invalidation and fallback.

This option was not selected.

---

## Alternative 2 — Redis as Product read cache

Advantages:

- Clear and low-risk purpose.
- Reduces repeated Oracle reads.
- Easy to demonstrate.
- Business correctness remains in Oracle.
- Failure can safely fall back to Oracle.

Disadvantages:

- Requires invalidation.
- Can temporarily return stale display data.
- Requires serialization and TTL management.

This option was selected.

---

## Alternative 3 — Redis as the primary payment-idempotency store

This option was rejected because:

- Expired or evicted keys may allow duplicate processing.
- Redis failure could weaken correctness.
- Oracle must already store payment and transaction data.
- Oracle `UNIQUE(transaction_id)` provides durable protection.

Redis may later be used only as an acceleration layer.

---

## Alternative 4 — Redis distributed lock for inventory

This option was rejected because:

- Oracle is the inventory source of truth.
- The payment operation already uses an Oracle transaction.
- Distributed-lock expiry introduces additional failure cases.
- It would create coordination between Redis and Oracle.
- It does not remove the need for Oracle constraints.

---

## Alternative 5 — Redis for shopping-cart storage

This option was not selected initially because:

- Cart data is part of the training database model.
- Cart ownership, constraints and order conversion need persistent relational
  data.
- The project should demonstrate Oracle normalization and transactions.
- Redis data expiry could remove a customer's cart unexpectedly.

Oracle will initially store cart data.

---

## Consequences

### Positive consequences

- Demonstrates a clear Redis use case.
- Reduces repeated product reads from Oracle.
- Supports safe fallback when Redis is unavailable.
- Does not weaken payment or inventory consistency.
- Provides measurable cache-hit performance.
- Keeps Redis outside the critical transaction boundary.

### Negative consequences

- Requires explicit cache invalidation.
- Product display data may temporarily be stale.
- Additional serialization configuration is required.
- Product-list cache invalidation may be broad.
- Redis introduces an additional infrastructure dependency.
- Cache behavior requires automated tests.

---

## Required automated tests

### Cache miss test

Given:

```text
The product is not in Redis.
```

When:

```text
The product detail is requested.
```

Then:

```text
The product is loaded from Oracle.
The result is written to Redis.
The response is returned.
```

### Cache hit test

Given:

```text
A valid product entry exists in Redis.
```

When:

```text
The same product is requested.
```

Then:

```text
The cached data is used.
An unnecessary Oracle product read is avoided.
```

### Product update invalidation test

Given:

```text
A product is cached.
```

When:

```text
An ADMIN updates the product successfully.
```

Then:

```text
The related cache entries are evicted after commit.
The next read obtains the updated Oracle data.
```

### Inventory update invalidation test

Given:

```text
A cached product contains stock display data.
```

When:

```text
Inventory changes successfully.
```

Then:

```text
The related product cache is evicted.
```

### Transaction rollback test

Given:

```text
A product update fails and Oracle rolls back.
```

Then:

```text
The application must not publish a new cache value representing the failed
update.
```

### Redis unavailable test

Given:

```text
Redis is unavailable.
```

When:

```text
A product read is performed.
```

Then:

```text
The application reads from Oracle.
The product API can still return successfully.
```

### Critical stock validation test

Given:

```text
Redis contains stale stock.
```

When:

```text
A payment callback is processed.
```

Then:

```text
The application ignores cached stock for the final decision.
Oracle stock is locked and rechecked.
No overselling occurs.
```

### Date-dependent evaluation test

Given:

```text
Stable Food or Ceramic product data is cached.
```

When:

```text
The current date changes the evaluation condition.
```

Then:

```text
ProductEvaluation is calculated using the current Clock.
A stale permanently cached evaluation is not returned.
```

### TTL test

Given:

```text
A product cache entry exceeds its configured TTL.
```

Then:

```text
The entry expires.
The next request reloads the product from Oracle.
```

---

## Operational verification

The implementation must later document how to:

- Start Redis.
- Inspect Redis connectivity.
- List E-Mart cache keys safely.
- Read a product cache entry.
- Delete a product cache entry.
- Verify TTL.
- Stop Redis and verify Oracle fallback.
- Compare cache-hit and cache-miss response times.
- Verify payment processing remains correct without Redis.

Example Redis inspection commands may include:

```text
SCAN
GET
TTL
DEL
```

Production use must avoid expensive unrestricted key scans.

MCP tooling may later provide safer filtered Redis key inspection.

---

## Conditions for reconsidering this decision

This decision may be extended or reconsidered when:

- Product-read traffic becomes significantly higher.
- Cache hit measurements show little benefit.
- Product-list invalidation becomes too expensive.
- Redis is needed for rate limiting.
- A justified idempotency-acceleration use case appears.
- Distributed application requirements change.
- Inventory is moved out of Oracle.
- A dedicated search platform is introduced.

Any new Redis purpose must be documented and must not weaken Oracle
consistency.

---

## Acceptance criteria

This decision is correctly implemented when:

- Redis is used for Product read caching.
- The application follows Cache-Aside.
- Redis entries have configurable TTL.
- JPA entities are not serialized directly.
- Product evaluation is calculated using current data and Clock.
- Product and inventory changes invalidate related cache entries.
- Cache invalidation occurs only after successful Oracle commit.
- Redis failure falls back to Oracle for product reads.
- Payment and inventory operations do not trust Redis as authoritative.
- Oracle remains the source of truth.
- Payment idempotency remains protected by `UNIQUE(transaction_id)`.
- Oracle pessimistic locking remains the stock concurrency strategy.
- Redis credentials are not committed to Git.
- Cache behavior and fallback are covered by automated tests.