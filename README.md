# RISC-V Systolic Array Accelerator

A hardware accelerator for 4×4 matrix multiplication, integrated with an existing RISC-V processor through an AXI4-Lite control interface.

## Project Overview

This project extends an existing RISC-V processor with a memory-mapped matrix multiplication accelerator. The accelerator uses a 4×4 systolic array consisting of 16 processing elements (PEs) to perform parallel multiply-accumulate operations.

The project focuses on RTL design, AXI4-Lite integration, hardware/software interfacing, and systematic functional verification.

## Architecture

**High-level system:**

```text
       Existing RISC-V Processor
                  |
           Memory Interface
                  |
           AXI4-Lite Interface
                  |
         Matrix Accelerator
                  |
           4×4 Systolic Array
                  |
            Result Registers
```

## Key Features

- AXI4-Lite memory-mapped control interface
- 4×4 systolic array architecture
- 16 parallel processing elements
- Signed INT8 matrix inputs
- INT32 accumulation and results
- Memory-mapped accelerator registers
- C software driver and demonstration
- Self-checking SystemVerilog testbenches
- Protocol assertions and regression testing
- RTL synthesis and timing analysis

## Repository Structure

- `rtl/` — Synthesizable hardware modules
- `tb/` — SystemVerilog verification environment
- `sw/` — Software driver and examples
- `docs/` — Architecture, specifications, and verification documentation
- `scripts/` — Simulation, regression, and lint automation
- `results/` — Verification and implementation reports

## Project Status

<em>Work in progress.</em>

See [`docs/PROJECT_SPEC.md`](docs/PROJECT_SPEC.md) for the complete design requirements, architecture, milestones, and verification plan.