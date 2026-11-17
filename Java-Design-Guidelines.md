# Java design guidelines

These are decision rules for banking Java code, not a preference for one syntax.
Use repository evidence, domain semantics and the smallest adequate design.
Explain material trade-offs before changing an established contract. Formatting
is governed separately by [Google Java Style tooling](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/config/checkstyle/README.md).
See [Engineering Principles](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Engineering-Principles) for the working protocol and documentation policy.

## Choosing a type

| Construct | Use when | Avoid when |
| --- | --- | --- |
| `record` | The type is a transparent immutable value/data carrier, and its components represent its complete semantic state. Generated component-based equality is appropriate. | A small field count is the only reason; representation should be hidden; identity equality or state transitions are required. |
| `final class` | A domain entity, aggregate or richer value object owns controlled behavior, hidden representation or state transitions. | An existing transparent immutable carrier would only gain boilerplate. Classes should generally be final unless inheritance is deliberately part of the design. |
| `enum` | A simple closed set describes statuses, directions or supported codes. | Each case needs a materially different data/behavior model that the enum cannot express cleanly. |
| Sealed hierarchy | A closed polymorphic family genuinely carries distinct data or behavior that an enum cannot model cleanly. | A simple status/direction enum is sufficient. |
| `interface` | There is a meaningful abstraction, application port, strategy or multiple possible implementations. | Every service is given an interface mechanically, without a useful boundary. |

Do not convert an appropriate class into a record solely for style. Records are
only shallowly immutable: their components must also have suitable immutability
and ownership rules. An identifier component alone does not settle whether a
type should be an entity class or an immutable journal representation; decide
the required identity/equality contract explicitly.

Current examples:

- `Money` is a final value class: it hides canonical normalization behind `of`
  and controls monetary equality and exact arithmetic.
- `Account` is a final domain entity with fixed identity/metadata and an
  encapsulated balance changed only through validated debit/credit behavior.
- `LedgerEntry` and `LedgerTransaction` are transparent immutable posting/journal
  records. Their complete state is explicit, and constructor validation is
  compatible with that role. The journal record is not a JPA entity or proof
  that persistence identity must use component-based equality.
- `CurrencyCode`, `AccountStatus` and `PostingDirection` are simple closed enums.

## Construction and named operations

Prefer named static factories when creation performs important normalization,
validation or a named domain operation and the name clarifies the contract.
`Money.of` centralizes exact normalization; `LedgerTransaction.internalTransfer`
expresses the specific two-leg journal operation.

Use normal constructors when construction is straightforward and clear.
Validation alone does not require a duplicate factory: record canonical
constructors must enforce invariants even when a convenience factory exists.
Never allow a public construction path to bypass those invariants.

Use a builder only when enough optional, independent parameters justify the
extra construction API. A short list of required financial arguments does not
justify a builder by itself; building must still enforce all invariants.

## Absence, ownership and time

- Prefer `Optional` as a return type for legitimate absence. Do not use it as
  a required parameter or persistent entity field without a specific reason.
- Do not retain caller-owned mutable collections. Defensively copy inputs and
  expose immutable collections/views over owned state. An unmodifiable view
  over a caller's still-mutable list is insufficient. Consider element
  immutability as well as collection immutability.
- Keep domain logic deterministic. Pass an `Instant` to domain behavior or
  obtain it through an application-layer `Clock`; do not call `Instant.now()`
  deep inside domain logic. The current journal factory takes its timestamp.
- Prefer composition. Use inheritance for genuine polymorphism and
  substitutability, not merely to reuse code.

## Framework isolation and architectural decisions

Pure `..domain` packages remain free from Spring, JPA, Jackson, persistence APIs
and transport concerns unless an explicit ADR changes that decision. Put
application orchestration, persistence mapping and transport adaptation outside
the pure domain. Do not add framework annotations to domain types or their
`package-info.java` files for tooling convenience.

Use an ADR for significant architectural decisions, including changes to this
dependency boundary. The [pattern catalog](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Implemented-Patterns)
describes implemented choices; it does not replace an ADR or establish that a
planned capability already exists.

## Banking exception policy

Exceptions communicate a contract at a particular boundary. Choose by meaning,
not by a desire to make all failures share one base class.

| Exception contract | Appropriate meaning |
| --- | --- |
| `Objects.requireNonNull` / `NullPointerException` | A caller violated a programming/precondition contract for a required value. |
| `IllegalArgumentException` | A structurally invalid method/constructor/factory argument has no distinct banking business outcome that callers need to handle. |
| `IllegalStateException` | Programming misuse or an impossible internal state, not a normal customer-facing business rejection. |
| Small explicit unchecked domain exception | A meaningful business-rule violation that application code must distinguish, such as insufficient funds, a blocked account, account currency mismatch or an unbalanced journal. |

Prefer custom domain exceptions to be final unless extension is deliberately
designed. Keep them near the owning domain concept. Do not create a deep generic
banking exception hierarchy merely for uniformity.

Current contracts fit this policy:

- Required Money, Account and Ledger inputs reject null.
- Money precision/rounding violations and incompatible arithmetic arguments,
  negative initial balances, nonpositive account movements/postings and malformed
  journal/factory arguments use `IllegalArgumentException`.
- Account operations distinguish `InsufficientFundsException`,
  `AccountBlockedException` and `CurrencyMismatchException`.
- Journal imbalance uses `UnbalancedJournalException`, even though detection
  occurs during journal construction: balance is a distinct financial invariant.
- These four domain exceptions are final direct subclasses of `RuntimeException`.

The current generic Money/journal currency argument checks and Account's named
currency rejection represent different contracts. Do not import an Account
exception into shared or Ledger code merely to make the names uniform. When a
real multi-currency use case is introduced, define any additional distinguishable
outcome at the boundary that owns it.

Resource-not-found, idempotency conflicts and concurrency conflicts belong at
the application boundary when introduced. Infrastructure exceptions must not
become the public banking API contract: translate them at the appropriate
adapter/application boundary, preserving diagnostic causes internally. This
policy does not choose HTTP mappings or introduce persistence code.

## Behavioral tests and TDD

For a domain slice, write tests first, capture the expected RED result, implement
the smallest adequate production behavior, capture GREEN and run the relevant
quality gates. TDD is an engineering practice, not an implemented runtime pattern.

Test financial invariants, exact amounts, failure contracts, unchanged state on
failure and externally observable immutability. Parameterize equivalent boundary
cases when it improves readability. Do not verify private methods, internal call
sequences, concrete collection implementations or exact hash-code algorithms.
Canonical monetary scale is an explicit contract and merits exact assertions.

Use direct domain values rather than mocks for pure-domain tests. Do not add
unsupported currencies merely to manufacture a mismatch case; document current
USD-only limitations. The existing Money currency mock is an acknowledged
test-only compromise and is not a convention for new tests.

The public List-based journal API currently preserves entry order and duplicates;
tests of that behavior are valid. The internal-transfer factory has exactly two
legs, while generic journal tests must permit balanced multi-leg postings.

Keep fast domain and ArchUnit tests under `src/test/java`; PostgreSQL-specific
tests belong under `src/integrationTest/java`. Review PIT survivors by contract
and reachability; do not add getter-only tests or exclusions merely to improve
the mutation score. See the [initial baseline](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/19#mutation-baseline-historical-execution-evidence).

## Documentation contracts

Public banking domain/application types need meaningful type Javadoc. Public financial, security, concurrency, transactional and otherwise non-obvious methods document behavior and important exceptional conditions. Prefer WHY, CONTRACT and INVARIANTS; do not demand redundant Javadoc for trivial accessors, record components, obvious constructors or self-explanatory methods. Significant architectural packages receive meaningful package-info.java with their first production classes, explaining responsibility, invariants and allowed dependency direction. Never generate empty package documentation merely to satisfy a rule.
