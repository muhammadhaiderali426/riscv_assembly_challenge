# RISC-V Assembly Assignment

Three assembly programs for the RARS simulator, plus written notes.

## Files

| File | Description |
|---|---|
| `part1_array_ops.s` | Array sum, min, max and negative count |
| `part2_recursion.s` | Tower of Hanoi (recursive) |
| `part3_encoding.s` | Extracts opcode, rd, funct3 and rs1 from 6 instructions |
| `ENCODING_WORKSHEET.md` | Hand encoding of R, I, S, B, U and J instructions |
| `PRIVILEGED_SUMMARY.md` | Privilege levels, CSRs and traps |
| `EXTENSION_SUMMARY.md` | C (compressed) extension |

## How to Run

Start RARS (`java -jar rars1_6.jar`), open a `.s` file, assemble (F3) and run (F5).

## Results

**Part 1:** Array `12, -5, 33, 7, -18, 0, 25, -2, 41, -9, 16, 3` gives Sum = 103, Min = -18, Max = 41, Negative count = 4.

**Part 2:** Takes the number of disks and prints each move. Tested with 1, 2 and 3 disks (1, 3 and 7 moves).

**Part 3:**

| Instruction | Format | Hex |
|---|---|---|
| `add x5, x6, x7` | R | `0x007302B3` |
| `addi x10, x11, -5` | I | `0xFFB58513` |
| `sw x12, 8(x13)` | S | `0x00C6A423` |
| `bne x14, x15, -8` | B | `0xFEF71CE3` |
| `lui x16, 0x12345` | U | `0x12345837` |
| `jal x1, 2468` | J | `0x1A5000EF` |

*In some formats, the rd, funct3 or rs1 positions hold immediate bits, so those values may look unusual.*

## Calling Convention

Arguments go in `a0`–`a3` and return values in `a0`. Functions save `ra` before calling other functions, and save and restore any `s` registers they use.

## What I Learned

- Why recursion needs `ra` saved on the stack
- How the instruction formats are laid out, including the scrambled B and J immediates
- How to debug using RARS register and memory panels
