# 19: Common Patterns

Frequently used code patterns in assembly.

## String Operations

### String Copy (strcpy)
```nasm
; Copy string from RSI to RDI until null terminator
string_copy:
    PUSH RBP
    MOV RBP, RSP
    
loop:
    LODSB               ; Load byte from [RSI] into AL, SI++
    STOSB               ; Store AL into [RDI], DI++
    TEST AL, AL         ; Check if null terminator
    JNZ loop            ; Continue if not null
    
    LEAVE
    RET
```

### String Length (strlen)
```nasm
; Find length of string in RDI
string_length:
    PUSH RBP
    MOV RBP, RSP
    XOR RCX, RCX        ; Counter
    
loop:
    CMP BYTE [RDI + RCX], 0
    JE done
    INC RCX
    JMP loop
    
done:
    MOV RAX, RCX        ; Return length
    LEAVE
    RET
```

## Bit Manipulation

### Check if Bit is Set
```nasm
; Check if bit N of RAX is set
; RDI = bit number
check_bit:
    BT RAX, RDI         ; Test bit
    JC bit_set
    MOV RAX, 0          ; Return 0
    RET
bit_set:
    MOV RAX, 1          ; Return 1
    RET
```

### Count Set Bits
```nasm
; Count number of 1 bits in RAX
count_bits:
    PUSH RBP
    MOV RBP, RSP
    XOR RCX, RCX        ; Counter
    
loop:
    TEST RAX, RAX       ; While RAX != 0
    JZ done
    POPCNT RCX, RAX     ; Count bits (if available)
    JMP done
    
    ; Fallback (no POPCNT):
fallback:
    XOR RCX, RCX
fallback_loop:
    TEST RAX, RAX
    JZ done
    MOV RDX, RAX
    DEC RDX
    AND RAX, RDX        ; Clear lowest bit
    INC RCX
    JMP fallback_loop
done:
    MOV RAX, RCX
    LEAVE
    RET
```

## Memory Operations

### Memory Fill (memset)
```nasm
; Fill memory: RDI = dest, RSI = value, RDX = count (bytes)
memset_bytes:
    PUSH RBP
    MOV RBP, RSP
    
loop:
    TEST RDX, RDX       ; count == 0?
    JZ done
    MOV BYTE [RDI], SIL ; Store byte
    INC RDI
    DEC RDX
    JMP loop
    
done:
    LEAVE
    RET
```

### Memory Compare (memcmp)
```nasm
; Compare RDI and RSI for RDX bytes
; Returns: RAX = 0 if equal, <0 if RDI<RSI, >0 if RDI>RSI
memcmp_bytes:
    PUSH RBP
    MOV RBP, RSP
    XOR RAX, RAX        ; Result
    
loop:
    TEST RDX, RDX
    JZ done
    
    MOV AL, BYTE [RDI]
    MOV CL, BYTE [RSI]
    CMP AL, CL
    JNE diff
    
    INC RDI
    INC RSI
    DEC RDX
    JMP loop
    
diff:
    MOVSX RAX, AL
    MOVSX RCX, CL
    SUB RAX, RCX
done:
    LEAVE
    RET
```

## Conversion Functions

### Decimal to ASCII
```nasm
; Convert decimal in RAX to string in RDI
dec_to_ascii:
    PUSH RBP
    MOV RBP, RSP
    PUSH RBX
    PUSH RCX
    PUSH RDX
    PUSH RSI
    
    MOV RBX, 10         ; Divisor
    MOV RCX, 0          ; Digit count
    
loop:
    MOV RDX, 0
    DIV RBX             ; RAX = RAX / 10, RDX = remainder
    
    PUSH RDX            ; Save digit
    INC RCX
    
    TEST RAX, RAX
    JNZ loop
    
    ; RCX = number of digits
place_digits:
    POP RAX
    ADD AL, '0'         ; Convert to ASCII
    MOV BYTE [RDI], AL
    INC RDI
    LOOP place_digits
    
    MOV BYTE [RDI], 0   ; Null terminate
    
    POP RSI
    POP RDX
    POP RCX
    POP RBX
    LEAVE
    RET
```

### Hex to ASCII
```nasm
; Convert byte in AL to 2 hex characters in RDI
hex_byte_to_ascii:
    PUSH RBP
    MOV RBP, RSP
    
    MOV RCX, 2
loop:
    MOV BL, AL
    SHR AL, 4           ; Get upper nibble first
    AND AL, 0x0F
    
    CMP AL, 10
    JL digit
    ADD AL, 'A' - 10
    JMP store
digit:
    ADD AL, '0'
store:
    MOV [RDI], AL
    INC RDI
    
    MOV AL, BL          ; Restore
    AND AL, 0x0F        ; Get lower nibble
    LOOP loop
    
    MOV BYTE [RDI], 0   ; Null terminate
    
    LEAVE
    RET
```

## Data Structures

### Stack (LIFO)
```nasm
section .data
    stack_base: dq 0
    stack_ptr: dq 0

; Push value
stack_push:            ; RDI = value
    MOV RAX, [rel stack_ptr]
    MOV [stack_base + RAX], RDI
    ADD RAX, 8
    MOV [rel stack_ptr], RAX
    RET

; Pop value
stack_pop:            ; Return in RAX
    SUB RAX, 8
    MOV RAX, [stack_base + RAX]
    MOV [rel stack_ptr], RAX
    RET
```

### Queue (FIFO)
```nasm
section .data
    queue_data: RESQ 100
    queue_head: dq 0
    queue_tail: dq 0

; Enqueue
queue_add:           ; RDI = value
    MOV RAX, [rel queue_head]
    MOV [queue_data + RAX * 8], RDI
    INC RAX
    CMP RAX, 100
    JL skip_wrap
    XOR RAX, RAX
skip_wrap:
    MOV [rel queue_head], RAX
    RET

; Dequeue
queue_remove:       ; Return in RAX
    MOV RAX, [rel queue_tail]
    MOV RAX, [queue_data + RAX * 8]
    MOV RCX, [rel queue_tail]
    INC RCX
    CMP RCX, 100
    JL skip_wrap2
    XOR RCX, RCX
skip_wrap2:
    MOV [rel queue_tail], RCX
    RET
```

## Divide and Conquer

### Binary Search
```nasm
; Find value in sorted array
; RDI = array, RSI = value, RDX = count
; Return: RAX = index (or -1 if not found)
binary_search:
    PUSH RBP
    MOV RBP, RSP
    PUSH RBX
    
    XOR RAX, RAX        ; left = 0
    MOV RBX, RDX        ; right = count
    
loop:
    CMP RAX, RBX
    JGE not_found
    
    MOV RCX, RAX
    ADD RCX, RBX
    SHR RCX, 1          ; mid = (left + right) / 2
    
    MOV R8, [RDI + RCX*8]  ; mid_value
    CMP R8, RSI
    JE found
    JL left_half
    
    ; Right half
    MOV RBX, RCX
    SUB RBX, 1
    JMP loop
    
left_half:
    MOV RAX, RCX
    ADD RAX, 1
    JMP loop
    
found:
    MOV RAX, RCX        ; Return index
    POP RBX
    LEAVE
    RET
    
not_found:
    MOV RAX, -1
    POP RBX
    LEAVE
    RET
```

## Checksums and Hashing

### Simple Checksum
```nasm
; Sum all bytes: RDI = data, RSI = count
checksum:
    PUSH RBP
    MOV RBP, RSP
    
    XOR RAX, RAX        ; Sum
loop:
    TEST RSI, RSI
    JZ done
    
    MOVZX RCX, BYTE [RDI]
    ADD RAX, RCX
    
    INC RDI
    DEC RSI
    JMP loop
done:
    LEAVE
    RET
```

## Next Steps

→ Continue to [Assembly Examples](20_Assembly_Examples.md) for complete programs.
