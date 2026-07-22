# ADR-002 — Inventory Concurrency Strategy

## Status

Accepted

## Date

2026-07-22

## Context

E-Mart must safely process multiple payment callbacks that may attempt to
purchase the same product at the same time.

Example:

```text
Current stock = 1

Order A requires 1.
Order B requires 1.
```

Without concurrency protection:

1. Transaction A reads stock as 1.
2. Transaction B reads stock as 1.
3. Transaction A deducts 1.
4. Transaction B deducts 1.
5. Two payments may succeed for one remaining item.

Possible consequences include:

- Overselling.
- Negative stock.
- Two paid orders for one remaining item.
- Partial inventory deduction.
- Inconsistent order and payment status.

The system must also support orders containing multiple products.

If one item has insufficient stock, the entire payment operation must roll
back.

---

## Decision

E-Mart will initially use Oracle pessimistic row-level locking when processing
payment-time inventory deduction.

The application will lock the required inventory rows using:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
```

or an equivalent Oracle query:

```sql
SELECT ...
FROM inventory
WHERE product_id IN (...)
ORDER BY product_id
FOR UPDATE;
```

The payment application service will own the transaction boundary.

The following operations must belong to one Oracle transaction:

```text
Validate callback
Check transaction idempotency
Load payable order
Lock required inventory rows
Recheck all stock quantities
Deduct all stock quantities
Store transaction ID
Update payment status
Update order status
Insert outbox event
Commit transaction
```

If any operation fails, the entire transaction must roll back.

---

## Locking order

When an order contains multiple products, inventory rows must be locked in a
consistent order.

The initial rule is:

```text
Sort by product ID in ascending order before locking.
```

Example:

```text
Order A contains product IDs: 8, 2, 5
Order B contains product IDs: 5, 8, 2
```

Both transactions must lock using:

```text
2 → 5 → 8
```

The application must not lock rows according to the original request order.

Using a consistent order reduces avoidable deadlock risk.

---

## Payment processing flow

The required flow is:

1. Validate the callback request.
2. Find the order by payment reference.
3. Check whether the transaction ID has already been processed.
4. Verify that the order is still `PENDING_PAYMENT`.
5. Extract all product IDs from the order items.
6. Sort product IDs in ascending order.
7. Lock all required inventory rows.
8. Recheck stock after locks are obtained.
9. Verify that every item has sufficient stock.
10. Deduct all stock quantities.
11. Store the processed transaction ID.
12. Update payment status.
13. Update order status to `PAID`.
14. Insert an outbox event.
15. Commit the transaction.

Stock must not be checked only before locking.

The authoritative stock validation happens after the required locks have been
obtained.

---

## Insufficient-stock behavior

Example:

```text
Product A:
Required quantity = 2
Current stock = 10

Product B:
Required quantity = 3
Current stock = 2
```

Expected behavior:

```text
Product A stock remains 10.
Product B stock remains 2.
The payment is not marked successful.
The order does not become PAID.
No successful outbox event is committed.
```

Partial deduction is prohibited.

The application must first verify that all locked inventory records have
sufficient stock before committing any stock change.

If an exception occurs after some in-memory entity values have been changed,
the Oracle transaction must still roll back all database updates.

---

## Duplicate payment callbacks

Inventory locking does not replace payment idempotency.

A callback must contain a unique:

```text
transactionId
```

or approved:

```text
idempotencyKey
```

Oracle must enforce:

```sql
UNIQUE (transaction_id)
```

Required behavior:

```text
First valid callback:
- Locks inventory.
- Deducts stock.
- Updates payment and order.
- Stores transaction ID.

Duplicate callback:
- Detects the existing transaction ID.
- Does not deduct stock.
- Does not update the order again.
- Returns a deterministic already-processed result.
```

When two identical callbacks arrive concurrently, the Oracle unique constraint
is the final protection against duplicate transaction records.

---

## Database safety constraints

Pessimistic locking is the primary concurrency strategy, but it is not the only
safety layer.

Oracle must also enforce:

```sql
CHECK (stock_quantity >= 0)
```

Additional expected constraints include:

```sql
CHECK (quantity > 0)
UNIQUE (transaction_id)
```

Protection therefore exists at multiple levels:

```text
Request validation
+ transaction idempotency
+ pessimistic row locking
+ stock recheck
+ Oracle transaction rollback
+ CHECK constraint
```

---

## Considered alternatives

## Alternative 1 — No locking

Example:

```text
Read stock
Check stock in Java
Update stock
```

This option was rejected because two transactions may read the same stock
before either commits.

It does not prevent the lost-update or overselling problem.

---

## Alternative 2 — Java synchronized

Example:

```java
public synchronized void deductStock(...) {
    // ...
}
```

This option was rejected as the primary solution because:

- It protects only one JVM instance.
- It does not protect multiple application instances.
- It does not protect another process accessing Oracle.
- It does not replace database transactions.
- It does not provide a distributed-data consistency guarantee.

`synchronized` may still be used for unrelated local-memory concerns but not
for core inventory consistency.

---

## Alternative 3 — Optimistic locking

Optimistic locking may use:

```java
@Version
```

It detects that another transaction modified the row after it was read.

Advantages:

- No long-held database write lock during normal reads.
- Suitable when write conflicts are uncommon.
- Useful for many standard update operations.

Disadvantages for this payment flow:

- Final-stock conflicts are expected.
- Failed transactions require retry or conflict handling.
- Orders may contain multiple inventory rows.
- Coordinating retries for multiple items is more complex.
- Payment callbacks require a deterministic business result.

Optimistic locking was not selected as the initial payment-time stock strategy.

It may still be considered for other low-conflict entities.

---

## Alternative 4 — Atomic conditional update

Example:

```sql
UPDATE inventory
SET stock_quantity = stock_quantity - :requestedQuantity
WHERE product_id = :productId
  AND stock_quantity >= :requestedQuantity;
```

The application checks the affected row count.

Advantages:

- The database performs the check and deduction atomically.
- It may reduce the need to load and lock an entity first.
- It prevents one row from becoming negative.

Challenges for the current project:

- Orders may contain multiple products.
- One failed item must roll back deductions already applied to other items.
- The implementation must carefully check every affected row count.
- The complete order, payment and outbox transaction still needs coordination.
- The training project needs a clear and demonstrable locking strategy.

Atomic conditional updates remain a valid future optimization.

They were not selected as the initial implementation strategy.

---

## Why pessimistic locking was selected

Pessimistic locking was selected because:

- Stock conflicts are expected during payment.
- Overselling must be prevented.
- Orders may contain several products.
- All products must be validated atomically.
- Failure for one item must roll back the entire transaction.
- The application needs a clear success or insufficient-stock result.
- Oracle provides row-level locking and transaction rollback.
- The approach can be demonstrated clearly through concurrency tests.

---

## Transaction ownership

The transaction boundary belongs to the payment application service.

Example logical component:

```text
ProcessPaymentCallbackApplicationService
```

The controller must not own the transaction.

The inventory repository must not independently commit changes.

The Kafka producer must not replace the Oracle transaction.

Recommended structure:

```text
PaymentController
    → PaymentApplicationService
        → Idempotency check
        → Order module
        → Inventory module
        → Payment repository
        → Outbox repository
```

The application service coordinates the entire use case.

---

## Repository requirements

The Inventory repository must provide a query that:

- Loads all required inventory records.
- Uses pessimistic write locking.
- Uses a deterministic product-ID order.
- Returns all records needed by the order.

Conceptual JPA example:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("""
    select inventory
    from InventoryEntity inventory
    where inventory.productId in :productIds
    order by inventory.productId
    """)
List<InventoryEntity> findAllByProductIdsForUpdate(
        Collection<Long> productIds
);
```

The exact implementation will be finalized when the entities and database
schema are designed.

---

## Deadlock and lock-timeout behavior

Consistent lock ordering reduces deadlock risk but cannot prove that all
database deadlocks are impossible.

The implementation must:

- Keep the payment transaction short.
- Avoid network calls while holding inventory locks.
- Avoid Kafka publishing while holding inventory locks.
- Lock only the inventory rows required by the order.
- Use a consistent product-ID order.
- Log lock failures using safe identifiers.
- Return or map lock timeout and concurrency failures consistently.
- Avoid unlimited automatic retries.

The exact lock timeout and bounded retry policy will be defined during
implementation and performance testing.

A retry must not bypass transaction-id idempotency.

---

## Kafka relationship

Kafka publishing is not executed directly as part of the critical stock
decision.

Inside the Oracle transaction, the application inserts an outbox event.

After commit:

```text
Outbox Publisher
    → reads pending event
    → publishes to Kafka
    → marks the outbox event as published
```

This prevents Kafka availability from controlling Oracle inventory
consistency.

---

## Redis relationship

Redis is not used as the authoritative stock lock in the initial design.

Reasons:

- Oracle owns the inventory data.
- Oracle already provides transaction and row-level locking.
- A Redis lock does not replace an Oracle transaction.
- A Redis failure must not cause incorrect stock.

Redis may later support:

- Cache.
- Rate limiting.
- Idempotency lookup acceleration.

Critical stock and payment correctness remains protected by Oracle.

---

## Required automated tests

The implementation must include the following tests.

### Single-product concurrency test

Given:

```text
Initial stock = 1
Two different orders each require quantity = 1
```

When:

```text
Two payment callbacks execute concurrently
```

Then:

```text
Exactly one payment succeeds.
Exactly one order becomes PAID.
The other operation fails because stock is insufficient.
Final stock = 0.
Stock is never negative.
```

### Multi-product rollback test

Given:

```text
Product A stock = 10, required = 2
Product B stock = 2, required = 3
```

When:

```text
The payment callback is processed
```

Then:

```text
Product A stock remains 10.
Product B stock remains 2.
The order does not become PAID.
No successful outbox event exists.
```

### Duplicate-callback test

Given:

```text
The same transaction ID is sent twice
```

Then:

```text
Inventory is deducted once.
One transaction record exists.
The order is updated once.
```

### Concurrent duplicate-callback test

Given:

```text
Two requests use the same transaction ID concurrently
```

Then:

```text
Only one transaction record is committed.
Inventory is deducted at most once.
The other request is handled idempotently.
```

### Database-constraint test

Attempt to create or update:

```text
stock_quantity < 0
```

Expected result:

```text
Oracle rejects the change.
```

### Lock-order test

For orders containing the same products in different request orders, verify
that the inventory IDs are normalized into ascending order before locking.

---

## Operational verification

The design must later be demonstrated using:

- Application logs.
- Oracle inventory queries.
- Concurrent integration tests.
- Load-testing results.
- Successful and failed transaction counts.

Required load-test metrics include:

- Throughput.
- Response time.
- Error rate.
- Number of successful payments.
- Number of insufficient-stock failures.
- Final inventory quantity.

After the test:

```text
Final stock must match successful deducted quantities.
Final stock must never be negative.
```

---

## Consequences

### Positive consequences

- Prevents concurrent overselling.
- Supports atomic multi-item validation.
- Supports full rollback when one item is insufficient.
- Works across multiple Spring Boot instances.
- Uses Oracle as the source of truth.
- Provides a clear concurrency model for training and testing.

### Negative consequences

- Transactions may wait for inventory locks.
- High-contention products may reduce throughput.
- Incorrect lock ordering may increase deadlock risk.
- Long-running transactions may hold locks too long.
- Lock timeout handling must be implemented.
- Concurrency tests are required to verify actual behavior.

---

## Conditions for reconsidering this decision

The strategy may be reconsidered when:

- Performance tests show unacceptable lock contention.
- Atomic conditional updates provide measurably better throughput.
- Inventory is extracted into a separate service.
- The stock-reservation business model is introduced.
- Orders require long-running inventory reservations.
- Oracle is no longer the inventory source of truth.

Any change to the primary concurrency strategy requires a new ADR.

---

## Acceptance criteria

This decision is correctly implemented when:

- Payment-time stock deduction uses an Oracle transaction.
- Required inventory rows are locked before authoritative stock validation.
- Rows are locked in ascending product-ID order.
- Every item is validated before successful completion.
- One insufficient item rolls back the entire operation.
- Stock never becomes negative.
- Oracle contains `CHECK (stock_quantity >= 0)`.
- Duplicate callbacks do not deduct stock twice.
- Oracle contains `UNIQUE (transaction_id)`.
- No `synchronized` block is used as the primary stock solution.
- Kafka publishing does not occur as an unprotected part of the stock
  transaction.
- Concurrency and rollback tests pass.