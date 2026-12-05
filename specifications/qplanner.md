# QPlanner — Execution Planning Specification

> **Status:** Initial implementation baseline. QPlanner now implements circuit profiling, explicit backend selection, deterministic built-in automatic selection, and request-level preflight. Cost prediction and resource guarantees remain deferred.

## 1. Purpose and boundary

QPlanner converts a caller's requested execution semantics and a QCI circuit into an explainable choice of QSim backend.

It is a planning engine, not an execution engine. It MUST NOT execute gates, allocate simulator state, mutate the circuit, optimize or shrink the circuit, schedule jobs, or own backend implementations.

The core boundary is:

- **QCI** defines circuit meaning and structural validity.
- **QSim** defines executable backends, execution modes, results, capability declarations, and request preflight.
- **QPlanner** profiles a circuit, filters compatible backends, applies an explicit or automatic selection policy, and returns a plan.
- **The caller** decides when and where to execute that plan through QSim.

QSim MUST NOT depend on QPlanner. QPlanner depends on QCI and QSim's public execution/capability contract.

## 2. Inputs and outputs

A planning request consists of:

1. A QCI Circuit.
2. The caller's exact QSim ExecutionRequest, including its ExecutionMode and seed.
3. A backend selection policy: Auto or Explicit(BackendId).
4. A caller-owned QSim BackendRegistry containing built-in and optionally registered external backends. External backends use validated, stable, namespaced BackendId values.

Planning MUST NOT silently modify the requested mode, shot count, output shape, seed, exactness, or approximation policy.

A successful plan contains:

- selected backend identity;
- the original execution request, unchanged;
- a validated circuit profile;
- whether selection was explicit or automatic;
- a stable selection reason;
- rejected candidate backends and their incompatibility reasons.

A failed plan returns a structured error distinguishing invalid QCI, explicitly selected backend incompatibility, unsupported execution mode, and no compatible backend.

The plan is descriptive data. It is not an authorization to exceed runtime limits, a reservation of memory, or a guarantee that execution will succeed.

## 3. Circuit profile

QPlanner derives a read-only profile after QCI structural validation. The initial profile should include:

- logical qubit and classical-bit counts;
- total operation count and counts by operation kind;
- gate histogram;
- maximum gate arity and control count;
- presence of negative controls, measurement, reset, and barriers;
- required QCI features;
- conservative Clifford classification using QCI's operation semantics.

The profile is descriptive and reusable across candidate checks. It MUST NOT redefine gate semantics or implement a second, divergent Clifford classifier. It MUST NOT infer hardware performance from gate counts alone.

Unknown or future QCI operations/features must remain visible as requirements and must not be silently discarded.

## 4. Candidate compatibility

QPlanner MUST use QSim's declared capabilities and request-validation contract as the source of truth.

Candidate filtering has two independent parts:

1. **Circuit compatibility:** QCI structure, required features, gates, arity, controls, negative controls, measurement, and reset are supported.
2. **Execution-mode compatibility:** the selected backend supports the exact requested mode and output shape for this circuit.

The distinction is required because a backend may support measurement in trajectory mode while rejecting measurement in dense state-vector mode. A gate-capability list alone is not sufficient to prove that a particular request is executable.

QSim exposes side-effect-free `ExecutionBackend::validate_request`, `BackendRegistry::validate_request` for built-ins, and `BackendRegistry::validate_request_by_id` for any registered backend. These validate QCI structure, backend capabilities, and mode-specific constraints without executing the circuit or allocating simulator state. QPlanner MUST use these APIs and MUST NOT probe compatibility by executing the circuit.

## 5. Selection policies

### 5.1 Explicit selection

For Explicit(backend_id), QPlanner checks only the backend resolved by that stable ID in the caller-provided registry. If it is unavailable or incompatible, planning fails with a structured explanation.

QPlanner MUST NOT silently fall back to another backend. The user asked for a specific backend, not a preference.

### 5.2 Automatic selection

Automatic selection MUST be deterministic for the same circuit, request, and available backend descriptors.

The initial built-in policy is intentionally conservative:

- **StateVector:** choose the state-vector reference backend only when its request preflight accepts the circuit.
- **Shots:** choose the stabilizer backend when its request preflight accepts the circuit. If it does not, return no compatible plan; do not silently convert shots to trajectories or another output form.
- **Trajectory:** prefer the stabilizer backend when the circuit is compatible with its declared Clifford/control subset; otherwise choose the state-vector trajectory backend when compatible.
- If no backend passes both compatibility checks, return NoCompatibleBackend with the rejected-candidate reasons.

This is a correctness-first policy, not a universal ranking. Registry order MUST NOT accidentally become a policy. The preference order above is explicit and covered by tests.

The initial Auto policy intentionally considers only the built-in StateVector and Stabilizer IDs. Registered external backends are available for explicit selection, but are not automatically ranked or selected. Future backends may extend Auto only with documented, deterministic criteria and tests. User preferences may refine selection, but MUST NOT override hard capability or semantic constraints.

## 6. Plan explanation and reproducibility

Every successful plan MUST explain:

- the selected backend;
- the selection policy used;
- the requested execution mode;
- the circuit properties relevant to selection;
- why the selected backend passed;
- why each considered alternative was rejected, if any.

The explanation should use stable machine-readable reason codes with human-readable descriptions layered on top. It should not depend on unstable debug formatting.

Reproducibility metadata should include the QCI IR version, QPlanner policy version, selected backend identity/version when available, and a digest or stable identity for the input circuit when a canonical identity contract exists. Do not invent a circuit digest before canonicalization is specified.

## 7. Responsibilities explicitly excluded

QPlanner does not own:

- gate semantics, circuit validation rules, or IR serialization (QCI);
- simulation algorithms, backend execution, result types, or backend capability truth (QSim / backend implementations);
- circuit rewrite search, e-graphs, optimization cost models, or proof status (QOpt / QProof);
- failure-preserving reduction and oracle retries (QShrink);
- GPU kernels (QCUDA);
- job lifecycle, scheduling, workers, retries, distributed transport, or resource accounting (QOrchestrator);
- CLI parsing and user interaction (`quosep`);
- report formatting or LaTeX typesetting (QReport);
- benchmark harness ownership (Benchmarks).

QPlanner may consume the final circuit produced by QOpt or QShrink, but it does not invoke or own those transformations.

## 8. Resource and cost-model policy

The initial planner is capability-based. It does not estimate runtime, peak host memory, peak VRAM, energy, or distributed transfer cost.

A circuit profile is not a resource estimate. Gate count, qubit count, and Clifford classification are insufficient to guarantee memory or runtime for general simulation backends.

Resource-aware selection is deferred until QSim backends expose comparable, versioned resource descriptors and the Benchmarks repository supplies representative calibration data. Even then, estimates MUST be labeled with uncertainty. Runtime allocation and budget enforcement remain the responsibility of the execution backend and/or QOrchestrator.

QPlanner MUST NOT automatically switch from exact to approximate execution. Approximation is a caller-visible semantic choice.

## 9. Dependency direction

The intended dependency direction is:

- QPlanner -> QCI
- QPlanner -> QSim
- QSim -> QCI

There MUST be no reverse dependency from QSim to QPlanner. QCUDA integrates through QSim's backend contract; QPlanner does not depend directly on QCUDA. `quosep` may compose QCI, QPlanner, QSim, QOpt, QShrink, and QReport. QOrchestrator may request plans and execute/schedule them, but does not reimplement selection policy.

## 10. Initial implementation and acceptance criteria

The initial implementation provides the following baseline; automatic ranking of external backends and richer plan metadata remain future work:

1. A reusable circuit profile derived from validated QCI.
2. Explicit selection by stable BackendId with no fallback, including caller-registered backends.
3. Deterministic automatic selection for the built-in QSim backends.
4. Side-effect-free request compatibility checks through QSim.
5. A plan object preserving the caller's request unchanged.
6. Structured planning errors and stable explanation/rejection reasons.
7. Unit tests for invalid QCI, unsupported gates/features, mode-specific incompatibility, explicit failure, deterministic automatic selection, and no-compatible-backend outcomes.

The MVP is complete only when the planner never selects a backend whose QSim request preflight rejects the request, never changes the caller's execution semantics, and explains every automatic choice. It makes no performance-optimality claim.
