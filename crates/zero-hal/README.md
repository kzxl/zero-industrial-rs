# `zero-hal`

Hardware Abstraction Layer for industrial digital I/O, quadrature encoders, DMA transfers, and Step/Dir pulse trains (`#![no_std]` capable).

## Capabilities

- **`gpio` & `io`**: Digital Input/Output abstractions with software debouncing
- **`encoder`**: 4x Quadrature Encoder decoding with Index Z latching
- **`stepdir`**: Fractional DDA `StepDirGenerator` for stepper and servo drives
- **`dma`**: `DmaChannel` and `DmaTransfer` abstractions

## Usage

```rust
use zero_hal::stepdir::StepDirGenerator;

let mut gen = StepDirGenerator::new(100_000);
gen.set_velocity(10_000, true);
let (step_pin, dir_pin) = gen.tick();
```
