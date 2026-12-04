# ADR 0001: Serialization and Distributed Execution

- **Status:** Accepted
- **Date:** 2026-12-04
- **Scope:** Platform-wide data exchange and future distributed execution

## Context

Quantulate-X has a Rust QCI implementation for the canonical circuit IR. The platform needs a stable language-neutral interchange contract and a future path from single-machine execution to multi-machine execution. A JSON compatibility layer is not required and is intentionally excluded from QCI.

The QCI semantic model must remain independent of any particular serialization format or network transport. A transport choice must not change circuit meaning, ordering, validation, or execution results.

## Decision

### 1. Rust-to-Rust exchange: rkyv

rkyv is the required archive format for structured data exchanged across Rust process boundaries, including compatible Rust remote workers. It is not a mechanism for ordinary function calls or component communication inside one process.

The archive profile must be explicit and versioned. It must pin format-affecting settings such as endianness, alignment, pointer-width assumptions, and rkyv format compatibility. Long-lived contracts should use fixed-width semantic fields rather than platform-sized integers.

An archived buffer's owner, mutability, alignment, length, and lifetime must be explicit. References into an archive must not outlive or move independently of their backing buffer. Untrusted or remotely received archives must be validated before safe access; unchecked access is not permitted for untrusted data. rkyv archives are not assumed to be portable across arbitrary architectures or incompatible library/profile versions. Endpoints that cannot negotiate a compatible archive profile must use the Cap'n Proto representation.

### 2. Cross-language exchange: Cap'n Proto

Cap'n Proto is the required language-neutral interchange format whenever a producer or consumer is implemented in a language other than Rust.

The QCI semantic schema remains authoritative; Cap'n Proto schemas encode that contract rather than redefining it. Schema evolution must be deliberate and covered by cross-language conformance tests. Field ordinals must not be reused, and readers must reject unsupported required semantics instead of silently dropping them.

Cap'n Proto does not imply zero-copy access across every language runtime or ownership boundary. Each binding must define buffer ownership, lifetime, alignment, validation, and conversion behavior.

### 3. No QCI JSON compatibility layer

QCI does not expose a Serde/JSON adapter, JSON fixtures, or JSON import/export API. This is an intentional scope decision: QCI remains a typed IR, and human-readable diagnostics are external tooling concerns. Components must use direct typed values within a process, rkyv for compatible Rust process boundaries, and Cap'n Proto for cross-language interchange.

### 4. Future distributed execution: RDMA

The platform will retain single-machine, in-process execution as its initial baseline and is intended to support future jobs across multiple networked machines through remote workers and orchestration.

RDMA is the selected primary data-plane transport for high-throughput inter-node movement of large circuit, state, and result buffers. RDMA is a transport, not a serialization format:
- Rust-to-Rust payloads use a negotiated rkyv archive profile.
- Cross-language payloads use Cap'n Proto.
- Compact job-control and coordination messages may use a separate control channel.

A TCP/IP transport should remain available as a portability and development fallback when RDMA hardware or fabric support is unavailable. Both transports must preserve identical logical job, error, and result semantics.

The distributed protocol must define capability negotiation, memory registration and ownership, completion handling, backpressure, cancellation, failure recovery, and resource limits. Remote memory must never be treated as an unrestricted extension of local process memory.

RDMA and multi-machine execution are planned architectural targets. This ADR does not claim that either has been implemented or benchmarked.

## Consequences

- QCI semantics stay stable while multiple encodings are introduced behind adapters.
- In-process Rust components exchange typed values and references directly, with no serialization step.
- Rust process boundaries can use validated, versioned rkyv archives for Rust process-boundary exchange.
- Cross-language implementations have one explicit schema-based interchange contract.
- Archive compatibility, validation, and buffer lifetime become correctness and security requirements.
- Distributed execution requires network, memory-registration, failure, and resource-lifetime engineering; it is not merely a remote function call.
- TCP/IP fallback preserves development portability without changing the selected RDMA primary data plane.

## Follow-up work

1. Define and pin the first rkyv archive profile for QCI types.
2. Add validated rkyv encode/access tests and compatibility fixtures.
3. Define the Cap'n Proto schema corresponding to QCI schema 1.0 and add cross-language conformance fixtures.
4. Benchmark rkyv on representative circuit sizes; Cap'n Proto benchmarks follow when its schema and bindings exist.
5. Design the distributed job protocol and prototype RDMA only after local execution and payload contracts are stable.
6. Test the TCP/IP fallback against the same distributed conformance suite.

## Related documents

- [Platform direction](../vision/platform-direction.md)
- [Architecture overview](../architecture/overview.md)
- [QCI specification](../specifications/qci.md)
- [Roadmap](../roadmap/roadmap.md)
