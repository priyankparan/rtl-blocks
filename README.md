# rtl-blocks

Reusable SystemVerilog / Verilog RTL building blocks merged into one clean IP library.

## Blocks
- [`alu/`](./alu) — Parameterized ALU (from `parameterized-alu`)
- [`fifo/`](./fifo) — Synchronous FIFO (from `synchronous-fifo`)
- [`uart/`](./uart) — UART Controller (from `uart-controller`)
- [`spi/`](./spi) — SPI Master Controller (from `spi-master-controller`)
- [`i2c/`](./i2c) — I2C Controller (from `i2c-controller`)

## Layout
Each block keeps its own `rtl/`, `tb/`, `synth/`, `results/`, `docs/`, and `Makefile`.
