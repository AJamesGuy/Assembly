# 04: Number Systems

## Decimal (Base 10)
The system you use every day. Digits: 0-9

```
357 (decimal) = 3×10² + 5×10¹ + 7×10⁰ = 300 + 50 + 7
```

## Binary (Base 2)
What computers actually use. Digits: 0-1

```
1011 (binary) = 1×2³ + 0×2² + 1×2¹ + 1×2⁰ = 8 + 0 + 2 + 1 = 11 (decimal)
```

### Why Binary?
- Transistors are on (1) or off (0)
- Simple circuits can represent binary
- Easy to detect noisy signals (0 or 1 is clear)

### Converting Decimal to Binary
Repeatedly divide by 2, collect remainders:
```
11 ÷ 2 = 5 remainder 1
5 ÷ 2 = 2 remainder 1
2 ÷ 2 = 1 remainder 0
1 ÷ 2 = 0 remainder 1

Read remainders backwards: 1011 (binary) = 11 (decimal)
```

## Hexadecimal (Base 16)
Very common in assembly. Digits: 0-9, A-F

```
A (hex) = 10 (decimal)
B (hex) = 11 (decimal)
C (hex) = 12 (decimal)
D (hex) = 13 (decimal)
E (hex) = 14 (decimal)
F (hex) = 15 (decimal)
```

### Converting Hex to Decimal
```
1A3 (hex) = 1×16² + 10×16¹ + 3×16⁰ = 256 + 160 + 3 = 419 (decimal)
```

### Why Hexadecimal in Assembly?
- **Compact**: 4 bits = 1 hex digit. Much easier to read
- **Even more compact**: 8 bits (1 byte) = 2 hex digits
- **Readable**: `FF` is easier than `11111111` or `255`

### Quick Binary ↔ Hex Conversion
Each hex digit = 4 binary digits:

```
Hex: A    F    3    E
Bin: 1010 1111 0011 1110

So AFE3 (hex) = 1010111100111110 (binary)
```

## Notation

Different assemblers use different notation:

```
Decimal:  123, 0d123
Hex:      123h, 0x123, $123 (depends on assembler)
Binary:   1010b, 0b1010
Octal:    123o, 0o123
```

**NASM (our focus):**
```
123      (decimal)
0x123    (hex)
123h     (hex)
0b101    (binary)
```

## Data Sizes

### Bit
Single 0 or 1

### Nibble
4 bits = 1 hex digit
```
0-15 decimal range
0-F hex range
```

### Byte
8 bits = 2 hex digits
```
0-255 (unsigned)
-128 to 127 (signed)
Example: 0xFF = 255 (unsigned) or -1 (signed)
```

### Word
16 bits = 4 hex digits (x86 terminology)
```
0-65535 (unsigned)
-32768 to 32767 (signed)
```

### Doubleword (DWORD)
32 bits = 8 hex digits
```
0-4,294,967,295 (unsigned)
-2,147,483,648 to 2,147,483,647 (signed)
```

### Quadword (QWORD)
64 bits = 16 hex digits
```
0-18,446,744,073,709,551,615 (unsigned)
-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 (signed)
```

## Signed vs Unsigned

### Unsigned
All bits represent magnitude:
```
1 byte: 0 to 255
Binary: 0000 0000 (0) to 1111 1111 (255)
```

### Signed (Two's Complement)
Top bit is the sign bit:
```
1 byte: -128 to 127
Binary: 1000 0000 (-128) to 0111 1111 (127)
        Sign=negative             Sign=positive

For negative numbers:
1. Invert all bits
2. Add 1

Example: -5 in signed byte
5 = 0000 0101
Invert: 1111 1010
Add 1:  1111 1011 = -5
```

Why two's complement?
- Makes arithmetic simpler
- Addition works for both signed and unsigned
- Easy to detect overflow (sign bit flips unexpectedly)

## Conversion Quick Reference

| Decimal | Hex | Binary |
|---------|-----|--------|
| 0 | 0x00 | 0000 0000 |
| 1 | 0x01 | 0000 0001 |
| 15 | 0x0F | 0000 1111 |
| 16 | 0x10 | 0001 0000 |
| 255 | 0xFF | 1111 1111 |

## Useful Decimal ↔ Hex Values

```
Powers of 2 (very common):
Decimal  Hex
1        0x1
2        0x2
4        0x4
8        0x8
16       0x10
32       0x20
64       0x40
128      0x80
256      0x100
512      0x200
1024     0x400
2048     0x800
4096     0x1000
65536    0x10000
1048576  0x100000
```

## ASCII Table (Characters as Numbers)

Assembly doesn't work with characters directly—it sees them as numbers:

```
'A' = 0x41 = 65 decimal
'Z' = 0x5A = 90 decimal
'a' = 0x61 = 97 decimal
'z' = 0x7A = 122 decimal
'0' = 0x30 = 48 decimal
'9' = 0x39 = 57 decimal
Space = 0x20 = 32 decimal
Newline = 0x0A = 10 decimal
Null = 0x00 = 0 decimal
```

## Next Steps

→ Continue to [Memory Model](05_Memory_Model.md) to understand how data is organized in memory.
