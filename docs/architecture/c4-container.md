# E-Mart Online Shopping — C4 Container Diagram

## 1. Purpose

This document describes the main runtime containers of the E-Mart Online
Shopping system using the C4 model.

The Container diagram explains:

- Where business logic is executed.
- Where business data is stored.
- How asynchronous events are delivered.
- How Redis is used.
- How the simulated payment gateway communicates with E-Mart.

This design uses a Modular Monolith architecture.

---

## 2. Architecture Style

E-Mart is implemented as one Spring Boot application organized into
independent business modules.

Main modules:

- auth
- user
- product
- inventory
- cart
- order
- payment
- common

The modules run in the same application process and share one Oracle database.

Microservices are not introduced at this stage because:

- The project is still in the training phase.
- The business boundaries are not yet proven to require independent
  deployment.
- Distributed transactions would increase complexity.
- A Modular Monolith is easier to build, test and operate correctly.

---

## 3. Containers

### 3.1 Spring Boot Modular Monolith

Technology:

```text
Java 21
Spring Boot
Spring Web
Spring Data JPA
Spring Security
Spring Kafka
Spring Data Redis
Flyway
```

Responsibilities:

- Expose REST APIs.
- Validate requests.
- Authenticate users.
- Authorize CUSTOMER and ADMIN roles.
- Execute product, cart, order and payment business rules.
- Manage Oracle transactions.
- Lock and update inventory.
- Generate payment references and QR codes.
- Detect duplicate payment callbacks.
- Store transactional outbox events.
- Publish pending outbox events to Kafka.
- Consume Kafka messages where required.
- Use Redis only for documented technical purposes.

The Spring Boot application is the only container allowed to modify core
E-Mart business data.

---

### 3.2 Oracle Database

Technology:

```text
Oracle Database
Flyway migrations
```

Responsibilities:

- Store users and roles.
- Store products and product-specific information.
- Store inventory.
- Store shopping carts and cart items.
- Store orders and immutable order-item snapshots.
- Store payments and processed transaction IDs.
- Store transactional outbox events.
- Store processed Kafka event IDs when required.
- Enforce database constraints.
- Provide transaction and row-level locking.

Oracle is the source of truth for:

- Product data.
- Inventory data.
- User data.
- Cart data.
- Order data.
- Payment data.
- Idempotency records.

Mandatory protections include:

```text
UNIQUE(product_code)
UNIQUE(transaction_id)
CHECK(stock_quantity >= 0)
CHECK(unit_price > 0)
CHECK(quantity > 0)
```

All schema changes must be implemented through Flyway migrations.

---

### 3.3 Apache Kafka

Technology:

```text
Apache Kafka
```

Responsibilities:

- Transport committed business events asynchronously.
- Decouple payment processing from non-critical follow-up work.
- Support notification, audit, analytics or reporting consumers.
- Support retry and Dead Letter Queue strategies.

Possible events:

```text
OrderPaid
PaymentProcessed
InventoryDeducted
```

Kafka is not the source of truth for orders, payments or inventory.

Kafka must not replace the Oracle transaction used for stock deduction.

Consumers must tolerate duplicate messages and remain idempotent.

---

### 3.4 Redis

Technology:

```text
Redis
```

Potential responsibilities:

- Product cache.
- Rate limiting.
- Idempotency lookup acceleration.
- Temporary technical state.
- Distributed locking only when a justified cross-instance use case exists.

Redis is not the primary source of truth for:

- Products.
- Inventory.
- Orders.
- Payments.
- Users.

Critical payment idempotency must still be protected by Oracle using a unique
constraint.

The exact Redis use case will be finalized in an Architecture Decision Record.

---

### 3.5 Simulated Payment Gateway

Type:

```text
External system
```

Responsibilities:

- Receive or use an E-Mart payment reference.
- Simulate successful payment.
- Send a callback to E-Mart containing:
  - payment reference;
  - transaction ID or idempotency key;
  - payment status.

The payment gateway does not directly access Oracle, Kafka or Redis.

It does not control E-Mart inventory consistency.

---

## 4. C4 Container Diagram

```mermaid
C4Container
    title Container Diagram — E-Mart Online Shopping

    Person(customer, "Customer", "Views products, manages a cart, creates orders and retrieves payment information.")
    Person(admin, "Administrator", "Manages products and inventory.")

    System_Ext(paymentGateway, "Simulated Payment Gateway", "Sends simulated payment callbacks.")

    System_Boundary(emartBoundary, "E-Mart Online Shopping") {
        Container(app, "Spring Boot Modular Monolith", "Java 21, Spring Boot", "Provides REST APIs, security, business logic, transaction management, inventory locking, payment processing and outbox publishing.")

        ContainerDb(oracle, "Oracle Database", "Oracle Database", "Stores core business data, constraints, transactions, locks, idempotency records and outbox events.")

        Container(kafka, "Apache Kafka", "Kafka", "Transports committed business events asynchronously.")

        ContainerDb(redis, "Redis", "Redis", "Provides cache, rate limiting or idempotency acceleration when explicitly justified.")
    }

    Rel(customer, app, "Uses business APIs", "HTTPS / JSON")
    Rel(admin, app, "Uses administration APIs", "HTTPS / JSON")

    Rel(paymentGateway, app, "Sends payment callback", "HTTPS / JSON")
    Rel(app, paymentGateway, "Provides payment reference and QR payload")

    Rel(app, oracle, "Reads and writes business data", "JDBC / JPA")
    Rel(app, oracle, "Executes transactions and row-level locks", "SQL")

    Rel(app, kafka, "Publishes committed outbox events", "Kafka protocol")
    Rel(kafka, app, "Delivers asynchronous events", "Kafka protocol")

    Rel(app, redis, "Reads and writes temporary technical data", "Redis protocol")
```

---

## 5. Main Request Flows

## 5.1 Product Management Flow

```text
Administrator
    → Spring Boot REST API
    → validation and authorization
    → product business rules
    → Oracle transaction
    → response
```

Rules:

- Only ADMIN may create or update products.
- Product code is immutable.
- Product code uniqueness is checked in Java and Oracle.
- Hibernate does not create or update the shared schema.

---

## 5.2 Cart Flow

```text
Customer
    → Spring Boot REST API
    → authentication and ownership check
    → cart business logic
    → Oracle transaction
    → response
```

Rules:

- Cart operations do not deduct inventory.
- Cart operations do not reserve inventory.
- The same product appears once per cart.

---

## 5.3 Order Creation Flow

```text
Customer
    → Spring Boot REST API
    → load active cart
    → validate products and stock
    → calculate VAT and totals
    → save order snapshots
    → clear cart
    → commit Oracle transaction
    → response
```

Rules:

- The order starts as `PENDING_PAYMENT`.
- Inventory is not deducted.
- Inventory is not reserved.
- Order creation and cart clearing are atomic.

---

## 5.4 Payment Callback Flow

```text
Simulated Payment Gateway
    → Spring Boot callback API
    → validate payment reference
    → check transaction idempotency
    → lock inventory rows in Oracle
    → recheck all stock
    → deduct all stock
    → update payment
    → update order
    → insert outbox event
    → commit Oracle transaction
    → response
```

Rules:

- All changes belong to one Oracle transaction.
- A failure for one item rolls back all changes.
- Duplicate callbacks do not deduct stock twice.
- Stock never becomes negative.
- Kafka publishing is not performed as an unprotected substitute for the
  Oracle transaction.

---

## 5.5 Outbox and Kafka Flow

```text
Spring Boot background process
    → reads pending outbox records from Oracle
    → publishes event to Kafka
    → marks outbox record as published
```

Failure scenario:

```text
Kafka unavailable
    → outbox remains pending
    → publisher retries later
```

Possible duplicate scenario:

```text
Kafka receives event
    → application fails before marking outbox as published
    → same event may be published again
    → consumer detects duplicate eventId
```

Consumers must therefore be idempotent.

---

## 5.6 Redis Flow

Example product-cache flow:

```text
Spring Boot
    → check Redis cache
    → cache hit: return cached product data
    → cache miss: read Oracle
    → write cache with expiration
    → return response
```

Redis must not be used to make final decisions about inventory or payment
success.

When Redis is unavailable:

- Core Oracle transactions must remain correct.
- Inventory must not become negative.
- Duplicate payments must still be protected by Oracle.

---

## 6. Transaction Boundaries

The most critical transaction is payment processing.

The following actions must be committed or rolled back together:

```text
Validate callback
Check transaction ID
Lock inventory
Check all stock
Deduct all stock
Update payment
Update order
Store transaction ID
Insert outbox event
```

Oracle provides:

- Atomicity.
- Consistency.
- Isolation.
- Durability.
- Row-level locking.
- Constraint enforcement.

Kafka and Redis are not part of this Oracle transaction.

---

## 7. Concurrency Strategy

The initial preferred strategy is pessimistic row locking during payment-time
inventory deduction.

Suggested behavior:

```text
SELECT inventory rows
FOR UPDATE
ORDER BY product_id
```

Equivalent JPA approach:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
```

Inventory rows should be locked in a consistent order to reduce deadlock risk.

Database constraints remain the final safety layer:

```sql
CHECK (stock_quantity >= 0)
```

The final choice between pessimistic locking and atomic conditional updates
will be documented in an Architecture Decision Record.

---

## 8. Deployment View

For local development, the expected runtime environment is:

```text
Developer machine
├── Spring Boot application
├── Oracle container
├── Kafka container
└── Redis container
```

Docker Compose may be used to start infrastructure dependencies.

The Spring Boot application may initially run from the IDE or Maven command.

No `/api/health` endpoint will be created.

System verification will use:

- Business APIs.
- Automated tests.
- Application logs.
- Oracle queries.
- Kafka message inspection.
- Redis key inspection.

---

## 9. Security Boundaries

### Customer requests

- Require JWT for protected operations.
- Can access only the authenticated customer's cart and orders.

### Administrator requests

- Require JWT.
- Require the `ADMIN` role.
- Can manage products and inventory.

### Payment callback

- Is external and untrusted.
- Must be validated.
- Must use transaction idempotency.
- Must not receive direct database access.

### Infrastructure access

- Oracle, Kafka and Redis must not be publicly exposed in production.
- Credentials must not be committed to Git.
- Secrets must be supplied through secure configuration or environment
  variables.

---

## 10. Container Responsibilities Summary

| Container | Main responsibility | Source of truth |
|---|---|---:|
| Spring Boot | APIs, security, validation, business logic and transactions | No |
| Oracle | Persistent business data, constraints, locking and idempotency | Yes |
| Kafka | Asynchronous event transport | No |
| Redis | Cache or temporary technical functions | No |
| Simulated Payment Gateway | Sends simulated callbacks | No |

---

## 11. Design Constraints

- Use a Modular Monolith.
- Do not create microservices without a documented reason.
- Oracle remains the core business source of truth.
- Kafka is used only after committed business changes.
- Redis requires a documented purpose.
- Do not use `synchronized` as the primary distributed concurrency solution.
- Do not hard-code secrets.
- Do not create `/api/health`.
- All schema changes require Flyway migrations.
- Important business logic requires automated tests.

---

## 12. Container Diagram Review Checklist

The Container design is accepted when:

- Spring Boot is shown as one Modular Monolith application.
- Oracle is shown as the source of truth.
- Kafka is shown as asynchronous event infrastructure.
- Redis is shown as optional technical infrastructure with a clear limitation.
- The Simulated Payment Gateway is shown as external.
- Payment callback flow is documented.
- Oracle transaction boundaries are documented.
- Transactional Outbox is documented.
- Kafka duplicate-message handling is documented.
- Redis does not replace Oracle idempotency.
- No unnecessary microservices are introduced.
- The design does not contradict the business rules, use cases, acceptance
  criteria or Context diagram.