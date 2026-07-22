# E-Mart Online Shopping — C4 Component Diagram

## 1. Purpose

This document describes the internal components of the Spring Boot Modular
Monolith container.

It explains:

- Business module responsibilities.
- Allowed dependencies between modules.
- Controller, application service, domain and repository responsibilities.
- Payment, inventory locking and outbox processing flows.
- Boundaries that prevent modules from becoming tightly coupled.

The system remains one deployable Spring Boot application.

---

## 2. Component Design Principles

The application follows these principles:

- Use a Modular Monolith.
- Organize code by business capability.
- Keep module responsibilities clear.
- Do not expose JPA entities directly through REST APIs.
- Controllers handle HTTP concerns only.
- Application services coordinate use cases and transactions.
- Domain services contain important business rules.
- Repositories handle persistence access.
- Oracle is the source of truth.
- Kafka and Redis are infrastructure dependencies.
- Cross-module access should use public module services instead of directly
  accessing another module's repository.

Recommended dependency direction:

```text
Controller
    → Application Service
    → Domain Logic
    → Repository Port
    → Infrastructure Adapter
```

Infrastructure components must not contain core business decisions.

---

## 3. Main Business Modules

## 3.1 Common Module

Responsibilities:

- Shared error response models.
- Common exception types.
- Centralized exception handling.
- Shared auditing support.
- Clock abstraction for date-dependent rules.
- Shared security utilities where appropriate.
- Shared identifiers and technical constants.

Rules:

- The `common` module must remain small.
- Business-specific logic must not be moved into `common`.
- `common` must not become a dependency dumping ground.

Possible components:

```text
GlobalExceptionHandler
ApiError
ClockProvider
AuditableEntity
BusinessException
```

---

## 3.2 Auth Module

Responsibilities:

- User registration.
- Login.
- Password hashing with BCrypt.
- JWT generation and validation.
- Spring Security configuration.
- Authentication filters.
- Role-based authorization.

Main components:

```text
AuthController
AuthApplicationService
JwtService
PasswordEncoder
JwtAuthenticationFilter
SecurityConfiguration
```

Dependencies:

```text
auth → user
auth → common
```

The auth module may load user information through a public user service or
security-specific user lookup interface.

It must not directly modify product, cart, order, payment or inventory data.

---

## 3.3 User Module

Responsibilities:

- Store user accounts.
- Store roles.
- Enforce username and email uniqueness.
- Load authenticated user information.
- Provide user ownership information to other modules.

Main components:

```text
UserApplicationService
UserDomainService
UserRepository
UserEntity
Role
```

Dependencies:

```text
user → common
```

Other modules should reference users by user ID or through public user-module
interfaces.

---

## 3.4 Product Module

Responsibilities:

- Create Food, Electric and Ceramic products.
- Update allowed product fields.
- Enforce immutable product code.
- Validate product-specific information.
- Calculate VAT rates.
- Calculate product evaluations.
- Provide product snapshots for order creation.

Main components:

```text
ProductController
ProductApplicationService
ProductDomainService
ProductEvaluationService
ProductRepository
ProductMapper
```

Product-specific domain components may include:

```text
FoodRules
ElectricRules
CeramicRules
VatPolicy
```

Dependencies:

```text
product → common
```

The Product module owns product descriptive information.

Inventory quantity changes should be performed through the Inventory module.

---

## 3.5 Inventory Module

Responsibilities:

- Store or manage stock quantities.
- Process ADMIN stock adjustments.
- Prevent negative stock.
- Lock inventory rows during payment.
- Recheck stock before deduction.
- Deduct all order quantities atomically.
- Provide stock availability information.

Main components:

```text
InventoryController
InventoryApplicationService
InventoryDomainService
InventoryRepository
InventoryLockingRepository
StockDeductionService
```

Dependencies:

```text
inventory → product
inventory → common
```

Important rules:

- Inventory must never become negative.
- Payment-time stock operations must run in an Oracle transaction.
- Inventory rows must be locked in a consistent order.
- The module must not use `synchronized` as the primary concurrency solution.
- Database constraints remain the final protection layer.

---

## 3.6 Cart Module

Responsibilities:

- Create or retrieve the customer's active cart.
- Add products to the cart.
- Update cart-item quantities.
- Remove cart items.
- Ensure one product appears only once in one cart.
- Verify cart ownership.
- Provide cart contents for order creation.

Main components:

```text
CartController
CartApplicationService
CartDomainService
CartRepository
CartItemRepository
CartMapper
```

Dependencies:

```text
cart → user
cart → product
cart → common
```

Important rules:

- Cart operations do not deduct inventory.
- Cart operations do not reserve inventory.
- Cart quantity must be greater than zero.
- A customer may access only their own cart.

The Cart module must not directly update inventory records.

---

## 3.7 Order Module

Responsibilities:

- Create an order from the authenticated customer's cart.
- Validate that the cart is non-empty.
- Obtain current product and inventory information.
- Calculate subtotal, VAT and total amounts.
- Store immutable product snapshots.
- Generate the initial order status.
- Clear ordered cart items in the same transaction.
- Allow customers to view their own orders.

Main components:

```text
OrderController
OrderApplicationService
OrderDomainService
OrderCalculationService
OrderRepository
OrderItemRepository
OrderMapper
```

Dependencies:

```text
order → user
order → cart
order → product
order → inventory
order → common
```

Important rules:

- Initial order status is `PENDING_PAYMENT`.
- Creating an order does not deduct inventory.
- Creating an order does not reserve inventory.
- Order-item snapshots must remain unchanged.
- Order creation and cart clearing must be atomic.

---

## 3.8 Payment Module

Responsibilities:

- Generate unique payment references.
- Generate safe QR payloads.
- Receive simulated payment callbacks.
- Validate callbacks.
- Detect duplicate transaction IDs.
- Coordinate inventory deduction.
- Update payment status.
- Update order status.
- Insert transactional outbox events.

Main components:

```text
PaymentController
PaymentApplicationService
PaymentCallbackService
PaymentReferenceService
PaymentQrService
PaymentRepository
ProcessedTransactionRepository
```

Dependencies:

```text
payment → order
payment → inventory
payment → common
payment → outbox
```

Important rules:

- A callback is external, untrusted input.
- Duplicate callbacks must not repeat business effects.
- Oracle must enforce transaction-ID uniqueness.
- Payment processing and stock deduction belong to one Oracle transaction.
- One insufficient item must roll back the whole operation.
- The order becomes `PAID` only after successful inventory deduction.

---

## 3.9 Outbox and Messaging Components

The outbox capability may initially belong to the payment module or be placed
in a dedicated internal infrastructure package.

Responsibilities:

- Store committed business events in Oracle.
- Read pending outbox records.
- Publish events to Kafka.
- Mark successfully published events.
- Retry publishing failures.
- Support duplicate publication safely.

Main components:

```text
OutboxEventRepository
OutboxEventFactory
OutboxPublisher
KafkaEventProducer
```

Kafka consumer components:

```text
OrderPaidConsumer
ProcessedEventRepository
KafkaErrorHandler
DeadLetterQueueConfiguration
```

Dependencies:

```text
outbox publisher → Oracle
outbox publisher → Kafka
Kafka consumer → processed event store
```

Important rules:

- The outbox record is created inside the payment Oracle transaction.
- Kafka publishing occurs after the transaction commits.
- Consumers must be idempotent.
- Duplicate events must not create duplicate business effects.
- Failed messages must follow retry and DLQ rules.

---

## 3.10 Redis Infrastructure

Redis is accessed through infrastructure adapters.

Potential components:

```text
ProductCacheAdapter
RateLimitService
IdempotencyCacheAdapter
```

Rules:

- Redis use must have a documented purpose.
- Core business modules should depend on abstractions rather than Redis APIs
  directly.
- Oracle remains authoritative for payments and inventory.
- Redis failure must not corrupt core business data.
- Critical payment idempotency must still use an Oracle unique constraint.

The exact Redis component will be finalized in an Architecture Decision Record.

---

## 4. C4 Component Diagram

```mermaid
C4Component
    title Component Diagram — Spring Boot Modular Monolith

    Container_Boundary(app, "Spring Boot Modular Monolith") {
        Component(auth, "Auth Module", "Spring Security, JWT, BCrypt", "Registration, login, authentication and authorization.")
        Component(user, "User Module", "Spring Data JPA", "User accounts, roles and ownership information.")
        Component(product, "Product Module", "Spring Web, JPA", "Product management, validation, VAT and product evaluation.")
        Component(inventory, "Inventory Module", "Spring Data JPA", "Stock management, row locking and safe stock deduction.")
        Component(cart, "Cart Module", "Spring Web, JPA", "Customer cart operations without reserving or deducting stock.")
        Component(order, "Order Module", "Spring Web, JPA", "Order creation, snapshots, totals and order ownership.")
        Component(payment, "Payment Module", "Spring Web, JPA", "Payment references, QR payloads, callbacks, idempotency and payment coordination.")
        Component(outbox, "Outbox Publisher", "Spring Scheduler, Spring Kafka", "Publishes committed Oracle outbox events to Kafka.")
        Component(consumer, "Kafka Consumer", "Spring Kafka", "Processes asynchronous events idempotently with retry and DLQ.")
        Component(common, "Common Module", "Java, Spring", "Shared errors, clock abstraction, auditing and technical utilities.")
        Component(redisAdapter, "Redis Adapter", "Spring Data Redis", "Optional cache, rate limiting or idempotency acceleration.")
    }

    ContainerDb(oracle, "Oracle Database", "Oracle", "Core business data, transactions, locking, constraints and outbox.")
    Container(kafka, "Apache Kafka", "Kafka", "Asynchronous event transport.")
    ContainerDb(redis, "Redis", "Redis", "Temporary technical data.")

    Rel(auth, user, "Loads and creates users through")
    Rel(auth, common, "Uses")

    Rel(product, common, "Uses")
    Rel(inventory, product, "References product information through")
    Rel(inventory, common, "Uses")

    Rel(cart, user, "Verifies customer through")
    Rel(cart, product, "Loads product information through")
    Rel(cart, common, "Uses")

    Rel(order, user, "Verifies ownership through")
    Rel(order, cart, "Reads and clears cart through")
    Rel(order, product, "Obtains product snapshots through")
    Rel(order, inventory, "Checks availability through")
    Rel(order, common, "Uses")

    Rel(payment, order, "Loads and updates order through")
    Rel(payment, inventory, "Locks and deducts stock through")
    Rel(payment, outbox, "Creates outbox event through")
    Rel(payment, common, "Uses")

    Rel(auth, oracle, "Reads and writes user data", "JPA / JDBC")
    Rel(user, oracle, "Reads and writes user data", "JPA / JDBC")
    Rel(product, oracle, "Reads and writes product data", "JPA / JDBC")
    Rel(inventory, oracle, "Locks and updates inventory", "JPA / SQL")
    Rel(cart, oracle, "Reads and writes cart data", "JPA / JDBC")
    Rel(order, oracle, "Reads and writes order data", "JPA / JDBC")
    Rel(payment, oracle, "Reads and writes payment and transaction data", "JPA / JDBC")

    Rel(outbox, oracle, "Reads and updates outbox records", "JPA / JDBC")
    Rel(outbox, kafka, "Publishes events", "Kafka protocol")

    Rel(kafka, consumer, "Delivers events", "Kafka protocol")
    Rel(consumer, oracle, "Records processed event IDs", "JPA / JDBC")

    Rel(redisAdapter, redis, "Reads and writes temporary data", "Redis protocol")
```

---

## 5. Module Dependency Rules

Allowed high-level dependencies:

```text
auth      → user, common
user      → common
product   → common
inventory → product, common
cart      → user, product, common
order     → user, cart, product, inventory, common
payment   → order, inventory, outbox, common
outbox    → infrastructure only
```

Prohibited examples:

```text
cart → inventory repository directly
product → payment
user → cart
common → business modules
Kafka consumer → controller
Controller → repository directly
```

Rules:

- Controllers must call application services.
- Application services may call domain services and public module interfaces.
- One module must not directly use another module's repository.
- Cross-module access should use an application service or explicit port.
- JPA entities should remain internal to their owning module.
- API DTOs must not become persistence entities.

---

## 6. Typical Internal Structure of a Module

Recommended structure:

```text
module-name/
├── api/
│   ├── controller/
│   ├── request/
│   └── response/
├── application/
│   ├── service/
│   ├── command/
│   └── query/
├── domain/
│   ├── model/
│   ├── service/
│   ├── repository/
│   └── exception/
└── infrastructure/
    ├── persistence/
    ├── messaging/
    └── configuration/
```

This is a logical structure. The exact package structure will be finalized
before Spring Boot initialization.

---

## 7. Controller Responsibilities

Controllers may:

- Receive HTTP requests.
- Apply request validation.
- Obtain the authenticated user identity.
- Call application services.
- Map results to response DTOs.
- Return appropriate HTTP status codes.

Controllers must not:

- Contain stock-deduction algorithms.
- Open or coordinate complex database transactions.
- Access repositories directly.
- Publish Kafka messages directly.
- Contain product evaluation rules.
- Return JPA entities directly.

---

## 8. Application Service Responsibilities

Application services:

- Implement use-case orchestration.
- Define transaction boundaries.
- Coordinate multiple domain components.
- Check authorization and ownership where appropriate.
- Call public interfaces of other modules.
- Return application results.

Examples:

```text
CreateOrderApplicationService
ProcessPaymentCallbackApplicationService
CreateProductApplicationService
UpdateCartApplicationService
```

---

## 9. Domain Service Responsibilities

Domain services contain important business rules that do not naturally belong
to one entity.

Examples:

```text
ProductEvaluationService
OrderCalculationService
StockDeductionService
PaymentIdempotencyPolicy
```

Domain logic should be testable without HTTP or Kafka infrastructure.

---

## 10. Repository Responsibilities

Repositories:

- Load and persist domain data.
- Define lock-aware queries where required.
- Hide persistence implementation details.
- Return only data owned by the module.

Important inventory query:

```text
Load required inventory rows
in ascending product ID order
with PESSIMISTIC_WRITE locking
```

Important idempotency protection:

```text
Find processed transaction by transaction ID
and rely on Oracle UNIQUE constraint
```

---

## 11. Order Creation Component Flow

```mermaid
sequenceDiagram
    actor Customer
    participant OC as OrderController
    participant OAS as OrderApplicationService
    participant Cart as Cart Module
    participant Product as Product Module
    participant Inventory as Inventory Module
    participant Oracle as Oracle Database

    Customer->>OC: Create order
    OC->>OAS: createOrder(customerId)
    OAS->>Cart: Load active cart
    Cart->>Oracle: Read cart and items
    OAS->>Product: Load product snapshots
    Product->>Oracle: Read products
    OAS->>Inventory: Check current availability
    Inventory->>Oracle: Read current stock
    OAS->>OAS: Calculate subtotal, VAT and total
    OAS->>Oracle: Insert order and order items
    OAS->>Cart: Clear ordered cart items
    Cart->>Oracle: Delete cart items
    Oracle-->>OAS: Commit transaction
    OAS-->>OC: Created order
    OC-->>Customer: PENDING_PAYMENT response
```

Important rule:

```text
No inventory deduction occurs in this flow.
```

---

## 12. Payment Callback Component Flow

```mermaid
sequenceDiagram
    participant Gateway as Simulated Payment Gateway
    participant PC as PaymentController
    participant PAS as PaymentApplicationService
    participant PR as ProcessedTransactionRepository
    participant OR as Order Module
    participant IR as Inventory Module
    participant Outbox as Outbox Component
    participant Oracle as Oracle Database

    Gateway->>PC: Successful payment callback
    PC->>PAS: processCallback(request)
    PAS->>PR: Find transactionId
    PR->>Oracle: Query processed transaction

    alt Transaction already processed
        PAS-->>PC: Already processed result
        PC-->>Gateway: Deterministic idempotent response
    else New transaction
        PAS->>OR: Load payable order
        OR->>Oracle: Read order and items
        PAS->>IR: Lock inventory rows in sorted order
        IR->>Oracle: SELECT FOR UPDATE
        PAS->>IR: Verify all quantities

        alt Any item has insufficient stock
            PAS-->>Oracle: Roll back transaction
            PAS-->>PC: Insufficient stock
            PC-->>Gateway: Payment processing failed
        else All items have sufficient stock
            PAS->>IR: Deduct all stock
            IR->>Oracle: Update inventory
            PAS->>PR: Store transactionId
            PR->>Oracle: Insert processed transaction
            PAS->>OR: Mark order PAID
            OR->>Oracle: Update order
            PAS->>Outbox: Create OrderPaid event
            Outbox->>Oracle: Insert outbox record
            Oracle-->>PAS: Commit transaction
            PAS-->>PC: Payment processed
            PC-->>Gateway: Success response
        end
    end
```

All successful business changes belong to one Oracle transaction.

---

## 13. Outbox Publishing Flow

```mermaid
sequenceDiagram
    participant Publisher as OutboxPublisher
    participant Oracle as Oracle Database
    participant Kafka as Apache Kafka

    Publisher->>Oracle: Load pending outbox events
    Oracle-->>Publisher: Pending events
    Publisher->>Kafka: Publish event with eventId

    alt Kafka acknowledges
        Kafka-->>Publisher: Acknowledged
        Publisher->>Oracle: Mark event as published
    else Publishing fails
        Kafka-->>Publisher: Error
        Publisher->>Publisher: Log and retry later
    end
```

An event may be published more than once if the application fails after Kafka
acknowledges but before the outbox record is updated.

Consumers must therefore be idempotent.

---

## 14. Transaction Ownership

Recommended transaction owners:

| Use case | Transaction owner |
|---|---|
| Register user | Auth or User application service |
| Create product | Product application service |
| Adjust inventory | Inventory application service |
| Update cart | Cart application service |
| Create order and clear cart | Order application service |
| Process callback and deduct stock | Payment application service |
| Mark outbox record published | Outbox publisher |

Only the application service coordinating the full use case should own the
transaction boundary.

---

## 15. Security Boundaries

- `AuthController` exposes registration and login.
- Product browsing may be public according to API design.
- Product-management controllers require `ADMIN`.
- Inventory-management controllers require `ADMIN`.
- Cart controllers require `CUSTOMER`.
- Order controllers require `CUSTOMER`.
- Customers must access only owned carts and orders.
- Payment callback endpoints require a dedicated callback validation strategy.
- Sensitive information must not be logged or included in QR payloads.

---

## 16. Component Testing Strategy

Each important component requires tests.

### Unit tests

Test without external infrastructure:

```text
ProductEvaluationService
OrderCalculationService
StockDeductionService
PaymentReferenceService
PaymentIdempotencyPolicy
```

### Repository integration tests

Test with a real or compatible database environment:

```text
Product code unique constraint
Transaction ID unique constraint
Stock non-negative constraint
Pessimistic locking queries
Order snapshot persistence
```

### Service integration tests

Test:

```text
Order creation and cart clearing transaction
Payment callback processing
Insufficient-stock rollback
Duplicate callback
Concurrent purchase of final stock
Outbox record creation
```

### Messaging tests

Test:

```text
Outbox publication
Kafka duplicate event
Retry
DLQ
Processed event idempotency
```

---

## 17. Open Component Decisions

The following decisions remain open:

- Exact root Java package.
- Exact package-by-module convention.
- Whether each module will expose explicit Java interfaces.
- Exact product persistence inheritance strategy.
- Whether inventory is stored in the product table or a separate inventory
  table.
- Exact Redis use case.
- Scheduling or polling mechanism for Outbox Publisher.
- Final locking strategy.
- Exact callback authentication mechanism.

These items will be finalized through Architecture Decision Records and
database design.

---

## 18. Component Diagram Review Checklist

The Component design is accepted when:

- All main business modules are represented.
- Every module has a clear responsibility.
- Controller, application, domain and infrastructure responsibilities are
  separated.
- Cross-module repository access is prohibited.
- Product and Inventory ownership are separated.
- Cart does not modify inventory.
- Order creation does not deduct inventory.
- Payment coordinates the critical Oracle transaction.
- Outbox publishing is separated from payment commit.
- Kafka consumers are idempotent.
- Redis remains optional and non-authoritative.
- Security and transaction boundaries are clear.
- The design does not contradict Context, Container or requirement documents.