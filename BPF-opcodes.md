```
Load and Store Instructions:
BPF_LD_ABS (0x20): Load 32-bit word from packet.
BPF_LD_IND (0x28): Load 32-bit word with indirect offset.
BPF_LDX_MEM (0x61): Load from memory to index register.
BPF_ST_MEM (0x62): Store into memory.

Arithmetic and Logical Instructions:
BPF_ADD (0x07): Addition.
BPF_SUB (0x1F): Subtraction.
BPF_MUL (0x27): Multiplication.
BPF_DIV (0x37): Division.
BPF_AND (0x57): Bitwise AND.
BPF_OR (0x67): Bitwise OR.

Control Flow:
BPF_JMP (0x05): Unconditional jump.
BPF_JEQ (0x15): Jump if equal.
BPF_JGT (0x35): Jump if greater.
BPF_JSET (0x55): Jump if AND is true.

Call and Return:
BPF_CALL (0x85): Call a helper function.
BPF_EXIT (0x95): Exit program.

Special Instructions:
BPF_MOV (0xB7): Move.
```