# ADR 0004: QProof Exact Gate Semantics Baseline

- **Status:** Accepted
- **Date:** 2026-12-04
- **Scope:** QProof, QOpt, QCI 1.0 formal semantics

## Context

QProof is an empty planned repository. Phase 3 needs a deliberately small formal foundation before QOpt can rely on rewrite rules. The project must distinguish exact operator equality from equality up to global phase, and it must not confuse proof of a sampled simulator result with proof of an algebraic identity.

## Decision

1. QProof formalizes exact single-qubit operators as complex 2×2 matrices.
2. The initial gate set is I, X, Y, Z, H, S, and Sdg, matching the QCI 1.0 matrix convention.
3. The initial exact identities are Pauli involutions, S/Sdg inverse, S squared equals Z, and H involution.
4. Exact matrix equality and unit-modulus global-phase equality are separate predicates. The latter is not a default rewrite relation.
5. Each exported rule has a stable ID, integer version, theorem reference, preconditions, and equivalence strength.
6. Lean 4.36.0 and a fixed Mathlib4 commit are pinned. Lean kernel checking is the proof validation boundary.
7. QProof does not depend on QCI's Rust crate or QSim. QOpt consumes proof metadata through documented rule references.

## Consequences

- The initial formalization is intentionally limited to one-qubit identities; no multi-qubit, controlled-gate, measurement, or arbitrary-circuit claims are made.
- A Mathlib dependency is accepted because complex-number and matrix semantics are core to the chosen formal model. Its exact commit is pinned for reproducibility.
- A passing Lean build validates the proof terms against the pinned kernel and imported declarations, not the completeness of the physical model.
- Future extensions must define tensor composition and contextual soundness before applying local rules to arbitrary circuits.

## Related documents

- QProof specification: ../specifications/qproof.md
- QCI 1.0 specification: ../specifications/qci.md
- Platform roadmap: ../roadmap/roadmap.md
