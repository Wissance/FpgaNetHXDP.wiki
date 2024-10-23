**Arithmetic Instructions:**
```
ADD: Adds two values.
SUB: Subtracts one value from another.
MUL: Multiplies two values.
DIV: Divides one value by another.
NEG: Negates a value.
AND: Performs a bitwise AND operation.
OR: Performs a bitwise OR operation.
XOR: Performs a bitwise XOR operation.
LSH: Left-shifts a value.
RSH: Right-shifts a value.
```

**Load and Store Instructions:**
```
LDX: Loads a value from memory into a register.
STX: Stores a value from a register into memory.
LDH: Loads a half-word (16 bits) from memory.
LDW: Loads a word (32 bits) from memory.
LDH_IMM: Loads a half-word immediate value.
LDW_IMM: Loads a word immediate value.
LDX_MEM: Loads a value from memory using a register as an offset.
STX_MEM: Stores a value into memory using a register as an offset.
```

**Control Flow Instructions:**
```
JMP: Unconditional jump to a specified address.
JEQ: Jump if equal.
JNE: Jump if not equal.
JGT: Jump if greater than.
JGE: Jump if greater than or equal to.
JLT: Jump if less than.
JLE: Jump if less than or equal to.
CALL: Calls a subroutine.
RET: Returns from a subroutine.
BPT: Inserts a breakpoint.
```

**Miscellaneous Instructions:**
```
EXIT: Terminates the eBPF program.
NOP: No operation.
LDXW: Loads a word from memory using a register as an offset.
STXW: Stores a word into memory using a register as an offset.
LDDW: Loads a double word (64 bits) from memory.
STDW: Stores a double word (64 bits) into memory.
```

**eBPF Helper Functions:**
```
bpf_skb_load_bytes: Loads data from a network packet.
bpf_skb_store_bytes: Stores data into a network packet.
bpf_skb_get_tokens: Gets tokens from a network packet.
bpf_skb_under_skb: Gets the outer packet from a nested packet.
bpf_trace_printk: Prints a message to the kernel log.
bpf_ktime_get_ns: Gets the current time in nanoseconds.
bpf_map_lookup_elem: Looks up an element in a BPF map.
bpf_map_update_elem: Updates an element in a BPF map.
```