# 09: Arithmetic Instructions

## Addition (ADD, ADC)

### ADD - Basic Addition
```nasm
ADD dst, src
```
Performs: `dst = dst + src` and sets flags

**Flags changed:** CF, OF, ZF, SF, PF

**Examples:**
```nasm
ADD RAX, RBX        ; RAX = RAX + RBX
ADD RAX, 100        ; RAX = RAX + 100
ADD QWORD [RBX], 5  ; Memory[RBX] += 5
```

**Overflow detection:**
```nasm
ADD RAX, RBX
JO overflow         ; Jump if overflow (signed)
JC carry            ; Jump if carry (unsigned overflow)
```

### ADC - Add with Carry
```nasm
ADC dst, src
```
Performs: `dst = dst + src + CF` (includes carry flag)

**Use case:** Adding multi-precision numbers

**Example:**
```nasm
; Add two 128-bit numbers
MOV RAX, [num1_low]         ; Load low 64 bits of first number
MOV RCX, [num1_high]        ; Load high 64 bits
ADD RAX, [num2_low]         ; Add low 64 bits
ADC RCX, [num2_high]        ; Add high 64 bits + carry
```

## Subtraction (SUB, SBB)

### SUB - Basic Subtraction
```nasm
SUB dst, src
```
Performs: `dst = dst - src` and sets flags

**Flags changed:** CF, OF, ZF, SF, PF

**Examples:**
```nasm
SUB RAX, RBX        ; RAX = RAX - RBX
SUB RAX, 100        ; RAX = RAX - 100
SUB [RBX], RCX      ; Memory[RBX] -= RCX
```

**Underflow detection:**
```nasm
SUB RAX, RBX
JO overflow         ; Jump if signed underflow
JB borrow           ; Jump if unsigned underflow (borrow)
```

### SBB - Subtract with Borrow
```nasm
SBB dst, src
```
Performs: `dst = dst - src - CF` (includes carry flag)

**Use case:** Subtracting multi-precision numbers

## Increment/Decrement (INC, DEC)

### INC - Increment by 1
```nasm
INC dst
```
Performs: `dst = dst + 1` and sets flags (but NOT CF!)

**Example:**
```nasm
INC RAX             ; RAX++
INC DWORD [RBX]     ; Memory[RBX]++
```

**⚠️ Note:** INC doesn't change the Carry Flag (CF)

### DEC - Decrement by 1
```nasm
DEC dst
```
Performs: `dst = dst - 1` and sets flags (but NOT CF!)

**Example:**
```nasm
DEC RCX             ; RCX--
DEC BYTE [RBX]      ; Memory[RBX]--
```

### INC vs ADD 1

```nasm
; These are mostly equivalent:
INC RAX             ; 2 bytes, doesn't affect CF
ADD RAX, 1          ; 3 bytes, changes CF

; Prefer INC for loops (faster, smaller)
```

## Negation (NEG)

### NEG - Arithmetic Negation
```nasm
NEG dst
```
Performs: `dst = -dst` (two's complement negation)

**Equivalent to:** `dst = 0 - dst`

**Example:**
```nasm
MOV RAX, 100
NEG RAX             ; RAX = -100

MOV RAX, -1
NEG RAX             ; RAX = 1
```

**Special case:**
```nasm
MOV RAX, -2^63      ; Most negative signed 64-bit
NEG RAX             ; Still -2^63 (overflow, no change)
```

## Multiplication (MUL, IMUL)

### MUL - Unsigned Multiplication
```nasm
MUL src
```
Performs: `RAX = RAX * src` (for 64-bit * 64-bit)

**Syntax:** Only one operand! Result goes in RAX or RAX:RDX

**Sizes:**
```
BYTE:       AL = AL * src_byte               (result in AX)
WORD:       AX = AX * src_word               (result in DX:AX)
DWORD:      EAX = EAX * src_dword            (result in EDX:EAX)
QWORD:      RAX = RAX * src_qword            (result in RDX:RAX)
```

**Examples:**
```nasm
; 8-bit multiplication
MOV AL, 10
MOV BL, 5
MUL BL              ; AL = AL * BL = 50, result in AX

; 64-bit multiplication
MOV RAX, 1000000
MOV RCX, 2000000
MUL RCX             ; RAX = RAX * RCX, overflow in RDX
```

**Get full 128-bit result:**
```nasm
MOV RAX, 0xFFFFFFFFFFFFFFFF
MOV RBX, 0xFFFFFFFFFFFFFFFF
MUL RBX             ; RAX = low 64 bits, RDX = high 64 bits
```

### IMUL - Signed Multiplication

**Two forms:**

**Form 1 (like MUL):**
```nasm
IMUL src
```
Performs: `RAX = RAX * src` (signed)

**Form 2 (more common):**
```nasm
IMUL dst, src, [immediate]
```
Performs: `dst = src * immediate` or `dst = src * other_register`

**Examples:**
```nasm
; Form 1
MOV RAX, -10
MOV RBX, 5
IMUL RBX            ; RAX = -10 * 5 = -50

; Form 2 (more useful)
IMUL RAX, RBX       ; RAX = RBX * RAX
IMUL RAX, RBX, 10   ; RAX = RBX * 10
IMUL RAX, 100       ; RAX = RAX * 100
```

**Advantages of Form 2:**
- Preserves source
- Sets flags differently
- More intuitive

## Division (DIV, IDIV)

### DIV - Unsigned Division
```nasm
DIV src
```
Performs: `RAX = RDX:RAX / src`, `RDX = RDX:RAX % src`

**Syntax:**
```
BYTE:       AL = AX / src_byte,      AH = AX % src_byte
WORD:       AX = DX:AX / src_word,   DX = DX:AX % src_word
DWORD:      EAX = EDX:EAX / src_dword, EDX = EDX:EAX % src_dword
QWORD:      RAX = RDX:RAX / src_qword, RDX = RDX:RAX % src_qword
```

**Setup required:**
```nasm
MOV RAX, dividend
MOV RDX, 0          ; Clear RDX (upper 64 bits) IMPORTANT!
MOV RBX, divisor
DIV RBX
; RAX = quotient
; RDX = remainder
```

**Example: 1000 / 7**
```nasm
MOV RAX, 1000       ; Dividend
MOV RDX, 0          ; Clear RDX
MOV RCX, 7          ; Divisor
DIV RCX
; RAX = 142 (quotient)
; RDX = 6 (remainder)
```

### IDIV - Signed Division
```nasm
IDIV src
```
Performs signed division. Similar to DIV but handles negative numbers.

**Setup required:**
```nasm
MOV RAX, dividend
CQO                 ; Sign extend RAX to RDX:RAX (important!)
MOV RBX, divisor
IDIV RBX
; RAX = quotient
; RDX = remainder
```

**Sign extension instructions:**
```
CBW     ; Sign extend AL to AX
CWD     ; Sign extend AX to DX:AX
CDQ     ; Sign extend EAX to EDX:EAX
CQO     ; Sign extend RAX to RDX:RAX
```

**Example: -1000 / 7**
```nasm
MOV RAX, -1000      ; Dividend
CQO                 ; Sign extend to RDX:RAX
MOV RCX, 7          ; Divisor
IDIV RCX
; RAX = -142 (quotient)
; RDX = -6 (remainder with sign of dividend)
```

## Multiply-Add Pattern

Common in loops:

```nasm
MOV RAX, index
IMUL RAX, 8         ; Multiply by element size
MOV RBX, [data + RAX]   ; Load array element
```

Or in one go:
```nasm
LEA RAX, [data + index * 8]     ; RAX = &data[index]
MOV RBX, [RAX]                  ; Load value
```

## Important Division Rules

1. **Never divide by zero** (exception!)
2. **Always clear RDX before DIV** (unless doing 128-bit division)
3. **Use CQO before IDIV** (sign extension)
4. **Check results for overflow** (with IMUL, RDX not zero might indicate overflow)

## Assembly Example: Calculator

```nasm
; Add two numbers
MOV RAX, 10
MOV RBX, 20
ADD RAX, RBX        ; RAX = 30

; Multiply
MOV RAX, 5
IMUL RAX, 100       ; RAX = 500

; Divide
MOV RAX, 1000
MOV RDX, 0
MOV RCX, 7
DIV RCX             ; RAX = 142, RDX = 6
```

## Next Steps

→ Continue to [Logical Instructions](10_Logical_Instructions.md) to learn bit operations.
