# RISC-V RV32I 5-Stage Pipelined Processor (Originally done from January 2025 to April 2025)

This repository contains a complete SystemVerilog implementation of a 5-stage pipelined RISC-V CPU, compatible with the RV32I base integer instruction set. Developed as part of a computer architecture curriculum, this processor features full hazard detection, data forwarding, and control flow management.

## Architecture Overview

The processor implements a classic 5-stage RISC-V pipeline:
1.  **Instruction Fetch (IF):** Fetches instructions from ROM using the Program Counter (PC).
2.  **Instruction Decode (ID):** Decodes the instruction, read registers from the Register File, and generates control signals.
3.  **Execute (EX):** Performs arithmetic/logic operations using the ALU, computes branch/jump targets, and resolves branch conditions.
4.  **Memory Access (MEM):** Reads from or writes to the synchronous Data RAM.
5.  **Write Back (WB):** Writes results or loaded data back to the register file.

## Performance Features

-   **Data Forwarding:** Implements internal forwarding from the EX/MEM and MEM/WB stages to the ID/EX stage to eliminate stalls for most Raw Data (RAW) hazards.
-   **Control Hazard Resolution:** Handles branch and jump instructions by flushing the pipeline (IF/ID stage) when a control flow change is detected in the Execute stage.
-   **Byte-Granular Memory Access:** Supports byte (8-bit), half-word (16-bit), and word (32-bit) loads and stores with proper sign/zero extension.

## Supported Instructions

The processor supports a significant portion of the RV32I ISA:
-   **Arithmetic/Logical (R-Type & I-Type):** `ADD`, `SUB`, `ADDI`, `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA`, `SLT`, `SLTU`.
-   **Load/Store:** `LB`, `LH`, `LW`, `LBU`, `LHU`, `SB`, `SH`, `SW`.
-   **Control Flow:** `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`, `JAL`, `JALR`.
-   **Utility:** `LUI`, `AUIPC`.

## Core Modules (Processor Directory)

The `Processor/` directory contains the unified, final implementation of the CPU:

-   [cpu.sv](Processor/cpu.sv): The top-level module integrating all pipeline stages, pipeline registers, and forwarding logic.
-   [instruction_decoder.sv](Processor/instruction_decoder.sv): Combinational logic that extracts opcodes, register indices, immediates, and generates control signals.
-   [ALU.sv](Processor/ALU.sv): High-speed arithmetic logic unit supporting all RV32I computation requirements.
-   [register_file.sv](Processor/register_file.sv): A 32-register bank (x0-x31) with dual-read and single-write ports.
-   [PC.sv](Processor/PC.sv): Program Counter logic with support for stalls and branch/jump overrides.
-   [ram.sv](Processor/ram.sv) & [rom.sv](Processor/rom.sv): Synchronous memory modules for data storage and instruction fetching.
-   [tb.sv](Processor/tb.sv): Comprehensive testbench for simulation and verification.

## Simulation & Debugging

The processor is designed to be simulated with standard SystemVerilog tools (Vivado, ModelSim, Icarus Verilog). 

1.  **Memory Initialization:** Instruction memory is loaded from `line.dat`, and data memory is initialized from `dmem.dat`.
2.  **Execution Trace:** During simulation, the testbench generates two trace files:
    -   `pc.txt`: Logs the Program Counter at each cycle.
    -   `data.txt`: Logs write-back results and destination registers for state validation.

## Sample Programs
The repository includes [line.asm](Processor/line.asm), a sample assembly program used to verify the correct operation of branch loops and memory access patterns.

## License
For academic and educational use.

