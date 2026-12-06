# QReport — LaTeX Report Generation

> **Status:** LaTeX, JSON v1, standalone HTML, normalized CSV, structural circuit analysis, selected-optimization reports, proof audits, simulation summaries, and reproducibility metadata are implemented. Formatting, Clippy with warnings denied, and all tests pass in [QReport CI run 47605815915](https://github.com/quosep/qreport/actions/runs/47605815915).

## 1. Responsibility

QReport assembles structured result and diagnostic information into reproducible LaTeX source. It owns report structure and typesetting, not circuit execution, optimization, proof checking, or job scheduling.

The initial implementation is a standalone Rust crate. It emits a complete .tex article and does not invoke a TeX engine.

## 2. Initial document model

The public model supports:

- report title, authors, date, and abstract;
- titled sections;
- escaped paragraphs and bullet lists;
- rectangular tables;
- trusted display-math fragments;
- quantikz circuit diagrams represented as a wire-by-column grid, including positive and negative (open) controls.

Ordinary text is escaped for LaTeX. TrustedLatex is an explicit escape hatch for caller-authored math/source. It must only contain trusted input because TeX compilation can execute commands depending on the engine and configuration.

Circuit grids are validated for a non-empty wire set and a consistent number of cells in each column. A circuit block cannot be rendered when quantikz is disabled.

## 3. Package configuration

LatexPackages::default() enables:

- quantikz = true;
- notation = Physics.

NotationPackage is an enum with None, Braket, and Physics. This intentionally makes braket and physics mutually exclusive: they provide overlapping Dirac-notation commands (including the braket command) and should not be loaded together by default.

Users may disable quantikz when no circuit diagrams are included, select braket instead of physics, or disable the notation package.

The generated preamble also includes the baseline packages fontenc, inputenc, geometry, amsmath, amssymb, booktabs, and hyperref.

## 4. Compilation boundary

QReport returns LaTeX source. The caller selects and invokes the TeX toolchain, for example:

~~~sh
latexmk -pdf -interaction=nonstopmode -halt-on-error report.tex
~~~

QReport does not enable shell escape, execute external commands, install TeX packages, or claim that a generated document compiles against every TeX distribution. The selected distribution must provide the requested packages.

## 5. Circuit analysis and optimization reports

With the opt-in `platform-adapters` feature, QReport exposes `analyze_circuit` and `circuit_report` for read-only analysis of validated QCI circuits. The structural metrics include qubit/classical-bit counts, operation and gate counts, two-qubit gate count, measurement/reset/barrier counts, per-gate distribution, per-qubit operation distribution, circuit depth, and one deterministic critical path.

Circuit depth uses an ASAP dependency schedule. Every gate, measurement, and reset follows the prior operations on all quantum operands it touches, including controls. A barrier synchronizes its selected wires to their maximum current depth without adding a gate layer. The reported critical path is one deterministic longest dependency path, not a claim of unique criticality.

QReport also exposes `optimization_application_report` for QOpt's `SelectedOptimizationResult`. It records the selected rewrite rule IDs and candidate fingerprints, source operation indices, replacement operation counts, before/after structural deltas, and output-operation provenance. It consumes the result; it does not select candidates, apply rewrites, or re-run QProof. Proposal reports and applied-optimization reports remain distinct.

These additions remain in-process typed Rust APIs. They do not yet define a stable serialized interchange schema.

## 6. Output formats and reproducibility metadata

The structured report model supports four output paths:

- LaTeX source via `render`, including quantikz circuit diagrams;
- JSON via `render_json`, wrapped in the explicit `quosep.qreport` schema identifier and schema version 1;
- standalone HTML via `render_html`, with escaped text, no scripts or remote assets, and trusted LaTeX displayed as source;
- normalized long-form CSV via `render_csv`, with one record per value so heterogeneous report tables remain rectangular.

JSON is currently an output format, not a deserialization contract. In particular, serialized `TrustedLatex` is source text and must not be treated as safe input to a TeX compiler. HTML output escapes it and does not execute it.

`ReportProvenance` is optional caller-supplied metadata for Quosep/QReport versions, source revision, component revisions, platform, architecture, compiler, input fingerprint, random seed, and execution configuration. Typed adapters populate pinned component revisions and seeds available at their call sites. They do not guess host platform/compiler information or synthesize an input fingerprint when those values were not provided.

## 7. Integration boundaries and future work

The default QReport build remains independent of QCI and QSim. The opt-in `platform-adapters` feature adds typed in-process adapters for QCI, QSim, QPlanner, QOpt, and QShrink. It exposes `execution_report`, `optimization_report`, `proof_report`, and `shrink_report`; the adapters preserve backend identity, planner selection reason, execution mode, QProof rule/theorem metadata, QShrink completion status, oracle trace, and caller-provided oracle description where available.

The execution adapter summarizes state-vector dimension and norm, trajectory measurement/register data, stabilizer diagnostics, and per-outcome shot counts instead of embedding a potentially very large Debug dump of the complete simulator state.

These adapters consume pinned Rust component APIs directly. They are not yet a versioned serialized artifact schema, and they do not establish a stable cross-language or cross-version interchange contract.

Future work includes:

- richer circuit analysis, including dependency-aware scheduling and structural comparison (initial circuit metrics and selected-rewrite provenance are now available);
- versioned artifact schemas and adapters for Benchmarks, QCUDA diagnostics, and QOrchestrator jobs;
- richer quantikz generation from canonical QCI operations;
- optional PDF compilation integration with explicit toolchain configuration;
- report fixtures and golden-output tests;
- templates for simulation, optimization, proof, shrinking, and benchmark reports.

No report adapter may imply that a theorem proves a backend implementation correct or that a simulation result is exact when the selected execution mode is approximate.
