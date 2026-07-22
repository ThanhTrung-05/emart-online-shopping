# E-Mart Online Shopping Project Instructions

## Project goal

Build an online shopping training project using Java, Spring Boot,
Oracle Database, Kafka and Redis.

## Architecture

- Use Modular Monolith.
- Do not create microservices unless explicitly requested.
- Do not recreate the project.
- Do not change the root package without permission.

Main modules:

- auth
- user
- product
- inventory
- cart
- order
- payment
- common

## Development rules

- Do not delete working code.
- Do not add `/api/health`.
- Do not hard-code credentials, passwords or JWT secrets.
- Use BigDecimal for monetary values.
- Use LocalDate or LocalDateTime for dates.
- Use Flyway for every database schema change.
- Use ddl-auto=validate outside isolated tests.
- Every important business rule must have tests.
- Do not declare success before running build and tests.
- Make the smallest change required for each task.

## Product rules

- productCode is required.
- productCode must be unique.
- productCode cannot be modified after creation.
- name is required.
- stockQuantity must be greater than or equal to zero.
- unitPrice must be greater than zero.
- Duplicate product codes must be checked in Java and Oracle.

## Food rules

- manufactureDate is required.
- expiryDate is required.
- supplier is required.
- expiryDate must be greater than or equal to manufactureDate.
- VAT is 5%.
- A product with stock greater than zero and an expired expiry date is
  classified as DIFFICULT_TO_SELL.

## Electric rules

- warrantyMonths must be greater than zero.
- powerKw must be greater than zero.
- VAT is 10%.
- A product with stock quantity less than three is classified as SELLABLE.

## Ceramic rules

- manufacturer is required.
- warehouseEntryDate is required.
- VAT is 10%.
- A product with stock greater than fifty and stored for more than ten days
  is classified as SLOW_SELLING.

## Order and payment rules

- Adding an item to the cart must not deduct stock.
- Inventory must be checked again when processing the order or payment.
- Order items must store product name, unit price and VAT snapshots.
- Payment QR codes must contain only a payment reference.
- Sensitive data must not be included in QR codes.
- A failure for one order item must roll back the entire transaction.
- Stock must never become negative.
- Duplicate callbacks must be processed only once.
- transactionId or idempotencyKey must have a UNIQUE constraint.

## Concurrency rules

- Do not use synchronized as the primary distributed concurrency solution.
- Use database transactions and locking.
- Explain the choice between optimistic and pessimistic locking.
- Add tests for concurrent purchase of the final product.
- Add tests proving inventory never becomes negative.

## Kafka rules

- Kafka processing must consider retries.
- Kafka processing must consider duplicate messages.
- Kafka processing must include a DLQ strategy where appropriate.
- Consumers must be idempotent.
- Do not assume Kafka provides exactly-once business processing automatically.

## Redis rules

Use Redis only for a clearly documented purpose:

- Cache
- Distributed lock
- Idempotency
- Rate limiting

Oracle remains the primary source of business data.

## Task execution procedure

For every task:

1. Read relevant files first.
2. Explain the current implementation.
3. Analyze business requirements.
4. Identify input, output and constraints.
5. Propose the smallest required change.
6. List expected files to modify.
7. Implement one objective only.
8. Add or update tests.
9. Run build and tests.
10. Report modified files.
11. Report exact commands and results.
12. Report remaining errors or unverified items.

Never claim success without command output.

When build or tests have not been run, report:

"Chưa xác nhận chạy thành công trên môi trường người dùng."