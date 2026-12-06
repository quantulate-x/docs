# QCI — Canonical Quantum Circuit Intermediate Representation

> **Document status:** Core semantics accepted for the implemented straight-line subset; dynamic-control and metadata extensions remain proposed.  
> **IR schema version:** `1.0` (implemented core subset)  
> **Related design:** [architecture overview](../architecture/overview.md)   
> **Implementation status:** The Rust [`quosep/qci`](https://github.com/quosep/qci) crate provides the versioned circuit/operation model, structural validation, Clifford classification, and the optional rkyv archive profile v1. An initial QCI 1.0 Cap'n Proto schema is now maintained at [`schemas/qci.capnp`](https://github.com/quosep/qci/blob/main/schemas/qci.capnp) and compiled in QCI CI; generated Rust/BEAM bindings and cross-language conformance fixtures remain pending. QCI does not execute circuits, negotiate backend capabilities, or provide JSON compatibility. State-vector reference execution, seeded measurement/reset trajectories, backend capability declarations, and stabilizer simulation are owned by [`quosep/qsim`](https://github.com/quosep/qsim). Structured `if`, source spans, circuit metadata, symbolic parameters, and additional simulation backends are not yet implemented. The implemented straight-line core is accepted as the QCI 1.0 semantic baseline. This does not claim that every schema-level extension described below is implemented; the structured `if` operation and source metadata remain deferred from the current Rust data model.

This document specifies the language-neutral circuit representation shared by the platform's frontends, qshrink, qopt, qproof integration, and qsim backends. It is the semantic contract for all components; no component may redefine gate or operation meaning privately. It defines operation meaning, indexing, ordering, validation, measurement behavior, and interchange requirements. An implementation must not infer semantics from a gate's name alone.

**Naming and scope:** QCI (Quosep Circuit Intermediate Representation) is the platform's canonical, language-neutral representation for quantum circuits. It defines shared circuit structure and semantics for frontends, analysis tools, optimizers, and simulation backends. External data exchange, when needed, is handled by explicitly specified adapters.

The words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are used as normative requirements.

## 1. Design principles

The IR is designed to be:

1. **Semantically explicit:** gate matrices, operand order, parameter units, measurement, reset, and classical control have defined meanings.
2. **Language-neutral:** no Rust, Haskell, Lean, or Elixir memory layout is part of the format.
3. **Backend-neutral:** it describes logical circuits, not a specific GPU, physical device topology, or tensor contraction plan.
4. **Validatable:** malformed indices, operands, parameters, and control dependencies are rejected before execution.
5. **Extensible:** new operations require explicit capability declarations and versioning; unknown operations are never silently ignored.
6. **Small at the core:** the first implementation can support a modest gate set and straight-line circuits, while the schema reserves a carefully specified path for dynamic circuits.
7. **Reproducible:** random-number generation is an execution concern with explicit seed and stream semantics, not hidden mutable state in the circuit.

The IR describes an abstract ideal circuit. Noise models, physical pulse schedules, calibration data, and hardware timing are separate layers and must not be smuggled into ideal gate semantics.

## 2. Versioning and compatibility

### 2.1 Schema version

Every serialized circuit MUST carry an `ir_version` field with a major and minor version, for example `1.0`.

- A **major** version changes when existing data can acquire a different meaning, required fields change incompatibly, or an operation's semantics change.
- A **minor** version adds backward-compatible optional metadata or a new explicitly gated feature.
- A reader MUST reject an unsupported major version.
- A reader MAY accept a newer minor version only if it can prove that all encountered required features are understood. Otherwise it MUST reject the input with an `UnsupportedFeature` diagnostic.
- A reader MUST NOT silently drop an unknown operation, required field, condition, or semantic annotation.

The schema version is distinct from the Quosep application version, frontend language version, and backend version.

### 2.2 Feature declarations

A circuit MAY include `required_features` and `optional_features` arrays. Examples include:

- `dynamic.measurement`
- `dynamic.reset`
- `dynamic.classical_if`
- `parameters.symbolic` (future)
- `metadata.source_map`

QCI structural validation preserves feature declarations without deciding whether an execution backend supports them. The selected backend MUST reject unsupported required features before partially executing the circuit.

### 2.3 Evolution policy

New gate kinds and operation kinds require:
1. A mathematical/operational definition in this document or a versioned extension.
2. A stable identifier.
3. Validation rules.
4. Capability requirements.
5. Conformance tests.
6. Cross-language serialization tests.

A vendor-specific operation MUST use a namespaced extension identifier and explicit payload schema. It MUST NOT reuse a standard gate identifier with different semantics.

## 3. Semantic model

### 3.1 Circuit state

A circuit declares:

- `num_qubits`: number of logical qubits, (n).
- `num_clbits`: number of classical bits, (m).
- `operations`: an ordered sequence of operations.

At circuit entry, the abstract quantum state is the all-zero pure state:

$$
|0\rangle^{\otimes n}.
$$

Classical bits are initialized to zero. This deterministic initialization is a Quosep IR rule. A frontend that imports a source language with different initialization semantics MUST insert explicit initialization/reset operations or reject the source program; it MUST NOT silently assume equivalence.

A future extension may add explicit initial states, density matrices, or state preparation. Those are not part of schema 1.0.

### 3.2 Quantum state and operation meaning

For a unitary gate $U$, the state changes as:

$$
|\psi'\rangle = U|\psi\rangle.
$$

A measurement or reset is non-unitary and cannot be represented as an ordinary gate matrix. Its semantics are defined separately in Section 8.

For dynamic circuits, an execution is a trajectory with classical memory and measurement outcomes. The ensemble over trajectories represents the corresponding probabilistic quantum process. A backend may instead compute distributions or density operators when it can preserve the same observable semantics.

### 3.3 Logical qubits are persistent identities

Qubits are identified by integer IDs in the range `0 .. num_qubits-1`. The ID identifies a logical subsystem throughout the circuit. It does not imply a physical hardware location.

Qubits are not copied by assigning another integer ID. Aliasing the same logical qubit under multiple names is a frontend concern and must be resolved before lowering to this IR.

## 4. Indexing and bit order

### 4.1 Index ranges

- Qubit IDs are zero-based unsigned integers.
- Classical bit IDs are zero-based unsigned integers.
- Every qubit operand MUST be less than `num_qubits`.
- Every classical bit operand MUST be less than `num_clbits`.

### 4.2 State-vector convention

For state-vector backends, logical qubit (q_0) is the least-significant bit of the computational-basis index. The amplitude at basis index (i) corresponds to:

$$
|q_{n-1}\ldots q_1 q_0\rangle,
\qquad
i = \sum_{k=0}^{n-1} q_k 2^k.
$$

This convention is part of the IR-to-backend contract. A backend using another internal layout MUST translate at its boundary and MUST preserve the same externally visible results.

### 4.3 Multi-target local basis order

For a gate with ordered targets `targets = [t0, t1, ..., tk-1]`, target `t0` is the least-significant bit of the gate's local basis index. This rule applies even when target IDs are not numerically sorted.

A frontend or optimizer MUST preserve target order when changing gate representation. Sorting target IDs without applying the corresponding matrix permutation changes semantics.

### 4.4 Classical register display order

The IR stores classical bits as individually indexed slots. If a frontend or CLI displays them as an integer/register string, it MUST document the display convention. The canonical numeric interpretation is little-endian:

$$
v = \sum_{k=0}^{m-1} c_k 2^k.
$$

Display strings may be shown in most-significant-bit-first order for readability, but that presentation order MUST NOT change the stored bit IDs.

## 5. Circuit structure and operation ordering

### 5.1 Sequential semantics

The top-level `operations` array is executed in array order. This order is semantically significant.

Two operations on disjoint qubits may sometimes commute, but a compiler MUST establish the relevant semantic preconditions before reordering them. Measurement, reset, classical writes, conditions, and barriers introduce additional dependencies.

### 5.2 Operation identifiers

Each operation MAY have a stable `op_id`. If present, an `op_id` MUST be unique within its circuit. IDs are diagnostic identities, not execution order. If an optimizer replaces or combines operations, it SHOULD preserve source provenance through a future source-map extension rather than pretending the new operation is the original one.

### 5.3 Barriers

A barrier is an ordering/scheduling constraint, not a unitary gate and not a physical delay. It has no effect on the ideal quantum state or measurement distribution.

A barrier MAY list a subset of qubits; an empty list means all declared qubits. A backend that does not model scheduling MAY ignore barriers for numerical state evolution, but must preserve them in any output or pass where ordering/scheduling information is relevant. A compiler MUST NOT interpret a barrier as a noise channel or wait duration.

### 5.4 Initial schema operation kinds

Schema 1.0 defines these operation kinds:

- `gate`
- `measure`
- `reset`
- `barrier`
- `if` (dynamic feature; see Section 9)

Classical arithmetic, loops, arbitrary subroutines, allocation/deallocation, timing, and pulse instructions are outside schema 1.0.

## 6. Gate operations

### 6.1 General gate representation

The implemented Rust `GateOperation` contains:

- `gate`: stable gate identifier.
- `targets`: ordered, non-empty list of target qubit IDs.
- `params`: typed parameter list, empty for non-parameterized gates.
- `controls`: optional ordered list of control predicates.
- `op_id`: optional diagnostic identifier.

Source locations/provenance are deferred; the current Rust model has no `source` field. Adding source metadata must not alter the meaning of existing operations.

Each control predicate contains a qubit ID and required computational-basis value (0 or 1). A control is positive when its required value is 1 and negative when it is 0.

For the initial supported gate set, the controlled gate applies its ordinary target matrix only when every control qubit matches its required value; otherwise the operation is identity on the target subsystem.

Validation MUST reject:
- A target repeated within one gate.
- A control repeated within one gate.
- A qubit appearing as both a target and a control.
- A control/target outside the declared range.
- A gate with the wrong number of targets or parameters.
- A non-finite numeric parameter.

Control ordering is preserved in serialization but does not change the conjunction semantics. Target ordering does affect matrix basis order.

### 6.2 Gate matrix convention

A gate kind defines a unitary matrix $U$ in its documented local basis order. The matrix acts on the ordered target list. For a one-qubit gate, the basis is $\lvert 0\rangle, \lvert 1\rangle$.

The following definitions are normative. Let $c = \cos(\theta/2)$ and $s = \sin(\theta/2)$.

| Gate | Matrix |
|---|---|
| `I` | $\begin{bmatrix}1&0\\0&1\end{bmatrix}$ |
| `X` | $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ |
| `Y` | $\begin{bmatrix}0&-i\\i&0\end{bmatrix}$ |
| `Z` | $\begin{bmatrix}1&0\\0&-1\end{bmatrix}$ |
| `H` | $\frac{1}{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}$ |
| `S` | $\begin{bmatrix}1&0\\0&i\end{bmatrix}$ |
| `Sdg` | $\begin{bmatrix}1&0\\0&-i\end{bmatrix}$ |
| `T` | $\begin{bmatrix}1&0\\0&e^{i\pi/4}\end{bmatrix}$ |
| `Tdg` | $\begin{bmatrix}1&0\\0&e^{-i\pi/4}\end{bmatrix}$ |
| `RX(θ)` | $\begin{bmatrix}c&-is\\-is&c\end{bmatrix}$ |
| `RY(θ)` | $\begin{bmatrix}c&-s\\s&c\end{bmatrix}$ |
| `RZ(θ)` | $\begin{bmatrix}e^{-i\theta/2}&0\\0&e^{i\theta/2}\end{bmatrix}$ |

Two-qubit gates use local basis order $\lvert 00\rangle, \lvert 01\rangle, \lvert 10\rangle, \lvert 11\rangle$, where the first target in the target list is the least-significant local bit:

- `CX`: target flips if the first target/control condition is satisfied. In the ordinary two-target form, `targets[0]` is control and `targets[1]` is target. For consistency with the general controlled-gate form, new IR producers SHOULD encode CX as one target with one positive control; the two-target legacy form is reserved for frontend lowering and MUST normalize to the canonical controlled representation before optimization.
- `CZ`: applies a phase of $-1$ only to $\lvert 11\rangle$.
- `SWAP`: exchanges the two target qubits.

**Canonical schema 1.0 gate set:** `I, X, Y, Z, H, S, Sdg, T, Tdg, RX, RY, RZ, CZ, SWAP`, plus controlled versions of supported one-qubit gates using the `controls` field. CX is represented as controlled-X. A serialized `CX` alias MAY be accepted by a frontend but MUST normalize to controlled-X.

This design avoids two competing CX operand conventions in the canonical IR.

### 6.3 Parameters

Schema 1.0 supports numeric angle parameters represented as finite IEEE-754 binary64 values in radians.

- Angle parameter type identifier: `angle.f64.rad`.
- Values MUST be finite; NaN and positive/negative infinity are invalid.
- The value is interpreted as radians without implicit degree conversion.
- Any future interchange encoding MUST preserve enough information to round-trip the binary64 value exactly.
- Parameter count and parameter type are determined by the gate definition.
- Symbolic expressions and runtime parameter binding are future features and MUST NOT be approximated by strings in a numeric parameter field.

Exact symbolic constants such as (pi/2) may be added in a future parameter-expression feature. Schema 1.0 producers that evaluate them to binary64 MUST record that the parameter is numeric, not symbolic.

### 6.4 Global phase

There is no standalone global-phase operation in schema 1.0. A global phase does not change measurement probabilities for an isolated state, but it can matter when a circuit is embedded into a controlled context or when comparing operators compositionally.

An optimizer MUST distinguish:
- exact operator equality;
- equality up to global phase;
- equality of a specified output probability distribution.

A rewrite justified only up to global phase MUST NOT be applied where that phase can become relative (for example, by later controlling the transformed operation) unless the phase is explicitly tracked and correctly restored.

## 7. Measurement

### 7.1 Operation shape

A measurement operation contains:
- `qubit`: one logical qubit ID.
- `target`: one classical bit ID.
- optional `op_id`.

Source locations/provenance are deferred; the current Rust model has no `source` field.

Schema 1.0 measurement is in the computational (Z) basis only. General-basis measurement must be represented by an explicitly defined basis-change sequence followed by Z measurement, or added as a future operation with its own semantics.

### 7.2 Born rule and state update

For a normalized pure state $\lvert\psi\rangle$, measuring qubit $q$ yields an outcome $b \in \{0,1\}$ with:

$$
p(b)=\langle\psi|P_b^{(q)}|\psi\rangle,
\qquad
P_b=|b\rangle\langle b|.
$$

If $p(b) > 0$, the post-measurement state is:

$$
|\psi_b\rangle =
\frac{P_b^{(q)}|\psi\rangle}{\sqrt{p(b)}}.
$$

The sampled outcome is written to the target classical bit. Measurement is non-destructive: the measured qubit remains part of the circuit and can be used by later operations. This matches the projective Z-measurement model used by common circuit languages, but Quosep defines its own IR contract. See the OpenQASM instruction reference for a related language's measurement and reset description: https://openqasm.com/versions/3.0/language/insts.html.

### 7.3 Repeated writes

A measurement writes/overwrites its target classical bit. The previous value is replaced. A frontend that needs an immutable measurement history must allocate distinct classical bit slots or preserve an explicit result record in metadata.

### 7.4 Randomness and seeds

The circuit IR MUST NOT contain a mutable RNG state.

The execution request supplies:
- an optional user seed;
- a sampling policy;
- a shot count or trajectory count, if sampling is requested.

The runtime derives deterministic random streams from the seed and stable execution identifiers (such as shot index and operation position). The exact stream derivation algorithm MUST be versioned in the runtime contract if bit-for-bit cross-version reproducibility is promised.

A missing seed means nondeterministic seeding by the runtime. The runtime SHOULD report the effective seed when practical.

A backend MUST NOT claim bit-for-bit sample equivalence with another backend unless both use the same specified random-stream algorithm and consume random values in the same defined order. Cross-backend correctness should generally compare probabilities or statistical distributions, not individual sample sequences.

## 8. Reset

### 8.1 Operation shape

A reset operation contains one `qubit` ID and optional diagnostic metadata.

### 8.2 Semantics

Reset discards the qubit's prior quantum information and prepares that subsystem in $\lvert 0\rangle$, while leaving the reduced state of the other subsystems unchanged except for correlations removed by discarding the reset subsystem.

For a density operator (ho), reset on subsystem (q) is:

$$
\mathcal R_q(\rho)
=
|0\rangle\langle 0|_q
\otimes
\operatorname{Tr}_q(\rho),
$$

with tensor factors placed back in the original logical-qubit order.

A trajectory backend may implement ideal reset by measuring in Z, applying X when the result is 1, and discarding the temporary result. The temporary random result MUST NOT be written to a user classical bit unless a separate measurement operation is present.

Reset is non-unitary. It MUST NOT be treated as a Pauli gate or removed merely because the target appears to be in $\lvert 0\rangle$ in one sampled trajectory; a valid optimizer needs a proof or a sound state-independent precondition.

## 9. Dynamic classical control

### 9.1 Scope

Dynamic control is reserved as an optional schema-level feature named `dynamic.classical_if`, but it is **not part of the implemented QCI 1.0 Rust core**. The current `Operation` enum contains only `Gate`, `Measure`, `Reset`, and `Barrier`; it has no structured `if` variant or condition-expression model. Producers MUST NOT encode dynamic control by inventing ad hoc operations or metadata. A consumer of the current Rust core MUST reject such input rather than silently dropping or partially interpreting it. A future implementation requires a separately reviewed extension and conformance tests.

### 9.2 Condition model

The initial condition language supports:
- equality of one classical bit to 0 or 1;
- equality of a little-endian classical bit slice to a non-negative integer that fits the slice width;
- conjunction (`and`) and disjunction (`or`) of conditions;
- negation (`not`).

Conditions read the classical store at the point where the `if` operation is reached. A condition cannot read a future measurement result.

### 9.3 If operation

An `if` operation contains:
- `condition`: a condition expression;
- `then_ops`: ordered nested operations;
- optional `else_ops`: ordered nested operations;
- optional diagnostic metadata.

Only the selected branch executes. Both branches are validated even if one is unreachable for the current initial state. Nested dynamic control is permitted only if the backend advertises support for the required nesting depth.

Schema 1.0 does not define loops, unbounded recursion, dynamic qubit allocation, or general classical arithmetic.

### 9.4 Classical dependencies

A compiler MUST preserve measurement-write to condition-read dependencies. It MUST NOT move an operation across a condition or measurement if doing so changes which classical value is read or which branch executes.

## 10. Barriers and deferred source annotations

### 10.1 Barrier shape

A barrier contains a list of qubit IDs. The list MUST be unique and in range. An empty list denotes all qubits.

Barriers have no ideal quantum-state effect. They exist for ordering and scheduling constraints and can be omitted only in a pass whose contract explicitly discards scheduling information.

### 10.2 Source information

Source information is a proposed, optional, non-semantic extension and is not represented in the current Rust QCI core. If added, a source span SHOULD contain:
- source identifier or file name;
- start line and column;
- end line and column.

Offsets SHOULD be included when the source encoding is known. The encoding and offset unit (bytes, Unicode scalar values, or UTF-16 code units) MUST be explicit.

Optimizers SHOULD preserve a many-to-many provenance map from output operations to input operation IDs/spans when the source-metadata extension is implemented. Source annotations MUST NOT affect simulation results.

## 11. Proposed language-neutral data model

The following is a proposed conceptual schema. It illustrates possible field names and types; it does not define a JSON wire format or claim that every field/variant exists in the current Rust core. In particular, `metadata`, `source`, and `If` are not represented by the implemented Rust `Circuit`/`Operation` types.

```text
Circuit {
  ir_version: Version,
  required_features: [FeatureId],
  optional_features: [FeatureId],
  num_qubits: UInt32,
  num_clbits: UInt32,
  operations: [Operation],
  metadata: Optional<CircuitMetadata>
}

Operation =
    Gate {
      op_id: Optional<OperationId>,
      kind: GateId,
      targets: [QubitId],
      controls: [Control],
      params: [TypedParameter],
      source: Optional<SourceSpan>
    }
  | Measure {
      op_id: Optional<OperationId>,
      qubit: QubitId,
      target: ClbitId,
      source: Optional<SourceSpan>
    }
  | Reset {
      op_id: Optional<OperationId>,
      qubit: QubitId,
      source: Optional<SourceSpan>
    }
  | Barrier {
      op_id: Optional<OperationId>,
      qubits: [QubitId],
      source: Optional<SourceSpan>
    }
  | If {
      op_id: Optional<OperationId>,
      condition: Condition,
      then_ops: [Operation],
      else_ops: [Operation],
      source: Optional<SourceSpan>
    }

Control {
  qubit: QubitId,
  required_value: Bool
}

TypedParameter =
    AngleF64Radians { value: Float64 }

Condition =
    BitEquals { bit: ClbitId, value: Bool }
  | SliceEquals { bits: [ClbitId], value: UInt64 }
  | And { terms: [Condition] }
  | Or { terms: [Condition] }
  | Not { term: Condition }
```

The schema above is intentionally restrictive. Empty `else_ops` means no else branch. A `SliceEquals` list is interpreted with its first element as the least-significant bit; duplicate bit IDs are invalid.

### 11.1 Metadata

Metadata MAY include:
- human-readable circuit name;
- source language and exact source dialect version;
- source file digest;
- frontend name/version;
- user annotations.

Metadata is not semantic unless a future version explicitly defines a field as semantic. Backends MUST ignore unknown optional metadata but MUST reject unknown required features.

## 12. Validation rules

A circuit is valid only if all applicable checks pass.

### 12.1 Structural checks

- Supported `ir_version`.
- Non-negative counts within implementation limits.
- Every operation is a recognized operation variant.
- The current Rust QCI validator preserves required/optional feature declarations but does not decide backend support. QSim request preflight MUST reject unsupported required features before execution.
- Every present `op_id` is unique within the circuit's implemented operation list.
- Source-span validation applies only if/when the deferred source-metadata extension is implemented.

### 12.2 Gate checks

- Gate ID is known and enabled.
- Target count matches gate definition.
- Target IDs are in range and unique.
- Control IDs are in range, unique, and disjoint from targets.
- Parameter count and types match the gate definition.
- Numeric parameters are finite.
- Controlled operation is supported by the selected backend or has a valid lowering.

### 12.3 Measurement/reset checks

- Measurement qubit and classical target are in range.
- Reset qubit is in range.
- Classical bit writes are well-defined and ordered.
- Any condition reads only declared classical bits.

### 12.4 Condition checks

- Every referenced classical bit is in range.
- `SliceEquals` has at least one bit, no duplicates, and a value that fits the slice width.
- `And` and `Or` contain at least one term.
- `Not` contains exactly one term.
- Nesting depth is within configured parser/validator limits.

### 12.5 Resource limits

The validator MAY enforce configurable limits on operation count, nesting depth, qubit count, and metadata size to protect the process from malformed or adversarial input. Such limits are implementation limits, not semantic changes, and must be reported separately from invalid-circuit errors.

## 13. Backend capability contract

A backend advertises a machine-readable capability profile. At minimum:

- supported IR major/minor versions;
- supported gate IDs and parameter types;
- maximum supported gate arity;
- support for controls and negative controls;
- support for measurement and reset;
- support for dynamic classical control and maximum nesting depth;
- supported precision(s);
- exact-model vs approximate modes;
- sampling/distribution/state-output capabilities;
- host/device memory limits and supported devices.

The planner MUST compare a circuit's required features with backend capabilities before execution. A backend MUST reject unsupported operations rather than skipping them.

Suggested initial backend profiles:

| Feature | State vector v1 | Stabilizer v1 | Tensor network initial |
|---|---|---|---|
| I/X/Y/Z/H/S/Sdg | Yes | Yes | Yes |
| T/Tdg | Yes | No (unless extended method) | Yes |
| RX/RY/RZ | Yes | Only when exactly representable in supported Clifford set | Yes |
| Controlled supported 1-qubit gates | Yes | Clifford subset only | Yes |
| CZ / SWAP | Yes | Yes | Yes |
| Z measurement | Yes | Yes | Backend-dependent; trajectory or contraction support required |
| Reset | Yes, trajectory/density semantics | Yes, supported tableau semantics | Backend-dependent |
| Dynamic if | Later milestone | Later milestone | Later milestone |
| Approximate truncation | No in exact mode | Not applicable to tableau exact mode | Optional later feature |

The table is a proposed capability target. Implementations must publish actual capabilities rather than copying this table before support exists.

## 14. Serialization and cross-language interchange

### 14.1 Semantic data vs transport encoding

The IR semantics are independent of its wire encoding. A transport must preserve:
- operation order;
- target order;
- control predicates;
- exact numeric parameter values;
- measurement destinations;
- nested control structure;
- required feature declarations;
- operation IDs and source provenance when present.

### 14.1 In-process Rust communication

Components running inside the same process MUST exchange QCI values through ordinary typed Rust APIs: owned values, borrowed references, slices, or explicitly owned buffers as appropriate. They MUST NOT serialize and deserialize a circuit merely to cross a module, crate, or function boundary.

This rule applies to archive and interchange encodings such as rkyv and Cap'n Proto. Encoding is reserved for a real representation boundary (for example, persistence, IPC, a remote worker, or a language boundary), not used as an internal calling convention. The hot simulation path MUST consume the validated in-memory QCI representation directly and MUST NOT perform implicit serialization.

The QCI crate does not provide a general-purpose JSON/Serde adapter. Human-readable diagnostics or fixture tooling, if needed, are external tools and are not part of the QCI compatibility contract.

### 14.2 Rust-to-Rust exchange: rkyv

Rust components MUST use rkyv for structured data exchanged across Rust process boundaries, including compatible Rust remote workers. It is the selected archive format, not an optional candidate. It MUST NOT be used as a substitute for direct typed communication between components in the same process. QCI archive profile v1 is implemented behind the opt-in `archive` feature; the archive contains a magic tag and profile tag, and the reader rejects unknown profiles.

The rkyv archive profile MUST be explicit and versioned. It MUST define the supported rkyv format version, endianness, alignment, pointer-width assumptions, and any format-affecting feature settings. Schema evolution MUST be deliberate: incompatible archived-layout changes require a new archive compatibility version and migration or rejection behavior. Rust-native `usize`/`isize` and implicit platform-sized fields SHOULD NOT appear in long-lived or cross-machine archive contracts; use fixed-width semantic fields instead.

An archive buffer MUST remain alive and immovable for the full lifetime of references into it. Ownership transfer, mutability, alignment, and buffer length MUST be explicit. Data received from an untrusted or remote source MUST pass archive validation before safe access; unchecked access MUST NOT be used for untrusted data. A valid rkyv archive is not automatically portable across arbitrary architectures or compiler/library versions. If endpoints cannot negotiate a compatible archive profile, use the language-neutral Cap'n Proto representation instead.

### 14.3 Cross-language exchange: Cap'n Proto

Cap'n Proto is the required language-neutral serialization and interchange format whenever a QCI producer or consumer is implemented in a language other than Rust. The QCI semantic schema remains authoritative; Cap'n Proto schemas are versioned encodings of that semantic contract.

Schema evolution MUST preserve compatibility deliberately. Field ordinals MUST NOT be reused, new fields SHOULD be added compatibly, and required semantic features MUST be represented so that readers can reject unsupported requirements rather than silently discard them. Rust and non-Rust implementations MUST share cross-language conformance fixtures covering operation order, target order, controls, numeric parameters, and feature declarations.

Cap'n Proto's representation does not by itself guarantee zero-copy access across every runtime, language binding, or ownership boundary. Implementations MUST define buffer ownership, lifetime, alignment, validation, and conversion costs at each boundary.

### 14.4 JSON compatibility

QCI intentionally does not define or provide a JSON wire format, Serde adapter, JSON fixtures, or JSON import/export compatibility. Consumers MUST NOT depend on a QCI `json` feature or assume that QCI values can be encoded as JSON through the QCI crate. Human-readable diagnostic output is an external tooling concern, not a supported interchange contract.

### 14.5 FFI boundary

No language may depend on another language's private heap representation.

For an initial Haskell-to-Rust boundary, prefer one of:
- a stable C ABI with opaque handles and explicit buffers; or
- a separate executable/service protocol if process isolation is more valuable than call overhead.

The choice must be made after a vertical-slice prototype. If using a C ABI:
- expose versioned functions;
- use fixed-width integer types;
- define ownership and lifetime of every pointer;
- provide explicit buffer lengths;
- return structured error codes;
- never unwind Rust panics across the ABI;
- never allow Haskell exceptions to cross into Rust;
- provide an explicit free/release function for Rust-owned buffers.

Lean proof artifacts should be exchanged as versioned rule identifiers and/or checkable proof certificates, not as untrusted claims embedded in IR. Elixir should normally pass job descriptions and compact result metadata rather than copying large numerical arrays through BEAM messages.

## 15. Optimizer correctness and equivalence

Every optimizer pass MUST declare its correctness contract.

Possible contracts:

1. **Unitary equality:** same operator exactly.
2. **Projective unitary equality:** same operator up to global phase.
3. **Channel equality:** same completely positive trace-preserving map.
4. **Instrument equality:** same outcome probabilities and conditional post-measurement states for each recorded outcome.
5. **Task-specific observable equality:** same specified output distribution or observable within a stated tolerance.

A pass must not use a weaker equivalence relation than its downstream context permits.

Examples:
- $H^2 = I$ is exact unitary equality.
- Replacing $U$ by $e^{i\phi}U$ is only projective equality.
- Removing a measurement is generally not valid even if the measured qubit is never used again, because the classical result may be an output.
- Moving gates across measurement or reset requires an instrument/channel-level argument, not just a unitary identity.

Lean 4 proofs may establish selected rewrite lemmas. The compiler must associate a rewrite with the exact theorem/rule version and its preconditions. A proof of a local identity does not automatically prove an entire optimizer implementation correct.

## 16. Conformance and test vectors

The IR implementation MUST include tests for:

### 16.1 Indexing and gate semantics

- X on qubit 0 maps $\lvert 0\ldots0\rangle$ to basis index 1.
- X on qubit 1 maps $\lvert 0\ldots0\rangle$ to basis index 2.
- H on qubit 0 produces equal probabilities for basis indices 0 and 1.
- A controlled-X with control q0 and target q1 maps $\lvert 01\rangle$ to $\lvert 11\rangle$ under the declared little-endian convention.
- Swapping targets in a non-symmetric gate changes the expected result according to the documented target order.
- Negative controls activate only when the control qubit is zero.

### 16.2 Measurement and reset

- Measuring $\lvert 0\rangle$ always returns 0.
- Measuring $\lvert 1\rangle$ always returns 1.
- Measuring $H\lvert 0\rangle$ yields outcomes $0$ and $1$ with equal probabilities within statistical tolerance.
- Measurement collapses the measured subsystem and writes the result to the designated classical bit.
- A later gate acts on the post-measurement state.
- Reset maps either computational basis state to $\lvert 0\rangle$.
- Reset removes prior correlations with the reset subsystem while preserving the correct reduced state of the remaining subsystem.

### 16.3 Dynamic control

- A condition reads the latest value of a classical bit at the point of execution.
- The selected branch alone executes.
- An unselected branch has no state or classical-store effect.
- Nested conditions obey the specified evaluation order.
- Out-of-range classical references are rejected before execution.

### 16.4 Serialization and validation

- Encode/decode round-trip preserves semantics and target order.
- Unknown major versions are rejected.
- Unknown required features are rejected.
- Unknown optional metadata can be ignored.
- NaN and infinity parameters are rejected.
- Duplicate targets, controls, operation IDs, and invalid bit slices are rejected.

### 16.5 Differential testing

For small circuits, compare:
- state-vector output against analytic cases;
- stabilizer results against state-vector probabilities for Clifford circuits;
- tensor-network results against state-vector amplitudes/probabilities where tractable;
- optimized and unoptimized execution under the pass's declared equivalence relation.

Floating-point comparisons must use precision-specific tolerances and must not confuse numerical tolerance with intentional approximate simulation.

## 17. Frontend mapping

A frontend translates source-language constructs into this IR. It must preserve source semantics or reject unsupported constructs.

### 17.1 OpenQASM

OpenQASM 3 includes quantum declarations, gates, measurement, reset, and classical feed-forward constructs. Quosep will support only a declared subset at first; it does not claim full OpenQASM 2 or 3 conformance.

Relevant references:
- OpenQASM project and current language specification: https://github.com/openqasm/openqasm
- OpenQASM 3.0 built-in quantum instructions (measurement/reset): https://openqasm.com/versions/3.0/language/insts.html
- OpenQASM 3.0 types and qubit indexing: https://openqasm.com/versions/3.0/language/types.html

The frontend must explicitly map source register ordering, bit ordering, gate definitions, and conditional semantics to the Quosep conventions. If source semantics cannot be represented without loss, it must reject the program with a precise diagnostic rather than approximate the meaning.

### 17.2 Native API

A future native API should construct typed operations and validate them before serialization. It must use the same semantic definitions as imported source files; there must not be a separate, subtly different gate implementation in the API.

## 18. Errors and diagnostics

Errors should be machine-readable and include:
- stable error code;
- human-readable message;
- operation ID when available;
- source span when available;
- offending field/value where safe;
- expected range or capability;
- whether the error is a schema error, semantic validation error, unsupported feature, or backend limitation.

Suggested categories:
- `InvalidVersion`
- `UnknownRequiredFeature`
- `UnknownOperation`
- `InvalidQubitIndex`
- `InvalidClassicalBitIndex`
- `DuplicateOperand`
- `InvalidGateArity`
- `InvalidParameter`
- `InvalidCondition`
- `UnsupportedDynamicControl`
- `UnsupportedBackendCapability`
- `MalformedSourceSpan`

A validator SHOULD report multiple independent errors in one pass when safe, but must avoid cascading diagnostics that obscure the first structural failure.

## 19. Implementation milestones

The IR is designed to support incremental implementation.

### IR-0: Semantic core

**Implementation status:** Implemented in the Rust QCI crate: versioned circuit/operation types, structural validation, Clifford classification, and optional rkyv archive profile v1. Execution is outside QCI and is implemented in QSim. The specification itself remains a draft pending review.

- Define versioned circuit and operation data types.
- Implement range, arity, uniqueness, and parameter validation.
- Implement gate definitions and bit-order conformance tests.

**Exit criteria:** Rust can construct a straight-line circuit and validate its IR structure. Execution is validated separately in QSim.

### IR-1: Measurements and reset

**Implementation status:** QCI defines measurement and reset semantics. The seeded single-trajectory and state-vector reference runners that implement these semantics are in QSim.

- Add Z-basis measurement, classical writes, seeded trajectory execution, and reset.
- Test state collapse, reset, and reproducibility.

**Exit criteria:** QSim trajectory execution passes analytic measurement/reset and seeded reproducibility tests.

### IR-2: Stabilizer-compatible subset

**Implementation status:** Clifford classification is implemented in QCI. Backend capability declarations and preflight validation, along with an initial CPU stabilizer backend, are implemented in QSim.

- Define Clifford classification in QCI and backend capability checks in QSim.
- Ensure canonical controlled-X and CZ semantics are consistent across backends.

**Exit criteria:** Stabilizer backend can consume the same validated IR for its supported subset.

### IR-3: Dynamic conditions

- Add structured `if`, condition validation, and branch execution.
- Add backend capability checks and dynamic-circuit conformance tests.

**Exit criteria:** A backend either correctly executes supported dynamic circuits or rejects them before execution.

### IR-4: Interchange and compiler integration

- Add Haskell IR reader/writer or FFI bridge.
- Add schema compatibility tests.
- Add Lean rule identifiers/proof metadata to optimizer transformations without making proofs part of the circuit's runtime semantics.

**Exit criteria:** Rust, Haskell, and Lean tooling agree on versioned fixtures and operation meanings.

## 20. Explicitly deferred features

The following are not defined by schema 1.0 and require future proposals:

- Arbitrary classical arithmetic and typed classical variables.
- Loops, while loops, and general control flow.
- Runtime qubit allocation/deallocation.
- Arbitrary initial quantum states and state injection.
- Density-matrix input/output as a first-class circuit object.
- Noise channels, Kraus operators, readout error, and hardware noise models.
- General measurement bases as native operations.
- Symbolic expressions, parameter vectors, and runtime parameter binding.
- Pulse-level instructions, durations, timing constraints, and calibration data.
- Physical qubit mapping, routing, and device topology.
- Arbitrary-arity custom gates and user-defined gate bodies.
- Global-phase operation and explicit phase tracking.
- Mid-circuit snapshots and state inspection directives.

These features may be added through versioned extensions. They must not be represented by ad hoc metadata when they affect semantics.

## 21. Design decisions summary

| Topic | Schema 1.0 decision |
|---|---|
| Qubit IDs | Zero-based, persistent logical IDs |
| State-vector bit order | q0 is least-significant bit |
| Multi-target order | targets[0] is least-significant local bit |
| Initial state | All qubits in $\lvert 0\rangle$, classical bits set to 0 |
| Operation order | Sequential array order |
| Angles | Finite binary64 radians |
| Gate controls | Explicit control predicates; target list remains ordered |
| Measurement | Z-basis, projective, non-destructive |
| Measurement result | Overwrites one classical bit |
| RNG | Supplied by execution request/runtime, not stored in circuit |
| Reset | Discard subsystem and prepare it in $\lvert 0\rangle$ |
| Dynamic control | Structured if, optional feature |
| Barrier | Scheduling/order constraint, no state effect |
| Global phase | No standalone operation; equivalence contract explicit |
| In-process communication | Direct typed Rust values/references; no serialization |
| Serialization | rkyv across compatible Rust process boundaries; Cap'n Proto across languages; no QCI JSON compatibility |
| Unknown required semantics | Reject; never silently ignore |

**Core rule:** Every frontend, optimizer, and backend must agree on the same operation meaning. A circuit that parses successfully but has ambiguous or unsupported semantics is not executable IR.

## 22. OpenQASM 3 interchange boundary

The standalone [`quosep/openqasm3-layer`](https://github.com/quosep/openqasm3-layer) component is the external OpenQASM 3 adapter. It depends on QCI; QCI itself MUST NOT depend on the OpenQASM parser or frontend.

The initial adapter implements a deliberately bounded, QCI 1.0-compatible straight-line subset:

- `OPENQASM 3.0` and `include "stdgates.inc"`;
- scalar and fixed-size `qubit` / `bit` declarations;
- the canonical QCI gate set, including `ctrl @` and `negctrl @` modifiers and the `cx` alias normalized to controlled-X;
- finite, compile-time numeric angle expressions;
- measurement assignment, reset, and barriers.

The adapter MUST reject dynamic control flow, symbolic/runtime parameters, custom gate definitions, timing/pulse instructions, unsupported includes, and any other statement not represented by the current QCI Rust model. It MUST NOT silently drop or approximate such constructs. This subset is not a claim of complete OpenQASM 3 language support.

QCI-to-OpenQASM export emits a canonical `q` quantum register and `c` classical register, preserving operation order, target order, controls, parameter values, measurements, resets, and barriers. QCI operation IDs are diagnostic metadata and are not represented in this OpenQASM subset. Non-empty QCI feature metadata is rejected by the initial exporter because the subset has no lossless representation for it.

The adapter MUST keep the following semantic boundaries explicit:

- QCI qubit and classical-bit indices map to zero-based OpenQASM register indices.
- QCI rotation parameters are radians; OpenQASM numeric angle expressions are evaluated to finite binary64 radians before entering QCI.
- QCI's all-zero quantum and classical initial state assumptions must be compatible with the imported program.
- OpenQASM constructs outside the supported subset are errors, not ignored syntax.

Round-trip tests MUST compare the resulting QCI structures and validate gate/control operand ordering. Parser acceptance alone is not evidence of semantic equivalence.
