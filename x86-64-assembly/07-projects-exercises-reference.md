# x86-64 Assembly: Projects, Exercises and Reference

This guide is where the series turns into practice. It contains nine complete programs that combine the material of the other guides, fourteen exercises with tested solutions, and a large quick reference: registers, calling conventions, instructions by category, condition codes, addressing modes, Linux system calls, GAS and NASM directives side by side, an AT&T ↔ Intel cheat sheet, build commands and GDB commands.

Several projects deliberately solve the same problems as Part VI of the [ARM64 assembly guide](../arm64-assembly-guide.md) (FizzBuzz, `wc`, quicksort, 100!, a 4×4 matrix multiply, and most of the exercises), so you can put the two architectures side by side. The theory behind the code is in the other guides of the series: [foundations and toolchain](01-foundations-and-toolchain.md), [the instruction set](02-instruction-set.md), [functions, the ABI and the OS](03-functions-abi-and-os.md), [floating point and SIMD](04-floating-point-and-simd.md), [advanced topics](05-advanced-topics.md) and [system programming and bare metal](06-system-programming-and-bare-metal.md).

> **Every example was run.** Each source file starts with a `// file:` comment (GAS `.S` and C files) or a `; file:` comment (NASM). The `console` blocks show the real commands and their real output, produced on Linux 7.3 (openSUSE Tumbleweed) on an Intel Core i7-9750HF (Coffee Lake: SSE4.2, AVX2, FMA, BMI1/BMI2, ADX; no AVX-512) with GCC 16.2.1, Clang 23.1.7, GNU binutils 2.47 (`as`, `ld`, `objdump`), NASM 3.02, GDB 17.2, QEMU 11.1.3 and glibc 2.44. In outputs, `<any>` marks text that changes from run to run (addresses, process IDs, timings), and a line `...` stands for lines left out.

## Table of Contents

1. [How to use this guide](#1-how-to-use-this-guide)
2. [Project: FizzBuzz without libc, with buffered output](#2-project-fizzbuzz-without-libc-with-buffered-output)
3. [Project: `wc`, counting lines, words and bytes](#3-project-wc-counting-lines-words-and-bytes)
4. [Project: quicksort and binary search, checked against `qsort`](#4-project-quicksort-and-binary-search-checked-against-qsort)
5. [Project: big numbers, computing 100! exactly](#5-project-big-numbers-computing-100-exactly)
6. [Project: a `hexdump -C` clone](#6-project-a-hexdump--c-clone)
7. [Project: a NASM-only program, the sieve of Eratosthenes](#7-project-a-nasm-only-program-the-sieve-of-eratosthenes)
8. [Project: AVX2 and FMA, matrix multiply and fast byte counting](#8-project-avx2-and-fma-matrix-multiply-and-fast-byte-counting)
9. [Project: a base64 encoder with BMI2 `pdep`](#9-project-a-base64-encoder-with-bmi2-pdep)
10. [Project: CRC32C in software and with the SSE4.2 `crc32` instruction](#10-project-crc32c-in-software-and-with-the-sse42-crc32-instruction)
11. [Exercises](#11-exercises)
12. [Solutions](#12-solutions)
13. [Quick reference](#13-quick-reference)
14. [Common pitfalls](#14-common-pitfalls)
15. [Cheat sheet](#15-cheat-sheet)
16. [Official references](#16-official-references)

---

## 1. How to use this guide

**Conventions.** The main syntax is GAS with Intel syntax (`.intel_syntax noprefix`) in `.S` files, built with `gcc` (or `clang`). Comments inside code use `#`. Section 7 is written entirely in NASM, and [section 13.9](#139-att--intel-cheat-sheet) shows the same code in AT&T syntax. All functions follow the System V AMD64 ABI, so they can be called from C.

**Two kinds of program.** Projects without the C library start at `_start`, use `syscall` directly, and are built with:

```console
$ # skip-test
$ gcc -nostdlib -static prog.S -o prog
```

Projects with a C driver (`main` in C, functions in assembly) are built with `gcc -O2 main.c func.S -o prog`. The C driver usually compares the assembly function with a reference implementation (`qsort`, a scalar loop, Python's big integers). That comparison is the most valuable habit this guide can teach: **in assembly, every function needs a reference test.** Several bugs mentioned below were found exactly that way.

**PIE or not.** Most Linux distributions configure GCC to build position-independent executables (PIE) by default; the GCC 16 package used here does not, while Clang does. All code in this guide uses RIP-relative addressing (`[rip + label]`) and therefore works both ways; several projects are built with both compilers to prove it. [Guide 01](01-foundations-and-toolchain.md) explains PIE and absolute addressing.

**The `.note.GNU-stack` line.** Every GAS file ends with `.section .note.GNU-stack,"",@progbits` (NASM: `section .note.GNU-stack noalloc noexec nowrite progbits`). It marks the object as not needing an executable stack; without it, `ld` 2.47 warns when it links the object with C code.

**A Makefile for experiments.** Put it next to your sources; `make prog` builds `prog.S`, `prog.asm` or `prog.c`:

```make
# file: Makefile
CC      ?= gcc
CFLAGS  ?= -O2 -g -Wall
ASFLAGS ?= -g

%: %.S
	$(CC) $(ASFLAGS) -nostdlib -static $< -o $@

%.o: %.asm
	nasm -f elf64 -g -F dwarf $< -o $@

%: %.o
	ld $< -o $@

clean:
	rm -f *.o
```

```asm
// file: tiny.S
    .intel_syntax noprefix
    .global _start
    .text
_start:
    mov     edi, 42                     # exit status
    mov     eax, 60                     # exit
    syscall
    .section .note.GNU-stack, "", @progbits
```

```console
$ make -s tiny && ./tiny; echo "exit status: $?"
exit status: 42
```

---

## 2. Project: FizzBuzz without libc, with buffered output

The ARM64 guide solves the same problem in its section 31.1 ([ARM64 guide](../arm64-assembly-guide.md)); compare the two side by side.

The program prints the FizzBuzz sequence from 1 to N (default 30). It uses no C library, so it starts at `_start` and talks to the kernel with `syscall`. Three ideas make it more than a toy:

- **Buffered output.** One `write` per line would cost one system call per line. Instead the program fills a 4 KiB buffer and calls `write` only when the buffer is nearly full, and once at the end.
- **No division for `i % 3` and `i % 5`.** `div` is one of the slowest integer instructions (tens of cycles). Two counters that wrap at 3 and 5 do the same job with an increment and a compare.
- **Division by 10 without `div`.** Converting a number to decimal needs `n / 10`. The function `put_u64` multiplies by the "magic" constant `0xCCCCCCCCCCCCCCCD` (= ⌈2⁶⁷ / 10⌉) and keeps the high half of the 128-bit product, shifted right by 3. That is exactly what compilers emit for `n / 10`.

```asm
// file: fizzbuzz.S
# fizzbuzz [N] : print FizzBuzz from 1 to N (default 30), no libc, one write per 4 KiB
    .intel_syntax noprefix

    .equ    SYS_write, 1
    .equ    SYS_exit_group, 231
    .equ    OUTBUF_SIZE, 4096

    .bss
    .balign 64
outbuf: .skip   OUTBUF_SIZE

    .text
    .global _start
# Register plan. They are callee-saved in the System V ABI, so our own
# functions leave them alone and they work like global variables:
#   rbx = i         r12 = N
#   r13 = next free byte in outbuf
#   r14 = counter that reaches 3 on multiples of 3
#   r15 = counter that reaches 5 on multiples of 5
_start:
    mov     r12d, 30                    # default N (writing r12d zeroes the upper half)
    cmp     qword ptr [rsp], 2          # [rsp] = argc
    jb      1f
    mov     rdi, [rsp + 16]             # [rsp+8] = argv[0], [rsp+16] = argv[1]
    call    parse_u64
    mov     r12, rax
1:  lea     r13, [rip + outbuf]
    mov     ebx, 1
    mov     r14d, 1
    mov     r15d, 1

.Lloop:
    cmp     rbx, r12
    ja      .Ldone                      # unsigned: i > N
    lea     rax, [rip + outbuf + OUTBUF_SIZE - 32]
    cmp     r13, rax                    # room for one more line (at most 21 bytes)?
    jb      2f
    call    flush
2:  xor     ecx, ecx                    # ecx = 1 once we printed a word
    cmp     r14d, 3
    jne     3f
    mov     dword ptr [r13], 0x7a7a6946 # "Fizz": 'F'=46 'i'=69 'z'=7a 'z'=7a, little-endian
    add     r13, 4
    xor     r14d, r14d
    mov     ecx, 1
3:  cmp     r15d, 5
    jne     4f
    mov     dword ptr [r13], 0x7a7a7542 # "Buzz"
    add     r13, 4
    xor     r15d, r15d
    mov     ecx, 1
4:  test    ecx, ecx
    jnz     5f
    mov     rdi, rbx                    # neither: print the number
    call    put_u64
5:  mov     byte ptr [r13], 10          # '\n'
    inc     r13
    inc     rbx
    inc     r14d
    inc     r15d
    jmp     .Lloop

.Ldone:
    call    flush
    xor     edi, edi                    # status 0
    mov     eax, SYS_exit_group
    syscall

# flush: write(1, outbuf, r13 - outbuf), then reset r13.
# syscall clobbers rcx and r11 (and returns in rax); nothing else changes.
flush:
    lea     rsi, [rip + outbuf]
    mov     rdx, r13
    sub     rdx, rsi                    # number of bytes; ZF=1 if empty
    jz      1f
    mov     edi, 1
    mov     eax, SYS_write
    syscall
    lea     r13, [rip + outbuf]
1:  ret

# put_u64(rdi): append the decimal digits of rdi at r13.
# A leaf function may use the 128-byte red zone below rsp without moving rsp.
put_u64:
    lea     rsi, [rsp - 1]              # digits are produced backwards, ending at rsp-1
    mov     rcx, 0xCCCCCCCCCCCCCCCD     # ceil(2^67 / 10): a 10-byte movabs
.Ldigit:
    mov     rax, rdi
    mul     rcx                         # rdx:rax = rdi * magic
    shr     rdx, 3                      # rdx = rdi / 10
    lea     rax, [rdx + rdx*4]
    add     rax, rax                    # rax = (rdi / 10) * 10
    mov     r8, rdi
    sub     r8, rax                     # r8 = rdi % 10
    add     r8d, '0'
    mov     [rsi], r8b
    dec     rsi
    mov     rdi, rdx
    test    rdi, rdi
    jnz     .Ldigit
    lea     rcx, [rsp - 1]              # last digit position
.Lcopy:
    inc     rsi
    mov     al, [rsi]
    mov     [r13], al
    inc     r13
    cmp     rsi, rcx
    jb      .Lcopy
    ret

# parse_u64(rdi = string) -> rax. Stops at the first non-digit.
parse_u64:
    xor     eax, eax
1:  movzx   ecx, byte ptr [rdi]
    sub     ecx, '0'
    cmp     ecx, 9
    ja      2f                          # unsigned trick: also catches chars below '0'
    imul    rax, rax, 10
    add     rax, rcx
    inc     rdi
    jmp     1b
2:  ret
    .section .note.GNU-stack, "", @progbits
```

```console
$ gcc -nostdlib -static fizzbuzz.S -o fizzbuzz
$ ./fizzbuzz 15 | paste -sd' '
1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz 11 Fizz 13 14 FizzBuzz
$ ./fizzbuzz 100000 | tail -3
99998
Fizz
Buzz
$ ./fizzbuzz 100000 | wc -l
100000
$ ./fizzbuzz 100000 | md5sum
<any>
$ python3 -c 'print("\n".join("FizzBuzz" if i%15==0 else "Fizz" if i%3==0 else "Buzz" if i%5==0 else str(i) for i in range(1,100001)))' | cmp - <(./fizzbuzz 100000) && echo identical
identical
```

How many system calls did buffering save? `strace` lists them. The output for N = 100000 is 574,073 bytes. The buffer is flushed when fewer than 32 bytes are free, so each write carries about 4,064 bytes: 142 writes instead of 100,000:

```console
$ strace -e trace=write -o fizz.trace ./fizzbuzz 100000 > /dev/null
$ ./fizzbuzz 100000 | wc -c
574073
$ grep -c '^write' fizz.trace
142
$ strace -e trace=write ./fizzbuzz 15 > /dev/null
write(1, "1\n2\nFizz\n4\nBuzz\nFizz\n7\n8\nFizz\nBu"..., 58) = 58
+++ exited with 0 +++
```

Things to notice, and how they differ from the ARM64 version:

- **Storing a string as an immediate.** `mov dword ptr [r13], 0x7a7a6946` writes the four bytes `46 69 7a 7a`, that is `"Fizz"`, because x86-64 is little-endian: the lowest byte of the immediate goes to the lowest address. ARM64 has no store-immediate instruction, so the ARM version copies the word byte by byte.
- **`cmp qword ptr [rsp], 2`** compares memory with an immediate directly. x86 instructions can take one memory operand; ARM64 must load first.
- **The red zone.** `put_u64` writes digits *below* `rsp` without adjusting it. The System V ABI promises that the 128 bytes below `rsp` are not touched by signal handlers, so a leaf function may use them. ARM64 has no red zone, so the ARM version does `sub sp, sp, #32`. Details: [guide 03](03-functions-abi-and-os.md).
- **The magic number.** `mov rcx, 0xCCCCCCCCCCCCCCCD` needs the 10-byte `movabs` encoding, because ordinary immediates are at most 32 bits. Look at the disassembly:

```console
$ objdump -d -M intel --no-show-raw-insn fizzbuzz | grep -E 'movabs|mul '
<any>movabs rcx,0xcccccccccccccccd
<any>mul    rcx
<any>imul   rax,rax,0xa
```

The one-operand `mul rcx` produces the full 128-bit product in `rdx:rax`; the three-operand `imul rax, rax, 10` in `parse_u64` keeps only the low 64 bits, which is all a multiply-accumulate needs. (Signed and unsigned multiplication give the same low half, so `imul` is used for both.)

- **`exit_group` (231) instead of `exit` (60).** `exit` ends only the calling thread; `exit_group` ends the process. For a single-threaded program both work. The C library's `_exit()` uses `exit_group`.

---

## 3. Project: `wc`, counting lines, words and bytes

This mirrors section 31.2 of the [ARM64 guide](../arm64-assembly-guide.md). The program reads standard input in 64 KiB blocks and counts lines, words and bytes, like `wc` with no options.

A *word* is a maximal run of non-whitespace characters. Whitespace (for `wc` in the C locale) is the space (32) and the characters 9 to 13 (`\t \n \v \f \r`). A word starts where a non-whitespace character follows a whitespace character (or the start of input). The inner loop is branch-free:

- `sete`/`setb` turn comparisons into 0/1 values;
- the range test `9 <= c <= 13` becomes one unsigned comparison: `(c - 9) < 5` (characters below 9 wrap around to huge unsigned values);
- `andn` from BMI1 computes `~prev & cur`, "word char now, but not before". On a CPU without BMI1 use `not` + `and`. The ARM64 version uses `bic`, which is the same operation.

The number printer uses the real `div` instruction this time. `div r64` divides the 128-bit value `rdx:rax` by the operand: the quotient goes to `rax` and the remainder to `rdx`. Clear `rdx` first, or the result is wrong (or the CPU raises a divide error if the quotient does not fit).

```asm
// file: mywc.S
# mywc: count lines, words and bytes on stdin (no libc)
    .intel_syntax noprefix
    .equ    SYS_read, 0
    .equ    SYS_write, 1
    .equ    SYS_exit_group, 231
    .equ    BUFSZ, 65536

    .bss
    .balign 64
buf:    .skip   BUFSZ

    .text
    .global _start
# rbx = lines, r12 = words, r13 = bytes, r14d = 1 if the previous char was a word char
_start:
    xor     ebx, ebx
    xor     r12d, r12d
    xor     r13d, r13d
    xor     r14d, r14d
.Lread:
    xor     edi, edi                    # read(0, buf, BUFSZ)
    lea     rsi, [rip + buf]
    mov     edx, BUFSZ
    mov     eax, SYS_read
    syscall
    test    rax, rax
    jle     .Lreport                    # 0 = end of file, negative = -errno
    add     r13, rax
    lea     rsi, [rip + buf]
    lea     rdi, [rsi + rax]            # end pointer
.Lchar:
    movzx   eax, byte ptr [rsi]
    inc     rsi
    xor     ecx, ecx
    cmp     eax, 10
    sete    cl
    add     rbx, rcx                    # lines += (c == '\n')
    lea     edx, [rax - 9]
    cmp     edx, 5
    setb    dl                          # dl = (c - 9) < 5 unsigned: c in 9..13
    cmp     eax, ' '
    sete    cl
    or      dl, cl                      # dl = 1 if whitespace
    xor     dl, 1                       # dl = 1 if word character
    movzx   edx, dl
    andn    ecx, r14d, edx              # ecx = ~prev & cur: a word starts here
    add     r12, rcx
    mov     r14d, edx
    cmp     rsi, rdi
    jb      .Lchar
    jmp     .Lread

.Lreport:
    mov     rdi, rbx
    mov     esi, ' '
    call    print_num
    mov     rdi, r12
    mov     esi, ' '
    call    print_num
    mov     rdi, r13
    mov     esi, 10
    call    print_num
    xor     edi, edi
    mov     eax, SYS_exit_group
    syscall

# print_num(rdi = value, sil = separator): print right-aligned in 7 columns
print_num:
    sub     rsp, 40                     # a 32-byte buffer at [rsp, rsp+32)
    mov     [rsp + 24], sil             # separator after the digits
    lea     rcx, [rsp + 24]             # digits go backwards from here
    mov     rax, rdi
    mov     r8d, 10
1:  xor     edx, edx                    # rdx:rax = value (high half must be 0!)
    div     r8                          # rax = quotient, rdx = remainder
    add     dl, '0'
    dec     rcx
    mov     [rcx], dl
    test    rax, rax
    jnz     1b
    lea     r9, [rsp + 17]              # pad with spaces to width 7
2:  cmp     rcx, r9
    jbe     3f
    dec     rcx
    mov     byte ptr [rcx], ' '
    jmp     2b
3:  mov     rsi, rcx                    # write(1, rcx, rsp+25 - rcx)
    lea     rdx, [rsp + 25]
    sub     rdx, rcx
    mov     edi, 1
    mov     eax, SYS_write
    syscall
    add     rsp, 40
    ret
    .section .note.GNU-stack, "", @progbits
```

```console
$ gcc -nostdlib -static mywc.S -o mywc
$ printf 'hello world\n  two\twords here \n\nlast' | ./mywc
      3       6      35
$ printf 'hello world\n  two\twords here \n\nlast' | wc
      3       6      35
$ head -c 100000 /dev/zero | tr '\0' 'a' | fold -w 10 | ./mywc
   9999   10000  109999
$ head -c 100000 /dev/zero | tr '\0' 'a' | fold -w 10 | wc
   9999   10000  109999
$ ./mywc < /dev/null
      0       0       0
$ cat fizzbuzz.S mywc.S | ./mywc; cat fizzbuzz.S mywc.S | wc
<any>
<any>
```

The last command prints two lines; let us check that they are equal instead of trusting the eye:

```console
$ cat fizzbuzz.S mywc.S | ./mywc > a.txt; cat fizzbuzz.S mywc.S | wc > b.txt; cmp a.txt b.txt && echo same
same
$ head -c 3000000 /dev/urandom > random.bin; ./mywc < random.bin > a.txt; LC_ALL=C wc < random.bin > b.txt; cmp a.txt b.txt && echo same on random bytes
a.txt b.txt differ: <any>
$ printf 'a\xa0b\n' | LC_ALL=C wc -w
2
$ printf 'a\xa0b\n' | POSIXLY_CORRECT=1 LC_ALL=C wc -w
1
$ POSIXLY_CORRECT=1 LC_ALL=C wc < random.bin > b.txt; cmp a.txt b.txt && echo same on random bytes
same on random bytes
$ rm random.bin
```

The surprise on random data is instructive. GNU `wc` 9.12 treats the *non-breaking space* (byte `0xA0` in the C locale, U+00A0 in UTF-8) as a word separator, even in the C locale. Only with `POSIXLY_CORRECT` set does it follow the strict POSIX definition (space and 9..13), which is what our version implements. In a UTF-8 locale GNU `wc` also decodes multibyte characters; our version always works on bytes.

Notes:

- `jle .Lreport` after `syscall` handles both end of file (0) and errors (a negative `-errno` in `rax`). A real tool would print a message on error. [Section 6](#6-project-a-hexdump--c-clone) shows how.
- The counters are 64-bit registers, so they cannot overflow in practice.
- `andn` is a three-operand instruction encoded with a VEX prefix: it does not destroy either source, unlike the two-operand `and`. Check `objdump`:

```console
$ objdump -d -M intel --no-show-raw-insn mywc | grep -E 'andn|div|set'
<any>sete   cl
<any>setb   dl
<any>sete   cl
<any>andn   ecx,r14d,edx
<any>div    r8
```

---
## 4. Project: quicksort and binary search, checked against `qsort`

This mirrors section 31.3 of the [ARM64 guide](../arm64-assembly-guide.md): the same algorithm (Lomuto partition with a median-of-three pivot) and the same C test driver, so you can put the two listings next to each other. The x86-64 version adds one improvement: it **recurses only into the smaller part and loops on the larger one**. That bounds the stack depth to about log₂(n) frames even in bad cases.

The functions follow the System V ABI ([guide 03](03-functions-abi-and-os.md)): arguments in `rdi`, `rsi`, `rdx`; result in `rax`; `rbx` and `r12`–`r15` must be preserved; `rsp` must be a multiple of 16 at every `call`.

```asm
// file: quicksort.S
    .intel_syntax noprefix
    .text

# void quicksort(long *a, long lo, long hi)  -- sorts a[lo..hi] inclusive
    .global quicksort
    .type   quicksort, @function
quicksort:
    push    rbx                         # at entry rsp = 16k + 8 (the return address)
    push    r12
    push    r13
    push    r14                         # 4 pushes: rsp = 16k + 8 - 32
    sub     rsp, 8                      # now rsp is 16-byte aligned for our calls
    mov     rbx, rdi                    # a
    mov     r12, rsi                    # lo
    mov     r13, rdx                    # hi
.Ltop:
    cmp     r12, r13
    jge     .Lout                       # fewer than 2 elements
    mov     r8, [rbx + r13*8]           # default pivot: a[hi]
    mov     rax, r13
    sub     rax, r12
    cmp     rax, 2                      # median-of-three needs 3 distinct slots
    jl      .Lpartition
    sar     rax, 1
    add     rax, r12                    # mid = lo + (hi - lo) / 2
    mov     rcx, [rbx + r12*8]
    mov     rdx, [rbx + rax*8]
    # sort rcx <= rdx <= r8 with conditional moves (cmov does not change flags)
    cmp     rcx, rdx
    mov     r9, rcx
    cmovg   rcx, rdx
    cmovg   rdx, r9
    cmp     rdx, r8
    mov     r9, rdx
    cmovg   rdx, r8
    cmovg   r8, r9                      # r8 = max
    cmp     rcx, rdx
    mov     r9, rcx
    cmovg   rcx, rdx
    cmovg   rdx, r9                     # rcx <= rdx <= r8
    mov     [rbx + r12*8], rcx          # a[lo]  = min
    mov     [rbx + rax*8], r8           # a[mid] = max
    mov     [rbx + r13*8], rdx          # a[hi]  = median, the pivot
    mov     r8, rdx
.Lpartition:
    mov     r14, r12                    # i = store position
    mov     rcx, r12                    # j
1:  cmp     rcx, r13
    jge     2f
    mov     rax, [rbx + rcx*8]
    cmp     rax, r8
    jge     3f
    mov     rdx, [rbx + r14*8]          # swap a[i], a[j]
    mov     [rbx + r14*8], rax
    mov     [rbx + rcx*8], rdx
    inc     r14
3:  inc     rcx
    jmp     1b
2:  mov     rax, [rbx + r14*8]          # put the pivot in its final place
    mov     [rbx + r14*8], r8
    mov     [rbx + r13*8], rax
    # left part = [lo, i-1], right part = [i+1, hi]
    mov     rax, r14
    sub     rax, r12                    # size of the left part
    mov     rdx, r13
    sub     rdx, r14                    # size of the right part
    cmp     rax, rdx
    jg      .Lright_smaller
    mov     rdi, rbx                    # recurse on the left, loop on the right
    mov     rsi, r12
    lea     rdx, [r14 - 1]
    call    quicksort
    lea     r12, [r14 + 1]
    jmp     .Ltop
.Lright_smaller:
    mov     rdi, rbx                    # recurse on the right, loop on the left
    lea     rsi, [r14 + 1]
    mov     rdx, r13
    call    quicksort
    lea     r13, [r14 - 1]
    jmp     .Ltop
.Lout:
    add     rsp, 8
    pop     r14
    pop     r13
    pop     r12
    pop     rbx
    ret
    .size   quicksort, . - quicksort

# long bsearch_long(const long *a, long n, long key): index of key, or -1
    .global bsearch_long
    .type   bsearch_long, @function
bsearch_long:
    xor     ecx, ecx                    # lo = 0
    lea     r8, [rsi - 1]               # hi = n - 1
1:  cmp     rcx, r8
    jg      3f
    lea     rax, [rcx + r8]
    sar     rax, 1                      # mid
    mov     r9, [rdi + rax*8]
    cmp     r9, rdx
    je      2f
    lea     r10, [rax + 1]              # lea does not touch the flags of the cmp
    lea     r11, [rax - 1]
    cmovl   rcx, r10                    # a[mid] < key: lo = mid + 1
    cmovg   r8, r11                     # a[mid] > key: hi = mid - 1
    jmp     1b
2:  ret                                 # rax = mid
3:  mov     rax, -1
    ret
    .size   bsearch_long, . - bsearch_long
    .section .note.GNU-stack, "", @progbits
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

    /* small and awkward inputs */
    long t0[] = {5}, t1[] = {2, 1}, t2[] = {3, 1, 2}, t3[] = {1, 1, 1, 1};
    long t4[] = {9, 8, 7, 6, 5, 4, 3, 2, 1, 0};
    quicksort(t0, 0, 0); quicksort(t1, 0, 1); quicksort(t2, 0, 2);
    quicksort(t3, 0, 3); quicksort(t4, 0, 9);
    printf("small: %ld | %ld %ld | %ld %ld %ld | %ld %ld %ld %ld | %ld..%ld\n",
           t0[0], t1[0], t1[1], t2[0], t2[1], t2[2],
           t3[0], t3[1], t3[2], t3[3], t4[0], t4[9]);

    /* already sorted input: the classic quicksort worst case */
    for (int i = 0; i < N; i++) b[i] = i;
    quicksort(b, 0, N - 1);
    printf("sorted input still sorted: %s\n", b[0] == 0 && b[N - 1] == N - 1 ? "yes" : "no");

    long idx = bsearch_long(a, N, a[777]);
    printf("bsearch finds a[777]: %s, missing key: %ld, empty array: %ld\n",
           a[idx] == a[777] ? "yes" : "no", bsearch_long(a, N, 999999999),
           bsearch_long(a, 0, 1));
    return 0;
}
```

```console
$ gcc -O2 quicksort_main.c quicksort.S -o quicksort && ./quicksort
quicksort matches qsort: yes
min=-500000 max=499961
small: 5 | 1 2 | 1 2 3 | 1 1 1 1 | 0..9
sorted input still sorted: yes
bsearch finds a[777]: yes, missing key: -1, empty array: -1
$ clang -O2 quicksort_main.c quicksort.S -o quicksort_clang && ./quicksort_clang | head -1
quicksort matches qsort: yes
$ readelf -h quicksort_clang | grep Type
  Type:                              DYN (Position-Independent Executable file)
```

The same `.S` file links into a non-PIE executable (this openSUSE GCC's default) and a PIE (Clang's default), because the code uses no absolute addresses at all.

Points worth noticing:

- **Sorting three values without branches.** Each `cmp` / `mov` / `cmovg` / `cmovg` group is a compare-and-swap. `cmov` reads the flags but never writes them, so two `cmov`s can use the same comparison. ARM64 does the same with `csel`.
- **Why the size check before the median-of-three.** With two elements, `mid == lo`, and the three stores would overwrite one element with a copy of the other. The ARM64 guide found this bug by comparing with `qsort`; keep such a reference test for every algorithm you write in assembly.
- **`.section .note.GNU-stack`** tells the linker this object does not need an executable stack. Without it, GNU `ld` 2.47 warns (`missing .note.GNU-stack section implies executable stack`, plus a note that this behaviour is deprecated) when it links the file into a program; see [guide 05](05-advanced-topics.md) for the security background.
- **The stack alignment rule.** `quicksort` calls itself, so it must keep `rsp` 16-byte aligned at the `call`. Four pushes plus the return address are 40 bytes, an odd number of 8-byte slots; `sub rsp, 8` fixes it. Leaf functions such as `bsearch_long` need nothing.
- **A known weakness.** With a Lomuto partition, an array of *all equal* values is still the worst case (every partition is maximally unbalanced): 100,000 equal values take billions of steps. A three-way ("Dutch flag") partition fixes that; [exercise 11.14](#1114-three-way-partition) asks you to measure it.

Assembly functions are debugged like C functions. Built with `-g`, GDB stops in `quicksort` and shows the caller:

```console
$ gcc -g -O0 quicksort_main.c quicksort.S -o quicksort_g
$ gdb -q -batch -ex 'break quicksort' -ex 'run' -ex 'bt 3' ./quicksort_g 2>&1 | grep -E '^#'
#0  quicksort () at quicksort.S:<any>
#1  <any> in main () at quicksort_main.c:<any>
```

GDB shows the source line in the `.S` file because `-g` makes the assembler emit line information for assembly sources too.

---

## 5. Project: big numbers, computing 100! exactly

This mirrors section 31.4 of the [ARM64 guide](../arm64-assembly-guide.md). A big number is an array of 64-bit *limbs*, least significant first. x86-64 has two instructions that make this easy, and both are better than their ARM64 counterparts for this job:

- **`mul r64`** computes the full 128-bit product `rdx:rax = rax * r64` in one instruction (ARM64 needs `mul` + `umulh`).
- **`div r64`** divides the 128-bit value `rdx:rax` by a 64-bit divisor (ARM64's `udiv` only divides 64 by 64). So we can divide a big number by 10¹⁹, the largest power of ten that fits in 64 bits, and print 19 digits per step.

The section also adds `big_add`, a classic carry chain with `adc`. Its loop counter uses `dec`, which **does not modify the carry flag**, so the carry survives from one iteration to the next. A `sub rcx, 1` there would destroy it.

```asm
// file: bignum.S
    .intel_syntax noprefix
    .text

# size_t big_mul_small(uint64_t *limbs, size_t n, uint64_t m)
#   limbs *= m; returns the new number of limbs (the caller provides room)
    .global big_mul_small
big_mul_small:
    mov     r8, rdx                     # m (mul writes rdx, so move it away)
    xor     r9d, r9d                    # carry
    xor     ecx, ecx                    # i
    test    rsi, rsi
    jz      2f
1:  mov     rax, [rdi + rcx*8]
    mul     r8                          # rdx:rax = limb * m
    add     rax, r9                     # + carry
    adc     rdx, 0                      # propagate into the high half (cannot overflow)
    mov     [rdi + rcx*8], rax
    mov     r9, rdx                     # new carry
    inc     rcx
    cmp     rcx, rsi
    jb      1b
2:  test    r9, r9
    jz      3f
    mov     [rdi + rsi*8], r9           # append the final carry as a new limb
    inc     rsi
3:  mov     rax, rsi
    ret

# uint64_t big_divmod_small(uint64_t *limbs, size_t n, uint64_t d)
#   limbs /= d; returns the remainder. Works from the most significant limb down:
#   (remainder:limb) / d always fits in 64 bits because remainder < d.
    .global big_divmod_small
big_divmod_small:
    mov     r8, rdx                     # d
    xor     edx, edx                    # remainder = 0
    test    rsi, rsi
    jz      2f
1:  mov     rax, [rdi + rsi*8 - 8]      # limb n-1, n-2, ... 0
    div     r8                          # rax = (rdx:rax) / d, rdx = remainder
    mov     [rdi + rsi*8 - 8], rax
    dec     rsi
    jnz     1b
2:  mov     rax, rdx
    ret

# uint64_t big_add(uint64_t *dst, const uint64_t *src, size_t n)
#   dst += src over n limbs; returns the carry out (0 or 1)
    .global big_add
big_add:
    mov     rcx, rdx
    xor     eax, eax                    # also clears CF
    test    rcx, rcx                    # test clears CF too
    jz      2f
1:  mov     r8, [rsi]
    adc     [rdi], r8                   # dst[i] += src[i] + CF
    lea     rsi, [rsi + 8]              # lea: no flags changed
    lea     rdi, [rdi + 8]
    dec     rcx                         # dec changes ZF but NOT CF
    jnz     1b
    setc    al                          # the final carry
2:  ret
    .section .note.GNU-stack, "", @progbits
```

```c
// file: bignum_main.c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

size_t big_mul_small(uint64_t *, size_t, uint64_t);
uint64_t big_divmod_small(uint64_t *, size_t, uint64_t);
uint64_t big_add(uint64_t *, const uint64_t *, size_t);

#define TEN19 10000000000000000000ULL   /* 10^19 < 2^64 */

static void print_big(const uint64_t *src, size_t n) {
    uint64_t t[64], chunk[64];
    int k = 0;
    memcpy(t, src, n * sizeof *t);
    while (n > 0 && t[n - 1] == 0) n--;
    do {
        chunk[k++] = big_divmod_small(t, n, TEN19);       /* 19 digits at a time */
        while (n > 0 && t[n - 1] == 0) n--;
    } while (n > 0);
    printf("%llu", (unsigned long long)chunk[--k]);       /* first chunk: no padding */
    while (k > 0) printf("%019llu", (unsigned long long)chunk[--k]);
    putchar('\n');
}

int main(void) {
    uint64_t f[64] = {1};
    size_t n = 1;
    for (uint64_t k = 2; k <= 100; k++) n = big_mul_small(f, n, k);
    printf("100! uses %zu limbs (%zu bits):\n", n, n * 64);
    print_big(f, n);

    /* Fibonacci(500) with big_add: a, b = b, a + b */
    uint64_t a[8] = {0}, b[8] = {1}, tmp[8];
    for (int i = 0; i < 500; i++) {
        memcpy(tmp, b, sizeof b);
        big_add(b, a, 8);
        memcpy(a, tmp, sizeof a);
    }
    printf("fib(500) =\n");
    print_big(a, 8);

    uint64_t x[2] = {UINT64_MAX, UINT64_MAX}, one[2] = {1, 0};
    uint64_t carry = big_add(x, one, 2);
    printf("(2^128 - 1) + 1 = carry %llu, limbs %llu %llu\n",
           (unsigned long long)carry, (unsigned long long)x[1], (unsigned long long)x[0]);
    return 0;
}
```

```console
$ gcc -O2 bignum_main.c bignum.S -o bignum && ./bignum
100! uses 9 limbs (576 bits):
93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
fib(500) =
139423224561697880139724382870407283950070256587697307264108962948325571622863290691557658876222521294125
(2^128 - 1) + 1 = carry 1, limbs 0 0
$ python3 -c 'import math; print(math.factorial(100))'
93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
$ python3 -c 'a,b=0,1; exec("a,b=b,a+b;"*500); print(a)'
139423224561697880139724382870407283950070256587697307264108962948325571622863290691557658876222521294125
```

Python's arbitrary-precision integers agree with both results.

Why `dec` and not `sub` in the `adc` loop? See what happens if we break it on purpose. This version uses `sub rcx, 1`, which sets CF to 0 on every iteration except the last, so every carry is lost:

```asm
// file: bigadd_bad.S
    .intel_syntax noprefix
    .text
    .global big_add
big_add:                                # same as before, but with "sub rcx, 1"
    mov     rcx, rdx
    xor     eax, eax
    test    rcx, rcx
    jz      2f
1:  mov     r8, [rsi]
    adc     [rdi], r8
    lea     rsi, [rsi + 8]
    lea     rdi, [rdi + 8]
    sub     rcx, 1                      # BUG: overwrites CF
    jnz     1b
    setc    al
2:  ret
    .section .note.GNU-stack, "", @progbits
```

```c
// file: bigadd_test.c
#include <stdio.h>
#include <stdint.h>
uint64_t big_add(uint64_t *, const uint64_t *, size_t);
int main(void) {
    uint64_t x[2] = {UINT64_MAX, 0}, one[2] = {1, 0};
    big_add(x, one, 2);
    printf("(2^64 - 1) + 1 -> high limb %llu, low limb %llu\n",
           (unsigned long long)x[1], (unsigned long long)x[0]);
    return 0;
}
```

```console
$ gcc bigadd_test.c bignum.S -o bigadd_good && ./bigadd_good
(2^64 - 1) + 1 -> high limb 1, low limb 0
$ gcc bigadd_test.c bigadd_bad.S -o bigadd_bad && ./bigadd_bad
(2^64 - 1) + 1 -> high limb 0, low limb 0
```

The carry out of the low limb vanished. The same rule explains why `inc` and `dec` exist alongside `add 1`/`sub 1` at all: they leave CF alone precisely for loops like this one. (On some older Intel CPUs, reading CF after `inc`/`dec` caused a *partial flags stall*; on current CPUs this pattern is fast. [Guide 02](02-instruction-set.md) covers the flags in detail, and ADX's `adcx`/`adox` for two independent carry chains.)

---
## 6. Project: a `hexdump -C` clone

`hexdump -C` (and `xxd`) show a file as hexadecimal bytes plus the printable characters. This clone produces **byte-identical** output to util-linux `hexdump -C`, including the `*` line that replaces runs of identical lines. It brings together many techniques:

- opening a file named on the command line, or reading standard input;
- error handling with the `-errno` convention of raw system calls, and a message on standard error;
- a buffered reader (`getbyte`) and a buffered writer (`flush`), with `rep movsb` to copy strings;
- table lookup for hex digits;
- comparing 16-byte lines with two 64-bit compares.

The format of one line is: 8 hex digits of offset, two spaces, sixteen `xx ` groups with an extra space after the 8th and the 16th, then `|`, the printable characters (`.` for others) and `|`. A partial last line keeps the hex columns aligned. At the end, the total length is printed as an offset of its own.

```asm
// file: myhexdump.S
# myhexdump [FILE] : like `hexdump -C`, no libc
    .intel_syntax noprefix
    .equ    SYS_read, 0
    .equ    SYS_write, 1
    .equ    SYS_open, 2
    .equ    SYS_exit_group, 231
    .equ    INSZ, 65536
    .equ    OUTSZ, 65536

    .bss
    .balign 64
inbuf:      .skip   INSZ
outbuf:     .skip   OUTSZ
line:       .skip   16
prev:       .skip   16
have_prev:  .skip   1                   # 1 after the first full line
starred:    .skip   1                   # 1 while we are inside a run of '*'

    .data
out_fd:     .long   1

    .section .rodata
hexdigits:  .ascii  "0123456789abcdef"
msg_open:   .ascii  "myhexdump: cannot open file, errno "
    .equ    MSG_OPEN_LEN, . - msg_open

    .text
    .global _start
# rbx = offset of the current line   r12/r13 = input position/end
# r14 = bytes in the current line    r15 = input fd     rbp = output position
_start:
    lea     rbp, [rip + outbuf]
    lea     r12, [rip + inbuf]
    mov     r13, r12                    # empty input buffer
    xor     ebx, ebx
    xor     r15d, r15d                  # default: stdin
    cmp     qword ptr [rsp], 2
    jb      .Lmain
    mov     rdi, [rsp + 16]             # open(argv[1], O_RDONLY)
    xor     esi, esi
    mov     eax, SYS_open
    syscall
    test    rax, rax
    js      .Lopen_error                # negative: -errno
    mov     r15, rax

.Lmain:
    xor     r14d, r14d
.Lfill:                                 # collect up to 16 bytes
    call    getbyte
    test    eax, eax
    js      .Lline_done                 # -1: end of input
    lea     rcx, [rip + line]
    mov     [rcx + r14], al
    inc     r14
    cmp     r14, 16
    jb      .Lfill
.Lline_done:
    test    r14, r14
    jz      .Lfinish
    call    emit_line
    add     rbx, r14
    cmp     r14, 16
    je      .Lmain                      # a short line means end of input
.Lfinish:
    test    rbx, rbx
    jz      .Lexit                      # empty input prints nothing
    mov     edi, ebx
    call    put_hex32
    mov     byte ptr [rbp], 10
    inc     rbp
.Lexit:
    call    flush
    xor     edi, edi
    mov     eax, SYS_exit_group
    syscall

.Lopen_error:
    neg     rax                         # errno
    mov     r14, rax
    mov     dword ptr [rip + out_fd], 2 # report on stderr
    lea     rsi, [rip + msg_open]
    mov     ecx, offset MSG_OPEN_LEN
    call    put_bytes
    mov     rax, r14                    # errno in decimal (it is < 4096)
    xor     ecx, ecx
    mov     r8d, 10
1:  xor     edx, edx
    div     r8
    push    rdx                         # digits on the stack, popped in reverse
    inc     ecx
    test    rax, rax
    jnz     1b
2:  pop     rax
    add     al, '0'
    mov     [rbp], al
    inc     rbp
    dec     ecx
    jnz     2b
    mov     byte ptr [rbp], 10
    inc     rbp
    call    flush
    mov     edi, 1                      # exit status 1
    mov     eax, SYS_exit_group
    syscall

# getbyte() -> eax = next byte (0..255) or -1 at end of input / on error
getbyte:
    cmp     r12, r13
    jb      1f
    mov     edi, r15d                   # refill: read(fd, inbuf, INSZ)
    lea     rsi, [rip + inbuf]
    mov     edx, INSZ
    mov     eax, SYS_read
    syscall
    test    rax, rax
    jle     2f
    lea     r12, [rip + inbuf]
    lea     r13, [r12 + rax]
1:  movzx   eax, byte ptr [r12]
    inc     r12
    ret
2:  mov     eax, -1
    ret

# emit_line: format line[0..r14) at offset rbx, or a '*' for a repeated full line
emit_line:
    cmp     r14, 16
    jne     .Lformat
    cmp     byte ptr [rip + have_prev], 0
    je      .Lformat
    mov     rax, [rip + line]           # compare the 16 bytes as two qwords
    mov     rdx, [rip + line + 8]
    cmp     rax, [rip + prev]
    jne     .Lformat
    cmp     rdx, [rip + prev + 8]
    jne     .Lformat
    cmp     byte ptr [rip + starred], 0
    jne     .Lsaved                     # already printed the '*'
    mov     byte ptr [rip + starred], 1
    mov     word ptr [rbp], 0x0a2a      # "*\n"
    add     rbp, 2
    jmp     .Lsaved
.Lformat:
    mov     byte ptr [rip + starred], 0
    mov     edi, ebx
    call    put_hex32
    mov     word ptr [rbp], 0x2020      # two spaces
    add     rbp, 2
    lea     rsi, [rip + hexdigits]
    xor     ecx, ecx                    # column 0..15
1:  cmp     rcx, r14
    jae     2f
    lea     rdx, [rip + line]
    movzx   eax, byte ptr [rdx + rcx]
    mov     edx, eax
    shr     eax, 4
    and     edx, 15
    movzx   eax, byte ptr [rsi + rax]   # high nibble -> digit
    movzx   edx, byte ptr [rsi + rdx]   # low nibble  -> digit
    mov     [rbp], al
    mov     [rbp + 1], dl
    mov     byte ptr [rbp + 2], ' '
    jmp     3f
2:  mov     word ptr [rbp], 0x2020      # missing byte: three spaces
    mov     byte ptr [rbp + 2], ' '
3:  add     rbp, 3
    cmp     ecx, 7                      # extra space after columns 7 and 15
    je      4f
    cmp     ecx, 15
    jne     5f
4:  mov     byte ptr [rbp], ' '
    inc     rbp
5:  inc     ecx
    cmp     ecx, 16
    jb      1b
    mov     byte ptr [rbp], '|'
    inc     rbp
    xor     ecx, ecx
6:  lea     rdx, [rip + line]
    movzx   eax, byte ptr [rdx + rcx]
    lea     edx, [rax - 0x20]
    cmp     edx, 0x7e - 0x20            # printable is 0x20..0x7e
    mov     edx, '.'
    cmova   eax, edx                    # not printable: show '.'
    mov     [rbp], al
    inc     rbp
    inc     rcx
    cmp     rcx, r14
    jb      6b
    mov     word ptr [rbp], 0x0a7c      # "|\n"
    add     rbp, 2
.Lsaved:
    mov     rax, [rip + line]           # remember this line
    mov     rdx, [rip + line + 8]
    mov     [rip + prev], rax
    mov     [rip + prev + 8], rdx
    mov     byte ptr [rip + have_prev], 1
    lea     rax, [rip + outbuf + OUTSZ - 128]
    cmp     rbp, rax                    # flush when nearly full
    jb      7f
    call    flush
7:  ret

# put_hex32(edi): append 8 lowercase hex digits
put_hex32:
    lea     rsi, [rip + hexdigits]
    mov     ecx, 8
1:  rol     edi, 4                      # bring the top nibble to the bottom
    mov     eax, edi
    and     eax, 15
    movzx   eax, byte ptr [rsi + rax]
    mov     [rbp], al
    inc     rbp
    dec     ecx
    jnz     1b
    ret

# put_bytes(rsi = src, rcx = count): append with rep movsb
put_bytes:
    mov     rdi, rbp
    rep movsb                           # copy rcx bytes from [rsi] to [rdi]
    mov     rbp, rdi
    ret

# flush: write outbuf to out_fd, handling partial writes
flush:
    lea     rsi, [rip + outbuf]
1:  mov     rdx, rbp
    sub     rdx, rsi
    jle     2f
    mov     edi, [rip + out_fd]
    mov     eax, SYS_write
    push    rsi
    syscall
    pop     rsi
    test    rax, rax
    jle     2f                          # error: give up (a real tool would report it)
    add     rsi, rax                    # partial write: continue after what was written
    jmp     1b
2:  lea     rbp, [rip + outbuf]
    ret
    .section .note.GNU-stack, "", @progbits
```

```console
$ gcc -nostdlib -static myhexdump.S -o myhexdump
$ printf 'Hello, x86-64\n' | ./myhexdump
00000000  48 65 6c 6c 6f 2c 20 78  38 36 2d 36 34 0a        |Hello, x86-64.|
0000000e
$ printf '0123456789abcdef0123456789abcdef0123456789abcdefXYZ' | ./myhexdump
00000000  30 31 32 33 34 35 36 37  38 39 61 62 63 64 65 66  |0123456789abcdef|
*
00000030  58 59 5a                                          |XYZ|
00000033
$ ./myhexdump myhexdump | head -3
00000000  7f 45 4c 46 02 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
00000010  02 00 3e 00 01 00 00 00  00 10 40 00 00 00 00 00  |..>.......@.....|
00000020  40 00 00 00 00 00 00 00  <any>  |@.......<any>|
$ ./myhexdump /no/such/file; echo "exit status: $?"
myhexdump: cannot open file, errno 2
exit status: 1
$ ./myhexdump < /dev/null | wc -c
0
```

The second example shows the squeeze rule: the second and third lines repeat the first, so they collapse into one `*`. The third example dumps the program itself: an ELF header (`7f 45 4c 46` = `\x7fELF`), class 2 (64-bit), data 1 (little-endian), machine `3e 00` = 62 = `EM_X86_64`, and the entry point `0x401000`.

Now the real test: compare with `hexdump -C` on many kinds of input, including sizes that are not multiples of 16 and files with long repeated runs:

```console
$ for f in myhexdump myhexdump.S /dev/null; do ./myhexdump $f > a.txt; hexdump -C $f > b.txt; cmp a.txt b.txt && echo "$f: identical"; done
myhexdump: identical
myhexdump.S: identical
/dev/null: identical
$ for n in 1 7 8 9 15 16 17 31 32 33 1000 65535 65536 65537 200001; do head -c $n /dev/urandom > r.bin; ./myhexdump r.bin > a.txt; hexdump -C r.bin > b.txt; cmp -s a.txt b.txt || echo "size $n differs"; done; echo done
done
$ head -c 100000 /dev/zero > z.bin; printf 'end' >> z.bin; ./myhexdump < z.bin
00000000  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
000186a0  65 6e 64                                          |end|
000186a3
$ hexdump -C z.bin | cmp - <(./myhexdump z.bin) && echo identical
identical
$ rm r.bin z.bin a.txt b.txt
```

Design notes:

- **Reading from a pipe.** `read` may return fewer bytes than asked, at any point (a pipe delivers what the writer has written so far). That is why the program collects lines through `getbyte` instead of assuming each `read` returns a multiple of 16 bytes. The comparison loop above with sizes around 65536 exercises the refill path.
- **Writing to a pipe.** `write` may also write less than asked (for example when interrupted by a signal after writing some data). `flush` loops until everything is written.
- **`-errno`.** A raw system call returns a negative value in `rax` on failure: `open` returned −2, `ENOENT`. The C library's wrappers turn this into `-1` plus the `errno` variable; without libc you see the raw value. `js` (jump if sign) is the cheapest test.
- **`cmova eax, edx` for the printable test.** `c - 0x20 > 0x5e` (unsigned) means "below 0x20 or above 0x7e" in one comparison, the same range trick as in `wc`.
- **`rol edi, 4` for hex output.** Rotating left by 4 brings the top nibble to the bottom on each step, so digits come out most-significant first without a second buffer.
- **`mov ecx, offset MSG_OPEN_LEN`.** The constant is defined as `. - msg_open`, a difference of two addresses. GNU `as` treats a bare symbol like that as an immediate, but Clang's integrated assembler treats it as a *memory operand* in Intel syntax and loads from address 35, which crashes. Writing `offset` makes both assemblers produce an immediate. [Guide 01](01-foundations-and-toolchain.md) shows the problem in detail.
- **`push rdx` / `pop rax` for the errno digits.** The stack reverses the digit order for free. It is a nice trick for small, rare paths; in hot code the red-zone buffer of [section 2](#2-project-fizzbuzz-without-libc-with-buffered-output) is faster.

---
## 7. Project: a NASM-only program, the sieve of Eratosthenes

Everything so far used the GNU assembler. This project is written for **NASM** and linked with plain `ld`, with no GCC involved, so you see a complete NASM workflow. It prints all primes up to N (default 100), one per line, using the sieve of Eratosthenes on a byte array in `.bss`.

NASM features used here (all explained in [guide 01](01-foundations-and-toolchain.md)):

| Feature | In this program | GAS equivalent |
|---|---|---|
| `default rel` | `[outbuf]` means `[rel outbuf]`, RIP-relative | write `[rip + outbuf]` each time |
| `%define`, `equ` | constants | `.equ`, `#define` |
| `%macro name min-max` with `%0`, `%1`… | `sys` with 1 to 4 arguments | `.macro` with defaults, `.ifb` |
| `%if` inside a macro | emit only the moves that are needed | `.if` / `.ifnb` |
| `%%label` | a label unique to each macro expansion | `\@` |
| `.label` after a normal label | local labels (`.next` belongs to `sieve_loop`) | `.L` prefix or `1:`/`1b` |
| `resb`, `times`, `db` | reserve and fill data | `.skip`, `.rept`, `.byte`/`.ascii` |
| `byte`, `qword` size keywords | `mov byte [rbp], 10` | `byte ptr` |

```nasm
; file: sieve.asm
; sieve [N] : print the primes <= N (default 100), one per line. NASM, no libc.
        bits    64
        default rel                     ; every [label] is RIP-relative

%define SYS_write       1
%define SYS_exit_group  231
MAXN    equ     20000000                ; size of the sieve array
OUTSZ   equ     65536

; sys NR [, rdi [, rsi [, rdx]]] : a system call with 0 to 3 arguments
%macro  sys 1-4
  %if %0 >= 2
        mov     rdi, %2
  %endif
  %if %0 >= 3
        mov     rsi, %3
  %endif
  %if %0 >= 4
        mov     rdx, %4
  %endif
        mov     eax, %1
        syscall
%endmacro

; flush_if_full : call flush when fewer than 32 bytes are free
%macro  flush_if_full 0
        lea     rax, [outbuf + OUTSZ - 32]
        cmp     rbp, rax
        jb      %%room                  ; %%room is unique per expansion
        call    flush
%%room:
%endmacro

        section .bss
        alignb  64
composite:      resb    MAXN + 1        ; composite[i] = 1 if i is not prime
        alignb  64                      ; MAXN + 1 is odd: realign the next buffer
outbuf:         resb    OUTSZ

        section .text
        global  _start
; rbx = N, r12 = i, rbp = output position
_start:
        mov     ebx, 100
        cmp     qword [rsp], 2
        jb      .have_n
        mov     rdi, [rsp + 16]         ; argv[1]
        call    parse_u64
        mov     rbx, rax
        mov     eax, MAXN
        cmp     rbx, rax
        cmova   rbx, rax                ; clamp N to MAXN
.have_n:
        lea     rbp, [outbuf]
        lea     rdi, [composite]

        mov     r12d, 2                 ; for (i = 2; i*i <= N; i++)
sieve_loop:
        mov     rax, r12
        imul    rax, r12
        cmp     rax, rbx
        ja      sieve_done
        cmp     byte [rdi + r12], 0
        jne     .next                   ; already known composite
.mark:                                  ; for (j = i*i; j <= N; j += i)
        mov     byte [rdi + rax], 1
        add     rax, r12
        cmp     rax, rbx
        jbe     .mark
.next:
        inc     r12
        jmp     sieve_loop
sieve_done:

        mov     r12d, 2                 ; print every i with composite[i] == 0
print_loop:
        cmp     r12, rbx
        ja      finish
        lea     rdi, [composite]
        cmp     byte [rdi + r12], 0
        jne     .skip
        flush_if_full
        mov     rdi, r12
        call    put_u64
        mov     byte [rbp], 10
        inc     rbp
.skip:
        inc     r12
        jmp     print_loop

finish:
        call    flush
        sys     SYS_exit_group, 0

; flush: write(1, outbuf, rbp - outbuf)
flush:
        lea     rsi, [outbuf]
        mov     rdx, rbp
        sub     rdx, rsi
        jz      .empty
        sys     SYS_write, 1            ; rsi and rdx are already set
        lea     rbp, [outbuf]
.empty:
        ret

; put_u64(rdi): append decimal digits at rbp (uses the red zone)
put_u64:
        lea     rsi, [rsp - 1]
        mov     rcx, 0xCCCCCCCCCCCCCCCD ; NASM picks the 10-byte form by itself
.digit:
        mov     rax, rdi
        mul     rcx
        shr     rdx, 3                  ; rdx = rdi / 10
        lea     rax, [rdx + rdx*4]
        add     rax, rax
        sub     rdi, rax                ; rdi = digit
        add     dil, '0'
        mov     [rsi], dil
        dec     rsi
        mov     rdi, rdx
        test    rdi, rdi
        jnz     .digit
        lea     rcx, [rsp - 1]
.copy:
        inc     rsi
        mov     al, [rsi]
        mov     [rbp], al
        inc     rbp
        cmp     rsi, rcx
        jb      .copy
        ret

; parse_u64(rdi = string) -> rax
parse_u64:
        xor     eax, eax
.loop:
        movzx   ecx, byte [rdi]
        sub     ecx, '0'
        cmp     ecx, 9
        ja      .done
        imul    rax, rax, 10
        add     rax, rcx
        inc     rdi
        jmp     .loop
.done:
        ret

        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ nasm -f elf64 sieve.asm -o sieve.o && ld sieve.o -o sieve
$ ./sieve | paste -sd' '
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 73 79 83 89 97
$ ./sieve 1000000 | wc -l
78498
$ ./sieve 1000000 | tail -1
999983
$ ./sieve 1 | wc -l
0
$ python3 -c 'n=10**6; s=bytearray([1])*(n+1); s[0]=s[1]=0; exec("for i in range(2,1001):\n if s[i]: s[i*i::i]=bytes(len(range(i*i,n+1,i)))"); print(sum(s))'
78498
$ ./sieve 20000000 | wc -l
1270607
$ size sieve
   text	   data	    bss	    dec	    hex	filename
    308	      0	20065600	20065908	1322e74	sieve
```

The 20 MB array costs nothing in the file: `.bss` only records its size, and the kernel maps zero pages on first touch.

### 7.1 Looking at what NASM produced

The listing file (`-l`) shows each source line next to its address and machine code. Macro expansions are included, so you can check what `sys` turned into:

```console
$ nasm -f elf64 sieve.asm -l sieve.lst -o sieve.o
$ grep -A11 'sys     SYS_exit_group, 0' sieve.lst
    94                                          sys     SYS_exit_group, 0
    13                              <1>  %if %0 >= 2
    14 000000A0 BF00000000          <1>  mov rdi, %2
    15                              <1>  %endif
    16                              <1>  %if %0 >= 3
    17                              <1>  mov rsi, %3
    18                              <1>  %endif
    19                              <1>  %if %0 >= 4
    20                              <1>  mov rdx, %4
    21                              <1>  %endif
    22 000000A5 B8E7000000          <1>  mov eax, %1
    23 000000AA 0F05                <1>  syscall
```

Columns: listing line number, offset in the section, machine code, source. `<1>` marks lines that come from a macro expansion (nesting level 1), numbered by their line in the macro. The listing shows *every* line of the macro body, including those inside a false `%if`; only lines with bytes were assembled (`mov rsi, %3` has none).

Notice `BF00000000`: NASM optimized `mov rdi, 0` into the 5-byte `mov edi, 0` (opcode `BF`), because writing a 32-bit register zero-extends into the 64-bit register. NASM does this size optimization by default (`-Ox`); GNU `as` does the same for `mov rdi, 0`. Compare the `default rel` effect in `objdump`:

```console
$ objdump -d -M intel --no-show-raw-insn sieve | grep -m2 'lea.*rip'
  401025:	lea    rbp,[rip+0x1313d14]        # 1714d40 <outbuf>
  40102c:	lea    rdi,[rip+0xfcd]        # 402000 <__bss_start>
```

(`composite` is the first thing in `.bss`, so `objdump` names its address after the linker symbol `__bss_start`.) Without `default rel`, `[outbuf]` is an *absolute* 32-bit address. NASM 3 warns about that, the result still links into a static non-PIE executable, but it cannot be linked as a PIE:

```console
$ sed 's/^        default rel.*$//' sieve.asm > sieve_abs.asm
$ nasm -f elf64 sieve_abs.asm -o sieve_abs.o
sieve_abs.asm:55: warning: implicit DEFAULT ABS is deprecated [-w+implicit-abs-deprecated]
$ ld -pie sieve_abs.o -o sieve_abs
/usr/bin/ld.bfd: sieve_abs.o: relocation R_X86_64_32S against `.bss' can not be used when making a PIE object; recompile with -fPIE
/usr/bin/ld.bfd: failed to set dynamic section sizes: bad value
$ ld sieve_abs.o -o sieve_abs && objdump -d -M intel --no-show-raw-insn sieve_abs | grep -m1 'lea.*rbp'
  401025:	lea    rbp,ds:0x1714d40
```

(On this system `ld` is GNU ld.bfd.) `ds:0x1714d40` is an absolute address encoded in the instruction (a 32-bit displacement, sign-extended: relocation `R_X86_64_32S`). It only works if the program is loaded below 2 GiB at a fixed address. Always put `default rel` at the top of 64-bit NASM files; NASM 3.0 deprecated the implicit `default abs`.

### 7.2 NASM with the C library

The same assembler can write `main` for a normal, dynamically linked PIE program. Three NASM-specific details: `extern` for imported symbols, `call printf wrt ..plt` to call through the PLT (required in a PIE), and the stack alignment before the call.

```nasm
; file: nasm_printf.asm
; main() in NASM, calling printf from the C library
        default rel
        extern  printf
        global  main

        section .rodata
fmt:    db      "%s has %d bits and %d general-purpose registers", 10, 0
arch:   db      "x86-64", 0

        section .text
main:
        sub     rsp, 8                  ; entry: rsp = 16k + 8; align to 16 for the call
        lea     rdi, [fmt]              ; 1st argument
        lea     rsi, [arch]             ; 2nd argument
        mov     edx, 64                 ; 3rd
        mov     ecx, 16                 ; 4th
        xor     eax, eax                ; variadic call: al = number of vector registers used
        call    printf wrt ..plt
        xor     eax, eax                ; return 0
        add     rsp, 8
        ret

        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ nasm -f elf64 nasm_printf.asm -o nasm_printf.o
$ gcc -pie nasm_printf.o -o nasm_printf && ./nasm_printf
x86-64 has 64 bits and 16 general-purpose registers
$ readelf -h nasm_printf | grep Type
  Type:                              DYN (Position-Independent Executable file)
$ clang nasm_printf.o -o nasm_printf_clang && ./nasm_printf_clang
x86-64 has 64 bits and 16 general-purpose registers
```

`wrt ..plt` makes NASM emit an `R_X86_64_PLT32` relocation, the same one GAS emits for `call printf@PLT` (and, in current GAS, for a plain `call printf`). The `section .note.GNU-stack` line is NASM's spelling of the GAS `.section .note.GNU-stack,"",@progbits`.

---
## 8. Project: AVX2 and FMA, matrix multiply and fast byte counting

This CPU (Coffee Lake) has AVX2 and FMA3 but no AVX-512. Two routines show the main ideas of [guide 04](04-floating-point-and-simd.md) in complete programs:

1. a 4×4 single-precision matrix multiply with `vbroadcastss` and `vfmadd231ps`, the same algorithm as the NEON version in section 31.5 of the [ARM64 guide](../arm64-assembly-guide.md);
2. counting the occurrences of a byte in a buffer, first with a straightforward AVX2 loop (`vpcmpeqb` + `vpmovmskb` + `popcnt`), then with the classic faster scheme that keeps per-byte counters in a vector register (`vpsubb` + `vpsadbw`).

### 8.1 4×4 matrix multiply with FMA

Each row of `C = A × B` is a linear combination of the rows of B, weighted by the elements of one row of A:
`C[r] = A[r][0]·B[0] + A[r][1]·B[1] + A[r][2]·B[2] + A[r][3]·B[3]`.
A row of four floats fits in one 128-bit `xmm` register. `vbroadcastss` copies one float of A into all four lanes, and `vfmadd231ps x, y, z` computes `x = y·z + x` with a single rounding.

```asm
// file: mat4.S
    .intel_syntax noprefix
    .text
    .global mat4_mul
# void mat4_mul(float c[16], const float a[16], const float b[16])  -- row-major
mat4_mul:
    vmovups xmm4, [rdx]                 # B rows 0..3 (unaligned loads are fine)
    vmovups xmm5, [rdx + 16]
    vmovups xmm6, [rdx + 32]
    vmovups xmm7, [rdx + 48]
    .irp    r, 0, 1, 2, 3               # the assembler repeats this block 4 times
    vbroadcastss xmm0, [rsi + 16*\r]        # A[r][0] in all lanes
    vmulps  xmm1, xmm0, xmm4                # C[r]  = A[r][0] * B[0]
    vbroadcastss xmm0, [rsi + 16*\r + 4]
    vfmadd231ps xmm1, xmm0, xmm5            # C[r] += A[r][1] * B[1]
    vbroadcastss xmm0, [rsi + 16*\r + 8]
    vfmadd231ps xmm1, xmm0, xmm6            # C[r] += A[r][2] * B[2]
    vbroadcastss xmm0, [rsi + 16*\r + 12]
    vfmadd231ps xmm1, xmm0, xmm7            # C[r] += A[r][3] * B[3]
    vmovups [rdi + 16*\r], xmm1
    .endr
    ret
    .section .note.GNU-stack, "", @progbits
```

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
$ gcc -O2 mat4_main.c mat4.S -o mat4 && ./mat4
     5      5      0    -10
     9      5     -4    -18
    13      5     -8    -26
    17      5    -12    -34
matches scalar reference: yes
$ objdump -d -M intel --no-show-raw-insn mat4 | grep -c vfmadd231ps
12
```

The output is the same matrix as the ARM64 version. Compare the two inner steps:

| Step | ARM64 NEON | x86-64 AVX + FMA |
|---|---|---|
| broadcast one element | part of `fmla` ("by element": `v17.4s, v0.s[1]`) | separate `vbroadcastss` (from memory, cheap) |
| multiply-add | `fmla vd.4s, vn.4s, vm.s[i]` | `vfmadd231ps xmm1, xmm0, xmm5` |
| registers | 32 × 128-bit | 16 × 256-bit (`ymm`), low halves are `xmm` |
| repeat the block | `.irp` | `.irp` (same GAS directive) |

With exact small integers, the fused and unfused results are identical; with general data, FMA can differ in the last bit from the C reference (which, at `-O2` without `-ffp-contract=fast` or `-march`, does a separate multiply and add).

### 8.2 Counting bytes, version 1: compare, mask, popcount

For each 32-byte block:

1. `vpcmpeqb ymm1, ymm0, [rdi]` sets each byte of `ymm1` to `0xFF` where the data equals the searched byte, else `0x00`;
2. `vpmovmskb ecx, ymm1` collects the top bit of each of the 32 bytes into a 32-bit mask;
3. `popcnt ecx, ecx` counts the set bits.

The remaining 0–31 bytes are handled by a scalar loop. `vzeroupper` before returning avoids a performance penalty when the caller later runs legacy (non-VEX) SSE code.

### 8.3 Counting bytes, version 2: vector counters

Version 1 needs four dependent instructions per block plus a horizontal step. Version 2 keeps **32 byte-sized counters** in `ymm2`. Since a matching byte is `0xFF` = −1, `vpsubb ymm2, ymm2, ymm1` adds 1 to each counter that matched: one instruction per block. A byte counter overflows after 255 blocks, so every 255 blocks `vpsadbw` (sum of absolute differences against zero) adds the 32 counters into four 64-bit sums, and the inner counters restart from zero.

```asm
// file: memcount.S
    .intel_syntax noprefix
    .text

# size_t memcount_avx2(const void *p, size_t n, int c)   -- version 1
    .global memcount_avx2
memcount_avx2:
    vmovd   xmm0, edx
    vpbroadcastb ymm0, xmm0             # 32 copies of the byte c
    xor     eax, eax
    cmp     rsi, 32
    jb      2f
1:  vpcmpeqb ymm1, ymm0, [rdi]          # 0xFF where equal
    vpmovmskb ecx, ymm1                 # one bit per byte
    popcnt  ecx, ecx
    add     rax, rcx
    add     rdi, 32
    sub     rsi, 32
    cmp     rsi, 32
    jae     1b
2:  test    rsi, rsi                    # scalar tail
    jz      4f
3:  xor     ecx, ecx
    cmp     byte ptr [rdi], dl
    sete    cl
    add     rax, rcx
    inc     rdi
    dec     rsi
    jnz     3b
4:  vzeroupper
    ret

# size_t memcount_avx2_fast(const void *p, size_t n, int c)  -- version 2
    .global memcount_avx2_fast
memcount_avx2_fast:
    vmovd   xmm0, edx
    vpbroadcastb ymm0, xmm0
    vpxor   xmm3, xmm3, xmm3            # 4 x 64-bit totals (VEX xmm write zeroes the upper half)
    vpxor   xmm4, xmm4, xmm4            # zero, for vpsadbw
    mov     r8, rsi
    shr     r8, 5                       # number of 32-byte blocks
    and     esi, 31                     # bytes left for the tail
.Louter:
    test    r8, r8
    jz      .Lsum
    mov     ecx, 255
    cmp     r8, rcx
    cmovb   rcx, r8                     # rcx = min(255, blocks left)
    sub     r8, rcx
    vpxor   xmm2, xmm2, xmm2            # 32 byte counters = 0
.Linner:
    vpcmpeqb ymm1, ymm0, [rdi]
    vpsubb  ymm2, ymm2, ymm1            # counter -= -1  (i.e. += 1 on a match)
    add     rdi, 32
    dec     rcx
    jnz     .Linner
    vpsadbw ymm2, ymm2, ymm4            # add groups of 8 byte counters into 4 qwords
    vpaddq  ymm3, ymm3, ymm2
    jmp     .Louter
.Lsum:                                  # horizontal sum of the 4 qwords in ymm3
    vextracti128 xmm1, ymm3, 1
    vpaddq  xmm3, xmm3, xmm1
    vpshufd xmm1, xmm3, 0x4e            # swap the two qwords
    vpaddq  xmm3, xmm3, xmm1
    vmovq   rax, xmm3
    test    rsi, rsi
    jz      2f
1:  xor     ecx, ecx
    cmp     byte ptr [rdi], dl
    sete    cl
    add     rax, rcx
    inc     rdi
    dec     rsi
    jnz     1b
2:  vzeroupper
    ret
    .section .note.GNU-stack, "", @progbits
```

The C driver checks that the CPU supports AVX2 and POPCNT (with GCC's `__builtin_cpu_supports`, which runs `cpuid` once at startup; doing it by hand is in [guide 02](02-instruction-set.md) and [guide 04](04-floating-point-and-simd.md)), tests every length from 0 to 1100 at several misalignments against a scalar reference, and then times the three versions on a 128 KiB block that stays in the L2 cache, processed 2048 times. (Timing on a buffer much larger than the caches measures memory bandwidth instead: all vector versions then run at the same speed.) The scalar reference is compiled with `-fno-tree-vectorize`, otherwise GCC would vectorize it with SSE2 by itself.

```c
// file: memcount_main.c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <time.h>

size_t memcount_avx2(const void *, size_t, int);
size_t memcount_avx2_fast(const void *, size_t, int);

__attribute__((noipa))   /* no inlining, and no "pure function" tricks: GCC would hoist it out of the loop */
static size_t memcount_scalar(const unsigned char *p, size_t n, int c) {
    size_t k = 0;
    for (size_t i = 0; i < n; i++) k += p[i] == (unsigned char)c;
    return k;
}

static double now(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec + ts.tv_nsec * 1e-9;
}

int main(void) {
    if (!__builtin_cpu_supports("avx2") || !__builtin_cpu_supports("popcnt")) {
        puts("this CPU has no AVX2/POPCNT");
        return 1;
    }
    enum { N = 1 << 20 };
    unsigned char *buf = malloc(N);
    uint32_t s = 1;
    for (size_t i = 0; i < N; i++) { s = s * 1103515245 + 12345; buf[i] = s >> 24; }

    int bad = 0;
    for (size_t off = 0; off < 4; off++)
        for (size_t n = 0; n <= 1100; n++) {
            size_t r = memcount_scalar(buf + off, n, 'x');
            bad += memcount_avx2(buf + off, n, 'x') != r;
            bad += memcount_avx2_fast(buf + off, n, 'x') != r;
        }
    printf("small sizes and offsets: %d mismatches\n", bad);

    /* timing: a 128 KiB block (fits in the L2 cache) processed 2048 times = 256 MiB */
    enum { B = 128 << 10, REPS = 2048 };
    size_t a = 0, b = 0, c = 0;
    double t0 = now();
    for (int r = 0; r < REPS; r++) a += memcount_scalar(buf, B, 'x');
    double t1 = now();
    for (int r = 0; r < REPS; r++) b += memcount_avx2(buf, B, 'x');
    double t2 = now();
    for (int r = 0; r < REPS; r++) c += memcount_avx2_fast(buf, B, 'x');
    double t3 = now();
    printf("totals equal: %s\n", a == b && b == c ? "yes" : "NO");
    printf("scalar    %6.1f ms\navx2      %6.1f ms\navx2_fast %6.1f ms\n",
           (t1 - t0) * 1e3, (t2 - t1) * 1e3, (t3 - t2) * 1e3);
    free(buf);
    return 0;
}
```

```console
$ gcc -O2 -fno-tree-vectorize memcount_main.c memcount.S -o memcount && ./memcount
small sizes and offsets: 0 mismatches
totals equal: yes
scalar    <any> ms
avx2      <any> ms
avx2_fast <any> ms
```

The times change from run to run, so they are shown as `<any>`. Five runs on this machine (which was busy with other jobs at the time, so absolute numbers are pessimistic) gave: scalar 1.5–2.0 s, version 1 92–133 ms, version 2 63–132 ms. The vector code is **12 to 20 times faster** than the byte-at-a-time loop: it handles 32 bytes per instruction. Version 2 is usually somewhat faster than version 1, because its loop body has one vector instruction fewer and no scalar dependency chain through `rax`. Measure on your own machine; [guide 05](05-advanced-topics.md) explains how to benchmark properly (pinning, warming up, `perf stat`).

Things to remember from this project:

- **VEX three-operand form.** `vpcmpeqb ymm1, ymm0, [rdi]` does not destroy `ymm0`, and the memory operand need not be aligned (legacy SSE `pcmpeqb xmm, [mem]` requires 16-byte alignment).
- **Writing an `xmm` register with a VEX instruction zeroes bits 128–255** of the `ymm` register (and beyond). That is why `vpxor xmm3, xmm3, xmm3` clears all of `ymm3`. Legacy SSE instructions leave the upper bits unchanged, which is the source of the transition penalty that `vzeroupper` avoids.
- **Lanes.** Many AVX2 instructions work on two independent 128-bit halves. Horizontal operations therefore start with `vextracti128` to bring the upper half down.
- **The tail.** Every SIMD loop needs a plan for the last `n mod 32` bytes: a scalar loop (here), a masked load (AVX-512), or an overlapping final vector. The test over all lengths 0–1100 at four misalignments is what gives confidence that the tail and the block boundaries are right.

---
## 9. Project: a base64 encoder with BMI2 `pdep`

Base64 turns every 3 input bytes (24 bits) into 4 output characters of 6 bits each, using the alphabet `A–Z a–z 0–9 + /`. The final group is padded with `=`. This encoder reads standard input, writes the encoding without line breaks (like `base64 -w 0`), and is tested against GNU `base64`.

The interesting part is splitting 24 bits into four 6-bit indices. The usual way takes four shifts and four masks. BMI2's **`pdep`** (parallel bit deposit) does it in one instruction: `pdep dst, src, mask` takes the low bits of `src` one by one and deposits them at the positions of the 1 bits in `mask`. With `mask = 0x3F3F3F3F`, the 24 bits are spread into four bytes of 6 bits each:

```
src  (24 bits)  = aaaaaa bbbbbb cccccc dddddd
pdep with mask    00111111 00111111 00111111 00111111
result (bytes)  = [00dddddd] [00cccccc] [00bbbbbb] [00aaaaaa]   (byte 0 ... byte 3)
```

Byte 0 holds the *last* index, so a `bswap` puts them in output order. Loading the 3 input bytes in big-endian order is also a `bswap`: `mov eax, [rsi]` reads 4 bytes little-endian; after `bswap eax` the first byte is the most significant, and `shr eax, 8` drops the fourth byte.

There is a second lesson in this program: **reading full blocks**. The encoder must see the input in multiples of 3 bytes, but `read` on a pipe returns whatever is available. `read_full` calls `read` in a loop until the buffer is full or the input ends.

```asm
// file: b64.S
# b64 : base64-encode stdin to stdout, no line wrapping (like `base64 -w 0`). No libc.
    .intel_syntax noprefix
    .equ    SYS_read, 0
    .equ    SYS_write, 1
    .equ    SYS_exit_group, 231
    .equ    INSZ, 3 * 16384             # a multiple of 3
    .equ    OUTSZ, 4 * 16384 + 8

    .section .rodata
alphabet:
    .ascii  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"

    .bss
    .balign 64
inbuf:  .skip   INSZ + 4                # + slack: we load 4 bytes for every 3
outbuf: .skip   OUTSZ

    .text
    .global _start
# r12 = bytes in inbuf, r13 = alphabet, r14d = pdep mask, rbp = output position
_start:
    lea     r13, [rip + alphabet]
    mov     r14d, 0x3F3F3F3F
.Lblock:
    lea     rdi, [rip + inbuf]
    mov     esi, INSZ
    call    read_full
    mov     r12, rax
    lea     rbp, [rip + outbuf]
    lea     rsi, [rip + inbuf]
    lea     r15, [rsi + r12]            # end of input data
.Lgroup:
    mov     rax, r15
    sub     rax, rsi
    cmp     rax, 3
    jb      .Ltail
    call    encode3
    add     rsi, 3
    jmp     .Lgroup
.Ltail:                                 # 0, 1 or 2 bytes left
    test    rax, rax
    jz      .Lwrite
    mov     ecx, eax                    # remember 1 or 2
    mov     word ptr [rsi + rax], 0     # zero the bytes after the data
    mov     byte ptr [rsi + 2], 0       # (covers both cases)
    cmp     ecx, 2
    je      1f
    mov     byte ptr [rsi + 1], 0
1:  call    encode3
    mov     byte ptr [rbp - 1], '='     # 2 bytes in: one '='
    cmp     ecx, 1
    jne     .Lwrite
    mov     byte ptr [rbp - 2], '='     # 1 byte in: two '='
.Lwrite:
    call    flush
    cmp     r12, INSZ
    je      .Lblock                     # a full block: there may be more input
    xor     edi, edi
    mov     eax, SYS_exit_group
    syscall

# encode3: encode the 3 bytes at [rsi] into 4 characters at [rbp]; rbp += 4.
# Preserves rsi and rcx.
encode3:
    mov     eax, [rsi]                  # bytes b0 b1 b2 x (little-endian load)
    bswap   eax                         # eax = b0:b1:b2:x
    shr     eax, 8                      # eax = 24-bit big-endian group
    pdep    eax, eax, r14d              # four 6-bit indices, last one in byte 0
    bswap   eax                         # first index in byte 0
    .rept   4
    movzx   edx, al
    movzx   edx, byte ptr [r13 + rdx]   # index -> character
    mov     [rbp], dl
    inc     rbp
    shr     eax, 8
    .endr
    ret

# read_full(rdi = buf, rsi = size) -> rax = bytes read; < size only at end of input
read_full:
    push    rbx
    push    r12
    push    r13
    mov     rbx, rdi
    mov     r12, rsi
    xor     r13d, r13d                  # total so far
1:  mov     rdx, r12
    sub     rdx, r13                    # still wanted
    jz      2f
    xor     edi, edi
    lea     rsi, [rbx + r13]
    mov     eax, SYS_read
    syscall
    test    rax, rax
    jle     2f                          # end of input (or error)
    add     r13, rax
    jmp     1b
2:  mov     rax, r13
    pop     r13
    pop     r12
    pop     rbx
    ret

# flush: write(1, outbuf, rbp - outbuf)
flush:
    lea     rsi, [rip + outbuf]
    mov     rdx, rbp
    sub     rdx, rsi
    jz      1f
    mov     edi, 1
    mov     eax, SYS_write
    syscall
1:  ret
    .section .note.GNU-stack, "", @progbits
```

```console
$ gcc -nostdlib -static b64.S -o b64
$ printf 'Man' | ./b64; echo
TWFu
$ for s in '' f fo foo foob fooba foobar; do printf '%-7s -> %s\n' "\"$s\"" "$(printf '%s' "$s" | ./b64)"; done
""      -> 
"f"     -> Zg==
"fo"    -> Zm8=
"foo"   -> Zm9v
"foob"  -> Zm9vYg==
"fooba" -> Zm9vYmE=
"foobar" -> Zm9vYmFy
$ for n in 0 1 2 3 4 5 100 49151 49152 49153 98304 1000001; do head -c $n /dev/urandom > r.bin; ./b64 < r.bin > a.txt; base64 -w 0 < r.bin > b.txt; cmp -s a.txt b.txt || echo "size $n differs"; done; echo done
done
$ head -c 1000000 /dev/urandom > r.bin; cat r.bin | (dd bs=1000 status=none) | ./b64 | base64 -d | cmp - r.bin && echo round trip through a pipe OK
round trip through a pipe OK
$ rm r.bin a.txt b.txt
```

The `foobar` strings are the test vectors from RFC 4648, section 10. The size list tests the boundaries around the 49,152-byte block, and the `dd bs=1000` pipe delivers the input in small pieces, which would break an encoder that assumed one `read` fills the buffer.

`pdep` belongs to BMI2 (Intel since Haswell, AMD since Excavator). On AMD Zen 1 and Zen 2 it is microcoded and very slow (AMD fixed this in Zen 3), so portable high-performance code checks the CPU model before choosing it, or uses shifts and masks. The SIMD base64 encoders in real libraries use `pshufb`/`vpshufb` lookups and process 12 or 24 input bytes per step; see [guide 04](04-floating-point-and-simd.md) for shuffles.

---

## 10. Project: CRC32C in software and with the SSE4.2 `crc32` instruction

SSE4.2 added an instruction that computes CRC-32C, the *Castagnoli* CRC used by iSCSI, ext4 metadata, Btrfs, SCTP and many storage formats. (It is **not** the CRC-32 of zlib, gzip and PNG, which uses another polynomial.) This project computes the same CRC twice:

- in software, one bit at a time, with the reflected polynomial `0x82F63B78`;
- with `crc32 rax, qword ptr [rsi]`, 8 bytes per instruction, then `crc32 eax, byte ptr [rsi]` for the last bytes.

Both use the common convention: start with `~crc`, end with `~crc`, so the initial `crc` argument is 0 and calls can be chained over pieces of a buffer.

```asm
// file: crc32c.S
    .intel_syntax noprefix
    .text

# uint32_t crc32c_sw(uint32_t crc, const void *p, size_t n)   -- bitwise
    .global crc32c_sw
crc32c_sw:
    mov     eax, edi
    not     eax
    test    rdx, rdx
    jz      3f
1:  xor     al, [rsi]                   # bring in the next byte
    inc     rsi
    mov     ecx, 8
2:  mov     r8d, eax
    shr     eax, 1
    and     r8d, 1                      # the bit shifted out
    neg     r8d                         # 0 -> 0, 1 -> 0xFFFFFFFF
    and     r8d, 0x82F63B78
    xor     eax, r8d                    # if the bit was 1: crc ^= poly
    dec     ecx
    jnz     2b
    dec     rdx
    jnz     1b
3:  not     eax
    ret

# uint32_t crc32c_hw(uint32_t crc, const void *p, size_t n)   -- SSE4.2
    .global crc32c_hw
crc32c_hw:
    mov     eax, edi
    not     eax
    cmp     rdx, 8
    jb      2f
1:  crc32   rax, qword ptr [rsi]        # 8 bytes per instruction
    add     rsi, 8
    sub     rdx, 8
    cmp     rdx, 8
    jae     1b
2:  test    rdx, rdx
    jz      4f
3:  crc32   eax, byte ptr [rsi]         # remaining 0..7 bytes
    inc     rsi
    dec     rdx
    jnz     3b
4:  not     eax
    ret
    .section .note.GNU-stack, "", @progbits
```

```c
// file: crc32c_main.c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <time.h>

uint32_t crc32c_sw(uint32_t, const void *, size_t);
uint32_t crc32c_hw(uint32_t, const void *, size_t);

static double now(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec + ts.tv_nsec * 1e-9;
}

int main(void) {
    if (!__builtin_cpu_supports("sse4.2")) { puts("no SSE4.2"); return 1; }
    const char *check = "123456789";
    printf("crc32c(\"123456789\"): sw %08x, hw %08x (expected e3069283)\n",
           crc32c_sw(0, check, 9), crc32c_hw(0, check, 9));
    printf("crc32c(\"\"): %08x\n", crc32c_hw(0, "", 0));

    /* the four 32-byte examples of RFC 3720, appendix B.4 */
    unsigned char t[4][32];
    for (int i = 0; i < 32; i++) {
        t[0][i] = 0; t[1][i] = 0xFF; t[2][i] = i; t[3][i] = 31 - i;
    }
    printf("RFC 3720 B.4:");
    for (int k = 0; k < 4; k++) printf(" %08x", crc32c_hw(0, t[k], 32));
    printf("\n");

    enum { N = 1 << 20 };
    unsigned char *buf = malloc(N);
    for (size_t i = 0; i < N; i++) buf[i] = (unsigned char)(i * 7 + (i >> 9));
    int bad = 0;
    for (size_t n = 0; n < 300; n++)
        bad += crc32c_sw(0, buf + 3, n) != crc32c_hw(0, buf + 3, n);
    uint32_t whole = crc32c_hw(0, buf, N);
    uint32_t parts = crc32c_hw(crc32c_hw(0, buf, 12345), buf + 12345, N - 12345);
    printf("sw == hw for lengths 0..299: %s\n", bad ? "NO" : "yes");
    printf("chained == whole: %s\n", whole == parts ? "yes" : "no");

    double t0 = now(); uint32_t a = crc32c_sw(0, buf, N);
    double t1 = now(); uint32_t b = crc32c_hw(0, buf, N);
    double t2 = now();
    printf("1 MiB: sw %08x in %.2f ms, hw %08x in %.3f ms\n", a, (t1 - t0) * 1e3, b, (t2 - t1) * 1e3);
    free(buf);
    return 0;
}
```

```console
$ gcc -O2 crc32c_main.c crc32c.S -o crc32c && ./crc32c
crc32c("123456789"): sw e3069283, hw e3069283 (expected e3069283)
crc32c(""): 00000000
RFC 3720 B.4: 8a9136aa 62a8ab43 46dd794e 113fdb5c
sw == hw for lengths 0..299: yes
chained == whole: yes
1 MiB: sw <any> in <any> ms, hw <any> in <any> ms
```

`0xE3069283` is the published "check" value of CRC-32C (the CRC of the ASCII string `123456789`, listed as CRC-32/ISCSI in CRC catalogues). RFC 3720 (iSCSI), appendix B.4, gives four more examples on 32-byte buffers (zeros, ones, incrementing and decrementing bytes); the RFC lists the CRC bytes in transmission order, least significant byte first, so its `aa 36 91 8a` is our `8a9136aa`. The software version does 8 dependent shift/xor steps per byte; the hardware version does 8 bytes per instruction. Five runs on this (busy) machine gave 57–88 ms for the software loop and typically 0.21–0.23 ms for the hardware version: about **300 times faster**. (One run took 4.3 ms for the hardware loop: the process was preempted in the middle of the measurement, a reminder to repeat timings.)

The `crc32` instruction has a latency of 3 cycles but a throughput of one per cycle on Intel cores, so the single dependency chain above runs at about one third of the possible speed. Fast implementations (the Linux kernel's, Intel's ISA-L) split the buffer into three streams, run three independent `crc32` chains, and combine the results with carry-less multiplication (`pclmulqdq`).

---
## 11. Exercises

Try each exercise before reading its solution in [section 12](#12-solutions). Write every function in GAS Intel syntax as a System V function callable from C. One test program, `exercises_main.c`, checks all solutions. Exercises 11.1 to 11.8 and 11.10 to 11.13 are the same problems as section 32 of the [ARM64 guide](../arm64-assembly-guide.md), so you can compare solutions.

### 11.1 Population count without `popcnt`

Write `unsigned popcount(uint64_t x)` using only general-purpose instructions and no `popcnt`. *Hint:* `x & (x - 1)` clears the lowest set bit.

### 11.2 Power of two

Write `int is_pow2(uint64_t x)`, branch-free. It returns 1 for 1, 2, 4, … and 0 for 0 and all other values.

### 11.3 Greatest common divisor

Write `uint64_t gcd(uint64_t a, uint64_t b)` with Euclid's algorithm, using `div` for the remainder. `gcd(a, 0)` is `a`. Make sure the function never divides by zero.

### 11.4 Find a character

Write `char *my_strchr(const char *s, int c)`, returning a pointer to the first `c` or NULL. Searching for `'\0'` must return a pointer to the terminator.

### 11.5 Parse a signed integer

Write `long my_atol(const char *s)`. It skips leading spaces, accepts an optional `+` or `-`, and stops at the first non-digit.

### 11.6 Absolute difference

Write `uint64_t absdiff(int64_t a, int64_t b)`, branch-free, correct even for `absdiff(INT64_MIN, INT64_MAX)`.

### 11.7 Full 64×64 → 128-bit multiply

Write `unsigned __int128 mul128(uint64_t a, uint64_t b)`. *Hint:* find out in which registers the ABI returns an `__int128`.

### 11.8 Count vowels with a bitmask

Write `size_t count_vowels(const char *s)` for ASCII `aeiouAEIOU`, without a chain of comparisons. *Hint:* `or` with `0x20` lowercases a letter; `bt` tests one bit of a mask and puts it in CF; `adc reg, 0` adds CF.

### 11.9 Clamp an array with SSE4.1

Write `void clamp_i32(int32_t *a, size_t n, int32_t lo, int32_t hi)`, where `n` is a multiple of 4, with `pmaxsd`/`pminsd`.

### 11.10 Reverse the bits of a 64-bit value

Write `uint64_t bitrev64(uint64_t x)`: bit 0 becomes bit 63 and so on. ARM64 has `rbit` for this; x86-64 has no such instruction. *Hint:* `bswap`, then swap nibbles, bit pairs and single bits with masks.

### 11.11 Saturating addition

Write `int64_t sat_add(int64_t a, int64_t b)`: `a + b`, but `INT64_MAX` or `INT64_MIN` instead of wrapping around. Branch-free, with `cmovo`.

### 11.12 Find the bug: the caller's register

This function is called from C and sometimes corrupts the caller's state. Why? Fix it.

```asm
# long twice_strlen(const char *s) { return 2 * strlen(s); }
twice_strlen_bad:
    sub     rsp, 8              # align the stack for the call
    call    strlen
    mov     rbx, 2
    imul    rax, rbx
    add     rsp, 8
    ret
```

### 11.13 Find the bug: the crash inside `printf`

This `main` crashes inside `printf`. It loads `xmm0` correctly and sets `al` to 1 for the variadic call. What is wrong?

```asm
// file: badprintf.S
    .intel_syntax noprefix
    .section .rodata
fmt:    .asciz  "pi is about %.2f\n"
pi:     .double 3.14159
    .text
    .global main
main:
    movsd   xmm0, [rip + pi]
    lea     rdi, [rip + fmt]
    mov     eax, 1              # one vector register used by the variadic arguments
    call    printf
    xor     eax, eax
    ret
    .section .note.GNU-stack, "", @progbits
```

```console
$ gcc badprintf.S -o badprintf && ulimit -c 0 && ./badprintf; echo "exit status: $?"
<any>Segmentation fault<any>
exit status: 139
$ gdb -q -batch -ex run -ex 'x/i $pc' -ex 'p/x $rsp' ./badprintf 2>&1 | grep -E 'SIGSEGV|=>|^\$1'
Program received signal SIGSEGV, Segmentation fault.
=> <any> <printf+<any>>:	movaps %xmm0,0x50(%rsp)
$1 = <any>8
```

### 11.14 Three-way partition

The quicksort of [section 4](#4-project-quicksort-and-binary-search-checked-against-qsort) is quadratic on arrays with many equal values. Write `void quicksort3(long *a, long lo, long hi)` with Dijkstra's three-way partition: one pass splits the range into `< pivot`, `== pivot` and `> pivot`, and only the outer parts are sorted further. Compare the times on an array of 20,000 equal values.

---

## 12. Solutions

```asm
// file: exercises.S
    .intel_syntax noprefix
    .text
    .global popcount, is_pow2, gcd, my_strchr, my_atol, absdiff, mul128
    .global count_vowels, clamp_i32, bitrev64, sat_add
    .global twice_strlen_bad, twice_strlen_fixed, call_with_rbx, quicksort3

# 11.1 -- Kernighan's loop: one iteration per set bit
popcount:
    xor     eax, eax
    test    rdi, rdi
    jz      2f
1:  lea     rcx, [rdi - 1]
    inc     eax
    and     rdi, rcx                    # clear the lowest set bit; sets ZF
    jnz     1b
2:  ret

# 11.2 -- x != 0 && (x & (x - 1)) == 0
is_pow2:
    lea     rax, [rdi - 1]
    test    rax, rdi                    # ZF = ((x-1) & x) == 0
    sete    al
    test    rdi, rdi
    setne   cl
    and     al, cl
    movzx   eax, al
    ret
    # with POPCNT: popcnt rax, rdi / cmp rax, 1 / sete al / movzx eax, al

# 11.3 -- Euclid: (a, b) -> (b, a mod b) until b == 0
gcd:
    mov     rax, rdi
    test    rsi, rsi
    jz      2f                          # never divide by zero
1:  xor     edx, edx                    # rdx:rax = a
    div     rsi                         # rdx = a mod b
    mov     rax, rsi
    mov     rsi, rdx
    test    rsi, rsi
    jnz     1b
2:  ret

# 11.4 -- compare first, then check for the end: finds '\0' too
my_strchr:
1:  movzx   eax, byte ptr [rdi]
    cmp     al, sil                     # c is converted to char, as in C
    je      2f
    inc     rdi
    test    al, al
    jnz     1b
    xor     eax, eax                    # NULL
    ret
2:  mov     rax, rdi
    ret

# 11.5
my_atol:
    xor     eax, eax
1:  movzx   ecx, byte ptr [rdi]
    cmp     ecx, ' '
    jne     2f
    inc     rdi
    jmp     1b
2:  xor     r8d, r8d                    # r8d = 1 if negative
    cmp     ecx, '-'
    jne     3f
    mov     r8d, 1
    inc     rdi
    jmp     4f
3:  cmp     ecx, '+'
    jne     4f
    inc     rdi
4:  movzx   ecx, byte ptr [rdi]
    sub     ecx, '0'
    cmp     ecx, 9
    ja      5f
    imul    rax, rax, 10
    add     rax, rcx
    inc     rdi
    jmp     4b
5:  mov     rdx, rax
    neg     rdx
    test    r8d, r8d
    cmovnz  rax, rdx
    ret

# 11.6 -- compute both differences, pick one with a signed comparison
absdiff:
    mov     rax, rdi
    sub     rax, rsi                    # a - b (wraps, which is fine)
    mov     rdx, rsi
    sub     rdx, rdi                    # b - a
    cmp     rdi, rsi
    cmovl   rax, rdx                    # a < b (signed): use b - a
    ret

# 11.7 -- an __int128 is returned in rdx:rax, exactly what mul produces
mul128:
    mov     rax, rdi
    mul     rsi
    ret

# 11.8 -- bit k of the mask is set if 'a'+k is a vowel: a e i o u = bits 0 4 8 14 20
count_vowels:
    xor     eax, eax
    mov     edx, (1 << 0) | (1 << 4) | (1 << 8) | (1 << 14) | (1 << 20)
1:  movzx   ecx, byte ptr [rdi]
    test    ecx, ecx
    jz      2f
    inc     rdi
    or      ecx, 0x20                   # lowercase (letters only; others are filtered next)
    sub     ecx, 'a'
    cmp     ecx, 25
    ja      1b                          # not a letter: bt would wrap the index mod 32!
    bt      edx, ecx                    # CF = bit ecx of the mask
    adc     rax, 0                      # count += CF
    jmp     1b
2:  ret

# 11.9 -- SSE4.1, 4 lanes at a time
clamp_i32:
    movd    xmm1, edx
    pshufd  xmm1, xmm1, 0               # lo in all 4 lanes
    movd    xmm2, ecx
    pshufd  xmm2, xmm2, 0               # hi in all 4 lanes
    shr     rsi, 2
    jz      2f
1:  movdqu  xmm0, [rdi]
    pmaxsd  xmm0, xmm1
    pminsd  xmm0, xmm2
    movdqu  [rdi], xmm0
    add     rdi, 16
    dec     rsi
    jnz     1b
2:  ret

# 11.10 -- reverse bytes, then nibbles, pairs and bits inside each byte
    .macro  swapbits shift, mask
    mov     rcx, \mask
    mov     rdx, rax
    shr     rdx, \shift
    and     rdx, rcx                    # high group moved down
    and     rax, rcx
    shl     rax, \shift                 # low group moved up
    or      rax, rdx
    .endm
bitrev64:
    mov     rax, rdi
    bswap   rax
    swapbits 4, 0x0F0F0F0F0F0F0F0F
    swapbits 2, 0x3333333333333333
    swapbits 1, 0x5555555555555555
    ret

# 11.11 -- overflow is only possible when a and b have the same sign,
# and then the saturated value depends on the sign of a
sat_add:
    mov     rdx, 0x7FFFFFFFFFFFFFFF
    mov     rcx, rdi
    sar     rcx, 63                     # 0 if a >= 0, -1 if a < 0
    xor     rdx, rcx                    # INT64_MAX or INT64_MIN
    mov     rax, rdi
    add     rax, rsi                    # OF = signed overflow
    cmovo   rax, rdx
    ret

# 11.12 -- the bug: rbx is callee-saved, so the function must preserve it
twice_strlen_bad:
    sub     rsp, 8
    call    strlen
    mov     rbx, 2                      # destroys the caller's rbx
    imul    rax, rbx
    add     rsp, 8
    ret

twice_strlen_fixed:
    push    rbx                         # saves rbx AND aligns the stack (8 + 8 = 16)
    call    strlen
    mov     rbx, 2
    imul    rax, rbx
    pop     rbx
    ret
    # simplest fix of all: use a scratch register, or just "add rax, rax"

# test helper: long call_with_rbx(long (*f)(const char *), const char *s)
# sets rbx = 12345, calls f(s), and returns the value of rbx afterwards
call_with_rbx:
    push    rbx
    mov     rax, rdi
    mov     rdi, rsi
    mov     ebx, 12345
    call    rax
    mov     rax, rbx
    pop     rbx
    ret

# 11.14 -- Dijkstra's three-way partition
# rbx = a, r12 = lo, r13 = hi, r14 = lt, r15 = gt, rcx = i, r8 = pivot
quicksort3:
    push    rbx
    push    r12
    push    r13
    push    r14
    push    r15                         # 5 pushes + return address = 48: aligned
    mov     rbx, rdi
    mov     r12, rsi
    mov     r13, rdx
.Ltop3:
    cmp     r12, r13
    jge     .Lout3
    mov     rax, r13
    sub     rax, r12
    sar     rax, 1
    add     rax, r12
    mov     r8, [rbx + rax*8]           # pivot = middle element
    mov     r14, r12                    # lt
    mov     rcx, r12                    # i
    mov     r15, r13                    # gt
1:  cmp     rcx, r15
    jg      4f
    mov     rax, [rbx + rcx*8]
    cmp     rax, r8
    jl      2f
    jg      3f
    inc     rcx                         # equal: leave it in the middle
    jmp     1b
2:  mov     rdx, [rbx + r14*8]          # smaller: swap a[lt], a[i]; lt++, i++
    mov     [rbx + r14*8], rax
    mov     [rbx + rcx*8], rdx
    inc     r14
    inc     rcx
    jmp     1b
3:  mov     rdx, [rbx + r15*8]          # larger: swap a[i], a[gt]; gt--
    mov     [rbx + r15*8], rax
    mov     [rbx + rcx*8], rdx
    dec     r15
    jmp     1b
4:  mov     rax, r14                    # left = [lo, lt-1], right = [gt+1, hi]
    sub     rax, r12
    mov     rdx, r13
    sub     rdx, r15
    cmp     rax, rdx
    jg      5f
    mov     rdi, rbx                    # recurse on the smaller side, loop on the other
    mov     rsi, r12
    lea     rdx, [r14 - 1]
    call    quicksort3
    lea     r12, [r15 + 1]
    jmp     .Ltop3
5:  mov     rdi, rbx
    lea     rsi, [r15 + 1]
    mov     rdx, r13
    call    quicksort3
    lea     r13, [r14 - 1]
    jmp     .Ltop3
.Lout3:
    pop     r15
    pop     r14
    pop     r13
    pop     r12
    pop     rbx
    ret
    .section .note.GNU-stack, "", @progbits
```

The fixed `main` for 11.13 only needs to realign the stack:

```asm
// file: goodprintf.S
    .intel_syntax noprefix
    .section .rodata
fmt:    .asciz  "pi is about %.2f\n"
pi:     .double 3.14159
    .text
    .global main
main:
    sub     rsp, 8                      # rsp was 16k + 8 at entry: make it 16k
    movsd   xmm0, [rip + pi]
    lea     rdi, [rip + fmt]
    mov     eax, 1
    call    printf
    xor     eax, eax
    add     rsp, 8
    ret
    .section .note.GNU-stack, "", @progbits
```

```c
// file: exercises_main.c
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

unsigned popcount(uint64_t);
int is_pow2(uint64_t);
uint64_t gcd(uint64_t, uint64_t);
char *my_strchr(const char *, int);
long my_atol(const char *);
uint64_t absdiff(int64_t, int64_t);
unsigned __int128 mul128(uint64_t, uint64_t);
size_t count_vowels(const char *);
void clamp_i32(int32_t *, size_t, int32_t, int32_t);
uint64_t bitrev64(uint64_t);
int64_t sat_add(int64_t, int64_t);
long twice_strlen_bad(const char *), twice_strlen_fixed(const char *);
long call_with_rbx(long (*)(const char *), const char *);
void quicksort3(long *, long, long);
void quicksort(long *, long, long);        /* from section 4 */

static int cmp(const void *a, const void *b) {
    long x = *(const long *)a, y = *(const long *)b;
    return (x > y) - (x < y);
}
static double now(void) {
    struct timespec ts; clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec + ts.tv_nsec * 1e-9;
}

int main(void) {
    printf("11.1  popcount: %u %u %u\n", popcount(0), popcount(0xF0F0), popcount(UINT64_MAX));
    int bad = 0;
    for (uint64_t x = 1, i = 0; i < 1000; i++, x = x * 6364136223846793005ULL + 1)
        bad += popcount(x) != (unsigned)__builtin_popcountll(x);
    printf("      popcount vs __builtin_popcountll on 1000 values: %d mismatches\n", bad);
    printf("11.2  is_pow2: 0->%d 1->%d 2->%d 6->%d 2^63->%d\n",
           is_pow2(0), is_pow2(1), is_pow2(2), is_pow2(6), is_pow2(1ULL << 63));
    printf("11.3  gcd: %llu %llu %llu %llu\n", (unsigned long long)gcd(48, 18),
           (unsigned long long)gcd(17, 5), (unsigned long long)gcd(0, 7), (unsigned long long)gcd(7, 0));
    const char *s = "hello, world";
    printf("11.4  strchr: 'w' at %td, 'z' %s, '\\0' at %td\n",
           my_strchr(s, 'w') - s, my_strchr(s, 'z') ? "found" : "NULL", my_strchr(s, 0) - s);
    printf("11.5  atol: %ld %ld %ld %ld\n", my_atol("  42"), my_atol("-17x"), my_atol("+9"), my_atol("abc"));
    printf("11.6  absdiff: %llu %llu\n", (unsigned long long)absdiff(3, 10),
           (unsigned long long)absdiff(INT64_MIN, INT64_MAX));
    unsigned __int128 p = mul128(UINT64_MAX, UINT64_MAX);
    printf("11.7  mul128: hi=%016llx lo=%016llx\n", (unsigned long long)(p >> 64), (unsigned long long)p);
    printf("11.8  vowels: %zu %zu %zu\n", count_vowels("Hello World"),
           count_vowels("AEIOUaeiou"), count_vowels("rhythm [`{@} 123"));
    int32_t v[8] = {-100, -5, 0, 5, 50, 99, 100, 1000};
    clamp_i32(v, 8, -10, 99);
    printf("11.9  clamp:");
    for (int i = 0; i < 8; i++) printf(" %d", v[i]);
    printf("\n11.10 bitrev64: %016llx %016llx\n", (unsigned long long)bitrev64(1),
           (unsigned long long)bitrev64(0x00000000000000F1ULL));
    printf("11.11 sat_add: %lld %lld %lld\n", (long long)sat_add(INT64_MAX, 1),
           (long long)sat_add(INT64_MIN, -1), (long long)sat_add(-5, 3));
    /* never call twice_strlen_bad directly from C: see the notes */
    printf("11.12 rbx after bad: %ld, after fixed: %ld, twice_strlen_fixed(\"abcd\") = %ld\n",
           call_with_rbx(twice_strlen_bad, "abc"), call_with_rbx(twice_strlen_fixed, "abc"),
           twice_strlen_fixed("abcd"));

    enum { N = 20000 };
    static long a[N], b[N];
    unsigned long seed = 99;
    for (int i = 0; i < N; i++) {
        seed = seed * 6364136223846793005UL + 1442695040888963407UL;
        a[i] = (long)(seed >> 33) % 10;                   /* only 10 distinct values */
    }
    memcpy(b, a, sizeof a);
    quicksort3(a, 0, N - 1);
    qsort(b, N, sizeof b[0], cmp);
    printf("11.14 quicksort3 matches qsort: %s\n", memcmp(a, b, sizeof a) ? "NO" : "yes");
    for (int i = 0; i < N; i++) a[i] = b[i] = 7;
    double t0 = now(); quicksort(a, 0, N - 1);
    double t1 = now(); quicksort3(b, 0, N - 1);
    double t2 = now();
    printf("      20000 equal values: quicksort %.1f ms, quicksort3 %.3f ms\n",
           (t1 - t0) * 1e3, (t2 - t1) * 1e3);
    return 0;
}
```

```console
$ gcc -O2 exercises_main.c exercises.S quicksort.S -o exercises && ./exercises
11.1  popcount: 0 8 64
      popcount vs __builtin_popcountll on 1000 values: 0 mismatches
11.2  is_pow2: 0->0 1->1 2->1 6->0 2^63->1
11.3  gcd: 6 1 7 7
11.4  strchr: 'w' at 7, 'z' NULL, '\0' at 12
11.5  atol: 42 -17 9 0
11.6  absdiff: 7 18446744073709551615
11.7  mul128: hi=fffffffffffffffe lo=0000000000000001
11.8  vowels: 3 10 0
11.9  clamp: -10 -5 0 5 50 99 99 99
11.10 bitrev64: 8000000000000000 8f00000000000000
11.11 sat_add: 9223372036854775807 -9223372036854775808 -2
11.12 rbx after bad: 2, after fixed: 12345, twice_strlen_fixed("abcd") = 8
11.14 quicksort3 matches qsort: yes
      20000 equal values: quicksort <any> ms, quicksort3 <any> ms
$ gcc goodprintf.S -o goodprintf && ./goodprintf
pi is about 3.14
```

Notes on the solutions:

- **11.1:** with `popcnt` (SSE4.2 era, its own CPUID bit) the whole function is `popcnt rax, rdi`. `and` sets ZF, so the loop needs no separate `test`. Compare the ARM64 solution, which needs a `cbz`/`cbnz` because its `and` does not set flags unless written `ands`.
- **11.2:** BMI1's `blsr rax, rdi` computes `x & (x - 1)` in one instruction and sets ZF from the result and CF when the source is zero.
- **11.3:** `div` raises a divide error (`SIGFPE` on Linux) on division by zero, so the `test rsi, rsi` before the loop matters. [Guide 02](02-instruction-set.md) demonstrates the crash.
- **11.6:** `INT64_MAX - INT64_MIN` overflows as a signed value, but as an unsigned 64-bit result it is exactly 2⁶⁴−1. The signed comparison (`cmovl`) still picks correctly because `cmp` computes the signed relation without overflow problems (it uses SF ≠ OF).
- **11.7:** the System V ABI returns `__int128` in `rdx:rax`, the very registers `mul` writes. Three instructions, no tricks.
- **11.8:** `bt` with a *register* bit index takes the index modulo the operand size (32 here). Without the `cmp ecx, 25 / ja` filter, characters such as `` ` `` (index −1 = 31 mod 32) or `{` (26) would test unrelated bits. With a *memory* operand, `bt` is even stranger: the index can reach far outside the addressed dword. The test string `"rhythm [`{@} 123"` contains those characters.
- **11.10:** x86-64 has no `rbit`; the three mask-and-shift steps after `bswap` are the standard replacement (GCC and Clang produce similar code for `__builtin_bitreverse64` in Clang). With GFNI (Ice Lake and later, not on this CPU), `gf2p8affineqb` can reverse the bits in every byte in one instruction.
- **11.11:** `cmovo` reads OF, which `add` sets on *signed* overflow. For unsigned saturation use `cmovc` (or `sbb` with an all-ones mask).
- **11.12:** the bad version returns the right length, so ordinary tests pass; only the caller's `rbx` is destroyed. `call_with_rbx` makes it visible: `rbx` came back as 2 instead of 12345. In real programs this bug shows up far away from its cause, often only at higher optimization levels, when the compiler keeps a variable in `rbx`. The first version of this test program demonstrated that by accident: it also called `twice_strlen_bad("abcd")` directly from `main`, and GCC `-O2` kept the base address of an array in `rbx`. The program crashed with a segmentation fault *later*, in the loop that fills the arrays with 7s (`movq $0x7, 0x42b158(%rbx)`), nowhere near the faulty function.
- **11.13:** at the entry of `main`, `rsp` is 8 modulo 16 (the `call` pushed the return address). The ABI requires `rsp` to be a multiple of 16 *at the call instruction*, so `main` must subtract 8 (or push one register) before calling. The GDB output shows `rsp` ending in `8` inside `printf`, and the faulting instruction is `movaps` (aligned move) storing `xmm0` to the stack: glibc's `printf` saves the vector argument registers when `al` is nonzero. That is why the bug often stays invisible until someone prints a `double`.
- **11.14:** on 20,000 equal values the Lomuto quicksort of section 4 needs about 200 million comparisons (n²/2), the three-way version needs one pass (n). One run here took 1391 ms for `quicksort` and 0.034 ms for `quicksort3`. The fix is not a micro-optimization but a change of algorithm, which no amount of assembly tuning can replace.

---
## 13. Quick reference

The tables in this section are for looking things up. Where a table makes a checkable claim (syscall numbers, condition codes, syntax equivalences), a program below it verifies the claim on this machine.

### 13.1 Registers

General-purpose registers, their sub-registers and their roles in the System V ABI ([guide 03](03-functions-abi-and-os.md)):

| 64-bit | 32-bit | 16-bit | 8-bit low | 8-bit high | System V role | Saved by |
|---|---|---|---|---|---|---|
| `rax` | `eax` | `ax` | `al` | `ah` | return value; `al` = vector-register count for variadic calls; syscall number | caller |
| `rbx` | `ebx` | `bx` | `bl` | `bh` | — | **callee** |
| `rcx` | `ecx` | `cx` | `cl` | `ch` | 4th argument; shift count (`cl`); `rep` count; clobbered by `syscall` | caller |
| `rdx` | `edx` | `dx` | `dl` | `dh` | 3rd argument; 2nd return value; high half of `mul`/`div` | caller |
| `rsi` | `esi` | `si` | `sil` | — | 2nd argument; source of string instructions | caller |
| `rdi` | `edi` | `di` | `dil` | — | 1st argument; destination of string instructions | caller |
| `rbp` | `ebp` | `bp` | `bpl` | — | frame pointer (optional) | **callee** |
| `rsp` | `esp` | `sp` | `spl` | — | stack pointer, 16-byte aligned at `call` | **callee** |
| `r8` | `r8d` | `r8w` | `r8b` | — | 5th argument | caller |
| `r9` | `r9d` | `r9w` | `r9b` | — | 6th argument | caller |
| `r10` | `r10d` | `r10w` | `r10b` | — | static chain; 4th **syscall** argument | caller |
| `r11` | `r11d` | `r11w` | `r11b` | — | scratch; clobbered by `syscall` (gets RFLAGS) | caller |
| `r12`–`r15` | `r12d`… | `r12w`… | `r12b`… | — | — | **callee** |

Rules that bite:

- Writing a **32-bit** register zeroes bits 63–32 (`mov eax, 1` clears the top of `rax`). Writing an **8- or 16-bit** register leaves the other bits unchanged.
- `ah`, `bh`, `ch`, `dh` cannot be used in an instruction that needs a REX prefix (one that uses `sil`, `dil`, `bpl`, `spl`, `r8`–`r15` or a 64-bit operand size).
- Other registers: `rip` (instruction pointer, readable only through RIP-relative addressing), `rflags`, segment registers `cs ds es ss` (flat in 64-bit mode) and `fs gs` (bases used for thread-local storage: `fs` in Linux user space), `xmm0`–`xmm15` / `ymm0`–`ymm15` (AVX) / `zmm0`–`zmm31` and `k0`–`k7` (AVX-512), x87 `st0`–`st7`, `mxcsr`.

| Vector register | System V role | Saved by |
|---|---|---|
| `xmm0`–`xmm1` | float/double arguments 1–2 and return values | caller |
| `xmm2`–`xmm7` | float/double arguments 3–8 | caller |
| `xmm8`–`xmm15`, all `ymm`/`zmm` upper parts | scratch | caller |
| `mxcsr` control bits, x87 control word | — | callee |

**RFLAGS** bits you test:

| Bit | Flag | Set when |
|---|---|---|
| 0 | CF carry | unsigned overflow / borrow; bit shifted out; `bt` result |
| 2 | PF parity | low byte of the result has an even number of 1 bits |
| 4 | AF adjust | carry out of bit 3 (BCD only) |
| 6 | ZF zero | result is zero |
| 7 | SF sign | top bit of the result is 1 |
| 10 | DF direction | string instructions go downwards; must be 0 at calls and returns |
| 11 | OF overflow | signed overflow |

### 13.2 Calling conventions summary

| | System V AMD64 (Linux, macOS, BSD) | Windows x64 | Linux syscall |
|---|---|---|---|
| Integer arguments | `rdi rsi rdx rcx r8 r9`, then stack | `rcx rdx r8 r9`, then stack | `rdi rsi rdx r10 r8 r9` |
| FP arguments | `xmm0`–`xmm7` | `xmm0`–`xmm3` (positional: 2nd arg is `rdx` *or* `xmm1`) | — |
| Return | `rax` (+`rdx`), `xmm0` (+`xmm1`) | `rax`, `xmm0` | `rax` (−4095…−1 = `-errno`) |
| Callee-saved | `rbx rbp rsp r12–r15` | `rbx rbp rdi rsi rsp r12–r15 xmm6–xmm15` | everything except `rax rcx r11` |
| Stack at `call` | 16-byte aligned | 16-byte aligned + 32-byte *shadow space* reserved by the caller | — |
| Red zone | 128 bytes below `rsp` | none | — |
| Variadic calls | `al` = number of vector registers used (upper bound) | FP varargs also copied into integer registers | — |
| Number of call | — | — | `rax` = syscall number, instruction `syscall` |

Struct passing and returning, the full Windows rules, and the `syscall` details are in [guide 03](03-functions-abi-and-os.md).

Process entry (`_start`, no libc): `[rsp]` = argc, `[rsp+8]` … = argv pointers, then NULL, then envp pointers, NULL, then the auxiliary vector. `rsp` is 16-byte aligned. `rdx` holds a function pointer to register with `atexit` (or 0).

### 13.3 Instructions by category

| Category | Instructions |
|---|---|
| Move | `mov`, `movabs`, `movzx`, `movsx`, `movsxd`, `xchg`, `cmovCC`, `lea`, `push`, `pop`, `bswap`, `movbe`, `cbw`/`cwde`/`cdqe`, `cwd`/`cdq`/`cqo` |
| Add / subtract | `add`, `adc`, `sub`, `sbb`, `inc`, `dec`, `neg`, `cmp`, `xadd`, ADX: `adcx`, `adox` |
| Multiply / divide | `mul` (unsigned, `rdx:rax`), `imul` (1, 2 and 3 operands), `div`, `idiv` (divide `rdx:rax`), BMI2: `mulx` |
| Logic | `and`, `or`, `xor`, `not`, `test`, BMI1: `andn` |
| Shift / rotate | `shl`/`sal`, `shr`, `sar`, `rol`, `ror`, `rcl`, `rcr`, `shld`, `shrd`, BMI2: `shlx`, `shrx`, `sarx`, `rorx` |
| Bits | `bt`, `bts`, `btr`, `btc`, `bsf`, `bsr`, `popcnt`, `lzcnt`, `tzcnt`, BMI1: `blsi`, `blsr`, `blsmsk`, `bextr`, BMI2: `bzhi`, `pdep`, `pext` |
| Flags | `setCC`, `cmovCC`, `clc`, `stc`, `cmc`, `cld`, `std`, `lahf`, `sahf`, `pushf`, `popf` |
| Branch | `jmp`, `jCC`, `call`, `ret`, `loop` (slow), `jrcxz`, indirect `jmp`/`call` through a register or memory |
| String | `movs`, `stos`, `lods`, `cmps`, `scas` (`b`/`w`/`d`/`q` suffix in both syntaxes) with `rep`, `repe`, `repne` |
| Stack frame | `push`, `pop`, `enter` (slow), `leave` |
| Atomics | `lock` prefix with `add`, `inc`, `xadd`, `cmpxchg`, `cmpxchg16b`, `and`, `or`, `xor`, `bts`…; `xchg` with memory (implicitly locked); fences `mfence`, `lfence`, `sfence` |
| System and misc | `syscall`, `cpuid`, `rdtsc`, `rdtscp`, `rdrand`, `rdseed`, `pause`, `nop` (multi-byte forms), `ud2`, `int3`, `hlt` (kernel), `endbr64` (CET), `xgetbv`, `rdpid`, `crc32` |
| SSE/AVX scalar FP | `movss`/`movsd`, `addss`/`addsd`, `subs?`, `muls?`, `divs?`, `sqrts?`, `mins?`, `maxs?`, `ucomiss`/`ucomisd`, `comis?`, `cvtsi2sd`, `cvttsd2si`, `cvtss2sd`, `roundsd`, FMA `vfmadd231sd`… |
| SSE/AVX packed | moves `movaps`/`movups`/`movdqa`/`movdqu`; float `addps`/`mulpd`…; integer `paddb/w/d/q`, `psub*`, `pmull*`, `pmaxs*`, `pminu*`, `pcmpeq*`, `pcmpgt*`, `pand`/`por`/`pxor`/`pandn`, `psll*`/`psrl*`/`psra*`, shuffles `pshufd`, `pshufb`, `shufps`, `unpck*`, `palignr`, `vperm2i128`, `vpermd`, `vpermq`, broadcast `vbroadcastss`, `vpbroadcast*`, mask extraction `pmovmskb`, `movmskps`, `vptest`, `ptest`, blends `blendvps`, `pblendvb`, `vpblendd`, sums `psadbw`, `phaddd`, `pmaddwd`, `pmaddubsw`, gathers `vpgatherdd`, `vzeroupper` |

### 13.4 Condition codes

The 16 conditions, in their encoding order (the low 4 bits of the `jCC`/`setCC`/`cmovCC` opcodes). After `cmp a, b`, read "a *CC* b":

| CC | Aliases | Flags tested | Meaning after `cmp a, b` | Kind |
|---|---|---|---|---|
| `o` | | OF = 1 | `a − b` overflowed (signed) | overflow |
| `no` | | OF = 0 | no signed overflow | overflow |
| `b` | `c`, `nae` | CF = 1 | a < b | unsigned |
| `ae` | `nc`, `nb` | CF = 0 | a ≥ b | unsigned |
| `e` | `z` | ZF = 1 | a = b | equality |
| `ne` | `nz` | ZF = 0 | a ≠ b | equality |
| `be` | `na` | CF = 1 or ZF = 1 | a ≤ b | unsigned |
| `a` | `nbe` | CF = 0 and ZF = 0 | a > b | unsigned |
| `s` | | SF = 1 | `a − b` is negative | sign |
| `ns` | | SF = 0 | `a − b` is non-negative | sign |
| `p` | `pe` | PF = 1 | even parity; after `ucomis*`: unordered (NaN) | parity |
| `np` | `po` | PF = 0 | odd parity; after `ucomis*`: ordered | parity |
| `l` | `nge` | SF ≠ OF | a < b | signed |
| `ge` | `nl` | SF = OF | a ≥ b | signed |
| `le` | `ng` | ZF = 1 or SF ≠ OF | a ≤ b | signed |
| `g` | `nle` | ZF = 0 and SF = OF | a > b | signed |

Memory aid: **b**elow/**a**bove are unsigned, **l**ess/**g**reater are signed. After `ucomisd` (floating point), use the unsigned conditions (`b`, `a`, `be`, `ae`) and check `p` for NaN. ARM64 equivalents: `b`=`lo`, `ae`=`hs`, `be`=`ls`, `a`=`hi`, `s`=`mi`, `ns`=`pl`, `o`=`vs`, `no`=`vc`, `l`/`ge`/`le`/`g` = `lt`/`ge`/`le`/`gt`. Note that x86's CF after `cmp` is a *borrow*, the opposite of ARM64's C flag after `cmp`, which is why the mnemonics map crosswise.

This program runs `cmp a, b` followed by all 16 `setCC` instructions for a few pairs, so you can see the table in action. `.irp` generates the 16 instruction pairs:

```asm
// file: condcodes.S
    .intel_syntax noprefix
    .text
    .global cond_flags
# void cond_flags(int64_t a, int64_t b, uint8_t out[16]): out[i] = condition i after cmp a, b
cond_flags:
    .set    idx, 0
    .irp    cc, o, no, b, ae, e, ne, be, a, s, ns, p, np, l, ge, le, g
    cmp     rdi, rsi
    set\cc  byte ptr [rdx + idx]
    .set    idx, idx + 1
    .endr
    ret
    .section .note.GNU-stack, "", @progbits
```

```c
// file: condcodes_main.c
#include <stdio.h>
#include <stdint.h>
void cond_flags(int64_t a, int64_t b, uint8_t out[16]);
int main(void) {
    static const char *names[16] = {"o","no","b","ae","e","ne","be","a","s","ns","p","np","l","ge","le","g"};
    int64_t pairs[][2] = {{1, 2}, {2, 1}, {5, 5}, {-1, 1}, {1, -1}, {INT64_MIN, 1}, {INT64_MAX, -1}};
    printf("%-25s", "cmp a, b");
    for (int i = 0; i < 16; i++) printf("%3s", names[i]);
    putchar('\n');
    for (int p = 0; p < 7; p++) {
        uint8_t f[16];
        cond_flags(pairs[p][0], pairs[p][1], f);
        char label[40];
        snprintf(label, sizeof label, "%lld, %lld", (long long)pairs[p][0], (long long)pairs[p][1]);
        printf("%-25s", label);
        for (int i = 0; i < 16; i++) printf("%3s", f[i] ? "1" : ".");
        putchar('\n');
    }
    return 0;
}
```

```console
$ gcc condcodes_main.c condcodes.S -o condcodes && ./condcodes
cmp a, b                   o no  b ae  e ne be  a  s ns  p np  l ge le  g
1, 2                       .  1  1  .  .  1  1  .  1  .  1  .  1  .  1  .
2, 1                       .  1  .  1  .  1  .  1  .  1  .  1  .  1  .  1
5, 5                       .  1  .  1  1  .  1  .  .  1  1  .  .  1  1  .
-1, 1                      .  1  .  1  .  1  .  1  1  .  .  1  1  .  1  .
1, -1                      .  1  1  .  .  1  1  .  .  1  .  1  .  1  .  1
-9223372036854775808, 1    1  .  .  1  .  1  .  1  .  1  1  .  1  .  1  .
9223372036854775807, -1    1  .  1  .  .  1  1  .  1  .  1  .  .  1  .  1
```

Read the rows:

- `-1, 1`: signed, −1 < 1, so `l` and `le` are set. Unsigned, −1 is `0xFFFF…FFFF`, the largest value, so `a` and `ae` are set. The same bits, two different answers: choosing between `jl` and `jb` is choosing the type.
- `-9223372036854775808, 1`: `INT64_MIN − 1` overflows, so `o` is set and the sign flag lies (`ns`: the wrapped result is positive). `l` is still correct because it tests SF ≠ OF, not SF alone. That is why "less than" must never be implemented as "sign of the difference".
- `p` depends only on the low byte of the result `a − b`: `1 − 2 = 0xFF…FF` has 8 one-bits in its low byte (even parity, `p` set).

### 13.5 Addressing modes

The general form is `base + index × scale + displacement`, where base and index are 64-bit registers (index cannot be `rsp`), scale is 1, 2, 4 or 8, and the displacement is a signed 8- or 32-bit constant. Every part is optional.

| Form | GAS Intel | AT&T | NASM |
|---|---|---|---|
| register indirect | `[rbx]` | `(%rbx)` | `[rbx]` |
| base + displacement | `[rbx + 8]` | `8(%rbx)` | `[rbx + 8]` |
| base + index | `[rdi + rsi]` | `(%rdi,%rsi)` | `[rdi + rsi]` |
| base + index × scale + disp | `[rbx + rcx*4 + 16]` | `16(%rbx,%rcx,4)` | `[rbx + rcx*4 + 16]` |
| index × scale + disp (no base) | `[rcx*8 + table]` | `table(,%rcx,8)` | `[rcx*8 + table]` |
| RIP-relative (PIE-safe) | `[rip + var]` | `var(%rip)` | `[rel var]` or `default rel` + `[var]` |
| absolute 32-bit (non-PIE only) | `[var]` with `.intel_syntax`: careful, see [guide 01](01-foundations-and-toolchain.md) | `var` | `[abs var]` or `[var]` without `default rel` |
| absolute 64-bit (`moffs`, only with `al/ax/eax/rax`) | `movabs rax, [0x1122334455667788]` | `movabs 0x1122334455667788, %rax` | `mov rax, [qword 0x1122334455667788]` |
| segment override (TLS) | `fs:[0x28]` | `%fs:0x28` | `[fs:0x28]` |
| size of a memory operand | `byte ptr`, `word ptr`, `dword ptr`, `qword ptr`, `xmmword ptr`, `ymmword ptr` | instruction suffix `b w l q` | `byte`, `word`, `dword`, `qword`, `oword`, `yword` |

`lea` computes the same address expressions without touching memory, which makes it a three-operand add-and-scale: `lea rax, [rdi + rsi*4 + 3]` computes `rdi + 4·rsi + 3` without changing the flags.

### 13.6 Immediates and operand-size facts

| Situation | Rule |
|---|---|
| Most ALU instructions (`add`, `and`, `cmp`, `mov r/m64, imm`) | 8- or 32-bit immediate, **sign-extended** to 64 bits |
| `mov r64, imm64` (`movabs`) | the only instruction with a full 64-bit immediate (10 bytes) |
| `mov r32, imm32` | zero-extends to 64 bits: the shortest way to load a positive constant below 2³² |
| Shifts and rotates | count is an 8-bit immediate or `cl`, masked to 6 bits (64-bit operands) or 5 bits (others) |
| `bt r/m, r` | register bit index taken modulo the operand size; with a memory operand it can address far beyond it |
| `push imm` | 8- or 32-bit, sign-extended, always pushes 8 bytes |
| Two memory operands | never allowed, except string instructions, `push`/`pop [mem]` and `movs` |
| Branch displacements | 8-bit (short, ±127 bytes) or 32-bit (±2 GiB) |
| Instruction length | 1 to 15 bytes |

### 13.7 Linux x86-64 system calls

The numbers below are printed from the kernel headers installed on this machine (`<asm/unistd.h>`, Linux 7.3), so the table cannot drift from reality:

```c
// file: sysnums.c
#include <stdio.h>
#include <asm/unistd.h>          /* the kernel's __NR_* numbers for this architecture */
#define S(n) printf("%3d %-16s%s", __NR_##n, #n, ++k % 4 ? "" : "\n");
int main(void) {
    int k = 0;
    S(read) S(write) S(open) S(close) S(stat) S(fstat) S(lseek) S(mmap)
    S(mprotect) S(munmap) S(brk) S(rt_sigaction) S(rt_sigprocmask) S(rt_sigreturn)
    S(ioctl) S(pread64) S(pwrite64) S(readv) S(writev) S(access) S(pipe)
    S(sched_yield) S(madvise) S(dup) S(dup2) S(nanosleep) S(getpid) S(socket)
    S(connect) S(accept) S(bind) S(listen) S(clone) S(fork) S(vfork) S(execve)
    S(exit) S(wait4) S(kill) S(uname) S(fcntl) S(getcwd) S(chdir) S(mkdir)
    S(rmdir) S(unlink) S(gettimeofday) S(getuid) S(getppid) S(arch_prctl)
    S(gettid) S(futex) S(set_tid_address) S(clock_gettime) S(clock_nanosleep)
    S(exit_group) S(openat) S(newfstatat) S(pipe2) S(prlimit64) S(getrandom)
    S(memfd_create) S(statx) S(rseq) S(io_uring_setup) S(clone3) S(close_range)
    S(map_shadow_stack) S(mseal)
    if (k % 4) putchar('\n');
    return 0;
}
```

```console
$ gcc sysnums.c -o sysnums && ./sysnums
  0 read              1 write             2 open              3 close
  4 stat              5 fstat             8 lseek             9 mmap
 10 mprotect         11 munmap           12 brk              13 rt_sigaction
 14 rt_sigprocmask   15 rt_sigreturn     16 ioctl            17 pread64
 18 pwrite64         19 readv            20 writev           21 access
 22 pipe             24 sched_yield      28 madvise          32 dup
 33 dup2             35 nanosleep        39 getpid           41 socket
 42 connect          43 accept           49 bind             50 listen
 56 clone            57 fork             58 vfork            59 execve
 60 exit             61 wait4            62 kill             63 uname
 72 fcntl            79 getcwd           80 chdir            83 mkdir
 84 rmdir            87 unlink           96 gettimeofday    102 getuid
110 getppid         158 arch_prctl      186 gettid          202 futex
218 set_tid_address 228 clock_gettime   230 clock_nanosleep 231 exit_group
257 openat          262 newfstatat      293 pipe2           302 prlimit64
318 getrandom       319 memfd_create    332 statx           334 rseq
425 io_uring_setup  435 clone3          436 close_range     453 map_shadow_stack
462 mseal
```

The ones you will use most, with their arguments (`rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`):

| `rax` | Name | Arguments | Returns |
|---|---|---|---|
| 0 | `read` | fd, buf, count | bytes read, 0 at end of file |
| 1 | `write` | fd, buf, count | bytes written (may be fewer) |
| 2 | `open` | path, flags, mode | fd |
| 3 | `close` | fd | 0 |
| 5 | `fstat` | fd, struct stat * | 0 |
| 8 | `lseek` | fd, offset, whence | new offset |
| 9 | `mmap` | addr, length, prot, flags (**`r10`**), fd, offset | address |
| 10 | `mprotect` | addr, length, prot | 0 |
| 11 | `munmap` | addr, length | 0 |
| 12 | `brk` | new end (0 = query) | current end |
| 13 | `rt_sigaction` | sig, act, oldact, sigsetsize (8) | 0 |
| 39 | `getpid` | — | pid |
| 56 / 57 / 435 | `clone` / `fork` / `clone3` | see man pages | child pid / 0 in child |
| 59 | `execve` | path, argv, envp | does not return on success |
| 60 | `exit` | status | ends the thread |
| 61 | `wait4` | pid, &status, options, rusage | pid |
| 158 | `arch_prctl` | code (`ARCH_SET_FS` = 0x1002…), addr | 0 |
| 202 | `futex` | addr, op, val, timeout, addr2, val3 | depends on op |
| 228 | `clock_gettime` | clock id, struct timespec * | 0 |
| 231 | `exit_group` | status | ends the process |
| 257 | `openat` | dirfd (`AT_FDCWD` = −100), path, flags, mode | fd |
| 318 | `getrandom` | buf, count, flags | bytes |

Error convention: a return value between −4095 and −1 is `-errno` (for example −2 = `ENOENT`, −9 = `EBADF`, −13 = `EACCES`, −14 = `EFAULT`). `syscall` overwrites `rcx` (return address) and `r11` (saved RFLAGS). The numbers are **different** on 32-bit x86 (`int 0x80`: write = 4, exit = 1) and on ARM64 (write = 64, exit = 93), see [guide 03](03-functions-abi-and-os.md).

### 13.8 GAS and NASM directives

| Purpose | GAS | NASM |
|---|---|---|
| syntax | `.intel_syntax noprefix` / `.att_syntax` | always Intel-like; `bits 64` |
| RIP-relative by default | write `[rip + x]` | `default rel` |
| code / data / read-only / zero sections | `.text`, `.data`, `.section .rodata`, `.bss` | `section .text`, `.data`, `.rodata`, `.bss` |
| non-executable stack note | `.section .note.GNU-stack,"",@progbits` | `section .note.GNU-stack noalloc noexec nowrite progbits` |
| bytes / 16 / 32 / 64-bit data | `.byte`, `.word` (`.short`), `.long` (`.int`), `.quad` | `db`, `dw`, `dd`, `dq` |
| floating-point data | `.float`, `.double` | `dd 1.5`, `dq 1.5` |
| string without / with NUL | `.ascii "s"`, `.asciz "s"` (`.string`) | `db "s"`, `db "s", 0` |
| reserve zeroed space | `.skip n` (`.space n`), `.zero n` | `resb n`, `resq n` (in `.bss`), `times n db 0` |
| alignment | `.balign 16`, `.p2align 4` | `align 16` (code: fills with NOPs), `alignb 16` (bss) |
| constant | `.equ X, 5`, `.set X, 5`, `X = 5` | `X equ 5`, `%define X 5`, `%assign X 5` |
| current location / section start | `.` | `$` / `$$` |
| length of a string | `.equ len, . - msg` | `len equ $ - msg` |
| export / import | `.global f` (`.globl`); undefined symbols are imported automatically | `global f`; `extern f` |
| symbol type and size | `.type f, @function`, `.size f, . - f` | `global f:function (f.end - f)` |
| local labels | `.Lname` (not in the symbol table), `1:` with `1b`/`1f` | `.name` (attached to the previous label), `%%name` in macros |
| macro | `.macro name a, b=1` … `\a` … `.endm` | `%macro name 2` … `%1` … `%endmacro` |
| repeat | `.rept 4` … `.endr`, `.irp r, a, b` … `.endr` | `%rep 4` … `%endrep`, `times 4 inst` |
| conditional assembly | `.if`, `.ifdef`, `.ifb`, `.else`, `.endif` | `%if`, `%ifdef`, `%ifidn`, `%else`, `%endif` |
| include | `.include "f.s"` or `#include` (`.S` + cpp) | `%include "f.inc"` |
| include binary data | `.incbin "file"` | `incbin "file"` |
| call through the PLT | `call f@PLT` (plain `call f` also works in current GAS) | `call f wrt ..plt` |
| GOT access | `mov rax, [rip + f@GOTPCREL]` | `mov rax, [rel f wrt ..gotpcrel]` |
| CFI (unwind info) | `.cfi_startproc`, `.cfi_def_cfa_offset 16`, `.cfi_endproc` | not supported: write `.eh_frame` by hand or use GAS |
| comments | `#` (and `//`, `/* */` in `.S` files) | `;` |

### 13.9 AT&T ↔ Intel cheat sheet

The differences in one table:

| Aspect | Intel (GAS `noprefix`, NASM, MASM, Intel manuals) | AT&T (GAS default, GCC output, `objdump` default) |
|---|---|---|
| Operand order | `op dest, src` | `op src, dest` |
| Registers | `rax` | `%rax` |
| Immediates | `42`, `0x2a` | `$42`, `$0x2a` |
| Memory | `[base + index*scale + disp]` | `disp(base,index,scale)` |
| Operand size | from registers, or `qword ptr` / `qword` | suffix `b` `w` `l` `q` (`movq`, `addl`) |
| Sign/zero extension | `movsx rax, word ptr [rsi]`, `movzx eax, byte ptr [rsi]`, `movsxd` | `movswq`, `movzbl`, `movslq` |
| Conversions | `cbw cwde cdqe`, `cwd cdq cqo` | `cbtw cwtl cltq`, `cwtd cltd cqto` |
| Indirect jump / call | `jmp rax`, `call qword ptr [rax + 8]` | `jmp *%rax`, `call *8(%rax)` |
| Address of a symbol | `lea rax, [rip + sym]`; `mov eax, offset sym` | `leaq sym(%rip), %rax`; `movl $sym, %eax` |
| Far jumps | `jmp far ptr`… | `ljmp`, `lcall` |
| Three-operand order | `imul rax, rbx, 10`; `vaddps ymm0, ymm1, [rdi]` | `imulq $10, %rbx, %rax`; `vaddps (%rdi), %ymm1, %ymm0` |

The three files below contain the same 26 instructions in GAS Intel syntax, GAS AT&T syntax and NASM. The test assembles all three (and the Intel one again with Clang) and compares the machine code byte by byte:

```asm
// file: syntax_intel.S
    .intel_syntax noprefix
    .text
start:
    mov     rax, rbx
    mov     eax, 42
    mov     rax, [rbx]
    mov     rax, [rbx + 8]
    mov     rax, [rbx + rcx*4 + 16]
    mov     qword ptr [rbx], 1
    mov     byte ptr [rdi + rsi], al
    lea     rax, [rip + data]
    movzx   eax, byte ptr [rsi]
    movsx   rax, word ptr [rsi]
    movsxd  rax, dword ptr [rsi]
    movabs  rax, 0x1122334455667788
    add     rsp, 16
    imul    rax, rbx, 10
    shl     rax, cl
    call    func
    jmp     qword ptr [rax + 8]
    cmp     byte ptr [rdi], 0
    push    qword ptr [rbp - 8]
    cqo
    cdqe
    movsd   xmm0, qword ptr [rip + data]
    vaddps  ymm0, ymm1, ymmword ptr [rdi]
    lock xadd [rdi], eax
    rep movsb
    mov     rax, fs:[0x28]
func:
    ret
data:
    .quad   0
    .section .note.GNU-stack, "", @progbits
```

```asm
// file: syntax_att.S
    .text
start:
    movq    %rbx, %rax
    movl    $42, %eax
    movq    (%rbx), %rax
    movq    8(%rbx), %rax
    movq    16(%rbx,%rcx,4), %rax
    movq    $1, (%rbx)
    movb    %al, (%rdi,%rsi)
    leaq    data(%rip), %rax
    movzbl  (%rsi), %eax
    movswq  (%rsi), %rax
    movslq  (%rsi), %rax
    movabsq $0x1122334455667788, %rax
    addq    $16, %rsp
    imulq   $10, %rbx, %rax
    shlq    %cl, %rax
    call    func
    jmp     *8(%rax)
    cmpb    $0, (%rdi)
    pushq   -8(%rbp)
    cqto
    cltq
    movsd   data(%rip), %xmm0
    vaddps  (%rdi), %ymm1, %ymm0
    lock xaddl %eax, (%rdi)
    rep movsb
    movq    %fs:0x28, %rax
func:
    ret
data:
    .quad   0
    .section .note.GNU-stack, "", @progbits
```

```nasm
; file: syntax_nasm.asm
        bits    64
        default rel
        section .text
start:
        mov     rax, rbx
        mov     eax, 42
        mov     rax, [rbx]
        mov     rax, [rbx + 8]
        mov     rax, [rbx + rcx*4 + 16]
        mov     qword [rbx], 1
        mov     [rdi + rsi], al
        lea     rax, [data]
        movzx   eax, byte [rsi]
        movsx   rax, word [rsi]
        movsxd  rax, dword [rsi]
        mov     rax, 0x1122334455667788
        add     rsp, 16
        imul    rax, rbx, 10
        shl     rax, cl
        call    func
        jmp     [rax + 8]
        cmp     byte [rdi], 0
        push    qword [rbp - 8]
        cqo
        cdqe
        movsd   xmm0, [data]
        vaddps  ymm0, ymm1, [rdi]
        lock xadd [rdi], eax
        rep movsb
        mov     rax, [fs:0x28]
func:
        ret
data:
        dq      0
        section .note.GNU-stack noalloc noexec nowrite progbits
```

```console
$ gcc -c syntax_intel.S -o intel.o && gcc -c syntax_att.S -o att.o && nasm -f elf64 syntax_nasm.asm -o nasm.o && clang -c syntax_intel.S -o clang.o
$ for f in intel att nasm clang; do objcopy -O binary -j .text $f.o $f.bin; done
$ cmp intel.bin att.bin && cmp intel.bin nasm.bin && cmp intel.bin clang.bin && echo "all four are identical: $(stat -c %s intel.bin) bytes"
all four are identical: 122 bytes
$ objdump -d --no-show-raw-insn att.o | grep -E 'movz|movs|movabs|jmp|xadd|cq|cltq|fs'
  25:	movzbl (%rsi),%eax
  28:	movswq (%rsi),%rax
  2c:	movslq (%rsi),%rax
  2f:	movabs $0x1122334455667788,%rax
  49:	jmp    *0x8(%rax)
  52:	cqto
  54:	cltq
  56:	movsd  0x14(%rip),%xmm0        # 72 <data>
  62:	lock xadd %eax,(%rdi)
  66:	rep movsb (%rsi),(%rdi)
  68:	mov    %fs:0x28,%rax
$ objdump -d -M intel --no-show-raw-insn att.o | grep -E 'movz|movs|movabs|jmp|xadd|cq|cdqe|fs'
  25:	movzx  eax,BYTE PTR [rsi]
  28:	movsx  rax,WORD PTR [rsi]
  2c:	movsxd rax,DWORD PTR [rsi]
  2f:	movabs rax,0x1122334455667788
  49:	jmp    QWORD PTR [rax+0x8]
  52:	cqo
  54:	cdqe
  56:	movsd  xmm0,QWORD PTR [rip+0x14]        # 72 <data>
  62:	lock xadd DWORD PTR [rdi],eax
  66:	rep movs BYTE PTR [rdi],BYTE PTR [rsi]
  68:	mov    rax,QWORD PTR fs:0x28
```

`objdump` disassembles in AT&T syntax by default; `-M intel` switches to Intel syntax. Details to notice: `objdump` drops the AT&T size suffix when a register operand already gives the size (`mov %rbx,%rax`); `-M intel` prints `QWORD PTR` in capitals without spaces inside brackets; `movabs` is used in both syntaxes; the string instruction is shown with its implicit operands (`rep movs BYTE PTR [rdi],BYTE PTR [rsi]`); and the RIP-relative operand is annotated with the target (`# 72 <data>`).

### 13.10 Function templates

Copy these and fill in the body. The file is assembled and tested below, so the templates are known to work.

```asm
// file: templates.S
    .intel_syntax noprefix
    .text

# Leaf function: calls nothing, needs no stack frame.
# May use rax rcx rdx rsi rdi r8-r11 and the 128-byte red zone freely.
    .global leaf_template
    .type   leaf_template, @function
leaf_template:                          # long leaf_template(long a, long b) = a*b + 1
    mov     rax, rdi
    imul    rax, rsi
    inc     rax
    ret
    .size   leaf_template, . - leaf_template

# Non-leaf function with a frame pointer, callee-saved registers and local space.
    .global nonleaf_template
    .type   nonleaf_template, @function
nonleaf_template:                       # long nonleaf_template(long n) = sum of leaf(i, i) for i < n
    .cfi_startproc
    push    rbp                         # rsp is now 16-byte aligned
    .cfi_def_cfa_offset 16
    .cfi_offset rbp, -16
    mov     rbp, rsp
    .cfi_def_cfa_register rbp
    push    rbx                         # callee-saved registers we use...
    push    r12
    sub     rsp, 16                     # ...plus locals; keep (pushes + locals) a multiple of 16
    mov     rbx, rdi                    # n survives calls in rbx
    xor     r12d, r12d                  # sum survives calls in r12
    mov     qword ptr [rbp - 24], 0     # a local variable: i (rbp-8 = rbx, rbp-16 = r12)
1:  mov     rdi, [rbp - 24]
    cmp     rdi, rbx
    jge     2f
    mov     rsi, rdi
    call    leaf_template               # rsp is 16-byte aligned here
    add     r12, rax
    inc     qword ptr [rbp - 24]
    jmp     1b
2:  mov     rax, r12
    lea     rsp, [rbp - 16]             # drop the locals
    pop     r12
    pop     rbx
    pop     rbp
    .cfi_def_cfa rsp, 8
    ret
    .cfi_endproc
    .size   nonleaf_template, . - nonleaf_template
    .section .note.GNU-stack, "", @progbits
```

```c
// file: templates_main.c
#include <stdio.h>
long leaf_template(long, long);
long nonleaf_template(long);
int main(void) {
    long ref = 0;
    for (long i = 0; i < 10; i++) ref += i * i + 1;
    printf("leaf(6, 7) = %ld, nonleaf(10) = %ld (expected %ld)\n",
           leaf_template(6, 7), nonleaf_template(10), ref);
    return 0;
}
```

```console
$ gcc -O2 -g templates_main.c templates.S -o templates && ./templates
leaf(6, 7) = 43, nonleaf(10) = 295 (expected 295)
$ gdb -q -batch -ex 'break leaf_template' -ex run -ex bt ./templates 2>&1 | grep -E '^#'
#0  leaf_template () at templates.S:<any>
#1  <any> in nonleaf_template () at templates.S:<any>
#2  <any> in main () at templates_main.c:<any>
```

The `.cfi_*` directives describe how to find the return address at every instruction. With them, GDB's backtrace and C++ exception unwinding work through assembly functions (frame #1 above). Leaf functions that do not touch `rsp` need none.

A freestanding program entry point (no libc), as used in sections 2, 3, 6 and 9:

```asm
    .global _start
_start:
    mov     rdi, [rsp]                  # argc
    lea     rsi, [rsp + 8]              # argv
    lea     rdx, [rsi + rdi*8 + 8]      # envp (after argv's NULL)
    call    main_logic                  # rsp is 16-byte aligned at entry, so this call is fine
    mov     edi, eax                    # exit status
    mov     eax, 231                    # exit_group
    syscall
```

### 13.11 Build commands

| Task | Command |
|---|---|
| Assembly with libc (`main`) | `gcc prog.S -o prog` (PIE or not, per the compiler's default) |
| Force a PIE / non-PIE | `gcc -pie prog.S` / `gcc -no-pie prog.S` |
| No libc (`_start`) | `gcc -nostdlib -static prog.S -o prog`, or `as prog.s -o prog.o && ld prog.o -o prog` |
| C + assembly | `gcc -O2 main.c func.S -o prog` |
| With Clang | `clang prog.S -o prog` (integrated assembler; PIE by default) |
| NASM, no libc | `nasm -f elf64 prog.asm -o prog.o && ld prog.o -o prog` |
| NASM with libc | `nasm -f elf64 prog.asm -o prog.o && gcc prog.o -o prog` |
| NASM listing / debug info | `nasm -f elf64 -l prog.lst -g -F dwarf prog.asm` |
| Debug info for GAS | `gcc -g prog.S` (line info for the `.S` file) |
| Assemble only / preprocess only | `gcc -c prog.S` / `gcc -E prog.S` |
| See the compiler's assembly | `gcc -O2 -S -masm=intel -o - file.c` (`-fno-asynchronous-unwind-tables` removes CFI noise) |
| Target a feature level | `-march=x86-64-v2` (SSE4.2, POPCNT), `-v3` (AVX2, BMI1/2, FMA), `-v4` (AVX-512); or `-mavx2 -mbmi2 -mfma` |
| Disassemble | `objdump -d -M intel prog`; `--no-show-raw-insn`; `-r` shows relocations; `-S` mixes in source |
| Symbols / headers / sections | `nm prog`, `readelf -h -S -s -r prog`, `size prog` |
| Trace system calls | `strace ./prog`, `strace -e trace=write ./prog` |
| Run on an emulated CPU | `qemu-x86_64 -cpu Haswell ./prog`, `qemu-x86_64 -cpu max ./prog` |

### 13.12 GDB for assembly

| Command | Effect |
|---|---|
| `gdb -q ./prog`, `gdb -q --args ./prog a b` | start (with arguments) |
| `set disassembly-flavor intel` | Intel syntax in GDB (put it in `~/.gdbinit`) |
| `layout asm`, `layout regs` | TUI views of code and registers |
| `starti` | stop at the very first instruction (`_start` or the dynamic loader) |
| `break *0x401000`, `break func`, `break file.S:42` | breakpoints |
| `stepi` / `si`, `nexti` / `ni` | one instruction (into / over calls) |
| `x/10i $pc` | disassemble at the program counter |
| `info registers rax rbx`, `p/x $rax`, `p $eflags` | registers and flags |
| `x/4gx $rsp`, `x/s $rsi`, `x/16bx $rdi` | memory: 4 giant words in hex, a string, 16 bytes |
| `p $xmm0`, `p $ymm0.v8_float` | vector registers |
| `set $rax = 5` | change a register |
| `watch *(long *)0x404000` | stop when memory changes |
| `bt`, `finish`, `info frame` | stack and frames |
| `gdb -batch -ex run -ex bt ./prog` | scripted, non-interactive (used throughout this guide) |

### 13.13 ARM64 ↔ x86-64 at a glance

For readers of the [ARM64 guide](../arm64-assembly-guide.md):

| Concept | ARM64 | x86-64 |
|---|---|---|
| Instruction size | fixed 4 bytes | 1–15 bytes |
| Operands | 3 registers; only loads/stores touch memory | 2 operands (dest is also a source); most instructions accept one memory operand |
| GPRs | 31 (`x0`–`x30`) + `xzr`/`sp` | 16 (`rax`…`r15`) |
| Argument registers | `x0`–`x7` | `rdi rsi rdx rcx r8 r9` |
| Return address | in `x30` (link register) | pushed on the stack by `call` |
| Flags | set only by `adds`, `subs`, `cmp`… | set by almost every ALU instruction |
| Load a 64-bit constant | `movz` + up to 3 `movk` | `movabs` (one instruction) |
| Address of a global | `adrp` + `add :lo12:` | `lea reg, [rip + sym]` |
| Conditional select | `csel`, `csinc`, `cset` | `cmovCC`, `setCC` |
| Compare and branch on zero | `cbz`, `cbnz`, `tbz` | `test` + `jz`/`jnz`, `bt` + `jc` |
| Multiply high | `umulh`, `smulh` | `mul`/`imul` one-operand (`rdx`) |
| Divide | `udiv`, `sdiv` (64/64, no trap on zero: result 0) | `div`, `idiv` (128/64, **traps** on zero or overflow) |
| Bit reverse / count leading zeros | `rbit`, `clz` | (no rbit), `lzcnt` (or `bsr`) |
| Memory ordering | weak; needs `dmb`, `ldar`/`stlr` | strong (TSO); only store→load reordering; `mfence` |
| Atomics | `ldxr`/`stxr`, LSE `ldadd`, `cas` | `lock` prefix, `xchg`, `cmpxchg` |
| SIMD | NEON 32 × 128-bit, SVE | SSE 16 × 128, AVX2 16 × 256, AVX-512 32 × 512 |
| System call | `svc #0`, number in `x8` | `syscall`, number in `rax` |
| write / exit numbers | 64 / 93 | 1 / 60 |

### 13.14 Idioms you will see in compiler output

| Idiom | Meaning |
|---|---|
| `xor eax, eax` | `rax = 0` (short, breaks dependencies, clears flags) |
| `test rax, rax` / `jz` | compare with zero |
| `lea eax, [rdi + rdi*4]` | multiply by 5 without `imul` |
| `mov eax, edi` | zero-extend 32 → 64 bits (writing `eax` clears the top half) |
| `movsxd rax, edi` / `cdqe` | sign-extend an `int` to 64 bits |
| `sar rdx, 63` (or `cqo`) | all-ones if negative, else zero |
| `neg eax` / `sbb eax, eax` | `eax = (x != 0) ? -1 : 0` |
| `and rsp, -16` | align the stack down to 16 bytes |
| `imul rax, rax, 0xCCCC…CD` + shifts, or `mul` by a magic number | division by a constant |
| `cmp edi, 9` / `ja` after `sub edi, '0'` | range check with one unsigned comparison |
| `endbr64` at function starts | CET indirect-branch target marker (a `nop` on older CPUs) |
| `nop word ptr cs:[rax + rax]` | multi-byte padding before a loop or function |
| `ret` preceded by `rep` (`repz ret`) | old AMD branch-predictor workaround |

---
## 14. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Stack not 16-byte aligned at a `call` | crash inside libc (`movaps` in `printf`, see 11.13), often only when printing floats | at function entry `rsp` is 8 mod 16: push an odd number of registers or `sub rsp, 8 + 16k` |
| Callee-saved register (`rbx`, `rbp`, `r12`–`r15`) not preserved | caller misbehaves later, far from the bug (11.12) | push/pop them, or use `rax rcx rdx rsi rdi r8`–`r11` |
| `rdx` not cleared before `div` | wrong quotient, or `SIGFPE` (divide error) when the quotient does not fit | `xor edx, edx` before `div`; `cqo` before `idiv` |
| Division by zero | `SIGFPE`, exit status 136 | test the divisor first |
| `sub`/`add`/`cmp` inside an `adc` loop | carries lost (section 5) | use `inc`/`dec`/`lea` for loop bookkeeping |
| `jl`/`jg` used for unsigned values (or `jb`/`ja` for signed) | wrong result for values with the top bit set | unsigned: `b`, `be`, `a`, `ae`; signed: `l`, `le`, `g`, `ge` |
| Absolute addressing (`[var]`) in GAS Intel syntax, or NASM without `default rel` | `relocation R_X86_64_32S ... can not be used when making a PIE object` | `[rip + var]` in GAS, `default rel` in NASM |
| `mov ecx, LEN` where `LEN = . - msg` and Clang assembles it | load from a small address, segmentation fault | `mov ecx, offset LEN`, or a numeric constant |
| Missing `.note.GNU-stack` | `ld` warning: missing .note.GNU-stack section implies executable stack | end every file with the `.section .note.GNU-stack` line |
| Assuming `read` fills the buffer | works on files, breaks on pipes (sections 6 and 9) | loop until the buffer is full or `read` returns 0 |
| Assuming `write` writes everything | truncated output under signals or non-blocking fds | loop on partial writes |
| Raw syscall error ignored | negative `rax` used as a length or a pointer | `test rax, rax` / `js error`; the value is `-errno` |
| `rcx`/`r11` expected to survive `syscall` | loop counter or pointer corrupted after a system call | keep live values elsewhere around `syscall` |
| Writing `ah` together with a REX register | assembler error: `can't encode register 'ah' in an instruction requiring REX/REX2 prefix` | use `al` + shifts, or `movzx` |
| 8/16-bit write expected to clear the register | stale upper bits in the result | write the 32-bit register, or `movzx` |
| `bt reg, reg` with an out-of-range index | tests the wrong bit (index taken modulo 32/64) | range-check first (11.8) |
| Forgetting `vzeroupper` after AVX code | slow SSE code later in the caller | `vzeroupper` before returning from AVX functions |
| SIMD loop without a correct tail | wrong results for lengths that are not a multiple of the vector width | scalar tail loop; test all lengths 0..N and several alignments |
| Aligned SSE load (`movaps`, `movdqa`, legacy `pcmpeqb xmm, [mem]`) on unaligned data | `SIGSEGV` (general protection fault) | `movups`/`movdqu`, or VEX-encoded instructions |
| Compiler optimizes away the reference in a benchmark | impossible timings (0.1 ms for 256 MiB) | `__attribute__((noipa))`, use the result, vary the input |
| Timing on a busy machine | noisy, inconsistent numbers | repeat runs, take the minimum or median, use `perf stat` ([guide 05](05-advanced-topics.md)) |
| Lomuto partition on many equal keys | quicksort takes seconds (11.14) | three-way partition |
| `exit` instead of `exit_group` in a threaded program | other threads keep running | `exit_group` (231) |
| Core dumps from crash demos fill the directory | `core` files appear (when `core_pattern` is `core`) | `ulimit -c 0` before running crashing tests |

---

## 15. Cheat sheet

```asm
# ---------- skeleton of a libc-free program ----------
    .intel_syntax noprefix
    .bss
buf:    .skip   4096
    .section .rodata
msg:    .ascii  "hi\n"
    .equ    MSG_LEN, . - msg
    .text
    .global _start
_start:
    mov     eax, 1                      # write(1, msg, MSG_LEN)
    mov     edi, 1
    lea     rsi, [rip + msg]
    mov     edx, offset MSG_LEN
    syscall                             # clobbers rcx, r11; rax = result or -errno
    mov     eax, 231                    # exit_group(0)
    xor     edi, edi
    syscall
    .section .note.GNU-stack, "", @progbits

# ---------- a C-callable function ----------
    .global f                           # long f(long a, long b, long c, long d, long e, long g)
f:                                      # args: rdi rsi rdx rcx r8 r9; FP: xmm0-7; ret rax/xmm0
    push    rbx                         # save callee-saved: rbx rbp r12-r15 (also aligns rsp)
    # ... body; before a call, rsp must be 16-byte aligned ...
    pop     rbx
    ret

# ---------- everyday instructions ----------
    xor     eax, eax                    # zero (also clears the upper half of rax)
    mov     rax, 0x1122334455667788     # 64-bit constant (movabs)
    lea     rax, [rdi + rsi*8 + 16]     # address arithmetic, no flags
    movzx   eax, byte ptr [rsi]         # load byte, zero-extend
    movsxd  rax, dword ptr [rsi]        # load int, sign-extend
    cmp     rdi, rsi                    # then jl/jg (signed) or jb/ja (unsigned)
    test    rax, rax                    # then jz/jnz/js
    cmovl   rax, rdx                    # branch-free select
    setb    al                          # flag -> 0/1
    xor     edx, edx                    # unsigned rdx:rax / r8: quotient rax, remainder rdx
    div     r8
    cqo                                 # signed: sign-extend rax into rdx, then idiv
    mul     rcx                         # rdx:rax = rax * rcx (unsigned, full 128 bits)
    imul    rax, rcx, 10                # rax = rcx * 10 (low 64 bits)
    adc     rdx, 0                      # add the carry
    popcnt  rax, rdi                    # count bits; tzcnt / lzcnt for trailing / leading zeros
    rep movsb                           # copy rcx bytes from [rsi] to [rdi]
```

```text
# ---------- build and inspect ----------
gcc -nostdlib -static p.S -o p          # no libc
gcc -O2 main.c f.S -o p                 # C + assembly
nasm -f elf64 p.asm -o p.o && ld p.o -o p
objdump -d -M intel --no-show-raw-insn p
strace -e trace=write ./p
gdb -q -batch -ex run -ex bt -ex 'x/i $pc' ./p
```

---

## 16. Official references

- Intel® 64 and IA-32 Architectures Software Developer's Manuals (the SDM; volume 2 is the instruction reference): https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
- AMD64 Architecture Programmer's Manual (volumes 1–5): https://www.amd.com/en/search/documentation/hub.html (search for "AMD64 Architecture Programmer's Manual")
- System V Application Binary Interface, AMD64 Architecture Processor Supplement (and the x86-64 psABI levels `x86-64-v2/v3/v4`): https://gitlab.com/x86-psABIs/x86-64-ABI
- Microsoft x64 calling convention: https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention
- GNU assembler manual (directives; x86-dependent features, including Intel syntax): https://sourceware.org/binutils/docs/as/ and https://sourceware.org/binutils/docs/as/i386_002dDependent.html
- GNU linker manual: https://sourceware.org/binutils/docs/ld/
- NASM manual: https://www.nasm.us/docs.php
- Linux system call table and conventions: `man 2 syscall`, `man 2 syscalls`, and the kernel source `arch/x86/entry/syscalls/syscall_64.tbl` (https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_64.tbl)
- Linux x86-64 documentation: https://docs.kernel.org/arch/x86/index.html
- GDB manual: https://sourceware.org/gdb/current/onlinedocs/gdb/
- Intel Intrinsics Guide (instruction semantics for SSE/AVX/BMI, with latencies): https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html
- uops.info (measured latency, throughput and ports per instruction and CPU): https://uops.info/
- Agner Fog's optimization manuals and instruction tables: https://www.agner.org/optimize/
- RFC 4648 (base64 and its test vectors): https://www.rfc-editor.org/rfc/rfc4648
- RFC 3720, appendix B.4 (CRC32C examples): https://www.rfc-editor.org/rfc/rfc3720
- Compiler Explorer, to compare your code with what GCC and Clang produce: https://godbolt.org
