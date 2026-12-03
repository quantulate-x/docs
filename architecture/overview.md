# Quantulatex — Platform Architecture

> **Status:** Architecture baseline v0.2  
> **Authority:** The product scope and component boundaries are defined in [Platform Direction](../vision/platform-direction.md). This document describes the architecture of the current Quantulatex workspace within that platform.  
> **Implementation status:** Design target only; listed capabilities are not claims of implementation.

## 1. Role of this repository

Quantulatex is the current development and integration workspace for the Quantum Development Platform direction. It is not a promise that one executable will simulate arbitrary quantum circuits. The platform is intended to become a set of independently useful components with explicit contracts.

The proposed component boundaries are:

- `qir`: canonical, versioned circuit semantics;
- `qshrink`: failure-preserving circuit reduction;
- `qproof`: Lean 4 formal semantics and selected rewrite proofs;
- `qopt`: candidate optimization, e-graphs, and cost models;
- `qsim`: simulation backends and adaptive selection;
- `qcuda`: optional GPU acceleration;
- `qorchestrator`: optional future job/distributed execution.

The repository split is a future organizational choice. Until it provides concrete benefits, modules can be developed here without weakening their API boundaries.

## 2. Dependency direction

```text
       frontends / generators
                |
                v
               qir
          /     |      \
         v      v       v
     qshrink  qopt     qsim
                 |       |
                 v       v
               qproof  qcuda (optional)
                          |
                  qorchestrator (future)
```

All components consume the shared IR contract or a documented derived format. The IR must not depend on a backend's private representation. Proof metadata must not change circuit execution semantics. Orchestration must not become a mandatory dependency of local tools.

## 3. Core architectural contracts

### 3.1 Circuit representation

[The IR specification](../specifications/qir.md) is the source of truth for gate meaning, ordering, qubit/classical-bit indexing, measurement, reset, dynamic control, validation, and serialization requirements.

Implementations must:
- reject unsupported required features before execution;
- preserve operation and operand ordering;
- distinguish semantic data from transport encoding;
- version schema changes explicitly;
- maintain canonical fixtures and cross-component conformance tests.

### 3.2 Failure oracle and shrinking

The shrinker receives a caller-owned failure predicate. It does not assume every circuit can be simulated, and it does not define correctness solely as “the simulator crashed.”

A shrink result must include the original and reduced circuit identities, oracle outcome, attempted reductions, budget/termination state, and the exact minimization guarantee. A completed 1-minimal result is minimal only relative to the configured reduction operators and oracle.

### 3.3 Optimization and proof

Candidate search and proof checking are separate. An e-graph can represent equalities only under the rewrite rules supplied to it. Lean 4 checks selected mathematical claims under explicitly formalized semantics. The optimizer must retain rule identifiers, preconditions, equivalence relations, and proof status.

### 3.4 Simulation

The simulator is a portfolio of algorithms. The planner must evaluate backend capabilities, circuit structure, peak memory, and the user's exactness/approximation requirements. State vector, stabilizer, tensor-network/MPS, and experimental compressed representations have different favorable regions and different worst cases.

A plan estimate is not a guarantee. Runtime allocation checks remain mandatory. Exact-model simulation may still have floating-point rounding error; intentional approximation must be labeled and configured explicitly.

## 4. Resource and hardware policy

The project does not designate a reference machine or fixed hardware configuration. Resource budgets are configurable and must be evaluated against the resources available at runtime.

- CPU-only operation is mandatory for the initial core.
- Host RAM and VRAM budgets are configurable and reserve space for the operating system, drivers, and temporary buffers.
- GPU support is optional and must be measured against CPU execution on each workload class.
- The system must report estimated and observed peak memory separately.
- Out-of-memory and unsupported-backend errors must be structured and actionable.
- No automatic exact-to-approximate fallback is permitted without user consent.

The platform should support wide and sparse logical circuits where the selected representation and backend permit them. No fixed qubit-count target is promised; feasibility depends on circuit structure, representation, algorithm, and available resources.

## 5. Language and interoperability policy

Rust is the default for the initial systems core and CPU execution. Lean 4 is used for selected formal definitions and proofs. CUDA is optional and deferred until a correct CPU baseline exists.

Haskell and Elixir are not mandatory. They may be introduced later for a concrete compiler/planning or orchestration advantage. Cap'n Proto is a candidate transport, not a fixed dependency. No cross-runtime zero-copy behavior is assumed.

Any FFI or binary boundary must specify ABI version, buffer length, ownership, lifetime, error propagation, and compatibility. Begin with canonical fixtures and a stable schema; benchmark binary encodings before selecting one.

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
8. Consider distributed orchestration only after local workflows justify it.

For detailed goals, non-goals, scale benchmarks, and repository boundaries, see [Platform Direction](../vision/platform-direction.md).