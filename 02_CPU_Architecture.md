# 02: CPU Architecture Fundamentals

## How a CPU Works

### The Fetch-Execute Cycle

The CPU repeatedly performs this cycle:

```
1. FETCH    - Get instruction from memory
2. DECODE   - Figure out what it means
3. EXECUTE  - Perform the operation
4. STORE    - Save the result
5. REPEAT   - Go back to step 1
```

**Diagram:**
```
Memory
  ↓
[Instruction Pointer (IP)] → Get next instruction
  ↓
Instruction Decoder → Figure out what to do
  ↓
Arithmetic Logic Unit (ALU) → Do the math/logic
  ↓
Registers/Memory ← Store results
```

### Internal CPU Components

#### 1. Control Unit (CU)
- **Job**: Orchestrate the fetch-execute cycle
- **Reads**: Instructions from memory
- **Directs**: Other components on what to do
- **Manages**: Instruction pointer (current instruction location)

#### 2. Arithmetic Logic Unit (ALU)
- **Job**: Perform calculations and logical operations
- **Operations**: ADD, SUB, MUL, DIV, AND, OR, XOR, NOT, shifts
- **Speed**: Completes in 1-4 clock cycles typically

#### 3. Registers
- **Job**: Ultra-fast temporary storage
- **Capacity**: Limited (8-16 registers typically)
- **Speed**: Access in 1 clock cycle

#### 4. Cache
- **Job**: Speed up memory access
- **Types**: L1 (fastest, smallest), L2 (medium), L3 (larger)
- **Works**: Stores recently used data close to CPU

#### 5. Memory Management Unit (MMU)
- **Job**: Handle memory access and virtual memory
- **Converts**: Virtual addresses → Physical addresses
- **Manages**: Page tables and permissions

### Clock Cycles

```
Clock Signal:  ┌─┐  ┌─┐  ┌─┐  ┌─┐  ┌─┐
               └─┘  └─┘  └─┘  └─┘  └─┘
Cycle:          1    2    3    4    5  ...
                     
Each instruction takes at least 1 cycle (modern CPUs: often 1/3 cycle due to pipelining)
```

**CPU Speed**: Measured in GHz (billions of cycles per second)
- 3 GHz = 3,000,000,000 cycles per second

## Modern CPU Features

### Pipelining
Overlap multiple fetch-execute cycles to speed things up:

```
Without pipelining:
Instr1: [Fetch][Decode][Execute][Store]
Instr2:                            [Fetch][Decode][Execute][Store]
Instr3:                                                      [Fetch][Decode][Execute][Store]
Time: ============================================================

With pipelining (5 stages):
Instr1: [F][D][E][S]
Instr2:    [F][D][E][S]
Instr3:       [F][D][E][S]
Instr4:          [F][D][E][S]
Instr5:             [F][D][E][S]
Time: ============================================================

Multiple instructions execute in parallel!
```

### Superscalar Execution
Execute multiple instructions per cycle:
```
Cycle 1: ADD instruction + MUL instruction (simultaneously)
Cycle 2: SUB instruction + DIV instruction (simultaneously)
```

### Branch Prediction
The CPU tries to guess which way a conditional jump will go:
```
if (x > 5) {
    CPU guesses: "probably true, fetch next instruction"
    Actual: "false" → Pipeline flushes, performance penalty
}
```

### Out-of-Order Execution
Execute instructions in different order if later ones are ready:
```
Original order:  LOAD from memory, ADD, ADD, MUL
Actual order:    LOAD from memory → (while loading) ADD, ADD, MUL
                 (jump ahead when possible, come back to LOAD result when ready)
```

## x86-64 Architecture (64-bit)

### Processor Modes

#### 1. Real Mode (16-bit)
- Original 8086 mode
- Limited to 1 MB of addressable memory
- Used in BIOS/bootloaders
- No memory protection

#### 2. Protected Mode (32-bit)
- Added in 80286
- Virtual memory support
- Memory protection
- Used by modern Windows/Linux (32-bit)

#### 3. Long Mode / 64-bit Mode
- Extends to 64-bit operations
- Modern processors default here
- Can run 32-bit code (backward compatible)
- Massive addressable memory

### Privilege Levels (Rings)

```
Ring 0 (Kernel)     ← Operating System (full hardware access)
Ring 1 (Reserved)
Ring 2 (Reserved)
Ring 3 (User)       ← Your applications (restricted access)
```

**Why?** Prevent programs from crashing the whole system.

## Bus Architecture

```
CPU
 ↓
[Front Side Bus] ← Connects CPU to chipset
 ↓
Chipset
 ├→ [North Bridge] → RAM, GPU
 └→ [South Bridge] → Disk, USB, Network

Modern systems (no FSB):  CPU integrated into chipset
```

## Performance Metrics

### IPC (Instructions Per Cycle)
How many instructions complete per clock cycle.
```
Good IPC: 1-2
Great IPC: 2-4 (modern superscalar)
```

### Latency vs Throughput
```
Latency: Time for ONE instruction to complete (clock cycles)
Throughput: How many instructions per unit time

ADD instruction latency: 1 cycle
But with pipelining, throughput: 1 instruction/cycle
```

## Instruction Formats

### x86-64 Format
```
[Prefix] [Opcode] [ModRM] [SIB] [Displacement] [Immediate]
0-3 bytes  1-3    0-1     0-1   0-4 bytes    0-4 bytes
```

Example: `MOV RAX, 12345678h`
```
Binary:     48 B8 78 56 34 12 00 00 00 00
Breakdown:  48    = REX prefix (64-bit operation)
            B8    = MOV opcode
            78... = Immediate 64-bit value
```

## History of x86

```
8086 (1978)         16-bit, 1 MHz, 5 microns
386 (1985)          32-bit, 33 MHz, 1 micron
Pentium (1993)      32-bit, 60 MHz, pipelining
Pentium Pro (1995)  Out-of-order execution
Pentium 4 (2000)    32-bit, deep pipelining
Core 2 (2006)       32-bit, multi-core
Nehalem (2008)      Core i7, sandybridge arch
modern CPUs (2020+) 64-bit superscalar, 12+ cores
```

## Next Steps

→ Continue to [Registers](03_Registers.md) to learn about the CPU's built-in storage.
