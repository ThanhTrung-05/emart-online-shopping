# E-Mart Online Shopping — Use Cases

## 1. Document Purpose

This document describes the main use cases of the E-Mart Online Shopping
application.

The use cases define:

- Actors
- Preconditions
- Triggers
- Main success flows
- Alternative and error flows
- Postconditions
- Important business rules

Detailed REST API contracts will be documented separately.

---

## 2. System Actors

| Actor | Description |
|---|---|
| Guest | An unauthenticated user |
| Customer | An authenticated user with the CUSTOMER role |
| Admin | An authenticated user with the ADMIN role |
| Simulated Payment Gateway | External actor that sends payment callbacks |
| Outbox Publisher | Internal process that publishes pending outbox events |
| Kafka Consumer | Internal or external component consuming Kafka events |

---

## 3. Use Case Overview

```mermaid
flowchart LR
    Guest[Guest]
    Customer[Customer]
    Admin[Admin]
    Gateway[Simulated Payment Gateway]
    Publisher[Outbox Publisher]
    Consumer[Kafka Consumer]

    Register((Register account))
    Login((Login))
    ViewProducts((View products))
    ManageProducts((Manage products))
    ManageInventory((Manage inventory))
    ManageCart((Manage cart))
    CreateOrder((Create order))
    ViewOrders((View own orders))
    GenerateQR((Generate payment QR))
    PaymentCallback((Process payment callback))
    PublishEvent((Publish outbox event))
    ConsumeEvent((Consume Kafka event))

    Guest --> Register
    Guest --> Login
    Guest --> ViewProducts

    Customer --> ViewProducts
    Customer --> ManageCart
    Customer --> CreateOrder
    Customer --> ViewOrders
    Customer --> GenerateQR

    Admin --> ManageProducts
    Admin --> ManageInventory
    Admin --> ViewProducts

    Gateway --> PaymentCallback
    Publisher --> PublishEvent
    Consumer --> ConsumeEvent
```

---

# 4. Authentication Use Cases

## UC-01 — Register Customer Account

### Primary actor

Guest.

### Goal

Create a new customer account.

### Preconditions

- The user is not authenticated.
- The username and email are not already registered.

### Trigger

The Guest submits registration information.

### Main flow

1. The Guest enters the required registration information.
2. The system validates the request.
3. The system checks whether the username already exists.
4. The system checks whether the email already exists.
5. The system hashes the password using BCrypt.
6. The system creates the user with the `CUSTOMER` role.
7. The system returns a successful registration response.

### Alternative flows

#### Username already exists

1. The system detects a duplicate username.
2. The account is not created.
3. The system returns a conflict error.

#### Email already exists

1. The system detects a duplicate email.
2. The account is not created.
3. The system returns a conflict error.

#### Invalid input

Examples:

- Blank username.
- Invalid email.
- Weak or blank password.

The system rejects the request with validation errors.

### Postconditions

- A new CUSTOMER account exists.
- The password is stored only as a BCrypt hash.
- No JWT secret or plain-text password is stored.

### Important rules

- Public registration cannot create an ADMIN account.
- Username and email uniqueness must be enforced in Java and Oracle.

---

## UC-02 — Login

### Primary actor

Guest.

### Goal

Authenticate and receive a JWT access token.

### Preconditions

- The account exists.
- The account credentials are valid.

### Trigger

The Guest submits login credentials.

### Main flow

1. The user submits username or email and password.
2. The system finds the account.
3. The system verifies the BCrypt password hash.
4. The system generates a JWT access token.
5. The system returns the token and basic account information.

### Alternative flows

#### Invalid credentials

1. The username, email or password is incorrect.
2. The system returns a generic authentication error.
3. The response does not reveal which field was incorrect.

### Postconditions

- No business data is modified.
- The client receives a JWT for authenticated requests.

### Important rules

- JWT secrets must not be hard-coded.
- Passwords and JWT secrets must not appear in logs.

---

# 5. Product and Inventory Use Cases

## UC-03 — View Products

### Primary actors

- Guest
- Customer
- Admin

### Goal

View available products and their calculated evaluation.

### Preconditions

None.

### Trigger

The actor requests a product list or product detail.

### Main flow

1. The actor requests product information.
2. The system loads product data.
3. The system calculates VAT according to product type.
4. The system calculates product evaluation.
5. The system returns product information.

### Product evaluation rules

#### Food

Returns `DIFFICULT_TO_SELL` when:

```text
stockQuantity > 0
AND expiryDate < currentDate
```

#### Electric

Returns `SELLABLE` when:

```text
stockQuantity < 3
```

#### Ceramic

Returns `SLOW_SELLING` when:

```text
stockQuantity > 50
AND stored for more than 10 days
```

Otherwise:

```text
NOT_EVALUATED
```

### Alternative flows

#### Product not found

The system returns a resource-not-found error.

### Postconditions

No business data is modified.

---

## UC-04 — Create Product

### Primary actor

Admin.

### Goal

Create a Food, Electric or Ceramic product.

### Preconditions

- The Admin is authenticated.
- The Admin has the `ADMIN` role.
- The product code does not exist.

### Trigger

The Admin submits product information.

### Main flow

1. The Admin selects a product type.
2. The Admin submits common and type-specific information.
3. The system validates common product fields.
4. The system validates type-specific fields.
5. The system checks product-code uniqueness.
6. The system creates the product.
7. Oracle verifies all constraints.
8. The system returns the created product.

### Alternative flows

#### Duplicate product code

1. The system detects an existing product code.
2. The product is not created.
3. The system returns `DUPLICATE_PRODUCT_CODE`.

#### Invalid Food product

Examples:

- Missing supplier.
- Expiry date before manufacture date.

The system rejects the request.

#### Invalid Electric product

Examples:

- Warranty months less than or equal to zero.
- Power less than or equal to zero.

The system rejects the request.

#### Invalid Ceramic product

Examples:

- Blank manufacturer.
- Future warehouse entry date.

The system rejects the request.

### Postconditions

- A valid product exists in Oracle.
- Its stock is greater than or equal to zero.
- Its unit price is greater than zero.

---

## UC-05 — Update Product

### Primary actor

Admin.

### Goal

Update allowed product information.

### Preconditions

- The Admin is authenticated.
- The product exists.

### Trigger

The Admin submits updated product information.

### Main flow

1. The system finds the product.
2. The system validates the updated fields.
3. The system preserves the original `productCode`.
4. The system updates allowed fields.
5. The system returns the updated product.

### Alternative flows

#### Attempt to change product code

1. The request contains a different product code.
2. The system rejects the request.
3. No product data is changed.

#### Product not found

The system returns a resource-not-found error.

#### Invalid updated data

The system rejects the request and preserves existing data.

### Postconditions

- Allowed product fields are updated.
- `productCode` remains unchanged.

---

## UC-06 — Update Inventory

### Primary actor

Admin.

### Goal

Increase or adjust product stock through an inventory operation.

### Preconditions

- The Admin is authenticated.
- The product exists.

### Trigger

The Admin submits an inventory adjustment.

### Main flow

1. The system finds the product or inventory record.
2. The system validates the requested quantity.
3. The system applies the inventory adjustment inside a transaction.
4. Oracle verifies that stock is not negative.
5. The system returns the updated stock quantity.

### Alternative flows

#### Adjustment would create negative stock

1. The system rejects the operation.
2. No inventory change is committed.
3. The system returns a validation or conflict error.

#### Product not found

The system returns a resource-not-found error.

### Postconditions

- Inventory is updated successfully; or
- No inventory data is changed.

### Important rules

- Stock must never become negative.
- Oracle must contain `CHECK (stock_quantity >= 0)`.

---

# 6. Shopping Cart Use Cases

## UC-07 — Manage Shopping Cart

### Primary actor

Customer.

### Goal

Add, update, remove and view items in the customer's cart.

### Preconditions

- The Customer is authenticated.
- The Customer has the `CUSTOMER` role.

### Add product main flow

1. The Customer selects a product and quantity.
2. The system validates that quantity is greater than zero.
3. The system verifies that the product exists.
4. The system finds the Customer's active cart.
5. If the product already exists in the cart, the system updates its quantity.
6. Otherwise, the system creates a new cart item.
7. The system returns the updated cart.

### Update quantity main flow

1. The Customer submits a new quantity.
2. The system verifies ownership of the cart.
3. The system validates that quantity is greater than zero.
4. The system updates the cart item.
5. The system returns the updated cart.

### Remove item main flow

1. The Customer selects a cart item.
2. The system verifies ownership.
3. The system removes the item.
4. The system returns the updated cart.

### View cart main flow

1. The system identifies the authenticated Customer.
2. The system loads the Customer's active cart.
3. The system calculates display totals.
4. The system returns the cart.

### Alternative flows

#### Quantity equal to or below zero

The request is rejected.

#### Product not found

The system returns a resource-not-found error.

#### Access to another customer's cart

The system returns a forbidden response.

### Postconditions

- The cart is updated as requested.
- Product inventory remains unchanged.

### Important rules

- Cart operations do not deduct stock.
- Cart items do not reserve stock.
- A product appears only once in one cart.
- Oracle should enforce `UNIQUE(cart_id, product_id)`.

---

# 7. Order Use Cases

## UC-08 — Create Order from Cart

### Primary actor

Customer.

### Goal

Create an unpaid order from the active cart.

### Preconditions

- The Customer is authenticated.
- The active cart contains at least one item.
- All products still exist.
- Stock is sufficient at the time of order creation.

### Trigger

The Customer submits a create-order request.

### Main flow

1. The system identifies the authenticated Customer.
2. The system loads the active cart.
3. The system verifies that the cart is not empty.
4. The system loads every referenced product.
5. The system checks current stock.
6. The system calculates subtotal, VAT and total amounts.
7. The system creates the order with status `PENDING_PAYMENT`.
8. For each item, the system stores snapshots of:
   - product code;
   - product name;
   - unit price;
   - VAT rate;
   - quantity;
   - subtotal;
   - VAT amount;
   - total amount.
9. The system generates a unique payment reference.
10. The system clears the ordered cart items.
11. The system commits order creation and cart clearing in one transaction.
12. The system returns the order information.

### Alternative flows

#### Empty cart

1. The system rejects the request.
2. No order is created.

#### Product no longer exists

1. The system rejects the request.
2. No order is created.
3. The cart remains unchanged.

#### Insufficient stock

1. The system rejects the request.
2. No order is created.
3. No stock is deducted.
4. The cart remains unchanged.

#### Failure while clearing cart

1. The order creation transaction is rolled back.
2. No order is persisted.
3. The cart remains unchanged.

### Postconditions

- An order with status `PENDING_PAYMENT` exists.
- Product information is stored as snapshots.
- Inventory is not deducted.
- Inventory is not reserved.

### Important rules

- Stock must be checked again during payment.
- Product changes must not alter historical order snapshots.

---

## UC-09 — View Own Orders

### Primary actor

Customer.

### Goal

View the Customer's order history and order details.

### Preconditions

The Customer is authenticated.

### Main flow

1. The system identifies the authenticated Customer.
2. The system loads only orders owned by that Customer.
3. The system returns order summaries or details.

### Alternative flows

#### Order not found

The system returns a resource-not-found error.

#### Customer requests another customer's order

The system returns a forbidden or resource-not-found response.

### Postconditions

No business data is modified.

---

## UC-10 — Generate or Retrieve Payment QR

### Primary actor

Customer.

### Goal

Obtain a QR code for an unpaid order.

### Preconditions

- The Customer owns the order.
- The order status is `PENDING_PAYMENT`.
- The order has a valid payment reference.

### Main flow

1. The Customer requests payment information.
2. The system verifies order ownership.
3. The system verifies that the order is payable.
4. The system creates or retrieves the QR code.
5. The QR payload contains only the safe payment reference or payment URL.
6. The system returns the QR code and payment reference.

### Alternative flows

#### Order already paid

The system rejects the request or returns the existing payment status.

#### Order belongs to another customer

The system returns a forbidden response.

#### Order cannot be paid

The system returns a conflict error.

### Postconditions

- No inventory is deducted.
- The payment reference remains unchanged.
- No sensitive information is exposed.

---

# 8. Payment and Inventory Use Cases

## UC-11 — Process Successful Payment Callback

### Primary actor

Simulated Payment Gateway.

### Goal

Process payment exactly once and safely deduct inventory.

### Preconditions

- The payment reference exists.
- The order status is `PENDING_PAYMENT`.
- The callback contains a unique transaction ID.
- The callback indicates successful payment.

### Trigger

The Simulated Payment Gateway sends a callback.

### Main flow

1. The system validates the callback.
2. The system finds the payment reference and order.
3. The system checks whether the transaction ID was previously processed.
4. The system locks required inventory rows in a consistent order.
5. The system rechecks stock for every order item.
6. The system verifies that all products have sufficient stock.
7. The system deducts stock for every order item.
8. The system stores the processed transaction ID.
9. The system marks the payment as successful.
10. The system marks the order as `PAID`.
11. The system creates an outbox event in Oracle.
12. The system commits all changes in one transaction.
13. The system returns a successful response.

### Postconditions

- The order is `PAID`.
- Inventory is deducted exactly once.
- The transaction ID is stored.
- An outbox event exists.
- Stock remains greater than or equal to zero.

### Important rules

- All database changes belong to one Oracle transaction.
- Kafka publishing is not required to complete inside the callback transaction.
- Oracle is the source of truth.

---

## UC-12 — Handle Duplicate Payment Callback

### Primary actor

Simulated Payment Gateway.

### Goal

Return a deterministic response without repeating business effects.

### Preconditions

- The transaction ID was already processed; or
- The order was already paid by the same transaction.

### Trigger

The same callback is sent again.

### Main flow

1. The system validates the callback.
2. The system detects the existing transaction ID.
3. The system does not deduct inventory.
4. The system does not update the order again.
5. The system does not create another successful business effect.
6. The system returns an already-processed response.

### Concurrent duplicate flow

1. Two identical callbacks arrive at approximately the same time.
2. Both attempt to process the same transaction ID.
3. Oracle's unique constraint allows only one transaction record.
4. One request completes the business operation.
5. The other request is treated as already processed.

### Postconditions

- Inventory is deducted at most once.
- The order remains in its previously completed state.
- No duplicate transaction record exists.

### Important rules

Oracle must enforce:

```sql
UNIQUE (transaction_id)
```

Redis may accelerate duplicate detection but cannot replace the Oracle
constraint.

---

## UC-13 — Handle Insufficient Stock During Payment

### Primary actor

Simulated Payment Gateway.

### Goal

Prevent partial deduction when one or more products have insufficient stock.

### Preconditions

- The order is `PENDING_PAYMENT`.
- At least one order item has insufficient stock at payment time.

### Trigger

A successful payment callback is received.

### Main flow

1. The system validates the callback.
2. The system locks inventory rows.
3. The system rechecks every order item.
4. The system detects insufficient stock.
5. The system stops payment processing.
6. The transaction is rolled back.
7. The system returns an insufficient-stock response.

### Example

```text
Product A:
Required quantity = 2
Current stock = 10

Product B:
Required quantity = 3
Current stock = 2
```

Expected result:

```text
Product A stock remains 10.
Product B stock remains 2.
Order does not become PAID.
No successful outbox event is created.
```

### Postconditions

- No inventory is deducted.
- The order does not become `PAID`.
- No partial database change is committed.
- Stock remains non-negative.

---

## UC-14 — Handle Concurrent Purchase of Final Stock

### Primary actors

Multiple simulated payment requests.

### Goal

Prevent overselling when multiple customers purchase the final available item.

### Preconditions

- Product stock is limited.
- Multiple unpaid orders reference the product.
- Multiple payment callbacks arrive concurrently.

### Example

```text
Current stock = 1

Order A requires 1.
Order B requires 1.
```

### Main flow

1. Callback A and Callback B arrive concurrently.
2. One transaction obtains the inventory lock first.
3. The first transaction rechecks stock and deducts the item.
4. The first transaction commits successfully.
5. The second transaction obtains the lock afterward.
6. The second transaction sees that stock is now zero.
7. The second transaction fails with insufficient stock.
8. No negative stock is created.

### Postconditions

- Only one payment succeeds.
- The final stock is zero.
- Stock never becomes negative.
- The unsuccessful order does not become `PAID`.

### Important rules

- Use Oracle transaction and row-level locking or an approved atomic-update
  strategy.
- Do not use `synchronized` as the primary solution.

---

# 9. Kafka and Outbox Use Cases

## UC-15 — Publish Pending Outbox Event

### Primary actor

Outbox Publisher.

### Goal

Publish committed business events from Oracle to Kafka.

### Preconditions

- A pending outbox record exists.
- The Oracle business transaction has committed.

### Trigger

The Outbox Publisher scans or receives a signal to process pending events.

### Main flow

1. The publisher reads a pending outbox record.
2. The publisher creates a Kafka message containing:
   - event ID;
   - event type;
   - aggregate reference;
   - event payload;
   - creation timestamp.
3. The publisher sends the event to Kafka.
4. Kafka acknowledges the message.
5. The publisher marks the outbox record as published.

### Alternative flows

#### Kafka unavailable

1. Publishing fails.
2. The outbox record remains pending.
3. The publisher retries later.
4. Order, payment and inventory data remain valid in Oracle.

#### Failure after Kafka publish but before status update

1. Kafka may receive the event.
2. The outbox record may remain pending.
3. The event may be published again.
4. Consumers must handle the duplicate safely.

### Postconditions

- The event is published; or
- The outbox record remains available for retry.

---

## UC-16 — Consume Kafka Event Idempotently

### Primary actor

Kafka Consumer.

### Goal

Process an asynchronous event without applying duplicate business effects.

### Preconditions

- A Kafka event is available.
- The event contains a unique event ID.

### Main flow

1. The consumer receives the event.
2. The consumer validates the event.
3. The consumer checks whether the event ID was already processed.
4. The consumer performs the asynchronous action.
5. The consumer records the processed event ID.
6. The consumer acknowledges the message.

### Alternative flows

#### Duplicate event

1. The consumer detects an existing event ID.
2. The consumer skips the duplicate business effect.
3. The message is acknowledged safely.

#### Temporary processing failure

1. The consumer does not mark the event as processed.
2. The configured retry policy is applied.

#### Poison message

1. All configured retries fail.
2. The message is sent to the Dead Letter Queue.
3. The error is logged without exposing sensitive information.

### Postconditions

- The business effect is applied at most once.
- Duplicate messages do not corrupt data.
- Failed messages are retried or moved to the DLQ.

---

# 10. Authorization Rules Across Use Cases

| Action | Guest | Customer | Admin |
|---|---:|---:|---:|
| Register | Yes | No | No |
| Login | Yes | Yes | Yes |
| View products | Yes | Yes | Yes |
| Create product | No | No | Yes |
| Update product | No | No | Yes |
| Manage inventory | No | No | Yes |
| Manage own cart | No | Yes | No |
| Create own order | No | Yes | No |
| View own order | No | Yes | No |
| View another customer's cart | No | No | No |
| View another customer's order | No | No | No |

Administrative reporting permissions will be defined later.

---

# 11. Cross-Cutting Business Guarantees

The system must guarantee:

- Product codes are unique and immutable.
- Stock never becomes negative.
- Adding products to a cart does not deduct inventory.
- Creating an unpaid order does not deduct inventory.
- Product name, price and VAT snapshots remain unchanged in historical orders.
- One insufficient item rolls back the entire payment operation.
- A duplicate payment callback is processed only once.
- Concurrent payment requests do not oversell inventory.
- Kafka duplicate messages do not create duplicate business effects.
- Redis is not the source of truth for inventory or payments.
- Oracle remains the source of truth for core business data.

---

# 12. Open Decisions

The following decisions will be finalized during architecture and API design:

1. Whether product deletion uses hard delete or soft delete.
2. Whether unpaid orders expire automatically.
3. Whether the cart is cleared immediately after order creation or after
   successful payment.
4. Exact payment-failure status when stock becomes insufficient.
5. Exact response returned for duplicate callbacks.
6. Final inventory strategy:
   - pessimistic locking; or
   - atomic conditional update.
7. Exact Kafka topic names.
8. Retry and DLQ configuration.
9. Exact Redis use case.
10. Monetary rounding mode and response scale.

### Current baseline assumption

Until changed by a documented decision:

- The cart is cleared after successful order creation.
- Order creation and cart clearing are one transaction.
- Inventory is not reserved.
- Inventory is deducted only during successful payment callback processing.
- Pessimistic locking is the preferred initial stock strategy.

---

# 13. Use Case Definition of Done

This use-case documentation is complete when:

- All primary actors are identified.
- Main business flows are documented.
- Error and alternative flows are documented.
- Ownership and authorization requirements are documented.
- Inventory deduction timing is clear.
- Rollback behavior is clear.
- Duplicate callback behavior is clear.
- Concurrency behavior is clear.
- Kafka retry and duplicate-message behavior is represented.
- Open decisions are explicitly identified.
- The document does not contradict `business-rules.md`.