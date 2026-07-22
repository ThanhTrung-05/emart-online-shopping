# E-Mart Online Shopping — Acceptance Criteria

## 1. Document Purpose

This document defines the acceptance criteria for the E-Mart Online Shopping
application.

A feature is accepted only when:

- Its business behavior matches `business-rules.md`.
- Its flow matches `use-cases.md`.
- Required validation is implemented.
- Required database constraints are implemented.
- Important business logic has automated tests.
- Build and tests complete successfully.

---

# 2. Product Acceptance Criteria

## AC-PRODUCT-001 — Create a valid product

### Given

An authenticated ADMIN submits valid product information.

### When

The ADMIN creates a Food, Electric or Ceramic product.

### Then

- The product is stored successfully.
- The product receives a generated ID.
- The correct product type is stored.
- The stock quantity is greater than or equal to zero.
- The unit price is greater than zero.
- The response contains the created product.
- No unsupported product-type fields are accepted.

---

## AC-PRODUCT-002 — Product code is required

### Given

An authenticated ADMIN submits a product request.

### When

`productCode` is null, blank or contains only whitespace.

### Then

- The request is rejected.
- No product is stored.
- The response contains a validation error for `productCode`.

---

## AC-PRODUCT-003 — Product code is unique

### Given

A product with code `P001` already exists.

### When

An ADMIN attempts to create another product with code `P001`.

### Then

- The new product is not created.
- The application returns `DUPLICATE_PRODUCT_CODE`.
- Oracle contains only one product with code `P001`.
- A `UNIQUE` constraint protects `product_code`.

---

## AC-PRODUCT-004 — Product code is immutable

### Given

A product exists with code `P001`.

### When

An ADMIN attempts to update its product code to `P002`.

### Then

- The request is rejected.
- The product remains identified by `P001`.
- No database update changes the product code.

---

## AC-PRODUCT-005 — Product name is required

### Given

An ADMIN submits a product request.

### When

The product name is null, blank or contains only whitespace.

### Then

- The request is rejected.
- No invalid product is stored.
- The response identifies the invalid `name` field.

---

## AC-PRODUCT-006 — Stock cannot be negative

### Given

An ADMIN submits a product or inventory operation.

### When

The operation would produce a stock quantity below zero.

### Then

- The operation is rejected.
- No negative stock is committed.
- Oracle enforces `CHECK (stock_quantity >= 0)`.

---

## AC-PRODUCT-007 — Unit price must be positive

### Given

An ADMIN submits a product request.

### When

`unitPrice` is zero or negative.

### Then

- The request is rejected.
- No product is stored.
- Oracle enforces `CHECK (unit_price > 0)`.

---

## AC-PRODUCT-008 — Only ADMIN manages products

### Given

A Guest or CUSTOMER attempts to create or update a product.

### When

The protected product-management operation is requested.

### Then

- The request is rejected with an authorization error.
- No product data is modified.

---

# 3. Food Acceptance Criteria

## AC-FOOD-001 — Create valid Food

### Given

An ADMIN submits:

- a valid product code;
- a non-blank name;
- non-negative stock;
- positive unit price;
- manufacture date;
- expiry date on or after manufacture date;
- non-blank supplier.

### When

The Food product is created.

### Then

- The Food product is stored successfully.
- Its VAT rate is 5%.
- Its type is `FOOD`.

---

## AC-FOOD-002 — Reject invalid date range

### Given

A Food request has an expiry date before its manufacture date.

### When

The ADMIN submits the request.

### Then

- The request is rejected.
- No Food product is stored.
- The response explains that expiry date cannot precede manufacture date.

---

## AC-FOOD-003 — Accept equal manufacture and expiry dates

### Given

A Food product has:

```text
expiryDate = manufactureDate
```

### When

The product is validated.

### Then

- The date combination is accepted.

---

## AC-FOOD-004 — Expired Food with stock is difficult to sell

### Given

A Food product has:

```text
stockQuantity > 0
expiryDate < currentDate
```

### When

The product is retrieved.

### Then

Its evaluation is:

```text
DIFFICULT_TO_SELL
```

---

## AC-FOOD-005 — Expired Food without stock is not evaluated

### Given

A Food product has:

```text
stockQuantity = 0
expiryDate < currentDate
```

### When

The product is retrieved.

### Then

Its evaluation is:

```text
NOT_EVALUATED
```

---

## AC-FOOD-006 — Food VAT is 5%

### Given

A Food product is included in an order.

### When

The order item amounts are calculated.

### Then

- The VAT rate snapshot is `0.05`.
- VAT calculation uses `BigDecimal`.

---

# 4. Electric Acceptance Criteria

## AC-ELECTRIC-001 — Create valid Electric product

### Given

An ADMIN submits valid Electric product information.

### When

The product is created.

### Then

- The product type is `ELECTRIC`.
- Warranty months are greater than zero.
- Power in kW is greater than zero.
- VAT rate is 10%.

---

## AC-ELECTRIC-002 — Warranty must be positive

### Given

An Electric request has warranty months equal to zero or below zero.

### When

The ADMIN submits the request.

### Then

- The request is rejected.
- No Electric product is stored.

---

## AC-ELECTRIC-003 — Power must be positive

### Given

An Electric request has power equal to zero or below zero.

### When

The ADMIN submits the request.

### Then

- The request is rejected.
- No Electric product is stored.

---

## AC-ELECTRIC-004 — Low stock is sellable

### Given

An Electric product has stock quantity equal to `0`, `1` or `2`.

### When

The product evaluation is calculated.

### Then

Its evaluation is:

```text
SELLABLE
```

---

## AC-ELECTRIC-005 — Stock equal to three is not evaluated

### Given

An Electric product has:

```text
stockQuantity = 3
```

### When

The product evaluation is calculated.

### Then

Its evaluation is:

```text
NOT_EVALUATED
```

---

## AC-ELECTRIC-006 — Electric VAT is 10%

### Given

An Electric product is included in an order.

### When

The order item amounts are calculated.

### Then

The VAT rate snapshot is:

```text
0.10
```

---

# 5. Ceramic Acceptance Criteria

## AC-CERAMIC-001 — Create valid Ceramic product

### Given

An ADMIN submits valid Ceramic product information.

### When

The product is created.

### Then

- The product type is `CERAMIC`.
- Manufacturer is stored.
- Warehouse entry date is stored.
- VAT rate is 10%.

---

## AC-CERAMIC-002 — Manufacturer is required

### Given

A Ceramic request has a blank manufacturer.

### When

The ADMIN submits the request.

### Then

- The request is rejected.
- No Ceramic product is stored.

---

## AC-CERAMIC-003 — Warehouse entry date cannot be in the future

### Given

A Ceramic request has a warehouse entry date after the current date.

### When

The ADMIN submits the request.

### Then

- The request is rejected.
- No Ceramic product is stored.

---

## AC-CERAMIC-004 — Slow-selling condition

### Given

A Ceramic product has:

```text
stockQuantity > 50
storageDuration > 10 days
```

### When

The product evaluation is calculated.

### Then

Its evaluation is:

```text
SLOW_SELLING
```

---

## AC-CERAMIC-005 — Stock equal to fifty is not slow selling

### Given

A Ceramic product has:

```text
stockQuantity = 50
storageDuration > 10 days
```

### When

The evaluation is calculated.

### Then

Its evaluation is:

```text
NOT_EVALUATED
```

---

## AC-CERAMIC-006 — Exactly ten storage days is not slow selling

### Given

A Ceramic product has:

```text
stockQuantity > 50
storageDuration = 10 days
```

### When

The evaluation is calculated.

### Then

Its evaluation is:

```text
NOT_EVALUATED
```

---

# 6. Authentication Acceptance Criteria

## AC-AUTH-001 — Register a customer

### Given

A Guest submits valid and unique registration information.

### When

The registration request is processed.

### Then

- A user account is created.
- The assigned role is `CUSTOMER`.
- The password is stored as a BCrypt hash.
- The plain-text password is not persisted or logged.

---

## AC-AUTH-002 — Public registration cannot create ADMIN

### Given

A Guest includes `ADMIN` in the registration request.

### When

The request is processed.

### Then

- The user is not assigned the ADMIN role.
- The request is either rejected or the supplied role is ignored safely.
- Public registration creates only CUSTOMER accounts.

---

## AC-AUTH-003 — Username and email are unique

### Given

An account already exists with the submitted username or email.

### When

Another registration request uses the same value.

### Then

- The new account is not created.
- A conflict response is returned.
- Oracle uniqueness constraints prevent duplicate records.

---

## AC-AUTH-004 — Successful login returns JWT

### Given

A registered user submits valid credentials.

### When

The login request is processed.

### Then

- Authentication succeeds.
- A JWT access token is returned.
- The password is not returned.
- The JWT secret is not returned.

---

## AC-AUTH-005 — Invalid login is generic

### Given

A user submits an invalid username, email or password.

### When

Login is attempted.

### Then

- Authentication fails.
- The response does not reveal which credential was incorrect.
- No token is issued.

---

# 7. Shopping Cart Acceptance Criteria

## AC-CART-001 — Add product to cart

### Given

An authenticated CUSTOMER selects an existing product and a positive quantity.

### When

The product is added to the customer's cart.

### Then

- A cart item is created or updated.
- The returned cart contains the selected product.
- Product stock remains unchanged.

---

## AC-CART-002 — Add the same product twice

### Given

A product already exists in the customer's cart.

### When

The CUSTOMER adds the same product again.

### Then

- No duplicate cart row is created.
- The existing cart-item quantity is updated.
- Oracle enforces `UNIQUE (cart_id, product_id)`.

---

## AC-CART-003 — Cart quantity must be positive

### Given

A CUSTOMER submits a quantity equal to zero or below zero.

### When

A cart operation is processed.

### Then

- The request is rejected.
- The cart remains unchanged.

---

## AC-CART-004 — Cart does not reserve or deduct stock

### Given

A product has a known stock quantity.

### When

The product is added to or updated in a cart.

### Then

- The product stock quantity remains unchanged.
- No inventory reservation is created in phase 1.

---

## AC-CART-005 — Customer cannot access another cart

### Given

Customer A attempts to view or modify Customer B's cart.

### When

The request is processed.

### Then

- Access is denied.
- Customer B's cart remains unchanged.

---

# 8. Order Acceptance Criteria

## AC-ORDER-001 — Create order from valid cart

### Given

An authenticated CUSTOMER has a non-empty cart with valid products.

### When

The CUSTOMER creates an order.

### Then

- An order is created with status `PENDING_PAYMENT`.
- At least one order item is created.
- A unique payment reference is generated.
- Order creation and cart clearing occur in one transaction.
- Inventory is not deducted.
- Inventory is not reserved.

---

## AC-ORDER-002 — Reject empty cart

### Given

The customer's active cart is empty.

### When

The CUSTOMER attempts to create an order.

### Then

- No order is created.
- A validation or conflict response is returned.

---

## AC-ORDER-003 — Store immutable order snapshots

### Given

A product has a code, name, price and VAT rate.

### When

An order is created.

### Then

The order item stores snapshots of:

- product code;
- product name;
- unit price;
- VAT rate;
- quantity;
- subtotal;
- VAT amount;
- total amount.

When the product is changed later:

- Existing order-item snapshots remain unchanged.

---

## AC-ORDER-004 — Creating an order does not deduct stock

### Given

A product has stock quantity `10`.

### When

A CUSTOMER creates an unpaid order requiring quantity `2`.

### Then

- The order is created as `PENDING_PAYMENT`.
- Product stock remains `10`.

---

## AC-ORDER-005 — Roll back if cart clearing fails

### Given

The order creation operation encounters an error while clearing the cart.

### When

The transaction fails.

### Then

- The order is not committed.
- The cart remains unchanged.
- No partial order data is stored.

---

## AC-ORDER-006 — Customer views only own orders

### Given

Customer A attempts to retrieve Customer B's order.

### When

The request is processed.

### Then

- Access is denied or the resource is reported as not found.
- Customer B's order data is not exposed.

---

# 9. Payment QR Acceptance Criteria

## AC-QR-001 — Generate QR for payable order

### Given

A CUSTOMER owns an order with status `PENDING_PAYMENT`.

### When

The CUSTOMER requests payment information.

### Then

- A QR code is returned.
- The payment reference is returned.
- The QR payload contains only a safe reference or payment URL.

---

## AC-QR-002 — QR does not expose sensitive data

### Given

A payment QR code is generated.

### When

Its payload is inspected.

### Then

It does not contain:

- password;
- JWT access token;
- JWT secret;
- database credentials;
- Kafka credentials;
- Redis credentials;
- sensitive customer data.

---

# 10. Payment and Inventory Acceptance Criteria

## AC-PAYMENT-001 — Successful callback deducts stock once

### Given

- An order is `PENDING_PAYMENT`.
- All items have sufficient stock.
- A callback contains a new transaction ID.
- The callback indicates successful payment.

### When

The callback is processed.

### Then

- All inventory quantities are deducted correctly.
- The payment is marked successful.
- The order becomes `PAID`.
- The transaction ID is stored.
- One successful outbox event is created.
- All changes commit in one Oracle transaction.

---

## AC-PAYMENT-002 — Duplicate callback is idempotent

### Given

A transaction ID has already been processed successfully.

### When

The same callback is received again.

### Then

- Inventory is not deducted again.
- The order is not updated again.
- No duplicate successful business effect is created.
- A deterministic already-processed response is returned.

---

## AC-PAYMENT-003 — Concurrent duplicate callbacks

### Given

Two callbacks with the same transaction ID arrive concurrently.

### When

Both requests attempt payment processing.

### Then

- Only one transaction is processed successfully.
- Oracle contains only one processed transaction record.
- Inventory is deducted at most once.
- The second request is handled as already processed.

Mandatory protection:

```sql
UNIQUE (transaction_id)
```

---

## AC-PAYMENT-004 — One insufficient item rolls back everything

### Given

An order contains:

```text
Product A:
required = 2
stock = 10

Product B:
required = 3
stock = 2
```

### When

A successful payment callback is processed.

### Then

- Payment processing fails.
- Product A stock remains `10`.
- Product B stock remains `2`.
- The order does not become `PAID`.
- No successful outbox event is committed.
- No partial inventory deduction occurs.

---

## AC-PAYMENT-005 — Stock never becomes negative

### Given

Any payment or inventory operation.

### When

The operation attempts to deduct more than the available stock.

### Then

- The operation fails.
- The transaction rolls back.
- Final stock remains greater than or equal to zero.
- Oracle's stock check constraint remains satisfied.

---

## AC-PAYMENT-006 — Concurrent purchase of final item

### Given

```text
Current stock = 1
Order A requires 1
Order B requires 1
```

### When

Payment callbacks for both orders run concurrently.

### Then

- Exactly one payment succeeds.
- Exactly one order becomes `PAID`.
- The other payment fails because stock is insufficient.
- Final stock is `0`.
- Stock never becomes negative.

---

## AC-PAYMENT-007 — Inventory rows are locked consistently

### Given

A payment contains multiple order items.

### When

The application locks inventory rows.

### Then

- Rows are locked in a consistent order, such as ascending product ID.
- Stock is checked after the lock is obtained.
- The implementation reduces avoidable deadlock risk.

---

# 11. Kafka and Outbox Acceptance Criteria

## AC-OUTBOX-001 — Business event is stored in Oracle transaction

### Given

A payment completes successfully.

### When

Order, payment and inventory changes are committed.

### Then

- An outbox record is created in the same Oracle transaction.
- The outbox record has a unique event ID.
- A failure before commit rolls back both business changes and the outbox
  record.

---

## AC-OUTBOX-002 — Kafka failure does not corrupt business data

### Given

A committed pending outbox event exists.

### When

Kafka publishing fails temporarily.

### Then

- Order, payment and inventory remain valid in Oracle.
- The outbox event remains pending.
- The publisher retries later.

---

## AC-OUTBOX-003 — Duplicate event publication is safe

### Given

Kafka receives the same event more than once.

### When

The consumer processes the duplicate event.

### Then

- The business effect is applied at most once.
- The duplicate is detected through its event ID.
- No duplicate downstream record is created.

---

## AC-KAFKA-001 — Temporary consumer failure is retried

### Given

A consumer encounters a temporary processing error.

### When

The event is consumed.

### Then

- The configured retry strategy is applied.
- The event is not recorded as successfully processed before processing
  succeeds.

---

## AC-KAFKA-002 — Poison message reaches DLQ

### Given

A Kafka message repeatedly fails processing.

### When

The retry limit is exhausted.

### Then

- The message is sent to the configured Dead Letter Queue.
- The failure is logged.
- Sensitive data is not exposed in logs.

---

# 12. Redis Acceptance Criteria

## AC-REDIS-001 — Redis has a documented purpose

### Given

Redis is introduced into a feature.

### When

The implementation is reviewed.

### Then

- The Redis use case is documented.
- The use case is cache, rate limiting, idempotency support or an approved
  distributed-lock scenario.
- Redis is not introduced without a concrete reason.

---

## AC-REDIS-002 — Oracle remains source of truth

### Given

Redis is unavailable or contains stale data.

### When

A critical payment or inventory operation is processed.

### Then

- Oracle remains authoritative.
- Redis failure does not cause negative or duplicated stock.
- Payment idempotency remains protected by an Oracle unique constraint.

---

# 13. Oracle and Migration Acceptance Criteria

## AC-DB-001 — Every schema change uses Flyway

### Given

A database schema modification is required.

### When

The modification is implemented.

### Then

- A new Flyway migration exists.
- Hibernate is not used to update the shared schema.
- Previously applied migrations are not rewritten.

---

## AC-DB-002 — Required database constraints exist

The Oracle schema must contain appropriate:

- primary keys;
- foreign keys;
- unique constraints;
- check constraints;
- not-null constraints;
- indexes.

Mandatory examples include:

```text
UNIQUE(product_code)
UNIQUE(transaction_id)
CHECK(stock_quantity >= 0)
CHECK(unit_price > 0)
CHECK(quantity > 0)
```

---

## AC-DB-003 — Hibernate validates schema

### Given

The application starts outside isolated tests.

### When

JPA initializes.

### Then

The configuration uses:

```properties
spring.jpa.hibernate.ddl-auto=validate
```

The application must fail clearly when entity mappings do not match the
database schema.

---

# 14. Security Acceptance Criteria

## AC-SECURITY-001 — No hard-coded secrets

The Git repository must not contain real:

- database passwords;
- JWT secrets;
- Kafka credentials;
- Redis credentials;
- production access tokens.

Secrets must be provided through environment variables or secure
configuration.

---

## AC-SECURITY-002 — Consistent authorization

### Given

A user without the required role calls a protected API.

### When

The request is processed.

### Then

- Access is denied.
- No protected business data is modified.
- No sensitive data is returned.

---

## AC-SECURITY-003 — Error responses are safe

API responses must not expose:

- Java stack traces;
- SQL statements;
- database credentials;
- internal security configuration;
- BCrypt hashes;
- JWT secrets.

---

# 15. API Documentation Acceptance Criteria

Every implemented API must document:

- endpoint;
- HTTP method;
- required role;
- request DTO;
- response DTO;
- validation rules;
- success status;
- error statuses;
- request example;
- response example.

The application must not create:

```text
/api/health
```

System status must be verified through business APIs, tests, logs and database
checks.

---

# 16. Automated Test Acceptance Criteria

The completed implementation must include tests for:

- valid product creation;
- duplicate product code;
- immutable product code;
- invalid product fields;
- Food date validation and evaluation;
- Electric warranty, power and evaluation;
- Ceramic manufacturer, date and evaluation;
- VAT calculations;
- customer registration and login;
- role-based authorization;
- cart operations;
- cart operations not deducting stock;
- order snapshot preservation;
- order creation not deducting stock;
- duplicate payment callback;
- concurrent duplicate callbacks;
- rollback when one item lacks stock;
- concurrent purchase of final stock;
- stock never becoming negative;
- outbox creation;
- duplicate Kafka event;
- retry behavior;
- DLQ behavior.

---

# 17. Global Definition of Done

A feature is accepted only when:

- Business rules are implemented correctly.
- Input and authorization validation are present.
- Required Flyway migrations are present.
- Required Oracle constraints are present.
- Unit tests are present.
- Integration tests are present where applicable.
- Concurrency tests are present where applicable.
- Build succeeds.
- Automated tests succeed.
- API examples are documented.
- Changed files are reported.
- Commands executed are reported.
- Test results are reported.
- Remaining issues are reported.
- Documentation is updated.

No developer or coding agent may declare a task complete without build and test
evidence.

When execution evidence is unavailable, the report must state:

```text
Chưa xác nhận chạy thành công trên môi trường người dùng.
```