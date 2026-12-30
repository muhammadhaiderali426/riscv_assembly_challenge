# RISC-V "C" Extension (Compressed Instructions)

## What it adds

The C extension adds 16-bit versions of the most common instructions, so programs take less memory. Normal RISC-V instructions are 32 bits, and C instructions can be mixed freely with them in the same program. Code size usually goes down by about 25-30%.

Every compressed instruction is just a shorter way to write a normal 32-bit one, so it doesn't add any new registers or behaviour. To fit in 16 bits, many of them can only use 8 registers (x8-x15) or have smaller immediates, and often the destination is the same as a source register. Instructions can now start at any 2-byte boundary instead of 4.

## Key instructions

| Compressed | Same as | Meaning |
|---|---|---|
| `c.addi rd, imm` | `addi rd, rd, imm` | add a small immediate |
| `c.li rd, imm` | `addi rd, x0, imm` | load a small constant |
| `c.mv rd, rs` | `add rd, x0, rs` | copy a register |
| `c.add rd, rs` | `add rd, rd, rs` | add two registers |
| `c.lw` / `c.sw` | `lw` / `sw` | load / store word |
| `c.lwsp` / `c.swsp` | `lw` / `sw` using sp | stack loads and stores |
| `c.j offset` | `jal x0, offset` | jump |
| `c.beqz` / `c.bnez` | `beq` / `bne` with x0 | branch if zero / not zero |
| `c.jr` / `c.jalr` | `jr` / `jalr` | register jump / call |

## Practical applications

- **Embedded systems and microcontrollers:** flash memory is small and costs money, so a smaller program saves cost.
- **Better cache use:** more instructions fit in the instruction cache, so there are fewer misses, which can make it faster.
- **Linux and general computers:** the usual RISC-V chip for Linux is RV64GC, where the "C" is the compressed extension, so most real software is built with it.

A chip that supports it is named like RV32IMAC (the "C" is in the name). The assembler or compiler can pick the compressed forms automatically, so programmers usually don't have to write them by hand.
