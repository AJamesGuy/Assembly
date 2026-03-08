# 24: Quick Reference and Cheat Sheet

Fast lookup for common instructions, syntax, and patterns.

## Instruction Quick Reference

### Data Movement
```nasm
MOV dst, src            ; Copy data
MOVZX dst, src          ; Move with zero extend
MOVSX dst, src          ; Move with sign extend
LEA dst, [addr]         ; Load effective address
XCHG dst, src           ; Exchange
BSWAP dst               ; Byte swap
```

### Arithmetic
```nasm
ADD/SUB/MUL/DIV         ; Basic math
INC/DEC                 ; +1 / -1
NEG                     ; Negate
IMUL dst, src [, imm]   ; Signed multiply
IDIV src                ; Signed divide
```

### Logical
```nasm
AND/OR/XOR/NOT          ; Bitwise operations
SHL/SHR/SAR             ; Shift left/right/arithmetic
ROL/ROR                 ; Rotate left/right
POPCNT                  ; Count set bits
BSF/BSR                 ; Bit scan
```

### Comparing & Jumps
```nasm
CMP dst, src            ; Compare
TEST dst, src           ; Test (AND without storing)
JE/JNE/JZ/JNZ           ; Equal/Not equal
JL/JLE/JG/JGE           ; Less/Less-or-equal/Greater/Greater-or-equal (signed)
JB/JBE/JA/JAE           ; Below/Below-or-equal/Above/Above-or-equal (unsigned)
JMP label               ; Unconditional jump
LOOP/LOOPE/LOOPNE       ; Loop variants
```

### Functions & Stack
```nasm
CALL target             ; Call function
RET                     ; Return
PUSH/POP                ; Stack operations
LEAVE                   ; Clean up frame
SYSCALL                 ; System call
```

## Register Quick Reference

### General Purpose (System V AMD64)
```
RDI = 1st argument      RAX = Return value
RSI = 2nd argument      RDX = Return (extended)
RDX = 3rd argument      
RCX = 4th argument      RBX = Callee-saved
R8  = 5th argument      R12-15 = Callee-saved
R9  = 6th argument      RBP = Frame pointer
```

### Flags
```
CF = Carry flag (unsigned overflow)
ZF = Zero flag (result is zero)
SF = Sign flag (result is negative)
OF = Overflow flag (signed overflow)
```

## Size Syntax (NASM)
```
BYTE    = 8-bit   (1 byte)
WORD    = 16-bit  (2 bytes)
DWORD   = 32-bit  (4 bytes)
QWORD   = 64-bit  (8 bytes)
```

## Addressing Mode Guide

```nasm
[RAX]                       ; Direct register
[RAX + 8]                   ; Register + offset
[RAX + RBX]                 ; Register + register (same as +1 scale)
[RAX + RBX*2]               ; Register + indexed (scale 2, 4, or 8 only)
[RAX + RBX*8 + 16]          ; Everything combined
[rel label]                 ; RIP-relative (position-independent)
```

## Common Patterns

### Initialize Register to Zero
```nasm
XOR RAX, RAX            ; 2 bytes, clears flags
MOV RAX, 0              ; 7 bytes
```

### Loop N Times
```nasm
MOV RCX, count
loop_label:
    ; body
    LOOP loop_label     ; Decrements RCX and jumps if non-zero
```

### Compare and Branch
```nasm
CMP RAX, RBX
JE equal
    ; not equal code
    JMP done
equal:
    ; equal code
done:
```

### Function with Locals
```nasm
function:
    PUSH RBP
    MOV RBP, RSP
    SUB RSP, 32         ; 32 bytes for locals
    
    ; Local at [RBP-8], [RBP-16], etc.
    
    LEAVE
    RET
```

### Array Access
```nasm
; Array[index] where elements are 8 bytes
MOV RAX, [base + index*8]
MOV [base + index*8], RAX
```

### Conditional Move (avoid branch)
```nasm
CMP RAX, RBX
CMOVL RAX, RBX          ; RAX = RBX if less
```

### Count Bits Set
```nasm
POPCNT RAX, value       ; RAX = number of 1 bits
```

### Check if Power of 2
```nasm
DEC RAX
TEST original, RAX      ; If result = 0, original was power of 2
```

## Compilation Checklist

### NASM Assembly Syntax
```nasm
; Comments
section .data           ; Initialized data
    var: dq 100         ; 8-byte constant

section .bss            ; Uninitialized data
    buffer: resb 1024   ; 1024 bytes reserved

section .text           ; Code
global main             ; Exported symbol
main:
    ; Instructions
    RET
```

### Compile Command
```bash
# 64-bit ELF (Linux)
nasm -felf64 prog.asm -o prog.o

# Link with C
gcc prog.o test.c -o prog

# Or link alone
ld prog.o -o prog
```

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `undefined reference to main` | No entry point | Add `global main` |
| `memory-to-memory not allowed` | MOV [A], [B] | Use register: MOV tmp, [B]; MOV [A], tmp |
| `size mismatch` | MOV RAX, BYTE ... | Use MOVZX/MOVSX or same size |
| `operand size mismatch` | MOV RAX, EBX | Make same size: MOV RAX, RBX |
| `divide by zero` | DIV RCX (RCX=0) | Check: TEST RCX; JZ error |
| `wrong register saved` | Used RAX inside func | RAX is caller-saved, ok to modify |

## System Call Numbers (Linux x86-64)

```
0   read        3   close       60  exit
1   write       2   open        231 exit_group
```

See: `/usr/include/asm-x86_64/unistd.h` for complete list

## Optimization Tips

1. **Use shifts instead of mul/div for powers of 2**
   ```nasm
   IMUL RAX, 8     ; 3 cycles
   SHL RAX, 3      ; 1 cycle
   ```

2. **Minimize register pressure** - Only use what you need

3. **Avoid memory access in tight loops** - Load before loop

4. **Use SIMD for bulk operations** - 2-8x speedup possible

5. **Branch prediction** - Keep branches predictable

## Calling Convention Reminder

### System V (Unix/Linux)
```
Arguments: RDI, RSI, RDX, RCX, R8, R9, then stack
Return:    RAX (+ RDX for 128-bit)
Preserved: RBX, RBP, R12-15, RSP
```

### Microsoft x64 (Windows)
```
Arguments: RCX, RDX, R8, R9, then stack
Return:    RAX (+ RDX for 128-bit)
Preserved: RBX, RBP, RDI, RSI, R12-15, RSP
```

## Useful Command-Line Tools

```bash
# Disassemble object file
objdump -d prog.o

# Show symbols
nm prog.o
objdump -t prog.o

# Trace system calls
strace ./prog

# Debug with GDB
gdb ./prog
(gdb) break main
(gdb) run
(gdb) stepi                 # Step one instruction
(gdb) register read         # Show all registers
(gdb) x/20x $rsp            # Examine 20 hex values at RSP

# Profile code
perf record ./prog
perf report

# Check for memory bugs
valgrind ./prog
```

## Number Conversions Quick Ref

```
Binary                  Hex         Decimal
0b0000                  0x0         0
0b0001                  0x1         1
0b1010                  0xA         10
0b1111                  0xF         15
0b10000                 0x10        16
0b11111111              0xFF        255
0b100000000             0x100       256
```

## ASCII Values Quick Ref

```
'0' = 0x30 (48)
'9' = 0x39 (57)
'A' = 0x41 (65)
'Z' = 0x5A (90)
'a' = 0x61 (97)
'z' = 0x7A (122)
Space = 0x20 (32)
Newline = 0x0A (10)
Null = 0x00 (0)
```

## Assembly to C Mapping

```c
// C
int add(int a, int b) {
    return a + b;
}

; Assembly
add:
    MOV EAX, EDI        ; EAX = a
    ADD EAX, ESI        ; EAX += b
    RET
```

```c
// C
for (int i = 0; i < 10; i++) { ... }

; Assembly
MOV RCX, 0              ; i = 0
loop_start:
    ; body
    INC RCX
    CMP RCX, 10
    JL loop_start
```

## When to Use Each Instruction

| Goal | Instruction |
|------|---|
| Clear register | XOR RAX, RAX |
| Load constant | MOV RAX, 100 |
| Load from memory | MOV RAX, [address] |
| Store to memory | MOV [address], RAX |
| Load address | LEA RAX, [address] |
| Add two numbers | ADD RAX, RBX |
| Multiply | IMUL RAX, RBX |
| Check if zero | TEST RAX, RAX |
| Loop | LOOP label or LOOPE/LOOPNE |
| Call function | CALL function |
| Return | RET |

## Remember

- **Registers are fast** - Use them!
- **Memory is slow** - Minimize access
- **Branches are risky** - Branch prediction penalties
- **Alignment matters** - Watch cache lines (64 bytes)
- **Save callee-save regs** - Or caller gets angry
- **Test your code** - Edge cases matter
- **Comment liberally** - Future you will thank you

Good luck! 🚀
