# x86-64 Assembly Programming

A reference series for x86-64 (AMD64, Intel 64) assembly language on Linux: the machine and its tools, the instruction set, functions and the operating system interface, floating point and SIMD, advanced topics, system programming down to bare metal, and complete projects.
It is the companion of the [ARM64 assembly guide](../arm64-assembly-guide.md): same format, same style of verified demos, and many examples deliberately solve the same problems, so you can compare the two architectures side by side.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 01 | [Foundations and toolchain](01-foundations-and-toolchain.md) | start: what x86-64 is, operating modes, the toolchain (GCC/`as`, Clang, NASM, `ld`, `objdump`), AT&T vs Intel syntax, first programs with and without libc, registers and partial-register rules, `mov`/`lea`/addressing modes, sections, directives and macros |
| 02 | [The instruction set](02-instruction-set.md) | write real code: integer arithmetic and division, logic, shifts and rotates, bit manipulation (BMI1/BMI2, `popcnt`, `lzcnt`/`tzcnt`), flags, `cmp`/`test`, `setcc`/`cmovcc`, branches, loops and jump tables, string instructions, the stack, `cpuid`, `rdtsc`, `rdrand` |
| 03 | [Functions, the ABI and the operating system](03-functions-abi-and-os.md) | write functions and whole programs: stack frames, the System V AMD64 ABI in depth, the Windows x64 ABI, mixing with C, Linux system calls, process startup, signals, linking, PIC/GOT/PLT, shared libraries and TLS |
| 04 | [Floating point and SIMD](04-floating-point-and-simd.md) | compute with floats and vectors: x87 (legacy), SSE/SSE2 scalar and packed, SSE4, AVX/AVX2/FMA, AVX-512, intrinsics, runtime dispatch with `cpuid`, reading auto-vectorized code |
| 05 | [Advanced topics](05-advanced-topics.md) | go deeper: atomics and the x86 memory model, inline assembly, reading compiler output, debugging, security features (canaries, NX, ASLR, CET), instruction encoding, performance (latency, throughput, ports, caches), macOS and Windows differences |
| 06 | [System programming and bare metal](06-system-programming-and-bare-metal.md) | run without an operating system: real, protected and long mode, booting (BIOS and UEFI), GDT, IDT, paging, interrupts and exceptions, port I/O, timers, `syscall`/`sysret`, a tiny kernel in QEMU |
| 07 | [Projects, exercises and reference](07-projects-exercises-reference.md) | practice and look things up: complete programs, exercises with solutions, and quick-reference tables |

Suggested paths:

- **New to assembly**: 01 → 02 → 03 → 07 (projects), then the rest.
- **Know ARM64 (or another ISA)**: 01 §syntax and registers → 03 → 05; each guide notes the ARM64 equivalents.
- **Performance work**: 02 → 04 → 05.
- **Operating systems**: 03 → 06.

## Conventions used in every guide

- **Platform**: Linux on x86-64, System V ABI. Windows x64 and macOS differences are covered in 03 and 05.
- **Syntax**: the main examples use **GNU assembler (GAS) with Intel syntax** (`.intel_syntax noprefix`), so the same files build with GCC and Clang. Guide 01 explains AT&T syntax (the GAS default, used by compilers and `objdump`) and **NASM**, and examples in both appear throughout, so you can read all three.
- **Every example was run.** Every source block with a `// file:`, `# file:` or `; file:` header was assembled, linked and run on an x86-64 Linux machine (GCC 16, Clang 23, NASM, GNU binutils, QEMU 11), and the `console` blocks show the real commands and output. Examples that need hardware this machine lacks (for example AVX-512 or CET shadow stacks on a CPU without them) say how they were run, or are labeled as not run.
- **Structure**: each guide has a table of contents, numbered sections, *Common pitfalls* (pitfall / symptom / fix), a *Cheat sheet* and *Official references*.

## Quick start

```sh
# Debian/Ubuntu:  sudo apt install build-essential clang nasm gdb
# Fedora:         sudo dnf install gcc clang nasm gdb
# openSUSE:       sudo zypper install gcc clang nasm gdb
cat > hello.S <<'EOF'
    .intel_syntax noprefix
    .global _start
    .text
_start:
    mov     eax, 1          # write
    mov     edi, 1          # fd = stdout
    lea     rsi, [rip + msg]
    mov     edx, 14
    syscall
    mov     eax, 60         # exit
    xor     edi, edi
    syscall
msg: .ascii "Hello, x86-64\n"
EOF
gcc -nostdlib -static hello.S -o hello && ./hello
```
