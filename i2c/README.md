# I2C Controller

> **Status:** Planned — repository scaffolding is in place; RTL implementation and verification are not yet complete.

A synthesizable **I2C master/bus controller** written in Verilog/SystemVerilog, designed to cover START/STOP framing, address/data byte transfers, ACK/NACK handling, and protocol-level verification with open-source EDA tools.

## Planned Scope
- Configurable clock divider for standard I2C bus timing
- START, repeated START, and STOP condition generation
- 7-bit addressing with ACK/NACK detection and error reporting
- Self-checking SystemVerilog testbench covering normal and edge-case transactions
- Synthesis and area/cell summary via Yosys

## Design Conventions
- **HDL:** Verilog-2001 / SystemVerilog (`-g2012` for simulation/verification)
- **Reset:** Active-low synchronous (`rst_n`)
- **Linting:** Zero warnings under `verilator --lint-only -Wall`
- **Synthesis:** Yosys (`make synth`)

## Repository Structure
- `rtl/` — synthesizable RTL modules
- `tb/` — self-checking testbenches
- `sim/` — simulation scripts
- `docs/` — architecture, design decisions, and known limitations
- `synth/` — Yosys synthesis scripts
- `results/` — verification and synthesis summaries

## Getting Started
Clone the repository and verify that the required EDA tools (`iverilog`, `verilator`, `yosys`) are installed:
```bash
git clone https://github.com/priyankparan/i2c-controller.git
cd i2c-controller
make check-tools
```
