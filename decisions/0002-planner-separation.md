# ADR 0002: Separate Execution Planning from QSim

- **Status:** Accepted
- **Date:** 2026-12-04
- **Scope:** QCI, QSim, QPlanner, QCUDA, QOrchestrator, and quosep CLI boundary

## Context

QSim now has a common execution request/result contract, backend capability declarations, circuit preflight, and an explicit registry for its built-in backends. Those interfaces describe what a backend can execute and how execution is invoked, but they do not decide which backend should receive a request.

Keeping selection policy inside QSim would mix execution with planning, make the simulator responsible for user policy and candidate ranking, and blur the boundary between backend capability truth and cross-backend choice. The platform also has separate repositories for GPU backends, orchestration, optimization, CLI workflows, and reporting.

## Decision

1. **QSim owns execution.** It owns backend implementations, execution modes and outputs, capability declarations, request validation/preflight, and explicit backend lookup/dispatch. It MUST NOT own automatic backend selection.
2. **QPlanner owns planning.** It consumes QCI circuits, caller-specified execution requests, and QSim backend descriptors/capabilities. It owns circuit profiling, candidate filtering, explicit-versus-automatic selection policy, deterministic selection, and plan explanations.
3. **QPlanner does not execute.** It returns a plan. The caller dispatches the unchanged request through QSim. QPlanner MUST NOT allocate simulator state, mutate circuits, rewrite circuits, schedule jobs, or silently change execution semantics.
4. **Dependency direction is one-way.** QPlanner depends on QCI and QSim's public contract. QSim MUST NOT depend on QPlanner. QCUDA integrates as a QSim backend; QPlanner does not depend directly on QCUDA.
5. **QOrchestrator owns job lifecycle.** It may consume QPlanner plans and invoke QSim, but it owns scheduling, workers, retries, cancellation, distributed transport, and resource accounting—not backend-selection policy.
6. **The initial planner is capability-based.** It uses deterministic, documented rules and does not claim runtime or memory optimality. Resource-aware ranking is deferred until comparable backend resource descriptors and benchmark calibration exist. Approximate execution remains an explicit caller choice.

The `quosep` CLI may compose these components. QReport consumes result and diagnostic artifacts and formats reports; neither is a planning or execution engine.

## Consequences

- QSim can evolve backend algorithms without embedding a policy engine.
- QPlanner can evolve selection policy without implementing simulation algorithms.
- QSim must expose a side-effect-free request-level compatibility check, because circuit-level gate capabilities alone cannot express mode-specific constraints (for example, measurement supported in trajectory mode but not dense state-vector mode).
- The initial planner can only select among backends exposed through QSim's public registry/descriptor interface.
- Cost prediction, memory prediction, resource reservation, learned selection, and automatic exact-to-approximate fallback remain out of scope.
- QSim and QPlanner tests must verify that the planner never selects a request rejected by QSim preflight.

## Related documents

- [Platform Direction](../vision/platform-direction.md)
- [Platform Architecture](../architecture/overview.md)
- [QSim specification](../specifications/qsim.md)
- [QPlanner specification](../specifications/qplanner.md)
- [ADR 0001: Serialization and Distributed Execution](0001-serialization-and-distributed-execution.md)
