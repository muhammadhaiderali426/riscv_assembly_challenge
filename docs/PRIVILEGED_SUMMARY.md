# RISC-V Privileged Architecture Summary

(Based on Privileged Spec Chapter 3, sections 3.1-3.4: machine-level CSRs, machine-mode instructions, reset, NMIs)

## Privilege levels

RISC-V has different privilege levels so that low-privilege code (like a user program) can't mess with the system. The current level is stored in 2 bits.

| Level | Encoding | Name | Used for |
|---|---|---|---|
| 3 | 11 | Machine (M) | Highest level, firmware / bare metal. **Only mandatory level** |
| 1 | 01 | Supervisor (S) | Operating system kernel |
| 0 | 00 | User (U) | Normal applications |

A simple embedded chip can have only M-mode. Others have M+U, or M+S+U to run an OS like Linux. M-mode can access everything, including all CSRs.

## Key CSRs (M-mode)

CSRs are special registers read and written with `csrrw`, `csrrs`, `csrrc`.

- **mstatus**: global status. Has MIE (interrupt enable), MPIE (previous MIE) and MPP (previous privilege level).
- **mtvec**: address of the trap handler (base address + mode bits, direct or vectored).
- **mepc**: PC of the instruction that trapped (where to come back to).
- **mcause**: why the trap happened. Top bit = 1 for interrupt, 0 for exception, rest is the code (e.g. 2 = illegal instruction, 8 = ecall from U-mode, 11 = ecall from M-mode, 7 = timer interrupt).
- **mtval**: extra info, like the bad address or the bad instruction.
- **mie / mip**: which interrupts are enabled / pending.
- **mscratch**: scratch register for the handler (useful to get a free register or stack pointer).
- **misa, mhartid**: what ISA is supported, and which hart (core) this is.
- **medeleg / mideleg**: pass some traps down to S-mode instead of M-mode.

Machine-mode instructions: `ecall`, `ebreak`, `mret`, `wfi`.

## Trap handling flow

1. A trap happens (exception like illegal instruction or `ecall`, or an interrupt).
2. Hardware automatically does this:
   - mepc = PC of the trapping instruction
   - mcause = cause code, mtval = extra info
   - MPIE = MIE, then MIE = 0 (interrupts are turned off)
   - MPP = old privilege level, and the CPU switches to M-mode
   - PC = mtvec (in vectored mode, interrupts go to base + 4 * cause)
3. Software handler: save registers (swap with mscratch to get a stack), read mcause, handle it. For `ecall` it must do `mepc += 4`, otherwise it traps on the same instruction forever.
4. `mret` goes back: PC = mepc, MIE = MPIE, privilege level = MPP.

## Reset and NMI

On reset the hart goes to M-mode, the PC is set to an implementation-defined reset address, and interrupts are disabled (MIE = 0). A non-maskable interrupt (NMI) is for serious events (like a hardware error), and it can't be disabled by clearing MIE. It jumps to an implementation-defined NMI handler address.
