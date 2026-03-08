# 05: Memory Model

## Overview: The Virtual Address Space

Modern systems use **virtual memory**. Each program sees its own address space:

```
64-bit virtual address space:
┌────────────────────────────────────┐
│    0xFFFFFFFFFFFFFFFF (top)         │ Kernel space
├────────────────────────────────────┤
│                                    │
│     (Unused gap)                   │
│                                    │
├────────────────────────────────────┤
│                                    │
│         Heap (grows up)            │ ← malloc(), new
│                                    │
├────────────────────────────────────┤
│                                    │
│    Global/Static data              │ ← Global variables
│                                    │
├────────────────────────────────────┤
│                                    │
│         Code/Text                  │ ← Your program (read-only)
│                                    │
├────────────────────────────────────┤
│    0x00000000                      │ Lowest address
└────────────────────────────────────┘
```

## Key Memory Regions

### 1. Code Segment (.text)
```
- Contains: Your program instructions
- Permissions: Read-only, executable
- Size: Fixed at compile time
- Typical location: Lower addresses (after kernel area)
- Examples:
  .code section in Windows
  .text section in Linux
```

### 2. Initialized Data Segment (.data)
```
- Contains: Global variables that are initialized
- Permissions: Read-write
- Size: Known at compile time
- Examples:
  int global_var = 10;
  char greeting[] = "Hello";
```

### 3. Uninitialized Data Segment (.bss)
```
- Contains: Global variables without initialization (or = 0)
- Permissions: Read-write
- Size: Known at compile time, no file storage
- Space allocated at runtime
- Examples:
  int uninitialized_var;
  char buffer[1000];
```

**Note**: .bss (Block Started by Symbol) saves disk space—zeroed-out data doesn't need to be stored on disk.

### 4. Stack
```
- Contains: Local variables, function parameters, return addresses
- Direction: Grows downward (toward lower addresses)
- Permissions: Read-write
- Speed: Fast (cached)
- Size: Limited (typically 1-8 MB)

Stack layout (grows down):
┌─────────────────────┐
│    Local vars       │
│    Parameters       │ ← Function frame
│    Return address   │
│                     │
│         ...         │
└─────────────────────┘ ← RSP (Stack Pointer)
     (grows down)
```

### 5. Heap
```
- Contains: Dynamically allocated memory
- Direction: Grows upward (toward higher addresses)
- Permissions: Read-write
- Speed: Slower than stack
- Size: Limited by physical RAM

Heap layout (grows up):
┌─────────────────────┐ ← Program end (break)
│    Allocated        │
│                     │
│    Free space       │
│                     │
└─────────────────────┘ ← Heap start
     (grows up)
```

## Stack Operations

### Push (Decrement RSP, Store Data)
```nasm
PUSH RAX            ; Equivalent to:
                    ;   SUB RSP, 8
                    ;   MOV [RSP], RAX

Stack before:       Stack after:
┌──────┐            ┌──────┐
│  5   │  RSP=-16   │  5   │
├──────┤            ├──────┤
│      │            │ RAX  │  RSP=-24
│      │            ├──────┤
└──────┘            │      │
                    └──────┘
```

### Pop (Restore Data, Increment RSP)
```nasm
POP RAX             ; Equivalent to:
                    ;   MOV RAX, [RSP]
                    ;   ADD RSP, 8

Stack before:       Stack after:
┌──────┐            ┌──────┐
│  5   │            │  5   │  RSP=-16
├──────┤  RSP=-24   ├──────┤
│ VAL  │            │      │
│      │            │      │
└──────┘            └──────┘
```

## Stack Frame (Function)

```
     Caller's stack
     ┌─────────────┐
     │  Arg 3      │
     │  Arg 2      │
     │  Arg 1      │  ← Arguments (pushed by caller)
     ├─────────────┤
     │ Ret Addr    │  ← Address to return to (pushed by CALL)
     ├─────────────┤  ← RBP starts here after PUSH RBP
     │ Old RBP     │  ← Previous frame pointer (pushed by callee)
     ├─────────────┤
     │ Local var 1 │  ← Space for locals (allocated by callee)
     │ Local var 2 │
     │   ...       │  ← RSP points here
     └─────────────┘
```

**Stack frame setup (prolog):**
```nasm
PUSH RBP            ; Save old frame pointer
MOV RBP, RSP        ; Set up new frame pointer
SUB RSP, N          ; Allocate space for locals (N bytes)
```

**Stack frame cleanup (epilog):**
```nasm
MOV RSP, RBP        ; Restore stack pointer
POP RBP             ; Restore old frame pointer
RET                 ; Pop return address and jump
```

## Addressing Memory

Access memory using square brackets:

```nasm
MOV RAX, [RBX]              ; Address in RBX
MOV RAX, [RBX + 8]          ; Address in RBX, offset 8 bytes
MOV RAX, [RBX + RCX*4]      ; Indexed: RBX + RCX*4
MOV RAX, [RBX + RCX*8 + 16] ; Complex addressing
MOV RAX, 0x1234             ; Direct value (not from memory)
MOV RAX, [0x4000]           ; Address literal (rare in 64-bit)
```

## Alignment

**Addresses should align to data size** for efficiency:

```
1-byte data:    any address
2-byte data:    even addresses (0, 2, 4, 6, ...)
4-byte data:    addresses divisible by 4 (0, 4, 8, ...)
8-byte data:    addresses divisible by 8 (0, 8, 16, ...)
16-byte data:   addresses divisible by 16 (0, 16, 32, ...)
```

**Why?** Misaligned access is slow or causes exceptions:
```
Good:    0x1000 (divisible by 8) ✓
Bad:     0x1005 (not aligned)    ✗
```

## Memory Protection

Different memory regions have different permissions:

```
Code:  Read + Execute  (can't write to your own code at runtime)
Data:  Read + Write    (can modify global variables)
Stack: Read + Write    (can modify locals and parameters)
Heap:  Read + Write    (can modify allocated memory)
```

**Segmentation Fault**: Happens when you access memory you don't have permission for.

## Practical Memory Example

```nasm
; Global variables in data section
section .data
    counter: dd 0           ; 4 bytes, initialized to 0
    name: db "Alice", 0     ; String with null terminator

; Code
section .text
global main
main:
    ; Access global data
    MOV RAX, [rel counter]  ; Load counter value
    ADD RAX, 1
    MOV [rel counter], RAX  ; Store back
    
    ; Local variables (on stack)
    PUSH RBP
    MOV RBP, RSP
    SUB RSP, 16             ; Allocate 16 bytes for locals
    
    MOV QWORD [RBP - 8], 100    ; Local var 1
    MOV QWORD [RBP - 16], 200   ; Local var 2
    
    ; ... do stuff ...
    
    MOV RSP, RBP
    POP RBP
    RET
```

## Next Steps

→ Continue to [Data Types](06_Data_Types.md) to learn about different ways to organize data.
