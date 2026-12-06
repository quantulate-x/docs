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
- [x] Add opt-in output-directed backward causal-cone analysis for the supported QCI 1.0 straight-line core, including gate/control, measurement, reset, and barrier dependencies.
- [x] Gate causal-cone candidate acceptance on the caller-owned FailureOracle; reject PASS candidates and stop conservatively on unresolved INCONCLUSIVE outcomes.
- [x] Add causal-cone composition helpers for shared operations, intersection, and union.

**MVP implementation verified:** QShrink's Rust CI passes formatting, Clippy with warnings denied, and all-target tests (14 test functions, including a property-based generator covering all four QCI core operation variants). CI run [#21](https://github.com/quosep/qshrink/actions/runs/47317909909), commit `cfbb505fe362cbff2c88bd93210c4e28fdfbf12b`.

**Exit criteria:** on deterministic fixtures, the shrinker returns a valid failing circuit and, when it reports completion, a 1-minimal result relative to its enabled reduction operators. It never labels an interrupted run as fully minimized.

**Causal-cone implementation status:** The opt-in analysis and candidate pre-reduction are implemented in QShrink. The analyzer is limited to the modeled QCI 1.0 straight-line core and falls back to the full circuit with an incomplete-analysis marker when feature declarations are present. Its completeness flag is not a formal equivalence proof; the candidate is accepted only after the caller's FailureOracle returns FAIL. The cone pre-pass is not part of the atomic neighborhood used for the final 1-minimality claim.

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
- [x] Prove embedded-operator composition and instantiate n-qubit circuit-context preservation for all v1 rewrite rules.
- [x] Formalize QCI positive/negative control predicates, target-disjoint controlled single-qubit composition, and controlled v1 rewrite contexts for all six v1 rules.
- [x] Export the canonical versioned rewrite catalog through a runtime-free Rust crate, with CI checking theorem-reference names against the Lean source and a separate Lean build/axiom audit.

**Verification status:** The initial single-qubit context extension passed in [run 47461773458](https://github.com/quosep/qproof/actions/runs/47461773458). The arbitrary-width statevector and embedded-operator foundation passed in [run 47476066137](https://github.com/quosep/qproof/actions/runs/47476066137). Embedded-operator composition and the rule-specific n-qubit context theorems for all six v1 rules passed build and the 289-declaration axiom audit in [run 47476612215](https://github.com/quosep/qproof/actions/runs/47476612215). The subsequent controlled-gate extension, including positive/negative predicates, target-disjoint composition, and six rule-specific controlled-context theorems, passed Lean build and axiom audit in [run 47478814844](https://github.com/quosep/qproof/actions/runs/47478814844). The accepted axiom set remains `propext`, `Classical.choice`, and `Quot.sound`.

**Exit criteria:** Met for arbitrary-width circuits composed of parameter-free single-qubit gates from I/X/Y/Z/H/S/Sdg, with optional target-disjoint positive/negative controls. A controlled rewrite pair must share the same target and identical ordered control predicates. Multi-qubit gate operators, measurement, reset, noise, dynamic classical control, cross-repository QCI conformance, and stronger independent proof checking remain future work.

## Phase 4 — qopt foundation

- [x] Generate proposal-only candidates using explicit, versioned QProof rule metadata.
- [ ] Prototype e-graph/equality-saturation only where it helps; not required for the initial MVP.
- [ ] Add backend-aware cost estimates and uncertainty reporting.
- [x] Reject or visibly label candidates whose proof metadata is missing, stale, or incompatible; local proof status is Verified against the pinned QProof revision, which passed Lean compilation and the axiom-audit policy.
- [x] Add arbitrary-width QCI circuit-context proof gating for parameter-free I/X/Y/Z/H/S/Sdg single-qubit gates, including positive/negative controls with identical pair predicates; unsupported contexts remain Unavailable and untrusted catalogs remain Unverified.
- [x] Preserve source-operation indices and optional IDs; emit deterministic candidate fingerprints.

**Implementation status:** QOpt's candidate generator remains proposal-only. Its proof catalog is pinned to QProof source commit `7b513c301898746619b79efb2e2cab9d83ce680c`, which passed Lean build and controlled-context axiom audit in [QProof CI run](https://github.com/quosep/qproof/actions/runs/47478814844). QOpt now consumes both uncontrolled and controlled arbitrary-width context theorem references. It recognizes adjacent pairs with identical control predicates, preserves positive/negative controls in the replacement, and reports `Verified` only when the entire circuit belongs to the proved subset. Formatting, Clippy with warnings denied, and all 9 tests pass in [QOpt CI run](https://github.com/quosep/qopt/actions/runs/47481652854). QOpt continues to emit proposals only and does not apply candidates.

**Exit criteria:** Partial. Candidate generation, local proof metadata, arbitrary-width single-qubit context proof gating, and provenance are implemented. Materialization remains deferred until an explicit application/provenance contract is designed. Cost prediction remains deferred pending benchmark evidence.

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

## Phase 8 — Shared QProof integrations

- [x] Establish QProof as a platform-wide formal verification foundation rather than a QOpt-only proof source (ADR 0007).
- [x] Define the separation between theorem applicability and QShrink's caller-owned failure oracle.
- [x] Publish one consumer-facing Rust rule catalog from QProof and migrate QOpt to its stable IDs, ordered patterns, replacements, and theorem references; QProof CI verifies Lean build/axiom audit, Rust catalog tests, and QCI-to-Lean conformance fixtures in [run 47480991905](https://github.com/quosep/qproof/actions/runs/47480991905), and QOpt CI passes in [run 47480470951](https://github.com/quosep/qopt/actions/runs/47480470951).
- [x] Add an opt-in QProof-backed, semantics-preserving rewrite reduction family to QShrink; every candidate still requires the existing failure oracle to reproduce FAIL; QShrink format, Clippy with warnings denied, and all-target tests pass in [run 47481212100](https://github.com/quosep/qshrink/actions/runs/47481016147).
- [x] Add initial QCI Rust-to-Lean conformance fixtures for supported gate names/operator mapping, operation-array order, and positive/negative control representation.
- [x] Check stable RuleId and rule-version alignment between the Rust catalog export and Lean catalog in [QProof CI run 47481308590](https://github.com/quosep/qproof/actions/runs/47481308590).
- [ ] Extend conformance fixtures to exhaustive target/control index bounds and broader QCI semantics.
- [ ] Extend QProof semantics to multi-qubit gates, beginning with CZ and SWAP, before claiming those operations as proof-covered.
- [ ] Formalize measurement and reset semantics before adding proof-aware shrinking or execution claims involving those operations.
- [ ] Define QSim reference-semantics and backend-refinement obligations; keep differential tests as separate implementation evidence.
- [ ] Evaluate QPlanner policy invariants and QOrchestrator lifecycle invariants for formalization after their contracts stabilize.

**Exit criteria:** Each consumer has a narrowly stated property, versioned theorem evidence, explicit preconditions, and a tested mapping from its implementation data to the formal model. No component reports Verified solely because a theorem exists. QShrink accepts a proof-backed reduction only when both theorem applicability and the caller's failure oracle return the required outcomes. The shared catalog crate is consumed by both QOpt and QShrink; Lean/Rust semantic conformance remains a separate exit criterion.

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


## Phase 9 — QReport LaTeX reporting

- [x] Establish QReport as the LaTeX report assembly/typesetting component, separate from execution and analysis.
- [x] Add a Rust report model for title/metadata, sections, paragraphs, lists, tables, display math, and quantikz wire-grid diagrams.
- [x] Escape ordinary text and make caller-authored LaTeX an explicit trusted-source type.
- [x] Enable quantikz and physics by default; allow braket as a mutually exclusive alternative because the notation packages overlap.
- [x] Keep TeX compilation outside the library boundary; document explicit caller-controlled latexmk invocation.
- [ ] Add versioned adapters for QSim execution outputs, QPlanner plans, QOpt candidates, QProof evidence, QShrink traces, benchmark records, and QOrchestrator jobs.
- [ ] Add richer QCI-to-quantikz generation and golden .tex fixtures.
- [ ] Add optional PDF compilation integration with an explicit, reproducible TeX toolchain.

**Implementation verified:** The initial source generator passes formatting, Clippy with warnings denied, and all tests in [QReport CI run 47483756883](https://github.com/quosep/qreport/actions/runs/47483756883), commit `d2895ab7245f8bbbf97088c62966cd0757d52c10`. This verifies Rust-side source generation and validation only; TeX-engine compilation and platform-artifact adapters are not yet verified.\n\n**Exit criteria:** A caller can produce a reproducible LaTeX report from versioned platform artifacts, with provenance preserved and no false claims about proof or execution guarantees. Initial source generation is implemented; artifact adapters and real TeX compilation validation remain pending.


## Phase 10 — quosep vertical integration

- [x] Establish the `cli` repository as the implementation home for the `quosep` executable; keep repository slug and executable name distinct.
- [x] Implement the first in-process QCI → QPlanner → QSim → QReport workflow.
- [x] Add `quosep validate --example bell` for QCI structural validation.
- [x] Add `quosep run --example bell` for StateVector, Trajectory, and aggregated Shots modes.
- [x] Preserve QPlanner's selected backend ID and execution request when dispatching through QSim.
- [x] Generate a QReport LaTeX artifact with circuit diagram, planner metadata, and execution result; use QReport's default quantikz + physics configuration.
- [x] Add unit and command-level end-to-end tests for QCI validation, planner/backend selection, statevector execution, aggregated stabilizer shots, and LaTeX report generation.
- [x] Document the bounded OpenQASM 3 import/export boundary and its explicit unsupported constructs.
- [x] Move typed in-process report adapters for QCI, QSim, QPlanner, QOpt/QProof, and QShrink into QReport's optional `platform-adapters` feature; quosep consumes those public adapters.
- [ ] Define stable versioned artifact schemas for cross-process and cross-language interchange.
- [x] Connect QOpt proposal generation to the pinned QProof v1 catalog; report stable rule IDs, theorem references, local/context proof statuses, source indices, and fingerprints without applying proposals.
- [x] Connect QShrink to a caller-owned QSim trajectory oracle; preserve a deterministic measurement predicate and emit minimization status plus reduction trace.
- [ ] Add explicit external QCUDA registration and hardware-gated integration validation.
- [x] Define and integrate the bounded QCI 1.0-compatible OpenQASM 3 interchange adapter into the `quosep` CLI (`validate --input`, `run --input`, and `export --format openqasm3`).
- [ ] Expand the accepted OpenQASM language subset as QCI semantics and conformance coverage grow.
- [ ] Add reusable cross-repository examples and end-to-end workflows.
- [ ] Stabilize the Rust integration before starting the Python SDK.
- [x] Establish QOrchestrator as the optional orchestration layer after local quosep workflows established a concrete job lifecycle need.

**Initial vertical slice verified:** The `quosep/cli` Rust CI passes formatting, Clippy with warnings denied (including all-feature compilation), unit tests, and command-level end-to-end tests in [run 47486413291](https://github.com/quosep/cli/actions/runs/47486413291), commit `e379a11cdbe9e7cc278720dbdcc447049c2c3f28`. The implementation includes Bell-circuit validation/execution/reporting, QOpt/QProof-backed proposal generation, QShrink reduction with a QSim trajectory oracle, and opt-in explicit QCUDA registration. The OpenQASM 3 adapter is now wired into `quosep validate --input`, `quosep run --input`, and `quosep export`; the adapter and CLI both pass formatting, Clippy, and tests in [CLI run 47597278704](https://github.com/quosep/cli/actions/runs/47597278704) and [adapter run 47597021920](https://github.com/quosep/openqasm3-layer/actions/runs/47597021920). It accepts only the documented QCI 1.0-compatible OpenQASM 3 subset, not arbitrary OpenQASM programs; it does not compile TeX to PDF, verify QCUDA on real hardware, or orchestrate distributed jobs.

**Exit criteria:** Partial. CPU execution/reporting, proof-aware proposal generation, a deterministic QShrink/QSim oracle workflow, optional explicit QCUDA registration, and typed QReport adapters are implemented and CI-verified. The full platform integration remains incomplete until versioned artifact schemas, real-device QCUDA validation, broader user circuit interchange, and reusable cross-component workflows are implemented.


## Phase 11 — QOrchestrator single-node OTP core

- [x] Establish the Elixir/OTP application and one-for-all runtime supervision for Scheduler and Task.Supervisor.
- [x] Persist local job lifecycle records with DETS and synchronize writes.
- [x] Enforce configured bounds on active executor tasks and the pending admission queue, with persisted backlog refill.
- [x] Isolate worker failures and implement bounded exponential retry.
- [x] Implement local cancellation and recover queued/interrupted jobs after scheduler restart.
- [x] Add eight tests covering concurrency limits, queue backpressure, worker crashes, retries, cancellation, persistence, scheduler recovery, and full one-for-all supervisor restart after scheduler failure.
- [x] Document the explicit single-node and local-storage limitations.
- [x] Define the initial versioned Cap'n Proto job request/reply envelope and pin its QCI 1.0 schema dependency; schema compilation is verified in QOrchestrator CI.
- [x] Generate Rust Cap'n Proto bindings from the pinned QCI + QOrchestrator schemas and compile them in CI; verify the vendored QCI schema matches its pinned upstream revision.
- [x] Add Rust Cap'n Proto round-trip tests for `queryResult` requests and all result payload variants: state vector, trajectory, stabilizer, ordered detailed shots, aggregated counts, and external artifact descriptors.
- [x] Evaluate the available Erlang Cap'n Proto binding and record the decision not to adopt it as a production dependency without an OTP/schema compatibility audit (ADR 0008).
- [x] Add an isolated CI prototype that generates QCI and job BEAM modules, verifies bidirectional Rust↔BEAM `queryResult` fixtures, and decodes a Rust-produced nested state-vector result on Elixir 1.17.3 / OTP 27.2.
- [ ] Select and implement the supervised Elixir↔Rust transport; generate/validate BEAM-facing bindings and add cross-language conformance fixtures.
- [ ] Implement the Rust executor adapter to QPlanner → QSim, optionally delegating local batches to Parallel.
- [ ] Add stable execution IDs, downstream idempotency, and explicit completion/cancellation arbitration across the process boundary.
- [ ] Define shared durable job ownership, leases/fencing, node membership, failure detection, and multi-node recovery before claiming distributed availability.
- [ ] Prototype RDMA bulk-data transport only after the control-plane protocol and buffer lifetime rules are stable.

**Implementation verified:** The v0.1 single-node OTP core is implemented in `quosep/qorchestrator`. The canonical QCI schema is vendored at the pinned commit and checked against upstream in CI. Rust Cap'n Proto bindings are generated and compiled from the QCI and job schemas, with round-trip coverage for result queries and every result payload variant, including complex amplitudes, measurement metadata, classical-register bit ordering, shot order, and external artifact integrity metadata. Schema compilation, Rust code generation and round-trip tests, formatting, and all 8 Elixir tests are CI-gated, including a fault-injection test that kills the Scheduler and verifies both the Task.Supervisor restart and persisted-job recovery. The expanded Rust protocol tests and all eight Elixir tests passed in [QOrchestrator CI run #63](https://github.com/quosep/qorchestrator/actions/runs/47496427264); the separate BEAM generation and bidirectional fixture probe passed in [run #75](https://github.com/quosep/qorchestrator/actions/runs/47497670249). The ecapnp-based BEAM binding probe, bidirectional queryResult fixtures, and Rust-to-BEAM nested state-vector result decoding pass in [QOrchestrator CI run #80](https://github.com/quosep/qorchestrator/actions/runs/47497926266). This is not a production dependency decision and still covers only one request union arm and one result payload variant. Full BEAM schema conformance, malformed-message/resource-limit tests, supervised runtime transport, and the QPlanner/QSim adapter remain pending. Cross-language execution and multi-node availability remain unimplemented.

**Exit criteria:** The local scheduler reliably bounds concurrency and recovers interrupted local work under tested process failures. Cross-language integration is complete only when Cap'n Proto conformance tests and QPlanner/QSim adapter tests pass. Distributed execution is complete only when multi-node ownership, duplicate suppression, failure, cancellation, and storage recovery tests pass.
