# ADR 0006: Arbitrary-Width Single-Qubit Circuit-Context Proofs

- **Status:** Accepted
- **Date:** 2026-12-05
- **Scope:** QProof, QOpt, QCI 1.0 rewrite correctness

## Context

ADR 0004 established exact single-qubit matrix identities and deliberately made no multi-qubit circuit-context claims. QOpt initially remained restricted to one-qubit circuits because local 2×2 identities alone do not establish that a rewrite is valid in an arbitrary register.

QProof has now formalized an arbitrary-width computational-basis state space and the embedding of a 2×2 operator at a selected register position. This makes it possible to lift the existing exact v1 identities into circuits containing multiple qubits, provided every operation remains an uncontrolled single-qubit gate from the formally modeled subset.

## Decision

1. Represent an n-qubit computational basis as `Fin n → Bool`, and a pure state as a complex amplitude function over that basis.
2. Define local 2×2 operator application at any `Fin n` position by summing over the selected qubit's two possible input values while preserving every other basis bit.
3. Prove exact-matrix congruence, embedded identity action, embedded-operator composition, and source-order sequence composition.
4. Prove all six QProof v1 rewrites in arbitrary-width contexts. The prefix and suffix sequences may contain embedded single-qubit gates at any register positions. The S/Sdg inverse rule covers both operation orders.
5. QOpt may report circuit-context proof as `Verified` only when the entire validated QCI circuit has a positive qubit count, zero classical bits, no feature declarations, and consists solely of uncontrolled, parameter-free, one-target I/X/Y/Z/H/S/Sdg gates.
6. QOpt remains proposal-only. This decision does not authorize applying candidates or mutating input circuits.

## Explicit boundaries

The verified context does not include:
- multi-qubit gate operators such as CZ or SWAP;
- controlled gates, including negative controls;
- parameterized gates or T/Tdg/rotations;
- measurement, reset, barriers, noise, or dynamic classical control;
- arbitrary QCI circuit equivalence.

A circuit with multiple qubits is supported only when its operations all belong to the single-qubit subset above. The proof does not establish a general tensor-product matrix API or multi-qubit gate semantics.

## Verification

- QProof source revision: `4ba76c541d496013ee300d9bf8eec05db351dbc7`
- Lean CI: [run 47476612215](https://github.com/quantulate-x/qproof/actions/runs/47476612215)
- Lean build: 6,378 Lake jobs
- Axiom audit: 289 declarations under `QProof`
- Allowed axiom dependencies: `propext`, `Classical.choice`, `Quot.sound`
- QOpt integration CI: [run 47476975039](https://github.com/quantulate-x/qopt/actions/runs/47476975039), format, Clippy with warnings denied, and all 7 tests passing

## Consequences

- QOpt's proof-verified context scope expands from one-qubit circuits to arbitrary-width circuits composed solely of the supported single-qubit gate subset.
- Controlled and multi-qubit operations remain explicitly unavailable rather than inferred from the single-qubit proofs.
- Local proof status and circuit-context proof status remain separate.
- Candidate generation remains deterministic and proposal-only; materialization, provenance mapping, and cost prediction remain separate future decisions.

## Related documents

- QProof specification: ../specifications/qproof.md
- QOpt specification: ../specifications/qopt.md
- QCI 1.0 specification: ../specifications/qci.md
- Platform roadmap: ../roadmap/roadmap.md
