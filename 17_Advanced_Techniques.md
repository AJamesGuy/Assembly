# 17: Advanced Techniques

Optimization and advanced CPU features for performance-critical code.

## SIMD (Single Instruction, Multiple Data)

Execute the same operation on multiple data elements simultaneously.

### SSE (Streaming SIMD Extensions)

**XMM Registers:** 16 x 128-bit registers (XMM0-XMM15)

Each holds:
- 4 x 32-bit floats or integers
- 2 x 64-bit doubles or integers
- 16 x 8-bit integers

### SIMD Instruction Examples

```nasm
; Load 128-bit from memory
MOVDQA XMM0, [data]         ; Move aligned packed doubles
MOVDQU XMM0, [data]         ; Move unaligned packed doubles

; Arithmetic (operates on all elements)
PADDD XMM0, XMM1            ; Add 4 x 32-bit integers
PADDQ XMM0, XMM1            ; Add 2 x 64-bit integers
PADDD XMM0, [memory]        ; Add from memory

PSUBD XMM0, XMM1            ; Subtract packed dwords
PMULLD XMM0, XMM1           ; Multiply packed dwords
```

### Floating-Point SIMD
```nasm
; Single precision (4 x float)
ADDPS XMM0, XMM1            ; Add 4 x 32-bit floats
MULPS XMM0, XMM1            ; Multiply 4 x 32-bit floats
DIVPS XMM0, XMM1            ; Divide

; Double precision (2 x double)
ADDPD XMM0, XMM1            ; Add 2 x 64-bit doubles
MULPD XMM0, XMM1
```

### Example: Add 4 Numbers at Once
```nasm
section .data
    ; 4 x 32-bit integers
    a: dd 1, 2, 3, 4
    b: dd 10, 20, 30, 40

section .text
global main

main:
    MOVDQA XMM0, [rel a]     ; XMM0 = [1, 2, 3, 4]
    MOVDQA XMM1, [rel b]     ; XMM1 = [10, 20, 30, 40]
    PADDD XMM0, XMM1         ; XMM0 = [11, 22, 33, 44]
    
    ; Results in XMM0
    RET
```

### AVX (Advanced Vector Extensions)

**YMM Registers:** 16 x 256-bit registers (YMM0-YMM15)

Each holds:
- 8 x 32-bit values
- 4 x 64-bit values

```nasm
; Load 256-bit
VMOVDQA YMM0, [data]        ; Move 4 x 64-bit integers

; Arithmetic (operates on all elements)
VPADDQ YMM0, YMM1, YMM2     ; YMM0 = YMM1 + YMM2 (4 x 64-bit)
VPMULLD YMM0, YMM1, YMM2    ; YMM0 = YMM1 * YMM2 (8 x 32-bit)
```

3-operand format: `OPERATION dst, src1, src2`

### AVX-512
**ZMM Registers:** 32 x 512-bit registers (ZMM0-ZMM31)

- 8 x 64-bit doubles
- 16 x 32-bit floats
- Masked operations (OPMASK registers K0-K7)

```nasm
VPADDQ ZMM0, ZMM1, ZMM2    ; Add 8 x 64-bit integers
VPAVGB ZMM0{K1}, ZMM1, ZMM2 ; Average with mask K1
```

## Memory Optimization

### Alignment
Align data for faster access:

```nasm
section .data align=16
    aligned_data: dq 1, 2, 3, 4    ; 16-byte aligned
```

**Assembly:Organize small data:** Cache line = 64 bytes

```nasm
section .data align=64
    hot_data:   dq 1
    more_data:  dq 2
                ; ... fill to 64 bytes total
```

### Prefetch
Tell CPU to load data into cache:

```nasm
PREFETCHT0 [RBX]        ; Prefetch for temporal locality
PREFETCHT1 [RBX]        ; Prefetch for less temporal
PREFETCHT2 [RBX]        ; Prefetch for minimal temporal
PREFETCHNTA [RBX]       ; Prefetch non-temporal
```

## Instruction-Level Parallelism

Modern CPUs execute multiple instructions in parallel.

**Bad (chain of dependencies):**
```nasm
MOV RAX, [RBX]          ; Load (slow)
ADD RCX, RAX            ; Depends on RAX
ADD RDX, RCX            ; Depends on RCX
```

**Good (independent instructions):**
```nasm
MOV RAX, [RBX]          ; Load A (slow)
MOV R10, [RCX]          ; Can execute in parallel!
MOV R11, [RDX]          ; Can execute in parallel!
ADD RAX, R10
ADD RAX, R11
```

## Bit Manipulation Tips

### Count Set Bits
```nasm
; Popcount (population count)
POPCNT RAX, [value]     ; RAX = number of 1 bits
```

### Find Bit Position
```nasm
; Bit scan forward (find lowest set bit)
BSF RAX, RBX            ; RAX = position of lowest 1 bit
                        ; ZF = 1 if RBX is zero

; Bit scan reverse (find highest set bit)
BSR RAX, RBX            ; RAX = position of highest 1 bit
```

### Bit Test
```nasm
; Test if bit is set
BT RAX, RBX             ; Set CF based on bit RBX of RAX
JC bit_set

; Test and set/clear/complement
BTS RAX, RBX            ; Set bit
BTR RAX, RBX            ; Clear bit
BTC RAX, RBX            ; Complement (toggle)
```

## Cryptography Instructions (AES-NI)

Hardware acceleration for AES encryption:

```nasm
AESENC XMM1, XMM2       ; Encrypt round
AESENCLAST XMM1, XMM2   ; Final encrypt round
AESDEC XMM1, XMM2       ; Decrypt round
```

## Branch Prediction Hints

### Expect Taken
```nasm
; Mark branch as likely taken
CMP RAX, RBX
JE likely_equal         ; Assuming this will likely jump
```

### Expect Not Taken
```nasm
JNE .unlikely_branch
; ... common path ...
.unlikely_branch:
    ; Unlikely code
```

## Transactional Synchronization Extensions (TSX)

Lock-free synchronization:

```nasm
XBEGIN .abort_handler   ; Start transaction
    MOV [shared], RAX    ; Speculative write
XEND                    ; Commit if successful

.abort_handler:
    ; Fallback (transaction aborted)
```

## Code Cache Optimization

### Instruction Cache
Organize code for cache efficiency:

1. **Put hot code together** (frequently used branches)
2. **Reduce code size** (fewer cache misses)
3. **Avoid huge functions** (spills from cache)

### False Sharing
Avoid when using SIMD or threading:

```nasm
; Bad: Variables share cache line
value1: dq 0
value2: dq 0        ; Might be same cache line!

; Good: Pad to separate cache lines
value1: dq 0
        alignb 64   ; Move to next cache line
value2: dq 0
```

## Performance Counters

Measure actual performance (requires perf tools):

```bash
# Count cache misses
perf stat -e cache-misses,cache-references ./program

# Record detailed profile
perf record ./program
perf report
```

## Compiler Barriers

Prevent compiler optimizations that change semantics:

```nasm
; This is assembly—no compiler optimizations!
; But when calling C functions:
```

In C: `asm volatile("" ::: "memory");`

## Next Steps

→ Continue to [Debugging](18_Debugging.md) to learn debugging techniques.
