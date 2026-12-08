# x86-64 Assembly: Foundations and Toolchain

This is the first guide of the [x86-64 assembly series](README.md). It explains what x86-64 is and where it came from, the operating modes and the extension landscape (including the x86-64-v1…v4 levels that Linux distributions use), and the tools: GCC and the GNU assembler, Clang, NASM, `ld`, `objdump`, `readelf`, `nm` and GDB. It then shows the three assembly syntaxes you will meet (AT&T, Intel as written for GAS, and NASM) side by side, writes the first programs with and without the C library, and goes deep on the registers, the partial-register rules, `mov`, `lea`, the addressing modes, sections, data directives, symbols, macros and conditional assembly.

The instructions themselves (arithmetic, flags, branches, bit manipulation, string instructions, `cpuid`) are in [guide 02](02-instruction-set.md). Functions, the calling convention and system calls in depth are in [guide 03](03-functions-abi-and-os.md). This guide uses `call`, `ret` and the `syscall` instruction in a simple way and points there for details. If you know ARM64, the [ARM64 guide](../arm64-assembly-guide.md) solves many of the same problems; notes in this guide name the ARM64 equivalents.

> **Every example was run.** Each source file starts with a `// file:` comment (GAS and C) or a `; file:` comment (NASM). The `console` blocks show the real commands and their real output, produced on Linux 7.3 (openSUSE Tumbleweed) on an Intel Core i7-9750HF (Coffee Lake: SSE4.2, AVX2, FMA, BMI1/BMI2, no AVX-512, no CET), with GCC 16.2.1, Clang 23.1.7, GNU binutils 2.47 (`as`, `ld`, `objdump`, `readelf`, `nm`), NASM 3.02, GDB 17.2, QEMU 11.1.3 and glibc 2.44. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (addresses, process IDs).

## Table of Contents

1. [What x86-64 is](#1-what-x86-64-is)
2. [Operating modes](#2-operating-modes)
3. [Extensions and the x86-64 microarchitecture levels](#3-extensions-and-the-x86-64-microarchitecture-levels)
4. [The toolchain](#4-the-toolchain)
5. [The build pipeline](#5-the-build-pipeline)
6. [First programs](#6-first-programs)
7. [Looking inside: objdump, readelf and nm](#7-looking-inside-objdump-readelf-and-nm)
8. [Three syntaxes: AT&T, Intel and NASM](#8-three-syntaxes-att-intel-and-nasm)
9. [The registers](#9-the-registers)
10. [Partial registers: zero-extension and merging](#10-partial-registers-zero-extension-and-merging)
11. [RIP, RFLAGS and the segment registers](#11-rip-rflags-and-the-segment-registers)
12. [Moving data](#12-moving-data)
13. [`lea`: address arithmetic without memory](#13-lea-address-arithmetic-without-memory)
14. [Addressing modes](#14-addressing-modes)
15. [Position-independent code and absolute addresses](#15-position-independent-code-and-absolute-addresses)
16. [Endianness and alignment](#16-endianness-and-alignment)
17. [Sections and data directives](#17-sections-and-data-directives)
18. [Symbols and labels](#18-symbols-and-labels)
19. [Macros](#19-macros)
20. [Conditional assembly, includes and the preprocessor](#20-conditional-assembly-includes-and-the-preprocessor)
21. [First steps with GDB](#21-first-steps-with-gdb)
22. [Build recipes and a Makefile](#22-build-recipes-and-a-makefile)
23. [Common pitfalls](#23-common-pitfalls)
24. [Cheat sheet](#24-cheat-sheet)
25. [Official references](#25-official-references)

---

## 1. What x86-64 is

**x86-64** is the 64-bit extension of the x86 instruction set architecture (ISA). An ISA is the contract between software and the processor: the registers, the instructions, how they are encoded in bytes, and what they do. Almost every desktop, laptop and server PC uses it, and so do most cloud virtual machines that are not ARM.

### 1.1 Fifty years in one table

x86 was never redesigned from scratch. Every generation added to the previous one and kept the old instructions working. That is why the architecture has so many layers, odd corners and special cases, and why this series keeps saying "for historical reasons".

| Year | Processor | What it added |
|---|---|---|
| 1978 | Intel 8086 | 16-bit registers `AX BX CX DX SI DI BP SP`, the `AH`/`AL` byte halves, segmented memory (segment × 16 + offset = 20-bit address, 1 MiB). The ancestor of everything below. |
| 1979 | 8088 | Same ISA with an 8-bit bus; used in the IBM PC (1981), which made x86 the PC standard. |
| 1980 | 8087 | The x87 floating-point coprocessor: a stack of eight 80-bit registers (see [guide 04](04-floating-point-and-simd.md)). |
| 1982 | 80286 | **Protected mode** (16-bit): segment descriptors, privilege levels, 16 MiB address space. |
| 1985 | 80386 | **IA-32**: 32-bit registers `EAX…ESP`, flat 4 GiB addressing, **paging**, the scaled-index addressing mode `[base + index*scale + disp]` you still use today. |
| 1989 | 80486 | On-chip x87 FPU and cache, `bswap`, `cmpxchg`, `xadd`. |
| 1993 | Pentium | Superscalar execution, `cpuid`, `rdtsc`, `cmpxchg8b`. |
| 1995 | Pentium Pro | Out-of-order execution, `cmov`. Every modern x86 core is a descendant of this design idea: the x86 instructions are decoded into simpler internal *micro-operations*. |
| 1997–2004 | Pentium MMX, III, 4 | SIMD: MMX (64-bit integer vectors), SSE (128-bit float), SSE2 (128-bit double and integer), SSE3. |
| 2003 | AMD Opteron, Athlon 64 | **AMD64**: the 64-bit extension, designed by AMD (specification published in 2000). 16 general-purpose registers of 64 bits, RIP-relative addressing, a new 64-bit mode. |
| 2004 | Intel Xeon "Nocona", Pentium 4 "Prescott" | Intel adopts AMD's design, first as *EM64T* / *IA-32e*, later named **Intel 64**. |
| 2008– | Core i7 (Nehalem) and later | SSE4.2, `popcnt`; then AVX (2011), AVX2, FMA, BMI1/BMI2 (2013), AVX-512 (2016 in Xeon Phi, 2017 in Xeon), AMX (2023), APX and AVX10 announced 2023. |

Intel had its own, incompatible 64-bit architecture, **IA-64** (Itanium), which is *not* x86 and is not covered here. AMD's backward-compatible extension won in the market, and Intel implemented it.

### 1.2 The names

All of these mean the same architecture:

| Name | Who uses it |
|---|---|
| **x86-64**, **x86_64** | Generic. `x86_64` (with an underscore) is the GNU target name: `x86_64-linux-gnu`, `uname -m`. |
| **AMD64** | AMD's name. Debian and Ubuntu package architecture (`amd64`), the Go toolchain, the Windows/Linux kernel source directories. |
| **Intel 64** | Intel's name (formerly EM64T and IA-32e). |
| **x64** | Microsoft's name (Visual Studio, Windows documentation). |

`IA-32`, `i386`, `i686` and `x86` usually mean the 32-bit architecture. In this series, "x86" alone means the whole family, and "x86-64" means 64-bit mode.

```console
$ uname -m
x86_64
$ gcc -dumpmachine
x86_64-suse-linux
```

`gcc -dumpmachine` prints the target *triplet* (architecture, vendor, operating system). On Debian it prints `x86_64-linux-gnu`; only the vendor part differs.

### 1.3 Intel and AMD: one ISA, two manuals

AMD and Intel processors run the same programs. Each company publishes its own manual: the *Intel 64 and IA-32 Architectures Software Developer's Manual* (SDM) and the *AMD64 Architecture Programmer's Manual* (APM). They agree on everything a normal program uses. The small differences that exist matter mostly to operating systems and to people who read the manuals closely:

- **Fast system call instructions.** In 64-bit mode both vendors support `syscall`/`sysret`, which is what Linux uses. Intel also supports `sysenter` in 64-bit mode; AMD does not. In 32-bit compatibility mode, AMD supports `syscall` and Intel does not.
- **Undefined details.** For example, after `bsf`/`bsr` with a zero source the destination register is "undefined" in Intel's manual; AMD documents that it is left unchanged, and recent Intel cores behave the same way. Never rely on it: use `tzcnt`/`lzcnt` ([guide 02](02-instruction-set.md)).
- **Vendor-specific extensions.** AMD shipped 3DNow!, SSE4a, XOP and FMA4 (all abandoned or removed in recent cores); Intel shipped TSX (since disabled on most parts), SGX and AMX. The common baseline grows over time, and AMD has implemented AVX-512 since Zen 4.
- **Virtualization** (Intel VT-x vs AMD-V/SVM) and some system registers (MSRs) are different. They do not concern user programs.

Use `cpuid` to find out what a processor supports, never the vendor name. [Guide 02](02-instruction-set.md) has a `cpuid` demo.

### 1.4 The design in one paragraph

x86-64 is a **CISC** ("complex instruction set computer") architecture with **variable-length instructions** (1 to 15 bytes). Most instructions can take a **memory operand** directly (`add rax, [rbx]` loads and adds in one instruction), unlike ARM64, where only loads and stores touch memory. Most arithmetic is **two-operand and destructive**: `add rax, rbx` means `rax = rax + rbx`, so the first source is overwritten (the newer VEX-encoded instructions such as `andn` and AVX are three-operand). There are **16 general-purpose registers** of 64 bits, a **flags register** that almost every arithmetic instruction writes, a **hardware stack** used by `call`, `ret`, `push` and `pop`, and 16 or 32 **vector registers** (XMM/YMM/ZMM). It is **little-endian**. Unaligned memory accesses are allowed and fast for ordinary loads and stores.

| | x86-64 | ARM64 (AArch64) |
|---|---|---|
| Instruction length | 1–15 bytes | always 4 bytes |
| General-purpose registers | 16 (`rax`…`r15`) | 31 (`x0`…`x30`) + zero register |
| Operands | 2-operand, memory operands allowed | 3-operand, load/store architecture |
| Return address | pushed on the stack by `call` | in register `x30` (link register) |
| Flags | written by most arithmetic | only by instructions with an `s` suffix (`adds`) and `cmp` |
| Large constants | `mov r64, imm64` in one instruction | `movz` + up to 3 `movk` |
| Memory ordering | strong (TSO) | weak |

### 1.5 What you need to know already

You should be able to read C, know what a pointer is, and be comfortable with binary and hexadecimal numbers and two's complement. You do not need to know any other assembly language.

---

## 2. Operating modes

An x86-64 processor can run in several **modes**. Each mode changes the default size of operands and addresses, which registers exist, and how memory is addressed. A user program on 64-bit Linux runs in **64-bit mode**, and nearly all of this series is about it. The other modes matter for booting, for running old code, and for understanding why some instructions look the way they do. [Guide 06](06-system-programming-and-bare-metal.md) switches between them on a real (emulated) machine.

| Mode | Sub-mode | Default operand / address size | Used for |
|---|---|---|---|
| **Real mode** | — | 16 / 16 bits (segment:offset, 1 MiB) | The state after reset; BIOS boot code. No protection. |
| **Protected mode** | (with optional virtual-8086 sub-mode) | 32 / 32 (or 16 / 16) | 32-bit operating systems; a step on the way to long mode. |
| **Long mode** (IA-32e) | **64-bit mode** | **32 / 64** | 64-bit operating systems and programs. Everything in this series. |
| | **Compatibility mode** | 32 / 32 (or 16 / 16) | Running 32-bit programs under a 64-bit kernel. |
| **System Management Mode** (SMM) | — | special | Firmware code, invisible to the OS. |

Notice the first line of 64-bit mode: **the default operand size is 32 bits**, not 64. An instruction such as `add eax, ebx` needs no prefix; `add rax, rbx` needs a **REX.W** prefix byte (`0x48`). The default *address* size is 64 bits. Section [10](#10-partial-registers-zero-extension-and-merging) explains a consequence of this design: writing a 32-bit register clears the upper half.

Some things changed in 64-bit mode compared with 32-bit protected mode:

- **Segmentation is mostly gone.** The `CS`, `DS`, `ES` and `SS` segment bases are treated as 0 and their limits are not checked. Only `FS` and `GS` keep a base address, and operating systems use them for thread-local storage (section [11](#11-rip-rflags-and-the-segment-registers)).
- **RIP-relative addressing** is new: an instruction can address memory relative to the address of the next instruction. This makes position-independent code cheap.
- **Some instructions were removed**: `pusha`/`popa`, `aaa`/`daa` and the other BCD instructions, `bound`, `into`, `les`/`lds`, the one-byte `inc`/`dec` encodings (`0x40`–`0x4F`, reused as REX prefixes), `push`/`pop` of `CS`/`DS`/`ES`/`SS`.
- **Addresses must be canonical.** With 48-bit virtual addresses (4-level paging), bits 63…47 of an address must all be equal. User space on Linux uses the lower half (up to `0x00007fffffffffff`), the kernel the upper half. A non-canonical address causes a general-protection fault (`SIGSEGV` on Linux, or `SIGBUS` in some cases). Processors with 5-level paging use 57-bit addresses.

You can see the mode of a program in its ELF header: a 64-bit program is `ELF64`, `Machine: Advanced Micro Devices X86-64`; a 32-bit one is `ELF32`, `Machine: Intel 80386`. The kernel switches the CPU between 64-bit and compatibility mode when it switches between processes. (The **x32 ABI** is a third flavour: 64-bit mode with 32-bit pointers. It is rarely used, and many distributions build their kernels without it or disable it by default.)

---

## 3. Extensions and the x86-64 microarchitecture levels

### 3.1 The extension landscape

The base AMD64 ISA already includes SSE and SSE2. Everything after that is an **extension** that a processor may or may not have. You test for each one with the `cpuid` instruction ([guide 02](02-instruction-set.md)), and on Linux the kernel shows them in `/proc/cpuinfo`. The most important ones:

| Extension | Adds | Covered in |
|---|---|---|
| x87, MMX | legacy floating point, 64-bit integer SIMD | [04](04-floating-point-and-simd.md) |
| SSE, SSE2 (baseline) | 16 XMM registers, scalar and packed float/double/integer | [04](04-floating-point-and-simd.md) |
| SSE3, SSSE3, SSE4.1, SSE4.2 | horizontal ops, shuffles, `pshufb`, `pcmpistri`, `crc32` | [04](04-floating-point-and-simd.md) |
| POPCNT, LZCNT (ABM) | `popcnt`, `lzcnt` | [02](02-instruction-set.md) |
| CMPXCHG16B | 16-byte compare-and-swap | [05](05-advanced-topics.md) |
| AVX, AVX2, FMA, F16C | 256-bit YMM registers, 3-operand VEX encoding, fused multiply-add | [04](04-floating-point-and-simd.md) |
| BMI1, BMI2, ADX | `andn`, `blsr`, `tzcnt`, `pdep`, `pext`, `shlx`, `mulx`, `adcx`/`adox` | [02](02-instruction-set.md) |
| MOVBE | load/store with byte swap | [02](02-instruction-set.md) |
| AVX-512 (F, CD, BW, DQ, VL, …) | 32 ZMM registers of 512 bits, mask registers `k0`–`k7`, EVEX encoding | [04](04-floating-point-and-simd.md) |
| AVX10 | the newer, versioned packaging of AVX-512 features | [04](04-floating-point-and-simd.md) |
| AES-NI, PCLMULQDQ, SHA, VAES, GFNI | cryptography helpers | [04](04-floating-point-and-simd.md) |
| RDRAND, RDSEED | hardware random numbers | [02](02-instruction-set.md) |
| CET (shadow stack, IBT) | control-flow protection: `endbr64`, shadow stack | [05](05-advanced-topics.md) |
| APX | 32 general-purpose registers, 3-operand integer forms (announced by Intel in 2023) | [05](05-advanced-topics.md) |

The flags of the machine used for this guide (a 2019 Coffee Lake laptop CPU) include `sse4_2 avx avx2 fma bmi1 bmi2 adx popcnt movbe rdrand rdseed` and no `avx512*`:

```console
$ grep -m1 -o -w -E 'sse4_2|avx2|fma|bmi1|bmi2|adx|abm|movbe|rdrand|rdseed|avx512f|shstk|ibt' /proc/cpuinfo | tr '\n' ' '; echo
fma sse4_2 movbe rdrand abm bmi1 avx2 bmi2 rdseed adx
```

(`abm` is how Linux names the LZCNT support bit on Intel CPUs.)

### 3.2 The x86-64-v1 … v4 levels

Testing dozens of feature bits one by one is impractical for compilers and distributions. In 2020, AMD, Intel, Red Hat and SUSE agreed on four **microarchitecture levels**, defined in the x86-64 System V psABI (the ABI document). Each level includes the previous one:

| Level | Adds | Roughly matches |
|---|---|---|
| **x86-64** (v1, baseline) | CMOV, CMPXCHG8B, x87, FXSR, MMX, SCE (`syscall`), SSE, SSE2 | every x86-64 CPU (2003) |
| **x86-64-v2** | CMPXCHG16B, LAHF/SAHF in 64-bit mode, POPCNT, SSE3, SSSE3, SSE4.1, SSE4.2 | Intel Nehalem (2008), AMD Bulldozer (2011) and later |
| **x86-64-v3** | AVX, AVX2, BMI1, BMI2, F16C, FMA, LZCNT, MOVBE, OSXSAVE | Intel Haswell (2013), AMD Excavator (2015) and later, but not every low-end Intel Atom/Pentium/Celeron |
| **x86-64-v4** | AVX512F, AVX512BW, AVX512CD, AVX512DQ, AVX512VL | Intel Skylake-SP (2017) server parts, AMD Zen 4 (2022) and later; most Intel client CPUs since Alder Lake lack it |

Why they matter:

- **Compilers** accept `-march=x86-64-v2`/`v3`/`v4` to use exactly those features, and the resulting program runs on any CPU of that level or newer.
- **Distributions** pick a baseline: RHEL 9 requires x86-64-v2 and RHEL 10 requires x86-64-v3; other distributions build for the baseline and offer optimized libraries separately.
- **glibc** loads optimized copies of shared libraries from `glibc-hwcaps/x86-64-v3/` (and v2, v4) subdirectories when the CPU supports that level. The dynamic loader tells you which levels it detected:

```console
$ /lib64/ld-linux-x86-64.so.2 --help | sed -n '/Subdirectories of glibc-hwcaps/,$p'
Subdirectories of glibc-hwcaps directories, in priority order:
  x86-64-v4
  x86-64-v3 (supported, searched)
  x86-64-v2 (supported, searched)
```

The compiler's predefined macros show what each level turns on. This loop prints the feature macros that each level adds to the previous one:

```console
$ prev=x86-64; for l in x86-64-v2 x86-64-v3 x86-64-v4; do echo "$l adds:"; comm -13 <(gcc -march=$prev -dM -E - </dev/null | sort) <(gcc -march=$l -dM -E - </dev/null | sort) | grep -v -e FP_FAST -e BIGGEST | awk '{print "  " $2}' | tr -d '\n'; echo; prev=$l; done
x86-64-v2 adds:
  __CRC32__  __GCC_HAVE_SYNC_COMPARE_AND_SWAP_16  __LAHF_SAHF__  __POPCNT__  __SSE3__  __SSE4_1__  __SSE4_2__  __SSSE3__
x86-64-v3 adds:
  __AVX2__  __AVX__  __BMI2__  __BMI__  __F16C__  __FMA__  __LZCNT__  __MOVBE__  __XSAVE__
x86-64-v4 adds:
  __AVX512BW__  __AVX512CD__  __AVX512DQ__  __AVX512F__  __AVX512VL__  __EVEX256__
```

(`__CRC32__` appears because SSE4.2 includes the `crc32` instruction; `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_16` is CMPXCHG16B.) A C program can ask at run time; GCC and Clang accept the level names in `__builtin_cpu_supports`:

```c
// file: levels.c
#include <stdio.h>

int main(void) {
    __builtin_cpu_init();
    printf("x86-64-v2: %s\n", __builtin_cpu_supports("x86-64-v2") ? "yes" : "no");
    printf("x86-64-v3: %s\n", __builtin_cpu_supports("x86-64-v3") ? "yes" : "no");
    printf("x86-64-v4: %s\n", __builtin_cpu_supports("x86-64-v4") ? "yes" : "no");
    return 0;
}
```

```console
$ gcc -O2 levels.c -o levels && ./levels
x86-64-v2: yes
x86-64-v3: yes
x86-64-v4: no
$ qemu-x86_64 -cpu qemu64 ./levels
x86-64-v2: no
x86-64-v3: no
x86-64-v4: no
```

The second run uses QEMU's user-mode emulator with the plain `qemu64` CPU model, which offers only the baseline. QEMU is a handy way to test that a program does not accidentally depend on newer features.

### 3.3 What happens when a feature is missing

A processor that meets an instruction it does not implement raises the *invalid opcode* exception (`#UD`), and Linux turns that into the signal `SIGILL` ("Illegal instruction"). This program uses an AVX-512 instruction, which this CPU lacks:

```asm
// file: needs_avx512.S
    .intel_syntax noprefix
    .global _start
    .text
_start:
    vpxorq  zmm0, zmm0, zmm0    # AVX-512F: zero a 512-bit register
    mov     eax, 60             # exit(0)
    xor     edi, edi
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static needs_avx512.S -o needs_avx512
$ ulimit -c 0; ./needs_avx512; echo "exit status: $?"
bash: line 1: <any> Illegal instruction <any>./needs_avx512
exit status: 132
```

Exit status 132 is 128 + 4, and 4 is the number of `SIGILL`. (`ulimit -c 0` stops the shell from writing a core file.) The assembler accepted the instruction: assemblers do not check what your CPU supports. Program crashes like this one on customers' older machines are why you either target a level explicitly or test with `cpuid` at run time and dispatch ([guide 04](04-floating-point-and-simd.md)). QEMU 11.1's `-cpu max` model does not emulate AVX-512 either, so AVX-512 code in this series is labeled as not run.

---

## 4. The toolchain

### 4.1 Installing

On a 64-bit Linux PC everything runs natively; no emulator or cross-compiler is needed.

```sh
# Debian / Ubuntu
sudo apt install build-essential clang nasm gdb binutils qemu-user qemu-system-x86
# Fedora
sudo dnf install gcc clang nasm gdb binutils qemu-user qemu-system-x86
# openSUSE
sudo zypper install gcc clang nasm gdb binutils qemu-linux-user qemu-x86
# Arch Linux
sudo pacman -S base-devel clang nasm gdb qemu-user qemu-system-x86
```

On macOS and Windows, use a Linux virtual machine, a container or WSL2: the system calls, the object file format and parts of the calling convention differ ([guide 03](03-functions-abi-and-os.md) and [guide 05](05-advanced-topics.md) describe the differences).

### 4.2 The tools and what each one does

| Tool | Package | Role |
|---|---|---|
| `gcc` | GCC | **Driver**: runs the preprocessor, compiler, assembler and linker for you. Use it to build `.S` files too. |
| `as` | binutils | The **GNU assembler** (GAS). Turns assembly into an object file (`.o`). Default syntax: AT&T; `.intel_syntax noprefix` switches to Intel. |
| `clang` | LLVM | Driver with an **integrated assembler** (it does not run `as`). Accepts the same GAS syntax, with a few differences. |
| `nasm` | NASM | The **Netwide Assembler**: an independent assembler with its own Intel-style syntax and a powerful macro language. Popular in tutorials, operating-system projects and some libraries (for example FFmpeg, x264, libjpeg-turbo). |
| `ld` | binutils | The **linker**: combines object files and libraries into an executable or shared library. `ld.bfd` is GNU's classic linker; `gold`, `lld` (LLVM) and `mold` are alternatives. |
| `objdump` | binutils | **Disassembler** and object-file dumper. `objdump -d -M intel` shows Intel syntax. |
| `readelf` | binutils | Shows ELF headers, sections, segments, symbols, relocations. |
| `nm` | binutils | Lists symbols. |
| `strip`, `objcopy`, `size`, `strings`, `addr2line` | binutils | Remove symbols, convert formats, show section sizes, find strings, map addresses to source lines. |
| `gdb` | GDB | **Debugger**: step instruction by instruction, look at registers and memory ([section 21](#21-first-steps-with-gdb), more in [guide 05](05-advanced-topics.md)). |
| `qemu-x86_64` | QEMU | User-mode emulator: runs a Linux program with a chosen CPU model. |
| `qemu-system-x86_64` | QEMU | Full-system emulator: a whole PC, for bare-metal code ([guide 06](06-system-programming-and-bare-metal.md)). |

```console
$ gcc --version | head -1
gcc (SUSE Linux) 16.2.1 20261106
$ clang --version | head -1
clang version 23.1.7
$ as --version | head -1
GNU assembler (GNU Binutils; openSUSE Tumbleweed) 2.47.0.20260921-3
$ ld --version | head -1
GNU ld (GNU Binutils; openSUSE Tumbleweed) 2.47.0.20260921-3
$ nasm -v
NASM version 3.02 compiled on
$ gdb --version | head -1
GNU gdb (GDB; openSUSE Tumbleweed) 17.2
```

(This NASM build prints an empty compile date. Official builds print one.)

### 4.3 `.s` versus `.S`, and the file extensions

| Extension | Meaning |
|---|---|
| `.S` (capital) | Assembly that goes through the **C preprocessor** first. You can use `#include`, `#define`, `#ifdef` and `//` or `/* */` comments. **This series uses `.S` for GAS sources.** |
| `.s` (lower case) | Plain assembly, passed directly to the assembler. Compilers write this (`gcc -S`). |
| `.asm` (or `.nasm`) | NASM source, by convention. |
| `.o` | Relocatable object file (ELF). |
| `.a`, `.so` | Static library (archive of `.o`), shared library. |

GAS on x86 uses `#` as its comment character, anywhere on a line. In a `.S` file the preprocessor also removes `//` and `/* */` comments before the assembler sees them. That is why the files in this series start with `// file: name.S` and use `#` for comments next to instructions: `#` works in both `.s` and `.S` files. In a plain `.s` file, `//` is **not** a comment on x86 (the assembler reads `/` as division). NASM uses `;` for comments.

---

## 5. The build pipeline

Building an assembly program involves the same steps as building a C program, minus the compiler proper:

```
 hello.S ──cpp──► hello.s ──as──► hello.o ──ld──► hello (ELF executable)
 (source)   preprocess   assemble   (object)  link   (+ crt1.o, libc.so, ...)

 hello.asm ─────────────nasm──────► hello.o ──ld or gcc──► hello
```

`gcc -v` shows the programs the driver runs. Here is a no-libc program built step by step, with each tool run by hand:

```asm
// file: steps.S
#define EXIT_STATUS 3       // the C preprocessor runs first on .S files

    .intel_syntax noprefix
    .global _start
    .text
_start:
    mov     edi, EXIT_STATUS    # first syscall argument
    mov     eax, 60             # 60 = exit
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -E steps.S -o steps.s
$ grep -n 'mov     edi' steps.s
$ as steps.s -o steps.o
$ ld steps.o -o steps
$ ./steps; echo "exit status: $?"
exit status: 3
```

1. `gcc -E` runs only the preprocessor: `EXIT_STATUS` became `3`, the `//` comment disappeared, and runs of spaces were squeezed (the preprocessor tokenizes the text as if it were C).
2. `as` assembled the result into an object file.
3. `ld` linked it into an executable. With no C runtime, the entry point is the symbol `_start`, `ld`'s default.

The same thing in one step: `gcc -nostdlib -static steps.S -o steps`. `-nostdlib` means "do not link the C library or the C start-up files"; `-static` asks for a static executable (no dynamic loader). Use `gcc -v` (or `-###` for a dry run) to watch the driver:

```console
$ gcc -### -nostdlib -static steps.S -o steps 2>&1 | grep -oE '(^| )"?/[^ ]*/(cc1|as|collect2)"?' | sed 's|.*/||; s|"||'
cc1
as
collect2
```

`cc1` is GCC's compiler proper, run here in preprocessor mode; `as` is the assembler; `collect2` is a small wrapper that runs `ld`. With `-save-temps`, GCC keeps the intermediate `.s` and `.o` files next to the output.

Building with the C library (`gcc hello.S -o hello`, no `-nostdlib`) adds the C start-up files (`crt1.o`, `crti.o`, `crtn.o`) and `-lc`. Then the C runtime provides `_start`, which calls *your* `main`. [Guide 03](03-functions-abi-and-os.md) traces process start-up in detail.

### 5.1 PIE or not PIE: check your compiler's default

A **position-independent executable** (PIE) can be loaded at any address, which allows address-space layout randomization (ASLR) for the main program. Most distributions configure GCC to build PIE by default (Debian, Ubuntu, Fedora, Arch). The openSUSE GCC used for this guide does not, while Clang does. Check yours:

```c
// file: empty.c
int main(void) { return 0; }
```

```console
$ gcc empty.c -o empty_gcc && readelf -h empty_gcc | grep Type
  Type:                              EXEC (Executable file)
$ clang empty.c -o empty_clang && readelf -h empty_clang | grep Type
  Type:                              DYN (Position-Independent Executable file)
$ gcc -pie -fPIE empty.c -o empty_pie && readelf -h empty_pie | grep Type
  Type:                              DYN (Position-Independent Executable file)
```

Code that works in a PIE also works in a non-PIE executable, but not the other way round. **All examples in this series are written to work as PIE**, so they build the same way on every distribution. Section [15](#15-position-independent-code-and-absolute-addresses) shows what breaks and why.

---

## 6. First programs

### 6.1 The smallest program: exit with a status

This program uses no C library. It asks the Linux kernel to end the process with exit status 42.

```asm
// file: exit42.S
// The smallest x86-64 Linux program: exit(42) with a raw system call.

    .intel_syntax noprefix  # Intel operand order, no % on registers
    .global _start          # make the entry point visible to the linker
    .text                   # what follows goes into the code section

_start:                     # the linker's default entry point
    mov     edi, 42         # rdi = first syscall argument: the status
    mov     eax, 60         # rax = syscall number: 60 is exit on x86-64
    syscall                 # enter the kernel

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static exit42.S -o exit42
$ ./exit42; echo "exit status: $?"
exit status: 42
```

What happened:

1. `.intel_syntax noprefix` tells GAS to read **Intel syntax**: destination first, registers without a `%` prefix. Without it, GAS expects AT&T syntax ([section 8](#8-three-syntaxes-att-intel-and-nasm)).
2. `mov edi, 42` writes 42 into the low 32 bits of `rdi`, and (a rule explained in [section 10](#10-partial-registers-zero-extension-and-merging)) clears the upper 32 bits. It is one byte shorter than `mov rdi, 42` and does the same thing.
3. On x86-64 Linux, `rax` holds the system call number and `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9` hold up to six arguments. The result comes back in `rax`.
4. `syscall` switches to the kernel, which runs `exit(42)` and never returns.

On ARM64 the same program is `mov x0, #42; mov x8, #93; svc #0`: different registers, a different syscall number, the same idea. Syscall numbers are per architecture: `exit` is 60 on x86-64, 93 on ARM64 and 1 on 32-bit x86.

### 6.2 Hello, world with system calls

```asm
// file: hello_raw.S
// Hello world without libc: write(1, msg, len), then exit(0).

    .intel_syntax noprefix
    .global _start

    .section .rodata            # read-only data
msg:
    .ascii  "Hello, x86-64!\n"
    .equ    len, . - msg        # the assembler computes the length: 15

    .text
_start:
    mov     eax, 1              # 1 = write
    mov     edi, 1              # fd 1 = stdout
    lea     rsi, [rip + msg]    # rsi = address of msg, relative to RIP
    mov     edx, offset len     # number of bytes (see below for 'offset')
    syscall                     # rax = bytes written (or -errno)

    mov     eax, 60             # 60 = exit
    xor     edi, edi            # status 0 (xor reg,reg is the idiom for zero)
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static hello_raw.S -o hello_raw
$ ./hello_raw
Hello, x86-64!
$ clang -nostdlib -static hello_raw.S -o hello_raw_clang && ./hello_raw_clang
Hello, x86-64!
```

Three new ideas:

- **`lea rsi, [rip + msg]`** ("load effective address") computes the *address* of `msg` without reading memory. The address is encoded as a distance from the next instruction, so the code works wherever it is loaded. This is the standard way to get the address of data in 64-bit code. ARM64 uses `adr` or `adrp` + `add` for the same job.
- **`. - msg`**: `.` is the current location. Subtracting the address of `msg` gives the string length. `.equ` defines a symbolic constant.
- **`offset len`**: in Intel syntax, a bare symbol as an operand normally means *the memory at that address* (`mov edx, len` could mean "load 4 bytes from address `len`"). GAS guesses that you want the value of `len` because it is a constant, but Clang's integrated assembler does not, and its program crashes with a segmentation fault. The keyword `offset` says "the value of the symbol, as an immediate" and works in both. [Section 8.4](#84-the-intel-syntax-ambiguity-symbol-or-memory) shows the two assemblers disagreeing.
- **`xor edi, edi`** is the usual way to zero a register: two bytes, and the processor recognizes it as a "zeroing idiom" that does not depend on the old value.

### 6.3 Checking the result of a system call

A system call returns a negative error number in `rax` on failure (for example `-9` is `-EBADF`, "bad file descriptor"). This version writes to file descriptor 99, which is not open, and returns the result as the exit status:

```asm
// file: write_error.S
    .intel_syntax noprefix
    .global _start
    .section .rodata
msg:    .ascii "x"
    .text
_start:
    mov     eax, 1              # write(99, msg, 1)
    mov     edi, 99
    lea     rsi, [rip + msg]
    mov     edx, 1
    syscall                     # rax = -9 (-EBADF)
    neg     eax                 # 9
    mov     edi, eax            # exit status = errno
    mov     eax, 60
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static write_error.S -o write_error
$ ./write_error; echo "exit status: $?"
exit status: 9
$ grep -w EBADF /usr/include/asm-generic/errno-base.h
#define	EBADF		 9	/* Bad file number */
```

The C library's `write()` wrapper turns that `-9` into a return value of `-1` and sets `errno = 9`. Raw system calls give you the negative number directly. All the details (which registers the kernel clobbers: `rcx` and `r11`; why the fourth argument is in `r10` rather than `rcx`) are in [guide 03](03-functions-abi-and-os.md).

### 6.4 Hello, world with the C library

Usually you let the C runtime start the program and write `main` in assembly:

```asm
// file: hello_libc.S
// main() in assembly, calling printf from the C library.

    .intel_syntax noprefix
    .global main

    .section .rodata
fmt:
    .asciz  "Hello from main, the year is %d\n"   # .asciz adds a 0 byte

    .text
main:
    push    rbx                     # keep the stack 16-byte aligned (see below)
    lea     rdi, [rip + fmt]        # 1st argument: the format string
    mov     esi, 2026               # 2nd argument
    xor     eax, eax                # al = 0: no vector registers used (varargs rule)
    call    printf@PLT              # call through the PLT (works in PIE and non-PIE)
    xor     eax, eax                # return 0 from main
    pop     rbx
    ret

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc hello_libc.S -o hello_libc && ./hello_libc
Hello from main, the year is 2026
$ gcc -pie hello_libc.S -o hello_libc_pie && ./hello_libc_pie
Hello from main, the year is 2026
$ clang hello_libc.S -o hello_libc_clang && ./hello_libc_clang
Hello from main, the year is 2026
```

New ideas, all covered in depth in [guide 03](03-functions-abi-and-os.md):

- **`call printf@PLT`** pushes the return address on the stack and jumps to `printf`. `@PLT` asks for a call through the *procedure linkage table*, the stub that finds `printf` inside the shared C library at run time. (A plain `call printf` also works with modern GAS and `ld`, which create the PLT entry anyway; writing `@PLT` states the intent.)
- **Arguments** go in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` (System V AMD64 ABI). For a function with a variable argument list like `printf`, `al` must hold an upper bound on the number of vector registers used for arguments; 0 here.
- **Stack alignment.** The ABI requires `rsp` to be a multiple of 16 *at the moment of a `call`*. On entry to `main`, `rsp` is 8 bytes off (the `call` that reached `main` pushed an 8-byte return address). One `push` fixes that. Forgetting this is the classic cause of crashes inside `printf`: it may use aligned SSE stores to the stack.
- **`rbx` is callee-saved**: if a function changes it, it must restore it. We pushed and popped it only for alignment, which is a common trick (`sub rsp, 8` / `add rsp, 8` works too).
- `ret` pops the return address and jumps there. `main` returns its result in `eax`.
- **`.section .note.GNU-stack,"",@progbits`** at the end declares an empty section that tells the linker "this code does not need an executable stack". Without it, `ld` 2.47 prints `warning: ... missing .note.GNU-stack section implies executable stack` and makes the stack executable, which is a security weakness. The C compiler adds this line to every file it generates; in hand-written assembly you add it yourself. **Every GAS example in this series ends with it**, even those that do not use libc.

On ARM64 the same function saves `x29` and `x30` with `stp`, because `bl` puts the return address in a register instead of on the stack.

### 6.5 Command-line arguments, with libc

`main(int argc, char **argv)` receives `argc` in `edi` and `argv` in `rsi`. This program prints each argument with `puts`:

```asm
// file: args_libc.S
// Print argc, then each argv[i] on its own line.

    .intel_syntax noprefix
    .global main
    .section .rodata
fmt_argc:   .asciz "argc = %d\n"
fmt_arg:    .asciz "argv[%d] = %s\n"

    .text
main:
    push    rbx                     # rbx, r12, r13: callee-saved, survive calls
    push    r12
    push    r13                     # 3 pushes: rsp is now 16-byte aligned
    mov     r12d, edi               # r12 = argc
    mov     r13, rsi                # r13 = argv

    lea     rdi, [rip + fmt_argc]
    mov     esi, r12d
    xor     eax, eax
    call    printf@PLT

    xor     ebx, ebx                # i = 0
1:  cmp     ebx, r12d               # while (i < argc)
    jge     2f                      # "2f" = label 2, searching forward
    lea     rdi, [rip + fmt_arg]
    mov     esi, ebx                # i
    mov     rdx, [r13 + rbx*8]      # argv[i]: base + index*8
    xor     eax, eax
    call    printf@PLT
    inc     ebx
    jmp     1b                      # "1b" = label 1, searching backward
2:
    xor     eax, eax
    pop     r13
    pop     r12
    pop     rbx
    ret

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc args_libc.S -o args_libc
$ ./args_libc one "two words" 3
argc = 4
argv[0] = ./args_libc
argv[1] = one
argv[2] = two words
argv[3] = 3
```

`[r13 + rbx*8]` is a scaled-index memory operand: the address of `argv[i]` is `argv + i*8`, because each pointer is 8 bytes. The numeric labels `1:` and `2:` with `1b`/`2f` references are *local labels* ([section 18](#18-symbols-and-labels)). The loop uses `cmp`/`jge`, explained in [guide 02](02-instruction-set.md).

### 6.6 Command-line arguments, without libc

Without the C runtime, nobody calls `main`. The kernel starts the program at `_start` with this layout on the stack (the full picture, including the auxiliary vector, is in [guide 03](03-functions-abi-and-os.md)):

```
 rsp ──► argc                    (8 bytes)
         argv[0]  ─► "./prog"
         argv[1]
         ...
         NULL
         envp[0]  ─► "HOME=/home/..."
         ...
         NULL
         auxiliary vector ...
```

This program prints each argument followed by a newline, with only `write` system calls. It computes string lengths itself:

```asm
// file: args_raw.S
// echo-like program without libc: prints each argv[i] (i >= 1) on its own line.

    .intel_syntax noprefix
    .global _start
    .section .rodata
newline: .ascii "\n"

    .text
_start:
    mov     r12, [rsp]              # r12 = argc
    lea     r13, [rsp + 8]          # r13 = &argv[0]
    mov     ebx, 1                  # i = 1 (skip the program name)
.Lnext:
    cmp     rbx, r12
    jae     .Ldone
    mov     rsi, [r13 + rbx*8]      # rsi = argv[i]

    # strlen: count bytes until the terminating 0
    xor     edx, edx                # rdx = length = 0
.Lstrlen:
    cmp     byte ptr [rsi + rdx], 0
    je      .Lhave_len
    inc     rdx
    jmp     .Lstrlen
.Lhave_len:
    mov     eax, 1                  # write(1, argv[i], length)
    mov     edi, 1
    syscall
    mov     eax, 1                  # write(1, "\n", 1)
    mov     edi, 1
    lea     rsi, [rip + newline]
    mov     edx, 1
    syscall
    inc     rbx
    jmp     .Lnext
.Ldone:
    mov     eax, 60                 # exit(argc - 1)
    lea     rdi, [r12 - 1]
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static args_raw.S -o args_raw
$ ./args_raw alpha beta "gamma delta"; echo "exit status: $?"
alpha
beta
gamma delta
exit status: 3
```

Notes:

- **`byte ptr`**: in `cmp byte ptr [rsi + rdx], 0`, nothing else tells the assembler the operand size (the immediate 0 could be any size, and the memory operand has no size). Intel syntax uses `byte ptr`, `word ptr`, `dword ptr`, `qword ptr`. NASM writes `byte [rsi + rdx]`; AT&T puts a suffix on the mnemonic, `cmpb`.
- `.Lnext`, `.Lstrlen`: labels starting with `.L` are **local to the assembler**. They do not appear in the symbol table of the object file, which keeps disassembly and debugger output clean.
- `lea rdi, [r12 - 1]` computes `argc - 1` without touching the flags: `lea` is often used for plain arithmetic ([section 13](#13-lea-address-arithmetic-without-memory)).
- We did not save any registers: `_start` is not a function and has no caller. The kernel clears all general-purpose registers before starting a process, but do not depend on that: the ABI only guarantees `rsp` and `rdx` (which holds a function pointer for `atexit`, or 0).

### 6.7 The same programs in NASM

NASM is a separate assembler with its own syntax. It produces an ELF object file that you link with `ld` (no C runtime) or with `gcc` (with the C runtime).

```nasm
; file: hello_nasm.asm
; Hello world in NASM syntax, no libc.

        default rel                 ; [msg] means [rel msg]: RIP-relative
        global  _start

        section .rodata
msg:    db      "Hello from NASM!", 10   ; 10 = newline
len:    equ     $ - msg                  ; $ = current location

        section .text
_start:
        mov     eax, 1              ; write
        mov     edi, 1              ; stdout
        lea     rsi, [msg]          ; RIP-relative thanks to "default rel"
        mov     edx, len
        syscall
        mov     eax, 60             ; exit(0)
        xor     edi, edi
        syscall
```

```console
$ nasm -f elf64 hello_nasm.asm -o hello_nasm.o
$ ld hello_nasm.o -o hello_nasm
$ ./hello_nasm
Hello from NASM!
```

Differences you can already see:

- **Comments** start with `;`. **Directives** have no leading dot: `global`, `section`, `db`, `equ`.
- **`default rel`** makes plain `[msg]` RIP-relative. Without it, NASM encodes an absolute 32-bit address, which fails in a PIE ([section 15](#15-position-independent-code-and-absolute-addresses)). Put `default rel` at the top of every 64-bit NASM file.
- **`$`** is the current location (GAS uses `.`). `db` defines bytes; strings in quotes are allowed inside `db`.
- `-f elf64` chooses the output format (others: `elf32`, `win64`, `macho64`, `bin` for raw binaries).

And `main` with `printf`, linked by GCC:

```nasm
; file: hello_libc_nasm.asm
        default rel
        global  main
        extern  printf              ; NASM wants external symbols declared

        section .rodata
fmt:    db      "NASM calls printf: %d + %d = %d", 10, 0

        section .text
main:
        push    rbx                 ; align the stack to 16 bytes
        lea     rdi, [fmt]
        mov     esi, 40
        mov     edx, 2
        lea     ecx, [rsi + rdx]    ; 42
        xor     eax, eax
        call    printf wrt ..plt    ; NASM's spelling of printf@PLT
        xor     eax, eax
        pop     rbx
        ret

        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ nasm -f elf64 hello_libc_nasm.asm -o hello_libc_nasm.o
$ gcc -pie hello_libc_nasm.o -o hello_libc_nasm && ./hello_libc_nasm
NASM calls printf: 40 + 2 = 42
```

`extern printf` declares a symbol defined elsewhere (GAS treats every undefined symbol as external automatically). `call printf wrt ..plt` is NASM's way to call through the PLT. The last line declares an empty `.note.GNU-stack` section, which tells the linker that this object does not need an executable stack; without it, recent `ld` versions warn ([section 17](#17-sections-and-data-directives) explains this).

---

## 7. Looking inside: objdump, readelf and nm

### 7.1 Disassembling with objdump

`objdump -d` disassembles the code sections of an object file or executable. By default it prints AT&T syntax; `-M intel` switches to Intel syntax:

```console
$ gcc -c hello_raw.S -o hello_raw.o
$ objdump -d -M intel hello_raw.o

hello_raw.o:     file format elf64-x86-64


Disassembly of section .text:

0000000000000000 <_start>:
   0:	b8 01 00 00 00       	mov    eax,0x1
   5:	bf 01 00 00 00       	mov    edi,0x1
   a:	48 8d 35 00 00 00 00 	lea    rsi,[rip+0x0]        # 11 <_start+0x11>
  11:	ba 0f 00 00 00       	mov    edx,0xf
  16:	0f 05                	syscall
  18:	b8 3c 00 00 00       	mov    eax,0x3c
  1d:	31 ff                	xor    edi,edi
  1f:	0f 05                	syscall
```

Each line shows the offset, the instruction bytes in hexadecimal, and the instruction. Notice:

- **Instructions have different lengths**: `syscall` is 2 bytes, `mov eax, 1` is 5 bytes (opcode `b8`+register, then a 4-byte immediate `01 00 00 00`, little-endian), `lea` is 7 bytes.
- **`48`** at the start of the `lea` is a **REX.W prefix**: it makes the operation 64-bit. The `mov` instructions on 32-bit registers have no prefix ([section 2](#2-operating-modes): 32 bits is the default operand size).
- **`lea rsi,[rip+0x0]`**: in an object file the address of `msg` is not known yet. The four zero bytes are a placeholder that the linker fills in. `-r` shows the **relocation** that tells the linker what to put there:

```console
$ objdump -dr -M intel hello_raw.o | grep -A1 'lea'
   a:	48 8d 35 00 00 00 00 	lea    rsi,[rip+0x0]        # 11 <_start+0x11>
			d: R_X86_64_PC32	.rodata-0x4
```

`R_X86_64_PC32` means "store the 32-bit distance from here to the target". The `-0x4` compensates for the fact that RIP points to the *next* instruction, 4 bytes after the start of the displacement field. In the linked executable, the placeholder holds the real distance:

```console
$ objdump -d -M intel hello_raw | grep 'lea'
  40100a:	48 8d 35 ef 0f 00 00 	lea    rsi,[rip+0xfef]        # 402000 <msg>
```

`0x401011 + 0xfef = 0x402000`, the address of `msg`. Useful `objdump` options:

| Option | Effect |
|---|---|
| `-d` | disassemble code sections |
| `-D` | disassemble *all* sections (also data, which gives nonsense instructions) |
| `-M intel` | Intel syntax (`-M att` is the default) |
| `-M intel-mnemonic` | Intel mnemonics too (`movsx` instead of `movsbl`, …) |
| `-r` | show relocations inline |
| `-S` | mix in source lines (needs `-g`) |
| `--no-show-raw-insn` | hide the bytes column |
| `--disassemble=SYM` | only one function |
| `-s -j .rodata` | hex dump of one section |
| `-t` | symbol table; `-h` section headers |
| `-b binary -m i386:x86-64 -D` | disassemble a raw binary file |

```console
$ objdump -s -j .rodata hello_raw

hello_raw:     file format elf64-x86-64

Contents of section .rodata:
 402000 48656c6c 6f2c2078 38362d36 34210a    Hello, x86-64!.
```

### 7.2 readelf: the ELF structure

An executable on Linux is an **ELF** file: a header, *sections* (the linker's view: `.text`, `.rodata`, `.data`, `.bss`, symbol tables) and *segments* (the loader's view: which byte ranges to map into memory, with which permissions).

```console
$ readelf -h hello_raw | grep -E 'Class|Type|Machine|Entry'
  Class:                             ELF64
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x401000
$ readelf -SW hello_raw | grep -E '^\s+\[' 
  [Nr] Name              Type            Address          Off    Size   ES Flg Lk Inf Al
  [ 0]                   NULL            0000000000000000 000000 000000 00      0   0  0
  [ 1] .note.gnu.build-id NOTE            00000000004001c8 0001c8 000024 00   A  0   0  4
  [ 2] .text             PROGBITS        0000000000401000 001000 000021 00  AX  0   0  1
  [ 3] .rodata           PROGBITS        0000000000402000 002000 00000f 00   A  0   0  1
  [ 4] .note.gnu.property NOTE            0000000000402010 002010 000030 00   A  0   0  8
  [ 5] .symtab           SYMTAB          0000000000000000 002040 0000c0 18      6   4  8
  [ 6] .strtab           STRTAB          0000000000000000 002100 00002c 00      0   0  1
  [ 7] .shstrtab         STRTAB          0000000000000000 00212c 00004f 00      0   0  1
$ readelf -lW hello_raw | grep -E 'LOAD|GNU_STACK'
  LOAD           0x000000 0x0000000000400000 0x0000000000400000 0x0001ec 0x0001ec R   0x1000
  LOAD           0x001000 0x0000000000401000 0x0000000000401000 0x000021 0x000021 R E 0x1000
  LOAD           0x002000 0x0000000000402000 0x0000000000402000 0x000040 0x000040 R   0x1000
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x10
```

The flags tell the story: `.text` is `AX` (allocated, executable) and ends up in the `R E` segment; `.rodata` is in a read-only segment; the stack is `RW` (not executable) thanks to the `.note.GNU-stack` line. A static non-PIE executable is loaded at `0x400000` by default. A PIE is linked at address 0 and moved by the loader.

### 7.3 nm: the symbols

```console
$ nm hello_raw
0000000000403000 R __bss_start
0000000000403000 R _edata
0000000000403000 R _end
0000000000401000 T _start
000000000000000f a len
0000000000402000 r msg
```

The letter is the symbol type: `T`/`t` = text (code), `R`/`r` = read-only data, `D`/`d` = data, `B`/`b` = BSS, `U` = undefined (to be found in another file), `a` = absolute (a constant such as `len`), `W` = weak. **Upper case means global, lower case means local.** `_start` is global because of `.global`; `msg` is local. The labels starting with `.L` in other examples never appear here. For a dynamically linked program, `nm -D` lists the dynamic symbols, and `U printf` shows the import:

```console
$ nm hello_libc | grep -E ' (main|printf)'
0000000000401156 T main
                 U printf@GLIBC_2.2.5
```

`printf@GLIBC_2.2.5` is a *versioned* symbol: glibc's `printf` has kept the version name it got when glibc first supported x86-64.

---

## 8. Three syntaxes: AT&T, Intel and NASM

The same machine instruction can be written in different ways. You will meet three:

- **AT&T syntax**: the default of the GNU assembler, the output of `gcc -S` and of `objdump -d`, used in Linux kernel sources and GCC inline assembly. It comes from Unix assemblers of the 1970s.
- **Intel syntax**: the syntax of Intel's and AMD's manuals. GAS accepts it after `.intel_syntax noprefix`, and so does Clang. **This series uses it for its main examples.**
- **NASM syntax**: Intel-like, with its own directives and macro language, and a few stricter rules. (YASM, FASM and MASM are related dialects; MASM is Microsoft's assembler for Windows.)

### 8.1 The differences in one table

| Feature | AT&T (GAS default) | Intel (GAS `.intel_syntax noprefix`) | NASM |
|---|---|---|---|
| Operand order | `op src, dst` | `op dst, src` | `op dst, src` |
| Registers | `%rax` | `rax` | `rax` |
| Immediates | `$42`, `$msg` (address) | `42`, `offset msg` | `42`, `msg` |
| Operand size | suffix: `movb movw movl movq` | from the registers, or `byte ptr` … `qword ptr` | from the registers, or `byte` … `qword` |
| Memory operand | `disp(base, index, scale)` | `[base + index*scale + disp]` | `[base + index*scale + disp]` |
| Example | `movl 8(%rbx,%rcx,4), %eax` | `mov eax, [rbx + rcx*4 + 8]` | `mov eax, [rbx + rcx*4 + 8]` |
| RIP-relative | `msg(%rip)` | `[rip + msg]` | `[rel msg]` (or `default rel`) |
| Segment override | `%fs:0x28` | `fs:[0x28]` | `[fs:0x28]` |
| Sign/zero extend | `movsbl`, `movzwq`, `movslq` | `movsx`, `movzx`, `movsxd` | `movsx`, `movzx`, `movsxd` |
| Indirect jump | `jmp *%rax`, `call *8(%rbx)` | `jmp rax`, `call [rbx + 8]` | `jmp rax`, `call [rbx + 8]` |
| Far jump/call | `ljmp`, `lcall` | `jmp far`, `call far` | `jmp far`, `call far` |
| Comments | `#` | `#` | `;` |
| Directives | `.text`, `.byte`, `.global` | same as AT&T | `section .text`, `db`, `global` |

The **operand order** is the biggest source of confusion: in AT&T, `sub %rbx, %rax` means `rax = rax - rbx`; in Intel, `sub rax, rbx` means the same thing. Read AT&T from left to right ("subtract rbx from rax"), Intel like an assignment ("rax -= rbx").

### 8.2 One program, three syntaxes

The same function in all three: `long sum_array(const long *a, long n)` with a conventional loop.

```asm
// file: sum_att.S
// AT&T syntax (the GAS default).
    .text
    .globl  sum_array
sum_array:                      # rdi = a, rsi = n
    xorl    %eax, %eax          # sum = 0
    xorl    %ecx, %ecx          # i = 0
1:  cmpq    %rsi, %rcx          # compare i with n
    jge     2f
    addq    (%rdi,%rcx,8), %rax # sum += a[i]
    incq    %rcx
    jmp     1b
2:  ret

    .section .note.GNU-stack,"",@progbits
```

```asm
// file: sum_intel.S
// Intel syntax in GAS.
    .intel_syntax noprefix
    .text
    .globl  sum_array
sum_array:                      # rdi = a, rsi = n
    xor     eax, eax            # sum = 0
    xor     ecx, ecx            # i = 0
1:  cmp     rcx, rsi            # compare i with n
    jge     2f
    add     rax, [rdi + rcx*8]  # sum += a[i]
    inc     rcx
    jmp     1b
2:  ret

    .section .note.GNU-stack,"",@progbits
```

```nasm
; file: sum_nasm.asm
; NASM syntax.
        default rel
        global  sum_array
        section .text
sum_array:                      ; rdi = a, rsi = n
        xor     eax, eax        ; sum = 0
        xor     ecx, ecx        ; i = 0
.loop:  cmp     rcx, rsi        ; compare i with n
        jge     .done
        add     rax, [rdi + rcx*8]  ; sum += a[i]
        inc     rcx
        jmp     .loop
.done:  ret

        section .note.GNU-stack noalloc noexec nowrite progbits
```

```c
// file: sum_main.c
#include <stdio.h>

long sum_array(const long *a, long n);

int main(void) {
    long a[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    printf("sum = %ld\n", sum_array(a, 10));
    return 0;
}
```

```console
$ gcc sum_main.c sum_att.S -o sum_att && ./sum_att
sum = 55
$ gcc sum_main.c sum_intel.S -o sum_intel && ./sum_intel
sum = 55
$ nasm -f elf64 sum_nasm.asm -o sum_nasm.o && gcc sum_main.c sum_nasm.o -o sum_nasm && ./sum_nasm
sum = 55
```

All three produce **identical machine code**. `cmp` compares and sets the flags; `jge` ("jump if greater or equal", signed) jumps when `i >= n`. Compare the bytes:

```console
$ gcc -c sum_att.S -o sum_att.o && gcc -c sum_intel.S -o sum_intel.o
$ for o in sum_att.o sum_intel.o sum_nasm.o; do printf '%-12s' $o; objdump -d $o | awk -F'\t' '/^ +[0-9a-f]+:/ {printf "%s", $2}' | tr -d ' '; echo; done
sum_att.o   31c031c94839f17d09480304cf48ffc1ebf2c3
sum_intel.o 31c031c94839f17d09480304cf48ffc1ebf2c3
sum_nasm.o  31c031c94839f17d09480304cf48ffc1ebf2c3
```

### 8.3 Reading compiler output in both syntaxes

`gcc -S` writes the assembly the compiler generates. `-masm=intel` switches to Intel syntax. Here is a small function compiled both ways:

```c
// file: scale.c
long scale(long x, long y) {
    return x * 4 + y + 7;
}
```

```console
$ gcc -O2 -S -fno-asynchronous-unwind-tables scale.c -o - | grep -vE '^\s+\.(file|ident|section|text|p2align)|^\.LF|^\s*$'
	.globl	scale
	.type	scale, @function
scale:
	leaq	7(%rsi,%rdi,4), %rax
	ret
	.size	scale, .-scale
$ gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables scale.c -o - | grep -vE '^\s+\.(file|ident|section|text|p2align)|^\.LF|^\s*$'
	.intel_syntax noprefix
	.globl	"scale"
	.type	"scale", @function
"scale":
	lea	rax, [rsi+7+rdi*4]
	ret
	.size	"scale", .-"scale"
```

Two things to notice. First, the compiler computed `x*4 + y + 7` with a single `lea` (section [13](#13-lea-address-arithmetic-without-memory)). `-fno-asynchronous-unwind-tables` removes the `.cfi_*` unwinding directives, which are noise for reading ([guide 03](03-functions-abi-and-os.md) explains them). Second, in Intel mode GCC 16 writes symbol names in double quotes (`"scale"`), so that a C function named, say, `rax` or `byte` cannot be mistaken for a register or a keyword; GAS accepts quoted names (output from other compiler versions, and from Clang, may show them without quotes). Clang accepts the same options. The site <https://godbolt.org> (Compiler Explorer) shows the same thing interactively for many compilers.

### 8.4 The Intel-syntax ambiguity: symbol or memory?

In AT&T syntax, `$` marks an immediate, so `movl $len, %edx` and `movl len, %edx` are clearly different (value vs. memory). Intel syntax has no such marker: **a bare symbol means memory** in MASM's tradition, but assemblers guess differently when the symbol is a constant. This file defines a constant two ways and uses it three ways:

```asm
// file: ambiguity.S
    .intel_syntax noprefix
    .section .rodata
msg:    .ascii "Hello, x86-64!\n"
    .equ    len, . - msg        # 15, but computed from addresses
    .equ    fifteen, 15         # 15, a plain number

    .text
    .global f
f:
    mov     edx, fifteen        # A: immediate in both assemblers
    mov     edx, len            # B: GAS: immediate. Clang: memory at address 15!
    mov     edx, offset len     # C: immediate in both: always write this
    mov     edx, later          # D: not yet defined here: memory in both!
    ret
    .equ    later, 15

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c ambiguity.S -o amb_gcc.o && objdump -d -M intel amb_gcc.o | grep -A5 '<f>:' | tail -5 | cut -f3
mov    edx,0xf
mov    edx,0xf
mov    edx,0xf
mov    edx,DWORD PTR ds:0xf
ret
$ clang -c ambiguity.S -o amb_clang.o && objdump -d -M intel amb_clang.o | grep -A5 '<f>:' | tail -5 | cut -f3
mov    edx,0xf
mov    edx,DWORD PTR ds:0xf
mov    edx,0xf
mov    edx,DWORD PTR ds:0xf
ret
```

`DWORD PTR ds:0xf` is a load from absolute address 15, which crashes. Rules that avoid all of this:

- Write **`offset sym`** whenever you want the value of a symbol as an immediate (an assemble-time constant, or an absolute address in non-PIE code).
- Write **`[rip + sym]`** when you want memory at a symbol. Brackets make the intent obvious.
- Define `.equ` constants **before** using them.
- For a length computed from two labels, name it first (`.equ len, end - start`) and then write `offset len`. Clang rejects `mov edx, offset end - start` with "cannot use more than one symbol in memory operand", although GAS accepts it.
- NASM has no ambiguity: `mov edx, len` is always the value, `mov edx, [len]` is always memory.

### 8.5 Other AT&T details you need for reading

- **Suffixes**: `b` (byte, 8), `w` (word, 16), `l` (long, 32), `q` (quad, 64). The suffix is optional when a register operand fixes the size: `mov %eax, %ebx` is fine; `movl $1, (%rdi)` needs it because neither operand has a size.
- **Sign and zero extension**: `movs` + source suffix + destination suffix: `movsbl` (byte→long, Intel `movsx eax, byte ptr`), `movzwl`, `movslq` (Intel `movsxd`). `cltq` = `cdqe`, `cqto` = `cqo`, `cltd` = `cdq`.
- **Scale and displacement**: `-8(%rbp)` is `[rbp - 8]`; `(,%rcx,8)` is `[rcx*8]` (no base); `foo(,%rax,4)` is `[foo + rax*4]`.
- **Indirect jumps and calls** need `*`: `call *%rax`, `jmp *(%rax)`. Without `*`, `call foo` is a direct call.
- **Immediates as addresses**: `$msg` is the address (Intel `offset msg`); `msg` alone is the memory content.

A few AT&T ↔ Intel pairs taken from real compiler output:

| AT&T | Intel |
|---|---|
| `movq %rsp, %rbp` | `mov rbp, rsp` |
| `subq $16, %rsp` | `sub rsp, 16` |
| `movl -4(%rbp), %eax` | `mov eax, DWORD PTR [rbp-4]` |
| `movzbl (%rdi), %eax` | `movzx eax, BYTE PTR [rdi]` |
| `movslq %esi, %rsi` | `movsxd rsi, esi` |
| `leaq 1(%rax,%rax,2), %rdx` | `lea rdx, [rax+rax*2+1]` |
| `cmpb $0, (%rdi,%rax)` | `cmp BYTE PTR [rdi+rax], 0` |
| `movq %fs:40, %rax` | `mov rax, QWORD PTR fs:40` |
| `call *8(%rbx)` | `call QWORD PTR [rbx+8]` |
| `leaq msg(%rip), %rsi` | `lea rsi, [rip+msg]` |
| `movabsq $0x123456789, %rax` | `movabs rax, 0x123456789` |

GAS also accepts `.intel_syntax prefix` (registers keep `%`) and switching back with `.att_syntax`; a single file can mix both, but please do not.

---

## 9. The registers

### 9.1 The 16 general-purpose registers

x86-64 has 16 general-purpose registers (GPRs) of 64 bits. The first eight have names inherited from the 8086, where each had a special role; the other eight, added by AMD64, are simply numbered `r8`–`r15`. Each register can be used at four widths, and each width has its own name:

| 64-bit | 32-bit (low half) | 16-bit | 8-bit low | 8-bit high (legacy) | Historical meaning | Role in the System V ABI |
|---|---|---|---|---|---|---|
| `rax` | `eax` | `ax` | `al` | `ah` | accumulator | return value; syscall number; `al` = vector-arg count for varargs |
| `rbx` | `ebx` | `bx` | `bl` | `bh` | base | callee-saved |
| `rcx` | `ecx` | `cx` | `cl` | `ch` | counter (loops, shift counts, `rep`) | 4th argument; destroyed by `syscall` |
| `rdx` | `edx` | `dx` | `dl` | `dh` | data (high half of `mul`/`div`) | 3rd argument; 2nd return value |
| `rsi` | `esi` | `si` | `sil` | — | source index (string instructions) | 2nd argument |
| `rdi` | `edi` | `di` | `dil` | — | destination index | 1st argument |
| `rbp` | `ebp` | `bp` | `bpl` | — | base pointer (stack frame) | callee-saved; optional frame pointer |
| `rsp` | `esp` | `sp` | `spl` | — | stack pointer | stack pointer |
| `r8` | `r8d` | `r8w` | `r8b` (¹) | — | — | 5th argument |
| `r9` | `r9d` | `r9w` | `r9b` | — | — | 6th argument |
| `r10` | `r10d` | `r10w` | `r10b` | — | — | scratch; 4th syscall argument; static chain |
| `r11` | `r11d` | `r11w` | `r11b` | — | — | scratch; destroyed by `syscall` |
| `r12`–`r15` | `r12d`–`r15d` | `r12w`–`r15w` | `r12b`–`r15b` | — | — | callee-saved |

(¹) Intel's manual calls the low bytes `r8l`–`r15l`; AMD's manual and most tools say `r8b`–`r15b`. GAS and Clang accept both spellings, NASM 3.02 only `r8b`.

```
 63                              31              15       7       0
 ┌───────────────────────────────┬───────────────┬────────┬───────┐
 │                              rax                                │
 │                               │      eax                        │
 │                               │               │   ax            │
 │                               │               │   ah   │  al   │
 └───────────────────────────────┴───────────────┴────────┴───────┘
```

Other rules worth knowing now (the ABI is in [guide 03](03-functions-abi-and-os.md)):

- **Callee-saved** (a function must preserve them): `rbx`, `rbp`, `r12`–`r15`, and `rsp`. **Caller-saved** (a call may destroy them): `rax`, `rcx`, `rdx`, `rsi`, `rdi`, `r8`–`r11`, and all vector registers.
- Some instructions use registers *implicitly*: `mul`/`div` use `rax` and `rdx`; shifts by a variable count use `cl`; `rep movsb` uses `rcx`, `rsi` and `rdi`; `push`/`pop`/`call`/`ret` use `rsp`; `syscall` writes `rcx` and `r11`. [Guide 02](02-instruction-set.md) covers each one.
- There is **no zero register** (ARM64's `xzr`); use `xor eax, eax` to make a zero. And there is no link register: `call` pushes the return address on the stack.
- Processors with Intel **APX** add `r16`–`r31`. No shipping CPU had it when this guide was written, and it needs new prefixes; [guide 05](05-advanced-topics.md) has notes.

### 9.2 The other register files

| Registers | Count × width | Purpose | Guide |
|---|---|---|---|
| `rip` | 1 × 64 | instruction pointer (program counter) | [§11](#11-rip-rflags-and-the-segment-registers) |
| `rflags` | 1 × 64 | status and control flags | [§11](#11-rip-rflags-and-the-segment-registers), [02](02-instruction-set.md) |
| `cs ds es fs gs ss` | 6 × 16 | segment selectors; `fs`/`gs` bases for TLS | [§11](#11-rip-rflags-and-the-segment-registers) |
| `xmm0`–`xmm15` | 16 × 128 | SSE: scalar float/double, 128-bit vectors | [04](04-floating-point-and-simd.md) |
| `ymm0`–`ymm15` | 16 × 256 | AVX: the XMM registers extended to 256 bits | [04](04-floating-point-and-simd.md) |
| `zmm0`–`zmm31`, `k0`–`k7` | 32 × 512, 8 × 64 | AVX-512 vectors and mask registers | [04](04-floating-point-and-simd.md) |
| `st0`–`st7` (`mm0`–`mm7`) | 8 × 80 | x87 floating-point stack (aliased by MMX) | [04](04-floating-point-and-simd.md) |
| `mxcsr`, x87 control/status | — | floating-point modes and exceptions | [04](04-floating-point-and-simd.md) |
| `cr0`–`cr4`, `cr8`, `dr0`–`dr7`, MSRs, `gdtr`, `idtr`, … | — | system registers (kernel only) | [06](06-system-programming-and-bare-metal.md) |

### 9.3 Which byte registers can be used together

The 8086 had eight byte registers: `al cl dl bl ah ch dh bh`. AMD64 added the low bytes of `rsi`, `rdi`, `rbp`, `rsp` (`sil`, `dil`, `bpl`, `spl`) and of `r8`–`r15`. There was no room in the encoding for both sets, so AMD reused the encodings of `ah`/`ch`/`dh`/`bh`: when an instruction has a **REX prefix** (the byte `0x40`–`0x4F` that 64-bit mode uses to reach the new registers or 64-bit operand size), those four encodings mean `spl`/`bpl`/`sil`/`dil` instead. Consequence: **an instruction cannot use `ah`, `bh`, `ch` or `dh` together with anything that needs a REX prefix**: `sil`, `dil`, `bpl`, `spl`, `r8b`–`r15b`, or any of `r8`–`r15` (even in an address).

```asm
// file: rex_ok.S
    .intel_syntax noprefix
    .text
    mov     al, bl          # legacy byte registers: no prefix
    mov     ah, bl          # ah is fine without REX
    mov     sil, dil        # needs REX (0x40) to mean sil/dil, not dh/bh
    mov     r8b, al         # needs REX.R
    mov     byte ptr [rdi], ah  # fine: rdi needs no REX

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c rex_ok.S -o rex_ok.o && objdump -d -M intel rex_ok.o | tail -5
   0:	88 d8                	mov    al,bl
   2:	88 dc                	mov    ah,bl
   4:	40 88 fe             	mov    sil,dil
   7:	41 88 c0             	mov    r8b,al
   a:	88 27                	mov    BYTE PTR [rdi],ah
```

`88 dc` (`mov ah, bl`) and `40 88 fe` (`mov sil, dil`) use the same opcode and the same register field values; only the `40` prefix changes their meaning. These combinations are impossible:

```asm
// file: rex_bad.S
    .intel_syntax noprefix
    .text
    mov     ah, sil
    mov     ah, r8b
    mov     byte ptr [r9], ah

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c rex_bad.S -o rex_bad.o
<any>Assembler messages:
rex_bad.S:4: Error: can't encode register 'ah' in an instruction requiring REX/REX2 prefix
rex_bad.S:5: Error: can't encode register 'ah' in an instruction requiring REX/REX2 prefix
rex_bad.S:6: Error: can't encode register 'ah' in an instruction requiring REX/REX2 prefix
$ clang -c rex_bad.S -o rex_bad.o 2>&1 | grep error
rex_bad.S:4:5: error: can't encode 'ah' in an instruction requiring EVEX/REX2/REX prefix
rex_bad.S:5:5: error: can't encode 'ah' in an instruction requiring EVEX/REX2/REX prefix
rex_bad.S:6:5: error: can't encode 'ah' in an instruction requiring EVEX/REX2/REX prefix
```

(REX2 is the new APX prefix.) In practice, avoid `ah`…`dh` in new code. Compilers rarely use them; you meet them in old code and in a few tricks, such as reading bits 8–15 of a register in one instruction (`movzx eax, ah`).

---

## 10. Partial registers: zero-extension and merging

### 10.1 The rule

What happens to the rest of a 64-bit register when you write only part of it? x86-64 has **two different rules**, and every assembly programmer must know them:

| You write | The rest of the 64-bit register |
|---|---|
| a **32-bit** register (`eax`, `r8d`, …) | **is set to zero**: bits 63–32 become 0 (zero-extension) |
| a **16-bit** register (`ax`) | is **kept** (merged): bits 63–16 unchanged |
| an **8-bit** register (`al`, `ah`) | is **kept**: only those 8 bits change |

```asm
// file: partial.S
// Show what each partial write does to rax.
    .intel_syntax noprefix
    .text
    .global partial_demo
# void partial_demo(uint64_t out[8]): store rax after each step
partial_demo:
    movabs  rax, 0x1111111111111111
    mov     [rdi + 0*8], rax
    mov     al, 0x22                # 8-bit write: merges, upper 56 bits kept
    mov     [rdi + 1*8], rax
    mov     ah, 0x33                # bits 15..8 only
    mov     [rdi + 2*8], rax
    mov     ax, 0x4444              # 16-bit write: merges
    mov     [rdi + 3*8], rax
    mov     eax, 0x55555555         # 32-bit write: ZERO-EXTENDS to 64 bits
    mov     [rdi + 4*8], rax
    mov     rax, -1
    add     eax, 1                  # 32-bit arithmetic also zero-extends
    mov     [rdi + 5*8], rax
    movabs  rax, 0xdeadbeefcafef00d
    mov     eax, eax                # the idiom to clear the upper half
    mov     [rdi + 6*8], rax
    mov     rax, -1
    xor     eax, eax                # clears all 64 bits
    mov     [rdi + 7*8], rax
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: partial_main.c
#include <stdio.h>
#include <stdint.h>

void partial_demo(uint64_t out[8]);

int main(void) {
    static const char *what[] = {
        "movabs rax, 0x1111111111111111",
        "mov al, 0x22",
        "mov ah, 0x33",
        "mov ax, 0x4444",
        "mov eax, 0x55555555",
        "rax=-1; add eax, 1",
        "rax=0xdeadbeefcafef00d; mov eax, eax",
        "rax=-1; xor eax, eax",
    };
    uint64_t out[8];
    partial_demo(out);
    for (int i = 0; i < 8; i++)
        printf("%-38s rax = 0x%016llx\n", what[i], (unsigned long long)out[i]);
    return 0;
}
```

```console
$ gcc partial_main.c partial.S -o partial && ./partial
movabs rax, 0x1111111111111111         rax = 0x1111111111111111
mov al, 0x22                           rax = 0x1111111111111122
mov ah, 0x33                           rax = 0x1111111111113322
mov ax, 0x4444                         rax = 0x1111111111114444
mov eax, 0x55555555                    rax = 0x0000000055555555
rax=-1; add eax, 1                     rax = 0x0000000000000000
rax=0xdeadbeefcafef00d; mov eax, eax   rax = 0x00000000cafef00d
rax=-1; xor eax, eax                   rax = 0x0000000000000000
```

Read the output line by line:

1. `mov al, 0x22` changed only the last byte.
2. `mov ah, 0x33` changed only bits 15–8.
3. `mov ax, 0x4444` changed only the low 16 bits.
4. `mov eax, 0x55555555` **cleared the upper 32 bits**: the `1111…` pattern is gone.
5. `add eax, 1` on `0xffffffff` wrapped to 0 in 32 bits, and the upper half was cleared too, so `rax` is 0, not `0xffffffff00000000`.
6. `mov eax, eax` looks like a no-op but clears the upper half. Compilers use it to zero-extend a 32-bit value to 64 bits.
7. `xor eax, eax` clears all of `rax` and is shorter than `xor rax, rax` (2 bytes instead of 3).

### 10.2 Why the rules differ

When AMD designed 64-bit mode, 16-bit and 8-bit writes already had merge semantics in 32-bit mode, and software depended on them. For the *new* case, 32-bit writes in 64-bit mode, AMD chose zero-extension. Merging is expensive for an out-of-order processor: the result depends on the old value of the register, which creates a dependency on a previous instruction that may not have finished. With zero-extension, `mov eax, 5` does not depend on the old `rax` at all.

That is also why:

- **Compilers prefer 32-bit instructions** for values known to fit: `mov eax, 1` instead of `mov rax, 1` (shorter, same result).
- **You must not assume the upper half of a register is meaningful** after a function returns an `int` in `eax`: the ABI says the upper 32 bits of a 32-bit return value or argument are *undefined*. Use `movsxd rax, eax` or `mov eax, eax` before using it as a 64-bit value (index, pointer offset).
- **Writing 8- or 16-bit registers can be slow**: some processors must merge the partial register with the old value through an extra micro-operation, or stall. Read a byte with `movzx eax, byte ptr [mem]` rather than `mov al, [mem]` when you then use the whole register. [Guide 05](05-advanced-topics.md) has details per microarchitecture.

ARM64 has the same rule for its 32-bit `w` registers: writing `w0` clears the upper half of `x0`. It has no 8- or 16-bit register names at all.

### 10.3 The same rule for vector registers

A related rule (detailed in [guide 04](04-floating-point-and-simd.md)): legacy SSE instructions that write an `xmm` register leave bits 255–128 of the corresponding `ymm` unchanged, while VEX-encoded (AVX) instructions clear them. Mixing the two kinds can be slow, which is why `vzeroupper` exists.

---

## 11. RIP, RFLAGS and the segment registers

### 11.1 RIP: the instruction pointer

`rip` holds the address of the next instruction to execute. You cannot `mov` to or from it directly. It changes through `jmp`, `call`, `ret`, conditional jumps and interrupts, and you can *read* it with RIP-relative addressing: `lea rax, [rip]` gives the address of the instruction after the `lea`, because RIP-relative addresses are relative to the *end* of the current instruction. In 32-bit code, where RIP-relative addressing does not exist, people used the trick `call next; next: pop eax`.

### 11.2 RFLAGS: the flags register

`rflags` is a 64-bit register; only the low 22 bits are defined. The **status flags** are set by arithmetic and comparison instructions and tested by conditional jumps, `setcc` and `cmovcc` ([guide 02](02-instruction-set.md) covers them in depth):

| Bit | Flag | Name | Set when the result… |
|---|---|---|---|
| 0 | CF | carry | produced an unsigned carry out or borrow |
| 2 | PF | parity | has an even number of 1 bits in its **low byte** |
| 4 | AF | auxiliary carry | had a carry out of bit 3 (for BCD arithmetic) |
| 6 | ZF | zero | is zero |
| 7 | SF | sign | has its top bit set (negative as signed) |
| 11 | OF | overflow | overflowed as a signed number |

The other important bits: **DF** (bit 10, *direction flag*) makes string instructions go backwards; the ABI requires it to be clear on function entry and return. **IF** (bit 9, *interrupt enable*) is always 1 in user space; only the kernel can change it (`cli`/`sti`). **TF** (bit 8, *trap*) makes the CPU stop after every instruction (debuggers use it for single-stepping). **AC** (bit 18) enables alignment checking. Bit 1 is reserved and always 1. **ID** (bit 21) can be toggled only if `cpuid` exists (a test from the 1990s).

You read the flags with `pushfq` (push RFLAGS on the stack) and write the user-modifiable ones with `popfq`. `lahf`/`sahf` copy SF, ZF, AF, PF, CF to and from `ah`.

### 11.3 Segment registers

In 64-bit mode the six segment registers still exist, but four are almost unused:

- **`cs`** (code segment) selects the mode: its descriptor says "64-bit code" or "32-bit compatibility code", and its low two bits are the current privilege level (3 = user mode).
- **`ss`, `ds`, `es`** are ignored for addressing: their base is treated as 0 and their limit is not checked.
- **`fs` and `gs`** have a **base address** that is added to every memory access that uses them as a prefix: `mov rax, fs:[0x28]` reads from `fs_base + 0x28`. The base is stored in model-specific registers (`IA32_FS_BASE`, `IA32_GS_BASE`), set by the kernel through the `arch_prctl` system call or, on processors with the FSGSBASE feature and Linux 5.9 or later, directly with `wrfsbase`/`rdfsbase`.

On Linux x86-64, **`fs` points to the current thread's control block**, which is how thread-local storage (TLS) works: each thread has a different FS base, so the same instruction `mov eax, fs:[offset]` reads a different variable in each thread. Two fixed slots are worth knowing: `fs:0` holds a pointer to the thread control block itself (this is the value `pthread_self()` returns in glibc), and `fs:0x28` holds the **stack-protector canary** that GCC's `-fstack-protector` checks ([guide 05](05-advanced-topics.md)). The kernel uses **`gs`** for its per-CPU data (it swaps the user and kernel GS bases with `swapgs` on entry). Windows uses `gs` for the thread environment block in user mode.

### 11.4 Demo: looking at RIP, RFLAGS, the selectors and FS

```asm
// file: special.S
// Read RFLAGS, RIP, the segment selectors and FS-relative data.
    .intel_syntax noprefix
    .text
    .global get_flags, get_rip, get_selectors, get_fs0, get_canary, get_tls_counter

get_flags:                  # uint64_t get_flags(void): flags after xor + stc
    xor     eax, eax        # ZF=1, PF=1; CF, OF, SF cleared
    stc                     # set CF=1
    pushfq                  # push RFLAGS
    pop     rax             # and pop it into rax
    ret

get_rip:                    # void get_rip(void **here, void **label)
    lea     rax, [rip]      # rax = address of the NEXT instruction
.Lnext:
    mov     [rdi], rax
    lea     rax, [rip + .Lnext]
    mov     [rsi], rax
    ret

get_selectors:              # void get_selectors(uint16_t out[6])
    mov     word ptr [rdi + 0], cs
    mov     word ptr [rdi + 2], ss
    mov     word ptr [rdi + 4], ds
    mov     word ptr [rdi + 6], es
    mov     word ptr [rdi + 8], fs
    mov     word ptr [rdi + 10], gs
    ret

get_fs0:                    # void *get_fs0(void): the thread pointer
    mov     rax, qword ptr fs:0
    ret

get_canary:                 # uint64_t get_canary(void)
    mov     rax, qword ptr fs:0x28
    ret

get_tls_counter:            # int get_tls_counter(void): read a __thread variable
    mov     eax, dword ptr fs:tls_counter@tpoff
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: special_main.c
#include <stdio.h>
#include <stdint.h>
#include <pthread.h>
#include <asm/prctl.h>
#include <sys/syscall.h>
#include <unistd.h>

uint64_t get_flags(void);
void get_rip(void **here, void **label);
void get_selectors(uint16_t out[6]);
void *get_fs0(void);
uint64_t get_canary(void);
int get_tls_counter(void);

__thread int tls_counter = 7;           // one copy per thread

static void *thread_main(void *arg) {
    (void)arg;
    tls_counter = 100;                  // changes only this thread's copy
    printf("thread 2: tls_counter = %d, fs:0 == pthread_self(): %s\n",
           get_tls_counter(), get_fs0() == (void *)pthread_self() ? "yes" : "no");
    return NULL;
}

int main(void) {
    uint64_t f = get_flags();
    printf("RFLAGS = 0x%llx: CF=%d PF=%d ZF=%d SF=%d IF=%d bit1=%d\n",
           (unsigned long long)f, (int)(f & 1), (int)(f >> 2 & 1), (int)(f >> 6 & 1),
           (int)(f >> 7 & 1), (int)(f >> 9 & 1), (int)(f >> 1 & 1));

    void *here, *label;
    get_rip(&here, &label);
    printf("lea rax, [rip] gave the next instruction's address: %s\n",
           here == label ? "yes" : "no");

    uint16_t s[6];
    get_selectors(s);
    printf("cs=0x%x ss=0x%x ds=0x%x es=0x%x fs=0x%x gs=0x%x\n",
           s[0], s[1], s[2], s[3], s[4], s[5]);

    unsigned long fsbase;
    syscall(SYS_arch_prctl, ARCH_GET_FS, &fsbase);
    printf("FS base == fs:0 == pthread_self(): %s\n",
           (void *)fsbase == get_fs0() && get_fs0() == (void *)pthread_self() ? "yes" : "no");
    printf("canary at fs:0x28 ends in a zero byte: %s\n",
           (get_canary() & 0xff) == 0 ? "yes" : "no");

    printf("thread 1: tls_counter = %d\n", get_tls_counter());
    pthread_t t;
    pthread_create(&t, NULL, thread_main, NULL);
    pthread_join(t, NULL);
    printf("thread 1: tls_counter = %d (unchanged)\n", get_tls_counter());
    return 0;
}
```

```console
$ gcc special_main.c special.S -o special && ./special
RFLAGS = 0x247: CF=1 PF=1 ZF=1 SF=0 IF=1 bit1=1
lea rax, [rip] gave the next instruction's address: yes
cs=0x33 ss=0x2b ds=0x0 es=0x0 fs=0x0 gs=0x0
FS base == fs:0 == pthread_self(): yes
canary at fs:0x28 ends in a zero byte: yes
thread 1: tls_counter = 7
thread 2: tls_counter = 100, fs:0 == pthread_self(): yes
thread 1: tls_counter = 7 (unchanged)
$ clang special_main.c special.S -o special_clang && ./special_clang | head -3
RFLAGS = 0x247: CF=1 PF=1 ZF=1 SF=0 IF=1 bit1=1
lea rax, [rip] gave the next instruction's address: yes
cs=0x33 ss=0x2b ds=0x0 es=0x0 fs=0x0 gs=0x0
```

What the output shows:

- **RFLAGS = 0x247**: CF (bit 0), the always-one bit 1, PF (bit 2), ZF (bit 6) and IF (bit 9). `xor eax, eax` set ZF and PF (zero has an even number of 1 bits) and cleared CF; `stc` then set CF.
- **`lea rax, [rip]`** returned the address of the label right after it.
- **`cs = 0x33`** is selector index 6 in the kernel's global descriptor table with privilege level 3; **`ss = 0x2b`** is index 5, level 3. The data selectors are 0 (the *null selector*), which is allowed in 64-bit mode because they are not used. `fs` is also 0: its base was set through the MSR, not by loading a descriptor.
- The FS base, the value at `fs:0` and `pthread_self()` are the same address.
- The **canary** is random, but glibc makes its lowest byte zero so that a string overflow (copying with `strcpy`) cannot easily reproduce it.
- **`fs:tls_counter@tpoff`** reads a C `__thread` variable: `@tpoff` asks the linker for the variable's offset from the thread pointer (the *local-exec* TLS model, valid inside the executable). Each thread got its own copy. Shared libraries need other TLS models, explained in [guide 03](03-functions-abi-and-os.md).

---

## 12. Moving data

### 12.1 `mov`: the forms that exist

`mov dst, src` copies `src` to `dst`. The operands can be:

| Form | Example | Notes |
|---|---|---|
| register ← register | `mov rax, rbx` | both the same size |
| register ← immediate | `mov ecx, 10` | |
| register ← memory | `mov rax, [rbx + 8]` | load |
| memory ← register | `mov [rbx + 8], rax` | store |
| memory ← immediate | `mov dword ptr [rbx], 0` | the size must be stated |
| segment register ↔ register/memory | `mov ax, ds` | rarely needed in 64-bit user code |
| control/debug registers | `mov cr3, rax` | kernel only |

**There is no memory-to-memory `mov`** (only a few instructions can access two memory operands: `movs`, `push [mem]`, `pop [mem]`). Copy through a register. `mov` never changes the flags.

Operand sizes must match. A register operand fixes the size; when there is none, you must say it:

```asm
// file: mov_bad.S
    .intel_syntax noprefix
    .text
    mov     [rdi], [rsi]                # no memory-to-memory mov
    mov     [rdi], 1                    # byte? word? dword? qword?
    mov     qword ptr [rdi], 0x80000000 # does not fit a sign-extended imm32
    push    eax                         # no 32-bit push in 64-bit mode
    mov     eax, bx                     # sizes differ

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c mov_bad.S -o mov_bad.o
<any>Assembler messages:
mov_bad.S:4: Error: operand type mismatch for `mov'
mov_bad.S:5: Error: ambiguous operand size for `mov'
mov_bad.S:6: Error: operand type mismatch for `mov'
mov_bad.S:7: Error: operand type mismatch for `push'
mov_bad.S:8: Error: operand type mismatch for `mov'
```

### 12.2 Immediates and their sizes

An immediate is a constant encoded in the instruction itself. For historical reasons the sizes are restricted:

- Most instructions with a 64-bit operand (`add rax, imm`, `cmp`, `and`, `mov qword ptr [mem], imm`, `push imm`) take at most a **32-bit immediate that is sign-extended** to 64 bits. So `-1` (`0xffffffffffffffff`) and `0x7fffffff` fit, but `0x80000000` and `0xffffffff` do not.
- Many arithmetic instructions have a short form with an **8-bit sign-extended** immediate (`add rax, 8` is 4 bytes instead of 7).
- **Only `mov reg64, imm64`** can hold a full 64-bit constant. GAS calls this form **`movabs`** (10 bytes); it chooses it automatically for `mov rax, big_constant`, and you can force it.

This file shows the encodings the assembler picks:

```asm
// file: mov_imm.S
    .intel_syntax noprefix
    .text
    mov     eax, 1              # 5 bytes: b8 + imm32
    mov     rax, 1              # 7 bytes: REX.W c7 /0 + imm32 (sign-extended)
    mov     rax, -1             # 7 bytes: imm32 0xffffffff, sign-extended
    mov     rax, 0xffffffff     # does not fit a sign-extended imm32: movabs
    mov     rax, 0x123456789    # 10 bytes: movabs, imm64
    mov     al, 1               # 2 bytes: imm8
    mov     ax, 1               # 4 bytes: 66 prefix + imm16
    mov     qword ptr [rdi], -1 # store a sign-extended imm32
    mov     byte ptr [rdi], 1
    add     rax, 8              # imm8 form
    add     rax, 1000           # imm32 form

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c mov_imm.S -o mov_imm.o && objdump -d -M intel mov_imm.o | tail -14
0000000000000000 <.text>:
   0:	b8 01 00 00 00       	mov    eax,0x1
   5:	48 c7 c0 01 00 00 00 	mov    rax,0x1
   c:	48 c7 c0 ff ff ff ff 	mov    rax,0xffffffffffffffff
  13:	48 b8 ff ff ff ff 00 	movabs rax,0xffffffff
  1a:	00 00 00
  1d:	48 b8 89 67 45 23 01 	movabs rax,0x123456789
  24:	00 00 00
  27:	b0 01                	mov    al,0x1
  29:	66 b8 01 00          	mov    ax,0x1
  2d:	48 c7 07 ff ff ff ff 	mov    QWORD PTR [rdi],0xffffffffffffffff
  34:	c6 07 01             	mov    BYTE PTR [rdi],0x1
  37:	48 83 c0 08          	add    rax,0x8
  3b:	48 05 e8 03 00 00    	add    rax,0x3e8
```

Two things to notice:

- `mov rax, 1` is 7 bytes, `mov eax, 1` only 5, and they do the same thing (zero-extension). **GAS encodes what you write**; with `-Wa,-O2` (or `-O1`) it shortens such instructions itself. **NASM optimizes by default**: it turns `mov rax, 1` into `mov eax, 1`.
- `mov rax, 0xffffffff` silently became the 10-byte `movabs`; `mov eax, 0xffffffff` would give the same result in 5 bytes.

```console
$ gcc -c -Wa,-O2 mov_imm.S -o mov_imm_O2.o && objdump -d -M intel mov_imm_O2.o | sed -n '/<.text>:/,$p' | sed -n '2,5p'
   0:	b8 01 00 00 00       	mov    eax,0x1
   5:	b8 01 00 00 00       	mov    eax,0x1
   a:	48 c7 c0 ff ff ff ff 	mov    rax,0xffffffffffffffff
  11:	b8 ff ff ff ff       	mov    eax,0xffffffff
```

`movabs` has one more form: a load or store between `al`/`ax`/`eax`/`rax` and a full **64-bit absolute address** (`movabs eax, [0x1122334455667788]`). It is the only instruction with a 64-bit address operand, and you will almost never need it.

### 12.3 Zero- and sign-extension: `movzx`, `movsx`, `movsxd`

To load a narrow value into a wide register, choose explicitly how to fill the upper bits:

| Instruction | Does | AT&T |
|---|---|---|
| `movzx r32/r64, r/m8` | zero-extend a byte | `movzbl`, `movzbq` |
| `movzx r32/r64, r/m16` | zero-extend a word | `movzwl`, `movzwq` |
| `mov r32, r/m32` | zero-extend a dword to 64 bits (there is no `movzx r64, r/m32`: a 32-bit `mov` already does it) | `movl` |
| `movsx r32/r64, r/m8` | sign-extend a byte | `movsbl`, `movsbq` |
| `movsx r32/r64, r/m16` | sign-extend a word | `movswl`, `movswq` |
| `movsxd r64, r/m32` | sign-extend a dword | `movslq` |
| `cbw` / `cwde` / `cdqe` | sign-extend `al`→`ax`, `ax`→`eax`, `eax`→`rax` | `cbtw`, `cwtl`, `cltq` |
| `cwd` / `cdq` / `cqo` | sign-extend `ax`/`eax`/`rax` into `dx:ax`, `edx:eax`, `rdx:rax` (before division, [guide 02](02-instruction-set.md)) | `cwtd`, `cltd`, `cqto` |

```asm
// file: extend.S
    .intel_syntax noprefix
    .section .rodata
b80:    .byte   0x80            # -128 as signed, 128 as unsigned
w8000:  .short  0x8000          # -32768 / 32768
d8000:  .long   0x80000000      # -2147483648 / 2147483648

    .text
    .global extend_demo
# void extend_demo(int64_t out[7])
extend_demo:
    movzx   rax, byte ptr [rip + b80]
    mov     [rdi + 0*8], rax
    movsx   rax, byte ptr [rip + b80]
    mov     [rdi + 1*8], rax
    movzx   eax, word ptr [rip + w8000] # 32-bit destination: upper half cleared too
    mov     [rdi + 2*8], rax
    movsx   rax, word ptr [rip + w8000]
    mov     [rdi + 3*8], rax
    mov     eax, dword ptr [rip + d8000] # zero-extends
    mov     [rdi + 4*8], rax
    movsxd  rax, dword ptr [rip + d8000]
    mov     [rdi + 5*8], rax
    mov     eax, -5                     # eax = 0xfffffffb, rax = 0x00000000fffffffb
    cdqe                                # rax = -5
    mov     [rdi + 6*8], rax
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: extend_main.c
#include <stdio.h>
#include <stdint.h>

void extend_demo(int64_t out[7]);

int main(void) {
    static const char *what[] = {
        "movzx rax, byte 0x80", "movsx rax, byte 0x80",
        "movzx eax, word 0x8000", "movsx rax, word 0x8000",
        "mov eax, dword 0x80000000", "movsxd rax, dword 0x80000000",
        "mov eax, -5; cdqe",
    };
    int64_t out[7];
    extend_demo(out);
    for (int i = 0; i < 7; i++)
        printf("%-30s = %20lld = 0x%016llx\n", what[i], (long long)out[i],
               (unsigned long long)out[i]);
    return 0;
}
```

```console
$ gcc extend_main.c extend.S -o extend && ./extend
movzx rax, byte 0x80           =                  128 = 0x0000000000000080
movsx rax, byte 0x80           =                 -128 = 0xffffffffffffff80
movzx eax, word 0x8000         =                32768 = 0x0000000000008000
movsx rax, word 0x8000         =               -32768 = 0xffffffffffff8000
mov eax, dword 0x80000000      =           2147483648 = 0x0000000080000000
movsxd rax, dword 0x80000000   =          -2147483648 = 0xffffffff80000000
mov eax, -5; cdqe              =                   -5 = 0xfffffffffffffffb
```

In C terms: `movzx` is a conversion from an unsigned type, `movsx`/`movsxd` from a signed type. When a C `int` index is used to address an array, compilers emit `movsxd` (or rely on the value already being extended); with `unsigned` they use a 32-bit `mov`. ARM64 has the same operations as `uxtb`/`sxtb`/`sxtw` or as load variants (`ldrb`, `ldrsb`, `ldrsw`).

### 12.4 `xchg`, `bswap`, `movbe`

- **`xchg a, b`** swaps two registers, or a register and memory. **With a memory operand, `xchg` is automatically atomic** (it behaves as if it had a `lock` prefix), which makes it slow (tens of cycles) but useful for spinlocks ([guide 05](05-advanced-topics.md)). Do not use it to swap a register with memory just for convenience.
- **`nop`** (`0x90`) was originally `xchg eax, eax`. In 64-bit mode, that encoding is a true no-operation, while an explicitly encoded `xchg eax, eax` (`87 c0`) *does* clear the upper half of `rax`, like any 32-bit write.
- **`bswap r32/r64`** reverses the byte order of a register (endianness conversion, [section 16](#16-endianness-and-alignment)). For 16 bits, use `rol ax, 8` or `xchg al, ah`.
- **`movbe`** (x86-64-v3) loads or stores with a byte swap in one instruction: `movbe eax, [rdi]`.

```asm
// file: swap.S
    .intel_syntax noprefix
    .text
    .global swap_demo
# void swap_demo(uint64_t out[5])
swap_demo:
    mov     eax, 0x11223344
    bswap   eax                     # 0x44332211
    mov     [rdi + 0*8], rax
    movabs  rax, 0x0102030405060708
    bswap   rax                     # 0x0807060504030201
    mov     [rdi + 1*8], rax
    mov     ax, 0xaabb
    rol     ax, 8                   # 16-bit byte swap: 0xbbaa
    movzx   eax, ax
    mov     [rdi + 2*8], rax
    mov     rax, -1                 # 0xffffffffffffffff
    xchg    eax, eax                # 87 c0: zero-extends like any 32-bit write
    mov     [rdi + 3*8], rax
    mov     rax, -1
    nop                             # 90: really nothing
    mov     [rdi + 4*8], rax
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: swap_main.c
#include <stdio.h>
#include <stdint.h>

void swap_demo(uint64_t out[5]);

int main(void) {
    static const char *what[] = {
        "bswap eax (0x11223344)", "bswap rax (0x0102030405060708)", "rol ax, 8 (0xaabb)",
        "rax=-1; xchg eax, eax", "rax=-1; nop",
    };
    uint64_t out[5];
    swap_demo(out);
    for (int i = 0; i < 5; i++)
        printf("%-32s -> 0x%016llx\n", what[i], (unsigned long long)out[i]);
    return 0;
}
```

```console
$ gcc swap_main.c swap.S -o swap && ./swap
bswap eax (0x11223344)           -> 0x0000000044332211
bswap rax (0x0102030405060708)   -> 0x0807060504030201
rol ax, 8 (0xaabb)               -> 0x000000000000bbaa
rax=-1; xchg eax, eax            -> 0x00000000ffffffff
rax=-1; nop                      -> 0xffffffffffffffff
$ gcc -c swap.S -o swap.o && objdump -d -M intel swap.o | grep -E 'xchg|nop'
  31:	87 c0                	xchg   eax,eax
  3e:	90                   	nop
```

### 12.5 `push` and `pop`

`push src` subtracts 8 from `rsp` and stores `src` at `[rsp]`; `pop dst` loads from `[rsp]` and adds 8. The stack grows **down**, toward lower addresses. In 64-bit mode:

- `push`/`pop` work on **64-bit** values (registers, memory, or a sign-extended 8- or 32-bit immediate). 16-bit `push`/`pop` exist (with a `66` prefix) but are useless and break alignment; **32-bit `push`/`pop` do not exist**.
- `push [mem]` and `pop [mem]` are the rare instructions that move memory to memory.
- `push rsp` pushes the value `rsp` had *before* the push. `pop rsp` loads `rsp` from the stack.
- `pushfq`/`popfq` push and pop RFLAGS ([section 11](#11-rip-rflags-and-the-segment-registers)).
- There is no `pusha`/`popa` in 64-bit mode.

```asm
// file: stack.S
// Push and pop, watching rsp.
    .intel_syntax noprefix
    .text
    .global stack_demo
# void stack_demo(int64_t out[6])
stack_demo:
    mov     rcx, rsp                # remember rsp
    push    0x1234                  # rsp -= 8, [rsp] = 0x1234
    push    -1                      # pushes 0xffffffffffffffff (sign-extended)
    mov     rax, rcx
    sub     rax, rsp
    mov     [rdi + 0*8], rax        # 16: two 8-byte slots
    mov     rax, [rsp]
    mov     [rdi + 1*8], rax        # -1, the last value pushed
    mov     rax, [rsp + 8]
    mov     [rdi + 2*8], rax        # 0x1234, the first value pushed
    pop     rax                     # -1
    pop     rdx                     # 0x1234
    mov     [rdi + 3*8], rdx
    push    rsp                     # pushes the OLD value of rsp
    pop     rax
    sub     rax, rsp
    mov     [rdi + 4*8], rax        # 0: equal to rsp after the pop
    mov     rax, rcx
    sub     rax, rsp
    mov     [rdi + 5*8], rax        # 0: balanced
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: stack_main.c
#include <stdio.h>
#include <stdint.h>

void stack_demo(int64_t out[6]);

int main(void) {
    int64_t o[6];
    stack_demo(o);
    printf("bytes used by two pushes: %lld\n", (long long)o[0]);
    printf("[rsp] = %lld, [rsp+8] = 0x%llx\n", (long long)o[1], (long long)o[2]);
    printf("second pop got 0x%llx\n", (long long)o[3]);
    printf("push rsp; pop rax: rax - rsp = %lld\n", (long long)o[4]);
    printf("rsp at the end - rsp at the start = %lld\n", (long long)o[5]);
    return 0;
}
```

```console
$ gcc stack_main.c stack.S -o stack && ./stack
bytes used by two pushes: 16
[rsp] = -1, [rsp+8] = 0x1234
second pop got 0x1234
push rsp; pop rax: rax - rsp = 0
rsp at the end - rsp at the start = 0
```

The stack, the red zone, `enter`/`leave` and frame layouts are in [guide 02](02-instruction-set.md) and [guide 03](03-functions-abi-and-os.md).

---

## 13. `lea`: address arithmetic without memory

`lea dst, [address expression]` computes the address that the memory operand *would* access and puts it in `dst`. It **does not access memory** and **does not change the flags**. Because an address expression is `base + index*scale + displacement`, `lea` can do several useful computations in one instruction:

| `lea` | computes |
|---|---|
| `lea rax, [rdi + rsi]` | `rax = rdi + rsi` (a three-operand add; `add` would overwrite `rdi`) |
| `lea rax, [rdi + 8]` | `rax = rdi + 8` without changing the flags |
| `lea rax, [rdi + rdi*2]` | `rax = rdi * 3` |
| `lea rax, [rdi + rdi*4]` | `rax = rdi * 5` (also `*9` with scale 8) |
| `lea rax, [rdi*8]` | `rax = rdi * 8` (no base: needs a 4-byte displacement of 0, so it is long) |
| `lea rax, [rsi + rdi*4 + 7]` | `rax = rdi*4 + rsi + 7` |
| `lea eax, [rdi + rsi]` | 32-bit result: the sum is truncated to 32 bits and zero-extended |
| `lea rax, [rip + label]` | the address of `label`, position-independently |

```asm
// file: lea_math.S
// Arithmetic with lea: no memory access, no flags.
    .intel_syntax noprefix
    .text
    .global times3, times10, poly, add3, avg_floor

times3:                         # long times3(long x)
    lea     rax, [rdi + rdi*2]
    ret

times10:                        # long times10(long x) = (x*5)*2
    lea     rax, [rdi + rdi*4]
    add     rax, rax
    ret

poly:                           # long poly(long x, long y) = x*9 + y + 100
    lea     rax, [rdi + rdi*8]
    lea     rax, [rax + rsi + 100]
    ret

add3:                           # int add3(int a, int b, int c), 32-bit
    lea     eax, [rdi + rsi]    # the upper halves of rdi/rsi do not matter
    add     eax, edx
    ret

avg_floor:                      # unsigned avg_floor(unsigned a, unsigned b)
    mov     eax, edi            # zero-extend a to 64 bits
    mov     esi, esi            # zero-extend b
    lea     rax, [rax + rsi]    # 33-bit sum cannot overflow in 64 bits
    shr     rax, 1
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: lea_main.c
#include <stdio.h>

long times3(long x);
long times10(long x);
long poly(long x, long y);
int add3(int a, int b, int c);
unsigned avg_floor(unsigned a, unsigned b);

int main(void) {
    printf("times3(14) = %ld\n", times3(14));
    printf("times10(-7) = %ld\n", times10(-7));
    printf("poly(3, 4) = %ld\n", poly(3, 4));
    printf("add3(1, 2, -10) = %d\n", add3(1, 2, -10));
    printf("avg_floor(4000000000, 4000000001) = %u\n", avg_floor(4000000000u, 4000000001u));
    return 0;
}
```

```console
$ gcc lea_main.c lea_math.S -o lea_math && ./lea_math
times3(14) = 42
times10(-7) = -70
poly(3, 4) = 131
add3(1, 2, -10) = -7
avg_floor(4000000000, 4000000001) = 4000000000
```

`avg_floor` shows a typical use: the sum of two 32-bit unsigned values needs 33 bits, so the code widens them first; a 32-bit `add` would have wrapped around. Compilers use `lea` like this all the time; when you read compiler output, an `lea` is usually arithmetic, not an address. On ARM64 the 3-operand `add` with a shifted register (`add x0, x1, x2, lsl #2`) plays the same role.

---

## 14. Addressing modes

### 14.1 The general form

A memory operand in 64-bit mode has the general form

```
    [ base + index*scale + displacement ]      (plus an optional fs: or gs: prefix)
```

| Part | Allowed values |
|---|---|
| **base** | any of the 16 GPRs, or `rip` (then no index is allowed) |
| **index** | any GPR **except `rsp`** |
| **scale** | 1, 2, 4 or 8 |
| **displacement** | a signed 8-bit or 32-bit constant (or a symbol) |

Every part is optional, but at least one must be present. The forms you use every day:

| Form | Intel | AT&T | Typical use |
|---|---|---|---|
| register indirect | `[rbx]` | `(%rbx)` | `*p` |
| base + displacement | `[rbp - 8]`, `[rdi + 16]` | `-8(%rbp)`, `16(%rdi)` | local variable, struct field |
| base + index | `[rdi + rcx]` | `(%rdi,%rcx)` | `p[i]` for bytes |
| base + index*scale | `[rdi + rcx*4]` | `(%rdi,%rcx,4)` | `int a[i]` |
| base + index*scale + disp | `[rdi + rcx*8 + 16]` | `16(%rdi,%rcx,8)` | `s[i].field`, `a[i+2]` |
| index*scale + disp | `[rcx*8 + table]` | `table(,%rcx,8)` | static array (non-PIE only) |
| RIP-relative | `[rip + var]` | `var(%rip)` | global variable, constant |
| absolute | `[0x1000]`, `ds:var` | `0x1000`, `var` | non-PIE only, see [§15](#15-position-independent-code-and-absolute-addresses) |
| segment-relative | `fs:[0x28]`, `fs:[rax]` | `%fs:0x28`, `%fs:(%rax)` | thread-local storage |

The address arithmetic is done in 64 bits and wraps around. There is no automatic scaling by element size as in C: `[rdi + rcx*4]` is "4 bytes per element" because you wrote `*4`. A scale of 3 is not possible (but `lea` can compute `rcx*3` first). Unlike ARM64, x86-64 has no pre- or post-increment addressing: you update the register with a separate `add`/`inc`, or use `push`/`pop` or the string instructions.

### 14.2 Demo: an array of structures

```asm
// file: addr_modes.S
// Every common addressing mode on an array of structs:
//   struct point { int32_t x, y; int64_t tag; };   // 16 bytes
    .intel_syntax noprefix

    .data
    .balign 16
points:
    .long   1, 2
    .quad   100
    .long   3, 4
    .quad   200
    .long   5, 6
    .quad   300
global_counter:
    .quad   7

    .text
    .global addr_demo
# void addr_demo(int64_t out[8], long i)    rdi = out, rsi = i
addr_demo:
    lea     rdx, [rip + points]         # RIP-relative: address of the array
    mov     eax, [rdx]                  # [base]: points[0].x
    mov     [rdi + 0*8], rax
    mov     eax, [rdx + 4]              # [base + disp]: points[0].y
    mov     [rdi + 1*8], rax
    mov     rax, [rdx + 8]              # points[0].tag
    mov     [rdi + 2*8], rax
    mov     rcx, rsi
    shl     rcx, 4                      # i * 16: struct size is not a valid scale
    movsxd  rax, dword ptr [rdx + rcx]  # [base + index]: points[i].x, sign-extended
    mov     [rdi + 3*8], rax
    mov     rax, [rdx + rcx + 8]        # [base + index + disp]: points[i].tag
    mov     [rdi + 4*8], rax
    mov     eax, [rdx + rsi*8 + 4]      # [base + index*8 + disp]: int32 element 2i+1 of the flat array
    mov     [rdi + 5*8], rax
    mov     rax, [rip + global_counter] # RIP-relative load
    mov     [rdi + 6*8], rax
    inc     qword ptr [rip + global_counter]   # read-modify-write on memory
    mov     rax, [rip + global_counter]
    mov     [rdi + 7*8], rax
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: addr_main.c
#include <stdio.h>
#include <stdint.h>

void addr_demo(int64_t out[8], long i);

int main(void) {
    int64_t o[8];
    addr_demo(o, 2);
    printf("points[0].x = %lld, .y = %lld, .tag = %lld\n", (long long)o[0], (long long)o[1], (long long)o[2]);
    printf("points[2].x = %lld, .tag = %lld\n", (long long)o[3], (long long)o[4]);
    printf("flat int32 element 5 = %lld\n", (long long)o[5]);
    printf("global_counter = %lld, after inc = %lld\n", (long long)o[6], (long long)o[7]);
    return 0;
}
```

```console
$ gcc addr_main.c addr_modes.S -o addr_modes && ./addr_modes
points[0].x = 1, .y = 2, .tag = 100
points[2].x = 5, .tag = 300
flat int32 element 5 = 4
global_counter = 7, after inc = 8
$ clang addr_main.c addr_modes.S -o addr_modes_clang && ./addr_modes_clang | tail -1
global_counter = 7, after inc = 8
```

`[rdx + rsi*8 + 4]` with `i = 2` addresses byte offset 20 of the array, which is the `int32` at index 5 of the flat array (`points[1].y = 4`): the processor does not know about the struct; only the arithmetic matters.

### 14.3 Encoding corner cases

How a memory operand is encoded matters for code size, and two registers are special:

- **`rsp` and `r12` as base** need an extra *SIB* byte (scale-index-base), so `[rsp]` costs one byte more than `[rax]`.
- **`rbp` and `r13` as base** cannot be encoded without a displacement, so `[rbp]` is encoded as `[rbp + 0]` with an 8-bit zero displacement.
- **No base, only index** (`[rcx*8]`) always needs a 32-bit displacement.
- **`rsp` can never be an index**, and the scale must be 1, 2, 4 or 8:

```asm
// file: modes_size.S
    .intel_syntax noprefix
    .text
    mov     rax, [rax]
    mov     rax, [rsp]          # SIB byte needed
    mov     rax, [r12]          # SIB byte needed
    mov     rax, [rbp]          # disp8 = 0 needed
    mov     rax, [r13]          # disp8 = 0 needed
    mov     rax, [rax + 8]      # disp8
    mov     rax, [rax + 1000]   # disp32
    mov     rax, [rax + rcx*8]
    mov     rax, [rcx*8]        # no base: disp32 = 0
    mov     rax, [rip + 0]      # RIP-relative: always disp32

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c modes_size.S -o modes_size.o && objdump -d -M intel modes_size.o | tail -11
   0:	48 8b 00             	mov    rax,QWORD PTR [rax]
   3:	48 8b 04 24          	mov    rax,QWORD PTR [rsp]
   7:	49 8b 04 24          	mov    rax,QWORD PTR [r12]
   b:	48 8b 45 00          	mov    rax,QWORD PTR [rbp+0x0]
   f:	49 8b 45 00          	mov    rax,QWORD PTR [r13+0x0]
  13:	48 8b 40 08          	mov    rax,QWORD PTR [rax+0x8]
  17:	48 8b 80 e8 03 00 00 	mov    rax,QWORD PTR [rax+0x3e8]
  1e:	48 8b 04 c8          	mov    rax,QWORD PTR [rax+rcx*8]
  22:	48 8b 04 cd 00 00 00 	mov    rax,QWORD PTR [rcx*8+0x0]
  29:	00
  2a:	48 8b 05 00 00 00 00 	mov    rax,QWORD PTR [rip+0x0]        # 0x31
```

```asm
// file: modes_bad.S
    .intel_syntax noprefix
    .text
    lea     rax, [rsp*2]        # rsp cannot be an index
    lea     rax, [rbx + rcx*3]  # scale 3 does not exist
    lea     rax, [rbx + rcx + rdx]  # only one index

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c modes_bad.S -o modes_bad.o
<any>Assembler messages:
modes_bad.S:4: Error: `[rsp*2]' is not a valid base/index expression
modes_bad.S:5: Error: `[rbx+rcx*3]' is not a valid base/index expression
modes_bad.S:6: Error: `[rbx+rcx+rdx]' is not a valid base/index expression
```

### 14.4 32-bit addresses

With an `0x67` *address-size prefix*, 64-bit code can compute addresses in 32 bits: `mov eax, [ebx + ecx*4]` uses only the low 32 bits of the registers, and the result is zero-extended. Compilers use it for the x32 ABI; you will rarely need it. `lea` with a 32-bit *destination* (`lea eax, [rdi + rsi]`) is different: the address is computed in 64 bits and then truncated, and no prefix is needed.

---

## 15. Position-independent code and absolute addresses

### 15.1 Why absolute 32-bit addresses fail in a PIE

In a non-PIE executable, the linker places the program at a fixed address (`0x400000` by default), below 2 GiB. Every address fits in a sign-extended 32-bit displacement, and the code can use absolute addressing: `mov eax, [counter]` (with no base register) or `mov edi, offset msg`. This is the *small code model*.

A PIE is loaded at a random address chosen by the kernel, typically around `0x55xxxxxxxxxx`, which does not fit in 32 bits. An instruction with a 32-bit absolute address cannot reach it, so the linker refuses to build a PIE from such code:

```asm
// file: absolute.S
// Uses an absolute address: works only in a non-PIE executable.
    .intel_syntax noprefix
    .data
counter: .long 41

    .text
    .global main
main:
    mov     eax, dword ptr [counter]    # no rip: absolute 32-bit address
    inc     eax                         # return 42
    ret

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -no-pie absolute.S -o absolute_nopie && ./absolute_nopie; echo "exit status: $?"
exit status: 42
$ objdump -dr -M intel absolute_nopie | grep -A1 '<main>:' | tail -1
  401136:	8b 04 25 10 40 40 00 	mov    eax,DWORD PTR ds:0x404010
$ gcc -pie absolute.S -o absolute_pie
/usr/bin/ld.bfd: <any>.o: relocation R_X86_64_32S against `.data' can not be used when making a PIE object; recompile with -fPIE
/usr/bin/ld.bfd: failed to set dynamic section sizes: bad value
collect2: error: ld returned 1 exit status
```

`R_X86_64_32S` is the relocation for a 32-bit sign-extended absolute address. The linker's suggestion `recompile with -fPIE` is for C code; in assembly the fix is RIP-relative addressing:

```asm
// file: relative.S
// RIP-relative addressing: works in PIE and non-PIE executables.
    .intel_syntax noprefix
    .data
counter: .long 41

    .text
    .global main
main:
    mov     eax, dword ptr [rip + counter]
    inc     eax
    ret

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -pie relative.S -o relative_pie && ./relative_pie; echo "exit status: $?"
exit status: 42
$ gcc -no-pie relative.S -o relative_nopie && ./relative_nopie; echo "exit status: $?"
exit status: 42
```

A third option, `movabs rax, offset counter` (a 64-bit absolute address), *can* be linked into a PIE, but only by patching the code at load time (a *text relocation*), which makes the code pages writable for a moment and unshareable. The linker warns about it, and some systems refuse to run such programs:

```asm
// file: textrel.S
    .intel_syntax noprefix
    .data
counter: .long 41
    .text
    .global main
main:
    movabs  rax, offset counter     # 64-bit absolute address: needs a text relocation
    mov     eax, [rax]
    inc     eax
    ret

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -pie textrel.S -o textrel && ./textrel; echo "exit status: $?"
/usr/bin/ld.bfd: <any>.o: warning: relocation in read-only section `.text'
/usr/bin/ld.bfd: warning: creating DT_TEXTREL in a PIE
exit status: 42
```

### 15.2 The rules for position-independent assembly

| Want | Non-PIE only | Position-independent |
|---|---|---|
| load a global | `mov eax, [var]` | `mov eax, [rip + var]` |
| address of a global | `mov edi, offset var` | `lea rdi, [rip + var]` |
| index a global array | `mov eax, [table + rcx*4]` | `lea rdx, [rip + table]` then `mov eax, [rdx + rcx*4]` |
| call a function | `call func` | `call func` (relative anyway); for a shared-library function `call func@PLT` |
| a global defined in a shared library | — | load its address from the GOT: `mov rax, [rip + var@GOTPCREL]` ([guide 03](03-functions-abi-and-os.md)) |
| a table of addresses (jump table) | `.quad label` | `.quad label` in `.data` works (the loader fixes it); better: `.long label - table` offsets ([guide 02](02-instruction-set.md)) |

`jmp` and `call` with a label are always relative (the encoding holds a displacement from the next instruction), so code without data references is automatically position-independent. ARM64 has no absolute-address problem of this kind because it never encodes addresses in instructions; it always uses `adr`/`adrp`.

### 15.3 Seeing ASLR

The point of PIE is that the program is loaded at a different address each run. This program prints the address of its own `main`:

```asm
// file: where.S
    .intel_syntax noprefix
    .section .rodata
fmt:    .asciz "%p\n"
    .text
    .global main
main:
    push    rbx
    lea     rdi, [rip + fmt]
    lea     rsi, [rip + main]       # our own address
    xor     eax, eax
    call    printf@PLT
    xor     eax, eax
    pop     rbx
    ret

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -pie where.S -o where_pie && gcc -no-pie where.S -o where_nopie
$ ./where_nopie; ./where_nopie
0x401156
0x401156
$ a=$(./where_pie); b=$(./where_pie); echo "$a"; [ "$a" != "$b" ] && echo "PIE: different address on each run"
0x<any>
PIE: different address on each run
$ setarch -R ./where_pie
0x555555555139
```

`setarch -R` disables address randomization for one command; then the kernel loads a PIE at `0x555555554000` (and `main` is at offset `0x1139` in this file), which is also what you see under GDB (it disables ASLR by default).

---

## 16. Endianness and alignment

### 16.1 Little-endian

x86 is **little-endian**: a multi-byte value is stored with its **least significant byte at the lowest address**. The 64-bit value `0x1122334455667788` stored at address `A` occupies:

```
 address:  A    A+1  A+2  A+3  A+4  A+5  A+6  A+7
 byte:     88   77   66   55   44   33   22   11
```

A useful consequence: a narrower load from the same address reads the low part of the value. `mov al, [A]` gives `0x88`, `mov ax, [A]` gives `0x7788`, `mov eax, [A]` gives `0x55667788`, so a pointer to a `uint64_t` is also a valid pointer to its low `uint32_t`. Network protocols and many file formats are **big-endian**; convert with `bswap` or `movbe` ([section 12.4](#124-xchg-bswap-movbe)).

```asm
// file: endian.S
    .intel_syntax noprefix
    .data
value:  .quad   0x1122334455667788

    .text
    .global endian_demo
# void endian_demo(uint64_t out[5])
endian_demo:
    movzx   eax, byte ptr [rip + value]     # lowest address
    mov     [rdi + 0*8], rax
    movzx   eax, word ptr [rip + value]
    mov     [rdi + 1*8], rax
    mov     eax, dword ptr [rip + value]
    mov     [rdi + 2*8], rax
    movzx   eax, byte ptr [rip + value + 7] # highest address
    mov     [rdi + 3*8], rax
    mov     eax, dword ptr [rip + value + 2] # an unaligned 4-byte load from the middle
    mov     [rdi + 4*8], rax
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: endian_main.c
#include <stdio.h>
#include <stdint.h>

void endian_demo(uint64_t out[5]);

int main(void) {
    uint64_t o[5];
    endian_demo(o);
    printf("byte  at +0: 0x%llx\n", (unsigned long long)o[0]);
    printf("word  at +0: 0x%llx\n", (unsigned long long)o[1]);
    printf("dword at +0: 0x%llx\n", (unsigned long long)o[2]);
    printf("byte  at +7: 0x%llx\n", (unsigned long long)o[3]);
    printf("dword at +2: 0x%llx\n", (unsigned long long)o[4]);
    return 0;
}
```

```console
$ gcc endian_main.c endian.S -o endian && ./endian
byte  at +0: 0x88
word  at +0: 0x7788
dword at +0: 0x55667788
byte  at +7: 0x11
dword at +2: 0x33445566
$ gcc -c endian.S -o endian.o && objdump -s -j .data endian.o | tail -2
Contents of section .data:
 0000 88776655 44332211                    .wfUD3".
```

The `objdump -s` line shows the bytes in memory order: `88776655 44332211`.

### 16.2 Alignment

A value is **naturally aligned** when its address is a multiple of its size: a 4-byte `int` at an address divisible by 4, an 8-byte `long` at an address divisible by 8. x86 is forgiving:

- **Ordinary loads and stores may be unaligned**, and on modern processors they cost nothing extra unless they cross a 64-byte cache-line boundary (then they cost a little), or a 4 KiB page boundary (more).
- **Some instructions require alignment** and raise a general-protection fault (`SIGSEGV`) otherwise: the SSE "aligned" moves `movaps`/`movapd`/`movdqa` and SSE arithmetic with a 16-byte memory operand, AVX `vmovaps` with 32-byte alignment, AVX-512 with 64, `cmpxchg16b` with 16, and `fxsave`/`xsave`.
- **Atomic operations** on values that cross a cache line ("split locks") are extremely slow, and recent Linux kernels may warn about them or slow the offending process down.
- **The ABI requires alignment** in some places: `rsp` must be 16-byte aligned at a `call` ([section 6.4](#64-hello-world-with-the-c-library)); C types have their natural alignment in structs.
- If you set the **AC flag** (alignment check, bit 18 of RFLAGS), Linux delivers `SIGBUS` for unaligned user-mode accesses. Nobody uses it in practice, but it is a nice way to find unaligned accesses.

```asm
// file: align_fault.S
// An unaligned movups is fine; an unaligned movaps faults.
    .intel_syntax noprefix
    .global _start
    .data
    .balign 16                  # buf starts at a multiple of 16
buf:    .quad   0, 0, 0, 0

    .text
_start:
    movups  xmm0, [rip + buf + 4]   # "unaligned" move: OK at any address
    movaps  xmm0, [rip + buf + 4]   # "aligned" move: address must be a multiple of 16
    mov     eax, 60
    xor     edi, edi
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static align_fault.S -o align_fault
$ ulimit -c 0; ./align_fault; echo "exit status: $?"
bash: line 1: <any> Segmentation fault <any>./align_fault
exit status: 139
```

```asm
// file: align_check.S
// Turn on alignment checking (AC flag) and do an unaligned load.
    .intel_syntax noprefix
    .global _start
    .data
buf:    .quad   0, 0

    .text
_start:
    mov     rax, [rip + buf + 1]    # unaligned load: fine
    pushfq
    or      qword ptr [rsp], 1 << 18    # set AC in the saved flags
    popfq
    mov     rax, [rip + buf + 1]    # now: alignment check exception
    mov     eax, 60
    xor     edi, edi
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static align_check.S -o align_check
$ ulimit -c 0; ./align_check; echo "exit status: $?"
bash: line 1: <any> Bus error <any>./align_check
exit status: 135
```

Status 139 is 128 + 11 (`SIGSEGV`), 135 is 128 + 7 (`SIGBUS`). In data sections, use `.balign N` (GAS) or `align N` (NASM) before data that must be aligned. ARM64 is similar for normal accesses, but faults on unaligned atomic and exclusive accesses.

---

## 17. Sections and data directives

### 17.1 Sections

An object file is divided into **sections**. The linker merges sections of the same name from all input files and places them in segments with the right permissions.

| Section | Contents | Permissions | GAS | NASM |
|---|---|---|---|---|
| `.text` | code | read + execute | `.text` | `section .text` |
| `.rodata` | constants, string literals, jump tables | read | `.section .rodata` | `section .rodata` |
| `.data` | initialized global variables | read + write | `.data` | `section .data` |
| `.bss` | zero-initialized variables; takes **no space in the file** | read + write | `.bss` | `section .bss` |
| `.data.rel.ro` | data with addresses that the loader fixes, then made read-only | read (after relocation) | `.section .data.rel.ro,"aw"` | `section .data.rel.ro` |
| `.tdata`, `.tbss` | thread-local variables | per thread | `.section .tdata,"awT",@progbits` | `section .tdata tls` |
| `.note.GNU-stack` | empty marker: the stack need not be executable | — | `.section .note.GNU-stack,"",@progbits` | `section .note.GNU-stack noalloc noexec nowrite progbits` |

GAS's general form is `.section name, "flags", @type`, with flags `a` (allocatable: loaded into memory), `w` (writable), `x` (executable), `M` (mergeable), `S` (strings), `T` (TLS), `G` (group, for C++ `inline` functions); types `@progbits` (has contents) and `@nobits` (like `.bss`). `.pushsection`/`.popsection` switch temporarily, `.previous` goes back to the previous section. NASM writes the attributes as words: `section .mydata progbits alloc write noexec align=16`.

### 17.2 Data directives: GAS and NASM side by side

| Data | GAS | NASM |
|---|---|---|
| 8-bit | `.byte 1, 2, 0xff` | `db 1, 2, 0xff` |
| 16-bit | `.short 1` (also `.word`, `.2byte`, `.hword`) | `dw 1` |
| 32-bit | `.long 1` (also `.int`, `.4byte`) | `dd 1` |
| 64-bit | `.quad 1` (also `.8byte`) | `dq 1` |
| 128-bit | `.octa 1` | `do 1` (also `ddq`) |
| float / double | `.float 1.5`, `.double 1.5` (also `.single`) | `dd 1.5`, `dq 1.5` |
| 80-bit x87 | `.tfloat`… (rarely) | `dt 1.5` |
| string, no terminator | `.ascii "abc"` | `db "abc"` |
| string + 0 | `.asciz "abc"` (also `.string`) | `db "abc", 0` |
| repeated value | `.fill 10, 4, 7` (10 × 4-byte 7) | `times 10 dd 7` |
| zero bytes | `.skip 64` (also `.space 64`, `.zero 64`) | `times 64 db 0` |
| reserve in `.bss` | `.skip 64` | `resb 64` (`resw`, `resd`, `resq`) |
| alignment (bytes) | `.balign 16` | `align 16` (in code: pads with NOPs) / `alignb 16` (in `.bss`) |
| alignment (power of 2) | `.p2align 4` (= 16) | — |
| constant | `.equ N, 10` (also `.set`, `N = 10`) | `N equ 10` |
| current location | `.` | `$` (and `$$` = section start) |
| binary file | `.incbin "file"` | `incbin "file"` |
| uninitialized common symbol | `.comm name, size, align` | `common name size:align` |

A warning about `.align`: on x86 targets, GAS's `.align N` means **N bytes**, but on some other architectures (including ARM) it means 2<sup>N</sup>. Write `.balign` (bytes) or `.p2align` (power of two) to be unambiguous. Escapes in GAS strings: `\n`, `\t`, `\\`, `\"`, `\0`, `\x41`, octal `\101`. NASM interprets C-style escapes only inside **backquotes**: `` db `Hello\n`, 0 ``; in single or double quotes, `\n` is two characters.

### 17.3 Demo: the same data in GAS and NASM

These two files define exactly the same bytes in `.data`:

```asm
// file: data_gas.S
    .data
    .global table
table:
    .byte   1, 2, 3, 0xff
    .short  0x1234
    .balign 4
    .long   -1
    .quad   0x0102030405060708
    .ascii  "AB"
    .asciz  "C\n"
    .fill   3, 2, 0x7777            # 3 copies of the 2-byte value 0x7777
    .balign 8
    .double 1.5
    .equ    TABLE_SIZE, . - table

    .section .note.GNU-stack,"",@progbits
```

```nasm
; file: data_nasm.asm
        section .data
        global  table
table:
        db      1, 2, 3, 0xff
        dw      0x1234
        align   4, db 0             ; pad with zero bytes
        dd      -1
        dq      0x0102030405060708
        db      "AB"
        db      `C\n`, 0            ; backquotes: C escapes
        times 3 dw 0x7777
        align   8, db 0
        dq      1.5                 ; NASM: floating-point literal in dq = double
TABLE_SIZE equ  $ - table

        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ gcc -c data_gas.S -o data_gas.o && nasm -f elf64 data_nasm.asm -o data_nasm.o
$ objcopy -O binary -j .data data_gas.o data_gas.bin && objcopy -O binary -j .data data_nasm.o data_nasm.bin
$ cmp data_gas.bin data_nasm.bin && echo "identical .data sections"
identical .data sections
$ od -A d -t x1 data_gas.bin
0000000 01 02 03 ff 34 12 00 00 ff ff ff ff 08 07 06 05
0000016 04 03 02 01 41 42 43 0a 00 77 77 77 77 77 77 00
0000032 00 00 00 00 00 00 f8 3f
0000040
```

Reading the dump: `01 02 03 ff`, then `34 12` (0x1234 little-endian), two padding zeros for `.balign 4`, `ff ff ff ff` (-1), the eight bytes of the quad in reverse order, `41 42` ("AB"), `43 0a 00` ("C\n" and the terminator), three `77 77`, padding, and `00 00 00 00 00 00 f8 3f` (1.5 as an IEEE 754 double).

NASM's `align` in a code section pads with NOP instructions by default; in a data section write `align 4, db 0` to pad with zeros, as above. GAS's `.balign` pads with zeros in data sections and with NOPs in code sections automatically.

### 17.4 The BSS section

Data in `.bss` is zero when the program starts and **takes no space in the file**: the ELF header only records its size. Use it for large buffers.

```asm
// file: bss_demo.S
    .intel_syntax noprefix
    .global _start
    .bss
    .balign 64
big:    .skip   1 << 20         # 1 MiB, zero-filled at load time

    .data
small:  .quad   1

    .text
_start:
    mov     rax, [rip + big + 12345]    # reads 0
    add     rax, [rip + small]          # + 1
    mov     rdi, rax                    # exit(1)
    mov     eax, 60
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static bss_demo.S -o bss_demo && ./bss_demo; echo "exit status: $?"
exit status: 1
$ size bss_demo
   text	   data	    bss	    dec	    hex	filename
    108	      8	1048576	1048692	 100074	bss_demo
$ ls -l bss_demo | awk '{print $5 " bytes on disk"}'
9144 bytes on disk
```

The 1 MiB buffer counts in `bss` but the file stays small. In NASM, reserve space with `resb`/`resq` in a `section .bss`: `big: resb 1 << 20`.

---

## 18. Symbols and labels

### 18.1 Labels and symbols

A **label** (`name:`) gives a name to the current address. A **symbol** is an entry in the object file's symbol table: a name, a value (usually an address), a section, a size, a type and a *binding* (local, global or weak). Labels become symbols, except `.L` labels and numeric labels.

| GAS directive | NASM | Meaning |
|---|---|---|
| `.global name` / `.globl name` | `global name` | visible to other object files |
| (undefined names are external) | `extern name` | defined in another file |
| `.local name` | (default) | not exported (the default for labels) |
| `.weak name` | `weak name` (ELF) | global, but can be overridden by a normal ("strong") definition, and may stay undefined (value 0) |
| `.hidden name` | `global name:function hidden` | global within the final executable or library, not exported from a shared library |
| `.type name, @function` / `@object` | `global name:function` / `:data` | symbol type: needed for correct `objdump`, `gdb`, and PLT behaviour in shared libraries |
| `.size name, . - name` | `global name:function (name_end - name)` | symbol size: used by debuggers and tools such as `valgrind` |
| `.set name, expr` / `.equ` / `name = expr` | `name equ expr` | constant (may be redefined with `.set`) |
| `.equiv name, expr` | — | like `.equ`, but an error if `name` is already defined |

### 18.2 Local labels

Assembly code needs many labels for loops and branches. Three ways keep them out of the symbol table and avoid name clashes:

- **GAS `.L` prefix**: `.Lloop:` is an assembler-local label. It never reaches the object file, so `objdump` shows `<func+0x12>` instead of a confusing extra name. Compilers use `.L` for everything internal (`.L2`, `.LC0`).
- **GAS numeric labels**: `1:` can be defined many times. `1b` refers to the nearest `1:` **b**ackward, `1f` to the nearest **f**orward. Good for tiny loops and skips; for anything longer, a name is clearer.
- **NASM local labels**: a label starting with a dot (`.loop`) belongs to the previous non-local label: inside `strlen:`, `.loop` is really `strlen.loop`, so every function can have its own `.loop`. NASM labels starting with `..@` are not attached to anything (used inside macros).

```asm
// file: labels.S
    .intel_syntax noprefix
    .text
    .global count_char
    .type   count_char, @function
# size_t count_char(const char *s, int c): how many times c occurs in s
count_char:
    xor     eax, eax                # count
1:  movzx   edx, byte ptr [rdi]
    test    edx, edx
    jz      2f                      # end of string: forward to the next "2:"
    cmp     edx, esi
    jne     .Lskip
    inc     rax
.Lskip:
    inc     rdi
    jmp     1b                      # backward to the previous "1:"
2:  ret
    .size   count_char, . - count_char

    .global helper_visible
helper_visible:                     # global, but no .type/.size
    ret
local_helper:                       # an ordinary local symbol
    ret

    .section .note.GNU-stack,"",@progbits
```

```c
// file: labels_main.c
#include <stdio.h>
#include <stddef.h>

size_t count_char(const char *s, int c);

int main(void) {
    printf("%zu\n", count_char("assembly is a pleasure", 's'));
    return 0;
}
```

```console
$ gcc labels_main.c labels.S -o labels && ./labels
4
$ gcc -c labels.S -o labels.o && nm labels.o
0000000000000000 T count_char
0000000000000016 T helper_visible
0000000000000017 t local_helper
$ readelf -sW labels.o | grep -E 'count_char|helper'
     1: 0000000000000017     0 NOTYPE  LOCAL  DEFAULT    1 local_helper
     2: 0000000000000000    22 FUNC    GLOBAL DEFAULT    1 count_char
     3: 0000000000000016     0 NOTYPE  GLOBAL DEFAULT    1 helper_visible
```

`count_char` has type `FUNC` and size 22 (bytes of code); `helper_visible` has type `NOTYPE` and size 0, because we did not write `.type` and `.size`. No `.Lskip`, `1` or `2` appear. Always write `.type` and `.size` for functions that others call; [guide 03](03-functions-abi-and-os.md) explains why shared libraries need them.

### 18.3 Weak symbols

A **weak** definition is used only if no strong definition exists. Libraries use this for default implementations that the program may replace:

```asm
// file: weak.S
    .intel_syntax noprefix
    .text
    .weak   greeting_number
    .type   greeting_number, @function
greeting_number:                    # default implementation: returns 1
    mov     eax, 1
    ret
    .size   greeting_number, . - greeting_number

    .section .note.GNU-stack,"",@progbits
```

```c
// file: weak_main.c
#include <stdio.h>
int greeting_number(void);
int main(void) { printf("greeting_number() = %d\n", greeting_number()); return 0; }
```

```c
// file: weak_override.c
int greeting_number(void) { return 42; }   /* a strong definition wins */
```

```console
$ gcc weak_main.c weak.S -o weak_default && ./weak_default
greeting_number() = 1
$ gcc weak_main.c weak.S weak_override.c -o weak_overridden && ./weak_overridden
greeting_number() = 42
$ gcc -c weak.S -o weak.o && nm weak.o
0000000000000000 W greeting_number
```

`W` in the `nm` output marks a weak symbol. Two *strong* definitions of the same name would be a link error ("multiple definition").

---

## 19. Macros

Both assemblers have a macro language: text substitution with parameters, repetition and local labels. Macros remove repetitive code (system calls, prologues, tables). Use them with restraint: code full of clever macros is hard for the next reader, and the disassembler shows only the expansion.

### 19.1 GAS macros

| Directive | Meaning |
|---|---|
| `.macro name a, b=default, rest:vararg` … `.endm` | define a macro; use parameters as `\a`, `\b`, `\rest` |
| `\a:req` | the parameter is required |
| `\@` | a counter, unique per expansion: for labels inside macros |
| `\()` | separates a parameter name from following text: `\reg\()d` |
| `.exitm` | leave the expansion early |
| `.purgem name` | delete a macro |
| `.rept N` … `.endr` | repeat a block N times |
| `.irp sym, a, b, c` … `.endr` | repeat for each value, `\sym` replaced |
| `.irpc sym, chars` … `.endr` | repeat for each character |
| `.set` / `.equ` inside `.rept` | assembly-time counters |

```asm
// file: macros_gas.S
// GAS macros: a write helper, a table built with .rept, and register lists with .irp.
    .intel_syntax noprefix

    .equ    SYS_write, 1
    .equ    SYS_exit, 60

# write_lit "text": emit the string into .rodata and write it to stdout
.macro write_lit text:req
    .pushsection .rodata
.Lstr\@:    .ascii "\text"
    .equ    .Llen\@, . - .Lstr\@     # length, as a named constant
    .popsection
    mov     eax, SYS_write
    mov     edi, 1
    lea     rsi, [rip + .Lstr\@]
    mov     edx, offset .Llen\@
    syscall
.endm

# push_all / pop_all: save and restore a list of registers (pop in reverse order)
.macro push_all regs:vararg
    .irp r, \regs
    push    \r
    .endr
.endm
.macro pop_all r1, rest:vararg
    .ifnb \rest
    pop_all \rest           # recursion: pop the later registers first
    .endif
    pop     \r1
.endm

    .section .rodata
    .global squares
squares:                    # table of i*i for i = 0..9, built at assembly time
    .set    i, 0
    .rept   10
    .long   i * i
    .set    i, i + 1
    .endr

    .text
    .global _start
_start:
    push_all rbx, r12, r13
    write_lit "Hello from a GAS macro\n"
    write_lit "and again, with a different label\n"
    pop_all rbx, r12, r13
    mov     edi, [rip + squares + 9*4]      # squares[9] = 81
    mov     eax, SYS_exit
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static macros_gas.S -o macros_gas && ./macros_gas; echo "exit status: $?"
Hello from a GAS macro
and again, with a different label
exit status: 81
$ clang -nostdlib -static macros_gas.S -o macros_gas_clang && ./macros_gas_clang
Hello from a GAS macro
and again, with a different label
$ objdump -d -M intel --no-show-raw-insn macros_gas | sed -n '/<_start>:/,/syscall/p'
0000000000401000 <_start>:
  401000:	push   rbx
  401001:	push   r12
  401003:	push   r13
  401005:	mov    eax,0x1
  40100a:	mov    edi,0x1
  40100f:	lea    rsi,[rip+0x1012]        # 402028 <squares+0x28>
  401016:	mov    edx,0x17
  40101b:	syscall
$ objdump -d -M intel --no-show-raw-insn macros_gas | grep -E 'pop ' 
  401035:	pop    r13
  401037:	pop    r12
  401039:	pop    rbx
```

The disassembly shows what the macros produced: three pushes, the write sequence (with `\@` giving each string its own labels), and the pops in reverse order thanks to the recursive `pop_all`. The squares table was computed by the assembler. (`objdump` names the string's address `<squares+0x28>` because the `.L` labels are gone and `squares` is the nearest symbol before it in `.rodata`.)

To see the expansion before assembling, ask GAS for a listing: `-Wa,-alm=listing.txt` (`-a` listing, `l` assembly, `m` macro expansions).

```console
$ gcc -nostdlib -static -Wa,-alm=macros_gas.lst macros_gas.S -o macros_gas && grep -A4 'write_lit "Hello' macros_gas.lst | head -5
  53              	    write_lit "Hello from a GAS macro\n"
  53              	>  .pushsection .rodata
  53 0028 48656C6C 	> .Lstr1:.ascii "Hello from a GAS macro\n"
  53      6F206672
  53      6F6D2061
```

### 19.2 NASM macros

NASM has a separate preprocessor with more features:

| Construct | Meaning |
|---|---|
| `%define NAME value`, `%define F(x) (x*2)` | single-line macros (expanded when used) |
| `%xdefine` | like `%define`, but the body is expanded at definition time |
| `%assign i i+1` | numeric single-line macro (evaluated) |
| `%undef NAME` | remove |
| `%macro name N` … `%endmacro` | multi-line macro with exactly N parameters: `%1`, `%2`, …; `%0` = count |
| `%macro name 1-3 default2, default3` | 1 to 3 parameters with defaults |
| `%macro name 1-*` | at least one, any number; `%rotate 1` shifts the list |
| `%%label` | label local to one expansion (NASM's `\@`) |
| `%rep N` … `%endrep`, `%exitrep` | repetition |
| `%strlen`, `%substr`, `%strcat` | string functions |
| `%+` | token pasting: `reg %+ d` |
| `%error`, `%warning`, `%fatal` | diagnostics |
| `nasm -E file.asm` | print the preprocessed source |

```nasm
; file: macros_nasm.asm
; The same program with NASM macros.
        default rel

%define SYS_write 1
%define SYS_exit  60

; write_lit "text": string in .rodata, written to stdout
%macro write_lit 1
        section .rodata
%%str:  db      %1
%%end:
        section .text
        mov     eax, SYS_write
        mov     edi, 1
        lea     rsi, [%%str]
        mov     edx, %%end - %%str
        syscall
%endmacro

; push_all r1, r2, ...: push in order
%macro push_all 1-*
%rep %0
        push    %1
%rotate 1
%endrep
%endmacro

; pop_all r1, r2, ...: pop in reverse order
%macro pop_all 1-*
%rep %0
%rotate -1
        pop     %1
%endrep
%endmacro

        section .rodata
        global  squares
squares:
%assign i 0
%rep 10
        dd      i * i
%assign i i+1
%endrep

        section .text
        global  _start
_start:
        push_all rbx, r12, r13
        write_lit `Hello from a NASM macro\n`
        write_lit `and again, with a different label\n`
        pop_all rbx, r12, r13
        mov     edi, [squares + 9*4]
        mov     eax, SYS_exit
        syscall

        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ nasm -f elf64 macros_nasm.asm -o macros_nasm.o && ld macros_nasm.o -o macros_nasm && ./macros_nasm; echo "exit status: $?"
Hello from a NASM macro
and again, with a different label
exit status: 81
$ nasm -E macros_nasm.asm | grep -E '^\s*(push|pop)\s'
 push rbx
 push r12
 push r13
 pop r13
 pop r12
 pop rbx
```

Note the difference in how a macro "goes back" to the code section: GAS's `.pushsection`/`.popsection` returns to whatever section was active; the NASM macro simply switches to `.text`, which is correct here but would be wrong if it were used in another section. NASM also has `%push`/`%pop` *context stacks* for building structured-programming macros (`IF`/`ELSE`/`ENDIF`), described in its manual.

### 19.3 Macros or functions?

A macro is expanded at every use, so it makes the code bigger; a function is written once and costs a `call` and `ret`. Use macros for short sequences (a system call, a register list, a table generator) and for things a function cannot do (defining data, choosing instructions at assembly time). Use functions for anything with a loop. The C preprocessor (`#define`) also works in `.S` files, but it does not understand assembly: it cannot generate unique labels, and its `#` operator conflicts with GAS comments. Prefer GAS macros for multi-line code and `#define` for constants shared with C headers ([section 20](#20-conditional-assembly-includes-and-the-preprocessor)).

---

## 20. Conditional assembly, includes and the preprocessor

### 20.1 Conditional assembly

Both assemblers can include or skip code depending on constants, which you can set from the command line. This is how one source file supports several targets or a debug build.

| GAS | NASM | C preprocessor (`.S` only) |
|---|---|---|
| `.if expr` / `.elseif` / `.else` / `.endif` | `%if expr` / `%elif` / `%else` / `%endif` | `#if` / `#elif` / `#else` / `#endif` |
| `.ifdef sym` / `.ifndef sym` | `%ifdef NAME` / `%ifndef` | `#ifdef` / `#ifndef` |
| `.ifb \arg` / `.ifnb` (blank argument) | `%ifempty` / `%ifnempty` | — |
| `.ifc a, b` (strings equal) | `%ifidn a, b` / `%ifidni` (case-insensitive) | — |
| `.error "msg"`, `.warning "msg"` | `%error msg`, `%warning msg` | `#error msg` |
| define from the command line: `as --defsym NAME=1` (via GCC: `-Wa,--defsym,NAME=1`) | `nasm -DNAME=1` | `gcc -DNAME=1` |

```asm
// file: cond.S
// One source, several builds: chosen with -D (cpp) or --defsym (GAS).
    .intel_syntax noprefix
    .global _start

#ifndef GREETING_COUNT
#define GREETING_COUNT 1                // cpp: default value
#endif

    .ifndef VERBOSE                     # GAS: a symbol set with --defsym
    .equ    VERBOSE, 0
    .endif

    .section .rodata
msg:    .ascii  "hi\n"
dbg:    .ascii  "[verbose build]\n"

    .text
_start:
    .if VERBOSE
    mov     eax, 1
    mov     edi, 1
    lea     rsi, [rip + dbg]
    mov     edx, 16
    syscall
    .endif

    .rept   GREETING_COUNT              # cpp replaced the name with a number
    mov     eax, 1
    mov     edi, 1
    lea     rsi, [rip + msg]
    mov     edx, 3
    syscall
    .endr

#if GREETING_COUNT > 3
    .error  "too many greetings"
#endif
    mov     eax, 60
    xor     edi, edi
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static cond.S -o cond && ./cond
hi
$ gcc -nostdlib -static -DGREETING_COUNT=3 -Wa,--defsym,VERBOSE=1 cond.S -o cond && ./cond
[verbose build]
hi
hi
hi
$ gcc -nostdlib -static -DGREETING_COUNT=5 cond.S -o cond
<any>Assembler messages:
cond.S:37: Error: too many greetings
```

### 20.2 Sharing constants with C through headers

Because `.S` files go through the C preprocessor, you can include system headers that contain only `#define`s, such as `<asm/unistd.h>` (system call numbers) and `<asm/errno.h>`, or your own header shared with C. C declarations in a header would confuse the assembler; guard them with `#ifndef __ASSEMBLER__`, a macro that GCC and Clang define when preprocessing assembly.

```c
// file: shared.h
#ifndef SHARED_H
#define SHARED_H

#define BUF_SIZE 64             /* usable from C and from assembly */

#ifndef __ASSEMBLER__           /* C only */
#include <stddef.h>
size_t fill_buffer(char *buf);
#endif

#endif
```

```asm
// file: fill.S
#include <asm/unistd.h>         // __NR_write = 1, __NR_exit = 60, ...
#include "shared.h"

    .intel_syntax noprefix
    .text
    .global fill_buffer
    .type   fill_buffer, @function
# size_t fill_buffer(char *buf): fill BUF_SIZE-1 bytes with 'x', add a 0, return the length
fill_buffer:
    mov     ecx, BUF_SIZE - 1
    mov     eax, 'x'            # character constants work in GAS
1:  mov     [rdi + rcx - 1], al
    dec     ecx
    jnz     1b
    mov     byte ptr [rdi + BUF_SIZE - 1], 0
    mov     eax, BUF_SIZE - 1
    ret
    .size   fill_buffer, . - fill_buffer

    .section .rodata
    .global syscall_numbers
syscall_numbers:
    .long   __NR_write, __NR_exit, __NR_getpid

    .section .note.GNU-stack,"",@progbits
```

```c
// file: fill_main.c
#include <stdio.h>
#include "shared.h"

extern const int syscall_numbers[3];

int main(void) {
    char buf[BUF_SIZE];
    size_t n = fill_buffer(buf);
    printf("%zu x's: %.10s...\n", n, buf);
    printf("write=%d exit=%d getpid=%d\n", syscall_numbers[0], syscall_numbers[1], syscall_numbers[2]);
    return 0;
}
```

```console
$ gcc fill_main.c fill.S -o fill && ./fill
63 x's: xxxxxxxxxx...
write=1 exit=60 getpid=39
```

### 20.3 Includes

| | GAS | NASM |
|---|---|---|
| include assembly source | `.include "file.s"` (search path: `-I dir`, through GCC `-Wa,-I,dir`) | `%include "file.inc"` (search path: `-I dir/`) |
| include through cpp (`.S`) | `#include "file.h"` (search path: `gcc -I dir`) | — |
| include raw bytes | `.incbin "file", skip, count` | `incbin "file", skip, count` |

`.incbin` is a neat way to embed a file (a font, a lookup table, a small image) in the executable:

```console
$ printf 'embedded file contents\n' > payload.txt
```

```asm
// file: incbin.S
    .intel_syntax noprefix
    .global _start
    .section .rodata
blob:   .incbin "payload.txt"
    .equ    blob_len, . - blob

    .text
_start:
    mov     eax, 1
    mov     edi, 1
    lea     rsi, [rip + blob]
    mov     edx, offset blob_len
    syscall
    mov     eax, 60
    xor     edi, edi
    syscall

    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -nostdlib -static incbin.S -o incbin && ./incbin
embedded file contents
```

Notice how the length is computed: `.equ blob_len, . - blob` names the difference of two addresses in the same section (a constant the assembler knows), and `offset blob_len` makes it an immediate. Writing `mov edx, offset blob_end - blob` directly works with GAS, but Clang rejects it ([section 8.4](#84-the-intel-syntax-ambiguity-symbol-or-memory)).

---

## 21. First steps with GDB

GDB lets you run a program one instruction at a time and look at registers and memory. It is the most important tool for assembly programming: when something crashes, you look at the faulting instruction and the registers, and the problem is usually obvious. [Guide 05](05-advanced-topics.md) covers debugging in depth (watchpoints, core files, reverse debugging, `rr`); this section gives you the essentials.

Build with `-g` so GDB can show source lines (GAS records the line of every instruction). Then:

| Command | Short | Does |
|---|---|---|
| `starti` | | start and stop at the very first instruction (before even the dynamic loader) |
| `break *0x401005`, `break _start`, `break file.S:20` | `b` | breakpoint at an address, a symbol, a line |
| `run`, `continue` | `r`, `c` | start, resume |
| `stepi`, `nexti` | `si`, `ni` | one instruction; `ni` steps over `call` |
| `finish` | | run until the current function returns |
| `info registers`, `info registers rax rdi` | `i r` | registers (`info all-registers` includes vector registers) |
| `p $rax`, `p/x $rax`, `p $eflags` | | print a register (in hex with `/x`; flags by name) |
| `x/4gx $rsp`, `x/16xb $rdi`, `x/s $rsi`, `x/5i $rip` | | examine memory: count, format (`x` hex, `d` decimal, `s` string, `i` instruction), size (`b` 1, `h` 2, `w` 4, `g` 8) |
| `display/i $pc` | | show the next instruction after every step |
| `disassemble`, `disassemble main` | | disassemble the current or a named function |
| `set disassembly-flavor intel` | | Intel syntax (put it in `~/.gdbinit`) |
| `layout asm`, `layout regs` | | text UI with assembly and registers (`tui disable` to leave) |
| `info proc mappings` | | the memory map of the process |

GDB can also run non-interactively with a script, which is how this example was produced. GDB disables address randomization, so the addresses are stable under the debugger; the stack addresses depend on the environment, so they are shown as `<any>`.

```console
$ gcc -g -nostdlib -static hello_raw.S -o hello_dbg
$ printf '%s\n' 'set disassembly-flavor intel' 'starti' 'info registers rip' 'x/4i $rip' 'stepi 4' 'info registers rax rdi rsi rdx' 'x/s $rsi' 'p $eflags' 'x/2gx $rsp' 'continue' > dbg.gdb
$ gdb -q -batch -ex 'set debuginfod enabled off' -x dbg.gdb ./hello_dbg

Program stopped.
_start () at hello_raw.S:14
14	    mov     eax, 1              # 1 = write
rip            0x401000            0x401000 <_start>
=> 0x401000 <_start>:	mov    eax,0x1
   0x401005 <_start+5>:	mov    edi,0x1
   0x40100a <_start+10>:	lea    rsi,[rip+0xfef]        # 0x402000
   0x401011 <_start+17>:	mov    edx,0xf
18	    syscall                     # rax = bytes written (or -errno)
rax            0x1                 1
rdi            0x1                 1
rsi            0x402000            4202496
rdx            0xf                 15
0x402000:	"Hello, x86-64!\n"
$1 = [ IF ]
0x7fff<any>:	0x0000000000000001	0x00007fff<any>
Hello, x86-64!
[Inferior 1 (process <any>) exited normally]
```

What happened: `starti` stopped at `_start` before the first instruction; `x/4i $rip` disassembled the next four instructions; `stepi 4` executed them, so the arguments of `write` are loaded and GDB shows the next source line (the `syscall`); `x/s $rsi` printed the string at the address in `rsi`; `p $eflags` printed `[ IF ]`, because `mov` and `lea` do not change the flags and a new process starts with all status flags clear; `x/2gx $rsp` showed the top of the initial stack, which holds `argc` (1) and the pointer `argv[0]`; `continue` ran the program to the end. The `set debuginfod enabled off` option stops GDB from asking whether to download debugging information for system libraries.

Debugging a crash is the same: run it under GDB, and when the signal arrives, look at the instruction and the registers it uses.

```console
$ gcc -g -nostdlib -static align_fault.S -o align_fault_dbg
$ gdb -q -batch -ex 'set debuginfod enabled off' -ex 'set disassembly-flavor intel' -ex run -ex 'x/i $pc' -ex 'p/x $rip' ./align_fault_dbg

Program received signal SIGSEGV, Segmentation fault.
_start () at align_fault.S:12
12	    movaps  xmm0, [rip + buf + 4]   # "aligned" move: address must be a multiple of 16
=> 0x401007 <_start+7>:	movaps xmm0,XMMWORD PTR [rip+0x2026]        # 0x403034
$1 = 0x401007
```

GDB stopped at the `movaps` with `SIGSEGV`; the address `buf + 4` is not a multiple of 16. That is the entire diagnosis.

---

## 22. Build recipes and a Makefile

### 22.1 The commands you will use

| Goal | Command |
|---|---|
| GAS, no libc, static | `gcc -nostdlib -static prog.S -o prog` |
| GAS, no libc, by hand | `as prog.s -o prog.o && ld prog.o -o prog` (`.s` only; for `.S` run `gcc -c` instead of `as`) |
| GAS with libc (`main`) | `gcc prog.S -o prog` (add `-pie` or `-no-pie` to be explicit) |
| assembly + C | `gcc main.c func.S -o prog` |
| NASM, no libc | `nasm -f elf64 prog.asm -o prog.o && ld prog.o -o prog` |
| NASM with libc | `nasm -f elf64 prog.asm -o prog.o && gcc prog.o -o prog` |
| with Clang | replace `gcc` by `clang` |
| debug info | add `-g` (GCC/Clang), `-g -F dwarf` (NASM) |
| warnings as errors (linker) | `-Wl,--fatal-warnings` |
| GAS listing | `gcc -c -Wa,-adhln=prog.lst prog.S` |
| NASM listing | `nasm -f elf64 -l prog.lst prog.asm` |
| compiler output (Intel) | `gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables file.c` |
| disassemble | `objdump -d -M intel prog`, `objdump -dr -M intel file.o` |
| run with an older CPU model | `qemu-x86_64 -cpu Nehalem ./prog` |

### 22.2 A NASM listing

A listing shows the address and bytes next to each source line, and it is often the quickest way to answer "how is this encoded?":

```console
$ nasm -f elf64 -l hello_nasm.lst hello_nasm.asm -o hello_nasm.o && sed -n '/section .text/,$p' hello_nasm.lst
    11                                          section .text
    12                                  _start:
    13 00000000 B801000000                      mov     eax, 1              ; write
    14 00000005 BF01000000                      mov     edi, 1              ; stdout
    15 0000000A 488D35(00000000)                lea     rsi, [msg]          ; RIP-relative thanks to "default rel"
    16 00000011 BA11000000                      mov     edx, len
    17 00000016 0F05                            syscall
    18 00000018 B83C000000                      mov     eax, 60             ; exit(0)
    19 0000001D 31FF                            xor     edi, edi
    20 0000001F 0F05                            syscall
```

Bytes in parentheses, such as `(00000000)` in the `lea`, are a placeholder that the linker fills in (a relocation). The `edx` immediate `11000000` is `len` = 0x11 = 17, already known to the assembler.

### 22.3 A Makefile for experiments

This Makefile builds any `NAME.S` or `NAME.asm` in the directory: files whose names start with `raw_` are linked without libc, the others with libc.

```make
# file: Makefile
# make NAME  -> builds NAME from NAME.S or NAME.asm
CC      := gcc
ASFLAGS := -g
LDLIBC  := -pie
NASM    := nasm -f elf64 -g -F dwarf

# no-libc programs: raw_*.S / raw_*.asm
raw_%: raw_%.S
	$(CC) $(ASFLAGS) -nostdlib -static $< -o $@
raw_%: raw_%.asm
	$(NASM) $< -o $@.o && ld $@.o -o $@ && rm $@.o

# programs with libc (main in assembly)
%: %.S
	$(CC) $(ASFLAGS) $(LDLIBC) $< -o $@
%: %.asm
	$(NASM) $< -o $@.o && $(CC) $(LDLIBC) $@.o -o $@ && rm $@.o

.PHONY: clean
clean:
	rm -f $(basename $(wildcard *.S *.asm)) *.o
```

```console
$ mkdir -p mk && cp Makefile mk/ && cp hello_raw.S mk/raw_hello.S && cp hello_libc.S mk/ && cp hello_nasm.asm mk/raw_nasm.asm && cp hello_libc_nasm.asm mk/libc_nasm.asm
$ cd mk
$ make -s raw_hello hello_libc raw_nasm libc_nasm && ./raw_hello && ./hello_libc && ./raw_nasm && ./libc_nasm
Hello, x86-64!
Hello from main, the year is 2026
Hello from NASM!
NASM calls printf: 40 + 2 = 42
$ make -s clean && ls
Makefile
hello_libc.S
libc_nasm.asm
raw_hello.S
raw_nasm.asm
```

---

## 23. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Writing AT&T code without noticing that GAS defaults to AT&T (or the reverse) | `Error: operand type mismatch`, `junk ... after expression`, or code that silently does the opposite | Put `.intel_syntax noprefix` at the top of every Intel-syntax `.S` file |
| Reading AT&T operand order as Intel | `sub %rbx, %rax` misread as `rbx -= rax` | AT&T is `op src, dst`; or use `objdump -M intel`, `gcc -masm=intel` |
| `mov edx, len` with `.equ len, . - msg` | Works with GAS, segfault with Clang (it loads from address `len`) | Write `mov edx, offset len` ([§8.4](#84-the-intel-syntax-ambiguity-symbol-or-memory)) |
| Using a symbol before its `.equ` | A load from a small absolute address, `SIGSEGV` | Define constants before use |
| `offset end - start` | Clang: `cannot use more than one symbol in memory operand` | `.equ len, end - start` then `offset len` |
| Absolute addresses in a PIE (`mov eax, [var]`, `mov edi, offset var`, NASM without `default rel`) | `relocation R_X86_64_32S against ... can not be used when making a PIE object` | `[rip + var]`, `lea reg, [rip + var]`; NASM: `default rel` |
| Code that works with one GCC and not another | Builds on openSUSE (non-PIE default), fails on Ubuntu (PIE default) | Write PIE-safe code and test with `-pie` |
| Forgetting `.note.GNU-stack` | `ld: warning: ... missing .note.GNU-stack section implies executable stack` | End every GAS file with `.section .note.GNU-stack,"",@progbits`; NASM: `section .note.GNU-stack noalloc noexec nowrite progbits` |
| Assuming a 32-bit write keeps the upper half | Upper 32 bits suddenly zero | 32-bit writes zero-extend; 8/16-bit writes merge ([§10](#10-partial-registers-zero-extension-and-merging)) |
| Assuming an 8/16-bit write clears the rest | Garbage in the upper bits | Load bytes with `movzx eax, byte ptr [...]` |
| Using the upper half of an `int` argument or return value | Wrong 64-bit index or pointer | Extend first: `movsxd rax, edi` or `mov eax, edi` |
| `ah`/`bh`/`ch`/`dh` with `sil`, `r8b`, `r9`… | `can't encode register 'ah' in an instruction requiring REX` | Use other registers |
| Immediate too large | `operand type mismatch` for `add rax, 0x80000000` or a memory store | Load the constant into a register (`mov rax, imm64`), then use it |
| No size on a memory operand with an immediate | `ambiguous operand size` | `byte ptr`, `dword ptr`, … (NASM: `byte`, `dword`) |
| Memory-to-memory `mov` | `operand type mismatch` | Go through a register |
| `rsp` as an index, scale 3 | `is not a valid base/index expression` | Swap base and index, or compute with `lea` first |
| Stack not 16-byte aligned at a `call` | Crash inside `printf` or another libc function (`movaps` on the stack) | One `push` or `sub rsp, 8` in a function that calls others ([§6.4](#64-hello-world-with-the-c-library)) |
| `al` not set before calling `printf` | Garbage or crash in varargs functions | `xor eax, eax` when no vector registers carry arguments |
| `movaps` on unaligned data | `SIGSEGV` with no obvious bad pointer | Align with `.balign 16`, or use `movups` |
| `.align` meaning differs per architecture | Wrong padding when porting | Use `.balign` (bytes) or `.p2align` (power of 2) |
| `//` comments in a `.s` file | `junk ... after expression` | `//` works only in `.S` (preprocessed); use `#` |
| NASM strings with `\n` in double quotes | A literal backslash and `n` in the output | Use backquotes: `` `Hello\n` `` or `db "Hello", 10` |
| NASM `align` in data | NOP bytes (`0x90`) instead of zeros | `align 8, db 0` or `alignb` |
| Running code that uses an unsupported extension | `Illegal instruction`, exit status 132 | Check with `cpuid`, target an `x86-64-vN` level, test under `qemu-x86_64 -cpu ...` |
| GDB asks about debuginfod in scripts | A prompt or a delay | `-ex 'set debuginfod enabled off'` |

---

## 24. Cheat sheet

```asm
# ---------- file skeleton (GAS, Intel syntax, .S) ----------
    .intel_syntax noprefix
    .section .rodata
msg:    .asciz  "text\n"
    .equ    len, . - msg - 1            # use as: mov edx, offset len
    .data
var:    .quad   0
    .bss
buf:    .skip   4096
    .text
    .global main                        # or _start without libc
    .type   main, @function
main:
    push    rbx                         # align the stack, save callee-saved reg
    lea     rdi, [rip + msg]            # address of data: always RIP-relative
    call    puts@PLT
    xor     eax, eax
    pop     rbx
    ret
    .size   main, . - main
    .section .note.GNU-stack,"",@progbits

# ---------- registers ----------
# 64: rax rbx rcx rdx rsi rdi rbp rsp r8..r15      32: eax ... r8d    16: ax ... r8w
# 8:  al bl cl dl sil dil bpl spl r8b..r15b        high 8: ah bh ch dh (no REX!)
# 32-bit write zero-extends to 64; 8/16-bit writes merge.
# args: rdi rsi rdx rcx r8 r9; return rax (rdx); callee-saved: rbx rbp r12-r15
# syscall: rax=nr, args rdi rsi rdx r10 r8 r9; clobbers rcx r11; returns -errno

# ---------- moves ----------
    mov     eax, 1                      # zero-extends (shortest way to set rax)
    movabs  rax, 0x123456789abcdef0     # only way to use a 64-bit immediate
    movzx   eax, byte ptr [rdi]         # zero-extend   (AT&T: movzbl)
    movsx   rax, word ptr [rdi]         # sign-extend   (movswq)
    movsxd  rax, dword ptr [rdi]        # sign-extend 32->64 (movslq)
    lea     rax, [rdi + rsi*4 + 8]      # arithmetic, no memory access, no flags
    xchg    rax, [rdi]                  # atomic (implicit lock)!
    bswap   eax                         # endianness swap
    push    rbx                         # rsp -= 8; [rsp] = rbx
    pop     rbx

# ---------- addressing ----------
#   [base + index*scale + disp]   scale 1/2/4/8, index != rsp, disp 8/32-bit signed
#   [rip + sym]   position-independent;   fs:[0x28]  thread-local / canary
```

```nasm
; ---------- NASM equivalents ----------
        default rel                     ; RIP-relative by default
        global  main
        extern  puts
        section .rodata
msg:    db      `text\n`, 0             ; backquotes for escapes
len     equ     $ - msg - 1
        section .bss
buf:    resb    4096
        section .text
main:   push    rbx
        lea     rdi, [msg]
        call    puts wrt ..plt
        xor     eax, eax
        pop     rbx
        ret
        section .note.GNU-stack noalloc noexec nowrite progbits
```

```sh
# ---------- build ----------
gcc -nostdlib -static prog.S -o prog            # no libc, entry _start
gcc prog.S -o prog                              # libc, entry main
gcc main.c func.S -o prog                       # mixed with C
nasm -f elf64 prog.asm -o prog.o && ld prog.o -o prog     # NASM, no libc
nasm -f elf64 prog.asm -o prog.o && gcc prog.o -o prog    # NASM + libc
objdump -d -M intel prog          # disassemble (Intel syntax)
objdump -dr -M intel prog.o       # with relocations
readelf -h / -S / -l / -s prog    # header, sections, segments, symbols
nm prog                           # symbols (T text, D data, B bss, U undefined, W weak)
gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables f.c   # compiler output
gdb -q -ex 'set disassembly-flavor intel' -ex starti ./prog  # debug from the 1st instruction
```

| AT&T | Intel (GAS) | NASM |
|---|---|---|
| `movq $1, %rax` | `mov rax, 1` | `mov rax, 1` |
| `movl 8(%rdi,%rcx,4), %eax` | `mov eax, [rdi + rcx*4 + 8]` | `mov eax, [rdi + rcx*4 + 8]` |
| `leaq msg(%rip), %rsi` | `lea rsi, [rip + msg]` | `lea rsi, [rel msg]` |
| `movb $0, (%rdi)` | `mov byte ptr [rdi], 0` | `mov byte [rdi], 0` |
| `movzbl (%rsi), %eax` | `movzx eax, byte ptr [rsi]` | `movzx eax, byte [rsi]` |
| `movslq %edi, %rax` | `movsxd rax, edi` | `movsxd rax, edi` |
| `movq $msg, %rdi` | `mov rdi, offset msg` | `mov rdi, msg` |
| `call *%rax` | `call rax` | `call rax` |
| `movq %fs:0x28, %rax` | `mov rax, fs:[0x28]` | `mov rax, [fs:0x28]` |

---

## 25. Official references

- Intel® 64 and IA-32 Architectures Software Developer's Manuals (SDM), all volumes: https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
- AMD64 Architecture Programmer's Manual (APM), volumes 1–5: https://www.amd.com/en/search/documentation/hub.html (search "AMD64 Architecture Programmer's Manual")
- System V Application Binary Interface, AMD64 Architecture Processor Supplement (psABI), including the x86-64 microarchitecture levels: https://gitlab.com/x86-psABIs/x86-64-ABI
- GNU assembler manual: https://sourceware.org/binutils/docs/as/ ; x86-specific part: https://sourceware.org/binutils/docs/as/i386_002dDependent.html
- GNU linker manual: https://sourceware.org/binutils/docs/ld/
- Other binutils (`objdump`, `readelf`, `nm`, `objcopy`): https://sourceware.org/binutils/docs/binutils/
- NASM manual: https://www.nasm.us/docs.php
- GCC x86 options (`-march`, `-mtune`, levels): https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html
- Clang integrated assembler and command-line reference: https://clang.llvm.org/docs/ClangCommandLineReference.html
- GDB manual: https://sourceware.org/gdb/current/onlinedocs/gdb/
- ELF specification (gABI): https://refspecs.linuxfoundation.org/elf/gabi4+/contents.html
- Linux system call tables and `syscall(2)` (register conventions per architecture): https://man7.org/linux/man-pages/man2/syscall.2.html
- glibc hardware capabilities (`glibc-hwcaps`): https://sourceware.org/glibc/manual/latest/html_node/Hardware-Capability-Tunables.html
- Felix Cloutier's HTML version of the Intel instruction reference (unofficial but convenient): https://www.felixcloutier.com/x86/
- Compiler Explorer: https://godbolt.org
- The companion [ARM64 assembly guide](../arm64-assembly-guide.md) and the rest of this series: [02 The instruction set](02-instruction-set.md), [03 Functions, the ABI and the OS](03-functions-abi-and-os.md), [04 Floating point and SIMD](04-floating-point-and-simd.md), [05 Advanced topics](05-advanced-topics.md), [06 System programming and bare metal](06-system-programming-and-bare-metal.md), [07 Projects, exercises and reference](07-projects-exercises-reference.md)
