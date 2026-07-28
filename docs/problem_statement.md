# Problem Statement: Design and Synthesize a 32-bit RISC Processor

**Course:** Computer Organization and Architecture Laboratory  
**Institution:** Indian Institute of Technology Kharagpur, Department of Computer Science and Engineering  
**Semester:** Autumn 2025

---

## Objective

Design, implement, and synthesize a 32-bit RISC-like processor in Verilog. The processor must be
fully functional on an FPGA (Nexys4 DDR / Nexys A7) and capable of autonomously executing
programs loaded from on-chip BRAM.

---

## Processor Specifications

### Register Set
- Sixteen 32-bit general-purpose registers R0–R15, organized as a register bank with two read
  ports and one write port.
- R0 is hardwired to zero (read-only).
- A 32-bit Stack Pointer (SP), used by CALL/RET.
- A 32-bit Program Counter (PC).

### Memory Model
- Byte-addressable with a 32-bit address space.
- All loads and stores operate on 32-bit aligned words.
- Instruction memory and data memory are implemented using FPGA Block RAM (BRAM).
  Register arrays are not permitted for memory implementation.

### Addressing Modes
- Register addressing
- Immediate addressing
- Base + offset addressing (for LD/ST, using any GPR as base)
- PC-relative addressing (for branches)
- Indirect addressing

---

## Instruction Set Architecture (ISA)

### Arithmetic and Logic Instructions
All R-type ALU operations share opcode `000000`; the specific operation is selected by a 6-bit
`funct` field.

| Instruction | Type   | Operation                                  |
|-------------|--------|--------------------------------------------|
| ADD         | R-type | `Rd ← Rs + Rt`                            |
| SUB         | R-type | `Rd ← Rs − Rt`                            |
| AND         | R-type | `Rd ← Rs & Rt`                            |
| OR          | R-type | `Rd ← Rs \| Rt`                           |
| XOR         | R-type | `Rd ← Rs ⊕ Rt`                            |
| NOR         | R-type | `Rd ← ~(Rs \| Rt)`                        |
| NOT         | R-type | `Rd ← ~Rs`                                |
| SLT         | R-type | `Rd ← (Rs < Rt) ? 1 : 0`                  |
| SGT         | R-type | `Rd ← (Rs > Rt) ? 1 : 0`                  |
| SL          | R-type | `Rd ← Rs << Rt[4:0]`                      |
| SRL         | R-type | `Rd ← Rs >> Rt[4:0]` (logical)            |
| SRA         | R-type | `Rd ← Rs >>> Rt[4:0]` (arithmetic)        |
| INC         | R-type | `Rd ← Rs + 1`                             |
| DEC         | R-type | `Rd ← Rs − 1`                             |
| HAM         | R-type | `Rd ← popcount(Rs)`                       |
| MOVE        | R-type | `Rd ← Rs`                                 |
| CMOV        | R-type | `Rd ← (Rs < Rt) ? Rs : Rt`                |

Immediate variants (ADDI, SUBI, ANDI, ORI, XORI, NORI, SLTI, SGTI, SLAI, SRLI, SRAI,
INCI, DECI, NOTI, HAMI) use I-type encoding with a 16-bit immediate. Arithmetic immediates
are sign-extended; logical immediates (ANDI, ORI, XORI, NORI) are zero-extended.

**LUI** (Load Upper Immediate): `Rd ← {imm[15:0], 16'b0}`

### Load and Store
| Instruction | Encoding | Operation                                |
|-------------|----------|------------------------------------------|
| LD          | I-type   | `Rt ← Mem[Rs + sign_ext(imm)]`          |
| ST          | I-type   | `Mem[Rs + sign_ext(imm)] ← Rt`          |

### Branch Instructions (PC-Relative)
| Instruction | Condition                         |
|-------------|-----------------------------------|
| BZ          | Branch if register == 0           |
| BMI         | Branch if register < 0            |
| BPL         | Branch if register > 0            |
| BR          | Unconditional branch              |

All branches compute target as `PC + sign_ext(imm)`.

### Jump, Call, and Return
| Instruction | Operation                                               |
|-------------|---------------------------------------------------------|
| BR (J-type) | `PC ← {PC[31:28], target[25:0], 2'b00}`                |
| CALL        | Push PC+4 to stack; jump to target                      |
| RET         | Pop return address from stack into PC                   |

### Program Control
| Instruction | Operation                              |
|-------------|----------------------------------------|
| NOP         | No operation                           |
| HALT        | Stall PC until INT input is asserted   |

---

## Instruction Encoding Formats

# Instruction Encoding Formats

## R-Type

| 31:26 | 25:21 | 20:16 | 15:11 | 10:6 | 5:0 |
|:-----:|:-----:|:-----:|:-----:|:----:|:---:|
| opcode | rs | rt | rd | don't care | funct |

---

## I-Type

| 31:26 | 25:21 | 20:16 | 15:0 |
|:-----:|:-----:|:-----:|:----:|
| opcode | rs | rt | immediate (16-bit) |

---

## J-Type

| 31:26 | 25:0 |
|:-----:|:----:|
| opcode | target (26-bit) |

---

## Implementation Milestones

The project was developed incrementally across four milestones:

### Milestone 1 — ALU Design
Design and verify a 32-bit ALU supporting all operations in the ISA. Each functional unit
(arithmetic, logic, shift, comparator, Hamming weight) is implemented as a separate structural
submodule. A testbench validates all 16 ALU operations.

### Milestone 2 — ISA Encoding and Datapath Design
Define the full instruction encoding. Design the single/multi-cycle datapath schematic and the
hardwired control unit. Produce an RTL micro-operation table for representative instructions
(ADD, ADDI, LD, ST, BMI, MOVE, CALL, RET) with corresponding control signals.

### Milestone 3 — Memory System on FPGA
Implement the data memory using FPGA Block RAM (BRAM). Demonstrate LD and ST
instructions via a switch-controlled interface on the Nexys A7 board:
- 16 switches encode instruction fields (opcode, register addresses, offset).
- Two buttons: one for reset, one for single-step execution.
- Multiplexed LED output displays upper/lower 16 bits of a 32-bit register.
- Register file and data memory are pre-loaded with known initial values.

### Milestone 4 — Autonomous Program Execution
Integrate instruction memory (BRAM ROM loaded from a `.coe` file) with the processor.
A single reset button press starts the processor running at 100 MHz. The control FSM
transitions from RUN → IDLE upon encountering a HALT instruction. The final result is
displayed on LEDs.

---

## Test Programs

The following programs were implemented in the custom assembly language, hand-assembled into
machine code (with the help of `programs/assembler.py`), and tested on-FPGA:

1. **Booth's Multiplication Algorithm** — Multiply two 16-bit signed integers using the
   radix-2 Booth algorithm, producing a 32-bit signed product.

2. **Hamming Weight Summation** — Compute the total Hamming weight (popcount) of a
   sequence of integers stored in data memory.

---

## Target Hardware

- **Board:** Digilent Nexys4 DDR / Nexys A7-100T
- **FPGA:** Xilinx Artix-7 (XC7A100T)
- **Clock:** 100 MHz system clock
- **Toolchain:** Xilinx Vivado Design Suite