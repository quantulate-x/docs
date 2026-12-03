> **Historical draft — not normative.** This draft predates the current platform direction and QSim design. It is preserved for reference only. For current requirements, use [QSim design](../specifications/qsim.md), [QCI specification](../specifications/qci.md), and [Platform direction](../vision/platform-direction.md). In particular, this archived draft's language assignments and implementation suggestions are not current commitments.

---

# Quantulatex Backend Architecture

> **Document status:** Proposed specification, draft 0.1  
> **Related documents:** [Architecture](../architecture/overview.md), [Circuit IR](../specifications/qci.md)  
> **Implementation status:** Design contract only; this document does not claim that any backend is implemented or benchmarked.

This document defines how Quantulatex represents, selects, budgets, and executes simulation backends. Backend selection is an explicit, explainable decision based on circuit semantics, structural estimates, requested outputs, and available resources.

Quantulatex does not promise efficient classical simulation of arbitrary large, highly entangled universal circuits. It MUST NOT silently change an exact request into an approximate computation.

The words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are normative.

## 1. Backend contract

### 1.1 Separation of concerns

A backend is an execution implementation for a declared mathematical representation. It MUST NOT redefine the IR semantics.

Each backend adapter MUST expose:
- Stable backend identifier and implementation version.
- Supported IR schema versions and operation kinds.
- Supported control-flow, measurement, and reset behavior.
- Supported output requests (state vector, amplitudes, probabilities, samples, expectation values, etc.).
- Exact-model or approximate-model classification for each execution mode.
- Numeric precision and approximation parameters.
- Resource estimates, observed peak allocations, and allocation failures.
- Structured diagnostics for unsupported features and numerical failures.

A backend MUST validate the complete circuit and requested output before starting execution. Unsupported operations MUST cause a structured failure; they MUST NOT be skipped.

### 1.2 Capability matching

Capability matching is a hard filter, not a score. A backend is eligible only if it supports every required semantic feature and requested result.

Examples:
- A stabilizer backend is eligible for supported Clifford operations and measurement/reset semantics. A circuit containing an unsupported non-Clifford gate is not eligible for ordinary tableau execution.
- A state-vector backend can represent the full pure state for the supported gate set and can support measurement trajectories if its dynamic-circuit implementation is enabled.
- A pure-state tensor-network backend cannot claim support for arbitrary noisy channels unless it implements a suitable channel representation.
- An MPS backend with truncation is approximate. It is not eligible for an exact request if it can discard nonzero singular values.
- A backend that produces samples but not a full state vector is not eligible for a request requiring the full state vector.

The planner MUST distinguish unsupported features from plans predicted to exceed resource limits.

### 1.3 Execution request and result metadata

An execution request SHOULD specify:
- Required output kind and requested observables.
- Exactness policy: exact_only or approximation_allowed.
- Numeric precision: f64 or f32, where supported.
- Host-memory and device-memory budgets.
- Optional wall-clock or operation budget.
- Shot count and seed policy for sampling.
- Approximation tolerance and hard limits, only when approximation is allowed.

Every result MUST report:
- Backend and backend version.
- Exact-model or approximate-model status.
- Numeric precision.
- Effective seed and RNG algorithm version when randomness is used.
- Relevant resource estimates and observed peak memory.
- Approximation method, parameters, and error indicators, or an explicit statement that no intentional approximation was used.
- Warnings, fallbacks, and limitations.

A result MUST NOT label floating-point simulation as mathematically exact. Use “exact model / floating-point numerics” for ordinary state-vector or untruncated tensor-network execution, and “approximate model” when the algorithm intentionally truncates or samples an internal representation.

## 2. Common resource model

### 2.1 State-vector lower bound

A dense state vector for \(n\) qubits contains \(2^n\) complex amplitudes:

\[
M_{\mathrm{state}} = 2^n B_{\mathrm{amp}}.
\]

where \(B_{\mathrm{amp}}\) is 8 bytes for `complex64` and 16 bytes for `complex128`.

| Qubits | complex64 | complex128 |
|---:|---:|---:|
| 20 | 8 MiB | 16 MiB |
| 24 | 128 MiB | 256 MiB |
| 26 | 512 MiB | 1 GiB |
| 27 | 1 GiB | 2 GiB |
| 28 | 2 GiB | 4 GiB |
| 29 | 4 GiB | 8 GiB |
| 30 | 8 GiB | 16 GiB |

These are payload sizes, not safe allocation limits. Kernels may need temporary buffers, output buffers, index data, allocator overhead, and runtime memory. A planner MUST estimate peak memory, not merely final state size.

### 2.2 Resource budgets

The simulator MUST NOT assume a fixed development machine or publish default budgets tied to a particular GPU model, memory capacity, or CPU. Resource budgets MUST be configurable and derived from user policy and runtime availability.

| Resource | Budget policy | Notes |
|---|---|---|
| Host memory | Runtime/user configured | Leave capacity for the operating system and other applications |
| Device memory | Runtime/user configured | Account for display, driver, context, and other allocations where applicable |
| CPU threads | Detected and configurable | Avoid oversubscription |
| Tensor intermediates | Within selected host/device budget | Peak intermediate is decisive |

These budgets are policy inputs, not guaranteed safe limits. The runtime MUST query available memory at execution time and MUST handle allocation failure even after a successful estimate.

A user-configured budget MUST be treated as a hard ceiling for Quantulatex-owned allocations. If a backend cannot enforce or reliably account for a memory category, it MUST report that limitation and use a conservative estimate.

### 2.3 Safety margin and allocation accounting

The planner SHOULD reserve a configurable safety margin (initially at least 10% of the simulator budget) for estimation error and allocator overhead. It MUST account for:
- Main state or tensor storage.
- Temporary gate and contraction buffers.
- Double buffering or copies during transformations.
- Output materialization.
- GPU context and library workspace where measurable.
- Host-device staging buffers.
- Per-thread scratch space.

Memory estimates MUST identify whether they are lower bounds, conservative upper bounds, or heuristic estimates. A heuristic estimate MUST NOT be presented as a guarantee.

### 2.4 Complexity estimates

The planner SHOULD estimate both time and peak memory. For dense state-vector gates, a generic one-qubit gate touches \(O(2^n)\) amplitudes; two-qubit gates also scale as \(O(2^n)\), with a larger constant. Circuit depth and gate count matter after the exponential state-size check.

A backend complexity estimate MUST include requested outputs. Materializing all \(2^n\) probabilities or amplitudes may dominate a computation that could otherwise answer a small set of observables.

## 3. State-vector backend

### 3.1 Purpose and semantics

The state-vector backend is the reference numerical implementation for small and medium circuits. It stores every computational-basis amplitude and applies IR operations according to the bit-order and target-order rules in ir.md.

It MUST be the initial differential-testing oracle for other backends on circuits that fit its resource budget. It is an exact-model / floating-point-numerics backend for unitary evolution, with floating-point rounding error.

### 3.2 CPU implementation

The CPU implementation SHOULD be written in Rust and provide:
- Contiguous aligned amplitude storage.
- Correct q0-least-significant-bit indexing.
- Specialized kernels for common one- and two-qubit gates.
- A generic validated matrix path for supported gate arities.
- Parallel execution only where workload size justifies thread scheduling overhead.
- Bounded scratch allocation and explicit peak-memory accounting.

The implementation SHOULD begin with a simple, obviously correct scalar kernel, then add SIMD and parallel variants behind the same conformance suite. Optimized kernels MUST be compared against the reference kernel.

### 3.3 GPU implementation

The GPU backend MAY use CUDA and appropriate NVIDIA libraries after a minimal end-to-end compatibility prototype is validated on supported drivers and toolchains.

Requirements:
- GPU availability is optional; CPU execution MUST remain usable.
- Device-memory estimates MUST include state, scratch, temporary copies, and output buffers.
- Host-device transfers MUST be included in the planner's cost estimate.
- Repeated small gates SHOULD be batched or kept resident on the GPU where practical.
- The runtime MUST NOT copy the full state to the host after every gate.
- A GPU allocation or execution failure MUST produce a structured error. Restarting on CPU is allowed only if the runtime can safely reconstruct the pre-execution state or restart the whole circuit from a known initial state.
- A CPU fallback MUST be reported. It MUST NOT imply that an infeasible CPU state vector has become feasible.

The planner MUST account for currently available device memory and may reject a circuit whose raw state vector appears to fit but whose full working set does not.

### 3.4 Precision

- complex128 SHOULD be the reference precision for correctness tests.
- complex64 MAY be selected for performance when requested or when the API explicitly permits it.
- The selected precision MUST be visible in the result.
- Cross-precision tests SHOULD compare with tolerances appropriate to circuit size and operation count, not require bitwise equality.
- The runtime SHOULD monitor norm drift for pure-state unitary evolution. A norm outside configured tolerance MUST produce a warning or numerical-failure result; silently renormalizing is not a substitute for diagnosing a faulty kernel.

### 3.5 Outputs

The backend MAY provide final state vectors, selected amplitudes, probabilities, samples, and expectation values. It SHOULD avoid materializing a full probability array when only a small set of observables or samples is requested.

## 4. Stabilizer tableau backend

### 4.1 Purpose

The stabilizer backend represents stabilizer states using a binary tableau rather than \(2^n\) complex amplitudes. It is the preferred exact-model backend for circuits in the supported Clifford subset, where it can scale to substantially more qubits than dense state-vector simulation.

Its favorable complexity does not extend to arbitrary universal circuits.

### 4.2 Initial supported operations

The first tableau implementation SHOULD support:
- Clifford gates: H, S, Sdg, X, Y, Z, CX (controlled-X), CZ, SWAP, and I.
- Computational-basis measurement with state update.
- Reset, if implemented with semantics equivalent to the IR reset contract.
- Supported classical conditions only when the runtime preserves the same trajectory semantics.

The following are non-Clifford and MUST be rejected by the basic tableau backend unless a separately specified extension is selected: T, Tdg, arbitrary-angle RX, RY, RZ, and arbitrary non-Clifford controlled gates.

The planner MUST NOT silently approximate or ignore non-Clifford operations. It MAY select another eligible backend if the entire circuit fits that backend's resource budget.

### 4.3 Representation and complexity

A conventional pure stabilizer tableau stores \(2n\) generator rows with \(O(n)\) binary data per row, giving \(O(n^2)\) bits of core tableau storage, plus metadata and scratch space. Gate and measurement costs depend on the chosen tableau algorithm and are polynomial in \(n\); the implementation MUST document the actual algorithm and measured complexity.

Use packed bitsets where practical. The implementation MUST test phase-bit updates, row operations, measurement determinism, and reset carefully; phase bugs can produce plausible but incorrect results.

### 4.4 Exactness and outputs

Tableau evolution for supported Clifford operations is exact at the stabilizer-model level. Measurement remains probabilistic and MUST use the runtime RNG contract.

The backend SHOULD support samples and selected Pauli expectation values. It MUST reject output requests it cannot answer exactly and efficiently, such as a fully materialized dense state vector beyond the configured output budget. If a full state vector is requested and tableau expansion is exponential, the planner MUST estimate that expansion and enforce the same memory budget.

### 4.5 Non-Clifford extensions

Methods such as stabilizer decomposition or sum-over-Cliffords MAY be explored later. They are not part of the basic tableau backend. Their cost can grow with non-Clifford resource (for example, \(T\)-count or stabilizer rank), and truncation or sampling must be labeled approximate. Such methods require a separate capability contract and error model.

## 5. Tensor-network backends

### 5.1 Two distinct execution modes

“Tensor network” is not one exactness class. Quantulatex MUST distinguish:

1. **Exact contraction:** represent the circuit or state as a tensor network and contract it without truncating nonzero contributions. This is exact-model / floating-point numerics. The contraction may still require exponential time or memory.
2. **Truncated MPS or other bounded representation:** use decomposition (for example, SVD) and discard or approximate components to keep tensor sizes bounded. This is an approximate model unless the implementation proves that no nonzero component was discarded.

A backend identifier and result metadata MUST distinguish these modes.

### 5.2 Exact contraction backend

An exact contraction backend SHOULD support output-focused computation, including selected amplitudes, probabilities, marginals, and expectation values, without materializing the full state vector when possible.

The planner MUST consider:
- Circuit tensor-network graph structure.
- Qubit connectivity and gate order.
- Candidate contraction order.
- Largest intermediate tensor size.
- Estimated floating-point operation count.
- Reuse opportunities across observables or repeated circuit structure.
- Measurement and classical-control boundaries.
- Available host/device memory.

Contraction order can change runtime and peak memory dramatically. The contraction planner SHOULD use bounded heuristics (for example, greedy or slicing-based search) with an explicit planning budget. It MUST report when a path is heuristic or when the search budget was exhausted.

An exact contraction is not automatically efficient. If the predicted largest intermediate exceeds the memory budget, the planner MUST reject the plan or seek another exact plan, such as slicing, if implemented. It MUST NOT silently truncate tensors.

Slicing can reduce peak memory by splitting a contraction into independent subproblems, but may increase total work. The planner MUST estimate the added work and report the slicing strategy.

### 5.3 Matrix Product State (MPS)

MPS represents a multi-qubit state as a chain of tensors connected by bond indices. For a typical uniform bond dimension \(\chi\), storage is approximately \(O(n\chi^2)\) for bulk tensors (with boundary and physical dimensions affecting constants). Gate application and re-canonicalization costs depend on \(\chi\), gate locality, and the decomposition algorithm.

MPS is attractive when entanglement across the chosen ordering remains limited. It is not a general compression guarantee:
- Bond dimension can grow rapidly with entanglement.
- Long-range interactions can require costly swaps or a different contraction plan.
- Deep circuits can produce large intermediate bonds.
- A high qubit count alone does not imply a small MPS.

The implementation MUST expose at least:
- Qubit ordering.
- Maximum bond dimension, if bounded.
- Singular-value truncation policy and cutoff.
- Decomposition algorithm.
- Truncation statistics, including discarded singular-value weight where available.
- Whether any truncation actually occurred.

If no truncation occurs, the result may be classified as exact-model / floating-point numerics, subject to numerical decomposition error. If nonzero components are discarded, the result MUST be classified as approximate.

### 5.4 Approximation contract

Approximate MPS execution MUST be opt-in through approximation_allowed. It MUST expose all configured truncation limits and report observed truncation.

The runtime SHOULD report cumulative discarded weight and a documented error indicator. It MUST NOT claim that discarded weight is automatically a rigorous bound on every requested observable's absolute error unless that bound has been established for the algorithm and output.

A requested tolerance is a target, not a promise. If the backend cannot meet it within resource limits, it MUST return a tolerance-not-met result or fail; it MUST NOT silently relax the tolerance.

Approximation MUST never be introduced merely because an exact backend runs out of memory.

### 5.5 Dynamic circuits and channels

Mid-circuit measurement, reset, and classical branching can reduce tensor-network reuse and cause branch growth. Each tensor backend MUST declare which of these features it supports and under what execution model.

Noisy channels and density-matrix simulation are outside the initial pure-state tensor-network scope. They require a separately specified representation and often have much higher resource costs.

## 6. Decision diagrams and other compressed representations

Decision diagrams MAY be investigated as an experimental backend or state representation. They can compress repeated substructure and regular amplitude patterns, but their node count can also grow exponentially.

They MUST NOT be treated as a universal compression layer or selected based solely on qubit count. Before promotion beyond experimental status, a prototype must demonstrate:
- A defined canonical representation and correctness invariants.
- A workload class where it consistently improves on existing backends.
- Predictable memory accounting and a hard node budget.
- Stable behavior under variable ordering and reordering.
- Differential tests against the state-vector oracle on small circuits.

If the node budget is exceeded, the backend MUST fail or hand control back to the planner before execution. It MUST NOT discard nodes or amplitudes without an explicitly specified approximate mode.

## 7. Adaptive backend planner

### 7.1 Selection stages

The planner SHOULD use these stages:

1. Validate IR version, operations, operands, parameters, and required features.
2. Resolve output: full state, selected amplitudes, samples, probabilities, marginals, or expectation values.
3. Analyze structure: qubit count, gate histogram, Clifford/non-Clifford classification, depth, interaction graph, connectivity, measurement/reset locations, and candidate partitions.
4. Filter capabilities.
5. Estimate peak host RAM, VRAM, temporary storage, planning time, and execution work.
6. Rank eligible plans by predicted runtime, memory headroom, transfer overhead, and uncertainty.
7. Explain the selected plan and why alternatives were rejected.
8. Execute under budget and emit diagnostics on failure.

### 7.2 Initial decision policy

The initial planner SHOULD use conservative, explainable rules rather than a learned model:

| Circuit/output characteristics | Candidate backend |
|---|---|
| Entire circuit is supported Clifford and requested output is supported | Stabilizer tableau |
| Dense full-state output is required and state fits budget | CPU or GPU state vector |
| Dense state fits device budget and GPU is predicted to beat CPU after transfers | GPU state vector |
| Output is a small set of amplitudes/observables and exact contraction plan fits | Exact tensor network |
| Entanglement is expected to remain bounded and approximation is allowed (or no truncation occurs) | MPS |
| Repeated structure suggests strong DD compression and experimental mode is enabled | Decision diagram |
| No eligible plan fits limits | Reject with resource/feature explanation |

The planner MUST NOT choose MPS merely because qubit count exceeds the state-vector limit. It needs evidence or a user-selected mode and MUST enforce bond and memory budgets.

### 7.3 Cost model and uncertainty

Cost estimates are predictions, not guarantees. Each estimate SHOULD include:
- Estimated peak bytes and safety margin.
- Estimated arithmetic or contraction work.
- Estimated host-device transfer volume.
- Planning overhead.
- Confidence class: measured, analytical lower bound, conservative bound, or heuristic.
- Dominant uncertainty.

The planner SHOULD learn from local benchmark history only if the model remains reproducible and explainable. A learned estimate MUST NOT override hard capability or memory checks.

### 7.4 Explicit backend selection

Users MAY force a backend. Forced selection bypasses ranking, not validation or safety limits. If the backend cannot support the circuit, output, exactness policy, or resource budget, execution MUST fail.

The runtime SHOULD provide a dry-run or explain-plan mode that reports eligibility and estimates without allocating the full simulation state.

## 8. Hybrid and partitioned execution

Hybrid execution can combine representations, but boundaries must preserve quantum correlations and classical dependencies.

Safe initial opportunities include:
- Independent circuits or shots executed as separate jobs.
- Disconnected qubit components with no entangling gates between them and a product initial state.
- Classical preprocessing and postprocessing around a quantum simulation.
- Exact stabilizer subroutines when a proven decomposition preserves whole-circuit semantics.

A circuit MUST NOT be split into independent quantum subsystems merely because gates are temporarily disjoint. Entanglement created earlier can cross the proposed boundary. The planner needs a sound separability proof or must retain the joint representation.

Converting between backends is permitted only through a defined conversion contract. A conversion that expands a compressed state into a dense vector MUST be charged against memory and time budgets. A conversion that truncates or samples MUST be labeled approximate.

The initial implementation SHOULD prioritize independent-shot parallelism and provably disconnected components. More complex dynamic partitioning is deferred until correctness and conversion costs can be tested.

## 9. Randomness and reproducibility

All stochastic backends MUST use the execution RNG contract defined by the runtime and referenced by ir.md.

Requirements:
- User-provided seeds MUST be recorded.
- Independent shots SHOULD use deterministic substreams derived from the root seed and shot index.
- Parallel scheduling MUST NOT change the logical random stream assigned to a shot.
- Backend-specific sampling algorithms MAY produce different sample sequences; cross-backend tests SHOULD compare distributions unless identical stream consumption is specified.
- The RNG algorithm and version MUST be included in reproducibility metadata.
- A backend MUST NOT use an undocumented global RNG.

For deterministic unit tests, fixed seeds and small circuits MUST produce repeatable outcomes within the same supported runtime/backend version.

## 10. Numerical accuracy and result semantics

### 10.1 Error categories

The runtime MUST distinguish:
- Floating-point roundoff.
- Approximation from truncation or compression.
- Sampling uncertainty from finite shots.
- Heuristic uncertainty in resource estimates.
- Algorithmic/model error, if a future backend introduces one.

These categories MUST NOT be combined into a single unlabeled accuracy number.

### 10.2 Diagnostics

Where meaningful, backends SHOULD report:
- State norm deviation for pure states.
- Probability normalization deviation.
- Hermiticity/trace checks for future density-matrix support.
- Discarded singular-value weight for truncated decompositions.
- Contraction residual or numerical stability indicators where available.
- Confidence intervals for sampled estimates, with the statistical method named.

A warning threshold MUST be configurable and documented. Numerical failure MUST be distinguishable from unsupported operations or resource exhaustion.

### 10.3 Exactness policy

- exact_only: reject any execution plan that intentionally truncates, uses approximate compression, or substitutes an approximate algorithm.
- approximation_allowed: permit only explicitly configured approximate modes; return their parameters and diagnostics.
- Sampling is an output mode, not automatically an approximation to circuit evolution. Finite-shot estimates of probabilities or expectation values have sampling uncertainty and MUST report it.
- Floating-point precision selection does not change the ideal circuit model, but changes numerical error and MUST be reported.

## 11. Failure modes and required behavior

| Condition | Required behavior |
|---|---|
| Unsupported gate or IR feature | Reject before execution with operation identity and feature |
| Exact state exceeds memory budget | Reject or select another eligible exact backend |
| GPU unavailable/incompatible | Use CPU only if eligible and allowed; report fallback |
| Allocation fails after planning | Stop safely, release owned allocations, report actual and estimated usage |
| Tensor contraction plan exceeds budget | Try another exact plan/slicing if implemented, otherwise reject |
| MPS bond limit reached | If approximation is allowed, apply only configured truncation; otherwise reject |
| Approximation tolerance cannot be met | Return tolerance-not-met or fail; do not relax it |
| Tableau encounters non-Clifford gate | Reject or re-plan before execution; never ignore the gate |
| Numerical invariant fails | Return numerical-failure status with diagnostics |
| Cancellation or time limit | Stop at a safe checkpoint where possible and report incomplete execution |

A backend MUST NOT return a success-shaped partial result after execution failure. Partial artifacts, if exposed for debugging, MUST be marked incomplete and non-authoritative.

## 12. Testing and benchmarking

### 12.1 Correctness tests

Every backend MUST pass:
- IR conformance tests for operand order and q0 least-significant-bit convention.
- Gate-by-gate tests against known matrices.
- Small-circuit differential tests against the CPU state-vector reference.
- Measurement distribution tests with statistical tolerances and fixed seeds.
- Reset and repeated classical-write tests.
- Unsupported-feature rejection tests.
- Resource-limit and allocation-failure tests.
- Serialization and cross-language boundary tests.

For stabilizer circuits, generate random Clifford circuits and compare supported probabilities/expectations with state-vector results on small widths. For MPS and tensor networks, compare amplitudes, probabilities, or observables on small circuits, including high-entanglement cases and unfavorable qubit orderings.

### 12.2 Property-based testing and shrinking

Property-based generators SHOULD produce valid circuits with controlled distributions of:
- Qubit count and depth.
- Clifford/non-Clifford gate ratio.
- Interaction graph topology.
- Entangling-gate density.
- Measurement/reset frequency.
- Output request type.

When a mismatch is found, shrinking SHOULD preserve IR validity and the semantic feature under investigation. The minimized circuit, seed, backend versions, precision, and execution plan SHOULD be stored as a regression fixture.

A shrinker MUST NOT remove the operation responsible for a required feature and then claim the original failure has been reproduced. Shrink results should record preservation constraints.

### 12.3 Performance benchmarks

Benchmarks MUST record hardware, OS, compiler/toolchain, backend version, precision, thread count, GPU driver/runtime, and memory budgets.

Benchmark families SHOULD include:
- Clifford-only circuits.
- Clifford+T circuits with varying non-Clifford counts.
- Low-entanglement 1D nearest-neighbor circuits.
- Higher-entanglement and long-range interaction circuits.
- Shallow and deep circuits.
- Circuits with mid-circuit measurement/reset.
- Different output workloads: full state, selected amplitudes, expectation values, and shots.

Report wall-clock time, peak host RAM, peak VRAM, planning time, transfer time where measurable, and approximation diagnostics. Separate cold-start/JIT/compilation time from steady-state execution.

A benchmark MUST NOT compare different output workloads or silently compare approximate and exact results as if equivalent. Performance claims MUST include the circuit family and resource configuration; no single maximum-qubits number is a meaningful general measure.

## 13. Implementation sequence

Recommended implementation order:

1. Define backend trait/API and structured result/error types in Rust.
2. Implement a scalar CPU state-vector reference with IR conformance tests.
3. Implement the stabilizer tableau backend and Clifford differential tests.
4. Add resource estimation and a dry-run planner.
5. Benchmark CPU kernels and add SIMD/threading where justified.
6. Prototype GPU state-vector execution and validate the full toolchain on supported hardware.
7. Add exact tensor-network contraction for output-focused workloads.
8. Add MPS with explicit approximation controls and diagnostics.
9. Evaluate decision diagrams only against representative benchmark evidence.
10. Add safe hybrid execution and orchestration only when single-process plans are well understood.

Lean proofs should target mathematical rewrite rules and selected semantic invariants. They do not replace numerical backend tests. Haskell should own high-level analysis and plan explanations; Rust should own execution and memory enforcement. Elixir orchestration remains optional and should not be on the hot path.

## 14. Open design decisions

The following require prototypes or further specification before implementation:
- Exact Rust backend API and FFI boundary.
- CUDA integration route and supported driver/toolchain matrix.
- Tensor contraction planner and path-cache format.
- MPS truncation metric and its documented error interpretation.
- Exact output API for amplitudes, marginals, observables, and shots.
- RNG algorithm/version and parallel stream derivation.
- Backend plan serialization and cache invalidation.
- Whether decision diagrams provide a repeatable advantage on target workloads.

These decisions MUST be resolved with conformance tests and reproducible benchmarks rather than assumptions.

## 15. References

These references provide implementation context, not normative Quantulatex semantics:

- NVIDIA CUDA-Q tensor-network simulators: https://nvidia.github.io/cuda-quantum/latest/using/backends/sims/tnsims.html — distinguishes exact tensor-network contraction from truncated MPS simulation and documents workspace considerations.
- NVIDIA cuQuantum tensor-network APIs: https://docs.nvidia.com/cuda/cuquantum/latest/python/tensornet.html — describes contraction-oriented outputs such as amplitudes, reduced density matrices, and expectation-value workflows.
- PennyLane Lightning Tensor: https://docs.pennylane.ai/projects/lightning/en/stable/lightning_tensor/device.html — documents MPS and exact tensor-network execution modes.
- Pawsey GPU circuit simulation guide: https://pawsey.atlassian.net/wiki/spaces/US/pages/1353023551/GPU+Circuit+Simulation — summarizes state-vector memory scaling and MPS entanglement limitations.

Quantulatex's IR and backend contracts remain authoritative for Quantulatex implementations.
