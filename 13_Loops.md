# 13: Loops

Fundamental control structure for repetition. Assembly supports several ways to loop.

## LOOP Instruction

```nasm
LOOP label
```
**Automatically:**
1. Decrements RCX (or ECX)
2. Jumps to label if RCX != 0

**Example:**
```nasm
MOV RCX, 10         ; RCX = loop counter
loop_start:
    ; Do something
    LOOP loop_start  ; RCX--, jump if RCX != 0
```

**Equivalent to:**
```nasm
MOV RCX, 10
loop_start:
    ; Do something
    DEC RCX
    JNZ loop_start
```

## Loop Variants

### LOOPE / LOOPZ - Loop if Equal/Zero
```nasm
LOOPE label         ; Continue if ZF == 1 AND RCX != 0
LOOPZ label         ; Same as LOOPE (Z = Zero)
```

Stop loop when condition becomes false OR counter hits zero.

**Example: Find value in array**
```nasm
section .data
    values: dq 10, 20, 30, 40, 50, 60, 70, 80

section .text
    MOV RCX, 8              ; Array size
    MOV RBX, [rel values]   ; BX points to array
    MOV target, 40          ; Looking for 40
loop:
    MOV RAX, [RBX]
    CMP RAX, target
    JE found
    ADD RBX, 8
    LOOP loop               ; Continue if RCX != 0

found:
    ; Found or RCX hit 0
```

### LOOPNE / LOOPNZ - Loop if Not Equal/Not Zero
```nasm
LOOPNE label        ; Continue if ZF == 0 AND RCX != 0
LOOPNZ label        ; Same as LOOPNE
```

**Example: Count occurrences until different value**
```nasm
MOV RCX, 100
MOV RAX, 5          ; Target value
MOV RBX, [rel data] ; Pointer to data

loop:
    MOV BX, [RBX]   ; Load value
    CMP BX, RAX     ; Compare
    LOOPE loop      ; Continue if equal and RCX != 0
    ; After loop: RCX = remaining count when value changed
```

## Manual Loop (Using JNZ)

Most flexible approach:

```nasm
MOV RCX, limit      ; Initialize counter
loop_start:
    ; Loop body
    ADD RSI, 8
    ADD RDI, 8
    DEC RCX
    JNZ loop_start  ; Jump if not zero
```

**Advantage:** More control over loop condition

## Nested Loops

Be careful with RCX when nesting loops:

```nasm
; Bad: Inner loop overwrites RCX
MOV RCX, 10
outer:
    MOV RCX, 10     ; OVERWRITES counter!
    inner:
        ; ...
        LOOP inner
    LOOP outer      ; RCX is 0!
```

**Good: Save and restore RCX**
```nasm
MOV RCX, 10
outer:
    PUSH RCX        ; Save outer counter
    MOV RCX, 10
    inner:
        ; ...
        LOOP inner
    POP RCX         ; Restore outer counter
    LOOP outer
```

**Better: Use different registers**
```nasm
MOV RCX, 10        ; Outer counter
outer:
    MOV RDX, 10    ; Inner counter (different register!)
    inner:
        ; ...
        DEC RDX
        JNZ inner
    LOOP outer
```

## Loop with Index/Stride

### While Loop Style
```nasm
MOV RCX, 0          ; Index
MOV RSI, [rel array]
loop:
    CMP RCX, 100    ; Check boundary
    JGE done
    MOV RAX, [RSI + RCX*8]  ; Load element
    ; Do something
    INC RCX
    JMP loop
done:
```

### For-Loop Style
```nasm
MOV RCX, 0          ; RCX = i
limit equ 100
for_loop:
    CMP RCX, limit
    JGE for_done
    ; Loop body (RCX is index)
    MOV RAX, [rel array + RCX*8]
    ; ...
    INC RCX
    JMP for_loop
for_done:
```

## Break and Continue

Assembly doesn't have these keywords, but you can achieve them:

### Break (Jump Out of Loop)
```nasm
loop_start:
    MOV RAX, [RBX]
    CMP RAX, 0
    JE loop_end      ; Break: jump out
    ; Process
    ADD RBX, 8
    LOOP loop_start
loop_end:
```

### Continue (Jump to Loop Condition)
```nasm
MOV RCX, 100
loop_start:
    MOV RAX, [RBX]
    CMP RAX, 0
    JE continue      ; Skip rest of body
    ; Process
continue:
    ADD RBX, 8
    LOOP loop_start
```

## Loop Unrolling (Optimization)

**Standard loop:**
```nasm
MOV RCX, count
loop:
    ADD RAX, [RBX]
    ADD RBX, 8
    LOOP loop
```

**Unrolled loop (4x):**
```nasm
MOV RCX, count/4
loop:
    ADD RAX, [RBX]
    ADD RAX, [RBX+8]
    ADD RAX, [RBX+16]
    ADD RAX, [RBX+24]
    ADD RBX, 32
    LOOP loop
```

**Benefit:** Fewer loop branches (fewer mispredictions), more instruction parallelism

## Performance Tips

1. **Use LOOP for simple counting** - Compact, readable
2. **Use JNZ for complex loops** - More flexible
3. **Minimize loop body** - Fewer instructions = faster
4. **Avoid dependencies** - Modern CPUs execute in parallel
5. **Unroll small loops** - Reduce branch overhead

**Example: Optimized**
```nasm
; Bad: Chain of dependencies
loop:
    MOV RAX, [RBX]
    ADD RCX, RAX    ; Depends on RAX
    MOV RAX, [RBX+8]
    ADD RCX, RAX    ; Depends on RAX
    ADD RBX, 16
    LOOP loop

; Better: Parallel execution
MOV RDX, 0
MOV RDI, 0
loop:
    ADD RDX, [RBX]
    ADD RDI, [RBX+8]
    ADD RBX, 16
    LOOP loop
; Add results: RCX = RDX + RDI
```

## Common Loop Patterns

### Sum Array
```nasm
MOV RCX, array_size
MOV RBX, [rel array]
MOV RAX, 0          ; Result
loop:
    ADD RAX, [RBX]
    ADD RBX, 8
    LOOP loop       ; RAX = sum
```

### Count Matching Elements
```nasm
MOV RCX, array_size
MOV RBX, [rel array]
MOV RAX, 0          ; Counter
MOV DX, target_value
loop:
    CMP [RBX], DX
    JNE skip
    INC RAX         ; Increment counter
skip:
    ADD RBX, 8
    LOOP loop       ; RAX = count
```

### Find Maximum
```nasm
MOV RCX, array_size
MOV RBX, [rel array]
MOV RAX, [RBX]      ; Start with first element
ADD RBX, 8
loop:
    MOV RDX, [RBX]
    CMP RAX, RDX
    JGE skip
    MOV RAX, RDX    ; Update max
skip:
    ADD RBX, 8
    LOOP loop       ; RAX = maximum
```

### String Search
```nasm
MOV RBX, [rel string]
XOR RCX, RCX        ; Counter = 0
MOV AL, target_char
loop:
    CMP BYTE [RBX], 0   ; End of string?
    JE not_found
    CMP BYTE [RBX], AL  ; Found?
    JE found
    INC RBX
    INC RCX
    JMP loop
found:
    ; RCX = position, RBX = address
not_found:
    ; Not found
```

## Next Steps

→ Continue to [Functions and Procedures](14_Functions_and_Procedures.md) to learn function calls.
