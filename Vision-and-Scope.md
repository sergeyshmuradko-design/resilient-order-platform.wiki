# Vision and scope

Banking Transaction Processing Platform is a production-shaped educational system
for transaction processing, ledger, settlement, reconciliation and related
digital banking capabilities, including internal and external money transfers.

The project does not aim to implement a complete core banking system.

The goal is to study realistic enterprise backend engineering through one
coherent business domain rather than through unrelated technology examples.

## Core business capabilities

The platform will eventually support:

- customer onboarding;
- bank accounts;
- internal transfers;
- external transfers;
- ledger accounting;
- scheduled transfers;
- statements;
- settlement;
- transaction reconciliation;
- notifications;
- operational investigation.

## Initial domain

Development starts with a modular monolith containing:

- customer
- account
- transfer
- ledger

The banking domain initially runs as one Spring Boot deployable. The first
business capability is an internal account-to-account transfer.

## Architecture evolution

The banking domain intentionally starts as a modular monolith.

Capabilities may later be extracted into independently deployed services only
when a real boundary justifies it, for example:

- independent data ownership;
- failure isolation;
- scaling requirements;
- security boundaries;
- independent deployment.

Likely future services include:

- transfer-service
- ledger-service
- risk-service
- payment-rail-service
- reconciliation-service
- notification-service

The decomposition itself is part of the project.

## API and communication model

Target communication responsibilities are:

- REST: browser/public synchronous API;
- gRPC: selected internal synchronous service-to-service calls;
- Kafka: durable asynchronous domain events;
- RabbitMQ: work and command queues.

gRPC must not be introduced while both capabilities still live inside the same
process.

## Ledger

The platform will use double-entry accounting.

Financial ledger entries are immutable.

Corrections use compensating/reversal entries rather than rewriting financial
history.

## Scheduling

Spring Scheduling with distributed locking is intended for technical recurring
tasks such as outbox processing and cleanup.

Quartz is intended for persistent business schedules such as recurring and
future-dated transfers.

## Batch processing

Spring Batch is planned for settlement imports, reconciliation and large
statement/report workloads.

## Security

The target architecture includes:

- OAuth2/OIDC;
- Spring Security;
- Keycloak;
- role-based access;
- service identities;
- externalized secrets;
- rate limiting;
- audit logging.

## Web banking

A web banking SPA will provide the normal customer-facing interface.

Target frontend stack:

- React
- TypeScript
- Material UI
- React Router
- TanStack Query

The web application does not expose internal service topology.

## Observability

Business UI and engineering observability are separate concerns.

Services emit logs, metrics and traces using OpenTelemetry/Micrometer.

The existing observability stack remains during the banking-domain migration.

A later milestone will evaluate migration to a lighter unified observability
backend.

## AI

AI has two separate roles.

Engineering AI:
Codex assists with planning, Issue-based task context, test-first implementation, diff
review and investigation.

Runtime AI:
a future Operations Investigation Assistant may inspect transfers, ledger
entries, risk decisions, traces and reconciliation cases through constrained
read-only tools.

AI does not independently authorize financial operations.

## Reading the target architecture

These are target capabilities and intended technology roles, not a claim that every capability is implemented or authorized for the active task. Use the active Issue for scope and acceptance, [Implemented Patterns](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Implemented-Patterns) plus committed code for implementation evidence, and [Architecture Decisions](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Architecture-Decisions) for canonical decisions.
