# 15: Calling Conventions

**Calling conventions** are agreements about how functions receive arguments and return values.

## System V AMD64 ABI (Unix/Linux/BSD/macOS)

Standard for 64-bit Unix systems.

### Argument Passing (Integers)
```
1st arg:  RDI
2nd arg:  RSI
3rd arg:  RDX
4th arg:  RCX
5th arg:  R8
6th arg:  R9
7+ args:  Stack (pushed right-to-left)
```

### Floating-Point Arguments
```
1st float: XMM0
2nd float: XMM1
...
8th float: XMM7
```

### Return Value
```
Integer result:  RAX (or RDX:RAX for 128-bit)
Float result:    XMM0 (or XMM0/XMM1 for larger)
```

### Preserved (Callee-Saved)
These must be restored:
```
RBX, RBP, R12, R13, R14, R15, RSP
```

Function must save/restore these if modified.

### Not Preserved (Caller-Saved)
Can be freely modified:
```
RAX, RCX, RDX, RSI, RDI, R8, R9, R10, R11
```

Caller must save if needed.

### Example: add(a, b)
```nasm
global add
add:
    MOV RAX, RDI        ; RAX = a (first arg)
    ADD RAX, RSI        ; RAX = a + b (second arg)
    RET                 ; Result in RAX
```

**Caller:**
```nasm
MOV RDI, 10
MOV RSI, 20
CALL add
; RAX = 30
```

## Microsoft x64 Calling Convention (Windows)

Used on Windows 64-bit.

### Argument Passing (Integers)
```
1st arg:  RCX
2nd arg:  RDX
3rd arg:  R8
4th arg:  R9
5+ args:  Stack (right-to-left)
```

### Return Value
```
RAX (or RDX:RAX for 128-bit)
```

### Preserved (Callee-Saved)
```
RBX, RBP, RDI, RSI, R12-R15, RSP, XMM6-XMM15
```

### Not Preserved (Caller-Saved)
```
RAX, RCX, RDX, R8, R9, R10, R11, XMM0-XMM5
```

### Stack Alignment
Requires 16-byte RSP alignment **before CALL**.

### Example: add(a, b) on Windows
```nasm
global add
add:
    MOV RAX, RCX        ; RAX = a (first arg)
    ADD RAX, RDX        ; RAX = a + b (second arg)
    RET                 ; Result in RAX
```

## 32-bit cdecl (32-bit C Calling Convention)

Historical, but still used in some 32-bit code.

### Argument Passing
```
All arguments on stack (pushed right-to-left)
Caller cleans up stack after call
```

### Example:
```nasm
PUSH arg2
PUSH arg1
CALL function
ADD ESP, 8              ; Caller cleans up 2 arguments
```

### Return Value
```
EAX (or EDX:EAX for 64-bit)
```

### Preserved
```
EBX, EBP, ESI, EDI
```

## Comparison Table

| Convention | OS | 1st Arg | 2nd Arg | 3rd Arg | Return | Callee-save |
|---|---|---|---|---|---|---|
| System V x64 | Unix/Linux | RDI | RSI | RDX | RAX | RBX, RBP, R12-15 |
| Microsoft x64 | Windows | RCX | RDX | R8 | RAX | RBX, RBP, RDI, RSI, R12-15 |
| cdecl (32) | Old | Stack | Stack | Stack | EAX | EBX, EBP, ESI, EDI |

## Function Prologue/Epilogue by Convention

### System V (Unix)
```nasm
my_func:
    PUSH RBP            ; Save RBP (must restore)
    MOV RBP, RSP
    SUB RSP, 32         ; Allocate locals
    
    ; Body
    ; Can use RDI, RSI, RDX, RCX, R8, R9 (arguments)
    ; Must preserve RBX, R12-R15, RBP
    
    LEAVE
    RET
```

### Microsoft x64 (Windows)
```nasm
my_func:
    PUSH RBP            ; Save RBP
    MOV RBP, RSP
    SUB RSP, 32
    ; Must preserve RBX, RDI, RSI, R12-R15, RBP
    
    ; Body
    ; RCX, RDX, R8, R9 = arguments
    
    LEAVE
    RET
```

## Variadic Functions (Variable Arguments)

### System V Example: printf(fmt, ...)
```nasm
extern printf

section .data
    fmt: db "Values: %d, %d, %d", 10, 0

section .text
global main

main:
    MOV RDI, [rel fmt]  ; Format string (RDI = 1st arg)
    MOV RSI, 10         ; 2nd arg
    MOV RDX, 20         ; 3rd arg
    MOV RCX, 30         ; 4th arg
    XOR EAX, EAX        ; # of floating-point args (0 in this case)
    CALL printf
    RET
```

**Note:** XOR EAX, EAX tells printf there are no floating-point arguments.

## Interfacing with Different Languages

### Calling C from Assembly
```nasm
extern c_function

section .text
    CALL c_function     ; Must follow C's calling convention
```

### Calling Assembly from C
```c
extern void asm_function(int a, int b);

int main() {
    asm_function(10, 20);  // Calls your assembly
    return 0;
}
```

Assembly must follow the calling convention C expects!

## Stack Alignment Issues

### System V: RSP must be 16-byte aligned *before* CALL
```nasm
CALL target
; After CALL, RSP is misaligned by 8 bytes (due to return address)
; Inside function, RSP-8 is 16-byte aligned
```

### Windows: RSP must be 16-byte aligned *before* SUB RSP
```nasm
MOV RBP, RSP  ; Align RSP before SUB if needed
SUB RSP, 0x20  ; MUST be 16-byte aligned (0x20 = 32)
```

## Common Mistakes

### ❌ Not saving callee-saved registers
```nasm
bad_function:
    MOV RBX, 100        ; RBX is callee-saved!
    RET                 ; Caller might expect old RBX
```

### ❌ Wrong argument order
```nasm
; Trying to call printf with wrong order
MOV RDI, 10             ; Wrong! Should be format string
MOV RSI, [rel fmt]
CALL printf
```

### ✓ Correct
```nasm
MOV RDI, [rel fmt]      ; 1st arg: format string
MOV RSI, 10             ; 2nd arg: value
CALL printf
```

### ❌ Not cleaning up stack (cdecl)
```nasm
; cdecl: Caller must clean
PUSH arg2
PUSH arg1
CALL function
; Missing: ADD ESP, 8
```

## Wrapper Functions

Sometimes you need to convert between conventions:

```nasm
; Wrapper from System V to Windows convention
global sysv_function
sysv_function:
    ; Arguments came in: RDI, RSI, RDX, RCX, ...
    ; Windows expects: RCX, RDX, R8, R9, ...
    
    PUSH RBP
    MOV RBP, RSP
    
    MOV RCX, RDI        ; Copy RDI → RCX
    MOV RDX, RSI        ; Copy RSI → RDX
    MOV R8, RDX         ; Copy RDX → R8
    MOV R9, RCX         ; Copy RCX → R9
    
    ; Keep further args on stack as-is
    
    CALL windows_function
    
    POP RBP
    RET
```

## Next Steps

→ Continue to [Interrupts and System Calls](16_Interrupts_and_System_Calls.md) for system interaction.
