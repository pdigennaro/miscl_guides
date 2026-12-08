# Functions, the ABI and the Operating System

This guide is about everything that happens at the borders of your code: how a function is called and how it returns, how arguments and results travel between functions (the **ABI**, the Application Binary Interface), how your code talks to the Linux kernel through **system calls**, how a process starts, how signals arrive, and how the linker joins many object files and shared libraries into one running program. It covers the System V AMD64 ABI (Linux, BSD, macOS) in depth and the Windows x64 ABI for comparison, mixing assembly with C in both directions, a toolkit for writing programs without the C library, `mmap`/`brk`, `fork`/`execve`/`clone`, signal handlers in pure assembly, static and dynamic linking, position-independent code, the GOT and the PLT, relocations, shared libraries, thread-local storage and CFI directives for backtraces.

The instructions themselves are in [guide 02](02-instruction-set.md); the toolchain, syntax and directives in [guide 01](01-foundations-and-toolchain.md). Floating-point and SIMD *computation* is in [guide 04](04-floating-point-and-simd.md) (this guide only shows how float values are passed). Inline assembly, the memory model, security features (stack canaries, CET) and macOS details are in [guide 05](05-advanced-topics.md); the kernel side of `syscall` (MSRs, `sysret`) is in [guide 06](06-system-programming-and-bare-metal.md).

> **Every example was run.** Each source file starts with a `// file:` comment (GAS `.S` and C) or `; file:` (NASM). The `console` blocks show the real commands and their real output, produced on an Intel Core i7-9750H (Coffee Lake) running openSUSE Tumbleweed with Linux 7.3, GCC 16.2, Clang 23.1, GNU binutils 2.47, glibc 2.44, NASM 3.02 and GDB. A line `...` in an output stands for lines that were left out, and `<any>` marks text that changes from run to run (addresses, process IDs). The Windows examples could not be run as Windows programs (there is no MinGW cross compiler and no Wine on the test machine); [section 11](#11-the-windows-x64-abi) shows what *was* run instead and says so. The static-glibc build in [section 20.2](#202-static-and-dynamic-side-by-side) was not run either, because the static C library is not installed on the test machine; all the libc-free static programs were run.

Every GAS file in this guide uses Intel syntax and ends with

```asm
    .section .note.GNU-stack,"",@progbits
```

That empty section tells the linker "this object does not need an executable stack". Without it, GNU ld 2.47 prints *missing .note.GNU-stack section implies executable stack* and marks the whole program's stack executable, which is a security hole. NASM files use `section .note.GNU-stack noalloc noexec nowrite progbits` for the same purpose. C files get the note from the compiler automatically.

## Table of Contents

1. [Calls and returns](#1-calls-and-returns)
2. [Stack frames](#2-stack-frames)
3. [The System V AMD64 ABI: register roles](#3-the-system-v-amd64-abi-register-roles)
4. [Passing arguments and returning values](#4-passing-arguments-and-returning-values)
5. [Callee-saved registers](#5-callee-saved-registers)
6. [Stack alignment](#6-stack-alignment)
7. [The red zone](#7-the-red-zone)
8. [Variadic functions and AL](#8-variadic-functions-and-al)
9. [Structs: classification, hidden pointers and `__int128`](#9-structs-classification-hidden-pointers-and-__int128)
10. [Writing a function in NASM and AT&T syntax](#10-writing-a-function-in-nasm-and-att-syntax)
11. [The Windows x64 ABI](#11-the-windows-x64-abi)
12. [Mixing assembly and C](#12-mixing-assembly-and-c)
13. [Recursion and local variables](#13-recursion-and-local-variables)
14. [Linux system calls](#14-linux-system-calls)
15. [A libc-free toolkit](#15-a-libc-free-toolkit)
16. [Process startup and a cat clone](#16-process-startup-and-a-cat-clone)
17. [Memory from the kernel: `brk` and `mmap`](#17-memory-from-the-kernel-brk-and-mmap)
18. [Processes and threads: `fork`, `execve`, `wait4`, `clone`](#18-processes-and-threads-fork-execve-wait4-clone)
19. [Signals in pure assembly](#19-signals-in-pure-assembly)
20. [Linking: static, dynamic, `-nostdlib` and linker scripts](#20-linking-static-dynamic--nostdlib-and-linker-scripts)
21. [Position-independent code, the GOT, the PLT and relocations](#21-position-independent-code-the-got-the-plt-and-relocations)
22. [A shared library in assembly and symbol visibility](#22-a-shared-library-in-assembly-and-symbol-visibility)
23. [Thread-local storage](#23-thread-local-storage)
24. [CFI directives and backtraces](#24-cfi-directives-and-backtraces)
25. [ARM64 comparison](#25-arm64-comparison)
26. [Common pitfalls](#26-common-pitfalls)
27. [Cheat sheet](#27-cheat-sheet)
28. [Official references](#28-official-references)

---

## 1. Calls and returns

x86-64 has a hardware stack: the register `rsp` points to the last value pushed, and the stack **grows down** (toward lower addresses). Two instructions build function calls on top of it:

| Instruction | Does exactly this |
|---|---|
| `call target` | `push` the address of the next instruction (the **return address**), then `jmp target` |
| `ret` | `pop` an address into `rip` (jump there) |
| `ret imm16` | `pop rip`, then `rsp += imm16` (used by 32-bit `stdcall`; almost never in 64-bit code) |
| `call reg` / `call [mem]` | indirect call: the target comes from a register or memory (function pointers, vtables, the GOT) |
| `jmp target` at the end of a function | a **tail call**: the callee will `ret` straight to *our* caller |

So a return address is just a number on the stack. Nothing in the CPU checks that `ret` returns where `call` came from (unless the CET shadow stack is enabled, see [guide 05](05-advanced-topics.md)). That is why stack buffer overflows were so dangerous, and also why you can read the return address like any other value.

On ARM64, `bl` puts the return address in the **link register** `x30` instead of memory, and `ret` jumps to `x30`. A leaf function on ARM64 never touches the stack for the return address; on x86-64 every `call` writes 8 bytes to memory.

The demo calls a function, reads the return address from `[rsp]` inside it, and compares it with the address of the label after the `call`. It also shows the old 32-bit trick for reading `rip` (`call` the next instruction and `pop`), which x86-64 replaces with `lea reg, [rip + label]`.

```asm
// file: callret.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    push    rbx                     # keep rsp 16-byte aligned (see section 6)

    call    whoami                  # pushes the address of after_call
after_call:
    mov     rbx, rax                # rax = return address seen by whoami
    lea     rsi, [rip + after_call]
    lea     rdi, [rip + fmt1]
    mov     rdx, rbx
    xor     eax, eax
    call    printf@PLT

    # The 32-bit way to get the current address: call the next instruction
    call    1f
1:  pop     rsi                     # rsi = address of label 1
    lea     rdx, [rip + 1b]         # the 64-bit way: RIP-relative lea
    lea     rdi, [rip + fmt2]
    xor     eax, eax
    call    printf@PLT

    # An indirect call through a register, then a tail call
    lea     rax, [rip + answer]
    call    rax
    mov     esi, eax
    lea     rdi, [rip + fmt3]
    xor     eax, eax
    call    printf@PLT

    call    tail_caller
    mov     esi, eax
    lea     rdi, [rip + fmt4]
    xor     eax, eax
    call    printf@PLT

    xor     eax, eax
    pop     rbx
    ret

whoami:
    mov     rax, [rsp]              # the return address is on top of the stack
    ret

answer:
    mov     eax, 42
    ret

tail_caller:                        # "return answer() + 0" without a new frame:
    jmp     answer                  # answer's ret goes straight back to main

    .section .rodata
fmt1: .asciz "return address %#lx, label after_call %#lx\n"
fmt2: .asciz "call/pop gives %#lx, lea [rip+1b] gives %#lx\n"
fmt3: .asciz "call rax -> %d\n"
fmt4: .asciz "tail call -> %d\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc callret.S -o callret && ./callret
return address 0x<any>, label after_call 0x<any>
call/pop gives 0x<any>, lea [rip+1b] gives 0x<any>
call rax -> 42
tail call -> 42
```

The two numbers on each line are always equal (the exact values depend on your toolchain, so they are hidden here). Note `call printf@PLT`: the call goes through the PLT because `printf` lives in a shared library ([section 21](#21-position-independent-code-the-got-the-plt-and-relocations)), and every data address is RIP-relative so that the code works at any load address.

> **PIE by default, or not.** Debian, Ubuntu, Fedora and Arch configure GCC with `--enable-default-pie`, so `gcc x.S -o x` makes a **position-independent executable** that the kernel loads at a random address on every run (ASLR). The GCC 16 on the test machine (openSUSE) does *not* default to PIE: its executables load at the fixed address `0x400000`, and the compiler output in this guide shows things like `mov edi, OFFSET FLAT:.LC0` (an absolute address) where a PIE build would have `lea rdi, .LC0[rip]`. Check yours with `gcc -v 2>&1 | grep -o default-pie`. All assembly in this guide uses RIP-relative addressing and `@PLT` calls, so it builds and runs either way; [section 21](#21-position-independent-code-the-got-the-plt-and-relocations) passes `-pie` or `-no-pie` explicitly wherever the difference is the point.

> **Never use the `call`/`pop` trick in 64-bit code.** Modern CPUs predict `ret` targets with a small *return stack buffer*. A `call` that is never matched by a `ret` desynchronizes it and every following `ret` in the call chain is mispredicted. `lea reg, [rip + label]` is one instruction and has no such cost.

---

## 2. Stack frames

A **stack frame** is the part of the stack that belongs to one active function call: its return address, saved registers, local variables and outgoing stack arguments. There are two common layouts.

### 2.1 With a frame pointer (`rbp`)

```text
            higher addresses
        +------------------------+
        | caller's frame ...     |
        | stack arg 8 (if any)   |  [rbp + 24]
        | stack arg 7 (if any)   |  [rbp + 16]
        | return address         |  [rbp + 8]     <- pushed by call
rbp ->  | saved rbp of caller    |  [rbp]         <- push rbp
        | local variable a       |  [rbp - 8]
        | local variable b       |  [rbp - 16]
        | ...                    |
rsp ->  | (16-byte aligned)      |
        +------------------------+
            lower addresses
```

The prologue and epilogue:

```asm
func:
    push    rbp             # save caller's frame pointer
    mov     rbp, rsp        # rbp = base of our frame
    sub     rsp, 32         # room for locals (keep it a multiple of 16)
    ...                     # locals at [rbp - 8], [rbp - 16], ...
    leave                   # = mov rsp, rbp ; pop rbp
    ret
```

`enter 32, 0` does the same as the first three instructions, but it is slow (about 10 or more micro-operations) and no compiler emits it. `leave` is cheap and common.

The saved `rbp` values form a **linked list** through the stack: `[rbp]` is the caller's `rbp`, `[[rbp]]` its caller's, and so on, and `[rbp + 8]` is always the return address of the current frame. Debuggers, profilers (`perf --call-graph fp`) and simple crash handlers walk this list.

### 2.2 Without a frame pointer

GCC and Clang omit the frame pointer at `-O1` and above on x86-64 (`-fomit-frame-pointer`), which frees `rbp` as a sixteenth general-purpose register. Locals are then addressed from `rsp`:

```asm
func:
    sub     rsp, 24         # 24, not 32: the call pushed 8 bytes, 8 + 24 = 32
    mov     [rsp + 8], rdi  # locals at [rsp + 0..23]
    ...
    add     rsp, 24
    ret
```

Without `rbp` a debugger cannot find the caller's frame by following a chain; it needs **unwind tables** (`.eh_frame`, generated from CFI directives, [section 24](#24-cfi-directives-and-backtraces)). Since 2023, Fedora, Ubuntu (24.04 and later) and Arch build their distribution packages with `-fno-omit-frame-pointer` again, because frame-pointer stack walking is much cheaper for profilers; the cost is about 1% of speed in most benchmarks.

Here is what GCC 16 produces for the same small function both ways:

```c
// file: frame.c
long sum3(long a, long b, long c) {
    volatile long tmp[2];       // volatile: force real stack locals
    tmp[0] = a + b;
    tmp[1] = tmp[0] + c;
    return tmp[1];
}
```

```console
$ gcc -O1 -fno-omit-frame-pointer -masm=intel -S frame.c -o - | grep -vE '^\s*\.(file|text|globl|type|size|ident|section|p2align|cfi)'
	.intel_syntax noprefix
"sum3":
.LFB0:
	push	rbp
	mov	rbp, rsp
	add	rdi, rsi
	mov	QWORD PTR [rbp-16], rdi
	add	rdx, QWORD PTR [rbp-16]
	mov	QWORD PTR [rbp-8], rdx
	mov	rax, QWORD PTR [rbp-8]
	pop	rbp
	ret
.LFE0:
$ gcc -O1 -masm=intel -S frame.c -o - | grep -vE '^\s*\.(file|text|globl|type|size|ident|section|p2align|cfi)'
	.intel_syntax noprefix
"sum3":
.LFB0:
	add	rdi, rsi
	mov	QWORD PTR [rsp-24], rdi
	add	rdx, QWORD PTR [rsp-24]
	mov	QWORD PTR [rsp-16], rdx
	mov	rax, QWORD PTR [rsp-16]
	ret
.LFE0:
```

Two surprises. First, there is no `sub rsp`: the locals are *below* `rsp`, at negative offsets. That is the **red zone** ([section 7](#7-the-red-zone)), and it is legal only because `sum3` calls nothing. Second, GCC 16 puts **symbol names in double quotes** in its Intel-syntax output (`"sum3":`, `call "make"`). In Intel syntax a bare name like `rax` or `byte` would be read as a register or keyword, so GCC now quotes every symbol to remove the ambiguity; GAS accepts quoted names. Older GCC versions print them bare. Keep this in mind when you `grep` compiler output.

### 2.3 Walking the frame-pointer chain

This program builds a chain `main → a → b → c` where every function sets up `rbp`. Function `c` walks the chain and prints, for each frame, which label the return address points to.

```asm
// file: fpwalk.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    push    rbp
    mov     rbp, rsp
    call    a
ret_main:
    xor     eax, eax
    pop     rbp
    ret

a:  push    rbp
    mov     rbp, rsp
    call    b
ret_a:
    pop     rbp
    ret

b:  push    rbp
    mov     rbp, rsp
    call    c
ret_b:
    pop     rbp
    ret

# c walks the chain: rbx = current frame, prints [rbx+8] until main's frame
c:  push    rbp
    mov     rbp, rsp
    push    rbx
    push    r12
    mov     rbx, rbp
    xor     r12d, r12d              # depth counter
.Lwalk:
    mov     rdx, [rbx + 8]          # return address of this frame
    lea     rcx, [rip + name_main]
    lea     rax, [rip + ret_main]
    cmp     rdx, rax
    je      .Lprint
    lea     rcx, [rip + name_a]
    lea     rax, [rip + ret_a]
    cmp     rdx, rax
    je      .Lprint
    lea     rcx, [rip + name_b]
    lea     rax, [rip + ret_b]
    cmp     rdx, rax
    je      .Lprint
    jmp     .Ldone                  # not one of ours: main's caller (libc)
.Lprint:
    lea     rdi, [rip + fmt]
    mov     esi, r12d
    mov     rdx, rcx                # the name
    xor     eax, eax
    call    printf@PLT
    inc     r12d
    mov     rbx, [rbx]              # follow the saved rbp to the caller's frame
    jmp     .Lwalk
.Ldone:
    pop     r12
    pop     rbx
    pop     rbp
    ret

    .section .rodata
fmt:       .asciz "frame %d returns into %s\n"
name_main: .asciz "main (ret_main)"
name_a:    .asciz "a (ret_a)"
name_b:    .asciz "b (ret_b)"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc fpwalk.S -o fpwalk && ./fpwalk
frame 0 returns into b (ret_b)
frame 1 returns into a (ret_a)
frame 2 returns into main (ret_main)
```

The walk stops after `main`'s frame because `main`'s caller, `__libc_start_call_main`, was compiled without a frame pointer, so the "saved rbp" we would follow next is whatever that function had in `rbp`. That is exactly the weakness of frame-pointer unwinding: one function without a frame pointer breaks the chain.

---

## 3. The System V AMD64 ABI: register roles

The **System V Application Binary Interface, AMD64 Architecture Processor Supplement** (usually just "the psABI") is the contract used by Linux, the BSDs, Solaris and (with small changes) macOS. It fixes how arguments are passed, which registers a function may destroy, how the stack is aligned, how structs are laid out, the ELF relocation types and thread-local storage. The current version is maintained on GitLab ([references](#28-official-references)).

| Register | Role | Preserved across calls? |
|---|---|---|
| `rax` | return value (first part); number of vector registers for variadic calls (`al`); syscall number | no |
| `rbx` | general | **yes** |
| `rcx` | argument 4 | no |
| `rdx` | argument 3; return value second part | no |
| `rsi` | argument 2 | no |
| `rdi` | argument 1 | no |
| `rbp` | frame pointer (optional), else general | **yes** |
| `rsp` | stack pointer | **yes** (must be restored) |
| `r8`, `r9` | arguments 5 and 6 | no |
| `r10` | static chain pointer (nested functions); syscall argument 4 | no |
| `r11` | scratch (destroyed by `syscall` and by PLT stubs) | no |
| `r12`–`r15` | general | **yes** |
| `xmm0`–`xmm1` | float/double arguments 1–2; return values | no |
| `xmm2`–`xmm7` | float/double arguments 3–8 | no |
| `xmm8`–`xmm15` (and `ymm`/`zmm` 16–31) | scratch | no |
| `k0`–`k7` (AVX-512 masks) | scratch | no |
| x87 `st0`–`st7` | `long double` return in `st0` (and `st1` for complex) | no; must be empty on entry and exit (except return values) |
| `rflags` | DF (direction flag) must be **0** on entry and exit; other flags are scratch | DF yes |
| `mxcsr` | control bits (rounding, FTZ/DAZ) preserved; status bits scratch | control bits yes |
| x87 control word | preserved | yes |
| `fs` base | thread pointer (TLS, [section 23](#23-thread-local-storage)) | do not touch |

Memorize the integer argument order with a phrase: **"Diane's Silk Dress Costs $89"**: `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`.

Rules that follow from the table:

- After any `call`, assume `rax`, `rcx`, `rdx`, `rsi`, `rdi`, `r8`–`r11`, all vector registers and the flags are destroyed.
- Values that must survive a call go in `rbx`, `rbp`, `r12`–`r15` (which you must save on entry and restore on exit) or on the stack.
- A **leaf function** (one that calls nothing) that only uses the scratch registers needs no prologue at all.
- **No** vector register is callee-saved on System V. (On Windows `xmm6`–`xmm15` are; [section 11](#11-the-windows-x64-abi).)
- When AVX code returns to code that might run SSE instructions, execute `vzeroupper` first ([guide 04](04-floating-point-and-simd.md) explains the penalty).

---

## 4. Passing arguments and returning values

### 4.1 The rules for scalars

- The first six **integer-class** arguments (integers of any size, pointers, `bool`, `char`, enums) go in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, in order.
- The first eight **SSE-class** arguments (`float`, `double`, `__m128`, and `__m256`/`__m512` when the callee is compiled with AVX) go in `xmm0`–`xmm7`.
- The two sequences are counted **independently**. In `f(int a, double b, int c, double d)`, `a` is in `edi`, `b` in `xmm0`, `c` in `esi`, `d` in `xmm1`.
- Everything else is pushed on the stack **right to left**, so the 7th integer argument is at `[rsp + 8]` on entry to the callee (just above the return address), the 8th at `[rsp + 16]`, and so on. Each stack argument takes a multiple of 8 bytes.
- Results: integers and pointers in `rax`; a 128-bit result (or a two-eightbyte struct) in `rax` (low) and `rdx` (high); `float`/`double` in `xmm0`; a struct of two doubles in `xmm0` and `xmm1`; `long double` in `st0`.

> **Upper bits are garbage.** When an argument is narrower than 64 bits, only its own bits are defined. An `int` in `edi` says nothing about the top 32 bits of `rdi`, and a `char` in `dil` says nothing about bits 8–63. The callee must extend it (`movsxd rax, edi` for a signed `int`, `mov eax, edi` for `unsigned`). In practice GCC and Clang also *sign- or zero-extend `char` and `short` arguments to 32 bits* at the caller, and Clang relies on that in the callee; this is a de-facto rule that the psABI does not state. `bool` is zero-extended to at least 8 bits. Return values follow the same rule: a function returning `int` may leave garbage in the top half of `rax`.

### 4.2 Demo: integers, stack arguments and two-register results

```asm
// file: args.S
    .intel_syntax noprefix
    .text

# long sum8(long a, long b, long c, long d, long e, long f, long g, long h)
# a..f in rdi rsi rdx rcx r8 r9; g at [rsp+8], h at [rsp+16]
    .globl sum8
sum8:
    lea     rax, [rdi + rsi]
    add     rax, rdx
    add     rax, rcx
    add     rax, r8
    add     rax, r9
    add     rax, [rsp + 8]          # g
    add     rax, [rsp + 16]         # h
    ret

# long widen_wrong(int x): treats the int as if it were 64 bits
    .globl widen_wrong
widen_wrong:
    mov     rax, rdi                # top 32 bits are NOT defined
    ret

# long widen_right(int x)
    .globl widen_right
widen_right:
    movsxd  rax, edi                # sign-extend 32 -> 64
    ret

# struct qr { long q, r; } divmod(long a, long b): returned in rax:rdx
    .globl divmod
divmod:
    mov     rax, rdi
    cqo                             # rdx:rax = sign-extended rdi
    idiv    rsi                     # rax = quotient, rdx = remainder
    ret                             # both already where the ABI wants them

# double mix(int a, double b, int c, double d) = a*b + c*d
# a in edi, b in xmm0, c in esi, d in xmm1
    .globl mix
mix:
    cvtsi2sd xmm2, edi
    mulsd   xmm0, xmm2              # a*b
    cvtsi2sd xmm2, esi
    mulsd   xmm1, xmm2              # c*d
    addsd   xmm0, xmm1
    ret

# struct cplx { double re, im; } cmul(struct cplx x, struct cplx y)
# x in xmm0 (re), xmm1 (im); y in xmm2, xmm3; result in xmm0, xmm1
    .globl cmul
cmul:
    movapd  xmm4, xmm0
    mulsd   xmm4, xmm2              # x.re*y.re
    movapd  xmm5, xmm1
    mulsd   xmm5, xmm3              # x.im*y.im
    subsd   xmm4, xmm5              # re
    mulsd   xmm0, xmm3              # x.re*y.im
    mulsd   xmm1, xmm2              # x.im*y.re
    addsd   xmm1, xmm0              # im
    movapd  xmm0, xmm4
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: args_main.c
#include <stdio.h>

struct qr { long q, r; };
struct cplx { double re, im; };

long sum8(long, long, long, long, long, long, long, long);
long widen_wrong(int);
long widen_right(int);
struct qr divmod(long, long);
double mix(int, double, int, double);
struct cplx cmul(struct cplx, struct cplx);

int main(void) {
    printf("sum8 = %ld\n", sum8(1, 2, 3, 4, 5, 6, 7, 8));
    printf("widen_wrong(-1) = %ld\n", widen_wrong(-1));
    printf("widen_right(-1) = %ld\n", widen_right(-1));
    struct qr d = divmod(-17, 5);
    printf("divmod(-17, 5) = q %ld r %ld\n", d.q, d.r);
    printf("mix(2, 1.5, 3, 0.25) = %g\n", mix(2, 1.5, 3, 0.25));
    struct cplx z = cmul((struct cplx){1, 2}, (struct cplx){3, 4});
    printf("(1+2i)(3+4i) = %g%+gi\n", z.re, z.im);
}
```

```console
$ gcc -O2 args_main.c args.S -o args && ./args
sum8 = 36
widen_wrong(-1) = 4294967295
widen_right(-1) = -1
divmod(-17, 5) = q -3 r -2
mix(2, 1.5, 3, 0.25) = 3.75
(1+2i)(3+4i) = -5+10i
```

`widen_wrong(-1)` returned 4294967295, not −1: the caller loaded `-1` with `mov edi, -1`, and every write to a 32-bit register zeroes the upper half, so `rdi` was `0x00000000ffffffff`. With a different caller the top half could be anything. Always extend narrow arguments yourself.

To see where the 7th and 8th arguments go, look at the caller:

```console
$ gcc -O2 -masm=intel -S args_main.c -o - | grep -v cfi | grep -B8 -A1 'call	"sum8"'
	mov	r9d, 6
	mov	r8d, 5
	mov	ecx, 4
	push	8
	mov	edx, 3
	mov	esi, 2
	mov	edi, 1
	push	7
	call	"sum8"
	mov	edi, OFFSET FLAT:.LC0
```

`push 8` then `push 7`: right to left, so `g` (7) ends up at the lower address, which is `[rsp + 8]` in the callee once `call` has pushed the return address. Then the caller pops them with `add rsp, 16` (the **caller cleans up** the stack arguments; the callee just returns with `ret`).

---

## 5. Callee-saved registers

`rbx`, `rbp`, `r12`, `r13`, `r14`, `r15` (and `rsp`) belong to the caller. If your function uses one, save it first and restore it before `ret`. Forgetting this is the most common ABI bug in hand-written assembly, and it is nasty: the program works until the compiler happens to keep something important in that register across the call, often only at `-O2`.

This demo writes a small **ABI checker** in assembly: `check_call(fn, arg)` fills the six callee-saved registers with known values, calls `fn(arg)`, then reports a bitmask of registers that changed. It is a tiny version of what tools like `checkasm` (used by FFmpeg and dav1d) do for every hand-written function.

```asm
// file: abicheck.S
    .intel_syntax noprefix
    .text

# unsigned check_call(long (*fn)(long), long arg)
# returns a bitmask: bit0 rbx, bit1 rbp, bit2 r12, bit3 r13, bit4 r14, bit5 r15
    .globl check_call
check_call:
    push    rbx
    push    rbp
    push    r12
    push    r13
    push    r14
    push    r15
    sub     rsp, 8                  # 6 pushes + return address = 56; +8 = 64 (aligned)

    mov     rax, rdi                # fn
    mov     rdi, rsi                # its argument
    movabs  rbx, 0x1111111111111111
    movabs  rbp, 0x2222222222222222
    movabs  r12, 0x3333333333333333
    movabs  r13, 0x4444444444444444
    movabs  r14, 0x5555555555555555
    movabs  r15, 0x6666666666666666
    call    rax

    xor     eax, eax
    movabs  rcx, 0x1111111111111111
    cmp     rbx, rcx
    setne   dl
    or      al, dl
    movabs  rcx, 0x2222222222222222
    cmp     rbp, rcx
    setne   dl
    shl     dl, 1
    or      al, dl
    movabs  rcx, 0x3333333333333333
    cmp     r12, rcx
    setne   dl
    shl     dl, 2
    or      al, dl
    movabs  rcx, 0x4444444444444444
    cmp     r13, rcx
    setne   dl
    shl     dl, 3
    or      al, dl
    movabs  rcx, 0x5555555555555555
    cmp     r14, rcx
    setne   dl
    shl     dl, 4
    or      al, dl
    movabs  rcx, 0x6666666666666666
    cmp     r15, rcx
    setne   dl
    shl     dl, 5
    or      al, dl

    add     rsp, 8
    pop     r15
    pop     r14
    pop     r13
    pop     r12
    pop     rbp
    pop     rbx
    ret

# A correct function: uses rbx but saves it
    .globl good_square
good_square:
    push    rbx
    mov     rbx, rdi
    imul    rbx, rbx
    mov     rax, rbx
    pop     rbx
    ret

# A buggy function: uses rbx and r12 without saving them
    .globl bad_square
bad_square:
    mov     rbx, rdi
    imul    rbx, rbx
    mov     r12, rbx
    mov     rax, r12
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: abicheck_main.c
#include <stdio.h>
#include <stdlib.h>

unsigned check_call(long (*fn)(long), long arg);
long good_square(long);
long bad_square(long);
static long c_square(long x) { return x * x; }

static void report(const char *name, unsigned m) {
    static const char *regs[] = {"rbx", "rbp", "r12", "r13", "r14", "r15"};
    printf("%-12s", name);
    if (!m) { printf("ok\n"); return; }
    printf("CLOBBERED:");
    for (int i = 0; i < 6; i++)
        if (m & (1u << i)) printf(" %s", regs[i]);
    printf("\n");
}

int main(void) {
    report("c_square", check_call(c_square, 7));
    report("good_square", check_call(good_square, 7));
    report("bad_square", check_call(bad_square, 7));
}
```

```console
$ gcc -O2 abicheck_main.c abicheck.S -o abicheck && ./abicheck
c_square    ok
good_square ok
bad_square  CLOBBERED: rbx r12
```

A correct `check_call` itself must also follow the rules: it saves all six registers it is about to overwrite and keeps the stack aligned before its own `call`.

> **The direction flag.** The ABI also requires `DF = 0` (string instructions go *forward*) on every call and return. If you use `std` for a backward `rep movsb`, execute `cld` before you call anything or return. `rep movsb` with `DF = 1` in `memcpy` would copy in the wrong direction.

---

## 6. Stack alignment

**Rule:** `rsp` must be a multiple of 16 *immediately before* every `call` instruction. So on entry to a function, after `call` pushed 8 bytes, `rsp` is `16n + 8`. (With `__m256` or `__m512` arguments passed on the stack, the requirement is 32 or 64 at that point.)

How to keep it:

| Function does | On entry `rsp % 16` | Then |
|---|---|---|
| `push rbp` (frame pointer) | 8 | after the push it is 0: subtract a multiple of 16 for locals |
| no push | 8 | `sub rsp, 8` (or 24, 40, …) |
| pushes 1, 3, 5 registers | 8 | odd number of pushes makes it 0: subtract a multiple of 16 |
| pushes 2, 4, 6 registers | 8 | still 8: subtract 8, 24, … |

Why it matters: compilers assume the alignment and use instructions like `movaps` (move *aligned* packed singles) to spill vector registers to the stack. `movaps` with an address that is not a multiple of 16 raises a general-protection fault, which Linux reports as `SIGSEGV`. The classic victim is `printf` with a floating-point argument, because glibc's variadic prologue saves `xmm0`–`xmm7` with aligned stores when `al` is not zero.

```asm
// file: misalign.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    # BUG: no push/sub. On entry rsp % 16 == 8, so at the call below
    # rsp % 16 == 8 too: the ABI is violated.
    lea     rdi, [rip + fmt]
    movsd   xmm0, [rip + pi]
    mov     eax, 1                  # one vector register used (variadic call)
    call    printf@PLT
    xor     eax, eax
    ret

    .section .rodata
fmt: .asciz "pi = %f\n"
    .p2align 3
pi:  .double 3.14159265358979
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -g misalign.S -o misalign && ./misalign; echo "exit status $?"
bash: line 1: <any> Segmentation fault<any>./misalign
exit status 139
$ gdb -q -batch -ex run -ex 'x/i $pc' ./misalign 2>&1 | grep -E 'SIGSEGV|=>'
Program received signal SIGSEGV, Segmentation fault.
=> 0x7ffff7c6063b <printf+45>:	movaps %xmm0,0x50(%rsp)
```

The crash is *inside* glibc, far from the bug. The fix is one instruction: `push rbx` (or `sub rsp, 8`) at the start of `main` and the matching `pop`/`add` at the end.

```asm
// file: misalign_fixed.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    sub     rsp, 8                  # rsp % 16: 8 -> 0
    lea     rdi, [rip + fmt]
    movsd   xmm0, [rip + pi]
    mov     eax, 1
    call    printf@PLT
    xor     eax, eax
    add     rsp, 8
    ret

    .section .rodata
fmt: .asciz "pi = %f\n"
    .p2align 3
pi:  .double 3.14159265358979
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc misalign_fixed.S -o misalign_fixed && ./misalign_fixed
pi = 3.141593
```

> **Why "aligned before the call" and not "aligned on entry"?** Because then a function that pushes `rbp` (the most common prologue) gets an aligned `rsp` without any extra instruction. The `_start` entry point is different: the kernel starts a process with `rsp` itself 16-byte aligned and *no* return address ([section 16](#16-process-startup-and-a-cat-clone)).

---

## 7. The red zone

The System V ABI reserves the **128 bytes below `rsp`** as a *red zone*: signal handlers and interrupt handlers will not write there, so a function may use that area for temporary data without moving `rsp`. Leaf functions benefit most: they need no `sub`/`add` at all (we saw GCC do this in [section 2.2](#22-without-a-frame-pointer)).

Rules:

- Only valid until you `call` something: the `call` pushes the return address at `[rsp - 8]` and the callee will use the area below that.
- Anything further than 128 bytes below `rsp` can be overwritten at any moment.
- **Kernel code has no red zone** (the Linux kernel is built with `-mno-red-zone`), because the CPU pushes an interrupt frame directly onto the current stack. The same holds for bare-metal code ([guide 06](06-system-programming-and-bare-metal.md)).
- Windows x64 has **no red zone**: data below `rsp` can be destroyed at any time.

The demo proves the rule empirically. It writes one marker 64 bytes below `rsp` (inside the red zone) and another 512 bytes below (outside), then sends itself a signal with raw `kill` system calls (a `call` would itself write below `rsp`). The kernel builds the signal frame for the handler on the same stack, *below the red zone*, and the handler runs there.

```asm
// file: redzone.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    push    rbx
    # install handler for SIGUSR1 with libc's signal()
    mov     edi, 10                 # SIGUSR1
    lea     rsi, [rip + handler]
    call    signal@PLT

    mov     rax, 0xAAAAAAAA
    mov     [rsp - 64], rax         # inside the red zone
    mov     rax, 0xBBBBBBBB
    mov     [rsp - 512], rax        # outside the red zone

    mov     eax, 39                 # getpid
    syscall
    mov     edi, eax
    mov     esi, 10                 # SIGUSR1
    mov     eax, 62                 # kill(getpid(), SIGUSR1)
    syscall                         # the handler runs when this returns

    mov     rsi, [rsp - 64]         # read both markers back
    mov     rdx, [rsp - 512]
    lea     rdi, [rip + fmt]
    xor     eax, eax
    call    printf@PLT
    xor     eax, eax
    pop     rbx
    ret

handler:                            # does nothing; the kernel's frame is enough
    ret

    .section .rodata
fmt: .asciz "rsp-64: %#lx (red zone)   rsp-512: %#lx (outside)\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc redzone.S -o redzone && ./redzone
rsp-64: 0xaaaaaaaa (red zone)   rsp-512: 0 (outside)
```

The marker inside the red zone survived; the one 512 bytes down was overwritten by the signal frame (the saved registers, the floating-point state and the `siginfo` structure the kernel pushes).

Use `-mno-red-zone` when compiling C for kernels and bare-metal code; GCC then always moves `rsp` before using stack space.

---

## 8. Variadic functions and AL

A **variadic** function takes a variable number of arguments (`printf(const char *fmt, ...)`). The arguments travel in exactly the same registers as for a normal function; there are two extra rules:

1. Before calling a variadic function, set **`al` to an upper bound of the number of vector registers used** for arguments (0–8). The callee's prologue uses it to skip saving `xmm0`–`xmm7` when none were used. Setting `al` to 8 is always safe, but slower; `xor eax, eax` is correct when no float arguments are passed.
2. `float` arguments are **promoted to `double`** (C's default argument promotions), and `char`/`short` to `int`. So `printf("%f", x)` with a `float x` must pass a double in `xmm0`.

What GCC's prologue for a variadic function does with `al`:

```c
// file: va.c
#include <stdarg.h>
double vsum(int n, ...) {
    va_list ap;
    va_start(ap, n);
    double s = 0;
    for (int i = 0; i < n; i++) s += va_arg(ap, double);
    va_end(ap);
    return s;
}
```

```console
$ gcc -O2 -masm=intel -S va.c -o - | sed -n '/^"vsum":/,/^\.L7:/p' | grep -vE '^\s*\.(cfi|p2align)'
"vsum":
.LFB0:
	sub	rsp, 48
	test	al, al
	je	.L7
	movaps	XMMWORD PTR [rsp-88], xmm0
	movaps	XMMWORD PTR [rsp-72], xmm1
	movaps	XMMWORD PTR [rsp-56], xmm2
	movaps	XMMWORD PTR [rsp-40], xmm3
	movaps	XMMWORD PTR [rsp-24], xmm4
	movaps	XMMWORD PTR [rsp-8], xmm5
	movaps	XMMWORD PTR [rsp+8], xmm6
	movaps	XMMWORD PTR [rsp+24], xmm7
.L7:
```

The prologue tests `al` and jumps over the eight `movaps` stores of `xmm0`–`xmm7` into the **register save area** when `al` is zero. `va_arg` later reads the doubles from that area. (A general variadic function also stores `rsi`, `rdx`, `rcx`, `r8` and `r9` there; GCC saw that this `va_arg` only ever reads `double`s and dropped those stores.) Notice that the `movaps` stores are 16-byte aligned stores: this is the code that crashed in [section 6](#6-stack-alignment). If you pass a double but set `al` to 0, the callee never saves `xmm0`, and `va_arg` reads whatever was in the save area:

```asm
// file: al_demo.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    push    rbx
    # correct: al = 1
    mov     edi, 2
    movsd   xmm0, [rip + one]
    movsd   xmm1, [rip + two]
    mov     eax, 2                  # 2 vector registers used
    call    vsum
    lea     rdi, [rip + fmt_ok]
    mov     eax, 1                  # printf gets one double in xmm0
    call    printf@PLT

    # wrong: al = 0, so vsum does not save xmm0/xmm1
    mov     edi, 2
    movsd   xmm0, [rip + one]
    movsd   xmm1, [rip + two]
    xor     eax, eax
    call    vsum
    lea     rdi, [rip + fmt_bad]
    mov     eax, 1
    call    printf@PLT

    xor     eax, eax
    pop     rbx
    ret

    .section .rodata
    .p2align 3
one: .double 1.0
two: .double 2.0
fmt_ok:  .asciz "al=2: vsum(1.0, 2.0) = %g\n"
fmt_bad: .asciz "al=0: vsum(1.0, 2.0) = %g\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -O2 al_demo.S va.c -o al_demo && ./al_demo
al=2: vsum(1.0, 2.0) = 3
al=0: vsum(1.0, 2.0) = 5
```

The wrong call returned garbage (here 5: whatever stale values were in the register save area; you may see another number), not an error: nothing checks `al`. Variadic functions are also the reason `printf` from assembly needs `xor eax, eax` even when you pass only integers: leaving a large random value in `al` is harmless with current glibc (any non-zero value means "save all eight"), but the psABI says the value must be an upper bound in the range 0–8.

---

## 9. Structs: classification, hidden pointers and `__int128`

### 9.1 The classification algorithm

How a struct or union is passed depends on its size and its members. The psABI algorithm, simplified:

1. If the object is **larger than 16 bytes** (two eightbytes), or has unaligned fields, it is class **MEMORY**. (Exception: a single `__m256`/`__m512` vector with AVX.)
2. If it has a non-trivial copy constructor or destructor (C++), it is passed by invisible reference.
3. Otherwise split it into **eightbytes** (8-byte chunks, offsets 0–7 and 8–15) and classify each one by the fields it contains:
   - only `float`/`double` (or vector) fields → **SSE**;
   - any integer or pointer field → **INTEGER** (INTEGER wins over SSE in a mixed eightbyte);
   - a `long double` → **X87** → in practice the whole struct becomes **MEMORY**.
4. Then each INTEGER eightbyte takes the next free integer register (`rdi`, `rsi`, …) and each SSE eightbyte the next free `xmm` register. Two SSE fields in one eightbyte (two `float`s) share **one** `xmm` register, packed in its low 64 bits.
5. If there are not enough free registers for **all** eightbytes of the argument, the **whole argument** goes on the stack (it is never split between registers and stack).

Results use the same classes: INTEGER eightbytes come back in `rax` then `rdx`, SSE eightbytes in `xmm0` then `xmm1`. A MEMORY result uses a **hidden pointer**: the caller allocates space and passes its address in `rdi` as an invisible first argument (so the real arguments shift by one register), and the callee returns that same address in `rax`.

| C type | Size | Eightbytes | Passed in | Returned in |
|---|---|---|---|---|
| `struct { long a, b; }` | 16 | INTEGER, INTEGER | `rdi`, `rsi` | `rax`, `rdx` |
| `struct { double x, y; }` | 16 | SSE, SSE | `xmm0`, `xmm1` | `xmm0`, `xmm1` |
| `struct { long a; double b; }` | 16 | INTEGER, SSE | `rdi`, `xmm0` | `rax`, `xmm0` |
| `struct { double a; long b; }` | 16 | SSE, INTEGER | `xmm0`, `rdi` | `xmm0`, `rax` |
| `struct { float x, y, z; }` | 12 | SSE (x, y), SSE (z) | `xmm0` (x low, y high), `xmm1` | `xmm0`, `xmm1` |
| `struct { int a; float b; }` | 8 | INTEGER (mixed) | `rdi` (a low, b's bits high) | `rax` |
| `struct { char c[16]; }` | 16 | INTEGER, INTEGER | `rdi`, `rsi` | `rax`, `rdx` |
| `struct { long a, b, c; }` | 24 | MEMORY | copy on the stack | hidden pointer in `rdi`, also returned in `rax` |
| `struct { long double x; }` | 16 | X87 → MEMORY | stack | `st0` (X87 return is the exception) |
| `__int128` | 16 | INTEGER, INTEGER | `rdi` (low), `rsi` (high) | `rax` (low), `rdx` (high) |

### 9.2 Demo: every class, implemented in assembly

```asm
// file: structs.S
    .intel_syntax noprefix
    .text

# struct mixed { long id; double w; }   mixed_scale(struct mixed m, double k)
# m.id in rdi, m.w in xmm0, k in xmm1; return id in rax, w in xmm0
    .globl mixed_scale
mixed_scale:
    lea     rax, [rdi + 1000]       # id + 1000
    mulsd   xmm0, xmm1              # w * k
    ret

# struct vec3 { float x, y, z; }  float vec3_sum(struct vec3 v)
# xmm0 = [x, y, ?, ?] (low 64 bits), xmm1 = [z, ...]
    .globl vec3_sum
vec3_sum:
    movaps  xmm2, xmm0
    shufps  xmm2, xmm2, 0x55        # broadcast element 1 (y)
    addss   xmm0, xmm2              # x + y
    addss   xmm0, xmm1              # + z
    ret

# struct pair { int a; float b; }  int pair_bits(struct pair p)
# both fields are in rdi: a = edi, b = bits 32..63
    .globl pair_bits
pair_bits:
    mov     rax, rdi
    shr     rax, 32                 # the float's bit pattern
    movd    xmm0, eax
    cvttss2si eax, xmm0             # (int)b
    add     eax, edi                # + a
    ret

# struct big { long a, b, c; }  struct big big_make(long x)
# MEMORY class: rdi = hidden pointer to the result, x is in rsi (shifted!)
    .globl big_make
big_make:
    mov     [rdi], rsi
    lea     rax, [rsi + rsi]
    mov     [rdi + 8], rax
    lea     rax, [rsi + rsi*2]
    mov     [rdi + 16], rax
    mov     rax, rdi                # must return the hidden pointer
    ret

# long big_sum(struct big b): MEMORY argument, copied onto the stack
# by the caller: b.a at [rsp+8], b.b at [rsp+16], b.c at [rsp+24]
    .globl big_sum
big_sum:
    mov     rax, [rsp + 8]
    add     rax, [rsp + 16]
    add     rax, [rsp + 24]
    ret

# unsigned __int128 mul64x64(unsigned long a, unsigned long b): full product
    .globl mul64x64
mul64x64:
    mov     rax, rdi
    mul     rsi                     # rdx:rax = rax * rsi
    ret                             # already the __int128 return registers

# __int128 add128(__int128 a, __int128 b): a in rsi:rdi, b in rcx:rdx
    .globl add128
add128:
    mov     rax, rdi
    add     rax, rdx                # low halves
    mov     rdx, rsi
    adc     rdx, rcx                # high halves plus carry
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: structs_main.c
#include <stdio.h>

struct mixed { long id; double w; };
struct vec3  { float x, y, z; };
struct pair  { int a; float b; };
struct big   { long a, b, c; };

struct mixed mixed_scale(struct mixed m, double k);
float vec3_sum(struct vec3 v);
int pair_bits(struct pair p);
struct big big_make(long x);
long big_sum(struct big b);
unsigned __int128 mul64x64(unsigned long a, unsigned long b);
__int128 add128(__int128 a, __int128 b);

static void print_u128(unsigned __int128 v) {
    char buf[40]; int i = 39; buf[i] = 0;
    do { buf[--i] = '0' + (int)(v % 10); v /= 10; } while (v);
    printf("%s", buf + i);
}

int main(void) {
    struct mixed m = mixed_scale((struct mixed){7, 2.5}, 4.0);
    printf("mixed_scale -> id %ld, w %g\n", m.id, m.w);
    printf("vec3_sum(1,2,3.5) = %g\n", vec3_sum((struct vec3){1, 2, 3.5f}));
    printf("pair_bits(40, 2.9) = %d\n", pair_bits((struct pair){40, 2.9f}));
    struct big b = big_make(5);
    printf("big_make(5) = {%ld, %ld, %ld}, big_sum = %ld\n", b.a, b.b, b.c, big_sum(b));
    unsigned __int128 p = mul64x64(0xFFFFFFFFFFFFFFFFul, 0xFFFFFFFFFFFFFFFFul);
    printf("(2^64-1)^2 = "); print_u128(p); printf("\n");
    __int128 s = add128((__int128)1 << 64, -1);
    printf("2^64 + (-1) = "); print_u128((unsigned __int128)s); printf("\n");
}
```

```console
$ gcc -O2 structs_main.c structs.S -o structs && ./structs
mixed_scale -> id 1007, w 10
vec3_sum(1,2,3.5) = 6.5
pair_bits(40, 2.9) = 42
big_make(5) = {5, 10, 15}, big_sum = 30
(2^64-1)^2 = 340282366920938463426481119284349108225
2^64 + (-1) = 18446744073709551615
```

All seven assembly functions agree with GCC about where every byte goes. Two details to notice:

- In `big_make`, the C argument `x` arrived in `rsi`, not `rdi`: the hidden result pointer took the first register.
- In `pair_bits`, the `float` field lives in the upper half of `rdi`, an *integer* register. When one eightbyte mixes integer and float fields, INTEGER wins.

### 9.3 Seeing the hidden pointer in compiler output

```c
// file: hidden.c
struct big { long a, b, c; };
struct big make(long x) { return (struct big){x, 2 * x, 3 * x}; }
long use(void) { struct big b = make(10); return b.c; }
```

```console
$ gcc -O2 -fno-inline -masm=intel -S hidden.c -o - | grep -vE '^\s*\.(file|text|globl|type|size|ident|section|p2align|cfi)|^\.LF'
	.intel_syntax noprefix
"make":
	lea	rdx, [rsi+rsi]
	mov	QWORD PTR [rdi], rsi
	mov	rax, rdi
	mov	QWORD PTR [rdi+8], rdx
	add	rdx, rsi
	mov	QWORD PTR [rdi+16], rdx
	ret
"use":
	sub	rsp, 40
	mov	esi, 10
	mov	rdi, rsp
	call	"make"
	mov	rax, QWORD PTR [rsp+16]
	add	rsp, 40
	ret
```

`make` stores through `rdi` and returns `rdi` in `rax`; `use` reserves 24+ bytes on its own stack, passes their address in `rdi` and the real argument `10` in `esi`.

### 9.4 Where `__int128` goes when registers run out

An `__int128` needs two consecutive integer registers. If only one is left, the whole value goes on the stack, 16-byte aligned, and the remaining register stays unused for this argument but **can** be used by a later scalar argument:

```c
// file: i128.c
long f(long a, long b, long c, long d, long e, __int128 x, long g) {
    return a + b + c + d + e + (long)(x >> 64) + g;
}
```

```console
$ gcc -O2 -masm=intel -S i128.c -o - | sed -n '/^"f":/,/ret/p' | grep -v cfi
"f":
.LFB0:
	add	rdi, rsi
	add	rdi, rdx
	add	rdi, rcx
	add	rdi, r8
	add	rdi, QWORD PTR [rsp+16]
	lea	rax, [rdi+r9]
	ret
```

`e` is in `r8`; `x` does not fit in `r9` alone, so it goes to the stack (high half at `[rsp + 16]`); `g` then takes the free `r9`. Rules like this are why you should check a compiler's output (`gcc -S`) whenever an assembly function takes an unusual mix of arguments.

---

## 10. Writing a function in NASM and AT&T syntax

The ABI does not care which assembler you use. Here is the same function, `long sum_array(const long *a, size_t n)`, in the three syntaxes of this series, all linked into one C program. ([Guide 01](01-foundations-and-toolchain.md) explains the syntax differences in detail.)

```asm
// file: sum_intel.S
    .intel_syntax noprefix
    .text
    .globl sum_intel
    .type sum_intel, @function
sum_intel:                          # rdi = a, rsi = n
    xor     eax, eax
    test    rsi, rsi
    jz      2f
1:  add     rax, [rdi]
    add     rdi, 8
    dec     rsi
    jnz     1b
2:  ret
    .size sum_intel, . - sum_intel
    .section .note.GNU-stack,"",@progbits
```

```asm
// file: sum_att.S
# AT&T: source first, % on registers, $ on immediates, size suffixes
    .text
    .globl sum_att
    .type sum_att, @function
sum_att:
    xorl    %eax, %eax
    testq   %rsi, %rsi
    jz      2f
1:  addq    (%rdi), %rax
    addq    $8, %rdi
    decq    %rsi
    jnz     1b
2:  ret
    .size sum_att, . - sum_att
    .section .note.GNU-stack,"",@progbits
```

```nasm
; file: sum_nasm.asm
; NASM: Intel syntax, "global" instead of .globl, ":function" for the ELF type
        default rel                     ; [label] means [rel label] (RIP-relative)
        section .text
        global  sum_nasm:function
sum_nasm:
        xor     eax, eax
        test    rsi, rsi
        jz      .done
.loop:  add     rax, [rdi]              ; .loop is local to sum_nasm
        add     rdi, 8
        dec     rsi
        jnz     .loop
.done:  ret
        section .note.GNU-stack noalloc noexec nowrite progbits
```

```c
// file: sum_main.c
#include <stdio.h>
long sum_intel(const long *, unsigned long);
long sum_att(const long *, unsigned long);
long sum_nasm(const long *, unsigned long);
int main(void) {
    long a[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    printf("%ld %ld %ld\n", sum_intel(a, 10), sum_att(a, 10), sum_nasm(a, 10));
}
```

```console
$ nasm -f elf64 sum_nasm.asm -o sum_nasm.o
$ gcc sum_main.c sum_intel.S sum_att.S sum_nasm.o -o sum && ./sum
55 55 55
$ objdump -d --no-show-raw-insn sum_nasm.o | tail -n +7
0000000000000000 <sum_nasm>:
   0:	xor    %eax,%eax
   2:	test   %rsi,%rsi
   5:	je     13 <sum_nasm.done>

0000000000000007 <sum_nasm.loop>:
   7:	add    (%rdi),%rax
   a:	add    $0x8,%rdi
   e:	dec    %rsi
  11:	jne    7 <sum_nasm.loop>

0000000000000013 <sum_nasm.done>:
  13:	ret
```

Always put `default rel` at the top of a NASM file for 64-bit code. Without it, `[label]` is an **absolute** 32-bit address, which fails to link into a PIE or a shared library (*relocation R_X86_64_32S ... can not be used when making a PIE object*). The `.type`/`.size` directives (GAS) and `:function` (NASM) are optional for executables, but they make `objdump`, `perf`, `gdb` and the dynamic linker treat the symbol as a function with a known size, and they are required for symbols exported from shared libraries to behave well.

---

## 11. The Windows x64 ABI

Windows on x86-64 uses its own calling convention (Microsoft calls it simply the *x64 calling convention*). If you write assembly for Windows, or for code that is called through function pointers from Windows code, these are the differences from System V:

| | System V AMD64 (Linux, macOS, BSD) | Windows x64 |
|---|---|---|
| Integer arguments | `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` | `rcx`, `rdx`, `r8`, `r9` |
| Float arguments | `xmm0`–`xmm7`, counted separately | `xmm0`–`xmm3`, **by position**: argument 2 is `rdx` *or* `xmm1` |
| Stack arguments start at (on entry) | `[rsp + 8]` | `[rsp + 40]` (after the 32-byte shadow space) |
| Shadow space | none | caller **must** reserve 32 bytes above the return address, even for functions with fewer than 4 arguments |
| Red zone | 128 bytes | **none** |
| Callee-saved | `rbx`, `rbp`, `r12`–`r15` | `rbx`, `rbp`, **`rdi`, `rsi`**, `r12`–`r15`, **`xmm6`–`xmm15`** |
| Structs | classified per eightbyte, up to 16 bytes in registers | only sizes 1, 2, 4, 8 in a register; everything else **by reference** (caller makes a copy) |
| Return | `rax`, `rax:rdx`, `xmm0`, `xmm0:xmm1` | `rax` or `xmm0` only; larger via hidden pointer in `rcx` |
| Variadic | `al` = number of vector registers | no `al`; float arguments are passed in **both** the `xmm` and the integer register |
| `long` | 64 bits (LP64) | **32 bits** (LLP64): use `long long` or `int64_t` |
| Alignment | 16 before `call` | 16 before `call` (same) |
| Unwinding | `.eh_frame` (optional but recommended) | **mandatory** unwind info (`.pdata`/`.xdata`) for every non-leaf function, or exceptions and crash dumps break |
| Kernel interface | stable `syscall` numbers | **no stable syscall ABI**: call `kernel32.dll`/`ntdll.dll` functions |
| Thread block | `fs` base = thread pointer | `gs:[0x30]` = TEB (Thread Environment Block) |

The **shadow space** (also called *home space*) is 32 bytes that the caller reserves just above the return address. The callee may use it to spill its four register arguments (debug builds do, so the debugger can find them) or as scratch space. A typical Windows function prologue:

```asm
func:                               ; rsp % 16 == 8 on entry
    push    rbx                     ; non-volatile register we use
    sub     rsp, 48                 ; 32 shadow + 8 for one stack arg + 8 to align
    ...
    mov     [rsp + 32], rax         ; 5th argument of the call below
    mov     rcx, ...                ; args 1-4 in rcx, rdx, r8, r9
    call    other
    ...
    add     rsp, 48
    pop     rbx
    ret
```

### 11.1 What was run: the Windows ABI on Linux with `ms_abi`

The test machine has no MinGW-w64 cross compiler (`x86_64-w64-mingw32-gcc`) and no Wine, so no Windows program was run. But GCC and Clang on Linux understand the Windows convention for individual functions: `__attribute__((ms_abi))`. That lets us write and *run* Windows-convention assembly on Linux, called from C.

```asm
// file: winabi.S
    .intel_syntax noprefix
    .text

# int64_t __attribute__((ms_abi)) win_sum5(int64_t a, b, c, d, e)
# Windows: a=rcx b=rdx c=r8 d=r9, e at [rsp+40] (8 return + 32 shadow)
    .globl win_sum5
win_sum5:
    lea     rax, [rcx + rdx]
    add     rax, r8
    add     rax, r9
    add     rax, [rsp + 40]
    ret

# double __attribute__((ms_abi)) win_mix(int a, double b, int c, double d)
# positional: a=ecx, b=xmm1 (2nd slot), c=r8d (3rd slot), d=xmm3 (4th slot)
    .globl win_mix
win_mix:
    cvtsi2sd xmm0, ecx
    mulsd   xmm0, xmm1
    cvtsi2sd xmm2, r8d
    mulsd   xmm2, xmm3
    addsd   xmm0, xmm2
    ret

# int64_t __attribute__((ms_abi)) win_call(int64_t (*fn)(int64_t,int64_t,int64_t,int64_t,int64_t))
# Calls fn(10, 20, 30, 40, 50) using the Windows convention:
# shadow space + 5th argument on the stack + alignment.
    .globl win_call
win_call:
    push    rbx                     # rsp % 16: 8 -> 0
    sub     rsp, 48                 # 32 shadow + 8 (arg 5) + 8 padding; still 0
    mov     rbx, rcx                # fn (rbx is non-volatile: saved above)
    mov     qword ptr [rsp + 32], 50  # 5th argument, just above the shadow space
    mov     ecx, 10
    mov     edx, 20
    mov     r8d, 30
    mov     r9d, 40
    call    rbx
    add     rsp, 48
    pop     rbx
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: winabi_main.c
#include <stdio.h>
#include <stdint.h>
#define WIN __attribute__((ms_abi))

WIN int64_t win_sum5(int64_t, int64_t, int64_t, int64_t, int64_t);
WIN double  win_mix(int, double, int, double);
WIN int64_t win_call(WIN int64_t (*fn)(int64_t, int64_t, int64_t, int64_t, int64_t));

/* A C function compiled with the Windows convention, called from asm */
WIN int64_t weighted(int64_t a, int64_t b, int64_t c, int64_t d, int64_t e) {
    return a + 2 * b + 3 * c + 4 * d + 5 * e;
}

int main(void) {
    printf("win_sum5 = %lld\n", (long long)win_sum5(1, 2, 3, 4, 5));
    printf("win_mix  = %g\n", win_mix(2, 1.5, 3, 0.25));
    printf("win_call(weighted) = %lld\n", (long long)win_call(weighted));
}
```

```console
$ gcc -O2 winabi_main.c winabi.S -o winabi && ./winabi
win_sum5 = 15
win_mix  = 3.75
win_call(weighted) = 550
```

The interesting part is what GCC does at the *boundary*. When a Windows-convention function calls an ordinary System V function, the System V callee may destroy `rsi`, `rdi` and `xmm6`–`xmm15`, which the Windows caller expects to be preserved. So GCC saves all of them:

```c
// file: boundary.c
void sysv_work(void);                                  /* System V */
__attribute__((ms_abi)) void from_windows(void) { sysv_work(); }
```

```console
$ gcc -O2 -masm=intel -S boundary.c -o - | sed -n '/^"from_windows":/,/ret/p' | grep -vE 'cfi|^\.L'
"from_windows":
	push	rdi
	push	rsi
	sub	rsp, 168
	movaps	XMMWORD PTR [rsp], xmm6
	movaps	XMMWORD PTR [rsp+16], xmm7
	movaps	XMMWORD PTR [rsp+32], xmm8
	movaps	XMMWORD PTR [rsp+48], xmm9
	movaps	XMMWORD PTR [rsp+64], xmm10
	movaps	XMMWORD PTR [rsp+80], xmm11
	movaps	XMMWORD PTR [rsp+96], xmm12
	movaps	XMMWORD PTR [rsp+112], xmm13
	movaps	XMMWORD PTR [rsp+128], xmm14
	movaps	XMMWORD PTR [rsp+144], xmm15
	call	"sysv_work"
	movaps	xmm6, XMMWORD PTR [rsp]
	movaps	xmm7, XMMWORD PTR [rsp+16]
	movaps	xmm8, XMMWORD PTR [rsp+32]
	movaps	xmm9, XMMWORD PTR [rsp+48]
	movaps	xmm10, XMMWORD PTR [rsp+64]
	movaps	xmm11, XMMWORD PTR [rsp+80]
	movaps	xmm12, XMMWORD PTR [rsp+96]
	movaps	xmm13, XMMWORD PTR [rsp+112]
	movaps	xmm14, XMMWORD PTR [rsp+128]
	movaps	xmm15, XMMWORD PTR [rsp+144]
	add	rsp, 168
	pop	rsi
	pop	rdi
	ret
```

Ten 16-byte `xmm` saves and two integer saves for a function whose body is one call. This is the cost Wine and other Windows/Linux bridges pay on every transition.

### 11.2 Compiler output for a real Windows target

Clang can compile for Windows on any host (`--target=x86_64-pc-windows-msvc`); compiling to assembly needs no Windows headers or libraries for code that includes none:

```c
// file: wincg.c
long long add6(long long a, long long b, long long c, long long d,
               long long e, long long f) { return a + b + c + d + e + f; }
long sizeof_long(void) { return sizeof(long); }
extern long long ext5(long long, long long, long long, long long, long long);
long long caller(void) { return ext5(1, 2, 3, 4, 5) + 1; }
```

```console
$ clang --target=x86_64-pc-windows-msvc -O2 -masm=intel -S wincg.c -o - | grep -vE '^\s*(\.|#)|^@|^\.L|^$' | head -24
add6:                                   # @add6
	add	rcx, rdx
	lea	rax, [r8 + r9]
	add	rax, rcx
	add	rax, qword ptr [rsp + 40]
	add	rax, qword ptr [rsp + 48]
	ret
sizeof_long:                            # @sizeof_long
	mov	eax, 4
	ret
caller:                                 # @caller
	sub	rsp, 40
	mov	qword ptr [rsp + 32], 5
	mov	ecx, 1
	mov	edx, 2
	mov	r8d, 3
	mov	r9d, 4
	call	ext5
	inc	rax
	add	rsp, 40
	ret
```

`add6` reads `e` and `f` at `[rsp + 40]` and `[rsp + 48]`: 8 for the return address plus the 32-byte shadow space. `sizeof_long` returns 4 (LLP64). `caller` reserves 40 bytes (32 shadow + 8 that both holds the 5th argument and restores 16-byte alignment) and stores `5` at `[rsp + 32]`.

### 11.3 A Windows program in NASM (assembled and linked, not run)

GNU `ld` on the test machine includes the `i386pep` emulation (PE32+, the 64-bit Windows executable format), so it can link a Windows `.exe`. A Windows process whose entry point returns ends with that return value as its exit code, so the smallest valid program needs no DLL at all:

```nasm
; file: win/tiny.asm
        bits 64
        default rel
        section .text
        global  start
start:                          ; called by the Windows loader like a function
        sub     rsp, 40         ; shadow space + alignment (not needed here; habit)
        mov     eax, 42         ; exit code
        add     rsp, 40
        ret
```

```console
$ cd win
$ nasm -f win64 tiny.asm -o tiny.obj
$ ld -m i386pep --subsystem console -e start tiny.obj -o tiny.exe
$ objdump -f tiny.exe | tail -n +2
tiny.exe:     file format pei-x86-64
architecture: i386:x86-64, flags 0x00000133:
HAS_RELOC, EXEC_P, HAS_SYMS, HAS_LOCALS, D_PAGED
start address 0x0000000140001000
$ objdump -p tiny.exe | grep -E '^(Magic|Subsystem|AddressOfEntryPoint|ImageBase|DllCharacteristics)'
Magic			020b	(PE32+)
AddressOfEntryPoint	0000000000001000
ImageBase		0000000140000000
Subsystem		00000003	(Windows CUI)
DllCharacteristics	00000000
```

It was **not run**: there is no Windows or Wine on the test machine. On Windows, `tiny.exe` followed by `echo %ERRORLEVEL%` prints `42`.

A real "Hello" calls `GetStdHandle`, `WriteFile` and `ExitProcess` from `kernel32.dll`. Linking it needs the import library `kernel32.lib` (from the Windows SDK, or `libkernel32.a` from MinGW-w64), which is not available here, so the next block was only **assembled**, to check that it is valid and to show the relocations the linker would resolve:

```nasm
; file: win/hello.asm
        bits 64
        default rel
        extern  GetStdHandle, WriteFile, ExitProcess
        section .text
        global  main
main:
        sub     rsp, 56                 ; 32 shadow + 8 (5th arg) + 8 (local) + 8 align
        mov     ecx, -11                ; STD_OUTPUT_HANDLE
        call    GetStdHandle            ; handle in rax
        mov     rcx, rax                ; hFile
        lea     rdx, [msg]              ; lpBuffer
        mov     r8d, msg_len            ; nNumberOfBytesToWrite
        lea     r9, [rsp + 40]          ; lpNumberOfBytesWritten (a local)
        mov     qword [rsp + 32], 0     ; lpOverlapped = NULL (5th argument)
        call    WriteFile
        xor     ecx, ecx
        call    ExitProcess             ; never returns
        section .rdata
msg:    db      "Hello from Windows x64", 13, 10
msg_len equ     $ - msg
```

```console
$ cd win
$ nasm -f win64 hello.asm -o hello.obj && objdump -r hello.obj

hello.obj:     file format pe-x86-64

RELOCATION RECORDS FOR [.text]:
OFFSET           TYPE              VALUE
000000000000000a IMAGE_REL_AMD64_REL32  GetStdHandle
0000000000000014 IMAGE_REL_AMD64_REL32  .rdata
000000000000002d IMAGE_REL_AMD64_REL32  WriteFile
0000000000000034 IMAGE_REL_AMD64_REL32  ExitProcess
```

With MinGW-w64 installed you would link it with `x86_64-w64-mingw32-gcc -nostartfiles -e main hello.obj -lkernel32 -o hello.exe`; with Microsoft's tools, `link /subsystem:console /entry:main hello.obj kernel32.lib`. Real Windows code also needs **unwind information** for every function that changes `rsp` or saves registers: in MASM, `PROC FRAME` with `.allocstack`/`.savereg`/`.endprolog`; in NASM, hand-written `.pdata`/`.xdata` sections or the macros from a helper library; in GAS (MinGW), the `.seh_proc`, `.seh_stackalloc`, `.seh_endprologue` and `.seh_endproc` directives. Without it, Windows cannot unwind through the function when an exception is thrown, and the process is terminated.

---

## 12. Mixing assembly and C

You have already seen C calling assembly many times. This section covers the other direction, callbacks, global variables, and a complete `qsort` example where C library code calls an assembly comparator.

### 12.1 The checklist

When **C calls your assembly** function:

1. Declare it in C with the exact prototype; mark it `.globl` (and preferably `.type`/`.size`) in assembly.
2. Read arguments from the ABI registers; extend narrow ones yourself.
3. Save and restore any of `rbx`, `rbp`, `r12`–`r15` you use.
4. Return the result in `rax`/`xmm0` (and `rdx`/`xmm1` for two-part results).
5. Leave `DF = 0`, `rsp` exactly as you found it, and the x87 stack empty.

When **your assembly calls C** (or libc):

1. Put arguments in the ABI registers; stack arguments right to left.
2. Make `rsp` a multiple of 16 *at the `call` instruction*.
3. For variadic functions, set `al`.
4. Assume every scratch register (including all `xmm`) is destroyed by the call.
5. Use `call func@PLT` for functions that may live in a shared library and RIP-relative addressing for all data.

### 12.2 Callbacks, globals and C from assembly

`apply` is an assembly function that calls a C callback for each array element. It uses callee-saved registers to keep its state across the calls, writes to a global defined in C and increments a global counter defined in assembly.

```asm
// file: apply.S
    .intel_syntax noprefix

    .data
    .globl calls                    # a global variable defined in assembly
    .type calls, @object
    .size calls, 8
    .p2align 3
calls: .quad 0

    .text
# void apply(long *a, size_t n, long (*fn)(long))
# a[i] = fn(a[i]) for each i; also: last_result = a[n-1]; calls += n
    .globl apply
    .type apply, @function
apply:
    push    rbx
    push    r12
    push    r13                     # 3 pushes: rsp % 16 == 0 again
    mov     rbx, rdi                # a       (survives calls)
    mov     r12, rsi                # n       (survives calls)
    mov     r13, rdx                # fn      (survives calls)
    test    r12, r12
    jz      .Ldone
.Lloop:
    mov     rdi, [rbx]
    call    r13                     # rax = fn(*a)
    mov     [rbx], rax
    add     rbx, 8
    inc     qword ptr [rip + calls]
    dec     r12
    jnz     .Lloop
    mov     [rip + last_result], rax   # a global defined in C (same executable)
.Ldone:
    pop     r13
    pop     r12
    pop     rbx
    ret
    .size apply, . - apply

# double c_hypot_sum(const double *xy, size_t n): sum of hypot(x,y) using libm
    .globl c_hypot_sum
    .type c_hypot_sum, @function
c_hypot_sum:
    push    rbx
    push    r12
    sub     rsp, 24                 # 2 pushes + ret = 24; +24 = 48 (aligned), 16 bytes of locals
    mov     rbx, rdi
    mov     r12, rsi
    pxor    xmm0, xmm0
    movsd   [rsp], xmm0             # the running sum lives on the stack:
                                    # xmm registers do not survive calls
.Lh:
    test    r12, r12
    jz      .Lhdone
    movsd   xmm0, [rbx]
    movsd   xmm1, [rbx + 8]
    call    hypot@PLT
    addsd   xmm0, [rsp]
    movsd   [rsp], xmm0
    add     rbx, 16
    dec     r12
    jmp     .Lh
.Lhdone:
    movsd   xmm0, [rsp]
    add     rsp, 24
    pop     r12
    pop     rbx
    ret
    .size c_hypot_sum, . - c_hypot_sum
    .section .note.GNU-stack,"",@progbits
```

```c
// file: apply_main.c
#include <stdio.h>

extern long calls;                 /* defined in apply.S */
long last_result;                  /* used by apply.S */
void apply(long *a, unsigned long n, long (*fn)(long));
double c_hypot_sum(const double *xy, unsigned long n);

static long square(long x) { return x * x; }
static long negate(long x) { return -x; }

int main(void) {
    long a[] = {1, 2, 3, 4, 5};
    apply(a, 5, square);
    apply(a, 5, negate);
    for (int i = 0; i < 5; i++) printf("%ld ", a[i]);
    printf("\ncalls = %ld, last_result = %ld\n", calls, last_result);
    double xy[] = {3, 4, 5, 12, 8, 15};
    printf("hypot sum = %g\n", c_hypot_sum(xy, 3));
}
```

```console
$ gcc -O2 apply_main.c apply.S -lm -o apply && ./apply
-1 -4 -9 -16 -25
calls = 10, last_result = -25
hypot sum = 35
```

> **Globals and shared libraries.** `mov [rip + last_result], rax` works because `last_result` is in the same executable. If the variable lived in a *shared library*, a RIP-relative reference would fail to link; you would load its address from the GOT instead: `mov rcx, [rip + last_result@GOTPCREL]` then `mov [rcx], rax`. [Section 21](#21-position-independent-code-the-got-the-plt-and-relocations) explains why.

### 12.3 `qsort` with an assembly comparator

`qsort` calls the comparator with two `const void *` and expects an `int` that is negative, zero or positive. The classic bug is `return a - b`, which overflows for large values. The assembly version uses `setg`/`setl` to compute `(a > b) - (a < b)` without branches and without overflow. The `main` is also written in assembly: it calls `qsort`, `printf` and `puts`.

```asm
// file: qsort_asm.S
    .intel_syntax noprefix

    .data
    .p2align 3
nums:   .quad 42, -7, 9223372036854775807, 0, -9223372036854775808, 13, 42
        .equ NNUMS, (. - nums) / 8
words:  .quad w1, w2, w3, w4, w5
        .equ NWORDS, (. - words) / 8


    .text

# int cmp_long(const void *pa, const void *pb)
cmp_long:
    mov     rax, [rdi]
    mov     rdx, [rsi]
    xor     ecx, ecx
    cmp     rax, rdx
    setg    cl                      # cl = a > b
    setl    al                      # al = a < b
    movzx   eax, al
    sub     ecx, eax                # (a > b) - (a < b): -1, 0 or 1
    mov     eax, ecx
    ret

# int cmp_str(const void *pa, const void *pb): pa, pb point to char* elements
cmp_str:
    mov     rdi, [rdi]
    mov     rsi, [rsi]
    jmp     strcmp@PLT              # tail call: strcmp's result is ours

    .globl main
main:
    push    rbx
    push    r12
    push    r13                     # 3 pushes: aligned

    # qsort(nums, N, 8, cmp_long)
    lea     rdi, [rip + nums]
    mov     esi, NNUMS
    mov     edx, 8
    lea     rcx, [rip + cmp_long]
    call    qsort@PLT

    lea     rbx, [rip + nums]
    mov     r12d, NNUMS
1:  lea     rdi, [rip + fmt_num]
    mov     rsi, [rbx]
    xor     eax, eax
    call    printf@PLT
    add     rbx, 8
    dec     r12d
    jnz     1b
    lea     rdi, [rip + empty]
    call    puts@PLT

    # qsort(words, NWORDS, 8, cmp_str)
    lea     rdi, [rip + words]
    mov     esi, NWORDS
    mov     edx, 8
    lea     rcx, [rip + cmp_str]
    call    qsort@PLT

    lea     rbx, [rip + words]
    mov     r12d, NWORDS
2:  mov     rdi, [rbx]
    call    puts@PLT
    add     rbx, 8
    dec     r12d
    jnz     2b

    xor     eax, eax
    pop     r13
    pop     r12
    pop     rbx
    ret

    .section .rodata
w1: .asciz "pear"
w2: .asciz "apple"
w3: .asciz "fig"
w4: .asciz "banana"
w5: .asciz "cherry"
fmt_num: .asciz "%ld "
empty:   .asciz ""
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc qsort_asm.S -o qsort_asm && ./qsort_asm
-9223372036854775808 -7 0 13 42 42 9223372036854775807
apple
banana
cherry
fig
pear
```

> **Define `.equ` constants before you use them in Intel syntax.** The data (and the `.equ NNUMS` lines) come *before* the code here on purpose. In the first version of this file they were at the end, and the program crashed inside `qsort`. In GAS Intel syntax, `mov esi, NNUMS` with a symbol that is *not yet defined* is read as a **memory operand** `mov esi, DWORD PTR [NNUMS]`, because an unknown name could be a variable. It assembled without a warning and loaded 4 bytes from address 7. Define constants first, or write `mov esi, OFFSET NNUMS` to force the immediate. NASM has no such ambiguity: there, `[x]` is memory and `x` is always the value.

The `words` array holds **absolute addresses** (`.quad w1`). In a PIE or shared library that is allowed, but the dynamic linker must patch each of those 8-byte slots at load time (`R_X86_64_RELATIVE` relocations, [section 21](#21-position-independent-code-the-got-the-plt-and-relocations)). That is why such tables go in `.data` (or `.data.rel.ro`), never in `.rodata` or `.text`.

### 12.4 Calling assembly from C++ and other languages

C++ **mangles** names (`sum8` becomes `_Z4sum8llllllll`), so declare assembly functions inside `extern "C" { ... }`. Rust uses `unsafe extern "C" { fn sum8(...) -> i64; }`, Go uses its own internal ABI (Go assembly is a different dialect), Zig and Nim use `extern "c"`/`{.importc.}`. In every case the *C* ABI of this guide is the common language.

---

## 13. Recursion and local variables

### 13.1 Recursive functions

A recursive function is just a function that calls itself, so everything that must survive the inner call goes in a callee-saved register or on the stack. The demo has three classics: factorial, naive Fibonacci (two recursive calls, so one intermediate result must be kept across the second call) and the Towers of Hanoi (four live values and output in every call).

```asm
// file: recur.S
    .intel_syntax noprefix
    .text

# unsigned long fact(unsigned n)
    .globl fact
fact:
    cmp     edi, 1
    jbe     .Lone
    push    rbx                     # rsp aligned for the call
    mov     ebx, edi                # keep n across the call
    lea     edi, [rdi - 1]
    call    fact                    # rax = (n-1)!
    imul    rax, rbx                # n * (n-1)!
    pop     rbx
    ret
.Lone:
    mov     eax, 1
    ret

# unsigned long fib(unsigned n): fib(n-1) + fib(n-2)
    .globl fib
fib:
    cmp     edi, 2
    jb      .Lsmall                 # fib(0) = 0, fib(1) = 1
    push    rbx
    push    r12
    sub     rsp, 8                  # 2 pushes + ret + 8 = 32: aligned
    mov     ebx, edi
    lea     edi, [rbx - 1]
    call    fib
    mov     r12, rax                # fib(n-1) must survive the next call
    lea     edi, [rbx - 2]
    call    fib
    add     rax, r12
    add     rsp, 8
    pop     r12
    pop     rbx
    ret
.Lsmall:
    mov     eax, edi
    ret

# void hanoi(int n, char from, char to, char via)
    .globl hanoi
hanoi:
    test    edi, edi
    jz      .Lh_ret
    push    rbx
    push    r12
    push    r13
    push    r14
    push    r15                     # 5 pushes + ret = 48: aligned
    mov     ebx, edi                # n
    movzx   r12d, sil               # from
    movzx   r13d, dl                # to
    movzx   r14d, cl                # via
    # hanoi(n-1, from, via, to)
    lea     edi, [rbx - 1]
    mov     esi, r12d
    mov     edx, r14d
    mov     ecx, r13d
    call    hanoi
    # printf("move disk %d from %c to %c\n", n, from, to)
    lea     rdi, [rip + hfmt]
    mov     esi, ebx
    mov     edx, r12d
    mov     ecx, r13d
    xor     eax, eax
    call    printf@PLT
    # hanoi(n-1, via, to, from)
    lea     edi, [rbx - 1]
    mov     esi, r14d
    mov     edx, r13d
    mov     ecx, r12d
    call    hanoi
    pop     r15
    pop     r14
    pop     r13
    pop     r12
    pop     rbx
.Lh_ret:
    ret

    .section .rodata
hfmt: .asciz "move disk %d from %c to %c\n"
    .section .note.GNU-stack,"",@progbits
```

`r15` is pushed only to keep the stack aligned (an odd number of 8-byte pushes); `sub rsp, 8` would do the same.

```c
// file: recur_main.c
#include <stdio.h>
unsigned long fact(unsigned);
unsigned long fib(unsigned);
void hanoi(int, char, char, char);
int main(void) {
    printf("20! = %lu\n", fact(20));
    printf("fib(30) = %lu\n", fib(30));
    hanoi(3, 'A', 'C', 'B');
}
```

```console
$ gcc -O2 recur_main.c recur.S -o recur && ./recur
20! = 2432902008176640000
fib(30) = 832040
move disk 1 from A to C
move disk 2 from A to B
move disk 1 from C to B
move disk 3 from A to C
move disk 1 from B to A
move disk 2 from B to C
move disk 1 from A to C
```

### 13.2 Local variables and buffers on the stack

Locals live in the frame: reserve space with `sub rsp, N` (N keeps the alignment), address them as `[rsp + k]` or `[rbp - k]`, and release them with `add rsp, N` or `leave`. This function formats an unsigned number into a 32-byte local buffer, filling it backwards, and calls `puts`. A second function allocates a **variable-size** buffer on the stack (what C's `alloca` and variable-length arrays do): it subtracts the size from `rsp`, rounds `rsp` down to 16, and uses `rbp` to find its way back.

```asm
// file: locals.S
    .intel_syntax noprefix
    .text

# void print_u64(unsigned long v)
    .globl print_u64
print_u64:
    sub     rsp, 40                 # 32-byte buffer + 8 alignment
    lea     rsi, [rsp + 31]
    mov     byte ptr [rsi], 0       # terminating NUL
    mov     rax, rdi
    mov     ecx, 10
1:  xor     edx, edx
    div     rcx                     # rax = v / 10, rdx = v % 10
    add     dl, '0'
    dec     rsi
    mov     [rsi], dl
    test    rax, rax
    jnz     1b
    mov     rdi, rsi
    call    puts@PLT
    add     rsp, 40
    ret

# void stars(unsigned n): build a string of n '*' in a VLA, then puts it
    .globl stars
stars:
    push    rbp
    mov     rbp, rsp                # rbp remembers where the frame was
    lea     rax, [rdi + 1]          # n + 1 bytes
    sub     rsp, rax
    and     rsp, -16                # round down: keep 16-byte alignment
    mov     rcx, rdi                # count
    mov     rdx, rdi                # save n
    mov     rdi, rsp
    mov     al, '*'
    rep stosb                       # fill n bytes
    mov     byte ptr [rsp + rdx], 0
    mov     rdi, rsp
    call    puts@PLT
    leave                           # rsp = rbp; pop rbp: frees the VLA
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: locals_main.c
void print_u64(unsigned long);
void stars(unsigned);
int main(void) {
    print_u64(0);
    print_u64(18446744073709551615ul);
    stars(5);
    stars(40);
}
```

```console
$ gcc -O2 locals_main.c locals.S -o locals && ./locals
0
18446744073709551615
*****
****************************************
```

### 13.3 Stack depth is finite

The main thread's stack is limited by `ulimit -s` (8 MiB by default on most distributions); thread stacks are usually 8 MiB too, or whatever the creator chose. Every recursion level costs at least 16 bytes here (return address plus one saved register); real functions use much more. Past the limit the process touches the **guard page** below the stack and gets `SIGSEGV`.

```asm
// file: deep.S
    .intel_syntax noprefix
    .text
# unsigned long sum_to(unsigned long n): n + sum_to(n - 1), 16 bytes per level
    .globl sum_to
sum_to:
    test    rdi, rdi
    jz      1f
    push    rbx
    mov     rbx, rdi
    dec     rdi
    call    sum_to
    add     rax, rbx
    pop     rbx
    ret
1:  xor     eax, eax
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: deep_main.c
#include <stdio.h>
#include <stdlib.h>
unsigned long sum_to(unsigned long);
int main(int argc, char **argv) {
    unsigned long n = strtoul(argv[1], 0, 10);
    printf("sum_to(%lu) = %lu\n", n, sum_to(n));
}
```

```console
$ gcc -O2 deep_main.c deep.S -o deep
$ ulimit -s
8192
$ ./deep 100000
sum_to(100000) = 5000050000
$ ./deep 1000000; echo "exit status $?"
bash: line 1: <any> Segmentation fault<any>./deep 1000000
exit status 139
$ ulimit -s 32768; ./deep 1000000
sum_to(1000000) = 500000500000
```

One million levels × 16 bytes = 16 MB, more than the 8 MiB limit. Raising the limit (or using a loop) fixes it. Compilers turn simple tail recursion into loops at `-O2`; in assembly you do that yourself.

---

## 14. Linux system calls

### 14.1 The `syscall` instruction

A **system call** asks the kernel to do something a user program may not do itself: open a file, map memory, create a process. On x86-64 Linux the mechanism is the `syscall` instruction:

| Register | On entry | After `syscall` returns |
|---|---|---|
| `rax` | system call number | result, or **−errno** (a value in −4095 … −1) on failure |
| `rdi`, `rsi`, `rdx` | arguments 1, 2, 3 | preserved |
| **`r10`** | argument 4 (not `rcx`!) | preserved |
| `r8`, `r9` | arguments 5, 6 | preserved |
| `rcx` | — | **destroyed**: the CPU saves the return `rip` here |
| `r11` | — | **destroyed**: the CPU saves `rflags` here |
| everything else | — | preserved (including `rsp`, `rbx`, `rbp`, `r12`–`r15`, vector registers) |

The fourth argument moves from `rcx` (function ABI) to `r10` (syscall ABI) precisely because the `syscall` instruction itself overwrites `rcx` with the return address. There are at most six arguments; system calls never take arguments on the stack.

What the hardware does: `syscall` copies `rip` to `rcx` and `rflags` to `r11`, masks `rflags` with the `IA32_FMASK` MSR, switches to ring 0 and jumps to the address in the `IA32_LSTAR` MSR, which the kernel set at boot. It does **not** switch stacks; the kernel's entry code does that itself. `sysret` reverses it. The kernel side is in [guide 06](06-system-programming-and-bare-metal.md).

The C library wrappers (`write()`, `open()`) translate the kernel's `-errno` into `-1` plus the thread-local `errno` variable. When you call the kernel directly, you get the negative error code in `rax`. To test for failure: `cmp rax, -4095` then `jae error` (unsigned), or simply `test rax, rax` / `js error` for calls that never return large "negative-looking" successes (`mmap` can return addresses above 2⁶³ only in kernel space, so `js` works there too in practice; the unsigned comparison is the exact rule).

This demo shows the clobbers and an error return:

```asm
// file: sysregs.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    push    rbx
    mov     rcx, 0x1111                 # will be destroyed
    mov     r11, 0x2222                 # will be destroyed
    mov     r10, 0x3333                 # preserved (not used by getpid)
    mov     eax, 39                     # getpid
    syscall
after:
    mov     rbx, r11                    # save before printf destroys it
    lea     rdi, [rip + fmt1]
    mov     rsi, rcx
    lea     rdx, [rip + after]
    mov     r8, r10
    mov     rcx, rbx
    xor     eax, eax
    call    printf@PLT                  # rcx (=r11 value) printed as flags

    # open("/nonexistent", O_RDONLY) directly: returns -ENOENT
    mov     eax, 2                      # open
    lea     rdi, [rip + path]
    xor     esi, esi                    # O_RDONLY
    xor     edx, edx
    syscall
    lea     rdi, [rip + fmt2]
    mov     rsi, rax
    xor     eax, eax
    call    printf@PLT

    # the same through the libc wrapper: -1 and errno
    lea     rdi, [rip + path]
    xor     esi, esi
    xor     eax, eax
    call    open@PLT
    mov     ebx, eax
    call    __errno_location@PLT        # errno is thread-local: ask libc where it is
    lea     rdi, [rip + fmt3]
    mov     esi, ebx
    mov     edx, [rax]
    xor     eax, eax
    call    printf@PLT

    xor     eax, eax
    pop     rbx
    ret

    .section .rodata
path: .asciz "/nonexistent"
fmt1: .asciz "rcx = %#lx (label after: %#lx)\nr11 = %#lx (rflags), r10 = %#lx\n"
fmt2: .asciz "raw open: rax = %ld\n"
fmt3: .asciz "libc open: returns %d, errno = %d\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc sysregs.S -o sysregs && ./sysregs
rcx = 0x<any> (label after: 0x<any>)
r11 = 0x246 (rflags), r10 = 0x3333
raw open: rax = -2
libc open: returns -1, errno = 2
```

`rcx` holds the address of the instruction after `syscall` (both were `0x401193` on the test machine), and `r11` the flags as they were before the `syscall`: `0x246` = bit 9 `IF` (always set in user mode) + bit 6 `ZF` + bit 2 `PF` + bit 1 (reserved, always 1). ZF and PF were left over from earlier code. Note the format string's argument order: `printf` received `rcx`'s old value in `rsi` and so on, so the order of the `mov`s matters.

### 14.2 Getting syscall numbers

Numbers are **per architecture**: `write` is 1 on x86-64, 4 on i386, 64 on ARM64. Never copy numbers from a 32-bit table. In `.S` files (which go through the C preprocessor) you can include the kernel header and use names:

```asm
// file: sysnames.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    mov     eax, __NR_write
    mov     edi, 1
    lea     rsi, [rip + msg]
    mov     edx, OFFSET msg_len     # OFFSET: msg_len is defined further down
    syscall
    mov     eax, __NR_exit_group
    xor     edi, edi
    syscall
    .section .rodata
msg: .ascii "numbers from <asm/unistd.h>\n"
    .equ msg_len, . - msg
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static sysnames.S -o sysnames && ./sysnames
numbers from <asm/unistd.h>
$ grep -cE '#define __NR_' /usr/include/asm/unistd_64.h
386
```

The most useful numbers (from `/usr/include/asm/unistd_64.h`, the same on every x86-64 kernel, since the table only ever grows):

| # | Name | Arguments (`rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`) | Returns |
|---|---|---|---|
| 0 | `read` | fd, buf, count | bytes read (0 = end of file) |
| 1 | `write` | fd, buf, count | bytes written (may be fewer!) |
| 2 | `open` | path, flags, mode | fd (new code uses `openat`) |
| 3 | `close` | fd | 0 |
| 5 | `fstat` | fd, struct stat * | 0 |
| 8 | `lseek` | fd, offset, whence | new offset |
| 9 | `mmap` | addr, len, prot, flags, fd, offset | address |
| 10 | `mprotect` | addr, len, prot | 0 |
| 11 | `munmap` | addr, len | 0 |
| 12 | `brk` | new end (0 = query) | current end |
| 13 | `rt_sigaction` | sig, act, oldact, sigsetsize (8) | 0 |
| 14 | `rt_sigprocmask` | how, set, oldset, sigsetsize | 0 |
| 15 | `rt_sigreturn` | — (only from a signal restorer) | does not return normally |
| 16 | `ioctl` | fd, request, arg | depends |
| 22 | `pipe` | int fds[2] | 0 |
| 33 | `dup2` | oldfd, newfd | newfd |
| 35 | `nanosleep` | req, rem | 0 |
| 39 | `getpid` | — | pid |
| 56 | `clone` | flags, stack, parent_tid, child_tid, tls | child tid / 0 in child |
| 57 | `fork` | — | child pid / 0 in child |
| 59 | `execve` | path, argv, envp | only on error |
| 60 | `exit` | status | — (ends the **thread**) |
| 61 | `wait4` | pid, status *, options, rusage * | pid |
| 62 | `kill` | pid, sig | 0 |
| 63 | `uname` | struct utsname * | 0 |
| 158 | `arch_prctl` | code, addr | 0 (set/get `fs`/`gs` base) |
| 186 | `gettid` | — | thread id |
| 202 | `futex` | addr, op, val, timeout, addr2, val3 | depends |
| 217 | `getdents64` | fd, buf, count | bytes |
| 228 | `clock_gettime` | clock id, struct timespec * | 0 |
| 231 | `exit_group` | status | — (ends the **process**) |
| 257 | `openat` | dirfd (−100 = `AT_FDCWD`), path, flags, mode | fd |
| 293 | `pipe2` | fds, flags | 0 |
| 318 | `getrandom` | buf, len, flags | bytes |
| 435 | `clone3` | struct clone_args *, size | child tid / 0 |

> **`exit` vs `exit_group`.** `exit` (60) ends only the calling *thread*. In a single-threaded program that is the same as ending the process, which is why many tutorials use it. `exit_group` (231) ends all threads, and it is what libc's `_exit` uses. Prefer `exit_group` for "end the program".

> **The vDSO.** A few calls (`clock_gettime`, `gettimeofday`, `time`, `getcpu`, and `getrandom` since Linux 6.11) have a fast user-space implementation in the **vDSO**, a small shared library the kernel maps into every process (its address is in the auxiliary vector, [section 16](#16-process-startup-and-a-cat-clone)). glibc calls it automatically; a raw `syscall` instruction always enters the kernel and is slower for these.

### 14.3 Watching system calls with `strace`

`strace` intercepts system calls and prints them with decoded arguments. It is the best debugger for libc-free programs.

```console
$ strace ./sysnames 2>&1 >/dev/null
execve("./sysnames", ["./sysnames"], 0x<any> /* <any> vars */) = 0
write(1, "numbers from <asm/unistd.h>\n", 28) = 28
exit_group(0)                           = ?
+++ exited with 0 +++
```

### 14.4 The `int 0x80` trap

Old 32-bit tutorials use `int 0x80`. In a 64-bit process it still enters the kernel, but through the **32-bit** system call table: different numbers (`write` = 4, `exit` = 1), different registers (`ebx`, `ecx`, `edx`, `esi`, `edi`, `ebp`), and only the **low 32 bits** of each register are used. Every pointer above 4 GiB is truncated. The stack is always above 4 GiB, so a string on the stack cannot be printed:

```asm
// file: int80.S
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    # 1) a string in .rodata: in a static non-PIE binary it is below 4 GiB
    mov     eax, 4                  # 32-bit __NR_write
    mov     ebx, 1
    lea     ecx, [rip + msg]        # only 32 bits are used anyway
    mov     edx, OFFSET msg_len
    int     0x80
    mov     r12, rax                # 23 on success

    # 2) the same string copied to the stack: address ~0x7ffd........
    sub     rsp, 32
    movdqu  xmm0, [rip + msg]
    movdqu  [rsp], xmm0
    movdqu  xmm0, [rip + msg + 7]
    movdqu  [rsp + 7], xmm0
    mov     eax, 4
    mov     ebx, 1
    mov     rcx, rsp                # int 0x80 sees only ecx: truncated
    mov     edx, OFFSET msg_len
    int     0x80
    neg     eax                     # -EFAULT -> 14
    mov     edi, eax                # exit status = errno
    mov     eax, 60
    syscall
    .section .rodata
msg: .ascii "int 0x80 from .rodata\n"
    .equ msg_len, . - msg
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static -no-pie int80.S -o int80 && ./int80; echo "exit status $?"
int 0x80 from .rodata
exit status 14
```

Exit status 14 is `EFAULT` ("bad address"): the kernel tried to read the truncated pointer. (`int 0x80` works only when the kernel is built with `CONFIG_IA32_EMULATION`, which most distribution kernels are; some hardened kernels also disable it with the boot parameter `ia32_emulation=0`, and then it kills the process instead.) Use `syscall` in 64-bit code.

---

## 15. A libc-free toolkit

Without the C library you have no `printf`, no `strlen`, no `errno`. Here is a small runtime, written once and reused by the next sections: string length, a `write` loop that handles **partial writes** and **`EINTR`**, number formatting in decimal and hexadecimal, and an error-name table. Every function follows the System V ABI, so it can also be called from C.

```asm
// file: rt/sys.S
# rt/sys.S: a tiny libc-free runtime. System V ABI; no libc.
    .intel_syntax noprefix
    .text

# size_t rt_strlen(const char *s)
    .globl rt_strlen
    .type rt_strlen, @function
rt_strlen:
    mov     rax, rdi
1:  cmp     byte ptr [rax], 0
    je      2f
    inc     rax
    jmp     1b
2:  sub     rax, rdi
    ret
    .size rt_strlen, . - rt_strlen

# long rt_write_all(int fd, const void *buf, size_t len): 0 or -errno
# write() may write fewer bytes than asked (pipes, signals): loop until done.
    .globl rt_write_all
    .type rt_write_all, @function
rt_write_all:
1:  test    rdx, rdx
    jz      3f
    mov     eax, 1                  # write(fd, buf, len)
    syscall                         # rdi, rsi, rdx survive; rcx, r11 do not
    cmp     rax, -4                 # -EINTR: interrupted by a signal, retry
    je      1b
    test    rax, rax
    js      2f                      # other error: return -errno
    add     rsi, rax                # advance past what was written
    sub     rdx, rax
    jmp     1b
2:  ret
3:  xor     eax, eax
    ret
    .size rt_write_all, . - rt_write_all

# long rt_fputs(int fd, const char *s)
    .globl rt_fputs
    .type rt_fputs, @function
rt_fputs:
    push    rbx
    push    r12
    sub     rsp, 8
    mov     ebx, edi
    mov     r12, rsi
    mov     rdi, rsi
    call    rt_strlen
    mov     edi, ebx
    mov     rsi, r12
    mov     rdx, rax
    call    rt_write_all
    add     rsp, 8
    pop     r12
    pop     rbx
    ret
    .size rt_fputs, . - rt_fputs

# void rt_puts(const char *s): to stdout, no newline added
    .globl rt_puts
rt_puts:
    mov     rsi, rdi
    mov     edi, 1
    jmp     rt_fputs

# void rt_eputs(const char *s): to stderr
    .globl rt_eputs
rt_eputs:
    mov     rsi, rdi
    mov     edi, 2
    jmp     rt_fputs

# void rt_putc(int c)
    .globl rt_putc
rt_putc:
    sub     rsp, 24
    mov     [rsp], dil
    mov     edi, 1
    mov     rsi, rsp
    mov     edx, 1
    call    rt_write_all
    add     rsp, 24
    ret

# void rt_put_u64(unsigned long v): decimal
    .globl rt_put_u64
    .type rt_put_u64, @function
rt_put_u64:
    sub     rsp, 40                 # 32-byte buffer, keeps alignment
    lea     rsi, [rsp + 32]         # one past the end
    mov     rax, rdi
    mov     ecx, 10
1:  xor     edx, edx
    div     rcx
    add     dl, '0'
    dec     rsi
    mov     [rsi], dl
    test    rax, rax
    jnz     1b
    lea     rdx, [rsp + 32]
    sub     rdx, rsi                # length
    mov     edi, 1
    call    rt_write_all
    add     rsp, 40
    ret
    .size rt_put_u64, . - rt_put_u64

# void rt_put_i64(long v): signed decimal
    .globl rt_put_i64
rt_put_i64:
    test    rdi, rdi
    jns     rt_put_u64              # tail call for v >= 0
    push    rdi
    mov     edi, '-'
    call    rt_putc
    pop     rdi
    neg     rdi                     # also right for LONG_MIN (as unsigned)
    jmp     rt_put_u64

# void rt_put_hex(unsigned long v): "0x" + minimal hex digits
    .globl rt_put_hex
    .type rt_put_hex, @function
rt_put_hex:
    sub     rsp, 40
    lea     rsi, [rsp + 32]
    lea     r8, [rip + hexdigits]
1:  mov     eax, edi
    and     eax, 15
    movzx   eax, byte ptr [r8 + rax]
    dec     rsi
    mov     [rsi], al
    shr     rdi, 4
    jnz     1b
    sub     rsi, 2
    mov     word ptr [rsi], 0x7830  # "0x" (little-endian: '0' then 'x')
    lea     rdx, [rsp + 32]
    sub     rdx, rsi
    mov     edi, 1
    call    rt_write_all
    add     rsp, 40
    ret
    .size rt_put_hex, . - rt_put_hex

# noreturn void rt_exit(int status)
    .globl rt_exit
rt_exit:
    mov     eax, 231                # exit_group
    syscall
    ud2                             # never reached

# const char *rt_strerror(long err): err may be negative (-errno) or positive
    .globl rt_strerror
    .type rt_strerror, @function
rt_strerror:
    mov     rax, rdi
    neg     rax
    cmovs   rax, rdi                # rax = |err|
    lea     rdx, [rip + errtab]
    lea     rcx, [rip + errtab_end]
1:  cmp     rdx, rcx
    je      2f
    cmp     [rdx], eax              # entry: .long code, .long offset
    je      3f
    add     rdx, 8
    jmp     1b
2:  lea     rax, [rip + e_unknown]
    ret
3:  movsxd  rax, dword ptr [rdx + 4] # offset of the string from errtab
    lea     rcx, [rip + errtab]
    add     rax, rcx                # position-independent: no relocations
    ret
    .size rt_strerror, . - rt_strerror

    .section .rodata
hexdigits: .ascii "0123456789abcdef"
    .p2align 2
errtab:
    .long 1,  e_perm - errtab
    .long 2,  e_noent - errtab
    .long 4,  e_intr - errtab
    .long 5,  e_io - errtab
    .long 9,  e_badf - errtab
    .long 12, e_nomem - errtab
    .long 13, e_acces - errtab
    .long 14, e_fault - errtab
    .long 17, e_exist - errtab
    .long 20, e_notdir - errtab
    .long 21, e_isdir - errtab
    .long 22, e_inval - errtab
    .long 28, e_nospc - errtab
    .long 32, e_pipe - errtab
errtab_end:
e_perm:    .asciz "Operation not permitted"
e_noent:   .asciz "No such file or directory"
e_intr:    .asciz "Interrupted system call"
e_io:      .asciz "Input/output error"
e_badf:    .asciz "Bad file descriptor"
e_nomem:   .asciz "Cannot allocate memory"
e_acces:   .asciz "Permission denied"
e_fault:   .asciz "Bad address"
e_exist:   .asciz "File exists"
e_notdir:  .asciz "Not a directory"
e_isdir:   .asciz "Is a directory"
e_inval:   .asciz "Invalid argument"
e_nospc:   .asciz "No space left on device"
e_pipe:    .asciz "Broken pipe"
e_unknown: .asciz "Unknown error"
    .section .note.GNU-stack,"",@progbits
```

Two techniques worth copying:

- **Tail calls into shared code** (`rt_puts` just sets up arguments and `jmp`s to `rt_fputs`), and `jns rt_put_u64`: a conditional tail call.
- **The error table stores offsets, not pointers** (`.long e_noent - errtab`). The difference of two labels in the same section is a constant the assembler computes, so the table needs no relocations and works unchanged in static, PIE and shared builds. A table of `.quad e_noent` would need a run-time relocation for every entry in a PIE.

A test program, entry point `_start`, no libc:

```asm
// file: rt_test.S
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    lea     rdi, [rip + s1]
    call    rt_puts
    mov     rdi, -1234567890
    call    rt_put_i64
    mov     edi, 10
    call    rt_putc
    movabs  rdi, 0xdeadbeefcafe
    call    rt_put_hex
    mov     edi, 10
    call    rt_putc
    mov     rdi, -9223372036854775808
    call    rt_put_i64
    mov     edi, 10
    call    rt_putc
    mov     rdi, -2                 # -ENOENT
    call    rt_strerror
    mov     rdi, rax
    call    rt_eputs                # to stderr
    mov     edi, 10
    call    rt_putc
    mov     edi, 3
    call    rt_exit

    .section .rodata
s1: .asciz "libc-free toolkit\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static rt_test.S rt/sys.S -o rt_test && ./rt_test; echo "exit status $?"
libc-free toolkit
-1234567890
0xdeadbeefcafe
-9223372036854775808
No such file or directory
exit status 3
$ ls -l rt_test | awk '{print $5}'
10448
$ ldd rt_test
	not a dynamic executable
```

`_start` in this program is called with an aligned stack and no return address (next section), so `call rt_puts` happens with `rsp % 16 == 0`, exactly what the ABI wants, without any adjustment. The executable is about 10 KB and needs nothing from the system but the kernel. (`ldd` prints *not a dynamic executable* on stderr and exits with status 1 for static programs.)

---

## 16. Process startup and a cat clone

### 16.1 What the kernel puts on the stack

When `execve` starts an ELF program, the kernel maps it, builds the initial stack, and jumps to the entry point (`_start`, or the dynamic linker's entry for a dynamic program) with:

- `rsp` **16-byte aligned** and pointing at `argc` (there is no return address);
- `rdx` = 0 (the ELF ABI says `rdx` may hold a function to register with `atexit`; the dynamic linker uses it, the kernel passes 0);
- all other registers 0 on Linux (do not rely on that).

```text
            higher addresses
        +----------------------------+
        | strings: argv[], envp[],   |
        | AT_EXECFN, AT_PLATFORM,    |
        | 16 random bytes (AT_RANDOM)|
        +----------------------------+
        | ... padding, alignment     |
        | AT_NULL (0), 0             |  auxiliary vector: (type, value)
        | ...                        |  pairs of 8-byte words
        | type, value                |
        +----------------------------+
        | NULL                       |
        | envp[n-1] ... envp[0]      |  pointers to "NAME=value"
        +----------------------------+
        | NULL                       |
        | argv[argc-1] ... argv[0]   |  pointers to the arguments
rsp ->  | argc                       |  8 bytes
        +----------------------------+
```

So `argv = rsp + 8`, `envp = rsp + 8 + 8 * (argc + 1)`, and the **auxiliary vector** (auxv) starts after the `NULL` that ends `envp`. The auxv is how the kernel tells the program (and the dynamic linker) facts about itself and the machine:

| Type | Name | Value |
|---|---|---|
| 3 | `AT_PHDR` | address of the program headers |
| 6 | `AT_PAGESZ` | page size (4096) |
| 7 | `AT_BASE` | base address of the dynamic linker (0 if none) |
| 9 | `AT_ENTRY` | the program's entry point |
| 11, 12 | `AT_UID`, `AT_EUID` | user IDs |
| 16 | `AT_HWCAP` | CPU feature bits (on x86: `cpuid` leaf 1 `edx`) |
| 23 | `AT_SECURE` | 1 for setuid programs (libc ignores `LD_*` variables then) |
| 25 | `AT_RANDOM` | address of 16 random bytes (glibc seeds the stack canary from them) |
| 26 | `AT_HWCAP2` | more CPU bits (on x86: `ring3mwait`, `fsgsbase`) |
| 31 | `AT_EXECFN` | the path passed to `execve` |
| 33 | `AT_SYSINFO_EHDR` | address of the vDSO |
| 51 | `AT_MINSIGSTKSZ` | minimum signal stack size for this CPU (large with AVX-512/AMX state) |

### 16.2 Demo: dumping the entry stack

```asm
// file: startup.S
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    mov     r12, rsp                # r12 = initial stack (callee-saved for us)
    mov     r15, rdx                # what the kernel put in rdx

    lea     rdi, [rip + s_align]
    call    rt_puts
    mov     rdi, r12
    and     edi, 15                 # rsp % 16 at entry
    call    rt_put_u64
    lea     rdi, [rip + s_rdx]
    call    rt_puts
    mov     rdi, r15
    call    rt_put_u64
    call    newline

    # argc and argv
    mov     r13, [r12]              # argc
    lea     rdi, [rip + s_argc]
    call    rt_puts
    mov     rdi, r13
    call    rt_put_u64
    call    newline
    xor     ebx, ebx
1:  cmp     rbx, r13
    je      2f
    lea     rdi, [rip + s_argv]
    call    rt_puts
    mov     rdi, rbx
    call    rt_put_u64
    lea     rdi, [rip + s_eq]
    call    rt_puts
    mov     rdi, [r12 + 8 + rbx*8]  # argv[i]
    call    rt_puts
    lea     rdi, [rip + s_q]
    call    rt_puts
    inc     rbx
    jmp     1b

    # envp: count the entries
2:  lea     r14, [r12 + 16 + r13*8] # &envp[0] = rsp + 8 + 8*(argc+1)
    xor     ebx, ebx
3:  cmp     qword ptr [r14 + rbx*8], 0
    je      4f
    lea     rdi, [rip + s_env]
    call    rt_puts
    mov     rdi, [r14 + rbx*8]
    call    rt_puts
    call    newline
    inc     rbx
    jmp     3b

    # auxv starts after envp's NULL
4:  lea     r14, [r14 + rbx*8 + 8]
5:  mov     rax, [r14]              # type
    test    rax, rax
    jz      9f                      # AT_NULL ends the vector
    cmp     rax, 6
    je      .Lpagesz
    cmp     rax, 9
    je      .Lentry
    cmp     rax, 31
    je      .Lexecfn
    cmp     rax, 33
    je      .Lvdso
    cmp     rax, 51
    je      .Lminsig
6:  add     r14, 16
    jmp     5b

.Lpagesz:
    lea     rdi, [rip + s_pagesz]
    call    rt_puts
    mov     rdi, [r14 + 8]
    call    rt_put_u64
    call    newline
    jmp     6b
.Lentry:
    lea     rdi, [rip + s_entry]
    call    rt_puts
    lea     rax, [rip + _start]
    cmp     [r14 + 8], rax
    lea     rdi, [rip + s_yes]
    lea     rax, [rip + s_no]
    cmovne  rdi, rax
    call    rt_puts
    jmp     6b
.Lexecfn:
    lea     rdi, [rip + s_execfn]
    call    rt_puts
    mov     rdi, [r14 + 8]
    call    rt_puts
    call    newline
    jmp     6b
.Lvdso:
    lea     rdi, [rip + s_vdso]
    call    rt_puts
    mov     rdi, [r14 + 8]
    call    rt_put_hex
    call    newline
    jmp     6b
.Lminsig:
    lea     rdi, [rip + s_minsig]
    call    rt_puts
    mov     rdi, [r14 + 8]
    call    rt_put_u64
    call    newline
    jmp     6b

9:  xor     edi, edi
    call    rt_exit

newline:
    mov     edi, 10
    jmp     rt_putc

    .section .rodata
s_align:  .asciz "rsp % 16 at entry = "
s_rdx:    .asciz ", rdx = "
s_argc:   .asciz "argc = "
s_argv:   .asciz "argv["
s_eq:     .asciz "] = \""
s_q:      .asciz "\"\n"
s_env:    .asciz "env: "
s_pagesz: .asciz "AT_PAGESZ = "
s_entry:  .asciz "AT_ENTRY == &_start? "
s_yes:    .asciz "yes\n"
s_no:     .asciz "no\n"
s_execfn: .asciz "AT_EXECFN = "
s_vdso:   .asciz "AT_SYSINFO_EHDR (vDSO) = "
s_minsig: .asciz "AT_MINSIGSTKSZ = "
    .section .note.GNU-stack,"",@progbits
```

`env -i` starts the program with an empty environment plus the variables we name, so the output is predictable:

```console
$ gcc -nostdlib -static startup.S rt/sys.S -o startup
$ env -i A=1 HOME=/nowhere ./startup one "two words" ''
rsp % 16 at entry = 0, rdx = 0
argc = 4
argv[0] = "./startup"
argv[1] = "one"
argv[2] = "two words"
argv[3] = ""
env: A=1
env: HOME=/nowhere
AT_SYSINFO_EHDR (vDSO) = 0x<any>
AT_MINSIGSTKSZ = 2032
AT_PAGESZ = 4096
AT_ENTRY == &_start? yes
AT_EXECFN = ./startup
```

The empty third argument is a real, zero-length argument (its pointer points at a lone NUL byte). The vDSO address changes on every run (ASLR). `AT_MINSIGSTKSZ` is the minimum signal stack the kernel computes from the CPU's extended state size: here AVX2 state; on an AVX-512 machine it is larger, which is why `MINSIGSTKSZ` is no longer a compile-time constant in glibc.

glibc can print the auxiliary vector of any dynamic program for you:

```console
$ LD_SHOW_AUXV=1 /bin/true | grep -E 'AT_(PAGESZ|HWCAP2|MINSIGSTKSZ|PLATFORM):'
AT_MINSIGSTKSZ:       2032
AT_PAGESZ:            4096
AT_HWCAP2:            0x2
AT_PLATFORM:          x86_64
```

In a **C program**, `_start` comes from glibc's `crt1.o` (`Scrt1.o` for PIE). It does almost exactly what our demo does: it reads `argc` from `[rsp]`, computes `argv`, aligns the stack again (`and rsp, -16`), and calls `__libc_start_main(main, argc, argv, init, fini, rtld_fini = rdx, stack_end)`, which sets up TLS, runs constructors and finally calls `main(argc, argv, envp)`. In a dynamic program the kernel first starts the **dynamic linker** (`/lib64/ld-linux-x86-64.so.2`, named in the `PT_INTERP` program header) at its own entry point with the same stack; it loads the libraries, relocates everything and then jumps to `AT_ENTRY`.

### 16.3 A `cat` clone with error handling

`mycat` prints each file named on the command line (or standard input when there are none), reports errors the way GNU `cat` does (`mycat: NAME: message` on stderr), keeps going after an error, and exits with status 1 if anything failed. It uses `openat` (the modern `open`), a 64 KiB buffer in `.bss`, and the runtime from [section 15](#15-a-libc-free-toolkit).

```asm
// file: mycat.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .equ AT_FDCWD, -100
    .equ BUFSZ, 65536

    .globl _start
    .text
_start:
    mov     r12, [rsp]              # argc
    lea     r13, [rsp + 8]          # argv
    xor     r15d, r15d              # exit status
    cmp     r12, 1
    jne     1f
    xor     edi, edi                # no arguments: copy stdin
    lea     rsi, [rip + s_stdin]
    call    copy_fd
    or      r15d, eax
    jmp     .Lexit
1:  mov     ebx, 1                  # i = 1
2:  cmp     rbx, r12
    jae     .Lexit
    mov     r14, [r13 + rbx*8]      # name = argv[i]
    mov     eax, __NR_openat
    mov     edi, AT_FDCWD
    mov     rsi, r14
    xor     edx, edx                # O_RDONLY
    xor     r10d, r10d
    syscall
    test    rax, rax
    js      3f
    mov     rdi, rax                # fd
    mov     rsi, r14
    push    rdi                     # 1 push: rsp now 16n+8 ...
    sub     rsp, 8                  # ... +8: aligned for the call
    call    copy_fd
    or      r15d, eax
    add     rsp, 8
    pop     rdi
    mov     eax, __NR_close
    syscall
    inc     rbx
    jmp     2b
3:  mov     rdi, r14                # open failed: report and continue
    mov     rsi, rax
    call    report
    mov     r15d, 1
    inc     rbx
    jmp     2b
.Lexit:
    mov     edi, r15d
    call    rt_exit

# int copy_fd(int fd, const char *name): 0 on success, 1 on error (reported)
copy_fd:
    push    rbx
    push    r12
    push    r13
    mov     ebx, edi
    mov     r12, rsi
.Lread:
    mov     eax, __NR_read
    mov     edi, ebx
    lea     rsi, [rip + buf]
    mov     edx, BUFSZ
    syscall
    cmp     rax, -4                 # EINTR: try again
    je      .Lread
    test    rax, rax
    js      .Lrerr
    jz      .Lok                    # 0 bytes: end of file
    mov     edi, 1
    lea     rsi, [rip + buf]
    mov     rdx, rax
    call    rt_write_all
    test    rax, rax
    js      .Lwerr
    jmp     .Lread
.Lrerr:
    mov     rdi, r12
    mov     rsi, rax
    call    report
    mov     eax, 1
    jmp     .Lret
.Lwerr:
    lea     rdi, [rip + s_writeerr]
    mov     rsi, rax
    call    report
    mov     edi, 1                  # a write error is fatal (like GNU cat)
    call    rt_exit
.Lok:
    xor     eax, eax
.Lret:
    pop     r13
    pop     r12
    pop     rbx
    ret

# void report(const char *name, long err): "mycat: name: message\n" on stderr
report:
    push    rbx
    push    r12
    sub     rsp, 8
    mov     rbx, rdi
    mov     r12, rsi
    lea     rdi, [rip + s_prog]
    call    rt_eputs
    mov     rdi, rbx
    call    rt_eputs
    lea     rdi, [rip + s_colon]
    call    rt_eputs
    mov     rdi, r12
    call    rt_strerror
    mov     rdi, rax
    call    rt_eputs
    lea     rdi, [rip + s_nl]
    call    rt_eputs
    add     rsp, 8
    pop     r12
    pop     rbx
    ret

    .section .rodata
s_prog:     .asciz "mycat: "
s_colon:    .asciz ": "
s_nl:       .asciz "\n"
s_stdin:    .asciz "-"
s_writeerr: .asciz "write error"

    .bss
    .p2align 6
buf: .skip BUFSZ
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static mycat.S rt/sys.S -o mycat
$ printf 'first file\n' > a.txt; printf 'second file\n' > b.txt
$ ./mycat a.txt b.txt
first file
second file
$ echo "from a pipe" | ./mycat
from a pipe
$ ./mycat a.txt missing.txt b.txt; echo "exit status $?"
first file
mycat: missing.txt: No such file or directory
second file
exit status 1
$ ./mycat /tmp; echo "exit status $?"
mycat: /tmp: Is a directory
exit status 1
$ printf 'secret\n' > locked.txt; chmod 000 locked.txt; ./mycat locked.txt; echo "exit status $?"; chmod 644 locked.txt
mycat: locked.txt: Permission denied
exit status 1
$ ./mycat a.txt > /dev/full; echo "exit status $?"
mycat: write error: No space left on device
exit status 1
$ head -c 1000000 /dev/zero > big.bin; ./mycat big.bin | wc -c
1000000
```

Every error path was exercised: `ENOENT` at `open`, `EISDIR` at `read` (opening a directory read-only succeeds; *reading* it fails), `EACCES` at `open`, and `ENOSPC` at `write` (`/dev/full` is a device that always reports a full disk). The last test copies more than one buffer.

A NASM version of the core read/write loop, for comparison (the rest of the file is the same logic):

```nasm
; file: nasm_cat/ncat.asm
; Minimal cat of stdin to stdout in NASM (no error messages): exit 1 on error
        default rel
        section .bss
        alignb  64
buf:    resb    65536
        section .text
        global  _start
_start:
.read:  xor     eax, eax                ; read(0, buf, 65536)
        xor     edi, edi
        lea     rsi, [buf]
        mov     edx, 65536
        syscall
        cmp     rax, -4
        je      .read                   ; EINTR
        test    rax, rax
        jz      .ok
        js      .fail
        mov     rdx, rax                ; write all of it
        lea     rsi, [buf]
.write: mov     eax, 1
        mov     edi, 1
        syscall
        test    rax, rax
        js      .fail
        add     rsi, rax
        sub     rdx, rax
        jnz     .write
        jmp     .read
.ok:    xor     edi, edi
        jmp     .exit
.fail:  mov     edi, 1
.exit:  mov     eax, 231
        syscall
        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ cd nasm_cat
$ nasm -f elf64 ncat.asm -o ncat.o && ld ncat.o -o ncat
$ printf 'nasm\ncat\n' | ./ncat
nasm
cat
```

`ld` alone is enough for a program with no libc: it sets the entry point to `_start` by default.

---

## 17. Memory from the kernel: `brk` and `mmap`

A process gets memory from the kernel in two ways:

- **`brk`** moves the end of the *heap*, a region that starts right after the program's `.bss`. `brk(0)` (or any invalid value) returns the current end; `brk(addr)` asks for a new end and returns the end the kernel accepted. Old `malloc`s used only `brk`; glibc still uses it for the main arena's small allocations.
- **`mmap`** maps a new region anywhere in the address space: anonymous memory (zero-filled), a file, or shared memory. glibc uses it for allocations of 128 KiB and more, for thread stacks and to load shared libraries.

`mmap(addr, length, prot, flags, fd, offset)`: `prot` is a combination of `PROT_READ` (1), `PROT_WRITE` (2), `PROT_EXEC` (4); common flags are `MAP_SHARED` (1), `MAP_PRIVATE` (2), `MAP_FIXED` (0x10), `MAP_ANONYMOUS` (0x20), `MAP_NORESERVE` (0x4000), `MAP_POPULATE` (0x8000), `MAP_STACK` (0x20000) and `MAP_FIXED_NOREPLACE` (0x100000). For anonymous memory pass `fd = -1` and `offset = 0`. Remember that the fourth argument goes in `r10`.

The demo grows the heap with `brk`, writes to the new memory, maps anonymous pages, maps its own source file and prints the first line of it, then builds a tiny **bump allocator** on top of `mmap`.

```asm
// file: memdemo.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .equ PROT_READ, 1
    .equ PROT_WRITE, 2
    .equ MAP_PRIVATE, 2
    .equ MAP_ANONYMOUS, 0x20

    .globl _start
    .text
_start:
    # ---- brk ----
    mov     eax, __NR_brk
    xor     edi, edi                # brk(0): query
    syscall
    mov     rbx, rax                # old break
    lea     rdi, [rax + 1048576]    # ask for 1 MiB more
    mov     eax, __NR_brk
    syscall
    mov     r12, rax
    sub     r12, rbx                # how much we got
    lea     rdi, [rip + s_brk]
    call    rt_puts
    mov     rdi, r12
    call    rt_put_u64
    call    nl
    mov     qword ptr [rbx], 12345  # the new memory is usable
    mov     rax, [rbx + 1048568]    # last 8 bytes: zero-filled
    lea     rdi, [rip + s_last]
    call    rt_puts
    mov     rdi, rax
    call    rt_put_u64
    call    nl

    # ---- anonymous mmap: 4 pages ----
    xor     edi, edi                # addr = NULL: kernel chooses
    mov     esi, 4 * 4096
    mov     edx, PROT_READ | PROT_WRITE
    mov     r10d, MAP_PRIVATE | MAP_ANONYMOUS
    mov     r8, -1                  # fd
    xor     r9d, r9d                # offset
    mov     eax, __NR_mmap
    syscall
    cmp     rax, -4095
    jae     fail
    mov     r13, rax
    lea     rdi, [rip + s_mmap]
    call    rt_puts
    mov     rdi, r13
    and     edi, 4095               # page-aligned: low 12 bits are 0
    call    rt_put_u64
    call    nl
    mov     eax, __NR_munmap
    mov     rdi, r13
    mov     esi, 4 * 4096
    syscall

    # ---- map a file and print its first line ----
    mov     eax, __NR_open
    lea     rdi, [rip + path]
    xor     esi, esi
    syscall
    test    rax, rax
    js      fail
    mov     r14, rax                # fd
    xor     edi, edi
    mov     esi, 4096
    mov     edx, PROT_READ
    mov     r10d, MAP_PRIVATE
    mov     r8, r14
    xor     r9d, r9d
    mov     eax, __NR_mmap
    syscall
    cmp     rax, -4095
    jae     fail
    mov     r13, rax
    mov     eax, __NR_close         # the mapping stays valid after close
    mov     rdi, r14
    syscall
    mov     rdi, r13                # find the first newline
    mov     al, 10
    mov     ecx, 4096
    repne scasb                     # rdi = one past the '\n'
    mov     rdx, rdi
    sub     rdx, r13
    mov     edi, 1
    mov     rsi, r13
    call    rt_write_all

    # ---- a bump allocator on top of mmap ----
    mov     edi, 24
    call    bump_alloc
    mov     r12, rax
    mov     edi, 100
    call    bump_alloc
    sub     rax, r12                # distance between the two blocks
    mov     rbx, rax                # rt_puts would destroy rax
    lea     rdi, [rip + s_bump]
    call    rt_puts
    mov     rdi, rbx
    call    rt_put_u64
    call    nl

    xor     edi, edi
    call    rt_exit
fail:
    mov     edi, 1
    call    rt_exit

nl: mov     edi, 10
    jmp     rt_putc

# void *bump_alloc(size_t n): 16-byte aligned blocks from a 1 MiB arena
bump_alloc:
    mov     rax, [rip + arena_next]
    test    rax, rax
    jnz     1f
    push    rdi                     # first call: map the arena
    xor     edi, edi
    mov     esi, 1048576
    mov     edx, PROT_READ | PROT_WRITE
    mov     r10d, MAP_PRIVATE | MAP_ANONYMOUS
    mov     r8, -1
    xor     r9d, r9d
    mov     eax, __NR_mmap
    syscall
    pop     rdi
    mov     [rip + arena_next], rax
1:  add     rdi, 15
    and     rdi, -16                # round the size up to 16
    lea     rdx, [rax + rdi]
    mov     [rip + arena_next], rdx
    ret                             # (no bounds check: it is a demo)

    .data
    .p2align 3
arena_next: .quad 0
    .section .rodata
path:   .asciz "memdemo.S"
s_brk:  .asciz "brk grew by "
s_last: .asciz "last word of new heap = "
s_mmap: .asciz "mmap address % 4096 = "
s_bump: .asciz "bump_alloc(24) then (100): blocks are this far apart: "
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static memdemo.S rt/sys.S -o memdemo && ./memdemo
brk grew by 1048576
last word of new heap = 0
mmap address % 4096 = 0
// file: memdemo.S
bump_alloc(24) then (100): blocks are this far apart: 32
```

The first line printed from the mapped file is the `// file:` header of the source itself. `brk` grew by exactly what we asked: the kernel rounds the break internally to pages but reports the exact value. The allocator rounded 24 up to 32.

> **Using memory after `munmap`** gives `SIGSEGV`, not stale data. Using memory past the `brk` end inside the same page *works by accident* (the page is mapped), which hides bugs; `mmap` regions are separated by unmapped gaps more often, so bugs show up earlier there.

---

## 18. Processes and threads: `fork`, `execve`, `wait4`, `clone`

### 18.1 `fork`, `execve` and `wait4`

- `fork` (57) duplicates the process. It returns **twice**: the child's PID in the parent and 0 in the child. Memory is copied lazily (copy-on-write).
- `execve(path, argv, envp)` (59) replaces the current program with another one. It returns only on error.
- `wait4(pid, &status, options, rusage)` (61) waits for a child to change state. The status word encodes how it ended: `(status >> 8) & 0xff` is the exit code when `status & 0x7f` is 0 (a normal exit); otherwise `status & 0x7f` is the number of the signal that killed it.

The demo forks twice: the first child exits with status 7; the second child `execve`s `/bin/echo` with its own `argv`. Then it forks a third child that kills itself with `SIGKILL`, to show the other encoding.

```asm
// file: procs.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    mov     rbp, rsp
    # envp for execve: rsp + 8 + 8*(argc+1)
    mov     rax, [rbp]
    lea     r15, [rbp + 16 + rax*8]

    # ---- child 1: exit(7) ----
    mov     eax, __NR_fork
    syscall
    test    rax, rax
    jnz     1f
    mov     edi, 7                  # in the child
    mov     eax, __NR_exit_group
    syscall
1:  mov     rdi, rax
    call    wait_and_report

    # ---- child 2: execve("/bin/echo", ["echo", "hello from", "execve"], envp)
    mov     eax, __NR_fork
    syscall
    test    rax, rax
    jnz     2f
    lea     rdi, [rip + echo_path]
    lea     rsi, [rip + echo_argv]
    mov     rdx, r15
    mov     eax, __NR_execve
    syscall
    mov     edi, 127                # only reached if execve failed
    mov     eax, __NR_exit_group
    syscall
2:  mov     rdi, rax
    call    wait_and_report

    # ---- child 3: killed by SIGKILL ----
    mov     eax, __NR_fork
    syscall
    test    rax, rax
    jnz     3f
    mov     eax, __NR_getpid
    syscall
    mov     edi, eax
    mov     esi, 9                  # SIGKILL
    mov     eax, __NR_kill
    syscall
3:  mov     rdi, rax
    call    wait_and_report

    xor     edi, edi
    call    rt_exit

# void wait_and_report(pid_t pid)
wait_and_report:
    sub     rsp, 24                 # status at [rsp]; keeps alignment
    mov     rsi, rsp                # &status
    xor     edx, edx                # options
    xor     r10d, r10d              # rusage = NULL
    mov     eax, __NR_wait4
    syscall
    mov     eax, [rsp]
    test    eax, 0x7f
    jnz     .Lsig
    lea     rdi, [rip + s_exit]
    call    rt_puts
    movzx   edi, byte ptr [rsp + 1] # (status >> 8) & 0xff
    jmp     .Lnum
.Lsig:
    lea     rdi, [rip + s_sig]
    call    rt_puts
    mov     edi, [rsp]
    and     edi, 0x7f
.Lnum:
    call    rt_put_u64
    mov     edi, 10
    call    rt_putc
    add     rsp, 24
    ret

    .data
    .p2align 3
echo_argv: .quad a0, a1, a2, 0
    .section .rodata
echo_path: .asciz "/bin/echo"
a0: .asciz "echo"
a1: .asciz "hello from"
a2: .asciz "execve"
s_exit: .asciz "child exited with status "
s_sig:  .asciz "child killed by signal "
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static procs.S rt/sys.S -o procs && ./procs
child exited with status 7
hello from execve
child exited with status 0
child killed by signal 9
```

> **Buffered output and `fork`.** Our runtime writes immediately, so nothing is duplicated. With C's `printf` and output redirected to a file or pipe, text still sitting in the stdio buffer at the time of `fork` is printed twice, once by each process. Call `fflush(NULL)` before `fork`.

### 18.2 A thread with `clone`

`clone` creates a new task that can share as much as you like with its parent. With `CLONE_VM` (share memory), `CLONE_FS`, `CLONE_FILES`, `CLONE_SIGHAND`, `CLONE_THREAD` and `CLONE_SYSVSEM` it creates a **thread** of the same process. The raw system call is:

```text
clone(flags, child_stack, parent_tid *, child_tid *, tls)     # rdi, rsi, rdx, r10, r8
```

(The order of the last two arguments differs between architectures; this is the x86-64 order.) Both tasks return from the same `syscall` instruction: the parent with the child's thread ID in `rax`, the child with 0 and with `rsp` = `child_stack`. The child has no return address to go back to, so the usual trick is to put the function to run **on the new stack** before calling `clone`, and let the child `pop` it.

To wait for the thread without libc, use `CLONE_CHILD_CLEARTID`: when the thread exits, the kernel writes 0 to `*child_tid` and performs a `futex` wake on that address. The parent sleeps with `futex(&tid, FUTEX_WAIT, tid_value)` until it changes. This is exactly how glibc implements `pthread_join`.

```asm
// file: thread.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .equ CLONE_VM,             0x00000100
    .equ CLONE_FS,             0x00000200
    .equ CLONE_FILES,          0x00000400
    .equ CLONE_SIGHAND,        0x00000800
    .equ CLONE_THREAD,         0x00010000
    .equ CLONE_SYSVSEM,        0x00040000
    .equ CLONE_PARENT_SETTID,  0x00100000
    .equ CLONE_CHILD_CLEARTID, 0x00200000
    .equ THREAD_FLAGS, CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD|CLONE_SYSVSEM|CLONE_PARENT_SETTID|CLONE_CHILD_CLEARTID
    .equ STACK_SIZE, 65536
    .equ FUTEX_WAIT, 0

    .globl _start
    .text
_start:
    # 1. allocate the thread's stack with mmap
    xor     edi, edi
    mov     esi, STACK_SIZE
    mov     edx, 3                  # PROT_READ | PROT_WRITE
    mov     r10d, 0x20022           # MAP_PRIVATE | MAP_ANONYMOUS | MAP_STACK
    mov     r8, -1
    xor     r9d, r9d
    mov     eax, __NR_mmap
    syscall
    lea     rsi, [rax + STACK_SIZE] # the stack grows down: start at the top
    # 2. put the entry function on the new stack, for the child to pop
    lea     rax, [rip + worker]
    sub     rsi, 16                 # keep 16-byte alignment after the pop
    mov     [rsi], rax

    # 3. clone
    mov     edi, THREAD_FLAGS
    lea     rdx, [rip + tid]        # parent_tid: kernel stores the tid here
    lea     r10, [rip + tid]        # child_tid: cleared + futex-woken at exit
    xor     r8d, r8d                # tls (unused: no CLONE_SETTLS)
    mov     eax, __NR_clone
    syscall
    test    rax, rax
    jz      .Lchild                 # rax == 0: we are the new thread

    # 4. parent: also count to 1000000, concurrently
    mov     ecx, 1000000
1:  lock inc qword ptr [rip + counter]
    dec     ecx
    jnz     1b

    # 5. wait until tid becomes 0
.Lwait:
    mov     edx, [rip + tid]
    test    edx, edx
    jz      .Ldone
    lea     rdi, [rip + tid]
    mov     esi, FUTEX_WAIT         # sleep while *tid == edx
    xor     r10d, r10d              # no timeout
    mov     eax, __NR_futex
    syscall
    jmp     .Lwait
.Ldone:
    lea     rdi, [rip + s_total]
    call    rt_puts
    mov     rdi, [rip + counter]
    call    rt_put_u64
    mov     edi, 10
    call    rt_putc
    xor     edi, edi
    call    rt_exit

.Lchild:
    pop     rax                     # the function we stored on the stack
    call    rax                     # rsp is 16-aligned here: ABI-correct call
    xor     edi, edi
    mov     eax, __NR_exit          # exit THIS thread only (not exit_group!)
    syscall

worker:
    sub     rsp, 8
    lea     rdi, [rip + s_hello]
    call    rt_puts
    mov     ecx, 1000000
1:  lock inc qword ptr [rip + counter]   # atomic: both threads write it
    dec     ecx
    jnz     1b
    add     rsp, 8
    ret

    .data
    .p2align 3
counter: .quad 0
tid:     .long 0
    .section .rodata
s_hello: .asciz "hello from the clone()d thread\n"
s_total: .asciz "counter = "
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static thread.S rt/sys.S -o thread && ./thread
hello from the clone()d thread
counter = 2000000
$ strace -f -e trace=clone ./thread 2>&1 >/dev/null | grep -o 'flags=[A-Z_|]*'
flags=CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD|CLONE_SYSVSEM|CLONE_PARENT_SETTID|CLONE_CHILD_CLEARTID
```

Without the `lock` prefix the total would usually be less than 2000000, because two `inc` read-modify-write operations on the same memory can interleave ([guide 05](05-advanced-topics.md) covers atomics). The thread must end with `exit` (60), not `exit_group`, or it would kill the parent too. A thread created like this has no TLS block; libc functions that use `errno` or other thread-local state must not be called from it, which is one of the reasons real programs use `pthread_create` instead.

---

## 19. Signals in pure assembly

### 19.1 How signal delivery works

When a signal arrives and a handler is installed, the kernel:

1. saves the interrupted state (all registers, flags, `rip`, the FPU/SSE/AVX state, the signal mask) in a **signal frame** on the user stack, below the red zone (or on the alternate stack set with `sigaltstack`);
2. sets `rdi` = signal number, `rsi` = `siginfo_t *`, `rdx` = `ucontext_t *` (with `SA_SIGINFO`);
3. puts a **return address** on the stack, taken from the `sa_restorer` field of the `sigaction`, and jumps to the handler.

When the handler returns, it "returns" into the restorer, which must call **`rt_sigreturn`** (15). That system call reads the saved state from the frame and resumes the interrupted code exactly where it was. On x86-64 the kernel *requires* a restorer: there is no default trampoline, and the `SA_RESTORER` flag (0x04000000) must be set. glibc's `sigaction()` silently fills in its own `__restore_rt`; without libc you write it yourself. It is two instructions:

```asm
restorer:
    mov     eax, 15                 # rt_sigreturn
    syscall
```

The kernel's `struct sigaction` for `rt_sigaction` is **not** the same as glibc's:

| Offset | Field | Size |
|---|---|---|
| 0 | `sa_handler` | 8 |
| 8 | `sa_flags` | 8 |
| 16 | `sa_restorer` | 8 |
| 24 | `sa_mask` | 8 (the kernel's signal set is 64 bits; pass `sigsetsize` = 8) |

Useful flags: `SA_SIGINFO` (4), `SA_ONSTACK` (0x08000000), `SA_RESTART` (0x10000000: restart interrupted system calls instead of returning `-EINTR`), `SA_NODEFER` (0x40000000), `SA_RESETHAND` (0x80000000).

### 19.2 Demo: a handler, a counter and `SIGALRM`

The program installs a handler for `SIGUSR1` and `SIGALRM`, sends itself `SIGUSR1` three times with `kill`, then sets a 100 ms timer with `setitimer` and waits in `pause` (34) until it fires. The handler prints the signal number and the sender's PID from `siginfo`.

```asm
// file: sig.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .equ SIGUSR1, 10
    .equ SIGALRM, 14
    .equ SA_SIGINFO, 4
    .equ SA_RESTORER, 0x04000000

    .globl _start
    .text
_start:
    # struct k_sigaction act = { handler, SA_SIGINFO|SA_RESTORER, restorer, 0 }
    lea     rax, [rip + handler]
    mov     [rip + act], rax
    mov     qword ptr [rip + act + 8], SA_SIGINFO | SA_RESTORER
    lea     rax, [rip + restorer]
    mov     [rip + act + 16], rax
    mov     qword ptr [rip + act + 24], 0       # block nothing extra

    mov     edi, SIGUSR1
    call    install
    mov     edi, SIGALRM
    call    install

    mov     eax, __NR_getpid
    syscall
    mov     [rip + mypid], rax
    mov     ebx, 3
1:  mov     rdi, [rip + mypid]
    mov     esi, SIGUSR1
    mov     eax, __NR_kill
    syscall                         # the handler runs before kill returns to us
    dec     ebx
    jnz     1b

    # setitimer(ITIMER_REAL, {interval 0, value 0.1 s}, NULL), then pause()
    xor     edi, edi                # ITIMER_REAL
    lea     rsi, [rip + itv]
    xor     edx, edx
    mov     eax, __NR_setitimer
    syscall
    mov     eax, __NR_pause
    syscall                         # returns -EINTR after the handler ran
    mov     r12, rax

    lea     rdi, [rip + s_count]
    call    rt_puts
    mov     rdi, [rip + count]
    call    rt_put_u64
    lea     rdi, [rip + s_pause]
    call    rt_puts
    mov     rdi, r12
    call    rt_put_i64
    mov     edi, 10
    call    rt_putc
    xor     edi, edi
    call    rt_exit

# install(sig): rt_sigaction(sig, &act, NULL, 8)
install:
    lea     rsi, [rip + act]
    xor     edx, edx
    mov     r10d, 8                 # sizeof(kernel sigset_t)
    mov     eax, __NR_rt_sigaction
    syscall
    test    rax, rax
    jnz     .Lfail
    ret
.Lfail:
    mov     edi, 2
    call    rt_exit

# void handler(int sig, siginfo_t *info, void *ucontext)
handler:
    push    rbx
    push    r12
    sub     rsp, 8                  # rsp % 16 == 8 on entry, as for any function
    mov     ebx, edi
    mov     r12, rsi
    inc     qword ptr [rip + count]
    lea     rdi, [rip + s_sig]
    call    rt_puts
    mov     edi, ebx
    call    rt_put_u64
    lea     rdi, [rip + s_code]
    call    rt_puts
    movsxd  rdi, dword ptr [r12 + 8]    # si_code: 0 = SI_USER (kill), 128 = SI_KERNEL
    call    rt_put_i64
    lea     rdi, [rip + s_from]
    call    rt_puts
    mov     eax, [r12 + 16]             # si_pid (valid for SI_USER)
    xor     edi, edi
    cmp     rax, [rip + mypid]
    sete    dil
    call    rt_put_u64
    mov     edi, 10
    call    rt_putc
    add     rsp, 8
    pop     r12
    pop     rbx
    ret                             # returns into restorer

restorer:
    mov     eax, __NR_rt_sigreturn
    syscall

    .data
    .p2align 3
act:    .skip 32
mypid:  .quad 0
count:  .quad 0
itv:    .quad 0, 0                  # it_interval: no repeat
        .quad 0, 100000             # it_value: 0 s, 100000 us
    .section .rodata
s_sig:   .asciz "signal "
s_code:  .asciz ", si_code "
s_from:  .asciz ", from me? "
s_count: .asciz "handler ran "
s_pause: .asciz " times; pause() returned "
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static sig.S rt/sys.S -o sig && ./sig
signal 10, si_code 0, from me? 1
signal 10, si_code 0, from me? 1
signal 10, si_code 0, from me? 1
signal 14, si_code 128, from me? 0
handler ran 4 times; pause() returned -4
```

`si_code` is 0 (`SI_USER`) for a signal sent with `kill`, and the PID in `siginfo` is our own. For the timer signal, `si_code` is 128 (`SI_KERNEL`), and the "from me" field is meaningless (the kernel sent it). `pause` returned `-4`, `-EINTR`: a signal handler interrupted it, and `pause` is one of the calls that is never restarted, even with `SA_RESTART`.

What happens if you forget the restorer? This program installs a handler without `SA_RESTORER`:

```asm
// file: norestorer.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    lea     rax, [rip + handler]
    mov     [rip + act], rax
    mov     qword ptr [rip + act + 8], 4    # SA_SIGINFO only: no SA_RESTORER
    mov     edi, 10                 # SIGUSR1
    lea     rsi, [rip + act]
    xor     edx, edx
    mov     r10d, 8
    mov     eax, __NR_rt_sigaction
    syscall
    mov     eax, __NR_getpid
    syscall
    mov     edi, eax
    mov     esi, 10
    mov     eax, __NR_kill
    syscall
    lea     rdi, [rip + s_back]     # never printed
    call    rt_puts
    xor     edi, edi
    call    rt_exit
handler:
    lea     rdi, [rip + s_in]
    call    rt_puts                 # (stack misaligned by 8 here; harmless for rt_puts)
    ret                             # returns to address 0: SIGSEGV
    .data
    .p2align 3
act: .skip 32
    .section .rodata
s_in:   .asciz "in handler\n"
s_back: .asciz "back in _start\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static norestorer.S rt/sys.S -o norestorer && ./norestorer; echo "exit status $?"
bash: line 1: <any> Segmentation fault<any>./norestorer
exit status 139
```

Not even *in handler* is printed. `rt_sigaction` accepted the action, but when the signal arrived the kernel could not build a signal frame without a return address, so it converted the delivery into a `SIGSEGV` and killed the process (exit status 139 = 128 + 11). `strace` shows it clearly:

```console
$ strace ./norestorer 2>&1 | grep -E '^---|^\+\+\+' | sed -E 's/[0-9]{3,}/N/g'
--- SIGUSR1 {si_signo=SIGUSR1, si_code=SI_USER, si_pid=N, si_uid=N} ---
--- SIGSEGV {si_signo=SIGSEGV, si_code=SI_KERNEL, si_addr=NULL} ---
+++ killed by SIGSEGV<any>
```

The `SI_KERNEL` `SIGSEGV` right after the `SIGUSR1` is the kernel's way of saying "I could not deliver that signal".

### 19.3 Recovering from `SIGSEGV`: editing the saved context

A handler can **change** the saved registers in the `ucontext_t` before returning, and `rt_sigreturn` will resume with the changed values. Virtual machines (the JVM, .NET, V8) use this to turn hardware faults into language exceptions: a null-pointer access traps, the handler sets the saved `rip` to an exception-throwing stub.

In the kernel's `ucontext_t` on x86-64, the general registers (`uc_mcontext.gregs`) start at offset 40, in this order: `r8`, `r9`, `r10`, `r11`, `r12`, `r13`, `r14`, `r15`, `rdi`, `rsi`, `rbp`, `rbx`, `rdx`, `rax`, `rcx`, `rsp`, `rip`, … So the saved `rip` is at offset 40 + 16 × 8 = **168** and the saved `rax` at 40 + 13 × 8 = **144**. `siginfo.si_addr` (the faulting address) is at offset 16.

```asm
// file: segv.S
#include <asm/unistd.h>
    .intel_syntax noprefix
    .equ UC_RAX, 144
    .equ UC_RIP, 168

    .globl _start
    .text
_start:
    lea     rax, [rip + handler]
    mov     [rip + act], rax
    mov     qword ptr [rip + act + 8], 0x04000004   # SA_SIGINFO | SA_RESTORER
    lea     rax, [rip + restorer]
    mov     [rip + act + 16], rax
    mov     edi, 11                 # SIGSEGV
    lea     rsi, [rip + act]
    xor     edx, edx
    mov     r10d, 8
    mov     eax, __NR_rt_sigaction
    syscall

    # probe(addr) returns the 8 bytes at addr, or -1 if addr is not readable
    lea     rdi, [rip + magic]
    call    probe
    mov     rdi, rax
    call    rt_put_hex
    call    nl
    mov     edi, 0x1000             # unmapped
    call    probe
    mov     rdi, rax
    call    rt_put_i64
    call    nl
    movabs  rdi, 0xdead0000beef
    call    probe
    mov     rdi, rax
    call    rt_put_i64
    call    nl
    xor     edi, edi
    call    rt_exit

nl: mov     edi, 10
    jmp     rt_putc

probe:
    mov     rax, [rdi]              # may fault
    ret
probe_fault:                        # the handler resumes here on a fault
    mov     rax, -1
    ret

handler:                            # rdi = sig, rsi = siginfo, rdx = ucontext
    push    rbx
    push    r12
    sub     rsp, 8
    mov     rbx, rdx
    lea     rdi, [rip + s_fault]
    mov     r12, [rsi + 16]         # si_addr: the address that faulted
    call    rt_eputs
    mov     rdi, r12
    call    rt_put_hex              # (to stdout)
    mov     edi, 10
    call    rt_putc
    lea     rax, [rip + probe_fault]
    mov     [rbx + UC_RIP], rax     # resume at probe_fault instead
    add     rsp, 8
    pop     r12
    pop     rbx
    ret

restorer:
    mov     eax, __NR_rt_sigreturn
    syscall

    .data
    .p2align 3
act:   .skip 32
magic: .quad 0x0123456789abcdef
    .section .rodata
s_fault: .asciz "SIGSEGV at "
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static segv.S rt/sys.S -o segv && ./segv 2>&1
0x123456789abcdef
SIGSEGV at 0x1000
-1
SIGSEGV at 0x0
-1
```

The first probe read the value; the second faulted at `0x1000` and the handler moved the saved `rip` to `probe_fault`, so `probe` returned −1. The third one is the surprise: the handler reported the fault at address **0**, not at `0xdead0000beef`. That address is **non-canonical**: x86-64 with 4-level paging uses 48-bit virtual addresses, and bits 48–63 must be copies of bit 47. `0xdead0000beef` has bit 47 set (`0xd…` is `1101…` in the top nibble of the 48 bits) but bits 48–63 clear. A non-canonical access raises a general-protection fault (`#GP`) instead of a page fault, and since `#GP` does not report an address, Linux sends `SIGSEGV` with `si_addr` = 0 (and `si_code` `SI_KERNEL`). Debuggers show the same: a crash "at 0x0" that is not a null pointer often is a corrupted pointer like this one.

Signals and the stack: the handler runs on the current stack unless you set up an alternate one with `sigaltstack` (131) and pass `SA_ONSTACK`. You need that to handle a **stack overflow** (`SIGSEGV` because the stack is exhausted): with no stack left, the kernel cannot build the signal frame and kills the process.

---

## 20. Linking: static, dynamic, `-nostdlib` and linker scripts

### 20.1 What `gcc` passes to the linker

`gcc x.S -o x` runs three programs: `cpp` (for `.S`), `as`, and `collect2`/`ld`. The link step adds the C runtime start files and libraries around your objects:

```console
$ printf 'int main(void){return 0;}\n' > empty.c
$ gcc -### empty.c -o empty 2>&1 | tail -1 | tr ' ' '\n' | grep -E 'crt|^"?-l|dynamic-linker|^"?-pie|^"?-no-pie' | sed 's|.*/||'
```

- `crt1.o` (`Scrt1.o` for PIE) holds `_start`; `crti.o`/`crtn.o` frame the `.init` and `.fini` sections; `crtbegin.o`/`crtend.o` (from GCC) handle constructors and the exception-frame registry.
- `-lc` is glibc; `-lgcc`/`-lgcc_s` provide helpers such as 128-bit division (`__udivti3`) and the unwinder.
- `-dynamic-linker /lib64/ld-linux-x86-64.so.2` is written into the `PT_INTERP` header.

The options you use most with assembly:

| Option | Effect |
|---|---|
| `-nostdlib` | no start files and no default libraries: you provide `_start`, and nothing else is linked unless you list it (`-lc` brings libc back) |
| `-nostartfiles` | no start files, but still libc: you provide `_start`; for a dynamic program `ld.so` still initializes libc, so `printf` works |
| `-static` | link everything into the executable; no `ld.so` at run time |
| `-static-pie` | static *and* position-independent: the program relocates itself at startup |
| `-no-pie` / `-pie` | fixed-address or position-independent executable |
| `-shared` | make a shared library (`.so`) |
| `-Wl,option` | pass an option to `ld` (`-Wl,-z,now`, `-Wl,-T,script.ld`, `-Wl,--verbose`) |
| `-e sym` / `-Wl,-e,sym` | entry point other than `_start` |

### 20.2 Static and dynamic, side by side

```asm
// file: hello_libc.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    sub     rsp, 8
    lea     rdi, [rip + msg]
    call    puts@PLT
    xor     eax, eax
    add     rsp, 8
    ret
    .section .rodata
msg: .asciz "hello via libc"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc hello_libc.S -o hello_dyn && ./hello_dyn
hello via libc
$ file hello_dyn | sed 's/, BuildID[^,]*//'
hello_dyn: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 4.3.0, with debug_info, not stripped
$ ldd hello_dyn | sed -E 's/ \(0x[0-9a-f]+\)//'
	linux-vdso.so.1
	libc.so.6 => /lib64/libc.so.6
	/lib64/ld-linux-x86-64.so.2
```

`ldd` lists the shared objects the program needs: the vDSO (provided by the kernel, no file), libc, and the dynamic linker itself. A **static** build links the needed parts of libc into the executable. The test machine does not have the static C library installed (on openSUSE it is the `glibc-devel-static` package; `libc6-dev` on Debian includes it), so this step was **not run** there:

```console
$ # skip-test
$ gcc -static hello_libc.S -o hello_static && ./hello_static
hello via libc
$ file hello_static
hello_static: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, ...
```

On a machine that has it, expect a static `puts` program of roughly 700–900 KB instead of about 20 KB: stdio pulls in a lot of glibc. A static program starts faster and runs on any Linux of the same architecture, but it does not get security fixes from the system's libc, and some glibc features (`dlopen`, NSS name lookups like `getpwnam`) do not work fully. Static programs *without* libc (`-nostdlib -static`, as in sections 14–19) need no static libc and were all run.

### 20.3 `_start` with libc: `-nostartfiles`

You can write your own `_start` and still use the dynamic libc. The dynamic linker initializes libc before it jumps to `_start`, so `puts` works; but you must end with `exit` (which flushes stdio) rather than a raw `exit_group`, or buffered output may be lost:

```asm
// file: nostart.S
    .intel_syntax noprefix
    .text
    .globl _start
_start:                             # rsp % 16 == 0 here, no return address
    lea     rdi, [rip + msg]
    call    puts@PLT                # works: ld.so initialized libc already
    lea     rdi, [rip + msg2]
    xor     eax, eax
    call    printf@PLT              # no newline: stays in the stdio buffer
    xor     edi, edi
    call    exit@PLT                # flushes the buffer; exit_group would lose it
    .section .rodata
msg:  .asciz "own _start, libc puts"
msg2: .asciz "buffered text, flushed by exit()\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostartfiles nostart.S -o nostart && ./nostart | cat
own _start, libc puts
buffered text, flushed by exit()
```

(The `| cat` makes stdout a pipe, so stdio uses full buffering instead of line buffering, which is the case where forgetting `exit` loses output.) A *static* program with `-nostartfiles` is different: nobody initializes libc, so most libc functions crash. Use `-nostdlib` for static programs and avoid libc entirely, as in sections 15–19.

### 20.4 Linking by hand with `ld`

```console
$ gcc -c hello_libc.S -o hello_libc.o
$ ld -o hello_ld -dynamic-linker /lib64/ld-linux-x86-64.so.2 /usr/lib64/crt1.o /usr/lib64/crti.o hello_libc.o -lc /usr/lib64/crtn.o && ./hello_ld
hello via libc
```

`gcc -c` runs the preprocessor and `as`; plain `as` also works for `.S` files that use no `#include`/`#define`. (The library directory is `/usr/lib64` on openSUSE and Fedora, and `/usr/lib/x86_64-linux-gnu` on Debian and Ubuntu.) Linking C programs with bare `ld` is fragile; let `gcc` do it unless you are building something without libc.

### 20.5 Archive order

A static library (`.a`) is an archive of object files. The linker scans the command line **once, from left to right**, and takes an object from an archive only if it defines a symbol that is *already* undefined. So libraries go *after* the objects that use them:

```asm
// file: arch/util.S
    .intel_syntax noprefix
    .text
    .globl triple
triple:
    lea     rax, [rdi + rdi*2]
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: arch/main.c
#include <stdio.h>
long triple(long);
int main(void) { printf("%ld\n", triple(14)); }
```

```console
$ cd arch
$ gcc -c util.S -o util.o && ar rcs libutil.a util.o
$ gcc -L. -lutil main.c -o main 2>&1 | grep -o 'undefined reference to `triple.'
undefined reference to `triple'
$ gcc main.c -L. -lutil -o main && ./main
42
```

### 20.6 Linker scripts

The linker decides where every section goes using a **linker script**. `ld --verbose` prints the default one (about 250 lines). Writing your own is how kernels, boot loaders and firmware control their memory layout ([guide 06](06-system-programming-and-bare-metal.md)); for user programs the most useful features are custom addresses and symbols that mark section boundaries.

```text
# file: script/tiny.ld
ENTRY(_start)
SECTIONS
{
    . = 0x10000000;                 /* load address of the first section */
    .text : { *(.text .text.*) }
    .rodata : { *(.rodata .rodata.*) }
    . = ALIGN(4096);                /* new page: different permissions */
    .data : { *(.data .data.*) }
    .bss : {
        bss_start = .;
        *(.bss .bss.*) *(COMMON)
        bss_end = .;
    }
    /DISCARD/ : { *(.comment) }
}
```

```asm
// file: script/prog.S
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    lea     rdi, [rip + s1]
    call    rt_puts
    lea     rdi, [rip + _start]
    call    rt_put_hex
    lea     rdi, [rip + s2]
    call    rt_puts
    lea     rdi, [rip + bss_end]    # symbols defined by the script
    lea     rax, [rip + bss_start]
    sub     rdi, rax
    call    rt_put_u64
    mov     edi, 10
    call    rt_putc
    xor     edi, edi
    call    rt_exit
    .section .rodata
s1: .asciz "_start is at "
s2: .asciz "\n.bss size from script symbols: "
    .bss
big: .skip 12345
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd script
$ gcc -c prog.S -o prog.o && gcc -c ../rt/sys.S -o sys.o
$ ld -T tiny.ld prog.o sys.o -o prog && ./prog
_start is at 0x10000000
.bss size from script symbols: 12345
$ readelf -lW prog | grep -E '^\s+LOAD'
  LOAD           0x001000 0x0000000010000000 0x0000000010000000 0x0003b0 0x0003b0 R E 0x1000
  LOAD           0x001000 0x0000000010001000 0x0000000010001000 0x000000 0x003039 RW  0x1000
```

Two `LOAD` segments: code and read-only data at `0x10000000` with `R E` permissions, data and `.bss` on a separate page with `RW`. (`readelf -l` also shows `GNU_STACK` with `RW`, thanks to the `.note.GNU-stack` sections.)

### 20.7 Automatic section start/stop symbols

For an output section whose name is a valid C identifier, GNU ld and LLD define `__start_NAME` and `__stop_NAME` automatically. That gives a **link-time registry**: each object file adds entries to a section, and the program iterates over all of them without any central list. The Linux kernel uses this for init calls, and test frameworks use it to collect test cases.

```asm
// file: reg/cmd_hello.S
    .intel_syntax noprefix
    .section commands, "a"          # "a" = allocatable (loaded in memory)
    .p2align 3
    .quad   name, run               # entry: name pointer, function pointer
    .section .rodata
name: .asciz "hello"
    .text
run:
    lea     rdi, [rip + msg]
    jmp     puts@PLT
    .section .rodata
msg: .asciz "  hello command running"
    .section .note.GNU-stack,"",@progbits
```

```asm
// file: reg/cmd_bye.S
    .intel_syntax noprefix
    .section commands, "a"
    .p2align 3
    .quad   name, run
    .section .rodata
name: .asciz "bye"
    .text
run:
    lea     rdi, [rip + msg]
    jmp     puts@PLT
    .section .rodata
msg: .asciz "  bye command running"
    .section .note.GNU-stack,"",@progbits
```

```c
// file: reg/main.c
#include <stdio.h>
struct command { const char *name; void (*run)(void); };
extern const struct command __start_commands[], __stop_commands[];
int main(void) {
    for (const struct command *c = __start_commands; c < __stop_commands; c++) {
        printf("command '%s':\n", c->name);
        c->run();
    }
}
```

```console
$ cd reg
$ gcc main.c cmd_hello.S cmd_bye.S -o reg && ./reg
command 'hello':
  hello command running
command 'bye':
  bye command running
```

Neither the C file nor the linker command line mentions `hello` or `bye`: add a third `.S` file and it appears. (The section needs the `"a"` flag; pointers in it make it writable in a PIE, which ld handles by placing it in a writable segment and emitting `R_X86_64_RELATIVE` relocations.)

---

## 21. Position-independent code, the GOT, the PLT and relocations

### 21.1 The problem

A shared library is loaded at a different address in every process, and with ASLR so is a PIE executable. Code must therefore never contain absolute addresses that the loader would have to patch in `.text` (patching would make the pages private copies and is forbidden with read-only text anyway). x86-64 solves it with three tools:

1. **RIP-relative addressing** for everything inside the same module: `lea rdi, [rip + msg]`. The distance between code and data in one module is fixed at link time.
2. The **GOT** (Global Offset Table): a table of pointers in a writable data page of each module. To reach a symbol in *another* module, code loads its address from the GOT: `mov rax, [rip + var@GOTPCREL]`. Only the GOT slot needs a run-time relocation.
3. The **PLT** (Procedure Linkage Table): small stubs in `.text` that jump through GOT slots. `call puts@PLT` calls the stub, which jumps to wherever `puts` ended up. With lazy binding, the slot initially points back into the PLT, to code that asks the dynamic linker to resolve the symbol on the first call.

### 21.2 Relocations

A **relocation** is a note in an object file or a shared object: "at this offset, put the value of this symbol, computed this way". `objdump -dr` shows them next to the code; `readelf -r` lists them.

```asm
// file: pic/refs.S
    .intel_syntax noprefix
    .text
    .globl refs
refs:
    sub     rsp, 8
    lea     rax, [rip + local_data]                 # same module: PC-relative
    mov     rax, [rip + extern_data@GOTPCREL]       # other module: via the GOT
    call    extern_func@PLT                         # other module: via the PLT
    call    [rip + extern_func@GOTPCREL]            # like -fno-plt: GOT, no PLT
    add     rsp, 8
    ret
    .data
local_data: .quad 0
ptr_to_local: .quad local_data                      # absolute 64-bit address
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd pic
$ gcc -c refs.S -o refs.o && objdump -dr -Mintel --no-show-raw-insn refs.o | grep -A1 -E '^\s+[0-9a-f]+:' | grep -E 'R_X86|lea|mov|call'
   4:	lea    rax,[rip+0x0]        # b <refs+0xb>
			7: R_X86_64_PC32	.data-0x4
   b:	mov    rax,QWORD PTR [rip+0x0]        # 12 <refs+0x12>
			e: R_X86_64_REX_GOTPCRELX	extern_data-0x4
  12:	call   17 <refs+0x17>
			13: R_X86_64_PLT32	extern_func-0x4
  17:	call   QWORD PTR [rip+0x0]        # 1d <refs+0x1d>
			19: R_X86_64_GOTPCRELX	extern_func-0x4
$ readelf -rW refs.o | grep -E 'R_X86' | awk '{print $3, $5, $6, $7}'
R_X86_64_PC32 .data - 4
R_X86_64_REX_GOTPCRELX extern_data - 4
R_X86_64_PLT32 extern_func - 4
R_X86_64_GOTPCRELX extern_func - 4
R_X86_64_64 .data + 0
```

| Relocation | Computes | Used for |
|---|---|---|
| `R_X86_64_PC32` | S + A − P (32-bit, PC-relative) | RIP-relative data access in the same module |
| `R_X86_64_PLT32` | L + A − P | `call func@PLT` (and, since binutils 2.31, plain `call func`) |
| `R_X86_64_GOTPCREL` | G + GOT + A − P | `[rip + sym@GOTPCREL]` |
| `R_X86_64_GOTPCRELX` / `REX_GOTPCRELX` | same, but **relaxable** | the linker may turn the load into a `lea` if the symbol is local |
| `R_X86_64_64` | S + A (64-bit absolute) | `.quad sym` in data |
| `R_X86_64_32` / `32S` | S + A (zero/sign-extended 32-bit absolute) | `mov eax, OFFSET sym`, `[sym]` without `rip`: only non-PIE |
| `R_X86_64_RELATIVE` | B + A (dynamic) | an absolute pointer to something in the same module, fixed at load |
| `R_X86_64_GLOB_DAT` | S (dynamic) | fill a GOT slot |
| `R_X86_64_JUMP_SLOT` | S (dynamic) | fill a PLT's GOT slot (lazily or at startup) |
| `R_X86_64_COPY` | (dynamic) | copy a library variable into the executable ([21.5](#215-copy-relocations)) |
| `R_X86_64_IRELATIVE` | call resolver at B + A (dynamic) | `ifunc`: choose an implementation at load time ([guide 04](04-floating-point-and-simd.md)) |
| `R_X86_64_TPOFF64`, `DTPMOD64`, `DTPOFF64`, `TPOFF32`, `GOTTPOFF`, `TLSGD`, `TLSLD`, `DTPOFF32` | TLS offsets | thread-local storage ([section 23](#23-thread-local-storage)) |

(S = symbol value, A = addend, P = address of the place being patched, B = load base, G = offset of the GOT slot, L = PLT entry.)

The addend is −4 for the PC-relative ones because `rip` points at the *end* of the instruction, 4 bytes after the start of the 32-bit field (the `call [rip + ...]` one shows −4 as well; an instruction with an immediate after the displacement would show −5, −6 or −8).

### 21.3 What the linker relaxes

`GOTPCRELX` lets the linker *remove* the GOT access when it turns out to be unnecessary. Link `refs.o` into an executable where `extern_data` and `extern_func` are defined locally:

```asm
// file: pic/defs.S
    .intel_syntax noprefix
    .text
    .globl extern_func
extern_func:
    ret
    .data
    .globl extern_data
extern_data: .quad 7
    .section .note.GNU-stack,"",@progbits
```

```asm
// file: pic/start.S
    .intel_syntax noprefix
    .globl _start
    .text
_start:
    call    refs
    mov     eax, 231
    xor     edi, edi
    syscall
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd pic
$ gcc -c defs.S -o defs.o && gcc -c start.S -o start.o
$ ld -pie --no-dynamic-linker start.o refs.o defs.o -o relaxed 2>&1
$ objdump -d -Mintel --no-show-raw-insn relaxed | sed -n '/<refs>:/,/ret/p'
000000000000100e <refs>:
    100e:	sub    rsp,0x8
    1012:	lea    rax,[rip+0x2fe7]        # 4000 <local_data>
    1019:	lea    rax,[rip+0x2ff0]        # 4010 <extern_data>
    1020:	call   1030 <extern_func>
    1025:	addr32 call 1030 <extern_func>
    102b:	add    rsp,0x8
    102f:	ret
```

The `mov rax, [rip + extern_data@GOTPCREL]` became `lea rax, [rip + ...]`, and `call [rip + extern_func@GOTPCREL]` became `addr32 call extern_func` (a direct call padded with a prefix to keep the same length). This is why compilers emit `GOTPCRELX` relocations: code compiled with `-fPIC` costs almost nothing when the symbol ends up local.

### 21.4 The PLT and lazy binding in action

The PLT stub for `puts` begins with `jmp [rip + slot]`. This program finds the GOT slot of `puts` by decoding that instruction at run time, prints where the slot points before and after the first call, and tells whether that is inside the executable (the PLT, unresolved) or outside (libc, resolved).

```asm
// file: lazy.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    push    rbx
    # rbx = address of the GOT slot used by puts@PLT
    lea     rax, [rip + puts@PLT]       # address of the puts PLT entry
    cmp     word ptr [rax], 0x25ff      # FF 25 = jmp qword ptr [rip + disp32]
    jne     .Lunknown
    movsxd  rdx, dword ptr [rax + 2]    # disp32
    lea     rbx, [rax + 6 + rdx]        # rip after the 6-byte jmp + disp
    call    show
    lea     rdi, [rip + hello]
    call    puts@PLT                    # the first call resolves the slot
    call    show
    xor     eax, eax
    pop     rbx
    ret
.Lunknown:
    lea     rdi, [rip + unknown]
    call    puts@PLT
    mov     eax, 1
    pop     rbx
    ret

show:                                   # print where [rbx] points
    sub     rsp, 8
    mov     rsi, [rbx]
    lea     rdx, [rip + in_exe]
    lea     rax, [rip + __executable_start]
    cmp     rsi, rax
    jb      1f
    lea     rax, [rip + _end]
    cmp     rsi, rax
    jb      2f
1:  lea     rdx, [rip + in_lib]
2:  lea     rdi, [rip + fmt]
    xor     eax, eax
    call    printf@PLT
    add     rsp, 8
    ret

    .section .rodata
hello:   .asciz "  (first call to puts)"
unknown: .asciz "PLT stub has an unexpected format (IBT or -z now?)"
fmt:     .asciz "GOT slot of puts -> %#lx: %s\n"
in_exe:  .asciz "inside the executable (PLT, not resolved yet)"
in_lib:  .asciz "outside the executable (libc, resolved)"
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -no-pie lazy.S -o lazy && ./lazy
GOT slot of puts -> 0x<any>: inside the executable (PLT, not resolved yet)
  (first call to puts)
GOT slot of puts -> 0x<any>: outside the executable (libc, resolved)
$ LD_BIND_NOW=1 ./lazy
GOT slot of puts -> 0x<any>: outside the executable (libc, resolved)
  (first call to puts)
GOT slot of puts -> 0x<any>: outside the executable (libc, resolved)
$ gcc -no-pie -Wl,-z,now lazy.S -o lazy_now && ./lazy_now
GOT slot of puts -> 0x<any>: outside the executable (libc, resolved)
  (first call to puts)
GOT slot of puts -> 0x<any>: outside the executable (libc, resolved)
$ objdump -d -Mintel --no-show-raw-insn -j .plt lazy | tail -n +7
0000000000401020 <puts@plt-0x10>:
  401020:	push   QWORD PTR [rip+0x2fca]        # 403ff0 <_GLOBAL_OFFSET_TABLE_+0x8>
  401026:	jmp    QWORD PTR [rip+0x2fcc]        # 403ff8 <_GLOBAL_OFFSET_TABLE_+0x10>
  40102c:	nop    DWORD PTR [rax+0x0]

0000000000401030 <puts@plt>:
  401030:	jmp    QWORD PTR [rip+0x2fca]        # 404000 <puts@GLIBC_2.2.5>
  401036:	push   0x0
  40103b:	jmp    401020 <_init+0x20>

0000000000401040 <printf@plt>:
  401040:	jmp    QWORD PTR [rip+0x2fc2]        # 404008 <printf@GLIBC_2.2.5>
  401046:	push   0x1
  40104b:	jmp    401020 <_init+0x20>
```

- With lazy binding, the slot first points back into the PLT (to the `push` after the `jmp`), and the first call goes to `_dl_runtime_resolve`, which looks up `puts`, writes the slot and jumps there. Every later call is one indirect jump.
- `LD_BIND_NOW=1` or linking with `-z now` resolves every slot at startup. Combined with `-z relro` (on by default) the GOT is then made **read-only** ("full RELRO"), so an attacker cannot overwrite GOT slots. Hardened distributions link everything with `-z now`; on such a system the first line of the output above already says "resolved". The last command shows the `.plt` section of the lazy build: `PLT0` (push the link map, jump to the resolver) and one 16-byte entry per function.
- `lea rax, [rip + puts@PLT]` gives the address of the PLT entry itself (an `R_X86_64_PLT32` relocation), which is how the demo finds the stub to decode.

### 21.5 Copy relocations

A non-PIC executable (or a PIE compiled with GCC's default `-fPIE`, which assumes variables are local) accesses global variables with plain PC-relative addressing. If the variable actually lives in a shared library, the linker cannot make that reference reach the library. Its solution: reserve space for the variable **in the executable's `.bss`**, emit an `R_X86_64_COPY` relocation so that `ld.so` copies the initial value there at startup, and make *everybody* (including the library itself, through its GOT) use the executable's copy.

```c
// file: copy/libv.c
int libvar = 42;
int get_libvar(void) { return libvar; }     /* reads through the GOT */
```

```asm
// file: copy/main.S
    .intel_syntax noprefix
    .text
    .globl main
main:
    sub     rsp, 8
    mov     esi, [rip + libvar]         # plain PC32: the executable's copy
    add     dword ptr [rip + libvar], 100
    call    get_libvar@PLT              # the library sees the change
    mov     edx, eax
    lea     rdi, [rip + fmt]
    xor     eax, eax
    call    printf@PLT
    xor     eax, eax
    add     rsp, 8
    ret
    .section .rodata
fmt: .asciz "exe saw %d, then library sees %d\n"
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd copy
$ gcc -shared -fPIC -O2 libv.c -o libv.so
$ gcc -no-pie main.S -L. -lv -Wl,-rpath,'$ORIGIN' -o main && ./main
exe saw 42, then library sees 142
$ readelf -rW main | grep -E 'COPY|libvar'
0000000000404020  0000000500000005 R_X86_64_COPY          0000000000404020 libvar + 0
0000000000404000  0000000200000007 R_X86_64_JUMP_SLOT     0000000000000000 get_libvar + 0
$ nm main | grep libvar
                 U get_libvar
0000000000404020 B libvar
```

`nm` shows `libvar` as `B` (in the executable's `.bss`). Copy relocations work, but they have costs: the size of the variable becomes part of the ABI (if a new library version makes `libvar` bigger, the executable's copy is too small), and they conflict with `protected` visibility. Code that may live in a shared library should always reach external data through the GOT (`[rip + var@GOTPCREL]`); then no copy is needed.

---

## 22. A shared library in assembly and symbol visibility

### 22.1 Building and using the library

Rules for code in a shared object:

- All code is position-independent: RIP-relative data, `@PLT` calls to other modules, `@GOTPCREL` for other modules' data.
- **Even your own exported global variables** must be accessed through the GOT, because another module (an executable with a copy relocation, or an `LD_PRELOAD` library) may provide the definition that wins. Accessing them directly makes `ld` refuse to build the library. Use a **hidden** alias if you want a direct access.
- Mark exported functions with `.type sym, @function` and `.size`.

```asm
// file: lib/vec.S
    .intel_syntax noprefix
    .text

# long vec_sum(const long *a, size_t n)        exported
    .globl vec_sum
    .type vec_sum, @function
vec_sum:
    xor     eax, eax
    test    rsi, rsi
    jz      2f
1:  add     rax, [rdi]
    add     rdi, 8
    dec     rsi
    jnz     1b
2:  mov     rdx, [rip + vec_calls@GOTPCREL]   # our own exported variable:
    inc     qword ptr [rdx]                   # through the GOT
    ret
    .size vec_sum, . - vec_sum

# long vec_max(const long *a, size_t n)        exported; uses a hidden helper
    .globl vec_max
    .type vec_max, @function
vec_max:
    mov     rax, [rdi]
    jmp     max_tail                # direct jump: max_tail is hidden
    .size vec_max, . - vec_max

    .globl max_tail
    .hidden max_tail                # global for the linker, invisible outside
    .type max_tail, @function
max_tail:
    dec     rsi
    jz      2f
1:  add     rdi, 8
    mov     rdx, [rdi]
    cmp     rdx, rax
    cmovg   rax, rdx
    dec     rsi
    jnz     1b
2:  inc     qword ptr [rip + vec_calls_local]  # hidden alias: direct access
    ret
    .size max_tail, . - max_tail

    .data
    .globl vec_calls
    .type vec_calls, @object
    .size vec_calls, 8
    .p2align 3
vec_calls:
    .set vec_calls_local, vec_calls     # a local alias of the same storage
    .quad 0
    .section .note.GNU-stack,"",@progbits
```

```c
// file: lib/use.c
#include <stdio.h>
long vec_sum(const long *, unsigned long);
long vec_max(const long *, unsigned long);
extern long vec_calls;
int main(void) {
    long a[] = {3, -1, 41, 7};
    long s = vec_sum(a, 4), m = vec_max(a, 4);   /* calls first: argument order is unspecified */
    printf("sum %ld, max %ld, calls %ld\n", s, m, vec_calls);
}
```

```console
$ cd lib
$ gcc -shared vec.S -o libvec.so
$ nm -D --defined-only libvec.so
0000000000004008 D vec_calls
0000000000001117 T vec_max
00000000000010f9 T vec_sum
$ gcc use.c -L. -lvec -Wl,-rpath,'$ORIGIN' -o use && ./use
sum 50, max 41, calls 1
$ readelf -rW use | grep vec_calls | awk '{print $3, $5}'
R_X86_64_COPY vec_calls
$ readelf -dW use | grep -E 'NEEDED|RUNPATH'
 0x0000000000000001 (NEEDED)             Shared library: [libvec.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN]
```

Two calls were made, but the program prints `calls 1`. This is the **copy relocation** of [section 21.5](#215-copy-relocations) biting: the executable (non-PIE here; a GCC `-fPIE` build behaves the same) reads `vec_calls` with a plain PC-relative access, so the linker gave the executable its own copy (`R_X86_64_COPY`). `vec_sum` increments through the GOT, which `ld.so` points at the executable's copy: counted. `max_tail` increments through the hidden alias `vec_calls_local`, which is bound at link time to the *library's original* storage, which nobody else reads any more: lost. The lessons: a hidden alias for **exported data** is unsafe; either access exported variables only through the GOT, or (better) do not export variables at all and export an accessor function. (Hidden aliases for *functions* are fine and common: glibc uses them for most internal calls.)

`nm -D` lists the **dynamic** symbols: `vec_sum`, `vec_max` and `vec_calls`, but not `max_tail` (hidden) and not `vec_calls_local` (a local symbol). `-Wl,-rpath,'$ORIGIN'` records "look for libraries next to the executable" in `RUNPATH`, so no `LD_LIBRARY_PATH` is needed.

What happens if the library accesses its exported variable directly:

```asm
// file: lib/bad.S
    .intel_syntax noprefix
    .text
    .globl bump
bump:
    inc     qword ptr [rip + counter]   # exported data, no GOT
    ret
    .data
    .globl counter
counter: .quad 0
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd lib
$ gcc -c bad.S -o bad.o && gcc -shared bad.o -o libbad.so 2>&1 | sed 's|^.*/ld[^:]*: ||'
bad.o: warning: relocation against `counter' in read-only section `.text'
bad.o: relocation R_X86_64_PC32 against symbol `counter' can not be used when making a shared object; recompile with -fPIC
final link failed: bad value
collect2: error: ld returned 1 exit status
```

### 22.2 Visibility and interposition

ELF has four **visibility** values, set with `.hidden`, `.protected`, `.internal` in GAS (`__attribute__((visibility("hidden")))` in C, `global sym:function hidden` in NASM):

| Visibility | Exported from the `.so`? | Can be overridden (interposed)? | Calls/accesses inside the library |
|---|---|---|---|
| `default` | yes | yes | must go through PLT/GOT |
| `protected` | yes | no (the library always uses its own) | direct |
| `hidden` | no | — | direct |
| `internal` | no (and never called from outside even by pointer, by contract) | — | direct |

**Interposition** is the ELF rule that the *first* definition of a symbol in the global lookup order wins, even for calls made *inside* the library that defines it. `LD_PRELOAD` uses it to replace functions (memory debuggers replace `malloc` this way). The demo has a library function `greet` that calls `name` twice: once through the PLT (interposable), once through a hidden alias (not interposable).

```asm
// file: interp/greet.S
    .intel_syntax noprefix
    .text
    .globl name
    .type name, @function
name:
name_local:                         # same code, local label = hidden alias
    lea     rax, [rip + s_lib]
    ret
    .size name, . - name

    .globl greet
    .type greet, @function
greet:
    push    rbx
    call    name@PLT                # default visibility: can be interposed
    mov     rsi, rax
    lea     rdi, [rip + f1]
    xor     eax, eax
    call    printf@PLT
    call    name_local              # direct call: always this library's
    mov     rsi, rax
    lea     rdi, [rip + f2]
    xor     eax, eax
    call    printf@PLT
    pop     rbx
    ret
    .size greet, . - greet

    .section .rodata
s_lib: .asciz "library"
f1: .asciz "via PLT:   %s\n"
f2: .asciz "via alias: %s\n"
    .section .note.GNU-stack,"",@progbits
```

```asm
// file: interp/preload.S
    .intel_syntax noprefix
    .text
    .globl name
    .type name, @function
name:
    lea     rax, [rip + s]
    ret
    .size name, . - name
    .section .rodata
s: .asciz "PRELOADED"
    .section .note.GNU-stack,"",@progbits
```

```c
// file: interp/main.c
void greet(void);
int main(void) { greet(); }
```

```console
$ cd interp
$ gcc -shared greet.S -o libgreet.so && gcc -shared preload.S -o libpre.so
$ gcc main.c -L. -lgreet -Wl,-rpath,'$ORIGIN' -o main
$ ./main
via PLT:   library
via alias: library
$ LD_PRELOAD=./libpre.so ./main
via PLT:   PRELOADED
via alias: library
$ gcc -shared -Wl,-Bsymbolic greet.S -o libgreet.so && LD_PRELOAD=./libpre.so ./main
via PLT:   library
via alias: library
```

`-Bsymbolic` tells the linker to bind references inside the library to the library's own definitions, which makes the whole library non-interposable (and slightly faster). GCC's `-fno-semantic-interposition` gives the compiler the same freedom for C code. Many libraries hide everything by default (`-fvisibility=hidden`) and export only their API, which also shrinks the dynamic symbol table and speeds up loading.

---

## 23. Thread-local storage

### 23.1 The thread pointer

Each thread has its own copy of every `__thread`/`thread_local` variable. On x86-64 Linux, the **`fs` segment base** points at the current thread's **thread control block** (TCB); the TLS blocks of the executable and of the libraries loaded at startup sit *just below* it, at fixed negative offsets ("variant II" layout). glibc stores a pointer to the TCB itself at `fs:0`, so `mov rax, fs:[0]` gives the thread pointer as a normal address. The kernel switches `fs` base on every context switch. `arch_prctl(ARCH_SET_FS/ARCH_GET_FS)` sets and reads it, and on CPUs with **FSGSBASE** (Ivy Bridge and later, enabled by Linux 5.9+) user code can also use the `rdfsbase`/`wrfsbase` instructions (`AT_HWCAP2` bit 1, which we saw printed as `0x2` in [section 16](#16-process-startup-and-a-cat-clone)).

```text
        thread pointer (fs base)
              |
  ... | TLS of libc.so | TLS of the executable | TCB (struct pthread) ...
      ^                ^                       ^
   tp - x            tp - y                   tp      fs:[0] == tp
```

### 23.2 The four access models

| Model | Where it works | Code (Intel syntax) | Relocations |
|---|---|---|---|
| **Local-exec** (LE) | variable defined in the executable | `mov eax, fs:[var@tpoff]` | `R_X86_64_TPOFF32` (resolved at link time) |
| **Initial-exec** (IE) | any module loaded at startup | `mov rax, [rip + var@gottpoff]` then `mov eax, fs:[rax]` | `R_X86_64_GOTTPOFF` → GOT slot with `TPOFF64` |
| **General-dynamic** (GD) | anywhere, also `dlopen`ed libraries | `data16 lea rdi, [rip + var@tlsgd]`, `.word 0x6666`, `rex64 call __tls_get_addr@PLT` → `rax` = address | `TLSGD` → GOT pair `DTPMOD64` + `DTPOFF64` |
| **Local-dynamic** (LD) | several variables of the *same* module | `lea rdi, [rip + var@tlsld]`, `call __tls_get_addr@PLT`, then `lea rax, [rax + var@dtpoff]` | `TLSLD`, `DTPOFF32` |

The odd prefixes in the GD sequence (`data16`, `0x66 0x66`, `rex64`) are padding with a purpose: the sequence has a fixed size (16 bytes), so that the linker can **rewrite it in place** into the IE or LE form when it links an executable. Write it exactly like that; any other sequence cannot be relaxed (and newer linkers reject a non-standard one). GCC also offers the *TLS descriptor* dialect (`-mtls-dialect=gnu2`, `var@tlsdesc` and `call [rax + var@tlscall]`), which is faster for `dlopen`ed libraries; GCC 16 still defaults to the classic `gnu` dialect on x86-64.

### 23.3 Demo: per-thread counters from assembly

The executable defines a TLS counter and accesses it with **local-exec**; a shared library defines another one and accesses it with **general-dynamic** and **initial-exec**. Two threads (created with pthreads from C) bump both counters a different number of times; each thread sees only its own values. The program also checks the thread pointer three ways.

```asm
// file: tls/lib.S
    .intel_syntax noprefix
    .text
# long *lib_counter_addr(void): general-dynamic
    .globl lib_counter_addr
    .type lib_counter_addr, @function
lib_counter_addr:
    sub     rsp, 8                  # align for the call
    data16 lea rdi, [rip + lib_counter@tlsgd]
    .word   0x6666
    rex64 call __tls_get_addr@PLT
    add     rsp, 8
    ret
    .size lib_counter_addr, . - lib_counter_addr

# void lib_bump(void): initial-exec (fine: the library is loaded at startup)
    .globl lib_bump
    .type lib_bump, @function
lib_bump:
    mov     rax, [rip + lib_counter@gottpoff]   # offset from the thread pointer
    inc     qword ptr fs:[rax]
    ret
    .size lib_bump, . - lib_bump

    .section .tbss, "awT", @nobits  # T = TLS; .tbss is zero-initialized
    .globl lib_counter
    .type lib_counter, @object
    .size lib_counter, 8
    .p2align 3
lib_counter: .zero 8
    .section .note.GNU-stack,"",@progbits
```

```asm
// file: tls/exe.S
    .intel_syntax noprefix
    .text
# void exe_bump(void): local-exec
    .globl exe_bump
exe_bump:
    inc     qword ptr fs:[exe_counter@tpoff]
    ret

# long exe_get(void)
    .globl exe_get
exe_get:
    mov     rax, fs:[exe_counter@tpoff]
    ret

# void *tp_fs0(void): the thread pointer as stored at fs:0
    .globl tp_fs0
tp_fs0:
    mov     rax, fs:[0]
    ret

# void *tp_arch_prctl(void): ask the kernel for the fs base
    .globl tp_arch_prctl
tp_arch_prctl:
    sub     rsp, 24
    mov     edi, 0x1003             # ARCH_GET_FS
    mov     rsi, rsp                # where to store it
    mov     eax, 158                # arch_prctl
    syscall
    mov     rax, [rsp]
    add     rsp, 24
    ret

    .section .tdata, "awT", @progbits   # initialized TLS: every thread starts at 1000
    .p2align 3
exe_counter: .quad 1000
    .section .note.GNU-stack,"",@progbits
```

```c
// file: tls/main.c
#include <pthread.h>
#include <stdio.h>
#include <stdint.h>

void exe_bump(void); long exe_get(void);
void lib_bump(void); long *lib_counter_addr(void);
void *tp_fs0(void); void *tp_arch_prctl(void);

static void *worker(void *arg) {
    intptr_t n = (intptr_t)arg;
    for (intptr_t i = 0; i < n; i++) { exe_bump(); lib_bump(); }
    char buf[100];
    snprintf(buf, sizeof buf, "thread %ld: exe_counter %ld, lib_counter %ld, tp ok %d\n",
             (long)n, exe_get(), *lib_counter_addr(),
             tp_fs0() == tp_arch_prctl() && tp_fs0() == (void *)pthread_self());
    fputs(buf, stdout);
    return 0;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, 0, worker, (void *)3);
    pthread_join(a, 0);                 /* one after the other: stable output */
    pthread_create(&b, 0, worker, (void *)5);
    pthread_join(b, 0);
    worker((void *)0);                  /* the main thread */
}
```

```console
$ cd tls
$ gcc -shared lib.S -o libtlsdemo.so
$ gcc main.c exe.S -L. -ltlsdemo -Wl,-rpath,'$ORIGIN' -o tlsdemo && ./tlsdemo
thread 3: exe_counter 1003, lib_counter 3, tp ok 1
thread 5: exe_counter 1005, lib_counter 5, tp ok 1
thread 0: exe_counter 1000, lib_counter 0, tp ok 1
$ gcc -c lib.S -o lib.o && readelf -rW lib.o | grep -E 'TLS|TPOFF' | awk '{print $3, $5}'
R_X86_64_TLSGD lib_counter
R_X86_64_GOTTPOFF lib_counter
$ readelf -rW libtlsdemo.so | grep -E 'DTPMOD|DTPOFF|TPOFF' | awk '{print $3, $5}'
R_X86_64_TPOFF64 lib_counter
$ objdump -d -Mintel --no-show-raw-insn libtlsdemo.so | sed -n '/<lib_counter_addr>:/,/ret/p'
0000000000001109 <lib_counter_addr>:
    1109:	sub    rsp,0x8
    110d:	mov    rax,QWORD PTR fs:0x0
    1116:	add    rax,QWORD PTR [rip+0x2eb3]        # 3fd0 <lib_counter@@Base+0x3fd0>
    111d:	add    rsp,0x8
    1121:	ret
$ readelf -dW libtlsdemo.so | grep FLAGS
 0x000000000000001e (FLAGS)              STATIC_TLS
$ objdump -d -Mintel --no-show-raw-insn tlsdemo | sed -n '/<exe_bump>:/,/ret/p'
0000000000401308 <exe_bump>:
  401308:	inc    QWORD PTR fs:0xfffffffffffffff8
  401311:	ret
```

A surprise in the library: the object file has the general-dynamic relocation (`R_X86_64_TLSGD`), but the finished `.so` contains no `DTPMOD64`/`DTPOFF64` pair and no call to `__tls_get_addr`. Because `lib_bump` already uses initial-exec for the same variable, the library is marked `STATIC_TLS` (it can only be loaded at startup or into the surplus static TLS space), and `ld` used that to **relax** the 16-byte GD sequence into the IE form `mov rax, fs:0` / `add rax, [rip + GOT slot]` in place. This is why the GD sequence must be written byte for byte as the psABI says. A library that only used GD would keep `DTPMOD64`/`DTPOFF64` and the call.

Each thread starts with its own copy of the `.tdata` initializer (1000) and a zeroed `.tbss`. `pthread_self()` in glibc returns the TCB address, the same value as the `fs` base and `fs:[0]`. In the executable, the local-exec access is one instruction with a negative constant offset, resolved by the linker (`R_X86_64_TPOFF32`), with no run-time relocation at all.

> **Initial-exec in a `dlopen`ed library** works only if there is spare room in the static TLS area (glibc reserves a little "surplus" for this), otherwise `dlopen` fails with *cannot allocate memory in static TLS block*. Use general-dynamic (or TLS descriptors) for libraries that may be loaded with `dlopen`.

---

## 24. CFI directives and backtraces

### 24.1 Why unwind information matters

Debuggers, profilers, `backtrace()`, C++ exceptions, Rust panics and `pthread_cancel` all need to **unwind** the stack: given the current `rip` and `rsp`, find the caller's frame. Without a frame-pointer chain, they read **DWARF call frame information** from the `.eh_frame` section: for every address range it says how to compute the **CFA** (Canonical Frame Address = the value of `rsp` just *before* the `call` that entered the function) and where each saved register is stored relative to it.

GCC emits that information automatically for C. In hand-written assembly you write it with **CFI directives**, and the assembler builds `.eh_frame` from them:

| Directive | Meaning |
|---|---|
| `.cfi_startproc` / `.cfi_endproc` | start/end a function's unwind entry (an FDE). At start: CFA = `rsp + 8`, return address at CFA − 8 |
| `.cfi_def_cfa_offset N` | from here on, CFA = (CFA register) + N |
| `.cfi_adjust_cfa_offset N` | add N to the current offset (handy after `push`: +8; `pop`: −8) |
| `.cfi_def_cfa_register reg` | CFA is now computed from `reg` (after `mov rbp, rsp`) |
| `.cfi_def_cfa reg, N` | both at once |
| `.cfi_offset reg, N` | `reg`'s caller value is saved at CFA + N |
| `.cfi_rel_offset reg, N` | saved at (current CFA register) + N |
| `.cfi_restore reg` | `reg` has its original value again |
| `.cfi_remember_state` / `.cfi_restore_state` | push/pop the rules (for code after an early `ret` in the middle) |
| `.cfi_signal_frame` | this frame is a signal trampoline |
| `.cfi_undefined rip` | the end of the stack (used in `_start` and thread entry functions) |

### 24.2 Demo: `backtrace()` through an assembly function

C calls an assembly function `asm_mid`, which saves `rbx`, allocates 32 bytes without a frame pointer, and calls back into C. The C callback prints a backtrace with glibc's `backtrace()` (which uses the same unwinder as C++ exceptions). The `.S` file has its CFI directives under `#ifdef WITH_CFI`, so the same source builds both ways.

```asm
// file: cfi/mid.S
    .intel_syntax noprefix
#ifdef WITH_CFI
#define CFI(...) __VA_ARGS__
#else
#define CFI(...)
#endif
    .text
    .globl asm_mid
    .type asm_mid, @function
asm_mid:                            # void asm_mid(void (*fn)(void))
    CFI(.cfi_startproc)             # CFA = rsp + 8
    push    rbx
    CFI(.cfi_def_cfa_offset 16)     # CFA = rsp + 16
    CFI(.cfi_offset rbx, -16)       # caller's rbx is at CFA - 16
    sub     rsp, 32
    CFI(.cfi_def_cfa_offset 48)
    mov     rbx, rdi
    call    rbx
    add     rsp, 32
    CFI(.cfi_def_cfa_offset 16)
    pop     rbx
    CFI(.cfi_restore rbx)
    CFI(.cfi_def_cfa_offset 8)
    ret
    CFI(.cfi_endproc)
    .size asm_mid, . - asm_mid
    .section .note.GNU-stack,"",@progbits
```

```c
// file: cfi/bt.c
#include <execinfo.h>
#include <stdio.h>
void asm_mid(void (*)(void));
__attribute__((noinline)) void leaf(void) {
    void *buf[16];
    int n = backtrace(buf, 16);
    char **names = backtrace_symbols(buf, n);
    for (int i = 0; i < n; i++) {               /* print only the function names */
        char *s = names[i], *p = s;
        while (*p && *p != '(') p++;
        if (*p == '(' && p[1] != '+' && p[1] != ')') {
            char *q = ++p;
            while (*q && *q != '+' && *q != ')') q++;
            printf("  #%d %.*s\n", i, (int)(q - p), p);
        } else printf("  #%d ??\n", i);
    }
}
__attribute__((noinline)) void outer(void) { asm_mid(leaf); }
int main(void) { outer(); puts("done"); }
```

```console
$ cd cfi
$ gcc -O1 -rdynamic bt.c mid.S -o bt_nocfi && ./bt_nocfi
  #0 leaf
  #1 asm_mid
done
$ gcc -O1 -rdynamic -DWITH_CFI bt.c mid.S -o bt_cfi && ./bt_cfi
  #0 leaf
  #1 asm_mid
  #2 outer
  #3 main
  #4 ??
  #5 __libc_start_main
  #6 _start
done
```

Without CFI the unwinder finds no FDE for `asm_mid`'s return address... more precisely, it can unwind *out of* `leaf` (C, has CFI) into `asm_mid`, but it has no rule to get from `asm_mid` to its caller, so the trace stops there and `outer` and `main` are missing. With CFI it walks all the way to `_start`. (`-rdynamic` exports the program's symbols so that `backtrace_symbols` can name them; the `??` entry is a libc function without an exported name.)

The assembler turned the directives into an FDE:

```console
$ cd cfi
$ gcc -c -DWITH_CFI mid.S -o mid.o && readelf --debug-dump=frames mid.o | tail -n +4
00000000 0000000000000014 00000000 CIE
  Version:               1
  Augmentation:          "zR"
  Code alignment factor: 1
  Data alignment factor: -8
  Return address column: 16
  Augmentation data:     1b
  DW_CFA_def_cfa: r7 (rsp) ofs 8
  DW_CFA_offset: r16 (rip) at cfa-8
  DW_CFA_nop
  DW_CFA_nop

00000018 000000000000001c 0000001c FDE cie=00000000 pc=0000000000000000..0000000000000010
  DW_CFA_advance_loc: 1 to 0000000000000001
  DW_CFA_def_cfa_offset: 16
  DW_CFA_offset: r3 (rbx) at cfa-16
  DW_CFA_advance_loc: 4 to 0000000000000005
  DW_CFA_def_cfa_offset: 48
  DW_CFA_advance_loc: 9 to 000000000000000e
  DW_CFA_def_cfa_offset: 16
  DW_CFA_advance_loc: 1 to 000000000000000f
  DW_CFA_restore: r3 (rbx)
  DW_CFA_def_cfa_offset: 8
```

The **CIE** (Common Information Entry) holds the rules shared by all functions: CFA = `rsp` + 8, return address (column 16) at CFA − 8. The **FDE** (Frame Description Entry) for `asm_mid` covers bytes 0–0x10 and changes the rules after the `push` (byte 1), the `sub` (byte 5), the `add` (byte 0xe) and the `pop` (byte 0xf). (`r3` is DWARF's number for `rbx`; DWARF numbers the x86-64 registers `rax`=0, `rdx`=1, `rcx`=2, `rbx`=3, `rsi`=4, `rdi`=5, `rbp`=6, `rsp`=7, `r8`–`r15`=8–15, return address=16.)

### 24.3 C++ exceptions through assembly

The same missing information breaks exceptions. A C++ function throws, the exception must pass through `asm_mid` to reach the `catch` in `main`:

```cpp
// file: cfi/ex.cpp
#include <cstdio>
#include <stdexcept>
extern "C" void asm_mid(void (*)(void));
extern "C" void thrower(void) { throw std::runtime_error("thrown in C++"); }
int main() {
    try { asm_mid(thrower); }
    catch (const std::exception &e) { std::printf("caught: %s\n", e.what()); }
}
```

```console
$ cd cfi
$ g++ ex.cpp mid.S -o ex_nocfi && ./ex_nocfi; echo "exit status $?"
terminate called after throwing an instance of 'std::runtime_error'
  what():  thrown in C++
bash: line 1: <any> Aborted<any>./ex_nocfi
exit status 134
$ g++ -DWITH_CFI ex.cpp mid.S -o ex_cfi && ./ex_cfi
caught: thrown in C++
```

Without CFI the unwinder cannot get past `asm_mid`, finds no handler, and calls `std::terminate`, which aborts (exit status 134 = 128 + `SIGABRT`). The CFI version catches the exception and also restores `rbx` correctly on the way, because `.cfi_offset rbx, -16` told the unwinder where the caller's value was saved.

Rules of thumb:

- Put `.cfi_startproc`/`.cfi_endproc` around every function that calls other code, and a CFI line after every instruction that changes `rsp` or saves a callee-saved register.
- With a frame pointer it is three lines: `push rbp` / `.cfi_def_cfa_offset 16` / `.cfi_offset rbp, -16` / `mov rbp, rsp` / `.cfi_def_cfa_register rbp`; after that, `rsp` changes need no more directives.
- Leaf functions that never call anything need no CFI for exceptions, but profilers and debuggers still like a minimal `.cfi_startproc`/`.cfi_endproc` pair.
- Check your work: `gdb -batch -ex 'break leaf' -ex run -ex bt ./prog` must show the whole chain.
- NASM has no CFI directives. Either keep frame pointers (so debuggers can use the chain), generate `.eh_frame` with macros (several open-source projects ship such macro files), or write the function in GAS.

---

## 25. ARM64 comparison

If you know the [ARM64 guide](../arm64-assembly-guide.md), this table maps its ABI and OS chapters onto x86-64:

| Topic | x86-64 (System V) | ARM64 (AAPCS64, Linux) |
|---|---|---|
| Call / return | `call` pushes the return address; `ret` pops it | `bl` writes `x30` (LR); `ret` jumps to `x30` |
| Integer arguments | 6: `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` | 8: `x0`–`x7` |
| FP arguments | 8: `xmm0`–`xmm7` | 8: `v0`–`v7` |
| Return | `rax` (+`rdx`), `xmm0` (+`xmm1`) | `x0` (+`x1`), `v0`–`v3` (HFA) |
| Large struct return | hidden pointer in `rdi` | pointer in `x8` (a dedicated register: arguments do not shift) |
| Structs of floats | per-eightbyte classification, max 16 bytes | HFA/HVA: up to 4 floats/doubles/vectors in `v` registers |
| Callee-saved | `rbx`, `rbp`, `r12`–`r15` | `x19`–`x28`, `x29`, low 64 bits of `v8`–`v15` |
| Stack alignment | 16 at the `call` (so `rsp % 16 == 8` on entry) | `sp` always 16-aligned (hardware-checked) |
| Red zone | 128 bytes | none on Linux |
| Variadic | `al` = vector register count | nothing extra on Linux (Apple: variadic args on the stack) |
| System call | `syscall`; number in `rax`; args `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`; `rcx`/`r11` clobbered | `svc #0`; number in `x8`; args `x0`–`x5`; nothing else clobbered |
| `write` / `exit_group` numbers | 1 / 231 | 64 / 94 (the generic table) |
| `open`, `fork` | exist (2, 57) | only `openat`, `clone` (the generic table drops old calls) |
| Signal restorer | required (`SA_RESTORER`) | provided by the vDSO (`__kernel_rt_sigreturn`); libc still sets `SA_RESTORER` |
| Thread pointer | `fs` base (`mov rax, fs:[0]`) | `tpidr_el0` (`mrs x0, tpidr_el0`) |
| TLS layout | variant II (TLS below the TP) | variant I (TLS above the TP) |
| GOT access | `mov rax, [rip + sym@GOTPCREL]` | `adrp x0, :got:sym` + `ldr x0, [x0, :got_lo12:sym]` |
| PC-relative address | `lea rax, [rip + sym]` (±2 GiB) | `adrp` + `add :lo12:` (±4 GiB) |
| CFI | the same `.cfi_*` directives; CFA starts at `rsp + 8` | the same directives; CFA starts at `sp + 0`, return address in `x30` |

The `cat` clone, the signal handler, `clone` and the TLS demo in this guide solve the same problems as the ARM64 guide's system-call and linking chapters, so you can read them side by side.

---

## 26. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `rsp` not 16-byte aligned at a `call` | `SIGSEGV` inside `printf` or another libc function, on a `movaps` | an odd number of 8-byte pushes or `sub rsp, 8+16k` before calling ([section 6](#6-stack-alignment)) |
| Callee-saved register used without saving it | caller misbehaves later, often only at `-O2` | push/pop `rbx`, `rbp`, `r12`–`r15`; test with an ABI checker ([section 5](#5-callee-saved-registers)) |
| Using the top half of a 32-bit argument | huge or wrong values (`4294967295` instead of −1) | `movsxd rax, edi` / `mov eax, edi` |
| `al` not set before a variadic call | floating-point arguments print as garbage | `mov eax, N` (number of `xmm` args) or `xor eax, eax` |
| Passing `float` to `printf` | wrong values | convert to `double` (`cvtss2sd`) |
| Expecting `xmm` registers to survive a call | values lost after `call` | keep them on the stack; System V has no callee-saved vector registers |
| 4th syscall argument in `rcx` | the call ignores it or fails with `EINVAL` | use `r10` for syscalls |
| Keeping a value in `rcx` or `r11` across `syscall` | value destroyed | use other registers |
| Checking `rax == -1` after a raw syscall | errors never detected | errors are −4095 … −1: `cmp rax, -4095` / `jae` |
| `int 0x80` in 64-bit code | `EFAULT` for stack/heap pointers, wrong syscall numbers | use `syscall` and the 64-bit numbers |
| Forward-referenced `.equ` constant used as an immediate in GAS Intel syntax | crash: the value is loaded from that address | define constants before use, or write `OFFSET name` ([section 12.3](#123-qsort-with-an-assembly-comparator)) |
| No `.note.GNU-stack` section | linker warning, executable stack | add `.section .note.GNU-stack,"",@progbits` |
| Absolute address (`[sym]`, `mov eax, OFFSET sym`) in PIE or shared code | *relocation R_X86_64_32S ... recompile with -fPIC* | `[rip + sym]`, `lea reg, [rip + sym]`; NASM: `default rel` |
| Direct access to an exported variable in a `.so` | *relocation R_X86_64_PC32 against symbol ... can not be used when making a shared object* | `[rip + sym@GOTPCREL]`, or do not export data |
| Hidden alias for exported **data** | the executable and the library see different copies | use the GOT, or export accessor functions ([section 22](#22-a-shared-library-in-assembly-and-symbol-visibility)) |
| Signal handler installed without `SA_RESTORER` | `SIGSEGV` (`SI_KERNEL`) when the signal arrives | a restorer that calls `rt_sigreturn` |
| glibc's `struct sigaction` passed to the raw `rt_sigaction` | garbage flags or mask | use the kernel layout: handler, flags, restorer, mask |
| A `clone`d thread returns or calls `exit_group` | crash, or the whole process exits | end threads with `exit` (60) |
| `exit_group` after `printf` | missing output when stdout is a pipe or file | call `exit` (it flushes stdio) |
| `.a` library before the objects that use it | *undefined reference* | put `-lfoo` after the objects |
| Non-standard TLS general-dynamic sequence | link errors or wrong results after relaxation | copy the psABI sequence exactly: `data16 lea`, `.word 0x6666`, `rex64 call` |
| No CFI in assembly functions that call other code | truncated backtraces; C++ exceptions call `std::terminate` | `.cfi_startproc`, `.cfi_def_cfa_offset`, `.cfi_offset`, `.cfi_endproc` |
| Windows code without shadow space | the callee overwrites your stack data | reserve 32 bytes above the return address before every call |
| Windows: `long` assumed to be 64 bits | truncated values | LLP64: use `long long`/`int64_t` |
| `call`/`pop` to read `rip` in 64-bit code | slow returns (return stack buffer mispredictions) | `lea reg, [rip + label]` |
| Using data past `brk` or after `munmap` | random corruption, or `SIGSEGV` | track sizes; unmap only what you no longer use |

---

## 27. Cheat sheet

```text
CALLS            call f      = push next-rip; jmp f        ret = pop rip
                 tail call: jmp f                           indirect: call rax / call [rip+f@GOTPCREL]

SYSTEM V ARGS    int:  rdi rsi rdx rcx r8 r9, then stack [rsp+8], [rsp+16] ... (on entry)
                 fp:   xmm0..xmm7 (counted separately)
                 ret:  rax (rdx), xmm0 (xmm1), st0 for long double, hidden ptr in rdi for MEMORY
                 save: rbx rbp r12 r13 r14 r15 (rsp)   scratch: everything else, all xmm
                 align: rsp % 16 == 0 at the call;  red zone: 128 bytes below rsp
                 varargs: al = number of xmm args;  DF = 0 on entry and exit

STRUCTS          <= 16 bytes: per eightbyte, INTEGER -> rdi.., SSE -> xmm..; mixed eightbyte -> INTEGER
                 > 16 bytes or long double: MEMORY (stack copy / hidden pointer, returned in rax)
                 __int128: rdi:rsi (low:high), return rax:rdx

WINDOWS x64      rcx rdx r8 r9 / xmm0-3 by position; 32-byte shadow space; args at [rsp+40]
                 save: rbx rbp rdi rsi r12-r15 xmm6-xmm15; no red zone; long = 32 bits

PROLOGUE         push rbp; mov rbp, rsp; sub rsp, 16k     ...    leave; ret
                 or: push regs (odd count) / sub rsp, 8+16k ...  add rsp; pop regs; ret

SYSCALL          rax = nr; rdi rsi rdx r10 r8 r9; syscall; rax = result or -errno (-4095..-1)
                 destroyed: rcx (= rip), r11 (= rflags)
                 0 read 1 write 2 open 3 close 9 mmap 10 mprotect 11 munmap 12 brk
                 13 rt_sigaction 15 rt_sigreturn 39 getpid 56 clone 57 fork 59 execve
                 60 exit 61 wait4 62 kill 158 arch_prctl 202 futex 231 exit_group 257 openat

ENTRY STACK      [rsp] argc, [rsp+8] argv[0..], NULL, envp[..], NULL, auxv (type, value).. AT_NULL
                 rsp % 16 == 0, no return address, rdx = 0 (static) / rtld_fini (from ld.so)

MMAP             mmap(0, len, PROT_READ|PROT_WRITE=3, MAP_PRIVATE|MAP_ANONYMOUS=0x22, -1, 0)

SIGNALS          k_sigaction { handler, flags | SA_RESTORER 0x04000000, restorer, mask } ; sigsetsize 8
                 restorer: mov eax, 15; syscall        ucontext: rip at +168, rsp at +160, rax at +144

PIC              local data:   lea rax, [rip + x]           extern data: mov rax, [rip + x@GOTPCREL]
                 extern func:  call f@PLT                    no-PLT:      call [rip + f@GOTPCREL]
                 NASM:         default rel; call f wrt ..plt; mov rax, [rel x wrt ..gotpc]

TLS              LE: mov rax, fs:[x@tpoff]       IE: mov rax, [rip + x@gottpoff]; mov rax, fs:[rax]
                 GD: data16 lea rdi, [rip + x@tlsgd]; .word 0x6666; rex64 call __tls_get_addr@PLT
                 thread pointer: mov rax, fs:[0]

VISIBILITY       .hidden sym  .protected sym  .internal sym      -fvisibility=hidden  -Bsymbolic

CFI              .cfi_startproc / push rbx / .cfi_def_cfa_offset 16 / .cfi_offset rbx, -16
                 sub rsp, 32 / .cfi_def_cfa_offset 48 ... .cfi_endproc

BUILD            gcc x.S -o x                    (with libc, main)
                 gcc -nostdlib -static x.S -o x  (no libc, _start)
                 gcc -shared x.S -o libx.so      gcc main.c -L. -lx -Wl,-rpath,'$ORIGIN'
                 nasm -f elf64 x.asm -o x.o      nasm -f win64 (Windows COFF)

INSPECT          objdump -dr -Mintel   readelf -rW   readelf -lW   readelf -dW   nm -D
                 readelf --debug-dump=frames   strace -f   ldd   LD_SHOW_AUXV=1   LD_BIND_NOW=1
```

The NASM forms in the PIC line were checked by assembling them. Note that NASM 3.02 rejects `wrt ..gotpcrel`, the spelling found in many older tutorials (*symbol `..gotpcrel' not defined*); `wrt ..gotpc` in 64-bit mode produces the `R_X86_64_GOTPCREL` relocation. NASM emits the plain, non-relaxable form, so the linker keeps the GOT load even when the symbol turns out to be local.

```nasm
; file: nasm_pic/pic.asm
        default rel
        extern  puts, some_var
        section .text
        global  f:function
f:      sub     rsp, 8
        mov     rax, [rel some_var wrt ..gotpc]
        mov     rdi, [rax]
        call    puts wrt ..plt
        add     rsp, 8
        ret
        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ cd nasm_pic
$ nasm -f elf64 pic.asm -o pic.o && readelf -rW pic.o | grep R_X86 | awk '{print $3, $5}'
R_X86_64_GOTPCREL some_var
R_X86_64_PLT32 puts
```

---

## 28. Official references

- System V Application Binary Interface, AMD64 Architecture Processor Supplement (the psABI), maintained by H.J. Lu and others: <https://gitlab.com/x86-psABIs/x86-64-ABI> (PDF builds under *Releases* / CI artifacts).
- Microsoft, *x64 calling convention* and *x64 ABI conventions*: <https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention> and <https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions>.
- Microsoft, *x64 exception handling* (unwind data, `.pdata`/`.xdata`): <https://learn.microsoft.com/en-us/cpp/build/exception-handling-x64>.
- Linux man pages: `syscall(2)` (calling conventions per architecture), `syscalls(2)`, `execve(2)`, `getauxval(3)`, `rt_sigaction(2)` (`sigaction(2)`), `sigreturn(2)`, `clone(2)`, `futex(2)`, `mmap(2)`, `brk(2)`, `arch_prctl(2)`, `vdso(7)`, `ld.so(8)`: <https://man7.org/linux/man-pages/>.
- Linux kernel source: `arch/x86/entry/syscalls/syscall_64.tbl` (the syscall table), `arch/x86/entry/entry_64.S` (the `syscall` entry), `arch/x86/kernel/signal_64.c` (signal frames): <https://git.kernel.org/>.
- Ulrich Drepper, *ELF Handling For Thread-Local Storage*: <https://www.akkadia.org/drepper/tls.pdf>.
- Ulrich Drepper, *How To Write Shared Libraries*: <https://www.akkadia.org/drepper/dsohowto.pdf>.
- GNU `as` manual, CFI directives and x86-specific syntax: <https://sourceware.org/binutils/docs/as/>.
- GNU `ld` manual, linker scripts: <https://sourceware.org/binutils/docs/ld/Scripts.html>.
- NASM manual, ELF extensions (`wrt ..plt`, `..gotpcrel`, `..tlsie`), win64 output: <https://www.nasm.us/doc/>.
- DWARF Debugging Information Format, version 5 (call frame information, chapter 6.4): <https://dwarfstd.org/>.
- GCC manual, x86 function attributes (`ms_abi`, `sysv_abi`) and code generation options (`-fno-plt`, `-mno-red-zone`, `-mtls-dialect`): <https://gcc.gnu.org/onlinedocs/gcc/>.
