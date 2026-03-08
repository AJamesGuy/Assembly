# 08: Instruction Set Basics

## What is an Instruction?

An **instruction** is a single operation the CPU executes. Each line of assembly code is typically one instruction.

```
Mnemonic: MOV
Operands: RAX, RBX
Full instruction: MOV RAX, RBX
Meaning: Move (copy) RBX into RAX
```

## Instruction Format

```nasm
[LABEL:] MNEMONIC [OPERAND1] [, OPERAND2] [, OPERAND3] [; COMMENT]
```

**Example:**
```nasm
loop_start:  MOV RAX, 100      ; Load 100 into RAX
            ADD RAX, RBX       ; Add RBX to RAX
            JNZ loop_start     ; Jump if not zero
```

## Operand Rules

### Number of Operands
```
0 operands:  NOP
1 operand:   PUSH RAX, JMP LABEL
2 operands:  MOV RAX, RBX, ADD RAX, 5
3 operands:  LEA RAX, [RBX + RCX*4 + 8]  (rare)
```

### Operand Direction
Most assembly uses **source-destination** order (Intel syntax):

```nasm
MOV RAX, RBX        ; Move RBX -> RAX (RBX is source, RAX is destination)
ADD RAX, RBX        ; RAX = RAX + RBX
SUB RAX, RBX        ; RAX = RAX - RBX
```

**Note:** GAS (AT&T) syntax reverses this: `movq %rbx, %rax`

### Operand Constraints

Different instructions have different rules:

```nasm
MOV RAX, RBX        ; ✓ register to register
MOV RAX, 100        ; ✓ immediate to register
MOV RAX, [RBX]      ; ✓ memory to register
MOV [RBX], RAX      ; ✓ register to memory

MOV [RAX], [RBX]    ; ✗ memory to memory (not allowed!)
```

**Memory-to-memory rule:** You need a register in between

```nasm
MOV RAX, [RBX]      ; Load from memory into register
MOV [RCX], RAX      ; Store register to memory
```

## Operand Sizes Must Match!

```nasm
MOV RAX, RBX        ; ✓ Both 64-bit
MOV EAX, EBX        ; ✓ Both 32-bit
MOV AX, BX          ; ✓ Both 16-bit

MOV RAX, BX         ; ✗ RAX is 64-bit, BX is 16-bit (MASM complains)
```

**Size indicators in NASM:**
```nasm
MOV BYTE [RAX], 100     ; Store 1 byte
MOV WORD [RAX], 100     ; Store 2 bytes
MOV DWORD [RAX], 100    ; Store 4 bytes
MOV QWORD [RAX], 100    ; Store 8 bytes
```

## Instruction Categories

### 1. Data Movement
Moving data between registers and memory:
```nasm
MOV, LEA, PUSH, POP, ...
```

### 2. Arithmetic
Mathematical operations:
```nasm
ADD, SUB, MUL, DIV, INC, DEC, ...
```

### 3. Logical
Bit operations:
```nasm
AND, OR, XOR, NOT, SHL, SHR, ...
```

### 4. Comparison and Jumps
Testing and conditional branches:
```nasm
CMP, JE, JNE, JZ, JNZ, JMP, ...
```

### 5. Control Flow
Function calls and returns:
```nasm
CALL, RET, LEAVE, ...
```

### 6. Special
Privileged or special operations:
```nasm
NOP, HLT, SYSCALL, ...
```

## Flags Register (RFLAGS)

Many instructions **set flags** that affect later instructions:

```
Bit  Name   Set When
 0   CF     Unsigned overflow/underflow (Carry)
 6   ZF     Result is zero
 7   SF     Result is negative (Sign)
 11  OF     Signed overflow/underflow
```

**Example:**
```nasm
ADD RAX, RBX        ; Performs RAX = RAX + RBX
                    ; Sets ZF if result is 0
                    ; Sets CF if overflow
                    ; Sets SF if result is negative
JZ skip             ; Jump if ZF=1 (i.e., if result was zero)
skip:
```

## Instruction Encoding (Binary)

Each instruction converts to machine code:

```
Mnemonic:     MOV RAX, 100
Binary:       48 B8 64 00 00 00 00 00 00 00
Decoded:      48     = REX (64-bit)
              B8     = MOV Opcode
              64...  = Immediate 100 (little-endian)
```

**Why care?** 
- For debugging (objdump shows both)
- Understanding size of code
- Performance (shorter = faster)

## Instruction Size

Different instructions have different sizes:

```nasm
NOP             ; 1 byte
MOV RAX, 100    ; 10 bytes (48 B8 + 8-byte immediate)
MOV RAX, [RBX]  ; 3 bytes (48 8B 03)
JMP LABEL       ; 5 bytes (relative jump)
SYSCALL         ; 2 bytes (0F 05)
```

**Shorter is better:** Less memory, better cache usage

## Typical Instruction Groups

### Load/Store
```nasm
MOV dst, src        ; Load or store data
MOVZX dst, src      ; Load with zero extend
MOVSX dst, src      ; Load with sign extend
LEA dst, [addr]     ; Load effective address
```

### Arithmetic
```nasm
ADD dst, src        ; Addition
SUB dst, src        ; Subtraction
MUL src             ; Multiply (unsigned)
IMUL src or IMUL dst, src
DIV src             ; Divide (unsigned)
IDIV src            ; Divide (signed)
INC dst             ; Increment
DEC dst             ; Decrement
NEG dst             ; Negate
```

### Logical
```nasm
AND dst, src        ; Bitwise AND
OR dst, src         ; Bitwise OR
XOR dst, src        ; Bitwise XOR
NOT dst             ; Bitwise NOT
SHL dst, count      ; Shift left
SHR dst, count      ; Shift right (unsigned)
SAR dst, count      ; Shift right (signed)
```

### Comparison
```nasm
CMP dst, src        ; Compare (sets flags)
TEST dst, src       ; Bitwise AND that sets flags
```

### Jumps
```nasm
JMP target          ; Unconditional jump
JE target           ; Jump if equal
JNE target          ; Jump if not equal
JZ target           ; Jump if zero
JNZ target          ; Jump if not zero
JL target           ; Jump if less (signed)
JLE target          ; Jump if less or equal (signed)
JG target           ; Jump if greater (signed)
JGE target          ; Jump if greater or equal (signed)
```

### Functions
```nasm
CALL target         ; Call function (push return addr)
RET                 ; Return (pop return addr and jump)
LEAVE               ; Clean up stack frame
```

## Operand Encoding

Different ways to specify the same operation:

```nasm
; These do the same thing:
MOV RAX, 1000           ; Immediate
MOV RAX, [rel data]     ; Memory
MOV RAX, RBX            ; Register
```

Each uses different operation code (opcode) in machine code.

## Next Steps

→ Continue to [Arithmetic Instructions](09_Arithmetic_Instructions.md) to learn actual operations.
