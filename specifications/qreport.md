# QReport — LaTeX Report Generation

> **Status:** Initial Rust library implementation; formatting, Clippy with warnings denied, and tests pass in [QReport CI run 47483756883](https://github.com/quantulate-x/qreport/actions/runs/47483756883). Integration with QSim/QShrink/QPlanner result artifacts remains future work.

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
- quantikz circuit diagrams represented as a wire-by-column grid.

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

## 5. Integration boundaries and future work

The initial API is independent of QCI and QSim. This avoids introducing unnecessary runtime dependencies while the report schema is being established.

Future adapters may consume versioned QSim execution outputs, QPlanner plans, QShrink traces, QProof evidence, benchmark records, and QOrchestrator job metadata. Such adapters must preserve source revisions, backend identity, execution mode, precision, resource observations, proof status, and diagnostic provenance where available.

Future work includes:

- stable report schema/versioning and artifact provenance;
- adapters for QSim, QPlanner, QOpt, QProof, QShrink, Benchmarks, and QOrchestrator;
- richer quantikz generation from canonical QCI operations;
- optional PDF compilation integration with explicit toolchain configuration;
- report fixtures and golden-output tests;
- templates for simulation, optimization, proof, shrinking, and benchmark reports.

No report adapter may imply that a theorem proves a backend implementation correct or that a simulation result is exact when the selected execution mode is approximate.
