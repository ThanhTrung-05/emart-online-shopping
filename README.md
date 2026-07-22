# E-Mart Online Shopping

E-Mart Online Shopping is a training project built with Java, Spring Boot,
Oracle Database, Kafka and Redis.

## Project objective

Build an online shopping application that supports:

- Product management
- Inventory management
- User registration and authentication
- Shopping cart
- Order creation
- Simulated payment
- Safe inventory deduction
- Duplicate payment prevention
- Asynchronous event processing
- Performance and concurrency testing

## Architecture

The project follows a Modular Monolith architecture.

Main modules:

- auth
- user
- product
- inventory
- cart
- order
- payment
- common

## Technology stack

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- Oracle Database
- Flyway
- Apache Kafka
- Redis
- Maven
- JUnit 5
- Mockito
- Swagger/OpenAPI
- k6 or JMeter
- Docker
- Claude Code

## Current status

- [x] Development environment prepared
- [x] GitHub repository created
- [x] Initial folder structure created
- [ ] Business requirements documented
- [ ] C4 architecture designed
- [ ] Database designed
- [ ] Spring Boot project initialized
- [ ] Product module implemented
- [ ] Authentication implemented
- [ ] Cart implemented
- [ ] Order and payment implemented
- [ ] Kafka implemented
- [ ] Redis implemented
- [ ] Integration tests completed
- [ ] Load tests completed

## Important rules

- Do not create `/api/health`.
- Do not hard-code credentials, passwords or JWT secrets.
- All database schema changes require Flyway migrations.
- Use `BigDecimal` for monetary values.
- Use `LocalDate` or `LocalDateTime` for dates.
- Product code must be unique and immutable.
- Stock quantity must never be negative.
- Duplicate payment callbacks must be processed only once.
- A task is complete only after build and tests pass.

## Verification status

The Spring Boot application has not been initialized yet.

Chưa xác nhận chạy thành công trên môi trường người dùng.