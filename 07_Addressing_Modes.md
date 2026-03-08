# 07: Addressing Modes

**Addressing modes** define where the data comes from or goes to.

## Immediate Addressing
Data is **in the instruction itself**:

```nasm
MOV RAX, 100        ; 100 is immediate (literal)
ADD RBX, 5          ; 5 is immediate
CMP RCX, -1         ; -1 is immediate
```

**Characteristics:**
- Data size limited (32-bit signed value)
- Fastest (data travels directly to instruction)
- Used for constants

## Register Addressing
Data is **in a register**:

```nasm
MOV RAX, RBX        ; Copy RBX into RAX
ADD RAX, RCX        ; Add RCX to RAX
CMP RDX, RSI        ; Compare RDX with RSI
```

**Characteristics:**
- Very fast
- Limited number of registers
- Direct operation on CPU data

## Direct Memory Addressing
Data is **at a specific address in memory**:

```nasm
MOV RAX, [0x400000]     ; Load from address 0x400000
MOV [0x400000], RBX     ; Store RBX at 0x400000
```

**Characteristics:**
- Address is in the instruction
- Slower than register access
- Rare in 64-bit mode (use RIP-relative instead)

## RIP-Relative Addressing (64-bit)
Data is **relative to the instruction pointer**:

```nasm
section .data
    my_var: dq 1234567

section .text
    MOV RAX, [rel my_var]   ; Address = RIP + offset to my_var
```

**Characteristics:**
- Position-independent (works anywhere in memory)
- Required for accessing global data in 64-bit
- Address calculated from current instruction location

## Register Indirect Addressing
**Register contains the address**, data is at that address:

```nasm
MOV RAX, [RBX]      ; Load from address in RBX
MOV [RBX], RCX      ; Store RCX at address in RBX
```

**Characteristics:**
- Address stored in register
- Useful for pointers
- Very common in loops and array access

## Register Indirect with Offset
**Offset added to register**:

```nasm
MOV RAX, [RBX + 8]      ; Load from address (RBX + 8)
MOV RAX, [RBX - 4]      ; Load from address (RBX - 4)
MOV [RCX + 16], RDX     ; Store at (RCX + 16)
```

**Characteristics:**
- Useful for structure fields or array elements
- Offset can be positive or negative
- Address = Register + Constant offset

## Indexed Addressing
**Index register multiplied by scale**:

```nasm
MOV RAX, [RBX + RCX*1]      ; RBX + RCX*1 (byte indexing)
MOV RAX, [RBX + RCX*2]      ; RBX + RCX*2 (word indexing)
MOV RAX, [RBX + RCX*4]      ; RBX + RCX*4 (dword indexing)
MOV RAX, [RBX + RCX*8]      ; RBX + RCX*8 (qword indexing)
```

**Valid scales:** 1, 2, 4, 8

**Characteristics:**
- Useful for arrays
- Multiply index by element size
- Address = Base + Index * Scale

## Scaled Indexed Addressing with Offset
**Everything combined**:

```nasm
MOV RAX, [RBX + RCX*4 + 16]     ; RBX + (RCX*4) + 16
MOV [RBX + RDX*8 + 512], RAX    ; Store at RBX + (RDX*8) + 512
```

**Formula:**
```
Address = Base_Register + (Index_Register * Scale) + Displacement
```

**Characteristics:**
- Most flexible addressing mode
- Common for accessing array elements in structures
- Scale must be 1, 2, 4, or 8

## Complete Addressing Mode Syntax

```
[Base + Index*Scale + Displacement]
```

Where:
- **Base**: RBX, RBP, R12, etc. (or none)
- **Index**: RAX, RCX, RDX, RSI, RDI, R8-R15 (NOT RSP or RBP as index)
- **Scale**: 1, 2, 4, or 8
- **Displacement**: Any constant (positive or negative)

**Valid examples:**
```nasm
[RAX]                               ; RBX only
[RAX + 8]                          ; Base + displacement
[RAX + RCX]                        ; Base + index (scale 1)
[RAX + RCX*4]                      ; Base + indexed
[RAX + RCX*4 + 8]                  ; Everything
[RCX*4]                            ; Index*Scale only
[RCX*4 + 1000]                     ; Index*Scale + displacement
[rel my_label]                     ; RIP-relative

Invalid examples:
[RAX + RBX]                        ; Both displacements, need *scale on one
[RAX*2]                            ; Scale without base or with wrong register
[RAX + RBX + RCX]                  ; Multiple bases
```

## Practical Addressing Mode Examples

### Example 1: Array Access
```nasm
section .data
    numbers: dq 100, 200, 300, 400, 500

section .text
    MOV RBX, [rel numbers]      ; RBX = address of array
    MOV RCX, 2                  ; Index 2
    MOV RAX, [RBX + RCX*8]      ; Load numbers[2] (200)
                                ; Address = RBX + (2*8)
```

### Example 2: Structure Field Access
```nasm
; Structure: offset 0 = name, offset 32 = age
struct_addr_in_RBX:
    MOV RAX, [RBX + 0]          ; Get name field
    MOV AL, [RBX + 32]          ; Get age field (1 byte)
```

### Example 3: 2D Array (Row * Stride + Column)
```nasm
; Array[row][col] with 5 columns
; Base address in RBX, row in RCX, col in RDX
; Element size = 8 bytes

MOV RAX, [RBX + RCX*40 + RDX*8]  ; RCX*5*8 + RDX*8
```

### Example 4: Stack Access
```nasm
; Access local variable at [RBP - 8]
MOV RAX, [RBP - 8]

; Access parameter at [RBP + 16]
MOV RCX, [RBP + 16]
```

## Addressing Mode Performance

```
Register Direct:           1 cycle (fastest)
Register Indirect:         1-3 cycles
Register Indirect + Offset: 1-3 cycles
Indexed:                   1-3 cycles
Scaled Indexed:            1-3 cycles
RIP-relative:              1-3 cycles
```

Modern CPUs use caches, so actual performance depends on whether data is in cache.

## Next Steps

→ Continue to [Instruction Set Basics](08_Instruction_Set_Basics.md) to learn the structure of instructions.
