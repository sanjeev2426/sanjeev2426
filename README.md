# Sanjeev

M.Sc. Electronic Science, Kurukshetra University · incoming PhD student, IIT Roorkee (January 2027)

My interest is low-power VLSI across the stack: device behaviour, memory circuits,
digital design and verification, and circuit models for simulation. Every project
below is my own work, verified with open-source tools, and documented with the
checks it passes.

### Digital design and verification

| Project | What it shows |
|---|---|
| [rv32i-pipeline](https://github.com/sanjeev2426/rv32i-pipeline) | 5-stage RV32I core with forwarding and hazard handling. Passes all 42 rv32ui tests and 1000 random programs checked against a Python ISS; 14/14 mutants killed; synthesised to SKY130 cells |
| [rv32i-aes-soc](https://github.com/sanjeev2426/rv32i-aes-soc) | SoC built from my own IP: the RV32I core, a FIPS-197 AES-128 engine, UART, GPIO and timer, with C firmware. AES matches 1005/1005 vectors and is 32× faster than software |
| [ascon-aead128](https://github.com/sanjeev2426/ascon-aead128) | NIST Ascon-AEAD128 (SP 800-232) accelerator with an APB interface; all 1089 official KAT vectors pass, encrypt, decrypt and tamper checks, at three unroll settings |
| [apb-spi-master](https://github.com/sanjeev2426/apb-spi-master) | APB-to-SPI master with all four SPI modes, a programmable clock divider and self-checking testbenches |
| [dual-port-sram-cim](https://github.com/sanjeev2426/dual-port-sram-cim) | Arbitration for a dual-port SRAM with compute-in-memory; formally proved safety properties and cycle-accurate throughput (research in progress) |

### Memory circuits and devices (SKY130)

| Project | What it shows |
|---|---|
| [sram6t-sky130](https://github.com/sanjeev2426/sram6t-sky130) | Low-power 6T SRAM bitcell from schematic to layout: read assist and drowsy hold (76–86% lower hold leakage), DRC/LVS clean, post-layout pass at 15 PVT corners |
| [sram-cold-temperature-sky130](https://github.com/sanjeev2426/sram-cold-temperature-sky130) | SKY130 device and 6T SRAM stability from −40 °C to 125 °C, with Monte Carlo mismatch, showing where cooling stops helping (research in progress) |

### Circuit models for eSim / ngspice

| Project | What it shows |
|---|---|
| [esim-electrothermal-mosfet](https://github.com/sanjeev2426/esim-electrothermal-mosfet) | Electrothermal power-MOSFET workflow for eSim: datasheet-fitted model, thermal network, buck converter with thermal shutdown (FOSSEE eSim internship, IIT Bombay) |
| [esim-ic-macromodels](https://github.com/sanjeev2426/esim-ic-macromodels) | Datasheet-based models of six analog ICs, each verified against its datasheet, with a photodiode-receiver study and a SAR ADC acquisition study |

**Tools used in these projects:** Verilog/SystemVerilog, Verilator, Yosys, ABC, RISC-V GCC,
ngspice, Magic, Netgen, eSim/KiCad, Python. Also: Synopsys Sentaurus TCAD.
ASIC design and verification training, Maven Silicon.
