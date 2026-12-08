# x86-64 Assembly: The Instruction Set

This guide covers the general-purpose instructions you use to write real x86-64 code: integer arithmetic (including the full multiply and divide forms and multi-precision arithmetic), logic, shifts and rotates, bit manipulation (`bt*`, `bsf`/`bsr`, `tzcnt`/`lzcnt`, `popcnt`, BMI1, BMI2, ADX), the flags and every condition code, `cmp`/`test`, `setcc`/`cmovcc` and branch-free idioms, branches, loops and jump tables, the string instructions, the stack instructions, `cpuid`, `rdtsc`/`rdtscp`, `rdrand`/`rdseed`, and the legacy oddities and special instructions (`nop` forms, `pause`, `ud2`, `int3`). Each instruction group has a runnable demo that prints what the instructions really do, including the surprising cases.

It is part of the [x86-64 assembly series](README.md). The toolchain, the syntaxes, registers, `mov`/`lea` and addressing modes are in [guide 01](01-foundations-and-toolchain.md); functions, the ABI and system calls in [guide 03](03-functions-abi-and-os.md); floating point and SIMD in [guide 04](04-floating-point-and-simd.md); atomics, encoding and performance in [guide 05](05-advanced-topics.md); privileged instructions in [guide 06](06-system-programming-and-bare-metal.md). Where it helps, the text compares with the [ARM64 guide](../arm64-assembly-guide.md).

> **Every example was run.** Each source file starts with a `// file:` comment (`; file:` for NASM), and the `console` blocks show the real commands and their real output, produced with GCC 16.2.1, Clang 23.1.7, GNU binutils 2.47, NASM 3.02, GDB 17.2, QEMU 11.1.3 and glibc 2.44 on Linux 7.3, on an Intel Core i7-9750HF (Coffee Lake: AVX2, FMA, BMI1/2, ADX, RDRAND/RDSEED; no AVX-512, no CET). In outputs, a line `...` stands for lines left out, and `<any>` marks text that changes from run to run (timings, random numbers, process IDs, temporary file names). Outputs that depend on this CPU (`cpuid`) are labeled as such.

The main syntax is GAS with Intel syntax (`.intel_syntax noprefix`) in `.S` files built with `gcc`; the demos are assembly functions called from small C programs, built with commands like `gcc -O1 demo.c demo.S -o demo`.

## Table of Contents

1. [How to read instruction descriptions](#1-how-to-read-instruction-descriptions)
2. [Addition and subtraction](#2-addition-and-subtraction)
3. [Multiplication](#3-multiplication)
4. [Division](#4-division)
5. [Multi-precision arithmetic](#5-multi-precision-arithmetic)
6. [Logic instructions](#6-logic-instructions)
7. [Shifts and rotates](#7-shifts-and-rotates)
8. [Bit manipulation](#8-bit-manipulation)
9. [The flags in depth](#9-the-flags-in-depth)
10. [`cmp`, `test` and the condition codes](#10-cmp-test-and-the-condition-codes)
11. [`setcc`, `cmovcc` and branch-free code](#11-setcc-cmovcc-and-branch-free-code)
12. [Branches and loops](#12-branches-and-loops)
13. [`switch` with a jump table](#13-switch-with-a-jump-table)
14. [String instructions](#14-string-instructions)
15. [Stack instructions](#15-stack-instructions)
16. [`cpuid`: identifying the processor](#16-cpuid-identifying-the-processor)
17. [Time stamps and random numbers](#17-time-stamps-and-random-numbers)
18. [Legacy instructions and oddities](#18-legacy-instructions-and-oddities)
19. [`nop`, `pause`, `ud2`, `int3` and `hlt`](#19-nop-pause-ud2-int3-and-hlt)
20. [Common pitfalls](#20-common-pitfalls)
21. [Cheat sheet](#21-cheat-sheet)
22. [Official references](#22-official-references)

---

## 1. How to read instruction descriptions

The Intel and AMD manuals describe each instruction with a list of *forms*. This guide uses the same notation:

| Notation | Meaning |
|---|---|
| `r8`, `r16`, `r32`, `r64` | a general-purpose register of that width (`al`, `ax`, `eax`, `rax`, ...) |
| `m8` ... `m64`, `m` | a memory operand of that width (`byte ptr [rdi]`, `qword ptr [rsp + 8]`) |
| `r/m64` | either a 64-bit register or a 64-bit memory operand |
| `imm8`, `imm16`, `imm32`, `imm64` | an immediate (a constant inside the instruction) |
| `rel8`, `rel32` | a signed branch displacement, relative to the *next* instruction |

Four rules explain most "invalid combination" errors:

1. **At most one memory operand.** `add [rdi], [rsi]` does not exist. Load one side into a register first. (String instructions such as `movs` are the exception: their memory operands are implicit.)
2. **Immediates are at most 32 bits, sign-extended to 64.** `add rax, 0xffffffff` is an error, because `0xffffffff` as a sign-extended imm32 would mean −1. Only `mov r64, imm64` (`movabs` in AT&T) takes a full 64-bit constant. Many instructions also have a short `imm8` form (sign-extended), chosen automatically by the assembler.
3. **Both operands have the same size**, except where the instruction says otherwise (`movzx`, `movsx`, shifts by `cl`, ...).
4. **If no register fixes the size, you must say it.** `inc [rdi]` is ambiguous: is it a byte, a word, a dword or a qword? Write `inc qword ptr [rdi]` (GAS Intel), `inc qword [rdi]` (NASM) or `incq (%rdi)` (AT&T).

The assembler enforces these rules:

```asm
// file: bad_forms.S
    .intel_syntax noprefix
    .text
    add     [rdi], [rsi]            # two memory operands
    add     rax, 0xffffffff         # does not fit in a sign-extended imm32
    inc     [rdi]                   # size unknown
    mov     eax, bl                 # sizes differ
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -c bad_forms.S -o bad_forms.o
<any>: Assembler messages:
bad_forms.S:4: Error: operand type mismatch for `add'
bad_forms.S:5: Error: operand type mismatch for `add'
bad_forms.S:6: Error: ambiguous operand size for `inc'
bad_forms.S:7: Error: operand type mismatch for `mov'
```

The same lines with the problems fixed:

```asm
// file: good_forms.S
    .intel_syntax noprefix
    .text
    mov     rax, [rsi]              # load one side first
    add     [rdi], rax
    mov     ecx, 0xffffffff         # 32-bit write zero-extends: rcx = 0x00000000ffffffff
    add     rax, rcx
    inc     qword ptr [rdi]         # explicit size
    movzx   eax, bl                 # widen with movzx (or movsx)
    add     rax, 1                  # imm8 form: 4 bytes
    add     rax, 1000               # imm32 form: 6 bytes
    mov     rax, 0x1122334455667788 # the only imm64 form (10 bytes)
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -c good_forms.S -o good_forms.o && objdump -d -M intel --no-show-raw-insn good_forms.o | tail -n +7
0000000000000000 <.text>:
   0:	mov    rax,QWORD PTR [rsi]
   3:	add    QWORD PTR [rdi],rax
   6:	mov    ecx,0xffffffff
   b:	add    rax,rcx
   e:	inc    QWORD PTR [rdi]
  11:	movzx  eax,bl
  14:	add    rax,0x1
  18:	add    rax,0x3e8
  1e:	movabs rax,0x1122334455667788
```

`objdump --no-show-raw-insn` hides the bytes; drop it to see the encodings. Without it you can check rule 2 yourself: `add rax, 1` is `48 83 c0 01` (imm8), `add rax, 1000` is `48 05 e8 03 00 00` (the short `rax`-only form with an imm32).

### 1.1 Operand size and the upper bits

Guide 01 explained the partial-register rules (see [guide 01](01-foundations-and-toolchain.md)); they matter for every instruction in this guide, so here is the summary again:

- writing a **32-bit** register (`eax`, `r8d`) **zeroes bits 63..32** of the full register;
- writing an **8-bit or 16-bit** register (`al`, `ax`, `r8b`) **keeps** the other bits.

This is why `xor eax, eax` clears all of `rax`, and why compilers prefer 32-bit operations whenever the upper half is known to be zero: the encoding is shorter (no REX.W prefix) and there is no false dependency on the old value.

### 1.2 The test bench used in this guide

Most demos are assembly functions called from a small C program that prints the results. The functions follow the System V ABI, explained in detail in [guide 03](03-functions-abi-and-os.md). What you need here:

- integer arguments arrive in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` (in this order);
- the result is returned in `rax` (and `rdx` for a second 64-bit half);
- `rax`, `rcx`, `rdx`, `rsi`, `rdi`, `r8`–`r11` may be changed freely; `rbx`, `rbp`, `r12`–`r15` must be saved and restored if you use them;
- the direction flag (`DF`) must be clear on entry and exit.

To make the flags visible, many demo functions end with `pushfq; pop rax`, which copies `RFLAGS` into `rax`. The C side then decodes the bits. The positions are: `CF` bit 0, `PF` bit 2, `AF` bit 4, `ZF` bit 6, `SF` bit 7, `DF` bit 10, `OF` bit 11.

```c
// file: flags.h
// Shared helper: decode RFLAGS bits returned by "pushfq; pop rax".
#include <stdint.h>
#include <stdio.h>
static void print_flags(uint64_t f)
{
    printf("CF=%d ZF=%d SF=%d OF=%d PF=%d AF=%d",
           (int)(f & 1), (int)(f >> 6 & 1), (int)(f >> 7 & 1),
           (int)(f >> 11 & 1), (int)(f >> 2 & 1), (int)(f >> 4 & 1));
}
```

Every `.S` file in this guide ends with `.section .note.GNU-stack, "", @progbits`. This empty section tells the linker that the code does not need an executable stack. Without it, GNU `ld` 2.47 prints `missing .note.GNU-stack section implies executable stack` and marks the stack executable, a security weakness (see [guide 05](05-advanced-topics.md)). Compilers emit this line for C files automatically; in hand-written assembly you must add it yourself.

All code in this guide is **position independent** (it uses `[rip + symbol]` for data and works in PIE executables). Note that the GCC used for this guide (openSUSE's GCC 16) produces non-PIE executables by default, while Clang and the GCC of Debian, Ubuntu and Fedora produce PIE; the examples work either way, and several are built with both compilers to prove it.

---

## 2. Addition and subtraction

| Instruction | Operation | Flags |
|---|---|---|
| `add d, s` | `d = d + s` | CF OF SF ZF AF PF |
| `adc d, s` | `d = d + s + CF` | CF OF SF ZF AF PF |
| `sub d, s` | `d = d - s` | CF OF SF ZF AF PF |
| `sbb d, s` | `d = d - s - CF` | CF OF SF ZF AF PF |
| `inc d` | `d = d + 1` | OF SF ZF AF PF, **CF unchanged** |
| `dec d` | `d = d - 1` | OF SF ZF AF PF, **CF unchanged** |
| `neg d` | `d = 0 - d` | CF = (d != 0), others as `sub` |
| `cmp a, b` | computes `a - b`, discards it | like `sub` (see [section 10](#10-cmp-test-and-the-condition-codes)) |

Every form takes `r/m, r`, `r, r/m` or `r/m, imm`. Addition is the same operation for signed and unsigned numbers; only the *interpretation of the flags* differs:

- **CF (carry)** is the unsigned overflow: the true result did not fit (for `sub`, a *borrow*: `a < b` as unsigned).
- **OF (overflow)** is the signed overflow: the result has the wrong sign (adding two positives gave a negative, ...).
- **ZF** is set when the result is zero, **SF** copies its top bit.
- **PF** and **AF** are legacy flags (parity of the low byte; carry out of bit 3, for BCD). See [section 9](#9-the-flags-in-depth).

### 2.1 Demo: watching the flags of 8-bit arithmetic

Eight-bit numbers make overflow easy to see: unsigned bytes go from 0 to 255, signed bytes from −128 to 127.

```asm
// file: arith8.S
// Each function computes an 8-bit result, stores it in *res,
// and returns RFLAGS as it was right after the instruction.
    .intel_syntax noprefix
    .text

    .macro  FLAGS_OUT
    mov     [rdx], al               # mov does not change flags
    pushfq                          # push RFLAGS
    pop     rax                     # return it
    ret
    .endm

    .global add8, sub8, adc8, sbb8, inc8, dec8, neg8
add8:   # uint64_t add8(uint8_t a, uint8_t b, uint8_t *res)
    mov     eax, edi
    add     al, sil
    FLAGS_OUT
sub8:
    mov     eax, edi
    sub     al, sil
    FLAGS_OUT
adc8:   # adc8(a, b, res, carry_in)
    bt      ecx, 0                  # CF = bit 0 of carry_in
    mov     eax, edi
    adc     al, sil
    FLAGS_OUT
sbb8:   # sbb8(a, b, res, borrow_in)
    bt      ecx, 0
    mov     eax, edi
    sbb     al, sil
    FLAGS_OUT
inc8:   # inc8(a, carry_before, res)   -- shows that inc keeps CF
    bt      esi, 0                  # CF = carry_before
    mov     eax, edi
    inc     al
    FLAGS_OUT
dec8:
    bt      esi, 0
    mov     eax, edi
    dec     al
    FLAGS_OUT
neg8:   # neg8(a, unused, res)
    mov     eax, edi
    neg     al
    FLAGS_OUT
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: arith8.c
#include "flags.h"
uint64_t add8(uint8_t, uint8_t, uint8_t *);
uint64_t sub8(uint8_t, uint8_t, uint8_t *);
uint64_t adc8(uint8_t, uint8_t, uint8_t *, int);
uint64_t sbb8(uint8_t, uint8_t, uint8_t *, int);
uint64_t inc8(uint8_t, int, uint8_t *);
uint64_t dec8(uint8_t, int, uint8_t *);
uint64_t neg8(uint8_t, int, uint8_t *);

static void show(const char *what, uint8_t r, uint64_t f)
{
    printf("%-18s -> 0x%02x (u %3u, s %4d)  ", what, r, r, (int8_t)r);
    print_flags(f);
    putchar('\n');
}

int main(void)
{
    uint8_t r; uint64_t f;
    f = add8(100, 27, &r);   show("add 100+27", r, f);
    f = add8(100, 28, &r);   show("add 100+28", r, f);   // signed overflow
    f = add8(200, 100, &r);  show("add 200+100", r, f);  // unsigned overflow
    f = add8(0xff, 1, &r);   show("add 0xff+1", r, f);   // both zero and carry
    f = add8(0x80, 0x80, &r); show("add 0x80+0x80", r, f); // both overflows
    f = sub8(5, 7, &r);      show("sub 5-7", r, f);      // borrow
    f = sub8(0x80, 1, &r);   show("sub 0x80-1", r, f);   // -128-1: signed overflow
    f = adc8(0xff, 0, &r, 1); show("adc 0xff+0+CF", r, f);
    f = sbb8(0, 0, &r, 1);   show("sbb 0-0-CF", r, f);
    f = inc8(0xff, 1, &r);   show("inc 0xff (CF=1)", r, f);
    f = inc8(0xff, 0, &r);   show("inc 0xff (CF=0)", r, f);
    f = dec8(0x80, 0, &r);   show("dec 0x80", r, f);
    f = neg8(5, 0, &r);      show("neg 5", r, f);
    f = neg8(0, 0, &r);      show("neg 0", r, f);
    f = neg8(0x80, 0, &r);   show("neg 0x80", r, f);     // -(-128) overflows
    return 0;
}
```

```console
$ gcc -O1 arith8.c arith8.S -o arith8 && ./arith8
add 100+27         -> 0x7f (u 127, s  127)  CF=0 ZF=0 SF=0 OF=0 PF=0 AF=0
add 100+28         -> 0x80 (u 128, s -128)  CF=0 ZF=0 SF=1 OF=1 PF=0 AF=1
add 200+100        -> 0x2c (u  44, s   44)  CF=1 ZF=0 SF=0 OF=0 PF=0 AF=0
add 0xff+1         -> 0x00 (u   0, s    0)  CF=1 ZF=1 SF=0 OF=0 PF=1 AF=1
add 0x80+0x80      -> 0x00 (u   0, s    0)  CF=1 ZF=1 SF=0 OF=1 PF=1 AF=0
sub 5-7            -> 0xfe (u 254, s   -2)  CF=1 ZF=0 SF=1 OF=0 PF=0 AF=1
sub 0x80-1         -> 0x7f (u 127, s  127)  CF=0 ZF=0 SF=0 OF=1 PF=0 AF=1
adc 0xff+0+CF      -> 0x00 (u   0, s    0)  CF=1 ZF=1 SF=0 OF=0 PF=1 AF=1
sbb 0-0-CF         -> 0xff (u 255, s   -1)  CF=1 ZF=0 SF=1 OF=0 PF=1 AF=1
inc 0xff (CF=1)    -> 0x00 (u   0, s    0)  CF=1 ZF=1 SF=0 OF=0 PF=1 AF=1
inc 0xff (CF=0)    -> 0x00 (u   0, s    0)  CF=0 ZF=1 SF=0 OF=0 PF=1 AF=1
dec 0x80           -> 0x7f (u 127, s  127)  CF=0 ZF=0 SF=0 OF=1 PF=0 AF=1
neg 5              -> 0xfb (u 251, s   -5)  CF=1 ZF=0 SF=1 OF=0 PF=0 AF=1
neg 0              -> 0x00 (u   0, s    0)  CF=0 ZF=1 SF=0 OF=0 PF=1 AF=0
neg 0x80           -> 0x80 (u 128, s -128)  CF=1 ZF=0 SF=1 OF=1 PF=0 AF=0
```

Read the table row by row:

- `100 + 28 = 128` fits in an unsigned byte (CF=0) but not in a signed one: 127 is the largest signed byte, so the result reads as −128 and **OF=1**.
- `200 + 100 = 300` does not fit in 8 bits: the result is `300 − 256 = 44` and **CF=1**. As signed numbers this is `−56 + 100 = 44`, which is correct, so OF=0.
- `0x80 + 0x80` sets both: unsigned `128 + 128` carries out, and signed `−128 + −128` gives 0.
- `5 − 7` borrows (CF=1), and reads as −2 when signed.
- `inc` and `dec` **do not touch CF**: the `inc 0xff` rows differ only in the CF that was there before. Section 5 shows why this is useful.
- `neg` sets CF unless the operand was zero, and `neg 0x80` overflows because +128 is not a signed byte.

### 2.2 Small arithmetic tricks with `add`, `sub` and `lea`

`lea` computes an address expression without touching memory and **without changing flags**. Compilers use it for three-operand additions and small multiplications (guide 01 introduced it):

```asm
    lea     rax, [rdi + rsi]        # rax = rdi + rsi        (add with a separate destination)
    lea     rax, [rdi + rsi*4 + 7]  # rax = rdi + 4*rsi + 7
    lea     rax, [rdi + rdi*2]      # rax = 3*rdi
    lea     eax, [rdi - 1]          # eax = edi - 1, flags untouched
```

`sub` against itself and `xor` against itself both zero a register; `xor eax, eax` is the recognized idiom (2 bytes, breaks dependencies; see [section 6](#6-logic-instructions)).

On ARM64, `add`/`sub` set flags only in their `adds`/`subs` forms; on x86-64, every arithmetic instruction sets the flags. That is why x86 code often has to be careful about the *order* of instructions between a flag-setting instruction and the branch that reads the flags.

---

## 3. Multiplication

x86-64 has two multiply instructions, with several forms:

| Form | Operation | Notes |
|---|---|---|
| `mul r/m64` | `rdx:rax = rax * src` (unsigned) | full 128-bit product |
| `mul r/m32` | `edx:eax = eax * src` | upper halves of `rax`/`rdx` cleared |
| `mul r/m16` | `dx:ax = ax * src` | |
| `mul r/m8` | `ax = al * src` | the 16-bit result goes in `ax`, not `dl:al` |
| `imul r/m64` (one operand) | `rdx:rax = rax * src` (signed) | full 128-bit product |
| `imul r64, r/m64` (two operands) | `dst = dst * src` | low 64 bits only |
| `imul r64, r/m64, imm32` (three operands) | `dst = src * imm` | low 64 bits only; imm8 or imm32 |
| `mulx hi, lo, r/m64` (BMI2) | `hi:lo = rdx * src` (unsigned) | no flags changed; see [section 8](#8-bit-manipulation) |

Things that surprise people:

- The **one-operand forms use fixed registers**: the other factor is always `rax` (or `eax`, `ax`, `al`), and the result always lands in `rdx:rax`. So `mul` destroys `rdx` even when you only want the low half.
- There is **no two-operand unsigned multiply**, because none is needed: the low 64 bits of a product are the same whether the inputs are signed or unsigned. Compilers use `imul` for `unsigned long` multiplications too.
- **Flags**: `mul` and `imul` set **CF = OF = 1 when the result did not fit** in the destination (for one-operand forms: when the upper half is significant). SF, ZF, AF and PF are *undefined*: do not test ZF after `imul`.
- `imul` with a 3-operand immediate form is the cheap way to multiply by a constant into a different register. For 3, 5 and 9, compilers prefer `lea` (`[rax + rax*2]`).

### 3.1 Demo: every multiply form

```asm
// file: mul.S
    .intel_syntax noprefix
    .text
    .global umul128, smul128, mul_low, mul1000, mul_overflows, mul8, mul32
# uint64_t umul128(uint64_t a, uint64_t b, uint64_t *hi)   -- unsigned 128-bit product
umul128:
    mov     rax, rdi
    mov     rcx, rdx                # save hi pointer: mul overwrites rdx
    mul     rsi                     # rdx:rax = rax * rsi
    mov     [rcx], rdx
    ret

# int64_t smul128(int64_t a, int64_t b, int64_t *hi)       -- signed 128-bit product
smul128:
    mov     rax, rdi
    mov     rcx, rdx
    imul    rsi                     # one-operand imul: signed rdx:rax
    mov     [rcx], rdx
    ret

# uint64_t mul_low(uint64_t a, uint64_t b)                  -- two-operand form
mul_low:
    mov     rax, rdi
    imul    rax, rsi
    ret

# int64_t mul1000(int64_t a)                                -- three-operand form
mul1000:
    imul    rax, rdi, 1000
    ret

# int mul_overflows(int64_t a, int64_t b)                   -- OF after imul
mul_overflows:
    imul    rdi, rsi
    seto    al                      # al = 1 if the signed product overflowed
    movzx   eax, al
    ret

# unsigned mul8(uint8_t a, uint8_t b)                       -- al * r/m8 -> ax
mul8:
    mov     eax, 0xdead0000         # show which bits survive
    mov     al, dil
    mul     sil                     # ax = al * sil; bits 31..16 of eax keep 0xdead
    ret

# uint64_t mul32(uint32_t a, uint32_t b)                    -- edx:eax, combined
mul32:
    mov     eax, edi
    mul     esi                     # edx:eax = eax * esi
    shl     rdx, 32
    or      rax, rdx                # eax write zeroed bits 63..32, so OR is safe
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: mul.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t umul128(uint64_t, uint64_t, uint64_t *);
int64_t  smul128(int64_t, int64_t, int64_t *);
uint64_t mul_low(uint64_t, uint64_t);
int64_t  mul1000(int64_t);
int      mul_overflows(int64_t, int64_t);
unsigned mul8(uint8_t, uint8_t);
uint64_t mul32(uint32_t, uint32_t);

int main(void)
{
    uint64_t hi, lo;
    lo = umul128(UINT64_MAX, UINT64_MAX, &hi);
    printf("umul128(max, max)   = 0x%016" PRIx64 "_%016" PRIx64 "\n", hi, lo);
    unsigned __int128 check = (unsigned __int128)UINT64_MAX * UINT64_MAX;
    printf("C __int128 agrees?    %s\n",
           (uint64_t)(check >> 64) == hi && (uint64_t)check == lo ? "yes" : "no");

    int64_t shi, slo;
    slo = smul128(-1, -1, &shi);
    printf("smul128(-1, -1)     = hi %" PRId64 ", lo %" PRId64 "\n", shi, slo);
    lo = umul128(-1, -1, &hi);   // same bits, unsigned
    printf("umul128(-1, -1)     = hi 0x%" PRIx64 ", lo %" PRIu64 "\n", hi, lo);

    printf("mul_low(-3, 7)      = %" PRId64 " (signed view of the low half)\n",
           (int64_t)mul_low((uint64_t)-3, 7));
    printf("mul1000(-42)        = %" PRId64 "\n", mul1000(-42));
    printf("overflow 3e9*3      = %d\n", mul_overflows(3000000000LL, 3));
    printf("overflow 4e9*3e9    = %d\n", mul_overflows(4000000000LL, 3000000000LL));
    printf("mul8(200, 200)      = 0x%08x (40000 = 0x9c40)\n", mul8(200, 200));
    printf("mul32(4e9, 4e9)     = %" PRIu64 "\n", mul32(4000000000u, 4000000000u));
    return 0;
}
```

```console
$ gcc -O1 mul.c mul.S -o mul && ./mul
umul128(max, max)   = 0xfffffffffffffffe_0000000000000001
C __int128 agrees?    yes
smul128(-1, -1)     = hi 0, lo 1
umul128(-1, -1)     = hi 0xfffffffffffffffe, lo 1
mul_low(-3, 7)      = -21 (signed view of the low half)
mul1000(-42)        = -42000
overflow 3e9*3      = 0
overflow 4e9*3e9    = 1
mul8(200, 200)      = 0xdead9c40 (40000 = 0x9c40)
mul32(4e9, 4e9)     = 16000000000000000000
```

Notes on the output:

- The signed and unsigned products of the *same bits* (`-1 * -1` versus `0xffff...ff * 0xffff...ff`) have the same low half but different high halves. That is the only reason two one-operand forms exist.
- `mul8` shows that the 8-bit `mul` writes `ax` and leaves bits 31..16 of `eax` alone (16-bit writes do not zero-extend).

### 3.2 What compilers emit for multiplication by constants

```c
// file: mulconst.c
long times3(long x)  { return x * 3; }
long times10(long x) { return x * 10; }
long times1000(long x) { return x * 1000; }
long times_neg8(long x) { return x * -8; }
```

```console
$ gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables -o - mulconst.c | grep -vE '^\s*\.(file|text|p2align|globl|type|size|ident|section)'
	.intel_syntax noprefix
"times3":
	lea	rax, [rdi+rdi*2]
	ret
"times10":
	lea	rax, [rdi+rdi*4]
	add	rax, rax
	ret
"times1000":
	imul	rax, rdi, 1000
	ret
"times_neg8":
	neg	rdi
	lea	rax, [0+rdi*8]
	ret
```

(GCC 16 puts symbol names in quotes in Intel-syntax output, so that a function named like a register, such as `rax`, cannot be confused with it.) `x * 10` becomes `lea` (×5) plus `add` (×2). `x * -8` becomes a shift and a negation. The CPU multiplier is fast (3 cycles latency on recent Intel and AMD cores), so compilers only use these tricks when they save at least as much.

---

## 4. Division

| Form | Dividend | Quotient | Remainder |
|---|---|---|---|
| `div r/m64` / `idiv r/m64` | `rdx:rax` (128 bits) | `rax` | `rdx` |
| `div r/m32` / `idiv r/m32` | `edx:eax` | `eax` | `edx` |
| `div r/m16` / `idiv r/m16` | `dx:ax` | `ax` | `dx` |
| `div r/m8` / `idiv r/m8` | `ax` | `al` | `ah` |

`div` is unsigned, `idiv` is signed. The **dividend is always twice as wide as the divisor**, so before dividing you must fill the upper half:

- unsigned: `xor edx, edx` (upper half = 0);
- signed: **sign-extend** `rax` into `rdx` with `cqo` (64-bit). The smaller versions are `cdq` (`eax` → `edx:eax`) and `cwd` (`ax` → `dx:ax`).

Their cousins widen *inside* `rax`: `cdqe` (`eax` → `rax`), `cwde` (`ax` → `eax`), `cbw` (`al` → `ax`). AT&T syntax uses different names for all of them:

| Intel | AT&T | Effect |
|---|---|---|
| `cbw` | `cbtw` | `ax = sign_extend(al)` |
| `cwde` | `cwtl` | `eax = sign_extend(ax)` |
| `cdqe` | `cltq` | `rax = sign_extend(eax)` |
| `cwd` | `cwtd` | `dx:ax = sign_extend(ax)` |
| `cdq` | `cltd` | `edx:eax = sign_extend(eax)` |
| `cqo` | `cqto` | `rdx:rax = sign_extend(rax)` |

Signed division **truncates toward zero**, like C: `-7 / 2 = -3` remainder `-1`. The remainder has the sign of the dividend.

### 4.1 Demo: `div`, `idiv` and the widening instructions

```asm
// file: div.S
    .intel_syntax noprefix
    .text
    .global udivmod, sdivmod, div128, sdiv32, widen
# uint64_t udivmod(uint64_t a, uint64_t b, uint64_t *rem)
udivmod:
    mov     rax, rdi
    mov     rcx, rdx                # rem pointer (div uses rdx)
    xor     edx, edx                # dividend = 0:rax
    div     rsi
    mov     [rcx], rdx
    ret

# int64_t sdivmod(int64_t a, int64_t b, int64_t *rem)
sdivmod:
    mov     rax, rdi
    mov     rcx, rdx
    cqo                             # dividend = sign_extend(rax)
    idiv    rsi
    mov     [rcx], rdx
    ret

# uint64_t div128(uint64_t hi, uint64_t lo, uint64_t d, uint64_t *rem)
# (hi:lo) / d; the caller must ensure hi < d, or the quotient does not fit
div128:
    mov     r8, rdx                 # divisor
    mov     rdx, rdi                # high half of the dividend
    mov     rax, rsi                # low half
    div     r8
    mov     [rcx], rdx
    ret

# int32_t sdiv32(int32_t a, int32_t b)
sdiv32:
    mov     eax, edi
    cdq                             # edx:eax = sign_extend(eax)
    idiv    esi
    ret

# int64_t widen(int which, int64_t x)  -- show cbw/cwde/cdqe
widen:
    mov     rax, rsi
    cmp     edi, 1
    je      1f
    cmp     edi, 2
    je      2f
    cdqe                            # which == 3: rax = (int32_t)eax
    ret
1:  cbw                             # ax = (int8_t)al  (upper 48 bits kept!)
    ret
2:  cwde                            # eax = (int16_t)ax, then bits 63..32 = 0
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: div.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t udivmod(uint64_t, uint64_t, uint64_t *);
int64_t  sdivmod(int64_t, int64_t, int64_t *);
uint64_t div128(uint64_t, uint64_t, uint64_t, uint64_t *);
int32_t  sdiv32(int32_t, int32_t);
int64_t  widen(int, int64_t);

int main(void)
{
    uint64_t ur; int64_t sr;
    uint64_t uq = udivmod(1000000007, 10, &ur);
    printf("1000000007 / 10      = %" PRIu64 " rem %" PRIu64 "\n", uq, ur);
    int pairs[][2] = { {7, 2}, {-7, 2}, {7, -2}, {-7, -2} };
    for (int i = 0; i < 4; i++) {
        int64_t q = sdivmod(pairs[i][0], pairs[i][1], &sr);
        printf("%2d / %2d              = %2" PRId64 " rem %2" PRId64
               "   (C: %2d rem %2d)\n", pairs[i][0], pairs[i][1], q, sr,
               pairs[i][0] / pairs[i][1], pairs[i][0] % pairs[i][1]);
    }
    uq = udivmod((uint64_t)-7, 2, &ur);
    printf("div of (uint64)-7 / 2 = %" PRIu64 " (unsigned view)\n", uq);
    // 2^64 * 3 + 5, divided by 7: needs the 128-bit dividend
    uq = div128(3, 5, 7, &ur);
    printf("(3*2^64+5) / 7       = %" PRIu64 " rem %" PRIu64 "\n", uq, ur);
    unsigned __int128 n = ((unsigned __int128)3 << 64) + 5;
    printf("C __int128 agrees?     %s\n",
           (uint64_t)(n / 7) == uq && (uint64_t)(n % 7) == ur ? "yes" : "no");
    printf("sdiv32(-100, 7)      = %d\n", sdiv32(-100, 7));
    printf("cbw  on 0x1111111111111180 = 0x%016" PRIx64 "\n", (uint64_t)widen(1, 0x1111111111111180));
    printf("cwde on 0x1111111111118000 = 0x%016" PRIx64 "\n", (uint64_t)widen(2, 0x1111111111118000));
    printf("cdqe on 0x1111111180000000 = 0x%016" PRIx64 "\n", (uint64_t)widen(3, 0x1111111180000000));
    return 0;
}
```

```console
$ gcc -O1 div.c div.S -o div && ./div
1000000007 / 10      = 100000000 rem 7
 7 /  2              =  3 rem  1   (C:  3 rem  1)
-7 /  2              = -3 rem -1   (C: -3 rem -1)
 7 / -2              = -3 rem  1   (C: -3 rem  1)
-7 / -2              =  3 rem -1   (C:  3 rem -1)
div of (uint64)-7 / 2 = 9223372036854775804 (unsigned view)
(3*2^64+5) / 7       = 7905747460161236407 rem 4
C __int128 agrees?     yes
sdiv32(-100, 7)      = -14
cbw  on 0x1111111111111180 = 0x111111111111ff80
cwde on 0x1111111111118000 = 0x00000000ffff8000
cdqe on 0x1111111180000000 = 0xffffffff80000000
```

Look at the `cbw` line: it sign-extends `al` into `ax` and leaves bits 63..16 untouched, like any 16-bit write. `cwde` writes a 32-bit register, so bits 63..32 become zero. Only `cdqe` produces a clean 64-bit value.

### 4.2 Divide errors: `#DE` becomes `SIGFPE`

Division raises the **divide error exception** (`#DE`, vector 0) in two cases:

1. the divisor is zero;
2. the quotient does not fit in the destination: for `idiv`, `INT64_MIN / -1` (the answer, +2⁶³, is not representable); for `div` with a 128-bit dividend, any case where `rdx >= divisor`.

Linux turns `#DE` into the signal **`SIGFPE`** ("floating-point exception", a historical name: it has nothing to do with floating point here). The default action kills the process and the shell reports status 128 + 8 = 136.

```asm
// file: divzero.S
// Divide by zero without libc: the kernel sends SIGFPE.
    .intel_syntax noprefix
    .global _start
    .text
_start:
    mov     eax, 42
    xor     edx, edx
    xor     ecx, ecx                # divisor = 0
    div     rcx                     # #DE here
    mov     eax, 60                 # never reached
    xor     edi, edi
    syscall
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -nostdlib -static divzero.S -o divzero
$ ulimit -c 0; ./divzero; echo "exit status $?"
bash: line 1: <any> Floating point exception<any>
exit status 136
```

The first line is printed by bash, not by the program: when a child dies from a signal, bash reports it (the number is the process ID). `ulimit -c 0` disables core files; without it, a system configured like this one writes a file named `core` into the current directory and bash adds `(core dumped)`.

A C program can catch the signal and see *why* it happened: the kernel fills `si_code` with `FPE_INTDIV` and `si_addr` with the address of the faulting instruction. You cannot simply return from the handler, because the same `div` would run again; this demo jumps out with `siglongjmp`.

```asm
// file: divtraps.S
    .intel_syntax noprefix
    .text
    .global do_idiv, do_div128
# int64_t do_idiv(int64_t a, int64_t b)
do_idiv:
    mov     rax, rdi
    cqo
    idiv    rsi
    ret
# uint64_t do_div128(uint64_t hi, uint64_t lo, uint64_t d)  -- no rem
do_div128:
    mov     rcx, rdx
    mov     rdx, rdi
    mov     rax, rsi
    div     rcx
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: divtraps.c
#include <setjmp.h>
#include <signal.h>
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
int64_t  do_idiv(int64_t, int64_t);
uint64_t do_div128(uint64_t, uint64_t, uint64_t);

static sigjmp_buf env;
static void on_fpe(int sig, siginfo_t *si, void *ctx)
{
    (void)ctx;
    siglongjmp(env, si->si_code == FPE_INTDIV ? 1 : 2);
    (void)sig;
}

static void try(const char *what, int kind, int64_t a, int64_t b, int64_t c)
{
    int r = sigsetjmp(env, 1);
    if (r == 0) {
        if (kind == 0)
            printf("%-26s = %" PRId64 "\n", what, do_idiv(a, b));
        else
            printf("%-26s = %" PRIu64 "\n", what, do_div128(a, b, c));
    } else {
        printf("%-26s -> SIGFPE (%s)\n", what, r == 1 ? "FPE_INTDIV" : "other");
    }
}

int main(void)
{
    struct sigaction sa = { .sa_sigaction = on_fpe, .sa_flags = SA_SIGINFO };
    sigaction(SIGFPE, &sa, NULL);
    try("100 / 7", 0, 100, 7, 0);
    try("100 / 0", 0, 100, 0, 0);
    try("INT64_MIN / -1", 0, INT64_MIN, -1, 0);
    try("INT64_MIN / 1", 0, INT64_MIN, 1, 0);
    try("(5:0) / 10   (hi < d)", 1, 5, 0, 10);
    try("(10:0) / 10  (hi >= d)", 1, 10, 0, 10);
    return 0;
}
```

```console
$ gcc -O1 divtraps.c divtraps.S -o divtraps && ./divtraps
100 / 7                    = 14
100 / 0                    -> SIGFPE (FPE_INTDIV)
INT64_MIN / -1             -> SIGFPE (FPE_INTDIV)
INT64_MIN / 1              = -9223372036854775808
(5:0) / 10   (hi < d)      = 9223372036854775808
(10:0) / 10  (hi >= d)     -> SIGFPE (FPE_INTDIV)
```

Note that `INT64_MIN / -1` is *undefined behavior* in C; on x86-64 it crashes. ARM64's `sdiv` instead returns `INT64_MIN` and its `udiv`/`sdiv` by zero return 0, without any trap (see [the ARM64 guide](../arm64-assembly-guide.md)). Portable code must check both cases before dividing.

### 4.3 Division is slow; compilers avoid it

A 64-bit `div` costs tens of cycles (on Coffee Lake roughly 35–90 cycles for 64-bit operands; much faster on Ice Lake and Zen 3 and later, around 10–20). Division by a **constant** is turned into a multiplication by a "magic" reciprocal plus shifts:

```c
// file: divconst.c
unsigned long div10(unsigned long x) { return x / 10; }
long sdiv8(long x) { return x / 8; }
unsigned long mod16(unsigned long x) { return x % 16; }
```

```console
$ gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables -o - divconst.c | grep -vE '^\s*\.(file|text|p2align|globl|type|size|ident|section)'
	.intel_syntax noprefix
"div10":
	movabs	rax, -3689348814741910323
	mul	rdi
	mov	rax, rdx
	shr	rax, 3
	ret
"sdiv8":
	test	rdi, rdi
	lea	rax, [rdi+7]
	cmovns	rax, rdi
	sar	rax, 3
	ret
"mod16":
	mov	rax, rdi
	and	eax, 15
	ret
```

- `div10` multiplies by `0xcccccccccccccccd` (≈ 2⁶⁷ / 10, rounded up) and keeps the high half shifted right by 3. `mul` gives the high half for free in `rdx`.
- `sdiv8` cannot simply `sar` by 3, because `sar` rounds toward −∞ and C rounds toward zero; the compiler adds 7 to negative values first (`test` + `lea` + `cmovns`: use `x + 7` if `x` is negative, `x` otherwise).
- `mod16` is just `and 15` for unsigned values.

---

## 5. Multi-precision arithmetic

`adc` and `sbb` chain the carry from one 64-bit "limb" to the next, so you can add numbers of any size. The low limb uses `add`/`sub`, every higher limb uses `adc`/`sbb`.

### 5.1 128-bit and 256-bit addition, subtraction and comparison

```asm
// file: wide.S
    .intel_syntax noprefix
    .text
    .global add128, sub128, add_n, less_n

# unsigned __int128 add128(unsigned __int128 a, unsigned __int128 b)
# a = rsi:rdi, b = rcx:rdx, result in rdx:rax (System V passes __int128 in two registers)
add128:
    mov     rax, rdi
    add     rax, rdx                # low limbs, sets CF
    mov     rdx, rsi
    adc     rdx, rcx                # high limbs + carry
    ret

sub128:
    mov     rax, rdi
    sub     rax, rdx
    mov     rdx, rsi
    sbb     rdx, rcx
    ret

# uint64_t add_n(uint64_t *dst, const uint64_t *a, const uint64_t *b, size_t n)
# dst = a + b, n limbs (little-endian limb order), returns the final carry.
add_n:
    xor     eax, eax                # rax = index, and clears CF
    test    rcx, rcx
    jz      2f
1:  mov     r8, [rsi + rax*8]
    adc     r8, [rdx + rax*8]       # add with the carry of the previous limb
    mov     [rdi + rax*8], r8
    lea     rax, [rax + 1]          # lea: index++ without touching CF
    dec     rcx                     # dec: does not touch CF either; sets ZF
    jnz     1b
2:  setc    al                      # return the carry out
    movzx   eax, al
    ret

# int less_n(const uint64_t *a, const uint64_t *b, size_t n)  -- a < b (unsigned)?
# Subtract without storing: the final borrow is the answer.
less_n:
    xor     eax, eax
    clc
    test    rdx, rdx
    jz      2f
1:  mov     r8, [rdi + rax*8]
    sbb     r8, [rsi + rax*8]
    lea     rax, [rax + 1]
    dec     rdx
    jnz     1b
2:  setc    al
    movzx   eax, al
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: wide.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
typedef unsigned __int128 u128;
u128 add128(u128, u128);
u128 sub128(u128, u128);
uint64_t add_n(uint64_t *, const uint64_t *, const uint64_t *, size_t);
int less_n(const uint64_t *, const uint64_t *, size_t);

static void p128(const char *s, u128 x)
{
    printf("%-22s 0x%016" PRIx64 "_%016" PRIx64 "\n", s, (uint64_t)(x >> 64), (uint64_t)x);
}
static void pn(const char *s, const uint64_t *x, int n)
{
    printf("%-22s", s);
    for (int i = n - 1; i >= 0; i--) printf(" %016" PRIx64, x[i]);
    putchar('\n');
}

int main(void)
{
    u128 a = ((u128)1 << 64) - 1;          // 0x0000..._ffff...
    p128("a", a);
    p128("a + 1", add128(a, 1));
    p128("0 - 1", sub128(0, 1));
    printf("%-22s %s\n", "C agrees on a+1?", add128(a, 1) == a + 1 ? "yes" : "no");

    uint64_t x[4] = { ~0ull, ~0ull, ~0ull, 0x7fffffffffffffffull };
    uint64_t y[4] = { 1, 0, 0, 0 };
    uint64_t z[4];
    uint64_t c = add_n(z, x, y, 4);
    pn("x", x, 4); pn("y", y, 4); pn("x + y", z, 4);
    printf("carry out              %" PRIu64 "\n", c);
    uint64_t m[4] = { ~0ull, ~0ull, ~0ull, ~0ull };
    c = add_n(z, m, y, 4);
    pn("max + 1", z, 4);
    printf("carry out              %" PRIu64 "\n", c);
    printf("x < m ? %d   m < x ? %d   x < x ? %d\n",
           less_n(x, m, 4), less_n(m, x, 4), less_n(x, x, 4));
    return 0;
}
```

```console
$ gcc -O1 wide.c wide.S -o wide && ./wide
a                      0x0000000000000000_ffffffffffffffff
a + 1                  0x0000000000000001_0000000000000000
0 - 1                  0xffffffffffffffff_ffffffffffffffff
C agrees on a+1?       yes
x                      7fffffffffffffff ffffffffffffffff ffffffffffffffff ffffffffffffffff
y                      0000000000000000 0000000000000000 0000000000000000 0000000000000001
x + y                  8000000000000000 0000000000000000 0000000000000000 0000000000000000
carry out              0
max + 1                0000000000000000 0000000000000000 0000000000000000 0000000000000000
carry out              1
x < m ? 1   m < x ? 0   x < x ? 0
```

The loop in `add_n` must not disturb CF between two `adc`s. That rules out `add rax, 1` and `cmp`; it allows `lea` (no flags at all), `inc`/`dec` (all flags except CF) and `mov`. This is the classic reason why `inc` and `dec` leave CF alone.

> **Performance note.** On older Intel cores (before Sandy Bridge), reading CF after `dec` wrote the other flags caused a *partial flags stall*. Modern cores handle it well, and GMP's hand-written loops use exactly this `adc` + `dec`/`jnz` pattern. ADX (`adcx`/`adox`, [section 8.6](#86-adx-two-independent-carry-chains)) goes further and gives you two carry chains.

### 5.2 Multiplying a big number by a 64-bit word

`mul` gives a 128-bit product; adding the high half into the next limb with `adc` multiplies a whole array by one word. Guide 07 uses this to compute 100! ([guide 07](07-projects-exercises-reference.md)).

```asm
// file: mul_1.S
    .intel_syntax noprefix
    .text
    .global mul_1
# uint64_t mul_1(uint64_t *x, size_t n, uint64_t m)
# x = x * m in place, returns the limb that overflowed (the new top limb).
mul_1:
    mov     r8, rdx                 # m (mul needs rdx)
    xor     ecx, ecx                # carry limb
    xor     r9d, r9d                # index
    test    rsi, rsi
    jz      2f
1:  mov     rax, [rdi + r9*8]
    mul     r8                      # rdx:rax = x[i] * m
    add     rax, rcx                # + carry from the previous limb
    adc     rdx, 0                  # propagate into the high half (cannot overflow)
    mov     [rdi + r9*8], rax
    mov     rcx, rdx                # high half becomes the next carry
    inc     r9
    cmp     r9, rsi
    jb      1b
2:  mov     rax, rcx
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: mul_1.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t mul_1(uint64_t *, size_t, uint64_t);
int main(void)
{
    // 2^64 - 1 = 18446744073709551615; square it by multiplying by itself
    uint64_t x[2] = { UINT64_MAX, 0 };
    uint64_t top = mul_1(x, 1, UINT64_MAX);
    x[1] = top;
    printf("(2^64-1)^2 = 0x%016" PRIx64 "_%016" PRIx64 "\n", x[1], x[0]);
    // 20! fits in 64 bits, 25! does not
    uint64_t f[2] = { 1, 0 };
    for (uint64_t i = 2; i <= 25; i++) {
        uint64_t t = mul_1(f, 2, i);
        (void)t;
    }
    unsigned __int128 v = ((unsigned __int128)f[1] << 64) | f[0];
    char buf[64], *p = buf + 63; *p = 0;
    do { *--p = '0' + (int)(v % 10); v /= 10; } while (v);
    printf("25!        = %s\n", p);
    return 0;
}
```

```console
$ gcc -O1 mul_1.c mul_1.S -o mul_1 && ./mul_1
(2^64-1)^2 = 0xfffffffffffffffe_0000000000000001
25!        = 15511210043330985984000000
```

The `adc rdx, 0` cannot overflow: the largest possible high half of a 64×64 product is `2⁶⁴ − 2`, so adding a carry of 1 still fits.

---
## 6. Logic instructions

| Instruction | Operation | Flags |
|---|---|---|
| `and d, s` | `d &= s` | CF=0, OF=0, SF ZF PF from the result, AF undefined |
| `or d, s` | `d \|= s` | same |
| `xor d, s` | `d ^= s` | same |
| `not d` | `d = ~d` | **no flags changed** |
| `test a, b` | computes `a & b`, discards it | like `and` |

Notice that `not` changes no flags at all, while `neg` (arithmetic) does. To invert bits *and* get flags, use `xor d, -1`.

Common idioms:

| Idiom | Meaning | Why |
|---|---|---|
| `xor eax, eax` | `rax = 0` | 2 bytes, recognized as dependency-breaking, clears CF/OF and sets ZF |
| `test rax, rax` then `jz` / `js` | is `rax` zero / negative? | shorter than `cmp rax, 0` and macro-fuses with the branch |
| `test al, 1` then `jnz` | is `al` odd? | tests one bit without changing `al` |
| `and eax, 0xff` | keep the low byte | `movzx eax, al` does the same and is often better |
| `mov eax, eax` | zero-extend `eax` into `rax` | `and rax, 0xffffffff` cannot be encoded (imm32 is sign-extended) |
| `or rax, -1` | `rax = -1` | 4 bytes, but depends on the old value; `mov rax, -1` (7 bytes) does not |
| `xor eax, 0x20` | flip bit 5 (ASCII case of a letter) | |
| `and rax, -16` | round down to a multiple of 16 | the immediate `-16` is sign-extended to `0xffff...fff0` |

### 6.1 Demo: logic and its flags

```asm
// file: logic.S
    .intel_syntax noprefix
    .text
    .global flags_and, flags_test, not_keeps_flags, zext32, round_up16, ascii_toggle
# uint64_t flags_and(uint64_t a, uint64_t b, uint64_t *res)
flags_and:
    stc                             # set CF = 1 first, to see "and" clear it
    and     rdi, rsi
    mov     [rdx], rdi
    pushfq
    pop     rax
    ret

# uint64_t flags_test(uint64_t a, uint64_t b) -- test never writes a register
flags_test:
    test    rdi, rsi
    pushfq
    pop     rax
    ret

# uint64_t not_keeps_flags(uint64_t a, uint64_t *res)
not_keeps_flags:
    xor     eax, eax                # ZF = 1
    stc                             # CF = 1
    not     rdi                     # flags stay as they were
    mov     [rsi], rdi
    pushfq
    pop     rax
    ret

# uint64_t zext32(uint64_t x)  -- keep the low 32 bits
zext32:
    mov     eax, edi
    ret

# uint64_t round_up16(uint64_t x)  -- (x + 15) & ~15
round_up16:
    lea     rax, [rdi + 15]
    and     rax, -16
    ret

# void ascii_toggle(char *s)  -- flip the case of ASCII letters in place
ascii_toggle:
1:  movzx   eax, byte ptr [rdi]
    test    al, al
    jz      3f
    mov     ecx, eax
    or      ecx, 0x20               # fold to lower case
    sub     ecx, 'a'
    cmp     ecx, 'z' - 'a'          # unsigned compare: 0..25 means a letter
    ja      2f
    xor     al, 0x20
    mov     [rdi], al
2:  inc     rdi
    jmp     1b
3:  ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: logic.c
#include "flags.h"
#include <inttypes.h>
uint64_t flags_and(uint64_t, uint64_t, uint64_t *);
uint64_t flags_test(uint64_t, uint64_t);
uint64_t not_keeps_flags(uint64_t, uint64_t *);
uint64_t zext32(uint64_t);
uint64_t round_up16(uint64_t);
void ascii_toggle(char *);

int main(void)
{
    uint64_t r, f;
    f = flags_and(0xf0, 0x0f, &r);
    printf("0xf0 and 0x0f = %-6" PRIu64 "  ", r); print_flags(f); putchar('\n');
    f = flags_and(-1, 0x8000000000000000, &r);
    printf("-1 and 2^63   = 0x%" PRIx64 "  ", r); print_flags(f); putchar('\n');
    f = flags_test(6, 1);
    printf("test 6, 1            "); print_flags(f); printf("  (6 is even)\n");
    f = flags_test(7, 1);
    printf("test 7, 1            "); print_flags(f); printf("  (7 is odd)\n");
    f = not_keeps_flags(0, &r);
    printf("not 0 = 0x%" PRIx64 " ", r); print_flags(f); printf("  (flags from before)\n");
    printf("zext32(0x123456789abcdef0) = 0x%" PRIx64 "\n", zext32(0x123456789abcdef0));
    printf("round_up16: %" PRIu64 " %" PRIu64 " %" PRIu64 "\n",
           round_up16(0), round_up16(1), round_up16(16));
    char s[] = "Hello, World! 123 [x86-64]";
    ascii_toggle(s);
    printf("ascii_toggle: %s\n", s);
    return 0;
}
```

```console
$ gcc -O1 logic.c logic.S -o logic && ./logic
0xf0 and 0x0f = 0       CF=0 ZF=1 SF=0 OF=0 PF=1 AF=0
-1 and 2^63   = 0x8000000000000000  CF=0 ZF=0 SF=1 OF=0 PF=1 AF=0
test 6, 1            CF=0 ZF=1 SF=0 OF=0 PF=1 AF=0  (6 is even)
test 7, 1            CF=0 ZF=0 SF=0 OF=0 PF=0 AF=0  (7 is odd)
not 0 = 0xffffffffffffffff CF=1 ZF=1 SF=0 OF=0 PF=1 AF=0  (flags from before)
zext32(0x123456789abcdef0) = 0x9abcdef0
round_up16: 0 16 16
ascii_toggle: hELLO, wORLD! 123 [X86-64]
```

`ascii_toggle` contains a classic trick: to test `'a' <= c && c <= 'z'` with one branch, subtract `'a'` and compare **unsigned** against 25. Values below `'a'` wrap around to huge unsigned numbers, so a single `ja` rejects both sides. Also note that the characters `[` and `]` survive: their case-folded forms (`{`, `}`) are not letters.

---

## 7. Shifts and rotates

| Instruction | Operation | Notes |
|---|---|---|
| `shl d, n` / `sal d, n` | shift left, fill with 0 | the same instruction (same encoding) |
| `shr d, n` | logical shift right, fill with 0 | unsigned divide by 2ⁿ (rounding down) |
| `sar d, n` | arithmetic shift right, fill with copies of the sign bit | signed divide by 2ⁿ, rounding toward −∞ |
| `rol d, n` / `ror d, n` | rotate left / right | bits that leave one end enter the other |
| `rcl d, n` / `rcr d, n` | rotate through carry | rotates the (size+1)-bit value CF:d |
| `shld d, s, n` | shift `d` left, filling from the top bits of `s` | "double precision" shift; `s` unchanged |
| `shrd d, s, n` | shift `d` right, filling from the low bits of `s` | |
| `shlx`/`shrx`/`sarx d, s, c` (BMI2) | `d = s << c` etc. | count in any register, no flags; see [section 8.5](#85-bmi2) |
| `rorx d, s, imm` (BMI2) | rotate right by an immediate | no flags |

The count `n` is either an **immediate** (`imm8`) or the register **`cl`**, and nothing else. `shl rax, rcx` is not valid: write `shl rax, cl`. (BMI2 `shlx` lifts this restriction.)

### 7.1 The count is masked

The CPU uses only the low bits of the count:

- 64-bit operands: `count & 63`;
- 32-, 16- and 8-bit operands: `count & 31`.

So `shl rax, 64` does **nothing**, and `shl eax, 32` does nothing either. For 8- and 16-bit operands the count is still masked with 31, so `shl al, 9` really shifts by 9 and gives 0.

In C, shifting by the width of the type or more is **undefined behavior**, exactly because CPUs disagree: ARM64 also masks (`lsl x0, x1, x2` uses `x2 mod 64`), but 32-bit ARM uses the low *byte* of the count, so a shift by 32..255 gives 0. Never rely on either in C.

Flags after a shift:

- **CF** = the last bit shifted out;
- **OF** is defined only for 1-bit shifts (for `shl`, it is set when the sign changed);
- SF, ZF, PF are set from the result;
- **if the masked count is 0, no flags change at all.** This makes `shl reg, cl` depend on the old flags, one reason why compilers prefer `shlx` when BMI2 is available.

### 7.2 Demo: shifts, masking and flags

```asm
// file: shifts.S
    .intel_syntax noprefix
    .text
    .global shl64, shl32, shl8, shr64, sar64, shl_cf, shl_zero_count
# uint64_t shl64(uint64_t x, unsigned n)
shl64:
    mov     rax, rdi
    mov     ecx, esi
    shl     rax, cl
    ret
# uint32_t shl32(uint32_t x, unsigned n)
shl32:
    mov     eax, edi
    mov     ecx, esi
    shl     eax, cl
    ret
# uint8_t shl8(uint8_t x, unsigned n)
shl8:
    mov     eax, edi
    mov     ecx, esi
    shl     al, cl
    movzx   eax, al
    ret
shr64:
    mov     rax, rdi
    mov     ecx, esi
    shr     rax, cl
    ret
sar64:
    mov     rax, rdi
    mov     ecx, esi
    sar     rax, cl
    ret
# int shl_cf(uint64_t x)  -- CF after shl x, 1 = the old top bit
shl_cf:
    shl     rdi, 1
    setc    al
    movzx   eax, al
    ret
# int shl_zero_count(void) -- a shift by 0 leaves CF alone
shl_zero_count:
    xor     ecx, ecx                # (xor clears CF, so it must come first)
    mov     edx, 5
    stc
    shl     edx, cl                 # count 0: flags unchanged, CF still 1
    setc    al
    movzx   eax, al
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: shifts.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t shl64(uint64_t, unsigned);
uint32_t shl32(uint32_t, unsigned);
uint8_t  shl8(uint8_t, unsigned);
uint64_t shr64(uint64_t, unsigned);
int64_t  sar64(int64_t, unsigned);
int shl_cf(uint64_t);
int shl_zero_count(void);

int main(void)
{
    printf("shl64(1, 63) = 0x%016" PRIx64 "\n", shl64(1, 63));
    printf("shl64(1, 64) = 0x%016" PRIx64 "   (64 & 63 = 0)\n", shl64(1, 64));
    printf("shl64(1, 65) = 0x%016" PRIx64 "   (65 & 63 = 1)\n", shl64(1, 65));
    printf("shl32(1, 32) = 0x%08" PRIx32 "           (32 & 31 = 0)\n", shl32(1, 32));
    printf("shl8(1, 7)   = 0x%02x\n", shl8(1, 7));
    printf("shl8(1, 8)   = 0x%02x                 (8-bit: not masked to 3 bits)\n", shl8(1, 8));
    printf("shl8(1, 32)  = 0x%02x                 (32 & 31 = 0)\n", shl8(1, 32));
    printf("shr64(-16, 2) = %" PRIu64 "\n", shr64((uint64_t)-16, 2));
    printf("sar64(-16, 2) = %" PRId64 "\n", sar64(-16, 2));
    printf("sar64(-1, 10) = %" PRId64 "    (rounds toward -inf, unlike -1/1024 == 0)\n",
           sar64(-1, 10));
    printf("sar64(-7, 1)  = %" PRId64 "    (C: -7/2 = %d)\n", sar64(-7, 1), -7 / 2);
    printf("CF after shl 0x8000000000000000, 1 = %d\n", shl_cf(0x8000000000000000));
    printf("CF after a shift by 0 (was 1)     = %d\n", shl_zero_count());
    return 0;
}
```

```console
$ gcc -O1 shifts.c shifts.S -o shifts && ./shifts
shl64(1, 63) = 0x8000000000000000
shl64(1, 64) = 0x0000000000000001   (64 & 63 = 0)
shl64(1, 65) = 0x0000000000000002   (65 & 63 = 1)
shl32(1, 32) = 0x00000001           (32 & 31 = 0)
shl8(1, 7)   = 0x80
shl8(1, 8)   = 0x00                 (8-bit: not masked to 3 bits)
shl8(1, 32)  = 0x01                 (32 & 31 = 0)
shr64(-16, 2) = 4611686018427387900
sar64(-16, 2) = -4
sar64(-1, 10) = -1    (rounds toward -inf, unlike -1/1024 == 0)
sar64(-7, 1)  = -4    (C: -7/2 = -3)
CF after shl 0x8000000000000000, 1 = 1
CF after a shift by 0 (was 1)     = 1
```

### 7.3 Rotates, including `rcl` and `rcr`

`rol`/`ror` rotate within the operand. `rcl`/`rcr` rotate a value that is **one bit wider**: CF acts as an extra bit. A 64-bit `rcl` by 1 moves the top bit into CF and the old CF into bit 0; this is how you shift a multi-word number left by one bit (`shl` on the low word, then `rcl` on each higher word).

Details worth knowing:

- Rotate counts are masked like shift counts (`& 63` or `& 31`). For `rcl`/`rcr` on 8- and 16-bit operands, the masked count is then taken modulo 9 or 17 (the width of the rotated value).
- `rol`/`ror` change only CF and OF (OF only defined for count 1). SF, ZF and PF are **not** changed.
- `rcl`/`rcr` by more than 1 are slow (microcoded, about 6–11 cycles on Intel); by 1 they are cheap.
- `bswap` (byte reversal, guide 01) and `rol ax, 8` (swap the two bytes of a 16-bit value) are related tricks. `bswap` on a 16-bit register is undefined; use `rol ax, 8` or `xchg al, ah`.

```asm
// file: rotates.S
    .intel_syntax noprefix
    .text
    .global rol64, ror32, rcl_once, shl1_wide, swap16, rot_flags
rol64:                              # uint64_t rol64(uint64_t x, unsigned n)
    mov     rax, rdi
    mov     ecx, esi
    rol     rax, cl
    ret
ror32:                              # uint32_t ror32(uint32_t x, unsigned n)
    mov     eax, edi
    mov     ecx, esi
    ror     eax, cl
    ret
# uint64_t rcl_once(uint64_t x, int cf_in, int *cf_out)
rcl_once:
    bt      esi, 0                  # CF = cf_in
    mov     rax, rdi
    rcl     rax, 1                  # rax = x << 1 | cf_in, CF = old top bit
    setc    cl
    movzx   ecx, cl
    mov     [rdx], ecx
    ret
# void shl1_wide(uint64_t *x, size_t n)  -- shift an n-limb number left by 1
shl1_wide:
    clc                             # the bit entering limb 0 is 0
    test    rsi, rsi
    jz      2f
1:  rcl     qword ptr [rdi], 1      # memory operand, count 1
    lea     rdi, [rdi + 8]
    dec     rsi                     # keeps CF for the next limb
    jnz     1b
2:  ret
# uint16_t swap16(uint16_t x)
swap16:
    mov     eax, edi
    rol     ax, 8
    ret
# int rot_flags(void): does rol change ZF?  returns ZF after "rol"
rot_flags:
    xor     eax, eax                # ZF = 1
    mov     edx, 1
    rol     edx, 1                  # result 2 is not zero, but ZF is not updated
    setz    al
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: rotates.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t rol64(uint64_t, unsigned);
uint32_t ror32(uint32_t, unsigned);
uint64_t rcl_once(uint64_t, int, int *);
void shl1_wide(uint64_t *, size_t);
uint16_t swap16(uint16_t);
int rot_flags(void);

int main(void)
{
    printf("rol64(0x8000000000000001, 4) = 0x%016" PRIx64 "\n", rol64(0x8000000000000001, 4));
    printf("ror32(0x12345678, 8)         = 0x%08" PRIx32 "\n", ror32(0x12345678, 8));
    int cf;
    uint64_t r = rcl_once(0x8000000000000000, 1, &cf);
    printf("rcl(0x8000000000000000, 1) with CF=1 = 0x%" PRIx64 ", CF out = %d\n", r, cf);
    uint64_t w[3] = { 0x8000000000000001, 0xffffffffffffffff, 0x1 };
    shl1_wide(w, 3);
    printf("192-bit << 1 = %016" PRIx64 " %016" PRIx64 " %016" PRIx64 "\n", w[2], w[1], w[0]);
    printf("swap16(0xabcd) = 0x%04x\n", swap16(0xabcd));
    printf("ZF after rol (was 1, result 2) = %d\n", rot_flags());
    return 0;
}
```

```console
$ gcc -O1 rotates.c rotates.S -o rotates && ./rotates
rol64(0x8000000000000001, 4) = 0x0000000000000018
ror32(0x12345678, 8)         = 0x78123456
rcl(0x8000000000000000, 1) with CF=1 = 0x1, CF out = 1
192-bit << 1 = 0000000000000003 ffffffffffffffff 0000000000000002
swap16(0xabcd) = 0xcdab
ZF after rol (was 1, result 2) = 1
```

C has no rotate operator, but compilers recognize the pattern `(x << n) | (x >> (64 - n))` (with `n` masked) and emit `rol`. C++20 has `std::rotl`; in C, write the pattern and check the output.

### 7.4 Double-precision shifts: `shld` and `shrd`

`shld d, s, n` shifts `d` left by `n` and fills the vacated low bits with the **top** `n` bits of `s`. `shrd d, s, n` shifts right and fills the high bits from the **low** bits of `s`. Together they shift a 128-bit value held in two registers, without any `or`:

```asm
// file: shld.S
    .intel_syntax noprefix
    .text
    .global shl128, shr128, extract64
# unsigned __int128 shl128(unsigned __int128 x, unsigned n)   x = rsi:rdi, n = edx, 0 <= n < 128
shl128:
    mov     rax, rdi                # low
    mov     rcx, rdx                # count in cl
    mov     rdx, rsi                # high
    shld    rdx, rax, cl            # high = high << n | low >> (64 - n)
    shl     rax, cl                 # low <<= n            (both use n & 63)
    test    cl, 64                  # n >= 64?
    jz      1f
    mov     rdx, rax                # then high = low << (n - 64), low = 0
    xor     eax, eax
1:  ret

# unsigned __int128 shr128(unsigned __int128 x, unsigned n)
shr128:
    mov     rax, rdi
    mov     rcx, rdx
    mov     rdx, rsi
    shrd    rax, rdx, cl            # low = low >> n | high << (64 - n)
    shr     rdx, cl
    test    cl, 64
    jz      1f
    mov     rax, rdx
    xor     edx, edx
1:  ret

# uint64_t extract64(const uint64_t *bits, unsigned pos)  -- 64 bits starting at bit pos
extract64:
    mov     ecx, esi
    shr     esi, 6                  # limb index
    mov     rax, [rdi + rsi*8]
    mov     rdx, [rdi + rsi*8 + 8]
    shrd    rax, rdx, cl            # cl & 63 = bit offset inside the limb
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: shld.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
typedef unsigned __int128 u128;
u128 shl128(u128, unsigned);
u128 shr128(u128, unsigned);
uint64_t extract64(const uint64_t *, unsigned);

int main(void)
{
    u128 x = ((u128)0x0123456789abcdef << 64) | 0xfedcba9876543210;
    unsigned ns[] = { 0, 4, 63, 64, 100, 127 };
    int ok = 1;
    for (int i = 0; i < 6; i++) {
        u128 a = shl128(x, ns[i]), b = shr128(x, ns[i]);
        printf("n=%3u  shl: %016" PRIx64 "_%016" PRIx64 "  shr: %016" PRIx64 "_%016" PRIx64 "\n",
               ns[i], (uint64_t)(a >> 64), (uint64_t)a, (uint64_t)(b >> 64), (uint64_t)b);
        ok &= a == x << ns[i] && b == x >> ns[i];
    }
    printf("all match C: %s\n", ok ? "yes" : "no");
    uint64_t bits[2] = { 0xfedcba9876543210, 0x0123456789abcdef };
    printf("extract64 at bit 8:  %016" PRIx64 "\n", extract64(bits, 8));
    printf("extract64 at bit 32: %016" PRIx64 "\n", extract64(bits, 32));
    return 0;
}
```

```console
$ gcc -O1 shld.c shld.S -o shld && ./shld
n=  0  shl: 0123456789abcdef_fedcba9876543210  shr: 0123456789abcdef_fedcba9876543210
n=  4  shl: 123456789abcdeff_edcba98765432100  shr: 00123456789abcde_ffedcba987654321
n= 63  shl: ff6e5d4c3b2a1908_0000000000000000  shr: 0000000000000000_02468acf13579bdf
n= 64  shl: fedcba9876543210_0000000000000000  shr: 0000000000000000_0123456789abcdef
n=100  shl: 6543210000000000_0000000000000000  shr: 0000000000000000_0000000000123456
n=127  shl: 0000000000000000_0000000000000000  shr: 0000000000000000_0000000000000000
all match C: yes
extract64 at bit 8:  effedcba98765432
extract64 at bit 32: 89abcdeffedcba98
```

The `test cl, 64` correction is needed because the hardware masks the count to 6 bits: for `n = 100` both `shld` and `shl` actually shift by 36. Compilers generate exactly this sequence (often with `cmov`) for `__int128` shifts.

---

## 8. Bit manipulation

### 8.1 Bit test: `bt`, `bts`, `btr`, `btc`

| Instruction | Effect |
|---|---|
| `bt base, off` | CF = bit `off` of `base` |
| `bts base, off` | CF = bit, then set it to 1 |
| `btr base, off` | CF = bit, then reset it to 0 |
| `btc base, off` | CF = bit, then complement it |

The offset is an `imm8` or a register. With a **register base**, the offset is taken modulo the operand size. With a **memory base and a register offset**, the operand is a *bit string* of any length: the offset is a signed 64-bit number, and `bt [rdi], rsi` can address bit 1,000,000 (or a negative bit) relative to `rdi`. With an immediate offset and a memory base, the offset is masked like the register case.

The memory form with a register offset is slow (about 10 micro-operations on Intel), so compilers rarely use it; they compute the byte address and use the register form. With a `lock` prefix, `bts`/`btr`/`btc` on memory are atomic (see [guide 05](05-advanced-topics.md)).

```asm
// file: bittest.S
    .intel_syntax noprefix
    .text
    .global bit_get, bit_set_mem, bit_set_reg, bit_toggle_all
# int bit_get(const void *bits, int64_t i)  -- bit string, any (even negative) index
bit_get:
    xor     eax, eax
    bt      qword ptr [rdi], rsi
    setc    al
    ret
# int bit_set_mem(void *bits, int64_t i)  -- set bit i, return the old value
bit_set_mem:
    xor     eax, eax
    bts     qword ptr [rdi], rsi
    setc    al
    ret
# uint64_t bit_set_reg(uint64_t x, unsigned i)  -- register form: i & 63
bit_set_reg:
    mov     rax, rdi
    bts     rax, rsi
    ret
# uint64_t bit_toggle_all(uint64_t x) -- btc with immediates
bit_toggle_all:
    mov     rax, rdi
    btc     rax, 0
    btc     rax, 63
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: bittest.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
int bit_get(const void *, int64_t);
int bit_set_mem(void *, int64_t);
uint64_t bit_set_reg(uint64_t, unsigned);
uint64_t bit_toggle_all(uint64_t);

int main(void)
{
    uint8_t set[32] = { 0 };          // a 256-bit set
    int old1 = bit_set_mem(set, 100);
    int old2 = bit_set_mem(set, 100);
    printf("bts bit 100: old %d, then old %d; byte 12 = 0x%02x (100 = 12*8 + 4)\n",
           old1, old2, set[12]);
    printf("bt bit 100 from base set+16, offset -28: %d\n", bit_get(set + 16, -28));
    printf("bts reg, 64 sets bit %d: 0x%" PRIx64 "\n", 64 & 63, bit_set_reg(0, 64));
    printf("btc bits 0 and 63 of 0: 0x%016" PRIx64 "\n", bit_toggle_all(0));
    return 0;
}
```

```console
$ gcc -O1 bittest.c bittest.S -o bittest && ./bittest
bts bit 100: old 0, then old 1; byte 12 = 0x10 (100 = 12*8 + 4)
bt bit 100 from base set+16, offset -28: 1
bts reg, 64 sets bit 0: 0x1
btc bits 0 and 63 of 0: 0x8000000000000001
```

### 8.2 Finding bits: `bsf`/`bsr` versus `tzcnt`/`lzcnt`

| Instruction | Result for `x != 0` | Result for `x == 0` | Flags |
|---|---|---|---|
| `bsf d, s` | index of the lowest set bit | **`d` unchanged** (Intel: "undefined"; AMD and all real Intel chips leave it) | ZF = (s == 0) |
| `bsr d, s` | index of the highest set bit | `d` unchanged | ZF = (s == 0) |
| `tzcnt d, s` (BMI1) | number of trailing zeros = index of lowest set bit | **operand size** (64) | CF = (s == 0), ZF = (d == 0) |
| `lzcnt d, s` (LZCNT/ABM) | number of leading zeros = `63 - bsr` | operand size (64) | CF = (s == 0), ZF = (d == 0) |
| `popcnt d, s` (POPCNT) | number of set bits | 0 | ZF = (s == 0), others 0 |

Pitfalls:

1. **`lzcnt` is not `bsr`.** For `x = 1`, `bsr` gives 0 (bit index) and `lzcnt` gives 63 (count). They are related by `lzcnt = 63 - bsr` for nonzero `x`.
2. **Old CPUs silently run `tzcnt`/`lzcnt` as `bsf`/`bsr`.** The new instructions are encoded as `rep bsf` and `rep bsr` (`f3 0f bc` / `f3 0f bd`). A CPU without BMI1 or LZCNT ignores the `rep` prefix and executes the old instruction, so your program **does not crash but gives different answers**: `lzcnt` returns `63 - n`. `tzcnt` is mostly compatible because, for nonzero input, it gives the same answer as `bsf`; compilers use this to emit `tzcnt` (it is faster on AMD) even when BMI1 is not guaranteed, when the input is known to be nonzero. Always check `cpuid` before using `lzcnt` ([section 16](#16-cpuid-identifying-the-processor)).
3. **`bsf`/`bsr` with a zero input** leave the destination unchanged. Code that relies on this should initialize the destination first; `__builtin_ctz(0)` in C is undefined for this reason.
4. **False dependency.** On Intel cores up to and including this machine's Coffee Lake, `popcnt` (and, on older cores, `lzcnt`/`tzcnt`) waits for the old value of its destination register even though it does not read it. Compilers therefore emit `xor eax, eax` before `popcnt rax, rdi` when tuning for those cores (shown below).

```asm
// file: bitscan.S
    .intel_syntax noprefix
    .text
    .global scan_all
# void scan_all(uint64_t x, int64_t out[5])
# out = { bsf, bsr, tzcnt, lzcnt, popcnt }, with -1 preloaded for bsf/bsr
scan_all:
    mov     rax, -1
    bsf     rax, rdi                # if x == 0, rax stays -1
    mov     [rsi], rax
    mov     rax, -1
    bsr     rax, rdi
    mov     [rsi + 8], rax
    tzcnt   rax, rdi
    mov     [rsi + 16], rax
    lzcnt   rax, rdi
    mov     [rsi + 24], rax
    popcnt  rax, rdi
    mov     [rsi + 32], rax
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: bitscan.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
void scan_all(uint64_t, int64_t[5]);
int main(void)
{
    uint64_t xs[] = { 0, 1, 0x80, 0x8000000000000000, 0xf0f0, UINT64_MAX };
    printf("%-18s %4s %4s %6s %6s %6s\n", "x", "bsf", "bsr", "tzcnt", "lzcnt", "popcnt");
    for (int i = 0; i < 6; i++) {
        int64_t o[5];
        scan_all(xs[i], o);
        printf("0x%016" PRIx64 " %4" PRId64 " %4" PRId64 " %6" PRId64 " %6" PRId64 " %6" PRId64 "\n",
               xs[i], o[0], o[1], o[2], o[3], o[4]);
    }
    return 0;
}
```

```console
$ gcc -O1 bitscan.c bitscan.S -o bitscan && ./bitscan
x                   bsf  bsr  tzcnt  lzcnt popcnt
0x0000000000000000   -1   -1     64     64      0
0x0000000000000001    0    0      0     63      1
0x0000000000000080    7    7      7     56      1
0x8000000000000000   63   63     63      0      1
0x000000000000f0f0    4   15      4     48      8
0xffffffffffffffff    0   63      0      0     64
$ gcc -c bitscan.S && objdump -d -M intel bitscan.o | grep -E 'bs[fr]|cnt'
   7:	48 0f bc c7          	bsf    rax,rdi
  15:	48 0f bd c7          	bsr    rax,rdi
  1d:	f3 48 0f bc c7       	tzcnt  rax,rdi
  26:	f3 48 0f bd c7       	lzcnt  rax,rdi
  2f:	f3 48 0f b8 c7       	popcnt rax,rdi
```

The `-1` in the first row is the value preloaded into the destination: `bsf` and `bsr` left it alone. In the encodings, `tzcnt` and `lzcnt` are `bsf`/`bsr` with an `f3` prefix, and `popcnt` also starts with `f3`.

What compilers emit for the C builtins depends on the target. For Intel Skylake (`-march=skylake`; GCC has no separate `coffeelake` value, because Coffee Lake is the same core design), GCC zeroes the destination first to break the false dependency; for AMD Zen 4 it does not:

```c
// file: builtins.c
int pc(unsigned long x) { return __builtin_popcountll(x); }
int tz(unsigned long x) { return __builtin_ctzll(x); }
int lz(unsigned long x) { return __builtin_clzll(x); }
```

```console
$ gcc -O2 -march=skylake -S -masm=intel -o - builtins.c | grep -vE '^\s*\.'
"pc":
	xor	eax, eax
	popcnt	rax, rdi
	ret
"tz":
	xor	eax, eax
	tzcnt	rax, rdi
	ret
"lz":
	xor	eax, eax
	lzcnt	rax, rdi
	ret
$ gcc -O2 -march=znver4 -S -masm=intel -o - builtins.c | grep -vE '^\s*\.'
"pc":
	popcnt	rax, rdi
	ret
"tz":
	tzcnt	rax, rdi
	ret
"lz":
	lzcnt	rax, rdi
	ret
$ gcc -O2 -S -masm=intel -o - builtins.c | grep -vE '^\s*\.'
"pc":
	sub	rsp, 8
	call	"__popcountdi2"
	add	rsp, 8
	ret
"tz":
	xor	eax, eax
	rep bsf	rax, rdi
	ret
"lz":
	bsr	rax, rdi
	xor	eax, 63
	ret
```

With the default target (x86-64 baseline, no BMI1, no POPCNT), `__builtin_popcountll` becomes a library call (`__popcountdi2`), `ctz` becomes `rep bsf` (= `tzcnt` on new CPUs, `bsf` on old ones; both are correct because the argument may not be zero), and `clz` uses `bsr` followed by `xor 63`.

### 8.3 BMI1

BMI1 (Haswell and later, AMD Piledriver/Jaguar and later) adds three-operand bit operations that do not destroy their sources. They use the VEX encoding, so the destination is a separate register.

| Instruction | Operation | Same as (C) |
|---|---|---|
| `andn d, a, b` | `d = ~a & b` | `~a & b` |
| `blsi d, s` | isolate the lowest set bit | `s & -s` |
| `blsr d, s` | reset the lowest set bit | `s & (s - 1)` |
| `blsmsk d, s` | mask up to and including the lowest set bit | `s ^ (s - 1)` |
| `bextr d, s, ctl` | extract a bit field: start = `ctl[7:0]`, length = `ctl[15:8]` | `(s >> start) & ((1 << len) - 1)` |
| `tzcnt d, s` | trailing zero count | see above |

Flags: `blsr` and friends set ZF and SF from the result and CF from the source (`blsr`: CF = (s == 0)), which allows a test-and-loop without an extra `test`.

### 8.4 Demo: BMI1

```asm
// file: bmi1.S
    .intel_syntax noprefix
    .text
    .global t_andn, t_blsi, t_blsr, t_blsmsk, t_bextr, count_bits_blsr
t_andn:     andn    rax, rdi, rsi
            ret
t_blsi:     blsi    rax, rdi
            ret
t_blsr:     blsr    rax, rdi
            ret
t_blsmsk:   blsmsk  rax, rdi
            ret
# uint64_t t_bextr(uint64_t x, unsigned start, unsigned len)
t_bextr:
    shl     edx, 8
    movzx   esi, sil
    or      esi, edx                # ctl = len << 8 | start
    bextr   rax, rdi, rsi
    ret
# int count_bits_blsr(uint64_t x) -- clear one bit per iteration
count_bits_blsr:
    xor     eax, eax
    test    rdi, rdi
    jz      2f
1:  inc     eax
    blsr    rdi, rdi                # ZF = 1 when no bit is left
    jnz     1b
2:  ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: bmi1.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t t_andn(uint64_t, uint64_t), t_blsi(uint64_t), t_blsr(uint64_t), t_blsmsk(uint64_t);
uint64_t t_bextr(uint64_t, unsigned, unsigned);
int count_bits_blsr(uint64_t);
int main(void)
{
    uint64_t x = 0xb8;   // 1011 1000
    printf("x            = 0x%02" PRIx64 "\n", x);
    printf("andn(0xf0,x) = 0x%02" PRIx64 "  (~0xf0 & x)\n", t_andn(0xf0, x));
    printf("blsi(x)      = 0x%02" PRIx64 "  (lowest set bit)\n", t_blsi(x));
    printf("blsr(x)      = 0x%02" PRIx64 "  (lowest set bit cleared)\n", t_blsr(x));
    printf("blsmsk(x)    = 0x%02" PRIx64 "  (mask through lowest set bit)\n", t_blsmsk(x));
    printf("bextr(0x12345678, 8, 12) = 0x%" PRIx64 "\n", t_bextr(0x12345678, 8, 12));
    printf("bextr(x, 60, 10)         = 0x%" PRIx64 "  (bits past 63 read as 0)\n",
           t_bextr(0xf000000000000000, 60, 10));
    printf("count_bits_blsr(0xf0f0) = %d\n", count_bits_blsr(0xf0f0));
    return 0;
}
```

```console
$ gcc -O1 bmi1.c bmi1.S -o bmi1 && ./bmi1
x            = 0xb8
andn(0xf0,x) = 0x08  (~0xf0 & x)
blsi(x)      = 0x08  (lowest set bit)
blsr(x)      = 0xb0  (lowest set bit cleared)
blsmsk(x)    = 0x0f  (mask through lowest set bit)
bextr(0x12345678, 8, 12) = 0x456
bextr(x, 60, 10)         = 0xf  (bits past 63 read as 0)
count_bits_blsr(0xf0f0) = 8
```

### 8.5 BMI2

BMI2 (Haswell, AMD Excavator/Zen and later) adds:

| Instruction | Operation | Notes |
|---|---|---|
| `bzhi d, s, n` | zero the bits of `s` from position `n[7:0]` up | `s & ((1 << n) - 1)`, valid for n = 64 too |
| `pdep d, s, mask` | *deposit*: scatter the low bits of `s` to the positions of the 1 bits of `mask` | |
| `pext d, s, mask` | *extract*: gather the bits of `s` selected by `mask` into the low bits | inverse of `pdep` |
| `shlx`/`shrx`/`sarx d, s, c` | shift `s` by `c` (any register), masked count | **no flags**, non-destructive |
| `rorx d, s, imm8` | rotate right by an immediate | no flags |
| `mulx hi, lo, s` | `hi:lo = rdx * s` (unsigned) | **no flags**, implicit `rdx` source |

`pdep`/`pext` are 3-cycle instructions on Intel since Haswell and on AMD since Zen 3, but they were **microcoded and very slow on AMD Zen 1 and Zen 2** (tens to hundreds of cycles, depending on the mask). Code that must be fast everywhere checks the vendor, or avoids them.

A classic use is **Morton order** (Z-order) for 2D coordinates: interleave the bits of `x` and `y` so that points close in 2D are close in memory. With `pdep` it is one instruction per coordinate.

```asm
// file: bmi2.S
    .intel_syntax noprefix
    .text
    .global t_bzhi, morton_encode, morton_decode, t_shlx, t_sarx, t_rorx, t_mulx
t_bzhi:                             # uint64_t t_bzhi(uint64_t x, unsigned n)
    bzhi    rax, rdi, rsi
    ret
# uint64_t morton_encode(uint32_t x, uint32_t y): x in even bits, y in odd bits
morton_encode:
    movabs  rax, 0x5555555555555555
    pdep    rdi, rdi, rax           # x0 -> bit 0, x1 -> bit 2, ...
    movabs  rax, 0xaaaaaaaaaaaaaaaa
    pdep    rsi, rsi, rax           # y0 -> bit 1, y1 -> bit 3, ...
    lea     rax, [rdi + rsi]        # the bits do not overlap: add == or
    ret
# void morton_decode(uint64_t m, uint32_t *x, uint32_t *y)
morton_decode:
    movabs  rax, 0x5555555555555555
    pext    rcx, rdi, rax
    mov     [rsi], ecx
    movabs  rax, 0xaaaaaaaaaaaaaaaa
    pext    rcx, rdi, rax
    mov     [rdx], ecx
    ret
t_shlx:                             # uint64_t t_shlx(uint64_t x, unsigned n)
    shlx    rax, rdi, rsi           # count from any register
    ret
t_sarx:
    sarx    rax, rdi, rsi
    ret
t_rorx:                             # uint64_t t_rorx(uint64_t x): rotate right by 8
    rorx    rax, rdi, 8
    ret
# uint64_t t_mulx(uint64_t a, uint64_t b, uint64_t *hi)
t_mulx:
    mov     rcx, rdx                # hi pointer
    mov     rdx, rdi                # mulx multiplies by rdx
    mulx    r8, rax, rsi            # r8 = high, rax = low
    mov     [rcx], r8
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: bmi2.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t t_bzhi(uint64_t, unsigned);
uint64_t morton_encode(uint32_t, uint32_t);
void morton_decode(uint64_t, uint32_t *, uint32_t *);
uint64_t t_shlx(uint64_t, unsigned), t_rorx(uint64_t);
int64_t  t_sarx(int64_t, unsigned);
uint64_t t_mulx(uint64_t, uint64_t, uint64_t *);

int main(void)
{
    printf("bzhi(-1, 12) = 0x%" PRIx64 "\n", t_bzhi(UINT64_MAX, 12));
    printf("bzhi(-1, 64) = 0x%" PRIx64 "  (no masking problem at 64)\n", t_bzhi(UINT64_MAX, 64));
    printf("Morton order of a 4x4 grid (value = index):\n");
    for (uint32_t y = 0; y < 4; y++) {
        for (uint32_t x = 0; x < 4; x++)
            printf(" %2" PRIu64, morton_encode(x, y));
        putchar('\n');
    }
    uint32_t x, y;
    morton_decode(morton_encode(123456, 654321), &x, &y);
    printf("decode(encode(123456, 654321)) = (%u, %u)\n", x, y);
    printf("shlx(1, 70) = %" PRIu64 "   (count & 63 = 6)\n", t_shlx(1, 70));
    printf("sarx(-256, 4) = %" PRId64 "\n", t_sarx(-256, 4));
    printf("rorx(0x1122334455667788, 8) = 0x%" PRIx64 "\n", t_rorx(0x1122334455667788));
    uint64_t hi, lo = t_mulx(UINT64_MAX, 3, &hi);
    printf("mulx(2^64-1, 3) = hi %" PRIu64 ", lo 0x%" PRIx64 "\n", hi, lo);
    return 0;
}
```

```console
$ gcc -O1 bmi2.c bmi2.S -o bmi2 && ./bmi2
bzhi(-1, 12) = 0xfff
bzhi(-1, 64) = 0xffffffffffffffff  (no masking problem at 64)
Morton order of a 4x4 grid (value = index):
  0  1  4  5
  2  3  6  7
  8  9 12 13
 10 11 14 15
decode(encode(123456, 654321)) = (123456, 654321)
shlx(1, 70) = 64   (count & 63 = 6)
sarx(-256, 4) = -16
rorx(0x1122334455667788, 8) = 0x8811223344556677
mulx(2^64-1, 3) = hi 2, lo 0xfffffffffffffffd
```

The Morton table reads in "Z" shapes: 0 1 / 2 3 in the top-left 2×2 block, then 4 5 / 6 7 to its right, and so on.

In C you get these instructions through compiler flags (`-mbmi -mbmi2`, or `-march=haswell` and later, or `-march=x86-64-v3`) and through intrinsics in `<immintrin.h>` (`_pdep_u64`, `_pext_u64`, `_bzhi_u64`, `_mulx_u64`, ...). Compilers also pick `shlx`/`sarx` automatically for variable shifts when BMI2 is enabled.

### 8.6 ADX: two independent carry chains

`adc` uses CF, so a multiplication routine that must add both the low halves and the high halves of products can only run one carry chain at a time. ADX (Broadwell and later, AMD Zen and later) adds:

- `adcx d, s`: `d = d + s + CF`, writes **only CF**;
- `adox d, s`: `d = d + s + OF`, writes **only OF** (OF is used as a second carry flag).

Combined with `mulx` (which changes no flags), you can interleave two additions. The demo computes `acc += a * m` for a 4-limb `a` (one row of a schoolbook multiplication): the low halves of the products go into one chain (CF), the high halves into the other (OF).

```asm
// file: adx.S
    .intel_syntax noprefix
    .text
    .global addmul4
# int addmul4(uint64_t acc[5], const uint64_t a[4], uint64_t m)
#   acc[0..4] += a[0..3] * m; returns the carry out of acc[4] (0 if acc[4] had room)
# m arrives in rdx, which is exactly where mulx wants it.
addmul4:
    xor     eax, eax                # rax = 0, CF = 0, OF = 0
    mulx    r9, r8, [rsi]           # r9:r8 = a0 * m
    mov     r10, [rdi]
    adcx    r10, r8                 # acc0 += lo0              (CF chain)
    mov     [rdi], r10

    mulx    r11, r8, [rsi + 8]      # r11:r8 = a1 * m
    mov     r10, [rdi + 8]
    adcx    r10, r8                 # acc1 += lo1              (CF chain)
    adox    r10, r9                 # acc1 += hi0              (OF chain)
    mov     [rdi + 8], r10

    mulx    r9, r8, [rsi + 16]
    mov     r10, [rdi + 16]
    adcx    r10, r8                 # acc2 += lo2
    adox    r10, r11                # acc2 += hi1
    mov     [rdi + 16], r10

    mulx    r11, r8, [rsi + 24]
    mov     r10, [rdi + 24]
    adcx    r10, r8                 # acc3 += lo3
    adox    r10, r9                 # acc3 += hi2
    mov     [rdi + 24], r10

    mov     r10, [rdi + 32]
    adcx    r10, rax                # acc4 += CF  (rax = 0)
    adox    r10, r11                # acc4 += hi3 + OF
    mov     [rdi + 32], r10
    setc    al                      # carries out of acc4
    seto    cl
    add     al, cl
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: adx.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
int addmul4(uint64_t acc[5], const uint64_t a[4], uint64_t m);
typedef unsigned __int128 u128;

static uint64_t rng = 0x9e3779b97f4a7c15;
static uint64_t next(void) { rng ^= rng << 13; rng ^= rng >> 7; rng ^= rng << 17; return rng; }

int main(void)
{
    int bad = 0;
    for (int t = 0; t < 100000; t++) {
        uint64_t a[4], acc[5], ref[5], m = next();
        for (int i = 0; i < 4; i++) a[i] = next(), acc[i] = ref[i] = next();
        if (t % 3 == 0) m = UINT64_MAX, a[0] = a[1] = a[2] = a[3] = UINT64_MAX;
        acc[4] = ref[4] = 0;
        addmul4(acc, a, m);
        u128 carry = 0;                       // reference in C
        for (int i = 0; i < 4; i++) {
            u128 p = (u128)a[i] * m + ref[i] + carry;
            ref[i] = (uint64_t)p;
            carry = p >> 64;
        }
        ref[4] += (uint64_t)carry;
        for (int i = 0; i < 5; i++) bad += acc[i] != ref[i];
    }
    printf("100000 random rows checked, mismatches: %d\n", bad);
    uint64_t acc[5] = { 1, 0, 0, 0, 0 }, a[4] = { UINT64_MAX, UINT64_MAX, UINT64_MAX, UINT64_MAX };
    addmul4(acc, a, UINT64_MAX);
    printf("1 + (2^256-1)*(2^64-1) =");
    for (int i = 4; i >= 0; i--) printf(" %016" PRIx64, acc[i]);
    putchar('\n');
    return 0;
}
```

```console
$ gcc -O1 adx.c adx.S -o adx && ./adx
100000 random rows checked, mismatches: 0
1 + (2^256-1)*(2^64-1) = fffffffffffffffe ffffffffffffffff ffffffffffffffff ffffffffffffffff 0000000000000002
```

Between the two chains, only `mov` and `mulx` appear, because they leave both CF and OF alone. Any `add`, `inc`, `cmp` or `test` in between would destroy one of the chains. This is why a *loop* over limbs with `adcx`/`adox` cannot use `dec`/`jnz` (`dec` writes OF): real implementations unroll, or count with `lea` and test the counter with `jrcxz` ([section 12](#12-branches-and-loops)).

---
## 9. The flags in depth

`RFLAGS` is a 64-bit register; only the low 22 bits are defined, and user programs care about a handful of them:

| Bit | Name | Meaning | Who changes it |
|---|---|---|---|
| 0 | **CF** carry | unsigned overflow / borrow; also the bit shifted out | arithmetic, shifts, `bt*`, `clc`/`stc`/`cmc` |
| 2 | **PF** parity | 1 if the **low byte** of the result has an even number of 1 bits | arithmetic and logic |
| 4 | **AF** auxiliary carry | carry out of bit 3 (for BCD arithmetic) | arithmetic |
| 6 | **ZF** zero | result is zero | almost every ALU instruction |
| 7 | **SF** sign | copy of the result's top bit | almost every ALU instruction |
| 8 | TF trap | single-step: a debug exception after each instruction | debuggers (via `ptrace`), `popfq` |
| 9 | IF interrupt enable | maskable interrupts on/off | kernel only (`cli`/`sti`; see [guide 06](06-system-programming-and-bare-metal.md)) |
| 10 | **DF** direction | string instructions go down (1) or up (0) | `cld`, `std` |
| 11 | **OF** overflow | signed overflow | arithmetic |
| 12–13 | IOPL | I/O privilege level | kernel |
| 14 | NT | nested task (32-bit legacy) | |
| 16 | RF | resume flag (debugging) | |
| 17 | VM | virtual-8086 mode (not available in 64-bit mode) | |
| 18 | AC | alignment check, when the kernel enables `CR0.AM` | user code via `popfq`; also `stac`/`clac` in the kernel |
| 19–20 | VIF, VIP | virtual interrupt flags | |
| 21 | ID | if software can toggle it, `cpuid` exists | |

The first group, **CF, PF, AF, ZF, SF and OF**, are the *status flags*. ARM64 has only four (N, Z, C, V, matching SF, ZF, CF, OF); PF and AF have no ARM64 equivalent. One more difference matters a lot: **on ARM64, a borrow is `C = 0`**, while on x86 a borrow is `CF = 1`. That is why ARM's "unsigned lower" condition is `cc` (carry clear) and x86's is `b`/`c` (carry set).

### 9.1 Who writes which flag

| Instructions | CF | OF | SF ZF PF | AF |
|---|---|---|---|---|
| `add sub adc sbb cmp neg` | result | result | result | result |
| `inc dec` | **unchanged** | result | result | result |
| `and or xor test` | 0 | 0 | result | undefined |
| `shl shr sar` (count ≠ 0) | last bit out | count 1 only | result | undefined |
| `rol ror rcl rcr` (count ≠ 0) | bit rotated / carry | count 1 only | **unchanged** | unchanged |
| `mul imul` | overflow | overflow | undefined | undefined |
| `div idiv` | undefined | undefined | undefined | undefined |
| `bt bts btr btc` | the bit | undefined | ZF unchanged (Intel); SF, PF undefined | undefined |
| `bsf bsr` | undefined | undefined | ZF = (src == 0), others undefined | undefined |
| `tzcnt lzcnt` | src == 0 | undefined | ZF = (dst == 0) | undefined |
| `popcnt` | 0 | 0 | ZF = (src == 0), SF = PF = 0 | 0 |
| `blsi blsmsk blsr` | src-dependent | 0 | result (PF undefined) | undefined |
| `andn bextr bzhi` | 0 (`bzhi`: index too big) | 0 | ZF, SF result | undefined |
| `adcx` / `adox` | CF only | OF only | unchanged | unchanged |
| `mov lea push pop not xchg bswap movzx movsx cmovcc setcc jmp jcc call ret mulx shlx shrx sarx rorx pdep pext` | unchanged | unchanged | unchanged | unchanged |
| `popfq`, `sahf` | written | `popfq` only | written | written |
| `clc stc cmc` | 0 / 1 / toggled | | | |
| `cld std` | DF only | | | |

"Undefined" means the CPU writes *some* value, which may differ between processor models. Never branch on an undefined flag, even if it "works" on your machine.

### 9.2 Demo: PF, AF, `lahf` and the alignment-check flag

```asm
// file: flags2.S
    .intel_syntax noprefix
    .text
    .global parity_of, lahf_after_sub, toggle_id, cmc_twice
# int parity_of(uint64_t x): PF after "test", for the whole value
# PF only looks at the low byte, so fold the value first.
parity_of:
    mov     rax, rdi
    shr     rax, 32
    xor     eax, edi                # fold 64 -> 32 bits (xor keeps parity)
    mov     edx, eax
    shr     edx, 16
    xor     eax, edx                # 32 -> 16
    xor     al, ah                  # 16 -> 8, and sets PF from al
    setp    al                      # PF = 1: even number of 1 bits
    movzx   eax, al
    ret

# unsigned lahf_after_sub(uint8_t a, uint8_t b): AH = SF:ZF:0:AF:0:PF:1:CF
lahf_after_sub:
    mov     eax, edi
    sub     al, sil
    lahf                            # load AH from the low byte of RFLAGS
    movzx   eax, ah
    ret

# int toggle_id(void): can bit 21 (ID) be changed? (= cpuid is supported)
toggle_id:
    pushfq
    pop     rax
    mov     rcx, rax
    xor     rax, 1 << 21
    push    rax
    popfq
    pushfq
    pop     rax
    push    rcx                     # restore the original flags
    popfq
    xor     rax, rcx
    shr     rax, 21
    and     eax, 1
    ret

# int cmc_twice(void): CF after stc, cmc, cmc
cmc_twice:
    stc
    cmc                             # CF = 0
    cmc                             # CF = 1
    setc    al
    movzx   eax, al
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: flags2.c
#include <stdio.h>
#include <stdint.h>
int parity_of(uint64_t);
unsigned lahf_after_sub(uint8_t, uint8_t);
int toggle_id(void);
int cmc_twice(void);
static void bits8(unsigned v) { for (int i = 7; i >= 0; i--) putchar('0' + (v >> i & 1)); }
int main(void)
{
    uint64_t xs[] = { 0, 1, 3, 0x0100000000000000, 0xff00ff };
    for (int i = 0; i < 5; i++)
        printf("parity(0x%lx): even=%d  (popcount %d)\n", (unsigned long)xs[i],
               parity_of(xs[i]), __builtin_popcountll(xs[i]));
    printf("lahf after 5-7:   SZ-A-P-C = "); bits8(lahf_after_sub(5, 7)); putchar('\n');
    printf("lahf after 8-8:   SZ-A-P-C = "); bits8(lahf_after_sub(8, 8)); putchar('\n');
    printf("ID flag toggles: %d\n", toggle_id());
    printf("CF after stc, cmc, cmc: %d\n", cmc_twice());
    return 0;
}
```

```console
$ gcc -O1 flags2.c flags2.S -o flags2 && ./flags2
parity(0x0): even=1  (popcount 0)
parity(0x1): even=0  (popcount 1)
parity(0x3): even=1  (popcount 2)
parity(0x100000000000000): even=0  (popcount 1)
parity(0xff00ff): even=1  (popcount 16)
lahf after 5-7:   SZ-A-P-C = 10010011
lahf after 8-8:   SZ-A-P-C = 01000110
ID flag toggles: 1
CF after stc, cmc, cmc: 1
```

In the `lahf` lines, bit 1 is always 1 (a reserved bit of RFLAGS), and `5 − 7 = 0xfe` gives SF=1, AF=1 (borrow from bit 4), CF=1; `0xfe` has seven 1 bits, so PF=0. `lahf`/`sahf` exist in 64-bit mode only if `cpuid` reports `LAHF-SAHF` (all CPUs since about 2006 do; the very first AMD64 and Intel 64 chips did not).

The **AC flag** is a curiosity worth seeing once. Linux enables alignment checking in `CR0`, so when a user program sets AC, every misaligned memory access raises `#AC`, which Linux delivers as `SIGBUS`:

```asm
// file: ac.S
// Set the alignment-check flag, then do a misaligned 8-byte load.
    .intel_syntax noprefix
    .global _start
    .text
_start:
    lea     rbx, [rip + buf]
    mov     rax, [rbx + 1]          # misaligned, but AC is clear: fine
    pushfq
    or      qword ptr [rsp], 1 << 18    # AC
    popfq
    mov     rax, [rbx + 8]          # aligned: fine
    mov     rax, [rbx + 1]          # misaligned with AC set: #AC -> SIGBUS
    mov     eax, 60
    xor     edi, edi
    syscall
    .data
    .balign 8
buf: .quad 0, 0
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -nostdlib -static ac.S -o ac
$ ulimit -c 0; ./ac; echo "exit status $?"
bash: line 1: <any> Bus error<any>
exit status 135
```

Status 135 = 128 + 7 (`SIGBUS`). Nobody uses AC in user space in practice: the C library, for example, uses misaligned loads freely in `memcpy`.

---

## 10. `cmp`, `test` and the condition codes

- `cmp a, b` computes `a − b` and sets the flags like `sub`, without storing the result.
- `test a, b` computes `a & b` and sets the flags like `and` (CF = OF = 0), without storing it.

The operand order follows the Intel rule "destination first": `cmp rax, rbx` followed by `jl` jumps **if rax < rbx**. In AT&T syntax the operands are reversed (`cmpq %rbx, %rax`), which reads backwards: AT&T `cmp %rbx, %rax; jl` still means "jump if rax < rbx". This is the most common source of inverted comparisons when moving between syntaxes.

`cmp` with an immediate works only with the immediate as the *second* operand: `cmp rax, 5` exists, `cmp 5, rax` does not. The immediate is sign-extended (imm8 or imm32).

### 10.1 All condition codes

Every conditional instruction (`jcc`, `setcc`, `cmovcc`) takes one of 16 conditions. Many have two or three names (aliases for the same encoding). After `cmp a, b`:

| Code | Aliases | Flags tested | Meaning after `cmp a, b` | ARM64 |
|---|---|---|---|---|
| `o` | | OF = 1 | signed overflow | `vs` |
| `no` | | OF = 0 | no signed overflow | `vc` |
| `b` | `c`, `nae` | CF = 1 | a < b **unsigned** ("below") | `lo` / `cc` |
| `ae` | `nc`, `nb` | CF = 0 | a ≥ b unsigned ("above or equal") | `hs` / `cs` |
| `e` | `z` | ZF = 1 | a == b | `eq` |
| `ne` | `nz` | ZF = 0 | a != b | `ne` |
| `be` | `na` | CF = 1 or ZF = 1 | a ≤ b unsigned | `ls` |
| `a` | `nbe` | CF = 0 and ZF = 0 | a > b unsigned ("above") | `hi` |
| `s` | | SF = 1 | result negative | `mi` |
| `ns` | | SF = 0 | result non-negative | `pl` |
| `p` | `pe` | PF = 1 | parity even (also "unordered" after `ucomisd`) | — |
| `np` | `po` | PF = 0 | parity odd | — |
| `l` | `nge` | SF ≠ OF | a < b **signed** ("less") | `lt` |
| `ge` | `nl` | SF = OF | a ≥ b signed | `ge` |
| `le` | `ng` | ZF = 1 or SF ≠ OF | a ≤ b signed | `le` |
| `g` | `nle` | ZF = 0 and SF = OF | a > b signed ("greater") | `gt` |

Two memory aids: **above/below are unsigned, greater/less are signed**; and the conditions come in pairs whose encodings differ only in the lowest bit (`jo` = `70`, `jno` = `71`, `jb` = `72`, `jae` = `73`, ...).

Why `l` is "SF ≠ OF": if the subtraction did not overflow, the sign of `a − b` tells you whether `a < b`. If it overflowed, the sign is wrong, so you invert it.

There is also `jrcxz`/`jecxz` (jump if `rcx`/`ecx` is zero, no flags involved) and `loop`, covered in [section 12](#12-branches-and-loops).

### 10.2 Demo: every condition for a few pairs

```asm
// file: conds.S
    .intel_syntax noprefix
    .text
    .global all_conds
# void all_conds(int64_t a, int64_t b, uint8_t out[16])
# setcc does not change flags, so one cmp feeds all 16.
all_conds:
    cmp     rdi, rsi
    seto    byte ptr [rdx + 0]
    setno   byte ptr [rdx + 1]
    setb    byte ptr [rdx + 2]
    setae   byte ptr [rdx + 3]
    sete    byte ptr [rdx + 4]
    setne   byte ptr [rdx + 5]
    setbe   byte ptr [rdx + 6]
    seta    byte ptr [rdx + 7]
    sets    byte ptr [rdx + 8]
    setns   byte ptr [rdx + 9]
    setp    byte ptr [rdx + 10]
    setnp   byte ptr [rdx + 11]
    setl    byte ptr [rdx + 12]
    setge   byte ptr [rdx + 13]
    setle   byte ptr [rdx + 14]
    setg    byte ptr [rdx + 15]
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: conds.c
#include <stdio.h>
#include <stdint.h>
void all_conds(int64_t, int64_t, uint8_t[16]);
int main(void)
{
    static const char *names[16] = { "o", "no", "b", "ae", "e", "ne", "be", "a",
                                     "s", "ns", "p", "np", "l", "ge", "le", "g" };
    int64_t pairs[][2] = { {1, 2}, {2, 1}, {5, 5}, {-1, 1}, {1, -1},
                           {INT64_MIN, 1}, {INT64_MAX, -1} };
    printf("%-26s", "cmp a, b");
    for (int i = 0; i < 16; i++) printf("%3s", names[i]);
    putchar('\n');
    for (int p = 0; p < 7; p++) {
        uint8_t out[16];
        all_conds(pairs[p][0], pairs[p][1], out);
        char label[64];
        snprintf(label, sizeof label, "%lld, %lld", (long long)pairs[p][0], (long long)pairs[p][1]);
        printf("%-26s", label);
        for (int i = 0; i < 16; i++) printf("%3d", out[i]);
        putchar('\n');
    }
    return 0;
}
```

```console
$ gcc -O1 conds.c conds.S -o conds && ./conds
cmp a, b                    o no  b ae  e ne be  a  s ns  p np  l ge le  g
1, 2                        0  1  1  0  0  1  1  0  1  0  1  0  1  0  1  0
2, 1                        0  1  0  1  0  1  0  1  0  1  0  1  0  1  0  1
5, 5                        0  1  0  1  1  0  1  0  0  1  1  0  0  1  1  0
-1, 1                       0  1  0  1  0  1  0  1  1  0  0  1  1  0  1  0
1, -1                       0  1  1  0  0  1  1  0  0  1  0  1  0  1  0  1
-9223372036854775808, 1     1  0  0  1  0  1  0  1  0  1  1  0  1  0  1  0
9223372036854775807, -1     1  0  1  0  0  1  1  0  1  0  1  0  0  1  0  1
```

Look at the `-1, 1` row: as signed numbers `-1 < 1` (`l` = 1), but as unsigned numbers `-1` is `0xffff...ff`, the largest value, so `a` = 1 ("above"). The `INT64_MIN, 1` row shows OF=1: `INT64_MIN − 1` overflows, the sign of the result is positive (`s` = 0), and `l` still correctly reports "less" because it uses SF ≠ OF.

### 10.3 `test` idioms

```asm
    test    rax, rax        # sets ZF if rax == 0, SF if negative
    jz      is_zero
    test    eax, eax        # same for the low 32 bits (shorter)
    js      is_negative
    test    al, 0x80        # bit 7 of al
    jnz     bit7_set
    test    edi, 3          # low two bits zero?  (aligned to 4)
    jz      aligned
    test    rdi, rsi        # do the two masks share a bit?
    jnz     overlap
```

`test reg, reg` is preferred over `cmp reg, 0` (one byte shorter for 64-bit, and both macro-fuse with the following `jcc`). `test` with a memory operand and an immediate (`test byte ptr [rdi], 1`) also works and does not need a register.

---

## 11. `setcc`, `cmovcc` and branch-free code

### 11.1 `setcc`

`setcc r/m8` writes 1 or 0 to a **byte**. It does not clear the rest of the register, so the full idiom is:

```asm
    xor     eax, eax        # 1) clear first (BEFORE the cmp: xor changes flags)
    cmp     rdi, rsi        # 2) compare
    setl    al              # 3) al = (rdi < rsi); rax is now 0 or 1
```

or `setl al` followed by `movzx eax, al`. The first form is preferred: `xor` breaks dependencies on the old `rax`, and there is no extra instruction after `setcc`. The classic bug is to put `xor eax, eax` *between* `cmp` and `setcc`, which destroys the flags.

### 11.2 `cmovcc`

`cmovcc dst, src` copies `src` into `dst` if the condition holds. Rules and surprises:

- Forms: `cmovcc r16/r32/r64, r/m`. **No 8-bit form and no immediate form**: load constants into a register first.
- With a 32-bit destination, **the upper half is zeroed even when the condition is false** (it is always a 32-bit write).
- With a memory source, **the load always happens**, even when the condition is false. A `cmov` from a NULL pointer crashes regardless of the condition (demo below). That is why compilers cannot turn `p ? *p : 0` into a `cmov` unless they know `p` is valid.
- `cmov` is a *data dependency*, not a prediction: it waits for both inputs and the flags. It wins when the branch would be unpredictable, and can lose when the branch is perfectly predictable and one input is slow (for example, a cache miss).

### 11.3 Demo: branch-free idioms

```asm
// file: branchless.S
    .intel_syntax noprefix
    .text
    .global abs64, min_s, max_u, clamp, sign3, below_mask, count_less, select_mask, cmov32_upper, cmov_load
# int64_t abs64(int64_t x)
abs64:
    mov     rax, rdi
    neg     rax                     # rax = -x, SF set if -x < 0
    cmovs   rax, rdi                # if -x was negative, x was positive: take x
    ret                             # abs(INT64_MIN) stays INT64_MIN

# int64_t min_s(int64_t a, int64_t b)  -- signed
min_s:
    mov     rax, rdi
    cmp     rsi, rdi
    cmovl   rax, rsi                # b < a ? b : a
    ret

# uint64_t max_u(uint64_t a, uint64_t b)  -- unsigned
max_u:
    mov     rax, rdi
    cmp     rsi, rdi
    cmova   rax, rsi                # b > a (unsigned) ? b : a
    ret

# int64_t clamp(int64_t x, int64_t lo, int64_t hi)
clamp:
    mov     rax, rdi
    cmp     rax, rsi
    cmovl   rax, rsi                # x < lo ? lo : x
    cmp     rax, rdx
    cmovg   rax, rdx                # ... > hi ? hi : ...
    ret

# int sign3(int64_t x): -1, 0 or 1
sign3:
    xor     eax, eax
    xor     ecx, ecx
    test    rdi, rdi
    setg    al                      # 1 if x > 0
    setl    cl                      # 1 if x < 0
    sub     eax, ecx
    ret

# uint64_t below_mask(uint64_t a, uint64_t b): all ones if a < b (unsigned), else 0
below_mask:
    cmp     rdi, rsi                # CF = (a < b)
    sbb     rax, rax                # rax = 0 - CF = 0 or -1
    ret

# size_t count_less(const int64_t *v, size_t n, int64_t limit): no branch in the body
count_less:
    xor     eax, eax
    test    rsi, rsi
    jz      2f
1:  xor     ecx, ecx
    cmp     [rdi], rdx
    setl    cl
    add     rax, rcx
    add     rdi, 8
    dec     rsi
    jnz     1b
2:  ret

# uint64_t select_mask(uint64_t mask, uint64_t a, uint64_t b): mask ? a : b, mask is 0 or -1
select_mask:
    mov     rax, rsi
    xor     rax, rdx                # a ^ b
    and     rax, rdi                # (a ^ b) & mask
    xor     rax, rdx                # ... ^ b  = a or b
    ret

# uint64_t cmov32_upper(void): cmov with a 32-bit destination and a FALSE condition
cmov32_upper:
    mov     rax, -1
    xor     ecx, ecx                # ZF = 1
    cmovnz  eax, ecx                # condition false, yet eax is written (zero-extended)
    ret

# int64_t cmov_load(const int64_t *p, int use): use ? *p : 0
cmov_load:
    xor     eax, eax
    test    esi, esi
    cmovnz  rax, [rdi]              # the load happens even if use == 0
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: branchless.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
int64_t abs64(int64_t), min_s(int64_t, int64_t), clamp(int64_t, int64_t, int64_t);
uint64_t max_u(uint64_t, uint64_t), below_mask(uint64_t, uint64_t);
int sign3(int64_t);
size_t count_less(const int64_t *, size_t, int64_t);
uint64_t select_mask(uint64_t, uint64_t, uint64_t);
uint64_t cmov32_upper(void);
int64_t cmov_load(const int64_t *, int);

int main(void)
{
    printf("abs64: %" PRId64 " %" PRId64 " %" PRId64 "\n", abs64(-5), abs64(7), abs64(INT64_MIN));
    printf("min_s(-1, 1) = %" PRId64 ", max_u(-1, 1) = 0x%" PRIx64 "\n", min_s(-1, 1), max_u(-1, 1));
    printf("clamp(-5,0,10)=%" PRId64 " clamp(5,0,10)=%" PRId64 " clamp(50,0,10)=%" PRId64 "\n",
           clamp(-5, 0, 10), clamp(5, 0, 10), clamp(50, 0, 10));
    printf("sign3: %d %d %d\n", sign3(-42), sign3(0), sign3(42));
    printf("below_mask(1,2)=0x%" PRIx64 " below_mask(2,1)=0x%" PRIx64 "\n",
           below_mask(1, 2), below_mask(2, 1));
    int64_t v[] = { 5, -3, 8, 0, 12, -7, 4 };
    printf("count_less(v, 5) = %zu\n", count_less(v, 7, 5));
    printf("select_mask(-1, 10, 20) = %" PRIu64 ", select_mask(0, 10, 20) = %" PRIu64 "\n",
           select_mask(-1, 10, 20), select_mask(0, 10, 20));
    printf("cmov32_upper() = 0x%016" PRIx64 "\n", cmov32_upper());
    int64_t x = 99;
    printf("cmov_load(&x, 1) = %" PRId64 ", cmov_load(&x, 0) = %" PRId64 "\n",
           cmov_load(&x, 1), cmov_load(&x, 0));
    fflush(stdout);
    printf("cmov_load(NULL, 0) = ...\n");
    fflush(stdout);
    printf("%" PRId64 "\n", cmov_load(NULL, 0));   // crashes: the load is unconditional
    return 0;
}
```

```console
$ gcc -O1 branchless.c branchless.S -o branchless
$ ulimit -c 0; ./branchless; echo "exit status $?"
abs64: 5 7 -9223372036854775808
min_s(-1, 1) = -1, max_u(-1, 1) = 0xffffffffffffffff
clamp(-5,0,10)=0 clamp(5,0,10)=5 clamp(50,0,10)=10
sign3: -1 0 1
below_mask(1,2)=0xffffffffffffffff below_mask(2,1)=0x0
count_less(v, 5) = 4
select_mask(-1, 10, 20) = 10, select_mask(0, 10, 20) = 20
cmov32_upper() = 0x00000000ffffffff
cmov_load(&x, 1) = 99, cmov_load(&x, 0) = 0
cmov_load(NULL, 0) = ...
bash: line 1: <any> Segmentation fault<any>
exit status 139
```

The output shows:

- `cmov32_upper`: the condition was false, but the upper 32 bits of `rax` were still cleared. A 32-bit `cmov` is always a 32-bit write.
- `cmov_load(NULL, 0)` crashes with `SIGSEGV` (status 139 = 128 + 11), although `use` is 0.

### 11.4 When is branch-free code faster?

A branch costs almost nothing when the CPU predicts it correctly and about 15–20 cycles when it mispredicts. A `cmov` or `setcc` costs a couple of cycles of latency every time. So branch-free code wins on **unpredictable** data and loses a little on predictable data. This benchmark counts the elements below a threshold, once with a branch and once with `setl`, on random data and on sorted data:

```asm
// file: bench_branch.S
    .intel_syntax noprefix
    .text
    .global count_branchy, count_setcc
# size_t count_branchy(const int32_t *v, size_t n, int32_t limit)
count_branchy:
    xor     eax, eax
    test    rsi, rsi
    jz      3f
    xor     ecx, ecx
1:  cmp     [rdi + rcx*4], edx
    jge     2f                      # unpredictable on random data
    inc     rax
2:  inc     rcx
    cmp     rcx, rsi
    jb      1b
3:  ret

# size_t count_setcc(const int32_t *v, size_t n, int32_t limit)
count_setcc:
    xor     eax, eax
    test    rsi, rsi
    jz      3f
    xor     ecx, ecx
1:  xor     r8d, r8d
    cmp     [rdi + rcx*4], edx
    setl    r8b
    add     rax, r8
    inc     rcx
    cmp     rcx, rsi
    jb      1b
3:  ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: bench_branch.c
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <time.h>
size_t count_branchy(const int32_t *, size_t, int32_t);
size_t count_setcc(const int32_t *, size_t, int32_t);

static double now(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
static int cmp(const void *a, const void *b) { return *(const int32_t *)a - *(const int32_t *)b; }

static void run(const char *what, const int32_t *v, size_t n)
{
    size_t (*fns[2])(const int32_t *, size_t, int32_t) = { count_branchy, count_setcc };
    const char *names[2] = { "branch", "setcc " };
    for (int f = 0; f < 2; f++) {
        double best = 1e9; size_t r = 0;
        for (int rep = 0; rep < 5; rep++) {
            double t0 = now();
            r = fns[f](v, n, 128);
            double t = now() - t0;
            if (t < best) best = t;
        }
        printf("%-7s data, %s: count=%zu, %.2f ns/element\n", what, names[f], r, best * 1e9 / n);
    }
}

int main(void)
{
    size_t n = 1 << 22;
    int32_t *v = malloc(n * sizeof *v);
    srand(1);
    for (size_t i = 0; i < n; i++) v[i] = rand() % 256;
    run("random", v, n);
    qsort(v, n, sizeof *v, cmp);
    run("sorted", v, n);
    free(v);
    return 0;
}
```

```console
$ gcc -O2 bench_branch.c bench_branch.S -o bench_branch && ./bench_branch
random  data, branch: count=2096288, <any> ns/element
random  data, setcc : count=2096288, <any> ns/element
sorted  data, branch: count=2096288, <any> ns/element
sorted  data, setcc : count=2096288, <any> ns/element
```

The timings vary between runs, so they are not part of the checked output (and the machine was busy with other work while these guides were tested, so absolute numbers were noisy). In every run, the branchy loop on random data was **3 to 5 times slower** than the `setcc` loop (for example 18.8 against 4.0 ns/element), while on sorted data the two were close (2.7 against 2.8). Half of the branches on random data are mispredicted; on sorted data the branch goes one way for the first half and the other way for the second half, which the predictor learns at once.

---

## 12. Branches and loops

### 12.1 Jumps

| Instruction | Target | Encoding |
|---|---|---|
| `jmp label` | relative, ±127 bytes | `eb rel8` (2 bytes) |
| `jmp label` | relative, ±2 GiB | `e9 rel32` (5 bytes) |
| `jmp rax` | address in a register | `ff e0` |
| `jmp qword ptr [rax + 8]` | address loaded from memory | `ff 60 08` |
| `jcc label` | relative, ±127 bytes | `7x rel8` (2 bytes) |
| `jcc label` | relative, ±2 GiB | `0f 8x rel32` (6 bytes) |

The assembler picks the short form automatically when the target is close enough ("branch relaxation"). There is no conditional *indirect* jump; there is no 64-bit relative displacement either: a jump farther than ±2 GiB must go through a register. ARM64 is much more limited (±128 MiB for `b`, ±1 MiB for `b.cond`), so its linkers insert veneers; x86-64 linkers almost never need to.

```asm
// file: jumps.S
    .intel_syntax noprefix
    .text
    .global jumps
jumps:
    jmp     1f                      # short: target is close
    .skip   10, 0x90
1:  jz      2f                      # short jcc
    .skip   200, 0x90               # 200 nops: too far for rel8
2:  jnz     1b                      # backward, more than 128 bytes: near form
    jmp     rax                     # indirect through a register
    jmp     qword ptr [rax + 8]     # indirect through memory
    jmp     qword ptr [rip + table] # indirect through a RIP-relative table entry
table: .quad 0
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -c jumps.S && objdump -d -M intel jumps.o | grep -vE '\snop$' | tail -n +7
0000000000000000 <jumps>:
   0:	eb 0a                	jmp    c <jumps+0xc>
   c:	0f 84 c8 00 00 00    	je     da <jumps+0xda>
  da:	0f 85 2c ff ff ff    	jne    c <jumps+0xc>
  e0:	ff e0                	jmp    rax
  e2:	ff 60 08             	jmp    QWORD PTR [rax+0x8]
  e5:	ff 25 00 00 00 00    	jmp    QWORD PTR [rip+0x0]        # eb <table>

00000000000000eb <table>:
	...
```

### 12.2 if / else and loop shapes

An `if` usually tests the *opposite* condition and jumps over the "then" block:

```asm
# if (a < b) x = 1; else x = 2;     (a in rdi, b in rsi, signed)
    cmp     rdi, rsi
    jge     .Lelse                  # inverted condition
    mov     eax, 1
    jmp     .Ldone
.Lelse:
    mov     eax, 2
.Ldone:
```

Compilers put loops in a "rotated" (do-while) shape: the condition is tested at the bottom, so each iteration executes only one taken branch, and a guard before the loop handles the zero-iteration case:

```asm
# for (i = 0; i < n; i++) body;      (n in rsi)
    test    rsi, rsi
    jz      .Lskip                  # guard: n == 0
    xor     ecx, ecx
.Ltop:
    # ... body ...
    inc     rcx
    cmp     rcx, rsi
    jb      .Ltop                   # one taken branch per iteration
.Lskip:
```

**Macro-fusion**: Intel and AMD cores fuse a `cmp` or `test` (and, on Intel, `add`, `sub`, `and`, `inc`, `dec`) with an immediately following `jcc` into one operation. Keep them adjacent. There are restrictions (for example, on Intel, `inc`/`dec` fuse only with conditions that do not need CF, and a memory operand combined with an immediate does not fuse); see [guide 05](05-advanced-topics.md) for performance details.

### 12.3 `loop`, `jrcxz` and why `loop` is slow

| Instruction | Effect |
|---|---|
| `loop label` | `rcx -= 1`; jump if `rcx != 0` (flags unchanged) |
| `loope`/`loopz label` | `rcx -= 1`; jump if `rcx != 0` **and** ZF = 1 |
| `loopne`/`loopnz label` | `rcx -= 1`; jump if `rcx != 0` and ZF = 0 |
| `jrcxz label` / `jecxz label` | jump if `rcx` / `ecx` is 0 (flags unchanged) |

All of them only have a rel8 form (±127 bytes). `loop` looks like the perfect loop instruction, but on Intel cores it is decoded into several micro-operations (7 on Skylake-family cores like this Coffee Lake) and can run only about once every 5 cycles or so, while `dec rcx` + `jnz` fuse into one micro-operation that runs once per cycle. AMD Zen cores execute `loop` quickly, but compilers never emit it, so you should not either. The flag-free behavior of `loop` and `jrcxz` is occasionally useful, as with ADX chains (section 8.6).

```asm
// file: loopbench.S
    .intel_syntax noprefix
    .text
    .global with_loop, with_dec_jnz, sum_jrcxz
# void with_loop(uint64_t n): an empty loop using "loop"
with_loop:
    mov     rcx, rdi
1:  loop    1b
    ret
# void with_dec_jnz(uint64_t n)
with_dec_jnz:
    mov     rcx, rdi
1:  dec     rcx
    jnz     1b
    ret
# uint64_t sum_jrcxz(const uint64_t *v, size_t n): a loop that never touches the flags
sum_jrcxz:
    xor     eax, eax
    mov     rcx, rsi
1:  jrcxz   2f                      # exit when the counter is zero
    add     rax, [rdi]
    lea     rdi, [rdi + 8]
    lea     rcx, [rcx - 1]
    jmp     1b
2:  ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: loopbench.c
#include <stdio.h>
#include <stdint.h>
#include <time.h>
void with_loop(uint64_t), with_dec_jnz(uint64_t);
uint64_t sum_jrcxz(const uint64_t *, size_t);
static double now(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
int main(void)
{
    uint64_t n = 300000000;
    double t0 = now(); with_loop(n);    double t1 = now();
    with_dec_jnz(n);                    double t2 = now();
    printf("loop:      %.2f ns/iteration\n", (t1 - t0) * 1e9 / n);
    printf("dec + jnz: %.2f ns/iteration\n", (t2 - t1) * 1e9 / n);
    printf("loop is %s\n", (t1 - t0) > 2 * (t2 - t1) ? "more than 2x slower" : "not much slower");
    uint64_t v[] = { 1, 2, 3, 4, 5 };
    printf("sum_jrcxz = %lu, empty = %lu\n", (unsigned long)sum_jrcxz(v, 5), (unsigned long)sum_jrcxz(v, 0));
    return 0;
}
```

```console
$ gcc -O2 loopbench.c loopbench.S -o loopbench && ./loopbench
loop:      <any> ns/iteration
dec + jnz: <any> ns/iteration
loop is <any>
sum_jrcxz = 15, empty = 0
```

Timings depend on the machine and its load, so the last timing line is not checked. On this Coffee Lake the program printed `loop is more than 2x slower` in the runs made for this guide.

### 12.4 Demo: the Collatz sequence

The same program as in the ARM64 guide: if `n` is even, `n = n / 2`; otherwise `n = 3n + 1`; count the steps until `n == 1`. Compare the two versions: `test dil, 1` + `jz` replaces ARM64's `tbz`, and `lea rdi, [rdi + rdi*2 + 1]` computes `3n + 1` in one instruction where ARM64 needs two.

```asm
// file: collatz.S
    .intel_syntax noprefix
    .text
    .global collatz_steps
# uint64_t collatz_steps(uint64_t n)
collatz_steps:
    xor     eax, eax                # steps = 0
    cmp     rdi, 1
    jbe     2f                      # n <= 1: done
1:  inc     rax                     # steps++
    test    dil, 1                  # odd?
    jz      3f
    lea     rdi, [rdi + rdi*2 + 1]  # n = 3n + 1 (always even: do another step)
    jmp     1b
3:  shr     rdi, 1                  # n = n / 2
    cmp     rdi, 1
    jne     1b
2:  ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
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
$ gcc -O2 collatz_main.c collatz.S -o collatz && ./collatz
collatz(27) = 111 steps
longest below 100000: n=77031 with 350 steps
$ clang -O2 collatz_main.c collatz.S -o collatz_clang && ./collatz_clang
collatz(27) = 111 steps
longest below 100000: n=77031 with 350 steps
```

The same answers as on ARM64 (111 steps, and 350 steps for n = 77031), as expected.

### 12.5 The same function in AT&T syntax and in NASM

You will read code in all three syntaxes, so here is `collatz_steps` again, first in AT&T syntax (the GAS default, what `gcc -S` and `objdump` print), then in NASM. All three link against the same C `main`.

```asm
// file: collatz_att.S
# AT&T: source first, destination last; % before registers, $ before immediates;
# the operand size is a suffix (q = 64 bit, l = 32, w = 16, b = 8).
    .text
    .globl  collatz_steps
collatz_steps:
    xorl    %eax, %eax              # steps = 0
    cmpq    $1, %rdi                # AT&T order: compare rdi with 1
    jbe     2f
1:  incq    %rax
    testb   $1, %dil
    jz      3f
    leaq    1(%rdi,%rdi,2), %rdi    # disp(base,index,scale)
    jmp     1b
3:  shrq    $1, %rdi
    cmpq    $1, %rdi
    jne     1b
2:  ret
    .section .note.GNU-stack, "", @progbits
```

```nasm
; file: collatz.asm
; NASM: Intel order, no "ptr", ";" comments, local labels start with "."
        bits    64
        default rel
        section .text
        global  collatz_steps
collatz_steps:
        xor     eax, eax
        cmp     rdi, 1
        jbe     .done
.step:  inc     rax
        test    dil, 1
        jz      .even
        lea     rdi, [rdi + rdi*2 + 1]
        jmp     .step
.even:  shr     rdi, 1
        cmp     rdi, 1
        jne     .step
.done:  ret
        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ gcc -O2 collatz_main.c collatz_att.S -o collatz_att && ./collatz_att
collatz(27) = 111 steps
longest below 100000: n=77031 with 350 steps
$ nasm -f elf64 collatz.asm -o collatz_nasm.o && gcc -O2 collatz_main.c collatz_nasm.o -o collatz_nasm && ./collatz_nasm
collatz(27) = 111 steps
longest below 100000: n=77031 with 350 steps
$ gcc -c collatz.S -o c1.o && gcc -c collatz_att.S -o c2.o && cmp <(objcopy -O binary -j .text c1.o /dev/stdout) <(objcopy -O binary -j .text c2.o /dev/stdout) && echo "Intel and AT&T versions: identical machine code"
Intel and AT&T versions: identical machine code
```

The last command extracts the raw `.text` bytes of the Intel-syntax and AT&T-syntax objects and compares them: they are the same instructions, only spelled differently. Guide 01 covers the syntax rules in detail (see [guide 01](01-foundations-and-toolchain.md)).

---

## 13. `switch` with a jump table

A dense `switch` becomes a table of jump targets indexed by the case value. Two layouts exist:

1. **Absolute addresses** (`.quad label`) and `jmp [table + rdi*8]`. This needs the absolute address of `table` in the instruction, which is not allowed in a position-independent executable (and the table needs a dynamic relocation per entry).
2. **Relative offsets** (`.long label - table`): load the 32-bit offset, sign-extend it with `movsxd`, add the table's address, jump. This is what GCC and Clang emit for PIE and shared libraries, and what the ARM64 guide's demo does too.

```asm
// file: switch.S
// const char *day_kind(unsigned d): 0..6 -> name via a jump table
    .intel_syntax noprefix
    .text
    .global day_kind
day_kind:
    cmp     edi, 6
    ja      .Linvalid               # unsigned: also catches "negative" values
    lea     rdx, [rip + .Ltable]
    movsxd  rax, dword ptr [rdx + rdi*4]   # offset = table[d] (edi write zeroed rdi's top)
    add     rax, rdx                # target = table + offset
    jmp     rax                     # computed jump

    .section .rodata
    .balign 4
.Ltable:                            # offsets relative to the table: position independent
    .long   .Lweekend - .Ltable
    .long   .Lweekday - .Ltable
    .long   .Lweekday - .Ltable
    .long   .Lweekday - .Ltable
    .long   .Lweekday - .Ltable
    .long   .Lweekday - .Ltable
    .long   .Lweekend - .Ltable
    .text

.Lweekday:
    lea     rax, [rip + s_weekday]
    ret
.Lweekend:
    lea     rax, [rip + s_weekend]
    ret
.Linvalid:
    lea     rax, [rip + s_invalid]
    ret

    .section .rodata
s_weekday: .asciz "weekday"
s_weekend: .asciz "weekend"
s_invalid: .asciz "invalid"
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: switch_main.c
#include <stdio.h>
const char *day_kind(unsigned d);
int main(void) {
    for (unsigned d = 0; d < 8; d++)
        printf("day %u: %s\n", d, day_kind(d));
    printf("day -1: %s\n", day_kind(-1));
    return 0;
}
```

```console
$ gcc switch_main.c switch.S -o switch && ./switch
day 0: weekend
day 1: weekday
day 2: weekday
day 3: weekday
day 4: weekday
day 5: weekday
day 6: weekend
day 7: invalid
day -1: invalid
$ clang switch_main.c switch.S -o switch_pie && readelf -h switch_pie | grep Type && ./switch_pie | tail -1
  Type:                              DYN (Position-Independent Executable file)
day -1: invalid
```

`.Lweekday - .Ltable` is a difference between a label in `.text` and a label in `.rodata`. The assembler cannot compute it alone, so it emits a PC-relative relocation (`R_X86_64_PC32`) and the linker fills in the value; no run-time relocation is needed.

The **absolute** form assembles fine but does not link into a PIE:

```asm
// file: switch_abs.S
    .intel_syntax noprefix
    .text
    .global pick
pick:                               # int pick(unsigned i)
    jmp     qword ptr [.Ltab + rdi*8]   # absolute 32-bit address of .Ltab
.La: mov eax, 10
    ret
.Lb: mov eax, 20
    ret
    .section .rodata
.Ltab: .quad .La, .Lb
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: switch_abs_main.c
#include <stdio.h>
int pick(unsigned);
int main(void) { printf("%d %d\n", pick(0), pick(1)); return 0; }
```

```console
$ gcc -no-pie switch_abs_main.c switch_abs.S -o switch_abs && ./switch_abs
10 20
$ gcc -pie switch_abs_main.c switch_abs.S -o switch_abs_pie
/usr/bin/ld.bfd: <any>: relocation R_X86_64_32 against `.rodata' can not be used when making a PIE object; recompile with -fPIE
/usr/bin/ld.bfd: failed to set dynamic section sizes: bad value
collect2: error: ld returned 1 exit status
$ gcc -c switch_abs.S && readelf -r switch_abs.o | grep R_X86
000000000003  00020000000b R_X86_64_32S      0000000000000000 .rodata + 0
000000000000  000100000001 R_X86_64_64       0000000000000000 .text + 7
000000000008  000100000001 R_X86_64_64       0000000000000000 .text + d
```

The `jmp` needs the relocation `R_X86_64_32S`: a sign-extended 32-bit absolute address, which can only describe addresses in the low 2 GiB. A PIE can be loaded anywhere, so the linker refuses (its message names the relocation family loosely as `R_X86_64_32`). The `.quad` entries use `R_X86_64_64`, which a PIE could handle with dynamic relocations, but the `jmp` cannot. Guide 01 explains the addressing side of this (see [guide 01](01-foundations-and-toolchain.md)), and [guide 03](03-functions-abi-and-os.md) covers relocations in depth.

### 13.1 What the compiler generates

```c
// file: sw.c
int classify(int op, int a, int b)
{
    switch (op) {
    case 0: return a + b;
    case 1: return a - b;
    case 2: return a * b;
    case 3: return a & b;
    case 4: return a | b;
    case 5: return a ^ b;
    default: return -1;
    }
}
```

```console
$ gcc -O2 -fPIE -fno-reorder-blocks-and-partition -fno-asynchronous-unwind-tables -S -masm=intel -o - sw.c | grep -vE '^\s*\.(file|text|globl|type|size|ident|p2align|align|section)'
	.intel_syntax noprefix
"classify":
	mov	ecx, edx
	cmp	edi, 5
	ja	.L10
	lea	rax, .L4[rip]
	mov	edi, edi
	movsxd	rdx, DWORD PTR [rax+rdi*4]
	add	rdx, rax
	jmp	rdx
.L4:
	.long	.L9-.L4
	.long	.L8-.L4
	.long	.L7-.L4
	.long	.L6-.L4
	.long	.L5-.L4
	.long	.L3-.L4
.L5:
	mov	eax, esi
	or	eax, ecx
	ret
.L3:
	mov	eax, esi
	xor	eax, ecx
	ret
.L9:
	lea	eax, [rsi+rcx]
	ret
.L8:
	mov	eax, esi
	sub	eax, ecx
	ret
.L7:
	mov	eax, esi
	imul	eax, ecx
	ret
.L6:
	mov	eax, esi
	and	eax, ecx
	ret
.L10:
	mov	eax, -1
	ret
```

GCC uses the relative layout (`.long .L9-.L4`, ...), exactly like our demo. (`-fno-reorder-blocks-and-partition` stops GCC from moving the rarely used `default` case into a separate `.text.unlikely` section, which makes the listing harder to read; GCC writes `.L4[rip]` where we write `[rip + .L4]`, both are accepted.) With `-fcf-protection` (enabled by default on several distributions, for Intel CET), the computed jump becomes `notrack jmp rax`: the `notrack` prefix tells the indirect-branch-tracking hardware that this target does not need an `endbr64` instruction, because the table is read-only and the index was bounds-checked. CET is covered in [guide 05](05-advanced-topics.md).

```console
$ gcc -O2 -fPIE -fcf-protection -S -masm=intel -o - sw.c | grep -E 'jmp|endbr'
	endbr64
	notrack jmp	rdx
```

---
## 14. String instructions

The string instructions work on memory addressed by fixed registers: **`rsi` is the source, `rdi` the destination**, and both advance automatically by the element size (1, 2, 4 or 8 bytes). The direction flag DF chooses the direction: DF = 0 (the normal state, required by the ABI) counts **up**, DF = 1 counts down.

| Instruction | Operation (DF = 0) | Sizes |
|---|---|---|
| `movsb/w/d/q` | `[rdi] = [rsi]`; `rsi += n; rdi += n` | b w d q |
| `stosb/w/d/q` | `[rdi] = al/ax/eax/rax`; `rdi += n` | |
| `lodsb/w/d/q` | `al/ax/eax/rax = [rsi]`; `rsi += n` | |
| `cmpsb/w/d/q` | flags of `cmp [rsi], [rdi]`; both advance | |
| `scasb/w/d/q` | flags of `cmp al/ax/eax/rax, [rdi]`; `rdi += n` | |

Prefixes turn them into loops counted by **`rcx`**:

| Prefix | Repeat while | Used with |
|---|---|---|
| `rep` | `rcx != 0` (decremented each time) | `movs`, `stos` (and `lods`, rarely useful) |
| `repe` / `repz` | `rcx != 0` and ZF = 1 (equal) | `cmps`, `scas`: find the first difference |
| `repne` / `repnz` | `rcx != 0` and ZF = 0 (not equal) | `cmps`, `scas`: find the first match |

After a `repe`/`repne` loop, check **ZF** to know why it stopped (match found or count exhausted), and note that `rsi`/`rdi` point **one element past** the element that stopped the loop.

Syntax notes:

- GAS Intel and NASM write `rep movsb`, `repne scasb`. AT&T writes the same (`rep movsb`, `repne scasb`); the operands are implicit in all three. You can also spell the operands out in GAS Intel syntax (`movs byte ptr [rdi], byte ptr [rsi]`), which only documents them.
- **`movsd` has two meanings**: the string instruction "move doubleword" and the SSE2 instruction "move scalar double". With no operands it is the string instruction; with operands (`movsd xmm0, [rdi]`) it is the SSE one. The same holds for `cmpsd`.

### 14.1 Demo: the C library basics with string instructions

```asm
// file: strings.S
    .intel_syntax noprefix
    .text
    .global s_memcpy, s_memset, s_strlen, s_memcmp, s_memchr, s_memmove

# void *s_memcpy(void *dst, const void *src, size_t n)
s_memcpy:
    mov     rax, rdi                # return dst
    mov     rcx, rdx
    rep movsb                       # rdi, rsi, rcx are exactly the ABI's argument registers
    ret

# void *s_memset(void *dst, int c, size_t n)
s_memset:
    mov     r8, rdi
    mov     eax, esi                # al = byte to store
    mov     rcx, rdx
    rep stosb
    mov     rax, r8
    ret

# size_t s_strlen(const char *s)
s_strlen:
    xor     eax, eax                # al = 0: the byte we search for
    mov     rcx, -1                 # "infinite" count
    mov     rdx, rdi
    repne scasb                     # scan until [rdi] == al
    sub     rdi, rdx                # rdi is one past the NUL
    lea     rax, [rdi - 1]
    ret

# int s_memcmp(const void *a, const void *b, size_t n): <0, 0, >0
s_memcmp:
    mov     rcx, rdx
    xor     eax, eax
    test    rcx, rcx                # n == 0: equal (and repe would not set flags)
    jz      1f
    xchg    rsi, rdi                # cmpsb compares [rsi] with [rdi]: make rsi = a
    repe cmpsb                      # stop at the first difference
    je      1f                      # ZF = 1: all n bytes equal
    movzx   eax, byte ptr [rsi - 1] # the differing bytes (pointers went one past)
    movzx   ecx, byte ptr [rdi - 1]
    sub     eax, ecx
1:  ret

# void *s_memchr(const void *s, int c, size_t n)
s_memchr:
    mov     eax, esi
    mov     rcx, rdx
    test    rcx, rcx
    jz      1f
    repne scasb
    jne     1f                      # ZF = 0: not found
    lea     rax, [rdi - 1]
    ret
1:  xor     eax, eax
    ret

# void *s_memmove(void *dst, const void *src, size_t n): copies backward if needed
s_memmove:
    mov     rax, rdi
    mov     rcx, rdx
    mov     r8, rdi
    sub     r8, rsi                 # dst - src (unsigned)
    cmp     r8, rdx
    jae     1f                      # dst before src, or no overlap: copy forward
    lea     rsi, [rsi + rdx - 1]    # start from the last byte
    lea     rdi, [rdi + rdx - 1]
    std                             # DF = 1: go down
    rep movsb
    cld                             # the ABI requires DF = 0 on return
    ret
1:  rep movsb
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: strings.c
#include <stdio.h>
#include <string.h>
void *s_memcpy(void *, const void *, size_t);
void *s_memset(void *, int, size_t);
size_t s_strlen(const char *);
int s_memcmp(const void *, const void *, size_t);
void *s_memchr(const void *, int, size_t);
void *s_memmove(void *, const void *, size_t);

int main(void)
{
    char buf[32];
    s_memset(buf, '.', 31); buf[31] = 0;
    s_memcpy(buf + 4, "hello", 5);
    printf("memset+memcpy: \"%s\"\n", buf);
    printf("strlen(\"x86-64\") = %zu, strlen(\"\") = %zu\n", s_strlen("x86-64"), s_strlen(""));
    printf("memcmp abc/abd = %d, abd/abc = %d, abc/abc = %d, n=0: %d\n",
           s_memcmp("abc", "abd", 3), s_memcmp("abd", "abc", 3),
           s_memcmp("abc", "abc", 3), s_memcmp("a", "b", 0));
    const char *t = "find the x here";
    char *p = s_memchr(t, 'x', strlen(t));
    printf("memchr 'x' at offset %td; 'z' -> %p\n", p - t, s_memchr(t, 'z', strlen(t)));
    char m[] = "0123456789";
    s_memmove(m + 2, m, 6);                 // overlapping, dst after src
    printf("memmove right: %s\n", m);
    char n[] = "0123456789";
    s_memmove(n, n + 2, 6);                 // overlapping, dst before src
    printf("memmove left:  %s\n", n);
    char o[] = "0123456789";
    s_memcpy(o + 2, o, 6);                  // what goes wrong without memmove?
    printf("rep movsb forward on overlap: %s\n", o);
    return 0;
}
```

```console
$ gcc -O1 strings.c strings.S -o strings && ./strings
memset+memcpy: "....hello......................"
strlen("x86-64") = 6, strlen("") = 0
memcmp abc/abd = -1, abd/abc = 1, abc/abc = 0, n=0: 0
memchr 'x' at offset 9; 'z' -> (nil)
memmove right: 0101234589
memmove left:  2345676789
rep movsb forward on overlap: 0101010189
```

The last line shows the classic `memmove` bug. Copying forward when the buffers overlap and `dst > src` overwrites source bytes before they are read, so `01` is smeared over the whole range. `rep movsb` is *defined* as a sequence of single-byte moves, so even the fast microcoded version must produce this result. (C's `memcpy` makes no such promise: with overlapping buffers it is undefined behavior, and a vectorized implementation can produce yet another result.)

### 14.2 Performance: ERMSB and FSRM

String instructions were slow for a long time, then became fast again:

- **ERMSB** ("enhanced `rep movsb`/`stosb`", Ivy Bridge and later; `cpuid` leaf 7, EBX bit 9): `rep movsb` and `rep stosb` copy in large chunks internally and are competitive with vector loops for large sizes. This machine has it (`erms` in `/proc/cpuinfo`).
- **FSRM** ("fast short `rep mov`", Ice Lake and Zen 3 and later; leaf 7, EDX bit 4) removes most of the startup cost for short copies. This machine does **not** have it, so `rep movsb` costs a few dozen cycles before the first byte moves.
- `repe cmpsb` and `repne scasb` were **not** optimized: they process about one byte per cycle or slower. Real `strlen`, `memchr` and `memcmp` implementations use SSE2/AVX2 (see [guide 04](04-floating-point-and-simd.md)); the demos above are for understanding, not speed.

```console
$ grep -o -w -E 'erms|fsrm' /proc/cpuinfo | sort -u
erms
```

glibc's `memcpy` chooses between vector loops and `rep movsb` at run time, depending on the size and on these CPU features.

---

## 15. Stack instructions

The stack grows **down**. `rsp` points to the last pushed value (the "top"), and the ABI requires `rsp` to be a multiple of 16 just before every `call` (details in [guide 03](03-functions-abi-and-os.md)).

| Instruction | Effect |
|---|---|
| `push r/m64` | `rsp -= 8; [rsp] = src` |
| `push imm8` / `push imm32` | pushes the immediate **sign-extended to 64 bits** |
| `pop r/m64` | `dst = [rsp]; rsp += 8` |
| `push r/m16` / `pop r/m16` | 16-bit forms (`rsp` moves by 2!); there is **no 32-bit push** in 64-bit mode |
| `pushfq` / `popfq` | push / pop RFLAGS (`popfq` cannot change privileged bits in user mode) |
| `call rel32` / `call r/m64` | push the return address, jump |
| `ret` | pop the return address, jump to it |
| `ret imm16` | pop the return address, then `rsp += imm16` (callee pops its arguments; not used by the System V ABI) |
| `enter size, level` | `push rbp; mov rbp, rsp; sub rsp, size` (for `level = 0`) |
| `leave` | `mov rsp, rbp; pop rbp` |

Details:

- `push rsp` pushes the value `rsp` had **before** the push. `pop rsp` loads the popped value into `rsp` (the increment is lost).
- `push`/`pop` are fast: the CPU has a dedicated "stack engine" that tracks `rsp` changes without using the ALU.
- `enter` is slow (about 12 micro-operations on Intel) and nobody uses it; `leave` is cheap and compilers use it to tear down frames. With `level > 0`, `enter` also copies `level − 1` frame pointers from the enclosing frame, a feature designed for Pascal-style nested procedures.

```asm
// file: stack.S
    .intel_syntax noprefix
    .text
    .global push_imm8, push_imm32, push_rsp_test, push16_delta, enter_leave, callee_pops

# uint64_t push_imm8(void):  push -1  (imm8, sign-extended)
push_imm8:
    push    -1
    pop     rax
    ret

# uint64_t push_imm32(void): push the imm32 0x80000000, sign-extended to 64 bits
push_imm32:
    push    0xffffffff80000000      # = imm32 0x80000000 sign-extended; see below
    pop     rax
    ret

# int64_t push_rsp_test(void): pushed value minus the old rsp (0 = old value)
push_rsp_test:
    mov     rdx, rsp
    push    rsp
    pop     rax
    sub     rax, rdx
    ret

# int64_t push16_delta(void): how much does "push ax" move rsp?
push16_delta:
    mov     rdx, rsp
    push    ax
    mov     rax, rdx
    sub     rax, rsp                # bytes pushed
    add     rsp, 2                  # undo (pop ax would also work)
    ret

# int64_t enter_leave(int64_t x): a frame made with enter/leave; returns rbp - rsp + x
enter_leave:
    enter   32, 0                   # push rbp; mov rbp, rsp; sub rsp, 32
    mov     [rbp - 8], rdi          # a local variable
    mov     rax, rbp
    sub     rax, rsp                # 32
    add     rax, [rbp - 8]
    leave                           # mov rsp, rbp; pop rbp
    ret

# int64_t callee_pops(int64_t x): pushes an argument for a helper that removes it with "ret 8"
callee_pops:
    mov     rdx, rsp
    push    rdi                     # argument on the stack
    call    .Lhelper
    sub     rdx, rsp                # 0 if the helper popped the argument
    add     rax, rdx
    ret
.Lhelper:
    mov     rax, [rsp + 8]          # the argument, above the return address
    imul    rax, rax, 10
    ret     8                       # return and drop 8 bytes of arguments
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: stack.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
uint64_t push_imm8(void), push_imm32(void);
int64_t push_rsp_test(void), push16_delta(void), enter_leave(int64_t), callee_pops(int64_t);
int main(void)
{
    printf("push -1         -> 0x%016" PRIx64 "\n", push_imm8());
    printf("push -2^31      -> 0x%016" PRIx64 "\n", push_imm32());
    printf("push rsp pushes old rsp + %" PRId64 "\n", push_rsp_test());
    printf("push ax moves rsp by %" PRId64 " bytes\n", push16_delta());
    printf("enter_leave(100) = %" PRId64 "\n", enter_leave(100));
    printf("callee_pops(7)   = %" PRId64 "\n", callee_pops(7));
    return 0;
}
```

```console
$ gcc -O1 stack.c stack.S -o stack && ./stack
push -1         -> 0xffffffffffffffff
push -2^31      -> 0xffffffff80000000
push rsp pushes old rsp + 0
push ax moves rsp by 2 bytes
enter_leave(100) = 132
callee_pops(7)   = 70
```

The immediate of `push` is at most 32 bits and is sign-extended, so the 32-bit pattern `0x80000000` is pushed as `0xffffffff80000000`. GAS protects you from the surprise: it accepts only immediates that mean the same value after sign extension, and rejects the positive number 2³¹:

```asm
// file: push_bad.S
    .intel_syntax noprefix
    .text
    push    0x80000000              # 2^31 is not a sign-extended imm32
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -c push_bad.S
<any>: Assembler messages:
push_bad.S:4: Error: operand type mismatch for `push'
```

Write the value you actually mean, `0xffffffff80000000` or `-2147483648`, as in `push_imm32` above. NASM is more permissive: it encodes `push 0x80000000` anyway and only warns:

```nasm
; file: push.asm
    bits 64
    section .text
    push    0x80000000
```

```console
$ nasm -f elf64 push.asm -o push.o && objdump -d -M intel push.o | tail -1
push.asm:4: warning: signed dword exceeds bounds [-w+number-overflow]
   0:	68 00 00 00 80       	push   0xffffffff80000000
```

To push an arbitrary 64-bit constant, load it into a register first (`mov rax, imm64; push rax`).

ARM64 has no `push`/`pop`: it uses `stp`/`ldp` with pre/post-indexed addressing and must keep `sp` 16-byte aligned at all times, while x86-64 only requires 16-byte alignment at call boundaries.

---

## 16. `cpuid`: identifying the processor

`cpuid` takes a **leaf** number in `eax` (and a **subleaf** in `ecx` for some leaves) and returns four 32-bit values in `eax`, `ebx`, `ecx`, `edx`. It always writes all four, so it **clobbers `rbx`**, a callee-saved register: an assembly function that executes `cpuid` must save and restore `rbx`. The upper halves of the four 64-bit registers are cleared.

Leaves used in practice:

| Leaf | Returns |
|---|---|
| `0` | max standard leaf in `eax`; vendor string in **`ebx`, `edx`, `ecx`** (in that order): `GenuineIntel`, `AuthenticAMD`, ... |
| `1` | family/model/stepping in `eax`; feature bits in `ecx` and `edx` (SSE3, SSSE3, SSE4.1/4.2, POPCNT, AES, AVX, FMA, RDRAND, ...) |
| `7` (subleaf 0) | extended features in `ebx`, `ecx`, `edx`: BMI1, AVX2, BMI2, ERMSB, AVX-512*, RDSEED, ADX, SHA, FSRM, CET, ... |
| `0x80000000` | max extended leaf |
| `0x80000001` | AMD-origin features: LAHF/SAHF in 64-bit mode, LZCNT (called ABM), `syscall`, NX, long mode |
| `0x80000002`–`4` | the 48-byte **brand string** |
| `0x80000007` | EDX bit 8: invariant TSC |

Some features also need **operating-system support**. AVX uses the larger `ymm` registers, which the kernel must save on context switches. The rule: AVX is usable only if `cpuid` leaf 1 reports both AVX (ECX bit 28) and OSXSAVE (ECX bit 27) *and* `xgetbv` with `ecx = 0` returns XCR0 with bits 1 and 2 set (SSE and AVX state enabled). AVX-512 additionally needs XCR0 bits 5–7. [Guide 04](04-floating-point-and-simd.md) uses this for runtime dispatch.

### 16.1 Demo: vendor, brand, family and feature bits

```asm
// file: cpuid.S
    .intel_syntax noprefix
    .text
    .global cpuid4, xgetbv0
# void cpuid4(uint32_t leaf, uint32_t subleaf, uint32_t out[4])  -- out = eax, ebx, ecx, edx
cpuid4:
    push    rbx                     # cpuid writes ebx, which is callee-saved
    mov     r8, rdx                 # out pointer (cpuid writes edx)
    mov     eax, edi
    mov     ecx, esi
    cpuid
    mov     [r8], eax
    mov     [r8 + 4], ebx
    mov     [r8 + 8], ecx
    mov     [r8 + 12], edx
    pop     rbx
    ret

# uint64_t xgetbv0(void): XCR0, the state components enabled by the OS
xgetbv0:
    xor     ecx, ecx
    xgetbv                          # edx:eax = XCR0
    shl     rdx, 32
    or      rax, rdx
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: cpuinfo.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
void cpuid4(uint32_t leaf, uint32_t sub, uint32_t out[4]);
uint64_t xgetbv0(void);
enum { EAX, EBX, ECX, EDX };

struct feat { const char *name; uint32_t leaf, sub; int reg, bit; };
static const struct feat feats[] = {
    { "sse2",   1, 0, EDX, 26 }, { "sse3",    1, 0, ECX, 0 },  { "ssse3",  1, 0, ECX, 9 },
    { "sse4.1", 1, 0, ECX, 19 }, { "sse4.2",  1, 0, ECX, 20 }, { "popcnt", 1, 0, ECX, 23 },
    { "aes",    1, 0, ECX, 25 }, { "avx",     1, 0, ECX, 28 }, { "fma",    1, 0, ECX, 12 },
    { "f16c",   1, 0, ECX, 29 }, { "rdrand",  1, 0, ECX, 30 }, { "movbe",  1, 0, ECX, 22 },
    { "bmi1",   7, 0, EBX, 3 },  { "avx2",    7, 0, EBX, 5 },  { "bmi2",   7, 0, EBX, 8 },
    { "erms",   7, 0, EBX, 9 },  { "avx512f", 7, 0, EBX, 16 }, { "rdseed", 7, 0, EBX, 18 },
    { "adx",    7, 0, EBX, 19 }, { "sha",     7, 0, EBX, 29 }, { "fsrm",   7, 0, EDX, 4 },
    { "lzcnt",  0x80000001, 0, ECX, 5 }, { "lahf64", 0x80000001, 0, ECX, 0 },
};

int main(void)
{
    uint32_t r[4];
    char vendor[13];
    cpuid4(0, 0, r);
    memcpy(vendor, &r[EBX], 4); memcpy(vendor + 4, &r[EDX], 4); memcpy(vendor + 8, &r[ECX], 4);
    vendor[12] = 0;
    printf("max leaf 0x%x, vendor \"%s\"\n", r[EAX], vendor);

    char brand[49] = { 0 };
    for (uint32_t i = 0; i < 3; i++) {
        cpuid4(0x80000002 + i, 0, r);
        memcpy(brand + 16 * i, r, 16);
    }
    printf("brand \"%s\"\n", brand);

    cpuid4(1, 0, r);
    unsigned stepping = r[EAX] & 0xf, model = r[EAX] >> 4 & 0xf, family = r[EAX] >> 8 & 0xf;
    if (family == 6 || family == 15) model += (r[EAX] >> 16 & 0xf) << 4;   // extended model
    if (family == 15) family += r[EAX] >> 20 & 0xff;                        // extended family
    printf("family %u, model 0x%x, stepping %u\n", family, model, stepping);

    printf("features:");
    for (size_t i = 0; i < sizeof feats / sizeof *feats; i++) {
        cpuid4(feats[i].leaf, feats[i].sub, r);
        printf(" %s%s", (r[feats[i].reg] >> feats[i].bit & 1) ? "+" : "-", feats[i].name);
        if (i % 8 == 7) printf("\n         ");
    }
    putchar('\n');
    uint64_t xcr0 = xgetbv0();
    printf("XCR0 = 0x%llx: SSE state %s, AVX state %s, AVX-512 state %s\n",
           (unsigned long long)xcr0, xcr0 & 2 ? "on" : "off", xcr0 & 4 ? "on" : "off",
           (xcr0 & 0xe0) == 0xe0 ? "on" : "off");
    cpuid4(0x80000007, 0, r);
    printf("invariant TSC: %s\n", r[EDX] >> 8 & 1 ? "yes" : "no");

    __builtin_cpu_init();
    printf("GCC builtin agrees: avx2=%d bmi2=%d avx512f=%d\n",
           !!__builtin_cpu_supports("avx2"), !!__builtin_cpu_supports("bmi2"),
           !!__builtin_cpu_supports("avx512f"));
    printf("x86-64 level: v2=%d v3=%d v4=%d\n", !!__builtin_cpu_supports("x86-64-v2"),
           !!__builtin_cpu_supports("x86-64-v3"), !!__builtin_cpu_supports("x86-64-v4"));
    return 0;
}
```

```console
$ gcc -O1 cpuinfo.c cpuid.S -o cpuinfo && ./cpuinfo
max leaf 0x16, vendor "GenuineIntel"
brand "Intel(R) Core(TM) i7-9750HF CPU @ 2.60GHz"
family 6, model 0x9e, stepping 13
features: +sse2 +sse3 +ssse3 +sse4.1 +sse4.2 +popcnt +aes +avx
          +fma +f16c +rdrand +movbe +bmi1 +avx2 +bmi2 +erms
          -avx512f +rdseed +adx -sha -fsrm +lzcnt +lahf64
XCR0 = 0x1f: SSE state on, AVX state on, AVX-512 state off
invariant TSC: yes
GCC builtin agrees: avx2=1 bmi2=1 avx512f=0
x86-64 level: v2=1 v3=1 v4=0
```

The output is specific to this machine, a Coffee Lake laptop: family 6, model `0x9e`, everything up to AVX2/BMI2/ADX, no AVX-512, no SHA, no FSRM. It is an **x86-64-v3** CPU (guide 01 explains the levels). Model numbers are not ordered by age or speed; to decide what code to run, test feature bits, never model numbers.

`cpuid` is also virtualized: hypervisors and emulators report whatever they want. Running the same binary under QEMU's user-mode emulator with its "max" CPU model gives a different processor:

```console
$ qemu-x86_64 -cpu max ./cpuinfo
max leaf 0xd, vendor "AuthenticAMD"
brand "QEMU TCG CPU version 2.5+"
family 6, model 0x6, stepping 3
features: +sse2 +sse3 +ssse3 +sse4.1 +sse4.2 +popcnt +aes +avx
          +fma +f16c +rdrand +movbe +bmi1 +avx2 +bmi2 +erms
          -avx512f +rdseed +adx +sha +fsrm +lzcnt +lahf64
XCR0 = 0x21f: SSE state on, AVX state on, AVX-512 state off
invariant TSC: no
GCC builtin agrees: avx2=1 bmi2=1 avx512f=0
x86-64 level: v2=1 v3=1 v4=0
```

QEMU reports an AMD vendor string, its own brand string and more features (SHA and FSRM, which this CPU lacks), and no invariant TSC, but not AVX-512: QEMU 11.1's TCG emulator does not implement it (an AVX-512 instruction such as `vpxorq zmm0, zmm0, zmm0` stops with `SIGILL` even under `-cpu max`). Note that `xgetbv` reports the XCR0 value QEMU emulates.

> `cpuid` is slow (100–200 cycles, and it causes a VM exit under a hypervisor, which costs much more). Call it once at startup and cache the result. It is also a **serializing** instruction: it waits for all earlier instructions to complete, which made it popular for benchmarking with `rdtsc` (next section).

---

## 17. Time stamps and random numbers

### 17.1 `rdtsc` and `rdtscp`

`rdtsc` reads the 64-bit **time stamp counter** into `edx:eax` (high half in `edx`; the upper halves of `rax` and `rdx` are cleared). On every CPU of the last 15 years the TSC is **invariant**: it ticks at a constant rate (usually the nominal frequency, here 2.6 GHz) regardless of turbo, power states or the core it runs on. So it measures *wall-clock time in TSC ticks*, not core clock cycles.

Ordering matters. `rdtsc` is not serializing: the CPU may execute it before earlier instructions finish, or let later ones start before it. The common patterns:

- `lfence; rdtsc` — on Intel (and on AMD with the right MSR setting, which Linux enables), `lfence` waits for all earlier instructions to complete before `rdtsc` runs.
- `rdtscp` — waits for earlier instructions to complete before reading the counter (later instructions may still start early, so add an `lfence` after it), and also returns `IA32_TSC_AUX` in `ecx`. Linux stores the **CPU number** there (low 12 bits) and the NUMA node above it.

```asm
// file: tsc.S
    .intel_syntax noprefix
    .text
    .global tsc_start, tsc_stop, rdtscp_cpu, imul_chain
# uint64_t tsc_start(void)
tsc_start:
    lfence                          # wait for earlier instructions
    rdtsc
    shl     rdx, 32
    or      rax, rdx
    ret
# uint64_t tsc_stop(void)
tsc_stop:
    rdtscp                          # waits for earlier instructions; ecx = TSC_AUX
    lfence                          # keep later instructions from starting early
    shl     rdx, 32
    or      rax, rdx
    ret
# unsigned rdtscp_cpu(void): the CPU number Linux stores in TSC_AUX
rdtscp_cpu:
    rdtscp
    mov     eax, ecx
    and     eax, 0xfff
    ret
# uint64_t imul_chain(uint64_t n): n dependent multiplications
imul_chain:
    mov     eax, 1
    mov     rcx, rdi
1:  imul    rax, rax, 3             # each imul waits for the previous one
    dec     rcx
    jnz     1b
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: tsc.c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdint.h>
#include <time.h>
uint64_t tsc_start(void), tsc_stop(void), imul_chain(uint64_t);
unsigned rdtscp_cpu(void);
static double now(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
int main(void)
{
    double w0 = now(); uint64_t t0 = tsc_start();
    struct timespec d = { 0, 100000000 };            // 100 ms
    nanosleep(&d, NULL);
    uint64_t t1 = tsc_stop(); double w1 = now();
    printf("TSC frequency: %.2f GHz\n", (t1 - t0) / (w1 - w0) / 1e9);

    uint64_t n = 10000000, best = UINT64_MAX;
    for (int rep = 0; rep < 5; rep++) {
        uint64_t a = tsc_start();
        imul_chain(n);
        uint64_t b = tsc_stop();
        if (b - a < best) best = b - a;
    }
    printf("dependent imul: %.2f TSC ticks each\n", (double)best / n);
    printf("rdtscp cpu %u, sched_getcpu %d\n", rdtscp_cpu(), sched_getcpu());
    return 0;
}
```

```console
$ gcc -O1 tsc.c tsc.S -o tsc && taskset -c 2 ./tsc
TSC frequency: <any> GHz
dependent imul: <any> TSC ticks each
rdtscp cpu 2, sched_getcpu 2
```

The TSC frequency printed was 2.59 GHz (the nominal 2.6 GHz) in every run. The `imul` figure varied from run to run (one run printed 7.26 ticks while the machine was busy with other work). The latency of `imul` is 3 *core* cycles, but the TSC does not count core cycles: when turbo runs the core above 2.6 GHz, 3 cycles take fewer than 3 ticks; when the core runs slower, or shares its resources with a busy hyper-thread, they take more. This is the main trap of `rdtsc`. For true cycle counts use performance counters (`perf stat`, [guide 05](05-advanced-topics.md)). `taskset -c 2` pins the program to CPU 2, so the two ways of asking "which CPU am I on" agree.

### 17.2 `rdrand` and `rdseed`

| Instruction | Source | Use |
|---|---|---|
| `rdrand r16/32/64` | output of a hardware DRBG (deterministic random bit generator, AES-CTR based), reseeded from a hardware entropy source | random numbers, quickly |
| `rdseed r16/32/64` | conditioned output of the entropy source itself | seeding your own generator |

Both report success in **CF**: CF = 1 means the register holds a random value, CF = 0 means "no value available now, try again" (and the register is zeroed). `rdrand` almost never fails, but Intel recommends retrying up to 10 times; `rdseed` fails more often when called in a tight loop, because entropy arrives slowly, and should be retried with a `pause`.

```asm
// file: rand.S
    .intel_syntax noprefix
    .text
    .global hw_rand, hw_seed_failures
# int hw_rand(uint64_t *out): 1 on success (with up to 10 retries), 0 on failure
hw_rand:
    mov     ecx, 10
1:  rdrand  rax
    jc      2f                      # CF = 1: valid
    dec     ecx
    jnz     1b
    xor     eax, eax
    ret
2:  mov     [rdi], rax
    mov     eax, 1
    ret
# uint64_t hw_seed_failures(uint64_t n): call rdseed n times in a tight loop, count failures
hw_seed_failures:
    xor     eax, eax
    mov     rcx, rdi
1:  rdseed  rdx
    adc     rax, 0                  # counts successes (CF = 1)
    dec     rcx                     # dec keeps CF, but we already used it
    jnz     1b
    sub     rdi, rax                # failures = n - successes
    mov     rax, rdi
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: rand.c
#include <stdio.h>
#include <stdint.h>
int hw_rand(uint64_t *);
uint64_t hw_seed_failures(uint64_t);
int main(void)
{
    for (int i = 0; i < 3; i++) {
        uint64_t r;
        if (hw_rand(&r)) printf("rdrand: 0x%016llx\n", (unsigned long long)r);
        else             printf("rdrand failed\n");
    }
    uint64_t n = 1000000, f = hw_seed_failures(n);
    printf("rdseed in a tight loop: %llu of %llu calls failed%s\n",
           (unsigned long long)f, (unsigned long long)n, f ? "" : " (none this time)");
    return 0;
}
```

```console
$ gcc -O1 rand.c rand.S -o rand && ./rand
rdrand: 0x<any>
rdrand: 0x<any>
rdrand: 0x<any>
rdseed in a tight loop: <any> of 1000000 calls failed<any>
```

In this single-threaded test no `rdseed` call failed on this machine; failures appear when the entropy source cannot keep up, for example when several cores call `rdseed` at the same time. The code must handle them anyway.

Things to know:

- **Do not use either as your only entropy source for keys.** Use the kernel's `getrandom(2)` ([guide 03](03-functions-abi-and-os.md)), which mixes hardware randomness with other sources. Linux does use `rdrand`/`rdseed` as an input.
- Hardware bugs happened: some AMD processors returned all ones (`0xffffffff`, with CF = 1) from `rdrand` after a suspend/resume cycle until firmware was fixed, and Linux checks for this. Trust, but sanity-check.
- Both are slow compared with a software PRNG (hundreds of cycles on many CPUs); use them for seeding.

---

## 18. Legacy instructions and oddities

### 18.1 Instructions removed in 64-bit mode

AMD64 dropped a set of 32-bit instructions and reused some of their opcodes. They still work in 32-bit code on the same CPU, but in 64-bit mode they are invalid (the assembler refuses them; hand-encoded bytes raise `#UD`):

| Removed | Was | Opcode now used for |
|---|---|---|
| `aaa aas aam aad daa das` | BCD arithmetic adjustments | — |
| `inc r32` / `dec r32` one-byte forms (`40`–`4f`) | short `inc`/`dec` | **the REX prefixes** (`inc eax` now uses `ff c0`) |
| `pusha popa` | push/pop all registers | — |
| `push`/`pop` of `cs ds es ss` | segment registers | (`push fs`/`gs` remain) |
| `bound` | array bounds check | EVEX prefix (AVX-512) |
| `into` | interrupt on overflow | — |
| `lds les` | load far pointer | VEX prefixes (`c4`/`c5`) |
| `arpl` | adjust RPL | `movsxd` |
| `salc` | set AL from CF (undocumented) | — |
| `jmp ptr16:32` / `call ptr16:32` | far jump/call with an immediate address | — |

```asm
// file: removed.S
    .intel_syntax noprefix
    .text
    aaa
    daa
    pusha
    push    ds
    into
    bound   eax, [rdi]
    lds     eax, [rdi]
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -c removed.S -o removed.o
<any>: Assembler messages:
removed.S:4: Error: `aaa' is not supported in 64-bit mode
removed.S:5: Error: `daa' is not supported in 64-bit mode
removed.S:6: Error: `pusha' is not supported in 64-bit mode
removed.S:7: Error: you can't `push ds'
removed.S:8: Error: `into' is not supported in 64-bit mode
removed.S:9: Error: `bound' is not supported in 64-bit mode
removed.S:10: Error: `lds' is not supported in 64-bit mode
```

### 18.2 Oddities that still exist

```asm
// file: oddities.S
    .intel_syntax noprefix
    .text
    .global xlat_hex, xchg_eax_eax, nop_is_xchg, sahf_roundtrip, cmpxchg16b_demo
# char xlat_hex(unsigned v): table lookup with xlatb: al = [rbx + al]
xlat_hex:
    push    rbx
    lea     rbx, [rip + hexdigits]
    mov     eax, edi
    and     eax, 15
    xlatb
    pop     rbx
    ret

# uint64_t xchg_eax_eax(uint64_t x): NOT a no-op in 64-bit mode
xchg_eax_eax:
    mov     rax, rdi
    xchg    eax, eax                # a 32-bit write: clears bits 63..32
    ret

# uint64_t nop_is_xchg(uint64_t x): opcode 0x90 ("xchg eax, eax" in 1978) is a real nop
nop_is_xchg:
    mov     rax, rdi
    .byte   0x90                    # nop: rax unchanged
    ret

# unsigned sahf_roundtrip(unsigned ah_in): load flags from AH, read them back
sahf_roundtrip:
    mov     eax, edi
    shl     eax, 8                  # into ah
    sahf                            # SF ZF AF PF CF = bits of ah
    mov     eax, 0
    lahf
    movzx   eax, ah
    ret

# int cmpxchg16b_demo(unsigned __int128 *p, unsigned __int128 expected, unsigned __int128 desired)
# 128-bit compare-and-swap: if [p] == rdx:rax then [p] = rcx:rbx; ZF = success
# p must be 16-byte aligned.
cmpxchg16b_demo:
    push    rbx
    mov     rax, rsi                # expected low
    mov     r10, rdx                # expected high (rdx is needed below)
    mov     rbx, rcx                # desired low
    mov     rcx, r8                 # desired high
    mov     rdx, r10
    lock cmpxchg16b xmmword ptr [rdi]
    sete    al
    movzx   eax, al
    pop     rbx
    ret

    .section .rodata
hexdigits: .ascii "0123456789abcdef"
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```c
// file: oddities.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
char xlat_hex(unsigned);
uint64_t xchg_eax_eax(uint64_t), nop_is_xchg(uint64_t);
unsigned sahf_roundtrip(unsigned);
int cmpxchg16b_demo(unsigned __int128 *, unsigned __int128, unsigned __int128);
int main(void)
{
    printf("xlat: %c%c%c\n", xlat_hex(0xc), xlat_hex(0xa), xlat_hex(0xf));
    printf("xchg eax, eax on 0x1122334455667788 -> 0x%016" PRIx64 "\n", xchg_eax_eax(0x1122334455667788));
    printf("nop (0x90)    on 0x1122334455667788 -> 0x%016" PRIx64 "\n", nop_is_xchg(0x1122334455667788));
    printf("sahf/lahf 0xff -> 0x%02x (only SF ZF AF PF CF and bit 1 exist)\n", sahf_roundtrip(0xff));
    _Alignas(16) unsigned __int128 v = 5;
    int ok1 = cmpxchg16b_demo(&v, 5, (unsigned __int128)1 << 100);
    int ok2 = cmpxchg16b_demo(&v, 5, 7);
    printf("cmpxchg16b: first %d, second %d, v = 2^%d\n", ok1, ok2, 127 - __builtin_clzll((uint64_t)(v >> 64)));
    return 0;
}
```

```console
$ gcc -O1 oddities.c oddities.S -o oddities && ./oddities
xlat: caf
xchg eax, eax on 0x1122334455667788 -> 0x0000000055667788
nop (0x90)    on 0x1122334455667788 -> 0x1122334455667788
sahf/lahf 0xff -> 0xd7 (only SF ZF AF PF CF and bit 1 exist)
cmpxchg16b: first 1, second 0, v = 2^100
$ gcc -c oddities.S && objdump -d -M intel oddities.o | grep -E 'xchg|nop|xlat|cmpxchg'
0000000000000000 <xlat_hex>:
   1:	48 8d 1d 00 00 00 00 	lea    rbx,[rip+0x0]        # 8 <xlat_hex+0x8>
   d:	d7                   	xlat   BYTE PTR [rbx]
0000000000000010 <xchg_eax_eax>:
  13:	87 c0                	xchg   eax,eax
0000000000000016 <nop_is_xchg>:
  19:	90                   	nop
000000000000002b <cmpxchg16b_demo>:
  3b:	f0 48 0f c7 0f       	lock cmpxchg16b OWORD PTR [rdi]
```

- `xlatb` is a one-byte table lookup (`al = [rbx + al]`), a relic of the 8086, still valid and still correct, but slower than `movzx eax, byte ptr [rbx + rax]`.
- In 32-bit mode, `xchg eax, eax` and `nop` are the same thing, opcode `90`. In 64-bit mode, writing `eax` must clear bits 63..32, so `90` was redefined as a true `nop` and the assembler encodes `xchg eax, eax` as `87 c0`, which really does zero the upper half. (`xchg rax, rax` would be a harmless 2-byte `48 90`.)
- `sahf` writes only five flags; the 0xff in `ah` comes back as `0xd7` (bits 3 and 5 are reserved as 0, bit 1 as 1).
- `cmpxchg16b` (and `cmpxchg8b`) are the double-width compare-and-swap instructions; atomics are in [guide 05](05-advanced-topics.md). `cmpxchg16b` requires a 16-byte aligned operand, uses the fixed registers `rdx:rax` and `rcx:rbx` (so it clobbers the callee-saved `rbx`), and is part of the x86-64-v2 baseline.
- `xchg` with a memory operand is **always atomic**, with an implicit `lock`, which makes it slow (about 20 cycles). Do not use `xchg reg, [mem]` just to swap values.

---

## 19. `nop`, `pause`, `ud2`, `int3` and `hlt`

### 19.1 Multi-byte `nop`s and alignment padding

Assemblers pad code for alignment (`.p2align 4` before a loop or function) with **long nops** rather than many single-byte `90`s, because each instruction costs decode bandwidth. The recommended forms are `0f 1f /0` with a memory operand of increasing size, plus `66` (operand-size) prefixes:

```asm
// file: nops.S
    .intel_syntax noprefix
    .text
    .global padded
padded:
    ret
    .p2align 4                      # pad to the next 16-byte boundary
second:
    ret
    .p2align 5                      # pad to the next 32-byte boundary
third:
    nop                             # 1 byte
    nop     eax                     # 3 bytes: 0f 1f c0
    nop     dword ptr [rax]         # 3 bytes
    nop     word ptr [rax + rax*1 + 0]   # 5 bytes: the zero displacement is dropped
    pause
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -c nops.S && objdump -d -M intel nops.o | tail -n +7
0000000000000000 <padded>:
   0:	c3                   	ret
   1:	0f 1f 40 00          	nop    DWORD PTR [rax+0x0]
   5:	66 66 2e 0f 1f 84 00 	data16 cs nop WORD PTR [rax+rax*1+0x0]
   c:	00 00 00 00

0000000000000010 <second>:
  10:	c3                   	ret
  11:	0f 1f 40 00          	nop    DWORD PTR [rax+0x0]
  15:	66 66 2e 0f 1f 84 00 	data16 cs nop WORD PTR [rax+rax*1+0x0]
  1c:	00 00 00 00

0000000000000020 <third>:
  20:	90                   	nop
  21:	0f 1f c0             	nop    eax
  24:	0f 1f 00             	nop    DWORD PTR [rax]
  27:	66 0f 1f 04 00       	nop    WORD PTR [rax+rax*1]
  2c:	f3 90                	pause
  2e:	c3                   	ret
```

The 15 bytes of padding after the first `ret` are just two instructions: a 4-byte `nop dword ptr [rax + 0]` and an 11-byte `nop` (`66 66 2e 0f 1f 84 00 00 00 00 00`: two `66` prefixes, a `cs` segment prefix, and an 8-byte `nop` with a SIB byte and a 32-bit displacement; objdump shows the prefixes as `data16 cs`). Each decodes as one instruction.

`pause` (`f3 90`, "rep nop") is a hint for **spin-wait loops**: it slows the loop down, saves power, lets the other hyper-thread run, and avoids a costly pipeline flush when the awaited value finally changes. On Skylake and later Intel cores (this Coffee Lake included), `pause` takes about 140 cycles instead of about 10 on older ones; on old CPUs it simply runs as `nop`. Spin locks are in [guide 05](05-advanced-topics.md).

### 19.2 `ud2`, `int3` and `hlt` from user space

| Instruction | Bytes | Exception | Linux signal | Typical use |
|---|---|---|---|---|
| `ud2` | `0f 0b` | `#UD` invalid opcode | `SIGILL` (4), status 132 | "this cannot happen": `__builtin_trap()`, Rust `unreachable` / panics with `panic=abort`, guard after a `noreturn` call |
| `int3` | `cc` | `#BP` breakpoint (a *trap*: `rip` is already past it) | `SIGTRAP` (5), status 133 | debugger breakpoints, `__builtin_debugtrap()` |
| `int 3` | `cd 03` | same, but 2 bytes | `SIGTRAP` | rarely; debuggers need the 1-byte form to patch any instruction |
| `hlt` | `f4` | `#GP` (privileged) | `SIGSEGV` (11), status 139 | kernel idle loop ([guide 06](06-system-programming-and-bare-metal.md)) |
| `int1` / `icebp` | `f1` | `#DB` | `SIGTRAP` | hardware debugging |

```asm
// file: traps.S
// ./traps u | b | h : run ud2, int3 or hlt
    .intel_syntax noprefix
    .global _start
    .text
_start:
    mov     rax, [rsp + 16]         # argv[1] (argc at [rsp], argv[0] at [rsp + 8])
    test    rax, rax
    jz      .Lexit
    movzx   eax, byte ptr [rax]
    cmp     al, 'u'
    je      .Lud2
    cmp     al, 'b'
    je      .Lint3
    cmp     al, 'h'
    je      .Lhlt
.Lexit:
    mov     eax, 60
    xor     edi, edi
    syscall
.Lud2:  ud2
.Lint3: int3
        jmp     .Lexit
.Lhlt:  hlt
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -nostdlib -static traps.S -o traps
$ ulimit -c 0; ./traps u; echo "exit status $?"
bash: line 1: <any> Illegal instruction<any>
exit status 132
$ ulimit -c 0; ./traps b; echo "exit status $?"
bash: line 1: <any> Trace/breakpoint trap<any>
exit status 133
$ ulimit -c 0; ./traps h; echo "exit status $?"
bash: line 1: <any> Segmentation fault<any>
exit status 139
```

The difference between a *fault* and a *trap* shows up when you handle the signal. After `ud2` (a fault), the saved `rip` points **at** the `ud2`, so returning from the handler would run it again. After `int3` (a trap), `rip` points **after** it, so a handler can simply return and execution continues. Debuggers use exactly this: they replace the first byte of an instruction with `cc`, and when the trap arrives they restore the byte and back `rip` up by one.


```c
// file: brk.c
#define _GNU_SOURCE
#include <signal.h>
#include <stdio.h>
#include <stdint.h>
#include <ucontext.h>
int with_breakpoints(void);
extern char ud2_here[];
static volatile int traps;
static void on_trap(int sig, siginfo_t *si, void *ctx)
{
    ucontext_t *uc = ctx;
    traps++;
    (void)sig; (void)si; (void)uc;          // rip is already after the int3: just return
}
static void on_ill(int sig, siginfo_t *si, void *ctx)
{
    ucontext_t *uc = ctx;
    uint8_t *rip = (uint8_t *)uc->uc_mcontext.gregs[REG_RIP];
    printf("SIGILL at ud2_here%+td, bytes %02x %02x; skipping it\n",
           (char *)rip - ud2_here, rip[0], rip[1]);
    uc->uc_mcontext.gregs[REG_RIP] += 2;    // step over the 2-byte ud2
    (void)sig; (void)si;
}
int main(void)
{
    struct sigaction sa = { .sa_sigaction = on_trap, .sa_flags = SA_SIGINFO };
    sigaction(SIGTRAP, &sa, NULL);
    sa.sa_sigaction = on_ill;
    sigaction(SIGILL, &sa, NULL);
    int r = with_breakpoints();
    printf("with_breakpoints() = %d after %d traps\n", r, traps);
    ((void (*)(void))ud2_here)();           // the handler skips the ud2, then ud2_here returns
    return 0;
}
```

```asm
// file: brk.S
    .intel_syntax noprefix
    .text
    .global with_breakpoints, ud2_here
# int with_breakpoints(void): hits two int3 and returns 42
with_breakpoints:
    mov     eax, 40
    int3
    inc     eax
    int3
    inc     eax
    ret
# void ud2_here(void): ud2, then return (the SIGILL handler skips the ud2)
ud2_here:
    ud2
    ret
    .section .note.GNU-stack, "", @progbits   # no executable stack
```

```console
$ gcc -O1 brk.c brk.S -o brk && ./brk && echo "survived"
with_breakpoints() = 42 after 2 traps
SIGILL at ud2_here+0, bytes 0f 0b; skipping it
survived
```

Moving `rip` in a signal handler like this is how JIT compilers and some runtimes (the JVM's implicit null checks, for example) turn faults into normal control flow. Signals and `ucontext_t` are covered in [guide 03](03-functions-abi-and-os.md).

---
## 20. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `mul`/`div` silently use `rdx` | a pointer or value kept in `rdx` is destroyed | move it elsewhere first; remember `mul` writes `rdx` even if you want only the low half |
| forgetting to set `rdx` before `div` | wrong quotient, or `SIGFPE` because `rdx:rax` is huge | `xor edx, edx` before `div`, `cqo` (or `cdq`) before `idiv` |
| `xor edx, edx` before `idiv` | negative dividends give garbage | `idiv` needs the sign extension: `cqo` |
| `INT64_MIN / -1`, division by zero | process killed by `SIGFPE` (status 136) | check both cases before dividing |
| testing ZF/SF after `imul` | random results | only CF/OF are defined after `mul`/`imul` |
| `cmp` operand order in AT&T | inverted conditions | AT&T `cmp %rbx, %rax` compares `rax` with `rbx`; `jl` means rax < rbx |
| signed vs unsigned conditions | negative numbers sort after positive ones (or the reverse) | `b`/`a` (below/above) are unsigned, `l`/`g` (less/greater) are signed |
| `xor eax, eax` placed between `cmp` and `setcc` | `setcc` always sees ZF = 1 | clear the register **before** `cmp`, or use `movzx` after `setcc` |
| `setcc al` without clearing `rax` | the upper bits of `rax` hold old garbage | `xor eax, eax` first, or `movzx eax, al` |
| `cmov` from memory used as a null-pointer guard | `SIGSEGV` although the condition is false | `cmov` always performs the load; use a branch |
| 32-bit `cmov` with false condition | upper half of the 64-bit register is cleared anyway | use the 64-bit form if the upper half matters |
| shift count ≥ width | `shl rax, 64` does nothing; `shl eax, 32` does nothing | the count is masked (`& 63` or `& 31`); handle large counts explicitly |
| shift by a register other than `cl` | assembler error "operand type mismatch" | move the count into `ecx`, or use BMI2 `shlx`/`shrx`/`sarx` |
| `sar` used for signed division | `-7 / 2` gives -4 instead of -3 | `sar` rounds toward −∞; add `divisor − 1` to negative values first |
| `inc`/`dec` expected to set CF | carry chains or unsigned overflow checks break | `inc`/`dec` never touch CF; use `add`/`sub` with 1 |
| `add` or `cmp` inside an `adc` loop | the carry is lost between limbs | update counters with `lea`, `inc`, `dec`, which keep CF |
| `bsf`/`bsr` on zero | destination keeps its old value; `__builtin_ctz(0)` is undefined | test for zero first, or use `tzcnt`/`lzcnt` (return 64) |
| `lzcnt` on a CPU without LZCNT | no crash, but results equal `bsr` (63 − expected) | check `cpuid` 0x80000001 ECX bit 5 before using `lzcnt` |
| `pdep`/`pext` on AMD Zen 1/Zen 2 | code is 10–100× slower than on Intel | detect the vendor/family, or use a portable fallback |
| `and rax, 0xffffffff` | assembler error (imm32 is sign-extended) | `mov eax, eax` zero-extends the low half |
| `push 0x80000000` | GAS: operand type mismatch; NASM: warning and a pushed `0xffffffff80000000` | push imm32 is sign-extended; use a register for other values |
| `cpuid` in a function without saving `rbx` | the caller's `rbx` is corrupted; crashes far away | `push rbx` / `pop rbx` around `cpuid` |
| `std` without `cld` | later `memcpy`/`rep movsb` in libc copies backward, corrupting memory | always `cld` before returning or calling other code |
| `rep movsb` for overlapping buffers with `dst > src` | source bytes overwritten before they are read | copy backward with `std`, or call `memmove` |
| `loop` in hot code | loop runs several times slower on Intel | `dec rcx` / `jnz` |
| `rdtsc` used as a cycle counter | timings off by the ratio of core clock to TSC frequency | treat TSC ticks as time; use `perf` for cycles |
| `rdrand`/`rdseed` without checking CF | occasional zero "random" values | loop on `jnc` with a retry limit |
| missing `.note.GNU-stack` in `.S` files | linker warning, executable stack | end each file with `.section .note.GNU-stack,"",@progbits` |
| `xchg reg, [mem]` used as a plain swap | slow (implicit `lock`) | use two `mov`s and a temporary register |

---

## 21. Cheat sheet

```text
ARITHMETIC                               flags: CF OF SF ZF AF PF (inc/dec: not CF)
  add  d, s      adc d, s   (+CF)        sub d, s      sbb d, s  (-CF)
  inc  d         dec d                   neg d         cmp a, b  (a-b, discard)
  lea  d, [b + i*s + disp]               no flags; 3-operand add, *3 *5 *9
MULTIPLY / DIVIDE
  mul  s         rdx:rax = rax*s (unsigned)     imul s   (signed, same regs)
  imul d, s      imul d, s, imm      low 64 bits; CF=OF=overflow
  mulx hi, lo, s hi:lo = rdx*s, no flags (BMI2)
  xor edx,edx ; div s     rax = q, rdx = r  (unsigned)
  cqo         ; idiv s    rax = q, rdx = r  (signed, truncates toward 0)
  cbw cwde cdqe (widen inside rax)   cwd cdq cqo (sign into rdx)
  #DE -> SIGFPE: divisor 0, quotient overflow (INT64_MIN/-1, rdx >= divisor)
LOGIC                                    CF=OF=0, SF ZF PF set; not: no flags
  and or xor not test        xor eax,eax = zero     test r,r = zero/sign test
SHIFTS / ROTATES   count: imm8 or cl, masked & 63 (64-bit) / & 31 (others)
  shl/sal shr sar   rol ror   rcl rcr (through CF)   shld d,s,n   shrd d,s,n
  shlx shrx sarx d,s,c (any reg, no flags)   rorx d,s,imm  (BMI2)
BITS
  bt bts btr btc  b, off       CF = bit (memory+reg offset = bit string)
  bsf bsr         index; src=0 -> dst unchanged, ZF=1
  tzcnt lzcnt     count; src=0 -> 64, CF=1         popcnt
  BMI1: andn blsi blsr blsmsk bextr     BMI2: bzhi pdep pext
  ADX : adcx (CF only)  adox (OF only)
CONDITIONS (after cmp a, b)
  unsigned: b/c/nae  ae/nb/nc  be/na  a/nbe      signed: l/nge ge/nl le/ng g/nle
  e/z ne/nz  s ns  o no  p/pe np/po
  jcc label   setcc r/m8   cmovcc r, r/m (16/32/64 only, no imm, always loads)
  jrcxz/jecxz label   loop/loope/loopne label (slow on Intel: use dec/jnz)
BRANCH-FREE
  min/max: cmp + cmovl/cmovg (signed), cmovb/cmova (unsigned)
  abs: mov r,x; neg r; cmovs r,x        mask: cmp a,b; sbb r,r  (-1 if a<b unsigned)
  count: xor c,c; cmp; setl cl; add n, rcx
STRINGS   rsi = src, rdi = dst, rcx = count, DF=0 -> up
  rep movsb/q   rep stosb/q   repne scasb (find)   repe cmpsb (compare)
  lodsb   std ... cld (always restore DF=0)        ERMSB fast, FSRM: short ones too
STACK
  push r/m64/imm32(sign-ext)   pop   pushfq popfq   call ret   ret imm16
  enter n,0 (slow) = push rbp; mov rbp,rsp; sub rsp,n     leave = mov rsp,rbp; pop rbp
CPU INFO / TIME / RANDOM
  cpuid: eax=leaf, ecx=subleaf -> eax ebx ecx edx (clobbers rbx!)
    0: vendor (ebx,edx,ecx)  1: family/model, SSE..AVX, FMA, RDRAND
    7/0: BMI1 AVX2 BMI2 ERMS AVX512 RDSEED ADX SHA FSRM   0x80000001: LZCNT
    0x80000002..4: brand string            xgetbv (ecx=0): XCR0, OS state
  lfence; rdtsc -> edx:eax       rdtscp -> edx:eax, ecx = TSC_AUX (cpu number)
  rdrand r / rdseed r : CF=1 valid, retry on CF=0
MISC
  nop (90), long nops 0f 1f /0, pause (f3 90), ud2 (SIGILL), int3 (SIGTRAP, trap)
  hlt in user mode -> SIGSEGV; xchg r,[m] is atomic (implicit lock)
  removed in 64-bit: aaa daa das aas aam aad pusha popa into bound lds les push ds
```

---

## 22. Official references

- Intel® 64 and IA-32 Architectures Software Developer's Manual, Volume 2 (instruction set reference, A–Z) and Volume 1 (basic architecture, flags, string instructions): https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
- AMD64 Architecture Programmer's Manual, Volume 3 (general-purpose and system instructions): https://docs.amd.com/v/u/en-US/24594_3.37 (index of all volumes: https://www.amd.com/en/search/documentation/hub.html)
- Intel Architecture Instruction Set Extensions Programming Reference (new instructions before they enter the SDM), linked from the same Intel page as the SDM
- GNU assembler manual, x86 dependent features (Intel syntax, mnemonics, AT&T differences): https://sourceware.org/binutils/docs/as/i386_002dDependent.html
- NASM manual: https://www.nasm.us/doc/
- System V AMD64 ABI (register usage, DF requirement): https://gitlab.com/x86-psABIs/x86-64-ABI
- Agner Fog, instruction tables (latencies and throughputs per microarchitecture) and optimization manuals: https://www.agner.org/optimize/
- uops.info (measured latency, throughput and ports for every instruction): https://uops.info/
- Felix Cloutier's HTML version of the Intel instruction reference: https://www.felixcloutier.com/x86/
- GCC x86 built-in functions and `__builtin_cpu_supports`: https://gcc.gnu.org/onlinedocs/gcc/x86-Built-in-Functions.html
- Linux `getrandom(2)`: https://man7.org/linux/man-pages/man2/getrandom.2.html
- The ARM64 companion guide, for side-by-side comparison: [../arm64-assembly-guide.md](../arm64-assembly-guide.md)
