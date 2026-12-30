# Synchronous FIFO

> **Status:** Planned — repository scaffolding is in place; RTL implementation and verification are not yet complete.

A configurable **synchronous FIFO** buffer written in Verilog/SystemVerilog, featuring parameterized data width and depth, accurate `full`/`empty` flag generation, a self-checking testbench, and Yosys synthesis.

## Planned Scope
- Parameterized data width (`DATA_WIDTH`) and queue depth (`DEPTH`)
- Clean read/write pointer management with `full` and `empty` status flags
- Handling of simultaneous read/write, overflow, and underflow boundary conditions
- Self-checking SystemVerilog testbench comparing against a reference queue model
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
git clone https://github.com/priyankparan/synchronous-fifo.git
cd synchronous-fifo
make check-tools
```
