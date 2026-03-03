# Complete CPU Design: From Beginner to Advanced
### A University-Level Computer Engineering Course

---

## TABLE OF CONTENTS

1. What is a CPU and the Fetch-Decode-Execute Cycle
2. Basic CPU Structure: Registers, ALU, Control Unit
3. Internal Buses: Data, Address, and Control Bus
4. Instruction Execution Cycle with Detailed Example
5. CPU Architectures: Von Neumann, Harvard, Modified Harvard
6. Datapath Design and Data Flow
7. Types of CPU Design: Single-Cycle, Multi-Cycle, Pipelined
8. Advanced Concepts: RISC vs CISC, Clock, Flags Register
9. CPU Design Abstraction Levels
10. Hardware Implementation: Logic Gates, Flip-Flops, Adders, Register Design

---

# SECTION 1: WHAT IS A CPU AND THE FETCH-DECODE-EXECUTE CYCLE

## 1.1 What is a CPU?

A **Central Processing Unit (CPU)** is the primary hardware component of a computer responsible for executing program instructions. It is often called the "brain" of the computer — though a more precise engineering description is:

> A CPU is a finite-state sequential digital machine that reads instructions from memory, decodes their binary encoding, and performs arithmetic, logical, data-movement, or control-flow operations on data, updating system state at each clock cycle.

Modern CPUs are fabricated on silicon using billions of transistors etched at nanometer scale. Despite their complexity, every CPU — from the Intel 8085 to the Apple M4 — obeys the same fundamental operational loop.

### Why Does a CPU Exist?

Computers operate on programs stored in memory as sequences of binary numbers called **instructions**. The CPU's job is to:

1. **Fetch** those instructions from memory
2. **Decode** what each instruction means
3. **Execute** the operation specified

This three-step loop is called the **Fetch-Decode-Execute (FDE) Cycle**, and it runs billions of times per second in modern processors.

---

## 1.2 The Fetch-Decode-Execute Cycle

The FDE cycle is the heartbeat of every CPU. Let's examine each phase in exhaustive detail.

```
┌─────────────────────────────────────────────────────────────────┐
│                   FETCH-DECODE-EXECUTE CYCLE                    │
│                                                                 │
│   ┌─────────┐       ┌─────────┐       ┌─────────┐              │
│   │  FETCH  │──────▶│ DECODE  │──────▶│ EXECUTE │              │
│   └─────────┘       └─────────┘       └─────────┘              │
│        │                                    │                   │
│        └────────────────────────────────────┘                   │
│                  (Loop continues forever)                       │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 1: FETCH

**Goal:** Retrieve the next instruction from memory.

**What happens:**

1. The **Program Counter (PC)** holds the memory address of the next instruction to be fetched.
2. The CPU places the PC's value onto the **Address Bus**.
3. A memory read signal is sent on the **Control Bus**.
4. Memory places the instruction's binary data onto the **Data Bus**.
5. The CPU reads the instruction from the Data Bus into the **Instruction Register (IR)**.
6. The PC is **incremented** to point to the next instruction.

```
Memory
┌──────────────────────────────┐
│ Address  │  Instruction      │
│──────────┼───────────────────│
│ 0x2000   │  10111110  ◀──── PC = 0x2000 (current fetch)
│ 0x2001   │  00110101         │
│ 0x2002   │  11001010         │
│ 0x2003   │  00000000         │
└──────────────────────────────┘
           │ (instruction data flows via Data Bus to IR)
           ▼
      IR ← 10111110
      PC ← 0x2001  (auto-incremented after fetch)
```

**Key register involved:** Program Counter (PC)
**Key operation:** Memory Read (MR signal active)

---

### Phase 2: DECODE

**Goal:** Interpret what the fetched binary instruction means.

The instruction stored in IR is a binary number. The **Control Unit (CU)** must decode this number to determine:
- What **operation** to perform (e.g., ADD, MOV, JMP)
- What **operands** are involved (registers, memory addresses, immediate values)
- What **control signals** to generate

**Example Decoding (Intel 8085 instruction set):**

The byte `10111110` in binary:

```
Binary:  1 0 1 1 1 1 1 0
         ─────── ───────
         Bits 7-3        Bits 2-0
         = MOV opcode    = Source register (M = memory/HL pair)
```

The 8085 instruction `MVI A, 35H` encodes as:
```
0011 1110  (3E hex) → "Move Immediate into Accumulator"
0011 0101  (35 hex) → Operand: the value 53 decimal
```

The Control Unit contains a **combinational logic decoder** (essentially a large demultiplexer/lookup table implemented in hardware) that maps instruction bits to a set of internal control signals.

---

### Phase 3: EXECUTE

**Goal:** Carry out the decoded operation.

Execution varies depending on the instruction type:

| Instruction Type | Execute Action |
|-----------------|----------------|
| Arithmetic (ADD) | ALU performs addition, result → register |
| Data Move (MOV) | Data copied from source to destination |
| Memory Write (STA) | Data bus carries value to memory address |
| Jump (JMP) | PC is loaded with new target address |
| Comparison (CMP) | ALU subtracts, updates flags (no write-back) |

**After execution**, control returns to FETCH, and the cycle repeats with the next instruction (now pointed to by the updated PC).

---

### The Complete FDE Cycle Timing Diagram

```
Clock:  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐
        │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │
        ┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──

T:      T1    T2    T3    T4    T5    T6    T1    T2

Phase:  ├────FETCH────┤├──DECODE──┤├────EXECUTE────┤├─FETCH

PC:     0x2000       →unchanged  →unchanged        0x2001

IR:     ─────────────▶ holds "MVI A,35"

ALU:                              ▶ active (if needed)
```

---

### Real-World Relevance

In the **Intel 8085** (an 8-bit microprocessor from 1976), one complete instruction cycle takes between 4 to 18 clock cycles (T-states), depending on the instruction. At 3 MHz clock speed:

```
Period of 1 clock cycle = 1 / 3,000,000 Hz = 333 nanoseconds
One 4 T-state instruction = 4 × 333 ns = 1.33 microseconds
MIPS (approx) = 3 MHz / 4 avg T-states = ~750,000 instructions/sec = 0.75 MIPS
```

In a modern **Apple M4** at 4.4 GHz with out-of-order superscalar execution:
```
Period = 1/4,400,000,000 = 0.227 nanoseconds per cycle
With 4-wide issue: ~4 instructions/cycle × 4.4 GHz ≈ 17.6 BIPS (billion instructions/sec)
```

The fundamental FDE loop is the same — but the engineering sophistication is dramatically different.

---

# SECTION 2: BASIC CPU STRUCTURE — REGISTERS, ALU, CONTROL UNIT

## 2.1 Overview of CPU Internal Structure

A CPU's internals can be divided into three main functional units:

```
┌─────────────────────────────────────────────────────────┐
│                        CPU                              │
│                                                         │
│  ┌────────────────┐   ┌────────────────────────────┐   │
│  │  CONTROL UNIT  │   │       REGISTER FILE         │   │
│  │                │   │  PC │ IR │ A │ B │ C │ ...  │   │
│  │  Instruction   │   └────────────┬───────────────┘   │
│  │  Decoder       │                │                   │
│  │                │   ┌────────────▼───────────────┐   │
│  │  Sequencer     │──▶│    ARITHMETIC LOGIC UNIT    │   │
│  │                │   │    (ALU)                    │   │
│  │  Control Signal│   │    ADD/SUB/AND/OR/XOR/NOT   │   │
│  │  Generator     │   └────────────────────────────┘   │
│  └────────────────┘                                     │
└─────────────────────────────────────────────────────────┘
```

---

## 2.2 Registers

A **register** is a small, extremely fast storage element built from **D flip-flops** directly inside the CPU. Registers are the CPU's "working memory" — the scratchpad it uses during computation.

Unlike RAM (which is separate and slow), registers are located on the same silicon die as the CPU logic and can be read or written in a **single clock cycle**.

### Types of Registers

#### 2.2.1 General-Purpose Registers (GPRs)

Used to temporarily hold operands and results during computation.

**Intel 8085 GPRs:**
```
┌────┬────┬────┬────┬────┬────┬────┐
│ A  │ B  │ C  │ D  │ E  │ H  │ L  │
│ 8b │ 8b │ 8b │ 8b │ 8b │ 8b │ 8b │
└────┴────┴────┴────┴────┴────┴────┘
     ├────BC────┤├────DE────┤├────HL────┤   (16-bit pairs)
```

**x86-64 (modern) GPRs:**
```
64-bit: RAX  RBX  RCX  RDX  RSI  RDI  RSP  RBP  R8–R15
32-bit: EAX  EBX  ECX  EDX  ...         (lower 32 bits of 64-bit registers)
16-bit: AX   BX   CX   DX   ...         (lower 16 bits)
 8-bit: AL/AH  BL/BH  ...               (lower/upper 8 bits)
```

#### 2.2.2 Special-Purpose Registers

| Register | Full Name | Width | Function |
|----------|-----------|-------|----------|
| PC | Program Counter | 16-bit (8085) / 64-bit (x86-64) | Holds address of next instruction |
| SP | Stack Pointer | 16/64-bit | Points to top of stack in memory |
| IR | Instruction Register | 8/32-bit | Holds currently fetched instruction |
| MAR | Memory Address Register | 16-bit | Holds memory address for read/write |
| MDR/MBR | Memory Data Register / Memory Buffer Register | 8/16-bit | Holds data being read/written to memory |
| PSW/FLAGS | Program Status Word / Flags | 8/16-bit | Holds condition codes (Z, S, CY, P, AC) |

#### 2.2.3 The Program Counter in Detail

The PC is perhaps the most critical register. It acts as a pointer into program memory.

```
Normal execution (sequential):
  Before fetch: PC = 0x2005
  During fetch:  Address Bus ← 0x2005, read instruction
  After fetch:   PC = PC + instruction_length = 0x2006

Jump instruction (e.g., JMP 0x3000):
  Execute phase: PC ← 0x3000    (not PC+1, but the target address)
  Next fetch:    fetches from 0x3000
```

**Internal register hardware (8-bit register using D flip-flops):**

```
       D7   D6   D5   D4   D3   D2   D1   D0     ← Data In
       │    │    │    │    │    │    │    │
     ┌─┴──┐┌─┴──┐┌─┴──┐┌─┴──┐┌─┴──┐┌─┴──┐┌─┴──┐┌─┴──┐
     │ FF ││ FF ││ FF ││ FF ││ FF ││ FF ││ FF ││ FF │   ← 8 D flip-flops
     └─┬──┘└─┬──┘└─┬──┘└─┬──┘└─┬──┘└─┬──┘└─┬──┘└─┬──┘
       │    │    │    │    │    │    │    │
       Q7   Q6   Q5   Q4   Q3   Q2   Q1   Q0     ← Data Out
       └────────────────────────────────────── CLK (all triggered together)
```

---

## 2.3 The Arithmetic Logic Unit (ALU)

The ALU is the computational engine of the CPU. It is a **combinational circuit** (no clocking — output is purely a function of current inputs) that performs:

### ALU Operations

```
┌─────────────────────────────────────────────┐
│                    ALU                      │
│                                             │
│   Input A ──▶ ┌─────────────────────┐       │
│               │   Operation Select  │──▶ Result
│   Input B ──▶ │   000 = ADD         │       │
│               │   001 = SUB         │──▶ Flags (Z,S,CY,P)
│   OpCode ──▶  │   010 = AND         │       │
│               │   011 = OR          │       │
│               │   100 = XOR         │       │
│               │   101 = NOT (A)     │       │
│               │   110 = SHL         │       │
│               │   111 = SHR         │       │
│               └─────────────────────┘       │
└─────────────────────────────────────────────┘
```

### Mathematical Example: 8-bit Addition in ALU

**ADD A, B (Add register B to Accumulator A)**

```
A = 0110 1001 = 0x69 = 105 decimal
B = 0010 1101 = 0x2D =  45 decimal

Carry:  0 1 1 0 1 0 0 1
A:      0 1 1 0 1 0 0 1
B:      0 0 1 0 1 1 0 1
        ─────────────────
Sum:    1 0 0 1 0 1 1 0  = 0x96 = 150 decimal

Flags after ADD:
  Zero (Z)  = 0  (result ≠ 0)
  Sign (S)  = 1  (bit 7 = 1, result is negative in 2's complement)
  Carry(CY) = 0  (no carry out of bit 7)
  Parity(P) = 1  (result has even number of 1 bits: 1001 0110 → four 1s)
  AuxCarry  = 0  (no carry from bit 3 to bit 4)
```

### ALU Flag Generation Logic

Each flag has specific combinational logic:

```
Zero Flag:     Z = NOR(R7, R6, R5, R4, R3, R2, R1, R0)
               (Z=1 only if ALL result bits are 0)

Sign Flag:     S = R7
               (S = most significant bit of result)

Carry Flag:    CY = carry_out from bit 7 of adder
               (Generated by the ripple carry adder's final carry)

Parity Flag:   P = XNOR(R7, R6, R5, R4, R3, R2, R1, R0)
               (P=1 if even number of 1s in result)

Aux Carry:     AC = carry_out from bit 3 to bit 4
               (Used for BCD arithmetic correction)
```

---

## 2.4 The Control Unit (CU)

The Control Unit is the "conductor" of the CPU. It doesn't process data itself — instead, it orchestrates all other components by generating the right **control signals** at the right **time** in the right **sequence**.

### Control Unit Functions

1. **Decode** the instruction in IR into operational meaning
2. **Generate** control signals to route data and activate functional units
3. **Sequence** operations in the correct temporal order
4. **Handle** interrupts, exceptions, and special conditions

### Types of Control Units

**Type 1: Hardwired Control Unit**

Logic is implemented directly in combinational and sequential circuits. Fast, but inflexible. Used in RISC processors.

```
Instruction Register (IR)
         │
         ▼
  ┌──────────────────────────────────────┐
  │     INSTRUCTION DECODER              │
  │  (Combinational logic/ROM lookup)    │
  │                                      │
  │  IR bits ──▶ Operation type bits     │
  └──────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────┐
  │     CONTROL SIGNAL GENERATOR         │
  │  (State machine + combinational)     │
  │                                      │
  │  Produces signals:                   │
  │  PCout, MARin, MEMread, IRin,        │
  │  ALUop, Yin, Zout, Rin, Rout, ...   │
  └──────────────────────────────────────┘
```

**Type 2: Microprogrammed Control Unit**

Each machine instruction is implemented as a small program (microprogram) stored in a **control store** (small ROM/RAM inside the CPU). The CU has its own internal micro-PC that sequences through microinstructions.

```
  IR (opcode field)
        │
        ▼
  ┌───────────────────┐
  │  Mapping ROM      │  → Maps opcode to starting address in Control Store
  └───────────────────┘
        │
        ▼
  ┌─────────────────────────────────────────────────────────┐
  │                  CONTROL STORE (ROM)                    │
  │  Addr │ PCout │ MARin │ MEMrd │ IRin │ ALUadd │ ...    │
  │  0000 │   1   │   1   │   0   │   0  │   0    │        │  ← Fetch step 1
  │  0001 │   0   │   0   │   1   │   0  │   0    │        │  ← Fetch step 2
  │  0010 │   0   │   0   │   0   │   1  │   0    │        │  ← Fetch step 3
  │  ...  │  ...  │  ...  │  ...  │  ... │  ...   │        │
  └─────────────────────────────────────────────────────────┘
```

The Intel 8085 uses a **hardwired** control unit. The Intel x86 family from the 286 onward uses a **microprogrammed** approach (with hardwired fast-path for common instructions in modern designs).

---

# SECTION 3: INTERNAL BUSES — DATA, ADDRESS, AND CONTROL BUS

## 3.1 What is a Bus?

A **bus** is a shared communication pathway — a collection of parallel electrical conductors (wires/traces on silicon) that carry signals between CPU components or between the CPU and external devices.

Buses are characterized by:
- **Width** (number of bits carried in parallel)
- **Direction** (unidirectional or bidirectional)
- **Speed** (clock frequency and protocol)

## 3.2 The Three Bus Types

```
┌──────────────────────────────────────────────────────────────────┐
│                      SYSTEM BUS ARCHITECTURE                     │
│                                                                  │
│   CPU                                   Memory                  │
│  ┌───────────┐    ADDRESS BUS (16-bit)   ┌────────────────┐      │
│  │           │──────────────────────────▶│                │      │
│  │           │    DATA BUS (8/16-bit)    │                │      │
│  │           │◀─────────────────────────▶│                │      │
│  │           │    CONTROL BUS            │                │      │
│  │           │──────────────────────────▶│                │      │
│  └───────────┘                           └────────────────┘      │
│                                                                  │
│  Each bus is a group of parallel wires:                          │
│  Address bus: A0, A1, A2, ... A15  (16 wires)                   │
│  Data bus:    D0, D1, D2, ... D7   (8 wires in 8085)            │
│  Control bus: RD#, WR#, IO/M#, ALE, INTR, INTA# ...            │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3.3 The Address Bus

**Purpose:** Specifies WHICH memory location or I/O port the CPU wants to communicate with.

**Key properties:**
- **Unidirectional:** Always flows FROM CPU TO memory/peripherals
- **Width determines addressable memory:**
  ```
  Address bus width = N bits
  Addressable locations = 2^N

  8085: N=16 → 2^16 = 65,536 locations = 64 KB
  8086: N=20 → 2^20 = 1,048,576 locations = 1 MB
  x86-64: N=48 (physical) → 2^48 = 256 TB addressable
  ```

**Address Decoding:**

When the CPU outputs an address, memory chips need to determine if that address falls within THEIR range. This is done with **address decoding logic:**

```
Example: 8085 system with:
  - ROM at addresses 0x0000–0x07FF (2 KB)
  - RAM at addresses 0x2000–0x27FF (2 KB)

Address bus (A15–A0):
  For ROM: A15=0, A14=0, A13=0, A12=0, A11=0  → ROM enabled (CS# = 0)
  For RAM: A15=0, A14=0, A13=1, A12=0, A11=0  → RAM enabled

Decoder logic:
  ROM_CS# = NOT(A15) AND NOT(A14) AND NOT(A13) AND NOT(A12) AND NOT(A11)
  RAM_CS# = NOT(A15) AND NOT(A14) AND A13 AND NOT(A12) AND NOT(A11)
```

---

## 3.4 The Data Bus

**Purpose:** Carries the actual DATA being transferred (instructions or data values).

**Key properties:**
- **Bidirectional:** Flows CPU→Memory (write) or Memory→CPU (read)
- **Width = data transfer granularity:**
  ```
  8-bit data bus (8085):  transfers 1 byte per operation
  16-bit data bus (8086): transfers 2 bytes per operation
  64-bit data bus (modern): transfers 8 bytes per operation
  ```

**Bus Turnaround (Bidirectional Control):**

Since the data bus is bidirectional, it uses **tri-state buffers** to avoid signal conflicts:

```
           ┌──────────┐
CPU side:  │ Tri-state │──────── D0 (shared line) ────── Memory side
           │  buffer  │
           └──────────┘
                │
           OE (Output Enable)

  OE = 1: Buffer drives the line (CPU is writing)
  OE = 0: Buffer in high-impedance (Z state) — line is "released"
          Memory can now drive the line (CPU is reading)
```

---

## 3.5 The Control Bus

**Purpose:** Carries timing and control signals that coordinate bus operations.

**Control signals in Intel 8085:**

| Signal | Direction | Function |
|--------|-----------|----------|
| RD# (active low) | CPU → Memory | CPU requests a READ from memory |
| WR# (active low) | CPU → Memory | CPU requests a WRITE to memory |
| IO/M# | CPU → Memory | 0 = Memory operation, 1 = I/O operation |
| ALE | CPU → Memory | Address Latch Enable: valid address on bus |
| READY | Memory → CPU | Memory signals it's ready (inserted wait states if 0) |
| INTR | Peripheral → CPU | Interrupt request |
| INTA# | CPU → Peripheral | Interrupt acknowledge |
| RESET | External → CPU | System reset |
| CLK | Crystal → CPU | System clock signal |

**Complete Read Operation Timing (8085):**

```
Clock:  ┌──┐  ┌──┐  ┌──┐  ┌──┐
        │  │  │  │  │  │  │  │
        ┘  └──┘  └──┘  └──┘  └──
T:      T1    T2    T3

ALE:    ┌──┐
        │  │
        ┘  └──────────────────────     High only during T1

Address:├──────────────────────────── Valid address (A15-A0) on bus from T1

RD#:         ┌─────────────┐
     ─────────┘             └─────     Goes LOW during T2-T3

Data:                       ├──────   Valid data available by T3 end
                            │
                      CPU latches data
```

**The 8085 Address/Data Multiplexing:**

The 8085 uses a clever trick to save pins: the lower 8 address bits (A7–A0) and the data bus (D7–D0) share the **same physical pins** (AD7–AD0). They are separated in time:

```
T1: AD7-AD0 carry LOWER ADDRESS BITS → ALE pulse → external latch captures address
T2-T3: AD7-AD0 become DATA BUS
```

This multiplexing requires an external 8-bit latch (74LS373) to hold the lower address bits.

---

## 3.6 Internal CPU Buses

Inside the CPU itself, there are also internal buses connecting registers, ALU, and control unit:

```
┌─────────────────────────────────────────────────────────────┐
│                     INTERNAL CPU BUS                        │
│                                                             │
│  ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐         │
│  │ A   │   │ B   │   │ C   │   │ D   │   │ TMP │  ← Temp  │
│  └──┬──┘   └──┬──┘   └──┬──┘   └──┬──┘   └──┬──┘  register│
│     │         │         │         │         │             │
│  ───┴─────────┴─────────┴─────────┴─────────┴──────────── │
│                         INTERNAL BUS (8-bit)               │
│  ───┬─────────────────────────┬──────────────────────────── │
│     │                         │                            │
│  ┌──┴──────────────────────┐  │                            │
│  │         ALU             │  │                            │
│  │  (Input A from TMP,     │  │                            │
│  │   Input B from bus)     │──┘ → Result to Accumulator   │
│  └─────────────────────────┘                               │
└─────────────────────────────────────────────────────────────┘
```

Each register connects to the internal bus through **tri-state buffers** controlled by the Control Unit. At any moment, only ONE register may drive the bus (its output buffer is enabled), and ONE register may read the bus (its load signal is active).

---

# SECTION 4: INSTRUCTION EXECUTION CYCLE WITH DETAILED EXAMPLE

## 4.1 Machine Cycles vs. T-States

Before a detailed example, we must distinguish two levels of timing:

- **T-State (T):** One clock period. The smallest unit of CPU timing.
- **Machine Cycle (M):** A group of T-states that accomplishes one bus operation (memory read, memory write, I/O read, etc.)
- **Instruction Cycle:** All the machine cycles needed to complete one instruction.

```
1 Instruction Cycle = 1 or more Machine Cycles
1 Machine Cycle = 3 to 6 T-States
```

**8085 Machine Cycle Types:**

| Machine Cycle | Abbrev | Purpose | T-States |
|---------------|--------|---------|----------|
| Op-code Fetch | OF | Read instruction opcode | 4 |
| Memory Read | MR | Read data from memory | 3 |
| Memory Write | MW | Write data to memory | 3 |
| I/O Read | IOR | Read from I/O port | 3 |
| I/O Write | IOW | Write to I/O port | 3 |

---

## 4.2 Detailed Example: MVI A, 35H (Move Immediate to Accumulator)

This instruction loads the value 0x35 (53 decimal) into Register A.

**Machine code in memory:**
```
Address  │ Content (Hex) │ Binary      │ Meaning
─────────┼───────────────┼─────────────┼─────────────────────────
0x2000   │     3E        │ 0011 1110   │ MVI A opcode
0x2001   │     35        │ 0011 0101   │ Operand: value 53 decimal
```

**Instruction takes: 2 Machine Cycles, 7 T-States total**
- M1 (Opcode Fetch): 4 T-states
- M2 (Memory Read for operand): 3 T-states

---

### M1: Opcode Fetch (T1–T4)

**T1: Address Output + ALE**
```
Action:
  MAR ← PC              (load address register from PC = 0x2000)
  Address Bus ← 0x2000  (put address on bus)
  ALE ← 1               (pulse ALE to tell latch to capture address)
  PC ← PC + 1           (increment PC to 0x2001)

Bus state:
  AD7-AD0: 00 (lower byte of 0x2000)
  A15-A8 : 20 (upper byte of 0x2000)
  ALE    : HIGH
  IO/M#  : LOW (memory operation)
```

**T2: Initiate Memory Read**
```
Action:
  RD# ← 0          (assert read signal to memory)
  ALE ← 0          (ALE goes low, latch has captured lower address)

Bus state:
  AD7-AD0: HIGH-Z (transitioning from address to data mode)
  RD#    : LOW
```

**T3: Wait state check (READY)**
```
Action:
  If READY = LOW (slow memory): insert T3 wait state, stay here
  If READY = HIGH: proceed to T3 data capture
  
  Memory drives data 0x3E onto AD7-AD0
  CPU samples data on rising edge of T3 clock
```

**T4: Opcode Decode and Pipeline**
```
Action:
  IR ← 0x3E           (load opcode into Instruction Register)
  RD# ← 1             (deassert read)
  Decode 0x3E → "MVI A": prepare for next memory read of operand
  
  Control Unit generates: "next M-cycle is Memory Read"
```

---

### M2: Memory Read (Operand Fetch) (T5–T7)

**T5 (=T1 of M2): Address Output**
```
Action:
  Address Bus ← PC = 0x2001   (address of operand)
  ALE ← 1
  PC ← PC + 1 = 0x2002        (PC now points to instruction AFTER MVI A,35H)
```

**T6 (=T2 of M2): Initiate Read**
```
Action:
  RD# ← 0     (assert read)
  IO/M# ← 0   (memory access)
```

**T7 (=T3 of M2): Data Capture**
```
Action:
  Data bus = 0x35   (memory puts value on bus)
  A ← 0x35          (Control Unit routes data into Accumulator)
  RD# ← 1           (deassert read)
  Instruction complete!
```

---

### Complete Timing Diagram

```
T-State:  T1      T2      T3      T4      T5      T6      T7
          (──M1──────────────────────)(──M2────────────────)

CLK:    ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐
        │  │  │  │  │  │  │  │  │  │  │  │  │  │
        ┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──

ALE:    ┌─┐              ┌─┐
        │ │              │ │
        ┘ └──────────────┘ └──────────────────────     ALE pulses at T1 of each M cycle

A15-A8: 0x20──────────────────────────────────────     Upper address (stable)

AD7-AD0: 0x00───────| Z Z |──| 0x01 |─────| Z Z |─── Lower addr then data

RD#:          ┌─────────────┐       ┌─────────────┐
     ─────────┘             └───────┘             └──  Low during T2-T3

DATA:                    3Eh                  35h       Data from memory

PC:     0x2000────────────────0x2001──────────────0x2002
```

---

## 4.3 Example: ADD B — Arithmetic Instruction

Now let's trace a register-to-register instruction: `ADD B` (Add register B to accumulator A)

**Opcode:** 0x80 (binary: 1000 0000)

This is a **1-byte instruction** with no memory operand.

**Machine cycles: 1 (Opcode Fetch only, 4 T-states)**

```
State of registers before:  A = 0x25, B = 0x13
Expected result:             A = 0x25 + 0x13 = 0x38, Carry=0, Zero=0
```

**T1–T3:** Fetch opcode 0x80 from memory (same as before)

**T4:** Execute (this is the extra T-state in the opcode fetch cycle)

```
T4 Actions (all combinational within the ALU):
  1. Internal bus ← A register (0x25)
  2. TMP register ← B register (0x13)    ← TMP is a temp register user can't access
  3. ALU inputs: in_A = 0x25, in_B = 0x13, op = ADD
  4. ALU output: 0x38, flags: Z=0, S=0, CY=0, AC=0, P=0
  5. A ← ALU result (0x38)
  6. Flags register ← new flags
  7. PC already incremented to next instruction
```

---

# SECTION 5: CPU ARCHITECTURES — VON NEUMANN, HARVARD, MODIFIED HARVARD

## 5.1 Why Architecture Matters

The **architecture** of a computer system defines how the CPU, memory, and I/O are organized and connected. The architecture constrains:
- How fast the CPU can fetch instructions
- Whether instructions and data can be accessed simultaneously
- How programs are stored and executed

---

## 5.2 Von Neumann Architecture

Named after mathematician John von Neumann (1945), this is the classical architecture of most general-purpose computers.

**Core principle:** Instructions and data share the SAME memory and the SAME bus.

```
┌──────────────────────────────────────────────────────────┐
│                 VON NEUMANN ARCHITECTURE                 │
│                                                          │
│  ┌──────────────────┐     SINGLE BUS      ┌──────────┐  │
│  │       CPU        │◀─────────────────── ▶│  MEMORY  │  │
│  │  (CU + ALU +    │                      │          │  │
│  │   Registers)    │      Instructions    │ 0x0000:  │  │
│  └──────────────────┘     AND Data        │  MOV A   │  │
│         ▲▼                both here       │ 0x0001:  │  │
│         │                                 │  0x35    │  │
│    I/O Controller                         │ 0x0002:  │  │
│         │                                 │  (data)  │  │
│    ┌────┴────┐                            └──────────┘  │
│    │  I/O   │                                           │
│    └────────┘                                           │
└──────────────────────────────────────────────────────────┘
```

**Advantages:**
- Simple design — one memory interface, one bus
- Easy to program (no distinction between instruction/data memory)
- Programs can modify themselves (self-modifying code possible)

**Disadvantages — The Von Neumann Bottleneck:**
- CPU can only do ONE bus operation at a time
- Cannot fetch an instruction AND read/write data simultaneously
- Memory bus becomes the performance bottleneck

**Example: Intel 8085, x86 family, ARM Cortex-M (with unified cache)**

---

## 5.3 Harvard Architecture

The **Harvard Mark I** (1944) physically separated instruction and data storage.

**Core principle:** Instructions and data have SEPARATE memories with SEPARATE buses.

```
┌────────────────────────────────────────────────────────────────┐
│                    HARVARD ARCHITECTURE                        │
│                                                                │
│              Instruction Bus                                   │
│         ┌─────────────────────────────┐                       │
│         │                             │                       │
│  ┌──────┴───────────┐          ┌──────┴──────┐               │
│  │       CPU        │          │ INSTRUCTION  │               │
│  │                  │◀─────────│   MEMORY     │               │
│  │  (CU + ALU +    │          │  (ROM/Flash) │               │
│  │   Registers)    │          └─────────────┘               │
│  │                  │                                         │
│  │                  │          ┌─────────────┐               │
│  │                  │◀────────▶│   DATA       │               │
│  └──────────────────┘          │   MEMORY     │               │
│              Data Bus          │   (RAM/SRAM) │               │
│         └──────────────────────┘               │               │
└────────────────────────────────────────────────────────────────┘
```

**Advantages:**
- CPU can fetch instruction AND access data SIMULTANEOUSLY (2x throughput potential)
- Instruction memory can be read-only (ROM/Flash) → more secure, no accidental overwrite
- Wider instruction words possible (instruction memory has separate width)

**Disadvantages:**
- More complex hardware (two separate memory interfaces)
- Memory cannot be dynamically redistributed between program/data
- Loading new programs into instruction memory requires special mechanisms

**Example: PIC microcontrollers, AVR (ATmega), DSP processors (TMS320), early ARM microcontrollers**

---

## 5.4 Modified Harvard Architecture

Modern processors need Harvard's performance but Von Neumann's flexibility. The **Modified Harvard** architecture achieves this through a **unified main memory** with **separate on-chip caches**.

```
┌───────────────────────────────────────────────────────────────┐
│               MODIFIED HARVARD ARCHITECTURE                   │
│                                                               │
│         ┌──────────────────────────────────────────┐         │
│         │                   CPU                    │         │
│         │                                          │         │
│         │  ┌─────────────┐   ┌──────────────────┐  │         │
│         │  │ Instruction │   │   Data Cache      │  │         │
│         │  │   Cache     │   │   (L1-D)         │  │         │
│         │  │  (L1-I)     │   └───────┬──────────┘  │         │
│         │  └──────┬──────┘           │              │         │
│         │         │                 │              │         │
│         │         └────────┬────────┘              │         │
│         └──────────────────┼──────────────────────┘         │
│                            │ (L2 Cache, unified)             │
│                            │                                 │
│                     ┌──────┴────────┐                        │
│                     │  Main Memory  │                        │
│                     │  (DRAM)       │                        │
│                     │  Programs AND │                        │
│                     │  Data here    │                        │
│                     └───────────────┘                        │
└───────────────────────────────────────────────────────────────┘
```

**Key insight:** From the CPU's perspective, instructions and data come through SEPARATE paths (Harvard behavior at cache level). But from the system perspective, it's one unified memory (Von Neumann flexibility).

**Advantages:**
- Simultaneous instruction fetch + data access (via separate L1 caches)
- One unified address space (easy programming)
- Can load programs from disk into memory (no special mechanism needed)
- Cache line sizes can differ between I-cache and D-cache

**Example: ARM Cortex-A, Intel Core, AMD Ryzen — virtually ALL modern processors**

---

## 5.5 Architecture Comparison Table

```
Feature               Von Neumann    Harvard    Modified Harvard
──────────────────────────────────────────────────────────────
Instruction memory     Shared         Separate   Separate (cache)
Data memory            Shared         Separate   Separate (cache)
Bus count              1              2          2 (internal)
Simultaneous I+D       No             Yes        Yes (cached)
Main memory unified    Yes            No         Yes
Typical use            General CPU    MCU/DSP    Modern CPU
Complexity             Low            Medium     High
Speed                  Bottleneck     Fast        Fastest
Self-modifying code    Easy           Hard        Possible
```

---

# SECTION 6: DATAPATH DESIGN AND DATA FLOW

## 6.1 What is a Datapath?

The **datapath** is the collection of functional units, registers, and interconnections that physically carry and transform data as instructions execute. It is the "hardware mechanism" through which data actually moves.

The **Control Unit** tells the datapath WHAT to do.
The **Datapath** is the hardware that actually DOES it.

Together: `CPU = Datapath + Control Unit`

---

## 6.2 Components of a Datapath

```
┌────────────────────────────────────────────────────────────────────┐
│                    COMPLETE CPU DATAPATH                           │
│                                                                    │
│  ┌──────┐                                                          │
│  │  PC  │──PC_out──┐                                               │
│  └──────┘          │                                               │
│                    ▼                                               │
│  ┌──────┐       ┌──────┐    Addr Bus                               │
│  │      │──────▶│ MAR  │──────────────────────────── ▶ Memory     │
│  │      │       └──────┘                                          │
│  │TEMP/Y│                                              ▲           │
│  │ Reg  │◀──────────────────── Data Bus ───────────────┤           │
│  │      │                          ▲                  │           │
│  └──┬───┘                          │                  │           │
│     │         ┌──────┐          ┌──┴───┐          ┌───┴──┐        │
│     └──────── ▶│ ALU  │─result──▶│ MDR  │──────────▶│ MEM  │       │
│                │      │          └──────┘          └──────┘        │
│  ┌──────┐      │      │◀─B_in──── Register File                   │
│  │ Acc  │──────▶│      │                                           │
│  │ (A)  │◀─────┤      │           ┌─────────────────────────┐     │
│  └──────┘      │      │           │ B  C  D  E  H  L  SP    │     │
│                └──────┘           └─────────────────────────┘     │
│                   │                                                │
│                   ▼                                                │
│              ┌──────────┐                                          │
│              │  FLAGS   │ (Z, S, CY, P, AC)                        │
│              └──────────┘                                          │
└────────────────────────────────────────────────────────────────────┘
```

---

## 6.3 Data Flow for Different Instructions

### Case A: MOV A, B (Copy B register to A)

**RTL (Register Transfer Language) description:**
```
A ← B
```

**Data flow:**
```
B ──B_out enabled──▶ Internal Bus ──A_in enabled──▶ A

Control signals: B_out=1, A_in=1, (all other out/in signals = 0)
```

### Case B: ADD B (A = A + B)

**RTL:**
```
TMP ← B           (first, save B in temp register)
A ← A + TMP       (then ALU adds A and TMP)
FLAGS ← f(result) (update flags)
```

**Data flow:**
```
Step 1:  B ──▶ Internal Bus ──▶ TMP   (TMP_in=1, B_out=1)

Step 2:  A ──▶ ALU input_A
         TMP ──▶ ALU input_B
         ALU computes ADD
         ALU_result ──▶ Internal Bus ──▶ A   (Z_out=1, A_in=1)
         ALU_flags ──▶ FLAGS
```

**Why is TMP needed?**

The ALU needs two inputs simultaneously (A and B). But if we just put both on the single internal bus, there's a conflict. The solution: copy one operand to a hidden **temporary register (TMP/Y)** first, which feeds directly into one ALU input, freeing the bus for the second operand.

### Case C: LDA 2050H (Load A from memory address 2050H)

**RTL:**
```
MAR ← 0x2050
MDR ← Memory[MAR]
A ← MDR
```

**Data flow:**
```
Step 1: 0x2050 (from instruction) ──▶ Address Bus ──▶ MAR
        Control: MAR_in=1

Step 2: Assert RD# signal to memory
        Memory[0x2050] ──▶ Data Bus ──▶ MDR
        Control: RD#=0, MDR_in=1

Step 3: MDR ──▶ Internal Bus ──▶ A
        Control: MDR_out=1, A_in=1
```

---

## 6.4 RTL (Register Transfer Language)

RTL is a formal notation for describing datapath operations:

```
Symbol   Meaning
──────────────────────────────────────────────────────
←        Transfer (assignment)
R[i]     Register i in register file
M[addr]  Memory location at address 'addr'
PC       Program Counter
IR       Instruction Register
A, B     Specific named registers

Examples:
  PC ← PC + 1           (increment program counter)
  MAR ← PC              (copy PC to memory address register)
  MDR ← M[MAR]          (read memory at address in MAR)
  IR ← MDR              (load instruction register from memory data)
  A ← A + R[src]        (ALU addition, src from IR field)
  if (Z=1) PC ← IR[15:0] (conditional jump using zero flag)
```

---

## 6.5 Complete RTL Sequence for LDA 2050H

This instruction loads accumulator A from memory address 0x2050. It requires 3 machine cycles (13 T-states).

```
MACHINE CYCLE 1 (Opcode Fetch, 4T):
  T1: MAR ← PC; PC ← PC+1
  T2: MDR ← M[MAR]; (memory read initiated)
  T3: MDR ← M[MAR]; (wait for memory, data arrives)
  T4: IR ← MDR; DECODE(IR) → "LDA" opcode

MACHINE CYCLE 2 (Low byte of address, 3T):
  T5: MAR ← PC; PC ← PC+1
  T6: MDR ← M[MAR]  (read low address byte from next memory location)
  T7: Z_reg[7:0] ← MDR  (Z is a temp register for address accumulation)

MACHINE CYCLE 3 (High byte of address, 3T):
  T8: MAR ← PC; PC ← PC+1
  T9: MDR ← M[MAR]  (read high address byte)
  T10: W_reg[7:0] ← MDR  (W is another temp register)

MACHINE CYCLE 4 (Memory Read from target address, 3T):
  T11: MAR ← WZ  (16-bit address formed from W and Z temp registers = 0x2050)
  T12: MDR ← M[MAR]  (read actual data from address 0x2050)
  T13: A ← MDR  (load accumulator)
```

---

# SECTION 7: TYPES OF CPU DESIGN — SINGLE-CYCLE, MULTI-CYCLE, PIPELINED

## 7.1 The Three Fundamental CPU Implementation Strategies

All CPU designs must make a fundamental tradeoff between **simplicity**, **performance**, and **cost**.

```
Simplicity ◀─────────────────────────────▶ Performance
           Single-Cycle   Multi-Cycle   Pipelined
```

---

## 7.2 Single-Cycle CPU Design

### Concept

In a single-cycle CPU, **every instruction completes in exactly ONE clock cycle**. The clock cycle must be long enough for the SLOWEST instruction.

```
SINGLE-CYCLE TIMING:
                    ← One clock period (T) →
Clock:     ┌────────────────────────────────┐
           │                                │
           ┘                                └──────

Instr 1:   │◀────────────────────────────── ▶│   (ADD: uses ALU)
Instr 2:              ... wait ...            │◀──── (LW: uses memory)
Instr 3:                                      │◀─── (next instr)

T = max(T_fetch + T_decode + T_ALU + T_memory + T_writeback)
T must accommodate the LONGEST instruction
```

### Datapath Organization

```
                     Single-Cycle MIPS-like Datapath

PC──▶ Instruction ──▶ Instruction ──▶ Register ──▶ ALU ──▶ Data ──▶ Register
      Memory         Decode/CU        File                  Memory    Write
      (IF)           (ID)             (RF read)   (EX)      (MEM)     (WB)

All of this happens simultaneously within ONE clock cycle!
```

### Control Signals (All Generated Combinationally from Opcode)

```
Instruction: ADD rd, rs1, rs2

Opcode bits → Control Unit (combinational):
  RegDst   = 1   (destination is rd field)
  ALUSrc   = 0   (ALU second input is register, not immediate)
  MemtoReg = 0   (write ALU result, not memory data, to register)
  RegWrite = 1   (write result to register file)
  MemRead  = 0   (no memory read)
  MemWrite = 0   (no memory write)
  Branch   = 0   (not a branch)
  ALUOp    = 10  (ALU performs operation based on function field)
```

### Clock Period Calculation

If instruction latencies are:
```
Component         Latency
─────────────────────────
Instruction Memory  200 ps
Register File Read   50 ps
ALU                 200 ps
Data Memory         200 ps
Register File Write  50 ps
MUX                  20 ps

R-type (ADD):   200+50+200+0+50    = 500 ps
Load (LW):      200+50+200+200+50  = 700 ps
Store (SW):     200+50+200+200+0   = 650 ps
Branch (BEQ):   200+50+200+0+0     = 450 ps
Jump (J):       200+0+0+0+0        = 200 ps

Longest = LW = 700 ps → Clock period = 700 ps
CPI (cycles per instruction) = 1 for all instructions
```

**Performance:**
```
If instruction mix: 25% LW, 10% SW, 45% ADD, 15% BEQ, 5% J

With single-cycle, ALL instructions take 700ps regardless:
Time = Instruction_count × 700 ps
Wasted time on non-LW instructions is real cost
```

### Advantages and Disadvantages

```
Advantages:
  + Simplest possible control (all combinational)
  + Easy to understand and verify
  + CPI = 1 (theoretically ideal)
  + No state to maintain between cycles

Disadvantages:
  - Clock limited by SLOWEST instruction
  - Hardware is duplicated (separate instruction and data memories needed)
  - Very inefficient use of hardware time
  - Not feasible for complex instruction sets
  - Real memory is slow → clock would be extremely slow
```

---

## 7.3 Multi-Cycle CPU Design

### Concept

Break instruction execution into **multiple stages**, each taking ONE clock cycle. Different instructions can take DIFFERENT numbers of cycles — only as many as they NEED.

```
MULTI-CYCLE TIMING:

Clock:    T1   T2   T3   T4   T5   T6   T7   T8   T9
          ─┬───┬────┬────┬────┬────┬────┬────┬────┬──

ADD:      │ IF │ ID │ EX │ WB │
                                  │ IF │ ID │ EX │ WB │

LW:       │ IF │ ID │ EX │ MEM│ WB│
                               │ IF │ ID │ EX │MEM│ WB│

Key: IF=Instruction Fetch, ID=Decode, EX=Execute, MEM=Memory, WB=Writeback
Note: Instructions execute SEQUENTIALLY (no overlap)
```

### State Machine for Multi-Cycle Control

The Control Unit becomes a **finite state machine (FSM)**. Each state corresponds to one T-state of execution.

```
                 MULTI-CYCLE FSM (simplified for 3 instruction types)

                    ┌─────────────────────────────────┐
                    │         S0: IF (Fetch)           │
                    │   MAR←PC; PC←PC+1; Read Memory  │
                    └─────────────────┬───────────────┘
                                      │ (always)
                    ┌─────────────────▼───────────────┐
                    │        S1: ID (Decode)           │
                    │   IR←MDR; A←Rs1; B←Rs2          │
                    └─────────────────┬───────────────┘
                                      │
                         ┌────────────┼────────────┐
                     R-type        LW/SW         Branch
                         │            │            │
              ┌──────────▼──┐ ┌───────▼──┐ ┌──────▼──────┐
              │ S2: ALU     │ │ S2:Addr  │ │ S2: Branch  │
              │ ALUout←A op B│ │ calc    │ │ if(A==B)    │
              └──────┬──────┘ └───┬──────┘ │ PC←target   │
                     │           │        └─────────────┘
              ┌──────▼──────┐ ┌──▼──────┐  (return to S0)
              │ S3: WB      │ │ S3: Mem │
              │ Rd ← ALUout │ │ read/wri│
              └─────────────┘ └──┬──────┘
              (return to S0)     │ (LW only)
                              ┌──▼──────┐
                              │ S4: WB  │
                              │ Rd←MDR  │
                              └─────────┘
                              (return to S0)
```

### CPI Calculation

```
Instruction Mix    Count    Cycles  Product
─────────────────────────────────────────────
R-type (ADD,SUB)    45%      4       1.80
Load (LW)           25%      5       1.25
Store (SW)          10%      4       0.40
Branch (BEQ)        15%      3       0.45
Jump (J)             5%      3       0.15
                                    ───────
Weighted CPI =                       4.05

With 250 ps clock (shorter than single-cycle's 700ps):
  Performance vs single-cycle for 1000 instructions:
  Single-cycle: 1000 × 700 ps = 700 ns
  Multi-cycle:  1000 × 4.05 × 250 ps = 1012.5 ns  ← SLOWER!

Hmm — multi-cycle with short clock still loses here.
Multi-cycle wins ONLY when instruction memory and data memory are unified
(same slower memory), making single-cycle memory time huge.

With 200 ps ALU, 200 ps ALU+Register, 500 ps memory:
  Single-cycle clock: 200+50+200+500+50 = 1000 ps
  Multi-cycle clock:  max(single stage) = 500 ps (memory stage)
  Multi-cycle time: 1000 × 4.05 × 500 ps = 2025 ns
  Single-cycle time: 1000 × 1000 ps = 1000 ns  (single-cycle wins again!)

Actually, multi-cycle's real advantage is HARDWARE REUSE, not speed:
  - ONE ALU handles both address calculation and arithmetic
  - ONE memory handles both instructions and data
  → Smaller, cheaper hardware
```

### Advantages and Disadvantages

```
Advantages:
  + Variable CPI — short instructions take fewer cycles
  + Hardware reuse (ALU, memory used in multiple stages)
  + Smaller chip area than single-cycle
  + More realistic memory model (one memory for both I and D)

Disadvantages:
  - More complex control (FSM required)
  - CPI > 1 always
  - Still sequential — no overlap between instructions
  - Modern memories are too fast to make this compelling
```

---

## 7.4 Pipelined CPU Design

### Concept

Pipelining is the most important performance technique in CPU design. It is analogous to an **assembly line in a factory**:

```
FACTORY ANALOGY:
Without pipeline (multi-cycle):
  Car 1: [Frame]────[Engine]────[Paint]────[Test]
  Car 2:                                          [Frame]────[Engine]...

With pipeline:
  Time:     1      2      3      4      5      6
  Car 1:   Frame  Engne  Paint  Test
  Car 2:          Frame  Engne  Paint  Test
  Car 3:                 Frame  Engne  Paint  Test
  Car 4:                        Frame  Engne  Paint  Test

At time 4 onwards: completing 1 car per time unit!
```

**Pipeline stages (classic 5-stage MIPS):**

```
┌──────────────────────────────────────────────────────────────────────┐
│                  5-STAGE INSTRUCTION PIPELINE                        │
│                                                                      │
│  Stage:    IF         ID         EX         MEM        WB            │
│         ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐       │
│         │Instr.│──▶│Regst.│──▶│ ALU  │──▶│ Data │──▶│Write │       │
│         │Fetch │   │Decode│   │      │   │Memory│   │ Back │       │
│         └──────┘   └──────┘   └──────┘   └──────┘   └──────┘       │
│                                                                      │
│  Latency per stage: ~200ps each                                      │
│  Clock period: 200ps (limited by slowest stage)                      │
│  vs. Single-cycle: 1000ps                                            │
└──────────────────────────────────────────────────────────────────────┘
```

### Pipeline Timing Diagram

```
Time→   1    2    3    4    5    6    7    8    9
I1:     IF   ID   EX  MEM   WB
I2:          IF   ID   EX  MEM   WB
I3:               IF   ID   EX  MEM   WB
I4:                    IF   ID   EX  MEM   WB
I5:                         IF   ID   EX  MEM   WB

At time 5: ALL 5 stages busy simultaneously → 5 instructions in-flight
Throughput: 1 instruction per clock cycle (after pipeline fills)
```

### Pipeline Performance

```
Latency (time for ONE instruction): 5 × 200ps = 1000ps (same as single-cycle)
Throughput (instructions per second): 1 / 200ps = 5 billion/sec at 5 GHz

For N instructions with k stages, clock period T:
  Pipeline time = (k + N - 1) × T
  Single-cycle time = N × k × T

Speedup = (N × k × T) / ((k + N - 1) × T)
        = N × k / (k + N - 1)
  As N→∞: Speedup → k (ideal speedup = number of stages)

Example: N=1000 instructions, k=5 stages:
  Pipeline:    (5+1000-1)×200ps = 1004×200ps = 200,800 ps
  Single-cycle: 1000×1000ps     = 1,000,000 ps
  Speedup = 1,000,000 / 200,800 ≈ 4.98 ≈ k = 5 ✓
```

---

### Pipeline Hazards

The pipeline's Achilles' heel is **hazards** — situations where the next instruction cannot execute in the next cycle.

**Type 1: Structural Hazards**
Two instructions need the same hardware resource simultaneously.

```
Example: Single memory (Von Neumann) — IF and MEM both need memory access

  I1: IF   ID   EX   MEM  WB
  I2:      IF   ID   EX   MEM  WB
  I3:           IF   ──── (stall! I1's MEM and I3's IF both need memory)
```

Solution: **Separate instruction and data caches** (Modified Harvard)

**Type 2: Data Hazards (RAW — Read After Write)**

Instruction i+1 needs a result that instruction i hasn't written back yet.

```
  ADD R1, R2, R3   → writes R1 in WB stage (time 5)
  SUB R4, R1, R5   → needs R1 in ID stage  (time 3) ← CONFLICT!

Time:  1    2    3    4    5
ADD:   IF   ID   EX  MEM   WB  ← R1 written here
SUB:        IF   ID  ← needs R1 here, but it's not written yet!
```

**Solution 1: Stalling (Pipeline Bubbles)**
```
  ADD:   IF   ID   EX  MEM   WB
  SUB:        IF  stall stall ID   EX  MEM  WB
                   ───────── (2 bubble cycles inserted)
```
**Performance cost:** 2 wasted cycles per RAW hazard = 40% performance loss if every instruction has a dependency!

**Solution 2: Forwarding (Bypassing)**
Route the ALU result DIRECTLY back to the next instruction's ALU input without waiting for register writeback:

```
  ADD:   IF   ID   EX──▶MEM   WB
                    │
                    └──────▶ Forward to SUB's EX stage
  SUB:        IF   ID   EX  MEM  WB
                        ↑
                        Gets forwarded value directly!

No stalls needed for ALU-to-ALU dependencies!
```

**Forwarding Logic:**
```
Forward Unit detects:
  If (EX/MEM.RegWrite AND EX/MEM.Rd == ID/EX.Rs1):
    ForwardA = 10  (forward from EX/MEM pipeline register)
  If (MEM/WB.RegWrite AND MEM/WB.Rd == ID/EX.Rs1):
    ForwardA = 01  (forward from MEM/WB pipeline register)
  Else:
    ForwardA = 00  (use register file output)
```

**Type 3: Load-Use Hazard (unavoidable one-cycle stall)**
```
  LW  R1, 0(R2)   → data not available until end of MEM stage
  ADD R3, R1, R4  → needs R1 at EX stage (one cycle too early even with forwarding)

  LW:    IF   ID   EX  MEM   WB
                        │
                        └──────▶ can forward to HERE
  ADD:        IF   ID   EX      ← needs it HERE (one cycle early!)

Solution: Insert ONE bubble (stall) — unavoidable
  LW:    IF   ID   EX  MEM   WB
  ADD:        IF   ID  ──    ID   EX  MEM  WB
                       bubble
```

**Type 4: Control Hazards (Branches)**

When a branch instruction is in the pipeline, the CPU doesn't know WHERE to fetch the next instruction until the branch is resolved (at EX stage).

```
  BEQ R1, R2, target:  IF   ID   EX  ← branch resolved HERE
  Next instr:               IF   ID   ← already fetched! Wrong if branch taken!
  Next+1:                        IF   ← also fetched wrong!

2 instructions were fetched incorrectly → must flush them (2-cycle penalty)
```

**Solutions:**
1. **Assume not taken:** Continue fetching sequentially; flush if wrong
2. **Branch prediction:** Hardware guesses branch outcome (modern CPUs are >99% accurate)
3. **Delayed branch:** Architecture defines that instruction AFTER branch always executes (MIPS uses this); compiler fills delay slot with useful instruction

**Modern CPUs** use sophisticated **Branch Prediction Units (BPU)** with:
- Branch Target Buffer (BTB)
- Two-level adaptive predictors
- Neural network-based predictors (Intel Neural Branch Predictor)

---

### Pipeline Register Design

Between each pipeline stage, data must be preserved in **pipeline registers**:

```
IF/ID Register:
  - Holds fetched instruction (32 bits)
  - Holds PC+4 (for branch calculations)

ID/EX Register:
  - Decoded control signals
  - Register values (Rs1, Rs2)
  - Sign-extended immediate
  - Register numbers (Rd, Rs1, Rs2 for forwarding)

EX/MEM Register:
  - ALU result
  - Zero flag (for branch)
  - Data to write to memory (Rs2)
  - Rd register number

MEM/WB Register:
  - Data read from memory (for LW)
  - ALU result (for non-LW)
  - Rd register number
```

---

# SECTION 8: ADVANCED CONCEPTS — RISC VS CISC, CLOCK, FLAGS REGISTER

## 8.1 RISC vs CISC

### Historical Background

In the 1970s and 1980s, two competing philosophies of instruction set design emerged:

- **CISC (Complex Instruction Set Computer):** Add more and more instructions to make programming easier
- **RISC (Reduced Instruction Set Computer):** Keep instructions simple; let compilers do the work

### CISC Philosophy

**Motivation:** In early computers, memory was expensive and programs had to be compact. Complex instructions encode many operations in one instruction word.

**Characteristics:**
```
1. Variable-length instructions (1 to 15+ bytes in x86)
2. Many specialized instructions (string operations, decimal arithmetic)
3. Memory operands: instructions can directly operate on memory
   Example: ADD [memory_address], R1  (load, add, store in one instruction)
4. Complex addressing modes
5. Microprogrammed control unit (necessary for complexity)
6. Fewer registers (because memory is more accessible)
7. High code density (small program binary size)
```

**Example: x86 CISC instruction**
```
; One instruction: increment memory location [BX+SI+5]
INC BYTE PTR [BX+SI+5]

This one instruction causes the CPU to:
  1. Calculate address: BX + SI + 5
  2. Read byte from that memory address
  3. Add 1 to the value
  4. Write the result back to that memory address
Four separate operations in one opcode!
```

**CISC Instruction Format (x86):**
```
  ┌────────────┬──────────┬────────────┬──────────────┬────────────┐
  │  Prefixes  │  Opcode  │  ModRM/SIB │ Displacement │ Immediate  │
  │  (0-4 B)   │ (1-3 B)  │  (0-2 B)  │   (0-4 B)    │  (0-4 B)   │
  └────────────┴──────────┴────────────┴──────────────┴────────────┘
  Variable total length: 1 to 15 bytes
```

### RISC Philosophy

**Motivation:** Observations showed that ~80% of computation used only ~20% of instructions. Complex instructions were rare; why slow down the common case?

**Characteristics:**
```
1. Fixed-length instructions (4 bytes in ARM, MIPS, RISC-V)
2. Simple, orthogonal instruction set
3. Load-Store architecture: ONLY load/store instructions access memory
   ALL arithmetic/logic work on REGISTERS only
4. Simple addressing modes (register + offset only)
5. Hardwired control unit (fast, simple decode)
6. Many registers (ARM has 16-32, RISC-V has 32)
7. CPI ≈ 1 (pipelines efficiently)
8. Relies on compiler for optimization
```

**Example: ARM RISC instruction**
```
; Equivalent to x86 INC [BX+SI+5]:
LDR R0, [R1, R2, LSL #2]  ; Load from memory into R0
ADD R0, R0, #1             ; Add 1 to R0
STR R0, [R1, R2, LSL #2]  ; Store R0 back to memory

Three separate instructions — but each takes exactly 1 cycle (pipelined)
```

**RISC Instruction Format (RISC-V 32-bit):**
```
R-type (register): 
  [31:25]funct7 | [24:20]rs2 | [19:15]rs1 | [14:12]funct3 | [11:7]rd | [6:0]opcode
  ──────────────────────────────────────────────────────────────────────────────
  7 bits         5 bits       5 bits        3 bits          5 bits     7 bits = 32 total

I-type (immediate):
  [31:20]imm[11:0] | [19:15]rs1 | [14:12]funct3 | [11:7]rd | [6:0]opcode
  12 bits            5 bits       3 bits           5 bits     7 bits = 32 total

Fixed width = simple decode = simple pipeline
```

### RISC vs CISC Comparison

```
Feature          RISC                      CISC
─────────────────────────────────────────────────────────────
Instruction size Fixed (4 bytes)           Variable (1-15 B)
Instruction count Few (50-200)             Many (hundreds-thousands)
Memory access     Load/Store only           Any instruction
Clock per instr   ≈ 1 CPI                  1-20+ CPI
Registers         Many (32+)               Few (8-16)
Addressing modes  Simple                   Complex
Control unit      Hardwired                Microprogrammed
Code density      Lower                    Higher
Pipeline          Easy                     Harder
Examples          ARM, MIPS, RISC-V        x86, x86-64, 8086
```

### The Modern Convergence

Modern CPUs blur the line. Intel x86-64 processors internally translate CISC x86 instructions into RISC-like **micro-operations (μops)** at decode time:

```
x86 instruction: ADD [RBX+4], RAX
                        │
                   Intel Decode
                        │
              ┌─────────┴──────────┐
              │  μop 1: LOAD temp, [RBX+4]
              │  μop 2: ADD temp, RAX
              │  μop 3: STORE [RBX+4], temp
              └────────────────────┘
  
These μops enter a RISC-like pipeline internally!
The CPU IS RISC on the inside, CISC on the outside.
```

---

## 8.2 The Clock

### What is the Clock?

The clock is a **periodic square wave signal** that synchronizes all state changes in the CPU. All flip-flops change state on the same **clock edge** (usually rising edge).

```
Clock signal:
         ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐
    1    │  │  │  │  │  │  │  │  │  │
    0 ───┘  └──┘  └──┘  └──┘  └──┘  └──

         ← period T →
         f = 1/T (frequency in Hz)

T = 1/(3 GHz) = 333 picoseconds  (3 GHz processor)
T = 1/(5 GHz) = 200 picoseconds  (5 GHz processor)
```

### Clock Generation

```
Crystal Oscillator → PLL (Phase-Locked Loop) → CPU Core Clock
    (e.g., 100 MHz)    (multiplier: ×30-50)     (3-5 GHz)

The PLL uses a feedback loop and voltage-controlled oscillator to multiply
the stable crystal frequency to the high CPU frequency.

Crystal: stable, accurate, but limited to ~200 MHz
PLL:     can multiply to GHz range while phase-locking to crystal reference
```

### Clock Domain and Timing Constraints

**Setup time (T_setup):** Data must be stable BEFORE the clock edge

**Hold time (T_hold):** Data must remain stable AFTER the clock edge

**Propagation delay (T_prop):** Time for signal to travel through combinational logic

```
   Data input:  ─────────────────┐ new data
                                 └──────────────
   Clock:       ────────┐        ┌───────────────
                        └────────┘

   |←─ T_setup ─→|                |← T_hold →|
   Data must be   ↑ clock edge     Data must hold
   stable before                   after edge

For correct operation:
  T_prop (logic path) + T_setup ≤ T_clock (clock period)
  This constraint determines maximum clock frequency!
  
  f_max = 1 / (T_prop_max + T_setup)
  
  If T_prop = 180ps, T_setup = 20ps:
  f_max = 1 / (200ps) = 5 GHz
```

---

## 8.3 The Flags Register (Status Register / PSW)

The flags register (also called Program Status Word, PSW, or EFLAGS in x86) stores **condition codes** — single-bit indicators of the result of the last arithmetic or logical operation.

### Intel 8085 Flags Register (8 bits)

```
Bit:   7    6    5    4    3    2    1    0
Flag:  S    Z    ─    AC   ─    P    ─    CY
       Sign Zero      Aux       Par       Carry
                      Carry
```

**Flag Definitions:**

```
CARRY FLAG (CY, bit 0):
  Set   if arithmetic operation produces carry out of bit 7 (unsigned overflow)
  Used  for multi-byte arithmetic, rotate instructions
  Example: 0xFF + 0x01 = 0x00, CY=1 (carry occurred)

PARITY FLAG (P, bit 2):
  Set   if result has EVEN number of 1 bits
  Used  for error checking, parity generation
  Example: 0x93 = 1001 0011 → four 1s → even → P=1

AUXILIARY CARRY FLAG (AC, bit 4):
  Set   if carry from bit 3 to bit 4
  Used  for BCD (Binary Coded Decimal) arithmetic correction (DAA instruction)
  Example: 0x0F + 0x01 = 0x10 → carry from nibble → AC=1

ZERO FLAG (Z, bit 6):
  Set   if result is zero
  Used  for equality comparisons and loop control
  Example: after CMP A,A → result is 0 → Z=1
  JZ (Jump if Zero) checks this flag

SIGN FLAG (S, bit 7):
  Set   if bit 7 of result is 1 (negative in two's complement)
  Used  for signed comparisons
  Example: 0x80 (= -128 in signed) → bit7=1 → S=1
```

### x86-64 EFLAGS/RFLAGS Register

```
Bit  Name  Symbol  Meaning
─────────────────────────────────────────────────────────
0    CF    Carry   Unsigned overflow / carry/borrow
2    PF    Parity  Even parity in low 8 bits of result
4    AF    Adjust  Carry from bit 3 (BCD auxiliary)
6    ZF    Zero    Result is zero
7    SF    Sign    Result is negative (MSB=1)
8    TF    Trap    Single-step debugging mode
9    IF    Int En  Maskable interrupts enabled
10   DF    Direction String operations direction
11   OF    Overflow Signed arithmetic overflow
12   IOPL  I/O Priv I/O Privilege Level (protection)
16   RF    Resume  Resume from debug exception
17   VM    V8086   Virtual 8086 mode
```

### Flags in Conditional Branching

Flags are the hardware mechanism for implementing if/else, loops, and comparisons:

```c
// C code:
if (a == b) { do_something(); }

// x86 assembly:
CMP  RAX, RBX    ; Computes RAX - RBX, sets flags, discards result
JE   target      ; Jump if Equal (jump if ZF=1)
; ... (else branch)
target:
; ... (if branch)
```

```
CMP instruction execution:
  RAX = 0x00000025
  RBX = 0x00000025
  Result = RAX - RBX = 0x00000000

  ZF = 1 (result is zero → values are equal)
  SF = 0 (result not negative)
  CF = 0 (no borrow)
  OF = 0 (no signed overflow)
  
  JE checks: if ZF==1, jump → YES, branch taken
```

**Condition code combinations for signed vs unsigned comparisons:**

```
Unsigned comparisons:
  Above (A, >):        CF=0 AND ZF=0
  Above or Equal (AE): CF=0
  Below (B, <):        CF=1
  Below or Equal (BE): CF=1 OR ZF=1

Signed comparisons:
  Greater (G, >):      ZF=0 AND SF=OF
  Greater or Equal (GE): SF=OF
  Less (L, <):         SF≠OF
  Less or Equal (LE):  ZF=1 OR SF≠OF
```

---

# SECTION 9: CPU DESIGN ABSTRACTION LEVELS

## 9.1 The Abstraction Hierarchy

Computer engineering is built on **levels of abstraction**, each hiding the complexity below and providing clean interfaces above.

```
┌─────────────────────────────────────────────────────────────────┐
│ LEVEL 6: Application Software                                   │
│          C, Python, Java programs                               │
│──────────────────────────────────────────────────────────────── │
│ LEVEL 5: Operating System                                       │
│          System calls, virtual memory management                │
│──────────────────────────────────────────────────────────────── │
│ LEVEL 4: Instruction Set Architecture (ISA)                     │  ← Machine/Assembly
│          Machine language, programmer-visible state             │
│──────────────────────────────────────────────────────────────── │
│ LEVEL 3: Microarchitecture                                      │  ← CPU Design
│          Datapath, pipeline, control unit, caches              │
│──────────────────────────────────────────────────────────────── │
│ LEVEL 2: Logic Design (RTL)                                     │  ← Digital Design
│          Gates, flip-flops, adders, muxes                      │
│──────────────────────────────────────────────────────────────── │
│ LEVEL 1: Circuit Design                                         │  ← Analog/VLSI
│          Transistors, CMOS circuits, timing                    │
│──────────────────────────────────────────────────────────────── │
│ LEVEL 0: Physics                                                │
│          Electrons, semiconductor physics, quantum effects      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 9.2 Level 4: Instruction Set Architecture (ISA)

The ISA is the **contract** between hardware and software. It defines what the programmer (or compiler) sees — the visible interface to the CPU.

### ISA Components

```
1. REGISTERS (programmer-visible):
   - How many? (8 in x86, 16 in ARM32, 32 in RISC-V)
   - How wide? (8, 16, 32, 64 bits)
   - Special registers? (PC, SP, Flags)

2. MEMORY MODEL:
   - Address space size
   - Endianness (little-endian vs big-endian)
   - Alignment requirements

3. DATA TYPES:
   - Integer sizes (byte, halfword, word, doubleword)
   - Floating-point (IEEE 754 single, double, extended)
   - SIMD (SSE, AVX, NEON — packed data types)

4. INSTRUCTION SET:
   - Opcode encoding (format, bit positions)
   - Addressing modes
   - Number and types of instructions

5. CALLING CONVENTIONS:
   - How functions pass arguments and return values
   - Which registers are caller-saved vs callee-saved

6. EXCEPTION/INTERRUPT MODEL:
   - How faults and interrupts are handled
   - Privilege levels (user mode vs kernel mode)
```

### ISA Encoding Example (RISC-V)

```
ADD rd, rs1, rs2  (add two registers)

 31      25 24    20 19    15 14  12 11     7 6      0
┌──────────┬────────┬────────┬──────┬────────┬────────┐
│ 0000000  │  rs2   │  rs1   │ 000  │   rd   │0110011 │
│ (funct7) │ 5 bits │ 5 bits │funct3│ 5 bits │(opcode)│
└──────────┴────────┴────────┴──────┴────────┴────────┘

For ADD x5, x6, x7 (x5 = x6 + x7):
  funct7 = 0000000
  rs2    = 00111  (x7 = register 7)
  rs1    = 00110  (x6 = register 6)
  funct3 = 000
  rd     = 00101  (x5 = register 5)
  opcode = 0110011

Binary: 0000000 00111 00110 000 00101 0110011
Hex:    0x00730233
```

---

## 9.3 Level 3: Microarchitecture

The microarchitecture is the **implementation** of the ISA. Multiple different microarchitectures can implement the SAME ISA.

**Example:** Intel's Core i7 (Nehalem), Core i7 (Sandy Bridge), Core i9 (Skylake), and Core i9 (Alder Lake) all implement the x86-64 ISA but have completely different microarchitectures.

### Microarchitectural Components

```
┌─────────────────────────────────────────────────────────────────┐
│                    MODERN OUT-OF-ORDER CPU MICROARCHITECTURE    │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   FRONT END                              │  │
│  │  Branch     Instruction  Instruction  Decode  Micro-op  │  │
│  │  Predictor  Cache (L1-I) Fetch Unit   Unit    Queue     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           │                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   OUT-OF-ORDER ENGINE                    │  │
│  │  Register   Reservation  Reorder      Retirement        │  │
│  │  Rename     Station      Buffer(ROB)  Unit              │  │
│  │  Unit       (RS)                                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           │                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   EXECUTION UNITS                        │  │
│  │  ALU0  ALU1  ALU2  FPU0  FPU1  Load  Store  Branch     │  │
│  │  (Int) (Int) (Int) (FP)  (FP)  Unit  Unit   Unit       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           │                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   MEMORY HIERARCHY                       │  │
│  │  L1-D Cache  L2 Cache   L3 Cache    Memory Controller  │  │
│  │  (32 KB)     (256 KB)   (16+ MB)    (to DRAM)          │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Out-of-Order Execution

Modern CPUs don't execute instructions in program order! They use **dynamic scheduling** to find independent instructions that can execute in parallel.

```
Program order:
  1: R1 = R2 + R3      (depends on nothing)
  2: R4 = R1 * 2       (depends on 1, must wait)
  3: R5 = R6 + R7      (depends on nothing — INDEPENDENT of 1,2!)
  4: R8 = R9 - R5      (depends on 3)
  5: R1 = R4 + R5      (depends on 2, 3)

Out-of-order execution:
  Issue 1 to ALU0 (cycle 1)
  Issue 3 to ALU1 simultaneously! (cycle 1) ← parallel!
  Issue 2 (cycle 2, after 1 completes)
  Issue 4 (cycle 2, after 3 completes, simultaneously with 2)
  Issue 5 (cycle 3, after 2 and 3 complete)

5 instructions complete in 3 cycles instead of 5 sequential!
```

---

## 9.4 Level 2: Logic Design (RTL Level)

At this level, the CPU is described in terms of **registers, logic gates, and their connections**. This is what hardware description languages (VHDL, Verilog, SystemVerilog) describe.

### RTL Implementation of a 2:1 Multiplexer

The mux is the fundamental routing element in a datapath:

```
          sel
           │
    A ────┬┼────▶ Y
    B ────┘│
           
Logic:  Y = (NOT sel AND A) OR (sel AND B)

Truth table:
  sel | A | B || Y
  ────┼───┼───┼┼───
   0  │ 0 │ 0 ││ 0    (sel=0 → Y=A)
   0  │ 0 │ 1 ││ 0
   0  │ 1 │ 0 ││ 1
   0  │ 1 │ 1 ││ 1
   1  │ 0 │ 0 ││ 0    (sel=1 → Y=B)
   1  │ 0 │ 1 ││ 1
   1  │ 1 │ 0 ││ 0
   1  │ 1 │ 1 ││ 1
```

### Verilog RTL Example: 8-bit Register

```verilog
module register_8bit (
    input  wire       clk,    // Clock signal
    input  wire       rst,    // Synchronous reset
    input  wire       load,   // Load enable
    input  wire [7:0] D,      // Data input
    output reg  [7:0] Q       // Data output
);
    always @(posedge clk) begin  // Triggered on rising clock edge
        if (rst)        Q <= 8'b0;  // Reset to 0
        else if (load)  Q <= D;     // Load new data
        // else: Q holds its current value
    end
endmodule
```

### Verilog RTL Example: Simple 8-bit ALU

```verilog
module alu_8bit (
    input  wire [7:0] A,        // Operand A
    input  wire [7:0] B,        // Operand B
    input  wire [2:0] op,       // Operation select
    output reg  [7:0] result,   // ALU result
    output wire       zero,     // Zero flag
    output wire       carry,    // Carry flag
    output reg        overflow  // Overflow flag
);
    reg [8:0] full_result; // 9-bit to capture carry
    
    always @(*) begin  // Combinational (no clock)
        case (op)
            3'b000: full_result = A + B;         // ADD
            3'b001: full_result = A - B;         // SUB
            3'b010: full_result = A & B;         // AND
            3'b011: full_result = A | B;         // OR
            3'b100: full_result = A ^ B;         // XOR
            3'b101: full_result = ~A;            // NOT
            3'b110: full_result = A << 1;        // SHL
            3'b111: full_result = A >> 1;        // SHR
            default: full_result = 9'b0;
        endcase
        result = full_result[7:0];
    end
    
    assign zero  = (result == 8'b0);
    assign carry = full_result[8];          // Bit 8 = carry out
endmodule
```

---

# SECTION 10: HARDWARE IMPLEMENTATION — LOGIC GATES, FLIP-FLOPS, ADDERS, REGISTERS

## 10.1 Logic Gates: The Fundamental Building Blocks

All CPU hardware is ultimately built from **logic gates** — circuits that implement Boolean functions using transistors.

### Basic Gate Implementations with CMOS

Modern CPUs use **CMOS (Complementary Metal-Oxide-Semiconductor)** transistors. Two types:
- **NMOS** (n-type): conducts when gate=HIGH
- **PMOS** (p-type): conducts when gate=LOW

```
CMOS NAND Gate (2-input):
                 VDD (+)
                  │
            ┌─────┴─────┐
            │     │     │
        ┌───┤PMOS1│    ┌┤PMOS2
        │   │     │    ││
       A    └──┬──┘   B└┤
              (F)        │
               ├─────────┤ ← Output Y
               │
           ┌───┤NMOS1  A
           │   └───┬───┘
               ┌───┤NMOS2  B
               │   └───┘
               │
              GND (-)

Y = NAND(A,B) = NOT(A AND B)

Truth:  A=0,B=0 → PMOS1 ON, PMOS2 ON, NMOS series OFF → Y=1
        A=0,B=1 → PMOS1 ON, NMOS series partial → Y=1
        A=1,B=0 → PMOS2 ON → Y=1
        A=1,B=1 → Both PMOS OFF, both NMOS ON → Y=0
```

### Complete Gate Library

```
Gate    Symbol    Operation           CMOS Implementation
─────────────────────────────────────────────────────────
NOT     ─[>o─    Y = NOT A           2 transistors (1P + 1N)
NAND    ─[&o─    Y = NOT(A AND B)    4 transistors
NOR     ─[≥1o─   Y = NOT(A OR B)    4 transistors
AND     ─[&─     Y = A AND B         6 transistors (NAND+NOT)
OR      ─[≥1─    Y = A OR B          6 transistors (NOR+NOT)
XOR     ─[=1─    Y = A XOR B         8-12 transistors

NAND and NOR are the UNIVERSAL gates:
  Any Boolean function can be built with NAND gates alone
  Any Boolean function can be built with NOR gates alone

The NAND gate is the most common in CMOS — it's faster and smaller
than AND because NAND is a natural CMOS operation (not an AND+NOT)
```

---

## 10.2 Flip-Flops: Sequential State Storage

A **flip-flop** is a 1-bit memory element. It stores state between clock edges. All registers are built from flip-flops.

### The D Flip-Flop (Most Common)

The D (Data) flip-flop captures the input D on the **rising edge of the clock** and holds it until the next rising edge.

```
SYMBOL:
        D ──┬── D| >──── Q
            │   ┤       
   CLK ─────┘   ├──── Q' (complement)
                |
                (positive edge-triggered)

TIMING:
   CLK:  ──┐ ┌──┐ ┌──┐ ┌──
           └─┘  └─┘  └─┘
   D:    ──────X────────X──   (changes any time)
   Q:    ───────────X──────   (changes only at rising edge)

Characteristic equation: Q(t+1) = D(t)  at clock edge
```

### D Flip-Flop Implementation from NAND Gates

```
SR Latch (asynchronous memory element):
        S ────[NAND]────┬──── Q
               ↑        └──▶ [NAND]────▶ Q'
        R ────[NAND]────┘

D Flip-Flop from SR latches + master-slave configuration:
           D ─────────────────────────────▶ D|
                                             |>──▶ Q  (slave latch)
           CLK ──┬──────────────────────▶ CLK|
                 └──NOT──▶ CLK'
                 
           Master latch captures D when CLK=0
           Slave latch captures Master when CLK=1 (rising edge)
           Total gates: ~8 NAND gates = ~32 transistors per bit
```

### Register Design (8-bit register = 8 D flip-flops)

```
           D7  D6  D5  D4  D3  D2  D1  D0
           │   │   │   │   │   │   │   │
         ┌─┴───┴───┴───┴───┴───┴───┴───┴─┐
         │  D|   D|   D|   D|   D|   D|   │
         │   > ─  > ─  > ─  > ─  > ─  >  │  All triggered by same CLK
         │  D|   D|   D|   D|   D|   D|   │
         └─┬───┬───┬───┬───┬───┬───┬───┬─┘
           │   │   │   │   │   │   │   │
           Q7  Q6  Q5  Q4  Q3  Q2  Q1  Q0
           └─────────────────────────────── CLK (common to all 8 FFs)

Load signal:  (Additional mux at input)
  Mux inputs: D(new) and Q(current feedback)
  Sel = LOAD: passes D(new) to flip-flop input
  Sel = HOLD: passes Q(current) back → register holds value
```

---

## 10.3 Adders: Arithmetic Building Blocks

### Half Adder

Adds two 1-bit numbers. Produces Sum and Carry.

```
Inputs: A, B
Outputs: Sum (S), Carry Out (Cout)

Truth Table:
  A | B | S | Cout
  ─────────────────
  0 | 0 | 0 |  0
  0 | 1 | 1 |  0
  1 | 0 | 1 |  0
  1 | 1 | 0 |  1

Boolean equations:
  S    = A XOR B
  Cout = A AND B

Gate diagram:
  A ──┬──[XOR]──── S
  B ──┘──[AND]──── Cout
```

### Full Adder

Adds three 1-bit numbers (A, B, and carry-in Cin). This is the standard component for multi-bit adders.

```
Inputs:  A, B, Cin
Outputs: Sum (S), Carry Out (Cout)

Truth Table:
  A | B | Cin | S | Cout
  ────────────────────────
  0 | 0 |  0  | 0 |  0
  0 | 0 |  1  | 1 |  0
  0 | 1 |  0  | 1 |  0
  0 | 1 |  1  | 0 |  1
  1 | 0 |  0  | 1 |  0
  1 | 0 |  1  | 0 |  1
  1 | 1 |  0  | 0 |  1
  1 | 1 |  1  | 1 |  1

Boolean equations:
  S    = A XOR B XOR Cin
  Cout = (A AND B) OR (B AND Cin) OR (A AND Cin)
       = AB + BCin + ACin

Two half-adder implementation:
  HA1: S1 = A XOR B,  C1 = A AND B
  HA2: S  = S1 XOR Cin, C2 = S1 AND Cin
  Cout = C1 OR C2
```

### Ripple Carry Adder (4-bit)

Chain 4 full adders to add 4-bit numbers:

```
   A3 B3    A2 B2    A1 B1    A0 B0
   │  │     │  │     │  │     │  │
  ┌┴──┴─┐  ┌┴──┴─┐  ┌┴──┴─┐  ┌┴──┴─┐
  │ FA3 │◀─│ FA2 │◀─│ FA1 │◀─│ FA0 │◀── Cin=0
  └──┬──┘  └──┬──┘  └──┬──┘  └──┬──┘
     │        │        │        │
     S3       S2       S1       S0

  Cout──▶ (overflow flag)

Example: 0101 (5) + 0011 (3):
  FA0: A=1, B=1, Cin=0 → S=0, Cout=1
  FA1: A=0, B=1, Cin=1 → S=0, Cout=1
  FA2: A=1, B=0, Cin=1 → S=0, Cout=1
  FA3: A=0, B=0, Cin=1 → S=1, Cout=0
  
  Result: S3S2S1S0 = 1000 = 8 ✓ (5+3=8)
  Cout = 0 (no overflow)
```

**Critical Path and Speed:**
```
Each full adder has carry propagation delay (T_FA ≈ 2 gate delays)
4-bit ripple carry total delay = 4 × T_FA = 8 gate delays

For 32-bit adder:
  Ripple carry delay = 32 × T_FA = 64 gate delays = ~6.4 ns at 1ns/gate
  At 5 GHz, one cycle = 200 ps → too slow!
```

### Carry Lookahead Adder (CLA)

Eliminates the ripple-carry delay by computing carry signals in parallel using **generate** and **propagate** logic:

```
For each bit position i, define:
  Generate: Gi = Ai AND Bi    (this position ALWAYS generates a carry)
  Propagate: Pi = Ai XOR Bi   (this position PROPAGATES an incoming carry)

Then carry at each position:
  C0 = Cin
  C1 = G0 + P0·C0
  C2 = G1 + P1·G0 + P1·P0·C0
  C3 = G2 + P2·G1 + P2·P1·G0 + P2·P1·P0·C0
  C4 = G3 + P3·G2 + P3·P2·G1 + P3·P2·P1·G0 + P3·P2·P1·P0·C0

All carries are computed simultaneously with just 2 levels of logic!

Delay of 4-bit CLA: ~4 gate delays (vs 8 for ripple carry)
For 32-bit CLA:    ~10 gate delays (vs 64 for ripple carry)
```

**This is why modern CPUs can add 64-bit numbers in a single clock cycle at GHz speeds.**

---

## 10.4 The Complete Register File Design

A register file is a collection of registers with a read/write port interface.

### 3-Port Register File (2 read, 1 write — used in RISC ALU)

```
                REGISTER FILE (8 registers × 8-bit)

  ReadAddr1 [2:0] ──▶ ┌──────────────────────────────────┐
  ReadAddr2 [2:0] ──▶ │         3-to-8 DECODER           │
  WriteAddr [2:0] ──▶ │         (for each port)           │
                      └──────────────────────────────────┘
                             │  (8 select lines)
   WriteData[7:0] ──▶        ▼
   WriteEn        ──▶ ┌──────────────────────────────────┐
                      │   REG0  REG1  REG2  REG3          │
                      │  [7:0] [7:0] [7:0] [7:0]  ...    │
                      │                                   │
                      │   REG4  REG5  REG6  REG7          │
                      │  [7:0] [7:0] [7:0] [7:0]         │
                      └──────────────────────────────────┘
                             │                │
                             ▼                ▼
   ReadData1[7:0] ◀──── 8×8-bit MUX    8×8-bit MUX ──▶ ReadData2[7:0]
                        (sel=Addr1)     (sel=Addr2)
```

### Reading from Register File (Combinational)

```verilog
// Read is purely combinational (asynchronous)
assign ReadData1 = registers[ReadAddr1];  // Instant (combinational)
assign ReadData2 = registers[ReadAddr2];  // Instant (combinational)
```

### Writing to Register File (Clocked)

```verilog
// Write is synchronous (clocked)
always @(posedge clk) begin
    if (WriteEn)
        registers[WriteAddr] <= WriteData;  // Write on clock edge
end
```

---

## 10.5 Complete Simple CPU: Tying It All Together

Let's design a minimal but complete 8-bit CPU datapath showing how all components interconnect:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                      MINIMAL 8-BIT CPU SCHEMATIC                            │
│                                                                              │
│   ┌──────────┐     16-bit Address Bus                                       │
│   │    PC    │───────────────────────────────────────────▶ Memory           │
│   │  16-bit  │                                               │               │
│   └──────────┘                                            8-bit Data Bus    │
│        ▲ ▲                                                    │               │
│        │ └──────── MUX ◀── PC+1 (incremented)                │               │
│        │            ▲                                          │               │
│        │            └──────────────────── JMP address         │               │
│        │                                                       ▼               │
│        │                                               ┌──────────┐           │
│        │                                               │    IR    │           │
│        │                                               │  8-bit   │           │
│        │                                               └────┬─────┘           │
│        │                                                    │                │
│        │                                               ┌────▼──────────────┐  │
│        │                                               │  Control Unit     │  │
│        └────────────────────────────────────────────── │  (FSM + decoder)  │  │
│                                                        └────┬──────────────┘  │
│                                    Control Signals          │                │
│                           ┌─────────────────────────────────┘                │
│                           ▼                                                  │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐              │
│  │  A   │  │  B   │  │  C   │  │  D   │  │  TMP │  │ MDR  │  (8-bit each) │
│  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘              │
│     └─────────┴──────────┴──────────┴─────────┴─────────┴──▶               │
│                              8-BIT INTERNAL BUS                              │
│     ┌────────────────────────────────────────────────────────               │
│     │                         8-BIT INTERNAL BUS                            │
│     └──────────────────────────────────────────────────────                 │
│                                    │                                         │
│                              ┌─────▼────┐                                   │
│                              │          │ ◀──── TMP register (2nd input)    │
│                              │   ALU    │                                   │
│                              │          │                                   │
│                              └─────┬────┘                                   │
│                                    │                                         │
│                         Result on Internal Bus                               │
│                                    │                                         │
│                              ┌─────▼────┐                                   │
│                              │  FLAGS   │ Z, S, CY, P, AC                   │
│                              └──────────┘                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 10.6 CMOS Technology and Transistor Count

To appreciate the scale of modern CPUs:

```
Processor        Year   Process Node   Transistors
────────────────────────────────────────────────────
Intel 4004       1971   10,000 nm      2,300
Intel 8085       1976    3,000 nm      6,500
Intel 8086       1978    3,000 nm     29,000
Intel 80386      1985    1,500 nm    275,000
Intel Pentium    1993      800 nm  3,100,000
Intel Core2 Duo  2006       65 nm  291,000,000
Intel Core i7 (Sandy Bridge) 2011   32 nm   1,160,000,000
AMD EPYC (Rome)  2019        7 nm  39,540,000,000
Apple M1         2020        5 nm  16,000,000,000
Apple M4         2024        3 nm  28,000,000,000

Moore's Law (1965): transistor count doubles approximately every 2 years
Physical limit: gate oxide ~1 nm thin, approaching atomic scale
```

### From Transistors to CPU: The Stack

```
2 transistors       → 1 inverter (NOT gate)
4 transistors       → 1 NAND2 gate
~36 transistors     → 1 D flip-flop
~8 flip-flops       → 1 byte register
~64 flip-flops      → 8-byte (64-bit) register
~100 transistors    → 1 full adder
~3,000 transistors  → 64-bit ripple carry adder
~1,500 transistors  → 64-bit carry lookahead adder
~100,000 transistors → Simple 8-bit ALU + register file
~1,000,000 transistors → Simple pipelined CPU core
~1,000,000,000 transistors → Modern out-of-order superscalar core + caches
```

---

## 10.7 Summary: The Complete Picture

Let's trace one final example — the complete journey of a single instruction through every abstraction level:

**The instruction: `int c = a + b;` in C**

```
LEVEL 6 (Application):
    c = a + b;   ← human-readable C code

LEVEL 5 (Compiler output — ISA level):
    LDR R0, [SP, #4]     ; load 'a' from stack into R0
    LDR R1, [SP, #8]     ; load 'b' from stack into R1
    ADD R2, R0, R1       ; R2 = R0 + R1
    STR R2, [SP, #12]    ; store 'c' to stack

LEVEL 4 (ISA encoding — machine code):
    ADD R2, R0, R1 → 0xE0802001 (ARM32 encoding)
    Binary: 1110 0000 1000 0000 0010 0000 0000 0001

LEVEL 3 (Microarchitecture — pipeline stages):
    IF:  Fetch 0xE0802001 from instruction cache
    ID:  Decode: R-type ADD, src1=R0, src2=R1, dst=R2
         Read R0=5, R1=3 from register file
    EX:  ALU: 5 + 3 = 8, flags: Z=0, S=0, CY=0, OF=0
    MEM: No memory access (R-type instruction)
    WB:  Write 8 to R2 in register file

LEVEL 2 (Logic design):
    64-bit CLA receives inputs [A=0x05, B=0x03]
    G bits, P bits computed in parallel
    All carry bits computed simultaneously
    Sum output: 0x08 available after ~10 gate delays = ~1 ns

LEVEL 1 (Circuit):
    Each logic gate: CMOS transistor pair switching 0V/1.2V
    Switching time: ~100 picoseconds per gate
    Dynamic power: P = C × V² × f × α (switching activity)

LEVEL 0 (Physics):
    Electrons tunnel through 1nm gate oxide
    Quantum mechanical effects govern transistor behavior
    Carrier mobility in silicon determines switching speed
```

---

## Final Summary: CPU Design Core Principles

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     CPU DESIGN: CORE PRINCIPLES SUMMARY                    │
│                                                                             │
│  1. FETCH-DECODE-EXECUTE: The universal CPU operational loop                │
│     All CPUs, from 8085 to M4, obey this fundamental cycle                 │
│                                                                             │
│  2. STRUCTURE: CPU = CU + ALU + Registers                                  │
│     CU orchestrates; ALU computes; Registers store working data            │
│                                                                             │
│  3. BUSES: Address (where) + Data (what) + Control (how/when)              │
│     N address bits → 2^N addressable locations                             │
│                                                                             │
│  4. TIMING: T-states → Machine Cycles → Instruction Cycles                 │
│     Control Unit is an FSM driving the datapath through states             │
│                                                                             │
│  5. ARCHITECTURE: Von Neumann (simple) → Harvard (fast) → Modified (both) │
│     Modern CPUs: Von Neumann main memory + Harvard caches                  │
│                                                                             │
│  6. DATAPATH: RTL describes data movement; Control signals route data      │
│     Forwarding paths avoid stalls; Muxes select between paths              │
│                                                                             │
│  7. IMPLEMENTATION: Single < Multi-cycle < Pipeline for performance        │
│     Hazards (structural/data/control) are the pipeline enemy               │
│     Forwarding, prediction, and stalls are the solutions                   │
│                                                                             │
│  8. RISC vs CISC: RISC = simple instructions + compiler optimization       │
│     CISC = rich instructions + hardware complexity                          │
│     Modern: CISC ISA, RISC microarchitecture (x86 μops)                    │
│                                                                             │
│  9. ABSTRACTION: Physics → Transistors → Gates → RTL → ISA → Software     │
│     Each level hides complexity; contract between levels enables design    │
│                                                                             │
│  10. HARDWARE: 2 transistors=gate; 36=FF; 3000=adder; 1B=modern CPU core  │
│      Moore's Law × 60 years = 10^7 increase in transistor density         │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

*End of Complete CPU Design Course — University Level*

*Topics covered: FDE cycle, CPU structure, buses, instruction timing, architectures, datapath, single/multi/pipelined CPU, RISC/CISC, clock, flags, abstraction levels, gates, flip-flops, adders, and register design.*
