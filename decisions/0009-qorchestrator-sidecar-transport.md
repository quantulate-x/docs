# ADR 0009: QOrchestrator Sidecar Transport

- **Status:** Proposed
- **Date:** 2026-12-05
- **Scope:** Elixir/BEAM ↔ Rust runtime transport

## Context

QOrchestrator's scheduler and worker supervision are implemented in Elixir. The protocol schema and Rust Cap'n Proto bindings exist, and the pinned BEAM prototype demonstrates partial serialization interoperability. The prototype is not suitable as a production dependency: its parser limits and malformed-input behavior are not qualified. A native NIF would also put VM availability at risk.

The Rust protocol crate already implements a bounded four-byte big-endian length-prefixed frame codec. The maximum frame size is 64 MiB. This matches Erlang Port packet-4 framing, but no production Port owner or sidecar request loop exists yet.

Multiplexing requests over one long-lived Port requires a correlation key independent of the job ID. A job can receive concurrent status, cancellation, and result requests; job ID alone cannot unambiguously match every response to its originating call. It must also be possible to fail all in-flight calls deterministically when the sidecar exits.

## Proposed decision

1. Keep Cap'n Proto as the sole control-plane message format. Do not use JSON or Erlang External Term Format as a fallback wire protocol.
2. Run a Rust sidecar as an OS process supervised by an Elixir Port owner. Do not use a NIF for protocol parsing or backend execution.
3. Use one serialized Cap'n Proto message per four-byte big-endian length-prefixed frame. Enforce the 64 MiB maximum before allocating or parsing on both sides.
4. Add a monotonically increasing requestId (UInt64) to JobRequest and echo it in every JobReply. The Port owner maintains requestId-to-caller/timer state. Job IDs continue to identify durable jobs and are not transport correlation IDs.
5. Permit only one Port writer at a time. The owner serializes writes and tracks pending calls. The sidecar must emit exactly one reply for each accepted request, or terminate the connection if it cannot preserve framing.
6. Apply per-request deadlines. On timeout, remove the pending entry and return a typed timeout error. A late reply is ignored and counted as a protocol diagnostic; it must never be delivered to a different caller.
7. On Port exit, fail every outstanding request with a transport-down error, clear volatile correlation state, and let supervision restart the sidecar. Do not silently replay submissions: the caller must query the durable job by job ID before deciding whether to resubmit.
8. Keep the sidecar stateless with respect to job lifecycle initially. The Elixir Store/Scheduler remain authoritative for local job state; the Rust process translates protocol messages and invokes a separately defined executor adapter.
9. Do not claim multi-node HA from a supervised local Port. Distributed ownership, leases/fencing, duplicate suppression, and shared durable storage remain a separate milestone.

## Required implementation gates

- Schema evolution and fixtures prove requestId round trips in every request/reply union arm.
- Rust sidecar rejects empty, truncated, oversized, malformed, and unsupported-version frames without unbounded allocation.
- Port owner tests cover concurrent callers, out-of-order replies, timeout, late reply, sidecar crash, restart, and pending-call failure.
- The sidecar never writes logs or diagnostics to stdout; stdout is exclusively framed protocol data. Diagnostics go to stderr.
- A restart never causes automatic replay of a non-idempotent operation.
- The implementation passes supported OTP-version CI and a sustained concurrent request test before it is used by the production scheduler.

## Implementation status (2026-12-05)

The initial transport-owner mechanics have been implemented in `quantulate-x/qorchestrator`:

- `QOrchestrator.Transport.Port` owns one OS Port, uses packet-4 framing with a 64 MiB inbound cap, serializes writes, correlates requests by requestId, enforces per-request deadlines, discards late/unknown replies, and fails pending callers when the sidecar exits.
- `QOrchestrator.Transport.Supervisor` restarts the Port owner independently.
- The Port owner accepts a codec module through an explicit behaviour. Tests use a test-only echo codec and process to cover concurrent callers, deadlines, and owner restart.
- CI verifies Rust/BEAM requestId fixtures and the transport-owner mechanics independently.

This is not yet a production Cap'n Proto transport. The pinned `ecapnp` implementation remains a CI-only interoperability probe; its parser limits and malformed-input behavior are not qualified. No production codec or Rust sidecar executable/request loop is included. The proposed decision and its production gates remain in force.

## Consequences

- The VM remains isolated from Rust process crashes and native parser faults.
- Request correlation is explicit and independent of durable job identity.
- A local sidecar restart loses only in-flight transport calls; durable job recovery remains the scheduler's responsibility.
- The additional requestId field is a schema change and must be reflected in Rust/BEAM conformance fixtures before transport implementation.
- This ADR does not authorize a production BEAM Cap'n Proto parser. A production binding strategy must first pass ADR 0008's evaluation gate, or the Rust sidecar must own all Cap'n Proto encoding/decoding with a separately specified BEAM-safe envelope. That envelope must not silently replace the canonical Cap'n Proto contract.

## References

- [ADR 0008: BEAM Cap'n Proto Binding Evaluation](0008-beam-capnp-binding-evaluation.md)
- [QOrchestrator job schema](https://github.com/quantulate-x/qorchestrator/blob/main/schemas/job.capnp)
- [QOrchestrator specification](../specifications/qorchestrator.md)
