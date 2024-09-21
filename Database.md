
# Database

## Overview

Atomstack is configured to use [PostgreSQL](https://www.postgresql.org/) as
the database management system, interfacing with it through
[Prisma](https://www.prisma.io/). The framework follows a "database per
service" architecture, ensuring that services remain loosely coupled. This
design allows services to be scaled and managed independently, even if the
application is initially deployed as a monolith. For more details on the
benefits of this architecture, refer to
[the documentation on database per service architecture](https://microservices.io/patterns/data/database-per-service.html).

## Primary Keys

Atomstack utilizes [CUIDs](https://github.com/paralleldrive/cuid#readme)
(Collision-Resistant Unique Identifiers) as primary keys across its services.
CUIDs provide globally unique identifiers that are optimized for horizontal
scaling and avoid potential conflicts between distributed services. This
approach ensures that each service can generate its own unique identifiers
without relying on a central authority, making it ideal for microservices
architectures.

### Trade-offs

The main benefit of using CUIDs is their ability to generate **globally
unique IDs**, which simplifies interactions between services that may not
share the same database. However, the trade-off is that CUIDs are **larger**
than traditional auto-incrementing integers and may result in slightly
increased storage and indexing costs.

### Collision Chances

CUIDs are designed to minimize the risk of ID collisions, even in
high-concurrency environments. The chances of a collision are **extremely
low** due to a combination of timestamp, randomness, and client-specific
entropy. For practical purposes, collisions are considered negligible, and
the trade-off between scalability and the potential collision risk is well
worth it in a distributed system.

For more technical details, you can refer to the
[CUID RFC](https://github.com/paralleldrive/cuid#readme).

## Foreign Keys

Atomstack enforces foreign key constraints using the `$stack.locator` service,
which helps maintain referential integrity across loosely coupled services.

### `$stack.locator` Service

The `$stack.locator` service holds a centralized database of every **CUID** in
the system, along with the service that owns each key. It also stores a special
**dataset_id** for each record to track and validate foreign key references.

#### Record Creation

```mermaid
sequenceDiagram
    participant Client
    participant Service
    participant Locator
    Client->>Service: Create Record
    Service->>Locator: Emit "Record Created" Event
    Locator->>Locator: Create Locator Record
```

### Foreign Key Validation

When a record is altered, and a foreign key check is required, `$stack.locator`
is used to locate the foreign service, validate the key, and enforce reference
integrity. This method allows services to remain decoupled while maintaining
data consistency.

### Cascade Deletes and Integrity Protection

When a record is removed, services can trigger **cascade deletes** across
services that reference the deleted key. Alternatively, services can prevent
the deletion of records when it would break referential integrity.