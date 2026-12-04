# ADR 0003: QCI 1.0 Straight-Line Core

- **Status:** Accepted
- **Date:** 2026-12-04
- **Scope:** QCI, QSim, QShrink, QOpt, QProof, and all QCI producers/consumers

## Context

QCI is the shared semantic boundary for the platform. QCI's Rust crate currently implements a compact straight-line circuit model and structural validation. QSim implements execution of the supported operations. The broader QCI specification also describes schema-level extensions, including structured classical control and source metadata, that are not represented by the current Rust data model.

Treating the entire draft as implemented would allow downstream components to depend on operations and fields that do not exist. Conversely, leaving the implemented core ambiguous would force QSim, QShrink, QOpt, and QProof to infer semantics independently.

## Decision

1. **Freeze only the implemented straight-line core as the QCI 1.0 baseline.** Its operation variants are `Gate`, `Measure`, `Reset`, and `Barrier`.
2. **Use one shared circuit meaning.** Qubits have persistent zero-based IDs; q0 is the least-significant state-vector bit; operation order is sequential; target order is preserved and target[0] is the least-significant local basis bit.
3. **Gate semantics are defined by QCI.** The core gate set is I, X, Y, Z, H, S, Sdg, T, Tdg, Rx, Ry, Rz, CZ, and SWAP. Rotation parameters are finite binary64 radians. Controls are explicit predicates, including negative controls; all controls must match. A controlled gate applies its ordinary gate operation only when the controls match.
4. **Initial state is deterministic.** Quantum state begins in all-zero and classical bits begin at zero.
5. **Measurement is Z-basis, projective, and non-destructive.** Its sampled result overwrites the specified classical bit; repeated writes are allowed.
6. **Reset prepares the selected subsystem in |0>.** It does not write to user classical memory.
7. **Barrier has no ideal state effect.** An empty barrier operand list denotes all qubits; non-empty lists are unique, in-range logical qubit IDs.
8. **Present operation IDs are circuit-wide unique.** They are diagnostic identities and do not define execution order.
9. **QCI validation remains structural.** It validates the IR version, operation IDs, operand ranges/uniqueness, gate arity/parameter count, and finite supported parameter values. It preserves required/optional feature declarations but does not decide backend support. QSim owns execution capability checks and preflight.
10. **The following are not part of the frozen Rust core:** structured `if`, condition expressions, source spans/provenance, symbolic parameters, arbitrary initial states, noise, and physical-device instructions. The current producer/consumer must reject unsupported semantics rather than silently erase or approximate them. Adding these requires a reviewed versioned extension and conformance tests.
11. **Serialization is not changed by this decision.** Direct Rust values/references are used in-process; the optional QCI rkyv archive profile v1 is for compatible Rust process boundaries; Cap'n Proto remains the planned cross-language interchange. QCI JSON compatibility is not provided.

## Consequences

- QSim, QShrink, QOpt, and QProof can depend on a small stable semantic core without implementing private interpretations.
- The QCI 1.0 version string identifies this core contract; it does not imply that all future/schema-reserved features are implemented.
- QShrink can begin its API and reduction design against the four implemented operation variants.
- Dynamic control and source provenance remain explicit future work; they must not leak into the MVP through untyped metadata.
- Conformance tests must cover operand ordering, indexing, controls, measurement overwrite, reset, barrier behavior, and structural validation.

## Related documents

- [QCI specification](../specifications/qci.md)
- [QSim specification](../specifications/qsim.md)
- [Roadmap](../roadmap/roadmap.md)
- [ADR 0001: Serialization and Distributed Execution](0001-serialization-and-distributed-execution.md)
