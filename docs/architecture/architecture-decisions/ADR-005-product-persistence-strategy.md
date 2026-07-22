# ADR-005 — Product Persistence Strategy

## Status

Accepted

## Date

2026-07-22

## Context

E-Mart manages three product types:

- Food
- Electric
- Ceramic

All product types share common information:

- Product ID
- Product code
- Product name
- Product type
- Unit price
- Creation timestamp
- Update timestamp

Each product type also has different attributes.

Food:

- Manufacture date
- Expiry date
- Supplier

Electric:

- Warranty months
- Power in kW

Ceramic:

- Manufacturer
- Warehouse entry date

Inventory quantity is a common business concept, but it belongs to the
Inventory module rather than the Product module.

The database design must:

- Be normalized.
- Avoid unnecessary nullable columns.
- Enforce product-code uniqueness.
- Support product-specific constraints.
- Allow the Inventory module to manage stock independently.
- Work with Oracle and Spring Data JPA.
- Be managed through Flyway migrations.
- Support future extension with additional product types.

---

## Decision

E-Mart will use a normalized Joined Table persistence strategy.

The main tables are:

```text
PRODUCT
FOOD_PRODUCT
ELECTRIC_PRODUCT
CERAMIC_PRODUCT
INVENTORY
```

`PRODUCT` stores fields shared by all product types.

Each subtype table stores only the fields belonging to that product type.

`INVENTORY` stores stock quantity separately from product descriptive data.

Conceptual structure:

```text
PRODUCT
├── FOOD_PRODUCT
├── ELECTRIC_PRODUCT
└── CERAMIC_PRODUCT

PRODUCT
└── INVENTORY
```

---

## Product table

The `PRODUCT` table owns common product information.

Expected fields:

| Column | Purpose |
|---|---|
| id | Product primary key |
| product_code | Unique immutable business code |
| name | Product name |
| product_type | FOOD, ELECTRIC or CERAMIC |
| unit_price | Product price before VAT |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Conceptual Oracle definition:

```sql
CREATE TABLE product (
    id NUMBER(19, 0) NOT NULL,
    product_code VARCHAR2(50 CHAR) NOT NULL,
    name VARCHAR2(255 CHAR) NOT NULL,
    product_type VARCHAR2(20 CHAR) NOT NULL,
    unit_price NUMBER(19, 2) NOT NULL,
    created_at TIMESTAMP(6) NOT NULL,
    updated_at TIMESTAMP(6) NOT NULL,

    CONSTRAINT pk_product PRIMARY KEY (id),
    CONSTRAINT uk_product_code UNIQUE (product_code),
    CONSTRAINT ck_product_type
        CHECK (product_type IN ('FOOD', 'ELECTRIC', 'CERAMIC')),
    CONSTRAINT ck_product_unit_price
        CHECK (unit_price > 0)
);
```

Rules:

- `product_code` is unique.
- `product_code` is immutable after creation.
- `name` is required.
- `unit_price` must be greater than zero.
- `product_type` must contain a supported value.
- Money uses `NUMBER` with explicit precision and scale.

---

## Food product table

The `FOOD_PRODUCT` table owns Food-specific information.

Expected fields:

| Column | Purpose |
|---|---|
| product_id | PK and FK to PRODUCT |
| manufacture_date | Manufacturing date |
| expiry_date | Expiry date |
| supplier | Supplier name |

Conceptual Oracle definition:

```sql
CREATE TABLE food_product (
    product_id NUMBER(19, 0) NOT NULL,
    manufacture_date DATE NOT NULL,
    expiry_date DATE NOT NULL,
    supplier VARCHAR2(255 CHAR) NOT NULL,

    CONSTRAINT pk_food_product PRIMARY KEY (product_id),
    CONSTRAINT fk_food_product_product
        FOREIGN KEY (product_id)
        REFERENCES product (id),
    CONSTRAINT ck_food_product_dates
        CHECK (expiry_date >= manufacture_date)
);
```

Rules:

- One Food detail row belongs to one Product.
- Expiry date must be on or after manufacture date.
- Supplier must not be blank at the Java-validation level.
- VAT is calculated by the application as 5%.
- Product evaluation is calculated dynamically.

---

## Electric product table

The `ELECTRIC_PRODUCT` table owns Electric-specific information.

Expected fields:

| Column | Purpose |
|---|---|
| product_id | PK and FK to PRODUCT |
| warranty_months | Warranty duration |
| power_kw | Electrical power |

Conceptual Oracle definition:

```sql
CREATE TABLE electric_product (
    product_id NUMBER(19, 0) NOT NULL,
    warranty_months NUMBER(10, 0) NOT NULL,
    power_kw NUMBER(19, 3) NOT NULL,

    CONSTRAINT pk_electric_product PRIMARY KEY (product_id),
    CONSTRAINT fk_electric_product_product
        FOREIGN KEY (product_id)
        REFERENCES product (id),
    CONSTRAINT ck_electric_warranty
        CHECK (warranty_months > 0),
    CONSTRAINT ck_electric_power
        CHECK (power_kw > 0)
);
```

Rules:

- Warranty months must be greater than zero.
- Power must be greater than zero.
- VAT is calculated by the application as 10%.
- Product evaluation is calculated dynamically.

---

## Ceramic product table

The `CERAMIC_PRODUCT` table owns Ceramic-specific information.

Expected fields:

| Column | Purpose |
|---|---|
| product_id | PK and FK to PRODUCT |
| manufacturer | Manufacturer name |
| warehouse_entry_date | Date received into warehouse |

Conceptual Oracle definition:

```sql
CREATE TABLE ceramic_product (
    product_id NUMBER(19, 0) NOT NULL,
    manufacturer VARCHAR2(255 CHAR) NOT NULL,
    warehouse_entry_date DATE NOT NULL,

    CONSTRAINT pk_ceramic_product PRIMARY KEY (product_id),
    CONSTRAINT fk_ceramic_product_product
        FOREIGN KEY (product_id)
        REFERENCES product (id)
);
```

Rules:

- Manufacturer must not be blank.
- Warehouse entry date is required.
- A future warehouse entry date is rejected by application validation.
- VAT is calculated by the application as 10%.
- Product evaluation is calculated dynamically.

The current date must not be embedded permanently into a database CHECK
constraint because the result changes over time.

---

## Inventory table

Inventory is stored separately from product descriptive information.

Expected fields:

| Column | Purpose |
|---|---|
| product_id | PK and FK to PRODUCT |
| stock_quantity | Current available quantity |
| version | Optional optimistic-lock version |
| updated_at | Last inventory update timestamp |

Conceptual Oracle definition:

```sql
CREATE TABLE inventory (
    product_id NUMBER(19, 0) NOT NULL,
    stock_quantity NUMBER(10, 0) NOT NULL,
    version NUMBER(19, 0) DEFAULT 0 NOT NULL,
    updated_at TIMESTAMP(6) NOT NULL,

    CONSTRAINT pk_inventory PRIMARY KEY (product_id),
    CONSTRAINT fk_inventory_product
        FOREIGN KEY (product_id)
        REFERENCES product (id),
    CONSTRAINT ck_inventory_stock
        CHECK (stock_quantity >= 0)
);
```

Rules:

- Every active product has one inventory record.
- Stock quantity must never be negative.
- Inventory changes are owned by the Inventory module.
- Payment processing locks the required inventory rows.
- Product APIs may return stock quantity by combining Product and Inventory
  data.
- Cached stock is never authoritative for payment processing.

The `version` column may support optimistic locking for non-critical inventory
operations, but payment-time deduction follows ADR-002 and uses pessimistic
locking.

---

## Database relationships

Relationships:

```text
PRODUCT 1 ─── 0..1 FOOD_PRODUCT
PRODUCT 1 ─── 0..1 ELECTRIC_PRODUCT
PRODUCT 1 ─── 0..1 CERAMIC_PRODUCT
PRODUCT 1 ─── 1 INVENTORY
```

For a valid product:

- A FOOD product has exactly one FOOD_PRODUCT row.
- An ELECTRIC product has exactly one ELECTRIC_PRODUCT row.
- A CERAMIC product has exactly one CERAMIC_PRODUCT row.
- A product must not have detail rows for multiple product types.

Oracle primary keys and foreign keys guarantee one-to-one table relationships.

Matching `product_type` with the correct subtype row will initially be enforced
through:

- Application transaction logic.
- Domain validation.
- Integration tests.
- Controlled Flyway migration scripts.

A cross-table CHECK constraint cannot directly enforce this rule in Oracle.

A database trigger will not be introduced initially because it would duplicate
business logic and increase complexity.

---

## JPA mapping strategy

The Product module may use JPA joined inheritance:

```java
@Entity
@Table(name = "product")
@Inheritance(strategy = InheritanceType.JOINED)
@DiscriminatorColumn(name = "product_type")
public abstract class ProductEntity {
    // common fields
}
```

Subclasses:

```java
@Entity
@Table(name = "food_product")
public class FoodProductEntity extends ProductEntity {
    // Food-specific fields
}
```

```java
@Entity
@Table(name = "electric_product")
public class ElectricProductEntity extends ProductEntity {
    // Electric-specific fields
}
```

```java
@Entity
@Table(name = "ceramic_product")
public class CeramicProductEntity extends ProductEntity {
    // Ceramic-specific fields
}
```

The exact annotations will be verified against the Flyway schema before
implementation.

Hibernate must validate the schema instead of creating it:

```properties
spring.jpa.hibernate.ddl-auto=validate
```

The application must not depend on Hibernate-generated DDL.

---

## Module ownership

Product module owns:

```text
PRODUCT
FOOD_PRODUCT
ELECTRIC_PRODUCT
CERAMIC_PRODUCT
```

Inventory module owns:

```text
INVENTORY
```

Rules:

- Product module must not directly perform payment stock deductions.
- Cart module must not update inventory.
- Order module may request availability through an Inventory public service.
- Payment module coordinates Inventory deduction through an Inventory public
  service.
- Modules must not directly access another module's repository.

---

## Product creation transaction

Creating a product requires one transaction.

Example Food creation:

```text
Validate request
→ verify productCode uniqueness
→ insert PRODUCT
→ insert FOOD_PRODUCT
→ insert INVENTORY
→ commit
```

If any insert fails:

```text
Rollback PRODUCT
Rollback FOOD_PRODUCT
Rollback INVENTORY
```

A product must not be left without its required subtype or inventory row.

---

## Product update behavior

Allowed common updates may include:

- Name.
- Unit price.
- Type-specific descriptive fields.

Product code cannot be changed.

Changing a product from one type to another is not supported initially.

Example prohibited operation:

```text
FOOD → ELECTRIC
```

Reason:

- It requires deleting one subtype row.
- It requires creating another subtype row.
- Historical meaning becomes unclear.
- Existing orders may refer to the original product type.

A new product should be created when a fundamentally different product type is
required.

---

## Product deletion

Physical deletion behavior remains undecided.

Before implementation, the project must decide between:

- Hard deletion.
- Soft deletion or product deactivation.

Hard deletion may be blocked when the product is referenced by:

- Cart items.
- Order items.
- Inventory records.
- Payment or audit history.

The initial recommended direction is product deactivation rather than deleting
historical product information.

This requires a separate decision before delete APIs are implemented.

---

## Product evaluation persistence

Product evaluation will not initially be stored as a database column.

Evaluation is calculated dynamically:

### Food

```text
stockQuantity > 0
AND expiryDate < currentDate
→ DIFFICULT_TO_SELL
```

### Electric

```text
stockQuantity < 3
→ SELLABLE
```

### Ceramic

```text
stockQuantity > 50
AND currentDate > warehouseEntryDate.plusDays(10)
→ SLOW_SELLING
```

Otherwise:

```text
NOT_EVALUATED
```

Reasons evaluation is not stored:

- Food and Ceramic evaluation changes with the date.
- Stored values could become stale.
- Evaluation can be derived from existing data.
- Redis cache must not preserve outdated evaluations.

---

## VAT persistence

Product VAT rates will initially not be stored as editable product fields.

VAT is determined by product type:

```text
FOOD     → 0.05
ELECTRIC → 0.10
CERAMIC  → 0.10
```

When an order is created, the calculated VAT rate is stored as an immutable
order-item snapshot.

This preserves historical order values even if VAT rules change later.

---

## Considered alternatives

## Alternative 1 — Single table inheritance

One table could contain all common and type-specific columns:

```text
PRODUCT
- manufacture_date
- expiry_date
- supplier
- warranty_months
- power_kw
- manufacturer
- warehouse_entry_date
```

This option was rejected because:

- Many fields would be nullable.
- Type-specific constraints become difficult.
- Invalid combinations are easier to store.
- The design is less normalized.
- Adding more product types increases table width.

---

## Alternative 2 — Table per concrete product type

Separate tables could be used:

```text
FOOD_PRODUCT
ELECTRIC_PRODUCT
CERAMIC_PRODUCT
```

without a shared `PRODUCT` table.

This option was rejected because:

- Global product-code uniqueness becomes difficult.
- Cart and order foreign keys cannot reference one common product table.
- Product listing requires combining unrelated tables.
- Shared product behavior is duplicated.

---

## Alternative 3 — JSON column for product details

Type-specific details could be stored in JSON.

This option was rejected because:

- Relational validation becomes weaker.
- Oracle CHECK constraints become more complicated.
- Querying and indexing specific fields becomes less straightforward.
- The project must demonstrate normalized relational design.

---

## Alternative 4 — Joined normalized tables

This option provides:

- One common Product identity.
- One global product-code constraint.
- Separate type-specific tables.
- Strong PK and FK relationships.
- Clear module ownership.
- Extensibility for additional product types.
- Good relational normalization.

This option was selected.

---

## Consequences

### Positive consequences

- Product code is globally unique.
- Shared product fields are stored once.
- Type-specific tables avoid irrelevant nullable columns.
- Product-specific constraints are clear.
- Cart and order can reference one Product identity.
- Inventory ownership is separated from product descriptions.
- The schema is normalized and understandable.

### Negative consequences

- Product queries may require joins.
- JPA inheritance mapping is more complex than a single table.
- Cross-table subtype correctness requires application validation.
- Creating a product requires multiple inserts.
- Integration tests must verify subtype consistency.
- Product listing may require careful query optimization.

---

## Required database indexes

Expected indexes include:

```text
UNIQUE INDEX for PRODUCT(product_code)
INDEX for PRODUCT(product_type)
INDEX for PRODUCT(name), if search requires it
```

Subtype-table primary keys already support joins by `product_id`.

Inventory primary key supports lookups and payment-time row locking by
`product_id`.

Additional indexes must be justified by actual query patterns.

---

## Required automated tests

### Food persistence test

Verify:

```text
PRODUCT row exists.
FOOD_PRODUCT row exists.
INVENTORY row exists.
No Electric or Ceramic detail row exists.
```

### Electric persistence test

Verify:

```text
PRODUCT row exists.
ELECTRIC_PRODUCT row exists.
INVENTORY row exists.
```

### Ceramic persistence test

Verify:

```text
PRODUCT row exists.
CERAMIC_PRODUCT row exists.
INVENTORY row exists.
```

### Product creation rollback test

Given:

```text
Subtype insertion or inventory insertion fails.
```

Then:

```text
No partial PRODUCT row remains.
```

### Duplicate product-code test

Verify that:

```text
Java rejects duplicate product code.
Oracle UNIQUE constraint also rejects duplicates.
```

### Invalid subtype constraint tests

Verify Oracle rejects:

```text
Food expiry date before manufacture date.
Electric warranty months <= 0.
Electric power <= 0.
Inventory stock quantity < 0.
```

### Product-code immutability test

Verify an update cannot change the product code.

### Type conversion test

Verify a Product cannot be changed directly from FOOD to ELECTRIC or CERAMIC.

### Schema-validation test

Verify the application starts with:

```properties
spring.jpa.hibernate.ddl-auto=validate
```

when entity mappings match the Flyway schema.

---

## Conditions for reconsidering this decision

This strategy may be reconsidered when:

- Product types become highly dynamic.
- Product attributes can be configured by administrators.
- A dedicated product-catalog platform is introduced.
- Product search requires a separate search engine.
- JPA inheritance creates unacceptable complexity.
- Performance tests show joins are a significant bottleneck.

Any replacement must preserve:

- Global product-code uniqueness.
- Product-specific validation.
- Historical order snapshots.
- Inventory consistency.
- Clear module ownership.

A replacement requires a new ADR.

---

## Acceptance criteria

This decision is correctly implemented when:

- A common PRODUCT table exists.
- Food, Electric and Ceramic use separate detail tables.
- Each detail table uses `product_id` as PK and FK.
- Product code has an Oracle UNIQUE constraint.
- Unit price has a positive CHECK constraint.
- Inventory uses a separate one-to-one table.
- Inventory has `CHECK (stock_quantity >= 0)`.
- Product creation inserts common, subtype and inventory records atomically.
- Product type cannot be changed after creation.
- Evaluation is calculated dynamically.
- VAT is stored as an order-item snapshot rather than an editable product
  value.
- Flyway creates the schema.
- Hibernate uses `ddl-auto=validate`.
- Persistence and constraint behavior are covered by integration tests.