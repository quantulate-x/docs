# Quosep — Platform Architecture

> **Status:** Architecture baseline v0.2  
> **Authority:** The product scope and component boundaries are defined in [Platform Direction](../vision/platform-direction.md). This document describes the architecture of the current Quosep workspace within that platform.  
> **Implementation status:** Partial. The initial `parallel` component now provides bounded in-process execution of independent QSim jobs, with stable result ordering, per-job failure isolation, cooperative pre-dispatch cancellation, and a multi-worker overlap test; its CI passes in [run 47489477222](https://github.com/quosep/parallel/actions/runs/47489477222). The QCI straight-line core, QSim CPU execution/backends, QPlanner MVP, and QShrink MVP, including an opt-in QProof-backed exact-equivalence rewrite family, are implemented and CI-verified in [run 47480744624](https://github.com/quosep/qshrink/actions/runs/47481212100). QCUDA has an initial optional backend implementation, but real-device differential validation and performance measurement remain pending. QProof has compiled arbitrary-width QCI 1.0 circuit-context theorems for all six v1 rewrites, including controlled single-qubit gates with target-disjoint positive/negative predicates; the controlled extension passes the explicit axiom-audit policy in [run 47478814844](https://github.com/quosep/qproof/actions/runs/47478814844). QOpt consumes both uncontrolled and controlled theorem references, recognizes adjacent pairs with identical ordered controls, and passes its controlled integration CI in [run 47479363742](https://github.com/quosep/qopt/actions/runs/47479363742). QOpt remains proposal-only and does not apply candidates. QOpt and QShrink consume the shared runtime-free QProof catalog from source revision `7b513c301898746619b79efb2e2cab9d83ce680c`. Multi-qubit gate operators, measurement, reset, and dynamic control remain outside the verified subset. QOrchestrator now has a v0.1 single-node Elixir/OTP implementation with DETS-backed local job records, bounded active concurrency and pending admission queue, supervised tasks, retries, cancellation, and scheduler-restart recovery. A fault-injection test verifies that killing the Scheduler restarts both supervised children and re-dispatches persisted work. Its Cap'n Proto job protocol compiles against the pinned QCI schema; Rust binding generation and round-trip tests cover queryResult requests and all result payload variants (state vector, trajectory, stabilizer, detailed shots, aggregated counts, and external artifact descriptors). An isolated CI probe also generates BEAM modules from the QCI and job schemas, verifies a bidirectional Rust↔BEAM queryResult fixture, and decodes a Rust-produced nested state-vector result using the pinned ecapnp revision; this is not yet a production dependency or a full conformance suite. Formatting and all eight Elixir tests pass in [CI run #63](https://github.com/quosep/qorchestrator/actions/runs/47496427264), and the expanded BEAM probe passes in [run #80](https://github.com/quosep/qorchestrator/actions/runs/47497926266). This does not provide multi-node availability or distributed persistence. Other capabilities in this document are architectural targets, not claims of implementation.

## 1. Role of this repository

Quosep is the current development and integration workspace for the Quantum Development Platform direction. It is not a promise that one executable will simulate arbitrary quantum circuits. The platform is intended to become a set of independently useful components with explicit contracts.

The proposed component boundaries are:

- `qci`: canonical, versioned circuit semantics;
- `openqasm3-layer`: bidirectional OpenQASM 3 ↔ QCI adapter; the initial implementation accepts only the QCI 1.0-compatible straight-line subset and rejects unsupported language constructs;
- `qshrink`: failure-preserving circuit reduction;
- `qproof`: platform-wide Lean 4 formal semantics, reusable invariants, and versioned proof evidence;
- `qopt`: candidate optimization, e-graphs, and cost models;
- `qsim`: execution backends, execution contracts, and capability declarations;
- `qplanner`: circuit analysis and deterministic execution-plan selection;
- `qcuda`: optional GPU acceleration;
- `parallel`: bounded in-process execution of independent QSim jobs;
- `qorchestrator`: Elixir/OTP job lifecycle, bounded scheduling, worker supervision, retry, and cancellation; current v0.1 is single-node, with multi-machine execution deferred.

The `quosep` CLI composes OpenQASM 3 import/export through `openqasm3-layer` with QCI, QPlanner, QSim, and QReport in-process. The supported file boundary is the QCI 1.0-compatible straight-line OpenQASM 3 subset, not the full language. See [quosep Integration Workflow](quosep-integration.md). The executable is named `quosep`; its implementation repository is `quosep/cli`.

The component repositories now exist as separate GitHub repositories. Empty repositories represent planned boundaries only; they do not imply implemented APIs. Cross-repository dependencies must follow the direction below and the component specifications.

## 2. Dependency direction

```text
OpenQASM 3 source / QCI export
          |
          v
  openqasm3-layer <----> qci
                         ^
                         |
                 frontends / generators
      /   |   \
     v    v    v
 qshrink qopt qsim <---- qcuda
     ^    ^     ^
     |    |     |
     +----+-----+
          |
        qproof
  shared formal evidence

future proof consumers:
  qci conformance, qplanner

qorchestrator (Elixir/OTP)
  -> executor adapter -> qplanner -> qsim
  -> parallel for bounded local batches

quosep composes user-facing workflows;
qreport consumes result artifacts.
```

The OpenQASM adapter depends on QCI; QCI does not depend on any frontend or parser. The initial adapter handles the implemented QCI 1.0 straight-line subset (register declarations, supported gates and controls, numeric angle expressions, measurement, reset, and barriers); unsupported OpenQASM constructs are rejected rather than discarded. Its parser is not a full OpenQASM 3 compiler frontend. All components consume the shared IR contract or a documented derived format. The IR must not depend on a backend's private representation. Proof metadata must not change circuit execution semantics. Orchestration must not become a mandatory dependency of local tools.

## 3. Core architectural contracts

### 3.1 Circuit representation

[The IR specification](../specifications/qci.md) is the source of truth for gate meaning, ordering, qubit/classical-bit indexing, measurement, reset, dynamic control, validation, and serialization requirements.

Implementations must:
- reject unsupported required features before execution;
- preserve operation and operand ordering;
- distinguish semantic data from transport encoding;
- version schema changes explicitly;
- maintain canonical fixtures and cross-component conformance tests.

### 3.2 Failure oracle and shrinking

The shrinker receives a caller-owned failure predicate. It does not assume every circuit can be simulated, and it does not define correctness solely as “the simulator crashed.”

A shrink result must include the original and reduced circuit identities, oracle outcome, attempted reductions, budget/termination state, and the exact minimization guarantee. A completed 1-minimal result is minimal only relative to the configured reduction operators and oracle.

QShrink also provides an opt-in output-directed causal-cone pre-pass for the modeled QCI 1.0 straight-line core. It follows gate/control, measurement, reset, and barrier dependencies for caller-selected quantum/classical outputs. Feature-declared circuits conservatively fall back to the full circuit and mark the analysis incomplete. A cone is a candidate dependency slice, not a formal equivalence proof: QShrink accepts its reduced candidate only when the caller-owned FailureOracle still returns FAIL. This pre-pass does not change the atomic neighborhood used for the final 1-minimality guarantee.

### 3.3 Shared formal verification foundation

QProof is a platform-wide foundation, not an implementation dependency owned by QOpt. QCI, QOpt, QShrink, QSim/QCUDA, QPlanner, and QOrchestrator may consume formal definitions or theorem evidence when their contracts have a suitable mathematical model. Consumers must preserve QCI version, proof revision, theorem/rule identity, preconditions, and the exact property being claimed. No Rust component needs a Lean runtime dependency merely to use reviewed evidence.

QShrink now has an opt-in proof-aware reduction family that uses QProof's exact-equivalence rewrite rules to generate semantics-preserving candidates. The candidate must still pass QCI validation and the caller's failure oracle. A theorem establishes semantic equivalence under the formal model; the oracle independently establishes reproduction of the target failure. Existing deletion-based reductions remain oracle-defined and must not be mislabeled as proof-preserving.

For QSim and QCUDA, QProof can define reference semantics and refinement obligations. It does not prove that a concrete backend conforms without a separate mapping and conformance argument. Differential tests remain necessary implementation evidence, not substitutes for the formal proof.

### 3.4 Optimization and proof

Candidate search and proof checking are separate. An e-graph can represent equalities only under the rewrite rules supplied to it. Lean 4 checks selected mathematical claims under explicitly formalized semantics. The optimizer must retain rule identifiers, preconditions, equivalence relations, and proof status.

### 3.5 Simulation

QSim is a portfolio of execution backends. It owns backend implementations, execution modes, result contracts, capability declarations, and request preflight. State vector, stabilizer, tensor-network/MPS, and experimental compressed representations have different favorable regions and different worst cases.

QPlanner is a separate planning component. It analyzes QCI circuits, evaluates QSim backend capabilities and execution-mode compatibility, and returns an explainable plan keyed by a stable backend ID. Parallel consumes already-selected backend execution and runs independent jobs concurrently; it does not replace planning. QSim's registry can include external implementations under the same execution contract; QPlanner accepts caller-owned registries for explicit external-backend selection. Its initial automatic policy remains limited to built-in CPU backends and does not rank external implementations by registration order. QPlanner does not execute circuits or own backend algorithms. Cost prediction and resource-budget guarantees are deferred. A plan is never a substitute for runtime allocation checks. Exact-model simulation may still have floating-point rounding error; intentional approximation must be labeled and configured explicitly.

### 3.5 Reporting

QReport owns structured report assembly and LaTeX typesetting from result and diagnostic artifacts. Its initial Rust API emits article source with escaped text, tables, display math, and optional quantikz circuit grids. The default package profile enables quantikz and physics; braket is an alternative notation package because it overlaps with physics commands. QReport does not execute the TeX toolchain. Adapters from QSim, QPlanner, QOpt, QProof, QShrink, Benchmarks, and QOrchestrator remain incremental integration work.

### 3.6 Parallel batch execution

The parallel component provides bounded, in-process execution of independent QCI circuit and QSim request pairs. Its unit of parallelism is a complete job, not a gate or a state-vector partition. It uses a reusable Rayon worker pool because the current QSim execution API is synchronous and CPU-oriented; it does not add an async runtime to the simulator path.

The caller or QPlanner selects the backend before dispatch. Parallel preserves each request, including its seed, associates each result with a caller-assigned unique job ID, and returns results in submission order. Ordinary execution errors and unwinding panics are isolated per job. Cancellation is cooperative before dispatch; a synchronous execution already in progress is not forcibly interrupted. The initial QSim convenience API accepts a concrete Sync backend or a caller-provided executor closure; it does not share QSim's currently non-Sync trait-object registry across workers.

This component is local batch parallelism, not distributed scheduling. It makes no speedup guarantee: workload size, state-vector memory pressure, and memory bandwidth determine whether parallel execution helps. See the [parallel component](https://github.com/quosep/parallel) for its API and tests.

### 3.7 Job orchestration

QOrchestrator owns job admission, lifecycle transitions, bounded scheduling, retry, cancellation, and worker supervision. Its v0.1 implementation is a single-node Elixir/OTP application with a local DETS store. The Task.Supervisor and Scheduler are supervised together with a one-for-all strategy so an orchestration-process failure terminates in-flight local tasks before persisted jobs are recovered.

QOrchestrator does not own backend selection or simulation. Its future Rust adapter must call QPlanner, then QSim, and may use Parallel for bounded local batches. The current executor behaviour is an integration seam only; Rust Cap'n Proto bindings and schema round-trip tests exist, but the Elixir↔Rust transport and QPlanner/QSim adapter are not yet implemented.

DETS does not replicate records or provide multi-node consensus. The current implementation is not highly available across hosts. Multi-node execution requires a separate design for shared durable ownership, leases/fencing, duplicate suppression, node membership, failure detection, cancellation arbitration, and resource accounting. See [QOrchestrator specification](../specifications/qorchestrator.md).

## 4. Resource and hardware policy

The project does not designate a reference machine or fixed hardware configuration. Resource budgets are configurable and must be evaluated against the resources available at runtime.

- CPU-only operation is mandatory for the initial core.
- Host RAM and VRAM budgets are configurable and reserve space for the operating system, drivers, and temporary buffers.
- GPU support is optional and must be measured against CPU execution on each workload class.
- The system must report estimated and observed peak memory separately.
- Out-of-memory and unsupported-backend errors must be structured and actionable.
- No automatic exact-to-approximate fallback is permitted without user consent.

The platform should support wide and sparse logical circuits where the selected representation and backend permit them. No fixed qubit-count target is promised; feasibility depends on circuit structure, representation, algorithm, and available resources.

## 5. Serialization and interoperability policy

Rust is the default for the systems core and CPU execution. Lean 4 is used for selected formal definitions and proofs. CUDA remains optional and is deferred until a correct CPU baseline exists. Haskell and Elixir may be introduced only for a concrete compiler, planning, or orchestration need.

The platform uses distinct encodings for distinct boundaries:

- **In-process Rust communication:** MUST pass typed values, references, slices, or owned buffers directly. Components MUST NOT serialize and deserialize merely to cross an internal function, module, or crate boundary.
- **Rust process-boundary exchange:** MUST use rkyv archives for compatible Rust-to-Rust IPC and remote-worker payloads. Archive format settings and compatibility profiles MUST be explicit; rkyv bytes are not an unrestricted, architecture-independent public wire format.
- **Cross-language data exchange:** MUST use Cap'n Proto schemas. This is the language-neutral interchange contract when a participant is not Rust. Schema evolution and compatibility tests are required.
- **Human-readable diagnostics:** QCI does not provide JSON/Serde compatibility. If human-readable diagnostics or fixtures are needed, they belong to external developer tooling and are not a QCI interchange contract.

These choices do not change QCI semantics. Encodings are adapters around the versioned QCI contract, not alternate definitions of a circuit.

Every binary/FFI boundary MUST specify schema or archive version, buffer length, ownership, lifetime, alignment requirements, error propagation, and compatibility behavior. Untrusted archived data MUST be validated before safe access. No component may depend on another language's private heap representation.

## 6. Distributed execution and network transport

Single-machine, in-process execution remains the initial baseline. The platform is intended to support future execution across multiple networked machines through qorchestrator and remote workers.

RDMA is the selected primary data-plane transport for high-throughput inter-node transfer of large circuit, state, and result buffers. RDMA transports bytes; it does not replace the serialization rules above. Rust-to-Rust payloads use the declared rkyv archive profile, while cross-language payloads use Cap'n Proto. Compact job control and coordination messages may use a separate control channel.

QOrchestrator may consume a QPlanner execution plan, but owns job lifecycle, scheduling, worker coordination, and distributed resource accounting. It MUST NOT duplicate backend-selection policy. The distributed design MUST define capability negotiation, buffer registration and ownership, completion handling, backpressure, cancellation, failure recovery, and resource limits. A conventional TCP/IP transport SHOULD remain available as a portability and development fallback when RDMA hardware or fabric support is unavailable; both transports MUST preserve the same logical job and result semantics.

RDMA and multi-machine execution are architectural targets, not implemented capabilities. No RDMA availability, performance gain, or distributed correctness is claimed until measured and tested on supported environments. Maintain canonical fixtures and benchmark the selected encodings on representative workloads to guide implementation and tuning; these benchmarks do not reopen the accepted format choices.

## 6. Validation strategy

- IR conformance fixtures and schema compatibility tests.
- Analytic unit tests for gate, measurement, reset, and indexing semantics.
- Differential testing between independent backends on tractable circuits.
- Property-based generation and shrinking of failing cases.
- Lean proofs for selected rewrite rules, with proof coverage clearly scoped.
- Fuzzing and malformed-input validation.
- Memory-budget, cancellation, and resource-exhaustion tests.
- Reproducible benchmarks by circuit family, not qubit count alone.

## 7. Initial implementation sequence

1. Stabilize the minimum IR semantics and fixtures.
2. Implement a standalone shrinker with a pluggable oracle and reduction trace.
3. Connect property-based and differential testing.
4. Prove a small, well-defined set of rewrite identities in Lean.
5. Implement candidate optimization with explicit proof status and cost estimates.
6. Expand simulation backends incrementally.
7. Prototype GPU acceleration only for measured bottlenecks.
8. Add distributed orchestration after local workflows justify it; use RDMA as the primary inter-node data plane, with a semantics-preserving TCP/IP fallback.

For detailed goals, non-goals, scale benchmarks, and repository boundaries, see [Platform Direction](../vision/platform-direction.md).

