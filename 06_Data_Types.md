# 06: Data Types

## Size vs Type

**Size** (how many bytes) is different from **type** (how to interpret the bytes).

```
Same 4 bytes (0x41424344) can be:
- Unsigned integer: 1,094,861,636
- Signed integer:   1,094,861,636 (positive)
- Float:            52.5 (approximately)
- ASCII text:       "ABCD"
- Four separate bytes: 0x41, 0x42, 0x43, 0x44

Assembly doesn't enforce types—you decide!
```

## Integer Types

### Byte (8-bit)
```
Unsigned: 0 to 255
Signed:   -128 to 127
Notation (NASM):
    BYTE variable_name
    db (define byte) for assembly constants
```

**Example:**
```nasm
MOV AL, 255         ; Set to max unsigned (255)
MOV AL, -1          ; Set to -1 (highest unsigned is 0xFF)
MOV BYTE [RBX], 42  ; Store byte at address
```

### Word (16-bit)
```
Unsigned: 0 to 65,535
Signed:   -32,768 to 32,767
Notation (NASM):
    WORD variable_name
    dw (define word)
```

**Example:**
```nasm
MOV AX, 1000        ; Set to 1000
MOV WORD [RBX], 2000
```

### Doubleword (32-bit)
```
Unsigned: 0 to 4,294,967,295
Signed:   -2,147,483,648 to 2,147,483,647
Notation (NASM):
    DWORD variable_name
    dd (define doubleword)
```

**Example:**
```nasm
MOV EAX, 100000
MOV DWORD [RBX], 50000
```

### Quadword (64-bit)
```
Unsigned: 0 to 18,446,744,073,709,551,615
Signed:   -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807
Notation (NASM):
    QWORD variable_name
    dq (define quadword)
```

**Example:**
```nasm
MOV RAX, 1000000000000
MOV QWORD [RBX], 999999999999
```

## Floating Point Types

### Single Precision (32-bit)
```
IEEE 754 single-precision float
Range: ±1.4×10⁻⁴⁵ to ±3.4×10³⁸
Precision: ~7 decimal digits
Notation: DWORD in memory, stored in XMM registers
```

**Example:**
```nasm
MOVD XMM0, EAX      ; Copy 32-bit int to XMM0
CVTSI2SS XMM0, EAX  ; Convert signed int to single float
```

### Double Precision (64-bit)
```
IEEE 754 double-precision float
Range: ±2.2×10⁻³⁰⁸ to ±1.8×10³⁰⁸
Precision: ~15 decimal digits
Notation: QWORD in memory, stored in XMM registers
```

**Example:**
```nasm
MOVQ XMM0, RAX      ; Copy 64-bit to XMM0
CVTSI2SD XMM0, RAX  ; Convert signed int to double float
```

## Signed Integer Representation (Two's Complement)

### Positive Numbers
```
Positive 5  = 0x05 = 0000 0101
Works same as unsigned
```

### Negative Numbers
Stored as **two's complement**:
```
To negate a number:
1. Invert all bits (one's complement)
2. Add 1

Example: -5 in signed byte
+5  = 0000 0101
Invert → 1111 1010
Add 1  → 1111 1011 = -5

Example: -1 in signed byte
+1  = 0000 0001
Invert → 1111 1110
Add 1  → 1111 1111 = -1 (which is 0xFF as unsigned)
```

**Why?** Arithmetic just works:
```
5 + (-5) in 8-bit:
  0000 0101
+ 1111 1011
-----------
 10000 0000  (overflow ignored, result = 0)
```

## Array/String Types

### Byte Array
```nasm
section .data
    data: db 10, 20, 30, 40, 50
    
section .text
    MOV AL, [data]          ; Load first element (10)
    MOV AL, [data + 1]      ; Load second element (20)
    MOV AL, [data + RCX]    ; Load element at index RCX
```

### String (NULL-terminated)
```nasm
section .data
    msg: db "Hello", 0      ; String with null terminator
    
section .text
    MOV RAX, [rel msg]      ; Load address of string
    MOV AL, [rel msg]       ; Load first character 'H' (0x48)
    MOV AL, [rel msg + 1]   ; Load second character 'e'
```

### Word Array
```nasm
section .data
    words: dw 100, 200, 300
    
section .text
    MOV AX, [words]         ; Load first (100)
    MOV AX, [words + 2]     ; Load second (200) - offset by 2 bytes!
    MOV AX, [words + RCX*2] ; Load at index RCX (multiply by size!)
```

## Structures/Records

Assembly doesn't have native structures, but you can define them:

```nasm
; Define offsets for a person structure
%define PERSON_NAME_OFFSET 0
%define PERSON_AGE_OFFSET 32
%define PERSON_SIZE 33

section .data
    person: db "John",0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0  ; 32 bytes for name
            db 25                                                                        ; 1 byte for age

section .text
    ; Access fields
    MOV RAX, [rel person + PERSON_NAME_OFFSET]   ; Get name
    MOV AL, [rel person + PERSON_AGE_OFFSET]     ; Get age
```

Or more readably:

```nasm
section .data
    person:
        .name: db "John", 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0
        .age: db 25
        .size: equ ($ - person)
```

## Type Conversion

Assembly instructions don't automatically convert types. You must do it explicitly:

### Zero Extend (unsigned → larger)
```nasm
MOVZX RAX, AL       ; Zero extend byte to qword
                    ; AL = 0xFF → RAX = 0x00000000000000FF

MOVZX RAX, AX       ; Zero extend word to qword
                    ; AX = 0xFFFF → RAX = 0x000000000000FFFF
```

### Sign Extend (signed → larger)
```nasm
MOVSX RAX, AL       ; Sign extend byte to qword
                    ; AL = 0xFF (-1) → RAX = 0xFFFFFFFFFFFFFFFF

MOVSX RAX, AX       ; Sign extend word to qword
                    ; AX = 0xFFFF (-1) → RAX = 0xFFFFFFFFFFFFFFFF
```

### Difference
```
Zero Extend:  Pad with zeros    (treats as unsigned)
Sign Extend:  Pad with sign bit (treats as signed)

AL = 0x80:
    MOVZX → RAX = 0x0000000000000080 (128 unsigned)
    MOVSX → RAX = 0xFFFFFFFFFFFFFF80 (-128 signed)
```

## Type Sizes Reference

| Type | Size | Notation | Example |
|------|------|----------|---------|
| Byte | 1 | BYTE, db | 0xFF |
| Word | 2 | WORD, dw | 0xFFFF |
| Doubleword | 4 | DWORD, dd | 0xFFFFFFFF |
| Quadword | 8 | QWORD, dq | 0xFFFFFFFFFFFFFFFF |
| Float (32) | 4 | DWORD | 3.14 in floats |
| Double (64) | 8 | QWORD | 3.14159... |

## Next Steps

→ Continue to [Addressing Modes](07_Addressing_Modes.md) to learn different ways to access data.
