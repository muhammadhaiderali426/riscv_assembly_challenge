# RISC-V Instruction Encoding Worksheet

Six instructions, one of each format (R, I, S, B, U, J), encoded by hand.
Each result was also checked by assembling the same instruction in RARS.

## 1. Reference: formats and bit positions

| Format | 31 ........ 25 | 24 .. 20 | 19 .. 15 | 14 .. 12 | 11 ........ 7 | 6 .. 0 |
|---|---|---|---|---|---|---|
| **R** | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| **I** | imm[11:0] (bits 31:20) | | rs1 | funct3 | rd | opcode |
| **S** | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |
| **B** | imm[12] imm[10:5] | rs2 | rs1 | funct3 | imm[4:1] imm[11] | opcode |
| **U** | imm[31:12] (bits 31:12) | | | | rd | opcode |
| **J** | imm[20] imm[10:1] imm[11] imm[19:12] (bits 31:12) | | | | rd | opcode |

Opcodes used: `0110011` (R-type ALU, 0x33), `0010011` (I-type ALU, 0x13),
`0100011` (store, 0x23), `1100011` (branch, 0x63), `0110111` (LUI, 0x37),
`1101111` (JAL, 0x6F).

Register numbers: x5 = 00101, x6 = 00110, x7 = 00111, x10 = 01010, x11 = 01011,
x12 = 01100, x13 = 01101, x14 = 01110, x15 = 01111, x16 = 10000, x1 = 00001.

---

## 2. R-type: `add x5, x6, x7`

Meaning: x5 = x6 + x7

| Field | Value | Binary |
|---|---|---|
| funct7 | 0 (add) | `0000000` |
| rs2 | x7 | `00111` |
| rs1 | x6 | `00110` |
| funct3 | 0 (add) | `000` |
| rd | x5 | `00101` |
| opcode | 0x33 | `0110011` |

Concatenated:
`0000000 00111 00110 000 00101 0110011`

Regrouped in nibbles:
`0000 0000 0111 0011 0000 0010 1011 0011`

Hex: **`0x007302B3`**

---

## 3. I-type: `addi x10, x11, -5`

Meaning: x10 = x11 + (-5)

Immediate -5 in 12-bit two's complement:
- 5 = `000000000101`
- invert = `111111111010`
- add 1 = `111111111011` (0xFFB)

| Field | Value | Binary |
|---|---|---|
| imm[11:0] | -5 | `111111111011` |
| rs1 | x11 | `01011` |
| funct3 | 0 (addi) | `000` |
| rd | x10 | `01010` |
| opcode | 0x13 | `0010011` |

Concatenated:
`111111111011 01011 000 01010 0010011`

Regrouped:
`1111 1111 1011 0101 1000 0101 0001 0011`

Hex: **`0xFFB58513`**

---

## 4. S-type: `sw x12, 8(x13)`

Meaning: store the word in x12 at address x13 + 8

The immediate 8 = `000000001000` is split: imm[11:5] = `0000000`, imm[4:0] = `01000`.
Here rs2 is the register being stored (x12) and rs1 is the base address register (x13).

| Field | Value | Binary |
|---|---|---|
| imm[11:5] | 0 | `0000000` |
| rs2 | x12 | `01100` |
| rs1 | x13 | `01101` |
| funct3 | 2 (sw) | `010` |
| imm[4:0] | 8 | `01000` |
| opcode | 0x23 | `0100011` |

Concatenated:
`0000000 01100 01101 010 01000 0100011`

Regrouped:
`0000 0000 1100 0110 1010 0100 0010 0011`

Hex: **`0x00C6A423`**

---

## 5. B-type: `bne x14, x15, -8`

Meaning: if x14 != x15, jump to PC - 8 (a loop-back branch).

The branch offset is relative to the branch instruction itself. Bit 0 is always 0 and
is not stored. In 13-bit two's complement:
- 8 = `0000000001000`
- invert = `1111111110111`
- add 1 = `1111111111000`

So imm[12] = 1, imm[11] = 1, imm[10:5] = `111111`, imm[4:1] = `1100`.

| Field | Position in word | Value | Binary |
|---|---|---|---|
| imm[12] | bit 31 | 1 | `1` |
| imm[10:5] | bits 30:25 | 63 | `111111` |
| rs2 | bits 24:20 | x15 | `01111` |
| rs1 | bits 19:15 | x14 | `01110` |
| funct3 | bits 14:12 | 1 (bne) | `001` |
| imm[4:1] | bits 11:8 | 12 | `1100` |
| imm[11] | bit 7 | 1 | `1` |
| opcode | bits 6:0 | 0x63 | `1100011` |

Concatenated:
`1 111111 01111 01110 001 1100 1 1100011`

Regrouped:
`1111 1110 1111 0111 0001 1100 1110 0011`

Hex: **`0xFEF71CE3`**

Decode check: offset = {inst[31], inst[7], inst[30:25], inst[11:8], 0}
= `1 1 111111 1100 0` = `1111111111000` = -8. ✓

---

## 6. U-type: `lui x16, 0x12345`

Meaning: x16 = 0x12345 << 12 = 0x12345000 (lower 12 bits cleared)

| Field | Value | Binary |
|---|---|---|
| imm[31:12] | 0x12345 | `0001 0010 0011 0100 0101` |
| rd | x16 | `10000` |
| opcode | 0x37 | `0110111` |

Concatenated:
`00010010001101000101 10000 0110111`

Lower 12 bits: `10000 0110111` = `1000 0011 0111` = 0x837

Hex: **`0x12345837`**

---

## 7. J-type: `jal x1, 2468`

Meaning: x1 = PC + 4 (return address); PC = PC + 2468

2468 in binary (21-bit offset field, bit 0 is always 0 and not stored):
`0 00000000 1 0011010010 0` where the groups are
imm[20] = 0, imm[19:12] = `00000000`, imm[11] = 1, imm[10:1] = `0011010010`, imm[0] = 0.

(2468 = 2048 + 256 + 128 + 32 + 4, so bits 11, 8, 7, 5 and 2 are set.)

The jump immediate is scrambled in the word as imm[20 | 10:1 | 11 | 19:12]:

| Field | Position in word | Value | Binary |
|---|---|---|---|
| imm[20] | bit 31 | 0 | `0` |
| imm[10:1] | bits 30:21 | 210 | `0011010010` |
| imm[11] | bit 20 | 1 | `1` |
| imm[19:12] | bits 19:12 | 0 | `00000000` |
| rd | bits 11:7 | x1 | `00001` |
| opcode | bits 6:0 | 0x6F | `1101111` |

Concatenated:
`0 0011010010 1 00000000 00001 1101111`

Regrouped:
`0001 1010 0101 0000 0000 0000 1110 1111`

Hex: **`0x1A5000EF`**

---

## 8. Summary

| # | Instruction | Format | Hex |
|---|---|---|---|
| 1 | `add x5, x6, x7` | R | `0x007302B3` |
| 2 | `addi x10, x11, -5` | I | `0xFFB58513` |
| 3 | `sw x12, 8(x13)` | S | `0x00C6A423` |
| 4 | `bne x14, x15, -8` | B | `0xFEF71CE3` |
| 5 | `lui x16, 0x12345` | U | `0x12345837` |
| 6 | `jal x1, 2468` | J | `0x1A5000EF` |

## 9. What `part3_encoding.s` prints, and why

The program applies the same four shift-and-mask operations to every word:

- opcode = `word & 0x7F`
- rd = `(word >> 7) & 0x1F`
- rs1 = `(word >> 15) & 0x1F`
- funct3 = `(word >> 12) & 0x7`

| # | Instruction | opcode | rd | rs1 | funct3 |
|---|---|---|---|---|---|
| 1 | add | 51 | 5 | 6 | 0 |
| 2 | addi | 19 | 10 | 11 | 0 |
| 3 | sw | 35 | 8 | 13 | 2 |
| 4 | bne | 99 | 25 | 14 | 1 |
| 5 | lui | 55 | 16 | 8 | 5 |
| 6 | jal | 111 | 1 | 0 | 0 |

The opcode column is always meaningful (51 = 0x33, 19 = 0x13, 35 = 0x23, 99 = 0x63,
55 = 0x37, 111 = 0x6F). The other columns are only real register or function fields
when the format actually has them:

- **sw (S-type)** has no rd. Bits 11:7 hold imm[4:0], so the printed 8 is the low part of the offset.
- **bne (B-type)** has no rd. Bits 11:7 hold imm[4:1] and imm[11] = `11001` = 25.
- **lui (U-type)** has no rs1 or funct3. Bits 19:12 are the low byte of the upper immediate (0x45), so the printed rs1 = 8 and funct3 = 5 are parts of 0x12345.
- **jal (J-type)** has no rs1 or funct3. Bits 19:12 are imm[19:12], which are 0 here.
