# QSim — Simulation Backend and Planner Design

> **Status:** Subsystem design baseline v0.2  
> **Authority:** Subordinate to [Platform Direction](../vision/platform-direction.md) and [Platform Architecture](../architecture/overview.md).  
> **Scope:** Backend algorithms, adaptive planning, memory/resource safety, correctness, benchmarking, diagnostics, and testing.  
> **Implementation status:** Design baseline with CPU state-vector and seeded trajectory reference runners plus an initial CPU stabilizer backend implemented in `quantulate-x/qsim`; remaining backend and planner capabilities are tracked per section.

QSim is a portfolio of simulation methods, not the definition of the whole platform. The shared circuit semantics are defined by [QCI](../specifications/qci.md). A backend must never reinterpret QCI operations privately.

The initial Rust implementation lives in [`quantulate-x/qsim`](https://github.com/quantulate-x/qsim). It provides a small CPU state-vector reference runner for unitary circuits, a seeded single-trajectory runner for Z measurement and reset, and a CPU stabilizer backend for a declared Clifford subset. These implementations do not imply support for arbitrary circuits or automatic backend selection.

The current crate also defines an `ExecutionBackend` boundary with a backend-independent `ExecutionRequest`, `ExecutionMode`, and `ExecutionOutput`. Requests distinguish dense state-vector execution, one seeded trajectory, and multi-shot execution; multi-shot output can retain detailed per-shot results or aggregate classical-register counts. Results preserve these distinct shapes as enum variants rather than flattening them into an ambiguous common record. Both built-in backends expose borrowed, cached `BackendCapabilities` and reusable `validate` preflight. Capability checks cover QCI structure, required features, gate support and arity, control support and count, negative controls, measurement, and reset. The state-vector reference backend supports unitary state-vector and seeded trajectory modes; the stabilizer backend supports single trajectories and both multi-shot output forms. Unsupported backend/mode combinations return a structured error. The built-in `BackendRegistry` provides explicit lookup and dispatch for `StateVector` and `Stabilizer` without heap allocation. It does not implement automatic selection, plugin registration, or priority ordering. This is an execution boundary only: planner-driven automatic selection remains deferred.

## 1. Fundamental terminology

QSim must distinguish:

- **Exact model:** the algorithm targets the specified ideal circuit without intentional approximation.
- **Numerical precision:** floating-point arithmetic can introduce rounding error even in an exact-model algorithm.
- **Approximate simulation:** the algorithm intentionally truncates, samples, compresses, or otherwise approximates the target.
- **Sampling:** the backend returns samples from a measurement process rather than the full state or full probability distribution.

Every result must identify the mode, precision, approximation settings, seed policy, and output type. Exact-model does not mean bit-for-bit exact arithmetic.

## 2. Backend portfolio

### 2.1 State vector

**Purpose:** reference implementation for tractable circuits and correctness comparisons. The current QSim state-vector runner is a small CPU reference, not yet a general-purpose optimized backend.

Requirements:
- Support complex64 and complex128 with documented tradeoffs.
- Implement single-qubit and multi-qubit gate application according to QCI operand ordering.
- Support measurement sampling and state collapse with explicit semantics.
- Provide deterministic seeded sampling under a documented RNG contract.
- Fuse compatible gates only when the declared equivalence is preserved and benchmarks justify it.
- Check index arithmetic and allocation sizes for overflow.
- Estimate full-state and temporary memory before allocation.
- Report actual peak host/device memory.

The current `run_statevector` runner supports unitary gates and barriers and returns the final state vector. The separate `run_trajectory` runner adds seeded Z-basis measurement, classical-bit writes, and reset. For $n$ qubits, a dense pure state contains $2^n$ complex amplitudes. Raw storage is $2^n B_{\mathrm{amp}}$, before temporary buffers, allocator overhead, circuit storage, and other processes. These are correctness references for tractable circuits, not universal large-circuit solutions.

### 2.2 Stabilizer / tableau

**Purpose:** efficient simulation of supported Clifford circuits without allocating a dense amplitude vector.

**Initial implementation status:** The Rust CPU backend stores $n$ signed Pauli generators in an $O(n^2)$-bit tableau with X/Z vectors packed into `u64` words and supports I, X, Y, Z, H, S, Sdg, CZ, SWAP, one-control Pauli operations (including negative controls), Z-basis measurement with collapse, reset, and barriers. Backend capabilities are checked before execution. Unsupported non-Clifford gates, multi-controlled operations, controlled non-Pauli gates, and dynamic classical conditions are rejected rather than silently approximated. Seeded measurement replay is deterministic within the same crate version. A reproducibly generated differential suite compares 32 Clifford circuits (2–5 qubits, 24–56 gates each) against QSim's state-vector reference using 768 measurement shots per circuit and a total-variation-distance threshold. A second randomized test checks generator Hermiticity, pairwise commutation, and independence after each generated Clifford operation and measurement collapse. These checks improve internal tableau-invariant coverage; they are not exhaustive verification or a proof of all simulator behavior. The public `run_shots` API validates and preflights a circuit once per batch, then reinitializes one reusable tableau and measurement workspace in place for each independent shot using a deterministic child seed derived from the caller's seed. It returns ordered per-shot results while retaining each shot's diagnostics. The separate `run_shots_counts` API uses the same reusable-state approach but avoids per-shot diagnostic results and returns sequential aggregated counts.

Both `StabilizerBackend` and `StateVectorBackend` implement the shared `ExecutionBackend` trait. Their capability declarations are borrowed and cached, while `StabilizerSimulator::capabilities()` remains available when an owned, independently modifiable copy is needed. The state-vector backend supports unitary state-vector execution as well as the separate seeded trajectory runner for measurement/reset; the dense state-vector mode itself rejects measurement/reset. The seed is ignored by deterministic state-vector mode. Generic preflight uses the declared maximum control count rather than assuming the stabilizer backend's one-control limit. The common request contract currently covers the built-in execution modes but does not yet include portable precision, memory-budget, cancellation, or device-selection controls.

Requirements:
- Specify the supported Clifford gate set and measurement semantics.
- Define the tableau representation and its memory/time complexity.
- Handle measurement branching and randomness reproducibly under the selected seed contract.
- Detect unsupported non-Clifford operations before execution.
- Report whether a fallback or a separately specified extended method exists; never silently reinterpret unsupported gates.
- Differential-test small Clifford circuits against the state-vector backend.

The first milestone should cover a well-defined Clifford subset and measurements. Non-Clifford extensions must state their algorithm and complexity assumptions. A conventional dense tableau can have $O(n^2)$ storage in the qubit count; a large logical width is not automatically inexpensive. Sparse or structure-aware representations require their own complexity and benchmark evidence.

### 2.3 Tensor networks and MPS

**Purpose:** simulate circuits whose tensor-network contraction structure has manageable intermediate width or bond dimension.

Requirements:
- Construct a tensor network from QCI while preserving operation order and semantics.
- Generate candidate contraction paths.
- Estimate peak intermediate tensor size, arithmetic work, and data movement.
- Respect host RAM and device VRAM budgets.
- Support slicing/chunking only when the memory/runtime tradeoff is reported.
- Distinguish exact contraction from approximate truncation.
- For truncation, expose bond-dimension limits, discarded-weight/error metrics, and the method used to estimate or bound error.
- Report contraction path, peak intermediate size, estimated cost, observed memory, and whether the run completed.

MPS cost depends strongly on bond dimension and the entanglement generated by the circuit. General tensor-network cost depends on contraction order, graph structure, and intermediate tensor sizes. Neither qubit count nor a fixed bond-dimension setting guarantees tractability. A low-entanglement family may scale to a very large logical width; a generic highly entangled family may not.

### 2.4 Decision diagrams and other compressed representations

Treat decision diagrams (including QMDD-like approaches) as experimental backends. Prototype them against representative circuit families and retain them only if they provide measurable value. Their node count can also grow exponentially on unfavorable inputs.

Other representations—such as stabilizer decompositions, low-rank methods, or specialized structured-circuit algorithms—may be added behind the same backend interface only after a workload, correctness contract, and benchmark plan are defined.

### 2.5 Hybrid execution

Hybrid execution may partition a circuit or combine representations, for example by exploiting Clifford regions around non-Clifford operations. It must preserve the declared semantics and include decomposition overhead in its cost model.

Hybrid execution is a later research track. Do not build a complex dispatcher before standalone backends have reliable correctness tests and benchmarks.

## 3. Adaptive planner

The planner is responsible for selecting among supported backends based on circuit structure, user objectives, and available resources. It must explain its decision and uncertainty; it must not claim universal optimality.

### 3.1 Analysis features

The initial analyzer should compute, where applicable:
- logical qubit count, operation count, gate histogram, and circuit depth;
- interaction graph and connected components;
- Clifford/non-Clifford gate counts and positions;
- measurement locations and classical dependencies;
- candidate tensor-network graph metrics and estimated contraction width;
- dense state-vector memory requirement for each supported precision;
- backend capability matches and estimated temporary memory;
- available host/device memory from runtime discovery.

More advanced structural features may be added when they improve measured prediction quality.

### 3.2 Planning process

1. Validate QCI and required features.
2. Check backend capability declarations.
3. Compute inexpensive structural features.
4. Eliminate plans that exceed hard resource limits.
5. Estimate time, peak memory, data movement, and approximation/error characteristics for remaining plans.
6. Select a plan under the user's objective (latency, memory, exactness, throughput, or a declared combination).
7. Explain the selected plan, alternatives rejected, assumptions, and uncertainty.
8. Re-check allocations at runtime and fail safely if estimates were wrong.

Cost models are estimates calibrated against benchmark data. A planner may return “no supported plan within budget”; it must not invent a viable backend.

### 3.3 User controls

Expose controls equivalent to:
- backend: `auto`, `state-vector`, `stabilizer`, `tensor-network`, or a named experimental backend;
- precision: `complex64` or `complex128`, where supported;
- host-memory and GPU-memory limits;
- exact-model or explicitly approximate mode, where supported;
- random seed and sampling configuration;
- plan explanation and diagnostic verbosity.

Explicit backend selection must fail clearly when unsupported. Automatic selection must not silently change exactness mode. The user must be able to inspect the selected backend and execution configuration.

## 4. Execution and memory safety

- Check every large allocation against configured budgets.
- Track current and peak host/device memory separately.
- Include temporary buffers and intermediate tensors in peak estimates.
- Avoid unnecessary full-state copies.
- Use bounded work queues and backpressure.
- Reuse buffers only when ownership and lifetimes are explicit.
- Do not serialize large numerical arrays through JSON or orchestration messages as a hot path.
- Provide cancellation and cleanup semantics.
- On resource exhaustion, return a structured error with attempted plan, estimated/observed use, and the failed allocation class.
- Never automatically switch exact-model execution to approximate execution without explicit user permission.
- Treat resource estimates as advisory; allocation checks and failure handling are mandatory.

## 5. Correctness and verification boundary

### 5.1 Semantic correctness

Every backend must implement the same QCI operation meaning for the features it advertises. For small circuits, test against analytic cases and independent implementations. Backend capability declarations must reflect tested support, not aspirational tables.

### 5.2 Optimizer interaction

QSim consumes circuits and optional optimization results. It must not assume that an optimized circuit is correct merely because it came from QOpt. Transformation provenance and proof status belong in the execution metadata.

### 5.3 Lean proof scope

Lean 4 may prove mathematical gate identities, circuit semantics, and selected rewrite rules. A proof of a rewrite lemma does not automatically prove:
- the parser or serializer;
- the optimizer implementation faithfully applies the theorem;
- floating-point kernels;
- memory allocation and indexing code;
- FFI ownership or ABI behavior;
- CUDA kernels, drivers, or device behavior;
- runtime scheduling and cancellation.

The project must identify exactly what has been proved and what is supported by tests only. Numerical and implementation correctness require their own validation.

## 6. Benchmarking

A benchmark suite must cover multiple workload families, not just random circuits:

- Clifford-heavy circuits;
- Clifford+T circuits with varying non-Clifford density;
- QFT-like structured circuits;
- QAOA/VQE-style parameterized circuits;
- low-connectivity and high-connectivity interaction graphs;
- shallow and deep circuits;
- random circuits at increasing sizes;
- measurement-heavy circuits;
- low-entanglement/local circuits suitable for MPS experiments.

Record:
- circuit family, generator, and seed;
- logical qubits, operation count, depth, gate histogram, and relevant structure metrics;
- backend and version;
- exact/approximate mode, precision, and approximation settings;
- wall-clock time and throughput;
- configured and observed peak host RAM and GPU VRAM;
- planner estimate versus observed resource use;
- numerical error or distribution distance where applicable;
- output type and completion status;
- hardware, driver, compiler, and dependency versions.

Use small correctness benchmarks in CI and larger performance benchmarks manually or on controlled runners. No noisy laptop result should be presented as a universal performance claim. A result for one circuit family must not be generalized to all circuits with the same qubit count.

## 7. Error model and diagnostics

Errors must be structured and actionable. Initial categories include:
- parse or QCI validation failure;
- unsupported gate or control-flow feature;
- backend capability mismatch;
- no execution plan within configured budgets;
- resource budget exceeded;
- allocation or device initialization failure;
- numerical instability or failed normalization check;
- cancellation or worker failure;
- internal invariant violation.

Diagnostics should include stable error code, message, source operation identifier/span where available, selected plan, resource estimates, observed use, and safe remediation suggestions. Never silently drop gates or silently change exactness mode.

## 8. Testing strategy

Testing layers:
1. Unit tests for gate application, tableau updates, tensor indexing, contraction planning, and QCI validation.
2. Golden tests for frontend parsing and canonical QCI.
3. Differential tests across backends on small circuits.
4. Property-based tests with reproducible seeds and shrinking.
5. Lean theorem checks for the rewrite rules marked formally verified.
6. Fuzzing of parsers and serialization boundaries.
7. Memory-budget, cancellation, and resource-exhaustion tests.
8. Reproducibility tests for seeded sampling under a fixed backend/runtime contract.
9. Benchmark regression tests on controlled hardware.

Every backend must pass its correctness suite before it can be selected by automatic planning.

## 9. Explicitly deferred

- A universal exact simulator for arbitrary large circuits.
- Automatic exact-to-approximate fallback.
- Complex hybrid dispatch before standalone backends are reliable.
- Distributed tensor contraction or distributed state storage as an initial requirement.
- GPU support as a prerequisite for CPU simulation.
- Any claim that a fixed number of qubits or a fixed MPS bond dimension guarantees a successful run.

The CPU backend also exposes `run_shots_counts`, which aggregates complete
classical-register bit strings into `ShotCounts` rather than retaining each
per-shot result. Counts use the classical register's index order (bit zero
first); empirical probabilities are available through `ShotCounts::probability`.
This reduces retained result memory to the number of distinct observed
classical outcomes, and the counts path does not construct per-shot `SimulationResult` diagnostics or generator strings. It executes sequentially while reusing one stabilizer tableau and one classical-register scratch buffer across shots. Deterministic Z-measurement also reuses a per-simulator row-echelon workspace and its Pauli scratch rows; basis rows are retained and cleared between deterministic measurements. Reduction advances through the leading non-identity X/Z bit of each intermediate Pauli row, skipping empty pivot columns while retaining the full 2n-bit Pauli-space elimination. The completed basis is cached across consecutive deterministic measurements, which do not change the stabilizer state; non-identity gates, random measurement collapse, and shot reinitialization invalidate it. A bit-vector key is cloned only when a new distinct outcome is first observed; parallel execution remains a future optimization.
