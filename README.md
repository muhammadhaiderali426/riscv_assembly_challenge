# RISC-V Assembly Assignment

My assignment for the RISC-V ISA lab module. It has 3 assembly programs and some written files. All the programs are written for the RARS simulator.

**Name:** (your name here)
**Roll no:** (your roll no here)

## Files

| File | What it is |
|---|---|
| `part1_array_ops.s` | Array functions: sum, min, max, count negatives |
| `part2_recursion.s` | Tower of Hanoi using recursion |
| `part3_encoding.s` | Pulls out opcode, rd, rs1, funct3 from 6 encoded instructions |
| `ENCODING_WORKSHEET.md` | Hand encoding of 6 instructions (R, I, S, B, U, J) with all the working |
| `PRIVILEGED_SUMMARY.md` | Summary of the privileged architecture (privilege levels, CSRs, traps) |
| `EXTENSION_SUMMARY.md` | Summary of the C (compressed) extension |

## How to run

1. Start RARS with `java -jar rars1_6.jar`
2. Open the `.s` file (File > Open)
3. Assemble (F3), then Run (F5)

Notes for RARS:
- ecall number goes in `a7`, argument in `a0`
- strings use `.asciz`

## Part 1: Array operations

The array has 12 numbers (some negative): `12, -5, 33, 7, -18, 0, 25, -2, 41, -9, 16, 3`

Each function takes `a0` = array address and `a1` = size, and gives the answer back in `a0`.

Output:
```
Sum: 103
Min: -18
Max: 41
Negative count: 4
```

## Part 2: Recursion (Tower of Hanoi)

It asks for the number of disks and prints every move, e.g. for 2 disks:
```
Move disk 1 from A to B
Move disk 2 from A to C
Move disk 1 from B to C
```
I tested it with 1, 2 and 3 disks (1, 3 and 7 moves). The function calls itself for n-1 disks, moves the biggest disk, then calls itself again.

## Part 3: Instruction encoding

I encoded these by hand (working is in `ENCODING_WORKSHEET.md`):

| Instruction | Format | Hex |
|---|---|---|
| `add x5, x6, x7` | R | `0x007302B3` |
| `addi x10, x11, -5` | I | `0xFFB58513` |
| `sw x12, 8(x13)` | S | `0x00C6A423` |
| `bne x14, x15, -8` | B | `0xFEF71CE3` |
| `lui x16, 0x12345` | U | `0x12345837` |
| `jal x1, 2468` | J | `0x1A5000EF` |

The program then uses shifts and masks (`srli` and `andi`) to get the fields out of each word and prints them.

Note: for S, B, U and J types the "rd / rs1 / funct3" bits are really part of the immediate, so those numbers look weird. That's expected, it's explained in the worksheet.

## Calling convention

All functions follow the RISC-V calling convention:
- arguments in `a0`-`a3`, return value in `a0`
- if a function calls another function it saves `ra` on the stack
- if it uses an `s` register, it saves it at the start and restores it before `ret`

## What I learned

- Why the stack and `ra` need saving in recursive functions
- How the different instruction formats are laid out in the 32 bits (the B and J immediates are scrambled!)
- How to read the register and memory panels in RARS to debug a program
