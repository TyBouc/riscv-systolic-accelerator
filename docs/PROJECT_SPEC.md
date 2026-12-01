# RISC-V Systolic Array Accelerator Using AXI4-Lite

> **Project type:** Personal digital hardware / computer architecture project  
> **Target completion:** 4–6 focused winter-break weeks, with optional 2–4 hours/week of semester polish  
> **Primary implementation language:** SystemVerilog  
> **Software interface:** C running on the existing RISC-V processor

---

## 1. Project Overview

This project extends an existing RISC-V processor with a memory-mapped hardware accelerator for fixed-size matrix multiplication. The processor was previously designed and implemented as part of the **GT Silicon Jackets** project. It is an established system component and is **not being redesigned or reimplemented here**.

The work in this project is focused on two additions:

1. An **AXI4-Lite communication path** that allows the existing processor to access memory-mapped peripherals.
2. A **4×4 systolic-array matrix multiplication accelerator**, exposed to software through a memory-mapped register interface.

Matrix multiplication is a useful hardware-acceleration target because it consists of a large number of multiply-accumulate (MAC) operations with regular data dependencies. A systolic array exploits this structure by moving operands through a grid of processing elements (PEs), allowing multiple MAC operations to take place concurrently.

The intended software-visible flow is:

1. A program running on the existing RISC-V processor writes two matrices to accelerator registers.
2. The program starts the accelerator through its control register.
3. The accelerator performs the matrix multiplication in dedicated hardware.
4. Software checks completion and reads the resulting matrix.
5. Software compares the hardware result with a reference implementation.

The central engineering challenge is the **processor-to-peripheral integration**, not the design of another processor.

### Project boundary

| Existing component / new work | Status in this project |
|---|---|
| GT Silicon Jackets RISC-V processor | Existing dependency; reuse as-is wherever possible |
| Processor pipeline, instruction set, and core datapath | Out of scope |
| Processor's existing memory/bus interface | Analyze to determine the required adapter or bridge |
| AXI4-Lite master-side integration and peripheral access path | In scope, as required by the existing interface |
| AXI4-Lite slave interface and address decoding | In scope |
| Accelerator register interface and control logic | In scope |
| 4×4 systolic array and processing elements | In scope |
| C driver and demonstration program | In scope |
| Verification and performance evaluation | In scope |

### High-level architecture

```mermaid
flowchart LR
    SW["C application"] --> CPU["Existing RISC-V processor<br/>(GT Silicon Jackets)"]
    CPU --> BUS["Existing processor memory interface"]
    BUS --> ADAPT["AXI4-Lite adapter / bridge<br/>(if required)"]
    ADAPT --> DEC["Address decode / interconnect"]
    DEC --> AXI["AXI4-Lite slave interface"]
    AXI --> REG["Accelerator register bank"]
    REG --> CTRL["Accelerator controller"]
    REG --> MEM["Operand and result storage"]
    CTRL --> SA["4×4 systolic array"]
    MEM <--> SA
    SA --> MEM
    MEM --> REG
    REG --> AXI
    AXI --> DEC
    DEC --> ADAPT
    ADAPT --> BUS
    BUS --> CPU
    CPU --> SW
```

The exact master-side arrangement depends on the memory interface already present in the processor. The diagram intentionally shows an adapter as conditional: native AXI4-Lite support must not be assumed.

---

## 2. Project Objectives

The project should meet the following engineering objectives:

- [ ] Analyze the existing processor's memory interface and define a minimal integration strategy.
- [ ] Implement the AXI4-Lite communication path required to access the accelerator.
- [ ] Implement a functional 4×4 systolic array.
- [ ] Develop a modular processing element (PE) with signed multiply-accumulate behavior.
- [ ] Support signed INT8 matrix operands and signed INT32 accumulation.
- [ ] Implement a memory-mapped accelerator register interface.
- [ ] Integrate the accelerator peripheral with the existing processor system.
- [ ] Develop a small C software interface and demonstration application.
- [ ] Verify the design at module, peripheral, and processor-integration levels.
- [ ] Compare hardware-accelerated execution against software-only matrix multiplication.

A successful implementation should demonstrate practical understanding of RTL design, bus protocols, processor/peripheral integration, datapath architecture, hardware/software co-design, and functional verification.

---



## 2.1 What This Project Should Prove for RTL Design and Design Verification Roles

This project is intentionally structured to demonstrate a complete, bounded RTL engineering workflow rather than simply show that a matrix multiplier can produce the right answer. The strongest evidence will be the engineering artifacts and the reasoning behind them.

**RTL Design (DD) evidence**

- Translate a written interface and behavior specification into a documented microarchitecture before coding.
- Design synthesizable, modular SystemVerilog for a memory-mapped peripheral, control path, and pipelined datapath.
- Implement a real protocol boundary: AXI4-Lite channel independence, handshake stability, backpressure, byte strobes, reset, and response behavior.
- Make and explain architectural tradeoffs, including array dataflow, operand scheduling, register-map design, transaction capacity, and control/status semantics.
- Run lint and synthesis where supported; inspect inferred hardware and explain area/timing implications rather than reporting tool output without interpretation.

**Design Verification (DV) evidence**

- Write a verification plan derived from the specification, with requirements mapped to tests.
- Build self-checking SystemVerilog testbenches with independent reference models and reusable transaction tasks.
- Verify normal behavior, boundary values, protocol corner cases, reset, concurrency, and error cases.
- Add SystemVerilog assertions for protocol and accelerator invariants.
- Use constrained-random or randomized-stall stimulus where it adds value, with reproducible seeds and functional coverage of important scenarios.
- Maintain a regression, record failures, debug root causes, and show that fixes do not break previously passing tests.

**The goal is not to claim professional-scale verification infrastructure.** A compact, well-designed SystemVerilog testbench is more valuable here than a rushed UVM environment. UVM, formal verification, DMA, and a large configurable SoC are explicitly not required.

### Engineering artifacts expected in the repository

| Artifact | What it demonstrates |
|---|---|
| `docs/architecture.md` | Block diagram, transaction flow, state machines, dataflow, timing assumptions, and design decisions |
| `docs/register_map.md` | Software-visible contract, offsets, access types, reset values, and bit semantics |
| `docs/verification_plan.md` | Requirements-to-tests matrix, scenarios, assertions, and coverage goals |
| `docs/decisions/` | Short architecture decision records for meaningful tradeoffs |
| `tb/` | Self-checking tests, reference model, reusable AXI tasks, assertions, and regression entry point |
| `results/` | Actual lint/synthesis reports, cycle measurements, test summaries, and tool versions |
| `docs/debug_log.md` | A few meaningful bugs: symptom, waveform/evidence, root cause, fix, and regression added |

A small number of high-quality artifacts is sufficient. Do not create documentation for its own sake; keep each artifact tied to a real design or verification decision.


## 3. System Architecture

### 3.1 Existing RISC-V processor

The RISC-V processor developed for GT Silicon Jackets is the host processor for this project. Its role is to execute the software driver, configure the accelerator, initiate operations, and retrieve results.

The processor is treated as a completed design. Before integration, its current memory transaction interface must be inspected to determine:

- How software loads and stores are represented in hardware.
- Address and data widths.
- Whether reads and writes use separate or shared request/response signals.
- How wait states, stalls, or transaction completion are represented.
- Whether the processor already contains an AXI-compatible master interface.
- How the processor's existing memory system is connected.

The outcome of this analysis determines whether the project needs a custom AXI4-Lite master adapter, a bridge, or only an interconnect/address-decoding addition. The processor should only be modified where a small, necessary integration change cannot reasonably be handled externally.

### 3.2 AXI4-Lite communication path

AXI4-Lite provides a memory-mapped, single-beat transaction interface suitable for a control-oriented peripheral. It is the communication boundary between the processor system and the accelerator.

The implementation should provide:

- A master-side adapter or bridge if the processor's existing bus is not AXI4-Lite.
- An AXI4-Lite slave interface for the accelerator.
- Address decoding and peripheral selection if required by the existing system.
- A defined response path for reads and writes.

The first implementation should favor a simple, correct integration over a generalized multi-peripheral interconnect.

### 3.3 Accelerator peripheral

The accelerator peripheral contains the logic needed to make the systolic array software-accessible:

- AXI4-Lite register access.
- Control and status registers.
- Storage for the two input matrices.
- A controller that schedules operand delivery and tracks execution.
- The systolic-array datapath.
- Storage for the output matrix.
- Completion signaling.

The register interface separates software-visible control from the internal datapath. Software should not need to know the internal PE wiring or operand-propagation schedule.

### 3.4 Data flow

```mermaid
sequenceDiagram
    participant SW as RISC-V C program
    participant AXI as AXI4-Lite interface
    participant REG as Accelerator registers
    participant CTRL as Accelerator controller
    participant SA as Systolic array

    SW->>AXI: Write Matrix A and Matrix B
    AXI->>REG: Store operands
    SW->>AXI: Write START
    AXI->>REG: Set start control
    REG->>CTRL: Launch operation
    CTRL->>SA: Schedule operands and MAC cycles
    SA-->>CTRL: Computation completes
    CTRL->>REG: Store results and set DONE
    SW->>AXI: Read STATUS
    AXI-->>SW: BUSY=0, DONE=1
    SW->>AXI: Read result registers
    AXI-->>SW: Return Matrix C
```

---

## 4. Functional Specifications

### 4.1 Matrix operation

The accelerator computes:

\[
C = A \times B
\]

For each output element:

\[
C_{i,j} = \sum_{k=0}^{3} A_{i,k} \times B_{k,j}
\]

where \(A\), \(B\), and \(C\) are 4×4 matrices.

### 4.2 Initial datapath specification

| Parameter | Required initial configuration |
|---|---|
| Matrix dimensions | 4×4 |
| Input format | Signed 8-bit integer (INT8) |
| Accumulator / output format | Signed 32-bit integer (INT32) |
| Number of processing elements | 16 |
| PE operation | Signed multiply-accumulate |
| Reset | Synchronous reset |
| Array organization | 2D systolic array |
| Output | Sixteen signed 32-bit matrix elements |

A signed INT8 × INT8 multiplication produces a signed 16-bit product. Each PE accumulates its products into a signed 32-bit accumulator. The fixed 4-term dot product fits within the signed INT32 range for all possible INT8 input values.

### 4.3 Systolic-array behavior

The array contains 16 PEs arranged as four rows and four columns. Each PE is responsible for one output element \(C_{i,j}\).

A baseline implementation should use an output-stationary organization:

- Each PE maintains a local 32-bit partial-sum accumulator.
- Elements of matrix A propagate horizontally across the array.
- Elements of matrix B propagate vertically through the array.
- The controller schedules or skews operand injection so that matching \(A_{i,k}\) and \(B_{k,j}\) values arrive at PE \((i,j)\) during the same MAC step.
- Each PE multiplies its current signed 8-bit operands and adds the product to its local accumulator.
- After the required operand waves have passed through the array, the completed accumulators form matrix C.

The implementation must define the operand-injection schedule, array fill/drain behavior, and result-capture timing. These details should be documented alongside the RTL and verified in simulation.

### 4.4 Processing element requirements

Each PE should provide, at minimum:

- Signed 8-bit input operands.
- Valid operand/control handling appropriate to the chosen schedule.
- A signed 32-bit accumulator.
- Multiply-accumulate functionality.
- Synchronous reset and a defined accumulator-clear mechanism.
- Registered operand forwarding to neighboring PEs, where required by the selected array organization.

The PE should be independently testable before integration into the full array.

---

## 5. AXI4-Lite Interface Specification

### 5.1 Required channels

AXI4-Lite uses five independent channels:

| Channel | Direction from master | Purpose |
|---|---|---|
| Write Address (AW) | Master → Slave | Carries the write address and control information |
| Write Data (W) | Master → Slave | Carries write data and byte strobes |
| Write Response (B) | Slave → Master | Reports the result of a write transaction |
| Read Address (AR) | Master → Slave | Carries the read address and control information |
| Read Data (R) | Slave → Master | Returns read data and response status |

The initial design should use a 32-bit data path unless the existing system imposes a different width. The implementation must follow the AXI4-Lite subset, including single-beat transactions and the absence of burst transfers.

### 5.2 VALID/READY handshaking

Each channel uses a `VALID`/`READY` handshake. A transfer occurs on a clock edge when both signals are asserted.

- The sender asserts `VALID` when its address, data, or response is available.
- The receiver asserts `READY` when it can accept the transfer.
- Once asserted, `VALID` and its associated payload must remain stable until the handshake occurs.
- A receiver may deassert `READY` to apply backpressure.
- The sender must not assume a transfer occurred until the handshake is complete.

The design must correctly handle stalls on every channel. It must not drop, duplicate, or prematurely acknowledge transactions.

### 5.3 Write transaction behavior

The AW and W channels are independent. The slave must not assume that the write address and write data arrive in the same cycle or in a fixed order.

The implementation must:

1. Accept and retain the write address when `AWVALID && AWREADY`.
2. Accept and retain write data and byte strobes when `WVALID && WREADY`.
3. Track the two handshakes independently.
4. Perform the register write only when the required address and data information have both been accepted.
5. Generate one write response.
6. Hold `BVALID` and the response code stable until `BREADY` is asserted.

The first version may support one outstanding write transaction at a time, provided this limitation is explicit and the implementation handles independent AW/W arrival correctly.

### 5.4 Read transaction behavior

The read path must:

1. Accept a read address when `ARVALID && ARREADY`.
2. Decode the address and select the requested register.
3. Return the corresponding data and response code.
4. Hold `RVALID`, `RDATA`, and `RRESP` stable until `RREADY` is asserted.

The read path must not lose a request when the receiving master applies backpressure.

### 5.5 Concurrency, reset, and error handling

The design should keep the read and write paths independent enough to permit a read and a write to make progress concurrently. The initial implementation does not need multiple outstanding transactions, but it must define its transaction capacity and avoid accidental coupling between channels.

Verification must cover:

- AW accepted before W, W accepted before AW, and AW/W accepted together.
- Backpressure on AW, W, B, AR, and R.
- A response held while the master is not ready.
- Read and write activity occurring concurrently.
- Reset during idle operation and during an in-progress transaction.
- Invalid or unmapped addresses.
- Correct byte-strobe handling for writable registers.
- No duplicate register updates or responses.

Use appropriate AXI response codes for successful and unsuccessful accesses. The exact error policy for invalid addresses and writes to read-only registers should be documented.

### 5.6 Master adapter and address decoding

Do not assume the existing RISC-V processor already speaks AXI4-Lite. If it exposes a custom load/store interface, implement a small adapter that translates processor requests into AXI4-Lite transactions and returns the corresponding read data or completion response.

The adapter must preserve the processor's expected load/store semantics, including stalls or wait states. It should not acknowledge a processor request before the AXI transaction has completed.

If the existing processor already provides a suitable AXI4-Lite master interface, a separate master adapter may not be necessary. In either case, document the selected integration path and why it matches the existing processor.

---

## 6. Memory-Mapped Register Interface

The accelerator must be controlled exclusively through a documented memory-mapped register interface. The following is a **proposed starting map**, not a claim about an existing implementation. Final offsets, access permissions, reset values, and bit definitions must be confirmed and kept consistent across RTL and software.

Assumptions for this proposal:

- 32-bit AXI4-Lite data width.
- 32-bit aligned register addresses.
- Four signed INT8 values packed into each 32-bit matrix row word.
- Matrix rows stored in row-major order.
- One 32-bit register per output element.

### 6.1 Proposed register map

| Offset | Register | Access | Description |
|---:|---|---|---|
| `0x00` | `CTRL` | R/W | Start control and optional interrupt enable |
| `0x04` | `STATUS` | R/W1C / R | Busy and completion status; completion cleared by writing 1 |
| `0x08` | `A_ROW0` | R/W | Matrix A, row 0 |
| `0x0C` | `A_ROW1` | R/W | Matrix A, row 1 |
| `0x10` | `A_ROW2` | R/W | Matrix A, row 2 |
| `0x14` | `A_ROW3` | R/W | Matrix A, row 3 |
| `0x18` | `B_ROW0` | R/W | Matrix B, row 0 |
| `0x1C` | `B_ROW1` | R/W | Matrix B, row 1 |
| `0x20` | `B_ROW2` | R/W | Matrix B, row 2 |
| `0x24` | `B_ROW3` | R/W | Matrix B, row 3 |
| `0x28`–`0x64` | `C_ij` | R | Sixteen INT32 result elements, row-major |
| `0x68` | `IRQ_ENABLE` | R/W | Optional interrupt enable, if implemented |
| `0x6C` | `IRQ_STATUS` | R/W1C / R | Optional interrupt status, if implemented |

The map may be adjusted to fit the existing system's address map. If optional interrupt registers are omitted, the unused offsets should remain reserved.

### 6.2 Matrix packing

Each input row is represented by one 32-bit word. Define the byte-to-column mapping explicitly and use it consistently in both RTL and C. For example:

```text
31          24 23          16 15           8 7            0
+--------------+--------------+--------------+--------------+
| A[row][3]    | A[row][2]    | A[row][1]    | A[row][0]    |
+--------------+--------------+--------------+--------------+
```

Each byte is interpreted as a signed two's-complement INT8 value. The software driver should use explicit packing and unpacking helpers rather than relying on compiler-dependent bitfield layout.

### 6.3 Control and status semantics

A minimal control/status contract should define:

| Field | Suggested behavior |
|---|---|
| `CTRL.START` | Writing 1 requests a new computation; self-clears after the request is accepted |
| `STATUS.BUSY` | Read-only; asserted while the accelerator is executing |
| `STATUS.DONE` | Sticky completion indication; cleared by writing 1 to its bit |
| `STATUS.ERROR` | Optional sticky error indication for invalid control conditions |
| `IRQ_ENABLE` | Optional mask for completion interrupt generation |
| `IRQ_STATUS` | Optional interrupt cause/status, with documented clear behavior |

The design must define what happens if software attempts to start while the accelerator is busy. A reasonable baseline is to reject the new start request without corrupting the active operation and to expose the condition through a documented status/error behavior.

Software must not modify input operands while a computation is active. The RTL should either enforce this rule or clearly document the behavior of writes received during execution.

---

## 7. Hardware Implementation Requirements

The implementation should be written in synthesizable SystemVerilog and organized into modules with clear responsibilities.

| Suggested module | Responsibility |
|---|---|
| `axi_lite_master_adapter` | Optional; translates the existing processor memory interface to AXI4-Lite |
| `axi_lite_interconnect` / address decoder | Optional; routes transactions to the accelerator address range |
| `axi_lite_slave` | Implements AXI4-Lite register read/write transactions |
| `processing_element` | Signed INT8 multiply-accumulate and operand forwarding |
| `systolic_array_4x4` | Instantiates and connects the 16 PEs |
| `accelerator_controller` | Controls operand injection, array timing, completion, and result capture |
| `accelerator_registers` | Implements control, status, operand, and result registers |
| `matrix_accelerator_top` | Integrates the register interface, controller, and datapath |

Module names may change to match repository conventions. The responsibilities should remain separated.

### RTL quality expectations

- Use `logic` and explicit widths for internal signals.
- Use signed declarations and casts deliberately for arithmetic.
- Use nonblocking assignments for sequential logic.
- Separate combinational and sequential logic cleanly.
- Avoid inferred latches.
- Define reset behavior for all stateful elements.
- Keep the AXI protocol logic independent from the systolic datapath.
- Keep control logic separate from the PE arithmetic where practical.
- Parameterize reusable widths or dimensions where it improves clarity, but do not let parameterization expand the initial scope.
- Avoid unnecessary complexity in the first implementation.
- Ensure all synthesizable modules are compatible with the intended simulator and synthesis flow.

The RISC-V processor's RTL is not a deliverable for this project and should not be copied into a new implementation.

---

## 8. Software Integration

A small C driver and demonstration application should run on the existing RISC-V processor. All accelerator accesses must use the implemented memory-mapped interface.

The software flow should:

1. Define the accelerator base address and register offsets.
2. Initialize two 4×4 signed INT8 matrices.
3. Pack and write the four rows of matrix A and four rows of matrix B.
4. Clear any stale completion status.
5. Set the start bit.
6. Poll the busy/done status, or use an interrupt if the optional interrupt feature is implemented.
7. Read the sixteen signed INT32 result registers.
8. Compute the same matrix product in software.
9. Compare every hardware output element against the software reference.

The driver should provide small, clearly named functions such as:

```c
void accelerator_write_matrix_a(const int8_t a[4][4]);
void accelerator_write_matrix_b(const int8_t b[4][4]);
void accelerator_start(void);
int  accelerator_is_done(void);
void accelerator_read_result(int32_t c[4][4]);
```

These signatures are illustrative; adapt them to the existing software environment. The software must not access internal datapath signals or bypass the memory-mapped interface.

The demonstration should include at least one nontrivial signed test case and report whether all sixteen output elements match the software reference.

---

## 9. Verification and Testing

Verification is a core deliverable, not a final optional activity. Verification should be planned before implementation is complete, and each major module should be tested independently before full-system integration. The project should demonstrate a disciplined but appropriately scaled DV workflow.

### 9.0 Verification workflow

1. Extract observable requirements from the AXI, register-map, PE, array, and system specifications.
2. Create a verification plan that maps each requirement to one or more tests, assertions, or coverage points.
3. Develop tests alongside each RTL block rather than postponing verification until integration.
4. Run a fast directed regression after each meaningful change; run the broader regression before merging milestones.
5. For every bug, preserve a failing test, identify the root cause, fix the RTL or testbench, and confirm the regression passes.
6. Report what was tested and what remains untested. Never describe unmeasured coverage as complete.

### 9.0.1 Minimum testbench architecture

Use SystemVerilog testbenches with reusable tasks/functions and clear separation between stimulus, checking, and reference behavior. At minimum:

- An AXI-Lite master BFM or reusable tasks that can independently control AW, W, B, AR, and R handshakes.
- A scoreboard or transaction checker for register reads/writes and response behavior.
- An independent software-style matrix reference model; do not reuse the DUT's PE or array implementation as the checker.
- A configurable source of stalls/backpressure, including deterministic seeds for randomized runs.
- A top-level test that checks the complete accelerator transaction and result path.

A full UVM environment is not required. Avoid building a verification framework larger than the design being verified.

### 9.1 Verification layers

| Layer | Required checks |
|---|---|
| Processing element | Signed multiplication, accumulation, accumulator clear, reset, operand forwarding |
| Systolic array | Correct 4×4 result, operand skew/alignment, fill/drain timing, result capture |
| AXI4-Lite slave | Channel handshakes, independent AW/W acceptance, reads, writes, responses, backpressure |
| Register interface | Address decoding, byte strobes, access permissions, control/status semantics |
| Accelerator peripheral | Start, busy, done, repeated operations, operand/result storage |
| Processor integration | Software load/store access, adapter behavior, end-to-end result correctness |

### 9.2 Required test scenarios

At minimum, the verification environment should include:

- Zero matrices.
- Identity matrix multiplication.
- Positive and negative input values.
- Mixed-sign operands.
- INT8 minimum and maximum values (`-128` and `127`).
- Repeated computations with different operands.
- Reset before, during, and after computation.
- Start request while busy.
- Reads and writes to valid and invalid addresses.
- Partial writes using byte strobes.
- AW arriving before W.
- W arriving before AW.
- Independent read and write activity.
- Backpressure on every AXI4-Lite channel.
- Response-channel stalls.
- Correct completion and result stability after `DONE`.

### 9.3 Assertions, randomized stimulus, and coverage

Assertions are a required part of the project, but keep them focused on invariants that catch real bugs. At minimum, add assertions or equivalent checkers for:

- AXI VALID and payload stability while VALID is asserted and READY is low.
- No write response before both the write address and write data have been accepted.
- No read response before a read address has been accepted.
- No duplicate response for a single accepted transaction.
- Stable response payload while a response is stalled.
- `BUSY` and `DONE` behavior consistent with the documented state machine.
- No premature completion and no result changes after completion until a new operation/reset.

Use randomized backpressure on the AXI channels and randomized legal matrix operands. Keep tests reproducible by printing and recording the random seed. Directed tests remain necessary for specific corner cases; random stimulus supplements rather than replaces them.

Track functional coverage for the scenarios that matter, such as AW-before-W / W-before-AW / simultaneous acceptance, stalls on each channel, read/write overlap, byte-strobe patterns, valid/invalid addresses, reset phases, signed operand boundary classes, and repeated operations. Coverage may be implemented with covergroups if supported by the simulator, or with explicit counters and a summary if not. Do not make code-coverage closure or a commercial coverage tool a requirement.

### 9.4 Regression and debug expectations

- Provide one documented command or script that runs the core regression.
- Separate quick module tests from the longer integrated regression where practical.
- Print a clear PASS/FAIL summary and return a nonzero exit status on failure.
- Record simulator, version, command, and random seed for reproducibility.
- Save only representative waveforms; generated waveform databases should not dominate the repository.
- Document at least two meaningful bugs found during development, including the observed failure, root cause, fix, and regression test that prevents recurrence.

### 9.5 Verification completion criteria

The verification deliverable is complete when every required specification item is mapped to a test or assertion, all mandatory tests pass, the randomized regression is reproducible, and the coverage summary identifies which planned scenarios were exercised. Any exclusions or unsupported checks must be stated explicitly.

### Core functional completion criteria

The core implementation is considered functionally complete when:

- AXI4-Lite reads and writes work under randomized or directed backpressure.
- Independent AW and W arrival is handled correctly.
- The PE and array pass signed arithmetic tests.
- The register interface follows its documented semantics.
- The existing processor can write operands, start the accelerator, observe completion, and read results.
- The hardware result matches the software reference for the required test suite.
- Reset and repeated-operation tests pass without stale state or corrupted results.

---

## 10. Performance Evaluation

The project should measure whether the accelerator improves matrix multiplication performance relative to a software-only implementation on the same RISC-V processor.

### 10.1 Measurements

| Metric | Description |
|---|---|
| Software execution cycles | Cycles required by the software reference matrix multiplication |
| Accelerator execution latency | Cycles from accepted start request to completion |
| CPU configuration overhead | Cycles spent writing operands, starting the operation, polling, and reading results |
| End-to-end accelerated cycles | Total software-visible time for the accelerated operation |
| Throughput | Completed matrix operations or MAC operations per unit time |
| Speedup | Software execution time divided by end-to-end accelerated execution time |
| Resource utilization | Logic/register/DSP usage when synthesis reports are available |

Use a consistent cycle-counting method and the same input matrices for both implementations. Report both the accelerator's internal execution latency and the full software-visible cost; a fast datapath does not necessarily imply a faster end-to-end operation when register transfers dominate.

### 10.2 RTL implementation-quality evaluation

In addition to functional performance, produce a small implementation-quality report:

- Run an RTL linter (for example, Verilator lint mode or the available equivalent) and resolve meaningful warnings. Document any intentional suppressions.
- Run synthesis with an available tool (for example, Yosys) if the RTL and target flow are supported.
- Report cell/logic counts and sequential-state estimates from the actual tool output. If a technology library is available, include mapped area; otherwise do not label generic gate counts as silicon area.
- Report critical-path or timing estimates only when produced by a real timing flow with stated constraints. Explain that generic synthesis timing is not signoff timing.
- Inspect the synthesized structure for unintended latches, unexpectedly large memories/register banks, and arithmetic inference.

Do not spend the project trying to build a physical-design flow. A clean lint run and a reproducible synthesis report are the target; timing/area analysis is a stretch goal depending on available tools.

### 10.3 Reporting requirements

- Record the processor clock and any relevant simulation or synthesis configuration.
- Explain exactly which portions of execution are included in each performance measurement.
- Report measured values separately from theoretical estimates.
- Do not invent or assume benchmark results.
- Include tool names, versions, commands, constraints, and known limitations.
- If synthesis or timing tools are unavailable, state that the metric was not measured rather than estimating it.

A concise results table should be added after measurements have actually been collected. Include at least one short paragraph interpreting the results and identifying the largest bottleneck or tradeoff.

---

## 11. Project Milestones

| Milestone | Work | Completion criteria |
|---|---|---|
| 1. Processor and bus analysis | Inspect the existing processor's load/store interface and current memory map | Interface documented; adapter/bridge decision justified |
| 2. AXI4-Lite communication | Implement the required master adapter, slave interface, and address decode | Directed tests pass, including independent AW/W and backpressure |
| 3. Processing element | Implement and test one signed INT8 MAC PE | Arithmetic, reset, and forwarding tests pass |
| 4. Systolic array | Connect 16 PEs and implement operand scheduling | Standalone 4×4 multiplication tests pass |
| 5. Peripheral integration | Add register bank, controller, and result storage | Register-level accelerator test passes |
| 6. Software interface | Write C driver and demonstration application | Software can configure, start, and read the accelerator |
| 7. Full-system verification | Integrate with the existing RISC-V system and run end-to-end tests | Hardware results match the software reference |
| 8. Evaluation and documentation | Collect performance data and document architecture and verification | Reproducible results and complete project documentation |

---

## 12. Project Scope and Timeline

This project is designed around a **busy college student's winter break**, not a full-time engineering schedule. The target is a focused **4–6 week winter-break build**, followed by an optional, deliberately lightweight semester phase for polish and deeper evaluation. A complete, well-verified 4×4 accelerator is the goal; the project must not grow into a second processor, a generalized SoC, or a semester-long verification framework.

### 12.1 Winter-break core build: 4–6 weeks

Plan around approximately 8–12 focused hours per week on average. Some weeks may be lighter or heavier; the schedule is a guide, not a quota. If time becomes tight, cut optional work before cutting verification or documentation.

| Week | Priority | Expected exit criteria |
|---|---|---|
| 1 | Inspect the existing RISC-V memory interface; define bus integration, address map, architecture, and verification plan | Written interface contract and block diagram; minimal adapter decision justified; test plan started |
| 2 | Implement and verify AXI4-Lite register access | Reads/writes pass, AW/W independence works, backpressure and byte strobes are tested |
| 3 | Implement PE and 4×4 systolic datapath | PE tests pass; array matches independent reference for directed signed cases |
| 4 | Add controller, register bank, and peripheral integration | Peripheral-level tests pass; start/busy/done/reset/restart semantics work |
| 5 | Integrate with existing RISC-V system and add C driver/demo | Processor can configure, launch, and read results; end-to-end reference comparison passes |
| 6 (buffer) | Close verification gaps, run regression/lint, capture results, write docs/demo | Reproducible regression, verification summary, clean repo, recorded measurements |

If the processor integration takes longer than expected, preserve a verified peripheral-level demonstration and document the integration blocker precisely. Do not rewrite the CPU or spend the entire project debugging unrelated processor issues.

### 12.2 During-semester continuation: optional, 2–4 hours per week

After winter break, treat this as a small portfolio-maintenance project, not another course. Aim for one contained improvement every one or two weeks, and pause completely during exam-heavy periods. Good follow-on tasks include:

- Improve assertion coverage or add a few targeted randomized tests.
- Resolve lint warnings and improve regression automation.
- Run synthesis and interpret the resulting hardware structure.
- Improve timing/performance measurements and document bottlenecks.
- Polish architecture diagrams, waveforms, README, and a short demo video.
- Refactor only when there is a clear correctness or maintainability benefit.

Do not add a new major feature simply to keep the repository active. A finished, explainable design is stronger than a growing list of incomplete features.

### 12.3 Mandatory scope constraints

- Reuse the existing GT Silicon Jackets RISC-V processor; do not redesign or reimplement it.
- Implement only the AXI4-Lite communication path/adapter that the existing processor actually needs and the matrix accelerator peripheral.
- Keep the initial array fixed at 4×4, with signed INT8 inputs and signed INT32 accumulation.
- Keep the first AXI implementation to one outstanding transaction per direction if desired, but correctly support independent channels and backpressure.
- Use a compact SystemVerilog verification environment, not mandatory UVM.
- Make end-to-end processor integration the target, but keep a separately verified peripheral-level testbench so progress is not blocked by unrelated CPU issues.
- Do not make DMA, interrupts, larger matrices, multiple numeric formats, FPGA deployment, formal verification, or physical design mandatory.
- Prefer correctness, debug evidence, reproducibility, and clear tradeoff explanations over feature count.

### Minimum successful demonstration

The minimum successful project must show the complete hardware/software path:

1. A program running on the existing RISC-V processor writes matrix operands through AXI4-Lite.
2. The program starts the accelerator through its control register.
3. The accelerator computes the 4×4 matrix product.
4. Software observes completion and retrieves the sixteen results.
5. Software verifies every result against a reference implementation.

A polished end-to-end demonstration is more important than optional features.

---

## 13. Final Deliverables

The final project should include:

- [ ] Documented processor memory-interface analysis and AXI integration decision.
- [ ] AXI4-Lite communication infrastructure required by the existing processor.
- [ ] Synthesizable SystemVerilog RTL for the AXI4-Lite peripheral.
- [ ] 4×4 systolic array implementation.
- [ ] Reusable processing element module(s).
- [ ] Accelerator controller and memory-mapped register interface.
- [ ] RISC-V C driver and demonstration application.
- [ ] Self-checking SystemVerilog testbenches with an independent reference model.
- [ ] AXI/control assertions and a functional coverage summary (covergroups or explicit counters).
- [ ] A repeatable regression script with recorded simulator/version/seed and clear PASS/FAIL output.
- [ ] Simulation logs, representative waveforms, and at least two documented debug/root-cause examples.
- [ ] Architecture, register-map, and requirements-based verification-plan documentation.
- [ ] Lint report and, where supported, a reproducible synthesis/resource report.
- [ ] Performance comparison with the software-only implementation, including configuration overhead.
- [ ] A concise final engineering summary explaining design decisions, limitations, results, and what would be improved next.

**The existing RISC-V processor is an integration dependency, not a deliverable.** Existing processor files should be reused and modified only as necessary for system integration.

---

## 14. Optional Extensions (Only After the Core Is Done)

These are deliberately non-mandatory. Choose at most one based on what the core project reveals and what time remains:

- FPGA deployment if a board and working toolchain are readily available.
- Interrupt-driven completion if it adds meaningful integration value.
- A modest parameterization of array dimensions, with regression updates.
- A small formal-property exercise for a limited AXI or control invariant, if tools are accessible.
- A second operand-loading strategy or simple performance optimization, backed by measurements.

Do not add DMA, larger matrix tiling, multiple data formats, UVM, or physical design unless the core project is already complete and there is a compelling reason. These are not expected for this project.

---

## 15. Engineering References

The implementation should use the official specifications and documentation relevant to the selected toolchain and integration environment:

- Arm AMBA AXI and ACE Protocol Specification, AXI4-Lite interface requirements.
- SystemVerilog language reference and the documentation for the selected simulator.
- Existing GT Silicon Jackets processor RTL, memory-interface documentation, and system test environment.

Record the exact specification revisions and tool versions used during implementation in the final project documentation.

---

## Definition of Done

The core project is complete when the existing RISC-V processor can reliably access the accelerator through the implemented memory-mapped AXI4-Lite path, configure and execute a 4×4 signed INT8 matrix multiplication, retrieve signed INT32 results, and pass a self-checking end-to-end comparison against an independent software reference implementation.

The portfolio-quality project is complete when that functional result is supported by a documented microarchitecture, a requirements-based verification plan, meaningful protocol/control assertions, reproducible directed and randomized regressions, a functional coverage summary, lint results, and measured performance data. Include synthesis/resource results when the available toolchain supports them. Document limitations honestly.

No implementation, simulation, verification, benchmark, coverage, lint, or synthesis result should be described as completed until it has actually been performed.
