# 23: Solutions and Explanations

Detailed solutions to exercises with explanations.

## Part 1: Fundamentals

### Exercise 1.1: Register Sizing - Solution

The register hierarchy in x86-64:
```
RAX (64-bit) = [RDX][-16] | [RCX][-8] | [EAX] | [AX] | [AH][AL]
```

When you access AL (lowest byte), you're only seeing bits 0-7.
When you access AH (second byte), you're seeing bits 8-15.

So:
```nasm
MOV RAX, 0xFF       ; RAX = 0x00000000000000FF
MOV BYTE [memory], AL       ; Stores 0xFF
MOV BYTE [memory+1], AH     ; Stores 0x00

; If loaded back as bytes:
[memory]   = 0xFF (255 unsigned, -1 signed)
[memory+1] = 0x00 (0)
```

**Key Point:** AL and AH are parts of AX, which is part of EAX, which is part of RAX. Modifying AL affects RAX but only the lowest byte.

---

### Exercise 1.2: Sign Extension - Solution

**MOVZX (Zero eXtend):**
Fills upper bits with **0s** (treats as unsigned)
```
AL = 0xFF
MOVZX EAX, AL
EAX = 0x000000FF (255 in unsigned)
```

**MOVSX (Sign eXtend):**
Fills upper bits with the **sign bit** (treats as signed)
```
AL = 0xFF (which is -1 in signed 8-bit)
MOVSX EAX, AL
EAX = 0xFFFFFFFF (-1 in signed 32-bit)
```

**Why?**
- MOVZX assumes the value is unsigned: 0xFF = 255
- MOVSX assumes the value is signed: 0xFF = -1 (high bit is sign)

---

### Exercise 1.3: Addressing Mode - Solution

Given: RBX = 0x1000, RCX = 2

```nasm
MOV RAX, [RBX + RCX*8]
```

The effective address formula is:
```
Address = Base + Index * Scale + Displacement
Address = RBX + RCX*8 + 0
Address = 0x1000 + 2*8 + 0
Address = 0x1000 + 16
Address = 0x1010
```

The CPU loads 8 bytes from address 0x1010 into RAX.

---

## Part 2: Instructions and Operations

### Exercise 2.1: Arithmetic - Solution

Calculate: `result = (10 + 5) * 2 - 3`

Step by step:
1. 10 + 5 = 15
2. 15 * 2 = 30
3. 30 - 3 = 27

```nasm
MOV RAX, 10         ; RAX = 10
ADD RAX, 5          ; RAX = 15
IMUL RAX, 2         ; RAX = 30 (multiply RAX by 2)
SUB RAX, 3          ; RAX = 27
; Result in RAX = 27
```

**Alternative (more efficient):**
```nasm
MOV RAX, 10
ADD RAX, 5          ; RAX = 15
LEA RAX, [RAX*2 - 3] ; Calculate directly (LEA handles complex addressing)
; Result: 15*2 - 3 = 27
```

---

### Exercise 2.2: Logical Operations - Solution

```nasm
MOV RAX, 0b1100     ; RAX = 12 decimal
MOV RBX, 0b1010     ; RBX = 10 decimal
```

**AND (both must be 1):**
```
  1100
& 1010
------
  1000 = 8 decimal
```
Only positions where **both** have 1 result in 1.

**OR (either can be 1):**
```
  1100
| 1010
------
  1110 = 14 decimal
```
Result is 1 where **either** has 1.

**XOR (different = 1):**
```
  1100
^ 1010
------
  0110 = 6 decimal
```
Result is 1 only where they **differ**.

---

### Exercise 2.3: Bit Shifting - Solution

Without MUL, multiply by 5:

The key insight: **5 = 4 + 1 = 2² + 1**

So: `x * 5 = x * 4 + x * 1 = x * 2² + x`

```nasm
multiply_by_5:
    MOV RBX, RAX        ; Save original value in RBX
    SHL RAX, 2          ; RAX = RAX * 4 (shift left 2)
    ADD RAX, RBX        ; RAX = RAX*4 + original = RAX*5
    RET
```

**Why shift instead of multiply?**
- SHL = 1 cycle
- IMUL = 3 cycles
- Much faster!

---

### Exercise 2.4: Flags and Comparisons - Solution

Absolute value function:

```nasm
absolute_value:
    MOV RAX, RDI        ; RAX = input value
    TEST RAX, RAX       ; Set flags based on RAX
    JNS done            ; Jump if Not Signed (positive or zero)
    NEG RAX             ; Negate (makes positive)
done:
    RET
```

**How TEST works:**
- `TEST RAX, RAX` performs AND (RAX & RAX) and sets flags
- If result is positive: SF (sign flag) = 0
- If result is negative: SF = 1
- If result is zero: ZF (zero flag) = 1

**How JNS works:**
- Jump if Not Signed (SF = 0)
- So we only negate if the number is negative

**Types:**
- Positive: 5 → TEST → SF=0 → JNS taken → return 5
- Negative: -5 → TEST → SF=1 → JNS not taken → NEG → return 5
- Zero: 0 → TEST → ZF=1, SF=0 → JNS taken → return 0

---

## Part 3: Control Flow

### Exercise 3.1: Simple Loop - Solution

Sum 1 to 10:

```nasm
sum_to_10:
    MOV RAX, 0          ; RAX = sum = 0
    MOV RCX, 1          ; RCX = i = 1
loop:
    ADD RAX, RCX        ; sum += i
    INC RCX             ; i++
    CMP RCX, 11         ; i < 11?
    JL loop             ; If yes, continue
    RET                 ; RAX = 55
```

**Manual calculation:**
```
1+2+3+4+5+6+7+8+9+10 = 55
```

**Mathematical formula:** Sum = n*(n+1)/2 = 10*11/2 = 55

---

### Exercise 3.2: Find Element - Solution

Find value in array:

```nasm
find_element:
    MOV RCX, 0          ; RCX = index = 0
loop:
    CMP RCX, RSI        ; index < count?
    JGE not_found       ; If index >= count, not found
    
    MOV RAX, [RDI + RCX*8]  ; RAX = array[index]
    CMP RAX, RDX            ; Compare with target value
    JE found
    
    INC RCX              ; index++
    JMP loop
    
found:
    MOV RAX, RCX        ; Return index
    RET
    
not_found:
    MOV RAX, -1         ; Return -1 (not found)
    RET
```

**Trace example:** Find 30 in [10, 20, 30, 40, 50]
```
index=0: array[0]=10, 10≠30, continue
index=1: array[1]=20, 20≠30, continue
index=2: array[2]=30, 30=30, found! return 2
```

---

### Exercise 3.3: Nested Loops - Solution

Count pairs that sum to target:

```nasm
count_pairs:
    PUSH RBP
    MOV RBP, RSP
    PUSH RBX
    PUSH R12
    
    XOR RAX, RAX        ; RAX = count = 0
    XOR RBX, RBX        ; RBX = i = 0
    MOV R12, RDX        ; R12 = target (RDX gets destroyed in calculations)
    
outer_loop:
    CMP RBX, RSI        ; i < count?
    JGE done
    
    MOV RCX, RBX
    INC RCX             ; j = i + 1 (avoid duplicates, avoid same element)
    
inner_loop:
    CMP RCX, RSI        ; j < count?
    JGE next_i
    
    MOV R8, [RDI + RBX*8]       ; array[i]
    MOV R9, [RDI + RCX*8]       ; array[j]
    ADD R8, R9                  ; sum = array[i] + array[j]
    CMP R8, R12                 ; sum == target?
    JNE skip_count
    
    INC RAX             ; count++
    
skip_count:
    INC RCX
    JMP inner_loop
    
next_i:
    INC RBX
    JMP outer_loop
    
done:
    POP R12
    POP RBX
    POP RBP
    RET
```

**Trace example:** Count pairs summing to 8 in [1, 3, 5, 7]
```
i=0, j=1: array[0]+array[1]=1+3=4   ≠8
i=0, j=2: array[0]+array[2]=1+5=6   ≠8
i=0, j=3: array[0]+array[3]=1+7=8   =8 ✓ count=1
i=1, j=2: array[1]+array[2]=3+5=8   =8 ✓ count=2
i=1, j=3: array[1]+array[3]=3+7=10  ≠8
i=2, j=3: array[2]+array[3]=5+7=12  ≠8
Result: 2 pairs
```

---

## Part 4: Functions

### Exercise 4.1: Min Function - Solution

```nasm
min_function:
    MOV RAX, RDI        ; RAX = a
    CMP RAX, RSI        ; Compare a with b
    JLE done            ; If a <= b, return a
    MOV RAX, RSI        ; Otherwise return b
done:
    RET
```

**Calling convention (System V):**
- RDI = first argument (a)
- RSI = second argument (b)
- RAX = return value

**Trace:**
```
min(10, 20):
  RAX = 10
  CMP 10, 20: 10 <= 20? Yes
  JLE taken → return 10 ✓

min(20, 10):
  RAX = 20
  CMP 20, 10: 20 <= 10? No
  JLE not taken
  RAX = 10
  return 10 ✓
```

---

### Exercise 4.2: Fibonacci - Solution

```nasm
fibonacci:
    CMP RDI, 2          ; if n < 2
    JL base_case        ; Return n directly
    
    PUSH RBP
    MOV RBP, RSP
    PUSH RDI            ; Save original n
    
    MOV RAX, RDI
    DEC RDI             ; RDI = n-1
    CALL fibonacci      ; RAX = fib(n-1)
    MOV R8, RAX         ; R8 = fib(n-1)
    
    MOV RDI, [RBP-8]    ; Restore n
    SUB RDI, 2          ; RDI = n-2
    CALL fibonacci      ; RAX = fib(n-2)
    
    ADD RAX, R8         ; RAX = fib(n-1) + fib(n-2)
    
    POP RDI
    POP RBP
    RET
    
base_case:
    MOV RAX, RDI        ; Return n (0 or 1)
    RET
```

**Trace:**
```
fib(5):
  fib(5) = fib(4) + fib(3)
         = [fib(3) + fib(2)] + [fib(2) + fib(1)]
         = [[fib(2) + fib(1)] + 1] + [1 + 1]
         = [[[1 + 1] + 1] + 1] + 2
         = 5 ✓
```

---

### Exercise 4.3: Max of Three - Solution

```nasm
max_three:
    MOV RAX, RDI        ; RAX = a
    CMP RAX, RSI        ; Compare with b
    JGE skip1           ; If a >= b, skip
    MOV RAX, RSI        ; RAX = b
skip1:
    CMP RAX, RDX        ; Compare current max with c
    JGE skip2           ; If max >= c, skip
    MOV RAX, RDX        ; RAX = c
skip2:
    RET
```

**Trace:**
```
max_three(10, 20, 15):
  RAX = 10
  CMP 10, 20: 10 >= 20? No
  RAX = 20
  CMP 20, 15: 20 >= 15? Yes
  return 20 ✓

max_three(5, 3, 10):
  RAX = 5
  CMP 5, 3: 5 >= 3? Yes (skip)
  RAX = 5
  CMP 5, 10: 5 >= 10? No
  RAX = 10
  return 10 ✓
```

---

## Part 5: Advanced

### Exercise 5.1: String Reverse - Solution

```nasm
string_reverse:
    PUSH RBP
    MOV RBP, RSP
    PUSH RBX
    PUSH RCX
    
    ; Find length
    MOV RBX, RDI
    XOR RCX, RCX
find_length:
    CMP BYTE [RBX + RCX], 0
    JE length_found
    INC RCX
    JMP find_length
    
; RCX = length, now reverse it
length_found:
    XOR RBX, RBX        ; RBX = write index = 0
reverse_loop:
    CMP RBX, RCX        ; copied all?
    JGE reverse_done
    
    MOV AL, [RDI + RCX - 1]     ; Load from end (length-1, length-2, ...)
    MOV [RSI + RBX], AL         ; Store at beginning
    
    DEC RCX             ; Move source pointer back
    INC RBX             ; Move dest pointer forward
    JMP reverse_loop
    
reverse_done:
    MOV BYTE [RSI + RBX], 0     ; Null terminate
    
    POP RCX
    POP RBX
    POP RBP
    RET
```

**Example:** Reverse "Hello"
```
Initial:   H(0) e(1) l(2) l(3) o(4) \0(5)
           ↑                   ↑
    Write at (from right)
Result:    o(0) l(1) l(2) e(3) H(4) \0(5)
```

---

### Exercise 5.2: Bubble Sort - Solution

Complete implementation in [22_Example_Programs.md](22_Example_Programs.md#example-3-string-functions)

**Key concept:** Bubble sort repeatedly compares adjacent elements and swaps if needed. Largest values "bubble" to the end.

---

### Exercise 5.3: SIMD Addition - Solution

```nasm
simd_add:
    TEST RDX, RDX       ; if count == 0
    JZ done
    
    MOV RCX, 0
loop:
    CMP RCX, RDX        ; processed all elements?
    JGE done
    
    MOVDQA XMM0, [RDI + RCX*16]     ; Load 2 x 64-bit from A
    MOVDQA XMM1, [RSI + RCX*16]     ; Load 2 x 64-bit from B
    PADDQ XMM0, XMM1                ; Add: XMM0[0]+=XMM1[0], XMM0[1]+=XMM1[1]
    MOVDQA [RDI + RCX*16], XMM0     ; Store result back to A
    
    INC RCX
    JMP loop
    
done:
    RET
```

**Why SIMD?**
- One instruction adds 2 x 64-bit integers simultaneously
- Same instruction executes in parallel on all elements
- Roughly 2x faster than scalar code (and more with AVX/AVX2)

---

## Common Mistakes and How to Avoid Them

### Mistake 1: Forgetting to Save Registers
```nasm
; ❌ Wrong
function:
    MOV RBX, important_value    ; RBX is callee-saved!
    RET                         ; Caller expects RBX to be unchanged!
```

```nasm
; ✓ Correct
function:
    PUSH RBX                    ; Save RBX
    MOV RBX, important_value
    ; ... do stuff ...
    POP RBX                     ; Restore RBX
    RET
```

### Mistake 2: Off-by-One Loop Errors
```nasm
; ❌ Wrong (skips first element)
MOV RCX, 1
loop:
    PROCESS [array + RCX*8]
    INC RCX
    CMP RCX, count
    JLE loop
```

```nasm
; ✓ Correct (starts at 0)
MOV RCX, 0
loop:
    PROCESS [array + RCX*8]
    INC RCX
    CMP RCX, count
    JL loop
```

### Mistake 3: Forgetting to Clear RDX Before Division
```nasm
; ❌ Wrong (RDX contains garbage)
MOV RAX, dividend
DIV divisor         ; Uses RDX:RAX, RDX might be non-zero!
```

```nasm
; ✓ Correct
MOV RAX, dividend
MOV RDX, 0          ; Clear upper bits
DIV divisor
```

### Mistake 4: Wrong Register for Calling Convention
```nasm
; ❌ Wrong (System V: first arg in RDI, not RAX)
MOV RAX, value
CALL function
```

```nasm
; ✓ Correct
MOV RDI, value      ; First argument
CALL function
```

---

## Testing Your Solutions

Always test with multiple cases:

```c
// Test edge cases, normal cases, boundary conditions
assert(min_function(0, 0) == 0);      // Both equal
assert(min_function(-5, 5) == -5);    // Negative
assert(min_function(1000000, 1) == 1); // Large difference
```

Use the C test templates from [22_Example_Programs.md](22_Example_Programs.md) to validate your assembly code.
