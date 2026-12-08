# The Complete Guide to ARM64 (AArch64) Assembly Programming

*From the first `svc #0` to NEON, SVE, atomics, inline assembly, and bare metal — with working demos built with GCC and Clang.*

> **How to use this guide.** Part I sets up the tools and explains the machine. Part II teaches the core instruction set one family at a time. Part III builds real programs: functions, the calling convention, mixing with C, and Linux system calls. Part IV covers floating point and vector programming (NEON and SVE). Part V is for advanced work: atomics, inline assembly, compiler output, linking, debugging, security features, encoding, performance, and system-level programming. Part VI has complete projects, exercises with solutions, and a quick reference.
>
> **Every demo in this guide was built and run.** Each file starts with a `// file: name` comment. The `console` blocks show the exact commands and their real output. They were produced with GCC 15.3 and Clang 23 cross-compiling for `aarch64-linux`, and run under `qemu-aarch64` 11.1 user-mode emulation. On a real ARM64 Linux machine (Raspberry Pi 4/5, AWS Graviton, Ampere, an ARM laptop, a Linux VM on an Apple Silicon Mac) you get the same output natively. [Chapter 2](#2-setting-up-the-toolchain) shows how to set up both.

---

## Table of Contents

**Part I — Foundations**

1. [Introduction to AArch64](#1-introduction-to-aarch64)
2. [Setting Up the Toolchain](#2-setting-up-the-toolchain)
3. [Your First Programs](#3-your-first-programs)
4. [Registers](#4-registers)
5. [GNU Assembler Syntax and Directives](#5-gnu-assembler-syntax-and-directives)

**Part II — The Core Instruction Set**

6. [Moving Data and Immediates](#6-moving-data-and-immediates)
7. [Integer Arithmetic](#7-integer-arithmetic)
8. [Logic, Shifts, and Bit Manipulation](#8-logic-shifts-and-bit-manipulation)
9. [Flags, Comparisons, and Conditional Select](#9-flags-comparisons-and-conditional-select)
10. [Branches and Control Flow](#10-branches-and-control-flow)
11. [Loading and Storing Memory](#11-loading-and-storing-memory)

**Part III — Functions and Programs**

12. [The Stack and the Calling Convention (AAPCS64)](#12-the-stack-and-the-calling-convention-aapcs64)
13. [Writing Functions](#13-writing-functions)
14. [Mixing Assembly and C](#14-mixing-assembly-and-c)
15. [Arrays, Strings, and Structures](#15-arrays-strings-and-structures)
16. [Linux System Calls](#16-linux-system-calls)

**Part IV — Floating Point and Vectors**

17. [Floating Point](#17-floating-point)
18. [NEON (Advanced SIMD)](#18-neon-advanced-simd)
19. [SVE and SVE2](#19-sve-and-sve2)

**Part V — Advanced Topics**

20. [Atomics and the Memory Model](#20-atomics-and-the-memory-model)
21. [Inline Assembly in C](#21-inline-assembly-in-c)
22. [Intrinsics](#22-intrinsics)
23. [Reading Compiler Output](#23-reading-compiler-output)
24. [Linking, Relocations, and Position-Independent Code](#24-linking-relocations-and-position-independent-code)
25. [Debugging](#25-debugging)
26. [Security Features: PAC, BTI, and MTE](#26-security-features-pac-bti-and-mte)
27. [Instruction Encoding](#27-instruction-encoding)
28. [Performance](#28-performance)
29. [System Programming and Exception Levels](#29-system-programming-and-exception-levels)
30. [Platform Differences: Linux, macOS, Windows](#30-platform-differences-linux-macos-windows)

**Part VI — Projects and Reference**

31. [Complete Projects](#31-complete-projects)
32. [Exercises with Solutions](#32-exercises-with-solutions)
33. [Quick Reference](#33-quick-reference)

---

# Part I — Foundations

## 1. Introduction to AArch64

### 1.1 What "ARM64" actually means

Several names are used for the same thing, and it helps to keep them apart:

| Name | What it is |
|---|---|
| **Arm architecture** | The specification published by Arm Ltd. Versions: ARMv7, **ARMv8-A** (2011, first 64-bit), ARMv8.1 … ARMv8.9, **ARMv9-A** (2021), ARMv9.1 … ARMv9.6. |
| **AArch64** | The 64-bit *execution state* introduced by ARMv8-A. |
| **AArch32** | The 32-bit execution state (compatible with ARMv7). Many newer cores no longer implement it. |
| **A64** | The *instruction set* used in AArch64. This guide is about A64. |
| **A32 / T32** | The 32-bit ARM and Thumb instruction sets of AArch32. They are completely different from A64. |
| **arm64** | The name Linux (kernel, Debian), Apple, and Windows use for AArch64. |
| **aarch64** | The name GCC, LLVM, glibc, QEMU and most Linux distributions use. |

"ARM64 assembly", "AArch64 assembly" and "A64 assembly" all mean the same thing in practice.

> **Important:** 32-bit ARM tutorials (with `r0`–`r15`, `push {r4, lr}`, `ldmia`, conditional execution on every instruction, Thumb mode) do **not** apply here. A64 was designed from scratch. Its registers, encodings, and conventions are all different.

### 1.2 Where AArch64 runs

- **Phones and tablets**: every modern Android and iOS device.
- **Apple Silicon Macs** (M1 to M5).
- **Servers and cloud**: AWS Graviton, Ampere Altra/One, Microsoft Cobalt, Google Axion, NVIDIA Grace.
- **Single-board computers**: Raspberry Pi 3/4/5 (with a 64-bit OS), Rock Pi, Orange Pi, Jetson.
- **Windows on ARM** laptops (Snapdragon X).
- **Embedded and automotive**: Cortex-A application processors.

### 1.3 Design in one paragraph

A64 is a **load/store RISC** architecture. Arithmetic works only on registers, and memory is touched only by load and store instructions. Every instruction is exactly **32 bits** (4 bytes) wide and 4-byte aligned. There are **31 general-purpose 64-bit registers** (`x0`–`x30`), a dedicated stack pointer, and a register that reads as zero. There are 32 separate 128-bit floating-point/SIMD registers. Condition flags are set only by instructions that ask for it (the `s` suffix: `adds`, `subs`). There is no general conditional execution as in 32-bit ARM. Instead there are conditional branches and powerful *conditional select* instructions. Memory is little-endian in practice. Unaligned accesses are allowed for normal loads and stores.

### 1.4 Architecture versions and features you will meet

Features are named `FEAT_xxx` in the Arm manual and enabled in compilers with `-march=armv8.x-a+feature`.

| Version | Notable features for assembly programmers |
|---|---|
| ARMv8.0 | Base A64, NEON (Advanced SIMD), FP, optional CRC32 and crypto (AES/SHA) |
| ARMv8.1 | **LSE atomics** (`ldadd`, `cas`, `swp`), RDMA |
| ARMv8.2 | Half-precision FP arithmetic (FP16), dot product (optional), **SVE** (optional) |
| ARMv8.3 | **Pointer authentication** (PAC), `ldapr`, complex-number FP |
| ARMv8.4 | Unaligned atomics within 16 bytes, `ldapur`, flag manipulation |
| ARMv8.5 | **BTI** (branch target identification), **MTE** (memory tagging), `rndr` random numbers |
| ARMv8.6 | BF16, I8MM (int8 matrix multiply) |
| ARMv8.7 | `ld64b`/`st64b`, WFET |
| ARMv8.8 | `mops`: `cpyp`/`setp` memcpy/memset instructions, `bc.cond` hinted branches |
| ARMv8.9 / v9.4 | **CSSC**: scalar `abs`, `cnt`, `ctz`, `smax`, `umin` … |
| ARMv9.0 | **SVE2** mandatory, TME (optional) |
| ARMv9.2 | **SME** (Scalable Matrix Extension) |

A program that uses a feature its CPU lacks dies with `SIGILL` (illegal instruction). [Chapter 29](#29-system-programming-and-exception-levels) shows how to detect features at runtime.

### 1.5 What you need to know already

- Binary and hexadecimal, two's complement.
- Basic C (pointers, arrays, structs). Many demos call into C or are called from C.
- Using a Linux shell.

---

## 2. Setting Up the Toolchain

You need four things: an **assembler**, a **linker**, a **C library** (optional), and a way to **run** ARM64 binaries. GCC and Clang both include an assembler driver for `.S` files.

### 2.1 Option A — native ARM64 Linux

On a Raspberry Pi, Graviton instance, ARM laptop, or a Linux VM on Apple Silicon, everything is native:

```sh
# Debian / Ubuntu / Raspberry Pi OS
sudo apt install build-essential clang gdb
# Fedora
sudo dnf install gcc clang gdb binutils
# openSUSE
sudo zypper install gcc clang gdb
```

Verify you are on AArch64:

```sh
uname -m          # prints: aarch64
```

### 2.2 Option B — cross-compiling on x86-64 with QEMU

On an x86-64 PC you install an ARM64 cross-compiler, an ARM64 C library ("sysroot"), and **QEMU user-mode emulation**. QEMU user mode runs a single ARM64 Linux program on your x86 machine and translates its system calls to the host kernel.

```sh
# Debian / Ubuntu
sudo apt install gcc-aarch64-linux-gnu libc6-dev-arm64-cross qemu-user clang gdb-multiarch
# sysroot: /usr/aarch64-linux-gnu

# openSUSE (Tumbleweed / Leap)
sudo zypper install cross-aarch64-gcc15 cross-aarch64-binutils cross-aarch64-glibc-devel qemu-linux-user clang gdb
# sysroot: /usr/aarch64-suse-linux/sys-root

# Arch Linux
sudo pacman -S aarch64-linux-gnu-gcc qemu-user clang
# sysroot: /usr/aarch64-linux-gnu

# Fedora: the cross gcc has no user-space glibc, so it works only for
# freestanding (-nostdlib) programs. Use a Debian/Ubuntu container
# (podman run -it ubuntu) for the full experience.
```

Clang is a cross-compiler out of the box. It needs only `--target=` and the sysroot of the GCC cross toolchain for headers, libraries, and the linker.

### 2.3 The environment variables used throughout this guide

So that one set of commands works everywhere, every demo uses four shell variables. **Set them once per terminal**:

```sh
# --- Native ARM64 Linux ---
export CC=gcc
export CLANG=clang
export RUN=                       # empty: run programs directly
export OBJDUMP=objdump READELF=readelf

# --- Cross on Debian/Ubuntu/Arch (x86-64 host) ---
export SR=/usr/aarch64-linux-gnu
export CC=aarch64-linux-gnu-gcc
export CLANG="clang --target=aarch64-linux-gnu --sysroot=$SR"
export RUN="qemu-aarch64 -L $SR"  # -L tells QEMU where the ARM64 libc lives
export OBJDUMP=aarch64-linux-gnu-objdump READELF=aarch64-linux-gnu-readelf

# --- Cross on openSUSE (x86-64 host) ---
export SR=/usr/aarch64-suse-linux/sys-root
export CC=aarch64-suse-linux-gcc
export CLANG="clang --target=aarch64-suse-linux --sysroot=$SR -fuse-ld=bfd -Wno-unused-command-line-argument"
export RUN="qemu-aarch64 -L $SR"
export OBJDUMP=aarch64-suse-linux-objdump READELF=aarch64-suse-linux-readelf
```

Then every demo is built and run like this:

```sh
$CC   prog.S -o prog && $RUN ./prog     # with GCC
$CLANG prog.S -o prog && $RUN ./prog    # with Clang
```

> **Tip — binfmt_misc.** Most distributions register QEMU with the kernel's `binfmt_misc`. Then `./prog` runs an ARM64 binary directly on x86. Statically linked programs (`-static`) need no `-L` at all. Check with `ls /proc/sys/fs/binfmt_misc/ | grep aarch64`.

### 2.4 `.s` versus `.S`

| Extension | Meaning |
|---|---|
| `.s` | Pure assembly. Passed straight to the assembler. |
| `.S` | Assembly **run through the C preprocessor first**. You can use `#include`, `#define`, `#if`, and C-style comments. |

This guide uses `.S` everywhere. It costs nothing and allows `#define` constants.

### 2.5 The build pipeline

```
 prog.S ──cpp──► prog.s ──as──► prog.o ──ld──► prog (ELF executable)
                                   ▲
                    crt1.o, libc ──┘   (only if you link with the C library)
```

`gcc prog.S -o prog` does all of this in one step. You can also run each step yourself:

```sh
$CC -E prog.S -o prog.s       # preprocess only
$CC -c prog.S -o prog.o       # assemble to an object file
$CC prog.o -o prog            # link with the C runtime and libc
aarch64-linux-gnu-as prog.s -o prog.o   # the raw GNU assembler
aarch64-linux-gnu-ld prog.o -o prog     # the raw linker (no libc!)
```

Useful compiler flags for assembly work:

| Flag | Effect |
|---|---|
| `-c` | Assemble only; do not link |
| `-S` | (for `.c` input) emit assembly instead of an object file |
| `-nostdlib` | Do not link the C runtime or libc; you provide `_start` |
| `-static` | Link statically (no dynamic loader needed) |
| `-g` | Emit debug info (line numbers for your `.S` file) |
| `-march=armv8.2-a+sve` | Enable extra instruction-set features |
| `-Wa,-al` | Ask the GNU assembler for a listing |
| `-no-pie` | Build a non-PIE executable (fixed load address) |

### 2.6 A Makefile for experiments

```make
# Makefile — put next to your .S files; `make prog` builds prog.S or prog.c
CC  ?= aarch64-linux-gnu-gcc
RUN ?= qemu-aarch64 -L /usr/aarch64-linux-gnu
CFLAGS  ?= -g -O2 -Wall
ASFLAGS ?= -g

%: %.S
	$(CC) $(ASFLAGS) $< -o $@

%: %.c
	$(CC) $(CFLAGS) $< -o $@

run-%: %
	$(RUN) ./$<

.PHONY: clean
clean:
	rm -f *.o $(basename $(wildcard *.S *.c))
```

---

## 3. Your First Programs

### 3.1 The smallest possible program: exit with a status

This program uses no C library. It asks the Linux kernel to end the process with exit status 42.

```asm
// file: exit42.S
// The smallest ARM64 Linux program: exit(42) with a raw system call.

    .global _start          // make the entry point visible to the linker
    .text                   // the following goes into the code section

_start:                     // the linker's default entry point
    mov     x0, #42         // x0 = first syscall argument: the exit status
    mov     x8, #93         // x8 = syscall number: 93 is exit on arm64 Linux
    svc     #0              // "supervisor call": trap into the kernel
```

```console
$ $CC -nostdlib -static exit42.S -o exit42
$ $RUN ./exit42; echo "exit status: $?"
exit status: 42
```

What happened:

1. `-nostdlib` tells GCC not to add the C runtime. Our `_start` is the very first code that runs.
2. `mov x0, #42` puts 42 in register `x0`.
3. `mov x8, #93` selects the system call. On ARM64 Linux, `x8` holds the syscall number and `x0`–`x5` hold the arguments.
4. `svc #0` switches to the kernel, which runs `exit(42)`.

### 3.2 Hello, world with system calls

```asm
// file: hello_raw.S
// Hello world without libc: write(1, msg, len) then exit(0).

    .global _start
    .text
_start:
    mov     x0, #1              // fd 1 = stdout
    adr     x1, msg             // x1 = address of msg (PC-relative)
    mov     x2, #len            // x2 = number of bytes
    mov     x8, #64             // 64 = write
    svc     #0

    mov     x0, #0              // status 0
    mov     x8, #93             // 93 = exit
    svc     #0

msg:
    .ascii  "Hello, ARM64!\n"
    .equ    len, . - msg        // assembler computes the length
```

```console
$ $CC -nostdlib -static hello_raw.S -o hello_raw
$ $RUN ./hello_raw
Hello, ARM64!
```

`adr x1, msg` computes the address of `msg` relative to the current instruction. That is why the program works wherever it is loaded. `. - msg` means "the current location minus the address of `msg`", which is the string length (14). We placed the read-only string in `.text` for simplicity. Real programs put it in `.rodata` (see below).

### 3.3 Hello, world with the C library

Usually you let the C runtime start the program and write `main` in assembly:

```asm
// file: hello_libc.S
// main() in assembly, calling printf from the C library.

    .global main
    .text
main:
    stp     x29, x30, [sp, #-16]!   // save frame pointer and return address
    mov     x29, sp                 // set up our frame pointer

    adrp    x0, fmt                 // x0 = 4 KiB page containing fmt
    add     x0, x0, :lo12:fmt       // + low 12 bits of fmt's address
    mov     w1, #2026               // second printf argument
    bl      printf                  // call printf(fmt, 2026)

    mov     w0, #0                  // return 0 from main
    ldp     x29, x30, [sp], #16     // restore x29 and x30
    ret                             // return to the address in x30

    .section .rodata
fmt:
    .asciz  "Hello from main, the year is %d\n"
```

```console
$ $CC hello_libc.S -o hello_libc
$ $RUN ./hello_libc
Hello from main, the year is 2026
$ $CLANG hello_libc.S -o hello_libc_clang
$ $RUN ./hello_libc_clang
Hello from main, the year is 2026
```

New ideas here (all covered in depth later):

- **`bl printf`** ("branch with link") jumps to `printf` and stores the return address in `x30` (the *link register*, LR).
- Because `bl` overwrites `x30`, a function that calls others must **save `x30` first**. `stp x29, x30, [sp, #-16]!` pushes both the frame pointer and LR in one instruction. `ldp ... [sp], #16` pops them.
- **`adrp` + `add :lo12:`** is the standard way to get the address of a global symbol. It works for any symbol within ±4 GiB.
- `ret` jumps to the address in `x30`.
- `.asciz` stores a string with a terminating zero byte, as C expects.

### 3.4 Looking at the machine code

`objdump -d` disassembles an object file or executable:

```console
$ $CC -c hello_raw.S -o hello_raw.o
$ $OBJDUMP -d hello_raw.o

hello_raw.o:     file format elf64-littleaarch64


Disassembly of section .text:

0000000000000000 <_start>:
   0:	d2800020 	mov	x0, #0x1                   	// #1
   4:	100000e1 	adr	x1, 20 <msg>
   8:	d28001c2 	mov	x2, #0xe                   	// #14
   c:	d2800808 	mov	x8, #0x40                  	// #64
  10:	d4000001 	svc	#0x0
  14:	d2800000 	mov	x0, #0x0                   	// #0
  18:	d2800ba8 	mov	x8, #0x5d                  	// #93
  1c:	d4000001 	svc	#0x0

0000000000000020 <msg>:
  20:	6c6c6548 	.word	0x6c6c6548
  24:	41202c6f 	.word	0x41202c6f
  28:	34364d52 	.word	0x34364d52
  2c:	Address 0x2c is out of bounds.

```

Notice:

- Every instruction is 4 bytes, and the addresses go up by 4.
- The data at `msg` is shown as `.word`, not as instructions. The assembler emits hidden *mapping symbols* (`$x` marks the start of code, `$d` the start of data), and objdump uses them to tell code from data. The word `0x6c6c6548` is the bytes `48 65 6c 6c`, which is `"Hell"` stored little-endian.
- `adr x1, 20 <msg>`: the assembler resolved the label to an offset from the instruction itself (`0x20 - 0x4 = 0x1c`).

### 3.5 Anatomy of an assembly source file

```asm
// file: anatomy.S
#include <asm/unistd.h>     // .S files go through cpp: __NR_write etc.

    .equ    STDOUT, 1       // a symbolic constant

    .section .rodata        // read-only data
greeting:
    .asciz  "anatomy demo\n"
    .equ    GREETING_LEN, . - greeting - 1   // without the trailing NUL

    .data                   // initialized, writable data
counter:
    .quad   0               // a 64-bit variable

    .bss                    // zero-initialized data (takes no file space)
buffer:
    .skip   64              // 64 zero bytes

    .text                   // code
    .global _start          // exported symbol
    .type   _start, %function
_start:
    mov     x0, #STDOUT
    adrp    x1, greeting
    add     x1, x1, :lo12:greeting
    mov     x2, #GREETING_LEN
    mov     x8, #__NR_write     // from <asm/unistd.h>: 64
    svc     #0

    mov     x0, #0
    mov     x8, #__NR_exit      // 93
    svc     #0
    .size   _start, . - _start  // symbol size, used by debuggers and objdump
```

```console
$ $CC -nostdlib -static anatomy.S -o anatomy && $RUN ./anatomy
anatomy demo
```

The parts of a source file:

| Element | Example | Purpose |
|---|---|---|
| **Label** | `greeting:` | Names the current address |
| **Instruction** | `mov x0, #1` | Mnemonic plus operands, separated by commas |
| **Directive** | `.section`, `.asciz` | An instruction *to the assembler*, starting with `.` |
| **Comment** | `// ...` or `/* ... */` | `//` comments work in GNU as for AArch64 |
| **Preprocessor** | `#include`, `#define` | Only in `.S` files |

> **Comments on AArch64:** `//` starts a line comment and `/* */` a block comment. `@` is **not** a comment on AArch64 (it is on 32-bit ARM). `;` *separates statements* on one line. A `#` at the very start of a line is a comment in a `.s` file, but in `.S` files the preprocessor sees it, so avoid it.

---

## 4. Registers

### 4.1 General-purpose registers

There are 31 general-purpose registers, each 64 bits wide. Each can be used under two names:

```
 63                              32 31                               0
┌──────────────────────────────────┬──────────────────────────────────┐
│                                  x0                                 │
└──────────────────────────────────┴──────────────────────────────────┘
                                   └──────────────── w0 ──────────────┘
```

- **`x0`–`x30`**: the full 64-bit register.
- **`w0`–`w30`**: the low 32 bits of the same register.

**Rule: writing a `w` register zeroes the upper 32 bits of the `x` register.** For example, `mov w0, #-1` leaves `x0 = 0x00000000FFFFFFFF`. This makes 32-bit arithmetic cheap and is the reason `uint32_t`-to-`uint64_t` conversion is free.

### 4.2 Special registers

| Name | Description |
|---|---|
| `sp` / `wsp` | **Stack pointer.** A dedicated register (register number 31 in some encodings). Must be 16-byte aligned when used to access memory. |
| `xzr` / `wzr` | **Zero register.** Reads as 0; writes are discarded. Also register number 31 in other encodings. |
| `pc` | **Program counter.** *Not* a general register: you cannot `mov` to or from it. It is used implicitly by branches, `adr`, and literal loads. |
| `x30` / `lr` | **Link register.** Holds the return address after `bl`/`blr`. |
| `x29` / `fp` | **Frame pointer** (by convention). |
| `NZCV` | The **condition flags**: Negative, Zero, Carry, oVerflow. Readable with `mrs x0, nzcv`. |
| `FPCR` / `FPSR` | Floating-point control (rounding mode …) and status (exception flags). |
| `TPIDR_EL0` | Thread pointer (thread-local storage base), readable from user code. |

Whether register 31 means `sp` or `xzr` depends on the instruction. The assembler takes care of this. You just write `sp` or `xzr`. Some instructions accept only one of them, for example `add x0, sp, #16` is fine, but `mul x0, sp, x1` is not.

### 4.3 Register roles in the procedure call standard (summary)

| Registers | Role | Preserved across calls? |
|---|---|---|
| `x0`–`x7` | Arguments and return values | No (caller-saved) |
| `x8` | Indirect result location (big struct returns); syscall number on Linux | No |
| `x9`–`x15` | Temporaries | No |
| `x16`, `x17` | `IP0`, `IP1`: intra-procedure-call scratch (used by linker veneers and PLT) | No |
| `x18` | Platform register (reserved on Apple and Windows; a temporary on Linux) | — |
| `x19`–`x28` | Callee-saved | **Yes** |
| `x29` | Frame pointer | **Yes** |
| `x30` | Link register | (saved by any non-leaf function) |
| `sp` | Stack pointer | **Yes** |

[Chapter 12](#12-the-stack-and-the-calling-convention-aapcs64) explains this in detail.

### 4.4 SIMD and floating-point registers

There are 32 vector registers, `v0`–`v31`, each 128 bits wide. They are accessed under different names depending on the size used:

```
 127                    64 63        32 31    16 15   8 7    0
┌────────────────────────┬────────────┬────────┬──────┬──────┐
│                        v0 / q0 (128 bits)                  │
└────────────────────────┴────────────┴────────┴──────┴──────┘
                         └─────────── d0 (64-bit double) ────┘
                                      └─ s0 (32-bit float) ──┘
                                               └── h0 (16) ──┘
                                                      └ b0 (8)┘
```

| Name | Width | Typical use |
|---|---|---|
| `b0`–`b31` | 8 bits | SIMD scalar byte |
| `h0`–`h31` | 16 bits | half-precision float |
| `s0`–`s31` | 32 bits | `float` |
| `d0`–`d31` | 64 bits | `double` |
| `q0`–`q31` | 128 bits | whole register |
| `v0.16b`, `v0.4s` … | 128 or 64 bits | vector with lanes (NEON) |

Writing a scalar `s`, `d`, `h` or `b` register zeroes the rest of the 128-bit register.

### 4.5 Watching registers change

Here is a demo that shows the zero-extension rule, the zero register, and reading flags. It calls `printf` with `%016lx` to print 64-bit values in hex.

```asm
// file: regs.S
    .global main
    .text
main:
    stp     x29, x30, [sp, #-32]!
    mov     x29, sp
    str     x19, [sp, #16]          // x19 is callee-saved: we must restore it

    mov     x19, #-1                // x19 = 0xFFFFFFFFFFFFFFFF
    adrp    x0, f1
    add     x0, x0, :lo12:f1
    mov     x1, x19
    bl      printf

    mov     x19, #-1
    mov     w19, #-1                // writing w19 clears bits 63..32
    adrp    x0, f2
    add     x0, x0, :lo12:f2
    mov     x1, x19
    bl      printf

    mov     x1, #1234
    add     x1, xzr, xzr            // xzr reads as 0
    adrp    x0, f3
    add     x0, x0, :lo12:f3
    bl      printf

    mov     x2, #5
    subs    x2, x2, #5              // result 0: sets the Z flag
    mrs     x1, nzcv                // read the flags (bits 31..28 = N Z C V)
    lsr     x1, x1, #28
    adrp    x0, f4
    add     x0, x0, :lo12:f4
    bl      printf

    mov     w0, #0
    ldr     x19, [sp, #16]
    ldp     x29, x30, [sp], #32
    ret

    .section .rodata
f1: .asciz "after mov x19, #-1 : %016lx\n"
f2: .asciz "after mov w19, #-1 : %016lx\n"
f3: .asciz "xzr + xzr          : %ld\n"
f4: .asciz "NZCV after 5-5     : %04lb\n"
```

```console
$ $CC regs.S -o regs && $RUN ./regs
after mov x19, #-1 : ffffffffffffffff
after mov w19, #-1 : 00000000ffffffff
xzr + xzr          : 0
NZCV after 5-5     : 0110
```

Subtracting 5 − 5 gives zero (Z = 1) and, because ARM's carry flag means "no borrow" for subtraction, C = 1 as well. [Chapter 9](#9-flags-comparisons-and-conditional-select) explains the flags fully.

---

## 5. GNU Assembler Syntax and Directives

GCC and Clang both accept GNU assembler (GAS) syntax for AArch64. Clang's integrated assembler is compatible with almost everything in this chapter.

### 5.1 Instruction syntax

```
label:  mnemonic  destination, source1, source2   // comment
```

- The **destination comes first**: `add x0, x1, x2` means `x0 = x1 + x2`.
- **Immediates** start with `#`: `#42`, `#0x2a`, `#-1`, `#'A'`. GAS also accepts them without `#`, but writing `#` is the convention.
- **Memory operands** use square brackets: `[x1]`, `[x1, #8]`, `[x1, x2, lsl #3]`.
- Mnemonics and register names are case-insensitive: `ADD X0, X1, X2` works.
- **Symbol addresses** in immediates use relocation operators: `:lo12:sym`, `:got:sym`, and others ([Chapter 24](#24-linking-relocations-and-position-independent-code)).

### 5.2 Sections

| Directive | Section | Contents |
|---|---|---|
| `.text` | `.text` | Code (read + execute) |
| `.data` | `.data` | Initialized writable data |
| `.bss` | `.bss` | Zero-initialized writable data |
| `.section .rodata` | `.rodata` | Read-only data (strings, tables) |
| `.section .name, "flags", %type` | custom | e.g. `.section .init_array, "aw"` |

`.pushsection` / `.popsection` temporarily switch sections and then return.

### 5.3 Data directives

| Directive | Size | Example |
|---|---|---|
| `.byte` | 1 | `.byte 1, 2, 0xff, 'A'` |
| `.hword` / `.short` / `.2byte` | 2 | `.hword 1000` |
| `.word` / `.long` / `.4byte` | 4 | `.word 0xdeadbeef` |
| `.quad` / `.xword` / `.8byte` | 8 | `.quad label` (an address) |
| `.octa` | 16 | `.octa 1` |
| `.float` / `.single` | 4 | `.float 3.14` |
| `.double` | 8 | `.double 2.718281828` |
| `.ascii` | n | `.ascii "no terminator"` |
| `.asciz` / `.string` | n+1 | `.asciz "with NUL"` |
| `.skip n[, fill]` / `.space` | n | `.skip 1024` |
| `.fill count, size, value` | count×size | `.fill 10, 4, 0xffffffff` |
| `.zero n` | n | `.zero 16` |

> **Careful:** on AArch64, `.word` is **4 bytes**, unlike x86 GAS where `.word` is 2 bytes. Prefer the unambiguous `.2byte`/`.4byte`/`.8byte` when in doubt.

### 5.4 Alignment

| Directive | Meaning |
|---|---|
| `.align n` | On AArch64, align to **2ⁿ** bytes (`.align 3` = 8 bytes) |
| `.balign n` | Align to **n** bytes (`.balign 8`) — unambiguous, recommended |
| `.p2align n` | Align to 2ⁿ bytes on every target |

Instructions must be 4-byte aligned. After placing odd-sized data in `.text`, use `.balign 4` before the next code label.

### 5.5 Symbols

| Directive | Meaning |
|---|---|
| `.global sym` / `.globl` | Export `sym` so other object files can see it |
| `.local sym` | Keep `sym` local |
| `.weak sym` | Weak symbol (may be overridden; may be undefined) |
| `.hidden sym` | Visible across object files, but not exported from a shared library |
| `.type sym, %function` / `%object` | Symbol type for the ELF symbol table |
| `.size sym, expr` | Symbol size (usually `. - sym`) |
| `.equ name, value` / `.set` / `name = value` | Define a constant; can be redefined with `.set` |
| `.equiv name, value` | Like `.equ`, but an error if already defined |
| `.comm sym, size, align` | Common (uninitialized) symbol |

Labels starting with **`.L`** are assembler-local and never appear in the symbol table. Compilers use them for branch targets (`.L3`).

### 5.6 Numeric local labels

A label that is just a number can be defined many times. `1f` refers to the next `1:` *forward*, and `1b` to the previous `1:` *backward*:

```asm
    mov     x0, #10
1:  subs    x0, x0, #1      // label 1
    b.ne    1b              // jump back to the 1: above
    cbz     x1, 2f          // jump forward to the 2: below
    nop
2:  ret
```

This avoids inventing unique names for every small loop, which matters a lot inside macros.

### 5.7 Expressions

The assembler evaluates constant expressions at assembly time:

```asm
    .equ    WIDTH, 640
    .equ    HEIGHT, 480
    .equ    PIXELS, WIDTH * HEIGHT           // 307200
    mov     x0, #(1 << 12) | 0x5             // 4101
    mov     x1, #(PIXELS >> 8)               // 1200
```

Operators: `+ - * / % << >> & | ^ ~ !` as well as comparisons `== != < > <= >=`, which give -1 (true) or 0 (false).

### 5.8 Macros

`.macro` defines reusable code. Inside, arguments are written as `\name`:

```asm
// file: macros.S
    .macro  syscall nr
    mov     x8, #\nr
    svc     #0
    .endm

    .macro  write_str fd, label, len
    mov     x0, #\fd
    adr     x1, \label
    mov     x2, #\len
    syscall 64
    .endm

    .macro  exit code=0            // argument with a default value
    mov     x0, #\code
    syscall 93
    .endm

    .global _start
_start:
    write_str 1, m1, m1_len
    write_str 1, m2, m2_len
    exit    3

m1: .ascii "macros make "
    .equ m1_len, . - m1
m2: .ascii "assembly shorter\n"
    .equ m2_len, . - m2
```

```console
$ $CC -nostdlib -static macros.S -o macros && $RUN ./macros; echo "status=$?"
macros make assembly shorter
status=3
```

Other macro features:

```asm
    .macro  push2 a, b
    stp     \a, \b, [sp, #-16]!
    .endm

    .altmacro                  // enables %(expr): evaluate, then paste
    .macro  zero_regs from=19, to=28   // recursion and conditionals
    mov     x\from, #0
    .if     \to-\from
    zero_regs %(\from+1), \to
    .endif
    .endm
    zero_regs 19, 22           // mov x19,#0 ... mov x22,#0
    .noaltmacro

    .rept   4                // repeat a block
    nop
    .endr

    .irp    reg, x19, x20, x21   // iterate over a list
    mov     \reg, #0
    .endr
```

- `\@` expands to a counter that is unique per macro call, which is useful for unique labels.
- `.exitm` leaves a macro early.
- `.purgem name` deletes a macro.

### 5.9 Conditional assembly

```asm
    .ifdef  DEBUG
    bl      log_state
    .endif

    .if     BUFSIZE > 4096
    .error  "buffer too large"
    .endif
```

In `.S` files you can also use the C preprocessor (`#ifdef`, `#if`, `#define`). Pass `-DDEBUG` on the command line to define it.

### 5.10 Including files and binary data

```asm
    .include "common.inc"        // assembler-level include
#include "defs.h"                // preprocessor include (only in .S files)
image:
    .incbin "logo.bin"           // embed a file's raw bytes
image_end:
```

### 5.11 Directives for architecture features

```asm
    .arch   armv8.2-a+sve        // allow SVE instructions in this file
    .arch_extension lse          // add one extension (LSE atomics)
    .cpu    cortex-a76           // select a specific CPU
```

These are equivalent to `-march=...` on the command line, but stay in the source file.

### 5.12 CFI directives (stack unwinding)

Compiler output is full of `.cfi_*` directives. They describe how to unwind the stack for debuggers, profilers, and C++ exceptions:

```asm
func:
    .cfi_startproc
    stp     x29, x30, [sp, #-16]!
    .cfi_def_cfa_offset 16          // CFA (caller's sp) = sp + 16
    .cfi_offset 29, -16             // x29 saved at CFA-16
    .cfi_offset 30, -8              // x30 saved at CFA-8
    mov     x29, sp
    // ...
    ldp     x29, x30, [sp], #16
    .cfi_restore 30
    .cfi_restore 29
    .cfi_def_cfa_offset 0
    ret
    .cfi_endproc
```

Hand-written code does not strictly need them. Add them if you want correct backtraces in `gdb` or `perf` through your functions.

---

# Part II — The Core Instruction Set

## 6. Moving Data and Immediates

### 6.1 Register to register

```asm
    mov     x0, x1          // x0 = x1          (alias of orr x0, xzr, x1)
    mov     w0, w1          // w0 = w1, upper 32 bits of x0 cleared
    mov     x0, sp          // x0 = sp          (alias of add x0, sp, #0)
    mov     sp, x0          // sp = x0
    mvn     x0, x1          // x0 = ~x1         (bitwise NOT)
    neg     x0, x1          // x0 = -x1         (alias of sub x0, xzr, x1)
```

### 6.2 Why you cannot load any 64-bit constant in one instruction

An instruction is 32 bits wide, so a 64-bit constant cannot fit inside one. A64 offers several encodings, and the assembler picks one for `mov xN, #imm` automatically:

| Instruction | Can encode | Example |
|---|---|---|
| `movz` (move wide with zero) | one 16-bit chunk at bit 0, 16, 32 or 48; all other bits zero | `movz x0, #0xbeef, lsl #16` → `0xbeef0000` |
| `movn` (move wide with NOT) | NOT of a `movz` value | `movn x0, #0` → `-1` |
| `movk` (move wide, keep) | replace one 16-bit chunk, keep the rest | `movk x0, #0x1234, lsl #32` |
| `orr` with *bitmask immediate* | repeating bit patterns (see 6.4) | `mov x0, #0x00ff00ff00ff00ff` |

When no single instruction can produce the value, the assembler rejects `mov`:

```asm
// file: movbad.S
    mov     x0, #0x12345678         // two 16-bit chunks: not encodable
```

```console
$ $CC -c movbad.S -o movbad.o
<any>Assembler messages:
<any>movbad.S:2: Error: immediate cannot be moved by a single instruction
```

### 6.3 Building constants with `movz` + `movk`

Any 64-bit value can be built from at most four 16-bit pieces:

```asm
    movz    x0, #0xdef0                 // x0 = 0x000000000000def0
    movk    x0, #0x9abc, lsl #16        // x0 = 0x000000009abcdef0
    movk    x0, #0x5678, lsl #32        // x0 = 0x000056789abcdef0
    movk    x0, #0x1234, lsl #48        // x0 = 0x123456789abcdef0
```

The other option is the **`ldr =` pseudo-instruction**. The assembler puts the constant in a nearby *literal pool* and loads it with a PC-relative `ldr`. If the value fits in a single `mov`, it uses `mov` instead.

```asm
    ldr     x0, =0x123456789abcdef0     // load from literal pool
    ldr     x1, =some_symbol            // also works for addresses (absolute!)
    .ltorg                              // "dump the literal pool here"
```

The literal pool is placed at the end of the section, or wherever you write `.ltorg`. It must be within ±1 MiB of the `ldr`. Code that loads *addresses* this way stores absolute addresses, which need dynamic relocations in PIE executables. Prefer `adrp`/`add` for addresses.

### 6.4 Bitmask immediates

Logical instructions (`and`, `orr`, `eor`, `tst`, and `mov` through `orr`) accept a special kind of immediate. It is a run of 1-bits, rotated, and repeated across the register in elements of 2, 4, 8, 16, 32 or 64 bits.

| Value | Valid? | Why |
|---|---|---|
| `0xff` | ✅ | a run of 8 ones |
| `0xff00` | ✅ | a run of 8 ones, rotated |
| `0x5555555555555555` | ✅ | `01` repeated (element size 2) |
| `0x00ff00ff00ff00ff` | ✅ | `0x00ff` repeated in 16-bit elements |
| `0xfffffffffffffff0` | ✅ | 60 ones, rotated |
| `0` or `-1` (all ones) | ❌ | not encodable as bitmask (use `xzr`, `movn`) |
| `0x1234` | ❌ | not a single run of ones |
| `0x00ff00ff` in a `w` register | ✅ | `0x00ff` repeated in 16-bit elements |
| `0xff00ff0f` in a `w` register | ❌ | the 16-bit halves differ, so it is not a repeating pattern |

You rarely need to work these out by hand. Write the value and the assembler tells you if it cannot be encoded.

### 6.5 Getting addresses: `adr`, `adrp`, and `:lo12:`

| Instruction | Range | Result |
|---|---|---|
| `adr x0, label` | ±1 MiB | exact address of `label` |
| `adrp x0, label` | ±4 GiB | address of the **4 KiB page** containing `label` (low 12 bits zero) |
| `add x0, x0, :lo12:label` | — | add the low 12 bits of `label`'s address |
| `ldr x0, [x0, :lo12:label]` | — | load directly from `label` after `adrp` |

The `adrp` + `add`/`ldr` pair is what compilers use for every global variable access in normal code.

### 6.6 Demo: all the ways to load values

```asm
// file: movimm.S
// Different ways to put constants and addresses into registers.

    .macro  print fmt, reg          // print one 64-bit value with printf
    adrp    x0, \fmt
    add     x0, x0, :lo12:\fmt
    mov     x1, \reg
    bl      printf
    .endm

    .global main
    .text
main:
    stp     x29, x30, [sp, #-32]!
    mov     x29, sp
    str     x19, [sp, #16]

    mov     x19, #0xbeef0000                // assembler picks movz ..., lsl #16
    print   fmt_hex, x19

    mov     x19, #-2                        // assembler picks movn x19, #1
    print   fmt_hex, x19

    mov     x19, #0x00ff00ff00ff00ff        // bitmask immediate: orr
    print   fmt_hex, x19

    movz    x19, #0xdef0                    // four-part constant
    movk    x19, #0x9abc, lsl #16
    movk    x19, #0x5678, lsl #32
    movk    x19, #0x1234, lsl #48
    print   fmt_hex, x19

    ldr     x19, =0xcafebabedeadbeef        // literal pool
    print   fmt_hex, x19

    adrp    x19, value                      // adrp + ldr :lo12:
    ldr     x19, [x19, :lo12:value]
    print   fmt_dec, x19

    adr     x19, here                       // adr: address of a nearby label
here:
    adr     x1, here
    sub     x19, x19, x1                    // same address: difference 0
    print   fmt_dec, x19

    mov     w0, #0
    ldr     x19, [sp, #16]
    ldp     x29, x30, [sp], #32
    ret
    .ltorg                                  // literal pool goes here

    .data
value:  .quad   123456789

    .section .rodata
fmt_hex: .asciz "0x%016lx\n"
fmt_dec: .asciz "%ld\n"
```

```console
$ $CC movimm.S -o movimm && $RUN ./movimm
0x00000000beef0000
0xfffffffffffffffe
0x00ff00ff00ff00ff
0x123456789abcdef0
0xcafebabedeadbeef
123456789
0
```

Let's check which instructions the assembler chose for each `mov`:

```console
$ $CC -c movimm.S -o movimm.o && $OBJDUMP -d --no-show-raw-insn movimm.o | grep -E '(mov|movk|ldr)\s+x19'
   c:	mov	x19, #0xbeef0000            	// #3203334144
  20:	mov	x19, #0xfffffffffffffffe    	// #-2
  34:	mov	x19, #0xff00ff00ff00ff      	// #71777214294589695
  48:	mov	x19, #0xdef0                	// #57072
  4c:	movk	x19, #0x9abc, lsl #16
  50:	movk	x19, #0x5678, lsl #32
  54:	movk	x19, #0x1234, lsl #48
  68:	ldr	x19, c0 <here+0x28>
  80:	ldr	x19, [x19]
  b4:	ldr	x19, [sp, #16]
```

objdump shows the `mov` alias even when the real instruction is `movz`, `movn` or `orr`. Use `-M no-aliases` to see the underlying instructions. `ldr x19, c0 <here+0x28>` is the `ldr =` literal load: the constant sits in the pool at offset `0xc0`, placed where we wrote `.ltorg`. (The `ldr x19, [x19]` has offset 0 because the object file is not linked yet. The linker fills in `:lo12:value` later.)

### 6.7 Conditional and special moves

These are covered in their own chapters, but here is a preview:

```asm
    csel    x0, x1, x2, eq      // x0 = (Z set) ? x1 : x2       (Chapter 9)
    mrs     x0, tpidr_el0       // read a system register         (Chapter 29)
    fmov    d0, x1              // copy bits from GPR to FP register (Chapter 17)
    umov    w0, v1.s[2]         // vector lane to GPR             (Chapter 18)
```

---

## 7. Integer Arithmetic

### 7.1 Addition and subtraction

```asm
    add     x0, x1, x2          // x0 = x1 + x2
    add     x0, x1, #4095       // immediate: 12 bits unsigned (0..4095)
    add     x0, x1, #1, lsl #12 // immediate shifted left by 12: x1 + 4096
    sub     x0, x1, x2          // x0 = x1 - x2
    sub     x0, x1, #16
    adds    x0, x1, x2          // add and set flags NZCV
    subs    x0, x1, x2          // subtract and set flags
    adc     x0, x1, x2          // x0 = x1 + x2 + C (add with carry)
    sbc     x0, x1, x2          // x0 = x1 - x2 - !C
    neg     x0, x1              // x0 = -x1
    negs    x0, x1              // negate and set flags
    ngc     x0, x1              // x0 = -x1 - !C
```

An immediate is 0–4095, optionally shifted left by 12 bits. For a negative immediate the assembler swaps the instruction: `add x0, x1, #-8` becomes `sub x0, x1, #8`. Larger constants must go into a register first.

### 7.2 Shifted and extended register operands

The second register of many arithmetic instructions can be **shifted** or **extended** for free:

```asm
    add     x0, x1, x2, lsl #3      // x0 = x1 + (x2 << 3)  — index scaled by 8
    sub     x0, x1, x2, asr #1      // x0 = x1 - (x2 >> 1), arithmetic
    add     x0, x1, w2, sxtw        // x0 = x1 + (int64_t)(int32_t)w2
    add     x0, x1, w2, uxtw #2     // x0 = x1 + ((uint64_t)w2 << 2)
    add     x0, x1, w2, uxtb        // x0 = x1 + (uint8_t)w2
    add     x0, sp, x1              // sp allowed as first operand
```

| Modifier | Meaning |
|---|---|
| `lsl #n`, `lsr #n`, `asr #n` | shift the register (0–63) |
| `uxtb`, `uxth`, `uxtw`, `uxtx` | zero-extend from 8/16/32/64 bits, then optional `lsl #0..4` |
| `sxtb`, `sxth`, `sxtw`, `sxtx` | sign-extend from 8/16/32/64 bits, then optional `lsl #0..4` |

These are very useful for array indexing: `add x0, base, w_index, sxtw #2` computes `&array[i]` for an `int32_t` array with a signed 32-bit index.

### 7.3 Multiplication

```asm
    mul     x0, x1, x2          // x0 = low 64 bits of x1*x2   (madd with xzr)
    madd    x0, x1, x2, x3      // x0 = x3 + x1*x2
    msub    x0, x1, x2, x3      // x0 = x3 - x1*x2
    mneg    x0, x1, x2          // x0 = -(x1*x2)
    smulh   x0, x1, x2          // x0 = high 64 bits of signed 128-bit product
    umulh   x0, x1, x2          // x0 = high 64 bits of unsigned product
    smull   x0, w1, w2          // x0 = (int64)w1 * (int64)w2   (32×32→64)
    umull   x0, w1, w2          // unsigned 32×32→64
    smaddl  x0, w1, w2, x3      // x0 = x3 + (int64)w1*(int64)w2
    umsubl  x0, w1, w2, x3      // x0 = x3 - (uint64)w1*(uint64)w2
```

Multiplication never sets flags, and there is no multiply-by-immediate. Put the constant in a register, or use shifts and adds: `add x0, x1, x1, lsl #2` is `x1 * 5`.

### 7.4 Division and remainder

```asm
    udiv    x0, x1, x2          // x0 = x1 / x2 (unsigned, truncating)
    sdiv    x0, x1, x2          // x0 = x1 / x2 (signed, rounds toward zero)
```

Points to remember:

- **There is no remainder instruction.** Compute it with `msub`: `r = a - (a / b) * b`.
- **Division by zero does not trap.** It returns 0. If you need C's undefined-behavior check or a Java-style exception, test the divisor yourself.
- `INT64_MIN / -1` overflows and returns `INT64_MIN`. It does not trap either.
- Division is slow (roughly 7–20+ cycles). Compilers replace division by a constant with a multiply by a "magic number" ([Chapter 23](#23-reading-compiler-output)).

```asm
    sdiv    x2, x0, x1          // q = a / b
    msub    x3, x2, x1, x0      // r = a - q*b
```

### 7.5 Demo: integer arithmetic

```asm
// file: arith.S
    .macro  print fmt, a, b=xzr, c=xzr
    adrp    x0, \fmt
    add     x0, x0, :lo12:\fmt
    mov     x1, \a
    mov     x2, \b
    mov     x3, \c
    bl      printf
    .endm

    .global main
    .text
main:
    stp     x29, x30, [sp, #-48]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]
    stp     x21, x22, [sp, #32]

    // add / sub with immediates and shifted registers
    mov     x19, #100
    mov     x20, #7
    add     x21, x19, x20, lsl #2       // 100 + 7*4 = 128
    sub     x22, x19, #250              // 100 - 250 = -150
    print   f_addsub, x21, x22

    // multiplication
    mul     x21, x19, x20               // 700
    mov     x22, #5
    madd    x22, x19, x20, x22          // 5 + 100*7 = 705
    print   f_mul, x21, x22

    // the high half of a 64x64 product
    mov     x19, #-1                    // 0xffffffffffffffff (2^64 - 1)
    mov     x20, #16
    umulh   x21, x19, x20               // (2^64-1)*16 >> 64 = 15
    smulh   x22, x19, x20               // (-1)*16 >> 64 = -1 (sign bits)
    print   f_mulh, x21, x22

    // signed division and remainder: -17 / 5 and -17 % 5
    mov     x19, #-17
    mov     x20, #5
    sdiv    x21, x19, x20               // -3 (rounds toward zero)
    msub    x22, x21, x20, x19          // -17 - (-3*5) = -2
    print   f_div, x19, x21, x22

    // division by zero returns 0, no trap
    udiv    x21, x19, xzr
    print   f_div0, x21

    // 128-bit addition: (2^64 - 1) + 1, with the carry flag
    mov     x19, #-1                    // low half a
    mov     x20, #0                     // high half a
    adds    x21, x19, #1                // low  = 0, carry out = 1
    adc     x22, x20, xzr               // high = 0 + 0 + carry = 1
    print   f_128, x22, x21

    // free sign extension with an extended-register operand
    mov     x19, #1000
    mov     w20, #-3                    // x20 = 0x00000000fffffffd
    add     x21, x19, w20, sxtw         // 1000 + (-3) = 997
    add     x22, x19, w20, uxtw         // 1000 + 4294967293
    print   f_ext, x21, x22

    mov     w0, #0
    ldp     x21, x22, [sp, #32]
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #48
    ret

    .section .rodata
f_addsub: .asciz "add/sub : %ld %ld\n"
f_mul:    .asciz "mul/madd: %ld %ld\n"
f_mulh:   .asciz "umulh/smulh: %ld %ld\n"
f_div:    .asciz "%ld / 5 = %ld remainder %ld\n"
f_div0:   .asciz "x / 0 = %ld\n"
f_128:    .asciz "128-bit sum: high=%ld low=%ld\n"
f_ext:    .asciz "sxtw: %ld  uxtw: %ld\n"
```

```console
$ $CC arith.S -o arith && $RUN ./arith
add/sub : 128 -150
mul/madd: 700 705
umulh/smulh: 15 -1
-17 / 5 = -3 remainder -2
x / 0 = 0
128-bit sum: high=1 low=0
sxtw: 997  uxtw: 4294968293
```

---

## 8. Logic, Shifts, and Bit Manipulation

### 8.1 Bitwise logic

```asm
    and     x0, x1, x2          // x0 = x1 & x2
    orr     x0, x1, x2          // x0 = x1 | x2
    eor     x0, x1, x2          // x0 = x1 ^ x2  (exclusive or)
    bic     x0, x1, x2          // x0 = x1 & ~x2 (bit clear)
    orn     x0, x1, x2          // x0 = x1 | ~x2
    eon     x0, x1, x2          // x0 = x1 ^ ~x2
    mvn     x0, x1              // x0 = ~x1      (orn x0, xzr, x1)
    ands    x0, x1, x2          // and, set N and Z (C=V=0)
    tst     x1, #0xf            // ands xzr, x1, #0xf — just set flags
    and     x0, x1, x2, ror #8  // second operand can be shifted or rotated
```

Immediates for `and`/`orr`/`eor`/`ands`/`tst` must be bitmask immediates ([6.4](#64-bitmask-immediates)). `bic`, `orn` and `eon` have no immediate form. Write `and x0, x0, #~0xf` instead of `bic x0, x0, #0xf`.

### 8.2 Shifts and rotates

```asm
    lsl     x0, x1, #4          // logical shift left
    lsr     x0, x1, #4          // logical shift right (zeros in)
    asr     x0, x1, #4          // arithmetic shift right (copies sign bit)
    ror     x0, x1, #4          // rotate right
    lsl     x0, x1, x2          // shift by register: amount is x2 mod 64
    lsr     w0, w1, w2          //   for w registers: amount mod 32
```

There is no rotate-left instruction. Rotating left by `n` is `ror` by `64 - n`. A shift amount in a register is taken **modulo the register width**, so `lsl x0, x1, x2` with `x2 = 65` shifts by 1. (In C that would be undefined behavior.)

### 8.3 Bit-field instructions

These are among A64's most useful instructions. They extract or insert any group of bits in one instruction:

| Instruction | Meaning |
|---|---|
| `ubfx xd, xn, #lsb, #width` | extract `width` bits from bit `lsb`, zero-extend |
| `sbfx xd, xn, #lsb, #width` | extract and sign-extend |
| `bfi xd, xn, #lsb, #width` | insert the low `width` bits of `xn` into `xd` at `lsb`; other bits of `xd` unchanged |
| `bfxil xd, xn, #lsb, #width` | extract `width` bits at `lsb` of `xn` and insert at bit 0 of `xd` |
| `ubfiz xd, xn, #lsb, #width` | take low `width` bits, put at `lsb`, zero everything else |
| `sbfiz xd, xn, #lsb, #width` | like `ubfiz`, but sign-extend above |
| `bfc xd, #lsb, #width` | clear a bit-field (ARMv8.2) |
| `extr xd, xn, xm, #lsb` | extract 64 bits from the 128-bit concatenation `xn:xm`, starting at `lsb` |

All shifts by an immediate are actually aliases of these (`lsr` is `ubfm`, `asr` is `sbfm`, `ror` is `extr`).

Sign and zero extension are aliases too:

```asm
    sxtb    x0, w1          // x0 = (int64_t)(int8_t)w1
    sxth    x0, w1          // from 16 bits
    sxtw    x0, w1          // from 32 bits
    uxtb    w0, w1          // w0 = (uint8_t)w1
    uxth    w0, w1          // w0 = (uint16_t)w1
    mov     w0, w1          // zero-extend 32 → 64 (writing w clears the top)
```

### 8.4 Counting and reversing bits

```asm
    clz     x0, x1          // count leading zero bits (64 if x1 == 0)
    cls     x0, x1          // count leading sign bits (excluding the sign bit)
    rbit    x0, x1          // reverse the order of all 64 bits
    rev     x0, x1          // reverse byte order (endian swap)
    rev16   x0, x1          // reverse bytes inside each 16-bit halfword
    rev32   x0, x1          // reverse bytes inside each 32-bit word
```

- **Count trailing zeros:** `rbit` then `clz`. With FEAT_CSSC (ARMv8.9/9.4) there is a direct `ctz`.
- **Population count** (number of 1 bits): on base ARMv8 it goes through NEON. Move the value to a vector register, use `cnt` to count per byte, then `addv` to sum the bytes. FEAT_CSSC adds a scalar `cnt`.

### 8.5 Demo: bit manipulation

```asm
// file: bits.S
    .macro  print fmt, a, b=xzr
    adrp    x0, \fmt
    add     x0, x0, :lo12:\fmt
    mov     x1, \a
    mov     x2, \b
    bl      printf
    .endm

    .global main
    .text
main:
    stp     x29, x30, [sp, #-32]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]

    ldr     x19, =0x12345678abcdef00

    and     x20, x19, #0xffff           // low 16 bits
    print   f_hex, x20
    bic     x20, x19, x19, lsr #32      // weird but legal: shifted operand
    eor     x20, x19, x19               // x ^ x == 0
    print   f_hex, x20

    ubfx    x20, x19, #32, #16          // bits 47..32  -> 0x5678
    print   f_hex, x20

    mov     x20, #0
    mov     x1, #0xab
    bfi     x20, x1, #8, #8             // insert 0xab at bits 15..8
    print   f_hex, x20

    mov     x1, #0xf0
    sbfx    x20, x1, #4, #4             // bits 7..4 = 0b1111, sign-extend -> -1
    print   f_dec, x20

    rev     x20, x19                    // byte swap
    print   f_hex, x20

    mov     x1, #1
    lsl     x1, x1, #40                 // 1 << 40
    clz     x20, x1                     // 23 leading zeros
    rbit    x2, x1
    clz     x2, x2                      // trailing zeros = 40
    print   f_clz, x20, x2

    // popcount through NEON: count the 1 bits of x19
    fmov    d0, x19                     // move 64 bits into the vector unit
    cnt     v0.8b, v0.8b                // count bits in each byte
    addv    b0, v0.8b                   // add the 8 byte counts
    fmov    w20, s0
    print   f_pop, x20

    // rotate left by 8 = rotate right by 56
    ror     x20, x19, #56
    print   f_hex, x20

    mov     w0, #0
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #32
    ret

    .section .rodata
f_hex: .asciz "0x%016lx\n"
f_dec: .asciz "%ld\n"
f_clz: .asciz "clz=%ld ctz=%ld\n"
f_pop: .asciz "popcount=%ld\n"
```

```console
$ $CC bits.S -o bits && $RUN ./bits
0x000000000000ef00
0x0000000000000000
0x0000000000005678
0x000000000000ab00
-1
0x00efcdab78563412
clz=23 ctz=40
popcount=30
0x345678abcdef0012
```

---

## 9. Flags, Comparisons, and Conditional Select

### 9.1 The NZCV flags

| Flag | Name | Set when (after `adds`/`subs`/`cmp`) |
|---|---|---|
| **N** | Negative | bit 63 (or 31) of the result is 1 |
| **Z** | Zero | the result is 0 |
| **C** | Carry | **add:** unsigned overflow happened. **sub/cmp:** *no* borrow, i.e. `a >= b` unsigned |
| **V** | oVerflow | signed overflow happened |

> **Watch out (if you know x86):** after a subtraction, ARM sets **C = 1 when there was *no* borrow**. On x86 it is the opposite. That is why "unsigned lower" is `LO` = "C clear".

Only these instructions change the flags: the `s`-suffixed arithmetic and logic instructions (`adds`, `subs`, `ands`, `bics`, `adcs`, `sbcs`, `negs`, `ngcs`), comparisons (`cmp`, `cmn`, `tst`, `ccmp`, `ccmn`), floating-point compares (`fcmp`, `fccmp`), and `msr nzcv, xN`. Plain `add`, `mul`, loads and stores never change them. This lets you place unrelated instructions between a compare and the branch that uses it.

### 9.2 Comparison instructions

```asm
    cmp     x0, x1          // subs xzr, x0, x1  — flags from x0 - x1
    cmp     x0, #42         // immediate: 0..4095 (optionally lsl #12)
    cmn     x0, #5          // adds xzr, x0, #5 — compare with -5
    tst     x0, #1          // ands xzr, x0, #1 — test bits
    cmp     x0, w1, sxtw    // extended register operand works too
```

### 9.3 Condition codes

| Code | Meaning | Flags tested | After `cmp a, b` |
|---|---|---|---|
| `eq` | equal | Z = 1 | a == b |
| `ne` | not equal | Z = 0 | a != b |
| `hs` / `cs` | unsigned higher or same / carry set | C = 1 | a >= b (unsigned) |
| `lo` / `cc` | unsigned lower / carry clear | C = 0 | a < b (unsigned) |
| `hi` | unsigned higher | C = 1 and Z = 0 | a > b (unsigned) |
| `ls` | unsigned lower or same | C = 0 or Z = 1 | a <= b (unsigned) |
| `ge` | signed greater or equal | N = V | a >= b (signed) |
| `lt` | signed less than | N ≠ V | a < b (signed) |
| `gt` | signed greater than | Z = 0 and N = V | a > b (signed) |
| `le` | signed less or equal | Z = 1 or N ≠ V | a <= b (signed) |
| `mi` | minus / negative | N = 1 | result < 0 |
| `pl` | plus / positive or zero | N = 0 | result >= 0 |
| `vs` | overflow | V = 1 | signed overflow |
| `vc` | no overflow | V = 0 | no signed overflow |
| `al` | always | — | — |

Memory aid: **signed** comparisons use **g**reater/**l**ess (`gt`, `ge`, `lt`, `le`), and **unsigned** ones use **h**igher/**l**ower (`hi`, `hs`, `lo`, `ls`).

### 9.4 Conditional select: branch-free code

A64 has no conditional execution of arbitrary instructions. Instead it has a family of *conditional select* instructions that choose between two registers without branching:

| Instruction | Result |
|---|---|
| `csel  xd, xn, xm, cond` | `xd = cond ? xn : xm` |
| `csinc xd, xn, xm, cond` | `xd = cond ? xn : xm + 1` |
| `csinv xd, xn, xm, cond` | `xd = cond ? xn : ~xm` |
| `csneg xd, xn, xm, cond` | `xd = cond ? xn : -xm` |

And their aliases:

| Alias | Equivalent | Result |
|---|---|---|
| `cset  xd, cond` | `csinc xd, xzr, xzr, !cond` | `xd = cond ? 1 : 0` |
| `csetm xd, cond` | `csinv xd, xzr, xzr, !cond` | `xd = cond ? -1 : 0` |
| `cinc  xd, xn, cond` | `csinc xd, xn, xn, !cond` | `xd = cond ? xn + 1 : xn` |
| `cinv  xd, xn, cond` | `csinv xd, xn, xn, !cond` | `xd = cond ? ~xn : xn` |
| `cneg  xd, xn, cond` | `csneg xd, xn, xn, !cond` | `xd = cond ? -xn : xn` |

Classic patterns:

```asm
    // max(a, b) signed
    cmp     x0, x1
    csel    x0, x0, x1, gt

    // abs(a)
    cmp     x0, #0
    cneg    x0, x0, lt

    // bool is_zero = (a == 0)
    cmp     x0, #0
    cset    w0, eq

    // count += (a < b) unsigned
    cmp     x0, x1
    cinc    x2, x2, lo

    // clamp to [0, 255]
    cmp     w0, #255
    mov     w1, #255
    csel    w0, w0, w1, lt      // min(x, 255)
    cmp     w0, #0
    csel    w0, w0, wzr, gt     // max(x, 0)
```

### 9.5 Conditional compare: `ccmp` and `ccmn`

`ccmp` makes compound conditions (`&&`, `||`) possible without branches:

```
ccmp  xn, xm_or_imm5, #nzcv, cond
   if cond is true:  flags = compare(xn, xm)
   else:             flags = #nzcv   (an immediate 0..15)
```

Example: `if (x >= 10 && x <= 20)`:

```asm
    cmp     x0, #10
    ccmp    x0, #20, #0b0010, ge    // if x>=10: compare with 20
                                    // else: flags = C only → "le" false
    b.le    in_range                // taken only if x>=10 && x<=20
```

The `#nzcv` value is chosen so that the final condition is **false** when the first test fails. `0b0010` means N=0 Z=0 C=1 V=0, and `le` (Z=1 or N≠V) is false with those flags.

### 9.6 Demo: conditional select and conditional compare

```asm
// file: cond.S
    .text
    .global max_s, min_u, abs_s, sign, in_range, is_digit

// int64_t max_s(int64_t a, int64_t b)
max_s:
    cmp     x0, x1
    csel    x0, x0, x1, gt
    ret

// uint64_t min_u(uint64_t a, uint64_t b)
min_u:
    cmp     x0, x1
    csel    x0, x0, x1, lo
    ret

// int64_t abs_s(int64_t a)
abs_s:
    cmp     x0, #0
    cneg    x0, x0, lt
    ret

// int sign(int64_t a): -1, 0, or 1
sign:
    cmp     x0, #0
    cset    w0, gt              // w0 = (a > 0)
    csinv   w0, w0, wzr, ge     // if !(a >= 0): w0 = ~0 = -1
    ret

// int in_range(int64_t x, int64_t lo, int64_t hi): lo <= x && x <= hi
in_range:
    cmp     x0, x1
    ccmp    x0, x2, #0b0000, ge // if x>=lo: flags from x-hi; else flags for "gt"
    cset    w0, le              //  N=Z=V=0 means "le" false
    ret

// int is_digit(int c): '0' <= c <= '9', with a single unsigned compare
is_digit:
    sub     w0, w0, #'0'
    cmp     w0, #9
    cset    w0, ls              // unsigned (c - '0') <= 9
    ret
```

A small C driver calls the functions. This is the usual way to test assembly routines:

```c
// file: cond_main.c
#include <stdio.h>
#include <stdint.h>

int64_t max_s(int64_t, int64_t);
uint64_t min_u(uint64_t, uint64_t);
int64_t abs_s(int64_t);
int sign(int64_t);
int in_range(int64_t, int64_t, int64_t);
int is_digit(int);

int main(void) {
    printf("max_s(-5, 3)     = %ld\n", max_s(-5, 3));
    printf("min_u(-5, 3)     = %lu\n", min_u(-5, 3));   /* -5 is huge unsigned */
    printf("abs_s(-42)       = %ld\n", abs_s(-42));
    printf("sign: %d %d %d\n", sign(-9), sign(0), sign(9));
    for (int x = 8; x <= 22; x += 2)
        printf("in_range(%d, 10, 20) = %d\n", x, in_range(x, 10, 20));
    printf("is_digit: '7'=%d 'a'=%d '/'=%d\n", is_digit('7'), is_digit('a'), is_digit('/'));
    return 0;
}
```

```console
$ $CC cond_main.c cond.S -o cond && $RUN ./cond
max_s(-5, 3)     = 3
min_u(-5, 3)     = 3
abs_s(-42)       = 42
sign: -1 0 1
in_range(8, 10, 20) = 0
in_range(10, 10, 20) = 1
in_range(12, 10, 20) = 1
in_range(14, 10, 20) = 1
in_range(16, 10, 20) = 1
in_range(18, 10, 20) = 1
in_range(20, 10, 20) = 1
in_range(22, 10, 20) = 0
is_digit: '7'=1 'a'=0 '/'=0
```

The `is_digit` trick is worth remembering. Subtracting the lower bound and doing an **unsigned** compare checks both bounds at once, because values below the lower bound wrap around to huge unsigned numbers.

---

## 10. Branches and Control Flow

### 10.1 Branch instructions

| Instruction | Meaning | Range |
|---|---|---|
| `b label` | unconditional branch | ±128 MiB |
| `b.cond label` | branch if condition (e.g. `b.eq`, `b.lt`) | ±1 MiB |
| `bl label` | branch with link: `x30 = return address`, then jump | ±128 MiB |
| `br xN` | branch to address in register | any |
| `blr xN` | call address in register (`x30` = return address) | any |
| `ret` / `ret xN` | return: branch to `x30` (or `xN`) | any |
| `cbz xN, label` | branch if `xN == 0` | ±1 MiB |
| `cbnz xN, label` | branch if `xN != 0` | ±1 MiB |
| `tbz xN, #bit, label` | branch if bit `#bit` of `xN` is 0 | ±32 KiB |
| `tbnz xN, #bit, label` | branch if bit `#bit` of `xN` is 1 | ±32 KiB |

`cbz`/`cbnz`/`tbz`/`tbnz` do not use or change the flags. `b.cond` is also written `bcond` in some old code (`beq`). GNU as accepts both, but `b.eq` is the official form.

`ret` and `br x30` do the same thing, but `ret` tells the CPU's return-address predictor that this is a function return. Always use `ret` for returns and `blr` for calls.

### 10.2 if / else

```c
if (a < b) x = 1; else x = 2;
```

```asm
    cmp     x0, x1
    b.ge    1f              // inverted condition jumps to else
    mov     x2, #1          // then-part
    b       2f
1:  mov     x2, #2          // else-part
2:
```

The branchless version is often better for simple cases:

```asm
    cmp     x0, x1
    mov     x2, #2
    mov     x3, #1
    csel    x2, x3, x2, lt
```

### 10.3 Loops

```asm
// for (i = 0; i < n; i++) body      (n in x1)
    mov     x2, #0
    cbz     x1, 2f              // skip if n == 0
1:  // body using x2
    add     x2, x2, #1
    cmp     x2, x1
    b.lo    1b
2:

// count down: shorter, and subs sets the flags for us
    mov     x2, x1              // i = n
    cbz     x2, 2f
1:  // body
    subs    x2, x2, #1
    b.ne    1b
2:

// while (*p != 0) p++;
1:  ldrb    w1, [x0], #1        // load byte, then p++ (post-index)
    cbnz    w1, 1b
```

The **do-while form with the test at the bottom** is what compilers generate. There is only one branch per iteration. A `while` loop becomes "check once at the top, then do-while".

### 10.4 switch with a jump table

```asm
// file: switch.S
// const char *day_kind(unsigned d): 0..6 → name via a jump table
    .text
    .global day_kind
day_kind:
    cmp     w0, #6
    b.hi    .Linvalid               // unsigned: catches negatives too
    adr     x1, .Ltable
    ldrsw   x2, [x1, w0, uxtw #2]   // load 32-bit signed offset table[d]
    add     x1, x1, x2              // target = table + offset
    br      x1                      // computed jump

    .balign 4
.Ltable:                            // offsets are relative to the table:
    .word   .Lweekend - .Ltable     // position-independent, 4 bytes each
    .word   .Lweekday - .Ltable
    .word   .Lweekday - .Ltable
    .word   .Lweekday - .Ltable
    .word   .Lweekday - .Ltable
    .word   .Lweekday - .Ltable
    .word   .Lweekend - .Ltable

.Lweekday:
    adr     x0, s_weekday
    ret
.Lweekend:
    adr     x0, s_weekend
    ret
.Linvalid:
    adr     x0, s_invalid
    ret

s_weekday: .asciz "weekday"
s_weekend: .asciz "weekend"
s_invalid: .asciz "invalid"
```

```c
// file: switch_main.c
#include <stdio.h>
const char *day_kind(unsigned d);
int main(void) {
    for (unsigned d = 0; d < 8; d++)
        printf("day %u: %s\n", d, day_kind(d));
    return 0;
}
```

```console
$ $CC switch_main.c switch.S -o switch && $RUN ./switch
day 0: weekend
day 1: weekday
day 2: weekday
day 3: weekday
day 4: weekday
day 5: weekday
day 6: weekend
day 7: invalid
```

Storing **relative offsets** instead of absolute addresses keeps the table position-independent and half the size. GCC does exactly this (often with `.byte` or `.2byte` entries scaled by 4).

### 10.5 Testing single bits with `tbz`/`tbnz`

```asm
    tbnz    x0, #63, negative   // sign bit set → negative number
    tbz     w0, #0, even        // lowest bit clear → even
```

### 10.6 Demo: the Collatz sequence

The Collatz rule is: if n is even, n = n/2; otherwise n = 3n+1. Repeat until n == 1. This demo counts the steps and uses `tbz`, `cmp`/`b.ne`, and the `add x, x, x, lsl #1` (×3) trick:

```asm
// file: collatz.S
    .text
    .global collatz_steps
// uint64_t collatz_steps(uint64_t n)
collatz_steps:
    mov     x1, #0                  // steps = 0
    cmp     x0, #1
    b.ls    2f                      // n <= 1: done
1:  add     x1, x1, #1              // steps++
    tbz     x0, #0, 3f              // even?
    add     x0, x0, x0, lsl #1      // n = 3n ...
    add     x0, x0, #1              //       + 1
    b       1b                      // 3n+1 is always even: do another step
3:  lsr     x0, x0, #1              // n = n / 2
    cmp     x0, #1
    b.ne    1b
2:  mov     x0, x1
    ret
```

```c
// file: collatz_main.c
#include <stdio.h>
#include <stdint.h>
uint64_t collatz_steps(uint64_t n);
int main(void) {
    uint64_t best = 0, best_n = 0;
    for (uint64_t n = 1; n < 100000; n++) {
        uint64_t s = collatz_steps(n);
        if (s > best) { best = s; best_n = n; }
    }
    printf("collatz(27) = %lu steps\n", collatz_steps(27));
    printf("longest below 100000: n=%lu with %lu steps\n", best_n, best);
    return 0;
}
```

```console
$ $CC -O2 collatz_main.c collatz.S -o collatz && $RUN ./collatz
collatz(27) = 111 steps
longest below 100000: n=77031 with 350 steps
```

---

## 11. Loading and Storing Memory

### 11.1 Load and store sizes

| Load | Store | Size | Extension |
|---|---|---|---|
| `ldr xN` | `str xN` | 64 bits | — |
| `ldr wN` | `str wN` | 32 bits | zero-extends into `xN` |
| `ldrh wN` | `strh wN` | 16 bits | zero-extends |
| `ldrb wN` | `strb wN` | 8 bits | zero-extends |
| `ldrsw xN` | — | 32 bits | **sign**-extends into `xN` |
| `ldrsh wN` / `ldrsh xN` | — | 16 bits | sign-extends to 32 or 64 |
| `ldrsb wN` / `ldrsb xN` | — | 8 bits | sign-extends to 32 or 64 |
| `ldr sN` / `dN` / `qN` | `str sN` / `dN` / `qN` | 32/64/128 | FP/SIMD registers |

There are no `strsb`-style stores. A store just writes the low bits.

### 11.2 Addressing modes

| Syntax | Name | Address used | Base register after |
|---|---|---|---|
| `[x1]` | base | `x1` | unchanged |
| `[x1, #16]` | offset | `x1 + 16` | unchanged |
| `[x1, #16]!` | **pre-index** | `x1 + 16` | `x1 += 16` (before access) |
| `[x1], #16` | **post-index** | `x1` | `x1 += 16` (after access) |
| `[x1, x2]` | register offset | `x1 + x2` | unchanged |
| `[x1, x2, lsl #3]` | scaled register | `x1 + (x2 << 3)` | unchanged |
| `[x1, w2, sxtw #2]` | extended register | `x1 + ((int64)w2 << 2)` | unchanged |
| `label` | PC-relative literal | `label` (±1 MiB) | — |

Rules for immediate offsets:

- **Scaled unsigned offset** (`ldr x0, [x1, #imm]`): `imm` must be a multiple of the access size, from 0 up to 4095 × size. For 64-bit loads that is 0, 8, 16 … 32760.
- **Unscaled signed offset** (`ldur x0, [x1, #imm]`): any `imm` from −256 to 255. GNU as picks `ldur` automatically when you write `ldr` with an offset like `#-8` or `#3`.
- **Pre/post-index**: −256 to 255.
- The register-offset shift must be 0 or the access size's log2 (`lsl #3` for 64-bit, `#2` for 32-bit, `#1` for 16-bit, `#0` for bytes).

### 11.3 Load and store pairs

`ldp` and `stp` move two registers at once. They are the main way to save and restore registers:

```asm
    stp     x19, x20, [sp, #-16]!   // push two registers
    ldp     x19, x20, [sp], #16     // pop them
    ldp     x2, x3, [x0]            // x2 = *(x0), x3 = *(x0+8)
    ldp     w2, w3, [x0, #8]        // two 32-bit loads
    ldpsw   x2, x3, [x0]            // two sign-extended 32-bit loads
    ldp     q0, q1, [x0], #32       // two 128-bit vector loads
```

The offset is a signed 7-bit value scaled by the register size: −512 to 504 for `x` registers.

### 11.4 Alignment and endianness

- **Normal** loads and stores may be unaligned (Linux user space runs with alignment checking off). Aligned access is still faster, especially when crossing cache lines.
- **Exclusive** (`ldxr`/`stxr`), **acquire/release** (`ldar`/`stlr`) and **atomic** instructions must be naturally aligned, or they fault. (FEAT_LSE2 relaxes this within a 16-byte block.)
- `sp` must be 16-byte aligned whenever it is used as a base for a memory access, or the CPU raises an alignment fault.
- AArch64 Linux, macOS and Windows are all **little-endian**. The least significant byte is at the lowest address. Use `rev` to convert to or from big-endian network order.

### 11.5 Demo: every addressing mode

```asm
// file: addrmodes.S
    .macro  print fmt, a, b=xzr
    adrp    x0, \fmt
    add     x0, x0, :lo12:\fmt
    mov     x1, \a
    mov     x2, \b
    bl      printf
    .endm

    .data
    .balign 8
nums:   .quad   10, 20, 30, 40, 50
bytes:  .byte   0x7f, 0x80, 0xff, 0x01
words:  .4byte  0x11223344

    .text
    .global main
main:
    stp     x29, x30, [sp, #-48]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]
    stp     x21, x22, [sp, #32]

    adrp    x19, nums
    add     x19, x19, :lo12:nums        // x19 = &nums[0]

    ldr     x20, [x19]                  // base
    ldr     x21, [x19, #16]             // offset: nums[2]
    print   f_two, x20, x21

    mov     x22, #3
    ldr     x20, [x19, x22, lsl #3]     // nums[3] with scaled index
    mov     w22, #-1
    add     x21, x19, #32               // pointer to nums[4]
    ldr     x21, [x21, w22, sxtw #3]    // nums[4 + (-1)] = nums[3]
    print   f_two, x20, x21

    mov     x21, x19
    ldr     x20, [x21, #8]!             // pre-index: x21 = &nums[1], load 20
    sub     x21, x21, x19               // x21 moved by 8
    print   f_pre, x20, x21

    mov     x21, x19
    ldr     x20, [x21], #24             // post-index: load nums[0], then x21 += 24
    sub     x21, x21, x19
    print   f_post, x20, x21

    ldp     x20, x21, [x19, #24]        // pair: nums[3], nums[4]
    print   f_two, x20, x21

    // sign versus zero extension of the same bytes
    adrp    x22, bytes
    add     x22, x22, :lo12:bytes
    ldrb    w20, [x22, #1]              // 0x80 → 128
    ldrsb   x21, [x22, #1]              // 0x80 → -128
    print   f_ext, x20, x21

    // little-endian: the 32-bit word 0x11223344 is stored 44 33 22 11
    adrp    x22, words
    add     x22, x22, :lo12:words
    ldrb    w20, [x22]                  // first byte in memory
    ldr     w21, [x22]
    rev     w21, w21                    // byte-swap → 0x44332211
    print   f_end, x20, x21

    // store: nums[0] = nums[1] + nums[2]
    ldp     x20, x21, [x19, #8]
    add     x20, x20, x21
    str     x20, [x19]
    ldr     x20, [x19]
    print   f_one, x20

    mov     w0, #0
    ldp     x21, x22, [sp, #32]
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #48
    ret

    .section .rodata
f_two:  .asciz "%ld %ld\n"
f_one:  .asciz "%ld\n"
f_pre:  .asciz "pre-index: loaded %ld, base moved %ld bytes\n"
f_post: .asciz "post-index: loaded %ld, base moved %ld bytes\n"
f_ext:  .asciz "ldrb: %ld   ldrsb: %ld\n"
f_end:  .asciz "first byte 0x%lx, rev -> 0x%lx\n"
```

```console
$ $CC addrmodes.S -o addrmodes && $RUN ./addrmodes
10 30
40 40
pre-index: loaded 20, base moved 8 bytes
post-index: loaded 10, base moved 24 bytes
40 50
ldrb: 128   ldrsb: -128
first byte 0x44, rev -> 0x44332211
50
```

### 11.6 Other load/store variants

| Instruction | Purpose |
|---|---|
| `ldur`/`stur` | Unscaled offset −256..255 (chosen automatically by GAS) |
| `ldnp`/`stnp` | Pair with a *non-temporal* hint (data will not be reused soon) |
| `ldtr`/`sttr` | Access with EL0 permissions (used by kernels) |
| `ldxr`/`stxr`, `ldaxr`/`stlxr` | Exclusive access for atomics ([Chapter 20](#20-atomics-and-the-memory-model)) |
| `ldar`/`stlr`, `ldapr` | Acquire loads / release stores |
| `prfm pldl1keep, [x0, #256]` | Prefetch hint ([Chapter 28](#28-performance)) |
| `ld1`…`ld4`, `st1`…`st4` | NEON structure loads ([Chapter 18](#18-neon-advanced-simd)) |
| `ldr x0, label` | PC-relative literal load (±1 MiB) |

---

# Part III — Functions and Programs

## 12. The Stack and the Calling Convention (AAPCS64)

The **Procedure Call Standard for the Arm 64-bit Architecture (AAPCS64)** is the contract that lets code from different compilers and languages, and hand-written assembly, call each other. Linux, BSD, Android, macOS (with small changes) and Windows (with small changes) all follow it.

### 12.1 The stack

- The stack **grows downward**, toward lower addresses.
- `sp` must **always be 16-byte aligned** whenever it is used to access memory, and at every public function call. If it is not, the hardware can raise an alignment fault.
- There is no `push` or `pop`. Use pre-indexed `stp`/`str` to push and post-indexed `ldp`/`ldr` to pop, or adjust `sp` once with `sub` and use offsets.
- AAPCS64 itself defines **no red zone**: code must not store anything below `sp` (a signal handler could overwrite it). Linux follows that. Apple platforms allow a 128-byte red zone.

```asm
    // Push one 64-bit register: still move sp by 16 to keep alignment
    str     x19, [sp, #-16]!
    ldr     x19, [sp], #16

    // Or reserve a frame once and use offsets (what compilers do)
    sub     sp, sp, #64
    stp     x19, x20, [sp, #48]
    // ...
    ldp     x19, x20, [sp, #48]
    add     sp, sp, #64
```

### 12.2 Register usage

| Register | Role | Who saves it |
|---|---|---|
| `x0`–`x7` | arguments 1–8; `x0` (and `x1`) return value | caller (if needed after call) |
| `x8` | address for an indirect (large struct) result | caller |
| `x9`–`x15` | scratch | caller |
| `x16`–`x17` | IP0/IP1: may be overwritten by linker veneers/PLT between caller and callee | caller |
| `x18` | platform register — **don't use it** in portable code | — |
| `x19`–`x28` | must be preserved | **callee** |
| `x29` (FP) | frame pointer | **callee** |
| `x30` (LR) | return address | saved by callee if it makes calls |
| `sp` | stack pointer | **callee** (must return with the same value) |
| `v0`–`v7` | FP/SIMD arguments and return values | caller |
| `v8`–`v15` | **low 64 bits (`d8`–`d15`) preserved** by callee; upper halves not | callee (low half) |
| `v16`–`v31` | scratch | caller |
| NZCV, FPSR | not preserved | — |
| FPCR | preserved (except where a function's job is to change it) | callee |

The consequences:

- After any `bl`, assume `x0`–`x18`, `v0`–`v7`, `v16`–`v31`, the upper halves of `v8`–`v15`, and the flags are **destroyed**.
- Keep values that must survive a call in `x19`–`x28` (and save those registers on entry).
- A **leaf function** (one that calls nothing) that uses only `x0`–`x15` needs no stack at all.

### 12.3 Passing arguments

**Integers and pointers** go in `x0`–`x7` (or `w0`–`w7` for 32-bit types), in order. Further arguments go **on the stack**, at `[sp]`, `[sp, #8]`, … at the moment of the call. Each takes at least 8 bytes.

**Floating-point** arguments (`float`, `double`) go in `v0`–`v7` (`s0`/`d0` …), counted **separately** from the integer arguments:

```c
double f(int a, double b, long c, float d);
//       w0     d0        x1      s1
```

**Small integer types:** a `char`, `short` or `bool` argument arrives in a `w` register. On Linux (AAPCS64), the bits above the type's width are **unspecified**: the callee must extend them if it needs to (`sxtb`, `uxth`, …). Apple's ABI requires the *caller* to extend to 32 bits.

**Structs:**

| Struct kind | How it is passed |
|---|---|
| ≤ 16 bytes | in one or two `x` registers (like a 1- or 2-word integer) |
| > 16 bytes | the caller makes a copy and passes a **pointer** to it in an `x` register |
| HFA (Homogeneous Floating-point Aggregate): 1–4 members, all the same FP type | in consecutive `v` registers (`struct {double x, y, z;}` → `d0`, `d1`, `d2`) |
| HVA: 1–4 same-type short vectors | in consecutive `v` registers |

**Return values:**

| Type | Where |
|---|---|
| integer/pointer | `x0` (or `w0`) |
| 128-bit integer | `x0` (low), `x1` (high) |
| `float`/`double` | `s0`/`d0` |
| struct ≤ 16 bytes | `x0`, `x1` |
| HFA | `v0`–`v3` |
| struct > 16 bytes | written to the memory whose address the **caller passed in `x8`** |

**Variadic functions** (`printf`) use exactly the same rules on Linux: the format string in `x0`, an integer in `x1`, a `double` in `d0`, and so on. There is nothing like x86-64's `al` register to set. Apple platforms put *all variadic arguments on the stack* instead ([Chapter 30](#30-platform-differences-linux-macos-windows)).

### 12.4 The frame record and frame layout

The **frame record** is the pair `{x29, x30}` stored next to each other on the stack, with `x29` pointing at it. This creates a linked list of frames that debuggers and profilers walk:

```
         higher addresses
   ┌──────────────────────────┐
   │  caller's frame          │
   ├──────────────────────────┤ ◄── caller's sp before the call (CFA)
   │  saved x30 (LR)          │  [x29, #8]
   │  saved x29 (caller's FP) │  [x29]        ◄── x29 (our frame pointer)
   ├──────────────────────────┤
   │  saved x19, x20 …        │
   │  local variables         │
   │  outgoing stack args     │  [sp], [sp, #8] …
   └──────────────────────────┘ ◄── sp (16-byte aligned)
         lower addresses
```

A standard prologue and epilogue for a function that needs 32 bytes of locals and saves `x19`/`x20`:

```asm
func:
    stp     x29, x30, [sp, #-64]!   // allocate 64 bytes, save frame record at the bottom
    mov     x29, sp                 // x29 → frame record
    stp     x19, x20, [sp, #16]     // callee-saved registers
                                    // locals: [sp, #32] .. [sp, #63]
    // ... body ...
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #64     // restore and free the frame
    ret
```

GCC puts the frame record at the bottom of the frame as above. Clang sometimes puts it at the top. Both are valid.

### 12.5 Demo: walking the frame-pointer chain

Because every frame stores `{previous x29, return address}`, code can walk the chain of frames by following `x29`. The assembly below collects the return addresses, and a C driver turns them into function names with `dladdr`:

```asm
// file: frames.S
// size_t collect_frames(void **out, size_t max): walk the frame chain.
    .text
    .global collect_frames
collect_frames:
    mov     x2, x29                 // start at the caller's frame record
    mov     x3, #0                  // count
1:  cmp     x3, x1
    b.hs    2f
    cbz     x2, 2f
    ldr     x4, [x2, #8]            // return address saved in that frame
    cbz     x4, 2f
    str     x4, [x0, x3, lsl #3]    // out[count] = return address
    add     x3, x3, #1
    ldr     x2, [x2]                // follow the link to the older frame
    b       1b
2:  mov     x0, x3
    ret
```

```c
// file: frames_main.c
#define _GNU_SOURCE
#include <dlfcn.h>
#include <stdio.h>
#include <stddef.h>

size_t collect_frames(void **out, size_t max);

__attribute__((noinline)) void level3(void) {
    void *frames[8];
    size_t n = collect_frames(frames, 4);
    for (size_t i = 0; i < n; i++) {
        Dl_info info;
        const char *name = dladdr(frames[i], &info) && info.dli_sname ? info.dli_sname : "?";
        printf("  #%zu  %s\n", i, name);
    }
}
__attribute__((noinline)) void level2(void) { level3(); __asm__ volatile(""); }
__attribute__((noinline)) void level1(void) { level2(); __asm__ volatile(""); }

int main(void) {
    printf("backtrace from level3:\n");
    level1();
    return 0;
}
```

```console
$ $CC -O1 -fno-omit-frame-pointer -rdynamic frames_main.c frames.S -o frames && $RUN ./frames
backtrace from level3:
  #0  level2
  #1  level1
  #2  main
  #3  ?
```

`collect_frames` is a leaf function and does not create a frame. So `x29` still points to `level3`'s frame record, whose saved LR is an address inside `level2`, and so on. `-fno-omit-frame-pointer` makes GCC keep the chain, and `-rdynamic` exports the function names so `dladdr` can find them. Frame #3 is inside glibc's startup code, whose internal function name is not exported, so `dladdr` prints `?`. Without `-fno-omit-frame-pointer`, an optimizing compiler may skip creating frame records in some functions, and the walk would silently skip them.

### 12.6 Demo: more than eight arguments

Arguments 9 and up go on the stack. This calls `printf` with 11 integer arguments: the format string plus 10 numbers.

```asm
// file: manyargs.S
    .global main
    .text
main:
    stp     x29, x30, [sp, #-48]!       // 16 frame record + 32 for stack args
    mov     x29, sp

    // printf(fmt, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
    //        x0   x1 ... x7 = 1..7, then 8, 9, 10 on the stack
    mov     x1, #8
    mov     x2, #9
    stp     x1, x2, [sp, #-32]!         // [sp] = 8, [sp+8] = 9 (sp stays 16-aligned)
    mov     x1, #10
    str     x1, [sp, #16]               // [sp+16] = 10

    adrp    x0, fmt
    add     x0, x0, :lo12:fmt
    mov     x1, #1
    mov     x2, #2
    mov     x3, #3
    mov     x4, #4
    mov     x5, #5
    mov     x6, #6
    mov     x7, #7
    bl      printf
    add     sp, sp, #32                 // pop the stack arguments

    mov     w0, #0
    ldp     x29, x30, [sp], #48
    ret

    .section .rodata
fmt: .asciz "%ld %ld %ld %ld %ld %ld %ld | %ld %ld %ld\n"
```

```console
$ $CC manyargs.S -o manyargs && $RUN ./manyargs
1 2 3 4 5 6 7 | 8 9 10
```

### 12.7 Demo: returning structs

```asm
// file: structret.S
    .text
    .global make_pair, make_triple, hfa_scale

// struct pair { long a, b; }  — 16 bytes: returned in x0, x1
// struct pair make_pair(long a, long b) { return (struct pair){a + b, a * b}; }
make_pair:
    add     x2, x0, x1
    mul     x1, x0, x1
    mov     x0, x2
    ret

// struct triple { long a, b, c; } — 24 bytes: the caller passes the address in x8
// struct triple make_triple(long v)
make_triple:
    str     x0, [x8]
    lsl     x1, x0, #1
    str     x1, [x8, #8]
    add     x1, x1, x0
    str     x1, [x8, #16]
    ret

// struct vec3 { double x, y, z; } — HFA: passed in d0-d2, returned in d0-d2
// struct vec3 hfa_scale(struct vec3 v, double k)  →  k arrives in d3
hfa_scale:
    fmul    d0, d0, d3
    fmul    d1, d1, d3
    fmul    d2, d2, d3
    ret
```

```c
// file: structret_main.c
#include <stdio.h>
struct pair   { long a, b; };
struct triple { long a, b, c; };
struct vec3   { double x, y, z; };

struct pair   make_pair(long a, long b);
struct triple make_triple(long v);
struct vec3   hfa_scale(struct vec3 v, double k);

int main(void) {
    struct pair p = make_pair(6, 7);
    struct triple t = make_triple(5);
    struct vec3 v = hfa_scale((struct vec3){1.5, -2, 4}, 2.0);
    printf("pair:   %ld %ld\n", p.a, p.b);
    printf("triple: %ld %ld %ld\n", t.a, t.b, t.c);
    printf("vec3:   %g %g %g\n", v.x, v.y, v.z);
    return 0;
}
```

```console
$ $CC structret_main.c structret.S -o structret && $RUN ./structret
pair:   13 42
triple: 5 10 15
vec3:   3 -4 8
```

---

## 13. Writing Functions

### 13.1 Leaf functions

A leaf function calls no other function. It can use `x0`–`x18` freely (avoid `x18` for portability), needs no prologue, and returns with `ret`:

```asm
// long sum3(long a, long b, long c)
sum3:
    add     x0, x0, x1
    add     x0, x0, x2
    ret
```

### 13.2 Non-leaf functions

A function that calls another must:

1. Save `x30` (because `bl` will overwrite it), and normally `x29` as well (frame record).
2. Keep values that must survive calls in callee-saved registers `x19`–`x28`, after saving them.
3. Keep `sp` 16-byte aligned.
4. Restore everything before `ret`.

### 13.3 Recursion: factorial and Fibonacci

```asm
// file: recursion.S
    .text
    .global fact, fib, fib_iter

// unsigned long fact(unsigned long n)  — recursive
fact:
    cmp     x0, #1
    b.hi    1f
    mov     x0, #1                  // base case: n <= 1
    ret
1:  stp     x29, x30, [sp, #-32]!
    mov     x29, sp
    str     x19, [sp, #16]
    mov     x19, x0                 // keep n across the call
    sub     x0, x0, #1
    bl      fact                    // fact(n - 1)
    mul     x0, x0, x19             // n * fact(n - 1)
    ldr     x19, [sp, #16]
    ldp     x29, x30, [sp], #32
    ret

// unsigned long fib(unsigned long n)  — naive double recursion
fib:
    cmp     x0, #2
    b.hs    1f
    ret                             // fib(0) = 0, fib(1) = 1
1:  stp     x29, x30, [sp, #-32]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]
    mov     x19, x0                 // n
    sub     x0, x19, #1
    bl      fib
    mov     x20, x0                 // fib(n-1)
    sub     x0, x19, #2
    bl      fib
    add     x0, x0, x20             // fib(n-2) + fib(n-1)
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #32
    ret

// unsigned long fib_iter(unsigned long n)  — leaf, no stack
fib_iter:
    mov     x1, #0                  // a = fib(0)
    mov     x2, #1                  // b = fib(1)
    cbz     x0, 2f
1:  add     x3, x1, x2              // t = a + b
    mov     x1, x2                  // a = b
    mov     x2, x3                  // b = t
    subs    x0, x0, #1
    b.ne    1b
2:  mov     x0, x1
    ret
```

```c
// file: recursion_main.c
#include <stdio.h>
unsigned long fact(unsigned long), fib(unsigned long), fib_iter(unsigned long);
int main(void) {
    for (int i = 0; i <= 20; i += 5)
        printf("fact(%2d) = %lu\n", i, fact(i));
    printf("fib(25) recursive = %lu\n", fib(25));
    printf("fib(90) iterative = %lu\n", fib_iter(90));
    return 0;
}
```

```console
$ $CC recursion_main.c recursion.S -o recursion && $RUN ./recursion
fact( 0) = 1
fact( 5) = 120
fact(10) = 3628800
fact(15) = 1307674368000
fact(20) = 2432902008176640000
fib(25) recursive = 75025
fib(90) iterative = 2880067194370816120
```

Notice how `fact` only builds a stack frame on the recursive path. The base case returns straight away. This is called **shrink-wrapping**, and compilers do it too.

### 13.4 Local variables on the stack

Space for local arrays and variables is reserved by moving `sp` down. Here `reverse_print` copies a string into a local buffer in reverse and prints it:

```asm
// file: locals.S
    .text
    .global reverse_print
// void reverse_print(const char *s)   — s must be shorter than 128 bytes
reverse_print:
    stp     x29, x30, [sp, #-16]!
    mov     x29, sp
    sub     sp, sp, #128                // char buf[128]  (128 is a multiple of 16)

    mov     x1, x0                      // find the end of s
1:  ldrb    w2, [x1], #1
    cbnz    w2, 1b
    sub     x1, x1, #1                  // x1 → the NUL

    mov     x3, sp                      // x3 → buf
2:  cmp     x1, x0
    b.ls    3f
    ldrb    w2, [x1, #-1]!              // pre-decrement: read backwards
    strb    w2, [x3], #1
    b       2b
3:  strb    wzr, [x3]                   // terminate

    mov     x0, sp
    bl      puts                        // puts(buf)

    mov     sp, x29                     // free locals (x29 = sp after the stp)
    ldp     x29, x30, [sp], #16
    ret
```

```c
// file: locals_main.c
void reverse_print(const char *s);
int main(void) {
    reverse_print("Hello, stack!");
    reverse_print("racecar");
    reverse_print("AArch64");
    return 0;
}
```

```console
$ $CC locals_main.c locals.S -o locals && $RUN ./locals
!kcats ,olleH
racecar
46hcrAA
```

`mov sp, x29` is a convenient way to free all locals at once, because `x29` was set right after the frame record was pushed.

### 13.5 Function pointers and callbacks

Calling through a pointer uses `blr`:

```asm
// file: callback.S
    .text
    .global apply
// void apply(long *arr, size_t n, long (*f)(long))   — arr[i] = f(arr[i])
apply:
    stp     x29, x30, [sp, #-48]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]
    str     x21, [sp, #32]
    mov     x19, x0                 // arr
    mov     x20, x1                 // n
    mov     x21, x2                 // f
    cbz     x20, 2f
1:  ldr     x0, [x19]
    blr     x21                     // call f(arr[i])
    str     x0, [x19], #8
    subs    x20, x20, #1
    b.ne    1b
2:  ldr     x21, [sp, #32]
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #48
    ret

    .global square
square:                             // an assembly callback
    mul     x0, x0, x0
    ret
```

```c
// file: callback_main.c
#include <stdio.h>
#include <stddef.h>
void apply(long *arr, size_t n, long (*f)(long));
long square(long);
static long negate(long x) { return -x; }    /* a C callback */

int main(void) {
    long a[] = {1, 2, 3, 4, 5};
    apply(a, 5, square);
    apply(a, 5, negate);
    for (int i = 0; i < 5; i++) printf("%ld ", a[i]);
    printf("\n");
    return 0;
}
```

```console
$ $CC callback_main.c callback.S -o callback && $RUN ./callback
-1 -4 -9 -16 -25 
```

### 13.6 Tail calls

If the last thing a function does is call another function and return its result, it can restore its frame and **branch** (`b`) instead of calling (`bl`). The callee then returns directly to our caller:

```asm
// long add_then_square(long a, long b) { return square(a + b); }
add_then_square:
    add     x0, x0, x1
    b       square          // tail call: no frame, square's ret returns to our caller
```

### 13.7 Checklist for every function

- [ ] Does it call anything? Then save `x29`/`x30`.
- [ ] Which `x19`–`x28` and `d8`–`d15` registers does it modify? Save and restore them.
- [ ] Is every `sp` adjustment a multiple of 16?
- [ ] Are values needed after a `bl` kept in callee-saved registers or on the stack?
- [ ] Is the epilogue the exact mirror of the prologue?

---

## 14. Mixing Assembly and C

### 14.1 Calling assembly from C

1. Export the symbol with `.global`.
2. Declare a matching C prototype.
3. Follow AAPCS64.
4. Link the object files together: `gcc main.c func.S`.

Map C types to registers:

| C type | Register | Notes |
|---|---|---|
| `int`, `unsigned`, `int32_t` | `w` | upper 32 bits of `x` are undefined on entry |
| `long`, `size_t`, pointers, `int64_t` | `x` | |
| `char`, `short`, `bool` | `w` | extend before use on Linux |
| `float` / `double` | `s` / `d` | |
| `__int128` | `x0:x1` (even/odd pair) | |

> **Common bug:** a function declared `long f(int x)` receives `x` in `w0`, but the top half of `x0` may contain garbage. Use `sxtw x0, w0` before 64-bit arithmetic, or use an extended-register operand.

### 14.2 Calling C from assembly

Just `bl` the function after setting up arguments. Remember that the call may destroy `x0`–`x18` and `v0`–`v7`/`v16`–`v31`.

### 14.3 Sharing global variables

```asm
// file: globals.S
    .data
    .global asm_counter
    .balign 8
asm_counter:    .quad 100               // defined in assembly, used from C

    .text
    .global bump_both
// void bump_both(void): asm_counter += 1; c_counter += 10;
bump_both:
    adrp    x0, asm_counter
    ldr     x1, [x0, :lo12:asm_counter]
    add     x1, x1, #1
    str     x1, [x0, :lo12:asm_counter]

    adrp    x0, c_counter               // defined in C
    ldr     w1, [x0, :lo12:c_counter]   // int: 32-bit access
    add     w1, w1, #10
    str     w1, [x0, :lo12:c_counter]
    ret
```

```c
// file: globals_main.c
#include <stdio.h>
extern long asm_counter;
int c_counter = 5;
void bump_both(void);
int main(void) {
    for (int i = 0; i < 3; i++) bump_both();
    printf("asm_counter=%ld c_counter=%d\n", asm_counter, c_counter);
    return 0;
}
```

```console
$ $CC globals_main.c globals.S -o globals && $RUN ./globals
asm_counter=103 c_counter=35
$ $CC -fPIE -pie globals_main.c globals.S -o globals_pie && $RUN ./globals_pie
asm_counter=103 c_counter=35
```

`adrp` + `:lo12:` works in PIE executables because the access is PC-relative. To reach a variable defined in a *shared library* you need the GOT ([Chapter 24](#24-linking-relocations-and-position-independent-code)).

### 14.4 Demo: `qsort` with an assembly comparator

Here assembly calls C (`qsort`, `printf`), and C (`qsort`) calls back into assembly.

```asm
// file: sortdemo.S
    .text
// int cmp_long(const void *a, const void *b)  — returns -1, 0 or 1
cmp_long:
    ldr     x0, [x0]
    ldr     x1, [x1]
    cmp     x0, x1
    cset    w0, gt                  // 1 if a > b
    csinv   w0, w0, wzr, ge         // -1 if a < b
    ret

    .global main
main:
    stp     x29, x30, [sp, #-32]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]

    adrp    x0, data                // qsort(data, N, 8, cmp_long)
    add     x0, x0, :lo12:data
    mov     x1, #N
    mov     x2, #8
    adr     x3, cmp_long            // function pointer to our comparator
    bl      qsort

    adrp    x19, data
    add     x19, x19, :lo12:data
    mov     x20, #N
1:  adrp    x0, fmt
    add     x0, x0, :lo12:fmt
    ldr     x1, [x19], #8
    bl      printf
    subs    x20, x20, #1
    b.ne    1b
    mov     w0, #'\n'
    bl      putchar

    mov     w0, #0
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #32
    ret

    .data
    .balign 8
data:   .quad   42, -7, 1000, 0, 13, -250, 8, 99
    .equ    N, (. - data) / 8

    .section .rodata
fmt:    .asciz  "%ld "
```

```console
$ $CC sortdemo.S -o sortdemo && $RUN ./sortdemo
-250 -7 0 8 13 42 99 1000 
```

Note: the subtraction trick `return a - b` is a **bug** for 64-bit values. It overflows for large values of opposite sign. The `cset`/`csinv` comparison is always correct.

### 14.5 Assembly in C++ projects

C++ mangles names. Declare assembly functions inside `extern "C"`:

```cpp
extern "C" long sum3(long, long, long);
```

### 14.6 Assembly functions with proper metadata

For production code, mark functions with `.type` and `.size`, align them, and add CFI so that debuggers, profilers and C++ exceptions work:

```asm
    .text
    .balign 16
    .global my_func
    .type   my_func, %function
my_func:
    .cfi_startproc
    stp     x29, x30, [sp, #-16]!
    .cfi_def_cfa_offset 16
    .cfi_offset 29, -16
    .cfi_offset 30, -8
    mov     x29, sp
    bl      other
    ldp     x29, x30, [sp], #16
    .cfi_restore 29
    .cfi_restore 30
    .cfi_def_cfa_offset 0
    ret
    .cfi_endproc
    .size   my_func, . - my_func

    .section .note.GNU-stack, "", %progbits   // no executable stack needed
```

The `.note.GNU-stack` section tells the linker that this object does not need an executable stack. Without it, some linkers warn ("missing .note.GNU-stack section implies executable stack").

---

## 15. Arrays, Strings, and Structures

### 15.1 Array indexing

For `T array[]` with element size `s` and index `i`, the address is `base + i * s`. A64 does the multiplication for free when `s` is 1, 2, 4, 8 or 16:

```asm
    ldrb    w0, [x1, x2]            // uint8_t  a[i]
    ldrh    w0, [x1, x2, lsl #1]    // uint16_t a[i]
    ldr     w0, [x1, x2, lsl #2]    // int32_t  a[i]
    ldr     x0, [x1, x2, lsl #3]    // int64_t  a[i]
    ldr     q0, [x1, x2, lsl #4]    // 16-byte vector a[i]
```

For a 2-D array `int m[ROWS][COLS]`, `&m[r][c] = base + (r * COLS + c) * 4`:

```asm
    mov     x3, #COLS
    madd    x3, x1, x3, x2          // r * COLS + c
    ldr     w0, [x0, x3, lsl #2]
```

### 15.2 Structures

Assembly has no `struct` keyword. Define the field offsets as constants, following C's layout rules: each field is aligned to its own size, and the struct size is padded to its largest alignment.

```c
struct node {           // offset  size
    long         value; //   0      8
    int          id;    //   8      4
                        //  12      4 (padding)
    struct node *next;  //  16      8
};                      // sizeof = 24
```

```asm
    .equ    NODE_VALUE, 0
    .equ    NODE_ID,    8
    .equ    NODE_NEXT,  16
    .equ    NODE_SIZE,  24
```

> **Tip:** keep these offsets in sync with C using `_Static_assert(offsetof(struct node, next) == 16, "")` in a C file, or generate a header with `offsetof` at build time (the Linux kernel's `asm-offsets.c` technique).

### 15.3 Demo: a string and array library

```asm
// file: strlib.S
    .text
    .global my_strlen, my_strcpy, my_strcmp, my_memset, my_toupper
    .global sum_i32, max_i64, reverse_i64, list_sum, mat_get

// size_t my_strlen(const char *s)
my_strlen:
    mov     x1, x0
1:  ldrb    w2, [x1], #1
    cbnz    w2, 1b
    sub     x0, x1, x0
    sub     x0, x0, #1
    ret

// char *my_strcpy(char *dst, const char *src)  — returns dst
my_strcpy:
    mov     x2, x0
1:  ldrb    w3, [x1], #1
    strb    w3, [x2], #1
    cbnz    w3, 1b
    ret

// int my_strcmp(const char *a, const char *b)
my_strcmp:
1:  ldrb    w2, [x0], #1
    ldrb    w3, [x1], #1
    cmp     w2, #1
    ccmp    w2, w3, #0, hs          // if w2 != 0: compare w2, w3; else force "ne"
    b.eq    1b                      // equal and not the end: continue
    sub     w0, w2, w3              // difference of the first mismatching bytes
    ret

// void *my_memset(void *p, int c, size_t n)
my_memset:
    mov     x3, x0
    cbz     x2, 2f
1:  strb    w1, [x3], #1
    subs    x2, x2, #1
    b.ne    1b
2:  ret

// void my_toupper(char *s)  — in place, ASCII only
my_toupper:
1:  ldrb    w1, [x0]
    cbz     w1, 2f
    sub     w2, w1, #'a'
    cmp     w2, #'z' - 'a'
    sub     w2, w1, #('a' - 'A')
    csel    w1, w2, w1, ls          // is lowercase? use the uppercase value
    strb    w1, [x0], #1
    b       1b
2:  ret

// long sum_i32(const int *a, size_t n)  — 64-bit sum of 32-bit ints
sum_i32:
    mov     x2, #0
    cbz     x1, 2f
1:  ldrsw   x3, [x0], #4            // sign-extend each element
    add     x2, x2, x3
    subs    x1, x1, #1
    b.ne    1b
2:  mov     x0, x2
    ret

// long max_i64(const long *a, size_t n)  — n >= 1
max_i64:
    ldr     x2, [x0], #8
    subs    x1, x1, #1
    b.eq    2f
1:  ldr     x3, [x0], #8
    cmp     x3, x2
    csel    x2, x3, x2, gt
    subs    x1, x1, #1
    b.ne    1b
2:  mov     x0, x2
    ret

// void reverse_i64(long *a, size_t n)  — in place, two pointers
reverse_i64:
    cmp     x1, #2
    b.lo    2f
    add     x1, x0, x1, lsl #3
    sub     x1, x1, #8              // x1 → last element
1:  ldr     x2, [x0]
    ldr     x3, [x1]
    str     x3, [x0], #8
    str     x2, [x1], #-8
    cmp     x0, x1
    b.lo    1b
2:  ret

// struct node { long value; int id; struct node *next; };
    .equ    NODE_VALUE, 0
    .equ    NODE_NEXT,  16
// long list_sum(const struct node *n)
list_sum:
    mov     x1, #0
    cbz     x0, 2f
1:  ldr     x2, [x0, #NODE_VALUE]
    add     x1, x1, x2
    ldr     x0, [x0, #NODE_NEXT]
    cbnz    x0, 1b
2:  mov     x0, x1
    ret

// int mat_get(const int *m, long cols, long r, long c)  — m[r][c]
mat_get:
    madd    x2, x2, x1, x3          // r * cols + c
    ldr     w0, [x0, x2, lsl #2]
    ret
```

```c
// file: strlib_main.c
#include <stdio.h>
#include <stddef.h>

size_t my_strlen(const char *);
char  *my_strcpy(char *, const char *);
int    my_strcmp(const char *, const char *);
void  *my_memset(void *, int, size_t);
void   my_toupper(char *);
long   sum_i32(const int *, size_t);
long   max_i64(const long *, size_t);
void   reverse_i64(long *, size_t);
struct node { long value; int id; struct node *next; };
_Static_assert(offsetof(struct node, next) == 16, "layout must match strlib.S");
long   list_sum(const struct node *);
int    mat_get(const int *, long, long, long);

int main(void) {
    char buf[32];
    printf("strlen(\"assembly\") = %zu\n", my_strlen("assembly"));
    my_strcpy(buf, "hello, world");
    my_toupper(buf);
    printf("toupper: %s\n", buf);
    printf("strcmp: %d %d %d\n", my_strcmp("abc", "abd") < 0,
           my_strcmp("same", "same"), my_strcmp("b", "a") > 0);
    my_memset(buf, '*', 5); buf[5] = 0;
    printf("memset: %s\n", buf);

    int ints[] = {2000000000, 2000000000, -5, 10};
    printf("sum_i32 = %ld\n", sum_i32(ints, 4));
    long longs[] = {3, -9, 27, 4, 26};
    printf("max_i64 = %ld\n", max_i64(longs, 5));
    reverse_i64(longs, 5);
    printf("reversed: %ld %ld %ld %ld %ld\n", longs[0], longs[1], longs[2], longs[3], longs[4]);

    struct node c = {30, 3, NULL}, b = {20, 2, &c}, a = {10, 1, &b};
    printf("list_sum = %ld\n", list_sum(&a));

    int m[3][4] = {{0,1,2,3},{10,11,12,13},{20,21,22,23}};
    printf("m[2][1] = %d\n", mat_get(&m[0][0], 4, 2, 1));
    return 0;
}
```

```console
$ $CC -O2 strlib_main.c strlib.S -o strlib && $RUN ./strlib
strlen("assembly") = 8
toupper: HELLO, WORLD
strcmp: 1 0 1
memset: *****
sum_i32 = 4000000005
max_i64 = 27
reversed: 26 4 27 -9 3
list_sum = 60
m[2][1] = 21
```

Things to notice:

- `my_strcmp` uses `ccmp` to test "not end of string **and** equal" with a single branch.
- `my_toupper` is branch-free per character: compute both candidates and `csel`.
- `sum_i32` uses `ldrsw` so that 2,000,000,000 + 2,000,000,000 does not overflow 32 bits.
- `my_memset` overwrote the first five characters of `"HELLO, WORLD"`, then C put a NUL at index 5, so only the stars are printed.

---

## 16. Linux System Calls

### 16.1 The convention

| What | Where |
|---|---|
| syscall number | `x8` |
| arguments 1–6 | `x0`–`x5` |
| instruction | `svc #0` |
| return value | `x0` |
| error | `x0` holds **−errno** (a value from −4095 to −1) |
| preserved | all registers except `x0` (the kernel preserves `x1`–`x30`, `sp`) |

The C library wrappers turn a negative return into `-1` plus `errno`. Raw syscalls just give you `-errno`.

ARM64 Linux uses the **generic syscall table** (`include/uapi/asm-generic/unistd.h`). It is different from x86-64. Many "classic" calls do not exist, and you use the `*at` variants with `AT_FDCWD` (−100) instead:

| Classic | ARM64 replacement |
|---|---|
| `open(path, flags, mode)` | `openat(AT_FDCWD, path, flags, mode)` |
| `unlink(path)` | `unlinkat(AT_FDCWD, path, 0)` |
| `mkdir(path, mode)` | `mkdirat(AT_FDCWD, path, mode)` |
| `fork()` | `clone(SIGCHLD, 0, 0, 0, 0)` |
| `pipe(fds)` | `pipe2(fds, 0)` |
| `dup2(a, b)` | `dup3(a, b, 0)` |
| `stat(path, buf)` | `newfstatat(AT_FDCWD, path, buf, 0)` |
| `poll` / `select` | `ppoll` / `pselect6` |

### 16.2 Common syscall numbers

| Nr | Name | Arguments |
|---|---|---|
| 17 | `getcwd` | `buf, size` |
| 23 | `dup` | `fd` |
| 24 | `dup3` | `oldfd, newfd, flags` |
| 25 | `fcntl` | `fd, cmd, arg` |
| 29 | `ioctl` | `fd, request, arg` |
| 34 | `mkdirat` | `dirfd, path, mode` |
| 35 | `unlinkat` | `dirfd, path, flags` |
| 49 | `chdir` | `path` |
| 56 | `openat` | `dirfd, path, flags, mode` |
| 57 | `close` | `fd` |
| 59 | `pipe2` | `fds[2], flags` |
| 61 | `getdents64` | `fd, buf, size` |
| 62 | `lseek` | `fd, offset, whence` |
| 63 | `read` | `fd, buf, count` |
| 64 | `write` | `fd, buf, count` |
| 66 | `writev` | `fd, iov, iovcnt` |
| 79 | `newfstatat` | `dirfd, path, statbuf, flags` |
| 80 | `fstat` | `fd, statbuf` |
| 93 | `exit` | `status` (this thread) |
| 94 | `exit_group` | `status` (whole process) |
| 101 | `nanosleep` | `req, rem` |
| 113 | `clock_gettime` | `clockid, timespec*` |
| 124 | `sched_yield` | — |
| 129 | `kill` | `pid, sig` |
| 134 | `rt_sigaction` | `sig, act, oact, sigsetsize` |
| 160 | `uname` | `utsname*` |
| 172 | `getpid` | — |
| 174 | `getuid` | — |
| 178 | `gettid` | — |
| 214 | `brk` | `addr` |
| 215 | `munmap` | `addr, len` |
| 220 | `clone` | `flags, stack, ptid, tls, ctid` |
| 221 | `execve` | `path, argv, envp` |
| 222 | `mmap` | `addr, len, prot, flags, fd, off` |
| 226 | `mprotect` | `addr, len, prot` |
| 260 | `wait4` | `pid, status*, options, rusage*` |
| 278 | `getrandom` | `buf, len, flags` |

In a `.S` file you can `#include <asm/unistd.h>` and write `__NR_write` instead of `64`. Run `printf '#include <asm/unistd.h>\n__NR_openat' | $CC -E -P - | tail -1` to look up a number.

### 16.3 The process entry state

When the kernel starts a static program at `_start`, the registers are zero (except `sp`). The stack holds:

```
[sp]                argc
[sp, #8]            argv[0]
[sp, #16]           argv[1]  ...
[sp, #8*(argc+1)]   NULL
                    envp[0], envp[1], ..., NULL
                    auxv pairs (AT_HWCAP, AT_PAGESZ, ...), AT_NULL
```

In a program linked dynamically, `x0` holds a function pointer that should be registered with `atexit`. Without libc you can ignore it.

### 16.4 A small toolkit: printing numbers without libc

```asm
// file: sysutil.S
// Minimal I/O helpers that use only system calls. All are leaf functions.
    .text
    .global sys_write_str, sys_print_u64, sys_exit

// void sys_write_str(int fd, const char *s)  — writes a NUL-terminated string
sys_write_str:
    mov     x2, x1
1:  ldrb    w3, [x2], #1        // find the length
    cbnz    w3, 1b
    sub     x2, x2, x1
    sub     x2, x2, #1
    mov     x8, #64             // write(fd, s, len)
    svc     #0
    ret

// void sys_print_u64(uint64_t v)  — decimal to stdout, followed by '\n'
sys_print_u64:
    sub     sp, sp, #32         // 32-byte buffer on the stack
    add     x1, sp, #31         // fill from the end
    mov     w2, #'\n'
    strb    w2, [x1]
    mov     x3, #10
1:  udiv    x4, x0, x3          // q = v / 10
    msub    x5, x4, x3, x0      // digit = v - q*10
    add     w5, w5, #'0'
    strb    w5, [x1, #-1]!
    mov     x0, x4
    cbnz    x0, 1b
    mov     x0, #1              // write(1, x1, end - x1)
    add     x2, sp, #32
    sub     x2, x2, x1
    mov     x8, #64
    svc     #0
    add     sp, sp, #32
    ret

// noreturn void sys_exit(int status)
sys_exit:
    mov     x8, #94             // exit_group
    svc     #0
```

### 16.5 Demo: process information

```asm
// file: procinfo.S
    .text
    .global _start
_start:
    ldr     x19, [sp]                   // argc
    add     x20, sp, #8                 // argv

    adr     x1, s_argc
    mov     x0, #1
    bl      sys_write_str
    mov     x0, x19
    bl      sys_print_u64

    mov     x21, #0                     // print each argv[i]
1:  cmp     x21, x19
    b.hs    2f
    mov     x0, #1
    adr     x1, s_arg
    bl      sys_write_str
    mov     x0, #1
    ldr     x1, [x20, x21, lsl #3]
    bl      sys_write_str
    mov     x0, #1
    adr     x1, s_nl
    bl      sys_write_str
    add     x21, x21, #1
    b       1b

2:  mov     x0, #1                      // the page size, from the auxiliary vector
    adr     x1, s_page
    bl      sys_write_str
    add     x22, x20, x19, lsl #3
    add     x22, x22, #8                // skip argv[] and its NULL
3:  ldr     x0, [x22], #8               // skip envp[] up to its NULL
    cbnz    x0, 3b
4:  ldp     x0, x1, [x22], #16          // auxv: (type, value) pairs
    cbz     x0, 5f                      // AT_NULL ends the vector
    cmp     x0, #6                      // AT_PAGESZ = 6
    b.ne    4b
    mov     x0, x1
    bl      sys_print_u64

5:  mov     x0, #1
    adr     x1, s_uname
    bl      sys_write_str
    sub     sp, sp, #400                // struct utsname: 6 fields of 65 bytes
    mov     x0, sp
    mov     x8, #160                    // uname(&buf)
    svc     #0
    mov     x0, #1
    add     x1, sp, #65*4               // .machine is the 5th field
    bl      sys_write_str
    mov     x0, #1
    adr     x1, s_nl
    bl      sys_write_str

    mov     x0, #0
    bl      sys_exit

s_argc:  .asciz "argc = "
s_arg:   .asciz "  arg: "
s_page:  .asciz "page size = "
s_uname: .asciz "machine = "
s_nl:    .asciz "\n"
```

```console
$ $CC -nostdlib -static procinfo.S sysutil.S -o procinfo && $RUN ./procinfo one "two words"
argc = 3
  arg: ./procinfo
  arg: one
  arg: two words
page size = 4096
machine = aarch64
```

Note that the code after `sub sp, sp, #400` keeps `sp` 16-byte aligned: 400 = 25 × 16. Also note that `_start` never returns: there is nothing to return to. Falling off the end of `_start` crashes.

### 16.6 Demo: `cat` with error handling

```asm
// file: mycat.S
// mycat FILE... : copy each file to stdout using openat/read/write/close.
    .equ    AT_FDCWD, -100
    .equ    O_RDONLY, 0
    .equ    BUFSZ, 4096

    .bss
    .balign 16
buf:    .skip   BUFSZ

    .text
    .global _start
_start:
    ldr     x19, [sp]                   // argc
    add     x20, sp, #16                // &argv[1]
    mov     x23, #0                     // exit status
    subs    x19, x19, #1
    b.eq    .Lusage

.Lnext_file:
    ldr     x21, [x20], #8              // path = *argv++
    mov     x0, #AT_FDCWD
    mov     x1, x21
    mov     x2, #O_RDONLY
    mov     x3, #0
    mov     x8, #56                     // openat
    svc     #0
    tbnz    x0, #63, .Lopen_failed      // negative → error
    mov     x22, x0                     // fd

.Lread_loop:
    mov     x0, x22
    adrp    x1, buf
    add     x1, x1, :lo12:buf
    mov     x2, #BUFSZ
    mov     x8, #63                     // read
    svc     #0
    cmp     x0, #0
    b.le    .Lclose                     // 0 = EOF, < 0 = error
    mov     x2, x0                      // write exactly what was read
    mov     x0, #1
    adrp    x1, buf
    add     x1, x1, :lo12:buf
    mov     x8, #64                     // write
    svc     #0
    b       .Lread_loop

.Lclose:
    mov     x0, x22
    mov     x8, #57                     // close
    svc     #0
    b       .Lcontinue

.Lopen_failed:
    neg     x24, x0                     // errno
    mov     x0, #2
    adr     x1, s_err1
    bl      sys_write_str
    mov     x0, #2
    mov     x1, x21
    bl      sys_write_str
    mov     x0, #2
    adr     x1, s_err2
    cmp     x24, #2                     // ENOENT
    adr     x3, s_enoent
    csel    x1, x3, x1, eq
    bl      sys_write_str
    mov     x23, #1

.Lcontinue:
    subs    x19, x19, #1
    b.ne    .Lnext_file
    mov     x0, x23
    bl      sys_exit

.Lusage:
    mov     x0, #2
    adr     x1, s_usage
    bl      sys_write_str
    mov     x0, #2
    bl      sys_exit

s_usage:  .asciz "usage: mycat FILE...\n"
s_err1:   .asciz "mycat: "
s_err2:   .asciz ": cannot open\n"
s_enoent: .asciz ": No such file or directory\n"
```

```console
$ $CC -nostdlib -static mycat.S sysutil.S -o mycat
$ printf 'line one\nline two\n' > a.txt; printf 'third line\n' > b.txt
$ $RUN ./mycat a.txt b.txt
line one
line two
third line
$ $RUN ./mycat a.txt missing.txt; echo "status=$?"
line one
line two
mycat: missing.txt: No such file or directory
status=1
$ $RUN ./mycat; echo "status=$?"
usage: mycat FILE...
status=2
```

### 16.7 Demo: `mmap`, `getrandom` and `clock_gettime`

```asm
// file: memtime.S
    .equ    PROT_READ, 1
    .equ    PROT_WRITE, 2
    .equ    MAP_PRIVATE, 0x02
    .equ    MAP_ANONYMOUS, 0x20
    .equ    CLOCK_MONOTONIC, 1

    .text
    .global _start
_start:
    // p = mmap(NULL, 65536, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0)
    mov     x0, #0
    mov     x1, #65536
    mov     x2, #PROT_READ | PROT_WRITE
    mov     x3, #MAP_PRIVATE | MAP_ANONYMOUS
    mov     x4, #-1
    mov     x5, #0
    mov     x8, #222
    svc     #0
    mov     x19, x0

    // fill the 8192 64-bit words with 0, 1, 2, ... and sum them
    mov     x1, #0
1:  str     x1, [x19, x1, lsl #3]
    add     x1, x1, #1
    cmp     x1, #8192
    b.lo    1b
    mov     x0, #0
    mov     x1, #0
2:  ldr     x2, [x19, x1, lsl #3]
    add     x0, x0, x2
    add     x1, x1, #1
    cmp     x1, #8192
    b.lo    2b
    bl      sys_print_u64               // 0 + 1 + ... + 8191 = 33550336

    // munmap(p, 65536)
    mov     x0, x19
    mov     x1, #65536
    mov     x8, #215
    svc     #0
    bl      sys_print_u64               // 0 = success

    // getrandom(&r, 8, 0): print whether we got 8 bytes
    sub     sp, sp, #16
    mov     x0, sp
    mov     x1, #8
    mov     x2, #0
    mov     x8, #278
    svc     #0
    bl      sys_print_u64               // 8

    // clock_gettime(CLOCK_MONOTONIC, &ts): print 1 if tv_sec >= 0
    mov     x0, #CLOCK_MONOTONIC
    mov     x1, sp
    mov     x8, #113
    svc     #0
    ldr     x0, [sp]                    // ts.tv_sec
    cmp     x0, #0
    cset    x0, ge
    bl      sys_print_u64

    // a failing call: close(12345) returns -EBADF (-9)
    mov     x0, #12345
    mov     x8, #57
    svc     #0
    neg     x0, x0
    bl      sys_print_u64               // 9

    mov     x0, #0
    bl      sys_exit
```

```console
$ $CC -nostdlib -static memtime.S sysutil.S -o memtime && $RUN ./memtime
33550336
0
8
1
9
```

### 16.8 Calling the kernel from C: `syscall()` versus inline `svc`

From C you would normally use `syscall(SYS_write, ...)` from `<unistd.h>`. [Chapter 21](#21-inline-assembly-in-c) shows how to issue `svc #0` with inline assembly, which is how freestanding C runtimes (musl, nolibc) do it.

---

# Part IV — Floating Point and Vectors

## 17. Floating Point

### 17.1 Registers and types

Floating-point values live in the SIMD/FP register file (`v0`–`v31`):

| C type | Register | Instruction suffix example |
|---|---|---|
| `_Float16` / `__fp16` | `h0`–`h31` | `fadd h0, h1, h2` (needs FP16, ARMv8.2) |
| `float` | `s0`–`s31` | `fadd s0, s1, s2` |
| `double` | `d0`–`d31` | `fadd d0, d1, d2` |

All FP arithmetic is IEEE 754. The type is given by the register names, so there is one `fadd` mnemonic, not `addss`/`addsd`.

### 17.2 Moving values and constants

```asm
    fmov    d0, d1          // FP register copy
    fmov    d0, x1          // copy the raw 64 bits of x1 (no conversion!)
    fmov    x0, d1          // raw bits back to a general register
    fmov    s0, w1          // 32-bit raw copy
    fmov    d0, #1.5        // small constant (see below)
    fmov    d0, xzr         // +0.0
    movi    d0, #0          // also +0.0 (zeroes the whole 128-bit register)
    ldr     d0, pi_const    // PC-relative literal load of a .double (±1 MiB)
    ldr     d0, =0x400921f9f01b866e // literal pool takes the *bit pattern* (3.14159…)
    ldr     d0, [x0]        // load a double from memory

pi_const: .double 3.14159   // GAS does not accept `ldr d0, =3.14159`
```

`fmov` with an immediate accepts only values of the form ±(16…31)/16 × 2^(−3…4). That includes 0.125, 0.5, 1.0, 1.5, 2.0, 3.0, 10.0, 31.0, -0.25 and so on, but not 0.1 or 100.0. Use a literal pool, or build the bit pattern in an `x` register and `fmov` it across.

### 17.3 Arithmetic

```asm
    fadd    d0, d1, d2      // d0 = d1 + d2
    fsub    d0, d1, d2
    fmul    d0, d1, d2
    fdiv    d0, d1, d2
    fnmul   d0, d1, d2      // -(d1 * d2)
    fmadd   d0, d1, d2, d3  // d0 = d3 + d1*d2   (fused: one rounding)
    fmsub   d0, d1, d2, d3  // d0 = d3 - d1*d2
    fnmadd  d0, d1, d2, d3  // d0 = -d3 - d1*d2
    fnmsub  d0, d1, d2, d3  // d0 = -d3 + d1*d2
    fsqrt   d0, d1
    fabs    d0, d1
    fneg    d0, d1
    fmax    d0, d1, d2      // NaN if either is NaN
    fmin    d0, d1, d2
    fmaxnm  d0, d1, d2      // IEEE maxNum: returns the number if one input is a quiet NaN
    fminnm  d0, d1, d2
    frecpe  d0, d1          // reciprocal estimate (~8 bits)
    frsqrte d0, d1          // reciprocal square-root estimate
```

### 17.4 Conversions

| Instruction | Conversion | Rounding |
|---|---|---|
| `scvtf d0, x1` | signed int → FP | current mode (nearest) |
| `ucvtf d0, x1` | unsigned int → FP | current mode |
| `fcvtzs x0, d1` | FP → signed int | **toward zero** (C's cast) |
| `fcvtzu x0, d1` | FP → unsigned int | toward zero |
| `fcvtns x0, d1` | FP → signed int | to nearest, ties to even |
| `fcvtas x0, d1` | FP → signed int | to nearest, ties **away** from zero (C's `lround`) |
| `fcvtms x0, d1` | FP → signed int | toward −∞ (floor) |
| `fcvtps x0, d1` | FP → signed int | toward +∞ (ceil) |
| `fcvt d0, s1` / `fcvt s0, d1` | float ↔ double (↔ half) | current mode |
| `frintn d0, d1` | round to integral, stays FP | nearest even |
| `frinta` / `frintm` / `frintp` / `frintz` | round to integral | away / floor / ceil / trunc |
| `frintx` / `frinti` | round to integral | current mode (`x` raises Inexact) |
| `fjcvtzs w0, d1` | JavaScript `ToInt32` (ARMv8.3) | toward zero, modulo 2³² |

Out-of-range conversions **saturate**: `fcvtzs` of 1e300 gives `INT64_MAX`, and NaN gives 0. In C that would be undefined behavior. In A64 it is well-defined.

### 17.5 Comparisons and NaN

`fcmp` sets NZCV:

| Relation | N | Z | C | V |
|---|---|---|---|---|
| less than | 1 | 0 | 0 | 0 |
| equal | 0 | 1 | 1 | 0 |
| greater than | 0 | 0 | 1 | 0 |
| **unordered** (a NaN is involved) | 0 | 0 | 1 | 1 |

This leads to a trap: **after `fcmp`, `lt` and `le` are true when a NaN is involved**, because they test N ≠ V. Use these conditions for ordered (C-like) results:

| C expression | Condition after `fcmp a, b` |
|---|---|
| `a == b` | `eq` |
| `a != b` | `ne` (true for NaN, like C) |
| `a < b` | **`mi`** (not `lt`) |
| `a <= b` | **`ls`** (not `le`) |
| `a > b` | `gt` |
| `a >= b` | `ge` |
| `isnan(a) \|\| isnan(b)` | `vs` |

Other compare instructions:

```asm
    fcmp    d0, #0.0                // compare with zero (only 0.0 allowed as immediate)
    fcmpe   d0, d1                  // signals Invalid even for quiet NaNs
    fccmp   d0, d1, #0, eq          // conditional compare, like ccmp
    fcsel   d0, d1, d2, gt          // FP conditional select
```

### 17.6 The FPCR and FPSR

- **FPCR** (control): rounding mode (bits 23:22, 00 = nearest, 01 = +∞, 10 = −∞, 11 = zero), flush-to-zero (bit 24), default-NaN (bit 25). Access with `mrs x0, fpcr` / `msr fpcr, x0`.
- **FPSR** (status): sticky exception flags. IOC (bit 0, invalid), DZC (1, divide by zero), OFC (2, overflow), UFC (3, underflow), IXC (4, inexact), IDC (7, input denormal).

FP exceptions do not trap by default. They only set these flags.

### 17.7 Demo: floating-point functions

```asm
// file: fp.S
    .text
    .global poly, hypot_asm, round_all, fless_lt, fless_mi, div_flags, sum_floats

// double poly(double x) = 3x^3 - 2x^2 + x - 5, Horner's method with fused multiply-add
poly:
    fmov    d1, #3.0
    fmov    d2, #-2.0
    fmadd   d1, d1, d0, d2          // 3x - 2
    fmov    d2, #1.0
    fmadd   d1, d1, d0, d2          // (3x - 2)x + 1
    fmov    d2, #-5.0
    fmadd   d0, d1, d0, d2          // ((3x - 2)x + 1)x - 5
    ret

// double hypot_asm(double a, double b) = sqrt(a*a + b*b)
hypot_asm:
    fmul    d0, d0, d0
    fmadd   d0, d1, d1, d0
    fsqrt   d0, d0
    ret

// void round_all(double v, long out[5]): trunc, nearest-even, ties-away, floor, ceil
round_all:
    fcvtzs  x1, d0
    fcvtns  x2, d0
    fcvtas  x3, d0
    fcvtms  x4, d0
    fcvtps  x5, d0
    stp     x1, x2, [x0]
    stp     x3, x4, [x0, #16]
    str     x5, [x0, #32]
    ret

// int fless_lt(double a, double b) — WRONG for NaN
fless_lt:
    fcmp    d0, d1
    cset    w0, lt
    ret

// int fless_mi(double a, double b) — correct: same as C's a < b
fless_mi:
    fcmp    d0, d1
    cset    w0, mi
    ret

// unsigned div_flags(double a, double b): divide, return the FPSR flags it raised
div_flags:
    msr     fpsr, xzr               // clear sticky flags
    fdiv    d0, d0, d1
    mrs     x0, fpsr
    and     w0, w0, #0x1f           // IOC DZC OFC UFC IXC
    ret

// float sum_floats(const float *a, int n)  — convert result to double for printing
sum_floats:
    movi    d0, #0
    cmp     w1, #0
    b.le    2f
1:  ldr     s1, [x0], #4
    fadd    s0, s0, s1
    subs    w1, w1, #1
    b.ne    1b
2:  ret
```

```c
// file: fp_main.c
#include <stdio.h>
#include <math.h>

double poly(double), hypot_asm(double, double);
void round_all(double, long[5]);
int fless_lt(double, double), fless_mi(double, double);
unsigned div_flags(double, double);
float sum_floats(const float *, int);

int main(void) {
    printf("poly(2)      = %g\n", poly(2.0));
    printf("hypot(3, 4)  = %g\n", hypot_asm(3, 4));
    double vals[] = {2.5, -2.5, 3.7};
    for (int i = 0; i < 3; i++) {
        long r[5];
        round_all(vals[i], r);
        printf("%5.1f -> trunc %ld, nearest-even %ld, ties-away %ld, floor %ld, ceil %ld\n",
               vals[i], r[0], r[1], r[2], r[3], r[4]);
    }
    printf("NaN < 1 using lt: %d   using mi: %d   C says: %d\n",
           fless_lt(NAN, 1), fless_mi(NAN, 1), NAN < 1.0);
    printf("flags 1/0: 0x%02x  0/0: 0x%02x  1/3: 0x%02x\n",
           div_flags(1, 0), div_flags(0, 0), div_flags(1, 3));
    float f[] = {0.5f, 0.25f, 0.125f, 1.0f};
    printf("sum_floats   = %g\n", sum_floats(f, 4));
    return 0;
}
```

```console
$ $CC fp_main.c fp.S -o fp && $RUN ./fp
poly(2)      = 13
hypot(3, 4)  = 5
  2.5 -> trunc 2, nearest-even 2, ties-away 3, floor 2, ceil 3
 -2.5 -> trunc -2, nearest-even -2, ties-away -3, floor -3, ceil -2
  3.7 -> trunc 3, nearest-even 4, ties-away 4, floor 3, ceil 4
NaN < 1 using lt: 1   using mi: 0   C says: 0
flags 1/0: 0x02  0/0: 0x01  1/3: 0x10
sum_floats   = 1.875
```

What the output shows:

- `fcvtns` rounds 2.5 to 2 (ties to even), while `fcvtas` rounds it to 3 (ties away from zero, like `round()` in C).
- `cset lt` claims NaN < 1, which is wrong. `cset mi` agrees with C.
- 1/0 raises DZC (0x02), 0/0 raises IOC (0x01, invalid), and 1/3 raises IXC (0x10, inexact). None of them traps.
- `sum_floats` returns a `float` in `s0`, and C converts it to `double` for `printf`.

---

## 18. NEON (Advanced SIMD)

NEON (the Arm manuals call it *Advanced SIMD*) processes several values in one instruction using the 128-bit `v` registers. It is mandatory in every ARMv8-A application processor, so you can always use it.

### 18.1 Arrangement specifiers

A vector register is split into **lanes**. The arrangement suffix says how many lanes there are and how big each lane is:

| Suffix | Lanes × size | Total | C equivalent (arm_neon.h) |
|---|---|---|---|
| `.8b` | 8 × 8-bit | 64 | `uint8x8_t` |
| `.16b` | 16 × 8-bit | 128 | `uint8x16_t` |
| `.4h` | 4 × 16-bit | 64 | `int16x4_t` |
| `.8h` | 8 × 16-bit | 128 | `int16x8_t` |
| `.2s` | 2 × 32-bit | 64 | `float32x2_t` / `int32x2_t` |
| `.4s` | 4 × 32-bit | 128 | `float32x4_t` / `int32x4_t` |
| `.1d` | 1 × 64-bit | 64 | `int64x1_t` |
| `.2d` | 2 × 64-bit | 128 | `float64x2_t` / `int64x2_t` |

A single lane is written `v0.s[2]` (lane 2 of the 32-bit view), `v1.b[15]`, `v2.d[1]`.

The *instruction* decides integer versus float (`add` versus `fadd`) and signed versus unsigned (`smax` versus `umax`). The arrangement decides the lane size.

```asm
    add     v0.4s, v1.4s, v2.4s     // 4 × int32 add
    fadd    v0.4s, v1.4s, v2.4s     // 4 × float add
    fadd    v0.2d, v1.2d, v2.2d     // 2 × double add
    add     v0.16b, v1.16b, v2.16b  // 16 × byte add (wraps around)
    uqadd   v0.16b, v1.16b, v2.16b  // 16 × byte add, unsigned saturating
    mul     v0.8h, v1.8h, v2.8h     // 8 × int16 multiply (no 64-bit lane mul)
    fmla    v0.4s, v1.4s, v2.4s     // v0 += v1 * v2  (fused)
    fmla    v0.4s, v1.4s, v2.s[1]   // v0 += v1 * (lane 1 of v2): "by element"
```

### 18.2 Loading and storing vectors

```asm
    ldr     q0, [x0]                // 16 bytes into v0
    ldp     q0, q1, [x0], #32       // 32 bytes, post-increment
    ld1     {v0.4s}, [x0]           // same as ldr q0, but lane-typed
    ld1     {v0.4s, v1.4s}, [x0], #32   // up to 4 consecutive registers
    ld1     {v0.s}[2], [x0]         // load a single lane
    ld1r    {v0.4s}, [x0]           // load one element, replicate to all lanes
    ld2     {v0.4s, v1.4s}, [x0]    // de-interleave pairs:  v0 = even elems, v1 = odd
    ld3     {v0.16b, v1.16b, v2.16b}, [x0]  // de-interleave RGB: v0 = R, v1 = G, v2 = B
    ld4     {v0.8h - v3.8h}, [x0]   // de-interleave 4 channels (register range syntax)
    st1     {v0.4s}, [x0], #16
    st3     {v0.16b, v1.16b, v2.16b}, [x0]  // interleave back
```

`ld2`/`ld3`/`ld4` are NEON's secret weapon for image, audio, and complex-number data. They separate the channels while loading.

### 18.3 Moving data between lanes and registers

```asm
    dup     v0.4s, w1               // broadcast a GPR into all lanes
    dup     v0.4s, v1.s[3]          // broadcast a lane
    movi    v0.16b, #0x20           // immediate into every byte
    movi    v0.2d, #0               // zero the register
    mov     v0.s[1], w1             // insert a GPR into a lane (ins)
    mov     v0.s[1], v1.s[3]        // copy lane to lane
    umov    w0, v1.b[7]             // lane → GPR, zero-extended
    smov    x0, v1.h[2]             // lane → GPR, sign-extended
    mov     v0.16b, v1.16b          // copy a whole register (orr)
    fmov    d0, x1                  // GPR → low 64 bits
```

### 18.4 Horizontal (across-lane) operations

```asm
    addv    s0, v1.4s               // sum of all 4 lanes
    uaddlv  h0, v1.16b              // widening sum of 16 bytes (no overflow)
    umaxv   b0, v1.16b              // maximum byte
    sminv   s0, v1.4s               // signed minimum
    fmaxv   s0, v1.4s               // float maximum (only .4s)
    faddp   v0.4s, v1.4s, v2.4s     // pairwise add: [v1.0+v1.1, v1.2+v1.3, v2.0+v2.1, v2.2+v2.3]
    faddp   s0, v1.2s               // add the two lanes of a 64-bit vector
    addp    d0, v1.2d               // add the two 64-bit lanes
```

### 18.5 Widening, narrowing, and saturating

| Pattern | Examples | Meaning |
|---|---|---|
| `…l` (long) | `umull v0.8h, v1.8b, v2.8b`, `saddl`, `uxtl` | result lanes are twice as wide |
| `…l2` | `umull2 v0.8h, v1.16b, v2.16b` | same, using the **upper half** of the inputs |
| `…w` (wide) | `uaddw v0.8h, v0.8h, v1.8b` | wide + narrow |
| `…n` (narrow) | `xtn v0.8b, v1.8h`, `shrn v0.8b, v1.8h, #8` | result lanes are half as wide |
| `…n2` | `shrn2 v0.16b, v1.8h, #8` | narrow into the **upper half** |
| `q…` (saturating) | `uqadd`, `sqsub`, `sqxtn`, `uqshrn` | clamp to the type's range instead of wrapping |
| `r…` (rounding) | `urhadd`, `rshrn`, `srshr` | round instead of truncate |

### 18.6 Comparison, selection, and permutation

```asm
    cmeq    v0.16b, v1.16b, v2.16b  // lanes: all ones if equal, else zero
    cmeq    v0.16b, v1.16b, #0      // compare with zero
    cmgt    v0.4s, v1.4s, v2.4s     // signed >   (cmhi: unsigned >)
    fcmge   v0.4s, v1.4s, v2.4s     // float >=
    bsl     v0.16b, v1.16b, v2.16b  // bitwise select: v0 = (v0 & v1) | (~v0 & v2)
    bit     v0.16b, v1.16b, v2.16b  // insert v1 bits where v2 is 1
    bif     v0.16b, v1.16b, v2.16b  // insert v1 bits where v2 is 0
    zip1    v0.4s, v1.4s, v2.4s     // interleave low halves:  a0 b0 a1 b1
    zip2    v0.4s, v1.4s, v2.4s     // interleave high halves: a2 b2 a3 b3
    uzp1    v0.4s, v1.4s, v2.4s     // even lanes: a0 a2 b0 b2
    uzp2    v0.4s, v1.4s, v2.4s     // odd lanes:  a1 a3 b1 b3
    trn1    v0.4s, v1.4s, v2.4s     // a0 b0 a2 b2
    trn2    v0.4s, v1.4s, v2.4s     // a1 b1 a3 b3
    ext     v0.16b, v1.16b, v2.16b, #4  // bytes 4..19 of the concatenation v2:v1
    rev64   v0.16b, v1.16b          // reverse bytes within each 64-bit half
    tbl     v0.16b, {v1.16b}, v2.16b    // byte shuffle: v0[i] = v1[v2[i]] (0 if index ≥ 16)
```

### 18.7 Demo: a NEON routine library

```asm
// file: neon.S
    .text
    .global vadd_f32, dot_f32, count_byte, rgb_to_gray
    .global transpose4x4, reverse16, max_u8, sat_add_u8

// void vadd_f32(float *dst, const float *a, const float *b, size_t n)
// 8 floats per iteration, then a scalar tail for the rest.
vadd_f32:
    cmp     x3, #8
    b.lo    2f
1:  ldp     q0, q1, [x1], #32
    ldp     q2, q3, [x2], #32
    fadd    v0.4s, v0.4s, v2.4s
    fadd    v1.4s, v1.4s, v3.4s
    stp     q0, q1, [x0], #32
    sub     x3, x3, #8
    cmp     x3, #8
    b.hs    1b
2:  cbz     x3, 4f
3:  ldr     s0, [x1], #4            // scalar tail
    ldr     s1, [x2], #4
    fadd    s0, s0, s1
    str     s0, [x0], #4
    subs    x3, x3, #1
    b.ne    3b
4:  ret

// float dot_f32(const float *a, const float *b, size_t n)   — n multiple of 4
dot_f32:
    movi    v0.2d, #0
    cbz     x2, 2f
1:  ld1     {v1.4s}, [x0], #16
    ld1     {v2.4s}, [x1], #16
    fmla    v0.4s, v1.4s, v2.4s     // 4 partial sums
    subs    x2, x2, #4
    b.ne    1b
2:  faddp   v0.4s, v0.4s, v0.4s     // [s0+s1, s2+s3, ...]
    faddp   s0, v0.2s               // final sum
    ret

// size_t count_byte(const uint8_t *p, size_t n, int c)
count_byte:
    dup     v0.16b, w2
    mov     x3, #0
    cmp     x1, #16
    b.lo    2f
1:  ld1     {v1.16b}, [x0], #16
    cmeq    v1.16b, v1.16b, v0.16b  // 0xff where equal
    ushr    v1.16b, v1.16b, #7      // 0xff → 1
    uaddlv  h1, v1.16b              // number of matches in this block
    umov    w4, v1.h[0]
    add     x3, x3, x4
    sub     x1, x1, #16
    cmp     x1, #16
    b.hs    1b
2:  cbz     x1, 4f
    and     w2, w2, #0xff
3:  ldrb    w4, [x0], #1            // scalar tail
    cmp     w4, w2
    cinc    x3, x3, eq
    subs    x1, x1, #1
    b.ne    3b
4:  mov     x0, x3
    ret

// void rgb_to_gray(uint8_t *gray, const uint8_t *rgb, size_t npix)   — npix multiple of 16
// gray = (77*R + 150*G + 29*B) >> 8
rgb_to_gray:
    movi    v20.16b, #77
    movi    v21.16b, #150
    movi    v22.16b, #29
    cbz     x2, 2f
1:  ld3     {v0.16b, v1.16b, v2.16b}, [x1], #48 // de-interleave 16 pixels
    umull   v3.8h, v0.8b, v20.8b                // low 8 pixels, 16-bit products
    umull2  v4.8h, v0.16b, v20.16b              // high 8 pixels
    umlal   v3.8h, v1.8b, v21.8b
    umlal2  v4.8h, v1.16b, v21.16b
    umlal   v3.8h, v2.8b, v22.8b
    umlal2  v4.8h, v2.16b, v22.16b
    shrn    v5.8b, v3.8h, #8                    // narrow back to bytes
    shrn2   v5.16b, v4.8h, #8
    st1     {v5.16b}, [x0], #16
    subs    x2, x2, #16
    b.ne    1b
2:  ret

// void transpose4x4(int32_t m[16])   — in place
transpose4x4:
    ld1     {v0.4s - v3.4s}, [x0]   // rows a, b, c, d
    trn1    v4.4s, v0.4s, v1.4s     // a0 b0 a2 b2
    trn2    v5.4s, v0.4s, v1.4s     // a1 b1 a3 b3
    trn1    v6.4s, v2.4s, v3.4s     // c0 d0 c2 d2
    trn2    v7.4s, v2.4s, v3.4s     // c1 d1 c3 d3
    trn1    v0.2d, v4.2d, v6.2d     // a0 b0 c0 d0
    trn1    v1.2d, v5.2d, v7.2d     // a1 b1 c1 d1
    trn2    v2.2d, v4.2d, v6.2d     // a2 b2 c2 d2
    trn2    v3.2d, v5.2d, v7.2d     // a3 b3 c3 d3
    st1     {v0.4s - v3.4s}, [x0]
    ret

// void reverse16(uint8_t p[16])   — with a tbl shuffle
reverse16:
    ldr     q0, [x0]
    adr     x1, rev_idx
    ldr     q1, [x1]
    tbl     v0.16b, {v0.16b}, v1.16b
    str     q0, [x0]
    ret
    .balign 16
rev_idx: .byte 15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0

// unsigned max_u8(const uint8_t p[16])
max_u8:
    ldr     q0, [x0]
    umaxv   b0, v0.16b
    umov    w0, v0.b[0]
    ret

// void sat_add_u8(uint8_t d[16], const uint8_t a[16], const uint8_t b[16])
sat_add_u8:
    ldr     q0, [x1]
    ldr     q1, [x2]
    uqadd   v0.16b, v0.16b, v1.16b
    str     q0, [x0]
    ret
```

```c
// file: neon_main.c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

void vadd_f32(float *, const float *, const float *, size_t);
float dot_f32(const float *, const float *, size_t);
size_t count_byte(const uint8_t *, size_t, int);
void rgb_to_gray(uint8_t *, const uint8_t *, size_t);
void transpose4x4(int32_t[16]);
void reverse16(uint8_t[16]);
unsigned max_u8(const uint8_t[16]);
void sat_add_u8(uint8_t[16], const uint8_t[16], const uint8_t[16]);

int main(void) {
    float a[11], b[11], c[11];
    for (int i = 0; i < 11; i++) { a[i] = i; b[i] = 100 * i; }
    vadd_f32(c, a, b, 11);
    printf("vadd:  %g %g ... %g\n", c[0], c[1], c[10]);
    printf("dot:   %g\n", dot_f32(a, b, 8));       /* 100 * (0^2+...+7^2) */

    const char *text = "the quick brown fox jumps over the lazy dog, then the end";
    size_t len = 0; while (text[len]) len++;
    printf("count: %zu 'e' and %zu ' ' in %zu bytes\n",
           count_byte((const uint8_t *)text, len, 'e'),
           count_byte((const uint8_t *)text, len, ' '), len);

    uint8_t rgb[48], gray[16];
    for (int i = 0; i < 16; i++) { rgb[3*i] = 255; rgb[3*i+1] = i * 16; rgb[3*i+2] = 0; }
    rgb_to_gray(gray, rgb, 16);
    printf("gray:  %u %u %u %u\n", gray[0], gray[1], gray[8], gray[15]);

    int32_t m[16];
    for (int i = 0; i < 16; i++) m[i] = i;
    transpose4x4(m);
    printf("transposed rows: ");
    for (int r = 0; r < 4; r++) printf("[%d %d %d %d] ", m[4*r], m[4*r+1], m[4*r+2], m[4*r+3]);
    printf("\n");

    uint8_t bytes[16];
    for (int i = 0; i < 16; i++) bytes[i] = i * 3;
    reverse16(bytes);
    printf("reverse16: %u %u ... %u, max_u8: %u\n", bytes[0], bytes[1], bytes[15], max_u8(bytes));

    uint8_t x[16], y[16], z[16];
    for (int i = 0; i < 16; i++) { x[i] = 200; y[i] = i * 10; }
    sat_add_u8(z, x, y);
    printf("sat_add: %u %u %u %u\n", z[0], z[5], z[6], z[15]);
    return 0;
}
```

```console
$ $CC -O2 neon_main.c neon.S -o neon && $RUN ./neon
vadd:  0 101 ... 1010
dot:   14000
count: 6 'e' and 11 ' ' in 57 bytes
gray:  76 86 151 217
transposed rows: [0 4 8 12] [1 5 9 13] [2 6 10 14] [3 7 11 15] 
reverse16: 45 42 ... 0, max_u8: 45
sat_add: 200 250 255 255
```

Notice the saturating add: 200 + 60 gives 255, not 4 (which a wrapping `add` would give).

### 18.8 NEON tips

- **Process the bulk with vectors and the remainder with scalar code** (as `vadd_f32` and `count_byte` do), or pad your buffers.
- Use **several accumulators** to hide instruction latency: `fmla` has a latency of about 4 cycles, but a core can start 2–4 of them each cycle.
- **Horizontal operations are slow.** Do them once, after the loop, not inside it.
- The registers `v8`–`v15` are callee-saved (low 64 bits). Prefer `v0`–`v7` and `v16`–`v31` in leaf functions so you don't need to save anything.
- Optional extensions worth knowing: **dot product** (`sdot`/`udot`, FEAT_DotProd), **AES/SHA** (`aese`, `sha256h`), **PMULL** (carry-less multiply for CRC/GCM), **FP16** and **BF16** arithmetic, **I8MM** (`smmla`).

---

## 19. SVE and SVE2

### 19.1 Vector-length agnostic programming

The **Scalable Vector Extension** does not fix the vector width. Hardware chooses any multiple of 128 bits from **128 up to 2048 bits**. Examples: 128 bits on many Armv9 phone cores and Graviton 4, 256 bits on Graviton 3, 512 bits on Fujitsu A64FX. *The same binary* runs correctly on all of them. You write loops that ask the hardware how many elements fit, instead of assuming 4.

SVE adds:

| Registers | Description |
|---|---|
| `z0`–`z31` | scalable vectors; the low 128 bits of `z0` are `v0` |
| `p0`–`p15` | **predicate** registers: one bit per byte lane, selecting active lanes |
| `ffr` | first-fault register (for speculative loads such as safe `strlen`) |

SVE2 (mandatory in Armv9) adds most NEON-style integer and DSP operations in scalable form. **SME** (Armv9.2) adds a streaming mode and a 2-D `za` matrix register for outer products. It is mainly used through libraries and compilers.

### 19.2 Key instructions

```asm
    cntw    x0                      // number of 32-bit lanes (VL/32); cntb/cnth/cntd too
    rdvl    x0, #1                  // vector length in bytes
    ptrue   p0.s                    // all lanes active
    whilelo p0.s, x1, x2            // lane i active while x1 + i < x2 (unsigned)
    ld1w    {z0.s}, p0/z, [x0, x1, lsl #2]  // load active lanes; /z = zero inactive lanes
    st1w    {z0.s}, p0, [x0, x1, lsl #2]    // store active lanes only
    ld1sw   {z1.d}, p0/z, [x0, x1, lsl #2]  // load int32, sign-extend into 64-bit lanes
    fadd    z0.s, z0.s, z1.s        // unpredicated: all lanes
    fadd    z0.s, p0/m, z0.s, z1.s  // predicated: /m = merge (inactive lanes keep z0)
    fmla    z0.s, p0/m, z1.s, z2.s  // z0 += z1 * z2 on active lanes
    incw    x1                      // x1 += number of 32-bit lanes
    uaddv   d0, p0, z0.d            // horizontal sum into a scalar
    faddv   s0, p0, z0.s
    b.first label                   // branch if the first lane of the last predicate result is active
    b.any   label                   // (alias of b.ne) any lane active
    b.none  label                   // (alias of b.eq) no lane active
```

`whilelo` is the heart of SVE loops. It builds a predicate that covers the remaining elements, so **there is no scalar tail loop**. The last iteration simply runs with fewer active lanes.

### 19.3 Demo: vector-length agnostic loops

```asm
// file: sve.S
    .arch   armv8.2-a+sve
    .text
    .global sve_add_f32, sve_sum_i32, sve_lanes_f32, sve_saxpy

// size_t sve_lanes_f32(void): how many floats fit in one vector
sve_lanes_f32:
    cntw    x0
    ret

// void sve_add_f32(float *dst, const float *a, const float *b, size_t n)
sve_add_f32:
    mov     x4, #0                              // i = 0
    whilelo p0.s, x4, x3                        // active lanes: i + k < n
    b.none  2f
1:  ld1w    {z0.s}, p0/z, [x1, x4, lsl #2]
    ld1w    {z1.s}, p0/z, [x2, x4, lsl #2]
    fadd    z0.s, z0.s, z1.s
    st1w    {z0.s}, p0, [x0, x4, lsl #2]
    incw    x4                                  // i += lanes
    whilelo p0.s, x4, x3
    b.first 1b                                  // more elements left?
2:  ret

// int64_t sve_sum_i32(const int32_t *a, size_t n)  — 64-bit lanes avoid overflow
sve_sum_i32:
    mov     x2, #0
    mov     z0.d, #0                            // accumulators
    whilelo p0.d, x2, x1
    b.none  2f
1:  ld1sw   {z1.d}, p0/z, [x0, x2, lsl #2]      // int32 → int64 lanes
    add     z0.d, p0/m, z0.d, z1.d
    incd    x2
    whilelo p0.d, x2, x1
    b.first 1b
2:  ptrue   p1.d
    uaddv   d0, p1, z0.d                        // sum all lanes
    fmov    x0, d0
    ret

// void sve_saxpy(float a, const float *x, float *y, size_t n): y = a*x + y
sve_saxpy:
    mov     x3, #0
    whilelo p0.s, x3, x2
    b.none  2f
    mov     z2.s, s0                            // broadcast a (alias of dup)
1:  ld1w    {z0.s}, p0/z, [x0, x3, lsl #2]
    ld1w    {z1.s}, p0/z, [x1, x3, lsl #2]
    fmla    z1.s, p0/m, z0.s, z2.s              // y += x * a
    st1w    {z1.s}, p0, [x1, x3, lsl #2]
    incw    x3
    whilelo p0.s, x3, x2
    b.first 1b
2:  ret
```

```c
// file: sve_main.c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

size_t sve_lanes_f32(void);
void sve_add_f32(float *, const float *, const float *, size_t);
int64_t sve_sum_i32(const int32_t *, size_t);
void sve_saxpy(float, const float *, float *, size_t);

int main(void) {
    enum { N = 37 };                 /* deliberately not a multiple of any VL */
    float a[N], b[N], c[N + 1];
    c[N] = -1;                       /* sentinel: must not be overwritten */
    int32_t ints[N];
    for (int i = 0; i < N; i++) { a[i] = i; b[i] = 0.5f; ints[i] = 100000000; }

    printf("vector length: %zu floats (%zu bits)\n", sve_lanes_f32(), sve_lanes_f32() * 32);
    sve_add_f32(c, a, b, N);
    printf("add:   c[0]=%g c[36]=%g sentinel=%g\n", c[0], c[36], c[N]);
    printf("sum:   %lld\n", (long long)sve_sum_i32(ints, N));
    sve_saxpy(2.0f, a, b, N);
    printf("saxpy: b[1]=%g b[36]=%g\n", b[1], b[36]);
    return 0;
}
```

The same binary runs at three different vector lengths. QEMU's `sve-default-vector-length` option takes the length in bytes:

```console
$ $CC -O2 sve_main.c sve.S -o sve_demo
$ $RUN -cpu max,sve-default-vector-length=16 ./sve_demo
vector length: 4 floats (128 bits)
add:   c[0]=0.5 c[36]=36.5 sentinel=-1
sum:   3700000000
saxpy: b[1]=2.5 b[36]=72.5
$ $RUN -cpu max,sve-default-vector-length=32 ./sve_demo
vector length: 8 floats (256 bits)
add:   c[0]=0.5 c[36]=36.5 sentinel=-1
sum:   3700000000
saxpy: b[1]=2.5 b[36]=72.5
$ $RUN -cpu max,sve-default-vector-length=64 ./sve_demo
vector length: 16 floats (512 bits)
add:   c[0]=0.5 c[36]=36.5 sentinel=-1
sum:   3700000000
saxpy: b[1]=2.5 b[36]=72.5
```

> **Native hardware:** on a real CPU you cannot choose the vector length freely. Linux lets a process *reduce* it with `prctl(PR_SVE_SET_VL, …)`. A CPU without SVE (Raspberry Pi 4/5, Apple M1–M3) raises `SIGILL` on the first SVE instruction. Check `getauxval(AT_HWCAP) & HWCAP_SVE` first ([Chapter 29](#29-system-programming-and-exception-levels)). Apple M4 supports SME (streaming SVE) but not plain SVE.

### 19.4 More SVE features

- **Gather/scatter:** `ld1w {z0.s}, p0/z, [x0, z1.s, uxtw #2]` loads from `x0 + z1[i]*4` for each lane.
- **First-faulting loads** (`ldff1b`) plus `rdffr` make it safe to read past the end of a string: the load stops at the first lane that would fault instead of crashing. This is how vectorized `strlen` works with SVE.
- **Predicate logic:** `and p0.b, p1/z, p2.b, p3.b`, `brka`/`brkb` (break after/before the first true lane), `pfirst`, `pnext`.
- **Compares produce predicates:** `cmpeq p1.b, p0/z, z0.b, #0`.
- **SVE2:** `histcnt`, `match`, saturating and rounding arithmetic, bit permutation (`bdep`/`bext`, optional), complex arithmetic.

From C, use the ACLE intrinsics in `<arm_sve.h>` (`svld1_f32`, `svwhilelt_b32`, …) or let the compiler auto-vectorize with `-march=armv9-a -O3`.

---

# Part V — Advanced Topics

## 20. Atomics and the Memory Model

### 20.1 A weakly ordered machine

ARM uses a **weakly ordered** memory model. Without barriers, the CPU may make loads and stores to *different* addresses visible to other cores in a different order from the program order. A single core always sees its own accesses in program order, so single-threaded code is unaffected. Multithreaded code must use **acquire/release** instructions or **barriers** to publish data safely.

The classic bug:

```
Thread A                    Thread B
str  data, [x0]             ldr  flag, [x1]     // sees flag == 1 ...
str  #1, [x1]   (flag)      ldr  data, [x0]     // ... but may still see old data!
```

The fix is to make the flag store a **release** (`stlr`) and the flag load an **acquire** (`ldar`):

```
Thread A                    Thread B
str  data, [x0]             ldar flag, [x1]     // acquire: later loads can't move before it
stlr #1, [x1]               ldr  data, [x0]     // guaranteed to see the new data
```

### 20.2 Ordering instructions

| Instruction | Meaning |
|---|---|
| `ldar` / `ldarb` / `ldarh` | **load-acquire**: no later memory access can be performed before it |
| `ldapr` (ARMv8.3) | load-acquire, RCpc: slightly weaker, matches C++ `memory_order_acquire`, can be faster |
| `stlr` / `stlrb` / `stlrh` | **store-release**: all earlier accesses are visible before it |
| `dmb ish` | data memory barrier: full ordering for the inner-shareable domain (all CPUs) |
| `dmb ishld` | orders earlier *loads* against later loads and stores |
| `dmb ishst` | orders earlier *stores* against later stores |
| `dsb sy` | data synchronization barrier: wait until memory accesses *complete* (needed for device/cache/TLB maintenance) |
| `isb` | instruction synchronization barrier: flush the pipeline (after changing system registers or code) |

How C11/C++11 atomics map to instructions:

| C/C++ operation | ARMv8.0 | With LSE (ARMv8.1+) |
|---|---|---|
| `load(relaxed)` | `ldr` | `ldr` |
| `load(acquire)` | `ldar` (or `ldapr`) | same |
| `load(seq_cst)` | `ldar` | `ldar` |
| `store(relaxed)` | `str` | `str` |
| `store(release / seq_cst)` | `stlr` | `stlr` |
| `fetch_add(seq_cst)` | `ldaxr` / `add` / `stlxr` loop | `ldaddal` |
| `compare_exchange` | `ldaxr` / `cmp` / `stlxr` loop | `casal` |
| `exchange` | `ldaxr` / `stlxr` loop | `swpal` |
| `atomic_thread_fence(seq_cst)` | `dmb ish` | `dmb ish` |

### 20.3 Exclusive loads and stores (LL/SC)

Base ARMv8.0 implements atomic read-modify-write with a **load-exclusive / store-exclusive** pair:

```asm
// atomic_add(long *p, long v) — returns the new value
1:  ldxr    x2, [x0]            // load and "mark" the address for exclusive access
    add     x2, x2, x1
    stxr    w3, x2, [x0]        // store only if nobody wrote it since; w3 = 0 on success
    cbnz    w3, 1b              // lost the reservation: retry
    mov     x0, x2
```

Rules:

- Keep the code between `ldxr` and `stxr` short, with no other loads/stores or calls in between. Otherwise the reservation may be lost every time, and the loop never finishes.
- The status register (`w3`) must be different from the data and address registers.
- `ldaxr`/`stlxr` add acquire/release semantics.
- `clrex` clears the reservation (used when you decide not to store).
- `ldxp`/`stxp` work on a pair of registers (128 bits).

### 20.4 LSE atomics (ARMv8.1)

LL/SC loops scale badly when many cores fight over the same cache line. **Large System Extensions** add single-instruction atomics that the memory system can perform near the data:

```asm
    ldadd   x1, x2, [x0]        // x2 = *x0; *x0 += x1    (atomically)
    ldaddal x1, x2, [x0]        // ... with acquire + release
    stadd   x1, [x0]            // *x0 += x1, result not needed (alias: ldadd with xzr)
    ldclr   x1, x2, [x0]        // *x0 &= ~x1
    ldset   x1, x2, [x0]        // *x0 |= x1
    ldeor   x1, x2, [x0]        // *x0 ^= x1
    ldsmax  x1, x2, [x0]        // *x0 = max(*x0, x1) signed; ldumax/ldsmin/ldumin too
    swp     x1, x2, [x0]        // x2 = *x0; *x0 = x1
    cas     x1, x2, [x0]        // if (*x0 == x1) *x0 = x2;  x1 = old value
    casal   x1, x2, [x0]        // compare-and-swap, acquire + release
    casp    x2, x3, x4, x5, [x0] // 128-bit compare-and-swap on register pairs
```

Ordering suffixes: none = relaxed, `a` = acquire, `l` = release, `al` = both. Size suffixes `b` and `h` work for bytes and halfwords (`ldaddalb`).

Compilers emit LL/SC loops for plain `-march=armv8-a`, LSE instructions with `-march=armv8.1-a` or later, and with **`-moutline-atomics`** (the GCC default on Linux since GCC 10) they call small helper functions that pick LSE at runtime.

### 20.5 Demo: counters and a spinlock

```asm
// file: atomics.S
    .arch   armv8.1-a                   // allow LSE instructions in this file
    .text
    .global add_llsc, add_lse, cas_lse, spin_lock, spin_unlock

// long add_llsc(long *p, long v): atomic *p += v with LL/SC, returns new value
add_llsc:
1:  ldaxr   x2, [x0]
    add     x2, x2, x1
    stlxr   w3, x2, [x0]
    cbnz    w3, 1b
    mov     x0, x2
    ret

// long add_lse(long *p, long v): same with one LSE instruction
add_lse:
    ldaddal x1, x2, [x0]                // x2 = old value
    add     x0, x2, x1                  // return the new value
    ret

// int cas_lse(long *p, long expected, long desired): 1 if swapped
cas_lse:
    mov     x3, x1
    casal   x1, x2, [x0]                // x1 = value that was in memory
    cmp     x1, x3
    cset    w0, eq
    ret

// void spin_lock(int *lock)  — test-and-test-and-set with WFE
spin_lock:
    mov     w2, #1
    sevl                                // make the first wfe fall through
1:  wfe                                 // wait for an event (low power)
2:  ldaxr   w1, [x0]
    cbnz    w1, 1b                      // still held: wait again
    stxr    w1, w2, [x0]                // try to take it
    cbnz    w1, 2b
    ret

// void spin_unlock(int *lock)
spin_unlock:
    stlr    wzr, [x0]                   // release store; also wakes wfe waiters
    ret
```

```c
// file: atomics_main.c
#include <pthread.h>
#include <stdio.h>

long add_llsc(long *, long), add_lse(long *, long);
int cas_lse(long *, long, long);
void spin_lock(int *), spin_unlock(int *);

enum { THREADS = 4, ITERS = 100000 };
static long c_llsc, c_lse, c_locked;
static int lock;

static void *worker(void *arg) {
    (void)arg;
    for (int i = 0; i < ITERS; i++) {
        add_llsc(&c_llsc, 1);
        add_lse(&c_lse, 1);
        spin_lock(&lock);
        c_locked++;                       /* plain increment, protected by the lock */
        spin_unlock(&lock);
    }
    return NULL;
}

int main(void) {
    pthread_t t[THREADS];
    for (int i = 0; i < THREADS; i++) pthread_create(&t[i], NULL, worker, NULL);
    for (int i = 0; i < THREADS; i++) pthread_join(t[i], NULL);
    printf("LL/SC counter: %ld\nLSE counter:   %ld\nlocked:        %ld\n",
           c_llsc, c_lse, c_locked);

    long v = 5;
    int ok1 = cas_lse(&v, 5, 9);          /* succeeds: v becomes 9 */
    int ok2 = cas_lse(&v, 5, 7);          /* fails: v is 9, not 5 */
    printf("cas: %d %d -> v=%ld\n", ok1, ok2, v);
    return 0;
}
```

```console
$ $CC -O2 -pthread atomics_main.c atomics.S -o atomics && $RUN ./atomics
LL/SC counter: 400000
LSE counter:   400000
locked:        400000
cas: 1 0 -> v=9
```

### 20.6 What the compiler generates for C11 atomics

```c
// file: c11atomic.c
#include <stdatomic.h>
long fetch_add(_Atomic long *p) { return atomic_fetch_add(p, 1); }
long load_acq(_Atomic long *p)  { return atomic_load_explicit(p, memory_order_acquire); }
void store_rel(_Atomic long *p, long v) { atomic_store_explicit(p, v, memory_order_release); }
```

```console
$ $CC -O2 -march=armv8-a -mno-outline-atomics -S -o - c11atomic.c | grep -E '^\s+[a-z]' | grep -vE '^\s+\.'
	mov	x1, x0
	ldaxr	x0, [x1]
	add	x2, x0, 1
	stlxr	w3, x2, [x1]
	cbnz	w3, .L3
	ret
	ldar	x0, [x0]
	ret
	stlr	x1, [x0]
	ret
$ $CC -O2 -march=armv8.1-a -S -o - c11atomic.c | grep -E '^\s+[a-z]' | grep -vE '^\s+\.'
	mov	x1, x0
	mov	x0, 1
	ldaddal	x0, x0, [x1]
	ret
	ldar	x0, [x0]
	ret
	stlr	x1, [x0]
	ret
```

---

## 21. Inline Assembly in C

GCC and Clang support the same **extended asm** syntax:

```c
__asm__ [volatile] ( "template"
                     : output operands
                     : input operands
                     : clobbers );
```

### 21.1 Operands and constraints

| Constraint | Meaning |
|---|---|
| `r` | any general-purpose register |
| `w` | any FP/SIMD register |
| `x` | FP/SIMD register `v0`–`v15` (for "by element" operands) |
| `m` | memory operand (any addressing mode) |
| `Q` | memory addressed by a single base register, as exclusives need (`[x0]`) |
| `I` | immediate valid for `add` (0–4095, optionally ×4096) |
| `J` | immediate valid for `sub` |
| `K` / `L` | 32-bit / 64-bit logical (bitmask) immediate |
| `M` / `N` | 32-bit / 64-bit `mov` immediate |
| `Z` | the constant 0, printed as `xzr`/`wzr` with `%x`/`%w` |
| `=` | output (write-only) |
| `+` | input *and* output |
| `&` | early clobber: written before all inputs are read, so it must not share a register with an input |

Operand **modifiers** pick the register name for an operand:

| Modifier | Prints | Example |
|---|---|---|
| `%w0` | 32-bit GPR name | `w3` |
| `%x0` | 64-bit GPR name | `x3` |
| `%s0`, `%d0`, `%q0` | FP register as single / double / quad | `s5`, `d5`, `q5` |
| `%b0`, `%h0` | FP register as byte / half | `b5`, `h5` |

Without a modifier, a `long` operand prints as `x3` and an `int` operand as `w3`. With `w` constraints, the default is `v5`.

**Clobbers** tell the compiler what else the asm changes:

| Clobber | Meaning |
|---|---|
| `"cc"` | the flags (NZCV) |
| `"memory"` | reads or writes memory not listed as an operand; also acts as a compiler barrier |
| `"x9"`, `"v0"` … | a specific register is overwritten |

`volatile` stops the compiler from deleting or moving the asm. Use it for anything with side effects (system registers, I/O, barriers, syscalls).

### 21.2 Demo: inline assembly techniques

```c
// file: inline.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* 1. Simple input and output */
static inline uint64_t add3(uint64_t a, uint64_t b, uint64_t c) {
    uint64_t r;
    __asm__("add %0, %1, %2\n\t"
            "add %0, %0, %3"
            : "=&r"(r)                 /* early clobber: written before %3 is read */
            : "r"(a), "r"(b), "r"(c));
    return r;
}

/* 2. Named operands and the w modifier */
static inline uint32_t bitrev32(uint32_t x) {
    uint32_t r;
    __asm__("rbit %w[out], %w[in]" : [out] "=r"(r) : [in] "r"(x));
    return r;
}

/* 3. Read-modify-write operand, immediate constraint, flags clobbered */
static inline long add_sat_100(long x) {
    __asm__("adds %0, %0, %1\n\t"
            "csel %0, %0, %2, vc"      /* on signed overflow use the fallback */
            : "+r"(x)
            : "I"(100), "r"(INT64_MAX)
            : "cc");
    return x;
}

/* 4. Reading system registers (volatile: the value changes over time) */
static inline uint64_t read_cntvct(void) {
    uint64_t v;
    __asm__ volatile("isb\n\tmrs %0, cntvct_el0" : "=r"(v));
    return v;
}
static inline uint64_t read_cntfrq(void) {
    uint64_t v;
    __asm__ volatile("mrs %0, cntfrq_el0" : "=r"(v));
    return v;
}

/* 5. A raw system call: bind variables to specific registers */
static long raw_write(int fd, const void *buf, unsigned long len) {
    register long x0 __asm__("x0") = fd;
    register long x1 __asm__("x1") = (long)buf;
    register long x2 __asm__("x2") = len;
    register long x8 __asm__("x8") = 64;          /* __NR_write */
    __asm__ volatile("svc #0"
                     : "+r"(x0)
                     : "r"(x1), "r"(x2), "r"(x8)
                     : "memory");
    return x0;
}

/* 6. Memory operand with the Q constraint and LSE */
static inline long atomic_fetch_add_lse(long *p, long v) {
    long old;
    __asm__ volatile(".arch_extension lse\n\t"
                     "ldaddal %2, %0, %1"
                     : "=r"(old), "+Q"(*p)
                     : "r"(v)
                     : "memory");
    return old;
}

/* 7. FP/SIMD registers: the w constraint and the %s modifier */
static inline float fma_asm(float a, float b, float c) {
    float r;
    __asm__("fmadd %s0, %s1, %s2, %s3" : "=w"(r) : "w"(a), "w"(b), "w"(c));
    return r;
}

/* 8. asm goto: branch to a C label from assembly */
static int is_negative(long x) {
    __asm__ goto("tbnz %0, #63, %l[neg]" : : "r"(x) : : neg);
    return 0;
neg:
    return 1;
}

/* 9. A compiler barrier and a CPU barrier */
#define compiler_barrier() __asm__ volatile("" ::: "memory")
#define full_barrier()     __asm__ volatile("dmb ish" ::: "memory")

int main(void) {
    printf("add3          = %lu\n", (unsigned long)add3(1, 2, 3));
    printf("bitrev32(1)   = 0x%08x\n", bitrev32(1));
    printf("add_sat_100   = %ld, %ld\n", add_sat_100(5), add_sat_100(INT64_MAX - 50));
    uint64_t t0 = read_cntvct(), t1 = read_cntvct();
    printf("counter runs  = %s, frequency > 0: %s\n", t1 >= t0 ? "yes" : "no",
           read_cntfrq() > 0 ? "yes" : "no");
    const char msg[] = "raw_write says hi\n";
    fflush(stdout);              /* flush printf's buffer before bypassing it */
    long n = raw_write(1, msg, strlen(msg));
    printf("raw_write returned %ld\n", n);
    long counter = 40;
    long old = atomic_fetch_add_lse(&counter, 2);
    printf("fetch_add: old=%ld new=%ld\n", old, counter);
    printf("fma_asm       = %g\n", fma_asm(2.0f, 3.0f, 1.0f));
    printf("is_negative   = %d %d\n", is_negative(-7), is_negative(7));
    compiler_barrier();
    full_barrier();
    return 0;
}
```

```console
$ $CC -O2 inline.c -o inline && $RUN ./inline
add3          = 6
bitrev32(1)   = 0x80000000
add_sat_100   = 105, 9223372036854775807
counter runs  = yes, frequency > 0: yes
raw_write says hi
raw_write returned 18
fetch_add: old=40 new=42
fma_asm       = 7
is_negative   = 1 0
$ $CLANG -O2 inline.c -o inline_clang && $RUN ./inline_clang
add3          = 6
bitrev32(1)   = 0x80000000
add_sat_100   = 105, 9223372036854775807
counter runs  = yes, frequency > 0: yes
raw_write says hi
raw_write returned 18
fetch_add: old=40 new=42
fma_asm       = 7
is_negative   = 1 0
```

The `fflush(stdout)` before `raw_write` matters. When stdout is a pipe or a file, `printf` collects output in a buffer inside libc, while `raw_write` goes straight to the kernel. Without the flush, "raw_write says hi" would appear *before* the earlier `printf` lines.

### 21.3 Inline assembly pitfalls

1. **Missing early clobber.** In `add3`, without `&` the compiler may put `r` in the same register as `c`. The first `add` would then destroy `c` before the second reads it.
2. **Missing `"memory"`.** If the asm reads or writes memory through a pointer passed in a register, the compiler doesn't know, and may keep stale values in registers. Either list the memory as an operand (`"+Q"(*p)`, `"m"(*p)`) or add the `"memory"` clobber.
3. **Missing `"cc"`.** Any `adds`, `cmp`, `tst` changes the flags. Always declare it, so the compiler never keeps a comparison result live across your asm.
4. **Missing `volatile`.** An asm with outputs that are never used can be deleted entirely. An asm without inputs can be hoisted out of loops.
5. **Wrong size.** An `int` operand prints as `w3`. If you write `%0` in an instruction that needs an `x` register, use `%x0`. Mismatches produce assembler errors or, worse, silent truncation.
6. **Calling functions from inline asm.** Don't. The compiler doesn't know that `x30`, `x0`–`x18` and the vector registers get clobbered, and the stack may not be set up the way you expect.
7. **Prefer intrinsics** (next chapter) when they exist. The compiler can schedule them and allocate registers better.

---

## 22. Intrinsics

Intrinsics are C functions that map (almost) directly to instructions. The compiler handles register allocation, scheduling, and the calling convention, so they are usually the best way to use special instructions from C.

### 22.1 Headers

| Header | Contents |
|---|---|
| `<arm_acle.h>` | Arm C Language Extensions: `__clz`, `__rbit`, `__rev`, CRC32 (`__crc32b`…), `__yield`, `__dmb`, random numbers (`__rndr`), memory tagging, `__arm_rsr64("cntvct_el0")` (read a system register) |
| `<arm_neon.h>` | NEON: types like `float32x4_t`, functions like `vaddq_f32`, `vld1q_u8`, `vaddvq_u32` |
| `<arm_sve.h>` | SVE: `svfloat32_t`, `svld1_f32`, `svwhilelt_b32`, `svcntw` |
| `<arm_sme.h>` | SME streaming and ZA intrinsics |

Feature macros tell you what the target supports at compile time: `__ARM_NEON`, `__ARM_FEATURE_CRC32`, `__ARM_FEATURE_SVE`, `__ARM_FEATURE_ATOMICS` (LSE), `__ARM_FEATURE_DOTPROD`, `__ARM_FEATURE_SME`.

NEON intrinsic naming: `v` + operation + `q` (if 128-bit) + `_` + element type. `vaddq_f32` = add, 128-bit, float32. `vmlal_u8` = multiply-accumulate long, 64-bit inputs, uint8. `vaddvq_u32` = add across vector.

### 22.2 Demo: CRC32 and a NEON dot product with intrinsics

```c
// file: intrinsics.c
#include <arm_acle.h>
#include <arm_neon.h>
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* Standard CRC-32 (zlib, PNG, Ethernet) using the crc32b/crc32x instructions */
static uint32_t crc32_hw(const uint8_t *p, size_t n) {
    uint32_t crc = 0xffffffff;
    while (n >= 8) {
        uint64_t v;
        memcpy(&v, p, 8);
        crc = __crc32d(crc, v);
        p += 8; n -= 8;
    }
    while (n--) crc = __crc32b(crc, *p++);
    return ~crc;
}

/* Dot product of floats, 8 per iteration, two accumulators */
static float dot(const float *a, const float *b, size_t n) {
    float32x4_t acc0 = vdupq_n_f32(0), acc1 = vdupq_n_f32(0);
    size_t i = 0;
    for (; i + 8 <= n; i += 8) {
        acc0 = vfmaq_f32(acc0, vld1q_f32(a + i), vld1q_f32(b + i));
        acc1 = vfmaq_f32(acc1, vld1q_f32(a + i + 4), vld1q_f32(b + i + 4));
    }
    float sum = vaddvq_f32(vaddq_f32(acc0, acc1));
    for (; i < n; i++) sum += a[i] * b[i];
    return sum;
}

int main(void) {
    const char *s = "123456789";
    printf("crc32(\"%s\") = 0x%08x\n", s, crc32_hw((const uint8_t *)s, strlen(s)));
    printf("clz(1)=%u  rbit(1)=0x%08x  rev(0x11223344)=0x%08x\n",
           __clz(1), __rbit(1), __rev(0x11223344));
    float a[20], b[20];
    for (int i = 0; i < 20; i++) { a[i] = i; b[i] = 2; }
    printf("dot = %g\n", dot(a, b, 20));
    return 0;
}
```

```console
$ $CC -O2 -march=armv8-a+crc intrinsics.c -o intrinsics && $RUN ./intrinsics
crc32("123456789") = 0xcbf43926
clz(1)=31  rbit(1)=0x80000000  rev(0x11223344)=0x44332211
dot = 380
```

`0xcbf43926` is the standard CRC-32 check value for `"123456789"`, so the hardware instruction matches zlib exactly.

Let's confirm that the compiler really emitted the special instructions:

```console
$ $CC -O2 -march=armv8-a+crc -c intrinsics.c -o intrinsics.o && $OBJDUMP -d intrinsics.o | grep -oE '\s(crc32[a-z]+|fmla|faddp|rbit|clz|rev)\s' | sort | uniq -c
      1 	crc32b	
      1 	crc32x	
      2 	faddp	
      4 	fmla	
```

There are four `fmla` instructions because GCC unrolled the loop. `__clz(1)`, `__rbit(1)` and `__rev(...)` were computed at compile time because their arguments are constants. That is one more advantage of intrinsics over inline assembly.

---

## 23. Reading Compiler Output

Reading what the compiler generates is the fastest way to learn idiomatic A64, and to check what your C code really costs.

### 23.1 Getting assembly from the compiler

```sh
$CC -O2 -S file.c -o file.s          # GCC: assembly listing
$CLANG -O2 -S file.c -o file.s       # Clang
$CC -O2 -S -fverbose-asm file.c      # with comments naming C variables
$CC -O2 -g -c file.c && $OBJDUMP -dS file.o   # disassembly mixed with source
```

The output is full of directives (`.cfi_*`, `.size`, `.type`, …). In this chapter a `grep` removes them, keeping labels and instructions. [Compiler Explorer](https://godbolt.org) does the same in a browser. Choose "ARM64 gcc" or "armv8-a clang".

Note that GCC prints immediates without `#` (`add x0, x0, 1`) and often uses the old branch spelling without a dot (`ble`, `bne`). Both forms assemble the same way.

### 23.2 Demo: common C patterns, compiled

```c
// file: patterns.c
int add(int a, int b) { return a + b; }
long max(long a, long b) { return a > b ? a : b; }
unsigned div10(unsigned x) { return x / 10; }
int mod8(int x) { return x % 8; }
long sum(const int *a, long n) {
    long s = 0;
    for (long i = 0; i < n; i++) s += a[i];
    return s;
}
int classify(int x) {
    switch (x) {
    case 0: return 11; case 1: return 22; case 2: return 37;
    case 3: return 41; case 4: return 59; case 5: return 63;
    default: return -1;
    }
}
extern int g;
int getg(void) { return g; }
struct P { long x, y; };
long dot2(struct P a, struct P b) { return a.x * b.x + a.y * b.y; }
```

```console
$ $CC -O2 -S -o - patterns.c | grep -vE '^\s+\.|^\.LF[BE]|^$'
add:
	add	w0, w0, w1
	ret
max:
	cmp	x1, x0
	csel	x0, x1, x0, ge
	ret
div10:
	mov	w1, 52429
	movk	w1, 0xcccc, lsl 16
	umull	x0, w0, w1
	lsr	x0, x0, 35
	ret
mod8:
	negs	w1, w0
	and	w0, w0, 7
	and	w1, w1, 7
	csneg	w0, w0, w1, mi
	ret
sum:
	cmp	x1, 0
	ble	.L9
	mov	x2, x0
	add	x1, x0, x1, lsl 2
	mov	x0, 0
.L8:
	ldrsw	x3, [x2], 4
	add	x0, x0, x3
	cmp	x2, x1
	bne	.L8
	ret
.L9:
	mov	x0, 0
	ret
classify:
	cmp	w0, 5
	bhi	.L13
	adrp	x1, .LANCHOR0
	add	x1, x1, :lo12:.LANCHOR0
	ldr	w0, [x1, w0, uxtw 2]
	ret
.L13:
	mov	w0, -1
	ret
getg:
	adrp	x0, g
	ldr	w0, [x0, #:lo12:g]
	ret
dot2:
	mul	x1, x1, x3
	madd	x0, x0, x2, x1
	ret
CSWTCH.7:
```

How to read each one:

| Function | What the compiler did |
|---|---|
| `add` | `int` arguments arrive in `w0`, `w1`; the result goes back in `w0`. |
| `max` | No branch: `cmp` + `csel`. |
| `div10` | **No `udiv`!** x / 10 = (x × 0xCCCCCCCD) >> 35. Multiplying by a "magic" reciprocal is much faster than dividing. |
| `mod8` | Signed `%` by a power of two needs care for negative numbers: `csneg` picks `x & 7` or `-((-x) & 7)` depending on the sign. |
| `sum` | The loop was turned into a **pointer that runs to an end pointer**, with a post-indexed `ldrsw`. The `n <= 0` check is done once, before the loop. |
| `classify` | The `switch` became a **lookup table** (`CSWTCH.7`, data in `.rodata`): bounds check with `bhi` (unsigned, so negatives are caught), then one indexed load. |
| `getg` | A global variable: `adrp` + `ldr :lo12:`. |
| `dot2` | Each 16-byte struct arrives in two registers: `a` in `x0`/`x1`, `b` in `x2`/`x3`. |

### 23.3 Clang does it differently

```c
// file: patterns2.c
long max(long a, long b) { return a > b ? a : b; }
extern int g;
int getg(void) { return g; }
```

```console
$ $CLANG -O2 -S -o - patterns2.c | grep -vE '^\s+\.|^\.Lfunc_end|^\s*//|^$'
max:                                    // @max
	cmp	x0, x1
	csel	x0, x0, x1, gt
	ret
getg:                                   // @getg
	adrp	x8, :got:g
	ldr	x8, [x8, :got_lo12:g]
	ldr	w0, [x8]
	ret
```

- Clang likes `x8`–`x15` for temporaries, and writes `#` and the dotted branch names.
- For the `extern` variable, Clang goes through the **GOT** (Global Offset Table, [Chapter 24](#24-linking-relocations-and-position-independent-code)). In a PIE executable `g` might live in a shared library, and only the GOT can reach it at any distance. GCC assumes `g` is in the executable itself and uses a direct PC-relative access. The linker relaxes or creates GOT entries as needed, so both work.

### 23.4 Optimization levels

```c
// file: olevels.c
int add(int a, int b) { return a + b; }
```

```console
$ $CC -O0 -S -o - olevels.c | grep -vE '^\s+\.|^\.LF[BE]|^$'
add:
	sub	sp, sp, #16
	str	w0, [sp, 12]
	str	w1, [sp, 8]
	ldr	w1, [sp, 12]
	ldr	w0, [sp, 8]
	add	w0, w1, w0
	add	sp, sp, 16
	ret
```

At `-O0` every variable lives in memory, so it can be inspected in a debugger. That makes `-O0` code a poor model for hand-written assembly. Read `-O2` output instead. `-Os` optimizes for size, and `-O3` adds aggressive vectorization and unrolling.

### 23.5 Idioms you will see in compiler output

| Idiom | Meaning |
|---|---|
| `mov w0, w0` | zero-extend 32 → 64 bits (a `uxtw`) |
| `sxtw x0, w0` | `int` → `long` |
| `and w0, w0, 255` | `(uint8_t)x` |
| `add x0, x0, x0, lsl 2` | `x * 5` |
| `lsl x1, x0, 4; sub x0, x1, x0` | `x * 15` |
| `asr w1, w0, 31` | `x < 0 ? -1 : 0` (the sign mask) |
| `cmp w0, 0; cset w0, ne` | `(bool)x` |
| `ubfx x0, x1, 3, 5` | `(x >> 3) & 31` |
| `umulh` / `smull` + `asr` | division by a constant |
| `adrp x0, .LC0; add x0, x0, :lo12:.LC0` | address of a string literal |
| `ldr q0, [x1]` … `stp q0, q1, [x0]` | inlined `memcpy` |
| `bl __stack_chk_fail` | stack protector check failed |
| `paciasp` / `autiasp`, `bti c` | pointer authentication / branch target identification ([Chapter 26](#26-security-features-pac-bti-and-mte)) |
| `hint #34` | `bti c` as shown by an old disassembler (hint-space encoding) |
| `bl __aarch64_ldadd8_acq_rel` | outlined atomics (`-moutline-atomics`), picks LSE at runtime |

---

## 24. Linking, Relocations, and Position-Independent Code

### 24.1 Why `adrp` exists

Modern executables and all shared libraries are **position-independent**: they can be loaded at any address. Code therefore refers to its own data **relative to the PC**. A single instruction can only reach ±1 MiB (`adr`), so A64 splits the address into two parts:

```
adrp x0, sym               // x0 = (PC & ~0xfff) + (page_delta << 12)   reach ±4 GiB
add  x0, x0, :lo12:sym     // x0 += sym & 0xfff
```

The assembler cannot know these values. It emits **relocations**, notes for the linker saying "patch this instruction with this part of the address of `sym`".

### 24.2 Relocation operators

| Operator | Used with | Meaning |
|---|---|---|
| `sym` (in `adrp`) | `adrp` | page of `sym` (`R_AARCH64_ADR_PREL_PG_HI21`) |
| `:lo12:sym` | `add`, `ldr`, `str` | low 12 bits of `sym`'s address |
| `:got:sym` | `adrp` | page of `sym`'s GOT entry |
| `:got_lo12:sym` | `ldr` | low 12 bits of the GOT entry's address |
| `:abs_g0:` … `:abs_g3:` | `movz`/`movk` | 16-bit pieces of an absolute address |
| `:tprel_hi12:` / `:tprel_lo12_nc:` | `add` | TLS offset (local-exec model) |
| `:tlsdesc:sym` | `adrp`, `ldr`, `add` | TLS descriptor (general-dynamic model) |
| `:pg_hi21_nc:` etc. | — | variants without overflow checks |

With `movz`/`movk` you can build an absolute address without a literal pool. That is useful in kernels and bare-metal code:

```asm
    movz    x0, #:abs_g3:sym
    movk    x0, #:abs_g2_nc:sym
    movk    x0, #:abs_g1_nc:sym
    movk    x0, #:abs_g0_nc:sym
```

### 24.3 The GOT and the PLT

- **GOT** (Global Offset Table): a table of addresses, filled in by the dynamic loader. Code reaches a symbol whose final address is unknown (in another shared object, or one that may be *interposed*) by loading its address from the GOT: `adrp x0, :got:sym` + `ldr x0, [x0, :got_lo12:sym]`.
- **PLT** (Procedure Linkage Table): small stubs for calling functions in other shared objects. You just write `bl printf`. The linker redirects the call to a PLT stub that jumps through the GOT, using `x16`/`x17`. This is why those registers are reserved as scratch for "intra-procedure calls".
- **Veneers**: if a `bl` target is further than ±128 MiB, the linker inserts a veneer, also using `x16`/`x17`.

### 24.4 Demo: a shared library written in assembly

In a shared library, an exported variable **may be interposed** (another module can define a symbol with the same name that wins). The library therefore may not access its own exported variable PC-relatively. Let's see the linker refuse it:

```asm
// file: libbad.S
    .data
    .global counter
counter: .quad 0
    .text
    .global bump
bump:
    adrp    x1, counter                 // direct access to an exported symbol
    ldr     x0, [x1, :lo12:counter]
    add     x0, x0, #1
    str     x0, [x1, :lo12:counter]
    ret
```

```console
$ $CC -shared -fPIC libbad.S -o libbad.so
<any>relocation R_AARCH64_ADR_PREL_PG_HI21 against symbol `counter' which may bind externally can not be used when making a shared object; recompile with -fPIC
<any>in function `bump':
(.text+0x0): dangerous relocation: unsupported relocation
collect2: error: ld returned 1 exit status
```

(`-fPIC` does not help here: it affects code that *GCC* generates, not hand-written assembly.) The obvious fixes are to go through the GOT, or to access a **hidden local alias** that "cannot be interposed". The library below tries both, and the demo shows that only one of them is correct:

```asm
// file: libgreet.S
    .data
    .balign 8
    .global greet_count                 // exported variable
    .type   greet_count, %object
    .size   greet_count, 8
greet_count:
    .set    .Lgreet_count_local, greet_count   // local alias for internal use
    .quad   0

    .text
    .global greet
    .type   greet, %function
// void greet(const char *name): printf("Hello, %s! (#%ld)\n", name, ++greet_count)
greet:
    stp     x29, x30, [sp, #-16]!
    mov     x29, sp
    adrp    x2, :got:greet_count        // through the GOT
    ldr     x2, [x2, :got_lo12:greet_count]  // x2 = &greet_count
    ldr     x3, [x2]
    add     x3, x3, #1
    str     x3, [x2]
    mov     x1, x0                      // name
    mov     x2, x3                      // count
    adrp    x0, fmt                     // local label: PC-relative is fine
    add     x0, x0, :lo12:fmt
    bl      printf                      // the linker routes this through the PLT
    ldp     x29, x30, [sp], #16
    ret
    .size   greet, . - greet

    .global greet_reset_alias, greet_reset
    .type   greet_reset_alias, %function
// void greet_reset_alias(void) — PC-relative through the local alias (a trap!)
greet_reset_alias:
    adrp    x0, .Lgreet_count_local
    str     xzr, [x0, :lo12:.Lgreet_count_local]
    ret
    .size   greet_reset_alias, . - greet_reset_alias

    .type   greet_reset, %function
// void greet_reset(void) — through the GOT, like greet
greet_reset:
    adrp    x0, :got:greet_count
    ldr     x0, [x0, :got_lo12:greet_count]
    str     xzr, [x0]
    ret
    .size   greet_reset, . - greet_reset

    .section .rodata
fmt: .asciz "Hello, %s! (#%ld)\n"
    .section .note.GNU-stack, "", %progbits
```

```c
// file: greet_main.c
#include <stdio.h>
extern long greet_count;
void greet(const char *), greet_reset_alias(void), greet_reset(void);
int main(void) {
    greet("Ada");
    greet("Linus");
    printf("main sees greet_count = %ld\n", greet_count);
    greet_reset_alias();
    greet("after alias reset");
    greet_reset();
    greet("after GOT reset");
    return 0;
}
```

```console
$ $CC -shared -fPIC libgreet.S -o libgreet.so
$ $CC greet_main.c -L. -lgreet -Wl,-rpath,'$ORIGIN' -o greet
$ $RUN ./greet
Hello, Ada! (#1)
Hello, Linus! (#2)
main sees greet_count = 2
Hello, after alias reset! (#3)
Hello, after GOT reset! (#1)
```

`-Wl,-rpath,'$ORIGIN'` tells the dynamic loader to look for `libgreet.so` in the executable's own directory.

The reset through the local alias **did nothing visible**. The reason is a **copy relocation**. `main` accesses `greet_count` with a direct PC-relative `adrp`/`ldr`, as GCC does for any `extern` variable in an executable. So the linker reserved space for `greet_count` *inside the executable* and asked the loader to copy the initial value there. From then on, the executable's copy is *the* `greet_count`: the library's GOT entry points to it, so `greet` and `main` agree. But the alias still refers to the library's original, now-orphaned copy.

```console
$ $READELF -W -r greet | grep COPY
0000000000420048  0000000a00000400 R_AARCH64_COPY         0000000000420048 greet_count + 0
```

Build `greet_main.c` with Clang instead, and the alias reset seems to work. Clang accesses `extern` variables through the GOT ([23.3](#233-clang-does-it-differently)), so no copy relocation is created. The library's behavior depends on how *someone else's executable* was compiled, which is exactly what makes this bug so dangerous.

**Rule:** in a shared library, access exported variables **only through the GOT**. Use direct PC-relative access for symbols that are not exported (`.hidden`, local labels, `static` data). Better still, don't export variables at all: export functions that access them.

### 24.5 Inspecting relocations and symbols

Addresses and symbol numbers depend on the toolchain version, so yours may differ slightly.

```console
$ $READELF -W --dyn-syms libgreet.so | grep -E 'greet|printf'
     7: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND printf@GLIBC_2.17 (2)
     8: 00000000000006a4    56 FUNC    GLOBAL DEFAULT   12 greet
     9: 00000000000006dc    12 FUNC    GLOBAL DEFAULT   12 greet_reset_alias
    10: 0000000000020020     8 OBJECT  GLOBAL DEFAULT   21 greet_count
    11: 00000000000006e8    16 FUNC    GLOBAL DEFAULT   12 greet_reset
$ $READELF -W -r libgreet.so | grep -oE 'R_AARCH64_[A-Z_]+ +[0-9a-f]+ [A-Za-z_]+' | LC_ALL=C sort
R_AARCH64_GLOB_DAT     0000000000000000 _ITM_deregisterTMCloneTable
R_AARCH64_GLOB_DAT     0000000000000000 _ITM_registerTMCloneTable
R_AARCH64_GLOB_DAT     0000000000000000 __cxa_finalize
R_AARCH64_GLOB_DAT     0000000000000000 __gmon_start__
R_AARCH64_GLOB_DAT     0000000000020020 greet_count
R_AARCH64_JUMP_SLOT    0000000000000000 __cxa_finalize
R_AARCH64_JUMP_SLOT    0000000000000000 __gmon_start__
R_AARCH64_JUMP_SLOT    0000000000000000 printf
```

The dynamic relocations show what the loader must patch at startup: a `JUMP_SLOT` for the PLT entry of `printf`, and `GLOB_DAT` for GOT entries, including the one for `greet_count` used by `greet`. (`__cxa_finalize`, `__gmon_start__` and the `_ITM_*` entries come from the C runtime's startup files.)

### 24.6 Thread-local storage

`tpidr_el0` holds the thread pointer. Thread-local variables are found at an offset from it:

```c
// file: tls.c
__thread int counter;
int bump(void) { return ++counter; }
```

```console
$ $CC -O2 -S -o - tls.c | grep -vE '^\s+\.|^\.LF[BE]|^$'
bump:
	mrs	x1, tpidr_el0
	add	x1, x1, #:tprel_hi12:.LANCHOR0, lsl #12
	add	x1, x1, #:tprel_lo12_nc:.LANCHOR0
	ldr	w0, [x1]
	add	w0, w0, 1
	str	w0, [x1]
	ret
counter:
```

In an executable (the *local-exec* model) the offset is a link-time constant. In a shared library (`-fPIC`) GCC uses *TLS descriptors*: a call through `:tlsdesc:` that returns the offset at runtime.

### 24.7 Linking without the C runtime

| Command | Result |
|---|---|
| `$CC prog.S` | dynamic PIE, with C runtime; you write `main` |
| `$CC -static prog.S` | static, with C runtime |
| `$CC -static-pie prog.S` | static and position-independent |
| `$CC -nostdlib -static prog.S` | no C runtime: you write `_start` |
| `$CC -nostartfiles prog.S` | libc linked, but your own `_start` (you must initialize libc yourself, so be careful) |
| `ld prog.o -o prog` | raw link; entry `_start`; static, non-PIE |
| `ld -T link.ld …` | custom memory layout with a linker script ([Chapter 29](#29-system-programming-and-exception-levels)) |

---

## 25. Debugging

### 25.1 GDB on ARM64

On native ARM64 Linux you run `gdb ./prog`. On x86 you run the program under QEMU with a **GDB server** (`-g port`) and connect a multi-architecture GDB to it:

```sh
qemu-aarch64 -L $SR -g 1234 ./prog &     # starts, then waits for the debugger
gdb-multiarch ./prog                     # Debian/Ubuntu; openSUSE's gdb supports aarch64 too
(gdb) target remote :1234
```

### 25.2 Essential GDB commands for assembly

| Command | Effect |
|---|---|
| `layout asm` / `layout regs` | TUI with disassembly and registers |
| `break _start`, `b *0x400100` | breakpoint at a symbol or address |
| `stepi` / `si` | execute one instruction (steps *into* `bl`) |
| `nexti` / `ni` | one instruction, stepping *over* `bl` |
| `info registers` / `i r x0 x1 sp pc` | show registers |
| `p/x $x0`, `p $w1`, `p $d0` | print one register (`p $v0` shows all lane views) |
| `p/t $cpsr` | flags (N Z C V are bits 31..28) |
| `x/8gx $sp` | examine memory: 8 giant (8-byte) words in hex |
| `x/s $x0` | a string at the address in `x0` |
| `x/10i $pc` | disassemble 10 instructions from the PC |
| `display/i $pc` | show the next instruction after every step |
| `set $x0 = 42` | change a register |
| `watch *(long *)0x...` | stop when memory changes |
| `finish` | run until the current function returns |
| `bt` | backtrace (uses the frame chain and CFI) |

### 25.3 Demo: a scripted debugging session

```asm
// file: dbg.S
    .global _start
_start:
    mov     x0, #5
    mov     x1, #7
    add     x2, x0, x1
    mul     x3, x2, x2
    mov     x0, x3
    mov     x8, #93
    svc     #0
```

`-g` makes the assembler emit line information for the `.S` file. GDB's `-batch` mode runs commands non-interactively:

```console
$ $CC -g -nostdlib -static dbg.S -o dbg
$ $RUN -g 23456 ./dbg & sleep 1; gdb -q -batch -ex 'file dbg' -ex 'target remote :23456' -ex 'break _start' -ex 'stepi 4' -ex 'info registers x0 x1 x2 x3' -ex 'x/3i $pc' -ex 'continue'; wait
_start () at dbg.S:4
4	    mov     x0, #5
Breakpoint 1 at 0x4000d4: file dbg.S, line 4.
8	    mov     x0, x3
x0             0x5                 5
x1             0x7                 7
x2             0xc                 12
x3             0x90                144
=> 0x4000e4 <_start+16>:	mov	x0, x3
   0x4000e8 <_start+20>:	mov	x8, #0x5d                  	// #93
   0x4000ec <_start+24>:	svc	#0x0
[Inferior 1 (process <any>) exited with code 0220]
```

The exit code is printed in octal: `0220` = 144 = 12². On a native machine, run the same commands as `gdb -q -batch -ex 'break _start' -ex 'run' ... ./dbg`.

### 25.4 Other tools

| Tool | Use |
|---|---|
| `qemu-aarch64 -strace ./prog` | trace system calls (like `strace`) |
| `qemu-aarch64 -d in_asm,cpu` | log every translated block and the CPU state (very verbose) |
| `strace ./prog` (native) | system calls |
| `$OBJDUMP -d -M no-aliases prog` | disassemble, showing the real instructions instead of aliases |
| `$OBJDUMP -dS prog` | interleave source (needs `-g`) |
| `$READELF -h -S -s -r prog` | headers, sections, symbols, relocations |
| `nm prog` | symbol list |
| `addr2line -e prog 0x4000e4` | address → source line |
| `valgrind` (native) | memory errors; supports arm64 |
| `perf record` / `perf annotate` (native) | profiling down to instructions |

```console
$ $CC -nostdlib -static hello_raw.S -o hello_raw && $RUN -strace ./hello_raw
<any> write(1,0x<any>,14)Hello, ARM64!
 = 14
<any> exit(0)
```

### 25.5 Common crashes and what they mean

| Symptom | Likely cause |
|---|---|
| `SIGSEGV` right after `ret` | `x30` was not saved/restored around a `bl`, or the stack was corrupted |
| `SIGSEGV` on `ldp/stp` with `sp` | `sp` not 16-byte aligned, or unbalanced push/pop |
| `SIGBUS` | misaligned exclusive/atomic access, or `sp` misaligned |
| `SIGILL` | instruction not supported by this CPU (SVE, LSE, PAC with FPAC …) or jumped into data |
| a callee-saved register is wrong after a call into your code | your function modified `x19`–`x28` or `d8`–`d15` without saving them |
| garbage in the upper half of a 64-bit argument | the C prototype says `int`, but you used `xN` without `sxtw` |
| works natively but output order differs in a pipe | mixing `printf` (buffered) with raw `write` syscalls |
| crash at the end of a `-nostdlib` program | `_start` returned instead of calling `exit` |

---

## 26. Security Features: PAC, BTI, and MTE

Armv8.3+ and Armv8.5+ added hardware defenses against memory-corruption exploits. Compilers use them automatically with the right flags. In hand-written assembly you add them yourself.

### 26.1 Pointer Authentication (PAC, ARMv8.3)

Virtual addresses use only 48 (or 52) bits. PAC stores a cryptographic **signature in the unused upper bits** of a pointer. The signature is computed from the pointer, a 64-bit *modifier* (usually `sp`), and a secret key held by the kernel. Before the pointer is used, it is *authenticated*. If anything changed, the pointer is made invalid (or, with FEAT_FPAC, the CPU faults immediately).

```asm
func:
    paciasp                     // sign x30 (LR) with key A, modifier sp
    stp     x29, x30, [sp, #-16]!
    // ... an overflow could overwrite the saved x30 here ...
    ldp     x29, x30, [sp], #16
    autiasp                     // verify; a corrupted x30 becomes a faulting address
    ret
// or, ARMv8.3 combined form:   retaa  (= autiasp + ret)
```

| Instruction | Meaning |
|---|---|
| `paciasp` / `pacibsp` | sign `x30` using key A/B, with `sp` as modifier |
| `autiasp` / `autibsp` | authenticate `x30` |
| `pacia x0, x1` / `autia x0, x1` | sign/authenticate any pointer with modifier `x1` |
| `pacda`, `autda` … | data-pointer keys |
| `xpaclri`, `xpaci x0` | strip the signature without checking |
| `retaa`, `braa`, `blraa` | authenticate and branch in one instruction |

`paciasp`, `autiasp` and `xpaclri` are encoded in the **hint space**. On CPUs without PAC they execute as `nop`, so PAC-protected binaries still run on older hardware, just unprotected.

### 26.2 Demo: PAC stops a return-address overwrite

The assembly simulates a stack buffer overflow. It overwrites the saved return address on the stack with the address of an "attacker" function.

```asm
// file: pac.S
    .text
    .global call_unprotected, call_protected

// void call_unprotected(void (*evil)(void))
call_unprotected:
    stp     x29, x30, [sp, #-16]!
    mov     x29, sp
    str     x0, [sp, #8]            // "overflow": overwrite the saved x30
    ldp     x29, x30, [sp], #16
    ret                             // returns into evil()

// void call_protected(void (*evil)(void))
call_protected:
    paciasp                         // sign the real return address
    stp     x29, x30, [sp, #-16]!
    mov     x29, sp
    str     x0, [sp, #8]            // same overwrite: but evil's address is unsigned
    ldp     x29, x30, [sp], #16
    autiasp                         // authentication fails
    ret
```

```c
// file: pac_main.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
void call_unprotected(void (*)(void)), call_protected(void (*)(void));
static void evil(void) { puts("hijacked: evil() is running!"); exit(42); }
int main(int argc, char **argv) {
    setvbuf(stdout, NULL, _IONBF, 0);
    if (argc > 1 && !strcmp(argv[1], "pac")) {
        puts("calling with PAC...");
        call_protected(evil);
    } else {
        puts("calling without PAC...");
        call_unprotected(evil);
    }
    puts("returned normally");
    return 0;
}
```

We run it on three emulated CPUs: one without PAC (Neoverse N1), one with PAC (Neoverse V1), and one with PAC + FPAC (QEMU's `max`):

```console
$ $CC -O2 pac_main.c pac.S -o pacdemo
$ ulimit -c 0; $RUN ./pacdemo; echo "status=$?"
calling without PAC...
hijacked: evil() is running!
status=42
$ ulimit -c 0; $RUN -cpu neoverse-n1 ./pacdemo pac; echo "status=$?"
calling with PAC...
hijacked: evil() is running!
status=42
$ ulimit -c 0; $RUN -cpu neoverse-v1 ./pacdemo pac; echo "status=$?"
calling with PAC...
qemu: uncaught target signal 11 (Segmentation fault) - core dumped
<any>Segmentation fault<any>
status=139
$ ulimit -c 0; $RUN -cpu max ./pacdemo pac; echo "status=$?"
calling with PAC...
qemu: uncaught target signal 4 (Illegal instruction) - core dumped
<any>Illegal instruction<any>
status=132
```

1. Without PAC instructions, the overwrite succeeds.
2. On a CPU without PAC, `paciasp`/`autiasp` are `nop`s, so the overwrite still succeeds. The binary runs, unprotected.
3. With PAC, `autiasp` turns the forged address into an invalid one, and `ret` faults (`SIGSEGV`).
4. With FPAC, `autiasp` itself faults (`SIGILL`).

GCC and Clang add PAC to every non-leaf function with `-mbranch-protection=pac-ret` or `=standard` (PAC + BTI). Many distributions enable it by default.

### 26.3 Branch Target Identification (BTI, ARMv8.5)

BTI stops attackers from jumping into the middle of functions (JOP/ROP gadgets). In pages marked as *guarded*, an **indirect** branch (`br`, `blr`) must land on a **landing pad** instruction, or the CPU raises an exception:

| Landing pad | Allows |
|---|---|
| `bti c` | indirect **calls** (`blr`), and `br x16`/`br x17` |
| `bti j` | indirect **jumps** (`br`) |
| `bti jc` | both |
| `paciasp` / `pacibsp` | act as `bti c` (so PAC-protected functions need no extra `bti`) |

Direct branches (`b`, `bl`) and returns (`ret`) are not checked. Like PAC, `bti` is a hint, so it is a `nop` on older CPUs.

The kernel or loader only enables BTI for a program whose **every object file** carries a `.note.gnu.property` note saying "BTI compatible". Compilers emit it with `-mbranch-protection=standard`. In assembly you must write it yourself. The C library and startup files must also be BTI-built. The following demo is freestanding, so it controls all of its objects:

```asm
// file: bti.S
    .macro  say msg
    mov     x0, #1
    adr     x1, \msg
    mov     x2, #(\msg\()_end - \msg)
    mov     x8, #64
    svc     #0
    .endm

    .text
    .global _start
_start:
    bti     c
    say     m1
    adr     x9, target_ok
    blr     x9                      // OK: lands on "bti c"
    say     m2
    adr     x9, target_bad
    blr     x9                      // BTI violation: no landing pad there
    say     m3
    mov     x0, #0
    mov     x8, #93
    svc     #0

target_ok:
    bti     c
    ret
target_bad:
    ret

m1: .ascii "called target_ok\n"
m1_end:
m2: .ascii "calling target_bad ...\n"
m2_end:
m3: .ascii "not reached\n"
m3_end:

// Mark this object as BTI-compatible (GNU_PROPERTY_AARCH64_FEATURE_1_AND = BTI)
    .pushsection .note.gnu.property, "a"
    .balign 8
    .4byte  4, 16, 5                // namesz, descsz, NT_GNU_PROPERTY_TYPE_0
    .asciz  "GNU"
    .4byte  0xc0000000, 4, 1, 0     // property type, size 4, value BTI (bit 0), padding
    .popsection
```

```console
$ $CC -nostdlib -static bti.S -o btidemo && $READELF -n btidemo | grep feature
      Properties: AArch64 feature: BTI
$ ulimit -c 0; $RUN ./btidemo; echo "status=$?"
called target_ok
calling target_bad ...
qemu: uncaught target signal 4 (Illegal instruction) - core dumped
<any>Illegal instruction<any>
status=132
$ $RUN -cpu neoverse-n1 ./btidemo; echo "status=$?"
called target_ok
calling target_bad ...
not reached
status=0
```

(Neoverse N1 has no BTI, so nothing is enforced.) The value `3` instead of `1` in the property marks both BTI and PAC. GCC defines the macros `__ARM_FEATURE_BTI_DEFAULT` and `__ARM_FEATURE_PAC_DEFAULT` when branch protection is on, so a `.S` file can add `bti c` and the note only when needed.

### 26.4 Memory Tagging (MTE, ARMv8.5)

MTE detects use-after-free and buffer overflows in hardware:

- Every 16-byte **granule** of memory gets a 4-bit **allocation tag**.
- Every pointer carries a 4-bit **logical tag** in bits 59–56 (unused address bits).
- On each load/store the CPU compares the two. A mismatch raises `SIGSEGV` (synchronous mode) or is reported later (asynchronous mode).

| Instruction | Meaning |
|---|---|
| `irg x0, x1` | insert a random tag into pointer `x1` |
| `addg x0, x1, #16, #1` | add to address and tag |
| `stg x0, [x0]` | set the allocation tag of one granule to the pointer's tag |
| `st2g`, `stzg`, `stz2g` | tag 2 granules / tag and zero |
| `ldg x0, [x1]` | read the allocation tag into a pointer |

```c
// file: mte.c
#include <stdio.h>
#include <stdint.h>
#include <sys/mman.h>
#include <sys/prctl.h>
#include <linux/prctl.h>
#ifndef PROT_MTE
#define PROT_MTE 0x20
#endif

/* Give the 16-byte granule at p the given tag; return p carrying that tag */
static void *tag_granule(void *p, unsigned tag) {
    uintptr_t q = ((uintptr_t)p & ~(0xfULL << 56)) | ((uintptr_t)tag << 56);
    __asm__ volatile(".arch_extension memtag\n\tstg %0, [%0]" : : "r"(q) : "memory");
    return (void *)q;
}

int main(void) {
    setvbuf(stdout, NULL, _IONBF, 0);
    /* enable tagged addresses and synchronous tag-check faults */
    if (prctl(PR_SET_TAGGED_ADDR_CTRL,
              PR_TAGGED_ADDR_ENABLE | PR_MTE_TCF_SYNC | (0xfffeUL << PR_MTE_TAG_SHIFT), 0, 0, 0)) {
        perror("prctl");
        return 1;
    }
    char *buf = mmap(NULL, 4096, PROT_READ | PROT_WRITE | PROT_MTE,
                     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (buf == MAP_FAILED) { perror("mmap"); return 1; }

    char *a = tag_granule(buf, 3);      /* a "16-byte allocation" with tag 3 */
    tag_granule(buf + 16, 5);           /* the neighbouring allocation has tag 5 */
    printf("pointer tag: %lu\n", (unsigned long)((uintptr_t)a >> 56));
    a[0] = 'x';
    a[15] = 'y';
    printf("in-bounds accesses OK: %c%c\n", a[0], a[15]);
    printf("writing a[16] (overflow into the next granule)...\n");
    a[16] = 'z';
    printf("not reached\n");
    return 0;
}
```

```console
$ $CC -O1 -march=armv8.5-a+memtag mte.c -o mte
$ ulimit -c 0; $RUN ./mte; echo "status=$?"
pointer tag: 3
in-bounds accesses OK: xy
writing a[16] (overflow into the next granule)...
qemu: uncaught target signal 11 (Segmentation fault) - core dumped
<any>Segmentation fault<any>
status=139
```

On real hardware (Pixel 8 and later, some Arm servers), allocators such as Scudo and glibc's malloc can tag every allocation automatically. Android enables this per app.

---

## 27. Instruction Encoding

### 27.1 Fixed-width encoding

Every A64 instruction is one little-endian 32-bit word. Bits 28–25 select the major group:

| op0 (bits 28:25) | Group |
|---|---|
| `100x` | data processing — immediate (`add #imm`, `movz`, logical immediates, bit-field, `adr`) |
| `101x` | branches, exception generation (`svc`), system instructions (`mrs`, hints, barriers) |
| `x1x0` | loads and stores |
| `x101` | data processing — register (`add` with shifted register, `mul`, `csel`, `clz` …) |
| `x111` | SIMD and floating point |
| `0010` | SVE |
| `0000` | reserved (`udf`: permanently undefined) |

The register fields are usually `Rd` (bits 4:0), `Rn` (9:5), `Rm` (20:16), and `Ra`/`Rt2` (14:10). Register number 31 means `sp` or `xzr`, depending on the instruction. Bit 31 (`sf`) selects 64-bit (`x`) or 32-bit (`w`) operation in most integer instructions.

### 27.2 Worked example: `add x0, x1, #1`

ADD (immediate) has this layout:

```
 31 30 29 28      23 22 21          10 9     5 4     0
┌──┬──┬──┬──────────┬──┬──────────────┬───────┬───────┐
│sf│op│ S│ 1 0 0 0 1 0│sh│    imm12     │  Rn   │  Rd   │
└──┴──┴──┴──────────┴──┴──────────────┴───────┴───────┘
  1  0  0   100010    0   000000000001   00001   00000
```

`1 0 0 100010 0 000000000001 00001 00000` = `1001 0001 0000 0000 0000 0100 0010 0000` = **`0x91000420`**.

This explains several limits you met earlier: `imm12` is why `add` immediates stop at 4095, `sh` is the optional `lsl #12`, and the 5-bit register fields are why register 31 is shared by `sp` and `xzr`.

### 27.3 Branch ranges come from the encoding

| Instruction | Offset field | Range (× 4 bytes) |
|---|---|---|
| `b`, `bl` | imm26 | ±128 MiB |
| `b.cond`, `cbz`, `cbnz`, `ldr` literal | imm19 | ±1 MiB |
| `tbz`, `tbnz` | imm14 | ±32 KiB |
| `adr` | immhi:immlo (21 bits, bytes) | ±1 MiB |
| `adrp` | 21 bits × 4 KiB pages | ±4 GiB |

### 27.4 Demo: a tiny JIT compiler

Knowing the encoding lets a program generate machine code at runtime. This demo encodes `movz`, `add` (immediate) and `ret` by hand, checks the encoding against the assembler, writes the instructions into executable memory, and calls them:

```c
// file: jit.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <sys/mman.h>

static uint32_t enc_movz(int rd, uint16_t imm, int shift) {   /* movz xd, #imm, lsl #shift */
    return 0xD2800000u | ((uint32_t)(shift / 16) << 21) | ((uint32_t)imm << 5) | rd;
}
static uint32_t enc_add_imm(int rd, int rn, uint32_t imm12) { /* add xd, xn, #imm12 */
    return 0x91000000u | (imm12 << 10) | ((uint32_t)rn << 5) | rd;
}
static uint32_t enc_mul(int rd, int rn, int rm) {             /* mul xd, xn, xm = madd ..., xzr */
    return 0x9B007C00u | ((uint32_t)rm << 16) | ((uint32_t)rn << 5) | rd;
}
static const uint32_t RET = 0xD65F03C0u;                      /* ret */

/* Top-level asm: let the assembler encode one instruction for comparison */
__asm__(".pushsection .rodata\n"
        "ref_add: add x0, x1, #1\n"
        ".popsection");
extern const uint32_t ref_add[];

int main(void) {
    printf("add x0, x1, #1 : encoder 0x%08x, assembler 0x%08x\n",
           enc_add_imm(0, 1, 1), ref_add[0]);

    uint32_t *code = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
                          MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    /* long f(long x) { return x * 7 + 100; } */
    uint32_t prog[] = {
        enc_movz(1, 7, 0),          /* x1 = 7        */
        enc_mul(0, 0, 1),           /* x0 = x0 * x1  */
        enc_add_imm(0, 0, 100),     /* x0 = x0 + 100 */
        RET,
    };
    memcpy(code, prog, sizeof prog);
    __builtin___clear_cache((char *)code, (char *)code + sizeof prog);  /* dc cvau / ic ivau */
    mprotect(code, 4096, PROT_READ | PROT_EXEC);                       /* W^X */

    long (*f)(long) = (long (*)(long))code;
    for (long x = 0; x <= 3; x++)
        printf("f(%ld) = %ld\n", x, f(x));
    return 0;
}
```

```console
$ $CC -O2 jit.c -o jit && $RUN ./jit
add x0, x1, #1 : encoder 0x91000420, assembler 0x91000420
f(0) = 100
f(1) = 107
f(2) = 114
f(3) = 121
```

Two ARM-specific details:

1. **The instruction cache is not coherent with data writes.** After writing code you must clean the data cache to the point of unification (`dc cvau`), invalidate the instruction cache (`ic ivau`), and synchronize (`dsb ish`, `isb`). `__builtin___clear_cache` does all of this.
2. Keep pages **W^X** (writable *or* executable, never both). Many systems enforce this.

### 27.5 Raw instructions in assembly

```asm
    .inst   0x91000420          // emit a 32-bit instruction word (marked as code, not data)
    hint    #34                 // = bti c, written for assemblers that don't know BTI
    udf     #0                  // permanently undefined: always SIGILL (useful as a trap)
    brk     #0x3e8              // breakpoint (SIGTRAP); used by __builtin_trap
```

---

## 28. Performance

Real performance depends on the micro-architecture (Cortex-A55 is in-order; Cortex-X4, Neoverse V2 and Apple's cores are very wide and out-of-order). Some principles hold everywhere. (QEMU is not cycle-accurate, so measure on real hardware.)

### 28.1 Principles

1. **Dependency chains limit speed more than instruction count.** A loop that adds every element into one register runs at one add per *latency*. Use several independent accumulators.
2. **Loads have latency** (about 4 cycles from L1). Start loads early, and use `ldp`/`ldr q` to fetch more per instruction.
3. **Branches**: predictable branches are almost free, and unpredictable ones cost ~10–20 cycles. Prefer `csel`/`cset` for data-dependent choices.
4. **Division** (`udiv`, `sdiv`, `fdiv`, `fsqrt`) is slow and often not pipelined. Multiply by a reciprocal when possible.
5. **Avoid moving data between the GPR and SIMD register files** in hot loops (`fmov`, `umov`). It costs several cycles each way.
6. **Use the addressing modes.** Post-index and scaled register offsets save separate `add` instructions.
7. **Align hot loops** to 16 or 32 bytes (`.p2align 5`) on cores where fetch blocks matter, and keep data aligned to 16 or 64 bytes (cache line).
8. **Prefetch** only when the access pattern is irregular. Hardware prefetchers handle simple streams.

### 28.2 Example: breaking a dependency chain

```asm
// file: sum4.S
    .text
    .global sum_1acc, sum_4acc

// long sum_1acc(const long *a, size_t n): one accumulator
sum_1acc:
    mov     x2, #0
    cbz     x1, 2f
1:  ldr     x3, [x0], #8
    add     x2, x2, x3              // each add waits for the previous one
    subs    x1, x1, #1
    b.ne    1b
2:  mov     x0, x2
    ret

// long sum_4acc(const long *a, size_t n): n multiple of 4, four independent chains
sum_4acc:
    mov     x2, #0
    mov     x3, #0
    mov     x4, #0
    mov     x5, #0
    cbz     x1, 2f
1:  ldp     x6, x7, [x0], #16
    ldp     x8, x9, [x0], #16
    prfm    pldl1strm, [x0, #512]   // prefetch hint, streaming
    add     x2, x2, x6
    add     x3, x3, x7
    add     x4, x4, x8
    add     x5, x5, x9
    subs    x1, x1, #4
    b.ne    1b
2:  add     x2, x2, x3
    add     x4, x4, x5
    add     x0, x2, x4
    ret
```

```c
// file: sum4_main.c
#include <stdio.h>
#include <stddef.h>
long sum_1acc(const long *, size_t), sum_4acc(const long *, size_t);
int main(void) {
    static long a[1 << 16];
    for (size_t i = 0; i < sizeof a / sizeof a[0]; i++) a[i] = (long)(i * 3 % 1000);
    size_t n = sizeof a / sizeof a[0];
    printf("sum_1acc = %ld\nsum_4acc = %ld\n", sum_1acc(a, n), sum_4acc(a, n));
    return 0;
}
```

```console
$ $CC -O2 sum4_main.c sum4.S -o sum4 && $RUN ./sum4
sum_1acc = 32695640
sum_4acc = 32695640
```

On an out-of-order core, `sum_4acc` can run close to 2× faster than `sum_1acc` for data in L1. The NEON version from [Chapter 18](#18-neon-advanced-simd) goes further.

### 28.3 Prefetch and cache hints

```asm
    prfm    pldl1keep, [x0, #256]   // prefetch for load into L1, keep
    prfm    pldl2strm, [x0]         // into L2, streaming (use once)
    prfm    pstl1keep, [x0]         // prefetch for store
    ldnp    q0, q1, [x0]            // non-temporal load pair: hint not to cache
    dc      zva, x0                 // zero a whole cache line (size in DCZID_EL0), e.g. memset
```

### 28.4 Measuring

- **On Linux**, use `perf stat -e cycles,instructions,branch-misses ./prog` and `perf record` + `perf annotate`.
- `cntvct_el0` is a constant-rate timer, readable from user space ([Chapter 21](#21-inline-assembly-in-c)). It is good for wall time, but it is not a cycle counter.
- Read the vendor's **Software Optimization Guide** for your core (Arm publishes them for Cortex-A and Neoverse). It lists latencies and throughputs for every instruction.
- `llvm-mca` simulates a basic block on a model of a CPU: `llvm-mca -mtriple=aarch64 -mcpu=neoverse-v2 loop.s`.

---

## 29. System Programming and Exception Levels

### 29.1 Exception levels

AArch64 has four privilege levels, called **exception levels**:

| Level | Runs | Examples |
|---|---|---|
| **EL0** | applications | everything in this guide so far |
| **EL1** | OS kernel | Linux, Windows, FreeBSD |
| **EL2** | hypervisor | KVM, Xen, Hyper-V, pKVM |
| **EL3** | secure monitor / firmware | Trusted Firmware-A |

Moving up happens only through **exceptions**: `svc` (EL0 → EL1), `hvc` (EL1 → EL2), `smc` (→ EL3), interrupts, and faults. Moving down happens with `eret`. There is also a *Secure* and *Non-secure* (and, with RME, *Realm*) world.

### 29.2 System registers

System registers are accessed with `mrs` (read) and `msr` (write). The suffix gives the lowest level that can access them:

| Register | Meaning |
|---|---|
| `CurrentEL` | current exception level (bits 3:2) |
| `SCTLR_EL1` | system control: MMU on/off, caches, alignment checking |
| `TCR_EL1`, `TTBR0_EL1`, `TTBR1_EL1`, `MAIR_EL1` | MMU configuration and page-table bases |
| `VBAR_EL1` | address of the exception vector table |
| `ESR_EL1`, `FAR_EL1`, `ELR_EL1`, `SPSR_EL1` | exception syndrome, fault address, return address, saved state |
| `SP_EL0`, `SP_EL1` | the stack pointers of each level |
| `DAIF` | interrupt masks (Debug, SError, IRQ, FIQ) |
| `MPIDR_EL1` | which core am I? |
| `MIDR_EL1` | CPU implementer and part number |
| `ID_AA64ISAR0_EL1`, `ID_AA64PFR0_EL1` … | feature identification |
| `CNTVCT_EL0`, `CNTFRQ_EL0` | generic timer (readable at EL0) |
| `TPIDR_EL0` | user thread pointer |
| `NZCV`, `FPCR`, `FPSR` | flags and FP control/status (EL0) |

### 29.3 Detecting CPU features at runtime (Linux)

User space cannot normally read `ID_*_EL1` registers. Linux offers two ways:

1. **HWCAPs** in the auxiliary vector: `getauxval(AT_HWCAP)` and `getauxval(AT_HWCAP2)`.
2. If `HWCAP_CPUID` is set, the kernel **traps and emulates** `mrs` of the ID registers. User code can read a sanitized view of them.

```c
// file: hwcaps.c
#include <stdio.h>
#include <stdint.h>
#include <sys/auxv.h>
#include <asm/hwcap.h>

int main(void) {
    unsigned long h = getauxval(AT_HWCAP), h2 = getauxval(AT_HWCAP2);
    printf("asimd=%d crc32=%d lse=%d sve=%d sve2=%d pac=%d bti=%d mte=%d\n",
           !!(h & HWCAP_ASIMD), !!(h & HWCAP_CRC32), !!(h & HWCAP_ATOMICS),
           !!(h & HWCAP_SVE), !!(h2 & HWCAP2_SVE2), !!(h & HWCAP_PACA),
           !!(h2 & HWCAP2_BTI), !!(h2 & HWCAP2_MTE));
    if (h & HWCAP_CPUID) {
        uint64_t isar0;
        __asm__("mrs %0, ID_AA64ISAR0_EL1" : "=r"(isar0));   /* emulated by the kernel */
        printf("ID_AA64ISAR0_EL1.Atomic = %lu\n", (unsigned long)((isar0 >> 20) & 0xf));
    }
    return 0;
}
```

```console
$ $CC -O2 hwcaps.c -o hwcaps
$ $RUN -cpu cortex-a53 ./hwcaps
asimd=1 crc32=1 lse=0 sve=0 sve2=0 pac=0 bti=0 mte=0
ID_AA64ISAR0_EL1.Atomic = 0
$ $RUN -cpu neoverse-n1 ./hwcaps
asimd=1 crc32=1 lse=1 sve=0 sve2=0 pac=0 bti=0 mte=0
ID_AA64ISAR0_EL1.Atomic = 2
$ $RUN -cpu max ./hwcaps
asimd=1 crc32=1 lse=1 sve=1 sve2=1 pac=1 bti=1 mte=1
ID_AA64ISAR0_EL1.Atomic = 3
```

The `Atomic` field is 0 without LSE, 2 for LSE, and 3 for LSE128. Use this to pick a fast path at runtime: `if (h & HWCAP_ATOMICS) use_lse(); else use_llsc();`. GCC and Clang can do it for you with function multi-versioning: `__attribute__((target_version("sve2")))`.

### 29.4 The exception vector table

At EL1 the CPU jumps to `VBAR_EL1 + offset` when an exception happens. The table has 16 entries of 128 bytes (32 instructions each), and must be 2 KiB aligned:

| Offset | Taken from | Type |
|---|---|---|
| `0x000` / `0x080` / `0x100` / `0x180` | current EL, using `SP_EL0` | Sync / IRQ / FIQ / SError |
| `0x200` / `0x280` / `0x300` / `0x380` | current EL, using `SP_ELx` | Sync / IRQ / FIQ / SError |
| `0x400` / `0x480` / `0x500` / `0x580` | lower EL, AArch64 | Sync / IRQ / FIQ / SError |
| `0x600` / `0x680` / `0x700` / `0x780` | lower EL, AArch32 | Sync / IRQ / FIQ / SError |

```asm
    .balign 2048
vectors:
    .rept   16
    .balign 128
    b       unhandled_exception
    .endr
    // install with:  adr x0, vectors;  msr vbar_el1, x0;  isb
```

In a synchronous exception handler, `ESR_EL1` says *why* (bits 31:26 are the exception class, for example 0x15 = `svc` from AArch64, 0x24 = data abort from a lower EL), `ELR_EL1` holds the return address, and `FAR_EL1` holds the faulting address.

### 29.5 Demo: a bare-metal "kernel" for QEMU's `virt` board

This program runs without any operating system. It is loaded by `qemu-system-aarch64 -M virt` and starts at EL1. It prints to the board's PL011 UART (at physical address `0x09000000`), shows its exception level, triggers and handles an exception, and then exits QEMU through *semihosting*.

```asm
// file: kernel.S
    .equ    UART0, 0x09000000           // PL011 data register on QEMU virt

    .section .text.boot, "ax"
    .global _start
_start:
    mrs     x0, mpidr_el1               // only core 0 continues
    and     x0, x0, #0xff
    cbnz    x0, park
    ldr     x0, =stack_top              // set up a stack
    mov     sp, x0
    ldr     x0, =__bss_start            // zero .bss
    ldr     x1, =__bss_end
1:  cmp     x0, x1
    b.hs    2f
    str     xzr, [x0], #8
    b       1b
2:  adr     x0, vectors                 // install the exception vectors
    msr     vbar_el1, x0
    isb
    bl      kmain
    mov     x0, #0x18                   // semihosting SYS_EXIT; on AArch64, x1 points
    adr     x1, exit_ok                 // to a block {reason, exit code}
    hlt     #0xf000
park:
    wfe
    b       park

    .balign 8
exit_ok:    .quad   0x20026, 0          // ADP_Stopped_ApplicationExit, status 0
exit_fail:  .quad   0x20026, 1          // ... status 1

    .text
// void uart_puts(const char *s)
    .global uart_puts
uart_puts:
    ldr     x1, =UART0
1:  ldrb    w2, [x0], #1
    cbz     w2, 2f
    strb    w2, [x1]                    // write the byte to the UART data register
    b       1b
2:  ret

// unsigned current_el(void)
    .global current_el
current_el:
    mrs     x0, CurrentEL
    ubfx    x0, x0, #2, #2
    ret

// void trigger_svc(void): an svc at EL1 is taken to EL1
    .global trigger_svc
trigger_svc:
    svc     #42
    ret

// exception vector table: only "current EL with SP_ELx, synchronous" is handled
    .balign 2048
vectors:
    .rept   4
    .balign 128
    b       hang
    .endr
    .balign 128
    b       sync_handler                // offset 0x200
    .rept   11
    .balign 128
    b       hang
    .endr

sync_handler:
    stp     x29, x30, [sp, #-32]!
    mov     x29, sp
    mrs     x0, esr_el1
    bl      report_exception            // C function: decode ESR; 1 = recoverable
    cbz     w0, hang                    // a real fault: returning would repeat it
    ldp     x29, x30, [sp], #32
    eret                                // ELR_EL1 already points after the svc
hang:                                   // unexpected exception: exit QEMU with status 1
    mov     x0, #0x18
    adr     x1, exit_fail
    hlt     #0xf000
    b       hang
```

```c
// file: kmain.c
void uart_puts(const char *);
unsigned current_el(void);
void trigger_svc(void);

static void put_hex(unsigned long v) {
    char buf[19] = "0x";
    for (int i = 0; i < 16; i++) {
        unsigned d = (v >> (60 - 4 * i)) & 0xf;
        buf[2 + i] = d < 10 ? '0' + d : 'a' + d - 10;
    }
    buf[18] = 0;
    uart_puts(buf);
}

/* returns 1 if execution can continue after the exception */
int report_exception(unsigned long esr) {
    unsigned ec = esr >> 26;                   /* exception class */
    uart_puts("exception! ESR_EL1=");
    put_hex(esr);
    if (ec == 0x15) {                          /* SVC from AArch64 */
        uart_puts(" (SVC, imm=");
        put_hex(esr & 0xffff);
        uart_puts(")\n");
        return 1;
    }
    uart_puts(ec == 0x25 ? " (data abort at EL1)\n" : " (unexpected)\n");
    return 0;
}

void kmain(void) {
    uart_puts("Hello from bare metal!\n");
    uart_puts("running at EL");
    char el[3] = {'0' + (char)current_el(), '\n', 0};
    uart_puts(el);
    trigger_svc();
    uart_puts("back from the exception handler, exiting\n");
}
```

```ld
/* file: kernel.ld */
ENTRY(_start)
SECTIONS
{
    . = 0x40080000;                 /* QEMU virt: RAM starts at 0x40000000 */
    .text : { KEEP(*(.text.boot)) *(.text*) }
    .rodata : { *(.rodata*) }
    .data : { *(.data*) }
    . = ALIGN(16);
    __bss_start = .;
    .bss : { *(.bss*) *(COMMON) }
    __bss_end = .;
    . = ALIGN(16);
    . += 0x4000;                    /* 16 KiB stack */
    stack_top = .;
}
```

Build it freestanding: no libc, no PIE, `-mgeneral-regs-only` so the C code doesn't use FP/SIMD registers (they are disabled until `CPACR_EL1.FPEN` is set), and **`-mstrict-align`** (explained below). Running it needs the **full-system** emulator, `qemu-system-aarch64` (package `qemu-system-arm` on Debian/Ubuntu, `qemu-arm` on openSUSE and Fedora). `-semihosting` lets the program print through the UART and exit QEMU with a status code:

```console
$ $CC -ffreestanding -nostdlib -static -no-pie -mgeneral-regs-only -mstrict-align -O2 -T kernel.ld kernel.S kmain.c -o kernel.elf
$ $READELF -h kernel.elf | grep Entry
  Entry point address:               0x40080000
$ qemu-system-aarch64 -M virt -cpu cortex-a72 -nographic -semihosting -kernel kernel.elf; echo "exit=$?"
Hello from bare metal!
running at EL1
exception! ESR_EL1=0x000000005600002a (SVC, imm=0x000000000000002a)
back from the exception handler, exiting
exit=0
```

`ESR_EL1` for `svc #42` is `0x5600002a`: exception class 0x15 (bits 31:26), the IL bit (25) set for a 32-bit instruction, and the immediate 42 = `0x2a` in the low 16 bits. Clang works too: replace `$CC` with `clang --target=aarch64-none-elf -fuse-ld=bfd -fno-pie` (keeping the other flags). Press `Ctrl-A X` to quit QEMU if a program hangs.

**Why `-mstrict-align`?** Build without it, and the kernel dies in the middle of a line:

```console
$ $CC -ffreestanding -nostdlib -static -no-pie -mgeneral-regs-only -O2 -T kernel.ld kernel.S kmain.c -o kernel_bad.elf
$ qemu-system-aarch64 -M virt -cpu cortex-a72 -nographic -semihosting -kernel kernel_bad.elf; echo "exit=$?"
Hello from bare metal!
running at ELexception! ESR_EL1=0x0000000096000061 (data abort at EL1)
exit=1
```

`0x96000061` decodes as exception class 0x25 (data abort at the current EL), WnR = 1 (a write), and fault status 0x21: an **alignment fault**. While the MMU is off, *all* memory is treated as Device memory, and Device memory does not allow unaligned accesses. GCC had combined the stores that initialize the small arrays in `kmain` into one unaligned store, which is perfectly legal in user space. `-mstrict-align` tells the compiler that it may not assume unaligned accesses work. Real kernels need it in their early boot code, until the MMU is on and RAM is mapped as Normal memory.

Also notice how the handler treats this fault. For an `svc`, returning with `eret` is correct, because `ELR_EL1` points to the next instruction. For a data abort, `ELR_EL1` points to the *faulting* instruction, so `eret` would re-execute it forever. That is why `report_exception` returns 0 for anything other than an SVC, and the handler then exits through semihosting. Note also that on AArch64, semihosting `SYS_EXIT` takes the *address* of a two-word block `{reason, status}` in `x1`, unlike 32-bit Arm, where the reason is passed directly.

From here, a real kernel would set up the MMU (`TCR_EL1`, `MAIR_EL1`, `TTBR0_EL1`, then set `SCTLR_EL1.M`), enable FP/SIMD (`CPACR_EL1.FPEN`), configure the interrupt controller (GIC), and drop to EL0 with `eret`.

### 29.6 Cache and TLB maintenance

| Instruction | Purpose |
|---|---|
| `dc civac, x0` | clean and invalidate a data cache line to the point of coherency |
| `dc cvau, x0` | clean to the point of unification (before `ic ivau`, for self-modifying code) |
| `dc zva, x0` | zero a cache line |
| `ic ivau, x0` / `ic iallu` | invalidate instruction cache |
| `tlbi vmalle1` / `tlbi vae1is, x0` | invalidate TLB entries (all / by address, inner shareable) |
| `dsb ish`, `isb` | wait for maintenance to finish, then resynchronize the pipeline |

---

## 30. Platform Differences: Linux, macOS, Windows

Everything so far targets **Linux** (ELF, AAPCS64). The instruction set is identical on every OS, but the ABI and assembler conventions differ.

### 30.1 macOS and iOS (Apple Silicon)

| Topic | Linux | Apple |
|---|---|---|
| Symbol names | `main`, `printf` | **leading underscore**: `_main`, `_printf` |
| Page address | `adrp x0, sym` / `add x0, x0, :lo12:sym` | `adrp x0, sym@PAGE` / `add x0, x0, sym@PAGEOFF` |
| GOT | `:got:sym`, `:got_lo12:sym` | `sym@GOTPAGE`, `sym@GOTPAGEOFF` |
| Sections | `.text`, `.data`, `.section .rodata` | `.text`, `.data`, `.section __TEXT,__cstring` … |
| Variadic arguments | in registers, like normal arguments | **all variadic arguments on the stack**, 8 bytes each |
| `x18` | temporary | **reserved** — never touch it |
| Red zone | none | 128 bytes below `sp` |
| `char`/`short` arguments | callee extends | **caller** extends to 32 bits |
| Syscalls | `x8` = number, `svc #0` | `x16` = number, `svc #0x80` (not a stable API — use libSystem) |
| Assembler | GNU as or Clang | Clang's integrated assembler only (`as` is Clang) |
| `.type`, `.size` | used | not supported (Mach-O) |
| `.p2align` / `.balign` | both | prefer `.p2align` |

Hello world on macOS (build with `clang hello.S -o hello`):

```asm
// macOS arm64 — printf with a variadic argument on the stack
    .globl  _main
    .p2align 2
_main:
    sub     sp, sp, #32
    stp     x29, x30, [sp, #16]         // frame record above the argument area
    add     x29, sp, #16
    mov     x8, #2026
    str     x8, [sp]                    // variadic arg 1 goes on the stack, at [sp]!
    adrp    x0, fmt@PAGE
    add     x0, x0, fmt@PAGEOFF
    bl      _printf
    mov     w0, #0
    ldp     x29, x30, [sp, #16]
    add     sp, sp, #32
    ret

    .section __TEXT,__cstring
fmt:    .asciz "Hello from macOS, year %d\n"
```

> The Linux version of this program passes `2026` in `w1`. On macOS that value would be ignored and `printf` would read garbage from the stack. This is the most common porting bug.

Portable `.S` files use the preprocessor:

```c
#ifdef __APPLE__
#  define SYM(x) _##x
#  define PAGE(x) x@PAGE
#  define PAGEOFF(x) x@PAGEOFF
#else
#  define SYM(x) x
#  define PAGE(x) x
#  define PAGEOFF(x) :lo12:x
#endif
    adrp    x0, PAGE(SYM(counter))
    add     x0, x0, PAGEOFF(SYM(counter))
```

### 30.2 Windows on ARM

- Executable format: **PE/COFF**, ABI: the Microsoft ARM64 ABI, which is close to AAPCS64.
- **`x18` holds the TEB** (thread environment block) in user mode. Never modify it.
- Variadic functions pass floating-point arguments in **integer** registers, and there is no HFA rule for variadic calls.
- MSVC uses its own assembler (`armasm64`) with different syntax (`AREA`, `EXPORT`, `PROC`, `ENDP`, `;` comments). Clang (`clang-cl`) and MinGW-w64 accept GNU syntax.
- Structured exception handling needs `.seh_*` unwind directives instead of `.cfi_*`.
- **ARM64EC** is an ABI that lets ARM64 code interoperate with emulated x64 code in the same process. It restricts registers (no `x13`, `x14`, `x23`, `x24`, `x28`, `v16`–`v31`) and uses x64-compatible calling conventions at boundaries.

### 30.3 Android

Android uses Linux syscalls and AAPCS64 with a few rules: `x18` is reserved (it is used for the shadow call stack), and code must be PIE. MTE and PAC/BTI are increasingly enabled by default. Use the NDK's Clang (`aarch64-linux-android34-clang`).

### 30.4 FreeBSD and OpenBSD

These use AAPCS64 with their own syscall numbers. OpenBSD requires system calls to go through libc (pinned syscalls), and enforces BTI and PAC.

---

# Part VI — Projects and Reference

## 31. Complete Projects

Each project combines many earlier topics. All of them are complete, tested programs.

### 31.1 FizzBuzz without libc, with buffered output

One `write` per line is slow (one system call each). This version fills a 4 KiB buffer and flushes it only when it is full. Callee-saved registers act as "global variables".

```asm
// file: fizzbuzz.S
// fizzbuzz N : prints FizzBuzz from 1 to N (default 30), using one buffer
    .bss
    .balign 16
outbuf: .skip   4096
    .equ    OUTBUF_SIZE, 4096

    .text
    .global _start
// register plan:  x19 = i, x20 = N, x21 = buffer pointer, x22 = buffer end
_start:
    mov     x20, #30
    ldr     x0, [sp]                    // argc
    cmp     x0, #2
    b.lo    1f
    ldr     x0, [sp, #16]               // argv[1]
    bl      parse_u64
    mov     x20, x0
1:  adrp    x21, outbuf
    add     x21, x21, :lo12:outbuf
    add     x22, x21, #OUTBUF_SIZE
    mov     x19, #1

.Lloop:
    cmp     x19, x20
    b.hi    .Ldone
    sub     x0, x22, x21                // room for one more line (<= 21 bytes)?
    cmp     x0, #32
    b.hs    2f
    bl      flush
2:  mov     x9, #3
    udiv    x10, x19, x9
    msub    x10, x10, x9, x19           // x10 = i % 3
    mov     x9, #5
    udiv    x11, x19, x9
    msub    x11, x11, x9, x19           // x11 = i % 5
    orr     x12, x10, x11
    cbz     x12, .Lfizzbuzz
    cbz     x10, .Lfizz
    cbz     x11, .Lbuzz
    mov     x0, x19                     // a plain number
    bl      put_u64
    b       .Lnewline
.Lfizzbuzz:
    adr     x1, s_fizzbuzz
    b       .Lput
.Lfizz:
    adr     x1, s_fizz
    b       .Lput
.Lbuzz:
    adr     x1, s_buzz
.Lput:
    ldrb    w2, [x1], #1                // copy a NUL-terminated string
    cbz     w2, .Lnewline
    strb    w2, [x21], #1
    b       .Lput
.Lnewline:
    mov     w2, #'\n'
    strb    w2, [x21], #1
    add     x19, x19, #1
    b       .Lloop

.Ldone:
    bl      flush
    mov     x0, #0
    mov     x8, #94                     // exit_group
    svc     #0

// flush: write(1, outbuf, x21 - outbuf); reset x21
flush:
    adrp    x1, outbuf
    add     x1, x1, :lo12:outbuf
    sub     x2, x21, x1
    cbz     x2, 1f
    mov     x0, #1
    mov     x8, #64
    svc     #0
    adrp    x21, outbuf
    add     x21, x21, :lo12:outbuf
1:  ret

// put_u64(x0): append decimal digits of x0 at x21
put_u64:
    sub     sp, sp, #32
    mov     x7, sp                      // keep a copy: "cmp x3, sp" is not encodable
    mov     x3, sp                      // digits are produced in reverse
    mov     x4, #10
1:  udiv    x5, x0, x4
    msub    x6, x5, x4, x0
    add     w6, w6, #'0'
    strb    w6, [x3], #1
    mov     x0, x5
    cbnz    x0, 1b
2:  ldrb    w6, [x3, #-1]!              // copy them back in the right order
    strb    w6, [x21], #1
    cmp     x3, x7
    b.ne    2b
    add     sp, sp, #32
    ret

// parse_u64(x0 = string) -> x0
parse_u64:
    mov     x1, x0
    mov     x0, #0
    mov     x3, #10
1:  ldrb    w2, [x1], #1
    sub     w2, w2, #'0'
    cmp     w2, #9
    b.hi    2f                          // not a digit: stop
    madd    x0, x0, x3, x2              // x0 = x0*10 + digit
    b       1b
2:  ret

s_fizz:     .asciz "Fizz"
s_buzz:     .asciz "Buzz"
s_fizzbuzz: .asciz "FizzBuzz"
```

```console
$ $CC -nostdlib -static fizzbuzz.S -o fizzbuzz
$ $RUN ./fizzbuzz 15 | paste -sd' '
1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz 11 Fizz 13 14 FizzBuzz
$ $RUN ./fizzbuzz 100000 | tail -3
99998
Fizz
Buzz
$ $RUN ./fizzbuzz 100000 | wc -l
100000
```

Two details: `cmp x3, sp` would be rejected by the assembler (in the shifted-register form of `cmp`, register 31 means `xzr`, not `sp`), so `put_u64` keeps a copy of `sp` in `x7`. And `madd x0, x0, x3, x2` uses `x2` as a 64-bit addend, even though only `w2` was written. That is safe because writing `w2` cleared the upper half.)

### 31.2 `wc`: counting lines, words and bytes from stdin

```asm
// file: mywc.S
// wc: count lines, words and bytes on stdin (no libc)
    .bss
    .balign 16
buf:    .skip   65536

    .text
    .global _start
// x19 = lines, x20 = words, x21 = bytes, x22 = "inside a word" flag
_start:
    mov     x19, #0
    mov     x20, #0
    mov     x21, #0
    mov     x22, #0
.Lread:
    mov     x0, #0                      // read(0, buf, 65536)
    adrp    x1, buf
    add     x1, x1, :lo12:buf
    mov     x2, #65536
    mov     x8, #63
    svc     #0
    cmp     x0, #0
    b.le    .Lreport
    add     x21, x21, x0
    adrp    x1, buf
    add     x1, x1, :lo12:buf
    add     x2, x1, x0                  // end pointer
.Lchar:
    ldrb    w3, [x1], #1
    cmp     w3, #'\n'
    cinc    x19, x19, eq                // lines += (c == '\n')
    sub     w4, w3, #9                  // whitespace is ' ' or 9..13
    cmp     w3, #' '
    ccmp    w4, #4, #0b0100, ne         // not ' ': unsigned compare (c-9) with 4
                                        // is ' ': force Z=1, so "ls" is true
    cset    w5, hi                      // w5 = 1 if NOT whitespace
    bic     w6, w5, w22                 // a word starts here?
    add     x20, x20, x6
    mov     w22, w5
    cmp     x1, x2
    b.lo    .Lchar
    b       .Lread

.Lreport:
    mov     x0, x19
    mov     w1, #' '
    bl      print_num
    mov     x0, x20
    mov     w1, #' '
    bl      print_num
    mov     x0, x21
    mov     w1, #'\n'
    bl      print_num
    mov     x0, #0
    mov     x8, #94
    svc     #0

// print_num(x0 = value, w1 = separator): print right-aligned in 7 columns
print_num:
    sub     sp, sp, #32
    strb    w1, [sp, #24]               // separator after the digits
    add     x1, sp, #24                 // digits go backwards from sp+24
    mov     x3, #10
1:  udiv    x4, x0, x3
    msub    x5, x4, x3, x0
    add     w5, w5, #'0'
    strb    w5, [x1, #-1]!
    mov     x0, x4
    cbnz    x0, 1b
    add     x6, sp, #17                 // pad with spaces to width 7
    mov     w5, #' '
2:  cmp     x1, x6
    b.ls    3f
    strb    w5, [x1, #-1]!
    b       2b
3:  mov     x0, #1                      // write(1, x1, sp+25 - x1)
    add     x2, sp, #25
    sub     x2, x2, x1
    mov     x8, #64
    svc     #0
    add     sp, sp, #32
    ret
```

```console
$ $CC -nostdlib -static mywc.S -o mywc
$ printf 'hello world\n  two\twords here \n\nlast' | $RUN ./mywc
      3       6      35
$ printf 'hello world\n  two\twords here \n\nlast' | wc
      3       6      35
$ head -c 100000 /dev/zero | tr '\0' 'a' | fold -w 10 | $RUN ./mywc
   9999   10000  109999
$ head -c 100000 /dev/zero | tr '\0' 'a' | fold -w 10 | wc
   9999   10000  109999
```

(`fold` adds no newline after the last line, so there are 9,999 newlines, just as the real `wc` reports.) The word detector is branch-free: `ccmp` merges "is a space" and "is 9..13" into one flag result, and `bic` detects the transition from whitespace to non-whitespace. Note the order of the two tests: `ccmp`'s immediate operand only goes up to 31, so the comparison with `' '` (32) must be the plain `cmp`.

### 31.3 Quicksort, checked against `qsort`

```asm
// file: quicksort.S
    .text
    .global quicksort
// void quicksort(long *a, long lo, long hi)   — sorts a[lo..hi] inclusive (Lomuto partition)
quicksort:
    cmp     x1, x2
    b.ge    .Lret                       // fewer than 2 elements
    stp     x29, x30, [sp, #-48]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]
    stp     x21, x22, [sp, #32]
    mov     x19, x0                     // a
    mov     x20, x1                     // lo
    mov     x21, x2                     // hi

    ldr     x5, [x19, x21, lsl #3]      // default pivot: a[hi]
    sub     x3, x21, x20
    cmp     x3, #2                      // median-of-three needs 3 distinct slots
    b.lt    .Lpartition

    // median-of-three: move the median of a[lo], a[mid], a[hi] to a[hi] as pivot
    add     x3, x20, x3, asr #1         // mid = lo + (hi - lo) / 2
    ldr     x4, [x19, x20, lsl #3]
    ldr     x5, [x19, x3, lsl #3]
    ldr     x6, [x19, x21, lsl #3]
    cmp     x4, x5                      // sort the three values in registers
    csel    x7, x4, x5, lt
    csel    x5, x5, x4, lt
    mov     x4, x7                      // now x4 <= x5
    cmp     x5, x6
    csel    x7, x5, x6, lt
    csel    x6, x6, x5, lt
    mov     x5, x7                      // now x6 = max
    cmp     x4, x5
    csel    x7, x4, x5, lt
    csel    x5, x5, x4, lt
    mov     x4, x7                      // x4 <= x5 <= x6
    str     x4, [x19, x20, lsl #3]      // a[lo] = min
    str     x6, [x19, x3, lsl #3]       // a[mid] = max
    str     x5, [x19, x21, lsl #3]      // a[hi] = median (pivot)

.Lpartition:
    mov     x22, x20                    // i = lo (store position)
    mov     x3, x20                     // j = lo
1:  cmp     x3, x21
    b.ge    2f
    ldr     x6, [x19, x3, lsl #3]
    cmp     x6, x5
    b.ge    3f
    ldr     x7, [x19, x22, lsl #3]      // swap a[i], a[j]
    str     x6, [x19, x22, lsl #3]
    str     x7, [x19, x3, lsl #3]
    add     x22, x22, #1
3:  add     x3, x3, #1
    b       1b
2:  ldr     x7, [x19, x22, lsl #3]      // put the pivot in place: swap a[i], a[hi]
    str     x5, [x19, x22, lsl #3]
    str     x7, [x19, x21, lsl #3]

    mov     x0, x19                     // quicksort(a, lo, i - 1)
    mov     x1, x20
    sub     x2, x22, #1
    bl      quicksort
    mov     x0, x19                     // quicksort(a, i + 1, hi)
    add     x1, x22, #1
    mov     x2, x21
    bl      quicksort

    ldp     x21, x22, [sp, #32]
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #48
.Lret:
    ret

    .global bsearch_long
// long bsearch_long(const long *a, long n, long key): index or -1
bsearch_long:
    mov     x3, #0                      // lo
    sub     x4, x1, #1                  // hi
1:  cmp     x3, x4
    b.gt    3f
    add     x5, x3, x4
    asr     x5, x5, #1                  // mid
    ldr     x6, [x0, x5, lsl #3]
    cmp     x6, x2
    b.eq    2f
    add     x7, x5, #1
    sub     x8, x5, #1
    csel    x3, x7, x3, lt              // a[mid] < key: lo = mid + 1
    csel    x4, x8, x4, gt              // a[mid] > key: hi = mid - 1
    b       1b
2:  mov     x0, x5
    ret
3:  mov     x0, #-1
    ret
```

```c
// file: quicksort_main.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void quicksort(long *, long, long);
long bsearch_long(const long *, long, long);

static int cmp(const void *a, const void *b) {
    long x = *(const long *)a, y = *(const long *)b;
    return (x > y) - (x < y);
}

int main(void) {
    enum { N = 100000 };
    static long a[N], b[N];
    unsigned long seed = 12345;
    for (int i = 0; i < N; i++) {
        seed = seed * 6364136223846793005UL + 1442695040888963407UL;  /* LCG */
        a[i] = (long)(seed >> 20) % 1000000 - 500000;
    }
    memcpy(b, a, sizeof a);
    quicksort(a, 0, N - 1);
    qsort(b, N, sizeof b[0], cmp);
    printf("quicksort matches qsort: %s\n", memcmp(a, b, sizeof a) ? "NO" : "yes");
    printf("min=%ld max=%ld\n", a[0], a[N - 1]);

    long sorted_dupes[] = {1, 1, 1, 1};
    quicksort(sorted_dupes, 0, 3);
    long idx = bsearch_long(a, N, a[777]);
    printf("bsearch finds a[777]: %s, missing key: %ld\n",
           a[idx] == a[777] ? "yes" : "no", bsearch_long(a, N, 999999999));
    return 0;
}
```

```console
$ $CC -O2 quicksort_main.c quicksort.S -o quicksort && $RUN ./quicksort
quicksort matches qsort: yes
min=-500000 max=499961
bsearch finds a[777]: yes, missing key: -1
```

The size check before the median-of-three matters. For a 2-element range, `mid` equals `lo`, and the three stores would overwrite one element with a copy of another. The first version of this code had exactly that bug, and the comparison with `qsort` caught it.

### 31.4 Big numbers: computing 100! exactly

`umulh` returns the high half of a 64×64-bit product. This is what makes multi-precision arithmetic efficient. Here a number is stored as an array of 64-bit "limbs", least significant first.

```asm
// file: bignum.S
    .text
    .global big_mul_small, big_divmod_small

// size_t big_mul_small(uint64_t *limbs, size_t n, uint64_t m)
//   limbs *= m; returns the new number of limbs
big_mul_small:
    mov     x3, #0                      // carry
    mov     x4, #0                      // i
    cbz     x1, 2f
1:  ldr     x5, [x0, x4, lsl #3]
    mul     x6, x5, x2                  // low 64 bits of limb * m
    umulh   x7, x5, x2                  // high 64 bits
    adds    x6, x6, x3                  // + carry
    adc     x3, x7, xzr                 // new carry = high + carry-out
    str     x6, [x0, x4, lsl #3]
    add     x4, x4, #1
    cmp     x4, x1
    b.lo    1b
2:  cbz     x3, 3f
    str     x3, [x0, x1, lsl #3]        // append the final carry as a new limb
    add     x1, x1, #1
3:  mov     x0, x1
    ret

// uint64_t big_divmod_small(uint64_t *limbs, size_t n, uint64_t d)
//   limbs /= d (d < 2^32); returns the remainder
//   Each 64-bit limb is processed as two 32-bit halves so every step fits in udiv.
big_divmod_small:
    mov     x3, #0                      // remainder (always < d < 2^32)
    cbz     x1, 2f
1:  sub     x1, x1, #1
    ldr     x4, [x0, x1, lsl #3]
    lsr     x5, x4, #32                 // high half
    orr     x5, x5, x3, lsl #32         // (rem << 32) | high
    udiv    x6, x5, x2
    msub    x3, x6, x2, x5              // rem
    mov     w7, w4                      // low half
    orr     x7, x7, x3, lsl #32
    udiv    x8, x7, x2
    msub    x3, x8, x2, x7
    orr     x6, x8, x6, lsl #32         // quotient limb = (qhigh << 32) | qlow
    str     x6, [x0, x1, lsl #3]
    cbnz    x1, 1b
2:  mov     x0, x3
    ret
```

```c
// file: bignum_main.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

size_t big_mul_small(uint64_t *, size_t, uint64_t);
uint64_t big_divmod_small(uint64_t *, size_t, uint64_t);

static void print_big(const uint64_t *src, size_t n) {
    uint64_t t[64];
    char digits[1300];
    int len = 0;
    memcpy(t, src, n * sizeof *t);
    while (n > 0) {
        uint64_t r = big_divmod_small(t, n, 1000000000);   /* 9 digits at a time */
        for (int k = 0; k < 9; k++) { digits[len++] = '0' + r % 10; r /= 10; }
        while (n > 0 && t[n - 1] == 0) n--;
    }
    while (len > 1 && digits[len - 1] == '0') len--;
    for (int i = len - 1; i >= 0; i--) putchar(digits[i]);
    putchar('\n');
}

int main(void) {
    uint64_t f[64] = {1};
    size_t n = 1;
    for (uint64_t k = 2; k <= 100; k++) n = big_mul_small(f, n, k);
    printf("100! uses %zu limbs (%zu bits):\n", n, n * 64);
    print_big(f, n);
    uint64_t p[64] = {1};
    size_t m = 1;
    for (int k = 0; k < 128; k++) m = big_mul_small(p, m, 2);
    printf("2^128 =\n");
    print_big(p, m);
    return 0;
}
```

```console
$ $CC -O2 bignum_main.c bignum.S -o bignum && $RUN ./bignum
100! uses 9 limbs (576 bits):
93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
2^128 =
340282366920938463463374607431768211456
```

### 31.5 4×4 matrix multiplication with NEON

Each row of the result is a linear combination of the rows of `B`, weighted by one row of `A`. `fmla` "by element" does this directly:

```asm
// file: mat4.S
    .text
    .global mat4_mul
// void mat4_mul(float c[16], const float a[16], const float b[16])  — row-major
mat4_mul:
    ld1     {v16.4s - v19.4s}, [x2]     // B rows
    ld1     {v0.4s - v3.4s}, [x1]       // A rows
    .irp    r, 0, 1, 2, 3
    fmul    v2\r\().4s, v16.4s, v\r\().s[0]   // C[r] = A[r][0]*B[0]
    fmla    v2\r\().4s, v17.4s, v\r\().s[1]   //      + A[r][1]*B[1]
    fmla    v2\r\().4s, v18.4s, v\r\().s[2]   //      + A[r][2]*B[2]
    fmla    v2\r\().4s, v19.4s, v\r\().s[3]   //      + A[r][3]*B[3]
    .endr
    st1     {v20.4s - v23.4s}, [x0]
    ret
```

The `.irp` loop generates the four rows: `v2\r` becomes `v20`…`v23`, and `\()` separates the macro argument from the following text.

```c
// file: mat4_main.c
#include <stdio.h>
void mat4_mul(float c[16], const float a[16], const float b[16]);
int main(void) {
    float a[16], b[16], c[16], ref[16];
    for (int i = 0; i < 16; i++) { a[i] = i + 1; b[i] = (i % 5) - 2; }
    for (int r = 0; r < 4; r++)
        for (int col = 0; col < 4; col++) {
            float s = 0;
            for (int k = 0; k < 4; k++) s += a[4*r + k] * b[4*k + col];
            ref[4*r + col] = s;
        }
    mat4_mul(c, a, b);
    int ok = 1;
    for (int i = 0; i < 16; i++) ok &= c[i] == ref[i];
    for (int r = 0; r < 4; r++)
        printf("%6g %6g %6g %6g\n", c[4*r], c[4*r+1], c[4*r+2], c[4*r+3]);
    printf("matches scalar reference: %s\n", ok ? "yes" : "no");
    return 0;
}
```

```console
$ $CC -O2 mat4_main.c mat4.S -o mat4 && $RUN ./mat4
     5      5      0    -10
     9      5     -4    -18
    13      5     -8    -26
    17      5    -12    -34
matches scalar reference: yes
```

---

## 32. Exercises with Solutions

Try each exercise before reading the solution. All solutions are in one file, `exercises.S`, tested by `exercises_main.c` at the end of this chapter.

### 32.1 Population count without NEON

Write `unsigned popcount(uint64_t x)` with only general-purpose instructions. *Hint:* `x & (x - 1)` clears the lowest set bit.

### 32.2 Power of two

Write `int is_pow2(uint64_t x)`, branch-free. It returns 1 for 1, 2, 4, … and 0 for 0 and other values.

### 32.3 Greatest common divisor

Write `uint64_t gcd(uint64_t a, uint64_t b)` with Euclid's algorithm. There is no remainder instruction.

### 32.4 Find a character

Write `char *my_strchr(const char *s, int c)`, returning a pointer to the first `c` or NULL. Searching for `'\0'` must return a pointer to the terminator.

### 32.5 Parse a signed integer

Write `long my_atol(const char *s)`. It skips leading spaces, accepts an optional `+` or `-`, and stops at the first non-digit.

### 32.6 Absolute difference

Write `uint64_t absdiff(int64_t a, int64_t b)`, branch-free, correct even for `absdiff(INT64_MIN, INT64_MAX)`.

### 32.7 Full 64×64 → 128-bit multiply

Write `unsigned __int128 mul128(uint64_t a, uint64_t b)`.

### 32.8 Count vowels with a bitmask

Write `size_t count_vowels(const char *s)` for ASCII `aeiouAEIOU`, without a chain of comparisons. *Hint:* lowercase the letter with `orr w, w, #0x20`, then test a bit in a 32-bit mask with `lsr`.

### 32.9 Clamp an array with NEON

Write `void clamp_i32(int32_t *a, size_t n, int32_t lo, int32_t hi)`, where `n` is a multiple of 4, using `smax`/`smin`.

### 32.10 Find the bug

This function is called from C and sometimes crashes the caller. Why?

```asm
// long twice_strlen(const char *s) { return 2 * strlen(s); }
twice_strlen:
    stp     x29, x30, [sp, #-16]!
    mov     x29, sp
    bl      strlen
    mov     x19, #2
    mul     x0, x0, x19
    ldp     x29, x30, [sp], #16
    ret
```

### 32.11 Solutions

```asm
// file: exercises.S
    .text
    .global popcount, is_pow2, gcd, my_strchr, my_atol, absdiff, mul128
    .global count_vowels, clamp_i32, twice_strlen_fixed

// 32.1 — Kernighan's loop: one iteration per set bit
popcount:
    mov     w1, #0
    cbz     x0, 2f
1:  sub     x2, x0, #1
    and     x0, x0, x2              // clear the lowest set bit
    add     w1, w1, #1
    cbnz    x0, 1b
2:  mov     w0, w1
    ret

// 32.2 — x != 0 && (x & (x-1)) == 0
is_pow2:
    sub     x1, x0, #1
    tst     x0, x1                  // Z = ((x & (x-1)) == 0)
    ccmp    x0, #0, #0b0100, eq     // if Z: compare x with 0; else force Z=1 ("ne" false)
    cset    w0, ne                  // true only if x&(x-1)==0 and x != 0
    ret

// 32.3 — Euclid: while (b) { t = a % b; a = b; b = t; }
gcd:
    cbz     x1, 2f
1:  udiv    x2, x0, x1
    msub    x2, x2, x1, x0          // a % b
    mov     x0, x1
    mov     x1, x2
    cbnz    x1, 1b
2:  ret

// 32.4
my_strchr:
    and     w1, w1, #0xff
1:  ldrb    w2, [x0]
    cmp     w2, w1
    b.eq    2f                      // found (also handles c == 0)
    add     x0, x0, #1
    cbnz    w2, 1b
    mov     x0, #0                  // reached the end: not found
2:  ret

// 32.5
my_atol:
1:  ldrb    w1, [x0], #1            // skip spaces
    cmp     w1, #' '
    b.eq    1b
    cmp     w1, #'-'
    cset    x3, eq                  // negative flag
    b.eq    5f
    cmp     w1, #'+'                // ('+' = 43 is too big for a ccmp immediate)
    b.ne    2f                      // neither sign: w1 is the first char
5:  ldrb    w1, [x0], #1            // consume the sign
2:  mov     x2, #0                  // value
    mov     x4, #10
3:  sub     w1, w1, #'0'
    cmp     w1, #9
    b.hi    4f
    madd    x2, x2, x4, x1
    ldrb    w1, [x0], #1
    b       3b
4:  cmp     x3, #0
    cneg    x0, x2, ne
    ret

// 32.6 — compute in unsigned arithmetic: the difference fits in 64 bits
absdiff:
    subs    x2, x0, x1              // a - b (wraps)
    sub     x3, x1, x0              // b - a (wraps)
    csel    x0, x2, x3, ge          // signed a >= b ? a-b : b-a
    ret

// 32.7 — returned in x0 (low), x1 (high)
mul128:
    mul     x2, x0, x1
    umulh   x1, x0, x1
    mov     x0, x2
    ret

// 32.8 — mask has bit (c - 'a') set for a, e, i, o, u
count_vowels:
    mov     x1, #0
    mov     w2, #0x4111             // bits 0,4,8,14,20 = 0x104111: two 16-bit
    movk    w2, #0x10, lsl #16      // chunks, so mov alone cannot encode it
1:  ldrb    w3, [x0], #1
    cbz     w3, 2f
    orr     w4, w3, #0x20           // to lowercase (only meaningful for letters)
    sub     w4, w4, #'a'
    cmp     w4, #25
    b.hi    1b                      // not a letter
    lsr     w5, w2, w4
    and     w5, w5, #1
    add     x1, x1, x5
    b       1b
2:  mov     x0, x1
    ret

// 32.9
clamp_i32:
    dup     v1.4s, w2               // lo
    dup     v2.4s, w3               // hi
    cbz     x1, 2f
1:  ldr     q0, [x0]
    smax    v0.4s, v0.4s, v1.4s
    smin    v0.4s, v0.4s, v2.4s
    str     q0, [x0], #16
    subs    x1, x1, #4
    b.ne    1b
2:  ret

// 32.10 — the bug: x19 is callee-saved but was modified without being saved.
// The caller's x19 is silently destroyed. Fix: use a scratch register (x1),
// or save and restore x19. (Shifting is even simpler: lsl x0, x0, #1.)
twice_strlen_fixed:
    stp     x29, x30, [sp, #-16]!
    mov     x29, sp
    bl      strlen
    mov     x1, #2                  // x1 is a scratch register: free to use
    mul     x0, x0, x1
    ldp     x29, x30, [sp], #16
    ret
```

```c
// file: exercises_main.c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

unsigned popcount(uint64_t);
int is_pow2(uint64_t);
uint64_t gcd(uint64_t, uint64_t);
char *my_strchr(const char *, int);
long my_atol(const char *);
uint64_t absdiff(int64_t, int64_t);
unsigned __int128 mul128(uint64_t, uint64_t);
size_t count_vowels(const char *);
void clamp_i32(int32_t *, size_t, int32_t, int32_t);
long twice_strlen_fixed(const char *);

int main(void) {
    printf("popcount: %u %u %u\n", popcount(0), popcount(0xff), popcount(UINT64_MAX));
    printf("is_pow2: %d %d %d %d\n", is_pow2(0), is_pow2(1), is_pow2(64), is_pow2(96));
    printf("gcd: %lu %lu\n", (unsigned long)gcd(1071, 462), (unsigned long)gcd(17, 0));
    const char *s = "find the x here";
    printf("strchr: '%s' %s %ld\n", my_strchr(s, 'x'), my_strchr(s, 'z') ? "found" : "NULL",
           (long)(my_strchr(s, 0) - s));
    printf("atol: %ld %ld %ld %ld\n", my_atol("  1234"), my_atol("-42abc"),
           my_atol("+7"), my_atol("x"));
    printf("absdiff: %lu %lu\n", (unsigned long)absdiff(3, -4),
           (unsigned long)absdiff(INT64_MIN, INT64_MAX));
    unsigned __int128 p = mul128(UINT64_MAX, UINT64_MAX);
    printf("mul128: high=0x%016lx low=0x%016lx\n", (unsigned long)(p >> 64), (unsigned long)p);
    printf("vowels: %zu\n", count_vowels("ARM64 Assembly Is Quite Elegant"));
    int32_t v[8] = {-50, 5, 300, 7, 0, -1, 99, 100};
    clamp_i32(v, 8, 0, 99);
    for (int i = 0; i < 8; i++) printf("%d ", v[i]);
    printf("\ntwice_strlen: %ld\n", twice_strlen_fixed("abcdef"));
    return 0;
}
```

```console
$ $CC -O2 exercises_main.c exercises.S -o exercises && $RUN ./exercises
popcount: 0 8 64
is_pow2: 0 1 1 0
gcd: 21 17
strchr: 'x here' NULL 15
atol: 1234 -42 7 0
absdiff: 7 18446744073709551615
mul128: high=0xfffffffffffffffe low=0x0000000000000001
vowels: 10
0 5 99 7 0 0 99 99 
twice_strlen: 12
```

Notes on the solutions:

- **32.2:** `ccmp ... #0b0100, eq` sets Z=1 (which makes the following `ne` false) when the first test already failed. This is the standard `&&` pattern from [Chapter 9](#95-conditional-compare-ccmp-and-ccmn).
- **32.6:** `INT64_MAX - INT64_MIN` overflows as a signed value, but as an unsigned 64-bit result it is exactly 2⁶⁴−1. The `subs` flags still give the correct signed comparison, because `ge` takes overflow (V) into account.
- **32.10:** this kind of bug often goes unnoticed for a long time, because the caller may not have had anything important in `x19` at that moment. It is one of the hardest bugs to track down in assembly.

---

## 33. Quick Reference

### 33.1 Registers

| Register | Use | Saved by |
|---|---|---|
| `x0`–`x7` | arguments / results | caller |
| `x8` | indirect result; Linux syscall number | caller |
| `x9`–`x15` | temporaries | caller |
| `x16`–`x17` | IP0/IP1 (veneers, PLT) | caller |
| `x18` | platform register (avoid) | — |
| `x19`–`x28` | callee-saved | callee |
| `x29` | frame pointer | callee |
| `x30` | link register | callee (if it calls) |
| `sp` | stack pointer, 16-byte aligned | callee |
| `xzr`/`wzr` | zero | — |
| `v0`–`v7` | FP/SIMD args/results | caller |
| `v8`–`v15` | low 64 bits callee-saved | callee |
| `v16`–`v31` | temporaries | caller |

### 33.2 Instructions by category

| Category | Instructions |
|---|---|
| Move | `mov`, `movz`, `movk`, `movn`, `mvn`, `adr`, `adrp`, `ldr =` (pseudo) |
| Arithmetic | `add`, `adds`, `sub`, `subs`, `adc`, `sbc`, `neg`, `negs`, `ngc` |
| Multiply/divide | `mul`, `madd`, `msub`, `mneg`, `smull`, `umull`, `smulh`, `umulh`, `smaddl`, `umaddl`, `sdiv`, `udiv` |
| Logical | `and`, `ands`, `orr`, `eor`, `bic`, `bics`, `orn`, `eon`, `tst` |
| Shift/rotate | `lsl`, `lsr`, `asr`, `ror` (immediate or register) |
| Bit-field | `ubfx`, `sbfx`, `bfi`, `bfxil`, `ubfiz`, `sbfiz`, `bfc`, `extr` |
| Extend | `sxtb`, `sxth`, `sxtw`, `uxtb`, `uxth` |
| Bit count/reverse | `clz`, `cls`, `rbit`, `rev`, `rev16`, `rev32`, (CSSC: `ctz`, `cnt`, `abs`, `smax`, `smin`, `umax`, `umin`) |
| Compare | `cmp`, `cmn`, `tst`, `ccmp`, `ccmn` |
| Conditional | `csel`, `csinc`, `csinv`, `csneg`, `cset`, `csetm`, `cinc`, `cinv`, `cneg` |
| Branch | `b`, `b.cond`, `bl`, `br`, `blr`, `ret`, `cbz`, `cbnz`, `tbz`, `tbnz` |
| Load/store | `ldr`, `str`, `ldrb`, `strb`, `ldrh`, `strh`, `ldrsb`, `ldrsh`, `ldrsw`, `ldur`, `stur`, `ldp`, `stp`, `ldpsw`, `ldnp`, `stnp` |
| Atomic | `ldxr`, `stxr`, `ldaxr`, `stlxr`, `ldar`, `stlr`, `ldapr`, `clrex`, LSE: `ldadd`, `ldclr`, `ldset`, `ldeor`, `ldsmax`, `ldumin` …, `swp`, `cas`, `casp` (+ `a`/`l`/`al`, `b`/`h`) |
| Barriers | `dmb`, `dsb`, `isb` |
| System | `svc`, `hvc`, `smc`, `mrs`, `msr`, `eret`, `brk`, `hlt`, `udf` |
| Hints | `nop`, `yield`, `wfe`, `wfi`, `sev`, `sevl`, `bti`, `paciasp`, `autiasp`, `prfm` |
| FP | `fmov`, `fadd`, `fsub`, `fmul`, `fdiv`, `fmadd`, `fmsub`, `fnmadd`, `fsqrt`, `fabs`, `fneg`, `fmax`, `fmin`, `fmaxnm`, `fminnm`, `fcmp`, `fccmp`, `fcsel`, `fcvt`, `fcvtzs`, `fcvtzu`, `fcvtns`, `fcvtas`, `fcvtms`, `fcvtps`, `scvtf`, `ucvtf`, `frint*` |
| NEON | `ld1`–`ld4`, `st1`–`st4`, `ld1r`, `dup`, `movi`, `ins`, `umov`, `smov`, `add`, `sub`, `mul`, `mla`, `fmla`, `addv`, `uaddlv`, `umaxv`, `faddp`, `cmeq`, `cmgt`, `bsl`, `bit`, `bif`, `zip1/2`, `uzp1/2`, `trn1/2`, `ext`, `tbl`, `rev64`, `cnt`, `uqadd`, `sqadd`, `umull(2)`, `umlal(2)`, `shrn(2)`, `xtn`, `uxtl`, `sdot`, `udot` |
| SVE | `ptrue`, `whilelo`, `ld1w`, `st1w`, `ld1sw`, `incw`, `cntw`, `rdvl`, `uaddv`, `faddv`, `fmla`, `b.first`, `b.any`, `b.none`, `ldff1b`, `rdffr` |

### 33.3 Condition codes

| `eq` `ne` | `hs`/`cs` `lo`/`cc` `hi` `ls` | `ge` `lt` `gt` `le` | `mi` `pl` `vs` `vc` | `al` |
|---|---|---|---|---|
| equality | unsigned | signed | sign / overflow | always |

Inverse pairs: `eq`/`ne`, `hs`/`lo`, `hi`/`ls`, `ge`/`lt`, `gt`/`le`, `mi`/`pl`, `vs`/`vc`. After `fcmp`, use `mi`/`ls` for ordered `<`/`<=`.

### 33.4 Addressing modes

| Form | Address | Writeback |
|---|---|---|
| `[xn]` | xn | — |
| `[xn, #imm]` | xn + imm | — |
| `[xn, #imm]!` | xn + imm | xn += imm (before) |
| `[xn], #imm` | xn | xn += imm (after) |
| `[xn, xm{, lsl #s}]` | xn + (xm << s) | — |
| `[xn, wm, sxtw|uxtw {#s}]` | xn + (ext(wm) << s) | — |
| `label` | PC-relative | — |

### 33.5 Immediate limits

| Instruction | Immediate |
|---|---|
| `add`/`sub`/`cmp` | 0–4095, optional `lsl #12` |
| `and`/`orr`/`eor`/`tst` | bitmask immediates only |
| `movz`/`movk`/`movn` | 16 bits at shift 0/16/32/48 |
| `ldr`/`str` offset | 0 … 4095 × size (scaled) or −256 … 255 (unscaled) |
| `ldp`/`stp` offset | −64 … 63 × size |
| `ccmp` immediate | 0–31 |
| shifts | 0–63 (0–31 for `w`) |
| `fmov` | ±(16…31)/16 × 2^(−3…4) |

### 33.6 Linux syscalls (most used)

| `x8` | call | | `x8` | call |
|---|---|---|---|---|
| 56 | `openat` | | 93 | `exit` |
| 57 | `close` | | 94 | `exit_group` |
| 62 | `lseek` | | 101 | `nanosleep` |
| 63 | `read` | | 113 | `clock_gettime` |
| 64 | `write` | | 172 | `getpid` |
| 80 | `fstat` | | 214 | `brk` |
| 222 | `mmap` | | 215 | `munmap` |
| 220 | `clone` | | 221 | `execve` |
| 260 | `wait4` | | 278 | `getrandom` |

### 33.7 Function templates

```asm
// Leaf function: no stack needed
leaf:
    // use x0-x15 freely
    ret

// Non-leaf function saving N callee-saved registers
func:
    stp     x29, x30, [sp, #-48]!
    mov     x29, sp
    stp     x19, x20, [sp, #16]
    str     x21, [sp, #32]
    // ... body: calls allowed; x19-x21 survive them ...
    ldr     x21, [sp, #32]
    ldp     x19, x20, [sp, #16]
    ldp     x29, x30, [sp], #48
    ret

// Freestanding entry point
_start:
    ldr     x0, [sp]            // argc
    add     x1, sp, #8          // argv
    bl      main_logic
    mov     x8, #94             // exit_group(result)
    svc     #0
```

### 33.8 Build command cheat sheet

| Task | Command |
|---|---|
| Assembly with libc (`main`) | `$CC prog.S -o prog` |
| No libc (`_start`) | `$CC -nostdlib -static prog.S -o prog` |
| C + assembly | `$CC -O2 main.c func.S -o prog` |
| With Clang | `$CLANG prog.S -o prog` |
| Enable features | `-march=armv8.2-a+sve`, `-march=armv8.1-a` (LSE), `+crc`, `+memtag` |
| Branch protection | `-mbranch-protection=standard` |
| Debug info | `-g` |
| See compiler's asm | `$CC -O2 -S -o - file.c` |
| Disassemble | `$OBJDUMP -d prog` (`-M no-aliases` for real names) |
| Run under QEMU | `qemu-aarch64 -L $SR ./prog` (`-cpu max`, `-cpu cortex-a53`, `-strace`, `-g 1234`) |

### 33.9 Further reading

- **Arm Architecture Reference Manual for A-profile** (the "Arm ARM"): <https://developer.arm.com/documentation/ddi0487/latest>. This is the definitive reference.
- **A64 instruction set reference** (searchable, one page per instruction): <https://developer.arm.com/documentation/ddi0602/latest>
- **AAPCS64 and other ABI documents**: <https://github.com/ARM-software/abi-aa>
- **ACLE** (intrinsics, feature macros): <https://github.com/ARM-software/acle>
- **GNU as, AArch64-specific features**: <https://sourceware.org/binutils/docs/as/AArch64_002dDependent.html>
- **Linux arm64 documentation** (ABI, HWCAPs, SVE, MTE, PAC): <https://docs.kernel.org/arch/arm64/index.html>
- **Apple: Writing ARM64 code for Apple platforms**: <https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms>
- **Microsoft: ARM64 ABI conventions**: <https://learn.microsoft.com/en-us/cpp/build/arm64-windows-abi-conventions>
- **Compiler Explorer**: <https://godbolt.org>
