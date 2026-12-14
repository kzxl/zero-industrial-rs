# ZeroIndustrial [Rust]

> **Deterministic `#![no_std]`-first Rust suites for industrial automation, EtherCAT/CANopen/Modbus fieldbuses, 6-DOF/SCARA robotics kinematics & dynamics, IEC 61131-3 Soft-PLC, ROS 2 DDS, and zero-copy SHM IPC.**

[![Crates](https://img.shields.io/badge/Crates-9%20%2B%201%20Experimental-0284c7.svg)](Cargo.toml)
[![Depends on](https://img.shields.io/badge/Core-zero-core--rs-64748b.svg)](https://github.com/kzxl/zero-core-rs)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Crates Overview

| Crate | Capabilities | Target Environments |
| :--- | :--- | :--- |
| **[`zero-bus`](crates/zero-bus)** | CAN 2.0/FD, CANopen CiA 301 master/slave, CiA 402 drive state machine (`PPM`, `PVM`, `CSP`) | Embedded controllers & RTOS |
| **[`zero-ethercat`](crates/zero-ethercat)** | EtherCAT Master: Framing (`0x88A4`), ESM state machine, CoE mailbox, Distributed Clocks (DC) | Multi-axis servo drives & EtherCAT I/O |
| **[`zero-motion`](crates/zero-motion)** | 6-Axis / SCARA / Cartesian kinematics, IK solvers, 7-phase jerk-limited S-curve motion profile | Robotic arms, CNC & gantry stages |
| **[`zero-dynamics`](crates/zero-dynamics)** | O(N) Recursive Newton-Euler (RNEA), Mass matrix `M(q)`, Geometric Jacobian, collision detection | Cobots & force/impedance control |
| **[`zero-plc`](crates/zero-plc)** | IEC 61131-3 bytecode VM, standard FBs (`TON`, `TOF`, `CTU`, `PID_Compact`), hot reload | Soft-PLC & edge machine controllers |
| **[`zero-hal`](crates/zero-hal)** | Digital I/O debouncing, 4x Quadrature Encoder with Index Z, Step/Dir DDA pulse generator | Stepper/Servo drives & optical encoders |
| **[`zero-modbus`](crates/zero-modbus)** | Modbus RTU (RS485) & Modbus TCP engine, zero-alloc PDU parsing, fast CRC16 | PLCs, Remote I/O, inverters & meters |
| **[`zero-dds`](crates/zero-dds)** | Zero-alloc OMG CDR serializer, ROS 2 messages (`Twist`, `Imu`), Micro-XRCE-DDS client | AMR/AGV mobile robotics & ROS 2 |
| **[`zero-ipc`](crates/zero-ipc)** | 64B-aligned Shared Memory IPC ring-buffer bridge compatible with C# `MemoryMarshal` | Cross-process Windows / POSIX SHM |

### Experimental

- **[`zero-d4`](experimental/zero-d4)**: HAL and raw DryOS RTOS bindings for Canon DIGIC 4 / 5D Mark II embedded camera firmware research.

---

## Installation

```toml
[dependencies]
zero-motion = { git = "https://github.com/kzxl/zero-industrial-rs.git", tag = "v0.1.0" }
zero-ethercat = { git = "https://github.com/kzxl/zero-industrial-rs.git", tag = "v0.1.0" }
zero-ipc = { git = "https://github.com/kzxl/zero-industrial-rs.git", tag = "v0.1.0" }
```

---

## Quick Start

### Lock-Free Shared Memory IPC (`zero-ipc`)

```rust
use zero_ipc::{ShmRingBuffer, MotionCommandPayload};

let mut shm_memory = [0u8; 4096];
let mut ring = ShmRingBuffer::init_new(&mut shm_memory, 16, 64).expect("SHM initialized");

let cmd = MotionCommandPayload {
    timestamp_ns: 1_000_000,
    command_type: 1,
    target_positions: [1000, 2000, 3000, 0, 0, 0],
    target_velocities: [100, 200, 300, 0, 0, 0],
    controlword: 0x000F,
    reserved: 0,
};

ring.push(&cmd).expect("Command pushed to shared memory");
```

### Step/Dir DDA Pulse Generator (`zero-hal`)

```rust
use zero_hal::stepdir::StepDirGenerator;

let mut gen = StepDirGenerator::new(100_000); // 100 kHz base clock
gen.set_velocity(10_000, true);               // 10,000 steps/sec
let (step_pin, dir_pin) = gen.tick();
```

---

## Build & Test

```powershell
cargo test --workspace
```

---

## License

Licensed under the [MIT License](LICENSE).
