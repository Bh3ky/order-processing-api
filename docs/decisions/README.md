# Design Decisions

Records of the design discussions behind this project: the problem, what was chosen, why, the trade-offs, and how it was verified.

| # | Decision | Status | Roadmap |
| --- | --- | --- | --- |
| [0001](0001-lock-inventory-rows.md) | Lock inventory rows during order creation | Accepted | Phase 5 |
| [0002](0002-testing-concurrency.md) | Test concurrency against real PostgreSQL | Accepted | Phases 5 and 12 |
| [0003](0003-testing-rollback.md) | Test rollback after writes reach the database | Proposed | Phases 4 and 12 |

## Writing a record

Add one numbered file per decision, with these sections: **Status**, **Problem**, **Decision**, **Why**, **Trade-offs and limitations**, and **Verification**.

- **Proposed** means discussed but not yet in the codebase. **Accepted** means agreed and applied.
- If a decision changes, add a new record and mark the old one as superseded, so the reasoning stays visible.
