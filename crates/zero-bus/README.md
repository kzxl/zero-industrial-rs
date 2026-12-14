# `zero-bus`

Real-time `#![no_std]` industrial fieldbus protocol suite.

## Capabilities

- **`can`**: CAN 2.0 and CAN-FD frame (`CanFrame`, `CanId`) and `CanInterface` abstractions
- **`canopen`**: CANopen CiA 301 Application Layer (`CobId`, `NmtCommand`, `NmtState`, `SdoExpedited`, PDO, SYNC)
- **`cia402`**: CANopen CiA 402 Servo Drive & Motion Control state machine (`Cia402Drive`, `ControlWord`, `StatusWord`, `OperationMode`)

## Usage

```toml
[dependencies]
zero-bus = { git = "https://github.com/kzxl/zero-industrial-rs.git", tag = "v0.1.0" }
```
