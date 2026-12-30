# UART Controller

> **Status:** Planned — repository scaffolding is in place; RTL implementation and verification are not yet complete.

A configurable **UART transmitter and receiver** written in Verilog/SystemVerilog, featuring a programmable baud-rate generator, loopback verification, and Yosys synthesis.

## Planned Scope
- Programmable baud-rate tick generator from the system clock
- UART TX and RX state machines with start, data, and stop bit framing
- Loopback and framing-error verification in a self-checking testbench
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
git clone https://github.com/priyankparan/uart-controller.git
cd uart-controller
make check-tools
```
