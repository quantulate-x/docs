# QProof — Formal Quantum Gate Semantics and Rewrite Proofs

> **Document status:** Initial single-qubit formalization, QCI 1.0 single-qubit context proofs, and the arbitrary-width statevector embedding foundation are verified. [Lean CI run 47476066137](https://github.com/quantulate-x/qproof/actions/runs/47476066137) compiled 6,378 Lake jobs and passed the explicit axiom-audit policy. The audit inspected 280 declarations under the `QProof` module prefix and allowed only `propext`, `Classical.choice`, and `Quot.sound`.  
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


## 3.1 Single-qubit operator and QCI circuit-context preservation

QProof defines `SingleQubitContextEq`: two 2×2 operators remain equal when the same arbitrary 2×2 prefix and suffix operators are composed around them.

The next layer defines the implemented QCI single-qubit gate subset `I, X, Y, Z, H, S, Sdg`, maps each gate to its normative QCI 1.0 matrix, and composes a gate list in QCI array execution order. The generic pair-rewrite theorem proves that an exact local product replacement preserves every prefix/suffix sequence in this one-qubit gate language. Rule-specific context theorems are provided for all v1 rewrites, including both S/Sdg orders.

The implementation and rule-specific context theorems passed Lean compilation and the axiom audit in [run 47461773458](https://github.com/quantulate-x/qproof/actions/runs/47461773458). QOpt pins the corresponding source revision `a61456532779a15c22ccc9b281ab2d238d9ed663`.

This remains the only **rule-specific** QCI circuit-context result currently available to QOpt. The arbitrary-width foundation now defines computational-basis states as `Fin n → Bool`, embeds a local 2×2 operator at any `Fin n` position, and proves exact-matrix congruence and the embedded identity action. It also proves concatenated sequence execution and a generic theorem lifting an already state-preserving adjacent-pair action through arbitrary preceding/following embedded sequences. These declarations passed Lean build and axiom audit in [run 47476066137](https://github.com/quantulate-x/qproof/actions/runs/47476066137). The generic context theorem is conditional: the local pair-preservation premise is not yet discharged by a proved embedded-operator composition law. Therefore QOpt MUST continue reporting circuit-context proof as unavailable for circuits outside the currently verified one-qubit subset.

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
