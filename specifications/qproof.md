# QProof — Formal Quantum Gate Semantics and Rewrite Proofs

> **Document status:** Initial single-qubit formalization source and rule metadata are present. The first genuine build passed in [run 47459520974](https://github.com/quantulate-x/qproof/actions/runs/47459520974): Lake compiled 6,378 jobs, including the semantics, rule catalog, and axiom audit modules. The audit output for the reviewed theorem set contains only `propext`, `Classical.choice`, and `Quot.sound`. A stricter CI run with explicit sorry/axiom policy and both S/Sdg inverse directions is pending in [run 47460087510](https://github.com/quantulate-x/qproof/actions/runs/47460087510).  
> **Semantic baseline:** QCI 1.0 gate matrix convention  
> **Toolchain:** Lean 4.36.0  
> **Math library:** Mathlib4 commit fc4f59e577feb1a4956671bc04ac18aaaf8cd842  
> **Implementation:** [quantulate-x/qproof](https://github.com/quantulate-x/qproof)

## 1. Responsibility

QProof owns machine-checked mathematical semantics and proofs for selected quantum-gate identities and rewrite rules. It does not execute circuits, optimize circuits, parse QCI archives, or choose simulation backends.

QProof is a proof artifact repository. QOpt may consume its stable rule identifiers and theorem references, but QOpt must not treat an unverified rewrite as proven.

## 2. Initial semantic domain

The first implementation formalizes exact single-qubit operators as 2×2 matrices over the complex numbers. Matrix multiplication is the operator-composition operation.

The initial gate matrices MUST match the QCI 1.0 convention:

| Gate | Matrix |
|---|---|
| I | \(\begin{bmatrix}1&0\\0&1\end{bmatrix}\) |
| X | \(\begin{bmatrix}0&1\\1&0\end{bmatrix}\) |
| Y | \(\begin{bmatrix}0&-i\\i&0\end{bmatrix}\) |
| Z | \(\begin{bmatrix}1&0\\0&-1\end{bmatrix}\) |
| H | \(\frac{1}{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}\) |
| S | \(\begin{bmatrix}1&0\\0&i\end{bmatrix}\) |
| Sdg | \(\begin{bmatrix}1&0\\0&-i\end{bmatrix}\) |

The initial proof set is deliberately small:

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


## 3.1 Single-qubit operator-context preservation

The implementation additionally defines `SingleQubitContextEq`: two 2×2 operators remain equal when the same arbitrary 2×2 prefix and suffix operators are composed around them. Exact operator equality implies this relation, and the generic implication is kernel-checked.

This is deliberately only an algebraic single-qubit matrix-context theorem. It does **not** embed a 2×2 gate into an n-qubit Hilbert space, model QCI target ordering or controls, or prove whole-circuit equivalence. QOpt MUST continue to report circuit-context proof status as unavailable until those multi-qubit lifting obligations are formalized.

## 4. Versioned rewrite rules

Every exported rewrite rule MUST have:

- a stable RuleId;
- an integer rule version;
- a theorem reference;
- explicit preconditions;
- the equivalence relation it proves (exact or up to global phase).

Changing a theorem's preconditions or equivalence strength requires a new rule version. Renaming a Lean declaration does not change the stable RuleId.

Initial rule identifiers are:

| Rule ID | Version | Contract |
|---|---:|---|
| pauli.x.involution | 1 | \(XX=I\) |
| pauli.y.involution | 1 | \(YY=I\) |
| pauli.z.involution | 1 | \(ZZ=I\) |
| phase.s.adjoint-inverse | 1 | \(SS^\dagger=I\) and \(S^\dagger S=I\) |
| phase.s.square-z | 1 | \(SS=Z\) |
| hadamard.involution | 1 | \(HH=I\) |

## 5. Explicit non-goals for this baseline

The first implementation does not claim proofs for:

- T/Tdg or arbitrary-angle rotations;
- multi-qubit gates, controlled operations, or tensor-product circuit composition;
- measurement, reset, noise, or dynamic classical control;
- equivalence of arbitrary QCI circuits;
- optimizer completeness or optimality;
- correctness of QSim, QCUDA, or hardware implementations.

These require additional semantic definitions and proof obligations. The existence of a theorem for a single-qubit gate does not establish a theorem for every circuit context.

## 6. Trusted computing base and proof policy

The trusted computing base includes the Lean kernel, the pinned Lean toolchain, and imported Mathlib declarations used by the development. Tactics are proof-term generators; the resulting declarations are checked by the Lean kernel.

The project MUST NOT use sorry, admit, new axioms, or unchecked native evaluation as proof substitutes. CI MUST build all proof modules. `QProof/AxiomAudit.lean` invokes Lean's `#print axioms` for the public v1 theorem set. CI builds this module, making the audit output available in build logs; reviewers MUST inspect changes to that output when dependencies, tactics, or the toolchain change.

A passing build demonstrates that the declarations type-check under the pinned toolchain and dependencies. It does not establish that the chosen mathematical model captures every aspect of physical quantum systems; that correspondence remains an explicit modeling obligation.

## 7. Integration boundary

QProof depends on mathematical definitions and does not depend on QCI's Rust implementation or QSim. The mapping from QCI 1.0 gate names to formal definitions is documented. Automated cross-repository conformance checks against the Rust QCI crate remain future work.

QOpt may refer to QProof's rule identifiers and theorem references. It MUST preserve each rule's preconditions and equivalence relation and MUST NOT label an unproved candidate as formally verified.
