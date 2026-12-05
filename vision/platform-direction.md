# Quantum Development Platform — Direction and System Specification

> **Status:** Project direction, design baseline v0.2  
> **Normative intent:** This document is the canonical statement of product scope and architectural boundaries. Component specifications may refine it but MUST NOT silently contradict it.  
> **Implementation status:** This is a design target, not a claim that the listed components or scale targets have been achieved.

## 1. Product definition

The project is a **Quantum Development Platform**: a set of composable tools for constructing, analyzing, optimizing, verifying, shrinking, and simulating quantum circuits.

It is not defined as a universal quantum computer emulator, and it does not promise efficient classical simulation of arbitrary quantum states. The platform's value is the integration of independently useful components under explicit semantic contracts:

- a shared circuit representation;
- failure-preserving circuit shrinking;
- mathematically checked transformation rules;
- candidate optimization and cost-based planning;
- multiple simulation algorithms with explicit capability limits;
- bounded parallel execution of independent circuit jobs;
- optional GPU acceleration and future multi-machine execution over a network.

The platform should help developers work with large quantum circuits even when a complete simulation is impossible. Circuit representation, static analysis, optimization, test-case reduction, and selected observables can remain useful independently of full-state simulation.

## 2. Goals

1. **Represent large circuits:** support compact, validated representations of circuits with very large logical widths and operation counts, subject to documented implementation limits.
2. **Find useful reductions:** minimize failing circuits and test cases while preserving a caller-defined failure predicate.
3. **Make transformations accountable:** attach explicit semantic contracts to rewrites and verify selected rules with Lean 4.
4. **Explore optimization safely:** search equivalent circuit forms, estimate their costs, and accept only transformations whose declared correctness condition is checked.
5. **Simulate by structure:** offer different simulation representations and select only methods whose capabilities and estimated resource costs fit the workload.
6. **Make limits visible:** report exact-model versus approximate execution, numerical precision, memory estimates, measured resource use, and unsupported features.
7. **Remain modular:** each component must be independently testable and useful; no component may require the entire language/runtime stack merely to function.
8. **Start on ordinary hardware:** CPU-only operation is a first-class path. GPU support is optional and must demonstrate measured benefit.

## 3. Non-goals and hard constraints

- No claim that an arbitrary large quantum state can be stored or simulated on a particular machine. Feasibility depends on circuit structure, representation, algorithm, and available resources.
- No inference that a circuit is easy merely because its qubit count is small, or hard merely because its qubit count is large.
- No promise that MPS, tensor networks, stabilizer methods, decision diagrams, or hybrid methods avoid exponential worst cases.
- No claim that shrinking always produces a globally smallest circuit or that a large input will shrink to a predetermined size.
- No claim that a Lean proof of a mathematical rewrite proves the parser, compiler, FFI, CUDA kernel, driver, allocator, or complete application correct.
- No silent switch from exact-model to approximate execution.
- No mandatory CUDA or distributed runtime in the initial implementation. The selected serialization formats apply when their respective data boundaries are introduced.
- No use of unverified rewrite rules as though they had formal proof coverage.

## 4. System map

Arrows show dependency or data consumption, not mandatory network calls:

```text
                 qci
          ________|___________
         |        |           |
         v        v           v
      qshrink   qopt         qsim <----- qcuda
                  |            ^        optional
                  v            |
                qproof      qplanner
                           planning only

       q9x composes user-facing workflows.
       parallel executes independent jobs locally after backend selection.
       qorchestrator consumes plans and manages multi-machine jobs.
       qreport consumes result and diagnostic artifacts.
```

The core dependency direction is QShrink/QOpt/QSim/QPlanner to QCI, QOpt to QProof, QPlanner to QSim, and QCUDA to QSim's backend contract. QSim MUST NOT depend on QPlanner. QOrchestrator may call QPlanner and QSim but does not duplicate backend selection. `q9x` is a user-facing composition layer; QReport is a post-execution reporting layer.

This is a logical component map, not a requirement to build a distributed service graph. Early components should communicate through in-process APIs and versioned files/fixtures where practical. Introduce process boundaries only when isolation, independent release cycles, or measured throughput justify them.

## 5. Component responsibilities

### 5.1 `qci` — canonical quantum circuit representation

The shared semantic contract for frontends, shrinkers, optimizers, verifiers, and simulators.

Responsibilities:
- versioned, language-neutral circuit and operation model;
- explicit gate definitions, operand order, parameter units, and control semantics;
- stable operation identifiers and optional source provenance;
- validation and capability/feature declarations;
- canonical fixtures and cross-implementation conformance tests.

The existing [QCI specification](../specifications/qci.md) is the detailed starting specification. The IR describes logical circuit meaning, not a simulator's private tensor layout, GPU buffer format, or distributed execution protocol.

### 5.2 `qshrink` — quantum circuit shrinking

The first flagship component and the first user-facing research deliverable.

Input:
- a circuit or test case expressed through `qci`;
- a caller-supplied failure predicate/oracle;
- a declared set of permitted reduction operations;
- execution budget, reproducibility settings, and optional diagnostics.

Output:
- a smaller candidate that still satisfies the same failure predicate;
- a reduction trace sufficient to explain what was attempted and accepted;
- the oracle result and resource/termination status;
- a statement of the minimization guarantee actually achieved.

Reduction families may include:
- removing operations or contiguous operation ranges;
- removing unused qubits or safely reducible qubit subgraphs;
- simplifying gate parameters or replacing operations with simpler representatives;
- reducing structured blocks while preserving valid IR;
- causal-cone reduction only when the selected observable, output contract, and dependency analysis make the reduction sound.

**Guarantee:** the initial target is a reproducible **1-minimal result relative to the enabled reduction operators and oracle**, when the algorithm completes. This means no single permitted reduction remains accepted; it does not mean globally minimum under every possible circuit representation. If a budget expires, return the best known failing candidate and mark the result as incomplete.

The shrinker does not itself prove that an oracle is correct. It preserves the oracle's reported predicate. The oracle may be a test, differential comparison, simulator error, compiler mismatch, resource-limit failure, or another explicitly defined condition.

A large circuit is not guaranteed to shrink dramatically. In particular, examples such as “millions of qubits to a few qubits” are illustrative possibilities only, never promised performance or correctness claims.

### 5.3 `qproof` — formal verification

Lean 4 is used to formalize the semantics of a deliberately scoped gate language and prove selected properties.

Responsibilities:
- definitions of circuit and gate semantics;
- theorem-backed rewrite identities and preconditions;
- explicit equivalence relations (exact unitary equality, equality up to global phase, channel/instrument equality, or task-specific observable equality);
- versioned rule identifiers and checkable proof artifacts/certificates;
- documentation of the trusted computing base.

Proof search and proof checking are separate concerns. Candidate discovery may be performed by another tool; Lean checks the theorem/certificate under the formalized definitions. A checked local rewrite theorem does not prove an entire optimizer implementation or numerical backend correct.

### 5.4 `qopt` — optimization and candidate search

Responsibilities:
- generate candidate circuit rewrites and equivalent forms;
- use rewrite rules with explicit preconditions and equivalence contracts;
- use an e-graph or comparable equality-saturation representation where useful;
- estimate candidate costs using transparent, workload-specific models;
- submit transformations requiring proof to `qproof` or consume its checked certificates;
- preserve provenance from output operations to input operations.

An e-graph records equivalences under the rules supplied to it; it does not establish that those rules are mathematically valid. The optimizer MUST distinguish proven rules, tested-but-unproven rules, and experimental heuristics. A candidate is not accepted as formally verified unless its proof obligation has been checked.

Cost models are estimates, not guarantees. They should account for the selected backend, memory limits, contraction width or other relevant complexity features, data movement, and approximation settings where applicable.

### 5.5 `qsim` — simulation and execution framework

A collection of execution backends behind a common capability and result contract, not one algorithm forced onto every circuit.

Planned backend families:
- **State vector:** reference implementation for small/tractable circuits; exponential dense-state memory.
- **Stabilizer/tableau:** efficient for supported Clifford workloads; extensions for non-Clifford gates require explicit algorithms and cost accounting.
- **Tensor networks / MPS:** useful when circuit connectivity, entanglement structure, contraction width, and bond dimensions remain manageable.
- **Decision diagrams and other compressed forms:** experimental until benchmark evidence shows where they help.
- **Hybrid methods:** later work, only after standalone backends have trustworthy correctness tests and benchmarks.

Every backend must publish supported operations, supported execution modes, exact-model or approximate modes, output capabilities, precision, and resource requirements. QSim owns capability declarations and request preflight. Its registry supports stable namespaced backend IDs and externally registered implementations behind the same execution contract; it does not choose a backend automatically. QPlanner may reject a workload; it must not silently pretend that a backend supports an operation it cannot execute.

### 5.6 `qplanner` — execution planning

QPlanner is the platform's dedicated planning engine. It consumes a validated QCI circuit, the caller's requested execution mode and selection policy, and QSim's available backend descriptors/capabilities.

Responsibilities:
- derive a reusable circuit profile (width, operation counts, gate families, controls, measurements, resets, required features, and conservative structural classifications);
- filter backends by declared QCI-operation support and requested execution-mode compatibility;
- implement explicit backend selection and deterministic automatic selection as distinct policies;
- return an execution plan with a stable backend ID, unchanged request semantics, profile, selection rationale, and rejected-candidate reasons;
- reject requests for which no backend is known to satisfy the declared contract.

QPlanner MUST NOT execute circuits, allocate simulator state, implement gates, mutate QCI, rewrite/optimize circuits, schedule jobs, or silently change exactness or execution mode. The initial selection policy is capability-based and deterministic. External backends may be selected explicitly through a caller-owned QSim registry; the initial automatic policy considers only built-in CPU backends. QPlanner MUST NOT claim to predict runtime or memory accurately. Cost models, hard resource guarantees, approximation selection, and learned policies are deferred. QPlanner depends on QCI and QSim's public execution/capability contract; QSim MUST NOT depend on QPlanner.

### 5.7 `qcuda` — optional GPU backend

A separately testable acceleration layer for selected `qsim` kernels. CUDA is not a prerequisite for the IR, shrinking, proofs, optimization, or CPU simulation.

GPU work begins only after:
- a correct CPU implementation exists for the target kernel;
- an end-to-end CUDA prototype builds and runs on supported hardware;
- transfer costs, temporary buffers, peak VRAM, and numerical behavior are measured;
- CPU-versus-GPU benchmarks show a useful workload-specific benefit.

A GPU kernel should receive suitable contiguous numerical buffers, not high-level schema objects. Memory ownership and lifetimes at the host/device boundary must be explicit.

### 5.8 `parallel` — bounded local parallel execution

The `parallel` component executes independent QCI circuit and QSim request pairs concurrently within one process. It uses a bounded reusable Rayon worker pool for the current synchronous, CPU-oriented QSim execution contract.

Responsibilities:
- dispatch independent jobs with a caller-configured maximum worker count;
- preserve caller-assigned job IDs and input-order result association;
- forward each QSim request unchanged, including its stochastic seed;
- isolate per-job execution errors and unwinding panics;
- provide cooperative cancellation before dispatch.

The caller or QPlanner selects the backend before submission. Parallel does not select backends, mutate circuits, parallelize gates within one circuit, or provide distributed scheduling. Its QSim adapter requires a concrete thread-safe backend; the generic executor accepts a caller-provided concurrency-safe closure. Cancellation does not preempt a synchronous execution already in progress. No speedup is guaranteed; memory bandwidth and concurrent state-vector memory use can make a larger worker count slower or infeasible. See the [parallel implementation](https://github.com/quantulate-x/parallel).

### 5.9 `qorchestrator` — job orchestration

QOrchestrator is the Elixir/OTP control plane for job admission, lifecycle, scheduling, worker supervision, retries, cancellation, and orchestration-level resource accounting. It consumes plans from QPlanner and delegates execution to QSim; it may use `parallel` for bounded local CPU batches. It MUST NOT duplicate backend selection or simulation.

The v0.1 implementation is a single-node OTP application with local DETS job records, bounded task concurrency, supervised worker tasks, retries, cancellation, and scheduler-restart recovery. This is not multi-node high availability: DETS does not replicate data, and local supervision does not provide distributed consensus or node failover.

The next integration step is a versioned Cap'n Proto job envelope and Rust adapter. Multi-node execution must separately define shared durable ownership, leases/fencing, duplicate suppression, node membership, failure detection, cancellation arbitration, and resource accounting. Large numerical arrays should not be copied through orchestration messages; bulk data belongs in the data plane.

RDMA remains the selected primary data-plane transport for future inter-node bulk data movement. Rust-to-Rust payloads use rkyv, cross-language payloads use Cap'n Proto, and TCP/IP remains the portability fallback. Multi-machine execution and RDMA support remain planned, not implemented.

## 6. Language and dependency policy

Initial default choices:
- **Rust:** core IR implementation, shrinking engine, optimizer infrastructure where appropriate, CPU simulation, resource accounting, and systems interfaces.
- **Lean 4:** formal semantics and proof checking for selected transformations.\n- **Elixir/OTP:** job orchestration, process supervision, and concurrent control-plane workloads; it does not replace Rust numerical execution.
- **CUDA/C++:** only for an optional GPU backend when benchmarks justify it.

Serialization decisions:
- **rkyv:** the required archive format for Rust-to-Rust data exchange. Archive settings, compatibility profile, validation, buffer ownership, and lifetime must be explicit. Do not treat an rkyv archive as a universally portable public wire format.
- **Cap'n Proto:** the required schema-based interchange format whenever data crosses a language boundary. Schema evolution and cross-language conformance tests are mandatory.
- **JSON/Serde:** not provided as a QCI compatibility layer. Human-readable diagnostics and fixtures, if needed, are external tooling concerns.

The QCI semantic contract remains independent of all three encodings. Do not expose private Rust heap layouts through FFI, and do not assume cross-runtime zero-copy behavior.

Any FFI or binary boundary must specify schema/archive version, ABI version where applicable, buffer length, alignment, ownership, lifetime, error propagation, and compatibility behavior.

## 7. Scale objectives and benchmark classes

Report results by workload class, not by a single headline qubit count.

Separate benchmark tracks:
1. **Circuit representation:** parse, validate, store, traverse, and serialize very wide and sparse circuits where the format and implementation permit them.
2. **Shrinking:** reduce large failing circuits under a specified oracle; report initial/final qubits and operations, oracle calls, wall time, budget, and achieved minimization status.
3. **Clifford simulation:** process large circuits that remain within the chosen stabilizer algorithm's practical limits.
4. **Low-entanglement tensor simulation:** process large circuits only where the measured/estimated bond dimension and contraction intermediates fit the configured budget.
5. **Generic state-vector simulation:** measure tractable small circuits and publish the actual memory boundary for each precision and machine.
6. **Optimization and proof:** report candidate count, rules used, proof-check status, optimization cost, and equivalence tests.

For every benchmark publish:
- circuit family and generator/seed;
- logical qubits, operation count, depth, and relevant structure metrics;
- backend and version;
- exact/approximate mode and precision;
- host RAM and device VRAM budgets and observed peaks;
- runtime, output type, error/tolerance, and whether the run completed;
- hardware and software environment.

A benchmark result for one circuit family must not be generalized to all circuits with the same qubit count.

## 8. Correctness model

Correctness is layered and must be reported honestly:

1. **IR conformance:** parsers and serializers agree on the same versioned semantics.
2. **Transformation correctness:** each rewrite declares its equivalence relation and preconditions; selected rules have Lean proofs.
3. **Implementation correctness:** property tests, differential tests, fuzzing, and conformance tests validate code paths not covered by proofs.
4. **Numerical behavior:** floating-point tolerances and approximation errors are reported separately.
5. **Runtime integrity:** memory safety, cancellation, resource accounting, FFI, GPU behavior, and failures are tested independently.

A formal proof covers only the definitions and theorem assumptions inside its formal boundary. The project must maintain a trusted-computing-base document and never convert a local theorem into a blanket “bug-free” claim.

## 9. Repository strategy

The intended component split is:

| Repository | Responsibility |
|---|---|
| `qci` | Canonical circuit IR and conformance fixtures |
| `qshrink` | Failure-preserving circuit reduction |
| `qproof` | Lean 4 semantics and checked rewrite proofs |
| `qopt` | E-graph/candidate optimization and cost models |
| `qsim` | Execution framework, backend implementations, capability declarations, and request preflight |
| `qplanner` | Circuit profiling, explicit/automatic backend selection, and explainable execution plans |
| `parallel` | Bounded in-process parallel execution of independent QSim jobs |
| `qcuda` | Optional CUDA backend implementing the QSim execution contract |
| `qorchestrator` | Job lifecycle, scheduling, workers, and distributed execution |
| `cli` | Repository for the `q9x` user-facing CLI; composes platform components without duplicating domain engines |
| `qreport` | Report assembly and LaTeX-based typesetting from result/diagnostic artifacts |
| `benchmarks` | Reproducible cross-component performance harnesses and result methodology |
| `docs` | Platform-wide normative specifications, architecture, decisions, and roadmap |
| `quantulate-x.github.io` | Public project website and static project information |
| `.github` | Organization-wide GitHub profile and shared community/repository defaults |

This table records the intended repository responsibilities. The CLI repository slug is `cli`; its executable name is `q9x`. Empty repositories are treated as planned components, not as implemented software. A repository's existence or name does not imply that its planned capability is implemented. See the [q9x integration workflow](../architecture/q9x-integration.md) for the initial vertical slice.

## 10. Development order

The required order is dependency-driven:

1. **Freeze the minimum `qci` semantic core** and conformance fixtures.
2. **Build `qshrink` MVP** around a pluggable failure oracle and deterministic reduction trace.
3. Add property-based generation and differential-testing adapters so the shrinker can reduce real failures.
4. Establish `qproof` for a small set of precisely scoped rewrite rules.
5. Build `qopt` candidate search and cost models; connect proof checking before claiming verified rewrites.
6. Grow `qsim` with independently tested backends and a stable execution/capability contract.
7. Build `qplanner` as a separate deterministic capability-based planner over QCI and QSim.
8. Add `parallel` for bounded in-process execution of independent jobs after the QSim contract is stable.
9. Add `qcuda` only after CPU baselines and GPU prototypes demonstrate benefit.
10. Add `qorchestrator` only when multi-machine execution creates a demonstrated need; consume QPlanner plans rather than duplicating selection.

The first public milestone is a useful, testable quantum circuit shrinker built on a stable IR.

## 11. Decision rule for future proposals

A proposal is accepted only when it answers:
- Which component owns it?
- What exact semantic contract does it rely on?
- What is its dependency and data boundary?
- What workload does it improve?
- What correctness evidence will validate it?
- What resource cost and worst-case behavior does it introduce?
- Can it be tested independently?
- Is it required now, or can it remain deferred?

If a proposal cannot answer these questions, it remains an experiment rather than part of the platform's guaranteed design.


## 12. Detailed component specifications

- [QCI](../specifications/qci.md) defines the shared circuit semantics.
- [QShrink](../specifications/qshrink.md) defines the failure-oracle contract, reduction operators, and minimization guarantee.
- [QSim](../specifications/qsim.md) defines execution backends, capability declarations, request contracts, resource safety, benchmarking, and diagnostics.
- [QPlanner](../specifications/qplanner.md) defines circuit profiling, backend selection, plan explanations, and selection policy.
- [Parallel](https://github.com/quantulate-x/parallel) implements bounded local batch execution without duplicating backend selection.

These subsystem specifications refine this document; if a conflict is found, the platform direction and its hard constraints take precedence until an explicit design decision updates them.
