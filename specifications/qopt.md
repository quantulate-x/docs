# QOpt — Proof-Aware Circuit Optimization Specification

> **Status:** Proposal-only Rust candidate generator implemented. Its pinned QProof v1 local identities and arbitrary-width uncontrolled/controlled single-qubit circuit-context theorems passed Lean build and axiom-audit CI in [run 47478814844](https://github.com/quantulate-x/qproof/actions/runs/47478814844). QOpt's controlled-context integration, including positive/negative controls, matching-control candidate generation, and mismatched-control rejection, passes formatting, Clippy with warnings denied, and all 9 tests in [run 47479363742](https://github.com/quantulate-x/qopt/actions/runs/47479363742).  
> **Authority:** QCI 1.0 defines circuit semantics. QProof owns formal identity proofs. QOpt owns optimization candidate generation and cost reasoning.  
> **Implementation:** https://github.com/quantulate-x/qopt

## 1. Responsibility and boundaries

QOpt analyzes a QCI circuit and proposes semantics-preserving transformations under an explicit proof contract. It does not define or reinterpret QCI gate semantics, execute circuits or own simulation backends (QSim), select execution backends (QPlanner), shrink failing circuits or invoke failure oracles (QShrink), or claim a transformation is proven merely because it passed sampled simulation tests.

Dependency direction:
- QOpt consumes QCI's public circuit model and validation contract.
- QOpt consumes the shared `quantulate-x-qproof-catalog` Rust crate, which exports QProof's stable rule IDs, versions, ordered gate patterns, replacement symbols, theorem references, preconditions, and equivalence strength. QOpt MUST NOT maintain a separate copy of the rule table.
- QOpt does not depend on QSim or QPlanner for its core rewrite engine.
- A future cost adapter may consume versioned benchmark evidence without changing circuit semantics.

## 2. Core safety model

QOpt MUST distinguish three states:

1. **Candidate:** a syntactically applicable rewrite proposal exists.
2. **Local identity verified:** QProof contains a checked theorem for the local operator identity.
3. **Circuit-context verified:** a checked theorem establishes that applying the local identity in the declared QCI circuit context preserves the circuit's declared equivalence relation.

The pinned QProof revision formalizes arbitrary-width computational-basis states and proves that each v1 rewrite preserves arbitrary surrounding sequences of embedded single-qubit gates at any register position. QOpt may report circuit-context proof as Verified only when the **entire input circuit** satisfies all of these conditions:
- any positive number of qubits and zero classical bits;
- no required or optional feature declarations;
- every operation is a gate with exactly one target qubit (the target may differ between operations);
- every gate is one of I, X, Y, Z, H, S, or Sdg;
- gates have no parameters; controls may be empty or contain positive/negative predicates, and QCI validation ensures each control is disjoint from its target.

This includes interleaved gates on different qubits before and after a rewritten adjacent pair. When the circuit contains any controls, QOpt selects the controlled-context theorem; otherwise it selects the uncontrolled embedded-context theorem. A controlled candidate is recognized only when its adjacent pair has the same target and identical ordered control predicates, including positive and negative controls. The replacement retains those controls. QProof's controlled theorem covers arbitrary supported controlled or uncontrolled operations in the surrounding context. If the circuit falls outside the scope, context proof is Unavailable. If a caller-supplied, untrusted catalog carries copied theorem-reference strings, context proof remains Unverified. Local identity status is reported separately.

This does not establish arbitrary multi-qubit gate semantics. Parameterized gates, T/Tdg, rotations, CZ/SWAP, measurement, reset, barriers, classical bits, and feature declarations remain outside the verified context subset. Controlled single-qubit gates are covered only under the identical-control pair precondition above. QOpt remains proposal-only: it returns candidates and proof references but does not commit them into a replacement circuit, even when both proof statuses are Verified.

Every candidate MUST include:
- stable rule ID and rule version;
- theorem reference and proof-catalog revision;
- source operation IDs in original order;
- exact replacement operation sequence;
- applicability preconditions;
- local proof status and circuit-context proof status;
- deterministic candidate ID/fingerprint.

Only exact operator equality is accepted for the initial rule set. Global-phase equivalence is not a default optimization relation.

## 2.1 Implemented candidate-generation contract

The initial Rust implementation is in `quantulate-x/qopt`. It validates the complete QCI circuit before scanning. The scanner considers adjacent operation-list entries only, emits candidates in left-to-right order, and never mutates the input.

The shared QProof catalog crate is pinned to QProof source commit `41052b302702683631adcfedce1253d2185d2e20`. Each candidate carries the catalog revision, stable rule ID/version, local theorem reference, selected uncontrolled or controlled circuit-context theorem reference, original source indices, optional source operation IDs, and a replacement sequence with no invented operation IDs. Fingerprint format version 3 is SHA-256 over the full ordered QCI circuit representation plus catalog revision, rule ID/version, both circuit-context theorem references, preconditions, equivalence kind, and source indices.

Missing rules, version mismatches, missing theorem references, and non-exact equivalence descriptors are rejected explicitly. The implementation does not accept a candidate based only on a gate-name match. Only the built-in catalog pinned to the audited QProof revision is trusted as local proof evidence; caller-supplied catalogs are marked Unverified even if they copy the same rule IDs and theorem-reference strings.

## 3. Initial rule set

The initial local candidate set is obtained from the canonical shared QProof v1 catalog:

| Rule ID | Input pattern | Replacement |
|---|---|---|
| pauli.x.involution | X, X | I |
| pauli.y.involution | Y, Y | I |
| pauli.z.involution | Z, Z | I |
| phase.s.adjoint-inverse | S, Sdg | I |
| phase.s.adjoint-inverse | Sdg, S | I |
| phase.s.square-z | S, S | Z |
| hadamard.involution | H, H | I |

QOpt v1 applicability is intentionally narrow:
- both operations are adjacent in the QCI operation list;
- both are one-target gate operations;
- target qubit IDs are equal;
- both operations have identical ordered control predicates (which may be empty, positive, or negative);
- neither operation has parameters;
- both source operations pass QCI validation;
- the exact rule ID/version is present in the supplied proof catalog.

The context-proof eligibility check is a separate whole-circuit scan. It does not widen local candidate matching and does not infer support from only the two rewritten operations.

QOpt MUST NOT commute operations, reorder targets, cross barriers, cross measurement/reset, or infer control-flow equivalence in v1. It MUST NOT match a pattern based only on gate names while ignoring targets, controls, parameters, or operation ordering.

The replacement is a local candidate sequence, not yet a whole-circuit rewrite. QOpt does not add an identity-elimination rule unless QProof provides an appropriate verified rule.

## 4. Candidate generation and determinism

The first strategy is a deterministic left-to-right scan of adjacent operation pairs. It emits every applicable candidate in source order and does not mutate the input circuit. Candidate generation is pure and repeatable for the same circuit and proof-catalog revision.

No e-graph or equality-saturation engine is required for the MVP. Such machinery may be considered only after local candidate generation, proof gating, provenance, and cost accounting are stable and benchmarks show a concrete benefit.

## 5. Provenance

QOpt MUST retain the ordered source op_id values for every candidate. It MUST NOT invent or rewrite source operation IDs during proposal generation.

If a future application phase materializes a new circuit, it must emit an explicit provenance map from each output operation to the source operation IDs and rule application that produced it. QCI operation IDs remain identifiers, not semantic operands.

## 6. Cost model and uncertainty

The MVP reports structural deltas only:
- operation count before/after the proposed local replacement;
- gate count before/after;
- per-gate histogram delta.

These are structural measurements, not runtime predictions or speedup claims.

Any future runtime estimate MUST identify:
- cost-model ID and version;
- backend/device scope;
- benchmark dataset revision and workload class;
- predicted value and units;
- uncertainty or confidence interval;
- assumptions and missing features.

QOpt MUST NOT claim that fewer gates are necessarily faster on every backend. Backend selection remains QPlanner's responsibility; QSim remains the source of backend capability truth.

## 7. Interfaces and errors

The public API should expose:
- OptimizationRequest with strategy and proof-catalog selection;
- OptimizationResult with candidates, source provenance, structural deltas, and diagnostics;
- structured rejection reasons for unsupported patterns, absent rules, rule-version mismatch, missing theorem references, and unavailable circuit-context proofs.

A missing or stale proof-catalog entry is a rejection, not a warning that permits application. Unknown future QCI operations/features must be preserved and must prevent unsafe pattern matching where their semantics could matter.

## 8. Non-goals

The initial implementation does not provide:
- arbitrary n-qubit whole-circuit equivalence proofs (the restricted one-qubit QCI context subset is verified);
- arbitrary commutation or gate reordering;
- global-phase rewrites;
- rewrites where the adjacent gates have different control predicates;
- measurement/reset/dynamic-control rewrites;
- e-graphs or equality saturation;
- backend runtime prediction;
- automatic backend selection or execution.

These require separately specified semantics, proof obligations, and evidence.
