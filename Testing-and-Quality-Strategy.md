# Testing and quality strategy

## Behavioral TDD and suite boundaries

Write a focused behavioral test first, capture the expected RED failure, implement the smallest adequate behavior, capture GREEN and run relevant quality gates. Verify invariants, exact values, failure contracts, unchanged state on failure and externally observable immutability. Avoid private-method/internal-call-order assertions, exact hash algorithms and implementation-mirroring tests. Use JUnit 5 and AssertJ; direct domain objects are preferred to unnecessary mocks.

| Suite/task | Responsibility | Environment |
| --- | --- | --- |
| test / src/test/java | Fast pure domain and ArchUnit tests. | Java 21; no Docker or Testcontainers dependency. |
| integrationTest / src/integrationTest/java | PostgreSQL migration, persistence, transaction and concurrency contracts. | Java 21 plus reachable Docker, isolated PostgreSQL Testcontainers; never H2. |
| check | Both test suites, all applicable Checkstyle tasks and Spotless check. | Java 21 plus Docker for integration tests. |
| pitest | Explicit mutation analysis of banking domain code with fast domain tests. | Java 21; no integration-test output/Testcontainers; outside check. |

Use one PostgreSQL container per integration-test class when appropriate, with complete schema/fixture reset before every test; no ordering dependencies. The migration contract suite recreates order_service and applies V1 per test before V2, including legacy-row preservation. A database replacement such as H2 cannot establish PostgreSQL financial persistence semantics.

For future commit/rollback/concurrency tests, commit synthetic setup fixtures, use independent transactions/persistence contexts and assert through a fresh context after completion. An outer rollback-only test transaction must not hide commit failures. Coordinate competing transactions with barriers/latches and bounded waits, not sleeps. A stale version on either debit or credit must not lose updates or leave partial postings. The exact upcoming test sequence belongs in Issues.

## Google Java Style and gradual adoption

Checkstyle uses the official Google configuration matching pinned tool version 10.26.1, unchanged, with minimal documented Javadoc-policy suppressions. Checkstyle covers the **complete** io.github.sergeyshmuradko.banking Java namespace in main, unit and integration sources, not only changed files. Legacy com.example.orderservice and generated Avro Java remain excluded from this adoption scope. Warnings fail the build; empty-selection/global architecture exemptions are not a pass strategy.

Spotless uses google-java-format 1.30.0 in normal Google style and ratchetFrom 'origin/main'. It formats/checks new or modified handwritten Java without mass-reformatting untouched legacy files. CI must provide origin/main; fetch that ref when a shallow checkout lacks it. No automatic formatting rewrite is attached to check. EditorConfig defines UTF-8, LF, final newline/trailing-whitespace cleanup, Java 2 spaces, Gradle 4 spaces and YAML 2 spaces.

Blanket MissingJavadocMethod enforcement is suppressed to avoid redundant accessor/constructor prose. Public domain/application type documentation and significant method contracts remain a reviewer obligation; Checkstyle cannot infer intent. See [Java Design Guidelines](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Java-Design-Guidelines) and the repository-local [quality tooling guide](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/config/checkstyle/README.md) for exact configuration, exceptions and upgrade instructions.

## Executable architecture

ArchUnit imports production banking classes, excluding test infrastructure. Enforce pure-domain independence from Spring/JPA/Hibernate/JDBC/Jackson and banking api/web/persistence adapters; account/ledger banking dependencies only on their own domain/shared.domain; shared.domain as a dependency root; cycle-free top-level feature slices; and no legacy order dependency. These rules protect a modular monolith; they do not claim a complete future application/adapter access matrix. See [Architecture Overview](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Architecture-Overview) and [the committed rules](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/services/order-service/src/test/java/io/github/sergeyshmuradko/banking/architecture/BankingArchitectureTest.java).

## Mutation analysis

PIT targets production shared.domain, account.domain and ledger.domain, using their sourceSets.test domain tests. Versions are pinned: Gradle plugin 1.19.0, PIT engine 1.30.2 and JUnit 5 adapter 1.2.3. Stable DEFAULTS mutators, standard generated-code filters, no score-oriented exclusions and no score threshold are configured; no mutations found is a failure. Reports use stable HTML/XML paths under build/reports/pitest.

Classify survivors by observable contract and reachability: meaningful missing test, equivalent under the approved contract, design issue or tooling limitation. Keep no-coverage mutations distinct from executed survivors. Do not add unsupported currencies, getter-only tests, arbitrary exact hashes or exclusions merely to improve the score. Metadata should be exercised through meaningful consumer/mapping behavior when it exists. Record compact-constructor filtering and other tooling limitations honestly, checking pinned tool behavior before treating absent mutations as coverage.

Mutation totals, survivor lists, execution timings and RED/GREEN logs belong in the [engineering evidence Issue](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/19), not this Wiki. Future threshold/scanner adoption requires a separate useful decision; this strategy introduces no SonarQube, JaCoCo thresholds, SpotBugs or security/dependency scanners.

## Verification commands

From the repository root, select the smallest scope first:

```bash
./gradlew :services:order-service:test --tests '*MoneyTest'
./gradlew :services:order-service:test --tests 'io.github.sergeyshmuradko.banking.architecture.BankingArchitectureTest'
./gradlew :services:order-service:test
./gradlew :services:order-service:integrationTest
./gradlew :services:order-service:checkstyleMain :services:order-service:checkstyleTest :services:order-service:checkstyleIntegrationTest
./gradlew :services:order-service:spotlessCheck
./gradlew :services:order-service:check
./gradlew :services:order-service:pitest
git diff --check
```

Apply formatting deliberately with :services:order-service:spotlessApply and review its diff; a banking-only application may use '-PspotlessFiles=.*/io/github/sergeyshmuradko/banking/.*[.]java'. Do not automatically rewrite legacy Java. On hosts requiring the existing Testcontainers Docker API compatibility selection, prefix an integration command with env JAVA_TOOL_OPTIONS=-Dapi.version=1.44; do not change application infrastructure merely for that workaround.

Read the actual build result and failures. Unavailable Docker or an empty test selection is not GREEN. Full evidence must identify the verified commit and any limitations; a historical successful run is not a fresh run at a later commit. Do not start the live banking application or execute real financial operations as test verification.
