# 14: Functions and Procedures

Functions are reusable blocks of code that can be called from multiple places.

## Basic Function Structure

```nasm
section .text
function_name:
    ; Prologue: Set up stack frame
    PUSH RBP
    MOV RBP, RSP
    SUB RSP, local_size     ; Allocate space for locals
    
    ; Function body
    
    ; Epilogue: Clean up and return
    MOV RSP, RBP
    POP RBP
    RET
```

## CALL Instruction

```nasm
CALL target
```

**Performs:**
1. Pushes the address of the next instruction (return address) onto the stack
2. Jumps to target

**Example:**
```nasm
CALL my_function        ; Call my_function
MOV RAX, 0             ; Return here after function ends
```

**Internally:**
```
Before CALL:            After CALL:
RSP points to ---+      RSP points to ---+
(something)       |       return addr     |
                  |       prev_RSP  ------+
```

## RET Instruction

```nasm
RET
```

**Performs:**
1. Pops the return address from the stack
2. Jumps to that address

**Example:**
```nasm
my_function:
    MOV RAX, 42
    RET            ; Jump back to caller
```

## Stack Frame (Function Prologue/Epilogue)

### Complete Function Template

```nasm
my_function:
    ; Prologue: Save old frame, create new frame
    PUSH RBP              ; Save old base pointer
    MOV RBP, RSP          ; RBP = current stack top
    SUB RSP, 32           ; Allocate 32 bytes for locals
    
    ; Save registers if needed (if you modify callee-saved)
    PUSH RBX
    PUSH R12
    
    ; Function body
    MOV RAX, 10
    MOV RBX, 20
    ADD RAX, RBX
    
    ; Restore registers
    POP R12
    POP RBX
    
    ; Epilogue: Clean up and return
    MOV RSP, RBP          ; Restore stack pointer
    POP RBP               ; Restore old base pointer
    RET
```

### Stack Layout During Function
```
Higher Addresses (top of stack)
        ┌─────────────────┐
        │  Arg 3 (if > 6) │
        │  Arg 2          │
        │  Arg 1          │
        ├─────────────────┤
        │  Return Addr    │  ← Pushed by CALL
        ├─────────────────┤
    RBP → Old RBP value  │  ← Pushed by PUSH RBP
        ├─────────────────┤
        │  Local var 1    │
        │  Local var 2    │
        │  ...            │
    RSP → Available space │
        └─────────────────┘
Lower Addresses
```

## Accessing Function Data

### Parameters
Parameters passed in registers (System V AMD64 ABI on Linux):

```nasm
my_function:
    ; RDI = first argument
    ; RSI = second argument
    ; RDX = third argument
    ; RCX = fourth argument
    ; R8 = fifth argument
    ; R9 = sixth argument
    
    PUSH RBP
    MOV RBP, RSP
    
    ; Use parameters
    MOV RAX, RDI        ; Get first argument
    ADD RAX, RSI        ; Add second argument
    
    MOV RSP, RBP
    POP RBP
    RET
```

### Local Variables
Allocate on stack:

```nasm
my_function:
    PUSH RBP
    MOV RBP, RSP
    SUB RSP, 16         ; Two 8-byte locals
    
    ; [RBP - 8]  = Local var 1
    ; [RBP - 16] = Local var 2
    
    MOV RAX, 100
    MOV [RBP - 8], RAX      ; Store in local 1
    MOV [RBP - 16], RAX     ; Store in local 2
    
    MOV RAX, [RBP - 8]      ; Load local 1
    
    MOV RSP, RBP
    POP RBP
    RET
```

## LEAVE Instruction

```nasm
LEAVE
```
Shorthand for:
```nasm
MOV RSP, RBP
POP RBP
```

**Simpler function:**
```nasm
my_function:
    PUSH RBP
    MOV RBP, RSP
    SUB RSP, 32
    
    ; Function body
    
    LEAVE       ; Replaces MOV RSP, RBP + POP RBP
    RET
```

## Return Values

### Integer Return
Return value goes in **RAX** (or RDX:RAX for 128-bit)

```nasm
add_numbers:
    ; RDI = a, RSI = b
    MOV RAX, RDI
    ADD RAX, RSI
    RET             ; RAX contains result

; Caller:
CALL add_numbers
; RAX now contains the result
```

### Return in Registers

```nasm
get_coordinates:
    ; Returns struct with x, y, z
    MOV RAX, 100    ; x in RAX
    MOV RDX, 200    ; y in RDX
    MOV RCX, 300    ; z in RCX
    RET

; Caller:
CALL get_coordinates
; RAX = x, RDX = y, RCX = z
```

## Recursive Functions

Functions can call themselves:

```nasm
factorial:
    ; RDI = n
    ; Return: RAX = n!
    
    PUSH RBP
    MOV RBP, RSP
    
    CMP RDI, 1          ; Base case: if n <= 1
    JLE base_case
    
    ; Recursive case: n! = n * (n-1)!
    MOV RAX, RDI        ; Save n
    DEC RDI             ; RDI = n - 1
    CALL factorial      ; RAX = (n-1)!
    IMUL RAX, [RBP + 16]   ; Hmm, need to save original n...
    
    JMP done
base_case:
    MOV RAX, 1          ; 1! = 1
done:
    LEAVE
    RET
```

**Better (save n):**
```nasm
factorial:
    ; RDI = n
    PUSH RBP
    MOV RBP, RSP
    PUSH RDI            ; Save n
    
    CMP RDI, 1
    JLE base_case
    
    MOV RAX, RDI
    DEC RDI
    CALL factorial      ; RAX = (n-1)!
    MOV RDI, [RBP - 8]  ; Restore n
    IMUL RAX, RDI       ; RAX = RAX * n
    JMP done
    
base_case:
    MOV RAX, 1
done:
    MOV RSP, RBP
    POP RBP
    RET
```

## Callee-Saved vs Caller-Saved

### Caller-Saved (Volatile)
Caller must save if needed:
```
RAX, RCX, RDX, RSI, RDI, R8-R11
```

Function can freely modify these.

### Callee-Saved (Non-volatile)
Function must save before modifying:
```
RBX, RBP, R12-R15, RSP
```

```nasm
my_function:
    ; If using RBX, save it first!
    PUSH RBX
    
    MOV RBX, RDI
    ; Do stuff with RBX
    
    POP RBX         ; Restore
    RET
```

## Calling C Library Functions

You can call C functions from assembly:

```nasm
extern printf

section .data
    fmt: db "Result: %d", 10, 0

section .text
global main

main:
    MOV RDI, [rel fmt]  ; First argument: format string
    MOV RSI, 42         ; Second argument: value
    CALL printf
    
    XOR EAX, EAX        ; Return 0
    RET
```

Compile and link:
```bash
nasm -felf64 prog.asm -o prog.o
gcc prog.o -o prog
```

## Function Call Overhead

Modern CPUs optimize function calls:
- Inline small functions (avoid call overhead)
- Use leaf functions (no nested calls) for speed

## Next Steps

→ Continue to [Calling Conventions](15_Calling_Conventions.md) for different systems.
