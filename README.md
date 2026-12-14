# Stack and Nested Subroutine Calls in CPU Sim

Final semester project for Computer Architecture Lab (CSL 327), Fall 2026, Bahria University, Islamabad (H-11 Campus).

- **Instructor:** Mr. Ihtisham Ullah
- **Group Members:** Shaheer Hussain (09-134242-043), Suleman Khan (09-134242-029)
- **Section:** BS-CS (5A)
- **Tool:** CPU Sim

## Overview

This project extends our 16-bit base processor (`MyBaseMachine`) into `StackMachine` by adding a 64-word hardware stack (`0x700` to `0x73F` in `MAIN` RAM) and four new instructions (`PUSH`, `POP`, `CALL`, `RET`). It supports saving accumulator values, nested subroutine calls, and hardware boundary checks that halt on overflow (`FAULT = 1` at `SP = 0x740`) or underflow (`FAULT = 2` at `SP = 0x700`).

## Repository Structure

```text
cpusim-stack-subroutines/
├── StackMachine
├── tests/
│   ├── test1_push_pop.a
│   ├── test2_nested_calls.a
│   ├── test3a_empty_pop.a
│   ├── test3b_empty_ret.a
│   ├── test3c_full_push.a
│   └── test3d_full_call.a
├── 043_029_CAProjectReportFinalSubmission.pdf
├── Stack and Nested Subroutine Calls in CPU Sim.pptx
└── README.md
```

## Added Hardware and Instructions

- **Registers:** `SP` (12-bit, initial value `1792` / `0x700`), `SB` (16-bit stack buffer), `FAULT` (2-bit: `0` normal, `1` full, `2` empty)
- **Stack Memory:** `0x700` to `0x73F` (`1792` to `1855`, 64 words out of 4,096)

| Instruction | Format | Opcode | Description |
| :--- | :--- | :--- | :--- |
| `CALL addr` | `OP ADDR` | `0xD` | Check space, push `PC` to `MAIN[SP]`, `SP <- SP + 1`, `PC <- AR` |
| `PUSH` | `REGISTER` | `0xE003` | Check space, push `AC` to `MAIN[SP]`, `SP <- SP + 1` |
| `POP` | `REGISTER` | `0xE004` | Check not empty, `SP <- SP - 1`, load `MAIN[SP]` into `AC` |
| `RET` | `REGISTER` | `0xE005` | Check not empty, `SP <- SP - 1`, load `MAIN[SP][4..15]` into `PC` |

## How to Run in CPU Sim

1. Open CPU Sim and load `StackMachine` via **File -> Open machine...**.
2. Open any test file from `tests/` via **File -> Open text...**.
3. Reset registers and RAM first, then run **Execute -> Assemble & Load** (or **Clear, assemble, load & run**).
4. Set the Registers display base to **Unsigned Dec** when checking `FAULT` codes (`0`, `1`, `2`) and `SP` (`1792` to `1856`).

## Test Programs

| File | Input | Expected Result |
| :--- | :--- | :--- |
| `test1_push_pop.a` | `7`, `9` | Output `7`, `AC = 7`, `SP = 1792`, `FAULT = 0` |
| `test2_nested_calls.a` | `5` | Output `6`, `SP = 1792`, `MAIN[1792] = 0001`, `MAIN[1793] = 0005` |
| `test3a_empty_pop.a` | None | Halts immediately, `SP = 1792`, `FAULT = 2` |
| `test3b_empty_ret.a` | None | Halts immediately, `SP = 1792`, `FAULT = 2` |
| `test3c_full_push.a` | `7` | Fills 64 slots, halts on 65th with `SP = 1856`, `FAULT = 1`, `MAIN[1856] = 0000` |
| `test3d_full_call.a` | None | Calls 64 times, halts on 65th with `SP = 1856`, `FAULT = 1`, `MAIN[1856] = 0000` |
