# 12: Move Instructions

**MOV** is the most fundamental instruction—it copies data between registers and memory.

## MOV - Basic Move

```nasm
MOV dst, src
```
Copies data from src to dst. **Does not affect flags.**

**Syntax:** `MOV destination, source`

**Important:** Source and destination must be **same size**

## Memory-Register Moves

### Load from Memory
```nasm
MOV RAX, [RBX]              ; Load 8 bytes from address RBX
MOV EAX, [RBX]              ; Load 4 bytes from address RBX
MOV AX, [RBX]               ; Load 2 bytes from address RBX
MOV AL, [RBX]               ; Load 1 byte from address RBX
```

### Store to Memory
```nasm
MOV [RBX], RAX              ; Store RAX to address RBX
MOV [RBX], EAX              ; Store EAX (4 bytes) to RBX
MOV QWORD [RBX], 100        ; Store immediate 100 as 8 bytes
MOV DWORD [RBX], 100        ; Store immediate 100 as 4 bytes
MOV BYTE [RBX], 100         ; Store immediate 100 as 1 byte
```

## Immediate Moves

```nasm
MOV RAX, 1000               ; Load constant 1000
MOV RBX, 0xDEADBEEF         ; Load hex constant
MOV RCX, -5                 ; Load negative number
```

**Immediate 64-bit limitation:**
```nasm
MOV RAX, 0x123456789ABCDEF0  ; ✗ 64-bit immediate not allowed (>32 bits)
MOV RAX, 0x12345678         ; ✓ 32-bit immediate, sign-extended to 64-bit
```

**Solution for large 64-bit constants:**
```nasm
MOV RAX, 0x1000             ; Lower 32 bits
SHL RAX, 32
OR RAX, 0x2000              ; Upper 32 bits combined
```

Or better:
```nasm
section .data
big_num: dq 0x123456789ABCDEF0

section .text
MOV RAX, [rel big_num]      ; Load from memory
```

## Register-to-Register Moves

```nasm
MOV RAX, RBX                ; Copy RBX to RAX
MOV RCX, RDX                ; Copy RDX to RCX
```

**Clear a register:**
```nasm
MOV RAX, 0                  ; Load 0
XOR RAX, RAX                ; XOR with itself (faster, smaller code)
```

## Size Conversions: MOVZX and MOVSX

When loading smaller values into larger registers, you need to specify how to fill the extra bits.

### MOVZX - Move with Zero Extend

```nasm
MOVZX dst_larger, src_smaller
```
Fills upper bits with **zeros** (treats as unsigned)

```nasm
MOV AL, 0xFF                ; AL = 0xFF
MOVZX RAX, AL               ; RAX = 0x00000000000000FF (zeros filled)

MOV AX, 0xFFFF
MOVZX RAX, AX               ; RAX = 0x000000000000FFFF
```

**Syntax combinations:**
```nasm
MOVZX RAX, AL               ; 8→64 with zero extend
MOVZX RAX, AX               ; 16→64 with zero extend
MOVZX EAX, AL               ; 8→32 with zero extend
MOVZX EAX, AX               ; 16→32 with zero extend
MOVZX AX, AL                ; 8→16 with zero extend
```

### MOVSX - Move with Sign Extend

```nasm
MOVSX dst_larger, src_smaller
```
Fills upper bits with **sign bit** (treats as signed)

```nasm
MOV AL, 0xFF                ; AL = 0xFF (-1 in signed)
MOVSX RAX, AL               ; RAX = 0xFFFFFFFFFFFFFFFF (-1 in signed)

MOV AL, 0x7F                ; AL = 0x7F (127)
MOVSX RAX, AL               ; RAX = 0x000000000000007F (127)
```

**Syntax combinations:**
```nasm
MOVSX RAX, AL               ; 8→64 with sign extend
MOVSX RAX, AX               ; 16→64 with sign extend
MOVSX EAX, AL               ; 8→32 with sign extend
MOVSX EAX, AX               ; 16→32 with sign extend
MOVSX AX, AL                ; 8→16 with sign extend
```

### Difference Example

Suppose AL contains 0x80 (128 unsigned, -128 signed):

```nasm
MOVZX EAX, AL       ; EAX = 0x00000080 (128, treated as unsigned)
MOVSX EAX, AL       ; EAX = 0xFFFFFF80 (-128, treated as signed)
```

## LEA - Load Effective Address

```nasm
LEA dst, [addr_expression]
```
Computes the **address** without loading the data.

**Useful for:** Complex address calculations

**Example: No memory load**
```nasm
LEA RAX, [RBX + RCX*4 + 16]  ; RAX = RBX + (RCX*4) + 16
                              ; No memory access!
```

**Compared to:**
```nasm
MOV RAX, RBX                 ; RAX = value in RBX
ADD RAX, RCX
SHL RAX, 2
ADD RAX, 16

; vs

LEA RAX, [RBX + RCX*4 + 16]  ; One instruction!
```

**Common uses:**
```nasm
; Get array element address
LEA RAX, [array + RCX*8]     ; RAX = &array[index]

; Complex offset calculation
LEA RBX, [base + offset + extra]

; Position-independent code
LEA RAX, [rel function]      ; Get function address
```

**Performance note:** LEA is faster than multiple ADD/MUL instructions.

## XCHG - Exchange Two Operands

```nasm
XCHG dst, src
```
Swaps the contents of two registers or memory locations.

```nasm
XCHG RAX, RBX       ; Swap RAX and RBX
XCHG [memory], RCX  ; Swap memory with RCX (atomic!)
```

**Compare with:**
```nasm
; Without XCHG:
MOV RCX, RAX        ; RCX = RAX
MOV RAX, RBX        ; RAX = RBX
MOV RBX, RCX        ; RBX = original RAX

; With XCHG:
XCHG RAX, RBX       ; Single instruction!
```

**Atomic:** XCHG with memory is atomic (thread-safe)

## BSWAP - Byte Swap

```nasm
BSWAP dst
```
Reverses byte order (endianness conversion).

```nasm
MOV RAX, 0x0102030405060708
BSWAP RAX           ; RAX = 0x0807060504030201

MOV EAX, 0x12345678
BSWAP EAX           ; EAX = 0x78563412
```

**Use case:** Network byte order conversion (big-endian ↔ little-endian)

## CMOV - Conditional Move (CMOVcc)

Moves data **only if condition is true**. Avoids branches!

```nasm
CMOVE dst, src      ; Move if Equal (ZF == 1)
CMOVNE dst, src     ; Move if Not Equal
CMOVL dst, src      ; Move if Less (signed)
CMOVG dst, src      ; Move if Greater (signed)
CMOVA dst, src      ; Move if Above (unsigned >)
CMOVB dst, src      ; Move if Below (unsigned <)
; ... etc (all conditional jump conditions work)
```

**Example: No-branch minimum**
```nasm
; Traditional:
CMP RAX, RBX
JLE do_nothing
MOV RAX, RBX
do_nothing:

; With CMOV:
CMP RAX, RBX
CMOVG RAX, RBX      ; RAX = RBX if RAX > RBX, otherwise unchanged

; Best (simpler):
MOV RCX, RAX        ; RCX = min
CMP RCX, RBX
CMOVA RCX, RBX      ; If RCX > RBX, use RBX instead
```

**Advantage:** No branch misprediction penalty

## MOVBE - Move with Byte Swap

Automatically swap bytes while moving (endianness conversion).

```nasm
MOVBE RAX, [address]     ; Load and byte-swap
MOVBE [address], RAX     ; Byte-swap and store
```

## MOV with Size Specification

NASM syntax for explicit sizes:

```nasm
MOV QWORD [RBX], RAX    ; Move 64 bits
MOV DWORD [RBX], EAX    ; Move 32 bits
MOV WORD [RBX], AX      ; Move 16 bits
MOV BYTE [RBX], AL      ; Move 8 bits

MOV QWORD [RBX], 100    ; Move 64-bit immediate
```

## Common Move Patterns

### Copy Block of Memory
```nasm
MOV RCX, size/8         ; Number of quadwords
MOV RSI, source
MOV RDI, destination
loop:
    MOV RAX, [RSI]
    MOV [RDI], RAX
    ADD RSI, 8
    ADD RDI, 8
    LOOP loop
```

### Initialize Array
```nasm
MOV RBX, [rel array]
MOV RCX, 100
loop:
    MOV QWORD [RBX], 0
    ADD RBX, 8
    LOOP loop
```

### Load from Structure
```nasm
MOV RBX, [rel my_struct]
MOV RAX, [RBX + 0]      ; First field
MOV RCX, [RBX + 8]      ; Second field
MOV RDX, [RBX + 16]     ; Third field
```

## Summary Table

| Instruction | Purpose |
|---|---|
| MOV | Basic move/copy |
| MOVZX | Move with zero extend (unsigned) |
| MOVSX | Move with sign extend (signed) |
| LEA | Load effective address (compute without loading) |
| XCHG | Exchange two values |
| BSWAP | Byte swap (endianness) |
| CMOV* | Conditional move |
| MOVBE | Move with byte swap |

## Next Steps

→ Continue to [Loops](13_Loops.md) to learn iteration techniques.
