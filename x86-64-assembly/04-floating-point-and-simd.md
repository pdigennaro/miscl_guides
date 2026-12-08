# Floating Point and SIMD

This guide is about computing with real numbers and with vectors on x86-64. It starts with the legacy **x87** floating-point unit (still used for `long double`), moves to **SSE/SSE2** scalar arithmetic (how every `float` and `double` is computed today), the **MXCSR** control register, rounding and NaN rules, then to **SIMD** (Single Instruction, Multiple Data): packed SSE integer and float operations, shuffles, SSSE3 and SSE4, **AVX/AVX2/FMA** with 256-bit registers, and **AVX-512** with masks. It shows the same algorithms written in assembly and with C **intrinsics**, how to choose the best version at run time with `cpuid`, GCC function multiversioning and `ifunc`, how to read the compiler's auto-vectorized output, and what denormals, FTZ and DAZ do to speed and results. The worked examples (vector add, dot product, `strlen`, `memchr`, byte histogram, RGB to gray, 4×4 matrix multiply) solve the same problems as the NEON chapter of the [ARM64 guide](../arm64-assembly-guide.md), with the same inputs, so you can compare the two instruction sets line by line.

How float and vector values are *passed* between functions (`xmm0`–`xmm7`, struct classification, no callee-saved vector registers on Linux) is in [guide 03](03-functions-abi-and-os.md). The scalar integer instructions and `cpuid` basics are in [guide 02](02-instruction-set.md). Instruction latency, throughput, ports and frequency effects are measured in [guide 05](05-advanced-topics.md).

> **Every example was run** on an Intel Core i7-9750H (Coffee Lake: SSE4.2, AVX2, FMA3, F16C, BMI2; **no AVX-512**) with Linux 7.3, GCC 16.2, Clang 23.1, binutils 2.47, NASM 3.02 and QEMU 11.1. Each source file starts with a `// file:` comment (or `; file:` for NASM), and the `console` blocks show the real commands and their real output. A line `...` stands for lines left out; `<any>` marks values that change from run to run (timings). The **AVX-512** examples could not be run: this CPU lacks AVX-512, and QEMU 11.1's user-mode emulator does not implement it either (shown in [section 15.1](#151-can-we-run-it-here)). Those examples were assembled and disassembled, or compiled, to check them, and are labeled *not run*.

## Table of Contents

1. [The floating-point and vector registers](#1-the-floating-point-and-vector-registers)
2. [The x87 FPU](#2-the-x87-fpu)
3. [SSE/SSE2 scalar arithmetic](#3-ssesse2-scalar-arithmetic)
4. [Conversions: rounding versus truncation](#4-conversions-rounding-versus-truncation)
5. [Comparisons, NaN and the parity flag](#5-comparisons-nan-and-the-parity-flag)
6. [MXCSR: rounding modes and exception flags](#6-mxcsr-rounding-modes-and-exception-flags)
7. [Packed SSE: loads, stores and arithmetic](#7-packed-sse-loads-stores-and-arithmetic)
8. [Shuffles, unpacks and blends](#8-shuffles-unpacks-and-blends)
9. [Packed integers: compares, masks, saturation and horizontal sums](#9-packed-integers-compares-masks-saturation-and-horizontal-sums)
10. [SSE3, SSSE3 and `pshufb`](#10-sse3-ssse3-and-pshufb)
11. [SSE4.1 and SSE4.2](#11-sse41-and-sse42)
12. [Worked examples with SSE](#12-worked-examples-with-sse)
13. [AVX and AVX2](#13-avx-and-avx2)
14. [Worked examples with AVX2 and FMA](#14-worked-examples-with-avx2-and-fma)
15. [AVX-512 and AVX10](#15-avx-512-and-avx10)
16. [Intrinsics in C](#16-intrinsics-in-c)
17. [Runtime dispatch: `cpuid`, multiversioning and `ifunc`](#17-runtime-dispatch-cpuid-multiversioning-and-ifunc)
18. [Reading auto-vectorized compiler output](#18-reading-auto-vectorized-compiler-output)
19. [Denormals, FTZ and DAZ](#19-denormals-ftz-and-daz)
20. [Comparison with ARM64 NEON](#20-comparison-with-arm64-neon)
21. [Common pitfalls](#21-common-pitfalls)
22. [Cheat sheet](#22-cheat-sheet)
23. [Official references](#23-official-references)

---

## 1. The floating-point and vector registers

| Registers | Width | Introduced | Used for |
|---|---|---|---|
| `st0`–`st7` | 80 bits, a stack | 8087 (1980) | x87 floating point: `long double` on Linux |
| `mm0`–`mm7` | 64 bits (aliases of the x87 registers) | MMX (1997) | obsolete integer SIMD; do not use |
| `xmm0`–`xmm15` | 128 bits | SSE (1999), 16 registers with x86-64 | scalar `float`/`double`, 128-bit vectors |
| `ymm0`–`ymm15` | 256 bits (`xmm` is the low half) | AVX (2011) | 256-bit vectors |
| `zmm0`–`zmm31` | 512 bits (`ymm` is the low half) | AVX-512 (2016) | 512-bit vectors, 32 registers |
| `k0`–`k7` | 64 bits | AVX-512 | per-lane masks |
| `MXCSR` | 32 bits | SSE | rounding mode, exception flags and masks, FTZ/DAZ |
| x87 control/status/tag words | 16 bits each | 8087 | x87 precision, rounding, exceptions, stack state |

`xmm`, `ymm` and `zmm` are the *same* registers seen at different widths: writing `xmm3` with a **VEX**- or **EVEX**-encoded instruction (`vaddps xmm3, …`) zeroes bits 128 and up; writing it with a **legacy SSE** instruction (`addps xmm3, …`) leaves them unchanged. That difference is the root of the `vzeroupper` rule ([section 13.4](#134-vzeroupper-and-transition-penalties)).

A 128-bit register can be seen as 16 bytes, 8 words, 4 dwords or floats, or 2 qwords or doubles. Element 0 is in the **low** bits. When this guide writes a register's contents as `[a, b, c, d]`, `a` is element 0.

### 1.1 Feature levels

The original x86-64 guarantees SSE and SSE2, nothing more. Everything else must be checked with `cpuid` ([section 17](#17-runtime-dispatch-cpuid-multiversioning-and-ifunc)) or required by building for a **micro-architecture level**, which compilers (`-march=x86-64-v3`) and distributions (RHEL 10 requires v3; openSUSE, Ubuntu and Fedora ship optional v3 builds) use as baselines:

| Level | Adds (beyond the previous level) | Typical first CPUs |
|---|---|---|
| `x86-64` (v1) | SSE, SSE2, CMOV, CX8, FPU, FXSR, MMX, SCE | AMD K8 (2003), Intel Prescott |
| `x86-64-v2` | CMPXCHG16B, LAHF-SAHF, POPCNT, SSE3, SSSE3, SSE4.1, SSE4.2 | Intel Nehalem (2008), AMD Bulldozer |
| `x86-64-v3` | AVX, AVX2, BMI1, BMI2, F16C, FMA, LZCNT, MOVBE, OSXSAVE | Intel Haswell (2013), AMD Excavator / Zen |
| `x86-64-v4` | AVX512F, AVX512BW, AVX512CD, AVX512DQ, AVX512VL | Intel Skylake-SP (2017), AMD Zen 4 |

The dynamic linker tells you which levels the current CPU supports (it uses them to pick optimized libraries from `glibc-hwcaps` directories):

```console
$ /lib64/ld-linux-x86-64.so.2 --help | grep -A4 'Subdirectories of glibc-hwcaps'
Subdirectories of glibc-hwcaps directories, in priority order:
  x86-64-v4
  x86-64-v3 (supported, searched)
  x86-64-v2 (supported, searched)
$ grep -o -w -E 'sse|sse2|pni|ssse3|sse4_1|sse4_2|avx|avx2|fma|f16c|avx512f' /proc/cpuinfo | sort -u | tr '\n' ' '; echo
avx avx2 f16c fma pni sse sse2 sse4_1 sse4_2 ssse3
```

(`pni`, "Prescott New Instructions", is Linux's name for SSE3.) No `avx512f`: this is an x86-64-v3 machine.

---

## 2. The x87 FPU

### 2.1 A stack of eight 80-bit registers

The x87 unit predates SSE by twenty years. Its eight registers form a **stack**: `st0` (or `st`) is the top, `st1` the one below it, and so on. Loading a value **pushes** it, and most arithmetic works on `st0` and another stack slot. Every register is 80 bits wide in **extended precision**: 1 sign bit, 15 exponent bits and a 64-bit significand with an *explicit* integer bit. That gives about 19 significant decimal digits (double has about 16) and an exponent range up to about 10^4932.

Today x87 code appears in three places:

- `long double` on Linux x86-64 is the 80-bit format (stored in 16 bytes, 6 of them padding), and all its arithmetic is x87. A `long double` function result is returned in `st0`.
- Some math functions in libm use x87 instructions (`fsin`, `fyl2x`, `f2xm1`) internally or for `long double` variants.
- 32-bit code (i386 ABI) returns `float`/`double` in `st0`.

For new 64-bit code use SSE. x87 instructions are slower to schedule (the stack makes register renaming harder), cannot be vectorized, and some transcendental instructions (`fsin`, `fcos`) are inaccurate for large arguments.

| Instruction | Effect |
|---|---|
| `fld qword ptr [m]` / `fld dword ptr [m]` / `fld tbyte ptr [m]` | push a double / float / 80-bit value |
| `fild dword/qword ptr [m]` | push an integer, converted |
| `fld1`, `fldz`, `fldpi`, `fldl2e`, `fldln2` | push 1, 0, π, log2(e), ln(2) |
| `fld st(i)` | push a copy of `st(i)` |
| `fstp qword/tbyte ptr [m]` | store `st0` and pop (`fst` stores without popping) |
| `fistp qword ptr [m]` | store as integer (rounded by the control word) and pop; `fisttp` (SSE3) truncates |
| `fadd st, st(i)` / `faddp st(i), st` | `st0 += st(i)` / `st(i) += st0` then pop; also `fsub`, `fsubr`, `fmul`, `fdiv`, `fdivr` |
| `fadd qword ptr [m]` | `st0 += [m]` |
| `fsqrt`, `fabs`, `fchs`, `frndint`, `fsin`, `fcos`, `fsincos`, `fptan`, `fpatan`, `fyl2x`, `f2xm1`, `fscale`, `fprem` | functions of `st0` (and `st1`) |
| `fxch st(i)` | swap `st0` and `st(i)` |
| `fcomip st, st(i)` / `fucomip` | compare and set `ZF`/`PF`/`CF` directly (P6 and later), then pop |
| `fnstcw [m]` / `fldcw [m]` | store/load the control word (precision, rounding) |
| `fninit`, `ffree`, `fstp st(0)` | reset the FPU / free a slot / just pop |

The System V ABI requires the x87 stack to be **empty** at every call and return, except for `st0` holding a `long double` result. Leaving values behind makes later pushes overflow the stack: the result becomes a NaN ("stack fault").

### 2.2 Demo: `long double` from assembly

`long double` arguments are class X87 → **MEMORY**: they are passed on the stack, 16 bytes each, 16-byte aligned, never in registers. This assembly file computes a hypotenuse, a polynomial with Horner's rule, and `sin`, and shows the precision difference between `float`, `double` and the 80-bit format by computing 1/3 in each.

```asm
// file: x87.S
    .intel_syntax noprefix
    .text

# long double ld_hypot(long double a, long double b)
# a at [rsp+8], b at [rsp+24] (16 bytes each); result in st0
    .globl ld_hypot
ld_hypot:
    fld     tbyte ptr [rsp + 8]     # st0 = a
    fmul    st, st                  # a*a
    fld     tbyte ptr [rsp + 24]    # st0 = b, st1 = a*a
    fmul    st, st                  # b*b
    faddp   st(1), st               # st1 += st0, pop: st0 = a*a + b*b
    fsqrt
    ret                             # exactly one value left on the stack

# long double ld_poly(long double x) = 2x^3 - 3x^2 + 4x - 5   (Horner)
    .globl ld_poly
ld_poly:
    fld     tbyte ptr [rsp + 8]     # st0 = x
    fld     tbyte ptr [rip + c2]    # st0 = 2, st1 = x
    fmul    st, st(1)               # 2x
    fsub    qword ptr [rip + c3]    # 2x - 3
    fmul    st, st(1)               # (2x - 3)x
    fadd    qword ptr [rip + c4]    # ... + 4
    fmulp   st(1), st               # times x, pop the x copy
    fsub    qword ptr [rip + c5]    # - 5
    ret

# long double ld_sin(long double x)
    .globl ld_sin
ld_sin:
    fld     tbyte ptr [rsp + 8]
    fsin                            # valid for |x| < 2^63
    ret

# void thirds(float *f, double *d, long double *ld): 1/3 in each precision
    .globl thirds
thirds:
    fld1
    fild    dword ptr [rip + three] # st0 = 3, st1 = 1
    fdivp   st(1), st               # st0 = 1/3 in 64-bit precision
    fst     dword ptr [rdi]         # round to float, keep st0
    fst     qword ptr [rsi]         # round to double
    fstp    tbyte ptr [rdx]         # full 80 bits, pop: stack empty again
    ret

    .section .rodata
    .p2align 4
c2: .tfloat 2.0                     # GAS: 80-bit constant (10 bytes)
    .p2align 3
c3: .double 3.0
c4: .double 4.0
c5: .double 5.0
three: .long 3
    .section .note.GNU-stack,"",@progbits
```

```c
// file: x87_main.c
#include <stdio.h>
#include <float.h>
long double ld_hypot(long double, long double);
long double ld_poly(long double);
long double ld_sin(long double);
void thirds(float *, double *, long double *);

int main(void) {
    printf("hypot(3, 4) = %Lg\n", ld_hypot(3.0L, 4.0L));
    printf("poly(1.5)   = %Lg\n", ld_poly(1.5L));
    printf("sin(1)      = %.19Lf\n", ld_sin(1.0L));
    float f; double d; long double ld;
    thirds(&f, &d, &ld);
    printf("float  1/3  = %.20f\n", f);
    printf("double 1/3  = %.20f\n", d);
    printf("long d 1/3  = %.20Lf\n", ld);
    printf("digits: FLT_DIG %d, DBL_DIG %d, LDBL_DIG %d; LDBL_MANT_DIG %d, sizeof(long double) %zu\n",
           FLT_DIG, DBL_DIG, LDBL_DIG, LDBL_MANT_DIG, sizeof(long double));
}
```

```console
$ gcc -O2 x87_main.c x87.S -o x87 && ./x87
hypot(3, 4) = 5
poly(1.5)   = 1
sin(1)      = 0.8414709848078965067
float  1/3  = 0.33333334326744079590
double 1/3  = 0.33333333333333331483
long d 1/3  = 0.33333333333333333334
digits: FLT_DIG 6, DBL_DIG 15, LDBL_DIG 18; LDBL_MANT_DIG 64, sizeof(long double) 16
```

`sizeof(long double)` is 16 but `LDBL_MANT_DIG` is 64: 10 bytes of data plus 6 bytes of padding for alignment. The 1/3 lines show where each format stops being exact: `float` after about 7 digits, `double` after about 16, the 80-bit format after about 19.

### 2.3 The x87 control word

The x87 **control word** sets the precision of the significand (24, 53 or 64 bits) and the rounding mode for all x87 operations. Linux starts processes with 64-bit precision (`0x037f`); Windows sets 53 bits, so `long double` there behaves like `double` even in x87 code. The demo reads the control word, then computes 1/3 at three precisions:

```asm
// file: x87cw.S
    .intel_syntax noprefix
    .text
# unsigned short get_cw(void)
    .globl get_cw
get_cw:
    sub     rsp, 8
    fnstcw  [rsp]
    movzx   eax, word ptr [rsp]
    add     rsp, 8
    ret

# long double third_with_cw(unsigned short cw): 1/3 computed under cw
    .globl third_with_cw
third_with_cw:
    sub     rsp, 8
    fnstcw  [rsp]                   # save the old control word
    mov     [rsp + 2], di
    fldcw   [rsp + 2]               # install the new one
    fld1
    fld     st(0)
    fadd    st, st(1)
    fadd    st, st(1)               # st0 = 3, st1 = 1
    fdivp   st(1), st               # 1/3 at the selected precision
    fldcw   [rsp]                   # restore: the ABI wants it preserved
    add     rsp, 8
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: x87cw_main.c
#include <stdio.h>
unsigned short get_cw(void);
long double third_with_cw(unsigned short);
int main(void) {
    unsigned short cw = get_cw();
    printf("control word at startup: %#06x\n", cw);
    /* bits 8-9: precision control. 00 = 24-bit, 10 = 53-bit, 11 = 64-bit */
    printf("PC=24 bits: %.20Lf\n", third_with_cw((cw & ~0x300) | 0x000));
    printf("PC=53 bits: %.20Lf\n", third_with_cw((cw & ~0x300) | 0x200));
    printf("PC=64 bits: %.20Lf\n", third_with_cw((cw & ~0x300) | 0x300));
}
```

```console
$ gcc -O2 x87cw_main.c x87cw.S -o x87cw && ./x87cw
control word at startup: 0x037f
PC=24 bits: 0.33333334326744079590
PC=53 bits: 0.33333333333333331483
PC=64 bits: 0.33333333333333333334
```

The same `fdivp` instruction produced a float-, double- or extended-precision result depending only on the control word. Note that the precision control does not change the *exponent* range, which stays 15 bits; that is one reason x87 code could never exactly reproduce SSE `double` results, and why the switch to SSE made floating-point results on x86 reproducible.

---

## 3. SSE/SSE2 scalar arithmetic

On x86-64 every `float` and `double` operation is done with **scalar SSE** instructions on the low element of an `xmm` register. The suffix tells the type: **`ss`** = scalar single (`float`), **`sd`** = scalar double. The packed versions use `ps` and `pd` ([section 7](#7-packed-sse-loads-stores-and-arithmetic)).

| Instruction | Effect | Notes |
|---|---|---|
| `movss xmm, [m]` / `movsd xmm, [m]` | load; **zeroes** the rest of the register | |
| `movss [m], xmm` / `movsd [m], xmm` | store the low element | |
| `movss xmm1, xmm2` / `movsd xmm1, xmm2` | copy the low element; **keeps** the rest of `xmm1` | partial write: prefer `movaps xmm1, xmm2` |
| `movd`/`movq xmm, r32/r64` and back | move bits between integer and vector registers | no conversion |
| `addss`/`addsd`, `subss`/`subsd`, `mulss`/`mulsd`, `divss`/`divsd` | arithmetic on element 0 | memory operand allowed (unaligned is fine for scalars) |
| `sqrtss`/`sqrtsd` | square root | correctly rounded |
| `minss`/`minsd`, `maxss`/`maxsd` | minimum, maximum | if either is NaN, returns the **second** operand |
| `rcpss`, `rsqrtss` | approximate 1/x and 1/√x (12 bits) | for speed, refine with Newton–Raphson |
| `roundss`/`roundsd xmm, xmm, imm` (SSE4.1) | round to an integer value | imm: 0 nearest, 1 floor, 2 ceil, 3 truncate, 4 = use MXCSR; +8 = suppress inexact |
| `andps`/`andnps`/`orps`/`xorps` | bitwise logic | `xorps x, x` = 0.0; `andps` with a mask = `fabs`; `xorps` with the sign bit = negate |
| `pxor xmm, xmm` / `xorps xmm, xmm` | zero the register | dependency-breaking idiom |

Floating-point constants have no immediate form: load them from memory (RIP-relative), or build them from integer bits (`mov eax, 0x3f800000` / `movd xmm0, eax` gives 1.0f).

### 3.1 Demo: a scalar library

```asm
// file: scalar.S
    .intel_syntax noprefix
    .text

# double fabs_sd(double x): clear the sign bit
    .globl fabs_sd
fabs_sd:
    andpd   xmm0, [rip + absmask]   # 16-byte memory operand: must be aligned
    ret

# double neg_sd(double x): flip the sign bit
    .globl neg_sd
neg_sd:
    xorpd   xmm0, [rip + signmask]
    ret

# double quad_root(double a, double b, double c): larger root of ax^2+bx+c
    .globl quad_root
quad_root:
    movapd  xmm3, xmm1
    mulsd   xmm3, xmm1              # b^2
    movsd   xmm4, [rip + four]
    mulsd   xmm4, xmm0
    mulsd   xmm4, xmm2              # 4ac
    subsd   xmm3, xmm4              # discriminant
    sqrtsd  xmm3, xmm3
    xorpd   xmm1, [rip + signmask]  # -b
    addsd   xmm1, xmm3              # -b + sqrt(d)
    addsd   xmm0, xmm0              # 2a
    divsd   xmm1, xmm0
    movapd  xmm0, xmm1
    ret

# float lerp(float a, float b, float t) = a + t*(b - a)
    .globl lerp
lerp:
    subss   xmm1, xmm0
    mulss   xmm1, xmm2
    addss   xmm0, xmm1
    ret

# double one_from_bits(void): build 1.0 from its IEEE-754 bits, no memory
    .globl one_from_bits
one_from_bits:
    movabs  rax, 0x3ff0000000000000
    movq    xmm0, rax
    ret

# float fast_rsqrt(float x): rsqrtss + one Newton-Raphson step
    .globl fast_rsqrt
fast_rsqrt:
    rsqrtss xmm1, xmm0              # y ~ 1/sqrt(x), 12 bits
    movss   xmm2, xmm1
    mulss   xmm2, xmm1              # y^2
    mulss   xmm2, xmm0              # x*y^2
    movss   xmm3, [rip + three_f]
    subss   xmm3, xmm2              # 3 - x*y^2
    mulss   xmm1, xmm3
    mulss   xmm1, [rip + half_f]    # y = y*(3 - x*y^2)/2
    movaps  xmm0, xmm1
    ret

    .section .rodata
    .p2align 4
absmask:  .quad 0x7fffffffffffffff, 0x7fffffffffffffff
signmask: .quad 0x8000000000000000, 0x8000000000000000
four:     .double 4.0
three_f:  .float 3.0
half_f:   .float 0.5
    .section .note.GNU-stack,"",@progbits
```

```c
// file: scalar_main.c
#include <stdio.h>
#include <math.h>
double fabs_sd(double), neg_sd(double), quad_root(double, double, double);
float lerp(float, float, float), fast_rsqrt(float);
double one_from_bits(void);
int main(void) {
    printf("fabs(-2.5) = %g, neg(2.5) = %g, neg(0.0) = %g\n", fabs_sd(-2.5), neg_sd(2.5), neg_sd(0.0));
    printf("root of x^2 - 3x + 2 = %g\n", quad_root(1, -3, 2));
    printf("lerp(10, 20, 0.25) = %g\n", lerp(10, 20, 0.25f));
    printf("one_from_bits() = %g\n", one_from_bits());
    printf("fast_rsqrt(2) = %.9f, exact %.9f\n", fast_rsqrt(2), 1 / sqrtf(2));
}
```

```console
$ gcc -O2 scalar_main.c scalar.S -lm -o scalar && ./scalar
fabs(-2.5) = 2.5, neg(2.5) = -2.5, neg(0.0) = -0
root of x^2 - 3x + 2 = 2
lerp(10, 20, 0.25) = 12.5
one_from_bits() = 1
fast_rsqrt(2) = 0.707106709, exact 0.707106769
```

`neg(0.0)` is `-0`: IEEE-754 has a negative zero, and flipping the sign bit produces it. (`0.0 - x` would give `+0` for `x = 0`; that is why compilers implement `-x` with `xorps`, not with a subtraction.) `fast_rsqrt` is accurate to about 23 bits after one Newton–Raphson step, and much faster than `sqrtss` + `divss` on older CPUs.

### 3.2 `minsd`/`maxsd` are not `fmin`/`fmax`

`minsd a, b` computes `a < b ? a : b`. If either value is NaN, the comparison is false, so the **second operand** is returned. C's `fmin` must return the non-NaN argument, so the compiler cannot use a single `minsd` for it:

```asm
// file: minmax.S
    .intel_syntax noprefix
    .text
    .globl min_ab
min_ab:                             # minsd xmm0, xmm1 -> (a < b) ? a : b
    minsd   xmm0, xmm1
    ret
    .globl min_ba
min_ba:                             # operands swapped -> (b < a) ? b : a
    minsd   xmm1, xmm0
    movapd  xmm0, xmm1
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: minmax_main.c
#include <stdio.h>
#include <math.h>
double min_ab(double, double), min_ba(double, double);
int main(void) {
    double n = NAN;
    printf("minsd(NaN, 1) = %g   minsd(1, NaN) = %g\n", min_ab(n, 1), min_ab(1, n));
    printf("swapped:        %g                  %g\n", min_ba(n, 1), min_ba(1, n));
    printf("fmin(NaN, 1)  = %g   fmin(1, NaN)  = %g\n", fmin(n, 1), fmin(1, n));
    printf("minsd(-0, +0) = %g   minsd(+0, -0) = %g\n", min_ab(-0.0, 0.0), min_ab(0.0, -0.0));
}
```

```console
$ gcc -O2 minmax_main.c minmax.S -o minmax && ./minmax
minsd(NaN, 1) = 1   minsd(1, NaN) = nan
swapped:        nan                  1
fmin(NaN, 1)  = 1   fmin(1, NaN)  = 1
minsd(-0, +0) = 0   minsd(+0, -0) = -0
```

The result depends on operand order for NaN, and also for `−0` versus `+0` (they compare equal, so the second is returned). AVX-512 adds `vrangesd` and AVX10.2 adds `vminmaxsd`, which implement the IEEE-754-2019 `minimum`/`maximum` operations directly.

---

## 4. Conversions: rounding versus truncation

| Instruction | Converts | Rounding |
|---|---|---|
| `cvtsi2sd xmm, r32/r64` / `cvtsi2ss` | integer → double / float | MXCSR mode (matters for large 64-bit values) |
| `cvtsd2si r32/r64, xmm` / `cvtss2si` | double / float → integer | **MXCSR mode** (default: round to nearest, ties to even) |
| `cvttsd2si r32/r64, xmm` / `cvttss2si` | double / float → integer | **truncation** toward zero (the extra `t`): what C's `(int)x` means |
| `cvtsd2ss` / `cvtss2sd` | double ↔ float | MXCSR mode / exact |
| `cvtdq2ps`, `cvtps2dq`, `cvttps2dq`, `cvtdq2pd`, `cvtpd2dq`, `cvtps2pd`, `cvtpd2ps` | packed versions | same rules |
| `vcvtph2ps`, `vcvtps2ph` (F16C) | half precision ↔ float | `vcvtps2ph` takes a rounding immediate |
| `roundsd` (SSE4.1) | double → integral double | immediate or MXCSR |

When the value does not fit the destination (or is NaN), the result is the **integer indefinite** value: `0x80000000` for 32 bits, `0x8000000000000000` for 64 bits (that is, `INT_MIN` / `LONG_MIN`), and the invalid-operation flag is raised. C says such a conversion is undefined behavior; on x86 this is what you get. There is no unsigned conversion before AVX-512 (`vcvtsd2usi`), so compilers emulate `double → uint64_t` with a compare and a subtraction of 2^63.

```asm
// file: cvt.S
    .intel_syntax noprefix
    .text
    .globl cvt_round                # long cvt_round(double): MXCSR rounding
cvt_round:
    cvtsd2si rax, xmm0
    ret
    .globl cvt_trunc                # long cvt_trunc(double): truncation
cvt_trunc:
    cvttsd2si rax, xmm0
    ret
    .globl cvt_round32              # int cvt_round32(double)
cvt_round32:
    cvtsd2si eax, xmm0
    ret
    .globl round_mode               # double round_mode(double x, int mode): roundsd
round_mode:                         # the immediate must be a constant: dispatch
    cmp     edi, 1
    je      1f
    cmp     edi, 2
    je      2f
    cmp     edi, 3
    je      3f
    roundsd xmm0, xmm0, 8           # 0: nearest even (+8: no inexact flag)
    ret
1:  roundsd xmm0, xmm0, 9           # 1: floor
    ret
2:  roundsd xmm0, xmm0, 10          # 2: ceil
    ret
3:  roundsd xmm0, xmm0, 11          # 3: truncate
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: cvt_main.c
#include <stdio.h>
long cvt_round(double), cvt_trunc(double);
int cvt_round32(double);
double round_mode(double, int);
int main(void) {
    double v[] = {2.5, 3.5, -2.5, 2.7, -2.7, 1e300, 0.0 / 0.0};
    printf("%10s %10s %10s %21s\n", "x", "cvtsd2si", "cvttsd2si", "cvtsd2si (32-bit)");
    for (int i = 0; i < 7; i++)
        printf("%10g %10ld %10ld %21d\n", v[i], cvt_round(v[i]), cvt_trunc(v[i]), cvt_round32(v[i]));
    printf("roundsd(-2.5): nearest %g, floor %g, ceil %g, trunc %g\n",
           round_mode(-2.5, 0), round_mode(-2.5, 1), round_mode(-2.5, 2), round_mode(-2.5, 3));
}
```

```console
$ gcc -O2 cvt_main.c cvt.S -o cvt && ./cvt
         x   cvtsd2si  cvttsd2si     cvtsd2si (32-bit)
       2.5          2          2                     2
       3.5          4          3                     4
      -2.5         -2         -2                    -2
       2.7          3          2                     3
      -2.7         -3         -2                    -3
    1e+300 -9223372036854775808 -9223372036854775808           -2147483648
      -nan -9223372036854775808 -9223372036854775808           -2147483648
roundsd(-2.5): nearest -2, floor -3, ceil -2, trunc -2
```

Round-to-nearest uses **ties to even** ("banker's rounding"): 2.5 → 2, 3.5 → 4, −2.5 → −2. C's `round()` rounds ties *away* from zero (2.5 → 3) and needs more than one instruction; `rint()`/`nearbyint()` and `lrint()` are the functions that map to the hardware mode. `1e300` and NaN produced the integer indefinite value in both widths.

---

## 5. Comparisons, NaN and the parity flag

`comisd`/`ucomisd` (and the `ss` versions) compare the low elements and set the **integer flags**, so you can use normal conditional jumps. The mapping is the one of an *unsigned* integer comparison, plus `PF` for "unordered" (at least one NaN):

| Result | ZF | PF | CF |
|---|---|---|---|
| a > b | 0 | 0 | 0 |
| a < b | 0 | 0 | 1 |
| a = b | 1 | 0 | 0 |
| unordered (NaN) | **1** | **1** | **1** |

Consequences:

- Use the **unsigned** condition codes: `ja`/`jae`/`jb`/`jbe` (not `jg`/`jl`).
- `ja` (CF=0 and ZF=0) and `jae` (CF=0) are false for NaN: correct for `a > b` and `a >= b` without extra work. That is why compilers turn `a < b` into "`b > a`" by swapping the operands.
- `je` alone is **wrong** for `a == b`: it is also taken for NaN (ZF=1). The correct test is `jne` *or* `jp` → not equal. Similarly `jb` is taken for NaN.
- `comisd` raises the invalid-operation exception for any NaN (signaling or quiet); `ucomisd` only for signaling NaNs. C's `==`, `<` etc. on quiet NaNs must not raise it for `==`/`!=`, so compilers use `ucomisd` for equality and `comisd` for ordered relations (`<`, `>`) as IEEE-754 says.

```asm
// file: fcmp.S
    .intel_syntax noprefix
    .text
# int eq_wrong(double a, double b): just je -> true for NaN!
    .globl eq_wrong
eq_wrong:
    xor     eax, eax
    ucomisd xmm0, xmm1
    sete    al
    ret
# int eq_right(double a, double b): ZF=1 and PF=0
    .globl eq_right
eq_right:
    xor     eax, eax
    mov     ecx, 0
    ucomisd xmm0, xmm1
    setnp   al                      # ordered?
    cmovne  eax, ecx                # not equal -> 0
    ret
# int lt(double a, double b): a < b  ==  b > a  -> "above" after swapping
    .globl lt
lt:
    xor     eax, eax
    comisd  xmm1, xmm0              # compare b with a
    seta    al                      # b > a: false for NaN automatically
    ret
# int lt_wrong(double a, double b): setb after comisd a, b -> true for NaN
    .globl lt_wrong
lt_wrong:
    xor     eax, eax
    comisd  xmm0, xmm1
    setb    al
    ret
# int is_nan(double x): x is unordered with itself
    .globl is_nan
is_nan:
    xor     eax, eax
    ucomisd xmm0, xmm0
    setp    al
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: fcmp_main.c
#include <stdio.h>
#include <math.h>
int eq_wrong(double, double), eq_right(double, double), lt(double, double),
    lt_wrong(double, double), is_nan(double);
int main(void) {
    double n = NAN;
    printf("              eq_wrong eq_right   lt lt_wrong   C==  C<\n");
    printf("1 vs 1        %8d %8d %4d %8d %5d %3d\n", eq_wrong(1, 1), eq_right(1, 1), lt(1, 1), lt_wrong(1, 1), 1 == 1.0, 1 < 1.0);
    printf("1 vs 2        %8d %8d %4d %8d %5d %3d\n", eq_wrong(1, 2), eq_right(1, 2), lt(1, 2), lt_wrong(1, 2), 1 == 2.0, 1 < 2.0);
    printf("NaN vs 1      %8d %8d %4d %8d %5d %3d\n", eq_wrong(n, 1), eq_right(n, 1), lt(n, 1), lt_wrong(n, 1), n == 1, n < 1);
    printf("is_nan(NaN) %d, is_nan(1) %d; -0 == +0: %d\n", is_nan(n), is_nan(1), eq_right(-0.0, 0.0));
}
```

```console
$ gcc -O2 fcmp_main.c fcmp.S -o fcmp && ./fcmp
              eq_wrong eq_right   lt lt_wrong   C==  C<
1 vs 1               1        1    0        0     1   0
1 vs 2               0        0    1        1     0   1
NaN vs 1             1        0    0        1     0   0
is_nan(NaN) 1, is_nan(1) 0; -0 == +0: 1
```

And here is how GCC compiles `a == b` and `a < b` for doubles: exactly the `eq_right` and `lt` sequences above.

```c
// file: feq.c
int feq(double a, double b) { return a == b; }
int flt(double a, double b) { return a < b; }
```

```console
$ gcc -O2 -masm=intel -S feq.c -o - | grep -vE '^\s*\.|^"?\.L' 
"feq":
	xor	eax, eax
	ucomisd	xmm0, xmm1
	mov	edx, 0
	setnp	al
	cmovne	eax, edx
	ret
"flt":
	xor	eax, eax
	comisd	xmm1, xmm0
	seta	al
	ret
```

For packed comparisons (`cmpps`, `cmppd`, and `vcmpps` with 32 predicates under AVX), the result is a **mask**: all ones in each lane where the predicate is true. The predicate immediate chooses ordered/unordered and signaling/quiet behavior: `cmpeqps` (0), `cmpltps` (1), `cmpleps` (2), `cmpunordps` (3), `cmpneqps` (4, true for NaN), `cmpnltps` (5), `cmpnleps` (6), `cmpordps` (7).

---

## 6. MXCSR: rounding modes and exception flags

`MXCSR` controls all SSE/AVX floating-point operations of the current thread. Read it with `stmxcsr [m]`, write it with `ldmxcsr [m]` (or `vstmxcsr`/`vldmxcsr`).

| Bits | Name | Meaning |
|---|---|---|
| 0 | IE | invalid operation happened (0/0, √−1, NaN compare with `comisd`, out-of-range conversion) |
| 1 | DE | denormal operand seen |
| 2 | ZE | division by zero happened |
| 3 | OE | overflow happened |
| 4 | UE | underflow happened |
| 5 | PE | precision (inexact result) happened |
| 6 | DAZ | denormals-are-zero: treat denormal *inputs* as 0 |
| 7–12 | IM DM ZM OM UM PM | exception **masks**: 1 = do not trap (default: all set) |
| 13–14 | RC | rounding: 00 nearest-even, 01 down (−∞), 10 up (+∞), 11 toward zero |
| 15 | FTZ | flush-to-zero: denormal *results* become 0 |

The power-on and Linux default is `0x1F80`: all exceptions masked, round to nearest, FTZ and DAZ off. The flags (bits 0–5) are **sticky**: an operation sets them and nothing clears them except an explicit write. They are how C's `fetestexcept()` works; `fesetround()` writes the RC bits (and the x87 control word, to keep both units consistent).

```asm
// file: mxcsr.S
    .intel_syntax noprefix
    .text
    .globl get_mxcsr                # unsigned get_mxcsr(void)
get_mxcsr:
    sub     rsp, 8
    stmxcsr [rsp]
    mov     eax, [rsp]
    add     rsp, 8
    ret
    .globl set_mxcsr                # void set_mxcsr(unsigned)
set_mxcsr:
    sub     rsp, 8
    mov     [rsp], edi
    ldmxcsr [rsp]
    add     rsp, 8
    ret
    .globl div_sd                   # double div_sd(double, double)
div_sd:
    divsd   xmm0, xmm1
    ret
    .globl add_sd                   # double add_sd(double, double)
add_sd:
    addsd   xmm0, xmm1
    ret
    .globl cvt_round                # long cvt_round(double): uses RC
cvt_round:
    cvtsd2si rax, xmm0
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: mxcsr_main.c
#include <stdio.h>
#include <float.h>
unsigned get_mxcsr(void); void set_mxcsr(unsigned);
double div_sd(double, double), add_sd(double, double);
long cvt_round(double);

static void flags(const char *what) {
    unsigned m = get_mxcsr();
    printf("%-14s MXCSR=%#06x flags:%s%s%s%s%s%s\n", what, m,
           m & 1 ? " IE" : "", m & 2 ? " DE" : "", m & 4 ? " ZE" : "",
           m & 8 ? " OE" : "", m & 16 ? " UE" : "", m & 32 ? " PE" : "");
    set_mxcsr(m & ~0x3f);                       /* clear the sticky flags */
}

int main(void) {
    unsigned def = get_mxcsr();
    flags("startup");
    div_sd(1, 3);        flags("1/3");
    div_sd(1, 0);        flags("1/0");
    div_sd(0, 0);        flags("0/0");
    add_sd(DBL_MAX, DBL_MAX); flags("max+max");
    div_sd(DBL_MIN, 3);  flags("min/3");
    div_sd(1, 4);        flags("1/4");

    static const char *names[] = {"nearest", "down", "up", "toward zero"};
    for (unsigned rc = 0; rc < 4; rc++) {
        set_mxcsr((def & ~0x6000) | rc << 13);
        double third = div_sd(1, 3);
        printf("RC=%-12s 1/3=%.17g  cvt(2.5)=%ld cvt(-2.5)=%ld cvt(2.7)=%ld\n",
               names[rc], third, cvt_round(2.5), cvt_round(-2.5), cvt_round(2.7));
    }
    set_mxcsr(def);
}
```

```console
$ gcc -O2 mxcsr_main.c mxcsr.S -o mxcsr && ./mxcsr
startup        MXCSR=0x1f80 flags:
1/3            MXCSR=0x1fa0 flags: PE
1/0            MXCSR=0x1f84 flags: ZE
0/0            MXCSR=0x1f81 flags: IE
max+max        MXCSR=0x1fa8 flags: OE PE
min/3          MXCSR=0x1fb0 flags: UE PE
1/4            MXCSR=0x1f80 flags:
RC=nearest      1/3=0.33333333333333331  cvt(2.5)=2 cvt(-2.5)=-2 cvt(2.7)=3
RC=down         1/3=0.33333333333333331  cvt(2.5)=2 cvt(-2.5)=-3 cvt(2.7)=2
RC=up           1/3=0.33333333333333337  cvt(2.5)=3 cvt(-2.5)=-2 cvt(2.7)=3
RC=toward zero  1/3=0.33333333333333331  cvt(2.5)=2 cvt(-2.5)=-2 cvt(2.7)=2
```

Notes on the output:

- `1/3` is inexact (PE); `1/0` gives ZE (and +∞, exact); `0/0` gives IE (and a NaN); `DBL_MAX + DBL_MAX` gives OE and PE; `DBL_MIN / 3` gives a denormal result: UE and PE; `1/4` is exact and sets nothing.
- The exact value of 1/3 lies between two doubles. Round-to-nearest, round-down and round-toward-zero all pick the lower one; round-up picks the next double, one unit in the last place (ulp) higher. The integer conversions follow RC as well: 2.7 becomes 2 when rounding down or toward zero, −2.5 becomes −3 when rounding down.
- `printf` itself is not affected because it does its own decimal conversion with integer arithmetic; but most of libm assumes round-to-nearest, and some functions give wrong results in other modes. Always restore the mode.
- Unmasking an exception (clearing its mask bit) makes the CPU raise `#XM`, which Linux delivers as `SIGFPE`. `feenableexcept()` in glibc does that. It is a good debugging tool for finding where NaNs come from.

> **MXCSR across calls.** The ABI says the control bits (rounding, masks, FTZ, DAZ) are callee-saved and the status flags are not. A function that changes the rounding mode must restore it. In C, compile code that changes modes with `-frounding-math`, or the optimizer may move or fold operations across your `fesetround`.

---

## 7. Packed SSE: loads, stores and arithmetic

### 7.1 Moving 128 bits

| Instruction | Moves | Alignment |
|---|---|---|
| `movaps` / `movapd` / `movdqa` | 16 bytes (float / double / integer "domain") | **must be 16-byte aligned**, else `#GP` → `SIGSEGV` |
| `movups` / `movupd` / `movdqu` | 16 bytes | any address |
| `lddqu` (SSE3) | 16 bytes, unaligned | any; was faster on one old CPU, today same as `movdqu` |
| `movntps` / `movntdq` | non-temporal (streaming) store, bypasses the caches | aligned |
| `movlps`/`movhps`, `movlpd`/`movhpd` | 8 bytes into the low/high half, other half kept | any |
| `movq xmm, [m64]` | 8 bytes, upper half zeroed | any |
| `movd xmm, r32` / `movq xmm, r64` | from a general register, upper bits zeroed | — |

The "domain" variants (`ps`, `pd`, `dq`) all move the same bits. On some CPUs mixing domains (an integer instruction consuming the result of a float instruction) costs a cycle of bypass delay, so pick the variant that matches the data; for pure loads and stores it does not matter, and `movups`/`movaps` are one byte shorter than the others.

Since Nehalem (2008), `movups` on data that happens to be aligned is exactly as fast as `movaps`, and an unaligned access costs extra only when it crosses a cache-line (64-byte) boundary. So the aligned instructions are mainly a *checking* tool today: they crash on misaligned data, which can reveal bugs.

> **Legacy SSE memory operands must be aligned.** `addps xmm0, [rdi]` requires `rdi` to be 16-byte aligned, just like `movaps`. The **VEX-encoded** form `vaddps xmm0, xmm0, [rdi]` (AVX) does not: with AVX, only the explicitly aligned moves (`vmovaps`, `vmovdqa`) check alignment. Scalar operands (`addss xmm0, [rdi]`) never need alignment.

```asm
// file: align.S
    .intel_syntax noprefix
    .text
    .globl load_u                   # void load_u(float *dst, const float *src)
load_u:
    movups  xmm0, [rsi]
    movups  [rdi], xmm0
    ret
    .globl load_a
load_a:
    movaps  xmm0, [rsi]             # faults if rsi % 16 != 0
    movups  [rdi], xmm0
    ret
    .globl add_legacy               # SSE memory operand: alignment required
add_legacy:
    xorps   xmm0, xmm0
    addps   xmm0, [rsi]
    movups  [rdi], xmm0
    ret
    .globl add_vex                  # AVX memory operand: any alignment
add_vex:
    vxorps  xmm0, xmm0, xmm0
    vaddps  xmm0, xmm0, [rsi]
    vmovups [rdi], xmm0
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: align_main.c
#include <stdio.h>
#include <string.h>
void load_u(float *, const float *), load_a(float *, const float *);
void add_legacy(float *, const float *), add_vex(float *, const float *);
int main(int argc, char **argv) {
    _Alignas(16) float buf[8] = {1, 2, 3, 4, 5, 6, 7, 8};
    float out[4];
    const float *odd = buf + 1;                    /* 4 bytes past alignment */
    void (*fn)(float *, const float *) =
        !strcmp(argv[1], "u") ? load_u : !strcmp(argv[1], "a") ? load_a :
        !strcmp(argv[1], "legacy") ? add_legacy : add_vex;
    fn(out, odd);
    printf("%s: %g %g %g %g\n", argv[1], out[0], out[1], out[2], out[3]);
}
```

```console
$ gcc -O2 align_main.c align.S -o align
$ ./align u
u: 2 3 4 5
$ ./align vex
vex: 2 3 4 5
$ ./align a; echo "exit status $?"
bash: line 1: <any> Segmentation fault<any>./align a
exit status 139
$ ./align legacy; echo "exit status $?"
bash: line 1: <any> Segmentation fault<any>./align legacy
exit status 139
```

The misaligned `movaps` and the misaligned legacy `addps` memory operand both crash with `SIGSEGV` (the CPU raises a general-protection fault, `#GP`, which Linux reports as a segmentation fault with `si_code` `SI_KERNEL`).

### 7.2 Packed float arithmetic

| Operation | Single (`ps`, 4 lanes) | Double (`pd`, 2 lanes) |
|---|---|---|
| add, sub, mul, div | `addps`, `subps`, `mulps`, `divps` | `addpd`, … |
| sqrt, min, max | `sqrtps`, `minps`, `maxps` | `sqrtpd`, … |
| approximate 1/x, 1/√x | `rcpps`, `rsqrtps` | (AVX-512: `vrcp14pd`) |
| compare → mask | `cmpps xmm, xmm, pred` | `cmppd` |
| logic | `andps`, `andnps`, `orps`, `xorps` | `andpd`, … |
| sign bits → integer | `movmskps r32, xmm` (4 bits) | `movmskpd` (2 bits) |
| alternate add/sub (SSE3) | `addsubps` | `addsubpd` |
| horizontal add (SSE3) | `haddps` | `haddpd` |
| round (SSE4.1) | `roundps` | `roundpd` |
| dot product (SSE4.1) | `dpps xmm, xmm, imm` | `dppd` |

Useful constant idioms that need no memory: `xorps x, x` (all zeros), `pcmpeqd x, x` (all ones), `pcmpeqd x, x` + `psrld x, 1` (`0x7fffffff` in every lane: the `fabs` mask), `pcmpeqd x, x` + `pslld x, 31` (`0x80000000`: the sign mask).

### 7.3 Demo: branch-free clamp and select with masks

SIMD code avoids branches: compute a mask per lane, then combine. Here `clamp4` clamps four floats to `[lo, hi]` with `maxps`/`minps`, and `select_neg` replaces negative lanes with 0 using a compare mask and `andnps`. `count_neg` uses `movmskps` + `popcnt` to count lanes.

```asm
// file: masks.S
    .intel_syntax noprefix
    .text
# void clamp4(float v[4], float lo, float hi)
    .globl clamp4
clamp4:
    shufps  xmm0, xmm0, 0           # broadcast lo to all four lanes
    shufps  xmm1, xmm1, 0           # broadcast hi
    movups  xmm2, [rdi]
    maxps   xmm2, xmm0
    minps   xmm2, xmm1
    movups  [rdi], xmm2
    ret

# void select_neg(float v[4]): v[i] = v[i] < 0 ? 0 : v[i]
    .globl select_neg
select_neg:
    movups  xmm0, [rdi]
    xorps   xmm1, xmm1
    movaps  xmm2, xmm0
    cmpltps xmm2, xmm1              # mask: all ones where v < 0
    andnps  xmm2, xmm0              # (~mask) & v
    movups  [rdi], xmm2
    ret

# int count_neg(const float v[4])
    .globl count_neg
count_neg:
    movups  xmm0, [rdi]
    movmskps eax, xmm0              # bit i = sign bit of lane i
    popcnt  eax, eax                # (counts -0.0 too: it has the sign bit)
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: masks_main.c
#include <stdio.h>
void clamp4(float *, float, float), select_neg(float *);
int count_neg(const float *);
int main(void) {
    float v[4] = {-5, 0.5f, 3, 12};
    printf("count_neg = %d\n", count_neg(v));
    clamp4(v, 0, 10);
    printf("clamp4:     %g %g %g %g\n", v[0], v[1], v[2], v[3]);
    float w[4] = {-1, 2, -3, 4};
    select_neg(w);
    printf("select_neg: %g %g %g %g\n", w[0], w[1], w[2], w[3]);
}
```

```console
$ gcc -O2 masks_main.c masks.S -o masks && ./masks
count_neg = 1
clamp4:     0 0.5 3 10
select_neg: 0 2 0 4
```

---

## 8. Shuffles, unpacks and blends

Moving elements between lanes is where most of the cleverness in SIMD code goes. The important instructions:

| Instruction | Result (elements numbered from 0, low first) |
|---|---|
| `shufps a, b, imm` | `[a[i0], a[i1], b[i2], b[i3]]` with `imm = i3<<6 \| i2<<4 \| i1<<2 \| i0`: two lanes from the destination, two from the source |
| `pshufd d, s, imm` (SSE2) | `[s[i0], s[i1], s[i2], s[i3]]` for 32-bit lanes: any permutation or broadcast of one source |
| `pshuflw` / `pshufhw` | the same for the four 16-bit lanes of the low / high half |
| `unpcklps a, b` | `[a0, b0, a1, b1]` (interleave the low halves) |
| `unpckhps a, b` | `[a2, b2, a3, b3]` (interleave the high halves) |
| `punpcklbw`/`wd`/`dq`/`qdq`, `punpckh…` | the same for 8/16/32/64-bit integer lanes; with a zero register = zero-extension |
| `movlhps a, b` / `movhlps a, b` | `[a0, a1, b0, b1]` / `[b2, b3, a2, a3]` |
| `movsldup` / `movshdup` / `movddup` (SSE3) | duplicate even / odd floats, or the low double |
| `palignr a, b, n` (SSSE3) | bytes `n…n+15` of the 32-byte concatenation `a:b` (`b` is the low half) |
| `pshufb a, mask` (SSSE3) | any byte permutation, see [section 10](#10-sse3-ssse3-and-pshufb) |
| `insertps a, b, imm` (SSE4.1) | insert one float from `b` into any lane of `a`, optionally zero lanes |
| `blendps a, b, imm` / `pblendw` (SSE4.1) | per lane: take from `a` or `b` according to the immediate bits |
| `blendvps a, b, xmm0` / `pblendvb` (SSE4.1) | per lane: according to the sign bits of the mask in `xmm0` (implicit) |
| `pslldq` / `psrldq x, n` | shift the whole 128-bit register by `n` **bytes** |

### 8.1 Demo: a shuffle gallery

Each function takes 4 integers and returns 4 integers after one shuffle, so the effect is easy to see. The 4×4 transpose uses the classic unpack sequence (the same one as `_MM_TRANSPOSE4_PS` in `xmmintrin.h`).

```asm
// file: shuffles.S
    .intel_syntax noprefix
    .text
    .macro SHUF name, body:vararg
    .globl \name
\name:
    movdqu  xmm0, [rsi]
    movdqu  xmm1, [rdx]
    \body
    movdqu  [rdi], xmm0
    ret
    .endm
# void name(int dst[4], const int a[4], const int b[4])
    SHUF reverse,     pshufd xmm0, xmm0, 0x1b      # 0x1b = 00 01 10 11: 3,2,1,0
    SHUF broadcast2,  pshufd xmm0, xmm0, 0xaa      # 10 10 10 10: lane 2 everywhere
    SHUF shufps_ab,   shufps xmm0, xmm1, 0x44      # a0 a1 b0 b1
    SHUF unpacklo,    punpckldq xmm0, xmm1         # a0 b0 a1 b1
    SHUF unpackhi,    punpckhdq xmm0, xmm1         # a2 b2 a3 b3
    SHUF alignr4,     palignr xmm0, xmm1, 4        # b1 b2 b3 a0
    SHUF blend_5,     pblendw xmm0, xmm1, 0x33     # dwords 0 and 2 from b (words 0,1,4,5)
    SHUF shift_bytes, pslldq xmm0, 4               # 0 a0 a1 a2

# void transpose4(int m[16]): in place, rows r0..r3
    .globl transpose4
transpose4:
    movdqu  xmm0, [rdi]             # a0 a1 a2 a3
    movdqu  xmm1, [rdi + 16]        # b0 b1 b2 b3
    movdqu  xmm2, [rdi + 32]        # c0 ...
    movdqu  xmm3, [rdi + 48]        # d0 ...
    movdqa  xmm4, xmm0
    punpckldq xmm4, xmm1            # a0 b0 a1 b1
    punpckhdq xmm0, xmm1            # a2 b2 a3 b3
    movdqa  xmm5, xmm2
    punpckldq xmm5, xmm3            # c0 d0 c1 d1
    punpckhdq xmm2, xmm3            # c2 d2 c3 d3
    movdqa  xmm1, xmm4
    punpcklqdq xmm1, xmm5           # a0 b0 c0 d0
    punpckhqdq xmm4, xmm5           # a1 b1 c1 d1
    movdqa  xmm3, xmm0
    punpcklqdq xmm3, xmm2           # a2 b2 c2 d2
    punpckhqdq xmm0, xmm2           # a3 b3 c3 d3
    movdqu  [rdi], xmm1
    movdqu  [rdi + 16], xmm4
    movdqu  [rdi + 32], xmm3
    movdqu  [rdi + 48], xmm0
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: shuffles_main.c
#include <stdio.h>
typedef void shuf(int *, const int *, const int *);
shuf reverse, broadcast2, shufps_ab, unpacklo, unpackhi, alignr4, blend_5, shift_bytes;
void transpose4(int *);
int main(void) {
    const int a[4] = {10, 11, 12, 13}, b[4] = {20, 21, 22, 23};
    struct { const char *name; shuf *fn; } t[] = {
        {"reverse", reverse}, {"broadcast2", broadcast2}, {"shufps_ab", shufps_ab},
        {"unpacklo", unpacklo}, {"unpackhi", unpackhi}, {"alignr4", alignr4},
        {"blend_5", blend_5}, {"shift_bytes", shift_bytes}};
    for (int i = 0; i < 8; i++) {
        int d[4];
        t[i].fn(d, a, b);
        printf("%-12s %2d %2d %2d %2d\n", t[i].name, d[0], d[1], d[2], d[3]);
    }
    int m[16];
    for (int i = 0; i < 16; i++) m[i] = i;
    transpose4(m);
    printf("transposed rows: ");
    for (int r = 0; r < 4; r++) printf("[%d %d %d %d] ", m[4*r], m[4*r+1], m[4*r+2], m[4*r+3]);
    printf("\n");
}
```

```console
$ gcc -O2 shuffles_main.c shuffles.S -o shuffles && ./shuffles
reverse      13 12 11 10
broadcast2   12 12 12 12
shufps_ab    10 11 20 21
unpacklo     10 20 11 21
unpackhi     12 22 13 23
alignr4      21 22 23 10
blend_5      20 11 22 13
shift_bytes   0 10 11 12
transposed rows: [0 4 8 12] [1 5 9 13] [2 6 10 14] [3 7 11 15]
```

The transposed rows are identical to the ARM64 guide's `transpose4x4` (NEON does it with `trn1`/`trn2`, x86 with `punpck*`). Note the GAS `.macro` with a `vararg` parameter: it lets one line generate a whole function.

---

## 9. Packed integers: compares, masks, saturation and horizontal sums

SSE2 made the `xmm` registers do integer SIMD as well. The mnemonics start with `p` ("packed") and end with the lane size: `b` (8), `w` (16), `d` (32), `q` (64).

| Group | Instructions | Notes |
|---|---|---|
| add/sub | `paddb/w/d/q`, `psubb/w/d/q` | wrap around |
| saturating add/sub | `paddsb/sw`, `paddusb/usw`, `psubsb/sw`, `psubusb/usw` | clamp to the type's range (`s` signed, `us` unsigned) |
| multiply | `pmullw` (low 16), `pmulhw`/`pmulhuw` (high 16), `pmuludq` (32×32→64, lanes 0 and 2), `pmulld` (SSE4.1, low 32) | no 8-bit multiply |
| multiply-add | `pmaddwd` (16×16 pairs summed → 32), `pmaddubsw` (SSSE3, u8×s8 pairs → s16, saturated) | the workhorse of integer dot products |
| average | `pavgb`, `pavgw` | `(a + b + 1) >> 1`, unsigned |
| min/max | `pminub`, `pmaxub`, `pminsw`, `pmaxsw` (SSE2); all others in SSE4.1 | |
| sum of absolute differences | `psadbw` | per 8-byte half: Σ\|a−b\| into a 16-bit result; with b = 0, a fast byte sum |
| compare | `pcmpeqb/w/d` (`q` SSE4.1), `pcmpgtb/w/d` (`q` SSE4.2) | **signed** "greater than" only; result is a mask |
| mask → integer | `pmovmskb r32, xmm` | the 16 byte sign bits into a 16-bit integer |
| logic | `pand`, `pandn` (`~a & b`), `por`, `pxor` | |
| shifts by a count | `psllw/d/q`, `psrlw/d/q`, `psraw/d` | same count for every lane (immediate or from an `xmm`); no `psraq` before AVX-512; no byte shifts |
| byte shifts of the whole register | `pslldq`, `psrldq` | |
| narrow | `packsswb`, `packuswb`, `packssdw`, `packusdw` (SSE4.1) | saturate while packing two registers into one |
| widen | `punpckl/h*` with zero, `pmovzx*`/`pmovsx*` (SSE4.1) | |

**Unsigned comparisons** do not exist before AVX-512. Three standard tricks: `a >= b` (unsigned bytes) is `pmaxub(a, b) == a`; `a > b` is `pcmpgtb(a ^ 0x80, b ^ 0x80)` (flip the sign bits, then compare signed); and for "is any byte zero" use `pcmpeqb` against zero.

The **`pcmpeqb` + `pmovmskb`** pair is the heart of all SIMD string functions: compare 16 bytes at once, turn the 16 results into 16 bits of an ordinary register, then use `bsf`/`tzcnt` to find the first match.

### 9.1 Demo: the integer toolbox

`count_byte` counts occurrences of a byte with `pcmpeqb` + `pmovmskb` + `popcnt` (the NEON version uses `cmeq` + `sub` + `addv`). `sum_bytes` sums bytes with `psadbw`. `sat_add_u8` and `max_u8` mirror the ARM64 guide. `ugt_u8` shows the sign-flip trick for an unsigned compare.

```asm
// file: intsimd.S
    .intel_syntax noprefix
    .text

# size_t count_byte(const uint8_t *p, size_t n, int c)
    .globl count_byte
count_byte:
    movd    xmm1, edx
    pxor    xmm2, xmm2
    pshufb  xmm1, xmm2              # broadcast byte 0 to all 16 (SSSE3)
    xor     eax, eax
    cmp     rsi, 16
    jb      2f
1:  movdqu  xmm0, [rdi]
    pcmpeqb xmm0, xmm1              # 0xff where p[i] == c
    pmovmskb ecx, xmm0              # 16 bits
    popcnt  ecx, ecx
    add     rax, rcx
    add     rdi, 16
    sub     rsi, 16
    cmp     rsi, 16
    jae     1b
2:  test    rsi, rsi                # scalar tail
    jz      4f
3:  xor     ecx, ecx
    cmp     byte ptr [rdi], dl
    sete    cl
    add     rax, rcx
    inc     rdi
    dec     rsi
    jnz     3b
4:  ret

# uint64_t sum_bytes16(const uint8_t p[16]): psadbw against zero
    .globl sum_bytes16
sum_bytes16:
    movdqu  xmm0, [rdi]
    pxor    xmm1, xmm1
    psadbw  xmm0, xmm1              # two 16-bit sums, in bits 0-15 and 64-79
    movq    rax, xmm0
    pextrw  ecx, xmm0, 4
    add     rax, rcx
    ret

# void sat_add_u8(uint8_t d[16], const uint8_t a[16], const uint8_t b[16])
    .globl sat_add_u8
sat_add_u8:
    movdqu  xmm0, [rsi]
    movdqu  xmm1, [rdx]
    paddusb xmm0, xmm1              # clamps at 255
    movdqu  [rdi], xmm0
    ret

# unsigned max_u8(const uint8_t p[16]): horizontal max by halving
    .globl max_u8
max_u8:
    movdqu  xmm0, [rdi]
    pshufd  xmm1, xmm0, 0x4e        # swap 64-bit halves
    pmaxub  xmm0, xmm1
    pshufd  xmm1, xmm0, 0xb1        # swap 32-bit pairs
    pmaxub  xmm0, xmm1
    pshuflw xmm1, xmm0, 0xb1        # swap 16-bit pairs (low half is enough now)
    pmaxub  xmm0, xmm1
    movdqa  xmm1, xmm0
    psrlw   xmm1, 8                 # odd byte onto even byte
    pmaxub  xmm0, xmm1
    movd    eax, xmm0
    movzx   eax, al
    ret

# unsigned ugt_u8(const uint8_t a[16], const uint8_t b[16]): bitmask of a > b (unsigned)
    .globl ugt_u8
ugt_u8:
    movdqu  xmm0, [rdi]
    movdqu  xmm1, [rsi]
    movdqa  xmm2, [rip + bytes80]   # 0x80 in every byte (no byte shifts in SSE)
    pxor    xmm0, xmm2
    pxor    xmm1, xmm2
    pcmpgtb xmm0, xmm1              # signed compare of the flipped values
    pmovmskb eax, xmm0
    ret

    .section .rodata
    .p2align 4
bytes80: .fill 16, 1, 0x80
    .section .note.GNU-stack,"",@progbits
```

```c
// file: intsimd_main.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
size_t count_byte(const uint8_t *, size_t, int);
uint64_t sum_bytes16(const uint8_t *);
void sat_add_u8(uint8_t *, const uint8_t *, const uint8_t *);
unsigned max_u8(const uint8_t *), ugt_u8(const uint8_t *, const uint8_t *);
int main(void) {
    const char *text = "the quick brown fox jumps over the lazy dog, then the end";
    size_t len = strlen(text);
    printf("count: %zu 'e' and %zu ' ' in %zu bytes\n",
           count_byte((const uint8_t *)text, len, 'e'),
           count_byte((const uint8_t *)text, len, ' '), len);
    uint8_t x[16], y[16], z[16], bytes[16];
    for (int i = 0; i < 16; i++) { x[i] = 200; y[i] = i * 10; bytes[i] = i * 3; }
    sat_add_u8(z, x, y);
    printf("sat_add: %u %u %u %u\n", z[0], z[5], z[6], z[15]);
    printf("max_u8: %u, sum_bytes16: %lu\n", max_u8(bytes), (unsigned long)sum_bytes16(bytes));
    uint8_t a[16], b[16];
    for (int i = 0; i < 16; i++) { a[i] = i * 17; b[i] = 128; }   /* 0, 17, ..., 255 */
    printf("ugt_u8 mask (a > 128): %#06x\n", ugt_u8(a, b));
}
```

```console
$ gcc -O2 intsimd_main.c intsimd.S -o intsimd && ./intsimd
count: 6 'e' and 11 ' ' in 57 bytes
sat_add: 200 250 255 255
max_u8: 45, sum_bytes16: 360
ugt_u8 mask (a > 128): 0xff00
```

The `count` and `sat_add` lines match the ARM64 guide's NEON demo exactly (same input). In `ugt_u8`, bytes 8–15 (136, 153, …, 255) are above 128, so the high 8 bits of the mask are set; a plain signed `pcmpgtb` would have seen them as negative numbers.

### 9.2 Horizontal sums

SIMD works *across* lanes poorly by design. To reduce a vector to one value, halve it repeatedly: add the high half to the low half, then the high quarter to the low quarter. For four floats:

```asm
    movhlps xmm1, xmm0          # xmm1 = [a2, a3, ...]
    addps   xmm0, xmm1          # [a0+a2, a1+a3, ...]
    movshdup xmm1, xmm0         # SSE3: [x1, x1, x3, x3]
    addss   xmm0, xmm1          # a0+a2 + a1+a3
```

`haddps` (SSE3) looks like the right instruction but is slow (3 micro-operations, two of them shuffles) and is meant for adding *pairs from two vectors*. Do reductions once, after the loop, and keep several accumulators inside the loop ([section 12.2](#122-dot-product)). For integers: `psadbw` against zero sums bytes; `pmaddwd` with a vector of ones sums pairs of 16-bit values into 32-bit lanes.

---

## 10. SSE3, SSSE3 and `pshufb`

**SSE3** (2004) added `haddps`/`hsubps`, `addsubps` (for complex numbers), `movshdup`/`movsldup`/`movddup`, `lddqu`, `fisttp` (x87 truncating store) and `monitor`/`mwait`.

**SSSE3** (Supplemental SSE3, 2006) added the instruction that made byte-level SIMD practical: **`pshufb xmm, xmm/m128`**. For each byte `i` of the mask: if bit 7 is set, the result byte is 0; otherwise it is `src[mask[i] & 15]`. It is both a **permutation** of 16 bytes and a **16-entry lookup table** in one instruction (NEON's equivalent is `tbl`). SSSE3 also added `palignr`, `pabsb/w/d`, `psignb/w/d`, `pmaddubsw`, `pmulhrsw` and `phaddw/d`.

### 10.1 Demo: reverse, table lookup and a `popcount` with `pshufb`

- `reverse16` reverses 16 bytes with one `pshufb` and a constant mask.
- `hex16` converts 8 bytes into 16 hexadecimal characters: split nibbles, then use `pshufb` as a lookup in the table `"0123456789abcdef"`.
- `popcount16` counts the 1 bits in 16 bytes: look up the bit count of each nibble in a 16-entry table, add the two nibble counts, sum with `psadbw`. This was the fastest population count for big buffers before AVX-512's `vpopcntb`.

```asm
// file: pshufb.S
    .intel_syntax noprefix
    .text
# void reverse16(uint8_t p[16])
    .globl reverse16
reverse16:
    movdqu  xmm0, [rdi]
    pshufb  xmm0, [rip + rev_mask]
    movdqu  [rdi], xmm0
    ret

# void hex16(char out[16], const uint8_t in[8]): big-endian hex of 8 bytes
    .globl hex16
hex16:
    movq    xmm0, [rsi]             # 8 bytes in the low half
    movdqa  xmm1, xmm0
    psrlw   xmm1, 4                 # high nibbles (with garbage from the next byte)
    movdqa  xmm2, [rip + low_nib]
    pand    xmm0, xmm2              # low nibbles
    pand    xmm1, xmm2              # high nibbles
    punpcklbw xmm1, xmm0            # hi0 lo0 hi1 lo1 ...: print order
    movdqa  xmm0, [rip + hexdigits]
    pshufb  xmm0, xmm1              # table lookup: digit = hexdigits[nibble]
    movdqu  [rdi], xmm0
    ret

# unsigned popcount16(const uint8_t p[16])
    .globl popcount16
popcount16:
    movdqu  xmm0, [rdi]
    movdqa  xmm1, xmm0
    psrlw   xmm1, 4
    movdqa  xmm2, [rip + low_nib]
    pand    xmm0, xmm2
    pand    xmm1, xmm2
    movdqa  xmm3, [rip + nib_pop]
    movdqa  xmm4, xmm3
    pshufb  xmm3, xmm0              # bit count of each low nibble
    pshufb  xmm4, xmm1              # bit count of each high nibble
    paddb   xmm3, xmm4              # bit count of each byte (0..8)
    pxor    xmm0, xmm0
    psadbw  xmm3, xmm0              # sum each 8-byte half
    movq    rax, xmm3
    pextrw  ecx, xmm3, 4
    add     eax, ecx
    ret

    .section .rodata
    .p2align 4
rev_mask:  .byte 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0
low_nib:   .fill 16, 1, 0x0f
hexdigits: .ascii "0123456789abcdef"
nib_pop:   .byte 0, 1, 1, 2, 1, 2, 2, 3, 1, 2, 2, 3, 2, 3, 3, 4
    .section .note.GNU-stack,"",@progbits
```

```c
// file: pshufb_main.c
#include <stdio.h>
#include <stdint.h>
void reverse16(uint8_t *), hex16(char *, const uint8_t *);
unsigned popcount16(const uint8_t *);
int main(void) {
    uint8_t bytes[16];
    for (int i = 0; i < 16; i++) bytes[i] = i * 3;
    reverse16(bytes);
    printf("reverse16: %u %u ... %u\n", bytes[0], bytes[1], bytes[15]);
    const uint8_t in[8] = {0xde, 0xad, 0xbe, 0xef, 0x01, 0x23, 0x45, 0x67};
    char out[17] = {0};
    hex16(out, in);
    printf("hex16: %s\n", out);
    uint8_t ones[16];
    unsigned ref = 0;
    for (int i = 0; i < 16; i++) { ones[i] = i * 37 + 5; ref += __builtin_popcount(ones[i]); }
    printf("popcount16: %u (reference %u)\n", popcount16(ones), ref);
}
```

```console
$ gcc -O2 pshufb_main.c pshufb.S -o pshufb && ./pshufb
reverse16: 45 42 ... 0
hex16: deadbeef01234567
popcount16: 60 (reference 60)
```

---

## 11. SSE4.1 and SSE4.2

**SSE4.1** (2007, Penryn) filled many gaps: `pmulld`, `pminsd`/`pmaxsd` and the other missing min/max variants, `pcmpeqq`, `packusdw`, `pmovzx*`/`pmovsx*` (widening loads), `pblendvb`/`blendvps`/`blendps`/`pblendw`, `roundps`/`roundsd`, `dpps`/`dppd`, `insertps`, `pinsrb/d/q`, `pextrb/d/q`, `extractps`, `ptest`, `phminposuw`, `mpsadbw` and `movntdqa`.

`ptest a, b` sets `ZF = ((a & b) == 0)` and `CF = ((~a & b) == 0)` without writing a register, so `ptest x, x` / `jz` tests "is the whole vector zero" in one step.

**SSE4.2** (2008, Nehalem) added `pcmpgtq`, `crc32` (CRC-32C, the Castagnoli polynomial, on general registers) and the **string instructions** `pcmpistri`, `pcmpistrm`, `pcmpestri`, `pcmpestrm`.

### 11.1 Demo: SSE4.1 integer and blend operations

```asm
// file: sse41.S
    .intel_syntax noprefix
    .text
# void minmax_i32(int32_t mn[4], int32_t mx[4], const int32_t a[4], const int32_t b[4])
    .globl minmax_i32
minmax_i32:
    movdqu  xmm0, [rdx]
    movdqu  xmm1, [rcx]
    movdqa  xmm2, xmm0
    pminsd  xmm0, xmm1              # SSE4.1: signed 32-bit min
    pmaxsd  xmm2, xmm1
    movdqu  [rdi], xmm0
    movdqu  [rsi], xmm2
    ret

# void mul_i32(int32_t d[4], const int32_t a[4], const int32_t b[4]): low 32 bits
    .globl mul_i32
mul_i32:
    movdqu  xmm0, [rsi]
    movdqu  xmm1, [rdx]
    pmulld  xmm0, xmm1
    movdqu  [rdi], xmm0
    ret

# void abs_blend(float v[4]): v = v < 0 ? -v : v, with blendvps (mask in xmm0)
    .globl abs_blend
abs_blend:
    movups  xmm1, [rdi]
    xorps   xmm2, xmm2
    subps   xmm2, xmm1              # -v
    movaps  xmm0, xmm1              # blendvps uses xmm0's sign bits as the mask
    blendvps xmm1, xmm2             # where v is negative take -v
    movups  [rdi], xmm1
    ret

# void widen_u8(int32_t d[4], const uint8_t s[4]): zero-extend 4 bytes
    .globl widen_u8
widen_u8:
    pmovzxbd xmm0, [rsi]            # loads only 4 bytes
    movdqu  [rdi], xmm0
    ret

# int all_zero(const uint8_t p[16])
    .globl all_zero
all_zero:
    movdqu  xmm0, [rdi]
    xor     eax, eax
    ptest   xmm0, xmm0
    setz    al
    ret

# unsigned crc32c(const uint8_t *p, size_t n): SSE4.2 crc32 instruction
    .globl crc32c
crc32c:
    mov     eax, -1                 # initial value 0xffffffff
    test    rsi, rsi
    jz      2f
1:  crc32   eax, byte ptr [rdi]
    inc     rdi
    dec     rsi
    jnz     1b
2:  not     eax                     # final xor
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: sse41_main.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
void minmax_i32(int32_t *, int32_t *, const int32_t *, const int32_t *);
void mul_i32(int32_t *, const int32_t *, const int32_t *);
void abs_blend(float *), widen_u8(int32_t *, const uint8_t *);
int all_zero(const uint8_t *);
unsigned crc32c(const uint8_t *, size_t);
int main(void) {
    int32_t a[4] = {-5, 7, 100000, -2000000000}, b[4] = {3, -9, 70000, 2000000000}, mn[4], mx[4], p[4];
    minmax_i32(mn, mx, a, b);
    mul_i32(p, a, b);
    printf("min %d %d %d %d | max %d %d %d %d\n", mn[0], mn[1], mn[2], mn[3], mx[0], mx[1], mx[2], mx[3]);
    printf("mul (low 32 bits) %d %d %d %d\n", p[0], p[1], p[2], p[3]);
    float v[4] = {-1.5f, 2, -0.0f, -8};
    abs_blend(v);
    printf("abs_blend %g %g %g %g\n", v[0], v[1], v[2], v[3]);
    const uint8_t s[4] = {1, 128, 200, 255};
    int32_t w[4];
    widen_u8(w, s);
    printf("widen_u8 %d %d %d %d\n", w[0], w[1], w[2], w[3]);
    uint8_t z[16] = {0};
    printf("all_zero %d", all_zero(z));
    z[15] = 1;
    printf(" %d\n", all_zero(z));
    const char *msg = "123456789";
    printf("crc32c(\"%s\") = %#010x\n", msg, crc32c((const uint8_t *)msg, strlen(msg)));
}
```

```console
$ gcc -O2 sse41_main.c sse41.S -o sse41 && ./sse41
min -5 -9 70000 -2000000000 | max 3 7 100000 2000000000
mul (low 32 bits) -15 -63 -1589934592 1651507200
abs_blend 1.5 2 0 8
widen_u8 1 128 200 255
all_zero 1 0
crc32c("123456789") = 0xe3069283
```

`0xe3069283` is the published check value of CRC-32C for the string `"123456789"`. Note that `abs_blend` turned `-0` into `0`: `0 - (-0)` is `+0`, and the sign bit of `-0` selected the negated lane. The ARM64 guide computes the *other* common CRC (CRC-32, as in zlib) with its `crc32b` instruction; x86's `crc32` instruction only implements the Castagnoli polynomial.

### 11.2 The SSE4.2 string instructions

`pcmpistri xmm1, xmm2/m128, imm8` compares two strings of up to 16 bytes (or 8 words) and returns an index in `ecx`. The **i** variants find the length of each operand **implicitly** by a NUL byte; the **e** variants take explicit lengths in `eax` and `edx`. The `…i` variants return an index, the `…m` variants a mask in `xmm0`. The immediate selects:

| Bits | Field | Values |
|---|---|---|
| 0–1 | element format | 00 unsigned bytes, 01 unsigned words, 10 signed bytes, 11 signed words |
| 2–3 | aggregation | **00 equal any** (`xmm2` byte in the set `xmm1`?), **01 ranges** (pairs of bounds in `xmm1`), **10 equal each** (string compare), **11 equal ordered** (substring search) |
| 4–5 | polarity | 00 positive, 01 negative (invert), 11 negate only valid elements |
| 6 | index | 0 least significant (first) match, 1 most significant (last) |

Flags after the instruction: `CF` = some match found, `ZF` = the second operand contains the terminating NUL, `SF` = the first operand contains a NUL, `OF` = bit 0 of the result. The index of the first match is in `ecx` (16 if none).

These instructions are compact but **not fast**: `pcmpistri` has a latency of about 10 cycles and throughput of one every 3 or more cycles on Intel cores, slower than `pcmpeqb` + `pmovmskb` + `tzcnt` for simple searches. glibc stopped using them for `strlen`/`strchr`/`memchr` long ago; they are still attractive for "find any of these characters" (`strpbrk`, `strspn`, tokenizers) and character-class ranges.

```asm
// file: sse42str.S
    .intel_syntax noprefix
    .text
    .equ EQUAL_ANY, 0b00000000      # unsigned bytes, equal any, positive, first
    .equ RANGES,    0b00000100      # unsigned bytes, ranges
    .equ NEG_RANGES,0b00010100      # ranges, negative polarity: first byte NOT in ranges

# size_t strlen42(const char *s): byte loop to 16-alignment, then pcmpistri.
# Aligned 16-byte loads never cross a page, so reading past the NUL is safe.
    .globl strlen42
strlen42:
    mov     rax, rdi
1:  test    al, 15
    jz      2f
    cmp     byte ptr [rax], 0
    je      4f
    inc     rax
    jmp     1b
2:  pxor    xmm0, xmm0              # empty set: no byte matches; ZF tells us about the NUL
3:  pcmpistri xmm0, [rax], EQUAL_ANY
    jz      5f                      # ZF = the block contains the terminating NUL
    add     rax, 16
    jmp     3b
5:  movdqa  xmm1, [rax]             # find the NUL itself: index of the first zero byte
    pxor    xmm2, xmm2
    pcmpeqb xmm1, xmm2
    pmovmskb ecx, xmm1
    bsf     ecx, ecx
    add     rax, rcx
4:  sub     rax, rdi
    ret

# const char *strpbrk42(const char *s, const char *set): set has at most 15 chars
    .globl strpbrk42
strpbrk42:
    movdqu  xmm1, [rsi]             # the set (read 16 bytes: caller pads it)
1:  movdqu  xmm2, [rdi]             # (unaligned: demo assumes a padded buffer)
    pcmpistri xmm1, xmm2, EQUAL_ANY
    jc      2f                      # CF: a byte of s is in the set; ecx = index
    jz      3f                      # ZF: s ended without a match
    add     rdi, 16
    jmp     1b
2:  lea     rax, [rdi + rcx]
    ret
3:  xor     eax, eax
    ret

# size_t span_alnum(const char *s): length of the leading run of [0-9A-Za-z]
    .globl span_alnum
span_alnum:
    movdqa  xmm1, [rip + alnum_ranges]
    mov     rax, rdi
1:  movdqu  xmm2, [rax]
    pcmpistri xmm1, xmm2, NEG_RANGES   # first byte NOT in any range
    jc      2f
    add     rax, 16
    jmp     1b
2:  add     rax, rcx
    sub     rax, rdi
    ret

    .section .rodata
    .p2align 4
alnum_ranges: .ascii "09AZaz"           # pairs of inclusive bounds; NUL ends the list
              .fill 10, 1, 0
    .section .note.GNU-stack,"",@progbits
```

```c
// file: sse42str_main.c
#include <stdio.h>
#include <string.h>
size_t strlen42(const char *), span_alnum(const char *);
const char *strpbrk42(const char *, const char *);
int main(void) {
    static char buf[256];                       /* zero padded: safe to over-read */
    strcpy(buf + 3, "The SSE4.2 string instructions, 2008 vintage!");
    const char *s = buf + 3;                    /* not aligned on purpose */
    printf("strlen42 = %zu (strlen %zu)\n", strlen42(s), strlen(s));
    static char set[16] = ",.!";
    const char *p = strpbrk42(s, set);
    printf("strpbrk42 -> \"%s\"\n", p ? p : "(null)");
    printf("span_alnum(\"%s\") = %zu\n", "abc123XYZ_rest", span_alnum("abc123XYZ_rest\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0"));
}
```

```console
$ gcc -O2 sse42str_main.c sse42str.S -o sse42str && ./sse42str
strlen42 = 45 (strlen 45)
strpbrk42 -> ".2 string instructions, 2008 vintage!"
span_alnum("abc123XYZ_rest") = 9
```

`strpbrk42` and `span_alnum` use unaligned loads and therefore rely on padded buffers (which the demo provides); a production version aligns first like `strlen42`, or checks whether the 16-byte load would cross a page boundary.

---

## 12. Worked examples with SSE

These are the same routines as the ARM64 guide's NEON library, with the same inputs and therefore the same outputs. All are written for baseline SSE2 except `rgb_to_gray` (SSSE3) and are called from one C test program.

### 12.1 Vector add

8 floats per iteration (two registers), then a scalar tail, like the NEON version's `ldp q0, q1`.

### 12.2 Dot product

Floating-point addition has a **latency** of 4 cycles on this CPU, but two additions can *start* every cycle. A loop with one accumulator waits for each addition to finish before the next can start; four independent accumulators keep the adder busy. They are combined once, after the loop. (This changes the order of the additions, so the result can differ from a sequential sum in the last bits; that is why compilers do it only with `-ffast-math` or `-fassociative-math`.)

### 12.3 `strlen` with SSE2

The standard technique, used by glibc's SSE2 `strlen`: align the pointer **down** to 16, compare that whole block with zero, and shift away the mask bits that belong to bytes *before* the string. After that, every load is aligned. An aligned 16-byte load never crosses a page boundary, so it never touches an unmapped page, even though it reads bytes past the terminator.

### 12.4 `memchr` with SSE2

Like `strlen`, but the search is bounded by a length, the target byte is broadcast with `punpcklbw`/`pshuflw`/`pshufd` (pure SSE2), and the last partial block is masked with the remaining length.

### 12.5 Byte histogram

A histogram is a **scatter** (each byte increments a counter chosen by its value), which SIMD does badly: x86 has no conflict-free vector scatter-increment before AVX-512 (`vpconflictd`), and even with it the gains are small. The fast scalar technique is to keep **four sub-histograms** and rotate between them, so that consecutive equal bytes do not create a chain of store-to-load dependencies on the same counter, then merge the four tables with SIMD at the end.

### 12.6 RGB to gray

`gray = (77 R + 150 G + 29 B) >> 8` for 16 pixels at a time. NEON has `ld3`, which loads 48 bytes and de-interleaves them into three registers. x86 has no such load; instead, three `pshufb` per channel pull the R (or G, or B) bytes out of the three loaded registers and `por` combines them. Then the bytes are widened to 16 bits, multiplied with `pmullw`, added, shifted and packed back with `packuswb`. (`pmaddubsw` would be faster, but it multiplies by *signed* bytes, and 150 does not fit in a signed byte.)

### 12.7 4×4 matrix multiply

Row `r` of `C = A × B` is `A[r][0]·B[0] + A[r][1]·B[1] + A[r][2]·B[2] + A[r][3]·B[3]`, where `B[k]` is row `k`. So: broadcast each element of `A`'s row (`pshufd` with 0x00, 0x55, 0xaa, 0xff) and multiply-add the rows of `B`. NEON's `fmla` "by element" does the broadcast inside the instruction.

```asm
// file: sse_lib.S
    .intel_syntax noprefix
    .text

# void vadd_f32(float *dst, const float *a, const float *b, size_t n)
    .globl vadd_f32
vadd_f32:
    cmp     rcx, 8
    jb      2f
1:  movups  xmm0, [rsi]
    movups  xmm1, [rsi + 16]
    movups  xmm2, [rdx]
    movups  xmm3, [rdx + 16]
    addps   xmm0, xmm2
    addps   xmm1, xmm3
    movups  [rdi], xmm0
    movups  [rdi + 16], xmm1
    add     rsi, 32
    add     rdx, 32
    add     rdi, 32
    sub     rcx, 8
    cmp     rcx, 8
    jae     1b
2:  test    rcx, rcx                # scalar tail
    jz      4f
3:  movss   xmm0, [rsi]
    addss   xmm0, [rdx]
    movss   [rdi], xmm0
    add     rsi, 4
    add     rdx, 4
    add     rdi, 4
    dec     rcx
    jnz     3b
4:  ret

# float dot_f32(const float *a, const float *b, size_t n): any n
    .globl dot_f32
dot_f32:
    xorps   xmm0, xmm0              # four accumulators
    xorps   xmm1, xmm1
    xorps   xmm2, xmm2
    xorps   xmm3, xmm3
    cmp     rdx, 16
    jb      2f
1:  movups  xmm4, [rdi]
    movups  xmm5, [rdi + 16]
    movups  xmm6, [rdi + 32]
    movups  xmm7, [rdi + 48]
    movups  xmm8, [rsi]
    movups  xmm9, [rsi + 16]
    movups  xmm10, [rsi + 32]
    movups  xmm11, [rsi + 48]
    mulps   xmm4, xmm8
    mulps   xmm5, xmm9
    mulps   xmm6, xmm10
    mulps   xmm7, xmm11
    addps   xmm0, xmm4
    addps   xmm1, xmm5
    addps   xmm2, xmm6
    addps   xmm3, xmm7
    add     rdi, 64
    add     rsi, 64
    sub     rdx, 16
    cmp     rdx, 16
    jae     1b
2:  addps   xmm0, xmm1              # combine the accumulators
    addps   xmm2, xmm3
    addps   xmm0, xmm2
    movhlps xmm1, xmm0              # horizontal sum of 4 lanes
    addps   xmm0, xmm1
    movaps  xmm1, xmm0
    shufps  xmm1, xmm1, 0x55        # lane 1 (SSE2 only: no movshdup)
    addss   xmm0, xmm1
    test    rdx, rdx                # scalar tail
    jz      4f
3:  movss   xmm1, [rdi]
    mulss   xmm1, [rsi]
    addss   xmm0, xmm1
    add     rdi, 4
    add     rsi, 4
    dec     rdx
    jnz     3b
4:  ret

# size_t strlen_sse2(const char *s)
    .globl strlen_sse2
strlen_sse2:
    mov     rax, rdi
    and     rax, -16                # align down: this load cannot cross a page
    mov     ecx, edi
    and     ecx, 15                 # how many bytes before the string start
    pxor    xmm0, xmm0
    movdqa  xmm1, [rax]
    pcmpeqb xmm1, xmm0
    pmovmskb edx, xmm1
    shr     edx, cl                 # drop the bits of bytes before s
    test    edx, edx
    jnz     2f                      # NUL found in the first block
1:  add     rax, 16
    movdqa  xmm1, [rax]
    pcmpeqb xmm1, xmm0
    pmovmskb edx, xmm1
    test    edx, edx
    jz      1b
    bsf     edx, edx                # index of the first NUL in the block
    add     rax, rdx
    sub     rax, rdi
    ret
2:  bsf     eax, edx                # relative to s already (we shifted)
    ret

# const void *memchr_sse2(const void *p, int c, size_t n)
    .globl memchr_sse2
memchr_sse2:
    movd    xmm1, esi
    punpcklbw xmm1, xmm1            # c c
    pshuflw xmm1, xmm1, 0           # c c c c c c c c (low 8)
    pshufd  xmm1, xmm1, 0           # all 16 bytes = c
    test    rdx, rdx
    jz      .Lnone
.Lloop:
    movdqu  xmm0, [rdi]             # (reads up to 15 bytes past p+n: see note)
    pcmpeqb xmm0, xmm1
    pmovmskb eax, xmm0
    cmp     rdx, 16
    jae     1f
    mov     ecx, edx                # last partial block: keep only n bits
    mov     r8d, 1
    shl     r8d, cl
    dec     r8d
    and     eax, r8d
1:  test    eax, eax
    jnz     .Lfound
    add     rdi, 16
    sub     rdx, 16
    ja      .Lloop
.Lnone:
    xor     eax, eax
    ret
.Lfound:
    bsf     eax, eax
    add     rax, rdi
    ret

# void histogram(uint32_t h[256], const uint8_t *p, size_t n)
    .globl histogram
histogram:
    push    rbx
    sub     rsp, 4096               # 4 sub-histograms of 256 x 4 bytes
    mov     r8, rdi
    mov     rdi, rsp                # zero them with rep stosq
    mov     rbx, rsi
    mov     ecx, 512
    xor     eax, eax
    rep stosq
    mov     rsi, rbx
1:  cmp     rdx, 4
    jb      2f
    movzx   eax, byte ptr [rsi]
    movzx   ecx, byte ptr [rsi + 1]
    movzx   r9d, byte ptr [rsi + 2]
    movzx   r10d, byte ptr [rsi + 3]
    inc     dword ptr [rsp + rax*4]
    inc     dword ptr [rsp + rcx*4 + 1024]
    inc     dword ptr [rsp + r9*4 + 2048]
    inc     dword ptr [rsp + r10*4 + 3072]
    add     rsi, 4
    sub     rdx, 4
    jmp     1b
2:  test    rdx, rdx
    jz      3f
    movzx   eax, byte ptr [rsi]
    inc     dword ptr [rsp + rax*4]
    inc     rsi
    dec     rdx
    jmp     2b
3:  xor     eax, eax                # merge: h[i] = t0[i] + t1[i] + t2[i] + t3[i]
4:  movdqu  xmm0, [rsp + rax]
    movdqu  xmm1, [rsp + rax + 1024]
    paddd   xmm0, [rsp + rax + 2048] # aligned: rsp and rax are multiples of 16
    paddd   xmm1, [rsp + rax + 3072]
    paddd   xmm0, xmm1
    movdqu  [r8 + rax], xmm0
    add     rax, 16
    cmp     rax, 1024
    jb      4b
    add     rsp, 4096
    pop     rbx
    ret

# void rgb_to_gray(uint8_t *gray, const uint8_t *rgb, size_t npix): npix % 16 == 0
    .globl rgb_to_gray
rgb_to_gray:
    pxor    xmm15, xmm15
    movdqa  xmm12, [rip + w77]
    movdqa  xmm13, [rip + w150]
    movdqa  xmm14, [rip + w29]
    test    rdx, rdx
    jz      2f
1:  movdqu  xmm0, [rsi]             # bytes  0..15 of 48
    movdqu  xmm1, [rsi + 16]        # bytes 16..31
    movdqu  xmm2, [rsi + 32]        # bytes 32..47
    # gather the 16 R bytes
    movdqa  xmm3, xmm0
    pshufb  xmm3, [rip + r0]
    movdqa  xmm4, xmm1
    pshufb  xmm4, [rip + r1]
    por     xmm3, xmm4
    movdqa  xmm4, xmm2
    pshufb  xmm4, [rip + r2]
    por     xmm3, xmm4              # xmm3 = R0..R15
    # the 16 G bytes
    movdqa  xmm4, xmm0
    pshufb  xmm4, [rip + g0]
    movdqa  xmm5, xmm1
    pshufb  xmm5, [rip + g1]
    por     xmm4, xmm5
    movdqa  xmm5, xmm2
    pshufb  xmm5, [rip + g2]
    por     xmm4, xmm5              # xmm4 = G0..G15
    # the 16 B bytes
    movdqa  xmm5, xmm0
    pshufb  xmm5, [rip + b0]
    movdqa  xmm6, xmm1
    pshufb  xmm6, [rip + b1]
    por     xmm5, xmm6
    movdqa  xmm6, xmm2
    pshufb  xmm6, [rip + b2]
    por     xmm5, xmm6              # xmm5 = B0..B15
    # low 8 pixels: widen to 16 bits, weighted sum, >> 8
    movdqa  xmm6, xmm3
    punpcklbw xmm6, xmm15
    pmullw  xmm6, xmm12
    movdqa  xmm7, xmm4
    punpcklbw xmm7, xmm15
    pmullw  xmm7, xmm13
    paddw   xmm6, xmm7
    movdqa  xmm7, xmm5
    punpcklbw xmm7, xmm15
    pmullw  xmm7, xmm14
    paddw   xmm6, xmm7              # max 256*255 = 65280: fits in 16 bits
    psrlw   xmm6, 8
    # high 8 pixels
    punpckhbw xmm3, xmm15
    pmullw  xmm3, xmm12
    punpckhbw xmm4, xmm15
    pmullw  xmm4, xmm13
    paddw   xmm3, xmm4
    punpckhbw xmm5, xmm15
    pmullw  xmm5, xmm14
    paddw   xmm3, xmm5
    psrlw   xmm3, 8
    packuswb xmm6, xmm3             # 16 gray bytes
    movdqu  [rdi], xmm6
    add     rsi, 48
    add     rdi, 16
    sub     rdx, 16
    jnz     1b
2:  ret

# void mat4_mul(float c[16], const float a[16], const float b[16]): row-major
    .globl mat4_mul
mat4_mul:
    movups  xmm4, [rdx]             # B rows
    movups  xmm5, [rdx + 16]
    movups  xmm6, [rdx + 32]
    movups  xmm7, [rdx + 48]
    .irp off, 0, 16, 32, 48
    movups  xmm0, [rsi + \off]      # A row
    pshufd  xmm1, xmm0, 0x00        # A[r][0] in all lanes
    mulps   xmm1, xmm4
    pshufd  xmm2, xmm0, 0x55        # A[r][1]
    mulps   xmm2, xmm5
    addps   xmm1, xmm2
    pshufd  xmm2, xmm0, 0xaa        # A[r][2]
    mulps   xmm2, xmm6
    addps   xmm1, xmm2
    pshufd  xmm2, xmm0, 0xff        # A[r][3]
    mulps   xmm2, xmm7
    addps   xmm1, xmm2
    movups  [rdi + \off], xmm1
    .endr
    ret

    .section .rodata
    .p2align 4
    .equ Z, 0x80                    # pshufb: 0x80 = write a zero byte
r0: .byte 0, 3, 6, 9, 12, 15, Z, Z, Z, Z, Z, Z, Z, Z, Z, Z
r1: .byte Z, Z, Z, Z, Z, Z, 2, 5, 8, 11, 14, Z, Z, Z, Z, Z
r2: .byte Z, Z, Z, Z, Z, Z, Z, Z, Z, Z, Z, 1, 4, 7, 10, 13
g0: .byte 1, 4, 7, 10, 13, Z, Z, Z, Z, Z, Z, Z, Z, Z, Z, Z
g1: .byte Z, Z, Z, Z, Z, 0, 3, 6, 9, 12, 15, Z, Z, Z, Z, Z
g2: .byte Z, Z, Z, Z, Z, Z, Z, Z, Z, Z, Z, 2, 5, 8, 11, 14
b0: .byte 2, 5, 8, 11, 14, Z, Z, Z, Z, Z, Z, Z, Z, Z, Z, Z
b1: .byte Z, Z, Z, Z, Z, 1, 4, 7, 10, 13, Z, Z, Z, Z, Z, Z
b2: .byte Z, Z, Z, Z, Z, Z, Z, Z, Z, Z, 0, 3, 6, 9, 12, 15
w77:  .fill 8, 2, 77
w150: .fill 8, 2, 150
w29:  .fill 8, 2, 29
    .section .note.GNU-stack,"",@progbits
```

> **Reading past the end.** `memchr_sse2` loads a full 16 bytes even when fewer remain, which is fine for the test (the buffers are large) but can fault if the object ends right before an unmapped page. Production code (glibc) either aligns the pointer like `strlen_sse2` does, or checks whether `(p & 4095) > 4096 - 16` before an unaligned load. The same holds for every SIMD routine that over-reads.

The test program checks every routine against a plain C reference, and uses the same inputs as the ARM64 guide:

```c
// file: sse_main.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
void vadd_f32(float *, const float *, const float *, size_t);
float dot_f32(const float *, const float *, size_t);
size_t strlen_sse2(const char *);
const void *memchr_sse2(const void *, int, size_t);
void histogram(uint32_t *, const uint8_t *, size_t);
void rgb_to_gray(uint8_t *, const uint8_t *, size_t);
void mat4_mul(float *, const float *, const float *);

int main(void) {
    float a[11], b[11], c[11];
    for (int i = 0; i < 11; i++) { a[i] = i; b[i] = 100 * i; }
    vadd_f32(c, a, b, 11);
    printf("vadd:  %g %g ... %g\n", c[0], c[1], c[10]);
    printf("dot:   %g\n", dot_f32(a, b, 8));

    static char page[4096 * 2] __attribute__((aligned(4096)));
    int ok = 1;
    for (int start = 0; start < 40; start++)           /* every alignment */
        for (int len = 0; len < 70; len++) {
            memset(page, 'x', sizeof page);
            page[start + len] = 0;
            ok &= strlen_sse2(page + start) == (size_t)len;
        }
    printf("strlen_sse2: %s for 40 alignments x 70 lengths\n", ok ? "all correct" : "MISMATCH");

    const char *text = "the quick brown fox jumps over the lazy dog, then the end";
    size_t len = strlen(text);
    const char *hit = memchr_sse2(text, 'z', len);
    printf("memchr 'z': offset %td, 'Q': %p\n", hit - text, memchr_sse2(text, 'Q', len));
    printf("memchr 'd' in the first 40 bytes: %p, in the first 41: offset %td\n",
           memchr_sse2(text, 'd', 40), (const char *)memchr_sse2(text, 'd', 41) - text);

    uint32_t h[256];
    histogram(h, (const uint8_t *)text, len);
    printf("histogram: ' ' %u, 'e' %u, 'o' %u, 'z' %u, total %u\n", h[' '], h['e'], h['o'], h['z'],
           ({ uint32_t t = 0; for (int i = 0; i < 256; i++) t += h[i]; t; }));

    uint8_t rgb[48], gray[16];
    for (int i = 0; i < 16; i++) { rgb[3*i] = 255; rgb[3*i+1] = i * 16; rgb[3*i+2] = 0; }
    rgb_to_gray(gray, rgb, 16);
    printf("gray:  %u %u %u %u\n", gray[0], gray[1], gray[8], gray[15]);

    float ma[16], mb[16], mc[16], ref[16];
    for (int i = 0; i < 16; i++) { ma[i] = i + 1; mb[i] = (i % 5) - 2; }
    for (int r = 0; r < 4; r++)
        for (int col = 0; col < 4; col++) {
            float s = 0;
            for (int k = 0; k < 4; k++) s += ma[4*r + k] * mb[4*k + col];
            ref[4*r + col] = s;
        }
    mat4_mul(mc, ma, mb);
    ok = 1;
    for (int i = 0; i < 16; i++) ok &= mc[i] == ref[i];
    for (int r = 0; r < 4; r++)
        printf("%6g %6g %6g %6g\n", mc[4*r], mc[4*r+1], mc[4*r+2], mc[4*r+3]);
    printf("matches scalar reference: %s\n", ok ? "yes" : "no");
}
```

```console
$ gcc -O2 sse_main.c sse_lib.S -o sse_lib && ./sse_lib
vadd:  0 101 ... 1010
dot:   14000
strlen_sse2: all correct for 40 alignments x 70 lengths
memchr 'z': offset 37, 'Q': (nil)
memchr 'd' in the first 40 bytes: (nil), in the first 41: offset 40
histogram: ' ' 11, 'e' 6, 'o' 4, 'z' 1, total 57
gray:  76 86 151 217
     5      5      0    -10
     9      5     -4    -18
    13      5     -8    -26
    17      5    -12    -34
matches scalar reference: yes
```

The first `d` of the text is at offset 40, so a search limited to 40 bytes must fail and one limited to 41 must find it: that checks the masking of the last partial block. `vadd`, `dot`, `gray` and the matrix are identical to the ARM64 NEON results. The `strlen_sse2` test places strings at 40 different alignments with 70 lengths each, including strings that end right at a 16-byte boundary, which is where off-by-one bugs in the mask shifting would show up.

### 12.8 The dot product in NASM

The same function in NASM syntax, for readers who prefer it. In NASM, the operand size of memory operands is written `oword` (16 bytes) or `yword` (32 bytes) when it cannot be inferred, and `default rel` makes `[label]` RIP-relative:

```nasm
; file: dot_nasm.asm
        default rel
        section .text
        global  dot_nasm:function
; float dot_nasm(const float *a, const float *b, size_t n): n % 4 == 0
dot_nasm:
        xorps   xmm0, xmm0
        test    rdx, rdx
        jz      .done
.loop:  movups  xmm1, [rdi]
        movups  xmm2, [rsi]
        mulps   xmm1, xmm2
        addps   xmm0, xmm1
        add     rdi, 16
        add     rsi, 16
        sub     rdx, 4
        jnz     .loop
.done:  movhlps xmm1, xmm0
        addps   xmm0, xmm1
        movaps  xmm1, xmm0
        shufps  xmm1, xmm1, 0x55
        addss   xmm0, xmm1
        ret
        section .note.GNU-stack noalloc noexec nowrite progbits
```

```c
// file: dot_nasm_main.c
#include <stdio.h>
float dot_nasm(const float *, const float *, unsigned long);
int main(void) {
    float a[8], b[8];
    for (int i = 0; i < 8; i++) { a[i] = i; b[i] = 100 * i; }
    printf("dot_nasm: %g\n", dot_nasm(a, b, 8));
}
```

```console
$ nasm -f elf64 dot_nasm.asm -o dot_nasm.o && gcc -O2 dot_nasm_main.c dot_nasm.o -o dot_nasm && ./dot_nasm
dot_nasm: 14000
```

---

## 13. AVX and AVX2

**AVX** (2011, Sandy Bridge) doubled the registers to 256 bits (`ymm0`–`ymm15`) for floating point, and introduced the **VEX** encoding with **three operands**. **AVX2** (2013, Haswell) extended 256-bit operations to integers and added gathers, variable shifts and full permutes. **FMA3** (also Haswell) added fused multiply-add. **F16C** (Ivy Bridge) converts half-precision floats. Together they are the `x86-64-v3` level.

### 13.1 The VEX encoding

Every SSE instruction has a VEX-encoded version with a `v` prefix: `addps xmm1, xmm2` becomes `vaddps xmm1, xmm2, xmm3`. The VEX prefix (2 bytes starting with `C5`, or 3 bytes starting with `C4`) replaces the old `66`/`F2`/`F3` and `0F` escape bytes and the REX prefix, and it carries:

- **vvvv**: a third register operand (stored inverted), giving **non-destructive** three-operand forms `dst = src1 op src2`;
- **L**: vector length, 0 = 128 bits, 1 = 256 bits;
- **R, X, B** (inverted) and **W**: what REX used to provide;
- **mmmmm** and **pp**: which opcode map and which implied prefix.

```asm
// file: vex.S
    .intel_syntax noprefix
    .text
    addps   xmm1, xmm2              # legacy SSE: 0F 58 /r
    vaddps  xmm1, xmm2, xmm3        # VEX.128, 2-byte prefix C5
    vaddps  ymm1, ymm2, ymm3        # VEX.256: only the L bit differs
    vaddps  ymm9, ymm10, [r11]      # needs VEX.R/B for registers 8-15: 3-byte C4 prefix
    vaddpd  ymm1, ymm2, ymm3        # pp = 66: packed double
    vfmadd231ps ymm1, ymm2, ymm3    # FMA: map 0F38, 3-byte prefix
    vpaddd  ymm1, ymm2, ymm3        # AVX2 integer
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c vex.S -o vex.o && objdump -d -Mintel vex.o | tail -n +8
   0:	0f 58 ca             	addps  xmm1,xmm2
   3:	c5 e8 58 cb          	vaddps xmm1,xmm2,xmm3
   7:	c5 ec 58 cb          	vaddps ymm1,ymm2,ymm3
   b:	c4 41 2c 58 0b       	vaddps ymm9,ymm10,YMMWORD PTR [r11]
  10:	c5 ed 58 cb          	vaddpd ymm1,ymm2,ymm3
  14:	c4 e2 6d b8 cb       	vfmadd231ps ymm1,ymm2,ymm3
  19:	c5 ed fe cb          	vpaddd ymm1,ymm2,ymm3
```

Rules that follow from VEX:

- A VEX instruction that writes an `xmm` register **zeroes bits 128–511** of the full register. A legacy SSE instruction **keeps** them.
- VEX memory operands need no alignment, except for the explicit aligned moves (`vmovaps`, `vmovapd`, `vmovdqa`, `vmovntps`), which need 16-byte alignment for `xmm` and **32-byte** alignment for `ymm`.
- Inside one function, do not mix VEX and legacy SSE instructions (next sections). With `-mavx`, the compiler encodes *all* SSE operations with VEX.

### 13.2 256-bit registers are two 128-bit lanes

Most AVX/AVX2 instructions treat a `ymm` register as **two independent 128-bit lanes**. `vpshufb`, `vpunpcklbw`, `vpalignr`, `vshufps`, `vhaddps`, `vpackuswb` and the byte shifts `vpslldq`/`vpsrldq` all work *within* each lane; nothing moves from the low lane to the high lane. That is the most common surprise when porting SSE code to AVX2.

Instructions that **cross lanes**:

| Instruction | Does |
|---|---|
| `vperm2f128` / `vperm2i128 y, y, y/m, imm` | choose each 128-bit half from two sources (or zero) |
| `vpermq` / `vpermpd y, y/m, imm` (AVX2) | any permutation of the four 64-bit elements |
| `vpermd` / `vpermps y, yidx, y/m` (AVX2) | any permutation of the eight 32-bit elements, indices in a register |
| `vextractf128` / `vextracti128 x/m, y, imm` | copy one 128-bit half out |
| `vinsertf128` / `vinserti128 y, y, x/m, imm` | replace one half |
| `vbroadcastss`, `vbroadcastsd`, `vpbroadcastb/w/d/q` (AVX2), `vbroadcastf128` | copy one element (or 128 bits) to every position |
| `vpmovzx*`, `vpmovsx*` (AVX2) with `ymm` destination | widen from an `xmm` source |

Lane-crossing instructions have a latency of 3 cycles on Intel (in-lane shuffles: 1), so algorithms try to stay in lanes and fix the order once at the end.

```asm
// file: lanes.S
    .intel_syntax noprefix
    .text
# void rev8_inlane(int32_t d[8], const int32_t s[8]): vpshufd only reverses within lanes
    .globl rev8_inlane
rev8_inlane:
    vpshufd ymm0, [rsi], 0x1b
    vmovdqu [rdi], ymm0
    vzeroupper
    ret
# void rev8(int32_t d[8], const int32_t s[8]): vpermd crosses lanes
    .globl rev8
rev8:
    vmovdqu ymm1, [rip + rev_idx]
    vpermd  ymm0, ymm1, [rsi]       # d[i] = s[idx[i]]
    vmovdqu [rdi], ymm0
    vzeroupper
    ret
# void swap_halves(int32_t d[8], const int32_t s[8])
    .globl swap_halves
swap_halves:
    vmovdqu ymm0, [rsi]
    vperm2i128 ymm0, ymm0, ymm0, 0x01   # low half <- src high, high half <- src low
    vmovdqu [rdi], ymm0
    vzeroupper
    ret
# void bcast(int32_t d[8], int32_t x)
    .globl bcast
bcast:
    vmovd   xmm0, esi
    vpbroadcastd ymm0, xmm0
    vmovdqu [rdi], ymm0
    vzeroupper
    ret
    .section .rodata
    .p2align 5
rev_idx: .long 7, 6, 5, 4, 3, 2, 1, 0
    .section .note.GNU-stack,"",@progbits
```

```c
// file: lanes_main.c
#include <stdio.h>
#include <stdint.h>
void rev8_inlane(int32_t *, const int32_t *), rev8(int32_t *, const int32_t *),
     swap_halves(int32_t *, const int32_t *), bcast(int32_t *, int32_t);
static void show(const char *n, const int32_t *d) {
    printf("%-12s", n);
    for (int i = 0; i < 8; i++) printf(" %d", d[i]);
    printf("\n");
}
int main(void) {
    int32_t s[8] = {0, 1, 2, 3, 4, 5, 6, 7}, d[8];
    rev8_inlane(d, s); show("rev8_inlane", d);
    rev8(d, s);        show("rev8", d);
    swap_halves(d, s); show("swap_halves", d);
    bcast(d, 42);      show("bcast", d);
}
```

```console
$ gcc -O2 lanes_main.c lanes.S -o lanes && ./lanes
rev8_inlane  3 2 1 0 7 6 5 4
rev8         7 6 5 4 3 2 1 0
swap_halves  4 5 6 7 0 1 2 3
bcast        42 42 42 42 42 42 42 42
```

### 13.3 AVX2 integer additions

Besides widening every SSE integer instruction to 256 bits, AVX2 added:

- **Variable shifts**: `vpsllvd`, `vpsrlvd`, `vpsravd`, `vpsllvq`, `vpsrlvq`: each lane shifted by its own count.
- **Gathers**: `vpgatherdd`, `vgatherdps` and friends ([section 13.6](#136-gathers)).
- **Masked loads/stores** for integers: `vpmaskmovd`, `vpmaskmovq` ([section 13.7](#137-masked-loads-and-stores)).
- **Broadcasts from registers**: `vpbroadcastb/w/d/q`.
- `vpblendd` (blend 32-bit lanes by an immediate).

### 13.4 `vzeroupper` and transition penalties

When a VEX instruction writes a `ymm` register, the upper halves of the vector registers become "dirty". If **legacy SSE** code runs while they are dirty, the CPU must preserve those upper halves for every SSE instruction:

- On Sandy Bridge through Broadwell, each transition between dirty-AVX and SSE code costs a state save/restore of about **70 cycles**.
- On Skylake and later (including this Coffee Lake), there is no big transition, but every SSE instruction gets a **false dependency** on the old value of its destination register (it must merge the preserved upper bits), which can serialize otherwise independent instructions.
- On some CPUs a dirty upper state also keeps the core at a lower turbo frequency.

The fix is the instruction **`vzeroupper`**, which zeroes bits 128 and up of all vector registers. The rule: **execute `vzeroupper` before returning from, or calling out of, any function that used `ymm`/`zmm` registers**, unless you know the other side is VEX-encoded too. Compilers insert it automatically; in hand-written assembly it is your job. (`vzeroall` zeroes the registers completely.)

The demo measures a loop of independent legacy `sqrtps` instructions, first with clean upper state, then after a function that leaves `ymm` registers dirty. The minimum of several runs is taken to reduce noise:

```asm
// file: vzu.S
    .intel_syntax noprefix
    .text
    .globl dirty_upper              # writes ymm registers and returns WITHOUT vzeroupper
dirty_upper:
    vxorps  ymm0, ymm0, ymm0
    vaddps  ymm1, ymm0, ymm0
    vaddps  ymm3, ymm0, ymm0
    vaddps  ymm4, ymm0, ymm0
    vaddps  ymm5, ymm0, ymm0
    ret
    .globl clean_upper
clean_upper:
    vzeroupper
    ret
# unsigned long sse_loop(long n): returns elapsed TSC ticks
    .globl sse_loop
sse_loop:
    rdtsc
    shl     rdx, 32
    or      rax, rdx
    mov     r8, rax
    xorps   xmm2, xmm2
1:  sqrtps  xmm1, xmm2              # four independent instructions per iteration:
    sqrtps  xmm3, xmm2              # they only read xmm2 ...
    sqrtps  xmm4, xmm2              # ... unless the upper halves are dirty: then
    sqrtps  xmm5, xmm2              # each one also depends on its old destination
    dec     rdi
    jnz     1b
    rdtsc
    shl     rdx, 32
    or      rax, rdx
    sub     rax, r8
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: vzu_main.c
#include <stdio.h>
void dirty_upper(void), clean_upper(void);
unsigned long sse_loop(long);
int main(void) {
    unsigned long clean = -1, dirty = -1;
    for (int k = 0; k < 7; k++) {
        clean_upper(); unsigned long c = sse_loop(5000000);
        dirty_upper(); unsigned long d = sse_loop(5000000);
        clean_upper();
        if (c < clean) clean = c;
        if (d < dirty) dirty = d;
    }
    printf("clean: %lu ticks, dirty: %lu ticks, dirty/clean = %.1f\n", clean, dirty, (double)dirty / clean);
    printf("dirty upper state at least 1.5x slower: %s\n", dirty > 1.5 * clean ? "yes" : "no");
}
```

```console
$ gcc -O2 vzu_main.c vzu.S -o vzu && ./vzu
clean: <any> ticks, dirty: <any> ticks, dirty/clean = <any>
dirty upper state at least 1.5x slower: yes
```

On the test machine the dirty version took about twice as long: the four `sqrtps` per iteration became a dependent chain through the preserved upper halves. One missing `vzeroupper` in a library function can slow down unrelated SSE code in its callers this way, and the effect is invisible in the source.

### 13.5 FMA: fused multiply-add

FMA3 computes `a * b + c` with **one rounding** instead of two, in one instruction (latency 4, two per cycle on this CPU). The three-digit suffix names which operands are multiplied and which is added, in the order (operand 1, 2, 3):

| Instruction | Computes | Typical use |
|---|---|---|
| `vfmadd132ps a, b, c` | `a = a * c + b` | `a` is a multiplier that may be overwritten |
| `vfmadd213ps a, b, c` | `a = b * a + c` | Horner's rule: `acc = acc * x + coef` |
| `vfmadd231ps a, b, c` | `a = b * c + a` | accumulate: `sum += x * y` |

Variants: `vfmsub…` (`a*b − c`), `vfnmadd…` (`−(a*b) + c`), `vfnmsub…`, `vfmaddsub…`/`vfmsubadd…` (alternating), each in `ps`, `pd`, `ss`, `sd`. AMD's older FMA4 (four operands) is gone from current CPUs.

The single rounding makes FMA *more accurate*, and it also makes results **different** from separate multiply and add. That can surprise you when an `-O2 -march=native` build gives different numbers than a generic build (GCC contracts `a*b+c` into FMA by default when FMA is enabled: `-ffp-contract=fast` is the default for GNU C). The demo computes `x*x − 1` for `x = 1 + 2⁻²⁷`, where the exact result `2⁻²⁶ + 2⁻⁵⁴` needs more bits than a double has before the subtraction:

```asm
// file: fma.S
    .intel_syntax noprefix
    .text
    .globl mul_then_sub             # double mul_then_sub(double x, double c): x*x - c, two roundings
mul_then_sub:
    vmulsd  xmm0, xmm0, xmm0
    vsubsd  xmm0, xmm0, xmm1
    ret
    .globl fused                    # double fused(double x, double c): one rounding
fused:
    vfmsub213sd xmm0, xmm0, xmm1    # xmm0 = xmm0 * xmm0 - xmm1
    ret
    .globl horner_fma               # double horner_fma(double x): 2x^3 - 3x^2 + 4x - 5
horner_fma:
    vmovsd  xmm1, [rip + c3]
    vfmadd213sd xmm1, xmm0, [rip + c2]  # 2x - 3
    vfmadd213sd xmm1, xmm0, [rip + c1]  # (2x - 3)x + 4
    vfmadd213sd xmm1, xmm0, [rip + c0]  # ((2x - 3)x + 4)x - 5
    vmovapd xmm0, xmm1
    ret
    .section .rodata
    .p2align 3
c3: .double 2.0
c2: .double -3.0
c1: .double 4.0
c0: .double -5.0
    .section .note.GNU-stack,"",@progbits
```

```c
// file: fma_main.c
#include <stdio.h>
#include <math.h>
double mul_then_sub(double, double), fused(double, double), horner_fma(double);
int main(void) {
    double x = 1 + 0x1p-27;
    printf("x*x - 1, mul then sub: %a\n", mul_then_sub(x, 1));
    printf("x*x - 1, fused:        %a\n", fused(x, 1));
    printf("exact:                 0x1.0000001p-26\n");
    printf("horner_fma(1.5) = %g\n", horner_fma(1.5));
}
```

```console
$ gcc -O2 fma_main.c fma.S -o fma && ./fma
x*x - 1, mul then sub: 0x1p-26
x*x - 1, fused:        0x1.0000001p-26
exact:                 0x1.0000001p-26
horner_fma(1.5) = 1
```

(The "exact" line is a constant in the program, written in hexadecimal floating-point notation: 2⁻²⁶ · (1 + 2⁻²⁸), and 2⁻²⁸ is `0x0.0000001` in hexadecimal.) The separate multiply rounded away the `2⁻⁵⁴` term; FMA kept it. This property is what makes FMA the basis of accurate algorithms such as error-free transformations (`TwoProduct`) and correctly rounded math libraries.

### 13.6 Gathers

A **gather** loads each lane from its own address: `vpgatherdd ymm1, [rbase + ymm_index*4], ymm_mask` loads `ymm1[i] = [rbase + index[i]*4]` for every lane whose mask sign bit is set. It is a vectorized table lookup.

Rules (they cause `#UD`, an invalid-opcode crash, if broken): the destination, index and mask registers must all be **different**. The mask is **consumed**: every lane is cleared as it completes, so you must reload it before the next gather. Lanes whose mask bit is 0 keep their old destination value and are not accessed (so they cannot fault).

Gathers are convenient but not fast on Intel cores before Ice Lake (on Coffee Lake, an 8-element `vpgatherdd` costs about as much as 8 scalar loads plus overhead); after the Gather Data Sampling (GDS, "Downfall") security fix of 2023, microcode made them several times slower again on affected CPUs (Skylake through Tiger Lake). Benchmark before relying on them.

```asm
// file: gather.S
    .intel_syntax noprefix
    .text
# void lookup8(int32_t d[8], const int32_t *table, const int32_t idx[8])
    .globl lookup8
lookup8:
    vmovdqu ymm1, [rdx]             # indices
    vpcmpeqd ymm2, ymm2, ymm2       # mask: all lanes active
    vpxor   ymm0, ymm0, ymm0
    vpgatherdd ymm0, [rsi + ymm1*4], ymm2
    vmovdqu [rdi], ymm0
    vzeroupper
    ret
# void lookup8_masked(int32_t d[8], const int32_t *table, const int32_t idx[8])
# lanes with a negative index are skipped (keep -1) and never read memory
    .globl lookup8_masked
lookup8_masked:
    vmovdqu ymm1, [rdx]
    vpxor   ymm3, ymm3, ymm3
    vpcmpgtd ymm2, ymm3, ymm1       # mask = idx < 0
    vpcmpeqd ymm3, ymm3, ymm3
    vpxor   ymm2, ymm2, ymm3        # mask = idx >= 0
    vmovdqa ymm0, ymm3              # default value -1 for skipped lanes
    vpgatherdd ymm0, [rsi + ymm1*4], ymm2
    vmovdqu [rdi], ymm0
    vzeroupper
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: gather_main.c
#include <stdio.h>
#include <stdint.h>
void lookup8(int32_t *, const int32_t *, const int32_t *);
void lookup8_masked(int32_t *, const int32_t *, const int32_t *);
int main(void) {
    int32_t squares[100];
    for (int i = 0; i < 100; i++) squares[i] = i * i;
    const int32_t idx[8] = {3, 99, 0, 7, 7, 50, 1, 12};
    const int32_t idx2[8] = {2, -1000000, 4, -1, 6, -7, 8, 9};  /* negatives: invalid */
    int32_t d[8];
    lookup8(d, squares, idx);
    for (int i = 0; i < 8; i++) printf("%d ", d[i]);
    printf("\n");
    lookup8_masked(d, squares, idx2);
    for (int i = 0; i < 8; i++) printf("%d ", d[i]);
    printf("\n");
}
```

```console
$ gcc -O2 gather_main.c gather.S -o gather && ./gather
9 9801 0 49 49 2500 1 144
4 -1 16 -1 36 -1 64 81
```

The index `-1000000` would point 4 MB before the table, but its lane was masked off, so it was never read.

### 13.7 Masked loads and stores

`vmaskmovps`/`vmaskmovpd` (AVX) and `vpmaskmovd`/`vpmaskmovq` (AVX2) load or store only the lanes whose mask sign bit is set. Masked-off lanes are **not accessed**: they cannot fault even if they lie on an unmapped page. That makes them the clean way to handle the **tail** of an array without a scalar loop and without reading past the end. (They are slower than normal loads, especially the stores on AMD CPUs, so use them only for the tail.)

The demo puts 5 floats at the very end of a page, followed by a page with no access rights, and sums them with a masked 8-lane load. Then it shows that a plain 8-lane load from the same address crashes.

```asm
// file: maskmov.S
    .intel_syntax noprefix
    .text
# float sum_tail(const float *p, size_t n): n <= 8, masked load
    .globl sum_tail
sum_tail:
    vmovd   xmm1, esi
    vpbroadcastd ymm1, xmm1         # n in every lane
    vmovdqu ymm2, [rip + lane_ids]  # 0 1 2 ... 7
    vpcmpgtd ymm1, ymm1, ymm2       # mask: lane i active if n > i
    vmaskmovps ymm0, ymm1, [rdi]    # inactive lanes read as 0, never touched
    vextractf128 xmm1, ymm0, 1      # horizontal sum of 8 floats
    vaddps  xmm0, xmm0, xmm1
    vmovhlps xmm1, xmm0, xmm0
    vaddps  xmm0, xmm0, xmm1
    vmovshdup xmm1, xmm0
    vaddss  xmm0, xmm0, xmm1
    vzeroupper
    ret
# float sum8_plain(const float *p): unmasked, reads 32 bytes
    .globl sum8_plain
sum8_plain:
    vmovups ymm0, [rdi]
    vextractf128 xmm1, ymm0, 1
    vaddps  xmm0, xmm0, xmm1
    vmovhlps xmm1, xmm0, xmm0
    vaddps  xmm0, xmm0, xmm1
    vmovshdup xmm1, xmm0
    vaddss  xmm0, xmm0, xmm1
    vzeroupper
    ret
    .section .rodata
    .p2align 5
lane_ids: .long 0, 1, 2, 3, 4, 5, 6, 7
    .section .note.GNU-stack,"",@progbits
```

```c
// file: maskmov_main.c
#include <stdio.h>
#include <string.h>
#include <sys/mman.h>
float sum_tail(const float *, unsigned long), sum8_plain(const float *);
int main(int argc, char **argv) {
    char *mem = mmap(0, 8192, PROT_READ | PROT_WRITE, MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    mprotect(mem + 4096, 4096, PROT_NONE);             /* the guard page */
    float *p = (float *)(mem + 4096) - 5;              /* last 5 floats of page 1 */
    for (int i = 0; i < 5; i++) p[i] = i + 1;
    printf("sum_tail(5 floats at the page end) = %g\n", sum_tail(p, 5));
    if (argc > 1) printf("sum8_plain = %g\n", sum8_plain(p));
}
```

```console
$ gcc -O2 maskmov_main.c maskmov.S -o maskmov && ./maskmov
sum_tail(5 floats at the page end) = 15
$ ./maskmov plain; echo "exit status $?"
bash: line 1: <any> Segmentation fault<any>./maskmov plain
exit status 139
```

---

## 14. Worked examples with AVX2 and FMA

The same library, widened to 256 bits. Differences from the SSE versions:

- `vadd_f32` handles 16 floats per iteration and finishes with a **masked** tail instead of a scalar loop.
- `dot_f32` uses `vfmadd231ps` with four accumulators: 32 multiply-adds per iteration.
- `strlen_avx2` aligns down to **32** bytes; `memchr_avx2` and `count_byte_avx2` process 32 bytes per step with `vpcmpeqb` + `vpmovmskb` (a 32-bit mask).
- `mat4_mul_fma` broadcasts `A` elements straight from memory with `vbroadcastss` and accumulates with FMA, two rows per `ymm` register.
- Every function ends with `vzeroupper`.

```asm
// file: avx2_lib.S
    .intel_syntax noprefix
    .text

# void vadd_f32_avx(float *dst, const float *a, const float *b, size_t n)
    .globl vadd_f32_avx
vadd_f32_avx:
    cmp     rcx, 16
    jb      2f
1:  vmovups ymm0, [rsi]
    vmovups ymm1, [rsi + 32]
    vaddps  ymm0, ymm0, [rdx]       # VEX: unaligned memory operand is fine
    vaddps  ymm1, ymm1, [rdx + 32]
    vmovups [rdi], ymm0
    vmovups [rdi + 32], ymm1
    add     rsi, 64
    add     rdx, 64
    add     rdi, 64
    sub     rcx, 16
    cmp     rcx, 16
    jae     1b
2:  cmp     rcx, 8                  # one full vector left?
    jb      3f
    vmovups ymm0, [rsi]
    vaddps  ymm0, ymm0, [rdx]
    vmovups [rdi], ymm0
    add     rsi, 32
    add     rdx, 32
    add     rdi, 32
    sub     rcx, 8
3:  test    rcx, rcx                # 0..7 left: masked tail
    jz      4f
    vmovd   xmm3, ecx
    vpbroadcastd ymm3, xmm3
    vpcmpgtd ymm3, ymm3, [rip + lane_ids]
    vmaskmovps ymm0, ymm3, [rsi]
    vmaskmovps ymm1, ymm3, [rdx]
    vaddps  ymm0, ymm0, ymm1
    vmaskmovps [rdi], ymm3, ymm0    # stores only the active lanes
4:  vzeroupper
    ret

# float dot_f32_fma(const float *a, const float *b, size_t n): n % 32 == 0
    .globl dot_f32_fma
dot_f32_fma:
    vxorps  xmm0, xmm0, xmm0        # (VEX xmm write zeroes the ymm upper half too)
    vxorps  xmm1, xmm1, xmm1
    vxorps  xmm2, xmm2, xmm2
    vxorps  xmm3, xmm3, xmm3
    test    rdx, rdx
    jz      2f
1:  vmovups ymm4, [rdi]
    vmovups ymm5, [rdi + 32]
    vmovups ymm6, [rdi + 64]
    vmovups ymm7, [rdi + 96]
    vfmadd231ps ymm0, ymm4, [rsi]
    vfmadd231ps ymm1, ymm5, [rsi + 32]
    vfmadd231ps ymm2, ymm6, [rsi + 64]
    vfmadd231ps ymm3, ymm7, [rsi + 96]
    sub     rdi, -128               # -128 fits in a sign-extended byte; +128 does not
    sub     rsi, -128
    sub     rdx, 32
    jnz     1b
2:  vaddps  ymm0, ymm0, ymm1
    vaddps  ymm2, ymm2, ymm3
    vaddps  ymm0, ymm0, ymm2
    vextractf128 xmm1, ymm0, 1      # 8 -> 4
    vaddps  xmm0, xmm0, xmm1
    vmovhlps xmm1, xmm0, xmm0       # 4 -> 2
    vaddps  xmm0, xmm0, xmm1
    vmovshdup xmm1, xmm0            # 2 -> 1
    vaddss  xmm0, xmm0, xmm1
    vzeroupper
    ret

# size_t strlen_avx2(const char *s)
    .globl strlen_avx2
strlen_avx2:
    mov     rax, rdi
    and     rax, -32                # align down to 32: never crosses a page
    mov     ecx, edi
    and     ecx, 31
    vpxor   xmm0, xmm0, xmm0
    vpcmpeqb ymm1, ymm0, [rax]
    vpmovmskb edx, ymm1             # 32 bits, one per byte
    shr     edx, cl                 # drop bytes before s
    test    edx, edx
    jnz     2f
1:  add     rax, 32
    vpcmpeqb ymm1, ymm0, [rax]
    vpmovmskb edx, ymm1
    test    edx, edx
    jz      1b
    tzcnt   edx, edx
    add     rax, rdx
    sub     rax, rdi
    vzeroupper
    ret
2:  tzcnt   eax, edx
    vzeroupper
    ret

# const void *memchr_avx2(const void *p, int c, size_t n)
    .globl memchr_avx2
memchr_avx2:
    vmovd   xmm1, esi
    vpbroadcastb ymm1, xmm1
    test    rdx, rdx
    jz      .Lnone
.Lloop:
    vpcmpeqb ymm0, ymm1, [rdi]      # (over-reads up to 31 bytes: see the SSE note)
    vpmovmskb eax, ymm0
    cmp     rdx, 32
    jae     1f
    bzhi    eax, eax, edx           # BMI2: keep only the low n bits
1:  test    eax, eax
    jnz     .Lfound
    add     rdi, 32
    sub     rdx, 32
    ja      .Lloop
.Lnone:
    xor     eax, eax
    vzeroupper
    ret
.Lfound:
    tzcnt   eax, eax
    add     rax, rdi
    vzeroupper
    ret

# size_t count_byte_avx2(const uint8_t *p, size_t n, int c): n % 32 == 0
    .globl count_byte_avx2
count_byte_avx2:
    vmovd   xmm1, edx
    vpbroadcastb ymm1, xmm1
    xor     eax, eax
    test    rsi, rsi
    jz      2f
1:  vpcmpeqb ymm0, ymm1, [rdi]
    vpmovmskb ecx, ymm0
    popcnt  ecx, ecx
    add     rax, rcx
    add     rdi, 32
    sub     rsi, 32
    jnz     1b
2:  vzeroupper
    ret

# void mat4_mul_fma(float c[16], const float a[16], const float b[16])
# ymm4 = [B0 | B0], ymm5 = [B1 | B1], ...: each ymm computes two rows of C
    .macro BCAST2 row, k            # ymm0 = [A[row][k] x4 | A[row+1][k] x4]
    vbroadcastss xmm0, [rsi + \row*16 + \k*4]
    vbroadcastss xmm1, [rsi + \row*16 + 16 + \k*4]
    vinsertf128 ymm0, ymm0, xmm1, 1
    .endm
    .globl mat4_mul_fma
mat4_mul_fma:
    vbroadcastf128 ymm4, [rdx]      # B row 0 in both lanes
    vbroadcastf128 ymm5, [rdx + 16]
    vbroadcastf128 ymm6, [rdx + 32]
    vbroadcastf128 ymm7, [rdx + 48]
    .irp row, 0, 2                  # rows 0-1, then rows 2-3
    BCAST2  \row, 0
    vmulps  ymm8, ymm0, ymm4
    BCAST2  \row, 1
    vfmadd231ps ymm8, ymm0, ymm5
    BCAST2  \row, 2
    vfmadd231ps ymm8, ymm0, ymm6
    BCAST2  \row, 3
    vfmadd231ps ymm8, ymm0, ymm7
    vmovups [rdi + \row*16], ymm8  # 32 bytes: two rows of C
    .endr
    vzeroupper
    ret

    .section .rodata
    .p2align 5
lane_ids: .long 0, 1, 2, 3, 4, 5, 6, 7
    .section .note.GNU-stack,"",@progbits
```

The test program is the SSE one with the AVX2 routines, plus a timing comparison of the three dot products on 4096 floats (the minimum of many runs, in nanoseconds per call):

```c
// file: avx2_main.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <time.h>
void vadd_f32_avx(float *, const float *, const float *, size_t);
float dot_f32_fma(const float *, const float *, size_t);
float dot_f32(const float *, const float *, size_t);         /* SSE, from sse_lib.S */
size_t strlen_avx2(const char *);
const void *memchr_avx2(const void *, int, size_t);
size_t count_byte_avx2(const uint8_t *, size_t, int);
void mat4_mul_fma(float *, const float *, const float *);

static float dot_scalar(const float *a, const float *b, size_t n) {
    float s = 0;
    for (size_t i = 0; i < n; i++) s += a[i] * b[i];
    return s;
}
static double ns(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec * 1e9 + t.tv_nsec; }

int main(void) {
    float a[11], b[11], c[11];
    for (int i = 0; i < 11; i++) { a[i] = i; b[i] = 100 * i; c[i] = -1; }
    vadd_f32_avx(c, a, b, 11);
    printf("vadd:  %g %g ... %g\n", c[0], c[1], c[10]);

    static char page[8192] __attribute__((aligned(4096)));
    int ok = 1;
    for (int start = 0; start < 70; start++)
        for (int len = 0; len < 100; len++) {
            memset(page, 'x', sizeof page);
            page[start + len] = 0;
            ok &= strlen_avx2(page + start) == (size_t)len;
        }
    printf("strlen_avx2: %s for 70 alignments x 100 lengths\n", ok ? "all correct" : "MISMATCH");

    const char *text = "the quick brown fox jumps over the lazy dog, then the end";
    size_t len = strlen(text);
    printf("memchr 'z': offset %td; 'd' in the first 40: %p, in the first 41: offset %td\n",
           (const char *)memchr_avx2(text, 'z', len) - text, memchr_avx2(text, 'd', 40),
           (const char *)memchr_avx2(text, 'd', 41) - text);
    static uint8_t buf[64];
    memcpy(buf, text, len);                             /* zero padded to 64 */
    printf("count: %zu 'e' and %zu ' '\n", count_byte_avx2(buf, 64, 'e'), count_byte_avx2(buf, 64, ' '));

    float ma[16], mb[16], mc[16];
    for (int i = 0; i < 16; i++) { ma[i] = i + 1; mb[i] = (i % 5) - 2; }
    mat4_mul_fma(mc, ma, mb);
    for (int r = 0; r < 4; r++)
        printf("%6g %6g %6g %6g\n", mc[4*r], mc[4*r+1], mc[4*r+2], mc[4*r+3]);

    enum { N = 4096 };
    static float x[N], y[N];
    for (int i = 0; i < N; i++) { x[i] = (i % 7) * 0.5f; y[i] = (i % 3) + 1; }
    printf("dot of 4096: scalar %g, SSE %g, AVX2+FMA %g\n", dot_scalar(x, y, N), dot_f32(x, y, N), dot_f32_fma(x, y, N));
    float (*fn[3])(const float *, const float *, size_t) = {dot_scalar, dot_f32, dot_f32_fma};
    double best[3] = {1e30, 1e30, 1e30};
    volatile float sink;
    for (int rep = 0; rep < 2000; rep++)
        for (int k = 0; k < 3; k++) {
            double t0 = ns(); sink = fn[k](x, y, N); double t = ns() - t0;
            if (t < best[k]) best[k] = t;
        }
    printf("ns per call: scalar %.0f, SSE %.0f, AVX2+FMA %.0f\n", best[0], best[1], best[2]);
    printf("AVX2+FMA faster than SSE: %s; SSE faster than scalar: %s\n",
           best[2] < best[1] ? "yes" : "no", best[1] < best[0] ? "yes" : "no");
}
```

```console
$ gcc -O2 avx2_main.c avx2_lib.S sse_lib.S -o avx2_lib && ./avx2_lib
vadd:  0 101 ... 1010
strlen_avx2: all correct for 70 alignments x 100 lengths
memchr 'z': offset 37; 'd' in the first 40: (nil), in the first 41: offset 40
count: 6 'e' and 11 ' '
     5      5      0    -10
     9      5     -4    -18
    13      5     -8    -26
    17      5    -12    -34
dot of 4096: scalar 12285, SSE 12285, AVX2+FMA 12285
ns per call: scalar <any>, SSE <any>, AVX2+FMA <any>
AVX2+FMA faster than SSE: yes; SSE faster than scalar: yes
```

Notes:

- On the test machine the best times were about 6300 ns (scalar), 750–850 ns (SSE) and 340–360 ns (AVX2+FMA) per call.
- The scalar C loop is compiled at `-O2` **without** `-ffast-math`, so GCC must keep the additions in order and cannot vectorize it: it is limited by the 4-cycle latency of each `addss`. The SSE version with four accumulators and the AVX2 version with four 8-lane FMA accumulators show how much independent work matters; the AVX2 version is ultimately limited by loading two floats per multiply-add.
- All three dot products agree exactly here because the products and sums of these small values are exact in `float`; with general data, the different summation orders give slightly different results.
- `vmaskmovps [rdi], ymm3, ymm0` in the tail of `vadd_f32_avx` writes only lanes 0–2: `c[11]` and beyond are untouched.

---

## 15. AVX-512 and AVX10

### 15.1 Can we run it here?

AVX-512 is not one extension but a family: **AVX512F** (foundation) plus CD, BW (bytes/words), DQ, VL (the same instructions on `xmm`/`ymm`), IFMA, VBMI, VBMI2, VNNI, BITALG, VPOPCNTDQ, BF16, FP16, VP2INTERSECT. Intel shipped it in Xeon servers from Skylake-SP (2017), in some client CPUs (Cannon Lake, Ice Lake, Tiger Lake, Rocket Lake), then **removed it from client CPUs** with the hybrid Alder Lake (2021), because the small E-cores did not implement it. AMD added it with Zen 4 (2022) and Zen 5 (2024).

This guide's test CPU (Coffee Lake) has none of it. QEMU's TCG emulator implements SSE through AVX2 and FMA, so `-cpu max` would be the next option, but it does not implement AVX-512 (QEMU 11.1):

```c
// file: cpuid512.c
#include <stdio.h>
#include <cpuid.h>
int main(void) {
    unsigned a, b, c, d;
    __cpuid_count(7, 0, a, b, c, d);
    printf("AVX2 %u, AVX512F %u, AVX512BW %u, AVX512VL %u, AVX512_VNNI %u\n",
           (b >> 5) & 1, (b >> 16) & 1, (b >> 30) & 1, (b >> 31) & 1, (c >> 11) & 1);
    __cpuid_count(7, 1, a, b, c, d);
    printf("AVX512_BF16 %u, AVX10 %u\n", (a >> 5) & 1, (d >> 19) & 1);
}
```

```c
// file: zmm_probe.c
int main(void) { __asm__ volatile("vpaddd %%zmm0, %%zmm1, %%zmm2" ::: "xmm0", "xmm1", "xmm2"); return 0; }
```

```console
$ gcc cpuid512.c -o cpuid512 && ./cpuid512
AVX2 1, AVX512F 0, AVX512BW 0, AVX512VL 0, AVX512_VNNI 0
AVX512_BF16 0, AVX10 0
$ qemu-x86_64 -cpu max ./cpuid512
AVX2 1, AVX512F 0, AVX512BW 0, AVX512VL 0, AVX512_VNNI 0
AVX512_BF16 0, AVX10 0
$ qemu-x86_64 -cpu max,+avx512f ./cpuid512 2>&1 | head -1
qemu-x86_64: warning: TCG doesn't support requested feature: CPUID[eax=07h,ecx=00h].EBX.avx512f [bit 16]
$ gcc zmm_probe.c -o zmm_probe && qemu-x86_64 -cpu max ./zmm_probe; echo "exit status $?"
qemu: uncaught target signal 4 (Illegal instruction)<any>
bash: line 1: <any> Illegal instruction<any>qemu-x86_64 -cpu max ./zmm_probe
exit status 132
```

Asking for `+avx512f` explicitly only produces a warning, and executing a `zmm` instruction under QEMU raises `SIGILL`, just as on the real CPU. So **no AVX-512 example in this section was run**. They were all assembled (or compiled) and disassembled, which checks syntax, operand rules and encodings, and the C program at the end was run to show that its runtime check correctly skips the AVX-512 path. To run AVX-512 code on a CPU without it, use Intel's **Software Development Emulator** (SDE), a free download from Intel that requires accepting a license (it was not installed for this guide): `sde64 -spr -- ./program` emulates a Sapphire Rapids CPU, `-gnr` Granite Rapids (AVX10.1), `-dmr` Diamond Rapids (AVX10.2).

### 15.2 What AVX-512 adds

| Feature | Description |
|---|---|
| `zmm0`–`zmm31` | 32 registers of 512 bits (also `xmm16`–`31` and `ymm16`–`31` with AVX512VL) |
| `k0`–`k7` | **mask registers**, one bit per lane; `k0` in a mask position means "no mask" |
| EVEX encoding | 4-byte prefix starting with `62`: 5-bit register numbers, mask register, zeroing bit, broadcast/rounding bit, vector length |
| **Merge masking** `{k1}` | lanes where `k1` is 0 keep the destination's old value |
| **Zero masking** `{k1}{z}` | lanes where `k1` is 0 become zero |
| Masked memory operations | masked-off lanes are not accessed and cannot fault |
| **Embedded broadcast** `{1to16}` | a scalar memory operand used as if it were broadcast to every lane |
| **Embedded rounding** `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}` | per-instruction rounding mode (register operands, 512-bit), ignoring MXCSR |
| `{sae}` | suppress all exceptions for this instruction |
| Compressed displacement | `disp8 × N`: an 8-bit displacement is scaled by the operand size, so `[rax + 256]` with a `zmm` load still uses a 1-byte displacement |
| Compares into masks | `vpcmpd k1, zmm, zmm, pred` with 8 predicates, **unsigned** variants (`vpcmpud`), `vptestmd` |
| `vpcompressd`/`vpexpandd` | pack the selected lanes together (filter) / spread them out |
| `vpternlogd` | any bitwise function of three inputs, given as an 8-bit truth table |
| `vpermt2d`/`vpermi2d`, `vpermb` (VBMI) | permute across **two** registers / bytes across the whole register |
| `vpconflictd` (CD) | find duplicate indices (for vectorized histograms and scatters) |
| scatters `vpscatterdd` | the opposite of gathers |
| new integer operations | `vpsraq`, `vprold`, `vplzcntd`, `vpopcntd/q` (VPOPCNTDQ), `vpopcntb/w` (BITALG), `vpmullq` (DQ), unsigned conversions `vcvtusi2sd`, `vcvtps2udq` |
| AVX512_VNNI | `vpdpbusd`: u8 × s8 dot products of 4 bytes accumulated into 32-bit lanes (neural-network inference); `vpdpwssd` for 16-bit |
| AVX512_BF16 | `vdpbf16ps` (bfloat16 dot product into float), `vcvtne2ps2bf16` |
| AVX512_FP16 | full IEEE half-precision arithmetic (Sapphire Rapids and later) |

### 15.3 Masking, broadcast, rounding and compress in assembly

```asm
// file: avx512.S
    .intel_syntax noprefix
    .text

# void add_masked(float d[16], const float a[16], const float b[16], unsigned mask)
# d[i] = mask bit i ? a[i] + b[i] : d[i]          (merge masking)
    .globl add_masked
add_masked:
    kmovw   k1, ecx
    vmovups zmm0, [rdi]             # old d
    vmovups zmm1, [rsi]
    vaddps  zmm0{k1}, zmm1, [rdx]   # only lanes with k1 = 1 change
    vmovups [rdi], zmm0
    vzeroupper
    ret

# void add_zeroing(float d[16], const float a[16], const float b[16], unsigned mask)
# d[i] = mask bit i ? a[i] + b[i] : 0             (zero masking)
    .globl add_zeroing
add_zeroing:
    kmovw   k1, ecx
    vmovups zmm1, [rsi]
    vaddps  zmm0{k1}{z}, zmm1, [rdx]
    vmovups [rdi], zmm0
    vzeroupper
    ret

# void scale(float *v, size_t n, const float *k): v[i] *= *k, any n, no scalar tail
    .globl scale
scale:
    test    rsi, rsi
    jz      3f
1:  mov     eax, -1                 # full mask
    cmp     rsi, 16
    jae     2f
    bzhi    eax, eax, esi           # last block: low n bits only
2:  kmovw   k1, eax
    vmovups zmm0{k1}{z}, [rdi]      # masked load: no fault past the end
    vmulps  zmm0, zmm0, dword ptr [rdx]{1to16}   # embedded broadcast of *k
    vmovups [rdi]{k1}, zmm0         # masked store
    add     rdi, 64
    sub     rsi, 16
    ja      1b
3:  vzeroupper
    ret

# void div_rounded(float d[16], const float a[16], const float b[16])
# four divisions with four rounding modes, MXCSR untouched
    .globl div_rounded
div_rounded:
    vmovups zmm1, [rsi]
    vmovups zmm2, [rdx]
    vdivps  zmm0, zmm1, zmm2, {rn-sae}  # nearest
    vdivps  zmm3, zmm1, zmm2, {rd-sae}  # down
    vsubps  zmm0, zmm3, zmm0            # difference: -1 ulp or 0 per lane
    vmovups [rdi], zmm0
    vzeroupper
    ret

# size_t keep_positive(int32_t *dst, const int32_t *src, size_t n): n % 16 == 0
# copies the elements > 0, packed together (a vectorized filter)
    .globl keep_positive
keep_positive:
    mov     rax, rdi
    vpxord  zmm1, zmm1, zmm1
    test    rdx, rdx
    jz      2f
1:  vmovdqu32 zmm0, [rsi]
    vpcmpgtd k1, zmm0, zmm1         # mask of positive lanes
    vpcompressd [rax]{k1}, zmm0     # store them contiguously
    kmovw   ecx, k1
    popcnt  ecx, ecx
    lea     rax, [rax + rcx*4]      # advance by the number stored
    add     rsi, 64
    sub     rdx, 16
    jnz     1b
2:  sub     rax, rdi
    shr     rax, 2                  # number of elements written
    vzeroupper
    ret

# size_t strlen_avx512(const char *s): 64 bytes per step (AVX512BW)
    .globl strlen_avx512
strlen_avx512:
    mov     rax, rdi
    and     rax, -64                # aligned 64-byte loads never cross a page
    mov     ecx, edi
    and     ecx, 63
    vpxord  zmm0, zmm0, zmm0
    vpcmpeqb k0, zmm0, [rax]        # 64-bit mask in a k register
    kmovq   rdx, k0
    shrx    rdx, rdx, rcx           # drop bytes before s
    test    rdx, rdx
    jnz     2f
1:  add     rax, 64
    vpcmpeqb k0, zmm0, [rax]
    kortestq k0, k0                 # ZF = mask is all zero
    jz      1b
    kmovq   rdx, k0
    tzcnt   rdx, rdx
    add     rax, rdx
    sub     rax, rdi
    vzeroupper
    ret
2:  tzcnt   rax, rdx
    vzeroupper
    ret

# void ternlog_select(uint32_t d[16], const uint32_t m[16], const uint32_t a[16], const uint32_t b[16])
# d = (m & a) | (~m & b) bitwise, in ONE instruction: truth table 0xCA
    .globl ternlog_select
ternlog_select:
    vmovdqu32 zmm0, [rsi]           # m
    vmovdqu32 zmm1, [rdx]           # a
    vpternlogd zmm0, zmm1, [rcx], 0xca
    vmovdqu32 [rdi], zmm0
    vzeroupper
    ret

# int32 dot of uint8 x int8 with VNNI: acc[i] += sum of 4 products
    .globl dot_u8s8_vnni
dot_u8s8_vnni:                      # int dot_u8s8_vnni(const uint8_t *a, const int8_t *b, size_t n): n % 64 == 0
    vpxord  zmm0, zmm0, zmm0
    test    rdx, rdx
    jz      2f
1:  vmovdqu8 zmm1, [rdi]
    vpdpbusd zmm0, zmm1, [rsi]      # 64 multiplies and 48 adds in one instruction
    add     rdi, 64
    add     rsi, 64
    sub     rdx, 64
    jnz     1b
2:  vextracti64x4 ymm1, zmm0, 1     # reduce 16 int32 lanes
    vpaddd  ymm0, ymm0, ymm1
    vextracti128 xmm1, ymm0, 1
    vpaddd  xmm0, xmm0, xmm1
    vpshufd xmm1, xmm0, 0x4e
    vpaddd  xmm0, xmm0, xmm1
    vpshufd xmm1, xmm0, 0xb1
    vpaddd  xmm0, xmm0, xmm1
    vmovd   eax, xmm0
    vzeroupper
    ret
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c avx512.S -o avx512.o && objdump -d -Mintel avx512.o | grep -E 'vaddps zmm0\{k1\}|\{z\}|BCST|rn-sae|rd-sae|vpcompressd|kortestq|vpternlogd|vpdpbusd'
  10:	62 f1 74 49 58 02    	vaddps zmm0{k1},zmm1,ZMMWORD PTR [rdx]
  2a:	62 f1 74 c9 58 02    	vaddps zmm0{k1}{z},zmm1,ZMMWORD PTR [rdx]
  53:	62 f1 7c c9 10 07    	vmovups zmm0{k1}{z},ZMMWORD PTR [rdi]
  59:	62 f1 7c 58 59 02    	vmulps zmm0,zmm0,DWORD BCST [rdx]
  7f:	62 f1 74 18 5e c2    	vdivps zmm0,zmm1,zmm2{rn-sae}
  85:	62 f1 74 38 5e da    	vdivps zmm3,zmm1,zmm2{rd-sae}
  b5:	62 f2 7d 49 8b 00    	vpcompressd ZMMWORD PTR [rax]{k1},zmm0
 10d:	c4 e1 f8 98 c0       	kortestq k0,k0
 13d:	62 f3 75 48 25 01 ca 	vpternlogd zmm0,zmm1,ZMMWORD PTR [rcx],0xca
 15f:	62 f2 75 48 50 06    	vpdpbusd zmm0,zmm1,ZMMWORD PTR [rsi]
```

The `62` at the start of every one of these instructions is the EVEX prefix. Notice that `vmulps zmm0, zmm0, dword ptr [rdx]{1to16}` encodes the broadcast in the prefix (objdump writes it as `DWORD BCST`): the instruction reads 4 bytes, not 64. The mask registers are handled by VEX-encoded instructions (`kortestq` starts with `c4`), not EVEX.

How the `vpternlogd` immediate works: the three inputs (destination, second, third operand) form a 3-bit index `(a << 2) | (b << 1) | c` into the 8-bit immediate, for every bit position. For "`a ? b : c`" the truth table, from index 7 down to 0, is `1 1 0 0 1 0 1 0` = `0xCA`. A quick way to compute an immediate: evaluate your expression with `a = 0xF0`, `b = 0xCC`, `c = 0xAA`: `(0xF0 & 0xCC) | (~0xF0 & 0xAA)` = `0xC0 | 0x0A` = `0xCA`.

### 15.4 Intrinsics and a runtime check

The C version uses `immintrin.h` intrinsics with a `target` attribute, so the rest of the program is compiled for the baseline and the AVX-512 function is only *called* if the CPU supports it:

```c
// file: avx512_main.c
#include <stdio.h>
#include <immintrin.h>

__attribute__((target("avx512f")))
static int count_greater_512(const float *v, int n, float t) {
    __m512 vt = _mm512_set1_ps(t);
    int count = 0;
    for (int i = 0; i < n; i += 16) {
        __mmask16 tail = n - i >= 16 ? 0xffff : (__mmask16)((1u << (n - i)) - 1);
        __m512 x = _mm512_maskz_loadu_ps(tail, v + i);           /* no over-read */
        __mmask16 gt = _mm512_mask_cmp_ps_mask(tail, x, vt, _CMP_GT_OQ);
        count += __builtin_popcount(gt);
    }
    return count;
}

static int count_greater_scalar(const float *v, int n, float t) {
    int count = 0;
    for (int i = 0; i < n; i++) count += v[i] > t;
    return count;
}

int main(void) {
    float v[37];
    for (int i = 0; i < 37; i++) v[i] = (i * 7) % 11;
    printf("scalar: %d elements > 5\n", count_greater_scalar(v, 37, 5));
    if (__builtin_cpu_supports("avx512f"))
        printf("AVX-512: %d elements > 5\n", count_greater_512(v, 37, 5));
    else
        printf("this CPU has no AVX-512F: the AVX-512 version was not called\n");
}
```

```console
$ gcc -O2 avx512_main.c -o avx512_main && ./avx512_main
scalar: 17 elements > 5
this CPU has no AVX-512F: the AVX-512 version was not called
$ objdump -d -Mintel avx512_main | grep -m2 vcmp
  402880:	62 f1 74 48 c2 c0 1e 	vcmpgt_oqps k0,zmm1,zmm0
  40288e:	62 f1 74 48 c2 d0 1e 	vcmpgt_oqps k2,zmm1,zmm0
```

The program builds and runs everywhere; the compiled AVX-512 code is in the binary (`vcmpgt_oqps` writing a `k` register, the compare predicate 0x1e spelled out by objdump), but it only runs on a CPU that has it. With 37 elements the function needs three iterations, the last one with a 5-lane mask.

### 15.5 Frequency and when 512 bits pay off

On Intel Skylake-SP through Cascade Lake, heavy 512-bit instructions (floating-point multiplies, FMA) lowered the core clock by several hundred MHz ("AVX-512 license" levels), and the effect lasted milliseconds after the last such instruction. Code that used a few `zmm` instructions in an otherwise scalar program could become slower overall. Ice Lake and later reduced the penalty greatly; AMD Zen 4 executes 512-bit operations as two 256-bit halves with no frequency penalty, and Zen 5 has full 512-bit units on desktop and server parts. Many projects (glibc's string functions, simdjson) use AVX-512 *features* such as masks and `vpternlogd` with 256-bit `ymm` registers (AVX512VL), which avoids the frequency issue entirely.

### 15.6 AVX10

**AVX10** is Intel's "converged" vector ISA that replaces the many AVX-512 feature bits with a single version number:

- **AVX10.1** is the AVX-512 feature set of Sapphire Rapids (F, CD, BW, DQ, VL, IFMA, VBMI, VBMI2, VNNI, BITALG, VPOPCNTDQ, BF16, FP16, GFNI/VAES/VPCLMULQDQ on EVEX) under a new name, plus the enumeration scheme. First CPU: Xeon 6 with P-cores (Granite Rapids, 2024).
- **AVX10.2** adds new instructions: IEEE-754-2019 `minimum`/`maximum` (`vminmaxps`), saturating float-to-integer conversions, new BF16 and FP8 arithmetic and conversions, `vmovd`/`vmovw` zero-extending moves, more VNNI forms (`vpdpbssd` …), and rounding control on 256-bit operations.
- Software checks **one** CPUID bit (leaf 7, sub-leaf 1, `edx` bit 19) and then reads the version from leaf `0x24` (`ebx` bits 0–7), instead of testing a dozen AVX-512 bits.
- The first AVX10 specifications allowed CPUs that implement only 256-bit vectors ("AVX10/256"), so that hybrid client CPUs with E-cores could support it. Intel dropped that option in revision 3.0 of the AVX10 technical paper (March 2025): AVX10 now implies 512-bit support.
- Intel's documentation lists AVX10.2 (together with APX, the Advanced Performance Extensions that add 16 more general-purpose registers) for the Nova Lake client and Diamond Rapids server generations. Check the current Intel ISA extensions reference for shipping status; it was not possible to verify actual hardware for this guide.

GCC 16 on the test machine accepts `-mavx10.1` and `-mavx10.2` (and `-march=graniterapids`, `-march=diamondrapids`, `-march=novalake`); the earlier `-mavx10.1-256`/`-mavx10.1-512` options no longer exist:

```console
$ for f in -mavx10.1 -mavx10.2 -mavx10.1-256 -mavx10.1-512 -march=graniterapids -march=diamondrapids -march=novalake; do printf '%-22s ' $f; echo 'int x;' | gcc $f -c -x c - -o /dev/null 2>&1 | grep -q error && echo rejected || echo accepted; done
-mavx10.1              accepted
-mavx10.2              accepted
-mavx10.1-256          rejected
-mavx10.1-512          rejected
-march=graniterapids   accepted
-march=diamondrapids   accepted
-march=novalake        accepted
$ gcc -march=diamondrapids -Q --help=target | grep -E '^\s+-m(avx10\.[12]|apxf|avx512f|amx-tile) '
  -mamx-tile                  		[enabled]
  -mapxf                      		[enabled]
  -mavx10.1                   		[enabled]
  -mavx10.2                   		[enabled]
  -mavx512f                   		[enabled]
```

AVX10.2 instructions can be assembled already; for example the IEEE `minimum` operation that `minps` cannot do ([section 3.2](#32-minsdmaxsd-are-not-fminfmax)):

```asm
// file: avx10.S
    .intel_syntax noprefix
    .text
    vminmaxps zmm0, zmm1, zmm2, 0   # imm 0: IEEE-754-2019 minimum
    vminmaxps ymm0, ymm1, ymm2, 1   # imm 1: maximum (256-bit form)
    vcvttps2dqs zmm3, zmm4          # truncating conversion that saturates
    .section .note.GNU-stack,"",@progbits
```

```console
$ gcc -c avx10.S -o avx10.o && objdump -d -Mintel avx10.o | tail -n +8
   0:	62 f3 75 48 52 c2 00 	vminmaxps zmm0,zmm1,zmm2,0x0
   7:	62 f3 75 28 52 c2 01 	vminmaxps ymm0,ymm1,ymm2,0x1
   e:	62 f5 7c 48 6d dc    	vcvttps2dqs zmm3,zmm4
```

(Assembled with binutils 2.47; **not run**: no CPU or emulator here supports AVX10.2.)

---

## 16. Intrinsics in C

**Intrinsics** are C functions that map (almost) one-to-one to SIMD instructions. The compiler does register allocation, scheduling, addressing and the ABI for you, while you choose the instructions. They are declared in `<immintrin.h>` (which includes all the older headers: `xmmintrin.h` for SSE, `emmintrin.h` SSE2, `pmmintrin.h` SSE3, `tmmintrin.h` SSSE3, `smmintrin.h` SSE4.1, `nmmintrin.h` SSE4.2). Intel's *Intrinsics Guide* website lists all of them with their instructions, latencies and pseudo-code.

### 16.1 Naming

`_mm<width>_<operation>_<type>`:

| Part | Values |
|---|---|
| width | `_mm_` (128), `_mm256_` (256), `_mm512_` (512) |
| type suffix | `ps` / `pd` (packed float / double), `ss` / `sd` (scalar), `epi8/16/32/64` (signed integers), `epu8/16/32/64` (unsigned), `si128`/`si256` (the whole register) |
| vector types | `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512…`, mask types `__mmask8/16/32/64` |

| Intrinsic | Instruction |
|---|---|
| `_mm_loadu_si128(p)` / `_mm_load_si128(p)` | `movdqu` / `movdqa` |
| `_mm_storeu_ps(p, v)` | `movups` |
| `_mm_set1_epi8(c)` | broadcast (several instructions, or `vpbroadcastb`) |
| `_mm_setzero_si128()` | `pxor x, x` |
| `_mm_add_ps(a, b)` | `addps` |
| `_mm_cmpeq_epi8(a, b)` | `pcmpeqb` |
| `_mm_movemask_epi8(v)` | `pmovmskb` |
| `_mm_shuffle_epi8(v, m)` | `pshufb` |
| `_mm_shuffle_epi32(v, imm)` | `pshufd` |
| `_mm256_fmadd_ps(a, b, c)` | `vfmadd…ps` (the compiler picks 132/213/231) |
| `_mm256_permutevar8x32_epi32(v, idx)` | `vpermd` |
| `_mm256_maskload_ps(p, mask)` | `vmaskmovps` |
| `_mm256_zeroupper()` | `vzeroupper` (rarely needed: the compiler inserts it) |

> **`_mm_set_*` takes arguments from the highest lane down.** `_mm_set_epi32(3, 2, 1, 0)` puts 0 in lane 0. `_mm_setr_epi32` ("reversed") takes them in memory order. Mixing them up is a classic bug.

### 16.2 The same routines with intrinsics

```c
// file: intrin.c
#include <immintrin.h>
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* strlen with SSE2, same algorithm as strlen_sse2 in section 12 */
size_t strlen_intrin(const char *s) {
    const char *p = (const char *)((uintptr_t)s & ~(uintptr_t)15);
    __m128i zero = _mm_setzero_si128();
    unsigned mask = _mm_movemask_epi8(_mm_cmpeq_epi8(_mm_load_si128((const __m128i *)p), zero));
    mask >>= (uintptr_t)s & 15;
    if (mask) return __builtin_ctz(mask);
    for (;;) {
        p += 16;
        mask = _mm_movemask_epi8(_mm_cmpeq_epi8(_mm_load_si128((const __m128i *)p), zero));
        if (mask) return p + __builtin_ctz(mask) - s;
    }
}

/* dot product with AVX2 + FMA: only this function needs the extensions */
__attribute__((target("avx2,fma")))
float dot_intrin(const float *a, const float *b, size_t n) {      /* n % 32 == 0 */
    __m256 acc0 = _mm256_setzero_ps(), acc1 = _mm256_setzero_ps(),
           acc2 = _mm256_setzero_ps(), acc3 = _mm256_setzero_ps();
    for (size_t i = 0; i < n; i += 32) {
        acc0 = _mm256_fmadd_ps(_mm256_loadu_ps(a + i),      _mm256_loadu_ps(b + i),      acc0);
        acc1 = _mm256_fmadd_ps(_mm256_loadu_ps(a + i + 8),  _mm256_loadu_ps(b + i + 8),  acc1);
        acc2 = _mm256_fmadd_ps(_mm256_loadu_ps(a + i + 16), _mm256_loadu_ps(b + i + 16), acc2);
        acc3 = _mm256_fmadd_ps(_mm256_loadu_ps(a + i + 24), _mm256_loadu_ps(b + i + 24), acc3);
    }
    __m256 acc = _mm256_add_ps(_mm256_add_ps(acc0, acc1), _mm256_add_ps(acc2, acc3));
    __m128 s = _mm_add_ps(_mm256_castps256_ps128(acc), _mm256_extractf128_ps(acc, 1));
    s = _mm_add_ps(s, _mm_movehl_ps(s, s));
    s = _mm_add_ss(s, _mm_movehdup_ps(s));
    return _mm_cvtss_f32(s);
}

/* count a byte with SSE2 + POPCNT */
__attribute__((target("popcnt")))
size_t count_intrin(const uint8_t *p, size_t n, uint8_t c) {      /* n % 16 == 0 */
    __m128i vc = _mm_set1_epi8((char)c);
    size_t count = 0;
    for (size_t i = 0; i < n; i += 16)
        count += _mm_popcnt_u32(_mm_movemask_epi8(_mm_cmpeq_epi8(_mm_loadu_si128((const __m128i *)(p + i)), vc)));
    return count;
}

int main(void) {
    static char buf[64] = "the quick brown fox jumps over the lazy dog, then the end";
    printf("strlen_intrin = %zu\n", strlen_intrin(buf + 3) + 3);
    float a[32], b[32];
    for (int i = 0; i < 32; i++) { a[i] = i < 8 ? i : 0; b[i] = 100 * i; }
    printf("dot_intrin = %g\n", dot_intrin(a, b, 32));
    printf("count_intrin: %zu 'e'\n", count_intrin((const uint8_t *)buf, 64, 'e'));
    __m128i v = _mm_set_epi32(3, 2, 1, 0), w = _mm_setr_epi32(3, 2, 1, 0);
    int out[4];
    _mm_storeu_si128((__m128i *)out, v);
    printf("_mm_set_epi32(3,2,1,0)  in memory: %d %d %d %d\n", out[0], out[1], out[2], out[3]);
    _mm_storeu_si128((__m128i *)out, w);
    printf("_mm_setr_epi32(3,2,1,0) in memory: %d %d %d %d\n", out[0], out[1], out[2], out[3]);
}
```

```console
$ gcc -O2 intrin.c -o intrin && ./intrin
strlen_intrin = 57
dot_intrin = 14000
count_intrin: 6 'e'
_mm_set_epi32(3,2,1,0)  in memory: 0 1 2 3
_mm_setr_epi32(3,2,1,0) in memory: 3 2 1 0
$ gcc -O2 -masm=intel -S intrin.c -o - | sed -n '/^"dot_intrin":/,/ret/p' | grep -E 'vfmadd|vmovups|vaddps|vextract|vzeroupper|jne|ret'
	vmovups	ymm4, YMMWORD PTR [rdi]
	vmovups	ymm5, YMMWORD PTR [rdi+32]
	vmovups	ymm6, YMMWORD PTR [rdi-64]
	vmovups	ymm7, YMMWORD PTR [rdi-32]
	vfmadd231ps	ymm0, ymm4, YMMWORD PTR [rsi-128]
	vfmadd231ps	ymm2, ymm5, YMMWORD PTR [rsi-96]
	vfmadd231ps	ymm1, ymm6, YMMWORD PTR [rsi-64]
	vfmadd231ps	ymm3, ymm7, YMMWORD PTR [rsi-32]
	jne	.L11
	vaddps	ymm1, ymm1, ymm3
	vaddps	ymm0, ymm0, ymm2
	vaddps	ymm0, ymm1, ymm0
	vextractf128	xmm1, ymm0, 0x1
	vaddps	xmm0, xmm1, xmm0
	vaddps	xmm0, xmm0, xmm1
	vzeroupper
	ret
```

The compiler produced almost exactly the hand-written `dot_f32_fma` of [section 14](#14-worked-examples-with-avx2-and-fma): FMA with memory operands, the same reduction, and a `vzeroupper` before returning that we did not write. Intrinsics are usually the best trade-off: near-assembly control, with the compiler handling registers, inlining and the ABI. Write raw assembly when you need exact instruction selection, specific alignment tricks, or when compilers generate poor code for a pattern (they still sometimes do with shuffles).

---

## 17. Runtime dispatch: `cpuid`, multiversioning and `ifunc`

A program built for the baseline (`x86-64` or `x86-64-v2`) can still use AVX2 or AVX-512 in hot functions, by checking the CPU at run time and calling the best version. Three ways to do it, from manual to automatic.

### 17.1 Checking features with `cpuid` and `xgetbv`

For SSE-family features a `cpuid` bit is enough. For **AVX and later**, two more conditions must hold, because the *operating system* must save and restore the larger registers on context switches:

1. `cpuid` leaf 1, `ecx` bit 27 (**OSXSAVE**): the OS has enabled the `xgetbv` instruction;
2. `xgetbv` with `ecx = 0` returns **XCR0**; bits 1 and 2 (SSE and AVX state, mask `0x6`) must both be set. For AVX-512, bits 5–7 (opmask, upper 256 of `zmm0`–`15`, `zmm16`–`31`, mask `0xe6` in total) must be set as well.

A CPU can support AVX while the OS (or a hypervisor) has disabled it; then AVX instructions raise `#UD`. Checking only the `cpuid` AVX bit is a classic bug.

```asm
// file: features.S
    .intel_syntax noprefix
    .text
# unsigned cpu_features(void): bit 0 SSE4.2, bit 1 AVX (usable), bit 2 AVX2, bit 3 FMA,
#                              bit 4 AVX-512F (usable)
    .globl cpu_features
cpu_features:
    push    rbx                     # cpuid writes rbx: callee-saved
    xor     r8d, r8d                # result
    mov     eax, 1
    cpuid
    bt      ecx, 20                 # SSE4.2
    jnc     1f
    or      r8d, 1
1:  mov     r9d, ecx                # keep leaf-1 ecx (FMA bit 12)
    bt      ecx, 27                 # OSXSAVE: may we use xgetbv?
    jnc     .Ldone
    bt      ecx, 28                 # AVX supported by the CPU
    jnc     .Ldone
    xor     ecx, ecx
    xgetbv                          # edx:eax = XCR0
    mov     r10d, eax
    and     eax, 6
    cmp     eax, 6                  # OS saves xmm and ymm state?
    jne     .Ldone
    or      r8d, 2                  # AVX usable
    bt      r9d, 12
    jnc     2f
    or      r8d, 8                  # FMA
2:  mov     eax, 7
    xor     ecx, ecx
    cpuid
    bt      ebx, 5                  # AVX2
    jnc     3f
    or      r8d, 4
3:  bt      ebx, 16                 # AVX-512F
    jnc     .Ldone
    and     r10d, 0xe6              # OS saves opmask and zmm state?
    cmp     r10d, 0xe6
    jne     .Ldone
    or      r8d, 16
.Ldone:
    mov     eax, r8d
    pop     rbx
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: features_main.c
#include <stdio.h>
unsigned cpu_features(void);
int main(void) {
    unsigned f = cpu_features();
    printf("asm:     SSE4.2 %u, AVX %u, AVX2 %u, FMA %u, AVX-512F %u\n",
           f & 1, f >> 1 & 1, f >> 2 & 1, f >> 3 & 1, f >> 4 & 1);
    __builtin_cpu_init();
    printf("builtin: SSE4.2 %d, AVX %d, AVX2 %d, FMA %d, AVX-512F %d\n",
           !!__builtin_cpu_supports("sse4.2"), !!__builtin_cpu_supports("avx"),
           !!__builtin_cpu_supports("avx2"), !!__builtin_cpu_supports("fma"),
           !!__builtin_cpu_supports("avx512f"));
}
```

```console
$ gcc -O2 features_main.c features.S -o features && ./features
asm:     SSE4.2 1, AVX 1, AVX2 1, FMA 1, AVX-512F 0
builtin: SSE4.2 1, AVX 1, AVX2 1, FMA 1, AVX-512F 0
$ qemu-x86_64 -cpu Nehalem ./features
asm:     SSE4.2 1, AVX 0, AVX2 0, FMA 0, AVX-512F 0
builtin: SSE4.2 1, AVX 0, AVX2 0, FMA 0, AVX-512F 0
$ qemu-x86_64 -cpu Haswell ./features 2>/dev/null
asm:     SSE4.2 1, AVX 1, AVX2 1, FMA 1, AVX-512F 0
builtin: SSE4.2 1, AVX 1, AVX2 1, FMA 1, AVX-512F 0
```

QEMU's user-mode emulator is a convenient way to test the *fallback* paths of dispatching code: `-cpu Nehalem` emulates a CPU with SSE4.2 but no AVX, `-cpu Haswell` one with AVX2 and FMA. (`__builtin_cpu_supports` is GCC's and Clang's built-in version of the same checks, including the `xgetbv` part; call `__builtin_cpu_init()` first if you use it in code that may run before constructors.)

### 17.2 GCC function multiversioning

**`target_clones`** compiles one function several times for different targets and generates a **resolver** that picks the best clone when the program is loaded (using `ifunc`, next section):

```c
// file: clones.c
#include <stdio.h>
__attribute__((target_clones("avx2", "sse4.2", "default")))
void scale(float *v, int n, float k) {
    for (int i = 0; i < n; i++) v[i] *= k;
}
int main(void) {
    float v[1000];
    for (int i = 0; i < 1000; i++) v[i] = i;
    scale(v, 1000, 0.5f);
    printf("v[999] = %g\n", v[999]);
}
```

```console
$ gcc -O3 clones.c -o clones && ./clones
v[999] = 499.5
$ nm clones | grep scale | awk '{print $2, $3}'
i scale
t scale.avx2
t scale.default
W scale.resolver
t scale.sse4_2
$ objdump -d -Mintel clones | sed -n '/<scale.avx2.0>:/,/ret/p' | grep -m2 -E 'vmulps|mulps'
$ objdump -d -Mintel clones | sed -n '/<scale.default.2>:/,/ret/p' | grep -m2 -E 'vmulps|mulps'
```

The AVX2 clone multiplies 8 floats per instruction with `vmulps ymm`, the default clone 4 with `mulps xmm`. In **C++**, GCC also supports writing *different bodies* for different targets under the same name (`__attribute__((target("avx2"))) int f()` and `__attribute__((target("default"))) int f()`); in C, use `target_clones` or the `ifunc` attribute directly.

```cpp
// file: fmv.cpp
#include <cstdio>
__attribute__((target("default"))) const char *impl() { return "default (SSE2)"; }
__attribute__((target("sse4.2")))  const char *impl() { return "SSE4.2"; }
__attribute__((target("avx2")))    const char *impl() { return "AVX2"; }
int main() { std::printf("dispatched to: %s\n", impl()); }
```

```console
$ g++ -O2 fmv.cpp -o fmv && ./fmv
dispatched to: AVX2
$ qemu-x86_64 -cpu Nehalem ./fmv
dispatched to: SSE4.2
$ qemu-x86_64 -cpu core2duo ./fmv 2>/dev/null
dispatched to: default (SSE2)
```

### 17.3 `ifunc` in assembly

An **indirect function** (`ifunc`, a GNU extension of ELF) is a symbol whose value is computed at load time by calling a **resolver** function. The dynamic linker (or, in a static program, the startup code) calls the resolver once and stores the result in the GOT; after that, calls go straight to the chosen implementation with no extra cost. glibc uses this for `memcpy`, `strlen`, `memchr` and dozens of other functions. In GAS, mark the symbol with `.type name, @gnu_indirect_function`, and make the symbol's address the resolver:

```asm
// file: ifunc.S
    .intel_syntax noprefix
    .text
# The public function: an ifunc. "Calling" memchr_best calls the chosen version.
    .globl memchr_best
    .type memchr_best, @gnu_indirect_function
    .set memchr_best, memchr_resolver

# The resolver: returns the address of the implementation in rax.
# It runs early (during relocation): keep it simple, no libc calls.
memchr_resolver:
    push    rbx
    mov     eax, 1
    cpuid
    mov     r8d, ecx
    lea     rax, [rip + memchr_sse2]        # default
    bt      r8d, 27                         # OSXSAVE
    jnc     1f
    bt      r8d, 28                         # AVX
    jnc     1f
    xor     ecx, ecx
    xgetbv
    and     eax, 6
    cmp     eax, 6
    lea     rax, [rip + memchr_sse2]
    jne     1f
    mov     eax, 7
    xor     ecx, ecx
    cpuid
    lea     rax, [rip + memchr_sse2]
    bt      ebx, 5                          # AVX2
    jnc     1f
    bt      ebx, 8                          # BMI2 (memchr_avx2 uses bzhi)
    jnc     1f
    lea     rax, [rip + memchr_avx2]
1:  pop     rbx
    ret

# const char *which_memchr(void): name of the implementation the resolver picks
    .globl which_memchr
which_memchr:
    sub     rsp, 8
    call    memchr_resolver         # the same function the loader called
    lea     rdx, [rip + memchr_avx2]
    lea     rcx, [rip + n_avx2]
    cmp     rax, rdx
    lea     rax, [rip + n_sse2]
    cmove   rax, rcx
    add     rsp, 8
    ret
    .section .rodata
n_avx2: .asciz "memchr_avx2"
n_sse2: .asciz "memchr_sse2"
    .section .note.GNU-stack,"",@progbits
```

```c
// file: ifunc_main.c
#include <stdio.h>
#include <string.h>
const void *memchr_best(const void *, int, size_t);
const char *which_memchr(void);
int main(void) {
    const char *text = "the quick brown fox jumps over the lazy dog, then the end";
    printf("implementation: %s\n", which_memchr());
    printf("memchr_best 'z': offset %td\n", (const char *)memchr_best(text, 'z', strlen(text)) - text);
}
```

```console
$ gcc -O2 ifunc_main.c ifunc.S sse_lib.S avx2_lib.S -o ifunc_demo && ./ifunc_demo
implementation: memchr_avx2
memchr_best 'z': offset 37
$ qemu-x86_64 -cpu Nehalem ./ifunc_demo
implementation: memchr_sse2
memchr_best 'z': offset 37
$ readelf -rW ifunc_demo | grep -E 'IRELATIVE|memchr' | awk '{print $3}'
R_X86_64_IRELATIVE
$ readelf -sW ifunc_demo | grep memchr_best | awk '{print $4, $8}'
IFUNC memchr_best
```

The symbol table shows `memchr_best` with type `IFUNC`, and the relocation table an `R_X86_64_IRELATIVE` entry: "call the resolver at this address and store its result" in the GOT slot that `call memchr_best` goes through. The same binary picked the AVX2 version natively and the SSE2 version on the emulated Nehalem.

> **Do not take the address of an ifunc to find out what it resolved to.** The first version of `which_memchr` loaded `[rip + memchr_best@GOTPCREL]` and compared it with `memchr_avx2`; it always said "SSE2". The linker had relaxed that GOT load into a constant: the address of the *resolver* (the symbol's value in the object file), not of the chosen function. For function-pointer equality, the address of an ifunc in an executable is a fixed stub or the resolver's symbol, never the implementation. Ask the resolver, as the final version does.

---

## 18. Reading auto-vectorized compiler output

Compilers vectorize loops automatically. Knowing what they did (and what stopped them) saves you from writing assembly that the compiler would have produced anyway.

| Option | Effect |
|---|---|
| `-O2` (GCC 12+) | vectorizes with the *very cheap* cost model: only when it surely pays and needs no runtime checks |
| `-O3` | full vectorizer (also `-ftree-vectorize` at `-O2`) |
| `-march=x86-64-v3` / `-mavx2 -mfma` / `-march=native` | allow 256-bit vectors and FMA |
| `-mprefer-vector-width=512` | let GCC use `zmm` (it prefers 256 bits even with AVX-512 by default on Intel) |
| `-fopt-info-vec-optimized` / `-fopt-info-vec-missed` | GCC reports which loops it vectorized, or why not |
| `-Rpass=loop-vectorize` / `-Rpass-missed=loop-vectorize` | the same for Clang |
| `-ffast-math`, or just `-fassociative-math -fno-signed-zeros -fno-trapping-math` | allow reordering floating-point reductions |

```c
// file: autovec.c
void saxpy(float *restrict y, const float *restrict x, float a, int n) {
    for (int i = 0; i < n; i++) y[i] = a * x[i] + y[i];
}
void saxpy_alias(float *y, const float *x, float a, int n) {    /* no restrict */
    for (int i = 0; i < n; i++) y[i] = a * x[i] + y[i];
}
float sum(const float *x, int n) {                               /* a reduction */
    float s = 0;
    for (int i = 0; i < n; i++) s += x[i];
    return s;
}
```

```console
$ gcc -O3 -march=x86-64-v3 -fopt-info-vec-optimized -c autovec.c -o /dev/null 2>&1 | sed 's/^autovec.c://'
3:23: optimized: loop vectorized using 32 byte vectors and unroll factor 8
3:23: optimized: epilogue loop vectorized using 16 byte vectors and unroll factor 4
6:23: optimized: loop vectorized using 32 byte vectors and unroll factor 8
6:23: optimized:  loop versioned for vectorization because of possible aliasing
6:23: optimized: epilogue loop vectorized using 16 byte vectors and unroll factor 4
10:23: optimized: loop vectorized using 32 byte vectors and unroll factor 8
```

(The line numbers count the `// file:` comment as line 1: line 3 is `saxpy`'s loop, line 6 `saxpy_alias`'s, line 10 `sum`'s.)

- `saxpy` was vectorized with 32-byte vectors (8 floats), and the remaining elements with a 16-byte *epilogue* loop.
- `saxpy_alias` was vectorized too, but "versioned for aliasing": without `restrict`, `y` and `x` might overlap, so GCC emits a run-time overlap check and keeps a scalar loop for the overlapping case.
- `sum` was "vectorized" as well, and this is where reading the assembly matters. A vector sum adds the elements in a different order, which can change the rounded result, and C requires the source order. GCC 16 therefore uses an **in-order** ("fold-left") reduction: it unrolls by 8, but the additions are still one long chain of scalar `vaddss`. Only with `-ffast-math` (which allows reassociation) does it use `vaddps` on whole vectors:

```console
$ gcc -O3 -march=x86-64-v3 -masm=intel -S autovec.c -o - | sed -n '/^"sum":/,/^"/p' | grep -cE 'vaddss'
15
$ gcc -O3 -march=x86-64-v3 -masm=intel -S autovec.c -o - | sed -n '/^"sum":/,/^"/p' | grep -cE 'vaddps	ymm'
0
$ gcc -O3 -march=x86-64-v3 -ffast-math -masm=intel -S autovec.c -o - | sed -n '/^"sum":/,/^"/p' | grep -cE 'vaddps	ymm'
1
```

The vectorized loop of `saxpy`:

```console
$ gcc -O3 -march=x86-64-v3 -masm=intel -S autovec.c -o - | sed -n '/^"saxpy":/,/^"saxpy_alias":/p' | grep -B1 -A6 'vfmadd'  | head -12
	vmovups	ymm0, YMMWORD PTR [rsi+rax]
	vfmadd213ps	ymm0, ymm1, YMMWORD PTR [rdi+rax]
	vmovups	YMMWORD PTR [rdi+rax], ymm0
	add	rax, 32
	cmp	rdx, rax
	jne	.L4
	lea	eax, [0+rcx*8]
	cmp	r8d, eax
--
	vmovups	xmm4, XMMWORD PTR [rdi+rax*4]
	vfmadd132ps	xmm2, xmm4, XMMWORD PTR [rsi+rax*4]
	vmovups	XMMWORD PTR [rdi+rax*4], xmm2
```

How to read it: the main loop (one `vmovups` load, one `vfmadd…ps ymm` with a memory operand, one store, an index increment of 32 bytes and a compare-and-branch), followed by code for the remaining 0–7 elements, usually a 128-bit step and then scalar `vfmadd…ss` instructions. GCC also peels or checks for the trip count to decide whether the vector loop runs at all. On x86, compilers almost never align the data first (unaligned access is cheap), but they may generate an *epilogue* that is itself vectorized with smaller vectors.

---

## 19. Denormals, FTZ and DAZ

**Denormal** (or *subnormal*) numbers fill the gap between zero and the smallest normal number (`FLT_MIN` ≈ 1.18 × 10⁻³⁸, `DBL_MIN` ≈ 2.2 × 10⁻³⁰⁸) with reduced precision, so that `x − y == 0` only if `x == y`. On Intel CPUs, an operation that has a denormal input or produces a denormal output often takes a **microcode assist** costing about 100 or more cycles instead of 4. Code that slowly decays values toward zero (audio filters, physics damping, iterative solvers) can become 10–100× slower when its values enter the denormal range.

Two MXCSR bits trade correctness for speed:

- **FTZ** (flush to zero, bit 15): denormal *results* are replaced by zero.
- **DAZ** (denormals are zero, bit 6): denormal *inputs* are treated as zero.

```asm
// file: denorm.S
    .intel_syntax noprefix
    .text
# float decay(float x, float m, long n): x = x * m, n times
    .globl decay
decay:
1:  mulss   xmm0, xmm1
    dec     rdi
    jnz     1b
    ret
    .globl set_ftz_daz              # void set_ftz_daz(int on)
set_ftz_daz:
    sub     rsp, 8
    stmxcsr [rsp]
    mov     eax, [rsp]
    and     eax, ~0x8040
    test    edi, edi
    jz      1f
    or      eax, 0x8040             # FTZ (bit 15) | DAZ (bit 6)
1:  mov     [rsp], eax
    ldmxcsr [rsp]
    add     rsp, 8
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: denorm_main.c
#include <stdio.h>
#include <time.h>
float decay(float x, float m, long n);
void set_ftz_daz(int on);
static double now(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
int main(void) {
    const long N = 20000000;
    const float m = 0.9999999f;
    double best_n = 1e9, best_d = 1e9, best_f = 1e9;
    float rn = 0, rd = 0, rf = 0;
    for (int k = 0; k < 3; k++) {
        double t0 = now(); rn = decay(1.0f, m, N);    double t1 = now();
        rd = decay(1e-39f, m, N);                      double t2 = now();
        set_ftz_daz(1);
        rf = decay(1e-39f, m, N);                      double t3 = now();
        set_ftz_daz(0);
        if (t1 - t0 < best_n) best_n = t1 - t0;
        if (t2 - t1 < best_d) best_d = t2 - t1;
        if (t3 - t2 < best_f) best_f = t3 - t2;
    }
    printf("normal values:          %.3f s  result %g\n", best_n, rn);
    printf("denormal values:        %.3f s  result %g\n", best_d, rd);
    printf("denormal with FTZ+DAZ:  %.3f s  result %g\n", best_f, rf);
    printf("denormals more than 5x slower: %s\n", best_d > 5 * best_n ? "yes" : "no");
}
```

```console
$ gcc -O2 denorm_main.c denorm.S -o denorm && ./denorm
normal values:          <any> s  result 0.108227
denormal values:        <any> s  result 1e-39
denormal with FTZ+DAZ:  <any> s  result 0
denormals more than 5x slower: yes
```

On the test machine the denormal run took about 1.1 s against 0.03 s for normal values: more than 30 times slower. With FTZ and DAZ the denormal input is read as zero, so the result is 0 and the speed is normal again: faster, but a different answer. Notice also the denormal result itself: `1e-39 × 0.9999999` rounds back to `1e-39` every time, because a denormal this small has only about 16 significant bits left, far too few to represent a change of 10⁻⁷. That loss of precision is the other price of denormals.

**`-ffast-math` sets FTZ and DAZ for the whole program.** When an *executable* is linked with `-ffast-math` (or `-Ofast`), GCC adds `crtfastmath.o`, whose constructor sets both bits before `main` runs. Every thread created later inherits them. Libraries that rely on denormals silently change behavior:

```c
// file: fastmath.c
#include <stdio.h>
#include <xmmintrin.h>
int main(void) {
    volatile float tiny = 1e-39f;
    printf("MXCSR at main: %#06x, 1e-39f * 1 = %g\n", _mm_getcsr(), tiny * 1.0f);
}
```

```console
$ gcc -O2 fastmath.c -o normal_build && ./normal_build
MXCSR at main: 0x1f80, 1e-39f * 1 = 1e-39
$ gcc -O2 -ffast-math fastmath.c -o fast_build && ./fast_build
MXCSR at main: 0x9fc0, 1e-39f * 1 = 0
```

The fast-math build starts with MXCSR = `0x9fc0` (FTZ, DAZ and the default masks) and treats the denormal as zero. Since GCC 13, building a *shared library* with `-ffast-math` no longer pulls in `crtfastmath.o`, so loading a library cannot change the FTZ/DAZ state of the whole process any more; with older compilers, it could.

The x87 unit has no FTZ/DAZ; denormals there are always handled in full (and slowly). AVX-512 adds no new controls, but some newer instructions (BF16 dot products, FP16 with certain flags) always flush denormals by design.

---

## 20. Comparison with ARM64 NEON

The worked examples in sections 9–14 used the same inputs as the ARM64 guide's NEON chapter, and produced the same outputs (`vadd: 0 101 ... 1010`, `dot: 14000`, `count: 6 'e' and 11 ' '`, `gray: 76 86 151 217`, the transposed rows and the 4×4 matrix). How the two instruction sets express the same ideas:

| Task | x86-64 (SSE/AVX2) | ARM64 NEON |
|---|---|---|
| Registers | 16 `xmm` (128) / `ymm` (256); 32 `zmm` with AVX-512 | 32 `v` registers (128) |
| Lane notation | in the mnemonic: `addps`, `paddb`, `vpaddd` | in the operand: `add v0.4s, v1.4s, v2.4s` |
| Operands | 2-operand destructive (SSE), 3-operand (VEX) | always 3-operand |
| Unaligned loads | `movups` (and VEX memory operands) | `ldr q0`, `ld1` (always allowed) |
| De-interleaving load | none: `pshufb` + `por` ([12.6](#126-rgb-to-gray)) | `ld2`/`ld3`/`ld4` |
| Byte table lookup | `pshufb` (16 entries; in-lane for `ymm`) | `tbl` (up to 64 entries in 4 registers) |
| Broadcast an element | `pshufd x, x, 0`, `vbroadcastss`, `vpbroadcastd` | `dup v0.4s, v1.s[0]` |
| Multiply by one element | broadcast first, then `mulps` | `fmul v0.4s, v1.4s, v2.s[1]` (by element) |
| Fused multiply-add | `vfmadd231ps` (FMA3, not in baseline) | `fmla` (always available) |
| Compare result | lane mask; `pmovmskb` to get bits in a GPR | lane mask; no direct movemask: `shrn`/`umaxv` tricks |
| Horizontal reduction | shuffle + add steps (`movhlps`, `pshufd`), `psadbw` for bytes | `addv`, `umaxv`, `faddp` (one instruction) |
| Saturating add | `paddusb`, `paddsw` | `uqadd`, `sqadd` |
| Widening multiply | `pmullw`/`pmulhw`, `pmaddwd`, `pmaddubsw` | `umull`/`umull2`, `umlal` |
| Narrowing | `packuswb`, `packssdw` (saturate) | `xtn`, `sqxtun`, `shrn` (shift + narrow) |
| Population count | `popcnt` (scalar), `pshufb` nibble table, `vpopcntb` (AVX-512) | `cnt` (per byte) |
| CRC | `crc32` = CRC-32C only | `crc32b`… (CRC-32) and `crc32cb`… (CRC-32C) |
| Tails | scalar loop, `vmaskmovps`, AVX-512 masks | scalar loop; SVE predicates |
| Wider vectors | AVX2 (256), AVX-512/AVX10 (512) | SVE/SVE2 (128–2048, length-agnostic) |
| Feature detection | `cpuid` + `xgetbv`, `ifunc` | `getauxval(AT_HWCAP)`, `ifunc` |

The biggest practical differences: NEON's `ld3` and by-element multiplies make the RGB and matrix kernels shorter; x86's `pmovmskb` makes string searches simpler (one instruction from a vector compare to a bit mask in a general register, then `tzcnt`), and AVX2/AVX-512 give wider vectors on the same core.

---

## 21. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `movaps`/`movdqa` (or a legacy SSE memory operand like `addps xmm0, [m]`) on unaligned data | `SIGSEGV` (general-protection fault) | `movups`/`movdqu`, VEX forms, or align the data (`_Alignas(16)`, `.p2align 4`) |
| Missing `vzeroupper` after AVX code | unrelated SSE code becomes much slower | `vzeroupper` before `ret` and before calling non-VEX code |
| Checking only the `cpuid` AVX bit | `SIGILL` on systems where the OS has AVX disabled | also check OSXSAVE and `xgetbv` (XCR0 & 6 == 6; & 0xe6 for AVX-512) |
| Assuming 256-bit shuffles cross lanes | results come out per 128-bit half | `vpermd`, `vpermq`, `vperm2i128`, or fix up once at the end |
| Using `je` after `ucomisd` for equality | NaN compares "equal" | check `PF` too (`setnp` + `sete`, or `jp` to the not-equal path) |
| Signed condition codes (`jl`, `jg`) after `comisd` | wrong branch | use `jb`, `ja`, `jbe`, `jae` |
| `minps`/`maxps` assumed to be `fmin`/`fmax` | NaN or `-0` results depend on operand order | put the value you want on NaN second, or use explicit NaN handling (AVX10.2: `vminmaxps`) |
| `cvtsd2si` used for C casts | rounds instead of truncating (2.7 → 3) | `cvttsd2si` (the extra `t`) |
| Out-of-range float → int conversion | `INT_MIN`/`LONG_MIN` ("integer indefinite") | range-check first; AVX10.2 has saturating conversions |
| Changing MXCSR rounding and not restoring it | libm and later code give wrong results | save with `stmxcsr`, restore with `ldmxcsr` |
| x87 values left on the stack | NaNs appear in later x87 code | pop everything (`fstp st(0)`); only `st0` for a `long double` return |
| `long double` assumed to be 16 bytes of precision | `LDBL_MANT_DIG` is 64, 6 bytes are padding | it is the 80-bit format; use `__float128` for quad precision |
| `_mm_set_epi32(a, b, c, d)` read in memory order | lanes reversed | `_mm_setr_epi32` is memory order |
| Reusing a gather's mask register | second gather loads nothing (mask was cleared) | reload the mask before every gather |
| Same register as destination, index and mask of a gather | `SIGILL` (`#UD`) | use three different registers |
| SIMD loads reading past the end of a buffer | rare crashes at page boundaries | align down (aligned loads cannot cross a page), check the page offset, or use masked loads |
| One accumulator in a reduction loop | runs at the latency of `addps`, not the throughput | several independent accumulators, combine after the loop |
| Expecting identical results with and without FMA | last-bit differences, test failures | `-ffp-contract=off`, or compare with a tolerance |
| `-ffast-math` in an executable | FTZ/DAZ set for the whole process; denormals become 0 | avoid it, or use the narrower flags you need |
| Values decaying into the denormal range | sudden 10–100× slowdown | add a tiny offset, flush values explicitly, or enable FTZ/DAZ locally |
| GCC reports a reduction "vectorized" | still a chain of scalar `addss` | read the assembly; allow reassociation (`-fassociative-math`) if the precision change is acceptable |
| AVX-512 code on a CPU without it | `SIGILL` | runtime dispatch; test with Intel SDE |

---

## 22. Cheat sheet

```text
SUFFIXES       ss sd = scalar float/double   ps pd = packed float/double
               b w d q = 8/16/32/64-bit integer lanes   us = unsigned saturating
               v prefix = VEX (AVX), 3 operands, zeroes upper bits; EVEX = AVX-512

SCALAR         movss/movsd  addsd subsd mulsd divsd sqrtsd minsd maxsd
               cvtsi2sd  cvtsd2si (MXCSR rounding)  cvttsd2si (truncate)  cvtss2sd cvtsd2ss
               roundsd x, x, imm (0 near 1 floor 2 ceil 3 trunc, +8 no inexact)
               ucomisd/comisd -> ZF PF CF: a>b ja, a>=b jae, unordered PF=1 (jp)
               abs: andpd [0x7fff..]   neg: xorpd [0x8000..]   zero: xorps x, x

MXCSR          default 0x1f80; RC bits 13-14 (00 near, 01 down, 10 up, 11 zero)
               flags IE DE ZE OE UE PE = bits 0-5; DAZ bit 6; FTZ bit 15
               stmxcsr [m] / ldmxcsr [m]

X87            fld/fild/fld1/fldz/fldpi  fstp/fistp/fisttp  faddp fmulp fdivp fsqrt fsin
               fcomip/fucomip -> flags   fnstcw/fldcw   long double = 80-bit, in st0

MOVES          movaps/movdqa (aligned)  movups/movdqu (any)  movq movd  lddqu
               VEX: only vmovaps/vmovdqa check alignment (32 for ymm)

SHUFFLES       pshufd x, x, imm  shufps a, b, imm  unpcklps/unpckhps  punpckl/h bw wd dq qdq
               movhlps movlhps  palignr  pshufb (byte LUT/permute)  insertps  blendps pblendvb
               AVX2: vpermd vpermq vperm2i128 vinserti128 vextracti128 vpbroadcastb/w/d/q

INTEGER        padd/psub (b w d q)  paddus/padds  pmullw pmulld pmuludq pmaddwd pmaddubsw
               pcmpeq/pcmpgt (signed!)  pmovmskb  pminub/pmaxub/pminsd  psadbw  pavgb
               psll/psrl/psra (same count)  vpsllvd (per lane)  pack(us|ss)wb  pmovzx/pmovsx
               ptest (ZF = all zero)  popcnt  crc32 (CRC-32C)

HORIZONTAL     movhlps + addps, movshdup + addss (floats); psadbw vs 0 (bytes)
               pshufd 0x4e / 0xb1 + op (any 32-bit op)

STRINGS        pcmpeqb + pmovmskb + tzcnt/bsf; align down, shift off the leading bits
               pcmpistri x, m, imm: 00 equal-any 04 ranges 08 equal-each 0C substring; +10 negate

AVX/FMA        vfmadd231ps acc, a, b (acc += a*b)  213: a = b*a + c  132: a = a*c + b
               vpgatherdd dst, [base + idx*4], mask (mask cleared; 3 distinct regs)
               vmaskmovps / vpmaskmovd (masked-off lanes never accessed)
               vzeroupper before ret / calling SSE code

AVX-512        zmm0-31, k0-7; op zmm{k1}{z}; [m]{1to16}; {rn-sae}/{rd-sae}/{ru-sae}/{rz-sae}
               vpcmpd/vpcmpud k, a, b, pred  kmovw/kmovq  kortestq  vpcompressd  vpexpandd
               vpternlogd imm (a=0xF0 b=0xCC c=0xAA)  vpdpbusd (VNNI)  vdpbf16ps (BF16)

DETECT         cpuid 1: ecx bit 20 SSE4.2, 27 OSXSAVE, 28 AVX, 12 FMA
               cpuid 7.0: ebx bit 5 AVX2, 16 AVX512F, 30 BW, 31 VL; ecx 11 VNNI
               cpuid 7.1: eax bit 5 AVX512_BF16; edx bit 19 AVX10 -> leaf 0x24 ebx[7:0] version
               xgetbv(0) & 6 == 6 (AVX), & 0xe6 == 0xe6 (AVX-512)
               C: __builtin_cpu_supports("avx2")  target("avx2")  target_clones(...)
               asm: .type f, @gnu_indirect_function / .set f, resolver

COMPILER       -O3 -march=x86-64-v3  -fopt-info-vec-optimized/-missed  -Rpass=loop-vectorize
               -mprefer-vector-width=512  -ffp-contract=off  -fassociative-math  -frounding-math
```

---

## 23. Official references

- Intel® 64 and IA-32 Architectures Software Developer's Manual, Volume 1 (chapters on x87, SSE, AVX, AVX-512 programming) and Volume 2 (instruction reference): <https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html>.
- Intel® Architecture Instruction Set Extensions and Future Features Programming Reference (AVX10.2, APX and other upcoming extensions): <https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html> (same page, "ISE" document).
- Intel® AVX10 Architecture Specification and technical paper: <https://www.intel.com/content/www/us/en/content-details/784267/intel-advanced-vector-extensions-10-intel-avx10-architecture-specification.html>.
- Intel® Intrinsics Guide: <https://www.intel.com/content/www/us/en/docs/intrinsics-guide/>.
- Intel® Software Development Emulator (SDE): <https://www.intel.com/content/www/us/en/developer/articles/tool/software-development-emulator.html>.
- AMD64 Architecture Programmer's Manual, Volumes 1, 4 (128-bit and 256-bit media instructions) and 5 (x87): <https://www.amd.com/en/search/documentation/hub.html> (search "AMD64 Architecture Programmer's Manual").
- System V AMD64 psABI (micro-architecture levels, `__m256`/`__m512` passing, MXCSR and x87 conventions): <https://gitlab.com/x86-psABIs/x86-64-ABI>.
- GCC manual: x86 options (`-march`, `-mavx2`, `-mtls-dialect`, `-mprefer-vector-width`), function attributes (`target`, `target_clones`, `ifunc`) and floating-point options: <https://gcc.gnu.org/onlinedocs/gcc/>.
- GNU `as` manual, i386-dependent features (AVX-512 syntax, `{1to16}`, `{rn-sae}`): <https://sourceware.org/binutils/docs/as/i386_002dDependent.html>.
- IEEE 754-2019, *IEEE Standard for Floating-Point Arithmetic* (rounding, NaN, `minimum`/`maximum`).
- Agner Fog, *Optimizing subroutines in assembly language* and *Instruction tables* (latency and throughput of every instruction on many CPUs): <https://www.agner.org/optimize/>.
- uops.info, measured instruction latencies and port usage: <https://uops.info/>.
