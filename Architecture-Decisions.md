# Architecture decisions

Accepted ADRs remain canonical Markdown files versioned with source code under docs/architecture/adr/. This Wiki is an index, not a second decision archive. Read ADRs at the branch/commit relevant to the task. A significant architectural change requires a reviewed source-controlled ADR; publishing a Wiki page or reviewing a proposal does not mark it accepted.

| Decision | Status | Canonical source |
| --- | --- | --- |
| ADR-001: Adopt Banking Transfer Domain | Accepted | [ADR-001](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/docs/architecture/adr/ADR-001-banking-domain.md) |
| ADR-002: Start With a Modular Monolith | Accepted | [ADR-002](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/docs/architecture/adr/ADR-002-modular-monolith-first.md) |
| ADR-003: Separate Business UI From Observability | Accepted | [ADR-003](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/3f579eca85306555f053161366bd433c5b28da2c/docs/architecture/adr/ADR-003-observability-boundary.md) |
| ADR-004: Separate Domain and Persistence Models | Accepted | [ADR-004](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/60773a2d18c0a716922fc268ea09cda8a5eab92e/docs/architecture/adr/ADR-004-separate-domain-and-persistence-models.md) |

These links pin an existing committed revision for reproducible reading. When new ADRs or accepted amendments land, update this index to the reviewed revision; never remove canonical ADRs from Git as part of a documentation migration.

The [persistence design in #20](https://github.com/sergeyshmuradko-design/resilient-order-platform/issues/20) is accepted in [ADR-004](https://github.com/sergeyshmuradko-design/resilient-order-platform/blob/60773a2d18c0a716922fc268ea09cda8a5eab92e/docs/architecture/adr/ADR-004-separate-domain-and-persistence-models.md). The Issue retains lifecycle details and implementation sketches; the canonical architectural decision stays in Git. Acceptance does not imply production implementation or authorization to start it.
