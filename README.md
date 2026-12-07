# MyCpu

A simple 8-bit, bus-based CPU datapath and control unit built in **Logisim-evolution v3.8.0**.

- Project file: `MyCpu.circ`
- Requires: [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) 3.8.0 or newer
- Libraries used: Wiring, Gates, Plexers, Arithmetic, Memory, I/O, TTL, TCL, Base, BFH-Praktika, Input/Output-Extra, Soc

> **Note:** The pins in this project are unlabeled, so the descriptions below are based on the structure of each circuit (component types, widths and wiring). Pin roles marked *(inferred)* should be checked against the schematic.

## Getting started

1. Open `MyCpu.circ` in Logisim-evolution.
2. In the Explorer pane, double-click a circuit to view it.
3. The top-level CPU is **`control_unit`**. Open it to see the instruction register, decoder, step counter, register file, ALU and the internal data bus.
4. Enable the clock with **Simulate → Ticks Enabled** (or use **Ctrl+K** for manual ticks).

> The circuit named `main` (the project's default "main" circuit) is the **8-bit register** used as a building block by the other circuits, not the whole CPU.

## Circuit overview

| Circuit | Purpose |
|---|---|
| `main` | 8-bit register with parallel load: 8 D flip-flops, each fed by a 2:1 mux that chooses between new data and the flip-flop's own output (hold). One shared clock and one shared load/select line. 8 data inputs, 8 outputs. |
| `all_memory` | Register file of 8 registers × 8 bits. Contains 8 instances of `main`, a 3-bit demultiplexer (with enable) that picks which register is written, and eight 8:1 multiplexers (3-bit select) that pick which register is read out. |
| `cnter` | 3-bit synchronous counter built from three J-K flip-flops and an AND gate. Used for the control unit's timing steps *(inferred)*. |
| `instruction_register` | 16-bit instruction register made from two `main` (8-bit) registers sharing clock/load lines. 16 inputs, 16 outputs. |
| `enabler` | 8-bit tri-state gate: eight 1-bit demultiplexers with tri-state outputs and a common enable. Places data on the shared bus only when enabled, otherwise high-impedance (`Z`). |
| `threeChannelMux` | 3-bit-wide 2:1 multiplexer: three multiplexers sharing one select pin. |
| `control_unit` | Top-level CPU. Combines the instruction register, instruction decoding logic, step counter, register file, ALU and bus enablers. See below. |
| `Half_adder` | XOR (sum) + AND (carry). |
| `Full_adder` | Two half adders + OR gate for carry-out. |
| `EightBitAdder` | 8-bit ripple-carry adder made from 8 `Full_adder` circuits. |
| `AdderSubtractor` | 8-bit adder/subtractor: each B input is XORed with a mode pin, and the same pin drives the carry-in (two's-complement subtraction). Built from 8 XOR gates + 8 `Full_adder` circuits. 8-bit result output. |

## Hierarchy

```
control_unit
├── instruction_register
│   └── main ×2            (high/low byte)
├── cnter                  (step counter)
├── threeChannelMux
├── enabler ×3             (bus drivers: instruction fields, register-file output, ALU result)
├── all_memory             (register file)
│   └── main ×8
├── main ×2                (additional 8-bit registers, e.g. accumulator / temporary)
└── AdderSubtractor        (ALU)
    └── Full_adder ×8
        └── Half_adder ×2
```

`EightBitAdder` is included in the project but is not instantiated by `control_unit`; `AdderSubtractor` is the adder that is used.

## Instruction format

The CPU takes a **16-bit instruction** on the 16 input pins of `control_unit`. The pins are loaded into `instruction_register`, then split into four fields:

```
  bit:   15 14 │ 13 12 11 │ 10  9  8 │  7  6  5  4  3  2  1  0
        ┌──────┼──────────┼──────────┼──────────────────────────┐
        │  OP  │   DEST   │   SRC    │          VALUE           │
        └──────┴──────────┴──────────┴──────────────────────────┘
         2 bits   3 bits     3 bits             8 bits
```

| Field | Bits | Width | Where it goes in `control_unit` |
|---|---|---|---|
| **OP** | 15–14 | 2 | Feeds a 2-bit demultiplexer that decodes the operation. One decoded output drives the `AdderSubtractor` mode pin (add/subtract). *(inferred)* |
| **DEST** | 13–11 | 3 | Register-file **write address**: picks which of the 8 registers in `all_memory` is written. It is also one of the two inputs of `threeChannelMux`. |
| **SRC** | 10–8 | 3 | Register-file **read address**: picks which register is read onto the bus. It is the other input of `threeChannelMux`, which chooses between SRC and DEST for the read address. *(inferred)* |
| **VALUE** | 7–0 | 8 | Immediate/constant byte. Goes through an `enabler` onto the 8-bit internal data bus, and also into an 8-input OR gate used by the decoder. |

Bit numbering follows the input pin order on `control_unit`: the top pin is bit 0 (least significant) and the bottom pin is bit 15.

Example encoding (the layout only, not a documented opcode):

```
  OP  DEST  SRC   VALUE
  10  011   001   0010 1010      =  0x992A
       R3    R1       42
```

```
                       ┌─────────────┐   VALUE (7-0) ──► enabler ──► data bus
 16-bit instruction ──►│ instruction │   DEST (13-11) ──► register-file write address
                       │  register   │──►SRC  (10-8)  ──┐
                       └─────────────┘   DEST (13-11) ──┴─► threeChannelMux ──► read address
                                         OP   (15-14) ──► 2-bit demux ──► ALU mode / control
```

> The field boundaries come from tracing the wires, since the pins and signals have no labels in the schematic. The mapping from OP values to named operations isn't labeled in the project, so check it against the schematic before relying on it.

## `control_unit` in more detail

Inputs:
- 16 instruction-bit pins
- 1 additional control pin *(inferred: reset/run)*
- A clock

Main sections:
- **IR section**: the instruction register (`instruction_register`) holds the current instruction. An 8-input OR gate and a 2-bit demultiplexer are used in decoding.
- **Decoder / sequencer**: AND/NOR/NOT/OR gate logic combined with the 3-bit `cnter` produces the control signals (register load, bus enable, ALU mode) for each step.
- **Internal data bus**: an 8-bit bus (labeled "Internal Data Bus" in the schematic) shared by the register file, working registers and ALU. Three `enabler` tri-state drivers put data onto the bus (instruction fields, register-file output and ALU result); other blocks read from the bus directly.
- **Register file**: `all_memory` with 8 general-purpose 8-bit registers. Its write-data inputs connect directly to the internal bus (there is no enabler on the input side), and its read output is driven back onto the bus through an `enabler`.
- **ALU**: `AdderSubtractor` fed by two 8-bit `main` registers, with its result driven back onto the bus through an `enabler`.

## Building blocks, bottom-up

1. `Half_adder` → `Full_adder` → `EightBitAdder` / `AdderSubtractor`
2. `main` (8-bit register) → `instruction_register`, `all_memory`
3. `enabler` (tri-state bus driver), `threeChannelMux` and `cnter` support the control logic
4. All of the above come together in `control_unit`

## Known quirks

- The file's default circuit (`main`) is a register, not the CPU. Open `control_unit` to work with the full design.
- Input/output pins have no labels. Adding labels in Logisim (select a pin → set the *Label* attribute) would make the design much easier to follow.
