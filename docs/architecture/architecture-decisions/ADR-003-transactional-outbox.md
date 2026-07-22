# ADR-003 — Use Transactional Outbox for Kafka Event Publishing

## Status

Accepted

## Date

2026-07-22

## Context

E-Mart uses Oracle as the source of truth for core business data and Kafka for
asynchronous event processing.

After a successful payment callback, the application must:

- Deduct inventory.
- Store the processed transaction ID.
- Mark the payment as successful.
- Mark the order as `PAID`.
- Publish a business event to Kafka.

Possible events include:

```text
OrderPaid
PaymentProcessed
InventoryDeducted
```

A direct database-update-then-Kafka-publish approach creates a consistency
problem.

Example:

```text
1. Oracle transaction commits successfully.
2. Application attempts to publish OrderPaid to Kafka.
3. Kafka is unavailable.
4. The event is lost.
```

The opposite order is also unsafe:

```text
1. Application publishes OrderPaid to Kafka.
2. Oracle transaction fails and rolls back.
3. Kafka consumers receive an event for a payment that did not complete.
```

Oracle and Kafka do not participate in one shared local transaction.

E-Mart therefore needs a reliable way to connect committed Oracle business
changes with Kafka event publishing.

---

## Decision

E-Mart will use the Transactional Outbox Pattern.

During payment processing, the application will insert an outbox record in the
same Oracle transaction as the core business updates.

The transaction contains:

```text
Check callback idempotency
Lock inventory rows
Recheck all stock
Deduct inventory
Store processed transaction ID
Update payment
Update order
Insert outbox event
Commit Oracle transaction
```

Kafka publishing does not occur as part of this critical Oracle transaction.

After the transaction commits, a background Outbox Publisher will:

1. Read pending outbox records.
2. Publish each event to Kafka.
3. Mark successfully published records as published.
4. Retry records that fail to publish.

---

## Transaction boundary

The payment application service owns the core transaction.

Conceptual flow:

```text
PaymentCallbackApplicationService
    → validate callback
    → check transaction ID
    → lock inventory
    → verify all stock
    → deduct inventory
    → update payment
    → update order
    → insert OutboxEvent
    → commit
```

The following must be atomic:

```text
Order update
Payment update
Inventory deduction
Processed transaction insertion
Outbox event insertion
```

Expected behavior:

### Transaction succeeds

```text
Business changes are committed.
Outbox event is committed.
Publisher can send the event later.
```

### Transaction fails

```text
Business changes are rolled back.
Outbox event is also rolled back.
Kafka receives no valid event.
```

---

## Outbox event structure

Each outbox record should contain at least:

| Field | Purpose |
|---|---|
| id | Internal outbox primary key |
| eventId | Unique business event identifier |
| aggregateType | Type of business aggregate |
| aggregateId | Order, payment or aggregate reference |
| eventType | Event name |
| payload | Serialized event payload |
| status | Publishing status |
| retryCount | Number of publish attempts |
| createdAt | Creation timestamp |
| publishedAt | Successful publishing timestamp |
| nextAttemptAt | Earliest next retry time |
| lastError | Safe error summary when needed |

Suggested event statuses:

```text
PENDING
PROCESSING
PUBLISHED
FAILED
```

Suggested event names:

```text
ORDER_PAID
PAYMENT_PROCESSED
INVENTORY_DEDUCTED
```

The initial implementation may publish only one consolidated event:

```text
ORDER_PAID
```

This avoids producing several events that represent the same committed payment
without a demonstrated business need.

---

## Event identifier

Every outbox event must have a globally unique:

```text
eventId
```

The same `eventId` must be preserved across retries.

A retry must not generate a new event ID.

Example:

```text
eventId = 7a7b5fc4-87e3-4f38-b94a-b98455690d86
```

Oracle must enforce event-ID uniqueness:

```sql
UNIQUE (event_id)
```

Kafka consumers use `eventId` to detect duplicate deliveries.

---

## Aggregate information

Each event should identify the business aggregate that produced it.

Example:

```text
aggregateType = ORDER
aggregateId   = ORD-20260722-000001
eventType     = ORDER_PAID
```

The Kafka message key should normally use a stable aggregate reference such as
the order ID.

This helps preserve ordering for events belonging to the same aggregate when
they are sent to the same Kafka partition.

---

## Event payload

The event payload must contain only the data required by consumers.

Example logical payload:

```json
{
  "eventId": "7a7b5fc4-87e3-4f38-b94a-b98455690d86",
  "eventType": "ORDER_PAID",
  "occurredAt": "2026-07-22T12:00:00Z",
  "orderId": "ORD-20260722-000001",
  "paymentReference": "PAY-20260722-ABCD1234",
  "transactionId": "TXN-000001",
  "customerId": 101,
  "totalAmount": 1155000.00,
  "currency": "VND"
}
```

The payload must not contain:

- Passwords.
- BCrypt hashes.
- JWT tokens.
- JWT secrets.
- Database credentials.
- Kafka credentials.
- Redis credentials.
- Full payment credentials.
- Sensitive customer data not required by consumers.

---

## Outbox publisher

The Outbox Publisher is an internal Spring Boot background component.

Possible implementation components:

```text
OutboxPublisher
OutboxEventRepository
KafkaEventProducer
OutboxRetryPolicy
```

Initial publishing flow:

```text
Scheduled trigger
    → load eligible pending events
    → claim events for processing
    → publish to Kafka
    → mark published
```

The publisher must not modify core Order, Payment or Inventory state.

Its responsibility is only to deliver committed outbox events.

---

## Record claiming and multiple application instances

The application may later run with multiple instances.

Multiple publishers must not continuously process the same pending row at the
same time.

The selected implementation must use an Oracle-safe claiming strategy.

Possible approach:

```sql
SELECT ...
FROM outbox_event
WHERE status = 'PENDING'
  AND next_attempt_at <= CURRENT_TIMESTAMP
ORDER BY created_at
FOR UPDATE SKIP LOCKED;
```

The selected rows may then be marked as:

```text
PROCESSING
```

before publishing.

Important rules:

- Process a limited batch.
- Lock only selected outbox rows.
- Keep database transactions short.
- Do not hold an Oracle transaction open while waiting indefinitely for Kafka.
- Prevent one failed event from blocking every other event.

The exact claiming implementation will be finalized during database and
application design.

---

## Publishing success

When Kafka acknowledges an event:

```text
status      = PUBLISHED
publishedAt = current timestamp
lastError   = null
```

The same event must not normally be selected for regular publishing again.

However, duplicate Kafka delivery is still possible due to failure timing.

Consumers must remain idempotent.

---

## Publishing failure

When publishing fails:

```text
retryCount = retryCount + 1
status     = PENDING or FAILED
lastError  = safe error summary
```

The next attempt must use bounded backoff.

Conceptual retry intervals may be:

```text
Attempt 1: 5 seconds
Attempt 2: 30 seconds
Attempt 3: 2 minutes
Attempt 4: 10 minutes
```

Exact retry count and backoff values will be finalized during implementation
and load testing.

The system must not retry continuously without delay.

---

## Permanently failed outbox events

After the configured retry limit is exhausted, an event may be marked:

```text
FAILED
```

A failed event must remain available for:

- Operational inspection.
- Manual retry.
- Root-cause analysis.
- Audit.

The application must not silently delete failed events.

Reprocessing a failed event must preserve the original `eventId`.

---

## Duplicate publication scenario

The following failure cannot be fully avoided by only updating outbox status:

```text
1. Publisher sends event to Kafka.
2. Kafka acknowledges the event.
3. Application crashes before updating outbox status.
4. Outbox event remains pending.
5. Publisher sends the same event again.
```

Therefore the delivery model is:

```text
At-least-once event delivery
```

The business effect must still be:

```text
At most once per eventId
```

This is achieved through idempotent consumers.

---

## Consumer idempotency

Each consumer that creates a business effect must record processed event IDs.

Conceptual table:

```text
processed_event
```

Minimum fields:

| Field | Purpose |
|---|---|
| eventId | Unique incoming Kafka event ID |
| consumerName | Consumer or handler identifier |
| processedAt | Processing timestamp |

Recommended uniqueness:

```sql
UNIQUE (event_id, consumer_name)
```

Consumer flow:

```text
Receive message
→ validate event
→ check processed event ID
→ apply business effect
→ record processed event ID
→ commit
→ acknowledge Kafka message
```

For duplicate delivery:

```text
eventId already processed
→ skip duplicate business effect
→ acknowledge safely
```

The business effect and processed-event insertion should belong to the same
consumer-side transaction when both use Oracle.

---

## Kafka retry and DLQ

Consumer retries are separate from Outbox Publisher retries.

### Publisher retry

Handles:

```text
Unable to send committed outbox event to Kafka
```

### Consumer retry

Handles:

```text
Kafka event was delivered, but the consumer could not process it
```

For consumer failures:

- Temporary failures should be retried.
- Retry count and backoff must be configured.
- A poison message must eventually be sent to a Dead Letter Queue.
- The DLQ message must preserve the original `eventId`.
- Error logs must not expose sensitive data.

Possible topic convention:

```text
emart.order-paid
emart.order-paid.dlq
```

Exact topic names will be finalized later.

---

## Ordering

Kafka guarantees ordering only within a partition.

Events that belong to the same Order should use the same Kafka message key:

```text
orderId
```

This increases the likelihood that related events remain ordered.

Global ordering across all E-Mart events is not required.

The application must not assume ordering between unrelated aggregates.

---

## Outbox retention

Published outbox records should not remain indefinitely without a retention
policy.

Possible lifecycle:

```text
PENDING
→ PROCESSING
→ PUBLISHED
→ archived or deleted after retention period
```

Rules:

- Pending and failed records must not be deleted automatically.
- Published records may be archived or removed after an approved retention
  period.
- Retention must support audit and troubleshooting requirements.
- Cleanup must run separately from event publishing.
- Cleanup failures must not block publishing.

The exact retention period will be defined later.

---

## Monitoring and logging

The application should expose operational information through logs, database
queries and metrics.

Required information includes:

- Number of pending outbox records.
- Number of failed records.
- Oldest pending-event age.
- Publish success count.
- Publish failure count.
- Retry count.
- Publishing duration.
- Kafka DLQ count.

Logs should include safe identifiers:

```text
eventId
eventType
aggregateId
retryCount
```

Logs must not include secrets or sensitive payload data.

No `/api/health` endpoint will be created.

Verification will use:

- Business API results.
- Application logs.
- Oracle queries.
- Kafka topic inspection.
- Automated tests.

---

## Considered alternatives

## Alternative 1 — Publish directly after database commit

Flow:

```text
Commit Oracle
→ send Kafka event
```

This option was rejected because Kafka failure after Oracle commit may lose the
event.

The application would need unreliable custom recovery logic.

---

## Alternative 2 — Publish before database commit

Flow:

```text
Send Kafka event
→ commit Oracle
```

This option was rejected because Oracle may roll back after Kafka consumers
have already received the event.

Consumers could process an event for a payment that never completed.

---

## Alternative 3 — Distributed transaction across Oracle and Kafka

A distributed transaction or two-phase commit could theoretically coordinate
multiple systems.

This option was rejected because:

- It adds substantial complexity.
- Operational support is difficult.
- Kafka and Oracle transaction semantics are different.
- It may reduce availability and throughput.
- It is unnecessary for this training project's requirements.

---

## Alternative 4 — Use Redis as the event buffer

This option was rejected because:

- Oracle owns the committed business state.
- Redis is not the source of truth.
- Redis failure could create another dual-write problem.
- The event record should commit atomically with Order, Payment and Inventory.

---

## Alternative 5 — Transactional Outbox

This option was selected because:

- Business changes and event creation commit atomically in Oracle.
- Kafka downtime does not roll back completed business transactions.
- Failed publishing can be retried.
- Events survive application restarts.
- The pattern supports duplicate-safe delivery.
- It is compatible with the Modular Monolith architecture.

---

## Consequences

### Positive consequences

- Prevents lost events after successful Oracle commits.
- Prevents publishing events for rolled-back transactions.
- Supports Kafka outage recovery.
- Supports application restart recovery.
- Keeps Oracle as the business source of truth.
- Makes failures visible through outbox records.
- Provides a clear retry mechanism.

### Negative consequences

- Requires an additional outbox table.
- Requires a background publishing process.
- Delivery may be delayed.
- Duplicate event publication remains possible.
- Consumers must implement idempotency.
- Retention and cleanup must be operated.
- Publisher concurrency and record claiming require careful implementation.

---

## Relationship to payment transaction

A successful callback is complete from the core business perspective when the
Oracle transaction commits.

This includes:

```text
Inventory deducted
Payment updated
Order marked PAID
Transaction ID stored
Outbox event stored
```

Immediate Kafka availability is not required for the callback transaction to
remain correct.

The outbox event will be published asynchronously.

---

## Relationship to Redis

Redis is not required for Outbox correctness.

Redis may not replace:

- Oracle outbox storage.
- Oracle transaction boundaries.
- Processed event uniqueness.

The Outbox Publisher and Kafka consumers must remain correct when Redis is
unavailable.

---

## Required database constraints

Expected Oracle protections include:

```sql
UNIQUE (event_id)
CHECK (retry_count >= 0)
CHECK (
    status IN ('PENDING', 'PROCESSING', 'PUBLISHED', 'FAILED')
)
```

Processed consumer events should use:

```sql
UNIQUE (event_id, consumer_name)
```

Exact Oracle DDL will be created through Flyway migrations during database
design and implementation.

---

## Required automated tests

### Outbox transaction test

Given:

```text
A valid successful payment callback
```

Then:

```text
Order becomes PAID.
Inventory is deducted.
Payment is successful.
One outbox event is committed.
```

### Rollback test

Given:

```text
One order item has insufficient stock
```

Then:

```text
Inventory changes roll back.
Order does not become PAID.
Payment is not successful.
No successful outbox event is committed.
```

### Kafka unavailable test

Given:

```text
A committed pending outbox event
Kafka is unavailable
```

Then:

```text
The event remains pending or failed for retry.
Order, payment and inventory data remain correct.
```

### Publishing recovery test

Given:

```text
A pending event exists before application restart
```

Then:

```text
The publisher processes it after restart.
```

### Duplicate publication test

Given:

```text
The same eventId is published more than once
```

Then:

```text
The consumer applies the business effect only once.
```

### Consumer transaction test

Given:

```text
Consumer business processing fails before commit
```

Then:

```text
The processed event ID is not committed.
The message may be retried safely.
```

### DLQ test

Given:

```text
A poison message repeatedly fails
```

Then:

```text
The message reaches the DLQ after configured retries.
The original eventId is preserved.
```

### Multiple-publisher test

Given:

```text
Two application instances publish outbox records concurrently
```

Then:

```text
Rows are safely claimed.
No row is continuously processed by both publishers.
Duplicate delivery remains safe if it occurs.
```

---

## Operational verification

Later implementation must provide commands or instructions to:

- Query pending outbox events in Oracle.
- Query failed outbox events.
- Inspect published Kafka messages.
- Inspect DLQ messages.
- Retry a failed outbox event safely.
- Verify processed consumer event IDs.
- Trace an event by `eventId`.

Example trace path:

```text
Payment transactionId
→ Order ID
→ Outbox eventId
→ Kafka message eventId
→ Processed consumer eventId
```

---

## Conditions for reconsidering this decision

This decision may be reconsidered when:

- Oracle is no longer the primary business database.
- Change Data Capture is adopted as the event-publishing mechanism.
- Debezium or another CDC platform is formally introduced.
- A managed event platform provides an approved equivalent guarantee.
- E-Mart is split into separately deployed services.

Any replacement must preserve:

- No event for rolled-back business transactions.
- No lost event after committed business transactions.
- Retry capability.
- Duplicate-safe consumer behavior.

A replacement requires a new ADR.

---

## Acceptance criteria

This decision is correctly implemented when:

- Payment processing inserts the outbox event in the same Oracle transaction.
- Kafka publishing does not occur before the core transaction commits.
- A failed Oracle transaction commits no outbox event.
- Kafka unavailability does not corrupt Order, Payment or Inventory data.
- Pending events survive application restarts.
- Every event has a unique and stable `eventId`.
- Publisher retries preserve the same `eventId`.
- Duplicate publication does not create duplicate consumer business effects.
- Consumers record processed event IDs.
- Retry and DLQ behavior are tested.
- Outbox schema is managed by Flyway.
- Redis is not required for Outbox correctness.