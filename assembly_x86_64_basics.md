# x86_64 assembly

Main aim of this is to be able to understand the assembly code emitted by the compiler explorer
I almost always use gcc compiler, -std=c++23, -O0 optimization

## 1. Registers

What are they? Registers are small, fast accessible storage locations inside CPU
Since we're talking about x86_64, registers are primarily 64 bits in size (well we can talk about extensions later)

### 1.1 General pupose registers

x86-64 provides with 16 general purpose registers namely

```text
RAX, RBX, RCX, RDX
RDI, RSI, RBP, RSP
R8,  R9,  R10, R11
R12, R13, R14, R15
```

Let's take one register: `RAX` is 64 bits, `EAX` is lower 32 bits of `RAX`, then there are `AX` (lower 16 bits) and
`AL` (lower 8 bits), but these are not that important

**NOTE:** Writing to 32 bit registers causes their upper bits to be zeroed out but writing to 16 bits or 8 bits won't affect the upper bits

```x86asm
mov rax, 0xFFFFFFFFFFFFFFFF
mov eax, 5
```

After second instruction the value stored in `RAX` is `0x0000000000000005`

### 1.2 Frequent usecases of main registers

- RAX --> return value
- RDI --> 1st integer/pointer argument
- RSI --> 2nd integer/pointer argument
- RDX --> 3rd integer/pointer argument
- RCX --> 4th integer/pointer argument
- R8  --> 5th integer/pointer argument
- R9  --> 6th integer/pointer argument
- RSP --> stack pointer
- RBP --> frame pointer
- RIP --> Instruction pointer
- RFLAGS --> Contains CPU state and the control flags like Zero Flag (ZF), Carry Flag (CF)
- R10, R11 --> Caller-saved temporary registers
- RBX, R12-15 --> Calle-saved general-purpose registers

### 1.3 SIMD Registers

Apart from the above mentioned registers of most modern architectures provide the wider/bigger registers like

- XMM0, XMM1, ..... - 128 bit registers
- YMM0, YMM1, ...... - 256 bit registers
- ZMM0, ZMM1, ...... - 512 bit registers (wtf?? these exists??)

These registers are used to perform SIMD (Single Instrcution, Multiple Data) instructions but having istructions
which uses these registers depends on the extensions available to chips


## 2. Memory and Addressing

In assembly, [] brackets are used to read a value at that memory address

### 2.1 MOV

`mov` is used to copy data from one location to other

```x86asm
mov eax, ebx     ; copies value stored in lower 32 bits of rbx into lower 32 bits of eax, upper 32 bits of eax are zeroed out
mov rax, 5       ; copies value 5 into rax
mov ebp, [rsp]   ; treats rsp as memory address and reads the 32 bits stored in that address into ebp
```

### 2.2 LEA (Load Effective Address)

`lea` is used to perform arithmetic on the address and store it in the destination, like basically store the effective value of this
arithmetic in the destination, the arithmetic is perfromed inside the []'s causing the confusion, so whenever you see `lea` don't try
to access the memory address inside the [] instead do the arithmetic of whatever is inside [] and store it in the destination

```x86asm
lea rax, [rbx+8]   ; rax = rbx + 8
lea rax, [rbx + rcx*4] ; rax = rbx + rcx*4
```

**NOTE:** `lea` doesn't read the value at the address at all, so it can be just used to do some simple arithmetic, the address need not be valid


### 2.3 Memory addressing

```text
address = [base + index*scale + displacement]
```

- `base`: Base register
- `index`: Index register
- `scale`: 1,2,4 or 8
- `displacement`: Const offset

Example

```x86asm
mov eax, [rax + rcx*4 + 8]
```

Kinda like `lea` and `mov` combined, do arithmetic like `lea` then copy value at that address like `mov`

This is commonly used for array indexing and pointer arithmetic

## 3. Stack and Function calls

Stack is just a region in the memory where we store local variables, function information

In x86 the stack grows downwards meaning it grows towards lower addresses. `RSP` points to the top of the stack at any given moment

### 3.1 PUSH and POP

`push` stores the value on the stack while `pop` retrieves the value from the stack

```x86asm
push rbp    ; effectively rsp = rsp - 8 and [rsp] = rbp
pop rbp     ; effectively rbp = [rsp] and rsp = rsp + 8
```

They effectively do 2 instructions in one instruction (or the harware guys observed that they were doing the specific set of 2 instructions

together so often, especially when making function calls, they had to create a new instruction to save some cycles)

### 3.2 CALL and RET

`call` is used to invoke the function

It also does 2 things
- Pushes the return address (address of immediate next instruction) on to the stack
- Jumps to the function

`ret` does the exact opposite of the above

- pops the return address from the stack
- jumps to the return address

Example

```text
0x1000: call my_function
0x1005: mov eax, 10
```

- `RIP` is pointing at 0x1000 and call instruction is of size 5 bytes
- So we push 0x1005 onto stack and change rip to address of my_function
- Effectively: rsp = rsp - 8, [rsp] = next_instruction_address, rip = [my_function]
- Similarly `ret` is effectively: rip = [rsp], rsp = rsp + 8

**NOTE:** 

