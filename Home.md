# Banking Transaction Processing Platform

This Wiki holds durable architecture and engineering knowledge for a production-shaped educational platform for transaction processing, ledger, settlement and reconciliation. It is not a complete core banking system.

## Read by responsibility

- [Vision and Scope](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Vision-and-Scope): business purpose, target capabilities and deliberate scope.
- [Architecture Overview](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Architecture-Overview): modular-monolith boundaries and communication responsibilities.
- [Financial Principles and Invariants](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Financial-Principles-and-Invariants): exact money, balanced postings, atomicity and duplicate prevention.
- [Implemented Patterns](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Implemented-Patterns): implemented choices, concrete code evidence and technical limitations.
- [Engineering Principles](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Engineering-Principles): durable design, documentation, collaboration and safety conventions.
- [Java Design Guidelines](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Java-Design-Guidelines): type semantics, exception contracts and behavioral tests.
- [Testing and Quality Strategy](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Testing-and-Quality-Strategy): test boundaries, quality tooling and verification commands.
- [Architecture Decisions](https://github.com/sergeyshmuradko-design/resilient-order-platform/wiki/Architecture-Decisions): index of canonical accepted ADRs versioned with source code.

## Knowledge ownership

- Repository: code, tests, migrations, configuration, README, operational runbooks, a concise AGENTS.md and canonical ADRs. Read code and ADRs at the branch/commit relevant to the active task.
- Wiki: durable explanatory knowledge. The pattern catalog describes implemented choices; it is not a proposal backlog.
- Issues/Project: task contracts, acceptance criteria, plans, design proposals under review, investigation notes, execution status, verification evidence, mutation reports, risks and follow-ups. [BANK-001A parent Issue](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/16) links its work issues.
- A proposal is not an accepted decision; an accepted plan is not evidence of implementation. Significant architectural decisions require a source-controlled ADR.

## Agent workflow

The prompt identifies the active Issue. Read repository AGENTS.md, that Issue and relevant comments/linked work issues, then relevant Wiki pages, committed ADRs and code. Communicate analysis, plans and results in Russian; repository and persistent GitHub content remain English. Put task results and engineering notes in the Issue rather than creating source-repository Markdown reports. If required external context is unavailable, report the missing source before dependent work; do not silently substitute memory or a stale local copy.
