# ADR 0008: BEAM Cap'n Proto Binding Evaluation

- **Status:** Accepted
- **Date:** 2026-12-05
- **Scope:** QOrchestrator Elixir/BEAM ↔ Rust interoperability

## Context

ADR 0001 requires Cap'n Proto for cross-language data exchange. QOrchestrator has a versioned job schema and generated Rust bindings. An isolated CI prototype now generates BEAM modules from the QCI and job schemas using a pinned ecapnp revision. It verifies bidirectional `queryResult` and StateVector-result fixtures; BEAM-to-Rust decoding of all request union arms and all reply union arms; and BEAM-to-Rust decoding of every `ResultPayload` variant. This is a narrow proof of basic serialization interoperability, not a full BEAM binding qualification or runtime transport.

The official Cap'n Proto language list identifies Erlang as a third-party implementation, not an official Elixir implementation. The listed Erlang project, `kaos/ecapnp`, describes itself as work in progress. Its README says the API is subject to change, some serialization corner cases are untested, and its stated future work includes refactoring and efficiency improvements. The repository's latest commit is from 2016-09-05. This is insufficient evidence to add it as a production dependency without a compatibility and maintenance audit.

A BEAM Port can supervise and communicate with an external executable, but a Port is only a process communication mechanism. It does not generate or encode Cap'n Proto messages. A Rust sidecar alone therefore does not solve the BEAM binding requirement.

## Decision

1. **Do not add `ecapnp` as a production dependency at this stage.** Its current maintenance and compatibility evidence does not meet the project's reliability requirements.
2. **Do not place Cap'n Proto native serialization inside a NIF in the QOrchestrator scheduler VM by default.** A native-code failure must not take down the orchestration runtime.
3. **Keep Cap'n Proto as the only public Elixir↔Rust interchange format.** JSON, Erlang External Term Format, and ad-hoc field encodings are not substitutes for the platform wire contract.
4. **Treat a supervised OS process/Port as a candidate isolation boundary, not as the serialization solution.** Any Port-based design must still use generated or otherwise verified Cap'n Proto bindings on the BEAM side and must define framing, request correlation, timeouts, restart behavior, and outstanding-request failure semantics.
5. **Use a four-byte big-endian length prefix for the future Port stream, with one standard Cap'n Proto serialized message per frame.** This matches Erlang Port `{packet, 4}` framing. The Rust protocol crate now provides a bounded 64 MiB frame codec with clean-EOF, truncation, empty-frame, and oversized-frame tests. These tests pass in [QOrchestrator CI run #95](https://github.com/quantulate-x/qorchestrator/actions/runs/47501411913), which also verifies that a real Cap'n Proto `JobRequest` survives the framed transport round trip. This specifies framing only; it does not imply that the Port process or BEAM binding has been implemented.
6. **Do not claim cross-language execution until the binding and transport pass conformance tests** against the canonical QCI schema and `qorchestrator/schemas/job.capnp`.

## Evaluation gate

A BEAM binding candidate must demonstrate all of the following on the supported Elixir/OTP versions:

- schema compilation with the pinned QCI import and the QOrchestrator job schema;
- correct handling of unions, nested structs, lists, Text, Data, UInt64, Bool, and Float64;
- round-trip coverage for every `ResultPayload` variant and every request/reply union arm;
- interoperability fixtures produced by the Rust implementation and consumed by the BEAM implementation, and vice versa;
- rejection of malformed/truncated messages and unsupported protocol versions;
- bounded allocation behavior for large list and Data fields;
- reproducible CI with no unpinned compiler or runtime dependency.

The CI smoke test passes on Elixir 1.17.3 / OTP 27.2: both schemas compile to BEAM modules; Rust-produced `queryResult` data is decoded by Elixir; Elixir-produced `queryResult` data is decoded by Rust; BEAM-produced `submit`, `cancel`, and `queryStatus` requests are decoded by Rust; BEAM-produced `accepted`, `status`, `rejected`, and `resultUnavailable` replies are decoded by Rust; Rust-produced StateVector results are decoded by Elixir; and Elixir-produced StateVector, trajectory, stabilizer, shotResults, shotCounts, and external result payloads are decoded by Rust. The external fixture verifies the 32-byte SHA-256 field. The BEAM probe also verifies that truncated segment-table/body inputs remain incomplete in the pinned parser. See [QOrchestrator CI run #127](https://github.com/quantulate-x/qorchestrator/actions/runs/47504446104). This does not pass the full evaluation gate above. `ecapnp` remains isolated to the CI prototype and is not a production dependency. Rust now has a passing test proving that the Cap'n Proto reader's configured traversal budget is enforced during message parsing. The remaining gate includes reverse Rust-to-BEAM coverage for all non-StateVector result payloads, explicit malformed-message rejection semantics, bounded traversal/allocation behavior on the BEAM side, unsupported-version handling, and compatibility testing across supported OTP versions. The pinned parser's incomplete-input behavior is not evidence of bounded parsing; the Rust-side test also does not establish a protocol-specific production budget policy. Only after that gate passes should the project choose between a maintained BEAM implementation, a narrowly maintained fork, or a generated project-owned binding. The transport mechanism can then be selected independently.

## Consequences

- The existing Rust protocol crate remains useful and independently testable. The isolated BEAM prototype proves one bidirectional request fixture against the pinned schemas without adding an application dependency.
- The QOrchestrator scheduler remains language-neutral at its executor seam, but it is not yet connected to QSim.
- No unsafe assumption is made that a Port automatically supplies Cap'n Proto support.
- The integration milestone is intentionally gated on complete cross-language compatibility rather than a superficial process launch. The current CI probe is an early smoke test, not the milestone exit criterion.

## References

- [Cap'n Proto: Other Languages](https://capnproto.org/otherlang) — implementations are maintained by their respective authors and are not reviewed by the reference implementation author.
- [kaos/ecapnp](https://github.com/kaos/ecapnp) — Erlang implementation and its stated work-in-progress status.
- [QOrchestrator job schema](https://github.com/quantulate-x/qorchestrator/blob/main/schemas/job.capnp)
- [ADR 0001: Serialization and Distributed Execution](0001-serialization-and-distributed-execution.md)
