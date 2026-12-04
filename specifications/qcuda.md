# QCUDA — Optional CUDA State-Vector Backend

> **Status:** Initial backend implementation is present and CUDA-feature CI passes. Real-device differential validation and performance measurement remain pending.

## 1. Responsibility

QCUDA implements selected QSim execution backends on NVIDIA GPUs. It owns CUDA context/stream management, device buffers, kernel compilation/loading, kernel launches, and CUDA-specific diagnostics.

It does not own QCI semantics, automatic backend selection, circuit optimization, job scheduling, or distributed execution.

QCUDA depends on QCI and QSim. QSim MUST NOT depend on QCUDA. QPlanner may select QCUDA through a caller-owned QSim registry using the stable ID `nvidia.cuda.statevector`.

## 2. Initial backend contract

The first backend is a dense state-vector implementation:

- Backend ID: `nvidia.cuda.statevector`
- QSim mode: `ExecutionMode::StateVector`
- Result: `ExecutionOutput::StateVector`
- Precision: complex f64 amplitudes (interleaved real/imaginary f64 device storage)
- Initial QCI gates: I, X, Y, Z, H, S, Sdg, T, Tdg, Rx, Ry, Rz, CZ, SWAP
- Controls: positive and negative controls, including controls on two-target gates
- Measurement, reset, trajectory, and shots: unsupported in this first backend
- Required QCI features: none

The backend MUST reject unsupported modes and circuit operations during request preflight, before allocating device state.

## 3. Kernel design

The initial implementation uses one generic state-vector gate kernel. QCI operations are validated on the host, translated into compact scalar launch arguments, and dispatched in circuit order.

Qubit zero is the least-significant state-vector index bit, matching QSim's CPU reference runner. One-qubit gates update each target-zero/target-one amplitude pair exactly once. CZ updates the amplitudes whose two target bits are one. SWAP exchanges only the unique pair with target bits (0, 1). All controls are checked against their declared positive/negative values.

The initial implementation launches once per non-identity gate. Gate fusion, persistent device-resident state, batched circuits, and specialized kernels are deferred until correctness and benchmark evidence justify them.

## 4. CUDA runtime and build policy

The Rust host API uses `cudarc` with CUDA Driver and NVRTC support. CUDA kernel source is compiled to PTX at backend initialization. The dependency is optional behind the `cuda` feature; the default QCUDA build and CPU-only project workflows MUST NOT require a CUDA toolkit or device.

The initial binding baseline is `cudarc 0.19.10` with the CUDA 13.3 binding feature and dynamic loading. This avoids requiring CUDA libraries at link time; runtime still requires a compatible NVIDIA driver and NVRTC library. The CUDA version feature can be revised deliberately when supported toolkit versions change.

## 5. Memory and errors

- Check qubit-count shifts and interleaved-buffer length arithmetic for overflow.
- Check host allocation before constructing the initial state.
- Let CUDA allocation/launch/copy failures propagate as a structured QSim backend execution error.
- Do not silently fall back to CPU inside QCUDA. QPlanner or the caller chooses another backend explicitly.
- The caller-visible result is copied back to host memory; persistent device-state handles are not part of the initial QSim output contract.
- Report CUDA initialization failure before registering the backend.

A successful preflight is not a guarantee that device allocation will succeed. Runtime allocation remains fallible.

## 6. Correctness and benchmark gates

- Differential-test GPU output against QSim's CPU state-vector reference for every supported gate, control polarity, target ordering, and representative compositions.
- Compare with precision-aware tolerances; do not claim bit-for-bit equality.
- Include normalization and finite-amplitude checks.
- Test invalid circuits and unsupported execution modes without requiring a GPU.
- Keep actual device tests explicitly marked as requiring CUDA hardware.
- Benchmark end-to-end execution including host/device transfer, initialization, compilation, and kernel launches. Also report steady-state execution separately.
- Do not claim acceleration until representative workloads show a repeatable end-to-end benefit.

## 7. Non-goals for the first milestone

No GPU stabilizer backend, CUDA trajectory/measurement, multi-GPU execution, NCCL, tensor-network kernels, approximate precision modes, automatic device selection, kernel fusion, or memory-budget prediction.
