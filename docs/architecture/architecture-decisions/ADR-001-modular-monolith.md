# ADR-001 — Use Modular Monolith Architecture

## Status

Accepted

## Date

2026-07-22

## Context

E-Mart Online Shopping is a training project implemented with:

- Java 21
- Spring Boot
- Oracle Database
- Apache Kafka
- Redis

The system includes the following business capabilities:

- Authentication
- User management
- Product management
- Inventory management
- Shopping cart
- Order management
- Payment processing

The project must demonstrate:

- Correct transaction management.
- Inventory consistency.
- Prevention of negative stock.
- Payment idempotency.
- Handling of Race Conditions.
- Kafka retry, duplicate message and DLQ behavior.
- Redis use for a clearly justified purpose.

The project is currently developed and operated by a small team or an
individual learner.

The business boundaries and scaling characteristics have not yet demonstrated
a need for independently deployable services.

## Decision

E-Mart will use a Modular Monolith architecture.

The system will be deployed as one Spring Boot application.

The application will be organized into the following business modules:

```text
auth
user
product
inventory
cart
order
payment
common
```

All modules run in the same application process.

Oracle remains the primary source of truth for core business data.

Kafka and Redis are infrastructure dependencies, not independent E-Mart
microservices.

## Module boundaries

Each business module must have a clear responsibility.

Recommended internal structure:

```text
module/
├── api/
├── application/
├── domain/
└── infrastructure/
```

General dependency direction:

```text
Controller
    → Application Service
    → Domain Logic
    → Repository or Infrastructure Port
```

Cross-module communication must use public application services or explicitly
defined interfaces.

A module must not directly access another module's repository.

Examples of prohibited dependencies:

```text
cart → inventory repository
product → payment repository
common → business modules
controller → repository
```

## Considered alternatives

### Alternative 1 — Microservices

Each business capability could be deployed as an independent service, for
example:

```text
Auth Service
Product Service
Inventory Service
Cart Service
Order Service
Payment Service
```

This option was not selected because it would introduce:

- Distributed transactions.
- More complex deployment.
- Network failure handling.
- Service discovery.
- Distributed tracing.
- More complex authentication between services.
- Eventual-consistency problems.
- Additional infrastructure and operational cost.
- More difficult local development and testing.

The project currently has no demonstrated requirement for independent scaling
or deployment of these services.

### Alternative 2 — Unstructured monolith

All controllers, services, entities and repositories could be placed in shared
technical packages such as:

```text
controller
service
repository
entity
```

This option was not selected because:

- Business ownership becomes unclear.
- Dependencies between features become difficult to control.
- Modules become tightly coupled.
- Future extraction into separate services becomes more difficult.
- Developers may directly access unrelated repositories.

### Alternative 3 — Modular Monolith

One Spring Boot application is divided by business capability.

This option provides:

- Simple deployment.
- One local development environment.
- Reliable Oracle transactions.
- Easier integration testing.
- Clear business boundaries.
- Lower operational complexity.
- A possible future path to Microservices when justified.

This option was selected.

## Consequences

### Positive consequences

- Order, payment and inventory updates can participate in one Oracle
  transaction.
- Rollback behavior is easier to guarantee.
- Pessimistic row locking can be applied consistently.
- Local development is simpler.
- Build and deployment remain straightforward.
- End-to-end testing is easier.
- Kafka and Redis can be introduced only where justified.
- Business boundaries can still be maintained through module rules.

### Negative consequences

- All modules are deployed together.
- One module cannot be scaled independently.
- Poorly controlled dependencies could turn the application into a tightly
  coupled monolith.
- A failure affecting the application process may affect all modules.
- Developers must actively enforce module boundaries.

## Boundary enforcement

The following rules apply:

- Organize Java packages by business module.
- Keep JPA entities internal to their owning module.
- Do not expose JPA entities directly through REST APIs.
- Do not access another module's repository directly.
- Use application services or module interfaces for cross-module
  communication.
- Keep the `common` module small.
- Do not place business-specific logic in `common`.
- Controllers must not contain business or transaction logic.
- Transaction boundaries belong to application services.
- Important module dependency rules must be reviewed and tested where
  practical.

Possible future enforcement mechanisms include:

- ArchUnit tests.
- Spring Modulith verification.
- Code-review rules.
- Claude Code project rules.

Adding Spring Modulith is optional and requires a separate decision.

## Conditions for reconsidering this decision

Microservices may be reconsidered only when there is clear evidence such as:

- One module requires independent scaling.
- One module requires a separate deployment lifecycle.
- Different teams independently own separate modules.
- A module requires a different technology stack.
- Deployment frequency differs significantly between modules.
- Regulatory or security isolation requires separate processes.
- The operational team can support distributed-system complexity.

Microservices must not be introduced only because they are popular.

Any future extraction must have a separate ADR.

## Relationship to other decisions

This decision supports:

- Oracle transaction management.
- Inventory consistency.
- Payment callback idempotency.
- Transactional Outbox.
- Kafka asynchronous processing.
- Redis as optional technical infrastructure.

Related future ADRs:

```text
ADR-002 — Inventory Concurrency Strategy
ADR-003 — Transactional Outbox
ADR-004 — Redis Usage
ADR-005 — Product Persistence Strategy
```

## Acceptance criteria

This decision is correctly applied when:

- The project produces one deployable Spring Boot application.
- Source code is organized by business module.
- The eight primary modules are represented.
- No unnecessary Microservices are created.
- Modules do not directly access another module's repository.
- Transaction boundaries remain inside the coordinating application service.
- Oracle can execute critical business updates in one transaction.
- C4 Context, Container and Component diagrams remain consistent with this
  decision.