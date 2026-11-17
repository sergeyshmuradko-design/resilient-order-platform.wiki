# Engineering principles

## Work from a business or operational need

Do not introduce technology merely to demonstrate it. Prefer small vertical slices and the smallest adequate design, with concrete repository evidence and explicit trade-offs. Implement only the requested slice; do not pull unrelated roadmap items into it.

Choose records, classes, enums and abstractions by semantics rather than syntactic uniformity. Preserve a suitable existing type instead of refactoring it solely for style. Avoid speculative generic repositories, builders, layers or interfaces with no useful boundary. See [Java Design Guidelines](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Java-Design-Guidelines).

## Context and decision ownership

- Code, tests, migrations and configuration establish implemented behavior. Significant architectural decisions are canonical ADRs versioned with source code; Wiki indexes/explanations do not replace them.
- Wiki holds durable architecture, implemented patterns and engineering guidance. Update the implemented pattern catalog only when corresponding code evidence exists, including limitations.
- Issues/Project hold active task contracts, plans, proposals under review, acceptance criteria, execution status, RED/GREEN evidence, investigations, mutation reports, risks and follow-ups.
- Distinguish Accepted, Proposed and Implemented. Approval of documentation or a plan does not prove code exists or authorize an unrelated implementation.
- Keep source-repository documentation minimal: README, concise agent bootstrap, canonical ADRs and build/run/contribution guidance with clear value next to code. Do not create new Markdown evidence/context reports in the repository by default.

## Agent collaboration protocol

The prompt identifies the active GitHub Issue. Read local AGENTS.md, the Issue and relevant comments/linked issues, relevant Wiki pages, committed ADRs and source before planning. If required external context is unavailable or conflicts with evidence, identify the missing/ambiguous contract before dependent work. Do not silently use stale context or memory.

Communicate analysis, plans and results in Russian. Keep identifiers, comments, Javadoc, tests, repository documentation, Issue/Wiki content and commit/PR text in English.

Before a non-trivial implementation, report repository evidence/current behavior; the plan, scope and affected components; risks, assumptions and ambiguities; and any relevant recommendation. Explain disagreements before changing production code. Prefer behavioral test-first development and capture the expected RED reason before GREEN.

After work, report changes, verification/results/limitations, deliberate exclusions and remaining risks. Put task results and engineering notes into the active Issue. Limit unsolicited recommendations to at most three, each tied to a concrete current/upcoming problem or measurable benefit. Never invent recommendations or technology demonstrations.

## Domain and documentation contracts

Pure banking domains stay independent of Spring, JPA, Jackson, persistence and transport APIs unless an explicit ADR changes that boundary. Keep persistence mapping/framework metadata outside the pure domain. Small explicit exceptions express distinguishable business conditions; do not build a generic exception hierarchy merely for consistency.

Public banking domain/application types need meaningful Javadoc. Public methods with financial, security, concurrency, transactional or otherwise non-obvious contracts document behavior and important exceptional conditions. Prefer WHY, CONTRACT and INVARIANTS over restating code. Do not require redundant Javadoc for trivial accessors, record components, obvious constructors or self-explanatory methods.

Do not create empty package-info.java to satisfy a rule. When first introducing production classes in significant architectural packages, such as account.domain, ledger.domain, shared.domain or transfer.application, document responsibility, invariants and allowed dependency direction. Database comments likewise explain business-significant table/column contracts.

## Transactions and concurrency

Prefer short local database transactions. Do not hold one across slow network calls or use distributed database transactions across services. Long-running distributed operations eventually need explicit workflows, events and compensation where justified. Never assume synchronized or JVM-local locks coordinate multiple application instances.

Do not use parallelStream for blocking remote I/O. Use explicit bounded executors for controlled asynchronous work. Kafka is for durable domain events; RabbitMQ is for work/command queues. Do not duplicate a message across both merely to demonstrate them.

## Security and AI boundaries

Follow least privilege. Never commit secrets, credentials, tokens, private keys or real customer data. Synthetic fixtures must not contain live customer data.

Do not automatically push to main, merge PRs, deploy production, destroy infrastructure, execute destructive database migrations, change credentials/IAM or execute financial operations. Obtain explicit authorization for these actions. Verification must not invoke live money movement.

AI-generated code and recommendations remain untrusted until reviewed. Engineering AI assists with planning, coding and investigation. Runtime AI may explain, investigate, classify and recommend, but must not independently authorize, execute or reverse money movement.

## Verification discipline

Use the smallest relevant test scope first; run the required quality gates and review the complete tracked/untracked diff before declaring work complete. Report missing tools, unavailable Docker, empty test selections or incomplete checks as limitations rather than passes. Use [Testing and Quality Strategy](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Testing-and-Quality-Strategy) for commands and interpretation.
