# ADR 0007: QProof as a Shared Formal Verification Foundation

- **Status:** Accepted
- **Date:** 2026-12-05
- **Scope:** QProof, QCI, QOpt, QShrink, QSim, QCUDA, QPlanner, and future platform components

## Context

QProof began with rewrite identities consumed by QOpt, but formal semantics and proven properties are useful across the platform. QShrink can use proven equivalence-preserving transformations as an additional reduction family. QCI can use formal semantics as a reference for its normative IR contract. QSim and QCUDA can use the same semantics to define differential and refinement obligations. QPlanner and QOrchestrator can eventually formalize selected policy and state-machine invariants.

These uses must not blur the distinction between a mathematical theorem, an implementation conformance test, and an observed runtime outcome. A Lean theorem proves a statement about its formal model. It does not, by itself, prove that a Rust or CUDA implementation conforms to that model.

## Decision

1. **QProof is platform-wide.** QProof owns formal mathematical definitions, semantic models, reusable lemmas, invariant statements, and versioned theorem evidence. QOpt is one consumer, not its exclusive purpose.
2. **No mandatory Lean runtime dependency.** Rust components MUST NOT need to start Lean or load Mathlib to use already-reviewed proof evidence during ordinary execution.
3. **Evidence is scoped and versioned.** A consumer MUST retain the QCI semantic version, proof/catalog revision, stable theorem or rule identifier, exact preconditions, and equivalence/property being claimed.
4. **Evidence states remain explicit.** A consumer may report Verified only when the exact theorem is audited and the consumer has checked every formal precondition and the QCI-to-model mapping required by that theorem. Unsupported scope is Unavailable; caller-supplied or stale evidence is Unverified or Rejected, never silently trusted.
5. **QShrink gains a proof-aware extension, not a replacement for its oracle.** A future optional reduction family may apply QProof-backed equivalence-preserving local rewrites. A candidate is accepted only if (a) the relevant theorem's preconditions are satisfied, and (b) the caller's failure oracle still returns FAIL. The theorem establishes the declared semantic relation; the oracle independently establishes reproduction of the target failure. Neither result substitutes for the other.
6. **Ordinary deletion remains oracle-defined.** Deleting an operation or qubit generally changes circuit semantics and is not covered by a local equivalence theorem. Such reductions continue to rely on the failure oracle unless a separate, explicitly modeled observable-preservation theorem justifies them.
7. **QSim/QCUDA integration begins with conformance and differential obligations.** Formal models may define expected gate/state-transition behavior, but backend correctness requires an explicit implementation-to-model refinement argument or independent conformance evidence. Passing differential tests alone is not a Lean proof.
8. **Other consumers are incremental.** QCI semantics/conformance, QPlanner policy invariants, and QOrchestrator state-machine invariants may be formalized when their contracts are stable. No component is required to import the Lean toolchain merely because it consumes a proof-backed contract.

## QShrink proof-aware reduction contract

The initial QShrink extension SHOULD use the existing exact-equivalence QProof v1 rewrite rules as a separate candidate generator. For example, adjacent identical Pauli gates may be replaced by identity/removal, and adjacent S gates may be replaced by Z. A generated candidate must preserve the original circuit's formal operator under the rule's exact preconditions, then pass the existing failure oracle before acceptance.

The initial integration is limited to the exact arbitrary-width single-qubit gate subset already proved by QProof: I/X/Y/Z/H/S/Sdg, with optional target-disjoint positive/negative controls. A controlled pair must have the same target and identical ordered control predicates. T/Tdg, rotations, CZ/SWAP, measurement, reset, barriers, dynamic classical control, and unmodeled features are not covered by these theorems. QShrink MUST report such proof-backed reductions as unavailable rather than infer equivalence.

The implementation MUST keep ordinary deletion and proof-backed rewriting distinguishable in its trace and result metadata. A proof-backed rewrite is not accepted merely because its theorem applies; the failure oracle must still reproduce FAIL. Conversely, an oracle FAIL does not establish semantic equivalence.

## Consequences

- QProof becomes a shared platform capability rather than an optimizer-specific library.
- QShrink can gain semantic-preservation-aware transformations without changing the meaning of its existing FAIL/PASS/INCONCLUSIVE contract.
- QOpt and QShrink can share the same stable rule identities and theorem references, while retaining separate candidate/application policies.
- Formal model coverage can expand incrementally to multi-qubit gates, measurement, reset, noise, and dynamic control.
- Cross-repository QCI-to-Lean conformance remains a required engineering task before claiming implementation-level verification.

## Related documents

- QProof specification: ../specifications/qproof.md
- QShrink specification: ../specifications/qshrink.md
- QOpt specification: ../specifications/qopt.md
- QCI specification: ../specifications/qci.md
- Platform architecture: ../architecture/overview.md
- Platform roadmap: ../roadmap/roadmap.md
