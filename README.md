# Stack and Nested Subroutine Calls in CPU Sim (`StackMachine`)

**Course:** CSL 327 — Computer Architecture Lab (Fall 2026)  
**Institution:** Bahria University, Islamabad Campus (H-11) — Department of Computer Science  
**Section:** BS-CS (5A)  
**Instructor:** Mr. Ihtisham Ullah  

### Group Members
* **Shaheer Hussain** (`09-134242-043`)
* **Suleman Khan** (`09-134242-029`)

---

## Overview

`StackMachine` extends the 16-bit `MyBaseMachine` architecture in **CPU Sim** with a hardware-bounded **64-word LIFO stack** (`0x700–0x73F`), three dedicated control/buffer registers (`SP`, `SB`, `FAULT`), **13 custom microinstructions**, and four new ISA instructions (`PUSH`, `POP`, `CALL`, `RET`).

In the baseline machine, unconditional branching (`BUN`) overwrites `PC` and discards the caller's return address, making nested subroutine calls and recursion impossible. By isolating stack traffic onto a parallel datapath (`SP` for 12-bit stack addressing and `SB` for 16-bit stack data buffering), `StackMachine` preserves nested return addresses automatically while enforcing hardware overflow and underflow protection before any out-of-bounds memory write or pointer corruption occurs.

---

## System Architecture & Memory Map

* **Word & Address Width:** 16-bit data word, 12-bit address bus (`4,096 × 16-bit` `MAIN` RAM), indexed left-to-right (`MSB = Bit 0`).
* **Dual-Path Datapath Isolation:**
  * **Address Bus (12-bit):** `AR` (`MAR`) addresses `MAIN RAM` during instruction fetch and direct memory instructions; `SP` addresses `MAIN RAM` during stack operations.
  * **Data Bus (16-bit):** `DR` (`MDR`) routes operands to the ALU; `SB` (Stack Buffer) transfers 16-bit `AC` values or zero-extended 12-bit `PC` return addresses (`SB[4..15]`) between `MAIN[SP]` and internal registers.
* **Unified RAM Partitioning:**

| Address Range (Hex) | Address Range (Decimal) | Size | Allocation |
| :--- | :--- | :--- | :--- |
| `0x000 – 0x6FF` | `0 – 1791` | 1,792 words (43.75%) | Program code and `.data` variables |
| `0x700 – 0x73F` | `1792 – 1855` | 64 words (1.56%) | Reserved hardware LIFO stack (`SP` grows upward) |
| `0x740` | `1856` | Guard boundary | Hardware overflow guard (`TEST_NOT_FULL` halts prior to write) |
| `0x741 – 0xFFF` | `1857 – 4095` | 2,239 words (54.66%) | Upper memory space |

### Register Set (10 Total)

| Register | Width | Initial Value | Role |
| :--- | :--- | :--- | :--- |
| `PC` | 12-bit | `0x000` (`0`) | Program Counter (holds next instruction / return address) |
| `AR` (`MAR`) | 12-bit | `0x000` (`0`) | Memory Address Register for fetch and `CALL` target |
| `IR` | 16-bit | `0x0000` | Instruction Register (`OP[0..3] \| ADDR[4..15]`) |
| `DR` (`MDR`) | 16-bit | `0x0000` | Memory Data Register for base ALU operations |
| `AC` | 16-bit | `0x0000` | Accumulator |
| `E` | 1-bit | `0` | Carry / overflow flag |
| `S` | 1-bit | `0` | Halt status bit (`1` = Machine Halted) |
| **`SP`** *(Added)* | **12-bit** | **`0x700` (`1792`)** | **Stack Pointer (always points to the next free stack slot)** |
| **`SB`** *(Added)* | **16-bit** | **`0x0000`** | **Stack Buffer (stages `AC[0..15]` or zero-extended `PC[4..15]`)** |
| **`FAULT`** *(Added)* | **2-bit** | **`0`** | **Hardware fault status (`0` = Normal, `1` = Stack Full, `2` = Stack Empty)** |

---

## Instruction Set Architecture (19 Instructions)

All **15 base instructions** from `MyBaseMachine` (`MUL`, `SUB`, `BUN`, `ISZ`, `STA`, `XOR`, `NAND`, `NOR`, `ADD`, `AND`, `OR`, `HLT`, `NOT`, `OUT`, `INP`) are preserved without modification, alongside **4 new stack instructions**:

| Mnemonic | Hex Opcode | Binary Encoding (`MSB = Bit 0`) | Format | Addressing Mode | RTL Operation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`CALL`** | `0xD` | `1101 AAAA AAAA AAAA` | `OP + ADDR` | Direct (`ADDR`) / Stack-Indirect (`SP`) | `MAIN[SP] ← 0x0 \|\| PC`, `SP ← SP + 1`, `PC ← AR` |
| **`PUSH`** | `0xE003` | `1110 0000 0000 0011` | `REGISTER` | Stack-Indirect (`SP`) / Implied `AC` | `MAIN[SP] ← AC`, `SP ← SP + 1` |
| **`POP`** | `0xE004` | `1110 0000 0000 0100` | `REGISTER` | Stack-Indirect (`SP`) / Implied `AC` | `SP ← SP - 1`, `AC ← MAIN[SP]` |
| **`RET`** | `0xE005` | `1110 0000 0000 0101` | `REGISTER` | Stack-Indirect (`SP`) | `SP ← SP - 1`, `PC ← MAIN[SP][4..15]` |

* **Word Utilization Trade-Off:** Storing a 12-bit `PC` inside a 16-bit RAM slot utilizes `75%` of the word (`12 / 16` bits). `CALL` executes `SB_CLEAR` prior to `SB_FROM_PC` to zero-extend bits `0..3` so stale upper bits from prior 16-bit `PUSH` operations never corrupt saved return addresses.

---

## Control Unit Microcode & Timing (`T0–T10`)

Every instruction begins with the shared 5-cycle fetch sequence (`T0–T4`). At `T5`, stack instructions run a hardware boundary comparator (`TEST_NOT_FULL` for `PUSH`/`CALL`; `TEST_NOT_EMPTY` for `POP`/`RET`) configured with `omission = 3`:
* **Valid Bounds (`Test == True`):** Skips the 3 fault microsteps (`FAULT_1`/`FAULT_2`, `HALT`, `End`) and executes the stack transfer.
* **Boundary Violation (`Test == False`):** Executes `FAULT ← 1` (Full) or `FAULT ← 2` (Empty), sets `S ← 1` (`HALT`), and terminates before modifying `SP` or `MAIN RAM`.

| Cycle | `PUSH` (Normal) | `POP` (Normal) | `CALL` (Normal) | `RET` (Normal) | Fault Path (`T5` Fails) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`T0–T4`** | `AR←PC` → `IR←MAIN[AR]` → `PC←PC+1` → `AR←IR[4..15]` → `Decode IR` | *(Same)* | *(Same)* | *(Same)* | *(Same)* |
| **`T5`** | `SP < 0x740` (skip 3) | `SP > 0x700` (skip 3) | `SP < 0x740` (skip 3) | `SP > 0x700` (skip 3) | Boundary test fails (no skip) |
| **`T6`** | `SB ← AC` | `SP ← SP - 1` | `SB ← 0x0000` | `SP ← SP - 1` | `FAULT ← 1` (Full) or `2` (Empty) |
| **`T7`** | `MAIN[SP] ← SB` | `SB ← MAIN[SP]` | `SB[4..15] ← PC` | `SB ← MAIN[SP]` | `S ← 1` (`HALT`) |
| **`T8`** | `SP ← SP + 1` | `AC ← SB` | `MAIN[SP] ← SB` | `PC ← SB[4..15]` | `End` (Reset `T0`) |
| **`T9`** | `End` (Reset `T0`) | `End` (Reset `T0`) | `SP ← SP + 1` | `End` (Reset `T0`) | — |
| **`T10`** | — | — | `PC ← AR` (then `End`) | — | — |

### Cycle Overhead Verification (`Step by Micro`)
* **Protected `CALL` (`StackMachine`):** **6 execute steps** (`11` total including fetch).
* **Unchecked `CALL` (Baseline without `TEST_NOT_FULL`):** **5 execute steps** (`10` total including fetch).
* **Result:** Full hardware overflow protection costs **+1 microstep (`10%` total cycle overhead)** while producing the identical post-call state (`PC = 3`, `SP = 1793`, `MAIN[1792] = 0001`).

---

## Verification & Test Suite

All assembly test programs are verified in CPU Sim starting from a clean reset (`PC = 0`, `AC = 0`, `SP = 1792`, `FAULT = 0`, stack RAM `0x700–0x73F = 0000`):

| Test Program | Description | Input | Expected Output & Final Machine State |
| :--- | :--- | :--- | :--- |
| **Test 1: `PUSH` / `POP`** | Pushes `7`, overwrites `AC` with `9`, pops `7` back | `7`, `9` | `Out = 7`, `SP = 1792`, `FAULT = 0`, `MAIN[1792] = 0007` |
| **Test 2: Nested `CALL` + `ADD`** | `START` calls `SUB_A`, reads input, calls `SUB_B` (`+1`), unwinds via two `RET`s | `5` | `Out = 6`, `SP = 1792`, `MAIN[1792] = 0001`, `MAIN[1793] = 0005` |
| **Test 3A: Empty `POP` Guard** | Executes `POP` immediately at `SP = 1792` | — | Halts immediately: `SP = 1792`, `FAULT = 2` |
| **Test 3B: Empty `RET` Guard** | Executes `RET` immediately at `SP = 1792` | — | Halts immediately: `SP = 1792`, `FAULT = 2` |
| **Test 3C: `PUSH` Loop Overflow** | Infinite `PUSH` loop (`BUN LOOP`) fills 64 words and attempts 65th push | `7` | Halts on 65th push: `SP = 1856`, `FAULT = 1`, `MAIN[1856] = 0000` |
| **Test 3D: Unbounded Recursion Guard** | Self-recursive `CALL REC` runs 64 calls and attempts 65th call | — | Halts on 65th call: `SP = 1856`, `FAULT = 1`, `MAIN[1856] = 0000` |
| **Test 4: Recursive Factorial (`N!`)** | Combines `CALL`/`RET` and `PUSH`/`POP` stack frames to compute `N!` recursively (`test4_recursive_factorial.a`) | `0` / `5` / `7` / `33` | `0 → Out = 1`; `5 → Out = 120`; `7 → Out = 5040` (`SP = 1792`); `33 →` Halts at `SP = 1856`, `FAULT = 1` |

---

## How to Run in CPU Sim

1. Open **CPU Sim 4.0.11** and load the machine file (`File → Open Machine` → `StackMachine`).
2. Set the register display radix to **Unsigned Dec** (`Right-click Register Window → Unsigned Dec`) so 12-bit addresses (`1792–1856`) and 2-bit `FAULT` codes (`0`, `1`, `2`) display without two's complement sign inversion.
3. Open any `.a` test file (`File → Open Text`).
4. **Reset Order (Important):**
   * Click **Execute → Clear, Reset, and Load** (or clear registers/RAM **before** assembling—resetting after assembly zeroes `MAIN RAM`).
   * Click **Execute → Assemble & Load** (`Ctrl+L`).
5. Click **Execute → Run** (`Ctrl+G`) for full execution, or **Execute → Step by Micro** to inspect individual `T0–T10` register transfers.

---

## Repository Contents

* `StackMachine` — CPU Sim XML hardware architecture and microcode definition
* `tests/` — Assembly verification programs (`Tests 1, 2, 3A–3D`, and `test4_recursive_factorial.a`)
* `report/` — Technical project report (`.pdf`)
* `slides/` — Project presentation deck (`.pptx`)
