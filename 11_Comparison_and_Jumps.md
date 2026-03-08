# 11: Comparison and Jumps

The foundation of all program control flow and decision-making.

## Comparison (CMP, TEST)

### CMP - Compare
```nasm
CMP dst, src
```
Performs: `dst - src` and **sets flags** but discards the result

**Use:** Before conditional jumps

**Sets flags:** CF, ZF, SF, OF, PF

**Example:**
```nasm
MOV RAX, 10
MOV RBX, 10
CMP RAX, RBX        ; RAX - RBX = 0, so ZF = 1
JE equal            ; Jump if equal (ZF == 1)
equal:
    ; They were equal
```

### TEST - Test (Bitwise AND)
```nasm
TEST dst, src
```
Performs: `dst & src` and **sets flags** but discards the result

**Use:** Check if bits are set

**Example:**
```nasm
MOV RAX, 0x0F
TEST RAX, 0x01      ; RAX & 0x01 = 1, ZF = 0
JNZ odd             ; Jump if odd
```

## Conditional Jumps (JE, JNE, JL, etc.)

Conditional jumps change execution flow based on flags.

### Zero/Equal Jumps
```nasm
JE label            ; Jump if Equal (ZF == 1)
JZ label            ; Jump if Zero (ZF == 1)  [same as JE]
JNE label           ; Jump if Not Equal (ZF == 0)
JNZ label           ; Jump if Not Zero (ZF == 0)  [same as JNE]
```

**Example:**
```nasm
CMP RAX, RBX
JE same             ; Jump if RAX == RBX
    ; RAX != RBX code here
    JMP done
same:
    ; RAX == RBX code here
done:
```

### Signed Comparisons
```nasm
JL label            ; Jump if Less (signed)
JLE label           ; Jump if Less or Equal (signed)
JG label            ; Jump if Greater (signed)
JGE label           ; Jump if Greater or Equal (signed)

; Also: JA (above), JB (below) for unsigned
```

**Signed vs Unsigned:**
```nasm
; For -1 vs 255 (same bit pattern: 0xFF)
CMP RAX, RBX
JL x                ; Jump if less (signed): -1 < 255? Yes
JB y                ; Jump if below (unsigned): 255 < 255? No
```

### Unsigned Comparisons
```nasm
JA label            ; Jump if Above (unsigned >)
JAE label           ; Jump if Above or Equal (unsigned >=)
JB label            ; Jump if Below (unsigned <)
JBE label           ; Jump if Below or Equal (unsigned <=)
```

### Carry Flag Comparisons
```nasm
JC label            ; Jump if Carry (unsigned overflow)
JNC label           ; Jump if No Carry
```

### Sign Flag Comparisons
```nasm
JS label            ; Jump if Signed (negative)  [SF == 1]
JNS label           ; Jump if Not Signed (positive)  [SF == 0]
```

### Overflow Comparisons
```nasm
JO label            ; Jump if Overflow (signed overflow)
JNO label           ; Jump if No Overflow
```

### Parity Check
```nasm
JP label            ; Jump if Parity (even # of 1 bits)
JNP label           ; Jump if No Parity (odd # of 1 bits)
```

## Unconditional Jump (JMP)

```nasm
JMP label
```
Always jumps to the label (no condition).

**Example:**
```nasm
MOV RAX, 10
JMP skip
MOV RAX, 20         ; This is skipped!
skip:
    ; RAX = 10
```

## Jump Ranges

### Near Jump (within ±2GB)
```nasm
JMP label           ; 5 bytes (default in 64-bit)
```

### Short Jump (within ±128 bytes)
```nasm
JMP SHORT label     ; 2 bytes (faster, smaller)
```

### Far Jump (different code segment)
```nasm
JMP FAR segment:address     ; Rarely used in modern code
```

## Comparing with Flags

Different flags matter for different comparisons:

```
Instruction     Flag      Meaning
CMP A, B        ZF        A == B?
CMP A, B        SF        A - B is negative?  (if A < B in signed)
CMP A, B        CF        A < B? (if unsigned)
CMP A, B        OF        Signed overflow?
```

### Decision Table

| Instruction | Signed Meaning | When to Use |
|-------------|---|---|
| JE/JZ | Equal | CMP any |
| JNE/JNZ | Not Equal | CMP any |
| JL | Less | CMP signed |
| JLE | Less or Equal | CMP signed |
| JG | Greater | CMP signed |
| JGE | Greater or Equal | CMP signed |
| JB | Below (unsigned <) | CMP unsigned |
| JBE | Below or Equal | CMP unsigned |
| JA | Above (unsigned >) | CMP unsigned |
| JAE | Above or Equal | CMP unsigned |

## Complex Conditions

### AND Two Conditions
```nasm
CMP RAX, 10
JNE skip            ; Skip if RAX != 10

CMP RBX, 20
JNE skip            ; Skip if RBX != 20

; Both conditions true
MOV RCX, 1
skip:
```

### OR Two Conditions
```nasm
CMP RAX, 10
JE true_case        ; Jump if RAX == 10

CMP RBX, 20
JNE skip            ; Jump if RBX != 20

true_case:
    ; RAX == 10 OR RBX == 20
skip:
```

## Loop-Related Jumps

### LOOP - Decrement RCX, jump if not zero
```nasm
MOV RCX, 10
loop_start:
    ; Do something
    LOOP loop_start  ; RCX--, jump if RCX != 0
```

Equivalent to:
```nasm
MOV RCX, 10
loop_start:
    ; Do something
    DEC RCX
    JNZ loop_start
```

### LOOPE - Loop if Equal
```nasm
LOOPE label         ; Continue if ZF == 1 AND RCX != 0
```

### LOOPNE - Loop if Not Equal
```nasm
LOOPNE label        ; Continue if ZF == 0 AND RCX != 0
```

## Common Patterns

### If-Then-Else
```nasm
CMP RAX, RBX
JNE else_branch
    ; If block (RAX == RBX)
    MOV RCX, 1
    JMP end
else_branch:
    ; Else block (RAX != RBX)
    MOV RCX, 2
end:
```

### Switch Statement (Jump Table)
```nasm
; Assume RAX = selector (0, 1, 2, or 3)
CMP RAX, 3
JA default          ; Jump if out of range

MOV RBX, [rel jump_table + RAX*8]  ; Get handler address
JMP RBX             ; Jump to handler

section .data
jump_table:
    dq case0
    dq case1
    dq case2
    dq case3

section .text
case0:
    ; Handle case 0
    JMP end
case1:
    ; Handle case 1
    JMP end
; ... etc
default:
    ; Default case
end:
```

### Count Occurrences
```nasm
MOV RCX, 0          ; Counter
MOV RSI, [rel array]
MOV RL, 10          ; Array length
loop:
    MOV AL, [RSI]   ; Load element
    CMP AL, 5       ; Compare with target
    JNE skip_count
    INC RCX         ; Increment counter
skip_count:
    INC RSI
    DEC RDL
    JNZ loop
; RCX = count
```

## Jump Label Naming Conventions

**Good:**
```nasm
CMP RAX, RBX
JNE error
success:
    ; handle success
    RET
error:
    ; handle error
    RET
```

**Better (descriptive):**
```nasm
CMP RAX, RBX
JNE handle_error
process_success:
    ; handle success
    RET
handle_error:
    ; handle error
    RET
```

## Next Steps

→ Continue to [Move Instructions](12_Move_Instructions.md) to learn data transfer.
