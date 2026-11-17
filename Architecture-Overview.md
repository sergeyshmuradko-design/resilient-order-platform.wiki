# Architecture overview

## Modular monolith first

The banking domain initially runs as one Spring Boot deployable with explicit customer, account, transfer and ledger capabilities. This modular monolith keeps the first internal transfer and ledger posting in one process and one local database transaction while domain responsibilities are established.

Extract a capability into an independently deployed service only when a real boundary justifies data ownership, failure isolation, scaling, security or independent deployment. Extraction requires a new consistency design; copying a package or adapter does not preserve the shared transaction across services.

The existing Gradle module/directory, application/deployment/infrastructure names and order_service database schema are retained temporarily. New banking Java uses io.github.sergeyshmuradko.banking with feature-oriented packages; legacy order business code is not a banking dependency.

## Responsibilities and dependency direction

| Capability | Responsibility |
| --- | --- |
| customer | Minimal identity referenced by accounts; richer onboarding belongs to a justified capability. |
| account | Own account state and debit/credit financial invariants. |
| transfer | Coordinate the transfer use case and request identity at the application boundary. |
| ledger | Own balanced journals and immutable posting semantics. |
| shared.domain | Small shared banking value objects such as Money and CurrencyCode. |

Pure domain packages depend on domain values, not Spring, JPA/Hibernate/JDBC, Jackson, transport or persistence adapters. Application orchestration and web/persistence mapping remain outside the pure domain. Persistence version and row lifecycle are not properties of the pure Account.

Executable boundaries in [BankingArchitectureTest](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/test/java/io/github/sergeyshmuradko/banking/architecture/BankingArchitectureTest.java): domain avoids framework/persistence APIs and banking api/web/persistence adapters; account and ledger domains depend within banking only on themselves/shared.domain; shared.domain is a dependency root; top-level banking slices have no cycles; banking does not depend on com.example.orderservice. These are package boundaries, not separate services or a complete future application/adapter access matrix.

[ADR-004](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/60773a2d18c0a716922fc268ea09cda8a5eab92e/docs/architecture/adr/ADR-004-separate-domain-and-persistence-models.md) accepts separate JPA row/domain models: the original managed AccountJpaEntity carries the Hibernate-owned version, pure Account performs financial behavior, and approved state is synchronized per loaded account into that same entity within its original transaction/context. The application coordinates both accounts atomically. [Issue #20](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/20) holds lifecycle detail and remaining implementation sketches; acceptance is not implementation evidence. Do not annotate pure domain classes for tooling convenience or add generic layers without a concrete need. Changes to a significant dependency boundary require an ADR.

## Communication responsibilities

| Mechanism | Intended role |
| --- | --- |
| REST | Browser/public synchronous API. |
| Ordinary Java calls | Collaboration between capabilities in the same process. |
| gRPC | Selected synchronous service-to-service calls after justified extraction; not in-process calls. |
| Kafka | Durable asynchronous domain events. |
| RabbitMQ | Work and command queues. |

Do not publish the same business message through both brokers merely to demonstrate them. Planned communication technologies are not permission to introduce them into the active slice.

## Data and transaction ownership

Prefer short local PostgreSQL transactions. Never hold one across slow remote calls or use distributed database transactions across services. Account updates, transfer identity and validated ledger postings share one commit for the internal-transfer use case. Future distributed operations need explicit workflows, events and compensation where justified.

Flyway owns schema changes; Hibernate validates rather than creates/updates the schema. Open-in-view is disabled. Preserve legacy migrations and data during additive banking migration. Ledger history is append-only and financial foreign keys must not cascade-delete history. See [Financial Principles and Invariants](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Financial-Principles-and-Invariants).

## UI, operations and future capabilities

The target React/TypeScript SPA is a backend client: banking business rules remain in Java and operational telemetry stays outside customer UI. Services emit logs, metrics and traces through the existing telemetry stack; changing that stack is separate work.

Spring Scheduling with distributed locking suits technical recurring work; Quartz is intended for persistent business schedules; Spring Batch is intended for settlement imports, reconciliation and large statement/report workloads. These are target roles, not implemented-feature claims.

Runtime AI may investigate and recommend through constrained read-only tools; it must not independently authorize, execute or reverse money movement. See [Vision and Scope](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Vision-and-Scope) and [Architecture Decisions](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Architecture-Decisions).
