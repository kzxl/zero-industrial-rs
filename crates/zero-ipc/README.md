# `zero-ipc`

Ultra-low-latency, zero-copy shared memory IPC ring-buffer bridge compatible with C# `MemoryMarshal` (`ZeroPlatform`).

## Capabilities

- **`layout`**: Cacheline-aligned (64-byte) `ShmHeader` with `IPC_MAGIC` / `IPC_VERSION`
- **`ring`**: Lock-free multi-slot `ShmRingBuffer` with monotonic atomic sequence numbers
- **`payloads`**: Structured real-time `MotionCommandPayload` and `TelemetryPayload`

## Usage

```rust
use zero_ipc::{ShmRingBuffer, MotionCommandPayload};

let mut shm_memory = [0u8; 4096];
let mut ring = ShmRingBuffer::init_new(&mut shm_memory, 16, 64).expect("SHM initialized");
```
