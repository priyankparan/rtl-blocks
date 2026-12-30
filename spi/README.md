# SPI Master Controller

> **Status:** Planned — repository scaffolding is in place; RTL implementation and verification are not yet complete.

A configurable **SPI master controller** written in Verilog/SystemVerilog, supporting standard `CPOL`/`CPHA` clock modes, chip-select control, self-checking verification, and Yosys synthesis.

## Planned Scope
- Support for all four SPI modes (`CPOL`/`CPHA` combinations)
- Configurable clock divider and transfer width
- Chip-select (`cs_n`) assertion and timing control
- Self-checking SystemVerilog testbench verifying byte transfers across modes
- Synthesis and resource summary via Yosys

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
git clone https://github.com/priyankparan/spi-master-controller.git
cd spi-master-controller
make check-tools
```
