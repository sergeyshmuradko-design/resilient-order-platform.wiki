# Implemented patterns

This catalog describes current banking implementation evidence, not the roadmap.
Legacy order-demo infrastructure is not evidence that a corresponding banking
capability is implemented. Significant future architectural decisions require
an ADR; update this catalog only after the relevant implementation exists.

## Modular monolith: implemented package-level foundation

- **Concrete location:** banking `shared`, `account` and `ledger` packages under
  [`services/order-service/src/main/java/io/github/sergeyshmuradko/banking`](https://github.com/sergeyshmuradko-design/resilient-order-platform/tree/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/java/io/github/sergeyshmuradko/banking),
  their domain `package-info.java` files, the existing Spring Boot
  [Gradle module](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/build.gradle) and
  [BankingArchitectureTest](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/test/java/io/github/sergeyshmuradko/banking/architecture/BankingArchitectureTest.java).
- **Problem solved:** develop financial behavior with explicit in-process
  boundaries before justified service/deployment boundaries exist.
- **Why chosen:** the banking types compile into one existing Spring Boot
  deployable and depend on shared domain values through ordinary Java calls.
  No broker or remote service is required for the current domain behavior.
- **Trade-off / current limit:** these are logical packages, not independently
  deployed services or Gradle modules. Banking Spring components, persistence
  adapters and the end-to-end transfer path are not implemented. The launcher
  still resides in `com.example.orderservice`; banking component discovery is a
  later bootstrap concern. ArchUnit prohibits domain dependencies on Spring,
  JPA/Hibernate/JDBC, Jackson and banking web/API/persistence adapters. Within
  banking, account and ledger domains may depend only on themselves and shared
  domain; shared domain depends only on itself. Top-level banking package slices
  must be cycle-free, and banking cannot depend on legacy order code. Application
  and adapter dependency rules are not yet a complete module-access matrix.
- **Related decisions:** [ADR-002](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/docs/architecture/adr/ADR-002-modular-monolith-first.md),
  [BANK-001A task contract](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/16).

## Value object

- **Concrete location:** [Money](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/java/io/github/sergeyshmuradko/banking/shared/domain/Money.java)
  and [CurrencyCode](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/java/io/github/sergeyshmuradko/banking/shared/domain/CurrencyCode.java);
  [MoneyTest](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/test/java/io/github/sergeyshmuradko/banking/shared/domain/MoneyTest.java).
- **Problem solved:** avoid inconsistent amount normalization, monetary
  equality and arithmetic across banking concepts.
- **Why chosen:** immutable Money owns exact two-decimal representation,
  NUMERIC(19,2) bounds, currency-aware equality/hash behavior and same-currency
  addition/subtraction through a small API.
- **Trade-off / current limit:** USD is the only supported currency. Money
  deliberately represents zero and negative values; account/posting sign rules
  belong to their owning concepts. No rounding policy or FX is supplied.
- **Related decisions:** [ADR-001](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/docs/architecture/adr/ADR-001-banking-domain.md),
  [BANK-001A financial invariants](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/16#financial-invariants).

## Rich domain model / encapsulated domain behavior

- **Concrete location:** [Account](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/java/io/github/sergeyshmuradko/banking/account/domain/Account.java),
  its status and domain exceptions, and
  [AccountTest](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/test/java/io/github/sergeyshmuradko/banking/account/domain/AccountTest.java).
- **Problem solved:** prevent callers from bypassing account financial rules by
  setting balances directly or scattering validation across adapters.
- **Why chosen:** Account validates construction and owns debit/credit behavior,
  checking status, positive amounts, currency and sufficient funds before a
  balance assignment. Failed operations preserve the previous balance; callers
  observe immutable Money values.
- **Trade-off / current limit:** the Account instance has mutable local state and
  does not coordinate concurrent application instances. Persistence versioning,
  transaction orchestration and application error translation are not implemented.
  Account lifecycle workflows and overdrafts are outside BANK-001A.
- **Related decisions:** [Java design guidelines](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Java-Design-Guidelines),
  [BANK-001A task contract](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/16).

## Double-entry ledger / immutable journal

- **Concrete location:** [LedgerEntry](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/java/io/github/sergeyshmuradko/banking/ledger/domain/LedgerEntry.java),
  [LedgerTransaction](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/java/io/github/sergeyshmuradko/banking/ledger/domain/LedgerTransaction.java),
  their domain tests and the ledger constraints/append-only guards in
  [V2](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/resources/db/migration/V2__init_banking_schema.sql),
  verified by [BankingSchemaMigrationTest](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/integrationTest/java/io/github/sergeyshmuradko/banking/migration/BankingSchemaMigrationTest.java).
- **Problem solved:** represent positive financial postings in a balanced,
  immutable journal without making a two-entry shape a universal accounting rule.
- **Why chosen:** construction enforces exact equality of debit/credit sums and
  one currency; immutable entries and defensive List copying preserve journal
  state. The named internal-transfer factory creates the specific source debit
  and destination credit. Generic journals retain repeated accounts/directions
  and balanced multi-leg entries. V2 rejects updates/deletes of stored ledger rows.
- **Trade-off / current limit:** no Java persistence mapping or transactional
  account-to-journal posting path exists yet. Row-level database checks do not
  independently enforce cross-row journal balance. Customer accounts are used
  directly; synthetic starting balances are fixture state, with no opening
  journals, clearing accounts or general-ledger implementation.
- **Related decisions:** [ADR-001](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/docs/architecture/adr/ADR-001-banking-domain.md),
  [BANK-001A financial invariants](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/16#financial-invariants).

## Engineering practice

Behavioral TDD is documented in the
[Java design guidelines](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Java-Design-Guidelines),
alongside the fast/integration-test split and mutation-test interpretation. It is
not listed as a runtime architectural pattern.
