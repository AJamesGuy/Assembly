# 10: Logical Instructions

Logical instructions perform **bit-by-bit** operations, useful for flag manipulation, data packing, and algorithms.

## AND - Bitwise AND

```nasm
AND dst, src
```
Performs: `dst = dst & src` (bit-by-bit AND)

**Truth table:**
```
0 AND 0 = 0
0 AND 1 = 0
1 AND 0 = 0
1 AND 1 = 1
```

**Example:**
```
RAX = 1011 0110
RBX = 1010 1010
AND = 1010 0010    (only 1s that are in BOTH)
```

**Uses:**
- Clearing specific bits (masking)
- Testing if bit is set

**Examples:**
```nasm
; Clear lower 4 bits
MOV RAX, 0xFF
AND RAX, 0xFFFFFFFFFFFFFFF0
; RAX = 0xF0 (lower bits become 0)

; Test if bit 0 is set
MOV RAX, value
AND RAX, 1
JZ bit_was_zero

; Isolate certain bits
MOV RAX, data
AND RAX, 0x0FF00FF0  ; Keep only specific bits
```

**Flags set:** ZF, SF, PF (CF and OF cleared)

## OR - Bitwise OR

```nasm
OR dst, src
```
Performs: `dst = dst | src` (bit-by-bit OR)

**Truth table:**
```
0 OR 0 = 0
0 OR 1 = 1
1 OR 0 = 1
1 OR 1 = 1
```

**Example:**
```
RAX = 1011 0110
RBX = 1010 1010
OR  = 1011 1110    (any 1 becomes 1)
```

**Uses:**
- Setting specific bits
- Merging data

**Examples:**
```nasm
; Set bit 0
MOV RAX, value
OR RAX, 1           ; RAX |= 1

; Combine two values
MOV RAX, 0x00FF0000
MOV RBX, 0x000000FF
OR RAX, RBX         ; RAX = 0x00FF00FF

; Mark flag as enabled
MOV flags, 0
OR flags, 4         ; Set bit 2
```

**Flags set:** ZF, SF, PF (CF and OF cleared)

## XOR - Bitwise XOR

```nasm
XOR dst, src
```
Performs: `dst = dst ^ src` (bitwise XOR)

**Truth table:**
```
0 XOR 0 = 0
0 XOR 1 = 1
1 XOR 0 = 1
1 XOR 1 = 0    (different = 1, same = 0)
```

**Example:**
```
RAX = 1011 0110
RBX = 1010 1010
XOR = 0001 1100    (different bits become 1)
```

**Common XOR tricks:**

**Swap two registers without temp:**
```nasm
XOR RAX, RBX        ; RAX = RAX ^ RBX
XOR RBX, RAX        ; RBX = RBX ^ (RAX ^ RBX) = RAX
XOR RAX, RBX        ; RAX = (RAX ^ RBX) ^ RAX = RBX
; Now: RAX and RBX are swapped!
```

**Clear a register:**
```nasm
XOR RAX, RAX        ; RAX = 0 (same as MOV RAX, 0 but shorter!)
```

**Examples:**
```nasm
; Toggle bit
MOV RAX, value
XOR RAX, 0x01       ; Toggle bit 0

; Invert bits partially
MOV RAX, 0x00000000
XOR RAX, 0xFFFFFFFF ; RAX = 0xFFFFFFFF (flip all bits)
```

**Flags set:** ZF, SF, PF (CF and OF cleared)

## NOT - Bitwise NOT

```nasm
NOT dst
```
Performs: `dst = ~dst` (flip all bits)

**Truth table:**
```
NOT 0 = 1
NOT 1 = 0
```

**Example:**
```
RAX = 0101 1010
NOT = 1010 0101    (every bit flips)
```

**Examples:**
```nasm
MOV RAX, 0x00000000
NOT RAX             ; RAX = 0xFFFFFFFFFFFFFFFF

MOV RAX, 0x0F0F0F0F
NOT RAX             ; RAX = 0xF0F0F0F0F0F0F0F0
```

**Special note:** NOT does NOT clear CF (unlike AND, OR, XOR)

## SHL / SAL - Shift Left

```nasm
SHL dst, count      ; SHL = Shift Logical Left
SAL dst, count      ; SAL = Shift Arithmetic Left (identical for left shift)
```
Performs: Shift bits left, fill with zeros

**Example:**
```
RAX = 0000 0110
SHL by 2 = 0001 1000    (left 2 positions, 0s fill right)
```

**Effect:** Multiplies by 2^count

**Syntax:**
```nasm
SHL RAX, 1          ; Shift by constant
SHL RAX, CL         ; Shift by value in CL (only CL allowed!)
```

**Examples:**
```nasm
MOV RAX, 5
SHL RAX, 1          ; RAX = 10 (5 * 2)
SHL RAX, 2          ; RAX = 40 (10 * 4)

; Multiply by power of 2
MOV RAX, 100
SHL RAX, 3          ; RAX = 800 (100 * 8)
```

**Flags set:** CF, ZF, SF, OF, PF

## SHR - Shift Right (Logical)

```nasm
SHR dst, count
```
Performs: Shift bits right, fill with zeros (unsigned)

**Example:**
```
RAX = 0110 0000
SHR by 2 = 0001 1000    (right 2 positions, 0s fill left)
```

**Effect:** Divides by 2^count (unsigned)

**Examples:**
```nasm
MOV RAX, 100
SHR RAX, 1          ; RAX = 50
SHR RAX, 2          ; RAX = 12 (integer division)

; Divide by power of 2
MOV RAX, 1024
SHR RAX, 3          ; RAX = 128 (1024 / 8)
```

## SAR - Shift Right (Arithmetic)

```nasm
SAR dst, count
```
Performs: Shift bits right, preserve sign bit (signed)

**Example (8-bit):**
```
RAX = 1010 0000 (-96 signed, or 160 unsigned)
SAR by 2:
If signed:  1110 1000 (-24)    Sign extends! (1s fill left)
If SHR:     0010 1000 (40)     Just 0s fill left
```

**Effect:** Signed division by 2^count

**Examples:**
```nasm
MOV RAX, -100
SAR RAX, 1          ; RAX = -50
SAR RAX, 2          ; RAX = -12 (still negative)

MOV RAX, 100
SAR RAX, 1          ; RAX = 50 (positive, act like SHR)
```

## ROR / ROL - Rotate

```nasm
ROR dst, count      ; Rotate Right
ROL dst, count      ; Rotate Left
```
Performs: Rotate bits in a circle (wrapped shift)

**ROR Example:**
```
RAX = 1100 0001
ROR by 1 = 1110 0000    (rightmost 1 wraps to left)
```

**ROL Example:**
```
RAX = 1100 0001
ROL by 1 = 1000 0011    (leftmost 1 wraps to right)
```

**Uses:**
- Circular buffers
- Some cipher algorithms
- Bit manipulation

**Examples:**
```nasm
; Rotate through bits
MOV RAX, 0x8000000000000001
ROR RAX, 1          ; RAX = 0xC000000000000000

MOV RAX, 0x0000000100000000
ROL RAX, 16         ; Swap high/low 32-bits
```

## RCR / RCL - Rotate Through Carry

```nasm
RCR dst, count      ; Rotate Right through Carry
RCL dst, count      ; Rotate Left through Carry
```

Includes the Carry Flag in the rotation.

**RCR Example:**
```
Before: RAX = 1100 0001, CF = 1
RCR by 1:
        RAX = 1110 0000, CF = 1    (CF becomes rightmost bit)
```

**Use:** Multi-word shifts

## Bit Manipulation Examples

### Example 1: Check if bit is set
```nasm
MOV RAX, data
TEST RAX, 0x01      ; Test if bit 0 is set (uses AND without modifying)
JNZ bit_is_set
```

### Example 2: Count trailing zeros
```nasm
MOV RAX, data
MOV RCX, 0
CHECK:
    TEST RAX, 1
    JNZ found
    SHR RAX, 1
    INC RCX
    JMP CHECK
found:
    ; RCX = number of trailing zeros
```

### Example 3: Fast multiply by 7
```nasm
MOV RAX, value
MOV RBX, RAX
SHL RBX, 3          ; RBX = value * 8
SUB RBX, RAX        ; RBX = value * 8 - value = value * 7
```

## Shift vs Multiply Speed

```
MUL RAX, 8          ; 3 cycles
SHL RAX, 3          ; 1 cycle (much faster for powers of 2!)
```

Always use shifts for powers of 2!

## Next Steps

→ Continue to [Comparison and Jumps](11_Comparison_and_Jumps.md) to learn control flow.
