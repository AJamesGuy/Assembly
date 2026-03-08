# 18: Debugging Assembly

Tools and techniques for debugging assembly code.

## GDB (GNU Debugger)

Most powerful debugger for assembly.

### Compile for Debugging
```bash
nasm -g -felf64 prog.asm -o prog.o     # -g for debug info
gcc prog.o -o prog
gdb ./prog
```

### GDB Basic Commands

```gdb
(gdb) run                       # Start program
(gdb) break main                # Set breakpoint at main
(gdb) break *0x401000          # Set breakpoint at address
(gdb) continue                  # Continue execution
(gdb) next                      # Step to next line (skip calls)
(gdb) step                      # Step into function
(gdb) stepi                     # Step one instruction
```

### Inspecting State

```gdb
(gdb) register read             # Show all registers
(gdb) register read rax         # Show RAX
(gdb) print $rax                # Print RAX value
(gdb) x/10x $rsp                # Examine 10 hex values at RSP

(gdb) x/16bx $rsp               # 16 bytes at RSP
(gdb) x/10i $rip                # 10 instructions at RIP

(gdb) disassemble main          # Disassemble function
(gdb) disassemble /r            # Show hex opcodes too
```

### Setting Breakpoints

```gdb
(gdb) breakpoint set *main
(gdb) breakpoint set *0x401000
(gdb) conditional breakpoint set *main if $rax == 5
(gdb) breakpoint list
(gdb) breakpoint delete 1
```

### Examining Memory

```gdb
(gdb) x/20x 0x7fffffffde00        # 20 hex words at address
(gdb) x/20b 0x7fffffffde00        # 20 bytes
(gdb) x/20s 0x7fffffffde00        # 20 strings
(gdb) set print pretty on          # Better formatting
```

### Useful GDB Commands

```gdb
(gdb) info registers            # All registers
(gdb) info frame                # Current stack frame
(gdb) backtrace                 # Call stack
(gdb) where                     # Same as backtrace

(gdb) watch $rax == 10          # Break when condition true
(gdb) catch syscall write       # Break on system call

(gdb) record                    # Record execution (can go backwards!)
(gdb) reverse-continue
```

### GDB Script
Create script file (e.g., `cmds.gdb`):
```gdb
break main
run
register read
x/10x $rsp
continue
```

Run with:
```bash
gdb -x cmds.gdb ./prog
```

## LLDB (LLVM Debugger)

Alternative on macOS/Linux:

```bash
lldb ./prog
(lldb) break set -n main
(lldb) run
(lldb) register read
(lldb) memory read 0x7fffffffde00 -s 8 -c 10 -f x
```

## objdump - Disassembler

View assembled code:

```bash
objdump -d prog.o                    # Disassemble
objdump -d prog.o | grep -A5 main   # Show main function
objdump -S prog.o                    # Show source and assembly mixed
objdump -t prog.o                    # Symbol table
```

## strace - System Call Tracer

See what system calls your program makes:

```bash
strace ./prog
strace -e write ./prog              # Only trace write calls
strace -c ./prog                    # Show summary
```

## Debugging Strategies

### 1. Add Debug Output
```nasm
section .data
    debug_msg: db "RAX = ", 0

extern printf

section .text
    CALL my_function
    
    ; Debug: Print RAX
    MOV RDI, [rel debug_msg]
    MOV RSI, RAX
    XOR EAX, EAX
    CALL printf
```

### 2. Use Breakpoints Strategically
```gdb
(gdb) break loop_start
(gdb) commands 1
> print $rcx
> print $rax
> continue
> end
```

### 3. Inspect Stack at Crash
```bash
gdb ./prog
(gdb) run
# Program crashes
(gdb) register read              # What were the registers?
(gdb) backtrace                  # Where did it crash?
(gdb) frame 0                    # Examine frame
```

### 4. Memory Checking (valgrind)
```bash
valgrind ./prog                  # Check for memory errors
valgrind --leak-check=full ./prog
```

### 5. Performance Profiling
```bash
perf record ./prog
perf report                      # See where time was spent
```

## Common Debugging Tasks

### Find Memory Corruption
```gdb
(gdb) watch *0x601050          # Break when this address changes
(gdb) continue
# When it breaks, check who changed it
(gdb) backtrace
```

### Find Infinite Loop
```gdb
(gdb) run
^C                             # Ctrl+C to stop
(gdb) backtrace                # See where it's stuck
```

### Trace Function Calls
```gdb
(gdb) set print frame-arguments all
(gdb) step                     # Step into function
(gdb) backtrace                # See call chain
```

### Check Register Values During Loop
```gdb
(gdb) break loop_condition
(gdb) commands 1
> info registers
> continue
> end
(gdb) run
```

## Print Statements as Debugging

Simple but effective:

```nasm
extern printf

section .data
    fmt_hex: db "RAX = 0x%016lx", 10, 0
    fmt_dec: db "RCX = %ld", 10, 0

debug_print_rax:
    PUSH RBP
    MOV RBP, RSP
    MOV RDI, [rel fmt_hex]
    MOV RSI, RAX
    XOR EAX, EAX
    CALL printf
    LEAVE
    RET

; In main:
; ... code ...
CALL debug_print_rax
; ... more code ...
```

## Examining Core Dumps

When program crashes:

```bash
./prog                          # Program crashes, creates core dump
gdb ./prog core                 # Examine core dump
(gdb) backtrace                 # See where it crashed
(gdb) register read
(gdb) x/20x $rsp

gdb ./prog                      # Or run normally with:
(gdb) run < input.txt
^C  # Stop at crash or interrupt
```

## Assembly Viewer

Some IDEs can show assembly inline:

- **VS Code** (with extensions): Shows assembly view
- **IDA Pro**: Professional disassembler
- **Ghidra**: Free tool from NSA
- **Radare2**: Command-line reverse engineering

## Next Steps

→ Continue to [Common Patterns](19_Common_Patterns.md) for frequently needed code.
