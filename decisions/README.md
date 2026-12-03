# Architecture Decision Records

Use this directory for decisions that change or clarify cross-component contracts, repository boundaries, dependencies, or platform-wide architecture.

## When to write an ADR

Create an ADR when a decision:
- changes a normative QCI or component contract;
- changes dependency direction or ownership between components;
- introduces a significant technology or runtime dependency;
- changes a platform-wide correctness, compatibility, or resource policy.

Small implementation choices that affect only one component belong in that component's own documentation.

## Suggested format

Each ADR should include:
1. **Status** — proposed, accepted, superseded, or rejected.
2. **Context** — the problem and constraints.
3. **Decision** — the chosen approach.
4. **Consequences** — tradeoffs and follow-up work.
5. **Related documents** — affected specifications and repositories.

Use a descriptive filename such as `0001-versioned-qci-schema.md`. Do not silently rewrite an accepted decision; supersede it with a new ADR.
