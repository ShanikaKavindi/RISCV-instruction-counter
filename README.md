# Custom RISC-V Instruction Execution Counter

## Overview
This project extends a single-cycle RISC-V processor by implementing a custom 32-bit instruction execution counter (`inst_count`).

The counter increments only for effective instructions and ignores:
- NOP instructions
- Infinite self-loops
- Custom counter instructions

## Features
- Custom RISC-V instruction using CUSTOM-0 opcode
- Read instruction counter
- Write instruction counter
- Read + reset instruction counter
- SystemVerilog RTL implementation
- Verification testbench
- Python utility for little-endian memory conversion

## Technologies
- SystemVerilog
- RISC-V ISA
- RTL Design
- Python

## Custom Instruction Format

Opcode: CUSTOM-0 (0x0B)

| funct3 | Operation |
|--------|------------|
| 000 | Read inst_count |
| 001 | Write inst_count |
| 010 | Read and Reset inst_count |

## Verification Program
The test program computes:

T(n) = n(n+1)/2

For n = 10:
- Result = 55
- Effective instruction count = 4

## Files
- `processor.sv` → Processor RTL
- `tb_processor.sv` → Testbench
- `convert.py` → Instruction-to-byte converter
- `report.pdf` → Project report

## Future Improvements
- Pipeline support
- Advanced instruction filtering
- FPGA implementation
- Performance monitoring extensions
