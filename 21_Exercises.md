# 21: Exercises and Practice Problems

Practice problems organized by difficulty and topic.

## Part 1: Fundamentals

### Exercise 1.1: Register Sizing (Beginner)
**Topic:** Registers

What is the output of this code?
```nasm
MOV RAX, 0xFF
MOV BYTE [memory], AL
MOV BYTE [memory+1], AH

; If you load [memory] and [memory+1] as bytes, what do you see?
```

**Answer:** AL = 0xFF (255), AH = 0x00 (0)

---

### Exercise 1.2: Sign Extension (Beginner)
**Topic:** Number Systems, Data Types

```nasm
MOV AL, 0xFF        ; 255 unsigned, -1 signed
MOVZX EAX, AL       ; Zero extend to 32-bit
; What is EAX?

MOVSX EAX, AL       ; Sign extend to 32-bit
; What is EAX now?
```

**Answer:** 
- MOVZX: EAX = 0x000000FF (255)
- MOVSX: EAX = 0xFFFFFFFF (-1 in signed 32-bit)

---

### Exercise 1.3: Addressing Mode (Beginner)
**Topic:** Addressing Modes

Given: RBX = 0x1000, RCX = 2

```nasm
MOV RAX, [RBX + RCX*8]
```

What is the effective address being accessed?

**Answer:** 0x1000 + (2 * 8) = 0x1010

---

## Part 2: Instructions and Operations

### Exercise 2.1: Arithmetic (Beginner)
**Topic:** Arithmetic Instructions

Write assembly to calculate: `result = (10 + 5) * 2 - 3`

```nasm
; Write your solution here
```

**Solution:**
```nasm
MOV RAX, 10
ADD RAX, 5          ; RAX = 15
IMUL RAX, 2         ; RAX = 30
SUB RAX, 3          ; RAX = 27
; RAX contains result
```

---

### Exercise 2.2: Logical Operations (Beginner)
**Topic:** Logical Instructions

What are the values after each operation?

```nasm
MOV RAX, 0b1100
MOV RBX, 0b1010

AND RAX, RBX        ; RAX = ?
OR RAX, RBX         ; RAX = ?
XOR RAX, RBX        ; RAX = ?
```

**Answer:**
- AND: 0b1000 (8)
- OR: 0b1110 (14)
- XOR: 0b0110 (6)

---

### Exercise 2.3: Bit Shifting (Intermediate)
**Topic:** Logical Instructions

Implement multiplication by 5 using only bit shifts and addition (no IMUL):

```nasm
; Input: RAX = number
; Output: RAX = number * 5
multiply_by_5:
    ; Your solution
    RET
```

**Hint:** 5 = 4 + 1 = 2² + 2⁰

**Solution:**
```nasm
multiply_by_5:
    MOV RBX, RAX
    SHL RAX, 2          ; RAX = RAX * 4
    ADD RAX, RBX        ; RAX = RAX + original = RAX*4 + RAX = RAX*5
    RET
```

---

### Exercise 2.4: Flags and Comparisons (Intermediate)
**Topic:** Comparison and Jumps

Implement `absolute_value`:

```nasm
; Input: RDI = signed number
; Output: RAX = absolute value
absolute_value:
    MOV RAX, RDI
    ; Your solution
    RET
```

**Solution:**
```nasm
absolute_value:
    MOV RAX, RDI
    TEST RAX, RAX       ; Set flags
    JNS done            ; Jump if positive (sign flag not set)
    NEG RAX             ; Negate if negative
done:
    RET
```

---

## Part 3: Control Flow

### Exercise 3.1: Simple Loop (Beginner)
**Topic:** Loops

Write a loop that sums numbers 1 to 10:

```nasm
global sum_to_10

sum_to_10:
    ; Calculate 1+2+3+...+10
    ; Return result in RAX
    RET
```

**Solution:**
```nasm
sum_to_10:
    MOV RAX, 0          ; sum = 0
    MOV RCX, 1          ; i = 1
loop:
    ADD RAX, RCX        ; sum += i
    INC RCX
    CMP RCX, 11         ; i < 11?
    JL loop
    RET                 ; RAX = 55
```

---

### Exercise 3.2: Find Element in Array (Intermediate)
**Topic:** Loops, Addressing Modes

```nasm
; RDI = pointer to array of 8-byte integers
; RSI = count of elements
; RDX = value to find
; Return: RAX = index (or -1 if not found)
find_element:
    ; Your solution
    RET
```

**Solution:**
```nasm
find_element:
    MOV RCX, 0          ; index = 0
loop:
    CMP RCX, RSI        ; index < count?
    JGE not_found
    
    MOV RAX, [RDI + RCX*8]  ; Load array[index]
    CMP RAX, RDX            ; Compare with target
    JE found
    
    INC RCX
    JMP loop
    
found:
    MOV RAX, RCX        ; Return index
    RET
    
not_found:
    MOV RAX, -1
    RET
```

---

### Exercise 3.3: Nested Loops (Intermediate)
**Topic:** Loops

Count how many pairs of elements sum to a target:

```nasm
; RDI = array pointer
; RSI = array count
; RDX = target sum
; Return RAX = number of pairs (i, j) where array[i] + array[j] == target
count_pairs:
    ; Your solution
    RET
```

**Solution:**
```nasm
count_pairs:
    PUSH RBP
    MOV RBP, RSP
    PUSH RBX
    PUSH R12
    
    XOR RAX, RAX        ; count = 0
    XOR RBX, RBX        ; i = 0
    MOV R12, RDX        ; R12 = target
    
outer_loop:
    CMP RBX, RSI
    JGE done
    
    MOV RCX, RBX
    INC RCX             ; j = i + 1
    
inner_loop:
    CMP RCX, RSI
    JGE next_i
    
    MOV R8, [RDI + RBX*8]
    MOV R9, [RDI + RCX*8]
    ADD R8, R9
    CMP R8, R12
    JNE skip_count
    INC RAX
    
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

---

## Part 4: Functions

### Exercise 4.1: Simple Function (Beginner)
**Topic:** Functions and Procedures

```nasm
; Implement min(a, b) - return smaller value
; RDI = a, RSI = b
; Return: RAX = min(a, b)
min_function:
    ; Your solution
    RET
```

**Solution:**
```nasm
min_function:
    MOV RAX, RDI        ; RAX = a
    CMP RAX, RSI        ; Compare a with b
    JLE done            ; If a <= b, return a
    MOV RAX, RSI        ; Otherwise return b
done:
    RET
```

---

### Exercise 4.2: Recursive Function (Intermediate)
**Topic:** Functions, Recursion

```nasm
; Implement Fibonacci: fib(n)
; RDI = n
; Return: RAX = fibonacci number
fibonacci:
    ; Base cases: fib(0)=0, fib(1)=1
    ; Recursive: fib(n) = fib(n-1) + fib(n-2)
    RET
```

**Solution:**
```nasm
fibonacci:
    CMP RDI, 2          ; if n < 2
    JL base_case
    
    PUSH RBP
    MOV RBP, RSP
    PUSH RDI
    
    MOV RAX, RDI
    DEC RDI
    CALL fibonacci      ; RAX = fib(n-1)
    MOV R8, RAX
    
    MOV RDI, [RBP-8]
    SUB RDI, 2
    CALL fibonacci      ; RAX = fib(n-2)
    
    ADD RAX, R8         ; RAX = fib(n-1) + fib(n-2)
    
    POP RDI
    POP RBP
    RET
    
base_case:
    MOV RAX, RDI        ; fib(0)=0, fib(1)=1
    RET
```

---

### Exercise 4.3: Multi-Argument Function (Intermediate)
**Topic:** Functions, Calling Conventions

```nasm
; Implement max of 3 values
; RDI = a, RSI = b, RDX = c
; Return: RAX = max(a, b, c)
max_three:
    ; Your solution
    RET
```

**Solution:**
```nasm
max_three:
    MOV RAX, RDI        ; max = a
    CMP RAX, RSI
    JGE skip1
    MOV RAX, RSI        ; max = b
skip1:
    CMP RAX, RDX
    JGE skip2
    MOV RAX, RDX        ; max = c
skip2:
    RET
```

---

## Part 5: Advanced Challenges

### Exercise 5.1: String Functions (Intermediate)
**Topic:** Memory, Loops

```nasm
; Implement string reverse
; RDI = source string
; RSI = destination (output)
; Reverse the string in-place or to destination
string_reverse:
    ; Your solution
    RET
```

**Solution:**
```nasm
string_reverse:
    PUSH RBP
    MOV RBP, RSP
    PUSH RBX
    PUSH RCX
    
    ; First, find length
    MOV RBX, RDI
    XOR RCX, RCX
find_length:
    CMP BYTE [RBX + RCX], 0
    JE length_found
    INC RCX
    JMP find_length
    
length_found:
    ; RCX = length
    ; Copy reversed
    XOR RBX, RBX        ; index = 0
reverse_loop:
    CMP RBX, RCX
    JGE reverse_done
    
    MOV AL, [RDI + RCX - 1]     ; Get from end
    MOV [RSI + RBX], AL         ; Store at beginning
    
    DEC RCX
    INC RBX
    JMP reverse_loop
    
reverse_done:
    MOV BYTE [RSI + RBX], 0     ; Null terminate
    
    POP RCX
    POP RBX
    POP RBP
    RET
```

---

### Exercise 5.2: Sorting (Advanced)
**Topic:** Loops, Comparisons, Arrays

```nasm
; Implement bubble sort
; RDI = array pointer (8-byte integers)
; RSI = count
; Sort in ascending order
bubble_sort:
    ; Your solution
    RET
```

**Hint:** Use nested loops. Outer loop: n times. Inner loop: compare adjacent elements.

**Solution:**
```nasm
bubble_sort:
    PUSH RBP
    MOV RBP, RSP
    PUSH RBX
    PUSH RCX
    PUSH RDX
    
    TEST RSI, RSI
    JZ done
    
    MOV RBX, 0          ; i = 0
outer:
    CMP RBX, RSI
    JGE done
    
    MOV RCX, 0          ; j = 0
inner:
    MOV RDX, RSI
    DEC RDX
    SUB RDX, RBX        ; inner limit = count - 1 - i
    CMP RCX, RDX
    JGE next_outer
    
    ; Compare array[j] and array[j+1]
    MOV RAX, [RDI + RCX*8]
    MOV R8, [RDI + RCX*8 + 8]
    CMP RAX, R8
    JLE no_swap
    
    ; Swap
    MOV [RDI + RCX*8], R8
    MOV [RDI + RCX*8 + 8], RAX
    
no_swap:
    INC RCX
    JMP inner
    
next_outer:
    INC RBX
    JMP outer
    
done:
    POP RDX
    POP RCX
    POP RBX
    POP RBP
    RET
```

---

### Exercise 5.3: Fast Operations with SIMD (Advanced)
**Topic:** Advanced Techniques, SIMD

```nasm
; Add two 128-bit arrays element-wise using SIMD
; RDI = array A (aligned)
; RSI = array B (aligned)
; RDX = count (number of 128-bit elements)
; Output stored in array A
simd_add:
    ; Your solution using XMM registers
    RET
```

**Solution:**
```nasm
simd_add:
    TEST RDX, RDX
    JZ done
    
    MOV RCX, 0
loop:
    CMP RCX, RDX
    JGE done
    
    MOVDQA XMM0, [RDI + RCX*16]     ; Load 2 qwords from A
    MOVDQA XMM1, [RSI + RCX*16]     ; Load 2 qwords from B
    PADDQ XMM0, XMM1                ; Add (2 x 64-bit)
    MOVDQA [RDI + RCX*16], XMM0     ; Store back
    
    INC RCX
    JMP loop
    
done:
    RET
```

---

## Part 6: Programming Challenges

### Challenge 1: Greatest Common Divisor (Intermediate)
Write a function that calculates GCD using Euclidean algorithm.

```nasm
; RDI = a, RSI = b
; Return: RAX = gcd(a, b)
gcd:
    RET
```

---

### Challenge 2: Prime Number Checker (Intermediate)
Write a function to check if a number is prime.

```nasm
; RDI = number to check
; Return: RAX = 1 if prime, 0 if not
is_prime:
    RET
```

---

### Challenge 3: Array Intersection (Intermediate)
Given two sorted arrays, find common elements.

```nasm
; RDI = array A, RSI = count A
; RDX = array B, RCX = count B
; R8 = output array
; Return: RAX = count of common elements
array_intersection:
    RET
```

---

### Challenge 4: Pattern Matching (Advanced)
Implement a simple pattern match function.

```nasm
; RDI = text, RSI = pattern
; Return: RAX = index of first match or -1
simple_strfind:
    RET
```

---

## Part 7: Optimization Challenges

### Optimization 1: Fastest Sum
Optimize the array sum function for maximum speed.

```nasm
; RDI = array, RSI = count
; Return: RAX = sum
fast_sum:
    RET
```

**Hints:**
- Use multiple accumulators to avoid dependencies
- Unroll loops
- Use SIMD

---

### Optimization 2: Cache-Friendly Access
Optimize data access for cache efficiency.

```nasm
; Transpose a matrix efficiently
; RDI = input matrix (row-major)
; RSI = output matrix
; RDX = rows, RCX = cols
matrix_transpose:
    RET
```

---

## Testing Your Solutions

Create a C test harness:

```c
#include <stdio.h>

extern long sum_to_10();
extern long min_function(long a, long b);
extern long find_element(long *arr, long count, long target);

int main() {
    printf("sum_to_10() = %ld (expected 55)\n", sum_to_10());
    printf("min(10, 20) = %ld (expected 10)\n", min_function(10, 20));
    
    long arr[] = {10, 20, 30, 40, 50};
    printf("find_element(arr, 5, 30) = %ld (expected 2)\n", 
           find_element(arr, 5, 30));
    
    return 0;
}
```

Compile and test:
```bash
nasm -felf64 solution.asm -o solution.o
gcc solution.o test.c -o test
./test
```
