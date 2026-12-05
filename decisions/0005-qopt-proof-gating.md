# ADR 0005: Proof-Gated, Proposal-Only QOpt Baseline

- **Status:** Accepted
- **Date:** 2026-12-05
- **Scope:** QOpt, QProof integration, optimization correctness boundary

## Context

QProof v1 checks selected single-qubit matrix identities. A local matrix identity is not by itself a proof that an arbitrary QCI circuit rewrite is valid in every n-qubit context. QOpt must not silently promote local proof evidence into a whole-circuit correctness claim.

The platform also lacks benchmark evidence sufficient to claim that a structural gate-count reduction improves runtime on every QSim backend.

## Decision

1. QOpt v1 is proposal-only. It emits deterministic local candidates and does not mutate or replace the input circuit.
2. The initial candidate rules mirror QProof v1: Pauli involutions, S/Sdg inverse, S squared equals Z, and Hadamard involution.
3. Applicability is limited to adjacent, uncontrolled, parameterless, one-target gate operations on the same qubit.
4. Each candidate carries its stable rule ID/version, theorem reference, proof-catalog revision, source operation IDs, replacement sequence, and separate local/circuit-context proof statuses.
5. QProof's local theorem status MUST NOT be presented as a circuit-context proof. Application is blocked until QProof establishes the necessary contextual soundness.
6. The MVP reports structural deltas only. Runtime cost prediction requires versioned benchmark evidence and uncertainty reporting.
7. E-graphs, commutation, gate reordering, global-phase rewrites, and backend-aware optimization are deferred until their proof and evidence contracts are defined.

## Consequences

- The first QOpt implementation can safely generate inspectable proposals without claiming whole-circuit equivalence.
- QProof must add a contextual lifting layer before QOpt can materialize verified circuit rewrites.
- QOpt's core does not depend on QSim or QPlanner. Backend capability truth and execution planning remain owned by those components.
- Fewer operations are not treated as proof of faster execution.

## Related documents

- QOpt specification: ../specifications/qopt.md
- QProof specification: ../specifications/qproof.md
- QCI specification: ../specifications/qci.md
- QSim specification: ../specifications/qsim.md
- Platform roadmap: ../roadmap/roadmap.md
