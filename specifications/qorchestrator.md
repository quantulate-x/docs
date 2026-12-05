# QOrchestrator — Job Orchestration Specification

> **Status:** v0.1 single-node implementation baseline. Rust bindings are implemented; an isolated BEAM binding prototype passes `queryResult` interoperability in both directions, BEAM-to-Rust `submit`, `cancel`, and `queryStatus` decoding; BEAM-to-Rust `accepted`, `status`, `rejected`, and `resultUnavailable` decoding; StateVector-result interoperability in both directions, and BEAM-to-Rust decoding for trajectory, stabilizer, shotResults, shotCounts, and external result payloads. The pinned BEAM parser probe also checks incomplete segment-table/body behavior; bounded traversal/allocation and complete malformed-message rejection remain unqualified. Production transport and multi-node coordination remain unimplemented.

## 1. Purpose and boundaries

QOrchestrator owns the lifecycle and coordination of independent quantum execution jobs.

- QCI owns circuit meaning and validation.
- QPlanner owns backend selection and plan explanations.
- QSim owns backend execution and result semantics.
- Parallel owns bounded in-process Rust execution of independent jobs.
- QOrchestrator owns job admission, lifecycle, scheduling, retry policy, cancellation requests, worker supervision, and orchestration-level resource limits.
- q9x remains the user-facing CLI composition layer.

QOrchestrator MUST NOT reimplement circuit semantics, select backends independently, or replace Parallel's local CPU batch executor. It may invoke these components through a versioned adapter boundary.

## 2. Job record

The v0.1 job record contains:

- stable caller-supplied non-empty job ID;
- opaque payload term;
- lifecycle status;
- current attempt and maximum attempts;
- insertion and update timestamps;
- optional result or last error.

The v0.1 DETS store persists local Erlang terms. It is not a cross-language format, and it must not be treated as one. Payload/result terms should remain bounded in size; large circuit and state buffers belong in a separately managed artifact/data plane.

The same job ID MUST NOT be admitted twice in one store. A future distributed implementation must preserve this uniqueness property across nodes using a shared durable coordinator, not merely a local GenServer check.

## 3. Lifecycle

The v0.1 states are:

- `queued`: admitted and waiting for a scheduler slot;
- `running`: dispatched to an executor task;
- `retry_wait`: failed attempt persisted and waiting for retry;
- `completed`: executor returned `{:ok, result}`;
- `failed`: attempts exhausted;
- `cancelled`: cancellation accepted by the local scheduler.

Terminal states are completed, failed, and cancelled. A terminal job cannot be cancelled again.

A scheduler restart recovers persisted queued jobs and converts interrupted running/retry-wait jobs back to queued. The attempt counter is retained. The current implementation does not persist retry timer deadlines; a retry-wait job recovered after restart becomes immediately eligible.

## 4. Scheduling and supervision

The scheduler MUST enforce a positive configured maximum number of active tasks and a positive maximum pending-queue length. It MUST NOT dispatch another task while the active count is at the limit. When the pending queue is full, new submissions MUST be rejected with a stable `:queue_full` error rather than growing memory without bound.

The runtime supervisor uses a one-for-all relationship between the Task.Supervisor and Scheduler. A scheduler failure therefore restarts the task supervisor as well, terminating in-flight local tasks before the scheduler reconstructs jobs from the store.

This is a single-node recovery mechanism. It is not distributed consensus, leader election, or protection against host/storage loss.

## 5. Executor contract

An executor adapter implements:

```elixir
@callback run(job_id :: String.t(), payload :: term(), attempt :: pos_integer()) ::
            {:ok, term()} | {:error, term()}
```

An adapter is called concurrently up to the configured scheduler limit. It must be safe for concurrent use. The callback receives the stable job ID, payload, and attempt number; it should use the job ID as a downstream idempotency key where supported.

The default executor is deliberately unconfigured. No QPlanner/QSim integration is claimed until a language-neutral payload and process boundary exist.

## 6. Retry and delivery semantics

The scheduler retries returned errors and abnormal worker exits up to `max_attempts`, using exponential delay based on `retry_base_ms`.

Execution is **at least once in the presence of retry/recovery**, not exactly once. A downstream side effect may complete before the worker or scheduler fails to persist the result. Executor adapters MUST therefore be idempotent or explicitly document duplicate-effect behavior.

## 7. Cancellation

Cancellation removes queued work or terminates the local task process and persists a cancelled state. It cannot undo a side effect already accepted by QSim, a remote worker, or another external service. A future distributed contract must define cancellation acknowledgement, in-flight completion arbitration, and terminal-state consistency.

## 8. Persistence and durability limits

DETS is used as a local durable term store with synchronized writes. It is single-node and single-writer for this application. It does not replicate, provide cross-node transactions, or guarantee survival of host/storage loss. Multiple QOrchestrator instances MUST NOT open the same DETS file.

Before multi-node execution, the platform must define shared durable job ownership, leases/fencing tokens, duplicate suppression, node membership/failure detection, and recovery semantics. These concerns must not be approximated by local process supervision.

## 9. Cross-language and distributed evolution

The accepted platform serialization ADR remains authoritative. ADR 0008 records the BEAM binding evaluation: the current third-party Erlang implementation is not accepted as a production dependency without an OTP/schema compatibility audit, and a Port alone does not provide Cap'n Proto encoding or decoding:

- Cap'n Proto is required for Elixir/Rust interchange.
- rkyv remains the Rust-to-Rust process-boundary archive format under a negotiated profile.
- JSON is not introduced as a QCI compatibility format.
- RDMA is a future data plane, not the job-control protocol.

The versioned Cap'n Proto job request/reply schema exists at `quantulate-x/qorchestrator/schemas/job.capnp`; it imports the canonical QCI 1.0 schema pinned by `schemas/qci.commit`. The `rust/` crate generates and compiles Rust bindings from both schemas in CI, and CI verifies the vendored QCI schema against the pinned upstream revision. The protocol includes `queryResult` and semantic result variants matching QSim: state vector, trajectory, stabilizer result, ordered detailed shots, and aggregated counts. Complex amplitudes use real/imaginary Float64 pairs; shot counts and operation indices use UInt64. A large-result descriptor carries an opaque artifact ID, byte length, SHA-256 digest, and codec ID, but protocol v1 defines neither a codec nor an artifact storage/transfer provider. Rust-side round-trip tests cover `queryResult` requests and every result payload variant. An isolated CI probe also generates BEAM modules for the QCI and job schemas using the pinned `kaos/ecapnp` revision. It runs bidirectional Rust↔BEAM `queryResult` fixtures and verifies BEAM-produced `JobRequest.submit` decoding in Rust, including the nested QCI circuit, execution mode, seed, and automatic backend selection. It additionally decodes BEAM-produced `JobRequest.cancel` and `JobRequest.queryStatus` fixtures in Rust, and decodes a Rust-produced `JobReply.result.stateVector` containing nested structs, a result union, `List(Complex64)`, and Float64 values. This proves a narrow serialization path only: it does not establish full schema conformance, robust malformed-message handling, production dependency suitability, or runtime transport. `ecapnp` remains an evaluation-only tool and is not added to the application dependencies. The next integration step is to expand cross-language conformance across the remaining request/reply unions and result payloads, audit parser limits and maintenance risk, and then select a fault-isolated Elixir↔Rust transport before implementing the QPlanner/QSim/Parallel adapter. The current BEAM probe and Rust protocol tests pass in [CI run #127](https://github.com/quantulate-x/qorchestrator/actions/runs/47504446104). Rust additionally verifies that Cap'n Proto `ReaderOptions` enforces a traversal budget during message reading. This does not qualify the experimental BEAM parser's traversal/allocation limits, establish a production budget policy, or make this an evaluation-only serialization path a production transport. Multi-node execution follows only after shared durable ownership and retry semantics are specified.

## 10. v0.1 implementation status

Implemented in `quantulate-x/qorchestrator`:

- OTP application and one-for-all runtime supervision;
- DETS-backed job records;
- bounded scheduler and pending queue with supervised asynchronous tasks;
- isolated worker crashes;
- bounded exponential retry;
- cancellation;
- restart recovery of queued/interrupted jobs, including a tested one-for-all supervisor restart after forcibly terminating the Scheduler;
- core scheduler tests for concurrency limits, queue backpressure, worker crash isolation, retries, cancellation, persistence, scheduler recovery, and supervisor-level recovery after Scheduler failure;
- an injectable BEAM Port owner using packet-4 framing, serialized writes, UInt64 requestId correlation, per-request deadlines, late-reply discard, and pending-call failure when the sidecar exits;
- a dedicated one-for-one transport supervisor that restarts the Port owner independently;
- echo-process tests for concurrent callers, timeout handling, and Port-owner restart. These tests use a test-only codec, not Cap'n Proto.

Not implemented: production-supported BEAM Cap'n Proto codec, Rust sidecar executable/request loop, complete cross-language conformance across every union arm, external-result codec/provider, QPlanner/QSim adapter, multi-node execution, distributed persistence, node failure detection, RDMA, global quotas, and exactly-once effects.

## 12. Cross-process protocol correlation

The Cap'n Proto `JobRequest` and `JobReply` messages include a transport-level `requestId: UInt64`. A reply MUST echo the request ID of the request it answers. This ID is independent of the durable `jobId`: multiple status, cancellation, or result requests for the same job may be outstanding concurrently.

The request ID is scoped to one sidecar connection and MUST NOT be used as a durable job identifier or idempotency key. The Port owner is responsible for allocating IDs without reusing an ID while it may still have a pending request. Timed-out requests are removed from the pending map; late replies are discarded and recorded as diagnostics.

The transport mechanics are implemented in `QOrchestrator.Transport.Port` and `QOrchestrator.Transport.Supervisor`, and bounded Cap'n Proto stream framing validation is implemented in `QOrchestrator.Transport.CapnpFrame`; the Port owner currently accepts an injected codec only. The pinned `ecapnp` prototype remains CI-only and is not qualified for production parsing. No Rust sidecar executable or production Cap'n Proto codec is available yet. The transport design remains proposed in [ADR 0009](../decisions/0009-qorchestrator-sidecar-transport.md); passing echo-process tests is not evidence of a working QCI/QSim runtime bridge.
