# Parameterized ALU

> **Status:** Planned — repository scaffolding is in place; RTL implementation and verification are not yet complete.

A configurable **arithmetic and logic unit (ALU)** written in Verilog/SystemVerilog, featuring parameterized bit-width, standard arithmetic/bitwise/shift operations, status flags, a self-checking testbench, and Yosys synthesis.

## Planned Scope
- Parameterized operand width (`WIDTH`)
- Core arithmetic, logic, comparison, and shift operations
- Status flags (e.g., zero, negative, carry, overflow)
- Self-checking SystemVerilog testbench with directed and randomized vectors
- Synthesis and resource summary via Yosys

## Design Conventions
- **HDL:** Verilog-2001 / SystemVerilog (`-g2012` for simulation/verification)
- **Reset:** Active-low synchronous (`rst_n`) where sequential elements are used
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
git clone https://github.com/priyankparan/parameterized-alu.git
cd parameterized-alu
make check-tools
```
