# quosep — Initial Platform Integration Workflow

> **Status:** OpenQASM 3 file import/export is integrated into the CLI for the QCI 1.0-compatible straight-line subset; broader frontend support and cross-repository conformance remain planned.
> **Scope:** This document specifies the first in-process workflow exposed by the `quosep` command.

## 1. Purpose

`quosep` is the user-facing composition layer for Quosep. It connects existing component APIs without reimplementing circuit semantics, planning policy, simulation algorithms, or report rendering.

The primary user-facing circuit workflow now starts with a supported OpenQASM 3 source file:

```text
OpenQASM 3 source (.qasm)
   |
   v
openqasm3-layer import
   |
   v
QCI circuit
   |
   v
QCI structural validation
   |
   v
QPlanner deterministic execution plan
   |
   v
QSim backend registry dispatch
   |
   v
QReport structured report
   |
   v
LaTeX source (.tex)
```

All stages run in one process and exchange typed Rust values. This workflow does not introduce serialization, network calls, workers, or a mandatory CUDA runtime.

## 2. Repository and executable naming

- GitHub repository: `quosep/cli`
- Executable and product command: `quosep`
- Rust package: `quosep-cli`
- Binary target: `quosep`

The repository slug is an implementation location, not the command name. Documentation and user-facing examples must call the executable `quosep`.

## 3. Initial commands

### Validate an external OpenQASM 3 circuit

```sh
quosep validate --input circuit.qasm
```

The CLI reads UTF-8 source, imports it through `quosep-openqasm3-layer`, and calls QCI structural validation. It does not execute a simulator. The built-in fixture remains available with `quosep validate --example bell`.

### Execute an external circuit and generate a report

```sh
quosep run --input circuit.qasm --mode shots --shots 1000 --seed 42 --report circuit.tex
```

The imported QCI circuit is passed unchanged through QCI validation, QPlanner, QSim, and QReport. The built-in fixture remains available with `quosep run --example bell ...`.

Supported initial execution modes:

- `statevector`: unitary Bell circuit through QSim's dense CPU reference backend.
- `trajectory`: one seeded trajectory including the example's measurements.
- `shots`: aggregated multi-shot classical-register counts through the CPU stabilizer backend.

The CLI asks QPlanner to select a backend with `BackendSelection::Auto`, preserves the exact `ExecutionRequest`, and dispatches the returned backend ID through QSim's `BackendRegistry`. It does not silently fall back after execution failure.

quosep passes the canonical QCI circuit, QPlanner plan, and QSim output to QReport's optional `platform-adapters` feature. QReport owns conversion into its structured report model, including circuit diagrams, planner metadata, execution results, QOpt/QProof proposal metadata, and QShrink traces. The default QReport configuration enables `quantikz` and `physics`. The generated file is LaTeX source; quosep does not invoke a TeX engine or claim that a PDF has been compiled.

## 4. OpenQASM 3 interchange boundary

The CLI uses the separate `quosep/openqasm3-layer` adapter. QCI remains the canonical internal representation and has no dependency on the parser or CLI. The adapter currently supports only its documented QCI 1.0-compatible straight-line subset; it is not a full OpenQASM 3 parser or compiler.

Supported constructs include the version declaration, `stdgates.inc`, scalar/fixed-size quantum and classical registers, the QCI gate set, positive/negative controls, constant numeric angle expressions, measurement with explicit classical destinations, reset, and barriers. Dynamic control flow, user-defined gates, symbolic/runtime parameters, timing/pulse instructions, and constructs not representable in QCI 1.0 are rejected. See the adapter README for the authoritative supported/unsupported list.

### Export a QCI circuit

```sh
quosep export --example bell --format openqasm3 --output bell.qasm
```

The exporter emits canonical OpenQASM 3.0 for QCI circuits that fit the adapter's supported subset. Operation IDs and QCI feature metadata are not representable; feature metadata causes export to fail rather than being discarded.

JSON/Serde compatibility remains outside the QCI policy. OpenQASM is an explicit frontend/interchange adapter, not a second canonical IR.

### Proof-aware optimization proposals

```sh
quosep optimize propose --example redundant-x --report proposals.tex
```

This fixture contains two adjacent X gates on the same target. quosep invokes QOpt with its built-in pinned QProof v1 catalog, then reports the candidate's stable rule ID, source indices, local proof status, circuit-context proof status, theorem reference, and deterministic fingerprint. QReport renders the proposal as LaTeX.

The command is proposal-only. It does not apply the rewrite, mutate the input QCI circuit, execute a simulator, or claim that the whole optimizer implementation is formally verified. `Verified` describes the candidate's compatibility with the pinned QProof catalog and its declared theorem context; it is not a blanket proof of the CLI, Rust implementation, or downstream simulator.

### Explicit QCUDA backend selection

The default CLI build remains CPU-only. The optional `cuda` feature exposes QCUDA and permits explicit selection:

```sh
cargo run --release --features cuda -- run --example bell --mode statevector --backend nvidia.cuda.statevector --report cuda.tex
```

The CLI registers `CudaBackend` in the caller-owned QSim registry only when that backend is explicitly requested. QPlanner receives the same registry and an explicit `BackendId`; the resulting plan is dispatched unchanged through QSim. No implicit GPU selection or CPU fallback occurs. QCUDA supports state-vector mode only. A compatible NVIDIA driver and NVRTC runtime are required at execution time. CI compiles the all-feature path, but real-device differential validation and performance measurement remain pending.


### Failure-oracle shrinking

```sh
quosep shrink --example measured-one --seed 42 --report shrink.tex
```

This fixture contains an X gate on q0, unrelated H work on q1, and a measurement of q0. quosep implements the caller-owned QShrink oracle by running QSim's seeded trajectory for each candidate. The predicate is that the first classical measurement bit is true: the oracle returns FAIL while it remains true, PASS when it no longer holds, and INCONCLUSIVE if QSim cannot evaluate the candidate. QShrink removes the unrelated H operation and unused q1, producing a one-minimal circuit relative to its enabled operators and this predicate.

This is a demonstration of the actual QShrink/QSim oracle boundary, not a report of a discovered simulator defect. The CLI does not hard-code an always-failing oracle, and it does not claim global minimality. The generated QReport includes original/reduced quantikz diagrams, oracle configuration, completion status, call counts, and the reduction trace.

Arbitrary circuit input is intentionally bounded by the adapter's lossless QCI 1.0 subset. Expanding language support requires corresponding QCI semantics, explicit rejection/compatibility rules, and round-trip/conformance fixtures; it must not silently broaden parser claims.

## 5. Component ownership

| Concern | Owner |
|---|---|
| Circuit data model and structural validation | QCI |
| Circuit profile and backend selection | QPlanner |
| Backend capability checks and execution | QSim |
| LaTeX document model and rendering | QReport |
| Candidate discovery and proof-gated proposal metadata | QOpt, using QProof's shared catalog |
| Circuit reduction and minimization status | QShrink, using a caller-owned failure oracle |
| Mathematical theorem authority | QProof (Lean 4) |
| CLI arguments, workflow sequencing, and user-facing errors | quosep |

Quosep must remain a thin composition layer. It must not add its own gate model, planner, simulator, optimizer, proof checker, or LaTeX renderer.

## 6. Integration constraints

1. QCI remains the only canonical circuit representation.
2. QPlanner is called before QSim execution.
3. The selected plan's backend ID and request are passed unchanged to QSim.
4. QSim does not depend on QPlanner.
5. QReport consumes typed in-process component outputs through its optional adapters and does not execute or reinterpret a circuit.
6. LaTeX compilation is caller-controlled and outside the initial CLI workflow.
7. The default workflow is CPU-only. QCUDA remains opt-in, is registered only on explicit backend selection, and requires real-device validation before performance claims.
8. No network/distributed execution or QOrchestrator dependency is introduced.
9. The CLI reports the actual backend and execution mode; it must not claim proof verification or optimization unless those stages have actually run.

## 7. Next integration stages

1. Define stable, versioned artifact schemas for cross-process and cross-language use; current QReport adapters are typed in-process APIs pinned to component revisions.
2. Validate QCUDA on real NVIDIA hardware and measure it against the CPU reference.
3. Extend cross-repository QCI conformance fixtures across the adapter, QSim, QPlanner, QOpt, and QShrink.
4. Broaden OpenQASM support only when the QCI semantic model can represent the additional constructs without loss.
5. Add reusable examples and cross-repository end-to-end tests.
6. Stabilize the Rust workflow before designing the Python SDK.
7. Add QOrchestrator only after local job workflows justify it.

The first vertical slice is complete only when its component integration tests and CI pass. This is not the completion of the full Quosep platform.
