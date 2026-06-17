# Basic Computer with Control Unit — Logisim

> A hardware implementation of a subset of the **Mano Basic Computer** in Logisim: a complete datapath (registers, ALU, RAM, common bus) driven by a hardwired control unit that fetches, decodes, and executes a real program cycle by cycle.

![Logisim](https://img.shields.io/badge/Logisim-2.7.1-2E7D32)
![Architecture](https://img.shields.io/badge/Computer-Architecture-444)
![Digital Logic](https://img.shields.io/badge/Digital-Logic-555)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-lightgrey)

---

## Overview

This project builds a working slice of a classic accumulator-based computer entirely from digital logic gates and components — no high-level abstractions. It models how a CPU actually executes instructions: data moves between registers over a shared bus, an ALU performs arithmetic and logic, and a **control unit** orchestrates every register load, bus selection, and ALU operation on a precise clock-cycle timeline.

The work spans two milestones:

- **Milestone 1 — the datapath.** A memory system, a group of registers, and an ALU, all connected through a common 16-bit bus with 3-line select. At this stage the micro-operations (RTLs) are driven manually to prove the datapath computes correctly.
- **Milestone 2 — the control unit.** Decoders, a sequence counter, and gate logic that generate the control signals automatically, so the machine fetches and executes a stored program on its own.

## Architecture

```mermaid
flowchart LR
    RAM[("RAM&nbsp;256×16")]
    subgraph REG["Registers (as counters: LD / INC / CLR)"]
      AR
      PC
      DR
      AC
      IR
      TR
    end
    ALU{{"ALU&nbsp;(C2 C1 C0)"}}
    CU["Control Unit<br/>Sequence Counter · Decoders · Gate Logic"]
    BUS(["Common 16-bit Bus — S2 S1 S0 select"])

    REG <--> BUS
    RAM <--> BUS
    AR --> RAM
    DR --> ALU
    AC --> ALU
    ALU --> AC
    CU -. "load / inc / clr" .-> REG
    CU -. "C2 C1 C0" .-> ALU
    CU -. "S2 S1 S0" .-> BUS
    CU -. "read / write" .-> RAM
```

### Components

- **Memory (RAM):** 256 words × 16 bits. The Address Register (AR) drives the address lines; data I/O is connected to the common bus.
- **Registers:** `AR`, `DR`, `TR`, `AC`, `PC`, `IR`. Since the basic registers have no increment/clear, they are implemented as **counters**, which provide load, increment, and clear — exactly what the instruction timings require.
- **ALU:** two inputs (A from `DR`, B from `AC`) selected by `C2 C1 C0`:

  | C2 C1 C0 | Function           |
  |:--------:|:-------------------|
  | 001      | Transfer A         |
  | 010      | Add (A + B)        |
  | 011      | Subtract (A − B)   |
  | 100      | Multiply (A × B)   |
  | 101      | Divide (A / B)     |
  | 110      | Complement A       |
  | 111      | A XOR B            |

- **Common bus:** controlled buffers and splitters implement a 16-bit shared bus, with the source chosen by `S2 S1 S0`:

  | S2 S1 S0 | Source |
  |:--------:|:-------|
  | 001      | Memory |
  | 010      | AR     |
  | 011      | PC     |
  | 100      | DR     |
  | 101      | AC     |
  | 110      | IR     |
  | 111      | TR     |

- **Control unit:** a sequence counter generates timing signals `T0…T6`; a decoder turns the IR opcode into instruction lines `D1…D7`; combinational gate logic ANDs/ORs these together to produce every control signal (`LDAC`, `LDAR`, `LDDR`, `LDPC`, `LDTR`, `READ`, `WRITE`, `PC_INC`, `INC_DR`, `CLR_SC`, the bus selects, and the ALU selects).

## What It Runs

The control unit is built to execute the following program, which loops three times and produces `A = 101`, `C = 35`:

```asm
        ORG 0
LOP,    LDA A        ; AC <- A
        XOR B        ; AC <- AC XOR B
        ADD A        ; AC <- AC + A
        STA A        ; A  <- AC
        LDA A
        DIV B        ; AC <- AC / B
        ADD C
        STA C        ; C  <- AC
        ISZ i        ; i++, skip next if zero
        BUN LOP      ; loop back
        HLT
A,      DEC 15
B,      DEC 5
C,      DEC 0
i,      DEC -3
```

Implemented instruction set: **`LDA`, `STA`, `ISZ`, `BUN`, `ADD`, `DIV`, `XOR`**. Two non-standard operations — `DIV` (divide) and `XOR` — reuse the unused `BSA` and `AND` opcodes respectively.

### Instruction cycle

Every instruction shares the same fetch/decode phase and then branches by opcode:

- **T0:** `AR ← PC`
- **T1:** `IR ← M[AR]`, `PC ← PC + 1`
- **T2:** decode opcode → assert one of `D1…D7` (direct addressing only, so execution begins at **T3**)
- **T3 onward:** instruction-specific micro-operations (e.g. `LDA`: `DR ← M[AR]` then `AC ← DR`)

A synchronous flip-flop is added on the counter registers' clear lines, because Logisim's counter `CLR` is asynchronous — this forces the clear to take effect cleanly on the clock edge.

## Repository Contents

```
basic-computer-logisim/
├── mile2t.circ     # the complete Logisim circuit (Milestone 1 datapath + ALU + Milestone 2 control unit)
└── README.md
```

The `mile2t.circ` file contains two sub-circuits: **Milestone 1** (the top-level datapath and control) and **ALU** (the arithmetic/logic unit).

## How to Open & Run

1. Install **Logisim** (this circuit was built with version **2.7.1** — [download here](http://www.cburch.com/logisim/)). Java is required.
2. Open `mile2t.circ` in Logisim.
3. Load the program's machine code into the RAM (right-click the RAM → **Load Image**), or enter values manually. Tip: save memory contents to a `.txt` file so they persist between sessions.
4. Use the **Clock** (or tick manually with **Ctrl+T**) and watch the registers update each cycle. The accumulator and memory will converge to the program's expected results (`A = 101`, `C = 35`).

To test the Milestone 1 datapath independently, you can preload memory (e.g. `M[0]=10, M[1]=−5, M[3]=2`) and step the micro-operations that compute `M[2] = M[0] / −M[1]` and `M[4] = M[2] − (M[3] + 1)`, which yields `−5` in `M[4]`.

## Concepts Demonstrated

- Datapath design: register file, ALU, and a shared bus with tri-state-style controlled buffers
- Hardwired control unit design: sequence counter, opcode decoding, and timing-driven control signals
- Translating an instruction set into register-transfer micro-operations and clock-cycle timing
- Building arithmetic/logic hardware (add, subtract, multiply, divide, XOR, complement) under a unified control encoding
- Practical digital-design discipline: tunnels for clean routing, synchronous clear handling

## Academic Context & Usage

Built for **Computer Organization and System Programming (CSEN/CSIS 402)** at the German University in Cairo (GUC), Spring 2026 — Milestones 1 and 2.

© 2025. All rights reserved. Shared as a portfolio and demonstration piece. You are welcome to view and explore it, but it is **not** licensed for reuse or submission as your own academic work.
