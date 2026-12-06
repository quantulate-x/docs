# QProof — Formal Quantum Gate Semantics and Rewrite Proofs

> **Document status:** Arbitrary-width context proofs for uncontrolled/controlled single-qubit rules, controlled-SWAP cancellation, and Rx/Ry/Rz inverse pairs are Lean-verified. The rotation semantics, generic context theorems, Lean build, axiom audit, and Rust catalog tests passed in [QProof CI](https://github.com/quosep/qproof/actions/runs/47617686212). The accepted axiom set is `propext`, `Classical.choice`, and `Quot.sound`.  
> **Semantic baseline:** QCI 1.0 gate matrix convention  
> **Toolchain:** Lean 4.36.0  
> **Math library:** Mathlib4 commit fc4f59e577feb1a4956671bc04ac18aaaf8cd842  
> **Implementation:** [quosep/qproof](https://github.com/quosep/qproof)

## 1. Responsibility

QProof is the platform-wide formal verification foundation. It owns machine-checked mathematical semantics, reusable lemmas, invariant statements, and versioned theorem evidence for selected Quosep contracts. QOpt is an initial consumer, not the exclusive consumer.

Potential consumers include:

- **QCI:** formal reference semantics and conformance obligations for the canonical IR;
- **QOpt:** proof-gated optimization candidates and rewrite soundness;
- **QShrink:** semantics-preserving rewrite reductions, used together with—not instead of—the failure oracle;
- **QSim/QCUDA:** formal reference behavior and implementation-refinement obligations, complemented by differential tests;
- **QPlanner:** selected planning-policy invariants once policy contracts stabilize;
- **QOrchestrator:** job lifecycle, cancellation, and resource-accounting invariants.

QProof does not execute circuits, optimize or shrink circuits, parse QCI archives, select simulation backends, or prove that a concrete Rust/CUDA implementation conforms merely because its mathematical model is proven. Each consumer must separately establish that its input satisfies the theorem's exact preconditions and that its QCI-to-Lean mapping is conformant.

## 2. Initial semantic domain

The first implementation formalizes exact single-qubit operators as 2×2 matrices over the complex numbers. Matrix multiplication is the operator-composition operation.

The gate matrices MUST match the QCI 1.0 convention. The fixed gate matrices include:

| Gate | Matrix |
|---|---|
| I | \(\begin{bmatrix}1&0\\0&1\end{bmatrix}\) |
| X | \(\begin{bmatrix}0&1\\1&0\end{bmatrix}\) |
| Y | \(\begin{bmatrix}0&-i\\i&0\end{bmatrix}\) |
| Z | \(\begin{bmatrix}1&0\\0&-1\end{bmatrix}\) |
| H | \(\frac{1}{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}\) |
| S | \(\begin{bmatrix}1&0\\0&i\end{bmatrix}\) |
| Sdg | \(\begin{bmatrix}1&0\\0&-i\end{bmatrix}\) |

The fixed-gate proof set includes:

- \(X^2=I\), \(Y^2=I\), and \(Z^2=I\);
- \(S S^\dagger=I\) and \(S^\dagger S=I\);
- \(S^2=Z\);
- \(H^2=I\).

These are exact operator identities, not identities inferred from sampled simulation results.

## 3. Equality relations

QProof MUST distinguish the following relations:

1. **Exact operator equality:** \(U=V\) as complex matrices.
2. **Equality up to global phase:** there exists \(\phi\in\mathbb C\) with \(|\phi|=1\) such that \(U=\phi V\).

Exact equality implies equality up to global phase, but the converse is false. The formalization includes an explicit counterexample using I and −I.

The initial rewrite rules use exact operator equality unless a rule explicitly declares a weaker equivalence relation. A future rule may use global-phase equivalence only when its circuit context and preconditions make that substitution sound. A global phase MUST NOT be discarded when a circuit may later be controlled or composed in a phase-sensitive context.


## 3.1 Single-qubit operator and QCI circuit-context preservation

QProof defines `SingleQubitContextEq`: two 2×2 operators remain equal when the same arbitrary 2×2 prefix and suffix operators are composed around them.

The fixed-gate layer defines the QCI single-qubit subset `I, X, Y, Z, H, S, Sdg, T, Tdg`, maps each gate to its normative QCI 1.0 matrix, and composes a gate list in QCI array execution order. The generic pair-rewrite theorem has since been generalized: an exact local product replacement is preserved under arbitrary preceding and following quantum-state transformations, not only a modeled one-qubit gate sequence. Rule-specific context theorems are provided for all v1 rewrites, including both S/Sdg orders.

The initial implementation and one-qubit rule-specific context theorems passed Lean compilation and axiom audit in [run 47461773458](https://github.com/quosep/qproof/actions/runs/47461773458). QOpt and QShrink consume the shared runtime-free Rust catalog from QProof source revision `a4570c9eb28a05af1a89f3a7717b02aa3bd8e185`; the current catalog, rotation declarations, Lean build, axiom audit, and Rust catalog tests passed in [QProof CI](https://github.com/quosep/qproof/actions/runs/47617686212).

The arbitrary-width foundation defines computational-basis states as `Fin n → Bool`, embeds a local 2×2 operator at any `Fin n` position, and proves exact-matrix congruence, the embedded identity action, and the embedded-operator composition law. A validated QCI zero-based target ID is modeled by the corresponding `Fin n` position; automated cross-repository conformance between the Rust QCI representation and this Lean model remains future work. It also proves concatenated sequence execution and a generic context-lifting theorem. Using these results, QProof proves all v1 rewrites in arbitrary-width contexts. The rule-specific theorems quantify over arbitrary prefix/suffix state transformations, so they do not assume a particular surrounding gate language. The S/Sdg rule covers both operation orders. The generalized declarations passed Lean build and axiom audit in [QProof CI](https://github.com/quosep/qproof/actions/runs/47614882879).


The next layer formalizes QCI positive and negative controls as Boolean predicates over computational-basis bits. A controlled local operator acts only when every predicate matches; otherwise it acts as identity. The composition theorem proves that two controlled operators with the same target and identical controls compose according to the ordinary 2×2 matrix product, provided all controls are disjoint from the target. This includes negative controls.

Rule-specific arbitrary-width controlled-context theorems are provided for all v1 rewrite rules. The pair being rewritten must share the same target and identical ordered control predicates. The theorem contexts are arbitrary quantum-state transformations before and after the pair; the Rust consumer separately restricts its QCI bridge to gate-only unitary circuits. The S/Sdg rule covers both orders. These declarations are included in `QProof/AxiomAudit.lean` and passed Lean build plus the explicit axiom policy in [QProof CI](https://github.com/quosep/qproof/actions/runs/47614882879).


## 3.2 QCI two-qubit reference semantics

`QProof/MultiQubit.lean` adds an arbitrary-width computational-basis semantics for the two native QCI 1.0 two-qubit gates:

- **CZ:** multiplies the amplitude by `-1` exactly when both target bits are one, matching the QCI `|11⟩` phase convention.
- **SWAP:** exchanges the two target coordinates in the basis assignment, preserving the corresponding amplitudes.

The model uses `Fin n` positions and requires distinct targets for SWAP. It proves the basis-coordinate swap is an involution and proves that both CZ and SWAP are self-inverse on arbitrary `QubitState n` states. The combined `QciTwoQubitGate` interface exposes this verified behavior without changing the existing single-qubit rewrite catalog.

QProof's Rust catalog test checks that `Gate::Cz` and `Gate::Swap` have two targets, preserve target order in valid circuits, and map to the corresponding Lean constructors. This is a source-level mapping fixture, not a complete proof that the Rust implementation refines the Lean model. A specific controlled-SWAP cancellation rule is formalized separately below; controlled-CZ, general controlled two-qubit operators, and a general tensor-product operator API remain out of scope. The uncontrolled CZ/SWAP involution declarations passed the current Lean build and axiom audit.


## 3.2.1 Controlled-SWAP cancellation

QCI represents a controlled-SWAP as a `Gate::Swap` operation with two targets and zero or more positive/negative control predicates. The Lean model defines the controlled permutation directly over arbitrary-width computational-basis states. It proves that two identical controlled-SWAP operations are an exact involution when:

- the two target positions are distinct;
- every control position is disjoint from both targets;
- the second operation uses the same ordered targets and control predicates.

The catalog context theorem lifts this local identity under arbitrary preceding and following quantum-state transformations. It does not constrain the surrounding operations to SWAP gates or to a particular gate language: any before/after context functions preserve equality. A separate lower-level theorem, `qciControlledSWAP_pair_cancellation_context`, gives the concrete controlled-SWAP-only sequence formulation as well.

The versioned Rust catalog exports `controlled-swap.involution` v1 with `ExactOperator` equivalence and without taking a runtime dependency on QCI. QOpt and QShrink implement the QCI matcher and check the same ordered target pair, identical ordered control list (including each control's Boolean polarity), distinct targets, and control/target disjointness. Their context eligibility requires a valid unitary-only QCI circuit: gate operations only, with no measurement, reset, barriers, classical bits, or feature declarations. The enclosing QCI circuit must be validated separately for target/control bounds and all other IR invariants. Operation IDs are metadata and are not covered by the quantum-state theorem; consumers must preserve their provenance or reject the rewrite. QOpt currently rejects application when source operation IDs would be discarded.

The Lean declarations, arbitrary-width arbitrary-context theorem, axiom audit, and Rust catalog checks passed in [QProof CI](https://github.com/quosep/qproof/actions/runs/47614882879). QOpt consumes this rule for proof-gated candidate generation and equality saturation in unitary-only circuits; QShrink exposes it through its opt-in `proof_rewrites` operator in the same context and still requires the caller-owned failure oracle to return FAIL before accepting a reduction.


## 3.3 T and Tdg phase semantics

The QCI 1.0 single-qubit subset now includes `T` and `Tdg` with their exact diagonal operators. The `|1⟩` component receives the phases `exp(iπ/4)` and `exp(-iπ/4)`, respectively. QProof proves both multiplication orders are the identity, rather than treating Tdg as an informal label for an assumed inverse.

The new `phase.t.adjoint-inverse` rule has stable version 1 metadata and two ordered patterns: T followed by Tdg, and Tdg followed by T. Both are proven in arbitrary-width embedded contexts and in controlled contexts with identical target and control predicates, including positive and negative controls. The Rust catalog maps QCI `Gate::T` and `Gate::Tdg` to these Lean constructors and exports the new rule. The T/Tdg identities and their embedded/controlled context theorems are included in the current verified Lean build and axiom audit in [QProof CI](https://github.com/quosep/qproof/actions/runs/47617686212).


## 3.4 Parameterized rotation semantics

QProof formalizes the QCI 1.0 single-qubit rotation matrices for real angle θ (radians):

| Gate | Matrix |
|---|---|
| Rx(θ) | `[[cos(θ/2), -i sin(θ/2)], [-i sin(θ/2), cos(θ/2)]]` |
| Ry(θ) | `[[cos(θ/2), -sin(θ/2)], [sin(θ/2), cos(θ/2)]]` |
| Rz(θ) | `diag(exp(-iθ/2), exp(iθ/2))` |

For each axis, QProof proves both exact inverse orders: `Raxis(-θ) Raxis(θ) = I` and `Raxis(θ) Raxis(-θ) = I`. The rule-specific arbitrary-width and controlled-context theorems lift these local identities through arbitrary prefix/suffix state transformations. The catalog exports `rotation.rx.inverse`, `rotation.ry.inverse`, and `rotation.rz.inverse` v1.

The Lean theorem is stated over a real angle. The QCI Rust consumer bridge requires both parameters to be finite `AngleF64Rad` values, the same axis, target, and identical ordered controls, with the second binary64 value exactly equal to the IEEE-754 negation of the first. It does not use approximate comparisons or tolerances. A finite binary64 value is interpreted as its exact binary-rational real value for this precondition; the Lean theorem does not model floating-point trigonometric evaluation itself. QSim remains an independent numerical validation layer.

The rules cancel only exact opposite-angle pairs. They do not yet combine arbitrary angles, perform symbolic parameter arithmetic, or commute rotations across other gates. The declarations, arbitrary-context proofs, Lean build, and axiom audit passed in [QProof CI](https://github.com/quosep/qproof/actions/runs/47617686212).


## 4. Versioned rewrite rules

The Lean-side catalog is mirrored by the runtime-free Rust crate `quosep-qproof-catalog` in the same repository. The Rust export contains the stable IDs, versions, equivalence kinds, ordered input patterns, replacement symbols, theorem references, and human-readable preconditions. It is the shared consumer-facing source for QOpt and QShrink; consumers MUST NOT maintain independent copies of the rule table. The Rust crate does not link Lean or Mathlib. Its CI checks that exported theorem references name declarations in `QProof/Rules.lean`, while the separate Lean CI job kernel-checks the declarations and runs the axiom audit.

Every exported rewrite rule MUST have:

- a stable RuleId;
- an integer rule version;
- a theorem reference;
- explicit preconditions;
- the equivalence relation it proves (exact or up to global phase).

Changing a theorem's preconditions or equivalence strength requires a new rule version. Renaming a Lean declaration does not change the stable RuleId.

The Rust catalog's human-readable `precondition` field is descriptive metadata, not a proof term or a machine-executable predicate. The actual mathematical conditions are encoded in the referenced Lean theorem statements. Each consumer must independently check the corresponding QCI structural conditions before treating a theorem as applicable; a catalog entry alone does not validate a candidate.

Initial rule identifiers are:

| Rule ID | Version | Contract |
|---|---:|---|
| pauli.x.involution | 1 | \(XX=I\) |
| pauli.y.involution | 1 | \(YY=I\) |
| pauli.z.involution | 1 | \(ZZ=I\) |
| phase.s.adjoint-inverse | 1 | \(SS^\dagger=I\) and \(S^\dagger S=I\) |
| phase.t.adjoint-inverse | 1 | \(TT^\dagger=I\) and \(T^\dagger T=I\) |
| phase.s.square-z | 1 | \(SS=Z\) |
| hadamard.involution | 1 | \(HH=I\) |
| controlled-swap.involution | 1 | Exact operator equality: two identical controlled-SWAP operations cancel under target/control disjointness; the sequence-context theorem currently covers surrounding controlled-SWAP operations only. |

## 5. Explicit non-goals for this baseline

The first implementation does not claim proofs for:

- arbitrary-angle rotations;
- a general tensor-product matrix API, controlled two-qubit gates other than the specifically modeled controlled-SWAP cancellation rule, or arbitrary multi-qubit operator composition;
- measurement, reset, noise, or dynamic classical control;
- equivalence of arbitrary QCI circuits;
- optimizer completeness or optimality;
- correctness of QSim, QCUDA, or hardware implementations.

These require additional semantic definitions and proof obligations. The verified arbitrary-width context theorems cover parameter-free single-qubit gates from I/X/Y/Z/H/S/Sdg/T/Tdg, either uncontrolled or controlled by target-disjoint positive/negative predicates. Controlled-SWAP has a separate exact involution and a context theorem limited to sequences of controlled-SWAP operations. These results do not establish semantics for controlled-CZ, mixed-gate controlled two-qubit contexts, or a general multi-qubit operator algebra.

## 6. Trusted computing base and proof policy

The trusted computing base includes the Lean kernel, the pinned Lean toolchain, and imported Mathlib declarations used by the development. Tactics are proof-term generators; the resulting declarations are checked by the Lean kernel.

The project MUST NOT use sorry, admit, new axioms, or unchecked native evaluation as proof substitutes. CI MUST build all proof modules. `QProof/AxiomAudit.lean` invokes Lean's `#print axioms` for the public v1 theorem set. CI builds this module, making the audit output available in build logs; reviewers MUST inspect changes to that output when dependencies, tactics, or the toolchain change.

A passing build demonstrates that the declarations type-check under the pinned toolchain and dependencies. It does not establish that the chosen mathematical model captures every aspect of physical quantum systems; that correspondence remains an explicit modeling obligation.

## 7. Integration boundary

QProof depends on mathematical definitions and does not depend on QCI's Rust implementation, QSim, QOpt, or QShrink. The mapping from QCI 1.0 gate names to formal definitions is documented. Rust CI conformance fixtures check QCI v1 gate-to-Lean constructor/operator mapping, reject unsupported single-qubit variants, and check operation-array order plus positive/negative control representation. QOpt's controlled-SWAP matcher additionally checks identical ordered controls and target/control disjointness; callers still validate QCI bounds. Exhaustive Rust-to-Lean state-vector correspondence and broader semantic conformance remain future work.

Consumers MUST NOT add a mandatory Lean/Mathlib runtime dependency merely to use reviewed theorem evidence. Rust consumers SHOULD depend on the pinned `quosep-qproof-catalog` crate rather than copying its identifiers, patterns, or theorem metadata. Integration metadata must identify the QCI semantic version, QProof revision/catalog, stable theorem or rule ID, exact preconditions, and equivalence/property being claimed. A consumer may report `Verified` only after checking all theorem preconditions and the required mapping assumptions; unsupported scope is `Unavailable`, and untrusted or stale evidence is `Unverified` or rejected.

QOpt and QShrink consume the existing exact-equivalence rules through the shared Rust catalog. The new controlled-SWAP rule is exported by QProof but has not yet been adopted by their pinned catalog dependencies. Once integrated, QOpt may use it to produce optimization candidates, and QShrink may use it in its opt-in proof-aware reduction family. QShrink MUST still invoke its caller-owned failure oracle: theorem applicability establishes semantic preservation under the formal model, while an oracle `FAIL` independently establishes that the target failure remains reproducible. Ordinary operation/qubit deletion is not semantics-preserving in general and remains oracle-defined. QSim and QCUDA may use QProof semantics as reference contracts, but claims about implementation correctness require separate conformance/refinement evidence and differential testing. QPlanner and QOrchestrator may consume future proofs of stable policy/state-machine invariants without taking ownership of QProof.
