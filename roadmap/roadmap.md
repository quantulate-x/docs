# Quantum Development Platform — Roadmap

> **Status:** Proposed sequence; no milestone is complete merely because it appears here.  
> **Rule:** Each phase has explicit exit criteria. Do not advance by adding features while correctness contracts remain ambiguous.

## Phase 0 — Direction and semantic baseline

- [x] Define the platform as a modular Quantum Development Platform, not a universal emulator.
- [x] Record hard constraints around unsupported scale claims, simulation complexity, proof scope, and approximation.
- [x] Establish proposed component responsibilities and dependency direction.
- [x] Review and freeze the implemented straight-line `qci` semantic core; keep dynamic control and source metadata explicitly deferred.
- [x] Add canonical fixtures for gate ordering, indexing, and validation failures.

**Exit criteria:** the IR subset has unambiguous semantics, versioning rules, and executable conformance tests.

## Phase 1 — qshrink MVP (first flagship)

- [x] Define the synchronous sequential shrinker API contract over the implemented QCI 1.0 core.
- [x] Define the pluggable FAIL/PASS/INCONCLUSIVE oracle contract and baseline/inconclusive handling.
- [x] Implement operation/range deletion with validity-preserving candidate generation.
- [x] Record accepted/rejected reductions and oracle outcomes.
- [x] Support cancellation, call/time budgets, and best-known-result return.
- [x] Report completion state and the exact minimization guarantee.
- [x] Add tests where the failure is preserved, removed, or oracle execution is inconclusive.

**MVP implementation verified:** QShrink's Rust CI passes formatting, Clippy with warnings denied, and all-target tests (14 test functions, including a property-based generator covering all four QCI core operation variants). CI run [#21](https://github.com/quantulate-x/qshrink/actions/runs/47317909909), commit `cfbb505fe362cbff2c88bd93210c4e28fdfbf12b`.

**Exit criteria:** on deterministic fixtures, the shrinker returns a valid failing circuit and, when it reports completion, a 1-minimal result relative to its enabled reduction operators. It never labels an interrupted run as fully minimized.

## Phase 2 — Testing integration

- [x] Add property-based generation of valid QCI 1.0 circuits in QShrink tests (shared cross-component generators remain future work).
- [x] Add dev-only differential adapters for QSim's seeded trajectory reference and CPU stabilizer backend; verify mismatch detection and QShrink reduction with a test-only injected fault.
- [x] Add a versioned TOML regression fixture format for minimized counterexamples.
- [x] Persist the oracle identity/configuration, deterministic seed, shot count, threshold, and QCI/QSim/QShrink versions plus immutable source revisions.
- [x] Persist a minimal runtime/toolchain environment record and structured comparison diagnostics (adapter IDs, mismatch summary, and observed distributions).

**Exit criteria:** Met for the in-process v1 fixture: a deliberately introduced mismatch is reproduced and reduced into a stable regression fixture. External-process adapters and richer environment/log attachments remain future extensions.

## Phase 3 — qproof foundation

- [x] Formalize a deliberately small gate semantics.
- [x] Prove a small set of exact identities and inverses.
- [x] Define exact equality versus equality up to global phase.
- [x] Version rewrite-rule identifiers and preconditions.
- [x] Document the trusted computing base and unverified implementation layers.
- [x] Verify arbitrary-width computational-basis statevectors, local single-qubit operator embedding, embedded identity action, and generic sequence-context lifting.
- [ ] Prove embedded-operator composition and instantiate n-qubit circuit-context preservation for the v1 rewrite rules.

**Verification status:** The initial corrected QProof source passed real Lean compilation and explicit axiom audit in [run 47460865442](https://github.com/quantulate-x/qproof/actions/runs/47460865442). The follow-up QCI 1.0 single-qubit context extension passed in [run 47461773458](https://github.com/quantulate-x/qproof/actions/runs/47461773458): Lake compiled 6,378 jobs, and the axiom-audit tool inspected 228 declarations under the `QProof` module prefix. Only `propext`, `Classical.choice`, and `Quot.sound` were allowlisted. Rule-specific context theorems cover all v1 rewrites, including both S/Sdg orders.

**Exit criteria:** Met for the initial one-qubit QCI subset. The next arbitrary-width embedding layer is present in QProof source but awaits Lean build and axiom-audit verification in [run 47476066137](https://github.com/quantulate-x/qproof/actions/runs/47476058161). Embedded-operator composition, n-qubit circuit-context rewriting, controlled-gate semantics, cross-repository QCI conformance, and stronger independent proof checking remain future work.

## Phase 4 — qopt foundation

- [x] Generate proposal-only candidates using explicit, versioned QProof rule metadata.
- [ ] Prototype e-graph/equality-saturation only where it helps; not required for the initial MVP.
- [ ] Add backend-aware cost estimates and uncertainty reporting.
- [x] Reject or visibly label candidates whose proof metadata is missing, stale, or incompatible; local proof status is Verified against the pinned QProof revision, which passed Lean compilation and the axiom-audit policy.
- [x] Add restricted one-qubit QCI circuit-context proof gating using QProof's rule-specific context theorem references; unsupported contexts remain Unavailable and untrusted catalogs remain Unverified.
- [x] Preserve source-operation indices and optional IDs; emit deterministic candidate fingerprints.

**Implementation status:** QOpt's initial candidate generator passed formatting, Clippy with warnings denied, and tests in [CI run #15](https://github.com/quantulate-x/qopt/actions/runs/47461341343). The QProof catalog is now pinned to source commit `a61456532779a15c22ccc9b281ab2d238d9ed663`, which passed Lean build and audit in [QProof CI run #37](https://github.com/quantulate-x/qproof/actions/runs/47461773458). QOpt added rule-specific context theorem references, a whole-circuit eligibility scan for the restricted one-qubit QCI subset, and fingerprint format v2. Unsupported circuits report context proof Unavailable; caller-supplied catalogs remain Unverified. The integration, including controlled/parameterized and unsupported-operation negative-scope tests plus fingerprint sensitivity to context-theorem changes, passed formatting, Clippy with warnings denied, and all 7 tests in [QOpt CI run #21](https://github.com/quantulate-x/qopt/actions/runs/47474888514). QOpt remains proposal-only and does not apply candidates.

**Exit criteria:** Partial. Candidate generation, local proof metadata, restricted one-qubit context proof gating, and provenance are implemented. Materialization remains blocked for general circuits until multi-qubit QCI contextual soundness is proved. Cost prediction remains deferred pending benchmark evidence.

## Phase 5 — qsim backend portfolio

- [x] Maintain a small CPU state-vector reference runner in QSim for tractable circuits.
- [x] Add seeded trajectory reference execution for measurement and reset in QSim.
- [x] Add an initial CPU stabilizer backend for a declared Clifford subset, with randomized differential sampling tests against the state-vector reference (performance optimization remains).
- [x] Add a synchronous multi-shot API with one-time circuit preflight and deterministic per-shot seed derivation.
- [ ] Prototype MPS/tensor-network execution for favorable structures.
- [ ] Evaluate decision diagrams and other representations experimentally.
- [x] Add QSim backend capability declarations and preflight checks.
- [ ] Keep QSim execution and capability declarations independent of planner policy.
- [ ] Differential-test backends on overlapping tractable workloads.

**Exit criteria:** each backend publishes tested capabilities and benchmark evidence; QSim rejects unsupported execution requests before allocating execution state. Backend selection is handled by QPlanner.

## Phase 6 — qplanner MVP

- [x] Add side-effect-free QSim request compatibility checks for each execution mode.
- [x] Derive a reusable circuit profile from validated QCI without duplicating IR semantics.
- [x] Implement explicit backend selection with no fallback.
- [x] Implement deterministic automatic selection for the built-in QSim backends.
- [x] Return stable selection reasons and rejected-candidate explanations.
- [x] Preserve the caller's execution request without changing its semantics.
- [x] Test mode-specific incompatibility, no-compatible-backend, and deterministic selection cases.

**MVP implementation verified:** QSim Rust CI and QPlanner Rust CI pass formatting, Clippy with warnings denied, and all-target tests. The planner currently targets QSim's built-in StateVector and Stabilizer backends only.

**Exit criteria:** QPlanner never selects a backend whose QSim request preflight rejects the request, never changes execution semantics, and explains every automatic choice. Performance ranking and hard resource guarantees remain deferred.

## Phase 7 — optional acceleration and scale-out

- [x] Define the initial QCUDA state-vector backend contract and optional CUDA build policy.
- [x] Add an opt-in QCUDA Rust backend using CUDA Driver/NVRTC bindings and a generic state-vector gate kernel.
- [x] Add CPU-only preflight/capability tests and an ignored GPU differential test against QSim's reference runner.
- [ ] Run the differential test on real NVIDIA hardware and verify every supported gate/control case.
- [ ] Measure transfer overhead, temporary buffers, peak VRAM, and numerical behavior against the CPU reference.
- [ ] Add GPU support only for demonstrated useful workload classes.
- [ ] Define the multi-machine job, worker, failure, cancellation, and resource-accounting contracts.
- [ ] Prototype RDMA as the primary inter-node data plane for bulk buffers and remote execution.
- [ ] Add a semantics-preserving TCP/IP fallback for environments without RDMA support.
- [ ] Define capability negotiation, memory registration/ownership, completion handling, backpressure, and recovery.
- [x] Define and implement QCI rkyv archive profile v1 for compatible Rust process boundaries, with little-endian 16-byte-aligned payloads, structural validation and semantic round-trip tests.
- [ ] Verify cross-process and cross-architecture rkyv compatibility for Rust workers.
- [ ] Define the Cap'n Proto schema and conformance tests for cross-language workers.

**Exit criteria:** GPU/distributed additions have repeatable benchmark wins, explicit failure semantics, and no mandatory dependency imposed on CPU-only users. Distributed execution is not considered complete until RDMA and fallback paths pass cross-node correctness, failure, and resource-lifetime tests.

## Benchmark reporting

Every scale claim must identify the circuit family, generator/seed, logical width, operation count, structure metrics, backend, exact/approximate mode, precision, host/device budgets, observed peak memory, runtime, and completion status.

Keep separate results for:
- very large circuit representation and validation;
- large Clifford simulation;
- low-entanglement MPS/tensor-network workloads;
- large-circuit shrinking under a specified oracle;
- generic state-vector simulation at tractable sizes;
- optimizer candidate search and proof checking.

A successful result on one family must not be generalized to arbitrary circuits.

- [x] Add aggregated multi-shot classical-register counts and empirical probability lookup (sequential execution; deeper allocation optimization remains).
