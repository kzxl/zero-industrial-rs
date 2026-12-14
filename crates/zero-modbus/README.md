# `zero-modbus`

Zero-allocation industrial Modbus RTU (Serial/RS485) and Modbus TCP protocol engine (`#![no_std]` capable).

## Capabilities

- **`crc`**: Fast `calculate_crc16` (CRC16-Modbus)
- **`pdu`**: Zero-allocation PDU parsing (Holding Registers, Input Registers, Coils)
- **`rtu`**: Modbus RTU serial frame encoder & decoder
- **`tcp`**: Modbus TCP MBAP header frame parser

## Usage

```toml
[dependencies]
zero-modbus = { git = "https://github.com/kzxl/zero-industrial-rs.git", tag = "v0.1.0" }
```
