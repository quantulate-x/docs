# Architecture Decision Records

Use this directory for decisions that change or clarify cross-component contracts, repository boundaries, dependencies, or platform-wide architecture.

## Accepted decisions

- [ADR 0001: Serialization and Distributed Execution](0001-serialization-and-distributed-execution.md) — rkyv for Rust-to-Rust exchange, Cap'n Proto for cross-language interchange, and RDMA for future multi-machine data transfer.
- [ADR 0002: Separate Execution Planning from QSim](0002-planner-separation.md) — QSim owns backend execution and capabilities; QPlanner owns deterministic backend selection and plan explanations.
- [ADR 0003: QCI 1.0 Straight-Line Core](0003-qci-core-semantics.md) — freeze the implemented gate/measurement/reset/barrier semantics without claiming the unimplemented dynamic-control or source-metadata extensions.
- [ADR 0004: QProof Exact Gate Semantics Baseline](0004-qproof-formal-semantics.md) — establish exact single-qubit matrix semantics, equality relations, versioned rewrite rules, and the Lean trusted computing base.
- [ADR 0005: Proof-Gated, Proposal-Only QOpt Baseline](0005-qopt-proof-gating.md) — keep local identities distinct from circuit-context proofs and defer mutation, e-graphs, and runtime prediction.
- [ADR 0006: Arbitrary-Width Single-Qubit Circuit-Context Proofs](0006-arbitrary-width-single-qubit-context-proofs.md) — establish arbitrary-width single-qubit rewrite-context lifting; controlled single-qubit contexts were subsequently added under the same proof foundation.
- [ADR 0007: QProof as a Shared Formal Verification Foundation](0007-qproof-shared-verification-foundation.md) — make formal semantics reusable across QCI, QOpt, QShrink, simulation, planning, and orchestration, with explicit evidence scope.

- [ADR 0008: BEAM Cap'n Proto Binding Evaluation](0008-beam-capnp-binding-evaluation.md) — do not adopt the current work-in-progress Erlang binding without an OTP/schema compatibility audit; a Port is an isolation mechanism, not a serializer.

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
