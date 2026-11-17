# Financial principles and invariants

## Exact monetary values

Never use float or double for banking money. Use BigDecimal and PostgreSQL exact decimals. Money has canonical scale 2 and NUMERIC(19,2) bounds: trailing zero fractions may be removed, but rounding and overflow are rejected. 300, 300.0, 300.00 and 300.000 represent the same monetary value; 300.001 is invalid. 99999999999999999.99 fits; arithmetic must preserve these precision rules.

Money is an immutable general value object and permits zero and negative values. Account balances and transfer/posting amounts impose their own business sign rules. Equality and arithmetic include currency; addition/subtraction require matching currency. Do not add unsupported currencies merely for test coverage.

## Account and transfer invariants

For the internal USD transfer baseline, accounts use one immediately posted balance. The initial balance is nonnegative; movements are strictly positive and require an ACTIVE account and matching currency. A debit requires sufficient funds; debiting the exact balance leaves zero. A rejected movement leaves the prior balance intact. A credit may fail if its resulting Money exceeds precision bounds.

Source and destination must differ and exist; both must be active and denominated in the transfer currency. An internal transfer conserves their combined balance. No overdraft exists without an explicit business rule. Holds/reservations and available/booked balance separation wait until external transfers require them.

## Double-entry journal

For every journal in its currency:

```text
SUM(DEBIT entries) == SUM(CREDIT entries)
```

Positive entry magnitudes carry DEBIT/CREDIT direction. The internal-transfer factory produces a source debit and destination credit. A generic journal may contain multiple legs, repeated directions/accounts and identical postings; do not impose universal two-entry or (journal, direction) uniqueness. Individual amounts fit Money precision; exact aggregate totals are not constrained to a single posting's range.

Journal construction validates balance before atomic persistence. Row-level SQL checks cannot independently prove cross-row sums. Defensive ownership and immutable values protect the in-memory journal. PostgreSQL guards reject UPDATE/DELETE of existing ledger headers/entries; financial foreign keys use non-cascading semantics. Corrections require new compensating postings rather than rewritten history.

Customer accounts are referenced directly by the initial ledger. Synthetic starting balances are fixture state, not a full opening trial balance. General-ledger accounts, fees, clearing accounts, opening journals and FX are outside this baseline. In-memory journal List order/duplicates are explicit; storage must preserve multiplicity and totals, but V2 promises no durable posting order.

## Atomicity, concurrency and request identity

Account changes, completed transfer, persistent caller/key claim, journal and entries commit together or not at all. One transfer has at most one journal. Validation, flush, optimistic or commit failure must roll everything back. Expose success only after commit; translate failures outside the aborted transaction after rollback.

Concurrent debits and credits require database coordination across application instances. Optimistic locking checks and increments both originally loaded account versions in the persistence model; the pure Account has no version. Do not reload a newer version for a stale balance calculation, bypass version checks with bulk writes, or rely on synchronized/JVM-local locks across instances.

Duplicate requests/messages must never create duplicate financial postings. Request uniqueness is persistent and authoritative, not an in-memory cache. Replay a recorded successful result without repeating financial effects or reevaluating live account state. Compare normalized request fields; reject key reuse with changed payload. A failed rolled-back attempt leaves no committed key reservation. Database uniqueness decides concurrent first use; perform exception handling only after rollback.

The full accepted header, subject scoping, replay response, error-code and race contract belongs to the [active internal-transfer Issue](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/16), not duplicated execution notes here. No automatic retry policy or advanced in-flight coordination is implied by these principles.

## Database documentation

Use COMMENT ON TABLE for banking tables and COMMENT ON COLUMN for business-significant/non-obvious money, status, optimistic version, request identity and ledger semantics. Explain contracts/invariants; do not add redundant prose for every obvious identifier or timestamp. See the committed [V2 migration](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/main/resources/db/migration/V2__init_banking_schema.sql).
