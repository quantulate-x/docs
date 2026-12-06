# QOpt — Proof-Aware Circuit Optimization Specification

> **Status:** Proof-gated candidate generation, explicit fingerprint-selected application, and bounded QCI equality saturation are implemented. The pinned QProof v1 single-qubit identities (including T/Tdg) and controlled-SWAP involution/context theorem passed Lean build and axiom-audit CI in [QProof run #110](https://github.com/quosep/qproof/actions/runs/47614117562); exact-equivalence catalog metadata passed Rust checks in [QProof run #111](https://github.com/quosep/qproof/actions/runs/47614158381). The QOpt candidate generator and E-graph integration passed format, Clippy, and tests in [QOpt CI](https://github.com/quosep/qopt/actions/runs/47614205814). QOpt validates selected fingerprints against a fresh candidate-generation pass, rejects overlapping or metadata-destructive selections, and records rewrite and per-operation source provenance. The CLI exposes both explicit selection and automatic materialization through `quosep optimize apply`.  
> **Authority:** QCI 1.0 defines circuit semantics. QProof owns formal identity proofs. QOpt owns optimization candidate generation and cost reasoning.  
> **Implementation:** https://github.com/quosep/qopt

## 1. Responsibility and boundaries

QOpt analyzes a QCI circuit and proposes semantics-preserving transformations under an explicit proof contract. It does not define or reinterpret QCI gate semantics, execute circuits or own simulation backends (QSim), select execution backends (QPlanner), shrink failing circuits or invoke failure oracles (QShrink), or claim a transformation is proven merely because it passed sampled simulation tests.

Dependency direction:
- QOpt consumes QCI's public circuit model and validation contract.
- QOpt consumes the shared `quosep-qproof-catalog` Rust crate, which exports QProof's stable rule IDs, versions, ordered gate patterns, replacement symbols, theorem references, preconditions, and equivalence strength. QOpt MUST NOT maintain a separate copy of the rule table.
- QOpt does not depend on QSim or QPlanner for its core rewrite engine.
- A future cost adapter may consume versioned benchmark evidence without changing circuit semantics.

## 2. Core safety model

QOpt MUST distinguish three states:

1. **Candidate:** a syntactically applicable rewrite proposal exists.
2. **Local identity verified:** QProof contains a checked theorem for the local operator identity.
3. **Circuit-context verified:** a checked theorem establishes that applying the local identity in the declared QCI circuit context preserves the circuit's declared equivalence relation.

The pinned QProof revision formalizes arbitrary-width computational-basis states. Single-qubit rewrite rules preserve arbitrary surrounding sequences of supported single-qubit gates at any register position. Controlled-SWAP cancellation has a separate sequence-context theorem, with a deliberately narrower context domain. For single-qubit rewrites, QOpt may report circuit-context proof as Verified only when the **entire input circuit** satisfies all of these conditions:
- any positive number of qubits and zero classical bits;
- no required or optional feature declarations;
- every operation is a gate with exactly one target qubit (the target may differ between operations);
- every gate is one of I, X, Y, Z, H, S, Sdg, T, or Tdg;
- gates have no parameters; controls may be empty or contain positive/negative predicates, and QCI validation ensures each control is disjoint from its target.

This includes interleaved gates on different qubits before and after a rewritten adjacent pair. When the circuit contains any controls, QOpt selects the controlled-context theorem; otherwise it selects the uncontrolled embedded-context theorem. A controlled single-qubit candidate is recognized only when its adjacent pair has the same target and identical ordered control predicates, including positive and negative controls. The replacement retains those controls. QProof's single-qubit controlled theorem covers arbitrary supported controlled or uncontrolled single-qubit operations in the surrounding context. If the circuit falls outside the scope, context proof is Unavailable. If a caller-supplied, untrusted catalog carries copied theorem-reference strings, context proof remains Unverified. Local identity status is reported separately.

Controlled-SWAP cancellation is a separate rule: the adjacent pair must have the same ordered two-target list and identical ordered positive/negative control list, with targets distinct and controls disjoint from both targets. QOpt reports circuit-context proof as Verified only when the entire circuit consists of parameter-free QCI SWAP operations with no classical bits or feature declarations. The current Lean context theorem covers sequences of controlled-SWAP operations only; it does not prove the rewrite in a mixed-gate circuit. A matching pair in a mixed-gate circuit remains a Candidate with context proof Unavailable.

This does not establish arbitrary multi-qubit gate semantics. Parameterized rotations, CZ, mixed-gate controlled two-qubit contexts, measurement, reset, barriers, classical bits, and feature declarations remain outside the verified contexts. Controlled single-qubit gates are covered only under the identical-control pair precondition above. Controlled-SWAP cancellation is covered under arbitrary unitary-only QCI circuit contexts. Candidate generation remains proposal-only. Separately, the QCI E-graph adapter may materialize a new extracted circuit, but it admits a rewrite only when both local and whole-circuit proof statuses are Verified. The adapter never mutates the caller's input circuit.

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

The initial Rust implementation is in `quosep/qopt`. It validates the complete QCI circuit before scanning. The scanner considers adjacent operation-list entries only, emits candidates in left-to-right order, and never mutates the input.

The shared QProof catalog crate is pinned to QProof source commit `5cd86f3e3318fb7773fdac051e06f915060c7d61`. Each candidate carries the catalog revision, stable rule ID/version, local theorem reference, selected uncontrolled or controlled circuit-context theorem reference, original source indices, optional source operation IDs, and a replacement sequence with no invented operation IDs. Single-qubit candidate fingerprints use format v3. Controlled-SWAP cancellation fingerprints use format v4. Both are SHA-256 over the full ordered QCI circuit representation plus catalog revision, rule ID/version, theorem references, preconditions, and source indices; the single-qubit v3 payload also includes equivalence kind.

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
| phase.t.adjoint-inverse | T, Tdg | I |
| phase.t.adjoint-inverse | Tdg, T | I |
| controlled-swap.involution | controlled-SWAP, controlled-SWAP | (empty sequence) |

QOpt v1 applicability is intentionally narrow:
- both operations are adjacent in the QCI operation list;
- both are one-target gate operations;
- for single-qubit rules, target qubit IDs are equal; for controlled-SWAP, ordered target lists are identical and contain two distinct qubits;
- both operations have identical ordered control predicates (which may be empty, positive, or negative);
- neither operation has parameters;
- both source operations pass QCI validation;
- the exact rule ID/version is present in the supplied proof catalog.

The context-proof eligibility check is a separate whole-circuit scan. For single-qubit rules it checks the supported one-qubit gate language above. For controlled-SWAP and single-qubit pair rules, it requires a valid unitary-only QCI circuit; arbitrary gate kinds may surround the pair. It does not widen local candidate matching and does not infer support from only the two rewritten operations.

QOpt MUST NOT commute operations, reorder targets, cross barriers, cross measurement/reset, or infer control-flow equivalence in v1. The controlled-SWAP matcher conservatively requires identical ordered targets even though the mathematical SWAP permutation is symmetric. It MUST NOT match a pattern based only on gate names while ignoring targets, controls, parameters, or operation ordering.

The replacement is a local candidate sequence, not yet a whole-circuit rewrite. The controlled-SWAP rule has an empty replacement sequence and deletes the adjacent pair. QOpt does not add an identity-elimination rule unless QProof provides an appropriate verified rule.

## 4. Candidate generation and determinism

The first strategy is a deterministic left-to-right scan of adjacent operation pairs. It emits every applicable candidate in source order and does not mutate the input circuit. Candidate generation is pure and repeatable for the same circuit and proof-catalog revision.

QOpt also provides a bounded equality-saturation adapter at `quosep_qopt::egraph::qci::optimize_qci_circuit`. It constructs an E-graph from the QCI circuit, repeatedly generates candidates from the pinned QProof catalog, admits only candidates whose local and circuit-context proof statuses are both Verified, and extracts a representative using a caller-selected structural cost model. E-node, e-class, and iteration limits are explicit; exhausting a limit is reported and MUST NOT be described as saturation or global optimality. The current adapter supports gate-count and two-qubit-gate-count costs. It refuses rewrites that would collapse operations carrying QCI operation IDs. The caller's original circuit is never mutated.

## 5. Explicit candidate selection and application

The caller MUST be able to apply one or more explicitly selected candidates without applying unselected candidates.

- Selection uses the full candidate fingerprint (32 bytes, rendered as 64 lowercase hexadecimal characters in CLI output), not a transient list index.
- Before application, QOpt MUST regenerate candidates for the exact input circuit using the pinned trusted QProof catalog and resolve every requested fingerprint against that fresh result.
- A fingerprint that does not resolve, appears more than once, or belongs to a candidate whose local or circuit-context proof status is not `Verified` MUST be rejected.
- The selected source operation ranges MUST be pairwise disjoint. Any overlap MUST reject the complete selection; QOpt MUST NOT silently drop one candidate or choose an arbitrary winner.
- Application MUST preserve the input circuit and return a distinct output circuit.
- A selected rewrite that would discard a source operation ID MUST be rejected unless a future explicit ID-preservation policy defines how those identifiers map to replacement operations.
- An empty selection MUST return an unchanged circuit.
- The result MUST report the exact applied candidate fingerprints, rule IDs, source operation indices, and output-operation provenance.

The CLI exposes repeated `--candidate <fingerprint>` arguments on `quosep optimize apply`. When at least one is supplied, only those candidates are applied. When none is supplied, the CLI retains the automatic bounded equality-saturation behavior. `quosep optimize propose` MUST print fingerprints in a copyable 64-character hexadecimal representation.

## 6. Provenance

QOpt MUST retain the ordered source op_id values for every candidate. It MUST NOT invent or rewrite source operation IDs during proposal generation.

The implemented QCI E-graph adapter emits an explicit provenance map for every extracted output operation: original input operation indices, and (when introduced by a rewrite) the stable rule ID and candidate fingerprint. It also returns an ordered list of accepted rewrite records with source indices and replacement counts. Operations carrying IDs are not rewritten, so their identifiers are never silently discarded. QCI operation IDs remain identifiers, not semantic operands.

## 7. Cost model and uncertainty

The current cost models are structural only:
- gate-count cost;
- two-qubit-gate-count cost.

The adapter reports extracted cost, accepted rewrite count, saturation stop reason, iteration count, graph sizes, and provenance. These are structural measurements, not runtime predictions or speedup claims.

Any future runtime estimate MUST identify:
- cost-model ID and version;
- backend/device scope;
- benchmark dataset revision and workload class;
- predicted value and units;
- uncertainty or confidence interval;
- assumptions and missing features.

QOpt MUST NOT claim that fewer gates are necessarily faster on every backend. Backend selection remains QPlanner's responsibility; QSim remains the source of backend capability truth.

## 8. Interfaces and errors

The public API should expose:
- OptimizationRequest with strategy and proof-catalog selection;
- candidate-generation results with rule identity, theorem references, source indices/IDs, replacement sequence, proof statuses, and fingerprints;
- QCI E-graph results with the extracted circuit, extraction cost, saturation report, accepted rewrite records, and per-output-operation provenance;
- structured rejection reasons for unsupported patterns, absent rules, rule-version mismatch, missing theorem references, and unavailable circuit-context proofs.

A missing or stale proof-catalog entry is a rejection, not a warning that permits application. Unknown future QCI operations/features must be preserved and must prevent unsafe pattern matching where their semantics could matter.

## 9. Non-goals

The initial implementation does not provide:
- arbitrary n-qubit mixed-gate whole-circuit equivalence proofs (the restricted single-qubit context subset and SWAP-only controlled-SWAP sequence context are verified);
- arbitrary commutation or gate reordering;
- global-phase rewrites;
- rewrites where the adjacent gates have different control predicates;
- measurement/reset/dynamic-control rewrites;
- controlled-SWAP cancellation inside mixed-gate circuits;
- arbitrary proof rules not present in the pinned catalog;
- backend runtime prediction;
- automatic backend selection or execution.

These require separately specified semantics, proof obligations, and evidence.
