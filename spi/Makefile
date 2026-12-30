.PHONY: help check-tools test lint synth clean

help:
	@echo "Targets: check-tools test lint synth clean"

check-tools:
	@command -v iverilog >/dev/null && iverilog -V | head -n 1 || echo "MISSING: iverilog"
	@command -v verilator >/dev/null && verilator --version || echo "MISSING: verilator"
	@command -v yosys >/dev/null && yosys -V || echo "MISSING: yosys"

test:
	@echo "Status: PLANNED — RTL and testbench not yet implemented."

lint:
	@echo "Status: PLANNED — RTL not yet implemented."

synth:
	@echo "Status: PLANNED — RTL not yet implemented."

clean:
	rm -rf build sim_build
