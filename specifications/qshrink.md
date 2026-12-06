# QShrink — Quantum Circuit Shrinking Specification

> **Status:** MVP contract v0.4; opt-in QProof-backed reduction integration, including arbitrary-context controlled-SWAP and single-qubit rewrites, CI-verified in [QProof CI](https://github.com/quosep/qproof/actions/runs/47614882879) and [QShrink CI](https://github.com/quosep/qshrink/actions/runs/47615349299).  
> **Authority:** Subordinate to [Platform Direction](../vision/platform-direction.md), [Platform Architecture](../architecture/overview.md), and [QCI](../specifications/qci.md).  
> **Implementation status:** Synchronous Rust MVP, opt-in QProof-backed exact-equivalence rewrites, and opt-in output-directed causal-cone analysis/candidate reduction are implemented for the supported QCI 1.0 straight-line core. Causal-cone candidates remain subject to QCI validation and the caller-owned FailureOracle.

## 1. Purpose

QShrink reduces a QCI circuit while preserving a caller-defined failure predicate. The current MVP targets only the implemented QCI 1.0 straight-line core (`Gate`, `Measure`, `Reset`, and `Barrier`). It is not a general circuit compressor, a quantum-state compression algorithm, or a simulator. It is intended for debugging failures in parsers, compilers, optimizers, simulators, resource estimators, and cross-backend comparisons.

It does not decide independently what counts as a bug. The caller supplies the failure oracle and the shrinker preserves the oracle's reported failure.

## 2. Input contract

A shrink request contains:

- a structurally valid QCI 1.0 circuit;
- a caller-owned failure oracle;
- an explicit reduction configuration, including an opt-in QProof rewrite operator (disabled by default);
- execution limits (oracle-call budget, wall-time budget, and cancellation);
- the implementation's versioned deterministic candidate-ordering algorithm;
- optional caller-supplied oracle identity/version/configuration metadata;
- an optional inconclusive retry count.

The oracle owns backend/process setup, seeds, tool versions, and any environment-specific configuration. QShrink records caller-supplied oracle identity/configuration metadata but does not inspect or mutate the oracle's configuration. The initial API is synchronous and sequential; parallel oracle calls are deferred.

The oracle returns one of three outcomes:

- **FAIL:** the target failure is reproduced. This is the only outcome accepted as preserving the failure.
- **PASS:** the target failure is not reproduced.
- **INCONCLUSIVE:** the oracle could not reliably determine whether the failure was reproduced (timeout, infrastructure error, nondeterministic result outside policy, etc.).

An inconclusive candidate must never be treated as a preserved failure. The oracle contract must state whether it is deterministic. For nondeterministic or timing-sensitive failures, the request must define repetition and acceptance policy. QShrink v0.3 records the configured retry count and the final per-candidate verdict; a complete per-attempt observation transcript is deferred.

The oracle may wrap an external tool or process. QShrink does not require a built-in simulator.

## 3. Reduction operators

The planned reduction families are:

1. **Operation deletion:** remove one operation at a time.
2. **Contiguous range deletion:** remove a contiguous sequence as a search acceleration; it is not a separate atomic operator for the MVP minimality guarantee.
3. **Unused-qubit removal:** remove one unreferenced qubit and consistently decrement every greater qubit index.
4. **Parameter simplification:** move numeric parameters toward a declared set of simpler values.
5. **Operand simplification:** simplify controls only when the resulting candidate remains structurally valid.

Operation deletion, contiguous-range search, and unused-qubit removal are in the initial MVP. An optional QProof-backed semantic rewrite family is implemented for the currently verified subset. Output-directed causal-cone analysis and an opt-in causal-cone candidate reduction pass are also implemented for the supported QCI 1.0 straight-line core; this is a conservative pre-pass, not a replacement for the ordinary shrink operators or the FailureOracle. The current QCI core has no structured `if` operation or condition-expression model, so block deletion and output/condition reduction are not MVP features. Parameter simplification and broader operand rewrites remain deferred. Every proposed candidate is checked with QCI validation before the oracle is called.

Every candidate generator must be deterministic under a fixed request configuration and declare its preconditions. The shrinker validates every generated candidate before invoking the oracle.

### 3.1 Causal-cone analysis and candidate reduction

The implementation exposes `analyze_causal_cone` and `shrink_with_causal_cone`. The caller must explicitly select observable final quantum wires and/or classical result bits through `CausalConeOutputs`; the analyzer does not infer the program's output contract.

For the currently supported QCI 1.0 straight-line core, the backward analysis:

- follows gate target and control dependencies;
- connects live classical outputs to their measurement operations and measured quantum wires;
- treats reset as a dependency boundary because the post-reset state is independent of the incoming quantum state;
- retains barriers that touch live wires, treating an empty barrier operand list as referring to every declared qubit;
- returns the entire circuit with `complete = false` when required or optional feature metadata is present, because those feature semantics are outside the analyzer's model.

The returned `CausalCone` contains sorted operation, qubit, and classical-bit indices. Its `complete` flag means only that this implementation encountered no declared unsupported feature within its modeled QCI subset; it is **not** a QProof theorem, a proof of equivalence, or a guarantee that the caller's failure predicate is preserved. `reduced_circuit` preserves register sizes and indices and merely constructs a candidate.

`shrink_with_causal_cone` evaluates the original circuit first, proposes the cone-reduced candidate, and accepts it only when the same caller-owned FailureOracle returns `FAIL`. `PASS` rejects that pre-pass candidate and continues ordinary shrinking from the original circuit. An unresolved `INCONCLUSIVE` stops the run conservatively as incomplete. QCI structural validation still precedes oracle evaluation. The normal final atomic-minimality check remains responsible for the reported 1-minimality guarantee; causal-cone pre-reduction does not expand the atomic neighborhood used by that guarantee.

The analysis is not currently modeled for feature-declared circuits or dynamic classical control. Callers must supply a correct output contract. FailureOracle re-evaluation is mandatory even when `complete` is true. Measurement/reset/barrier handling here is dependency analysis only and must not be confused with formal semantic verification.

### 3.2 Proof-aware semantic rewrite reduction

QProof is a shared formal verification foundation, not a QOpt-only service. QShrink may consume the same versioned exact-equivalence rewrite rules as QOpt as an optional reduction family.

This family is distinct from deletion:

- A proof-backed rewrite replaces a local gate sequence with another sequence whose exact operator is proven equal under explicit QProof preconditions.
- The initial local rule subset includes QProof's verified arbitrary-width single-qubit language: I/X/Y/Z/H/S/Sdg/T/Tdg, optionally with target-disjoint positive/negative controls. The local identity theorems lift through arbitrary before/after state transformations; QShrink's QCI bridge conservatively requires the complete circuit to contain only validated unitary gate operations, with no classical bits or feature declarations. T/Tdg inverse candidates are supported in both orders.
- A controlled single-qubit pair must have the same target and identical ordered control predicates. The replacement must preserve those predicates.
- Controlled-SWAP cancellation is also supported: the adjacent `Gate::Swap` operations must have identical ordered target pairs and identical ordered positive/negative control lists, with targets distinct and controls disjoint from both targets. Its context theorem accepts arbitrary before/after quantum-state transformations, so QShrink permits any valid unitary-only QCI circuit context (gate operations only, without measurement/reset/barrier/classical bits/feature declarations). Mixed gate kinds may surround the pair. The replacement is an empty operation sequence (deletion of the pair).
- The rewrite candidate must pass QCI structural validation, satisfy the theorem preconditions, and still return FAIL from the caller's failure oracle before it is accepted.
- The trace must distinguish proof-backed rewrites from ordinary operation/range deletion and record the QProof catalog revision, pinned source revision, stable rule ID/version, theorem reference, and proof applicability result. Proof rewrites that would discard source operation IDs are skipped. `ShrinkResult` also reports whether the proof context was Verified or Unavailable and records catalog provenance whenever the operator is enabled.

The proof and failure oracle answer different questions. QProof establishes semantic equivalence in the formal model. The failure oracle establishes that the particular target failure is still reproduced. A theorem match alone MUST NOT accept a candidate, and an oracle FAIL alone MUST NOT be described as a semantic-equivalence proof.

Ordinary operation deletion and unused-qubit removal generally change circuit semantics; they remain governed by the failure oracle and MUST NOT inherit a proof status from an unrelated local rewrite theorem. A proof-backed rewrite is not a promise that a bug will survive: it is only a candidate transformation, and the oracle remains authoritative for failure preservation.

The implementation exposes `proof_rewrite_candidates` and an opt-in `ReductionOperators::proof_rewrites` flag, disabled by default to preserve existing behavior. Enabling it advances the shrink algorithm version to 4; the circuit fingerprint format remains separately versioned. It consumes the shared `quosep-qproof-catalog` Rust crate pinned to QProof source commit `3ec839aac53214cc8e818aa6cec03d0d3b8f782a`; no Lean runtime is loaded. The arbitrary-context Lean declarations, build, and axiom audit passed in [QProof CI](https://github.com/quosep/qproof/actions/runs/47614882879), and QShrink formatting, Clippy, and tests passed in [QShrink CI](https://github.com/quosep/qshrink/actions/runs/47615349299). Before candidates are emitted, the complete circuit must be a validated unitary-only QCI gate sequence; measurement, reset, barriers, dynamic classical control, classical bits, and feature declarations remain outside the proof-backed context bridge. Rotations, CZ, and other unitary gates may surround a local rewrite, but are not themselves local rewrite patterns in the current catalog. Cross-repository QCI Rust-to-Lean state-vector conformance checks remain future work.

## 4. Algorithm and minimization guarantee

The implementation may use delta debugging (including hierarchical chunk reduction), greedy passes, or other algorithms. The algorithm and ordering must be recorded so a run can be reproduced.

The completion guarantee is:

**1-minimal relative to the enabled atomic reduction operators and the supplied oracle.**

The atomic neighborhood consists of (a) deleting any one operation, (b) removing any one currently unreferenced qubit, and (c) when `proof_rewrites` is enabled and the circuit is in a supported QProof context, applying any one applicable proof-backed adjacent-pair rewrite, including controlled-SWAP pair cancellation. The optional causal-cone pass is a pre-reduction candidate generator, not an additional atomic neighbor; a completed result still requires the full final atomic verification pass described here. Contiguous-range deletion is only a search strategy that composes operation deletions; it does not weaken or replace the final atomic verification pass. Before reporting 1-minimality, QShrink MUST check every enabled atomic candidate from the final circuit, including proof-backed rewrite candidates when that operator is enabled. If any such candidate returns INCONCLUSIVE after the configured retry policy, the result MUST be incomplete, not 1-minimal. This does not imply:
- globally minimum gate count or qubit count;
- minimum under reduction operators that were disabled or not implemented;
- minimum under a different oracle, retry policy, or execution environment;
- a unique result independent of reduction order.

If the budget expires, cancellation occurs, or the final atomic verification has an unresolved INCONCLUSIVE outcome, return the best known FAIL candidate and report the result as **incomplete**. Never label an interrupted or partially verified result 1-minimal. The initial circuit MUST be evaluated first; if it does not return FAIL, shrinking MUST stop without claiming a preserved failure.

## 5. Correctness and identity

- Every candidate must pass QCI validation before the oracle is invoked.
- Only a candidate with oracle outcome FAIL may replace the current best result.
- The original request and oracle configuration must remain immutable during a run.
- Candidate identity should use a canonical representation/digest whose version and canonicalization rules are recorded.
- Reduction traces must identify the operator, candidate identity, oracle outcome, and acceptance/rejection.
- QShrink preserves the oracle predicate, not an independently inferred notion of semantic equivalence.
- If the target failure depends on nondeterministic scheduling, hardware, timing, or resource pressure, the environment and acceptance policy must be part of the recorded request.

## 6. Result format

A completed or interrupted result should include:

- original and final circuit identities;
- original and final qubit and operation counts;
- QCI version and canonicalization version;
- oracle identity/version and configuration digest;
- baseline and final oracle outcomes, plus the configured retry count;
- reduction operators enabled and algorithm/order;
- accepted/rejected/inconclusive candidate counts;
- elapsed time and oracle-call count;
- budget/cancellation/termination reason;
- minimization status and exact guarantee;
- optional reduction trace and diagnostic attachments.

The output must distinguish “a smaller failing candidate was found” from “the configured 1-minimality pass completed.”

## 7. Scale and performance claims

QShrink should be designed to handle large sparse circuits and should be evaluated across varied logical widths, operation counts, and circuit structures. The documentation does not prescribe a fixed size target or promise that every large input can be reduced quickly.

Performance depends on circuit structure, candidate validity cost, oracle cost, reduction ordering, and failure locality. The project must not promise a fixed reduction ratio or a predetermined tiny output.

Benchmarks must report input/output size, reduction operators, oracle cost and calls, runtime, memory, environment, and minimization status.

## 8. MVP and exit criteria

The first MVP should contain:

1. A synchronous, sequential API over the QCI 1.0 Rust `Circuit` type.
2. A caller-owned pluggable oracle interface with FAIL/PASS/INCONCLUSIVE outcomes.
3. Operation deletion and contiguous-range search.
4. Removal of one unreferenced qubit with consistent index remapping.
5. Deterministic candidate ordering and optional reduction trace.
6. Oracle-call/time budgets and cancellation.
7. Explicit baseline, incomplete, and 1-minimal result states.
8. Regression tests for preserved failures, removed failures, invalid candidates, and inconclusive outcomes.

**MVP exit criteria:** for deterministic fixtures, QShrink returns a valid smaller circuit that still reproduces the failure. When it reports completion, every enabled single-step reduction has been checked under the configured oracle policy. Budget-limited runs return the best known failing circuit without overstating minimization.


## 9. MVP API contract

The public API is synchronous and sequential so that oracle ordering and trace order are explicit. The oracle is caller-owned and is never constructed, configured, or executed by a hidden QSim dependency.

The Rust API should expose the following conceptual contract (names may be refined during implementation without changing the behavior):

```rust
pub trait FailureOracle {
    fn evaluate(&mut self, candidate: &Circuit) -> OracleOutcome;
}

pub enum OracleOutcome {
    Fail,
    Pass,
    Inconclusive { reason: String },
}

pub fn shrink(
    request: ShrinkRequest<'_>,
) -> Result<ShrinkResult, ShrinkError>;
```

- The request borrows the original circuit, a mutable caller-owned oracle, and an optional cancellation flag; it owns a run configuration that is not mutated during execution.
- The run configuration contains the enabled operators, maximum oracle calls, optional wall-time limit, inconclusive retry count, trace mode, and optional opaque oracle metadata (ID, version, and configuration fingerprint).
- The baseline circuit is evaluated before any reduction. A baseline PASS or INCONCLUSIVE result does not produce a successful shrink result.
- Oracle calls are sequential in deterministic candidate order. No speculative or parallel calls are made in the MVP.
- Every candidate is structurally validated before evaluation. Invalid candidates are recorded as rejected without consuming an oracle call.
- Only FAIL candidates replace the best-known circuit. PASS and unresolved INCONCLUSIVE candidates never do.
- A result distinguishes baseline failure confirmation, completed 1-minimality, and incomplete termination. It includes machine-readable termination, algorithm/fingerprint versions, original/final fingerprints and sizes, oracle-call and candidate-outcome counts, elapsed time, the effective configuration, and the optional trace.
- Cancellation is cooperative. It is checked before and after each oracle call, but an in-flight call is not forcibly interrupted by QShrink; the caller controls any process-level timeout. The wall-time limit is likewise checked before and after calls.
- Optional oracle identity/version/configuration metadata is supplied by the caller and copied into the result. QShrink does not serialize oracle objects or require a built-in simulator.

The initial Rust implementation exposes the conceptual contract above. Its algorithm version and fingerprint version are returned with the result. Fingerprint version 1 uses SHA-256 over the QCI fields in stored order, including version, qubit/classical-bit counts, feature declarations, ordered operations, operands, parameters (binary64 bit patterns), controls, and operation IDs. This digest identifies a concrete circuit representation; it is not a semantic-equivalence proof and is not a wire format. The trace stores candidate fingerprints, reduction kind, oracle outcome, and acceptance. This specification does not require JSON or Serde.


### 9.1 Deterministic algorithm version 1

The initial implementation reports `algorithm_version = 1` and uses this fixed order:

1. Evaluate the original circuit.
2. Perform contiguous-range deletion. Start with granularity 2; divide the current operation sequence into contiguous chunks of size `ceil(operation_count / granularity)`; test chunks from left to right. After an accepted deletion, reduce granularity by one (minimum 2) and restart. If no chunk is accepted, double granularity up to the operation count. Stop when every single-operation chunk has been tried without an accepted reduction.
3. Verify the atomic neighborhood to a fixed point. Try deleting one operation at a time in increasing current index order. On the first FAIL, accept it and restart this step. Once no operation deletion is accepted, try removing one currently unreferenced qubit at a time in increasing qubit-ID order. On the first FAIL, accept it and restart from operation deletion. Repeat until neither atomic family changes the circuit.
4. If any atomic candidate remains INCONCLUSIVE after retries, return INCOMPLETE. Otherwise return ONE-MINIMAL.

An empty QCI barrier operand list refers to all declared qubits, so a circuit containing such a barrier has no unused qubit candidates until the barrier itself is removed by the oracle-preserving operation-deletion search.

## 9.2 Differential-test integration boundary

QShrink remains implementation-agnostic and has no runtime dependency on QSim. The crate's integration tests use a development-only QSim dependency to adapt independent execution paths into normalized classical-register distributions. The adapter compares distributions using total variation distance and exposes the comparison as a `FailureOracle`. Adapter execution errors are reported as INCONCLUSIVE rather than being mislabeled as semantic mismatches. A deterministic test-only fault injection verifies that a reproducible mismatch is detected and reduced to a 1-minimal circuit. This injected fault is test infrastructure; it is not a reported QSim defect.

The adapter interface is currently test-local, not a stable public QShrink API. Portable external-process adapters, structured failure diagnostics, and persisted regression fixtures remain future work.

## 9.3 Regression fixture format v1

QShrink's initial regression fixture format is UTF-8 TOML with the root marker `format = "quosep.qshrink-regression"` and integer `format_version = 1`. A fixture contains:

- `tools`: QCI IR version, QCI/QSim/QShrink crate versions, and immutable source revisions;
- `oracle`: stable adapter identity/version, shot count, seed, comparison threshold, and adapter-specific settings;
- `original`: the original QCI circuit;
- `expected_minimal`: the expected reduced QCI circuit;
- `expected`: completion status and recorded comparison metrics;
- `environment`: Rust toolchain version, target triple, and runner image label;
- `diagnostics`: adapter identities, mismatch kind/summary, and observed outcome distributions.

Each circuit records its IR version, qubit/classical-bit counts, required/optional feature declarations, and ordered operations. Operation entries use explicit `kind` values (`gate`, `measure`, `reset`, `barrier`) and the corresponding QCI operands. Gate entries record targets, parameters, controls, and optional operation ID. TOML is a fixture/documentation format only; it does not change QCI's in-process model or introduce JSON/Serde support into QCI.

The v1 parser currently lives in QShrink integration tests and is not yet a stable public reader/writer API. The v1 format records a minimal runtime environment and structured comparison diagnostics. Runner image digests, OS/kernel details, CPU/GPU identity, stderr, and attached tool logs remain deferred. A breaking fixture schema change MUST increment `format_version`.

## 10. QCI compatibility boundary

The MVP accepts only QCI's implemented straight-line core: `Gate`, `Measure`, `Reset`, and `Barrier`. QShrink must preserve the circuit's QCI version and feature declarations while editing its operations and qubit indices. It must not invent support for structured `if`, source spans, symbolic parameters, or other schema-level features absent from the current QCI Rust model. A future QCI extension requires explicit QShrink support and tests before its constructs can be reduced.

## 11. Explicitly deferred

- Automatic inference of the failure predicate.
- A built-in universal simulator or compiler oracle.
- Guaranteed globally minimal circuits.
- Guaranteed compression ratios.
- Unconditional causal-cone deletion.
- Distributed shrinking and multi-node oracle scheduling.
- Learned reduction policies or speculative ML-based prioritization.
