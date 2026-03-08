# 03: CPU Registers

Registers are **ultra-fast memory locations inside the CPU**. They're where all computations happen.

## Register Sizes (x86-64)

```
64-bit (8 bytes)   - Modern standard
32-bit (4 bytes)   - Legacy, still used
16-bit (2 bytes)   - Old systems
8-bit  (1 byte)    - Byte access
```

## General Purpose Registers (x86-64)

These 16 registers are your main storage. Each supports multiple access sizes:

### RAX / EAX / AX / AL (Accumulator)
```
64-bit: RAX   ┌─────────────────────────┐
32-bit: EAX   └──────────────┐          │
16-bit: AX    └──┐           │          │
8-bit:  AL/AH   │   AH   │   EAX       │
               AL │           └─────────┘
                  └─────────────────────┘

Overlapping: Accessing AL or EAX affects RAX!
```

**Purpose**: Accumulator - return values, arithmetic operations

### RBX / EBX / BX / BL (Base)
**Purpose**: General purpose, array indexing

### RCX / ECX / CX / CL (Counter)
**Purpose**: Loop counter, shift count, string operations

### RDX / EDX / DX / DL (Data)
**Purpose**: I/O operations, multiply/divide results

### RSI / ESI / SI / SIL (Source Index)
**Purpose**: String source, array indexing, **function argument**

### RDI / EDI / DI / DIL (Destination Index)
**Purpose**: String destination, **function argument**

### RBP / EBP / BP / BPL (Base Pointer)
**Purpose**: Stack frame base, local variable access

### RSP / ESP / SP / SPL (Stack Pointer)
**Purpose**: Points to top of stack (where data is pushed/popped)

⚠️ **DANGER**: Never modify RSP directly unless you know what you're doing!

## Additional Registers (x86-64)

### R8-R15
New 64-bit registers added in x86-64:
```
R8  / R8D  / R8W  / R8B   (General purpose)
R9  / R9D  / R9W  / R9B   (General purpose)
R10 / R10D / R10W / R10B  (General purpose)
R11 / R11D / R11W / R11B  (Function arg / temp)
R12 / R12D / R12W / R12B  (General purpose)
R13 / R13D / R13W / R13B  (General purpose)
R14 / R14D / R14W / R14B  (General purpose)
R15 / R15D / R15W / R15B  (General purpose)
```

**Naming convention**:
- `R8` = 64-bit
- `R8D` = 32-bit (D for **D**word)
- `R8W` = 16-bit (W for **W**ord)
- `R8B` = 8-bit (B for **B**yte)

## Special-Purpose Registers

### Flag Register (RFLAGS)
Stores status of last operation as individual bits:

```
Bit  Name  Meaning
 0   CF    Carry Flag (unsigned overflow)
 2   PF    Parity Flag (result has even # of 1 bits)
 4   AF    Auxiliary Carry Flag
 6   ZF    Zero Flag (result was zero)
 7   SF    Sign Flag (result was negative)
 8   TF    Trap Flag (debugging)
 9   IF    Interrupt Flag
10   DF    Direction Flag
11   OF    Overflow Flag (signed overflow)
```

Set by comparison and arithmetic instructions:
```
CMP RAX, RBX    ; Compare RAX with RBX
                ; Sets/clears flags based on result
JE LABEL        ; Jump if Equal (if ZF == 1)
```

### RIP (Instruction Pointer)
Points to the **next instruction to execute**.
```
Usually read-only, modified by:
- JMP/CALL/RET instructions
- Exceptions
```

### Segment Registers
```
CS  Code Segment
DS  Data Segment
SS  Stack Segment
ES  Extra Segment
FS  Extra Segment (modern: used for thread data)
GS  Extra Segment (modern: used for kernel data)
```

These are mostly legacy in 64-bit mode (flat memory model).

## Calling Convention (Function Arguments)

Different OSes pass arguments in different registers:

### System V AMD64 ABI (Linux/Unix)
```
Integer arguments:
  Arg 1: RDI
  Arg 2: RSI
  Arg 3: RDX
  Arg 4: RCX
  Arg 5: R8
  Arg 6: R9
  
Return value: RAX (+ RDX for 128-bit)
Caller-saved: RAX, RCX, RDX, RSI, RDI, R8-R11
Callee-saved: RBX, RBP, R12-R15
```

### Microsoft x64 (Windows)
```
Integer arguments:
  Arg 1: RCX
  Arg 2: RDX
  Arg 3: R8
  Arg 4: R9
  Extra: Stack
  
Return value: RAX (+ RDX for 128-bit)
Caller-saved: RAX, RCX, RDX, R8-R11
Callee-saved: RBX, RBP, RDI, RSI, R12-R15
```

## Floating Point Registers

### MMX Registers (old)
```
MM0-MM7  64-bit floating point (deprecated)
```

### XMM Registers
```
XMM0-XMM15  128-bit (SSE)
Holds: 4 x 32-bit floats or 2 x 64-bit doubles
```

### YMM Registers
```
YMM0-YMM15  256-bit (AVX)
Holds: 8 x 32-bit floats or 4 x 64-bit doubles
```

### ZMM Registers
```
ZMM0-ZMM31  512-bit (AVX-512)
Holds: 16 x 32-bit floats or 8 x 64-bit doubles
```

## Register Usage Examples

### Example 1: Simple Addition
```nasm
MOV RAX, 10      ; RAX = 10
MOV RBX, 20      ; RBX = 20
ADD RAX, RBX     ; RAX = RAX + RBX = 30
```

### Example 2: Loop
```nasm
MOV RCX, 5       ; RCX = 5 (loop counter)
LOOP_START:
    ; Do something
    DEC RCX      ; RCX--
    JNZ LOOP_START  ; Jump if not zero
```

### Example 3: Using Function Arguments
```nasm
; Function receives: arg1 in RDI, arg2 in RSI (Linux)
MOV RAX, RDI     ; Get first argument
ADD RAX, RSI     ; Add second argument
RET              ; Return (RAX contains result)
```

## Memory Addressing with Registers

Registers can point to memory:

```nasm
MOV RAX, [RBX]       ; Load from address in RBX into RAX
MOV RAX, [RBX + 4]   ; Load from RBX+4
MOV RAX, [RBX + RCX*8]  ; Indexed addressing
```

## Quick Reference Table

| Register | Size | Purpose |
|----------|------|---------|
| RAX | 64-bit | Accumulator, return value |
| RBX | 64-bit | Base register |
| RCX | 64-bit | Counter, argument |
| RDX | 64-bit | Data, argument |
| RSI | 64-bit | Source index, argument |
| RDI | 64-bit | Destination index, argument |
| RBP | 64-bit | Base pointer (stack frame) |
| RSP | 64-bit | Stack pointer (top of stack) |
| R8-R15 | 64-bit | General purpose |
| RFLAGS | 64-bit | CPU flags (ZF, CF, SF, etc.) |
| RIP | 64-bit | Instruction pointer |

## Next Steps

→ Continue to [Number Systems](04_Number_Systems.md) to understand how data is represented.
