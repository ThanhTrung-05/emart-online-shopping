# E-Mart Online Shopping — C4 Context Diagram

## 1. Purpose

This document describes the System Context of the E-Mart Online Shopping
application using the C4 model.

The Context diagram shows:

- The E-Mart system boundary.
- People who interact with the system.
- External systems that interact with E-Mart.
- The main responsibilities of each interaction.

The Context diagram does not describe internal technologies such as Spring
Boot, Oracle, Kafka or Redis. Those components are described in the C4
Container diagram.

---

## 2. System Overview

E-Mart Online Shopping is an online shopping training application.

The system allows customers to:

- Register and log in.
- View Food, Electric and Ceramic products.
- Manage a shopping cart.
- Create orders.
- Receive a payment reference and QR code.
- Complete a simulated payment.
- View their own orders.

The system allows administrators to:

- Create and update products.
- Manage product inventory.
- View product information and product evaluations.

The system also receives payment callbacks from a simulated payment gateway.

---

## 3. Actors and External Systems

### Customer

A registered user with the `CUSTOMER` role.

The Customer can:

- Log in.
- View products.
- Manage their own cart.
- Create orders.
- Retrieve a payment QR code.
- View their own orders.

### Administrator

An authenticated user with the `ADMIN` role.

The Administrator can:

- Create products.
- Update allowed product information.
- Manage inventory.
- View product and stock information.

### Simulated Payment Gateway

An external simulated system used during training and demonstration.

It sends payment callbacks containing:

- Payment reference.
- Transaction ID or idempotency key.
- Payment result.

The callback does not directly update the database. It calls the E-Mart
payment interface, and E-Mart applies its own transaction, stock and
idempotency rules.

---

## 4. C4 Context Diagram

```mermaid
C4Context
    title System Context Diagram — E-Mart Online Shopping

    Person(customer, "Customer", "Registers, logs in, views products, manages a cart, creates orders and views their own orders.")

    Person(admin, "Administrator", "Manages products and product inventory.")

    System(emart, "E-Mart Online Shopping", "Provides product, authentication, cart, order, payment and inventory-management capabilities.")

    System_Ext(paymentGateway, "Simulated Payment Gateway", "Sends simulated payment callbacks using a payment reference and unique transaction ID.")

    Rel(customer, emart, "Uses", "HTTPS / JSON")
    Rel(admin, emart, "Manages products and inventory through", "HTTPS / JSON")
    Rel(emart, paymentGateway, "Provides payment reference and QR payload to")
    Rel(paymentGateway, emart, "Sends payment callback to", "HTTPS / JSON")
```

---

## 5. Relationship Descriptions

### Customer → E-Mart

The Customer interacts with E-Mart through secured business APIs.

Main interactions include:

- Account registration.
- Authentication.
- Product browsing.
- Cart management.
- Order creation.
- Payment QR retrieval.
- Viewing owned orders.

Authenticated operations require a valid JWT.

### Administrator → E-Mart

The Administrator interacts with protected administration APIs.

Main interactions include:

- Product creation.
- Product updates.
- Inventory adjustments.

Administrative APIs require the `ADMIN` role.

### E-Mart → Simulated Payment Gateway

E-Mart generates a safe payment reference and QR payload.

The payload must not contain:

- Passwords.
- JWT tokens.
- JWT secrets.
- Database credentials.
- Sensitive customer information.

### Simulated Payment Gateway → E-Mart

The gateway sends a payment callback.

E-Mart is responsible for:

- Validating the callback.
- Detecting duplicate transactions.
- Locking and rechecking inventory.
- Preventing negative stock.
- Rolling back the whole transaction when any item lacks stock.
- Updating the payment and order.
- Recording an outbox event.

The external gateway is not trusted to enforce E-Mart inventory consistency.

---

## 6. System Boundary

The E-Mart system owns and controls:

- User accounts and roles.
- Product information.
- Product evaluations.
- Inventory quantities.
- Shopping carts.
- Orders and order-item snapshots.
- Payment references.
- Payment callback processing.
- Payment idempotency.
- Inventory consistency.
- Business-event creation.

The Simulated Payment Gateway does not own:

- E-Mart orders.
- E-Mart inventory.
- E-Mart transaction boundaries.
- E-Mart idempotency records.

---

## 7. Security and Trust Boundaries

### Public boundary

The following operations may be publicly accessible:

- Customer registration.
- Customer login.
- Product browsing, depending on final API design.

### Authenticated customer boundary

A Customer may access only:

- Their own cart.
- Their own orders.
- Their own payment information.

A Customer must not access another Customer's business data.

### Administrative boundary

Only an ADMIN may:

- Create products.
- Update products.
- Adjust inventory.

### External callback boundary

Payment callbacks are external input and must be treated as untrusted.

The system must validate:

- Payment reference.
- Transaction ID or idempotency key.
- Payment status.
- Order eligibility.
- Duplicate processing.
- Current stock availability.

---

## 8. Key Context-Level Guarantees

At the system-context level, E-Mart must guarantee:

- Product codes are unique and immutable.
- Stock never becomes negative.
- Cart operations do not deduct stock.
- Creating an unpaid order does not deduct stock.
- Successful payment deducts stock exactly once.
- Duplicate callbacks do not repeat business effects.
- One insufficient item rolls back the entire payment transaction.
- Customers access only their own carts and orders.
- Administrators alone manage products and inventory.
- Sensitive information is not stored in payment QR codes.

---

## 9. Components Not Shown at Context Level

The following internal components are intentionally not shown in this diagram:

- Spring Boot application.
- Oracle Database.
- Kafka.
- Redis.
- Outbox publisher.
- Kafka consumers.
- Application modules.

They will be shown in:

```text
docs/architecture/c4-container.md
docs/architecture/c4-component.md
```

---

## 10. Context Diagram Review Checklist

The Context design is accepted when:

- Customer is represented.
- Administrator is represented.
- E-Mart is represented as one software system.
- Simulated Payment Gateway is represented as an external system.
- Main relationships are documented.
- Security and ownership boundaries are clear.
- Internal containers are not incorrectly shown at Context level.
- The diagram does not contradict the business rules, use cases or acceptance
  criteria.