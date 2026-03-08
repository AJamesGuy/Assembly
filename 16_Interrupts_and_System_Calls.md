# 16: Interrupts and System Calls

How assembly programs interact with the operating system and hardware.

## System Calls (Linux x86-64)

**System calls** are the interface between user programs and the kernel.

### SYSCALL Instruction

```nasm
SYSCALL
```

Transfers control to kernel with function specified in RAX.

### Linux x86-64 System Call ABI

```
RAX = System call number
RDI = 1st argument
RSI = 2nd argument
RDX = 3rd argument
RCX = 4th argument (note: different from user calling convention!)
R8  = 5th argument
R9  = 6th argument

Returns: RAX = return value (negative = error)
```

⚠️ **Note:** System call numbers differ between architectures!

### Common System Calls (Linux x86-64)

```
0   read        (fd, buf, count)
1   write       (fd, buf, count)
2   open        (filename, flags, mode)
3   close       (fd)
4   stat        (filename, statbuf)
...
59  execve      (filename, argv, envp)
60  exit        (code)
...
```

See `/usr/include/asm-x86_64/unistd.h` for complete list.

### Example: Exit Program
```nasm
section .text
global _start

_start:
    MOV RAX, 60         ; exit system call
    MOV RDI, 0          ; Exit code 0
    SYSCALL
```

Compile bare-metal:
```bash
nasm -felf64 prog.asm -o prog.o
ld prog.o -o prog
./prog
echo $?  # Check exit code
```

### Example: Write to stdout
```nasm
section .data
    msg: db "Hello, World!", 10  ; 10 = newline
    msg_len: equ $ - msg

section .text
global _start

_start:
    MOV RAX, 1          ; write system call
    MOV RDI, 1          ; File descriptor 1 = stdout
    MOV RSI, [rel msg]  ; Buffer
    MOV RDX, msg_len    ; Count
    SYSCALL
    
    ; Exit
    MOV RAX, 60
    XOR RDI, RDI
    SYSCALL
```

### Example: Read from stdin
```nasm
section .bss
    buf: resb 256

section .text
global _start

_start:
    MOV RAX, 0          ; read system call
    MOV RDI, 0          ; File descriptor 0 = stdin
    MOV RSI, [rel buf]  ; Buffer
    MOV RDX, 256        ; Max count
    SYSCALL
    ; RAX now contains number of bytes read
    
    ; Exit
    MOV RAX, 60
    XOR RDI, RDI
    SYSCALL
```

## Invalid Instruction: SYSENTER vs SYSCALL

**Older method (32-bit or older CPUs):**
```nasm
SYSENTER            ; Ring 3 → Ring 0 transition
```

**Modern (64-bit):**
```nasm
SYSCALL             ; Optimized system call
```

Always use SYSCALL for x86-64.

## Macros for System Calls

Define macros for readability:

```nasm
%macro write 2
    MOV RAX, 1      ; write syscall
    MOV RDI, 1      ; stdout
    MOV RSI, %1     ; buffer
    MOV RDX, %2     ; count
    SYSCALL
%endmacro

section .data
    msg: db "Test", 10

section .text
global _start
_start:
    write msg, 5    ; Use macro
```

## Errors from System Calls

System calls return errors as negative values in RAX:

```nasm
MOV RAX, 2          ; open()
MOV RDI, [rel filename]
MOV RSI, 0          ; flags
MOV RDX, 0644o      ; mode
SYSCALL

CMP RAX, 0          ; Check for error
JL error
; File descriptor in RAX
JMP done

error:
    ; RAX contains negative error code
    NEG RAX         ; Make positive
    ; -2 = ENOENT (file not found)
done:
```

## Interrupts vs System Calls

### Hardware Interrupts
- Triggered by **hardware events** (keyboard, timer, network)
- Handled by **OS interrupt handlers**
- Usually not directly accessible from user code
- Protected by CPU privilege levels

### Software Interrupts
- **INT instruction** (older, slower)
- Being phased out in favor of SYSCALL
- Example: `INT 0x80` (old system call)

### System Calls
- **SYSCALL instruction** (modern, fast)
- Standard way to call kernel functions
- Optimized for performance

## Example: File Handling

```nasm
; open("test.txt", O_RDONLY, 0)
MOV RAX, 2              ; open syscall
MOV RDI, [rel filename]
MOV RSI, 0              ; O_RDONLY
XOR RDX, RDX
SYSCALL
; File descriptor in RAX (or error)

; read(fd, buf, 256)
MOV R10, RAX            ; Save fd in R10
MOV RAX, 0              ; read syscall
MOV RDI, R10            ; fd
MOV RSI, [rel buf]
MOV RDX, 256
SYSCALL
; Bytes read in RAX

; close(fd)
MOV RAX, 3              ; close syscall
MOV RDI, R10            ; fd
SYSCALL
```

## Linking with libc

Most programs use **libc** (C standard library) for system calls:

```nasm
extern write

section .data
    msg: db "Hello", 10
    msg_len: equ $ - msg

section .text
global main

main:
    MOV RDI, 1          ; stdout
    LEA RSI, [rel msg]
    MOV RDX, msg_len
    CALL write          ; Call write() function
    
    XOR EAX, EAX        ; Return 0
    RET
```

Compile:
```bash
nasm -felf64 prog.asm -o prog.o
gcc prog.o -o prog
```

**Advantages:**
- Portable across OSes and architectures
- Better error handling
- Integrated with C library

## Comparing Methods

### Pure System Calls (Portable to bare-metal)
```nasm
MOV RAX, 1
MOV RDI, 1
MOV RSI, [rel msg]
MOV RDX, len
SYSCALL
```
Pros: Smaller, no dependencies
Cons: OS-specific, must handle directly

### Using libc Wrapper
```nasm
MOV RDI, 1
LEA RSI, [rel msg]
MOV RDX, len
CALL write
```
Pros: Portable, standard error handling
Cons: Slightly larger, requires libc

## Next Steps

→ Continue to [Advanced Techniques](17_Advanced_Techniques.md) for optimization and SIMD.
