# x86-64 Advanced Topics

This guide goes beyond writing correct code: how x86-64 behaves when several cores share memory, how to embed assembly in C, how to read what compilers generate, how to debug at the instruction level, which security features change the code you write and read, how instructions are encoded byte by byte, what makes code fast or slow on a modern core, and what changes on macOS and Windows.

It builds on the earlier guides: the toolchain and syntax in [Foundations and toolchain](01-foundations-and-toolchain.md), the instructions in [The instruction set](02-instruction-set.md), calling conventions and system calls in [Functions, the ABI and the operating system](03-functions-abi-and-os.md), and SIMD in [Floating point and SIMD](04-floating-point-and-simd.md). Privileged code (page tables, interrupts, `syscall` from the kernel side) is in [System programming and bare metal](06-system-programming-and-bare-metal.md). Where it helps, sections compare with the [ARM64 guide](../arm64-assembly-guide.md), which covers the same topics for AArch64.

> **Every example was run.** Each source file starts with a `// file:`, `# file:` or `; file:` comment, and the `console` blocks show the real commands and their real output, on an Intel Core i7-9750H (Coffee Lake: AVX2, no AVX-512, no CET) running Linux 7.3 (openSUSE Tumbleweed), with GCC 16.2, Clang 23.1, GNU binutils 2.47, NASM 3.02, GDB 17.2, strace 7.3 and QEMU 11.1.3. Tools that were not installed on the machine (`perf` 7.3.8, `valgrind` 3.27.1, `ltrace` 0.8.1, `llvm-mca` from LLVM 22.1.8) ran in a Fedora 44 container, as [section 5.1](#5-debugging) explains. In outputs, `<any>` marks text that changes from run to run (addresses, process IDs, timings) and a line `...` stands for lines left out. Timing results from a busy machine are given in the text, not in the outputs. Examples for macOS and Windows were assembled and inspected but not run, and say so.

## Table of Contents

1. [What this guide covers](#1-what-this-guide-covers)
2. [Atomics and the x86-TSO memory model](#2-atomics-and-the-x86-tso-memory-model)
3. [Inline assembly in GCC and Clang](#3-inline-assembly-in-gcc-and-clang)
4. [Reading compiler output](#4-reading-compiler-output)
5. [Debugging](#5-debugging)
6. [Security features](#6-security-features)
7. [Instruction encoding in depth](#7-instruction-encoding-in-depth)
8. [Performance](#8-performance)
9. [Platform differences: macOS and Windows](#9-platform-differences-macos-and-windows)
10. [Common pitfalls](#10-common-pitfalls)
11. [Cheat sheet](#11-cheat-sheet)
12. [Official references](#12-official-references)

---

## 1. What this guide covers

| Section | You will learn to … |
|---|---|
| 2. Atomics | explain which reorderings x86 allows (only store→load), use `lock`, `xchg`, `xadd`, `cmpxchg`, `cmpxchg16b` and fences, write a spinlock and a futex mutex, and predict what C11 atomics compile to |
| 3. Inline assembly | write extended `asm` with correct constraints, modifiers and clobbers, avoid the early-clobber and missing-`"memory"` bugs, use `asm goto` and Intel syntax |
| 4. Compiler output | read `-O0`, `-O2` and `-O3` code and recognize the standard idioms (`xor` zeroing, `lea` arithmetic, magic-number division, jump tables, tail calls, vector loops) |
| 5. Debugging | step through instructions in gdb, write CFI so backtraces work, use core dumps, strace, ltrace, valgrind and perf on assembly code |
| 6. Security | recognize canaries, NX, ASLR/PIE, RELRO, FORTIFY, CET and retpolines in binaries, and make hand-written files cooperate with them |
| 7. Encoding | decode prefixes, REX, ModR/M, SIB, VEX and EVEX by hand, and emit machine code from a JIT |
| 8. Performance | reason with latency, throughput, ports and uops, measure with hardware counters, `perf`, `rdtsc` and `llvm-mca`, and see branch prediction, caches, alignment and prefetching in real numbers |
| 9. Platforms | port assembly to macOS (Mach-O) and Windows (PE/COFF), and read MASM |

All examples are in the working directory's subfolders (`atomics/`, `inline/`, `compiler/`, …). Most assembly files use GAS with Intel syntax (`.intel_syntax noprefix`), as everywhere in this series. Inline assembly in section 3 uses AT&T syntax by default, because that is what GCC and Clang expect unless told otherwise (section 3.8 shows the alternatives). NASM appears where it fits (sections 2.3 and 9).

## 2. Atomics and the x86-TSO memory model

A **memory model** answers one question: when one core writes memory, in what order do *other* cores see the writes? Single-threaded code never needs the answer, because a core always sees its own loads and stores in program order. Multithreaded code, lock implementations and lock-free data structures need it all the time.

### 2.1 x86-TSO in one page

x86 is **strongly ordered**, much stronger than ARM64 (see section 20 of the [ARM64 guide](../arm64-assembly-guide.md)). The model is usually called **x86-TSO** (*Total Store Order*). For normal (write-back) memory, the Intel SDM (Vol. 3A, "Memory Ordering") and the AMD APM (Vol. 2, "Memory System") give these rules:

| Rule | Example (both start at 0) | Allowed? |
|---|---|---|
| Loads are not reordered with other loads | `mov eax,[x]` then `mov ebx,[y]` | the later load cannot "pass" the earlier one |
| Stores are not reordered with other stores | `mov [x],1` then `mov [y],1` | another core never sees `y==1` and then `x==0` |
| Stores are not reordered with **older loads** | `mov eax,[x]` then `mov [y],1` | no |
| **Loads may be reordered with older stores to a different address** | `mov [x],1` then `mov eax,[y]` | **yes**: the load can complete before the store is visible |
| Locked instructions have a total order, and act as full barriers | `lock add`, `xchg`, `lock cmpxchg` | nothing moves across them |
| Stores are seen in a consistent order by all other cores (transitivity) | | yes |
| A core sees its own stores immediately (store-to-load forwarding) | | yes |

The one allowed reordering comes from the **store buffer**. When a core executes a store, the data first goes into a small private queue (Skylake-family cores like this machine's have 56 entries). The store becomes visible to other cores only later, when it drains to the L1 cache. Meanwhile, later *loads* do not wait: they read the cache (or forward from the core's own store buffer). So, seen from the outside, the load happened before the store.

```
   core 0                      core 1
 +--------------+            +--------------+
 | mov [x], 1   |            | mov [y], 1   |
 | mov eax, [y] |            | mov ebx, [x] |
 +------+-------+            +------+-------+
        | store x=1 waits           | store y=1 waits
        v in the store buffer       v in the store buffer
 +--------------+            +--------------+
 | store buffer |            | store buffer |
 +------+-------+            +------+-------+
        +------------+---------------+
                     v
            L1/L2/L3 caches + RAM  (coherent)
```

Both loads can read the caches *before* either store leaves its store buffer, so `eax == 0 && ebx == 0` is possible, an outcome no interleaving of the two programs can produce. This is the **store-buffer litmus test** (also called *SB* or Dekker's test), and it breaks naive mutual exclusion algorithms such as Dekker's and Peterson's.

What this means in practice:

- **Acquire and release are free on x86.** Every plain load is already an acquire load, and every plain store is already a release store. A C11 `memory_order_acquire` load or `memory_order_release` store compiles to a plain `mov` (section 2.9).
- **Sequential consistency costs a barrier**, but only for stores: a `seq_cst` store must not be reordered with later loads, so compilers emit `xchg` (or `mov` + `mfence`).
- **The compiler can still reorder.** The hardware rules apply to the instructions the compiler emitted. In C, a plain variable may be kept in a register or have its loads and stores moved. Use `_Atomic`/`std::atomic`, or at least a compiler barrier (`asm volatile("" ::: "memory")`, section 3.4).
- **Exceptions**: non-temporal stores (`movnti`, `movntdq`, ...), stores to write-combining (WC) memory, and the individual stores of fast string operations (`rep movsb`/`rep stosb`) are *weakly* ordered. Use `sfence` after them (section 2.7).

### 2.2 The store-buffer litmus test, for real

The theory is easy to check. Two threads run the two-instruction programs above, again and again, and we count how often both loads return 0. The instructions are in an assembly file, so the compiler cannot move anything.

```asm
// file: atomics/sb.S
    .intel_syntax noprefix
    .text
    .global store_load, store_mfence_load, xchg_load

# int store_load(int *mine, int *other):  *mine = 1; return *other;
store_load:
    mov     dword ptr [rdi], 1      # goes into the store buffer
    mov     eax, dword ptr [rsi]    # may read the cache before the store is visible
    ret

# the same with a full barrier between the store and the load
store_mfence_load:
    mov     dword ptr [rdi], 1
    mfence                          # wait until the store buffer has drained
    mov     eax, dword ptr [rsi]
    ret

# the store is done by a locked instruction (xchg with memory is always locked)
xchg_load:
    mov     eax, 1
    xchg    dword ptr [rdi], eax    # a locked RMW also drains the store buffer
    mov     eax, dword ptr [rsi]
    ret
    .section .note.GNU-stack,"",@progbits
```

The C driver starts two worker threads. A third thread (main) resets `X` and `Y`, then releases both workers at the same moment by writing the iteration number to `start`, and waits until both are done.

```c
// file: atomics/litmus.c
#define _GNU_SOURCE
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

int store_load(int *mine, int *other);
int store_mfence_load(int *mine, int *other);
int xchg_load(int *mine, int *other);
typedef int (*op_t)(int *, int *);

enum { ITER = 50000 };
static _Alignas(64) int X;              /* own cache lines: no false sharing */
static _Alignas(64) int Y;
static _Alignas(64) atomic_int start;   /* the iteration the workers may run */
static _Alignas(64) atomic_int done;    /* how many worker runs have finished */
static int r[2];
static op_t op;

static void *worker(void *arg) {
    int id = (int)(long)arg;
    for (int i = 1; i <= ITER; i++) {
        while (atomic_load_explicit(&start, memory_order_acquire) != i)
            __builtin_ia32_pause();                 /* spin until released */
        r[id] = id ? op(&Y, &X) : op(&X, &Y);       /* thread 0: X=1, read Y; thread 1: Y=1, read X */
        atomic_fetch_add_explicit(&done, 1, memory_order_release);
    }
    return NULL;
}

static long run(op_t f) {
    pthread_t t[2];
    long both_zero = 0;
    op = f;
    atomic_store(&start, 0);
    atomic_store(&done, 0);
    for (long i = 0; i < 2; i++) pthread_create(&t[i], NULL, worker, (void *)i);
    for (int i = 1; i <= ITER; i++) {
        X = 0; Y = 0;
        atomic_store_explicit(&start, i, memory_order_release);
        while (atomic_load_explicit(&done, memory_order_acquire) != 2 * i)
            __builtin_ia32_pause();
        if (r[0] == 0 && r[1] == 0) both_zero++;
    }
    for (int i = 0; i < 2; i++) pthread_join(t[i], NULL);
    return both_zero;
}

int main(void) {
    long plain = run(store_load), fenced = run(store_mfence_load), locked = run(xchg_load);
    printf("store; load         : r0 == r1 == 0 in %ld of %d runs\n", plain, ITER);
    printf("store; mfence; load : r0 == r1 == 0 in %ld of %d runs\n", fenced, ITER);
    printf("xchg; load          : r0 == r1 == 0 in %ld of %d runs\n", locked, ITER);
    printf("reordering observed without a barrier: %s\n", plain > 0 ? "yes" : "no");
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 -pthread litmus.c sb.S -o litmus
$ ./litmus
store; load         : r0 == r1 == 0 in <any> of 50000 runs
store; mfence; load : r0 == r1 == 0 in 0 of 50000 runs
xchg; load          : r0 == r1 == 0 in 0 of 50000 runs
reordering observed without a barrier: yes
```

The first count changes from run to run; on the test machine (Core i7-9750H) it was between 20 % and 40 % of the runs. The "impossible" result is not rare at all. With `mfence` or a locked instruction between the store and the load, it never happens.

### 2.3 The `lock` prefix

A read-modify-write instruction such as `add [rdi], 1` is really three steps inside the core: load, add, store. Another core can write the same location between the load and the store, and one update is lost. The **`lock` prefix** (byte `F0`) makes the whole instruction atomic: the core takes the cache line in exclusive state and does not let it go until the store is done. (Very old CPUs locked the whole memory bus; modern CPUs lock only the cache line, unless the operand is split across two cache lines.)

`lock` is legal only on these instructions, and only when the destination is **memory**:

| Group | Instructions |
|---|---|
| arithmetic | `add`, `adc`, `sub`, `sbb`, `inc`, `dec`, `neg` |
| logic | `and`, `or`, `xor`, `not` |
| bit test-and-modify | `bts`, `btr`, `btc` |
| exchange | `xchg` (always locked, the prefix is optional), `xadd` |
| compare-and-swap | `cmpxchg`, `cmpxchg8b`, `cmpxchg16b` |

Anywhere else, `lock` raises an *invalid opcode* exception (#UD), which Linux delivers as `SIGILL`. GAS refuses to assemble it; NASM only warns, which lets us see what the CPU does:

```console
$ cd atomics
$ printf '.intel_syntax noprefix\nlock add eax, 1\n' > badlock.S
$ gcc -c badlock.S -o badlock.o
<any>: Assembler messages:
badlock.S:2: Error: expecting lockable instruction after `lock'
```

```nasm
; file: atomics/badlock.asm
; NASM accepts a lock prefix on a register operand (with a warning). The CPU does not.
        bits 64
        global _start
        section .text
_start:
        lock add eax, 1         ; #UD: lock needs a memory destination
        mov     eax, 60
        xor     edi, edi
        syscall
```

```console
$ cd atomics
$ nasm -f elf64 badlock.asm -o badlock.o
badlock.asm:7: warning: instruction is not lockable [-w+prefix-lock-error]
$ ld badlock.o -o badlock
$ ulimit -c 0; ./badlock; echo "exit status $? (128 + 4 = SIGILL)"
bash: line 1: <any> Illegal instruction<any>./badlock
exit status 132 (128 + 4 = SIGILL)
```

Three more facts about `lock`:

- **`xchg` with a memory operand is always locked**, with or without the prefix. This is why `xchg` is the classic way to take a spinlock, and also why `xchg [mem], reg` is slow (about 20 cycles) when you only wanted a swap. `xchg reg, reg` is not locked and is cheap.
- **A locked instruction is a full memory barrier.** It drains the store buffer before it completes, and no load or store is reordered across it. That is why compilers implement `atomic_thread_fence(seq_cst)` as `lock or qword ptr [rsp], 0` (section 2.9): it is often faster than `mfence`.
- **Split locks** (a locked access that crosses a 64-byte cache line) fall back to locking the whole bus. They are thousands of times slower and slow down *all* cores. Newer Intel CPUs (Ice Lake server, Alder Lake and later) can detect them, and Linux then warns or sends `SIGBUS` (kernel option `split_lock_detect`). Always align atomic variables to their size.

A demonstration: four threads each increment a shared counter five million times, first with a plain `add`, then with `lock add`.

```asm
// file: atomics/counters.S
    .intel_syntax noprefix
    .text
    .global add_plain, add_locked

# void add_plain(long *p, long n): n times *p += 1, NOT atomic
add_plain:
1:  add     qword ptr [rdi], 1      # load + add + store: other cores can write in between
    dec     rsi
    jnz     1b
    ret

# void add_locked(long *p, long n): n times atomic *p += 1
add_locked:
1:  lock add qword ptr [rdi], 1     # the cache line is ours for the whole read-modify-write
    dec     rsi
    jnz     1b
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: atomics/race.c
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

void add_plain(long *p, long n);
void add_locked(long *p, long n);
enum { THREADS = 4, N = 5000000 };

static long counter;
static atomic_int ready;
static void (*fn)(long *, long);

static void *worker(void *arg) {
    (void)arg;
    atomic_fetch_add(&ready, 1);
    while (atomic_load(&ready) < THREADS) { }   /* start together so the loops overlap */
    fn(&counter, N);
    return NULL;
}

static long run(void (*f)(long *, long)) {
    pthread_t t[THREADS];
    counter = 0; ready = 0; fn = f;
    for (int i = 0; i < THREADS; i++) pthread_create(&t[i], NULL, worker, NULL);
    for (int i = 0; i < THREADS; i++) pthread_join(t[i], NULL);
    return counter;
}

int main(void) {
    long want = (long)THREADS * N, plain = want;
    /* On a busy machine the threads may not really run at the same time,
       so give the race a few chances to show up. */
    for (int attempt = 0; attempt < 10 && plain == want; attempt++)
        plain = run(add_plain);
    long locked = run(add_locked);
    printf("expected : %ld\n", want);
    printf("add      : %s\n", plain == want ? "correct" : "updates lost");
    printf("lock add : %ld (%s)\n", locked, locked == want ? "correct" : "updates lost");
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 -pthread race.c counters.S -o race
$ ./race
expected : 20000000
add      : updates lost
lock add : 20000000 (correct)
```

In one test run the plain version ended at 16 842 509: almost one increment in six was lost.

### 2.4 `xchg` and `xadd`

| Instruction | Operation (atomic when the destination is memory) | Flags |
|---|---|---|
| `xchg [m], r` | swap `[m]` and `r` | none |
| `lock xadd [m], r` | `tmp = [m]; [m] = tmp + r; r = tmp` (fetch-and-add) | like `add` |
| `lock inc/dec/add/sub [m]` | update, old value is lost | like the instruction: you *can* test the result with `jz`/`js` |
| `lock bts/btr/btc [m], n` | set/clear/flip bit `n`, old bit goes into CF | CF |

`lock xadd` is "fetch and add": it returns the old value. It is the base of **ticket locks**, reference counts and sequence numbers. Note the flags: after `lock dec qword ptr [rdi]`, ZF tells you whether the count reached zero *atomically*, which is exactly what a reference-count release needs.

```asm
// file: atomics/xadd.S
    .intel_syntax noprefix
    .text
    .global fetch_add, ref_release, test_and_set_bit

# long fetch_add(long *p, long v): returns the old value
fetch_add:
    mov     rax, rsi
    lock xadd qword ptr [rdi], rax  # rax = old, [rdi] = old + v
    ret

# int ref_release(long *refcount): returns 1 if this call dropped the last reference
ref_release:
    xor     eax, eax
    lock dec qword ptr [rdi]        # ZF = 1 when the new value is 0
    sete    al
    ret

# int test_and_set_bit(unsigned long *word, long bit): returns the old bit
test_and_set_bit:
    xor     eax, eax
    lock bts qword ptr [rdi], rsi   # CF = old bit; with a register bit index, bts can address
    setc    al                      # bits beyond the first qword, so keep the index < 64
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: atomics/xadd_main.c
#include <stdio.h>
long fetch_add(long *p, long v);
int ref_release(long *refcount);
int test_and_set_bit(unsigned long *word, long bit);

int main(void) {
    long n = 10, refs = 2;
    unsigned long bits = 0;
    long old = fetch_add(&n, 5);     /* not inside printf(): argument order is unspecified */
    printf("fetch_add -> old %ld, now %ld\n", old, n);
    printf("release 1 -> last? %d\n", ref_release(&refs));
    printf("release 2 -> last? %d\n", ref_release(&refs));
    printf("bit 3 was %d, ", test_and_set_bit(&bits, 3));
    printf("then %d; word = %#lx\n", test_and_set_bit(&bits, 3), bits);
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 xadd_main.c xadd.S -o xadd && ./xadd
fetch_add -> old 10, now 15
release 1 -> last? 0
release 2 -> last? 1
bit 3 was 0, then 1; word = 0x8
```

### 2.5 `cmpxchg`: compare-and-swap

`lock cmpxchg [m], r` is the universal atomic primitive. It compares the accumulator (`al`/`ax`/`eax`/`rax`) with `[m]`:

- if equal: `[m] = r`, ZF = 1;
- if not equal: `accumulator = [m]` (the current value), ZF = 0.

So after a failure you already hold the fresh value and can retry without another load. Any atomic read-modify-write can be built from it with a **CAS loop**. Here are an atomic maximum and an atomic "multiply", which no single x86 instruction offers:

```asm
// file: atomics/cas.S
    .intel_syntax noprefix
    .text
    .global atomic_max, atomic_mul, cas_once

# long atomic_max(long *p, long v): *p = max(*p, v) atomically; returns the old value
atomic_max:
    mov     rax, qword ptr [rdi]    # expected = current value
1:  cmp     rax, rsi
    jge     2f                      # already >= v: nothing to store
    lock cmpxchg qword ptr [rdi], rsi
    jne     1b                      # somebody changed it: rax = new current value, retry
2:  ret

# long atomic_mul(long *p, long v): *p *= v atomically; returns the old value
atomic_mul:
    mov     rax, qword ptr [rdi]
1:  mov     rdx, rax
    imul    rdx, rsi                # desired = expected * v
    lock cmpxchg qword ptr [rdi], rdx
    jne     1b
    ret

# int cas_once(long *p, long expected, long desired): 1 on success
cas_once:
    mov     rax, rsi
    lock cmpxchg qword ptr [rdi], rdx
    sete    al
    movzx   eax, al
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: atomics/cas_main.c
#include <pthread.h>
#include <stdio.h>
long atomic_max(long *p, long v);
long atomic_mul(long *p, long v);
int cas_once(long *p, long expected, long desired);

static long best = 0;
static void *worker(void *arg) {
    long base = (long)arg;
    for (long i = 0; i < 1000000; i++) atomic_max(&best, base + i);
    return NULL;
}

int main(void) {
    long x = 7;
    int ok = cas_once(&x, 7, 9);
    printf("cas(7 -> 9): %d, x = %ld\n", ok, x);
    ok = cas_once(&x, 7, 1);
    printf("cas(7 -> 1): %d, x = %ld (unchanged)\n", ok, x);
    long old = atomic_mul(&x, 3);
    printf("mul: old %ld, now %ld\n", old, x);

    pthread_t t[4];
    for (long i = 0; i < 4; i++) pthread_create(&t[i], NULL, worker, (void *)(i * 1000));
    for (int i = 0; i < 4; i++) pthread_join(t[i], NULL);
    printf("max over 4 threads = %ld (expected %ld)\n", best, 3000L + 999999);
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 -pthread cas_main.c cas.S -o cas && ./cas
cas(7 -> 9): 1, x = 9
cas(7 -> 1): 0, x = 9 (unchanged)
mul: old 9, now 27
max over 4 threads = 1002999 (expected 1002999)
```

A CAS loop is *lock-free* (some thread always makes progress) but not *wait-free*: under heavy contention one thread can lose again and again. Prefer a single `lock xadd`/`lock add` when one exists.

#### `cmpxchg8b` and `cmpxchg16b`

`cmpxchg8b` (32-bit code) and `cmpxchg16b` (64-bit code) compare-and-swap **two registers' worth** of memory:

- compare `rdx:rax` with the 16 bytes at `[m]`;
- if equal: store `rcx:rbx` into `[m]`, ZF = 1;
- otherwise: load `[m]` into `rdx:rax`, ZF = 0.

The operand of `cmpxchg16b` must be **16-byte aligned** (otherwise #GP, a `SIGSEGV`), and the instruction exists only if `cpuid` reports `CX16` (every x86-64 CPU since about 2006 has it, and it is part of the x86-64-v2 baseline). It uses `rbx`, a callee-saved register, so save it.

The classic use is a pointer plus a **version tag**, to defeat the **ABA problem**: thread 1 reads top = A, gets preempted; thread 2 pops A, pops B, pushes A back; thread 1's CAS "top == A?" succeeds although the stack changed, and it installs a stale `next` pointer. With a counter that changes on every update, the 16-byte CAS fails. Here is a lock-free stack (a *Treiber stack*) that uses it:

```asm
// file: atomics/stack.S
# struct head { struct node *top; unsigned long tag; } __attribute__((aligned(16)));
# struct node { struct node *next; ... };
    .intel_syntax noprefix
    .text
    .global lf_push, lf_pop

# void lf_push(struct head *h, struct node *n)
lf_push:
    push    rbx
    mov     rax, qword ptr [rdi]        # rdx:rax = current {tag, top}; the two loads are
    mov     rdx, qword ptr [rdi + 8]    # not atomic together, but the CAS checks them
1:  mov     qword ptr [rsi], rax        # n->next = top
    mov     rbx, rsi                    # new top = n
    lea     rcx, [rdx + 1]              # new tag = tag + 1
    lock cmpxchg16b xmmword ptr [rdi]
    jne     1b                          # failed: rdx:rax now holds the fresh value
    pop     rbx
    ret

# struct node *lf_pop(struct head *h): NULL when empty
lf_pop:
    push    rbx
    mov     rax, qword ptr [rdi]
    mov     rdx, qword ptr [rdi + 8]
1:  test    rax, rax
    jz      2f                          # empty
    mov     rbx, qword ptr [rax]        # new top = top->next (top may be stale: the CAS decides)
    lea     rcx, [rdx + 1]
    lock cmpxchg16b xmmword ptr [rdi]
    jne     1b
2:  pop     rbx
    ret
    .section .note.GNU-stack,"",@progbits
```

The test pushes 1000 nodes, then four threads pop a node and push it back two million times each. If anything went wrong, nodes would be lost or duplicated:

```c
// file: atomics/stack_main.c
#include <pthread.h>
#include <stdio.h>

struct node { struct node *next; long value; };
struct head { struct node *top; unsigned long tag; } __attribute__((aligned(16)));
void lf_push(struct head *h, struct node *n);
struct node *lf_pop(struct head *h);

static struct head stack;
static struct node nodes[1000];

static void *worker(void *arg) {
    (void)arg;
    for (int i = 0; i < 2000000; i++) {
        struct node *n = lf_pop(&stack);
        if (n) lf_push(&stack, n);
    }
    return NULL;
}

int main(void) {
    for (int i = 0; i < 1000; i++) { nodes[i].value = i; lf_push(&stack, &nodes[i]); }
    pthread_t t[4];
    for (int i = 0; i < 4; i++) pthread_create(&t[i], NULL, worker, NULL);
    for (int i = 0; i < 4; i++) pthread_join(t[i], NULL);

    long count = 0, sum = 0;
    for (struct node *n; (n = lf_pop(&stack)) != NULL; ) { count++; sum += n->value; }
    printf("nodes = %ld, sum = %ld (expected 1000 and %d)\n", count, sum, 999 * 1000 / 2);
    printf("tag after all updates: %s\n", stack.tag > 1000 ? "many versions" : "?");
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 -pthread stack_main.c stack.S -o stack && ./stack
nodes = 1000, sum = 499500 (expected 1000 and 499500)
tag after all updates: many versions
```

A real lock-free stack also needs **safe memory reclamation** (hazard pointers, epochs or RCU): `lf_pop` reads `top->next` from a node that another thread may already have popped and freed. Here the nodes are never freed, so the read is always safe.

### 2.6 Spinlocks and `pause`

A spinlock is a word that is 0 when free and 1 when taken. **Lock** with a locked swap; **unlock** with a *plain store* of 0. On x86 a plain store is a release store (stores are not reordered with earlier loads or stores), so no barrier is needed, which surprises people coming from ARM, where unlock needs `stlr`.

Two details make a spinlock good instead of terrible:

1. **Test and test-and-set.** Each `xchg` takes the cache line in exclusive state. If waiting threads spin on `xchg`, the line bounces between cores on every iteration and slows down the owner too. Instead, spin on a plain *load* (the line stays shared in every waiter's cache) and try `xchg` only when the lock looks free.
2. **`pause`** inside the spin loop. It tells the core "this is a spin-wait": it saves power, gives the other hyper-thread more resources, and avoids a costly *memory-order machine clear* (pipeline flush) when the lock is finally released. Its latency varies a lot: about 10 cycles on older Intel cores, about 140 cycles from Skylake on (Intel *Optimization Reference Manual*), less on AMD. Never use a fixed count of `pause` as a time delay. (ARM64's closest equivalent is `yield`, or `wfe` with `sevl`.)

```asm
// file: atomics/spin.S
    .intel_syntax noprefix
    .text
    .global spin_lock, spin_unlock, spin_trylock

# void spin_lock(int *lock)
spin_lock:
    mov     eax, 1
    xchg    eax, dword ptr [rdi]        # try: atomically swap 1 in (implicitly locked)
    test    eax, eax
    jnz     2f                          # was already 1: wait
    ret                                 # was 0: we own it
2:  pause                               # spin-wait hint
    cmp     dword ptr [rdi], 0          # read-only spin: no cache-line ping-pong
    jne     2b
    jmp     spin_lock                   # looks free: try again

# void spin_unlock(int *lock)
spin_unlock:
    mov     dword ptr [rdi], 0          # a plain store is a release store on x86
    ret

# int spin_trylock(int *lock): 1 if acquired
spin_trylock:
    mov     eax, 1
    xchg    eax, dword ptr [rdi]
    xor     eax, 1                      # old 0 -> 1 (got it), old 1 -> 0
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: atomics/spin_main.c
#include <pthread.h>
#include <stdio.h>
void spin_lock(int *lock);
void spin_unlock(int *lock);
int spin_trylock(int *lock);

static int lock;
static long counter;     /* plain, non-atomic data protected by the lock */

static void *worker(void *arg) {
    (void)arg;
    for (int i = 0; i < 1000000; i++) {
        spin_lock(&lock);
        counter++;               /* the critical section */
        spin_unlock(&lock);
    }
    return NULL;
}

int main(void) {
    pthread_t t[4];
    for (int i = 0; i < 4; i++) pthread_create(&t[i], NULL, worker, NULL);
    for (int i = 0; i < 4; i++) pthread_join(t[i], NULL);
    printf("counter = %ld (expected 4000000)\n", counter);
    printf("trylock on a free lock: %d, ", spin_trylock(&lock));
    printf("again: %d\n", spin_trylock(&lock));
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 -pthread spin_main.c spin.S -o spin && ./spin
counter = 4000000 (expected 4000000)
trylock on a free lock: 1, again: 0
```

Why can the C code use a plain `counter++` inside the lock? Because `spin_lock` and `spin_unlock` are calls to functions the compiler cannot see. It must assume they read and write any global memory, so it cannot keep `counter` in a register across them. If you inline the lock with `asm`, you need the `"memory"` clobber to get the same effect (section 3.4).

Spinlocks are right in kernels (where the holder cannot be preempted) and for critical sections of a few dozen cycles. In user space a preempted lock holder makes every waiter burn its whole time slice. That is why user-space mutexes spin briefly and then **sleep in the kernel**: the futex.

### 2.7 Fences: `mfence`, `sfence`, `lfence`

| Instruction | What it orders | When you need it |
|---|---|---|
| `mfence` | all earlier loads and stores before all later ones; drains the store buffer | store→load ordering (the SB test); a `seq_cst` fence. A locked instruction does the same and is often cheaper |
| `sfence` | earlier stores before later stores | after **non-temporal** stores (`movnti`, `movntdq`, `movntps`) or writes to WC memory, before publishing a flag. Normal stores never need it |
| `lfence` | earlier loads before later loads, **and** no later instruction starts until all earlier ones have completed locally | as a **speculation barrier** (Spectre v1, section 6.7) and to order `rdtsc` (section 8.9). Never needed for normal memory ordering |

Non-temporal stores bypass the caches (they go to write-combining buffers), are weakly ordered, and are useful when you write large buffers you will not read soon. Here `sfence` is required before the flag store, or a consumer could see the flag before the data:

```asm
// file: atomics/nt.S
    .intel_syntax noprefix
    .text
    .global fill_nt

# void fill_nt(long *dst, long n_qwords, long value, int *ready_flag)
fill_nt:
1:  movnti  qword ptr [rdi], rdx        # non-temporal: bypasses the cache, weakly ordered
    add     rdi, 8
    dec     rsi
    jnz     1b
    sfence                              # make all NT stores visible before ...
    mov     dword ptr [rcx], 1          # ... the flag
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: atomics/nt_main.c
#include <stdio.h>
#include <stdlib.h>
void fill_nt(long *dst, long n_qwords, long value, int *ready_flag);

int main(void) {
    enum { N = 1 << 20 };
    long *buf = aligned_alloc(64, N * sizeof(long));
    int ready = 0;
    fill_nt(buf, N, 0x5a5a, &ready);
    long sum = 0;
    for (long i = 0; i < N; i++) sum += buf[i];
    printf("ready = %d, sum = %ld (expected %ld)\n", ready, sum, (long)N * 0x5a5a);
    free(buf);
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 nt_main.c nt.S -o nt && ./nt
ready = 1, sum = 24253562880 (expected 24253562880)
```

Instructions that **fully serialize** the pipeline (stronger than any fence): `cpuid`, `iret`, writes to control registers, `wrmsr` (most MSRs), and, on CPUs that have it (Intel Sapphire Rapids and Alder Lake and later), `serialize`. You need them only for self-modifying code across cores and similar system tasks.

### 2.8 A futex-based mutex in assembly

A **futex** (*fast user-space mutex*) is a 32-bit word in user memory plus two system calls (`futex(2)`, syscall number 202 on x86-64):

- `FUTEX_WAIT(addr, val)`: if `*addr == val`, sleep until woken; otherwise return immediately with `EAGAIN`. The check and the sleep are atomic with respect to `FUTEX_WAKE`, so no wake-up is lost.
- `FUTEX_WAKE(addr, n)`: wake up to `n` threads sleeping on `addr`.

The `_PRIVATE` variants (`FUTEX_WAIT_PRIVATE = 128`, `FUTEX_WAKE_PRIVATE = 129`) are faster for memory not shared between processes.

The uncontended path never enters the kernel: it is one `lock cmpxchg`. This is the three-state mutex from Ulrich Drepper's paper *Futexes Are Tricky*: 0 = unlocked, 1 = locked with no waiters, 2 = locked and maybe waiters. Remember the `syscall` rules from [guide 03](03-functions-abi-and-os.md): number in `rax`, arguments in `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`, and the instruction **destroys `rcx` and `r11`**.

```asm
// file: atomics/futex_mutex.S
    .intel_syntax noprefix
    .equ    SYS_futex, 202
    .equ    FUTEX_WAIT_PRIVATE, 128
    .equ    FUTEX_WAKE_PRIVATE, 129
    .text
    .global mutex_lock, mutex_unlock

# void mutex_lock(int *m)          states: 0 free, 1 locked, 2 locked + waiters
mutex_lock:
    xor     eax, eax
    mov     ecx, 1
    lock cmpxchg dword ptr [rdi], ecx   # fast path: 0 -> 1
    jnz     1f
    ret                                 # got it without a system call
1:  cmp     eax, 2                      # eax = the value we saw (1 or 2)
    je      3f                          # already marked "waiters": go to sleep
2:  mov     eax, 2
    xchg    eax, dword ptr [rdi]        # mark "locked + waiters"; old value in eax
    test    eax, eax
    jz      4f                          # it was free: we own it now (in state 2, which is safe)
3:  mov     esi, FUTEX_WAIT_PRIVATE     # futex(m, FUTEX_WAIT_PRIVATE, 2, NULL)
    mov     edx, 2                      # sleep only if *m is still 2
    xor     r10d, r10d                  # no timeout
    mov     eax, SYS_futex
    syscall                             # rdi (= m) survives; rcx and r11 do not
    jmp     2b                          # woken up (or EAGAIN): try again
4:  ret

# void mutex_unlock(int *m)
mutex_unlock:
    mov     eax, -1
    lock xadd dword ptr [rdi], eax      # atomic decrement, eax = old value
    cmp     eax, 1
    jne     1f                          # old was 2: somebody may be sleeping
    ret                                 # old was 1: nobody waits, done
1:  mov     dword ptr [rdi], 0          # release the lock ...
    mov     esi, FUTEX_WAKE_PRIVATE     # ... and wake one waiter: futex(m, WAKE, 1)
    mov     edx, 1
    mov     eax, SYS_futex
    syscall
    ret
    .section .note.GNU-stack,"",@progbits
```

The test uses a slightly longer critical section, so threads really contend and sleep. It also counts how many `futex` system calls the whole run made, with `strace -c`; the exact number varies, but it is far smaller than the number of lock operations, because most of them take the fast path.

```c
// file: atomics/mutex_main.c
#include <pthread.h>
#include <stdio.h>
void mutex_lock(int *m);
void mutex_unlock(int *m);

static int m;
static long counter, checksum;

static void *worker(void *arg) {
    long id = (long)arg;
    for (int i = 0; i < 200000; i++) {
        mutex_lock(&m);
        counter++;
        checksum += id;          /* two updates that must stay consistent */
        mutex_unlock(&m);
    }
    return NULL;
}

int main(void) {
    pthread_t t[4];
    for (long i = 0; i < 4; i++) pthread_create(&t[i], NULL, worker, (void *)i);
    for (int i = 0; i < 4; i++) pthread_join(t[i], NULL);
    printf("counter = %ld (expected 800000), checksum = %ld (expected 1200000), m = %d\n",
           counter, checksum, m);
    return 0;
}
```

```console
$ cd atomics
$ gcc -O2 -pthread mutex_main.c futex_mutex.S -o mutex && ./mutex
counter = 800000 (expected 800000), checksum = 1200000 (expected 1200000), m = 0
$ strace -f -c -e trace=futex ./mutex 2>&1 | grep -E 'counter|futex$'
counter = 800000 (expected 800000), checksum = 1200000 (expected 1200000), m = 0
<any> futex
```

glibc's `pthread_mutex_lock` uses exactly this idea (with more states for robust, recursive and priority-inheritance mutexes), and so do Rust's `std::sync::Mutex` on Linux and C++ `std::mutex`.

### 2.9 What C11 atomics compile to

Compilers map C11/C++11 atomics to x86 like this:

| C11 operation | x86-64 code | Why |
|---|---|---|
| `load` (relaxed, acquire, seq_cst) | `mov` | all loads are acquire loads |
| `store` relaxed / release | `mov` | all stores are release stores |
| `store` seq_cst | `xchg [m], r` (older compilers: `mov` + `mfence`) | must not pass later loads |
| `fetch_add`/`fetch_sub` | `lock xadd` | |
| `fetch_add`, result unused | `lock add` (or `lock inc`) | cheaper, no register result |
| `fetch_or/and/xor`, result used | `lock cmpxchg` loop | no x86 instruction returns the old value |
| `fetch_or(1 << k) & (1 << k)` | `lock bts` + `setc` | the compiler spots the single-bit test |
| `exchange` | `xchg` | |
| `compare_exchange_strong/weak` | `lock cmpxchg` | weak and strong are the same on x86 (no spurious failure) |
| `atomic_thread_fence(seq_cst)` | `lock or qword ptr [rsp], 0` (GCC) or `mfence` | a locked no-op is a full barrier |
| `atomic_thread_fence(acquire/release/acq_rel)` | nothing (only a compiler barrier) | TSO already provides it |
| 16-byte atomics | a call to `__atomic_*_16` in libatomic | see below |

Here is the real output of GCC 16.2 for a set of small functions:

```c
// file: c11/c11.c
#include <stdatomic.h>
#include <stdbool.h>
atomic_int a;
_Atomic __int128 w;
int  load_relaxed(void)   { return atomic_load_explicit(&a, memory_order_relaxed); }
int  load_seq_cst(void)   { return atomic_load(&a); }
void store_release(int v) { atomic_store_explicit(&a, v, memory_order_release); }
void store_seq_cst(int v) { atomic_store(&a, v); }
int  fetch_add(int v)     { return atomic_fetch_add(&a, v); }
void add_only(int v)      { atomic_fetch_add(&a, v); }
int  fetch_or(int v)      { return atomic_fetch_or(&a, v); }
bool set_bit3(void)       { return atomic_fetch_or(&a, 8) & 8; }
int  exchange(int v)      { return atomic_exchange(&a, v); }
bool cas(int *exp, int v) { return atomic_compare_exchange_strong(&a, exp, v); }
void fence_seq_cst(void)  { atomic_thread_fence(memory_order_seq_cst); }
void fence_acq_rel(void)  { atomic_thread_fence(memory_order_acq_rel); }
__int128 load128(void)    { return atomic_load(&w); }
```

The `grep` drops the assembler directives (they start with a dot and a lowercase letter) and the data labels, so only code remains:

```console
$ cd c11
$ gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables -fcf-protection=none c11.c -o - | grep -v -E '^\s*\.[a-z]|^"(a|w)":'
"load_relaxed":
	mov	eax, DWORD PTR "a"[rip]
	ret
"load_seq_cst":
	mov	eax, DWORD PTR "a"[rip]
	ret
"store_release":
	mov	DWORD PTR "a"[rip], edi
	ret
"store_seq_cst":
	xchg	edi, DWORD PTR "a"[rip]
	ret
"fetch_add":
	mov	eax, edi
	lock xadd	DWORD PTR "a"[rip], eax
	ret
"add_only":
	lock add	DWORD PTR "a"[rip], edi
	ret
"fetch_or":
	mov	eax, DWORD PTR "a"[rip]
.L9:
	mov	ecx, eax
	mov	edx, eax
	or	ecx, edi
	lock cmpxchg	DWORD PTR "a"[rip], ecx
	jne	.L9
	mov	eax, edx
	ret
"set_bit3":
	lock bts	DWORD PTR "a"[rip], 3
	setc	al
	ret
"exchange":
	mov	eax, edi
	xchg	eax, DWORD PTR "a"[rip]
	ret
"cas":
	mov	eax, DWORD PTR [rdi]
	lock cmpxchg	DWORD PTR "a"[rip], esi
	je	.L14
	mov	DWORD PTR [rdi], eax
.L14:
	sete	al
	ret
"fence_seq_cst":
	lock or	QWORD PTR [rsp], 0
	ret
"fence_acq_rel":
	ret
"load128":
	mov	esi, 5
	mov	edi, OFFSET FLAT:"w"
	jmp	"__atomic_load_16"
```

Things to notice:

- **GCC 16 puts symbol names in double quotes** in Intel-syntax output (`"a"[rip]`). This avoids clashes between symbol names and register names: a global variable called `rax` would otherwise be read as the register. Older GCC versions print `a[rip]`.
- `load_seq_cst` is a plain `mov`: the cost of sequential consistency is paid by the *store* (`xchg`).
- `fetch_or` needs a CAS loop. Look at how it handles failure: `lock cmpxchg` reloaded `eax`, and the loop jumps straight back without a new load.
- `fence_acq_rel` is just `ret`: on x86 it only stops the *compiler* from moving memory accesses.
- `load128` is a call (a tail call, `jmp`) into libatomic, even though the CPU has `cmpxchg16b`. libatomic chooses at run time: on CPUs where Intel and AMD document that aligned 16-byte SSE/AVX loads and stores are atomic, it uses `vmovdqa`; otherwise `lock cmpxchg16b`. Link with `-latomic` when you use 16-byte atomics. Clang also calls `__atomic_load_16` here and warns that the operation is not lock-free; with `-mcx16`, Clang inlines `lock cmpxchg16b` instead.

Clang 23 produces almost the same code; the visible differences are the fence (`lock or dword ptr [rsp - 64], 0`, below the stack pointer so it does not touch a cache line the function is using) and the syntax of the symbol references (`[rip + a]`).

How do the same operations look on ARM64? Plain `ldr`/`str` are *relaxed* there, so acquire and release need `ldar`/`stlr`, and every read-modify-write is an `ldaxr`/`stlxr` loop or an LSE instruction such as `ldaddal`. See section 20 of the [ARM64 guide](../arm64-assembly-guide.md). Code that "works on x86" because of TSO often breaks on ARM: always use the right C11 memory order even if x86 ignores it.

## 3. Inline assembly in GCC and Clang

Inline assembly puts a few instructions *inside* a C or C++ function. The compiler still allocates registers, inlines and optimizes the surrounding code; your job is to describe exactly what the instructions read, write and destroy. Get the description wrong and the code works at `-O0` and breaks at `-O2`.

Use it sparingly. Before reaching for `asm`, check whether a **builtin or intrinsic** exists (`__builtin_popcountll`, `__builtin_ia32_pause`, `_mm_crc32_u64`, `__rdtsc`, `_xgetbv`; see [guide 04](04-floating-point-and-simd.md) for SIMD intrinsics). The compiler understands intrinsics, can schedule them and can constant-fold them. Inline asm is for things that have no intrinsic: special instructions, system calls, exact instruction sequences (lock implementations, kernel entry code), and teaching.

### 3.1 Basic asm and extended asm

**Basic asm** has only a template string. The compiler pastes it into its output and knows nothing else:

```c
asm("nop");                          /* fine */
asm volatile("pause");               /* fine */
```

Basic asm cannot use C variables, and the compiler assumes it touches no registers and no memory. It is useful only at file scope (to define a whole function in assembly) and for instructions with no operands.

**Extended asm** has up to four lists after the template, separated by colons:

```c
asm [volatile] [goto] ( "template"
                      : output operands        /* "=r"(x), "+m"(y) ...           */
                      : input operands         /* "r"(a), "i"(42) ...            */
                      : clobbers               /* "cc", "memory", "rcx", "r11"  */
                      : goto labels );         /* only with asm goto             */
```

In the template, `%0`, `%1` … name the operands in order (outputs first, then inputs), or `%[name]` for named operands. `%%` is a literal `%` (needed for AT&T register names such as `%%rax`).

The template is **AT&T syntax by default**, because that is GCC's default output syntax and inline asm text is pasted into it. This is what the Linux kernel, glibc and most real code use. Section 3.8 shows Intel-syntax inline asm. (AT&T is explained in [guide 01](01-foundations-and-toolchain.md): `op src, dst`, `%` before registers, `$` before immediates, size suffixes `b`/`w`/`l`/`q`.)

A first example: three ways to add.

```c
// file: inline/first.c
#include <stdio.h>

int main(void) {
    long a = 40, b = 2, sum;

    /* "=r": write-only output in any general register; "r": input in a register */
    asm("movq %1, %0\n\t"
        "addq %2, %0"
        : "=r"(sum)
        : "r"(a), "r"(b));
    printf("sum = %ld\n", sum);

    /* "+r": read-write operand; the input value is the variable's value */
    asm("addq %1, %0" : "+r"(a) : "r"(b));
    printf("a   = %ld\n", a);

    /* "i": an immediate; named operands make long templates readable */
    asm("imulq %[k], %[x], %[x]" : [x] "+r"(b) : [k] "i"(100));
    printf("b   = %ld\n", b);
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 first.c -o first && ./first
sum = 42
a   = 42
b   = 200
```

Each line of a multi-instruction template ends with `\n\t`, so the generated `.s` file has one instruction per line and stays readable.

### 3.2 What the compiler sees

The best way to understand extended asm is to look at what the compiler substitutes for the operands. The comment character `#` lets us write a template that only *prints* the operands into the `.s` file:

```c
// file: inline/mods.c
#include <immintrin.h>
void show(long x, double d, __m256 v) {
    asm volatile("# a: %0 | b: %b0 | h: %h0 | w: %w0 | k: %k0 | q: %q0" :: "a"(x));
    asm volatile("# imm: %0 | c: %c0 | n: %n0" :: "i"(42));
    asm volatile("# mem: %0 | a: %a1" :: "m"(x), "r"(&x));
    asm volatile("# x: %0 | t: %t0 | g: %g0 | x-mod: %x1" :: "x"(d), "x"(v));
    asm volatile("# z: %z0 %z1 %z2" :: "r"(x), "r"((int)x), "r"((short)x));
    asm volatile("# V: %V0" :: "r"(x));
}
```

```console
$ cd inline
$ gcc -O2 -mavx -S mods.c -o - | grep -E '^\s+# '
	# a: %rax | b: %al | h: %ah | w: %ax | k: %eax | q: %rax
	# imm: $42 | c: 42 | n: -42
	# mem: -8(%rsp) | a: (%rdx)
	# x: %xmm0 | t: %ymm0 | g: %zmm0 | x-mod: %xmm1
	# z: q l w
	# V: rdi
$ gcc -O2 -mavx -S -masm=intel mods.c -o - | grep -E '^\s+# '
	# a: rax | b: al | h: ah | w: ax | k: eax | q: rax
	# imm: 42 | c: 42 | n: -42
	# mem: QWORD PTR [rsp-8] | a: [rdx]
	# x: xmm0 | t: ymm0 | g: zmm0 | x-mod: xmm1
	# z:
	# V: rdi
```

This listing *is* the table of x86 **operand modifiers**:

| Modifier | Prints | Typical use |
|---|---|---|
| (none) | the operand in its natural size and syntax | |
| `%b0` `%h0` `%w0` `%k0` `%q0` | 8-bit low, 8-bit high, 16-, 32-, 64-bit name of the register | use one variable at several widths: `movzbl %b0, %k0` |
| `%c0` | a constant without `$` | inside addresses and directives: `.byte %c0`, `%c0(%1)` |
| `%n0` | the negated constant | |
| `%a0` | the operand as an address (`(%rdx)`) | `prefetcht0 %a0` with a pointer in a register |
| `%x0` `%t0` `%g0` | the `xmm`, `ymm`, `zmm` name of a vector register | mix widths in AVX code |
| `%z0` | the AT&T size suffix for the operand (`b`/`w`/`l`/`q`); empty in Intel mode | `"add%z0 %1, %0"` works for any integer type |
| `%V0` | the register name with no `%` | build names in macros |
| `%l0` | a label in `asm goto` (section 3.7) | |
| `%=` | a number unique to this asm instance | unique labels: `"loop%=:"` |

Note that `"a"(x)` really put `x` in `rax` (the function's argument arrived in `rdi`; the compiler added a `mov`). Also note `mem: -8(%rsp)`: the compiler stored `x` in the **red zone** below the stack pointer, because the function calls nothing. Section 3.9 explains why that matters for inline asm.

### 3.3 Constraints

A **constraint** tells the compiler where an operand may live.

| Constraint | Meaning |
|---|---|
| `r` | any general-purpose register |
| `q` | a register with an 8-bit low part (all of them in 64-bit mode) |
| `a` `b` `c` `d` | `rax`, `rbx`, `rcx`, `rdx` (or their narrower parts, by type) |
| `S` `D` | `rsi`, `rdi` |
| `A` | `rdx:rax` pair (a 128-bit value in 64-bit code) |
| `m` | a memory operand (any addressing mode) |
| `o` | an *offsettable* memory operand (you may add a constant to it) |
| `i` | an immediate integer, may be a symbolic address |
| `n` | an immediate integer with a known numeric value |
| `e` | a 32-bit signed immediate (what 64-bit instructions accept) |
| `Z` | a 32-bit unsigned immediate |
| `I` `J` `K` `L` `M` `N` | ranges: 0–31, 0–63, signed 8-bit, `0xff`/`0xffff`, 0–3 (`lea` scale), 0–255 (`in`/`out` port) |
| `g` | register, memory or immediate: any of `r`, `m`, `i` |
| `x` | an SSE register `xmm0`–`xmm15` |
| `v` | any SSE/AVX register, including `xmm16`–`xmm31` with AVX-512 |
| `Yz` | `xmm0` specifically (for `blendvps` and friends) |
| `k` | an AVX-512 mask register |
| `t` `u` | top and second x87 stack register |
| `0`, `1`, … | "the same location as operand N" (a *matching* constraint) |
| `=@cc`*cond* | a flag output: the variable becomes `1` if condition *cond* holds |

Constraint **modifiers** go in front:

| Modifier | Meaning |
|---|---|
| `=` | write-only output: the old value is not read, so the compiler may give it the same register as an input |
| `+` | read-write output: the value is read and written |
| `&` | **early clobber**: this output is written before all inputs have been read, so it must not share a register with any input (section 3.5) |
| `%` | this operand and the next are commutative (the compiler may swap them) |

Specific-register constraints are needed when an instruction uses fixed registers. Here are four classics: `cpuid` (inputs in `eax`/`ecx`, outputs in `eax`/`ebx`/`ecx`/`edx`), `rdtsc` (output split in `edx:eax`), `rep movsb` (`rdi`, `rsi`, `rcx`, all modified), and a flag output.

```c
// file: inline/fixed.c
#include <stdint.h>
#include <stdio.h>
#include <string.h>

static void cpuid(uint32_t leaf, uint32_t sub, uint32_t r[4]) {
    asm volatile("cpuid"
                 : "=a"(r[0]), "=b"(r[1]), "=c"(r[2]), "=d"(r[3])
                 : "a"(leaf), "c"(sub));
}

static uint64_t rdtsc(void) {
    uint32_t lo, hi;
    asm volatile("rdtsc" : "=a"(lo), "=d"(hi));     /* EDX:EAX = time-stamp counter */
    return (uint64_t)hi << 32 | lo;
}

static void copy_bytes(void *dst, const void *src, size_t n) {
    /* rep movsb reads rsi, rdi, rcx and changes all three: so they are "+" operands.
       It reads and writes memory the compiler cannot see through the pointers: "memory". */
    asm volatile("rep movsb"
                 : "+D"(dst), "+S"(src), "+c"(n)
                 :
                 : "memory");
}

static int bit_is_set(uint64_t word, unsigned bit) {
    int carry;
    asm("btq %2, %1" : "=@ccc"(carry) : "r"(word), "r"((uint64_t)bit));  /* CF -> carry */
    return carry;
}

int main(void) {
    uint32_t r[4];
    char vendor[13];
    cpuid(0, 0, r);
    memcpy(vendor, &r[1], 4); memcpy(vendor + 4, &r[3], 4); memcpy(vendor + 8, &r[2], 4);
    vendor[12] = 0;
    printf("vendor: %s, max leaf >= 7: %s\n", vendor, r[0] >= 7 ? "yes" : "no");

    cpuid(7, 0, r);
    printf("AVX2: %u, AVX-512F: %u, CET_SS: %u, CET_IBT: %u\n",
           r[1] >> 5 & 1, r[1] >> 16 & 1, r[2] >> 7 & 1, r[3] >> 20 & 1);

    uint64_t t0 = rdtsc(), t1 = rdtsc();
    printf("rdtsc increases: %s\n", t1 > t0 ? "yes" : "no");

    char dst[16] = {0};
    copy_bytes(dst, "inline asm!", 12);
    printf("copied: %s\n", dst);
    printf("bit 3 of 0x8: %d, bit 2: %d\n", bit_is_set(8, 3), bit_is_set(8, 2));
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 fixed.c -o fixed && ./fixed
vendor: GenuineIntel, max leaf >= 7: yes
AVX2: 1, AVX-512F: 0, CET_SS: 0, CET_IBT: 0
rdtsc increases: yes
copied: inline asm!
bit 3 of 0x8: 1, bit 2: 0
```

This also confirms what the test machine (Core i7-9750H, Coffee Lake) has: AVX2, but no AVX-512 and no CET (section 6.6).

The `x` constraint passes SSE registers. Here `sqrtsd` and an `addpd` on a vector type:

```c
// file: inline/sse.c
#include <stdio.h>
typedef double v2d __attribute__((vector_size(16)));

int main(void) {
    double x = 2.0, root;
    asm("sqrtsd %1, %0" : "=x"(root) : "x"(x));
    v2d a = {1.5, 2.5}, b = {10, 20};
    asm("addpd %1, %0" : "+x"(a) : "x"(b));
    printf("sqrt(2) = %.6f, a = {%g, %g}\n", root, a[0], a[1]);
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 sse.c -o sse && ./sse
sqrt(2) = 1.414214, a = {11.5, 22.5}
```

**Specific registers that have no letter** (`r8`–`r15`) are requested with a *local register variable*. That is the only reliable way to write a system call with four or more arguments, because the fourth argument goes in `r10`:

```c
// file: inline/sys.c
#include <stdio.h>

static long sys4(long n, long a1, long a2, long a3, long a4) {
    register long r10 asm("r10") = a4;        /* only guaranteed for asm operands */
    long ret;
    asm volatile("syscall"
                 : "=a"(ret)
                 : "a"(n), "D"(a1), "S"(a2), "d"(a3), "r"(r10)
                 : "rcx", "r11", "memory");   /* the kernel destroys rcx and r11 */
    return ret;
}

int main(void) {
    static const char msg[] = "hello from a raw syscall\n";
    long n = sys4(1 /* write */, 1, (long)msg, sizeof msg - 1, 0);
    long bad = sys4(1, 99 /* bad fd */, (long)msg, 1, 0);
    printf("write returned %ld, bad fd returned %ld (-EBADF)\n", n, bad);
    /* pread64(fd, buf, count, offset): the offset is the 4th argument, in r10 */
    char buf[8] = {0};
    long fd = sys4(2 /* open */, (long)"/proc/self/comm", 0, 0, 0);
    long got = sys4(17 /* pread64 */, fd, (long)buf, 3, 1);
    printf("pread64(offset 1) read %ld bytes: \"%s\"\n", got, buf);
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 sys.c -o sys && ./sys
hello from a raw syscall
write returned 25, bad fd returned -9 (-EBADF)
pread64(offset 1) read 3 bytes: "ys
"
```

`/proc/self/comm` contains `sys\n`, so reading 3 bytes from offset 1 gives `ys\n`: the newline is the third byte.

### 3.4 Clobbers: registers, `"cc"` and `"memory"`

The clobber list names everything the template destroys that is not an output:

- **register names** (`"rcx"`, `"r11"`, `"xmm0"`): the compiler will not keep anything there across the asm;
- **`"cc"`**: the flags are modified. On x86 GCC assumes every asm clobbers the flags anyway, but write it: it documents the code and is required on other targets;
- **`"memory"`**: the asm may read or write memory not named in the operands. The compiler must write values held in registers back to memory before the asm, and reload them after it. It is also a **compiler barrier**: no memory access is moved across the asm. `asm volatile("" ::: "memory")` is the classic barrier with zero instructions.

What happens without `"memory"`? The compiler believes the asm only reads the *pointer* value, not the memory it points to:

```c
// file: inline/clobber.c
#include <stdio.h>

__attribute__((noinline)) int no_clobber(void) {
    int x = 1;
    asm volatile("movl $42, (%0)" : : "r"(&x));              /* writes x behind GCC's back */
    return x;
}

__attribute__((noinline)) int with_clobber(void) {
    int x = 1;
    asm volatile("movl $42, (%0)" : : "r"(&x) : "memory");
    return x;
}

__attribute__((noinline)) int with_m_output(void) {
    int x = 1;
    asm("movl $42, %0" : "=m"(x));                           /* best: say exactly what is written */
    return x;
}

int main(void) {
    printf("no clobber: %d, \"memory\" clobber: %d, \"=m\" output: %d\n",
           no_clobber(), with_clobber(), with_m_output());
    return 0;
}
```

```console
$ cd inline
$ gcc -O0 clobber.c -o clobber0 && ./clobber0
no clobber: 42, "memory" clobber: 42, "=m" output: 42
$ gcc -O2 clobber.c -o clobber2 && ./clobber2
no clobber: 1, "memory" clobber: 42, "=m" output: 42
$ objdump -d --no-show-raw-insn -M intel clobber2 | grep -A4 '<no_clobber>:'
<any> <no_clobber>:
<any>	lea    rax,[rsp-0x4]
<any>	mov    DWORD PTR [rax],0x2a
<any>	mov    eax,0x1
<any>	ret
```

At `-O2` the compiler stores 42 into `x` (the asm runs), then returns the constant 1 it "knows" `x` holds. This is the typical inline-asm bug: correct at `-O0`, wrong at `-O2`. The best fix is the precise one (`"=m"(x)`, or `"+m"(*p)` for memory through a pointer). `"memory"` is the big hammer: correct, but it forces every variable out of registers.

### 3.5 Early clobber (`&`)

An output marked only `=` may be given **the same register as an input**: the compiler assumes the asm reads all inputs before it writes any output (true for a single instruction). If your template writes the output first and reads an input later, mark the output `=&`:

```c
// file: inline/early.c
#include <stdio.h>

__attribute__((noinline)) long add_100_bad(long a, long b) {
    long out;
    asm("movq $100, %0\n\t"     /* writes the output ...            */
        "addq %1, %0\n\t"       /* ... before these inputs are read */
        "addq %2, %0"
        : "=r"(out) : "r"(a * 3), "r"(b * 5));
    return out;
}

__attribute__((noinline)) long add_100_good(long a, long b) {
    long out;
    asm("movq $100, %0\n\t"
        "addq %1, %0\n\t"
        "addq %2, %0"
        : "=&r"(out) : "r"(a * 3), "r"(b * 5));
    return out;
}

int main(void) {
    printf("100 + 1*3 + 2*5 = %ld (bad), %ld (good)\n", add_100_bad(1, 2), add_100_good(1, 2));
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 early.c -o early && ./early
100 + 1*3 + 2*5 = 210 (bad), 113 (good)
$ objdump -d --no-show-raw-insn -M intel early | grep -A6 '<add_100_bad>:'
<any> <add_100_bad>:
<any>	lea    rax,[rdi+rdi*2]
<any>	lea    rdx,[rsi+rsi*4]
<any>	mov    rax,0x64
<any>	add    rax,rax
<any>	add    rax,rdx
<any>	ret
```

The disassembly shows the bug: `a * 3` and the output both got `rax`, so the first `mov` destroyed the input and the result became `100 + 100 + 10`. With `=&r` the output gets its own register.

### 3.6 `volatile`, and when the compiler deletes or moves your asm

The compiler treats an extended asm like a pure function of its inputs:

- if none of its outputs is used, it may **delete** it;
- if it is called twice with the same inputs, it may **merge** the two;
- it may **move** it out of a loop or across other code.

`asm volatile` forbids deleting and merging (and moving it across other volatile operations). Use it for anything with side effects: I/O, `rdtsc`, `cpuid` when used for serialization, `syscall`, `pause`, barriers. An asm with no outputs is implicitly volatile.

`volatile` does **not** stop the compiler from moving ordinary memory accesses across the asm: that is what the `"memory"` clobber is for. And neither keyword orders anything at the *hardware* level: for that you need the instructions themselves (`lock`, `mfence`, section 2).

```c
// file: inline/volatile.c
#include <stdint.h>
#include <stdio.h>

/* rdtsc returns EDX:EAX; combine them into rax inside the asm */
static inline uint64_t tsc_plain(void) {
    uint64_t r;
    asm("rdtsc\n\tshlq $32, %%rdx\n\torq %%rdx, %0" : "=a"(r) : : "rdx");
    return r;
}

static inline uint64_t tsc_volatile(void) {
    uint64_t r;
    asm volatile("rdtsc\n\tshlq $32, %%rdx\n\torq %%rdx, %0" : "=a"(r) : : "rdx");
    return r;
}

int main(void) {
    uint64_t a = tsc_plain(), b = tsc_plain();         /* same inputs (none): merged */
    uint64_t c = tsc_volatile(), d = tsc_volatile();   /* two real rdtsc */
    tsc_plain();                                       /* result unused: deleted */
    printf("plain: b - a = %llu, volatile: d - c > 0: %s\n",
           (unsigned long long)(b - a), d > c ? "yes" : "no");
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 volatile.c -o volatile && ./volatile
plain: b - a = 0, volatile: d - c > 0: yes
$ objdump -d volatile | grep -c rdtsc
2
```

Only **two** `rdtsc` instructions are left for five calls. The compiler merged the two plain calls into one, then saw that `b - a` is always 0, so it did not need the result at all and deleted that asm too, together with the third, unused call. Clang 23 gives the same result.

### 3.7 `asm goto`

`asm goto` may jump to C labels listed after the fourth colon. In the template, refer to them as `%l[name]` (or `%lN`, where N counts operands first, then labels). Since GCC 11 and Clang 11, `asm goto` may also have outputs. The compiler assumes the asm falls through to the next statement; on the jump paths, only rely on outputs you set on those paths (the GCC manual recommends `+` for values that must be valid everywhere).

The classic use is a branch the compiler does not need to understand. Linux uses it for *static keys* (a `jmp` patched to a `nop` at run time). Here is overflow detection with the hardware `OF` flag:

```c
// file: inline/goto.c
#include <stdbool.h>
#include <stdio.h>

static inline bool add_overflows(long a, long b, long *sum) {
    asm goto("addq %[b], %[a]\n\t"
             "jo %l[overflow]"
             : [a] "+r"(a)              /* outputs in asm goto: GCC 11+, Clang 11+ */
             : [b] "r"(b)
             : "cc"
             : overflow);
    *sum = a;
    return false;
overflow:
    return true;
}

int main(void) {
    long s;
    if (!add_overflows(40, 2, &s)) printf("40 + 2 = %ld\n", s);
    if (add_overflows(0x7fffffffffffffffL, 1, &s)) printf("LONG_MAX + 1 overflows\n");
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 goto.c -o goto_gcc && ./goto_gcc
40 + 2 = 42
LONG_MAX + 1 overflows
$ clang -O2 goto.c -o goto_clang && ./goto_clang
40 + 2 = 42
LONG_MAX + 1 overflows
```

(In real code, use `__builtin_add_overflow`: the compiler generates the same `add`/`jo` and understands it.)

### 3.8 Intel syntax in inline asm

There are three ways to write the template in Intel syntax.

**1. Compile with `-masm=intel`.** The compiler then emits Intel syntax, so templates must be Intel too, and operands are substituted in Intel form (`rax`, `DWORD PTR [rsp-4]`). The catch: the same source no longer compiles *without* the flag, so never do this in a header other people include. Clang supports `-masm=intel` for inline asm as well.

**2. Dialect alternatives** `{att|intel}`: GCC picks the half that matches `-masm`. This is how GCC's own headers stay portable. Clang only partly supports this, so test it with both compilers.

**3. Switch syntax inside the template** with `.intel_syntax noprefix` and back with `.att_syntax prefix`. This only works with register operands that you write yourself, because the compiler still substitutes `%0` in AT&T form (`%rax`) — so it is fragile. Avoid it.

```c
// file: inline/intel.c
#include <stdio.h>

static long scale_add(long base, long idx) {
    long r;
#ifdef __INTEL_SYNTAX_TEMPLATES
    asm("lea %0, [%1 + %2*8 + 16]" : "=r"(r) : "r"(base), "r"(idx));
#else
    /* works with and without -masm=intel */
    asm("{leaq 16(%1,%2,8), %0|lea %0, [%1 + %2*8 + 16]}" : "=r"(r) : "r"(base), "r"(idx));
#endif
    return r;
}

static void store42(int *p) {
    /* memory operands: write the size yourself, "dword ptr %0" works with GCC and Clang */
#ifdef __INTEL_SYNTAX_TEMPLATES
    asm("mov dword ptr %0, 42" : "=m"(*p));
#else
    asm("{movl $42, %0|mov dword ptr %0, 42}" : "=m"(*p));
#endif
}

int main(void) {
    int x = 0;
    store42(&x);
    printf("lea: %ld, store: %d\n", scale_add(1000, 3), x);
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 intel.c -o i1 && ./i1
lea: 1040, store: 42
$ gcc -O2 -masm=intel intel.c -o i2 && ./i2
lea: 1040, store: 42
$ gcc -O2 -masm=intel -D__INTEL_SYNTAX_TEMPLATES intel.c -o i3 && ./i3
lea: 1040, store: 42
$ clang -O2 -masm=intel -D__INTEL_SYNTAX_TEMPLATES intel.c -o i4 && ./i4
lea: 1040, store: 42
```

A surprise with Clang: it prints an `m` operand in Intel mode *without* a size (`[rsp - 4]`), while GCC prints `DWORD PTR [rsp-4]`. So `mov %0, 42` assembles with GCC but Clang says `ambiguous operand size for instruction 'mov'`. Writing `dword ptr %0` works with both (GCC's assembler accepts the doubled size keyword).

**MSVC and MS-style blocks.** Microsoft's compiler supports `__asm { ... }` blocks only for 32-bit x86; **64-bit MSVC has no inline assembly at all**. On Windows x64 you use intrinsics (`__cpuid`, `__rdtsc`, `_InterlockedCompareExchange128`, `__readgsqword`) or put the code in a separate MASM (`ml64`) file (section 9.3). Clang, however, accepts MS-style blocks on x86-64 with `-fasm-blocks` (GCC does not):

```c
// file: inline/msblock.c
#include <stdio.h>
int main(void) {
    int a = 20, b = 22, r;
    __asm {
        mov eax, a          // C variables by name; the compiler works out the operands
        add eax, b
        mov r, eax
    }
    printf("%d\n", r);
    return 0;
}
```

```console
$ cd inline
$ clang -fasm-blocks msblock.c -o msblock && ./msblock
42
```

### 3.9 Labels, the red zone and other traps

- **Labels.** The compiler may inline or unroll your function, so the template can appear several times in one `.s` file, and a named label like `loop:` is then defined twice. Use local numeric labels (`1:` … `jnz 1b`) or `%=` (`"loop%=:"`).
- **Do not jump out of an asm** (except with `asm goto`), and do not change `rsp` without restoring it.
- **The red zone.** In the System V ABI, a function that calls nothing may use the 128 bytes *below* `rsp` without moving `rsp` (section 3.2 showed GCC putting `x` at `-8(%rsp)`). A `push` or `call` inside your asm writes exactly there and corrupts the compiler's data. If you must push or call, first `sub $128, %rsp` (and add it back), or compile with `-mno-red-zone` (the Linux kernel does). A `call` from asm also needs a 16-byte aligned stack and must clobber every caller-saved register.
- **Don't modify input-only operands.** If the template changes an input register, make it a `+` operand or copy it first; the compiler may reuse that register's value afterwards.
- **Type sizes matter.** The operand width comes from the C type: an `int` in `"r"` becomes `%eax`, not `%rax`. Mixing them (`addq %1, %0` with an `int` operand) gives an assembler error, or silently wrong code with `%k`/`%q` misuse.
- **The size estimate.** GCC estimates the size of an asm by counting lines and `;`. A huge template can stop inlining or break short-branch distances in very rare cases; `asm inline(...)` (GCC 9+) tells it to treat the asm as small.

Here is a template inlined twice with a local numeric label, so the label is defined twice in the same `.s` file without error:

```c
// file: inline/labels.c
#include <stdio.h>

static inline __attribute__((always_inline)) long count_bits(unsigned long x) {
    long n = 0;
    asm("1:\n\t"
        "test %1, %1\n\t"
        "jz 2f\n\t"             /* 2f = the next label "2" forward */
        "inc %0\n\t"
        "lea -1(%1), %%rdx\n\t"
        "and %%rdx, %1\n\t"     /* x &= x - 1 clears the lowest set bit */
        "jmp 1b\n"              /* 1b = the nearest label "1" backward */
        "2:"
        : "+r"(n), "+r"(x) : : "rdx", "cc");
    return n;
}

int main(void) {
    printf("%ld %ld\n", count_bits(0xff), count_bits(0x8000000000000001UL));
    return 0;
}
```

```console
$ cd inline
$ gcc -O2 labels.c -o labels && ./labels
8 2
```

## 4. Reading compiler output

Most of the x86 assembly you will ever read was written by a compiler: in a debugger, in `perf annotate`, in a crash dump, on Compiler Explorer. Compiler output follows a small set of patterns. Once you know them, a page of `-O2` code reads almost like C.

### 4.1 Getting the assembly

| Command | Gives you |
|---|---|
| `gcc -O2 -S -masm=intel f.c -o f.s` | the assembly the compiler generates, Intel syntax |
| `... -fno-asynchronous-unwind-tables` | hides the `.cfi_*` unwind directives (noise when reading) |
| `... -fcf-protection=none` | hides `endbr64` at function entry (many distributions enable CET markings by default, section 6.6) |
| `... -fverbose-asm` | comments with the C variable names next to operands |
| `gcc -g -O2 -c f.c && objdump -d -S -M intel f.o` | disassembly interleaved with source lines |
| `objdump -d -M intel --no-show-raw-insn -r f.o` | disassembly without the bytes, with relocations (`-r`) so calls to other files show their target |
| `objdump -d --disassemble=func prog` | only one function |
| `gdb -batch -ex 'disassemble /s func' prog` | gdb's view, with source |
| [Compiler Explorer](https://godbolt.org) | all of this in a browser, for hundreds of compiler versions |

The examples below use a small helper script that compiles a file and keeps only labels and instructions (it drops directives, which start with a dot and a lowercase letter, and compiler comments):

```sh
# file: compiler/asm.sh
# usage: sh asm.sh FILE.c [compiler flags...]   (default compiler gcc; set CC=clang to change)
f=$1; shift
${CC:-gcc} -S -masm=intel -fno-asynchronous-unwind-tables -fcf-protection=none "$@" "$f" -o - |
  grep -v -E '^\s*\.[a-z]|^\.L(COLD|HOT|func_end)|^\s*#|^\s*$'
```

### 4.2 `-O0` versus `-O2`

At `-O0` every variable lives in memory (on the stack), every statement is compiled on its own, and nothing is kept in registers between statements. This makes debugging easy and the code long:

```c
// file: compiler/sum.c
long sum(const long *a, long n) {
    long s = 0;
    for (long i = 0; i < n; i++)
        s += a[i];
    return s;
}
```

```console
$ cd compiler
$ sh asm.sh sum.c -O0
"sum":
	push	rbp
	mov	rbp, rsp
	mov	QWORD PTR [rbp-24], rdi
	mov	QWORD PTR [rbp-32], rsi
	mov	QWORD PTR [rbp-8], 0
	mov	QWORD PTR [rbp-16], 0
	jmp	.L2
.L3:
	mov	rax, QWORD PTR [rbp-16]
	lea	rdx, [0+rax*8]
	mov	rax, QWORD PTR [rbp-24]
	add	rax, rdx
	mov	rax, QWORD PTR [rax]
	add	QWORD PTR [rbp-8], rax
	add	QWORD PTR [rbp-16], 1
.L2:
	mov	rax, QWORD PTR [rbp-16]
	cmp	rax, QWORD PTR [rbp-32]
	jl	.L3
	mov	rax, QWORD PTR [rbp-8]
	pop	rbp
	ret
```

How to read it:

- `push rbp; mov rbp, rsp` builds a **frame pointer**. Everything is addressed relative to `rbp`.
- The arguments are immediately **spilled** to the stack (`[rbp-24]`, `[rbp-32]`); `s` and `i` live at `[rbp-8]` and `[rbp-16]`.
- The loop condition is at the bottom (`.L2`), reached by a `jmp` at the start: GCC places the test after the body.
- `a[i]` is computed by hand: load `i`, shift left by 3 (`* 8`), add the base, load.

At `-O2`:

```console
$ cd compiler
$ sh asm.sh sum.c -O2
"sum":
	test	rsi, rsi
	jle	.L4
	lea	rdx, [rdi+rsi*8]
	xor	eax, eax
.L3:
	add	rax, QWORD PTR [rdi]
	add	rdi, 8
	cmp	rdi, rdx
	jne	.L3
	ret
.L4:
	xor	eax, eax
	ret
```

No frame, no stack: `s` is `eax`/`rax`, the pointer itself walks through the array (`rdi += 8`), and the end pointer `rdx = a + n*8` is computed once (*strength reduction* and *induction variable* elimination). The `test rsi, rsi; jle` before the loop handles `n <= 0`, so the loop itself can test at the bottom (*loop inversion*).

At `-O3` GCC vectorizes the loop: section 4.7.

### 4.3 Idioms you will see everywhere

```c
// file: compiler/idioms.c
long zero(void)               { return 0; }
long mul9(long x)             { return x * 9; }
long addmul(long a, long b)   { return a + b * 4 + 7; }
int  is_zero(int x)           { return x == 0; }
long max(long a, long b)      { return a > b ? a : b; }
long abs_(long x)             { return x < 0 ? -x : x; }
int  bit3(unsigned x)         { return (x >> 3) & 1; }
long mul_neg16(long x)        { return x * -16; }
unsigned long zext(unsigned x){ return x; }
long sext(int x)              { return x; }
```

```console
$ cd compiler
$ sh asm.sh idioms.c -O2
"zero":
	xor	eax, eax
	ret
"mul9":
	lea	rax, [rdi+rdi*8]
	ret
"addmul":
	lea	rax, [rdi+7+rsi*4]
	ret
"is_zero":
	xor	eax, eax
	test	edi, edi
	sete	al
	ret
"max":
	cmp	rsi, rdi
	mov	rax, rdi
	cmovge	rax, rsi
	ret
"abs_":
	mov	rax, rdi
	neg	rax
	cmovs	rax, rdi
	ret
"bit3":
	mov	eax, edi
	shr	eax, 3
	and	eax, 1
	ret
"mul_neg16":
	mov	rax, rdi
	neg	rax
	sal	rax, 4
	ret
"zext":
	mov	eax, edi
	ret
"sext":
	movsxd	rax, edi
	ret
```

| Pattern | Meaning | Why |
|---|---|---|
| `xor eax, eax` | `rax = 0` | 2 bytes instead of 5 (`mov eax, 0`); the CPU recognizes it as a *zeroing idiom*: no dependency on the old value, handled at register rename, no execution unit used. Writing `eax` also clears the upper half of `rax` |
| `lea rax, [rdi+rdi*8]` | `rax = rdi * 9` | `lea` computes an address without touching memory or flags: shifts by 1/2/3 plus adds in one instruction |
| `lea rax, [rdi+7+rsi*4]` | `a + b*4 + 7` | three operations in one |
| `test edi, edi` then `sete al` | `x == 0` | `test r, r` sets ZF/SF like `cmp r, 0` and is shorter |
| `xor eax, eax` *before* `test`, then `sete al` | 0/1 result in a full register | `sete` writes only 8 bits, so the register is zeroed first (and *before* the `test`, because `xor` destroys the flags) |
| `cmp` + `cmovge` | branch-free `max` | no misprediction possible (section 8.5) |
| `neg` + `cmovs` | `abs` | |
| `mov eax, edi` | zero-extend 32 → 64 | any write to a 32-bit register clears bits 63:32 |
| `movsxd rax, edi` | sign-extend 32 → 64 | |
| `sal rax, 4` after `neg` | multiply by −16 | shifts for powers of two |

Other things that look strange at first:

- **`nop` padding** between functions and before loop heads: `nop DWORD PTR [rax+rax*1+0x0]`, `xchg ax, ax`, `cs nop WORD PTR ...`. These are multi-byte NOPs that align the next function or loop on a 16-byte boundary. They are never executed (or once, for loops).
- **`endbr64`** at every function start: a CET marker (section 6.6). It is a NOP on CPUs without CET.
- **`rep ret`** in older code: a two-byte return to work around an old AMD branch predictor problem.
- **`sub rsp, 8`** or one extra `push` in a function that stores nothing: it keeps `rsp` 16-byte aligned for the calls it makes ([guide 03](03-functions-abi-and-os.md)).
- **`movzx eax, al`** after a `setcc` or a `bool` call result: the ABI only guarantees the low 8 bits of a `bool` return.

### 4.4 Division by a constant

Division is slow: a 64-bit `div` takes about 35–90 cycles on Skylake-family cores (less on newer cores). Dividing by a **constant** never uses `div`; compilers multiply by a "magic" reciprocal instead:

```c
// file: compiler/div.c
unsigned div10(unsigned x)    { return x / 10; }
unsigned mod10(unsigned x)    { return x % 10; }
int      sdiv8(int x)         { return x / 8; }
int      sdiv7(int x)         { return x / 7; }
unsigned long div_var(unsigned long x, unsigned long y) { return x / y; }
```

```console
$ cd compiler
$ sh asm.sh div.c -O2
"div10":
	mov	eax, edi
	mov	edx, 3435973837
	imul	rax, rdx
	shr	rax, 35
	ret
"mod10":
	mov	eax, edi
	mov	edx, 3435973837
	imul	rax, rdx
	shr	rax, 35
	lea	edx, [rax+rax*4]
	mov	eax, edi
	add	edx, edx
	sub	eax, edx
	ret
"sdiv8":
	test	edi, edi
	lea	eax, [rdi+7]
	cmovns	eax, edi
	sar	eax, 3
	ret
"sdiv7":
	movsxd	rax, edi
	imul	rax, rax, -1840700269
	shr	rax, 32
	add	eax, edi
	sar	edi, 31
	sar	eax, 2
	sub	eax, edi
	ret
"div_var":
	mov	rax, rdi
	xor	edx, edx
	div	rsi
	ret
```

How `div10` works: `3435973837 = 0xCCCCCCCD = ceil(2^35 / 10)`. Multiplying `x` by it and shifting right by 35 computes `floor(x * ceil(2^35/10) / 2^35)`, which equals `floor(x / 10)` for every 32-bit `x` (the rounding error is too small to change the integer part). A 64-bit `imul` is 3 cycles, a `shr` 1: about 4 cycles instead of about 26 for a 32-bit `div`.

- `mod10` computes the quotient the same way, then `x - q*10` with `lea` tricks (`q*5*2`).
- `sdiv8`: signed division rounds toward zero, but an arithmetic shift rounds toward minus infinity. So for negative `x` the compiler first adds `7` (`lea eax, [rdi+7]`, chosen with `cmovns` only when `x` is negative), then shifts.
- `sdiv7`: a signed magic number (`-1840700269`), a correction `add eax, edi`, a shift, and finally `sub eax, edi` after `sar edi, 31`: subtracting the sign (0 or −1) adds 1 for negative `x`, which turns rounding toward minus infinity into rounding toward zero.
- `div_var` must use `div`, and it zeroes `edx` first because `div` divides the 128-bit value `rdx:rax`.

A quick check that the magic number really is right, for all 2^32 inputs, takes a few seconds:

```c
// file: compiler/magic.c
#include <stdint.h>
#include <stdio.h>
int main(void) {
    for (uint64_t x = 0; x <= UINT32_MAX; x++)
        if ((uint32_t)((x * 0xCCCCCCCDull) >> 35) != (uint32_t)x / 10) {
            printf("wrong for %llu\n", (unsigned long long)x);
            return 1;
        }
    printf("x * 0xCCCCCCCD >> 35 == x / 10 for all 2^32 values\n");
    return 0;
}
```

```console
$ cd compiler
$ gcc -O2 magic.c -o magic && ./magic
x * 0xCCCCCCCD >> 35 == x / 10 for all 2^32 values
```

### 4.5 Branches, `cmov`, switch tables and tail calls

```c
// file: compiler/control.c
int  f1(int), f2(int), f3(int), f4(int), f5(int);

int dispatch(int op, int x) {           /* dense cases: a jump table */
    switch (op) {
    case 0: return x + 1;
    case 1: return x * 3;
    case 2: return x - 7;
    case 3: return x << 4;
    case 4: return -x;
    default: return 0;
    }
}

int sparse(int op) {                    /* sparse cases: compares */
    switch (op) {
    case 10: return 1;
    case 1000: return 2;
    case 100000: return 3;
    default: return 0;
    }
}

int tail(int x) { return f1(x + 1); }   /* a call in tail position becomes a jmp */

int not_tail(int x) { return f1(x) + 1; }

int clamp(int x) { return x < 0 ? 0 : x > 255 ? 255 : x; }   /* two cmovs */
```

```console
$ cd compiler
$ sh asm.sh control.c -O2
"dispatch":
	cmp	edi, 4
	ja	.L9
	mov	edi, edi
	jmp	[QWORD PTR .L4[0+rdi*8]]
.L4:
.L5:
	mov	eax, esi
	sal	eax, 4
	ret
.L3:
	mov	eax, esi
	neg	eax
	ret
.L8:
	lea	eax, [rsi+1]
	ret
.L7:
	lea	eax, [rsi+rsi*2]
	ret
.L6:
	lea	eax, [rsi-7]
	ret
"dispatch.cold":
.L9:
	xor	eax, eax
	ret
"sparse":
	mov	eax, 2
	cmp	edi, 1000
	je	.L11
	mov	eax, 3
	cmp	edi, 100000
	je	.L11
	xor	eax, eax
	cmp	edi, 10
	sete	al
.L11:
	ret
"tail":
	add	edi, 1
	jmp	"f1"
"not_tail":
	sub	rsp, 8
	call	"f1"
	add	rsp, 8
	add	eax, 1
	ret
"clamp":
	mov	eax, 255
	cmp	edi, eax
	cmovle	eax, edi
	xor	edx, edx
	test	eax, eax
	cmovs	eax, edx
	ret
```

What to notice:

- **Jump table.** `dispatch` checks `op` once with an *unsigned* compare (`cmp edi, 4; ja .L9`), which also catches negative values, zero-extends it (`mov edi, edi`), then jumps through a table of 8-byte addresses: `jmp [QWORD PTR .L4[0+rdi*8]]`. The table itself is the `.L4:` label followed by `.quad .L8`, `.quad .L7`, … lines in `.rodata`, which our filter hides (`.quad` is a directive). In position-independent code (`-fPIE`, the default on most distributions) the table holds 32-bit *offsets* instead, and the code adds the table's address.
- **Hot and cold code.** The `default` case was moved to a separate function-like block `dispatch.cold` (section `.text.unlikely`): GCC guessed it is rarely taken and keeps it out of the hot path's cache lines. In a profiler or a backtrace you will see such `*.cold` symbols.
- **Sparse switch** becomes a few `cmp`/`je`, or a binary search for many cases.
- **Tail call.** `tail` ends with `jmp f1` instead of `call f1; ret`: `f1` returns directly to our caller. In a backtrace, `tail` will be missing. `not_tail` must add 1 after the call, so it keeps a real `call` (and `sub rsp, 8` to align the stack).
- **`clamp`** uses `cmov` twice, with no branch at all.

Whether GCC uses a branch or a `cmov` depends on its guess of how predictable the condition is. Section 8.5 measures the difference.

### 4.6 Calls, frames and saved registers

```c
// file: compiler/frames.c
long g(long);
long h(long a, long b, long c) {
    long x = g(a);          /* a, b, c are in caller-saved registers: must survive the call */
    long y = g(b);
    return x + y + c;
}
```

```console
$ cd compiler
$ sh asm.sh frames.c -O2
"h":
	push	r12
	mov	r12, rsi
	push	rbp
	mov	rbp, rdx
	push	rbx
	call	"g"
	mov	rdi, r12
	mov	rbx, rax
	call	"g"
	add	rbx, rax
	lea	rax, [rbx+rbp]
	pop	rbx
	pop	rbp
	pop	r12
	ret
```

GCC keeps `b` and `c` and the first result in **callee-saved** registers (`rbx`, `rbp`, `r12`), which survive calls; it must save and restore them itself with `push`/`pop`. Three pushes plus the return address is 32 bytes, so `rsp` is already 16-byte aligned at the calls: no `sub rsp, 8` needed. Count the pushes and you know the frame layout.

### 4.7 Vectorized loops

```c
// file: compiler/vec.c
void add_arrays(int *restrict dst, const int *restrict a, const int *restrict b, long n) {
    for (long i = 0; i < n; i++)
        dst[i] = a[i] + b[i];
}
```

```console
$ cd compiler
$ sh asm.sh vec.c -O3 -mavx2
"add_arrays":
	mov	r9, rcx
	test	rcx, rcx
	jle	.L9
	lea	rax, [rcx-1]
	cmp	rax, 6
	jbe	.L6
	mov	r8, rcx
	xor	eax, eax
	shr	r8, 3
	mov	rcx, r8
	sal	rcx, 5
.L4:
	vmovdqu	ymm0, YMMWORD PTR [rdx+rax]
	vpaddd	ymm0, ymm0, YMMWORD PTR [rsi+rax]
	vmovdqu	YMMWORD PTR [rdi+rax], ymm0
	add	rax, 32
	cmp	rax, rcx
	jne	.L4
	lea	rax, [0+r8*8]
	cmp	r9, rax
	je	.L8
	mov	rcx, rax
	vzeroupper
.L3:
	mov	r8, r9
	sub	r8, rax
	lea	r10, [r8-1]
	cmp	r10, 2
	jbe	.L5
	vmovdqu	xmm0, XMMWORD PTR [rdx+rax*4]
	vpaddd	xmm0, xmm0, XMMWORD PTR [rsi+rax*4]
	vmovdqu	XMMWORD PTR [rdi+rax*4], xmm0
	mov	rax, r8
	and	rax, -4
	and	r8d, 3
	je	.L9
	add	rcx, rax
.L5:
	mov	eax, DWORD PTR [rdx+rcx*4]
	add	eax, DWORD PTR [rsi+rcx*4]
	mov	DWORD PTR [rdi+rcx*4], eax
	lea	rax, [rcx+1]
	cmp	r9, rax
	jle	.L9
	mov	eax, DWORD PTR [rsi+4+rcx*4]
	add	eax, DWORD PTR [rdx+4+rcx*4]
	mov	DWORD PTR [rdi+4+rcx*4], eax
	lea	rax, [rcx+2]
	cmp	r9, rax
	jle	.L9
	mov	eax, DWORD PTR [rdx+8+rcx*4]
	add	eax, DWORD PTR [rsi+8+rcx*4]
	mov	DWORD PTR [rdi+8+rcx*4], eax
	ret
.L8:
	vzeroupper
.L9:
	ret
.L6:
	xor	eax, eax
	xor	ecx, ecx
	jmp	.L3
```

The structure is always the same:

1. **Checks and setup**: `n <= 0` returns at once; small `n` goes to the scalar code.
2. **The main vector loop** processes 8 ints (32 bytes, one `ymm` register) per iteration: `vmovdqu` load, `vpaddd` add, `vmovdqu` store. `rax` is the byte offset.
3. **The remainder (epilogue)**: the last `n % 8` elements, here first with one 4-wide `xmm` step and then up to three single elements, fully unrolled (`.L5`). `-fopt-info-vec` below confirms it: "epilogue loop vectorized using 16 byte vectors".
4. `vzeroupper` before returning, to avoid the AVX-SSE transition penalty in the caller ([guide 04](04-floating-point-and-simd.md)).

`restrict` tells the compiler the arrays do not overlap. Without it, GCC adds a run-time overlap check and keeps a scalar fallback loop. Use `-fopt-info-vec` (GCC) or `-Rpass=loop-vectorize` (Clang) to see which loops were vectorized and why others were not:

```console
$ cd compiler
$ gcc -O3 -mavx2 -fopt-info-vec -c vec.c
vec.c:3:24: optimized: loop vectorized using 32 byte vectors and unroll factor 8
vec.c:3:24: optimized: epilogue loop vectorized using 16 byte vectors and unroll factor 4
```

### 4.8 The compiler knows the C library

The compiler treats many library functions as *builtins*: it may replace, inline or delete calls to them.

```c
// file: compiler/builtins.c
#include <stdio.h>
#include <string.h>
struct big { long v[16]; };
size_t len(void)                     { return strlen("constant"); }
void   hello(void)                   { printf("hello\n"); }
void   copy(struct big *d, const struct big *s) { *d = *s; }
int    pop(unsigned long x)          { return __builtin_popcountl(x); }
```

```console
$ cd compiler
$ sh asm.sh builtins.c -O2
"len":
	mov	eax, 8
	ret
.LC0:
"hello":
	mov	edi, OFFSET FLAT:.LC0
	jmp	"puts"
"copy":
	movdqu	xmm0, XMMWORD PTR [rsi]
	movups	XMMWORD PTR [rdi], xmm0
	movdqu	xmm0, XMMWORD PTR [rsi+16]
	movups	XMMWORD PTR [rdi+16], xmm0
	movdqu	xmm0, XMMWORD PTR [rsi+32]
	movups	XMMWORD PTR [rdi+32], xmm0
	movdqu	xmm0, XMMWORD PTR [rsi+48]
	movups	XMMWORD PTR [rdi+48], xmm0
	movdqu	xmm0, XMMWORD PTR [rsi+64]
	movups	XMMWORD PTR [rdi+64], xmm0
	movdqu	xmm0, XMMWORD PTR [rsi+80]
	movups	XMMWORD PTR [rdi+80], xmm0
	movdqu	xmm0, XMMWORD PTR [rsi+96]
	movups	XMMWORD PTR [rdi+96], xmm0
	movdqu	xmm0, XMMWORD PTR [rsi+112]
	movups	XMMWORD PTR [rdi+112], xmm0
	ret
"pop":
	sub	rsp, 8
	call	"__popcountdi2"
	add	rsp, 8
	ret
$ sh asm.sh builtins.c -O2 -march=native | grep -A2 '"pop":'
"pop":
	xor	eax, eax
	popcnt	rax, rdi
```

- `strlen` of a constant is computed at compile time (`mov eax, 8`).
- `printf("hello\n")` becomes `puts("hello")` (and `jmp`, a tail call).
- A 128-byte struct copy becomes eight 16-byte SSE load/store pairs (`movdqu`/`movups`), fully unrolled. Bigger copies become a `memcpy` call or `rep movsq`.
- `__builtin_popcountl` without a target supporting `popcnt` calls `__popcountdi2` in libgcc; with `-march=native` (or `-mpopcnt`) it is one `popcnt` instruction. Notice the `xor eax, eax` before `popcnt`: on Intel CPUs before Cannon Lake, `popcnt` has a *false dependency* on its destination register, and the compiler breaks it (section 8.3 measures it).

### 4.9 GCC versus Clang

The two compilers produce similar code, but you can tell them apart:

| | GCC 16 | Clang 23 |
|---|---|---|
| symbol syntax (Intel) | `DWORD PTR "a"[rip]` (quoted names) | `dword ptr [rip + a]` |
| labels | `.L2`, `.L3` | `.LBB0_2` (function 0, basic block 2) |
| comments | few | `# %bb.0:`, `# =>This Inner Loop Header` |
| loop unrolling at `-O2` | rarely | often unrolls small loops by 2–4 |
| vectorization at `-O2` | yes since GCC 12 (cheap cost model) | yes |
| branch vs `cmov` | more branches | more `cmov`/`select` |

```console
$ cd compiler
$ CC=clang sh asm.sh sum.c -O2
sum:                                    # @sum
	test	rsi, rsi
	jle	.LBB0_1
	cmp	rsi, 4
	jae	.LBB0_5
	xor	ecx, ecx
	xor	eax, eax
	jmp	.LBB0_4
.LBB0_1:
	xor	eax, eax
	ret
.LBB0_5:
	movabs	rcx, 9223372036854775804
	and	rcx, rsi
	pxor	xmm0, xmm0
	xor	eax, eax
	pxor	xmm1, xmm1
.LBB0_6:                                # =>This Inner Loop Header: Depth=1
	movdqu	xmm2, xmmword ptr [rdi + 8*rax]
	paddq	xmm1, xmm2
	movdqu	xmm2, xmmword ptr [rdi + 8*rax + 16]
	paddq	xmm0, xmm2
	add	rax, 4
	cmp	rcx, rax
	jne	.LBB0_6
	paddq	xmm0, xmm1
	pshufd	xmm1, xmm0, 238                 # xmm1 = xmm0[2,3,2,3]
	paddq	xmm1, xmm0
	movq	rax, xmm1
	jmp	.LBB0_8
.LBB0_4:
	add	rax, qword ptr [rdi + 8*rcx]
	inc	rcx
.LBB0_8:
	cmp	rsi, rcx
	jne	.LBB0_4
	ret
```

Clang vectorizes `sum` already at `-O2`: the inner loop handles 4 elements per iteration with two `xmm` accumulators (`xmm0`, `xmm1`), then adds the partial sums at the end (`paddq`, `pshufd` to bring the high half down, `movq` to move the result into `rax`). The `movabs rcx, 9223372036854775804` is `0x7ffffffffffffffc`: `n` rounded down to a multiple of 4. The scalar loop at `.LBB0_4` handles the rest. This is normal: compiler output differs between versions and vendors. Always check on [Compiler Explorer](https://godbolt.org) with the exact compiler you ship with.

## 5. Debugging

### 5.1 The tools

| Tool | Answers | Installed here? |
|---|---|---|
| `gdb` | what is in the registers and memory *now*; step one instruction at a time | yes (host) |
| `strace` | which system calls does the program make, with which arguments | yes (host) |
| `ltrace` | which shared-library functions does it call | no: run in a container |
| `valgrind` | invalid memory accesses, leaks, uninitialized values (memcheck); cache and branch simulation (cachegrind) | no: run in a container |
| `perf` | where does the time go (sampling), and how many cycles, instructions, cache misses, branch misses (counters) | no: run in a container |
| `rr` | record once, then replay and debug *backwards* (`reverse-stepi`) | not used here |

The test machine has `gdb` and `strace` but not the others, so this guide runs them in a small Fedora 44 container. The image definition:

```dockerfile
# file: Dockerfile
FROM fedora:44
RUN dnf -y install --setopt=install_weak_deps=False perf valgrind ltrace llvm gcc glibc-static && dnf clean all
```

and a one-line wrapper that runs a command in it, with the current directory mounted at `/w`:

```sh
# file: box.sh
# usage: sh box.sh COMMAND...   (runs COMMAND in the tools container, in the current directory)
docker run --rm --privileged -v "$PWD":/w:Z -w /w x86-tools:guide "$@"
```

```console
$ docker build -q -t x86-tools:guide . > /dev/null && echo built
built
$ sh box.sh sh -c 'perf --version; valgrind --version; ltrace --version | head -1; llvm-mca --version | grep version'
perf version 7.3.8-200.fc44.x86_64
valgrind-3.27.1
ltrace 0.8.1
  LLVM version 22.1.8
```

Notes on the wrapper:

- `--privileged` is needed only for `perf`: by default Docker's seccomp profile and (on this machine) SELinux block the `perf_event_open` system call inside containers. On a normal installation you simply run `perf` on the host.
- `:Z` relabels the mounted directory for SELinux; it is harmless elsewhere.
- Programs are **compiled inside the container** (`sh box.sh gcc ...`): binaries built on the host (glibc 2.44) may not run against the container's older glibc 2.43.

If your distribution packages these tools, install them and drop the `sh box.sh` prefix from the commands below.

### 5.2 gdb for assembly programmers

Build with `-g` so gdb knows the source lines, even for `.S` files. This small program has a recursive function and a global variable:

```asm
// file: dbg/fact.S
    .intel_syntax noprefix
    .global _start
    .data
result: .quad 0
    .text
# long fact(long n): recursive factorial
fact:
    cmp     rdi, 1
    jle     1f
    push    rdi
    dec     rdi
    call    fact
    pop     rdi
    imul    rax, rdi
    ret
1:  mov     eax, 1
    ret

_start:
    mov     edi, 5
    call    fact
    mov     qword ptr [rip + result], rax
    mov     edi, eax            # exit status = 120
    mov     eax, 60
    syscall
```

Interactive gdb is what you will use day to day:

```
$ gdb ./fact
(gdb) layout asm          # TUI: disassembly window that follows $pc   (also: layout src, layout split)
(gdb) layout regs         # adds a register window; changed registers are highlighted
(gdb) break fact
(gdb) run
(gdb) stepi               # si: one instruction, entering calls     (Enter repeats the last command)
(gdb) nexti               # ni: one instruction, stepping over calls
(gdb) tui disable         # back to the plain command line (or Ctrl-X A)
```

The TUI needs a terminal, so the examples here run gdb in **batch mode** with a command file, which is also handy for scripted debugging:

```
# file: dbg/session.gdb
set debuginfod enabled off
set disassembly-flavor intel
break fact
run
info registers rdi rip
x/3i $pc
stepi
stepi
stepi
info registers rdi
x/2gx $rsp
print $eflags
backtrace
delete
watch *(long *)&result
continue
print *(long *)&result
continue
```

```console
$ cd dbg
$ gcc -g -nostdlib -static -no-pie fact.S -o fact
$ gdb -q -nx -batch -x session.gdb ./fact
Breakpoint 1 at 0x401000: file fact.S, line 9.

Breakpoint 1, fact () at fact.S:9
9	    cmp     rdi, 1
rdi            0x5                 5
rip            0x401000            0x401000 <fact>
=> 0x401000 <fact>:	cmp    rdi,0x1
   0x401004 <fact+4>:	jle    0x401015 <fact+21>
   0x401006 <fact+6>:	push   rdi
10	    jle     1f
11	    push    rdi
fact () at fact.S:12
12	    dec     rdi
rdi            0x5                 5
0x7fffffff<any>:	0x0000000000000005	0x0000000000401025
$1 = [ IF ]
#0  fact () at fact.S:12
#1  0x0000000000000005 in ?? ()
#2  0x0000000000401025 in _start () at fact.S:22
Hardware watchpoint 2: *(long *)&result

Hardware watchpoint 2: *(long *)&result

Old value = 0
New value = 120
_start () at fact.S:24
24	    mov     edi, eax            # exit status = 120
$2 = 120
[Inferior 1 (process <any>) exited with code 0170]
```

What happened, line by line:

- `x/3i $pc` examines memory as **i**nstructions; `=>` marks the current one.
- After three `stepi`, the `push rdi` has run: `x/2gx $rsp` shows two **g**iant (8-byte) words in he**x**: the pushed 5 and, above it, the return address `0x401025` into `_start`.
- `print $eflags` decodes the flags: only `IF` (interrupts enabled, always set in user mode) is set; `cmp 5, 1` cleared ZF, SF, CF.
- `watch` set a **hardware watchpoint**: the CPU's debug registers `DR0`–`DR3` trap any write to those 8 bytes, at full speed. x86 has four of them, so at most four watched locations of up to 8 bytes each.
- The exit code is printed in octal: `0170` = 120.
- **The backtrace is wrong**: frame `#1` is `0x5 in ?? ()`. gdb unwinds the stack using *call frame information* (CFI, the `.eh_frame` section). Hand-written assembly has none, so gdb assumes the return address is at `[rsp]`, but `[rsp]` holds the pushed `rdi`.

The fix is to describe every stack change with **CFI directives**, as compilers do. `.cfi_startproc`/`.cfi_endproc` bracket a function, and `.cfi_adjust_cfa_offset` tells the unwinder each `push`/`pop`:

```asm
// file: dbg/fact2.S
    .intel_syntax noprefix
    .global _start
    .text
fact:
    .cfi_startproc
    cmp     rdi, 1
    jle     1f
    push    rdi
    .cfi_adjust_cfa_offset 8        # the frame grew by 8 bytes
    dec     rdi
    call    fact
    pop     rdi
    .cfi_adjust_cfa_offset -8
    imul    rax, rdi
    ret
1:  mov     eax, 1
    ret
    .cfi_endproc

_start:
    mov     edi, 5
    call    fact
    mov     edi, eax
    mov     eax, 60
    syscall
```

```
# file: dbg/bt.gdb
set debuginfod enabled off
break fact if $rdi == 2
run
backtrace
```

```console
$ cd dbg
$ gcc -g -nostdlib -static -no-pie fact2.S -o fact2
$ gdb -q -nx -batch -x bt.gdb ./fact2
Breakpoint 1 at 0x401000: file fact2.S, line 7.

Breakpoint 1, fact () at fact2.S:7
7	    cmp     rdi, 1
#0  fact () at fact2.S:7
#1  0x000000000040100f in fact () at fact2.S:12
#2  0x000000000040100f in fact () at fact2.S:12
#3  0x000000000040100f in fact () at fact2.S:12
#4  0x0000000000401025 in _start () at fact2.S:23
```

Now the backtrace is right, and the **conditional breakpoint** (`if $rdi == 2`) stopped at the fourth level of recursion. The same CFI is what C++ exceptions, `perf --call-graph dwarf` and crash reporters use, so assembly functions called from C++ code should have it. (The ARM64 guide explains the same `.cfi_*` directives in its section 5, and debugging in section 25: [ARM64 guide](../arm64-assembly-guide.md).)

The gdb commands worth knowing by heart:

| Command | Does |
|---|---|
| `break *0x401006`, `break fact`, `tbreak`, `break f if $rdi == 0` | breakpoint at an address, a symbol, one-shot, conditional |
| `stepi` / `nexti` (`si`/`ni`) | one instruction, into / over calls |
| `finish`, `until`, `advance *ADDR` | run until return, past the loop, to an address |
| `info registers` / `info registers rax rbx` / `info all-registers` | integer registers / some / all including `xmm`, `ymm`, x87 |
| `p $rax`, `p/x $rax`, `p/t $al`, `p $xmm0`, `p $ymm0.v8_int32` | print a register in decimal, hex, binary; vector registers by lane |
| `x/8xb ADDR`, `x/4dw`, `x/2gx`, `x/s`, `x/10i $pc` | examine: count, format (`x` hex, `d` decimal, `s` string, `i` instruction), unit (`b` 1, `h` 2, `w` 4, `g` 8 bytes) |
| `display/i $pc`, `display/x $rax` | print these after every step (`undisplay N` to remove) |
| `set $rax = 0`, `set var *(int *)0x404000 = 1`, `jump *ADDR` | change registers, memory, where execution continues |
| `watch EXPR`, `rwatch`, `awatch` | stop on write, read, any access (hardware) |
| `catch syscall write`, `catch signal SIGSEGV` | stop on a system call or a signal |
| `info proc mappings`, `info sharedlibrary` | the memory map, loaded libraries |
| `set disassembly-flavor intel` | Intel syntax (put it in `~/.gdbinit`) |
| `starti` | stop at the very first instruction (the dynamic loader's entry for dynamic programs) |

A compiled-in breakpoint is just the one-byte instruction **`int3`** (`CC`). Under gdb it stops like a breakpoint (gdb itself sets breakpoints by writing `CC` over the first byte of an instruction); without a debugger the program gets `SIGTRAP`.

### 5.3 Core dumps

A **core dump** is a snapshot of a crashed process's memory and registers. It lets you debug a crash after the fact.

```asm
// file: dbg/crash.S
    .intel_syntax noprefix
    .global _start
    .text
_start:
    mov     rbx, 0x1234
    xor     ecx, ecx                    # rcx = NULL
    mov     rax, qword ptr [rcx + 8]    # read address 8: SIGSEGV
    mov     eax, 60
    syscall
```

```
# file: dbg/core.gdb
info registers rip rbx rcx
x/i $pc
print $_siginfo.si_signo
print $_siginfo._sifields._sigfault.si_addr
```

```console
$ cd dbg
$ gcc -g -nostdlib -static -no-pie crash.S -o crash
$ cat /proc/sys/kernel/core_pattern
core
$ ulimit -c unlimited; ./crash; echo "exit status $?"
bash: line 1: <any> Segmentation fault         (core dumped) ./crash
exit status 139
$ gdb -q -nx -batch -iex 'set debuginfod enabled off' -x core.gdb ./crash core
[New LWP <any>]
Core was generated by `./crash'.
Program terminated with signal SIGSEGV, Segmentation fault.
#0  _start () at crash.S:8
8	    mov     rax, qword ptr [rcx + 8]    # read address 8: SIGSEGV
rip            0x401009            0x401009 <_start+9>
rbx            0x1234              4660
rcx            0x0                 0
=> 0x401009 <_start+9>:	mov    0x8(%rcx),%rax
$1 = 11
$2 = (void *) 0x8
$ rm -f core
```

- `ulimit -c unlimited` allows core files (the default limit is often 0).
- On this machine `core_pattern` is `core`, so the file is written to the current directory. Most distributions instead pipe cores to **systemd-coredump** (`core_pattern` starts with `|`); then use `coredumpctl list` and `coredumpctl gdb`.
- `$_siginfo` gives the signal details. For `SIGSEGV`, `si_addr` is the faulting address: 8, a NULL pointer plus an offset.
- The disassembly is in AT&T syntax because the command file did not set Intel syntax; `mov 0x8(%rcx),%rax` is `mov rax, [rcx+8]`.

### 5.4 strace

`strace` uses `ptrace` to stop the program at every system call and prints the call, its arguments (decoded) and its result.

```asm
// file: dbg/hello.S
    .intel_syntax noprefix
    .global _start
    .text
_start:
    mov     eax, 1              # write(1, msg, 6)
    mov     edi, 1
    lea     rsi, [rip + msg]
    mov     edx, 6
    syscall
    mov     eax, 60             # exit(3)
    mov     edi, 3
    syscall
msg: .ascii "hello\n"
```

```console
$ cd dbg
$ gcc -nostdlib -static -no-pie hello.S -o hello
$ strace ./hello > /dev/null
execve("./hello", ["./hello"], 0x<any> /* <any> vars */) = 0
write(1, "hello\n", 6)                  = 6
exit(3)                                 = ?
+++ exited with 3 +++
$ strace -i -e trace=write ./hello > /dev/null
[0000000000401018] write(1, "hello\n", 6) = 6
[????????????????] +++ exited with 3 +++
```

`-i` prints the instruction pointer *after* the `syscall` instruction (the return address of the system call), which tells you which `syscall` in your code made the call. Other useful options:

| Option | Does |
|---|---|
| `-f` | follow threads and child processes |
| `-e trace=write,openat`, `-e trace=%file`, `%network`, `%memory` | filter calls |
| `-c` | a summary table: count, errors, time per call |
| `-k` | a stack trace at each call (needs unwind info) |
| `-e inject=write:error=EIO` | make a call fail, to test error paths |
| `-X raw` / `-X verbose` | print flags as numbers / as names |
| `-o file` | write the trace to a file |

The futex mutex in section 2.8 used `strace -f -c -e trace=futex` to count how often it entered the kernel.

### 5.5 ltrace

`ltrace` shows calls from the program to **shared libraries** (it puts breakpoints on PLT entries, [guide 03](03-functions-abi-and-os.md)). It does not see static or inlined calls.

```c
// file: dbg/leak.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

long checksum(const unsigned char *p, long n);   /* in checksum.S */

int main(void) {
    char *buf = malloc(10);
    strcpy(buf, "assembly");                      /* 9 bytes with the terminator */
    if (checksum((unsigned char *)buf, 10) > 800) /* BUG: sums 10 bytes, only 9 were written */
        puts("big");
    char *lost = malloc(64);                      /* never freed: a leak */
    lost[0] = 0;
    free(buf);
    return 0;
}
```

```asm
// file: dbg/checksum.S
    .intel_syntax noprefix
    .text
    .global checksum
# long checksum(const unsigned char *p, long n): sum of n bytes
checksum:
    xor     eax, eax
    test    rsi, rsi
    jle     2f
1:  movzx   ecx, byte ptr [rdi]
    add     rax, rcx
    inc     rdi
    dec     rsi
    jnz     1b
2:  ret
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd dbg
$ sh ../box.sh gcc -O0 leak.c checksum.S -o leak
$ sh ../box.sh ltrace ./leak > /dev/null
malloc(10)                                       = 0x<any>
puts("big")                                      = 4
malloc(64)                                       = 0x<any>
free(0x<any>)<any>= <void>
+++ exited (status 0) +++
$ sh ../box.sh gcc -O0 -g leak.c checksum.S -o leak
$ sh ../box.sh ltrace ./leak > /dev/null
malloc(10)                                       = 0x<any>
puts('b')                                        = 4
malloc(64)                                       = 0x<any>
free(0x<any>)<any>= <void>
+++ exited (status 0) +++
```

ltrace knows the prototypes of common libc functions from its configuration files, so it prints `puts("big")`. The second run shows a surprise: when the program has **debug information** (`-g`), ltrace 0.8.1 prefers the program's DWARF types over its own configuration, gets `puts` wrong and prints the argument as one character (`'b'`). If ltrace output looks odd, try a binary without `-g`, or `-F` with your own prototype file. The rest of this section uses the `-g` build.

Notice that `strcpy` is missing: even at `-O0`, GCC replaced the copy of a short constant string with two `mov` instructions (section 4.8), so there is no library call to see. The program is built with `-O0` here because at `-O2` GCC deletes the unused `malloc(64)` altogether, and there would be no leak to find.

### 5.6 valgrind

**Memcheck** (valgrind's default tool) runs the program on a synthetic CPU and tracks, for every byte, whether it is addressable and whether it is initialized. It works on assembly code too, because it instruments machine instructions, not source code.

```console
$ cd dbg
$ sh ../box.sh valgrind -q --leak-check=full --track-origins=yes ./leak 2>&1 | sed 's/^==[0-9]*== //'
Conditional jump or move depends on uninitialised value(s)
   at 0x4004C8: main (leak.c:11)
 Uninitialised value was created by a heap allocation
   at 0x4841AE6: malloc (vg_replace_malloc.c:447)
   by 0x400497: main (leak.c:9)

big
64 bytes in 1 blocks are definitely lost in loss record 1 of 1
   at 0x4841AE6: malloc (vg_replace_malloc.c:447)
   by 0x4004DD: main (leak.c:13)
```

Three things to learn from this:

- The bug is in `checksum`, which reads the 10th byte that `strcpy` never wrote, but memcheck reports it in **`main`, at the `if`**. Memcheck does not complain when uninitialized data is merely copied or added (that happens all the time, for example when copying structs with padding); it complains when the data decides a **conditional jump**, is used as an **address**, or is passed to a **system call**. The `add` inside `checksum` only propagated the "undefined" state to `rax`.
- `--track-origins=yes` says where the undefined bytes came from: the `malloc` at line 9.
- The 64-byte block is *definitely lost*: no pointer to it exists anywhere when the program ends.

The program prints `big` either way: fresh heap memory from the kernel happens to be zero, so the bug is invisible in normal runs. That is exactly the kind of bug valgrind exists for.

Valgrind is slow (20–50× for memcheck), and it does not support every new instruction (AVX-512 is not supported); for very new code, AddressSanitizer (`-fsanitize=address`, which instruments C code but not hand-written assembly) is the alternative.

`cachegrind` simulates caches and branch predictors and counts instructions per line: `valgrind --tool=cachegrind --cache-sim=yes --branch-sim=yes ./prog`, then `cg_annotate cachegrind.out.<pid>`. Its results are deterministic, which makes it good for regression tests of performance-sensitive code.

### 5.7 perf: where does the time go?

`perf` reads the CPU's **performance monitoring counters**. `perf stat` counts events for a whole run; `perf record` *samples*: every N events (by default cycles) the CPU interrupts and perf records the instruction pointer, so hot instructions collect more samples.

```c
// file: dbg/hot.c
#include <stdio.h>
__attribute__((noinline)) long slow_div(long n) {      /* a loop with a slow division */
    long s = 0;
    for (long i = 1; i < n; i++) s += n / i;
    return s;
}
__attribute__((noinline)) long fast_mix(long n) {      /* a loop with only cheap instructions */
    long s = 0;
    for (long i = 1; i < n; i++) s += i ^ (s >> 3);
    return s;
}
int main(void) {
    long n = 30000000;
    printf("%ld %ld\n", slow_div(n), fast_mix(n));
    return 0;
}
```

```console
$ cd dbg
$ sh ../box.sh gcc -O2 -g hot.c -o hot
$ sh ../box.sh perf stat -e cycles:u,instructions:u,branch-misses:u ./hot 2>&1 | grep -E 'cycles|instructions|branch'
<any>cycles:u<any>
<any>instructions:u<any>
<any>branch-misses:u<any>
$ sh ../box.sh perf record -q -e cycles:u -o perf.data ./hot
521134176 -8093080003976265710
$ sh ../box.sh perf report -i perf.data --stdio --sort symbol 2>/dev/null | grep -E 'slow_div|fast_mix'
<any>%  [.] slow_div<any>
<any>%  [.] fast_mix<any>
$ sh ../box.sh perf annotate -i perf.data --stdio -M intel slow_div 2>/dev/null | grep -E 'idiv|add +rcx'
<any>idiv    rcx
<any>add     rcx, 0x1
$ rm -f perf.data*
```

The numbers vary between runs, but the shape does not: about 90 % of the samples land in `slow_div`, and inside it more than 90 % land on one of the two lines shown: the `idiv`, or the `add rcx, 1` right after it. Which one depends on the run and the event. This is **skid**: when the counter overflows, the interrupt is taken a little later, and the sample is attributed to an instruction near the slow one, often the next one. Read `perf annotate` output by neighbourhood, not only by the hottest line. (Intel's PEBS, `-e cycles:upp`, reduces skid.)

The perf commands you will use:

| Command | Does |
|---|---|
| `perf stat ./prog` | counts cycles, instructions, IPC, branches, branch misses, page faults |
| `perf stat -e L1-dcache-load-misses,LLC-load-misses ./prog` | chosen events (`perf list` shows them all) |
| `perf stat -r 10 ./prog` | repeat 10 times, show mean and variation |
| `perf record -g ./prog` | sample with call graphs (frame pointers); `--call-graph dwarf` for code without frame pointers |
| `perf report` | interactive browser of the samples; `--stdio` for text |
| `perf annotate func` | per-instruction sample percentages |
| `perf top` | live system-wide view |

Section 8 uses `perf stat` to measure branch mispredictions and cache misses.

## 6. Security features

Memory-safety bugs in C and assembly (buffer overflows, use-after-free) let an attacker overwrite data the program trusts, above all **return addresses** and **function pointers**. Modern toolchains, kernels and CPUs stack several defences, each one closing a door the previous ones left open. As an assembly programmer you need to know what they look like in code, which ones your hand-written files must cooperate with, and how to check a binary.

| Defence | Stops | Provided by | Check with |
|---|---|---|---|
| stack canary | linear stack overflow reaching the return address | compiler (`-fstack-protector-strong`) | `__stack_chk_fail` in `nm`/`objdump` |
| NX / W^X | executing injected code | CPU (NX bit in page tables), kernel, linker | `readelf -lW`: `GNU_STACK` without `E` |
| ASLR + PIE | knowing where code and data are | kernel, compiler (`-fPIE -pie`) | `readelf -h`: `DYN`; addresses change per run |
| RELRO | overwriting the GOT and other relocated pointers | linker (`-z relro -z now`) | `readelf -lW`: `GNU_RELRO`; `readelf -d`: `BIND_NOW` |
| FORTIFY_SOURCE | overflows through `memcpy`, `strcpy`, `sprintf` … with known buffer sizes | glibc headers + compiler (`-D_FORTIFY_SOURCE=3 -O2`) | `__memcpy_chk` and friends in the binary |
| CET shadow stack | overwritten return addresses (ROP) | CPU + kernel + glibc + all objects marked | `readelf -n`: `SHSTK` |
| CET IBT | indirect jumps into the middle of functions (JOP) | CPU + `endbr64` at every target | `readelf -n`: `IBT` |
| retpolines, IBRS, `lfence` … | speculative-execution attacks (Spectre) | compiler, kernel, microcode | `/sys/devices/system/cpu/vulnerabilities/*` |

**Distribution defaults differ a lot.** Ubuntu and Fedora build with PIE, `-fstack-protector-strong`, `-fcf-protection`, `_FORTIFY_SOURCE` and full RELRO by default. On the test machine (openSUSE Tumbleweed, GCC 16.2) plain `gcc` enables *none* of them: no PIE, no canary, no CET markings, partial RELRO. That is why every command below spells out its flags, and why you should never assume a default.

### 6.1 Stack canaries

With `-fstack-protector-strong`, every function that has a local array (or takes the address of a local) gets a **canary**: a random value placed between the local variables and the return address. Before returning, the function checks it. A linear overflow that reaches the return address must overwrite the canary first.

```c
// file: sec/canary.c
#include <stdint.h>
#include <stdio.h>
#include <string.h>

__attribute__((noinline)) void greet(const char *name) {
    char buf[16];
    strcpy(buf, name);                  /* no length check: the classic bug */
    printf("hello, %s\n", buf);
}

int main(int argc, char **argv) {
    uint64_t canary;
    asm("movq %%fs:0x28, %0" : "=r"(canary));    /* the canary lives in the TCB at fs:0x28 */
    printf("canary low byte = %#llx\n", (unsigned long long)(canary & 0xff));
    fflush(stdout);
    greet(argc > 1 ? argv[1] : "world");
    return 0;
}
```

```console
$ cd sec
$ sh ../compiler/asm.sh canary.c -O2 -fstack-protector-strong | sed -n '/^"greet":/,/__stack_chk_fail/p'
"greet":
	sub	rsp, 40
	mov	rsi, QWORD PTR fs:40
	mov	QWORD PTR [rsp+24], rsi
	mov	rsi, rdi
	mov	rdi, rsp
	call	"strcpy"
	xor	eax, eax
	mov	rsi, rsp
	mov	edi, OFFSET FLAT:.LC0
	call	"printf"
	mov	rax, QWORD PTR [rsp+24]
	sub	rax, QWORD PTR fs:40
	jne	.L5
	add	rsp, 40
	ret
.L5:
	call	"__stack_chk_fail"
$ gcc -O2 -fstack-protector-strong canary.c -o canary
$ ./canary
canary low byte = 0
hello, world
$ ulimit -c 0; ./canary AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA; echo "exit status $?"
canary low byte = 0
*** stack smashing detected ***: terminated
bash: line 1: <any> Aborted                    ./canary AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
exit status 134
```

How to read it:

- `fs:40` (`fs:0x28`): on x86-64 Linux, the `fs` segment base points to the current thread's control block (TCB, [guide 03](03-functions-abi-and-os.md) on TLS), and glibc keeps the canary at offset 0x28. Reading it through `fs` means the code needs no relocation and each thread could have its own value.
- The canary is stored at `[rsp+24]`, above `buf` (`[rsp]` to `[rsp+15]`) and below the return address.
- The check uses `sub` (not `cmp`) so the canary value does not stay in a register afterwards.
- `__stack_chk_fail` prints the message and calls `abort()`: `SIGABRT`, exit status 134 = 128 + 6. The overflow happened inside `strcpy`; the check fires only at the `ret`. So `printf` *did* run, but its `hello, AAA…` went into the stdout buffer (stdout is a pipe here, so it is fully buffered), and `abort()` does not flush buffers. That is also why `main` calls `fflush` before `greet`: otherwise even the first line would be lost.
- **The low byte is always 0.** glibc zeroes it on purpose: string functions such as `strcpy` stop at a zero byte, so an overflow through a string copy cannot write a correct canary, and a leak through `printf("%s")` stops before it.

Variants: `-fstack-protector` (only functions with `char` arrays of 8 bytes or more), `-fstack-protector-strong` (any array or address-taken local: the usual choice), `-fstack-protector-all` (every function). Hand-written assembly functions get no canary; if your function has a stack buffer, you can do the same thing by hand: `mov rax, fs:0x28` / store / check / `call __stack_chk_fail`.

### 6.2 NX and W^X

Each page-table entry has an **NX** bit (*No eXecute*; Intel calls it XD). If it is set, fetching an instruction from that page raises a page fault, which Linux turns into `SIGSEGV`. The stack, the heap and data are mapped without execute permission, so classic "inject shellcode on the stack and jump to it" attacks fail. The linker records whether the program needs an executable stack in the `PT_GNU_STACK` program header.

```c
// file: sec/nx.c
#include <stdio.h>
int main(void) {
    unsigned char code[] = { 0xb8, 0x2a, 0x00, 0x00, 0x00, 0xc3 };   /* mov eax, 42 ; ret */
    int (*f)(void) = (int (*)(void))code;
    printf("calling code on the stack...\n");
    fflush(stdout);
    printf("it returned %d\n", f());
    return 0;
}
```

```console
$ cd sec
$ gcc -O0 nx.c -o nx
$ ulimit -c 0; ./nx; echo "exit status $?"
calling code on the stack...
bash: line 1: <any> Segmentation fault         ./nx
exit status 139
$ gcc -O0 -z execstack nx.c -o nx_exec
/usr/bin/ld.bfd: warning: enabling an executable stack because of -z execstack command line option
$ ./nx_exec
calling code on the stack...
it returned 42
$ readelf -lW nx nx_exec | grep GNU_STACK
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x10
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RWE 0x10
```

**The assembly-programmer trap:** if *any* object file lacks a `.note.GNU-stack` section, the linker assumes it needs an executable stack. That is why every `.S` file in this series ends with `.section .note.GNU-stack,"",@progbits` (in NASM: `section .note.GNU-stack noalloc noexec nowrite progbits`):

```asm
// file: sec/nonote.S
    .intel_syntax noprefix
    .global main
    .text
main:
    xor     eax, eax
    ret
```

```console
$ cd sec
$ gcc nonote.S -o nonote
/usr/bin/ld.bfd: warning: <any>.o: missing .note.GNU-stack section implies executable stack
/usr/bin/ld.bfd: NOTE: This behaviour is deprecated and will be removed in a future version of the linker
$ readelf -lW nonote | grep GNU_STACK
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RWE 0x10
```

One forgotten line in one assembly file, and the whole program has an executable stack. glibc 2.41 and later also refuse to `dlopen` a shared library that asks for an executable stack.

**W^X** (*write xor execute*) is the policy that no page is writable and executable at the same time. JIT compilers follow it by writing code into a read-write mapping and then flipping it to read-execute with `mprotect` before running it. Section 7.8 builds a tiny JIT that does exactly that. Some hardened systems (SELinux `deny_execmem`, PaX, OpenBSD, macOS hardened runtime) enforce it, and then even that flip needs special permission (on macOS, `MAP_JIT`).

### 6.3 ASLR and PIE

**ASLR** (*Address Space Layout Randomization*) makes the kernel place the stack, the heap, shared libraries and `mmap` regions at random addresses on every run. A **PIE** (*Position-Independent Executable*) lets the main program itself be loaded at a random address too; a non-PIE executable is always loaded at its link address (`0x400000` for GNU ld).

```c
// file: sec/aslr.c
#include <stdio.h>
#include <stdlib.h>
int global;
int main(void) {
    int local;
    void *heap = malloc(16);
    printf("main %p\nglobal %p\nheap %p\nstack %p\nprintf %p\n",
           (void *)main, (void *)&global, heap, (void *)&local, (void *)printf);
    return 0;
}
```

A small script runs a program twice and reports, for each address, whether it changed, and whether its low 12 bits (the offset inside a 4 KiB page) changed:

```sh
# file: sec/twice.sh
# usage: sh twice.sh PROGRAM [PREFIX...]   e.g. sh twice.sh ./aslr_pie setarch -R
p=$1; shift
"$@" $p > run1.txt; "$@" $p > run2.txt
paste run1.txt run2.txt | awk '{ printf "%-7s %-8s low 12 bits %s\n", $1,
    ($2 == $4 ? "same" : "changes"), (substr($2, length($2)-2) == substr($4, length($4)-2) ? "same" : "change") }'
```

```console
$ cd sec
$ gcc -O2 -fPIE -pie aslr.c -o aslr_pie
$ gcc -O2 -fno-pie -no-pie aslr.c -o aslr_nopie
$ readelf -h aslr_pie aslr_nopie | grep Type
  Type:                              DYN (Position-Independent Executable file)
  Type:                              EXEC (Executable file)
$ sh twice.sh ./aslr_pie
main    changes  low 12 bits same
global  changes  low 12 bits same
heap    changes  low 12 bits same
stack   changes  low 12 bits change
printf  changes  low 12 bits same
$ sh twice.sh ./aslr_nopie
main    same     low 12 bits same
global  same     low 12 bits same
heap    changes  low 12 bits same
stack   changes  low 12 bits change
printf  same     low 12 bits same
$ sh twice.sh ./aslr_pie setarch -R
main    same     low 12 bits same
global  same     low 12 bits same
heap    same     low 12 bits same
stack   same     low 12 bits same
printf  same     low 12 bits same
$ cat /proc/sys/kernel/randomize_va_space
2
```

What this shows:

- **PIE**: everything moves. **Non-PIE**: `main`, `global` and even `printf` stay put. In a non-PIE program, `printf`'s address is its **PLT stub** inside the executable (a *canonical PLT entry*), so a fixed address is available to an attacker even though libc itself moved.
- **Randomization is page-granular** for code, data, heap and libraries: the low 12 bits never change, because mappings start at page boundaries. Attacks that can overwrite only the low byte or two of a pointer exploit this (*partial overwrites*). The stack also gets a random sub-page offset.
- `setarch -R` (`personality(ADDR_NO_RANDOMIZE)`) turns ASLR off for one process; **gdb does this by default** (`set disable-randomization on`), which is why addresses in section 5.2 looked stable. `randomize_va_space` = 2 means full randomization (stack, mmap, heap).
- On x86-64, PIE costs little thanks to RIP-relative addressing ([guide 03](03-functions-abi-and-os.md)); on 32-bit x86 it cost a register. In hand-written assembly, PIE means: use `lea reg, [rip + sym]`, never `mov reg, OFFSET sym` or `[sym]` absolute addressing, and call external functions through `@PLT`.

### 6.4 RELRO

Dynamic linking fills tables of pointers at run time: the **GOT** (*Global Offset Table*) holds addresses of external functions and variables. A writable table of function pointers is an attractive target. **RELRO** (*RELocation Read-Only*) asks the dynamic loader to make those pages read-only (with `mprotect`) once relocation is done.

- **Partial RELRO** (`-z relro`, the GNU ld default): `.got`, `.dynamic`, `.init_array` etc. become read-only, but `.got.plt` stays writable, because lazy binding writes each function's address there on its first call.
- **Full RELRO** (`-z relro -z now`): all symbols are resolved at startup (`BIND_NOW`), so `.got.plt` can be read-only too. Startup is a little slower; calls are not.

```c
// file: sec/relro.c
int main(void) { return 0; }
```

```console
$ cd sec
$ gcc -O2 -z norelro relro.c -o norelro && readelf -lW norelro | grep -c GNU_RELRO
0
$ gcc -O2 relro.c -o partial && readelf -lW partial | grep GNU_RELRO && readelf -d partial | grep -c BIND_NOW
  GNU_RELRO      0x002e28 0x0000000000403e28 0x0000000000403e28 0x0001d8 0x0001d8 R   0x1
0
$ gcc -O2 -z relro -z now relro.c -o full && readelf -d full | grep -E 'BIND_NOW|NOW'
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Flags: NOW
```

`GNU_RELRO` is the address range the loader makes read-only. With `-fno-plt` the compiler goes one step further: calls go directly through the GOT (`call [rip + puts@GOTPCREL]`) without PLT stubs, which combined with full RELRO leaves no writable code pointers for external calls.

### 6.5 FORTIFY_SOURCE

`-D_FORTIFY_SOURCE=2` (or `=3`, glibc 2.34+ with GCC 12+ or Clang 9+) with optimization enabled makes glibc's headers replace calls such as `memcpy`, `strcpy`, `sprintf`, `read` with checking versions (`__memcpy_chk`) whenever the compiler knows the size of the destination. Level 3 also uses sizes known only at run time (`__builtin_dynamic_object_size`). The check costs a compare.

```c
// file: sec/fortify.c
#include <stdio.h>
#include <string.h>
int main(int argc, char **argv) {
    char buf[8];
    size_t n = strlen(argv[1]) + 1;         /* run-time length */
    memcpy(buf, argv[1], n);
    printf("copied \"%s\"\n", buf);
    return 0;
}
```

```console
$ cd sec
$ gcc -O2 -D_FORTIFY_SOURCE=3 fortify.c -o fortify
$ ./fortify short
copied "short"
$ ulimit -c 0; ./fortify "much too long for eight bytes"; echo "exit status $?"
*** buffer overflow detected ***: terminated
bash: line 1: <any> Aborted                    ./fortify "much too long for eight bytes"
exit status 134
$ sh ../compiler/asm.sh fortify.c -O2 -D_FORTIFY_SOURCE=3 | grep call
	call	"strlen"
	call	"__memcpy_chk"
	call	"__printf_chk"
```

`__memcpy_chk(dst, src, n, 8)` gets the destination size as an extra argument and aborts when `n > 8`. Without fortification (and without a canary, the openSUSE default) the same program simply crashes, or worse, keeps running with a corrupted stack.

### 6.6 CET: shadow stacks and indirect branch tracking

Intel **CET** (*Control-flow Enforcement Technology*; Tiger Lake and later, and AMD Zen 3 and later for the shadow stack part) adds two hardware features:

**Shadow stack (SHSTK).** A second stack, in pages the program cannot write with normal stores. Every `call` pushes the return address on both stacks; every `ret` pops both and compares them. A mismatch raises a **#CP** (*control protection*) exception, which Linux turns into `SIGSEGV`. An overwritten return address on the normal stack is therefore useless. New instructions manage it: `rdsspq` (read the shadow stack pointer), `incsspq` (pop entries, used by `longjmp`), `saveprevssp`/`rstorssp` (switch shadow stacks, used for context switching), `wrssq` (write, only if enabled).

**Indirect branch tracking (IBT).** After an indirect `call` or `jmp` (through a register or memory), the CPU requires the target instruction to be **`endbr64`** (`F3 0F 1E FA`), or it raises #CP. So attackers can no longer jump into the middle of functions. On CPUs without CET, `endbr64` executes as a NOP (it lives in the "hint NOP" opcode space), which is why compilers can emit it unconditionally. Jumps that the compiler knows are safe (switch tables) carry a **`notrack`** prefix (`3E`) so their targets need no `endbr64`.

```c
// file: sec/cet.c
#include <stdio.h>
long add1(long);                       /* in add1.S */
int  apply(int (*fp)(int), int x) { return fp(x) + 1; }
static int twice(int x) { return 2 * x; }
int main(void) { printf("%ld %d\n", add1(41), apply(twice, 20)); return 0; }
```

```asm
// file: sec/add1.S
    .intel_syntax noprefix
    .text
    .global add1
add1:
    lea     rax, [rdi + 1]
    ret
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd sec
$ sh ../compiler/asm.sh cet.c -O2 -fcf-protection=full | grep -E -A1 '^"(apply|main)":'
"apply":
	endbr64
--
"main":
	endbr64
$ gcc -O2 -fcf-protection=full -c cet.c -o cet.o && readelf -n cet.o | grep feature:
      Properties: x86 feature: IBT, SHSTK
$ gcc -O2 -fcf-protection=full cet.c add1.S -o cet_mixed && ./cet_mixed
42 41
$ readelf -n cet_mixed | grep -c 'feature: IBT, SHSTK'
0
$ gcc -O2 -fcf-protection=full -Wl,-z,cet-report=warning cet.c add1.S -o cet_mixed
/usr/bin/ld.bfd: <any>.o: warning: missing IBT and SHSTK properties
```

Every function that can be reached indirectly starts with `endbr64`. (`twice` is gone: GCC inlined `apply(twice, 20)` into `main` and computed it at compile time.)

The markings are a **GNU property note** (`.note.gnu.property`) in each object file. The linker ANDs them: the output is marked only if *every* input is marked. One unmarked assembly file silently disables CET for the whole program. `-z cet-report=warning` (or `=error`) makes the linker say which file is to blame.

To mark a hand-written `.S` file: include GCC's `<cet.h>`, which emits the property note when `-fcf-protection` is on (it defines `__CET__`), and put `_CET_ENDBR` (`endbr64` or nothing) at every function that may be reached indirectly, which for a global function means all of them. The file must be preprocessed, hence `.S` with a capital S:

```asm
// file: sec/add2.S
#include <cet.h>
    .intel_syntax noprefix
    .text
    .global add1
add1:
    _CET_ENDBR                          # endbr64 when compiled with -fcf-protection
    lea     rax, [rdi + 1]
    ret
    .section .note.GNU-stack,"",@progbits
```

```console
$ cd sec
$ gcc -O2 -fcf-protection=full cet.c add2.S -o cet_ok && ./cet_ok
42 41
$ readelf -n cet_ok | grep feature:
      Properties: x86 feature: IBT, SHSTK
$ gcc -fcf-protection=full -c add2.S -o add2.o && objdump -d -M intel add2.o | grep -A2 '<add1>:'
0000000000000000 <add1>:
   0:	f3 0f 1e fa          	endbr64
   4:	48 8d 47 01          	lea    rax,[rdi+0x1]
```

In NASM, write `endbr64` yourself and emit the note by hand (a `.note.gnu.property` section with type `GNU_PROPERTY_X86_FEATURE_1_AND` = `0xc0000002` and value 3); it is easier to keep CET-relevant code in GAS files.

**What actually runs here: nothing.** The test machine's Core i7-9750H has no CET (section 3.3 printed `CET_SS: 0, CET_IBT: 0` from `cpuid` leaf 7), and QEMU's user-mode emulator does not implement CET either (`qemu-x86_64 -cpu max` reports the same zeros), so the protection itself could not be demonstrated: on this CPU, `endbr64` is a NOP and nothing is enforced.

```console
$ cd inline
$ ./fixed | grep CET
AVX2: 1, AVX-512F: 0, CET_SS: 0, CET_IBT: 0
$ qemu-x86_64 -cpu max ./fixed | grep -E 'vendor|CET'
vendor: AuthenticAMD, max leaf >= 7: yes
AVX2: 1, AVX-512F: 0, CET_SS: 0, CET_IBT: 0
```

(The program from section 3.3 under QEMU 11.1's user-mode emulator with its richest CPU model: QEMU reports an AMD vendor string, and neither CET nor AVX-512.)
 Even on a CET-capable CPU, the support is layered:

- the **Linux kernel** supports user-space **shadow stacks** since version 6.6 (`CONFIG_X86_USER_SHADOW_STACK`), and uses IBT and shadow stacks for itself; it does **not** support user-space IBT;
- **glibc** 2.39 and later enables the shadow stack at startup if the executable and all its libraries are marked `SHSTK`, controlled with the tunable `GLIBC_TUNABLES=glibc.cpu.x86_shstk=on|off|permissive`;
- on Windows, the shadow stack is called *Hardware-enforced Stack Protection* (`/CETCOMPAT` linker flag).

If you write assembly that manipulates return addresses (coroutines, `longjmp`-like context switches, "pop the return address and jump" tricks), it breaks under shadow stacks: every `call` must be matched by a `ret` to the same address, or the code must use the shadow-stack instructions as glibc's `swapcontext` does.

### 6.7 Spectre, retpolines and `lfence`

Spectre-class attacks (2018 onward) do not corrupt memory. They make the CPU **speculatively** execute code that reads secret data, then recover the secret through a side channel (usually the cache timing) even though the speculation is rolled back architecturally.

- **Spectre v1 (bounds-check bypass).** `if (i < len) y = table[array[i] * 64];` The branch predictor guesses "taken" even for a huge `i`, the out-of-bounds `array[i]` is read speculatively, and its value selects which cache line of `table` gets loaded. Fixes: an `lfence` after the bounds check (`lfence` waits until all earlier instructions are complete before later ones start, so no load runs on a guess), or branch-free index masking (`i &= -(i < len)`, which is what Linux's `array_index_nospec()` does with `cmp`/`sbb`).
- **Spectre v2 (branch target injection).** The attacker trains the *indirect branch predictor* so that a victim's `call rax` speculatively goes to a gadget. Fixes: hardware (IBRS, eIBRS, IBPB, set through MSRs by the kernel) or **retpolines** in software.

A **retpoline** replaces an indirect `call rax` with a call to a thunk that turns the indirect branch into a `ret` whose prediction is forced into a harmless infinite loop:

```c
// file: sec/retpoline.c
int call_it(int (*fp)(int), int x) { return fp(x) + 1; }
```

```console
$ cd sec
$ sh ../compiler/asm.sh retpoline.c -O2 -mindirect-branch=thunk -mfunction-return=thunk
"call_it":
	sub	rsp, 8
	mov	rax, rdi
	mov	edi, esi
	call	"__x86_indirect_thunk_rax"
	add	rsp, 8
	add	eax, 1
	jmp	"__x86_return_thunk"
"__x86_return_thunk":
	call	.LIND1
.LIND0:
	pause
	lfence
	jmp	.LIND0
.LIND1:
	lea	rsp, [rsp+8]
	ret
"__x86_indirect_thunk_rax":
	call	.LIND3
.LIND2:
	pause
	lfence
	jmp	.LIND2
.LIND3:
	mov	QWORD PTR [rsp], rax
	ret
```

How `__x86_indirect_thunk_rax` works: `call .LIND3` pushes the address of `.LIND2` and records it in the **return stack buffer** (RSB), the predictor for `ret`. At `.LIND3`, the real target (`rax`) overwrites the return address on the stack, and `ret` jumps there. While the CPU waits to learn that, it *predicts* the `ret` from the RSB, i.e. it speculates into `.LIND2`: a harmless `pause; lfence` loop. The indirect branch predictor, which the attacker can train, is never used. `-mfunction-return=thunk` routes every `ret` through a similar thunk (a mitigation for *Retbleed* on some CPUs). Clang's spelling is `-mretpoline`, and its thunks are called `__llvm_retpoline_r11`.

Retpolines cost performance on every indirect call, so they are used mostly in kernels. The kernel reports what the running machine is vulnerable to and which mitigations are on; on the test machine:

```console
$ grep -H . /sys/devices/system/cpu/vulnerabilities/spectre_v1 /sys/devices/system/cpu/vulnerabilities/spectre_v2 /sys/devices/system/cpu/vulnerabilities/meltdown
/sys/devices/system/cpu/vulnerabilities/spectre_v1:Mitigation: usercopy/swapgs barriers and __user pointer sanitization
/sys/devices/system/cpu/vulnerabilities/spectre_v2:Mitigation: Enhanced / Automatic IBRS; IBPB: conditional; PBRSB-eIBRS: SW sequence; BHI: SW loop, KVM: SW loop
/sys/devices/system/cpu/vulnerabilities/meltdown:Not affected
```

This CPU has *enhanced IBRS* in hardware, so the kernel does not need retpolines for Spectre v2. Other assembly-level mitigations you will see in kernel code: `verw` (clears CPU buffers, MDS), `swapgs` followed by `lfence`, RSB stuffing (a series of `call`s to refill the return stack buffer after a context switch), and `int3` after an indirect `jmp` (stops straight-line speculation, `-mharden-sls=all`).

### 6.8 Return-oriented programming, in brief

With NX, an attacker can no longer run injected code, so they reuse code that is already executable. **Return-oriented programming** (ROP) chains short instruction sequences that end in `ret`, called **gadgets**, which already exist in the program and its libraries. If an attacker controls the stack (through an overflow), each `ret` pops the address of the next gadget, and the sequence of gadgets performs an arbitrary computation: load registers, then reach a system call. x86 makes this especially easy because instructions have variable length: decoding from the middle of an instruction gives *other* valid instructions, so a large binary contains many unintended gadgets. Jump-oriented programming (JOP) does the same with gadgets ending in indirect `jmp`/`call`.

The defences in this section stack up against it: **ASLR/PIE** hides where gadgets are, **canaries** stop the simplest stack overwrites, **RELRO** removes writable function pointers, and **CET** attacks ROP directly: the shadow stack makes a forged return address fault at the first `ret`, and IBT makes most JOP gadgets unusable because they do not start with `endbr64`. ARM64 has the equivalent pair, PAC (signed return addresses) and BTI (landing pads); see section 26 of the [ARM64 guide](../arm64-assembly-guide.md).

## 7. Instruction encoding in depth

ARM64 instructions are always 4 bytes. x86-64 instructions are **1 to 15 bytes** long, built from optional pieces in a fixed order. The format grew over 45 years by adding prefixes to the 8086's encoding, which explains most of its strange corners. Knowing it lets you read hex dumps, understand why some instructions are shorter (and therefore better), patch binaries, and write JIT compilers.

### 7.1 The general format

```
 [legacy prefixes] [REX or REX2 | VEX | EVEX] [opcode] [ModR/M] [SIB] [displacement] [immediate]
   0-4 bytes        1, 2, 3 or 4 bytes         1-3 B     0-1      0-1   0, 1, 2 or 4   0, 1, 2, 4 or 8
```

- **Legacy prefixes** modify the instruction (lock, repeat, operand size, segment).
- **REX** (one byte, `40`–`4F`) extends the register numbers from 3 to 4 bits and selects 64-bit operands. **VEX** (`C4`/`C5`) and **EVEX** (`62`) replace REX and some prefixes for AVX and AVX-512 instructions. **REX2** (`D5`) is the new APX prefix with 5-bit register numbers.
- **Opcode**: 1 byte, or 2–3 bytes starting with `0F` (`0F xx`, `0F 38 xx`, `0F 3A xx`).
- **ModR/M**: which registers or which memory addressing form.
- **SIB**: scale, index and base for complex addresses.
- **Displacement**: a constant added to the address (1 or 4 bytes; sign-extended).
- **Immediate**: a constant operand (1, 2 or 4 bytes; 8 only for `mov r64, imm64`).

The total may not exceed 15 bytes, or the CPU raises #UD.

### 7.2 Legacy prefixes

| Group | Byte | Meaning |
|---|---|---|
| 1 | `F0` | `lock` |
| 1 | `F2` | `repne`/`repnz`; also a *mandatory prefix* that selects SSE instructions (`F2 0F 58` = `addsd`) |
| 1 | `F3` | `rep`/`repe`; also a mandatory prefix (`F3 0F 58` = `addss`; `F3 0F B8` = `popcnt`; `F3 0F 1E FA` = `endbr64`; `F3 90` = `pause`) |
| 2 | `2E` `36` `3E` `26` `64` `65` | segment override CS, SS, DS, ES, FS, GS. In 64-bit mode only `FS` and `GS` still matter (thread-local storage). `3E` doubles as the CET `notrack` prefix, and `2E`/`3E` as old branch hints |
| 3 | `66` | operand size: 32 → 16 bits (`66 89 D8` = `mov ax, bx`); also a mandatory prefix (`66 0F 58` = `addpd`) |
| 4 | `67` | address size: 64 → 32 bits (`[eax]` instead of `[rax]`) |

Compilers also use redundant prefixes on purpose: `66 2E 0F 1F 84 00 00 00 00 00` is a 10-byte NOP (`cs nop WORD PTR [rax+rax*1+0x0]`, seen in section 4.3) used for padding.

### 7.3 REX

In 64-bit mode, bytes `40`–`4F` are the **REX** prefix (in 32-bit mode they were `inc`/`dec` of a register, which is why those one-byte forms no longer exist in 64-bit code). Its low four bits:

```
  0100 W R X B
       | | | +-- B: 4th bit of ModR/M.rm, of SIB.base, or of the register in the opcode
       | | +---- X: 4th bit of SIB.index
       | +------ R: 4th bit of ModR/M.reg
       +-------- W: 64-bit operand size
```

So `r8`–`r15` need REX, and 64-bit operands need REX.W. Some rules:

- Most instructions default to **32-bit** operands in 64-bit mode; `REX.W` makes them 64-bit. Writing a 32-bit register zero-extends into the 64-bit one, which is why compilers prefer `mov eax, 1` (5 bytes) to `mov rax, 1` (7 bytes).
- Near branches, `push`, `pop`, `call`, `ret` default to 64 bits and need no REX.W.
- With *any* REX prefix (even `40`, no bits set), register numbers 4–7 in byte instructions mean `spl`, `bpl`, `sil`, `dil` instead of `ah`, `ch`, `dh`, `bh`. So an instruction cannot use `ah` and `sil` together, and `mov sil, 1` is `40 B6 01`, one byte longer than `mov dh, 1` (`B6 01`).

### 7.4 Opcodes

There are several **opcode maps**: the one-byte map, `0F xx` (two-byte), `0F 38 xx` and `0F 3A xx` (three-byte, mostly SSE3+ instructions). VEX and EVEX encode the map number inside the prefix instead of the escape bytes. Opcode descriptions in the Intel SDM use a compact notation you must know to read it:

| Notation | Meaning | Example |
|---|---|---|
| `/r` | ModR/M has a register operand in `reg` and a register or memory operand in `rm` | `89 /r` = `mov r/m32, r32` |
| `/0` … `/7` | `ModR/M.reg` is not a register but an **opcode extension** | `83 /0 ib` = `add r/m, imm8`; `83 /5 ib` = `sub`; `83 /7 ib` = `cmp` |
| `+rb`, `+rw`, `+rd`, `+ro` | the register number is added to the opcode byte | `50+rd` = `push`; `B8+rd id` = `mov r32, imm32` |
| `ib`, `iw`, `id`, `io` | 1-, 2-, 4-, 8-byte immediate | |
| `cb`, `cd` | 1- or 4-byte relative branch offset | `EB cb` = `jmp rel8`; `E8 cd` = `call rel32` |
| `REX.W +` | needs REX.W | `REX.W + 8B /r` = `mov r64, r/m64` |

Many operations have several encodings, and assemblers pick the shortest: `add eax, 1` is `83 C0 01` (imm8, sign-extended) and `add eax, 1000` is `05 E8 03 00 00` (a special short form for `eax`, no ModR/M).

### 7.5 ModR/M and SIB

```
 ModR/M:  mod(2) reg(3) rm(3)          SIB:  scale(2) index(3) base(3)
```

`reg` is a register operand (or opcode extension); `mod` and `rm` together describe the other operand:

| `mod` | `rm` ≠ 100, 101 | `rm` = 100 | `rm` = 101 |
|---|---|---|---|
| `00` | `[reg]` | SIB follows | **`[rip + disp32]`** (in 32-bit mode: `[disp32]`) |
| `01` | `[reg + disp8]` | SIB + disp8 | `[rbp/r13 + disp8]` |
| `10` | `[reg + disp32]` | SIB + disp32 | `[rbp/r13 + disp32]` |
| `11` | the register itself | `rsp`/`r12` register | `rbp`/`r13` register |

Register numbers: `rax`=0, `rcx`=1, `rdx`=2, `rbx`=3, `rsp`=4, `rbp`=5, `rsi`=6, `rdi`=7, and `r8`–`r15` = 8–15 (with the REX bit). The table explains two famous irregularities:

- **`[rsp]` and `[r12]` always need a SIB byte**, because `rm = 100` means "SIB follows". So `mov rax, [r12]` is one byte longer than `mov rax, [r11]`.
- **`[rbp]` and `[r13]` cannot be encoded with `mod = 00`**, because `rm = 101, mod = 00` means RIP-relative. The assembler uses `[rbp + 0]` with an 8-bit displacement of zero, also one byte longer.

The SIB byte gives `[base + index * 2^scale]`. Index `100` (`rsp`) means "no index", which is why `rsp` can never be an index register. Base `101` with `mod = 00` means "no base, disp32".

### 7.6 Decoding by hand

Let us decode some instructions, then check with the assembler and `objdump`.

**`B8 01 00 00 00`**: opcode `B8+rd` with register 0 → `mov eax, imm32`; the immediate is little-endian `00000001`. → `mov eax, 1`.

**`48 89 D8`**: `48` = REX `0100 1000`: W=1 (64-bit). `89 /r` = `mov r/m, r`. ModR/M `D8` = `11 011 000`: mod=11 (register), reg=011 (`rbx`, the source), rm=000 (`rax`, the destination). → `mov rax, rbx`.

**`48 83 44 24 08 01`**: REX.W. `83` = group-1 with imm8. ModR/M `44` = `01 000 100`: mod=01 (disp8), reg=000 (`/0` = `add`), rm=100 (SIB follows). SIB `24` = `00 100 100`: scale 1, index 100 (none), base 100 (`rsp`). disp8 = `08`, imm8 = `01`. → `add qword ptr [rsp + 8], 1`.

**`45 8B 65 00`**: REX `45` = `0100 0101`: W=0 (32-bit), R=1, B=1. `8B /r` = `mov r, r/m`. ModR/M `65` = `01 100 101`: mod=01 (disp8), reg = R:100 = 12 (`r12d`), rm = B:101 = 13 (`r13`). disp8 = `00`. → `mov r12d, dword ptr [r13 + 0]`: the "`[r13]` needs a zero displacement" rule.

**`48 8D 05 10 00 00 00`**: REX.W, `8D` = `lea`. ModR/M `05` = `00 000 101`: mod=00 with rm=101 → RIP-relative, reg=000 (`rax`). disp32 = `0x10`. → `lea rax, [rip + 0x10]`: the address of the *next* instruction plus 16.

**`F0 48 0F B1 54 CF 10`**: `F0` = lock; REX.W; `0F B1 /r` = `cmpxchg r/m64, r64`. ModR/M `54` = `01 010 100`: disp8, reg=010 (`rdx`), SIB follows. SIB `CF` = `11 001 111`: scale=8, index=001 (`rcx`), base=111 (`rdi`). disp8 = `10`. → `lock cmpxchg qword ptr [rdi + rcx*8 + 16], rdx`.

```asm
// file: enc/decode.S
    .intel_syntax noprefix
    .text
    mov     eax, 1
    mov     rax, rbx
    add     qword ptr [rsp + 8], 1
    mov     r12d, dword ptr [r13]
    lea     rax, [rip + 0x10]
    lock cmpxchg qword ptr [rdi + rcx*8 + 16], rdx
    add     eax, 1
    add     eax, 1000
    mov     ah, 1
    mov     sil, 1
    movabs  rax, 0x1122334455667788
    push    r12
    pause
    endbr64
```

```console
$ cd enc
$ gcc -c decode.S -o decode.o && objdump -d -M intel decode.o | tail -n +8
   0:	b8 01 00 00 00       	mov    eax,0x1
   5:	48 89 d8             	mov    rax,rbx
   8:	48 83 44 24 08 01    	add    QWORD PTR [rsp+0x8],0x1
   e:	45 8b 65 00          	mov    r12d,DWORD PTR [r13+0x0]
  12:	48 8d 05 10 00 00 00 	lea    rax,[rip+0x10]        # 0x29
  19:	f0 48 0f b1 54 cf 10 	lock cmpxchg QWORD PTR [rdi+rcx*8+0x10],rdx
  20:	83 c0 01             	add    eax,0x1
  23:	05 e8 03 00 00       	add    eax,0x3e8
  28:	b4 01                	mov    ah,0x1
  2a:	40 b6 01             	mov    sil,0x1
  2d:	48 b8 88 77 66 55 44 	movabs rax,0x1122334455667788
  34:	33 22 11 
  37:	41 54                	push   r12
  39:	f3 90                	pause
  3b:	f3 0f 1e fa          	endbr64
```

Every byte matches. `objdump` even computes the RIP-relative target (`# 0x29` = address of the next instruction `0x19` + `0x10`). And `ah` versus `sil` shows the REX rule: `40` is a REX prefix with no bits set, there only to say "register 6 means `sil`, not `dh`".

You can ask the assembler for a particular encoding with **pseudo-prefixes**: `{disp8}`, `{disp32}` (displacement size), `{load}`/`{store}` (which direction of a `mov r, r`), `{vex}`, `{vex3}`, `{evex}` (prefix form), `{rex}`, `{rex2}`. NASM uses `strict` and `byte`/`dword` size keywords on operands for the same purpose. This matters for code that is patched later, and for padding to an alignment with longer instructions instead of NOPs.

```asm
// file: enc/pseudo.S
    .intel_syntax noprefix
    .text
    mov     eax, dword ptr [rbx]
    {disp32} mov eax, dword ptr [rbx]
    mov     eax, ecx
    {load} mov eax, ecx
    vaddps  ymm1, ymm2, ymm3
    {vex3} vaddps ymm1, ymm2, ymm3
```

```console
$ cd enc
$ gcc -c pseudo.S -o pseudo.o && objdump -d -M intel pseudo.o | tail -n +8
   0:	8b 03                	mov    eax,DWORD PTR [rbx]
   2:	8b 83 00 00 00 00    	mov    eax,DWORD PTR [rbx+0x0]
   8:	89 c8                	mov    eax,ecx
   a:	8b c1                	mov    eax,ecx
   c:	c5 ec 58 cb          	vaddps ymm1,ymm2,ymm3
  10:	c4 e1 6c 58 cb       	vaddps ymm1,ymm2,ymm3
```

Same instructions, different bytes: `mov eax, ecx` can be `89 /r` (store form: `rm` is the destination) or `8B /r` (load form: `reg` is the destination).

### 7.7 VEX, EVEX and REX2

**VEX** (AVX, 2011) packs REX bits, the opcode map, the `66`/`F2`/`F3` mandatory prefix and a **third register operand** into 2 or 3 bytes. Several fields are stored **inverted** (written with a bar), so that the common values come out as 1-bits; that is how `C4`/`C5`, which were `les`/`lds` in 32-bit mode, can be reused (in 32-bit mode, the following byte's top bits are 11 for VEX, which would be an invalid register operand for `les`).

```
 2-byte VEX:  C5 | R̄ v̄v̄v̄v̄ L pp                         (map 0F only, no X/B/W)
 3-byte VEX:  C4 | R̄ X̄ B̄ m-mmmm | W v̄v̄v̄v̄ L pp
   vvvv = the extra source register (inverted), L = vector length (0: 128, 1: 256),
   pp = implied prefix (00 none, 01 66, 10 F3, 11 F2), mmmmm = map (1: 0F, 2: 0F38, 3: 0F3A)
```

**`C5 EC 58 CB`** = `vaddps ymm1, ymm2, ymm3`: `EC` = `1 1101 1 00`: R̄=1 (R=0), v̄v̄v̄v̄=1101 → vvvv=0010 = `ymm2`, L=1 (256-bit), pp=00 (no prefix: `ps`). Opcode `58` (`addps`). ModR/M `CB` = `11 001 011`: reg=1 (`ymm1`, destination), rm=3 (`ymm3`).

**EVEX** (AVX-512, 2016) is 4 bytes: `62` plus three payload bytes. It adds a 5th register bit (32 vector registers), the **mask register** `k0`–`k7` (`aaa`), zeroing (`z`), 512-bit length (`L'L`), embedded broadcast and rounding (`b`), and a *compressed displacement* (`disp8 * N`: the 8-bit displacement is scaled by the memory operand size, so `[rax + 256]` with a 64-byte operand still fits in one byte).

```
 EVEX:  62 | R X B R' 0 m m m | W v v v v 1 p p | z L' L b V' a a a
```

**APX** (*Advanced Performance Extensions*, announced by Intel in 2023) adds 16 more general registers `r16`–`r31` and three-operand integer instructions. It uses the new **REX2** prefix `D5` (2 bytes, with the high register bits) and an extended EVEX. Binutils 2.47 already assembles it; no shipping CPU on the test machine supports it, so it was only assembled, not run:

```asm
// file: enc/vex.S
    .intel_syntax noprefix
    .text
    vaddps  ymm1, ymm2, ymm3                    # VEX2
    vfmadd231ps ymm0, ymm1, ymmword ptr [rax]   # VEX3: map 0F38 needs the 3-byte form
    vaddps  zmm1{k1}, zmm2, zmm3                # EVEX (AVX-512): assembled, not run here
    vaddps  zmm1, zmm2, zmmword ptr [rax + 256] # EVEX disp8*N: 256 / 64 = 4
    add     r16, r17                            # APX REX2: assembled, not run here
```

```console
$ cd enc
$ gcc -c vex.S -o vex.o && objdump -d -M intel vex.o | tail -n +8
   0:	c5 ec 58 cb          	vaddps ymm1,ymm2,ymm3
   4:	c4 e2 75 b8 00       	vfmadd231ps ymm0,ymm1,YMMWORD PTR [rax]
   9:	62 f1 6c 49 58 cb    	vaddps zmm1{k1},zmm2,zmm3
   f:	62 f1 6c 48 58 48 04 	vaddps zmm1,zmm2,ZMMWORD PTR [rax+0x100]
  16:	d5 58 01 c8          	add    r16,r17
```

Look at byte `04` in the fourth instruction: the displacement 256 is stored as 4 (times 64 bytes). And in the `C4 E2 75 B8 00` FMA: `E2` = R̄X̄B̄ = 111 (no extension), map 00010 = `0F 38`; `75` = W=0, v̄v̄v̄v̄ = 1110 → `ymm1`, L=1, pp=01 (`66`).

### 7.8 A tiny JIT compiler

A **JIT** (*just-in-time*) compiler writes machine code into memory at run time and then calls it. Everything in this section comes together: we emit bytes we decoded by hand, and section 6.2's W^X rule decides how the memory is mapped.

The program compiles an expression in **reverse Polish notation** over one variable `x` into a function `long f(long x)`. It uses the machine stack as the expression stack, so each token becomes a fixed instruction sequence:

| Token | Code | Bytes |
|---|---|---|
| `x` | `push rdi` | `57` |
| number *n* | `mov rax, n` (imm64) ; `push rax` | `48 B8` *n (8 bytes)* `50` |
| `+` | `pop rcx` ; `pop rax` ; `add rax, rcx` ; `push rax` | `59 58 48 01 C8 50` |
| `-` | … `sub rax, rcx` … | `59 58 48 29 C8 50` |
| `*` | … `imul rax, rcx` … | `59 58 48 0F AF C1 50` |
| end | `pop rax` ; `ret` | `58 C3` |

```c
// file: enc/jit.c
#include <ctype.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>

typedef struct { uint8_t *p; size_t n; } Buf;

static void emit(Buf *b, const void *bytes, size_t n) { memcpy(b->p + b->n, bytes, n); b->n += n; }
#define EMIT(b, ...) emit(b, (const uint8_t[]){ __VA_ARGS__ }, sizeof((const uint8_t[]){ __VA_ARGS__ }))

static void emit_imm64(Buf *b, int64_t v) {         /* mov rax, imm64 ; push rax */
    EMIT(b, 0x48, 0xB8);                            /* REX.W + B8+r (rax = 0) */
    emit(b, &v, 8);                                 /* the immediate, little-endian */
    EMIT(b, 0x50);                                  /* push rax = 50+r */
}

/* Compile an RPN expression in x (e.g. "x x * 3 x * + 7 +") into long f(long x). */
static size_t compile(Buf *b, const char *src) {
    for (const char *s = src; *s; ) {
        if (isspace((unsigned char)*s)) { s++; continue; }
        if (*s == 'x') { EMIT(b, 0x57); s++; continue; }               /* push rdi */
        if (isdigit((unsigned char)*s)) {
            char *end;
            emit_imm64(b, strtoll(s, &end, 10));
            s = end;
            continue;
        }
        EMIT(b, 0x59, 0x58);                                           /* pop rcx ; pop rax */
        switch (*s++) {
        case '+': EMIT(b, 0x48, 0x01, 0xC8); break;        /* add rax, rcx:  01 /r, ModR/M 11 001 000 */
        case '-': EMIT(b, 0x48, 0x29, 0xC8); break;        /* sub rax, rcx:  29 /r */
        case '*': EMIT(b, 0x48, 0x0F, 0xAF, 0xC1); break;  /* imul rax, rcx: 0F AF /r, ModR/M 11 000 001 */
        default: fprintf(stderr, "bad token\n"); exit(1);
        }
        EMIT(b, 0x50);                                                 /* push rax */
    }
    EMIT(b, 0x58, 0xC3);                                               /* pop rax ; ret */
    return b->n;
}

int main(int argc, char **argv) {
    const char *expr = argc > 1 ? argv[1] : "x x * 3 x * + 7 +";
    size_t size = 4096;
    /* 1. map the buffer writable but NOT executable */
    uint8_t *mem = mmap(NULL, size, PROT_READ | PROT_WRITE, MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (mem == MAP_FAILED) { perror("mmap"); return 1; }
    Buf b = { mem, 0 };
    size_t n = compile(&b, expr);
    /* 2. flip it to executable and NOT writable (W^X) */
    if (mprotect(mem, size, PROT_READ | PROT_EXEC) != 0) { perror("mprotect"); return 1; }
    long (*f)(long) = (long (*)(long))mem;

    printf("%s: %zu bytes of machine code\n", expr, n);
    for (long x = 0; x <= 3; x++) printf("f(%ld) = %ld\n", x, f(x));
    FILE *out = fopen("jit.bin", "wb");             /* save the code for objdump */
    fwrite(mem, 1, n, out);
    fclose(out);
    munmap(mem, size);
    return 0;
}
```

```console
$ cd enc
$ gcc -O2 -Wall jit.c -o jit
$ ./jit
x x * 3 x * + 7 +: 53 bytes of machine code
f(0) = 7
f(1) = 11
f(2) = 17
f(3) = 25
$ ./jit "x 1 - x 1 + *"
x 1 - x 1 + *: 45 bytes of machine code
f(0) = -1
f(1) = 0
f(2) = 3
f(3) = 8
$ ./jit "x x * 3 x * + 7 +" > /dev/null && objdump -D -b binary -m i386:x86-64 -M intel jit.bin | tail -n +8
   0:	57                   	push   rdi
   1:	57                   	push   rdi
   2:	59                   	pop    rcx
   3:	58                   	pop    rax
   4:	48 0f af c1          	imul   rax,rcx
   8:	50                   	push   rax
   9:	48 b8 03 00 00 00 00 	movabs rax,0x3
  10:	00 00 00 
  13:	50                   	push   rax
  14:	57                   	push   rdi
  15:	59                   	pop    rcx
  16:	58                   	pop    rax
  17:	48 0f af c1          	imul   rax,rcx
  1b:	50                   	push   rax
  1c:	59                   	pop    rcx
  1d:	58                   	pop    rax
  1e:	48 01 c8             	add    rax,rcx
  21:	50                   	push   rax
  22:	48 b8 07 00 00 00 00 	movabs rax,0x7
  29:	00 00 00 
  2c:	50                   	push   rax
  2d:	59                   	pop    rcx
  2e:	58                   	pop    rax
  2f:	48 01 c8             	add    rax,rcx
  32:	50                   	push   rax
  33:	58                   	pop    rax
  34:	c3                   	ret
```

`objdump -b binary -m i386:x86-64` disassembles raw bytes without any ELF headers: perfect for checking JIT output. Real JITs go much further (register allocation instead of `push`/`pop` pairs like `50 59` that cancel out, `mov rax, imm32` when the constant fits), but the principles are the same:

- **W^X**: write while `PROT_READ|PROT_WRITE`, run while `PROT_READ|PROT_EXEC`. Some JITs instead map the same physical memory twice (one writable view, one executable view, with `memfd_create`).
- **Instruction cache**: on x86 the caches are coherent with stores, so no explicit flush is needed after writing code (on ARM64 you must clean the data cache and invalidate the instruction cache, see section 27 of the [ARM64 guide](../arm64-assembly-guide.md)). Modifying code that *another thread* may be executing needs a serializing instruction on that core (cross-modifying code rules in the Intel SDM).
- **The ABI still applies**: generated code must preserve callee-saved registers and keep the stack balanced and aligned when it calls out.

## 8. Performance

### 8.1 How a modern x86 core runs your code

An x86 core today is an **out-of-order superscalar** machine with a front end that translates x86 instructions into simpler internal operations:

```
 fetch 16 B/cycle -> decode (4-5 x86 insns/cycle) -> uops -> rename/allocate (4-6 uops/cycle)
                       |  (decoded uop cache, DSB)                 |
                       +--------------------------------------------+
                                                                    v
              scheduler (reservation station) -> execution ports 0..7 (or more)
                                                                    v
                              reorder buffer (~224 uops on Skylake) -> retire in order
```

- **uops** (micro-operations): most simple instructions are one uop; a load+ALU instruction like `add rax, [rdi]` is one *fused* uop in the front end that splits into a load and an add in the back end; complex ones (`div`, `rep movsb`, `cpuid`) are many uops from microcode.
- **Out of order**: up to a couple of hundred uops are in flight. An instruction runs as soon as its inputs are ready and a suitable **execution port** is free, not in program order. Results are *retired* (made architecturally visible) in order.
- **Register renaming** removes false dependencies: two independent writes to `rax` get different physical registers. Zeroing idioms (`xor eax, eax`) and many `mov reg, reg` are handled entirely at rename (zero latency, no port).

The two numbers that describe an instruction:

- **Latency**: cycles from when its inputs are ready until its result is ready. It limits **dependency chains**.
- **Reciprocal throughput**: average cycles between two *independent* instances of it. It limits code with lots of independent work.

On Skylake-family cores (the test machine's Coffee Lake is one): `add` latency 1, throughput 0.25 (4 per cycle, ports 0, 1, 5, 6); `imul r64, r64` latency 3, throughput 1 (port 1 only); a load from L1 latency 4–5, throughput 0.5 (two load ports, 2 and 3); 64-bit `div` latency 35–88; `popcnt` latency 3, throughput 1. Section 8.11 lists where such numbers come from.

### 8.2 Measuring: counters from inside the program

`perf stat` measures whole programs. To measure one loop, it is more precise to read the counters around the loop. Linux gives every program access to its *own* user-mode counters through `perf_event_open(2)` (allowed with the common default `perf_event_paranoid` = 2). This header opens four counters for the calling thread: core cycles, retired instructions, branch misses, and the Intel-specific raw event `UOPS_ISSUED.ANY` (event `0x0E`, umask `0x01` on Skylake-family cores; other CPUs need other codes):

```c
// file: perf/perfc.h
/* perfc.h: count hardware events for a region of code, user space only.
   Uses perf_event_open(2) directly, so it works without the perf tool. */
#pragma once
#include <linux/perf_event.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/syscall.h>
#include <unistd.h>

enum { PC_CYCLES, PC_INSNS, PC_BRMISS, PC_UOPS, PC_N };
typedef struct { int fd[PC_N]; uint64_t v[PC_N]; } perfc;

static int pc_open(uint32_t type, uint64_t config) {
    struct perf_event_attr a;
    memset(&a, 0, sizeof a);
    a.size = sizeof a;
    a.type = type;
    a.config = config;
    a.disabled = 1;
    a.exclude_kernel = 1;          /* user mode only: allowed with perf_event_paranoid <= 2 */
    a.exclude_hv = 1;
    return (int)syscall(SYS_perf_event_open, &a, 0, -1, -1, 0);   /* this thread, any CPU */
}

static void pc_init(perfc *p) {
    p->fd[PC_CYCLES] = pc_open(PERF_TYPE_HARDWARE, PERF_COUNT_HW_CPU_CYCLES);
    p->fd[PC_INSNS]  = pc_open(PERF_TYPE_HARDWARE, PERF_COUNT_HW_INSTRUCTIONS);
    p->fd[PC_BRMISS] = pc_open(PERF_TYPE_HARDWARE, PERF_COUNT_HW_BRANCH_MISSES);
    p->fd[PC_UOPS]   = pc_open(PERF_TYPE_RAW, 0x010E);    /* UOPS_ISSUED.ANY, Skylake-family Intel */
    if (p->fd[PC_CYCLES] < 0) { perror("perf_event_open"); _exit(1); }
}

static void pc_start(perfc *p) {
    for (int i = 0; i < PC_N; i++)
        if (p->fd[i] >= 0) {
            ioctl(p->fd[i], PERF_EVENT_IOC_RESET, 0);
            ioctl(p->fd[i], PERF_EVENT_IOC_ENABLE, 0);
        }
}

static void pc_stop(perfc *p) {
    for (int i = 0; i < PC_N; i++) {
        p->v[i] = 0;
        if (p->fd[i] >= 0) {
            ioctl(p->fd[i], PERF_EVENT_IOC_DISABLE, 0);
            if (read(p->fd[i], &p->v[i], 8) != 8) p->v[i] = 0;
        }
    }
}
```

**About the numbers below.** Timing results change from run to run, so in the outputs the cycle counts are shown as `<any>`, and the text gives the values measured on the test machine. The machine was heavily loaded by other jobs while these ran (the other hyper-thread of the same core was often busy), which makes throughput-bound results noisier and slower than the textbook values; latency-bound results were stable. Counts of uops, instructions and branch misses do not depend on timing and are shown exactly.

### 8.3 Latency versus throughput, uops and macro-fusion

```asm
// file: perf/kern.S
    .intel_syntax noprefix
    .text
    .global lat_imul, thr_imul, fused, unfused, popcnt_dep, popcnt_xor, partial_al, full_eax
# each function runs its loop body rdi times

lat_imul:                       # 4 dependent multiplies per iteration
    mov     eax, 1
1:  imul    rax, rax
    imul    rax, rax
    imul    rax, rax
    imul    rax, rax
    dec     rdi
    jnz     1b
    ret

thr_imul:                       # 4 independent multiplies per iteration
    mov     eax, 1
    mov     edx, 1
    mov     esi, 1
    mov     ecx, 1
1:  imul    rax, rax
    imul    rdx, rdx
    imul    rsi, rsi
    imul    rcx, rcx
    dec     rdi
    jnz     1b
    ret

fused:
1:  add     rax, 1
    dec     rdi                 # dec + jnz are adjacent: macro-fused into one uop
    jnz     1b
    ret

unfused:
1:  dec     rdi
    lea     rax, [rax + 1]      # separates dec from jnz: no fusion (lea does not touch flags)
    jnz     1b
    ret

popcnt_dep:
1:  popcnt  rax, rsi            # false dependency on the destination (Intel before Cannon Lake)
    popcnt  rax, rsi
    popcnt  rax, rsi
    popcnt  rax, rsi
    dec     rdi
    jnz     1b
    ret

popcnt_xor:
1:  xor     eax, eax            # zeroing idiom: breaks the false dependency
    popcnt  rax, rsi
    xor     eax, eax
    popcnt  rax, rsi
    xor     eax, eax
    popcnt  rax, rsi
    xor     eax, eax
    popcnt  rax, rsi
    dec     rdi
    jnz     1b
    ret

partial_al:
1:  mov     al, 1               # writes 8 bits: must merge with the old rax
    mov     al, 2
    mov     al, 3
    mov     al, 4
    dec     rdi
    jnz     1b
    ret

full_eax:
1:  mov     eax, 1              # writes the whole register: no dependency
    mov     eax, 2
    mov     eax, 3
    mov     eax, 4
    dec     rdi
    jnz     1b
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: perf/kern.c
#include "perfc.h"
void lat_imul(long), thr_imul(long), fused(long), unfused(long);
void popcnt_dep(long), popcnt_xor(long), partial_al(long), full_eax(long);
static perfc pc;

static void run(const char *name, void (*f)(long), int ops_per_iter) {
    long n = 20000000;
    f(1000);                                    /* warm up */
    pc_start(&pc);
    f(n);
    pc_stop(&pc);
    printf("%-11s insns/iter %2.0f  uops/iter %2.0f  cycles/op %.2f\n", name,
           (double)pc.v[PC_INSNS] / n, (double)pc.v[PC_UOPS] / n,
           (double)pc.v[PC_CYCLES] / n / ops_per_iter);
}

int main(void) {
    pc_init(&pc);
    run("lat_imul", lat_imul, 4);
    run("thr_imul", thr_imul, 4);
    run("fused", fused, 1);
    run("unfused", unfused, 1);
    run("popcnt_dep", popcnt_dep, 4);
    run("popcnt_xor", popcnt_xor, 4);
    run("partial_al", partial_al, 4);
    run("full_eax", full_eax, 4);
    return 0;
}
```

```console
$ cd perf
$ gcc -O2 kern.c kern.S -o kern && ./kern
lat_imul    insns/iter  6  uops/iter  5  cycles/op <any>
thr_imul    insns/iter  6  uops/iter  5  cycles/op <any>
fused       insns/iter  3  uops/iter  2  cycles/op <any>
unfused     insns/iter  3  uops/iter  3  cycles/op <any>
popcnt_dep  insns/iter  6  uops/iter  5  cycles/op <any>
popcnt_xor  insns/iter 10  uops/iter  9  cycles/op <any>
partial_al  insns/iter  6  uops/iter  5  cycles/op <any>
full_eax    insns/iter  6  uops/iter  5  cycles/op <any>
```

Measured cycles per operation on the test machine, over several runs:

| Loop | cycles/op | Explanation |
|---|---|---|
| `lat_imul` | 3.00 | each `imul` waits for the previous one: the **latency** (3) |
| `thr_imul` | 1.02 | four independent chains: limited by **throughput** (one `imul` per cycle, port 1) |
| `popcnt_dep` | 3.00 | `popcnt rax, rsi` does not read `rax`, yet waits for it: a **false dependency** on the destination, an erratum of Intel cores before Cannon Lake. The loop runs at `popcnt`'s latency |
| `popcnt_xor` | 1.4–1.9 | `xor eax, eax` breaks the chain; this is why compilers emit it before `popcnt`, `lzcnt` and `tzcnt` (section 4.8). (The ideal 1.0 was not reached on the busy machine) |
| `partial_al` | 1.01 | writing `al` keeps bits 8–63 of `rax`, so each write depends on the previous one |
| `full_eax` | 0.6–0.9 | each write is independent (ideal: 0.25, four ALU ports) |

And the uop counts show **macro-fusion**: `fused` executes 3 instructions per iteration but only 2 uops, because `dec rdi; jnz` became one uop. Intel cores fuse `cmp`, `test`, `add`, `sub`, `and`, `inc`, `dec` with a following conditional jump (with some restrictions on which jumps); AMD Zen fuses `cmp`/`test` (and more on newer cores). The pair must be adjacent. In `unfused` the `lea` sits between `dec` and `jnz`, so they cannot fuse: 3 uops. Fusion saves front-end bandwidth and buffer space, which matters in tight loops. Note also that `lat_imul` has 6 instructions but 5 uops: again the fused `dec`/`jnz`.

**Partial registers in general.** Writing an 8- or 16-bit register (`al`, `ax`) leaves the other bits unchanged, so the result depends on the old value. On Sandy Bridge to Haswell, reading the full register after writing `ah`/`al` costs a *merge uop*; older cores (P6) stalled for several cycles. Writing a 32-bit register zero-extends and never has this problem. Rules: load bytes with `movzx eax, byte ptr [...]`, not `mov al, [...]`; set booleans with `xor eax, eax` before `setcc al`; avoid `ah`/`bh`/`ch`/`dh` in hot code.

### 8.4 Static analysis with llvm-mca

**llvm-mca** (*Machine Code Analyzer*) simulates how a CPU model would schedule a piece of code, using the same tables LLVM uses for scheduling. It is deterministic, which makes it good for understanding *why* a loop is slow:

```asm
// file: perf/lat.s
.intel_syntax noprefix
imul rax, rax
imul rax, rax
imul rax, rax
imul rax, rax
```

```asm
// file: perf/thr.s
.intel_syntax noprefix
imul rax, rax
imul rdx, rdx
imul rsi, rsi
imul rcx, rcx
```

```console
$ cd perf
$ sh ../box.sh llvm-mca -mcpu=skylake -iterations=100 lat.s 2>&1 | head -24
Iterations:        100
Instructions:      400
Total Cycles:      1203
Total uOps:        400

Dispatch Width:    6
uOps Per Cycle:    0.33
IPC:               0.33
Block RThroughput: 4.0


Instruction Info:
[1]: #uOps
[2]: Latency
[3]: RThroughput
[4]: MayLoad
[5]: MayStore
[6]: HasSideEffects (U)

[1]    [2]    [3]    [4]    [5]    [6]    Instructions:
 1      3     1.00                        imul	rax, rax
 1      3     1.00                        imul	rax, rax
 1      3     1.00                        imul	rax, rax
 1      3     1.00                        imul	rax, rax
$ sh ../box.sh llvm-mca -mcpu=skylake -iterations=100 thr.s 2>&1 | sed -n '/^Iterations/,/^IPC/p'
Iterations:        100
Instructions:      400
Total Cycles:      405
Total uOps:        400

Dispatch Width:    6
uOps Per Cycle:    0.99
IPC:               0.99
$ sh ../box.sh llvm-mca -mcpu=skylake -timeline -timeline-max-iterations=2 -iterations=2 thr.s 2>&1 | sed -n '/^Timeline view/,/^$/p;/^\[0,0\]/,/^$/p'
Timeline view:
                    012
Index     0123456789

[0,0]     DeeeER    . .   imul	rax, rax
[0,1]     D=eeeER   . .   imul	rdx, rdx
[0,2]     D==eeeER  . .   imul	rsi, rsi
[0,3]     D===eeeER . .   imul	rcx, rcx
[1,0]     D====eeeER. .   imul	rax, rax
[1,1]     D=====eeeER .   imul	rdx, rdx
[1,2]     .D=====eeeER.   imul	rsi, rsi
[1,3]     .D======eeeER   imul	rcx, rcx
```

llvm-mca predicts 1203 cycles for 100 iterations of the dependent chain (3 cycles per `imul`) and about 400 for the independent version, matching the measurement. In the **timeline**, `D` is dispatch, `e` execution, `E` the end of execution, `R` retirement and `=` waiting: each independent `imul` starts one cycle after the previous one because all must use port 1. Instructions per cycle (`IPC`) and the per-port pressure table (which the `head` cut off) answer "which port is the bottleneck?". llvm-mca knows nothing about caches, branch mispredictions or memory: it assumes all loads hit L1. Use `-mcpu=` for the machine you care about (`znver4`, `alderlake`, `sapphirerapids`, …). Intel's similar tool, IACA, is discontinued; **uiCA** (from the uops.info authors) is often more accurate for Intel cores.

### 8.5 Branch prediction: sorted versus unsorted data

The front end must guess the outcome of every conditional branch long before it executes, or the pipeline would stall. A **misprediction** throws away all the speculative work: about 15–20 cycles on modern cores. Predictors learn patterns, so a branch that depends on random data is the worst case.

```asm
// file: perf/branch.S
    .intel_syntax noprefix
    .text
    .global sum_branchy, sum_cmov

# long sum_branchy(const unsigned char *a, long n): sum of the elements >= 128, with a branch
sum_branchy:
    xor     eax, eax
    xor     ecx, ecx
1:  movzx   edx, byte ptr [rdi + rcx]
    cmp     edx, 128
    jb      2f                  # taken or not, depending on the data
    add     rax, rdx
2:  inc     rcx
    cmp     rcx, rsi
    jne     1b
    ret

# the same without a data-dependent branch
sum_cmov:
    xor     eax, eax
    xor     ecx, ecx
    xor     r8d, r8d
1:  movzx   edx, byte ptr [rdi + rcx]
    cmp     edx, 128
    cmovb   edx, r8d            # edx = 0 when below 128: a data dependency, not a branch
    add     rax, rdx
    inc     rcx
    cmp     rcx, rsi
    jne     1b
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: perf/branch.c
#include <stdlib.h>
#include "perfc.h"
long sum_branchy(const unsigned char *a, long n);
long sum_cmov(const unsigned char *a, long n);
enum { N = 1 << 24 };
static perfc pc;

static int cmp(const void *x, const void *y) {
    return *(const unsigned char *)x - *(const unsigned char *)y;
}

static void measure(const char *name, long (*f)(const unsigned char *, long), const unsigned char *a) {
    f(a, N);                                       /* warm up caches and predictors */
    pc_start(&pc);
    long s = f(a, N);
    pc_stop(&pc);
    printf("%-15s sum=%ld  branch misses %4.1f%% of elements  cycles/elem %.2f\n", name, s,
           100.0 * pc.v[PC_BRMISS] / N, (double)pc.v[PC_CYCLES] / N);
}

int main(void) {
    unsigned char *a = malloc(N);
    srand(1);
    for (long i = 0; i < N; i++) a[i] = rand() & 255;
    pc_init(&pc);
    measure("random, branch", sum_branchy, a);
    measure("random, cmov", sum_cmov, a);
    qsort(a, N, 1, cmp);
    measure("sorted, branch", sum_branchy, a);
    measure("sorted, cmov", sum_cmov, a);
    free(a);
    return 0;
}
```

```console
$ cd perf
$ gcc -O2 branch.c branch.S -o branch && ./branch
random, branch  sum=1606854552  branch misses 50.0% of elements  cycles/elem <any>
random, cmov    sum=1606854552  branch misses  0.0% of elements  cycles/elem <any>
sorted, branch  sum=1606854552  branch misses  0.0% of elements  cycles/elem <any>
sorted, cmov    sum=1606854552  branch misses  0.0% of elements  cycles/elem <any>
```

On the test machine the random, branchy version took 14.5–16.3 cycles per element; the other three took 2.2–4.5. The branch-miss counts explain it exactly: with random bytes the predictor is right only half of the time, and each miss costs about 25 cycles here (`0.5 × 25 ≈ 12.5` extra cycles per element). After sorting, the branch is "not taken" for the first half and "taken" for the second half: two mispredictions in total. The `cmov` version is fast either way, because there is nothing to predict.

This is why compilers like `cmov` for unpredictable conditions, and why they do *not* use it when the branch is predictable: `cmov` waits for both inputs, so it turns a control dependency (free when predicted) into a data dependency (always paid). If you know the data is random, write branch-free code; if you know it is predictable, a branch is fine. `__builtin_expect` and profile-guided optimization (`-fprofile-use`) tell the compiler what you know.

`perf stat` shows the same from outside the program:

```console
$ cd perf
$ sh ../box.sh gcc -O2 branch.c branch.S -o branch_fc
$ sh ../box.sh sh -c 'perf stat -o stat.txt -e branches:u,branch-misses:u ./branch_fc; grep branch stat.txt'
random, branch  sum=1606854552  branch misses <any>% of elements  cycles/elem <any>
random, cmov    sum=1606854552  branch misses  0.0% of elements  cycles/elem <any>
sorted, branch  sum=1606854552  branch misses  0.0% of elements  cycles/elem <any>
sorted, cmov    sum=1606854552  branch misses  0.0% of elements  cycles/elem <any>
 Performance counter stats for './branch_fc':
<any>branches:u<any>
<any>branch-misses:u<any>
```

(`perf stat` writes its report to stderr, the program writes to stdout, and through a pipe the two can come out in any order; `-o stat.txt` keeps them apart.) In one run `perf stat` counted about 6.5 billion branches and 109 million misses (the program's own 50 % of 16 M elements is 8.4 M per measured call, plus the warm-up calls and `qsort`). Notice also that the program's *own* numbers changed: it reported about 42 % instead of 50 % misses. Both tools now share the CPU's few counters, so the kernel **multiplexes** them (time-slices the events across the counters) and scales the counts; the percentage in parentheses after each `perf stat` line (about 99.4 %) is the fraction of time the event was really counted. When numbers matter, count few events at a time.

### 8.6 The memory hierarchy

The test machine's Core i7-9750H has, per core, a 32 KiB L1 data cache and a 256 KiB L2, plus a 12 MiB L3 shared by all six cores. The cost of a load depends on where the data is. A **pointer chase** (each load's address comes from the previous load) measures pure latency, because nothing can overlap:

```asm
// file: perf/chase.S
    .intel_syntax noprefix
    .text
    .global chase
# void *chase(void **p, long n): follow a chain of pointers n times
chase:
1:  mov     rdi, qword ptr [rdi]    # the next address depends on this load: pure latency
    dec     rsi
    jnz     1b
    mov     rax, rdi
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: perf/cache.c
#include <stdlib.h>
#include "perfc.h"
void *chase(void **p, long n);

/* One random cycle through all cache lines (64 bytes apart) of a buffer. */
static void **make_chain(size_t bytes) {
    size_t lines = bytes / 64;
    char *mem = aligned_alloc(4096, bytes);
    size_t *order = malloc(lines * sizeof *order);
    for (size_t i = 0; i < lines; i++) order[i] = i;
    for (size_t i = lines - 1; i > 0; i--) {           /* Fisher-Yates shuffle */
        size_t j = (size_t)rand() % (i + 1), t = order[i];
        order[i] = order[j];
        order[j] = t;
    }
    for (size_t i = 0; i < lines; i++)
        *(void **)(mem + order[i] * 64) = mem + order[(i + 1) % lines] * 64;
    free(order);
    return (void **)mem;
}

int main(void) {
    static const size_t sizes[] = { 16 << 10, 128 << 10, 1 << 20, 4 << 20, 64 << 20, 256 << 20 };
    perfc pc;
    pc_init(&pc);
    srand(1);
    for (int i = 0; i < 6; i++) {
        void **p = make_chain(sizes[i]);
        long n = 4000000;
        chase(p, sizes[i] / 64);                        /* one lap to warm up */
        pc_start(&pc);
        chase(p, n);
        pc_stop(&pc);
        printf("%7zu KiB: %6.1f cycles per load\n", sizes[i] >> 10, (double)pc.v[PC_CYCLES] / n);
        free(p);
    }
    return 0;
}
```

```console
$ cd perf
$ gcc -O2 cache.c chase.S -o cache && ./cache
     16 KiB: <any> cycles per load
    128 KiB: <any> cycles per load
   1024 KiB: <any> cycles per load
   4096 KiB: <any> cycles per load
  65536 KiB: <any> cycles per load
 262144 KiB: <any> cycles per load
```

One run on the test machine gave 4.1, 19.4, 50.1, 166.6, 200.7 and 213.2 cycles per load:

| Working set | Lives in | Cycles per load |
|---|---|---|
| 16 KiB | L1 | ~4 (the L1 latency) |
| 128 KiB | L2 | ~12 in theory; 19 measured, the random order also misses the first-level TLB |
| 1 MiB | L3 | ~40–50 |
| 4 MiB | L3 in theory | 167 measured: the L3 is shared with the other busy cores, and the page walks for a random walk over 1024 pages add up |
| 64–256 MiB | DRAM | 200+ (about 70–80 ns at this clock) |

Lessons for code: keep hot data small and contiguous; prefer arrays to linked structures; access memory sequentially when you can, because then the **hardware prefetchers** detect the pattern and fetch ahead; and remember that the **TLB** (the cache of page translations) is a cache too. Huge pages (2 MiB, `madvise(MADV_HUGEPAGE)`) cut TLB misses for big working sets.

### 8.7 Alignment and split loads

x86 allows unaligned loads and stores, and an unaligned access *inside* one 64-byte cache line costs nothing extra on modern cores. An access that **crosses a cache line** must touch two lines, and one that **crosses a 4 KiB page** needs two translations too:

```asm
// file: perf/align.S
    .intel_syntax noprefix
    .text
    .global load8
# void load8(const char *p, long n): 8 independent 8-byte loads from p, n times
load8:
1:  mov     rax, qword ptr [rdi]
    mov     rdx, qword ptr [rdi]
    mov     rcx, qword ptr [rdi]
    mov     r8,  qword ptr [rdi]
    mov     r9,  qword ptr [rdi]
    mov     r10, qword ptr [rdi]
    mov     r11, qword ptr [rdi]
    mov     rax, qword ptr [rdi]
    dec     rsi
    jnz     1b
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: perf/align.c
#include <stdlib.h>
#include "perfc.h"
void load8(const char *p, long n);
int main(void) {
    char *buf = aligned_alloc(4096, 8192);
    static const int offsets[] = { 0, 1, 56, 60, 4092 };
    static const char *what[] = { "aligned", "misaligned, same line", "aligned, same line",
                                  "crosses a cache line", "crosses a 4 KiB page" };
    perfc pc;
    pc_init(&pc);
    for (int i = 0; i < 5; i++) {
        long n = 5000000;
        load8(buf + offsets[i], 1000);
        pc_start(&pc);
        load8(buf + offsets[i], n);
        pc_stop(&pc);
        printf("offset %4d (%-22s): %5.2f cycles per load\n", offsets[i], what[i],
               (double)pc.v[PC_CYCLES] / n / 8);
    }
    free(buf);
    return 0;
}
```

```console
$ cd perf
$ gcc -O2 align.c align.S -o align && ./align
offset    0 (aligned               ): <any> cycles per load
offset    1 (misaligned, same line ): <any> cycles per load
offset   56 (aligned, same line    ): <any> cycles per load
offset   60 (crosses a cache line  ): <any> cycles per load
offset 4092 (crosses a 4 KiB page  ): <any> cycles per load
```

Measured: about 0.6 cycles per load for the first three (close to the limit of two loads per cycle), 1.1–1.2 for the cache-line split (each split load occupies the load port twice), and 3.8–3.9 for the page split. So: align data to its size (the compiler does it for you in C), align arrays you process with SIMD to 32 or 64 bytes, and remember that a *locked* split access is far worse (section 2.3). Code alignment matters too, less dramatically: compilers align loop heads to 16 or 32 bytes with the multi-byte NOPs from section 4.3, because the decoders and the uop cache work on aligned 16/32/64-byte windows.

### 8.8 Software prefetching

`prefetcht0 [addr]` (also `prefetcht1`, `prefetcht2`, `prefetchnta`, and `prefetchw` for a line you will write) asks the cache to start loading a line. It is only a hint: it never faults (even on an invalid address) and does not block. It helps when you know an address well in advance and the hardware prefetcher cannot guess it, for example random indexing driven by an index array:

```asm
// file: perf/gather.S
    .intel_syntax noprefix
    .text
    .global gather, gather_prefetch

# long gather(const long *a, const unsigned *idx, long n): sum of a[idx[i]], with some work per element
gather:
    xor     eax, eax
    xor     ecx, ecx
1:  mov     r8d, dword ptr [rsi + rcx*4]
    add     rax, qword ptr [rdi + r8*8]     # random access: almost always a cache miss
    .rept 10
    imul    r11, r11, 3                     # some work per element (a dependency chain)
    .endr
    inc     rcx
    cmp     rcx, rdx
    jne     1b
    ret

# the same, prefetching the element needed 16 iterations later
gather_prefetch:
    xor     eax, eax
    xor     ecx, ecx
    lea     r9, [rdx - 16]                  # stop prefetching near the end
1:  cmp     rcx, r9
    jae     2f
    mov     r10d, dword ptr [rsi + rcx*4 + 64]   # idx[i + 16]
    prefetcht0 [rdi + r10*8]                # a hint: never faults, never blocks
2:  mov     r8d, dword ptr [rsi + rcx*4]
    add     rax, qword ptr [rdi + r8*8]
    .rept 10
    imul    r11, r11, 3
    .endr
    inc     rcx
    cmp     rcx, rdx
    jne     1b
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: perf/prefetch.c
#include <stdlib.h>
#include "perfc.h"
long gather(const long *a, const unsigned *idx, long n);
long gather_prefetch(const long *a, const unsigned *idx, long n);
enum { ELEMS = 1 << 24, N = 1 << 22 };                /* a: 128 MiB, far bigger than the caches */

int main(void) {
    long *a = malloc(ELEMS * sizeof *a);
    unsigned *idx = malloc(N * sizeof *idx);
    for (long i = 0; i < ELEMS; i++) a[i] = i;
    srand(1);
    for (long i = 0; i < N; i++) idx[i] = ((unsigned)rand() << 8 ^ (unsigned)rand()) % ELEMS;
    perfc pc;
    pc_init(&pc);
    for (int k = 0; k < 2; k++) {
        long (*f)(const long *, const unsigned *, long) = k ? gather_prefetch : gather;
        pc_start(&pc);
        long s = f(a, idx, N);
        pc_stop(&pc);
        printf("%-14s sum=%ld  %5.1f cycles per element\n", k ? "with prefetch" : "plain", s,
               (double)pc.v[PC_CYCLES] / N);
    }
    return 0;
}
```

```console
$ cd perf
$ gcc -O2 prefetch.c gather.S -o prefetch && ./prefetch
plain          sum=35173446577636  <any> cycles per element
with prefetch  sum=35173446577636  <any> cycles per element
```

Measured: 43–45 cycles per element plain, 36–38 with the prefetch, close to the 30 cycles the `imul` chain needs anyway. An honest surprise from preparing this example: **without** the `imul` work, the prefetch did not help at all (both versions about 35 cycles per element). The loads of different iterations are independent, so the out-of-order core already keeps about ten cache misses in flight at once (*memory-level parallelism*). Software prefetching pays off only when something limits that overlap, such as work per element that fills the reorder buffer, or a dependency chain. Measure before and after: a prefetch that does not help still costs instructions and memory bandwidth.

### 8.9 Measuring with `rdtsc`

`rdtsc` reads the **time-stamp counter**, a 64-bit counter that on modern CPUs ticks at a constant rate (the nominal frequency, `constant_tsc` and `nonstop_tsc` in `/proc/cpuinfo`), whatever the current core clock, even in sleep states. So TSC ticks measure **wall time**, not core cycles: under turbo boost a core cycle is shorter than a TSC tick.

`rdtsc` is not ordered with the surrounding instructions: the CPU may execute it before earlier instructions finish, or let later ones start first. The usual measuring pattern:

```asm
// file: perf/tsc.S
    .intel_syntax noprefix
    .text
    .global tsc_begin, tsc_end
# uint64_t tsc_begin(void): wait for earlier instructions, then read the TSC
tsc_begin:
    lfence                      # earlier instructions complete first
    rdtsc                       # edx:eax = TSC
    lfence                      # later instructions start after the read
    shl     rdx, 32
    or      rax, rdx
    ret
# uint64_t tsc_end(void): rdtscp waits for earlier instructions itself
tsc_end:
    rdtscp                      # edx:eax = TSC, ecx = IA32_TSC_AUX (the CPU number on Linux)
    lfence                      # later instructions start after the read
    shl     rdx, 32
    or      rax, rdx
    ret
    .section .note.GNU-stack,"",@progbits
```

```c
// file: perf/tsc.c
#include <stdint.h>
#include "perfc.h"
uint64_t tsc_begin(void), tsc_end(void);
void lat_imul(long n);                          /* from kern.S: 4n dependent multiplies */

int main(void) {
    perfc pc;
    pc_init(&pc);
    uint64_t best = UINT64_MAX;
    for (int i = 0; i < 1000; i++) {            /* empty region: the measurement overhead */
        uint64_t t0 = tsc_begin(), t1 = tsc_end();
        if (t1 - t0 < best) best = t1 - t0;
    }
    printf("overhead of an empty measurement: %llu ticks (minimum of 1000)\n", (unsigned long long)best);

    long n = 10000000;
    pc_start(&pc);
    uint64_t t0 = tsc_begin();
    lat_imul(n);
    uint64_t t1 = tsc_end();
    pc_stop(&pc);
    printf("40M dependent imuls: %.2f TSC ticks and %.2f core cycles per imul\n",
           (double)(t1 - t0) / (4.0 * n), (double)pc.v[PC_CYCLES] / (4.0 * n));
    return 0;
}
```

```console
$ cd perf
$ gcc -O2 tsc.c tsc.S kern.S -o tsc && ./tsc
overhead of an empty measurement: <any> ticks (minimum of 1000)
40M dependent imuls: <any> TSC ticks and <any> core cycles per imul
$ grep -o -w -E 'constant_tsc|nonstop_tsc' /proc/cpuinfo | sort -u
constant_tsc
nonstop_tsc
```

On the test machine (TSC at the nominal 2.6 GHz, turbo up to 4.5 GHz) three runs printed 44 ticks of overhead and **3.07–3.14 TSC ticks for 3.01 core cycles per `imul`**: the fully loaded machine was running close to its nominal clock, slightly below it. On an idle machine in turbo the two numbers separate: at 4.3 GHz the same 3 core cycles would take only 3 × 2.6 / 4.3 ≈ 1.8 TSC ticks. So when you compare with latency tables, use core cycles (`perf`, or the counters as in section 8.2), not TSC ticks; use the TSC for wall-clock time. Other rules for micro-benchmarks:

- repeat and take the **minimum** (or the median), never one run;
- warm up caches, predictors and the CPU frequency first;
- keep results "used" (store or print them) so the compiler does not delete the work;
- pin the thread to a core (`taskset -c 2 ./prog`) and, for serious work, disable turbo and SMT, and use an idle machine (the opposite of the test machine here).

### 8.10 A checklist for fast x86 code

1. **Measure first** (`perf stat`, `perf record`), then look at the hot loop's assembly (`perf annotate`).
2. **Dependency chains** set a floor: count the latency along the loop-carried chain. Break chains with multiple accumulators (as Clang did in section 4.9).
3. **Port pressure** sets another floor: count uops per port (llvm-mca, uops.info). A loop cannot run faster than its busiest port.
4. **Front end**: about 4 uops per cycle (5–6 on newer cores); macro-fusion and micro-fusion help; huge unrolled loops can fall out of the uop cache.
5. **Branches**: unpredictable data-dependent branches cost ~15–20 cycles each; use `cmov`, `setcc`, masks or SIMD.
6. **Memory**: L1 hit 4–5 cycles, DRAM 200+; avoid cache-line splits; keep data contiguous; mind the TLB; beware **false sharing** (two threads writing different variables in the same 64-byte line: align per-thread data to 64 bytes, as section 2.2 did).
7. **Avoid** `div` by variables in hot loops, partial-register writes, `lock`ed instructions when no other thread is involved, and AVX-SSE transitions (`vzeroupper`, [guide 04](04-floating-point-and-simd.md)).

### 8.11 Where the numbers come from

- **[uops.info](https://uops.info)**: measured latency, throughput and port usage of every instruction form on most Intel and AMD microarchitectures, generated automatically. The first place to look.
- **[Agner Fog's optimization manuals](https://www.agner.org/optimize/)**: *Instruction tables* (latencies and throughputs), *The microarchitecture of Intel, AMD and VIA CPUs* (how the pipelines work), *Optimizing subroutines in assembly language*. Classic and very readable.
- **Intel 64 and IA-32 Architectures Optimization Reference Manual** and **AMD Software Optimization Guide** for each Zen generation: the vendors' own advice.
- **[uiCA](https://uica.uops.info)** and **llvm-mca**: throughput predictors for basic blocks.
- The **Intel SDM** volume 3B chapters on performance monitoring, and `perf list`, for the counter events.

## 9. Platform differences: macOS and Windows

The instruction set is the same everywhere; what changes is the **object file format**, the **calling convention**, the **system call interface** and the **assembler dialect** people use. The Windows x64 calling convention itself is covered in [guide 03](03-functions-abi-and-os.md). This section was prepared on Linux: objects for macOS and Windows were **assembled and inspected** with NASM, Clang, GNU `ld` and `objdump`, but **not run** (there is no macOS or Windows machine and no Wine here).

| | Linux | macOS (Intel) | Windows x64 |
|---|---|---|---|
| object / executable format | ELF | Mach-O | PE/COFF (`.obj`, `.exe`, `.dll`) |
| C symbol names | `main` | `_main` (leading underscore) | `main` (x64 has no underscore; 32-bit x86 had `_main`) |
| calling convention | System V AMD64 | System V AMD64 | Microsoft x64 (`rcx`, `rdx`, `r8`, `r9`, 32 bytes shadow space) |
| `long` | 64 bits | 64 bits | **32 bits** (LLP64) |
| system calls | `syscall`, documented numbers (`write` = 1) | `syscall` with class bits (`write` = `0x2000004`), **not a stable API** | never directly: call `kernel32.dll`/`ntdll.dll` |
| executables | PIE optional (default on most distributions) | **PIE mandatory**, no absolute addresses | relocatable images, ASLR with `/DYNAMICBASE` |
| thread pointer | `fs` | `gs` | `gs` (the TEB) |
| red zone | 128 bytes | 128 bytes | **none** |
| main assemblers | GAS, NASM | Clang's integrated assembler (GAS syntax), NASM | MASM (`ml64`), NASM, Clang |
| NASM output format | `-f elf64` | `-f macho64` | `-f win64` |

### 9.1 macOS: Mach-O

The same C function compiled for the three targets with Clang shows most differences at once:

```c
// file: plat/bump.c
long counter;
long bump(long x) { counter += x; return counter; }
```

```console
$ cd plat
$ clang -target x86_64-apple-macos13 -O2 -S -masm=intel bump.c -o - | grep -v -E '^\s*\.|^\s*##|^\s*$'
_bump:                                  ## @bump
	push	rbp
	mov	rbp, rsp
	mov	rax, rdi
	add	rax, qword ptr [rip + _counter]
	mov	qword ptr [rip + _counter], rax
	pop	rbp
	ret
$ clang -target x86_64-pc-windows-msvc -O2 -S -masm=intel bump.c -o - | grep -v -E '^\s*\.|^\s*#|^\s*$|@feat'
bump:                                   # @bump
	mov	eax, ecx
	add	eax, dword ptr [rip + counter]
	mov	dword ptr [rip + counter], eax
	ret
counter:
$ clang -target x86_64-apple-macos13 -O2 -c bump.c -o bump_mac.o && clang -target x86_64-pc-windows-msvc -O2 -c bump.c -o bump_win.obj
$ file bump_mac.o bump_win.obj | cut -c1-60
bump_mac.o:   Mach-O 64-bit x86_64 object, flags:<|SUBSECTIO
bump_win.obj: x86-64 COFF object file, not stripped, 5 secti
```

- **macOS:** the symbols are `_bump` and `_counter`. Clang keeps the frame pointer (`push rbp; mov rbp, rsp`) by default on Apple targets, because Apple's tools rely on frame-pointer unwinding. Global data is always addressed RIP-relative.
- **Windows:** the argument arrives in **`rcx`**, and `long` is 32 bits, so the code uses `ecx`, `eax` and `dword ptr`. A program ported from Linux that stores pointers in `long` breaks here; use `intptr_t`/`int64_t`.

Rules for hand-written macOS assembly:

1. **Underscores.** C's `main` is `_main` and `printf` is `_printf`. In GAS syntax for Clang, write `.globl _main`; in NASM, `global _main`.
2. **Everything is position-independent.** The macOS linker rejects absolute 32-bit addresses in 64-bit code (`mov eax, OFFSET msg`, `[msg + rbx*8]` with no base). Use `lea rsi, [rip + msg]` (in NASM: `default rel`), then index from the register.
3. **Stack alignment is checked for real.** The ABI rule is the same as on Linux (16-byte aligned at every `call`), but macOS's `dyld` and libraries use aligned SSE stores on the stack, so a misaligned call to `printf` crashes immediately with `EXC_BAD_ACCESS` / "misaligned stack". On Linux the same bug often goes unnoticed.
4. **System calls are not an API.** The numbers are the BSD numbers plus a *class* in bits 24–31 (`0x2000000` = Unix class): `write` = `0x2000004`, `exit` = `0x2000001`. Apple does not promise to keep them and can change them between releases; real programs call `libSystem` (`_write`, `_exit`). Errors are reported with the **carry flag** set and a positive errno in `rax`, not a negative value.
5. **Sections** have segment and section names: `__TEXT,__text`, `__DATA,__data`, `__TEXT,__cstring`. Directives differ from ELF: `.section __TEXT,__text`, `.p2align`, no `.type`/`.size`.
6. **Apple Silicon.** New Macs are ARM64; x86-64 binaries run under **Rosetta 2** translation. Rosetta supports SSE through SSE4.2 and, since macOS 15, AVX and AVX2, but not AVX-512. Build universal binaries with `clang -arch x86_64 -arch arm64`.

A complete NASM program for Intel macOS, assembled here into a Mach-O object (linking needs Apple's `ld` and the macOS SDK: `ld hello_mac.o -o hello -lSystem -syslibroot $(xcrun --show-sdk-path) -e _main`):

```nasm
; file: plat/hello_mac.asm
; Intel macOS, NASM: nasm -f macho64 hello_mac.asm
        bits 64
        default rel                     ; RIP-relative addressing by default (required on macOS)
        global _main
        section .text
_main:
        mov     eax, 0x2000004          ; write = Unix class (2 << 24) | 4
        mov     edi, 1
        lea     rsi, [msg]
        mov     edx, msg.len
        syscall
        mov     eax, 0x2000001          ; exit
        xor     edi, edi
        syscall
        section .data
msg:    db      "hello, macOS", 10
.len    equ     $ - msg
```

```console
$ cd plat
$ nasm -f macho64 hello_mac.asm -o hello_mac.o && file hello_mac.o
hello_mac.o: Mach-O 64-bit x86_64 object
$ objdump -d -M intel hello_mac.o | tail -n +7
0000000000000000 <_main>:
   0:	b8 04 00 00 02       	mov    eax,0x2000004
   5:	bf 01 00 00 00       	mov    edi,0x1
   a:	48 8d 35 00 00 00 00 	lea    rsi,[rip+0x0]        # 11 <_main+0x11>
  11:	ba 0d 00 00 00       	mov    edx,0xd
  16:	0f 05                	syscall
  18:	b8 01 00 00 02       	mov    eax,0x2000001
  1d:	31 ff                	xor    edi,edi
  1f:	0f 05                	syscall
```

### 9.2 Windows: PE/COFF

On Windows, object files are **COFF** (`.obj`) and executables and DLLs are **PE32+** (*Portable Executable*). Important differences from ELF for an assembly programmer:

- **No system calls.** The `syscall` numbers of `ntdll.dll` change between Windows builds. Programs call the Win32 API (`GetStdHandle`, `WriteFile`, `ExitProcess` in `kernel32.dll`) through **import tables**: the loader fills an *Import Address Table*, and a call looks like `call qword ptr [__imp_WriteFile]`.
- **The calling convention** ([guide 03](03-functions-abi-and-os.md)): arguments in `rcx`, `rdx`, `r8`, `r9`; the caller reserves 32 bytes of **shadow space** above the return address; `rsi` and `rdi` are callee-saved; `xmm6`–`xmm15` are callee-saved; no red zone.
- **Unwind information is mandatory** for any function that changes the stack or saves registers (so that exceptions and stack walking work): `.pdata` (function table) and `.xdata` (unwind codes). MASM writes it with `PROC FRAME`, `.PUSHREG`, `.ALLOCSTACK`, `.ENDPROLOG`; Clang/GAS for Windows with `.seh_proc`, `.seh_pushreg`, `.seh_stackalloc`, `.seh_endprologue`, `.seh_endproc`. Leaf functions that touch neither `rsp` nor callee-saved registers need none.
- **Stack probing.** The stack grows one guard page at a time, so a function that allocates more than 4 KiB of stack must touch each page in order: compilers call `__chkstk`.
- **`gs:[0x30]`** is the TEB (thread environment block), `gs:[0x60]` the PEB.
- **The entry point** is called like a normal function; returning from it ends the process with the returned value as exit code (when no C runtime is involved).

GNU `ld` can link PE32+ executables (emulation `i386pep`), so a minimal Windows program can be built on Linux. NASM writes COFF with `-f win64`:

```nasm
; file: plat/start.asm
; Windows x64, NASM: the smallest program, no imports at all
        bits 64
        default rel
        section .text
        global start
start:                          ; called by the loader like a function
        mov     eax, 42         ; returning ends the process; 42 is the exit code
        ret
```

```console
$ cd plat
$ nasm -f win64 start.asm -o start.obj
$ ld -m i386pep --subsystem console --dynamicbase --nxcompat --high-entropy-va -e start start.obj -o start.exe
$ file start.exe
start.exe: PE32+ executable for MS Windows 5.02 (console), x86-64 (stripped to external PDB), 3 sections
$ objdump -p start.exe | grep -E 'Magic|^ImageBase|AddressOfEntryPoint|^Subsystem'
Magic			020b	(PE32+)
AddressOfEntryPoint	0000000000001000
ImageBase		0000000140000000
Subsystem		00000003	(Windows CUI)
$ objdump -p start.exe | grep -A3 DllCharacteristics
DllCharacteristics	00000160
					HIGH_ENTROPY_VA
					DYNAMIC_BASE
					NX_COMPAT
$ objdump -d -M intel start.exe | tail -3
   140001000:	b8 2a 00 00 00       	mov    eax,0x2a
   140001005:	c3                   	ret
   140001006:	66 90                	xchg   ax,ax
```

The PE header shows the Windows equivalents of section 6: `DYNAMIC_BASE` is ASLR (the image may be relocated away from its preferred `ImageBase` of `0x140000000`), `HIGH_ENTROPY_VA` allows 64-bit ASLR, and `NX_COMPAT` opts into DEP (no-execute). Without those linker flags, GNU `ld` leaves `DllCharacteristics` at 0; Microsoft's `link.exe` sets them by default. `start.exe` was **not run** (no Windows or Wine here); on Windows, `start.exe & echo %ERRORLEVEL%` would print 42.

### 9.3 MASM syntax

Microsoft's **MASM** (`ml64.exe`, part of Visual Studio) uses Intel operand order like GAS's Intel mode and NASM, but has its own directives and a typed view of memory. These snippets are **not run** (MASM is Windows-only); compare them with the GAS and NASM versions of the same things.

A function in its own `.asm` file, the usual way to get assembly into a 64-bit MSVC program (which has no inline asm, section 3.8):

```
; sum.asm -- ml64 /c sum.asm      (MASM x64, not run)
; extern "C" long long sum_array(const long long *a, long long n);
.code
sum_array PROC
        xor     eax, eax                ; rcx = a, rdx = n (Microsoft x64 ABI)
        test    rdx, rdx
        jle     done
next:   add     rax, QWORD PTR [rcx]
        add     rcx, 8
        dec     rdx
        jnz     next
done:   ret
sum_array ENDP
END
```

Printing with the Win32 API, with a frame and unwind information:

```
; hello.asm -- ml64 hello.asm /link /subsystem:console /entry:main kernel32.lib   (not run)
EXTERN GetStdHandle:PROC, WriteFile:PROC, ExitProcess:PROC

.data
msg     BYTE    "hello, Windows", 13, 10
msglen  EQU     $ - msg
written DWORD   ?

.code
main PROC FRAME
        sub     rsp, 56                 ; 32 shadow space + 8 (5th argument) + 16 alignment
        .ALLOCSTACK 56
        .ENDPROLOG
        mov     ecx, -11                ; STD_OUTPUT_HANDLE
        call    GetStdHandle
        mov     rcx, rax                ; hFile
        lea     rdx, msg                ; lpBuffer (RIP-relative automatically)
        mov     r8d, msglen             ; nNumberOfBytesToWrite
        lea     r9, written             ; lpNumberOfBytesWritten
        mov     QWORD PTR [rsp + 32], 0 ; 5th argument (lpOverlapped) on the stack, above the shadow space
        call    WriteFile
        xor     ecx, ecx
        call    ExitProcess
main ENDP
END
```

MASM features that surprise GAS and NASM users:

| MASM | Meaning | GAS (Intel) / NASM |
|---|---|---|
| `msg BYTE "hi", 0`, `x DWORD 5`, `q QWORD ?` | typed data; `?` = uninitialized | `.byte`/`.long`/`.quad`; `db`/`dd`/`dq`, `resq` |
| `mov eax, x` | **loads the variable** `x` (MASM remembers it is a `DWORD`) | `mov eax, dword ptr [rip + x]`; `mov eax, [x]` |
| `mov rax, OFFSET x` / `lea rax, x` | the address of `x` | `lea rax, [rip + x]` |
| `PROC` / `ENDP`, `PROC FRAME` | function boundaries, unwind info | `.global` + label; `.seh_proc` |
| `.code`, `.data`, `.const` | sections | `.text`, `.data`, `.section .rodata` |
| `EXTERN f:PROC`, `PUBLIC f` | imports and exports | `.extern`, `.global`; `extern`, `global` |
| `INCLUDELIB kernel32.lib` | tells the linker which library | command-line option |
| `END` | end of the source file (required) | nothing |
| `;` comments, `EQU`, `MACRO`/`ENDM` | | `#`, `.equ`, `.macro`/`.endm` |

`ml64` (64-bit) also dropped many features of the 32-bit `ml`: no `INVOKE`, no `.MODEL`, no `USES`, no inline argument lists. **JWasm/UASM** are open-source MASM-compatible assemblers that run on Linux, and Clang accepts MASM-like syntax with `clang-cl` for some cases, but for portable code NASM or GAS is the usual choice.

## 10. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Assuming x86 never reorders memory | Dekker/Peterson-style code or a "flag then read" handshake fails rarely (section 2.2: up to 40 % of runs) | store→load needs `mfence` or a locked instruction; better, use C11 `seq_cst` atomics |
| Relying on TSO in C code | works on x86, breaks on ARM64 or after the compiler reorders | use `_Atomic`/`std::atomic` with the right memory order; x86 makes acquire/release free anyway |
| `lock` on a register operand | GAS: "expecting lockable instruction"; NASM assembles it and the CPU raises `SIGILL` | `lock` only with a memory destination and a lockable instruction |
| Atomic variable crossing a cache line | very slow (bus lock), other cores slow down; `SIGBUS` with split-lock detection | align atomics to their size; `cmpxchg16b` needs 16-byte alignment (else `SIGSEGV`) |
| Spinning with `xchg` in the loop | lock contention gets much worse with more threads | test-and-test-and-set: spin on a plain load with `pause`, retry `xchg` only when free |
| Using `xchg [mem], reg` as a cheap swap | ~20 cycles: it is always locked | swap through a register, or `xchg reg, reg` |
| Forgetting that `syscall` destroys `rcx` and `r11` | random corruption after a system call in inline asm or hand-written code | clobber `"rcx", "r11"`; keep values elsewhere |
| Missing `"memory"` clobber or memory operand | works at `-O0`, wrong at `-O2` (section 3.4) | describe memory with `"m"`/`"+m"` operands or add `"memory"` |
| Output written before inputs are read, without `&` | wrong results only with some register allocations (section 3.5) | mark the output `"=&r"` |
| Non-volatile asm with side effects | the compiler merges or deletes it (section 3.6) | `asm volatile` |
| `push`/`call` inside inline asm | corrupts the 128-byte red zone below `rsp` | `sub rsp, 128` first, or `-mno-red-zone`, or don't |
| Named labels in inline asm | "symbol already defined" when the function is inlined twice | numeric local labels `1:`/`1b`/`1f`, or `%=` |
| `int` operand in a 64-bit instruction template | assembler error, or wrong width with `%k`/`%q` | match C types to operand sizes; use `long`/`uint64_t` |
| Intel-syntax template, `mov %0, 42` with an `m` operand | Clang: "ambiguous operand size" | write the size: `mov dword ptr %0, 42` |
| Reading `-O0` output to judge performance | everything looks slow and full of stack traffic | read `-O2` output; use `-fno-asynchronous-unwind-tables -fcf-protection=none` to cut noise |
| Hand-written assembly without CFI | gdb, perf and C++ exceptions cannot unwind (`?? ()` in backtraces) | `.cfi_startproc`, `.cfi_adjust_cfa_offset`, `.cfi_endproc` (section 5.2) |
| `ltrace` showing odd arguments | `puts('b')` instead of `puts("big")` | ltrace 0.8.1 prefers the program's DWARF; trace a build without `-g` |
| Valgrind reporting an error "in the wrong place" | uninitialized data reported in the caller, not where it was read | memcheck reports at the first *use* (branch, address, syscall); use `--track-origins=yes` |
| Trusting one `perf annotate` line | the hot instruction looks like the cheap one after the slow one | skid: look at the neighbourhood; use `:pp` events on Intel |
| `perf_event_open` failing in a container | "Permission denied", "No supported events" | run perf on the host, or allow it (`--privileged` or a seccomp/SELinux exception) |
| A `.S` file without `.note.GNU-stack` | executable stack for the whole program; linker warning "missing .note.GNU-stack section implies executable stack" | `.section .note.GNU-stack,"",@progbits` in every assembly file |
| One unmarked object in a CET build | `readelf -n` shows no `IBT, SHSTK`; CET silently off | `#include <cet.h>` and `_CET_ENDBR`; link with `-z cet-report=error` |
| Absolute addressing in a PIE | link error "relocation R_X86_64_32 against symbol ... can not be used when making a PIE object; recompile with -fPIE" | `lea reg, [rip + sym]`; call external functions via `@PLT` |
| Assuming toolchain defaults | canary, PIE, CET present on Ubuntu, absent on another distribution | pass `-fstack-protector-strong -fPIE -pie -fcf-protection -D_FORTIFY_SOURCE=3 -Wl,-z,relro,-z,now` explicitly |
| `rdtsc` as a cycle counter | numbers disagree with latency tables | the TSC ticks at a constant rate; count core cycles with perf counters |
| Micro-benchmark without warm-up or repetition | results vary wildly, first run slowest | warm up, repeat, take the minimum or median, keep results alive |
| `popcnt`/`lzcnt`/`tzcnt` false dependency on older Intel | loop runs at 3 cycles/op instead of 1 (section 8.3) | `xor dst, dst` before, or use the same register as source and destination |
| Writing `al`/`ax` then reading `rax` | extra dependency or merge uop | write 32-bit registers: `movzx eax, byte ptr [...]` |
| Data-dependent unpredictable branches | 15–20 cycles per miss, 50 % miss rate on random data (section 8.5) | `cmov`, `setcc`, masks, or sort/partition the data |
| 64-bit `div` in a hot loop | tens of cycles per iteration | multiply by a reciprocal; the compiler does it for constants |
| `long` in code shared with Windows | truncated pointers and values | `long` is 32 bits on Windows: use `int64_t`/`intptr_t` |
| macOS: calling C with a misaligned stack | immediate crash in `dyld` or libc | keep `rsp` 16-byte aligned at every `call` |

## 11. Cheat sheet

**Memory ordering (normal memory)**

```
allowed reordering : store -> later load (different address)   (the store buffer)
plain mov load     = acquire           plain mov store   = release
seq_cst store      = xchg [m], r       seq_cst fence     = mfence  or  lock or qword ptr [rsp], 0
RMW atomics        = lock add/sub/and/or/xor/inc/dec/neg/not/bts/btr/btc/xadd/cmpxchg, xchg
sfence             : after movnt* / WC stores        lfence : speculation barrier, rdtsc ordering
```

**cmpxchg**

```
lock cmpxchg [m], r      : if rax == [m] { [m] = r; ZF=1 } else { rax = [m]; ZF=0 }
lock cmpxchg16b [m]      : if rdx:rax == [m] { [m] = rcx:rbx; ZF=1 } else { rdx:rax = [m]; ZF=0 }   (m 16-aligned)
futex(addr, FUTEX_WAIT_PRIVATE=128, val, NULL) / futex(addr, FUTEX_WAKE_PRIVATE=129, n): syscall 202
```

**Extended asm**

```c
asm volatile("template" : "=r"(out), "+m"(mem) : "r"(in), "i"(42) : "cc", "memory", "rcx");
asm goto("... jo %l[lbl]" : "+r"(x) : : "cc" : lbl);
register long r10 asm("r10") = v;            /* for registers without a letter */
```

| Constraint | | Modifier | |
|---|---|---|---|
| `r` `q` | any GPR | `%b0 %h0 %w0 %k0 %q0` | 8l/8h/16/32/64-bit register name |
| `a b c d S D` | rax rbx rcx rdx rsi rdi | `%c0` `%n0` | constant without `$`, negated |
| `m` `o` | memory, offsettable memory | `%a0` | as an address |
| `i` `n` `e` `Z` | immediate, numeric, signed 32, unsigned 32 | `%x0 %t0 %g0` | xmm/ymm/zmm name |
| `x` `v` `Yz` `k` | xmm0–15, any vector, xmm0, mask | `%z0` | AT&T size suffix |
| `0`… | same as operand N | `%l0` / `%l[name]` | goto label |
| `=@cc`*cond* | flag output | `%=` | unique number |
| `=` `+` `&` | write-only, read-write, early clobber | `{att|intel}` | dialect alternatives |

**Compiler output flags**

```sh
gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables -fcf-protection=none f.c -o -
objdump -d -M intel --no-show-raw-insn -r f.o          objdump -d -S f.o (with -g)
gcc -O3 -fopt-info-vec ...     clang -O2 -Rpass=loop-vectorize ...
```

**gdb**

```
layout asm | layout regs | tui disable        si / ni / finish / until / advance *ADDR
break *ADDR | break f if $rdi == 2 | tbreak   watch / rwatch / awatch EXPR   catch syscall NAME
info registers [rax ...] | p/x $rax | p $eflags | p $xmm0     x/8xb x/4dw x/2gx x/s x/10i ADDR
display/i $pc      set disassembly-flavor intel      gdb prog core      starti
```

**Security checks**

```sh
readelf -h prog | grep Type                 # DYN = PIE, EXEC = fixed address
readelf -lW prog | grep -E 'GNU_STACK|GNU_RELRO'    # RW = NX stack; RWE = executable stack
readelf -d prog | grep -E 'BIND_NOW|FLAGS'  # full RELRO
readelf -n prog | grep feature              # x86 feature: IBT, SHSTK
nm -D prog | grep -E '__stack_chk_fail|_chk@'   # canary, FORTIFY
```

**Encoding**

```
[prefixes][REX 0100WRXB | VEX C5/C4 | EVEX 62 | REX2 D5][opcode][ModR/M][SIB][disp][imm]   <= 15 bytes
ModR/M = mod:2 reg:3 rm:3     SIB = scale:2 index:3 base:3
rm=100 -> SIB   mod=00,rm=101 -> [rip+disp32]   index=100 -> none   [rsp]/[r12] need SIB, [rbp]/[r13] need disp8
regs: rax 0, rcx 1, rdx 2, rbx 3, rsp 4, rbp 5, rsi 6, rdi 7, r8-r15 = 8-15 (REX.R/X/B)
objdump -D -b binary -m i386:x86-64 -M intel code.bin      # disassemble raw bytes
```

**Performance numbers (Skylake family)**

| | Latency | Throughput (per cycle) |
|---|---|---|
| `add`, `lea` (simple), `xor` | 1 | 4 |
| `imul r64` | 3 | 1 |
| `popcnt`, `lzcnt`, `tzcnt` | 3 | 1 |
| `div r64` | 35–88 | — |
| L1 / L2 / L3 / DRAM load | 4–5 / ~12 / ~40 / 200+ | 2 loads, 1 store |
| branch misprediction | 15–20 | — |

**Platforms**

```
Linux  : ELF,   main,  syscall write=1,           System V ABI, red zone, fs = TLS
macOS  : Mach-O, _main, syscall write=0x2000004 (not stable), PIE only, System V ABI
Windows: PE/COFF, main, no syscalls (kernel32), rcx rdx r8 r9 + 32 B shadow space, long = 32 bit, gs = TEB
nasm -f elf64 | -f macho64 | -f win64          ld -m i386pep (GNU ld writes PE32+)
```

## 12. Official references

- **Intel 64 and IA-32 Architectures Software Developer's Manuals** (SDM): Vol. 2 (instruction set and encoding: chapter 2 "Instruction Format", Appendix A opcode maps), Vol. 3A ("Memory Ordering", "Control-flow Enforcement Technology"), Vol. 3B (performance monitoring). <https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html>
- **Intel 64 and IA-32 Architectures Optimization Reference Manual**. <https://www.intel.com/content/www/us/en/content-details/671488/intel-64-and-ia-32-architectures-optimization-reference-manual-volume-1.html>
- **Intel APX and AVX10 architecture specifications**. <https://www.intel.com/content/www/us/en/developer/articles/technical/advanced-performance-extensions-apx.html>
- **AMD64 Architecture Programmer's Manual** (Vol. 1–5) and the **Software Optimization Guides** for each Zen generation. <https://www.amd.com/en/search/documentation/hub.html>
- **System V AMD64 ABI** (x86-64 psABI). <https://gitlab.com/x86-psABIs/x86-64-ABI>
- **x86-TSO**: Sewell, Sarkar, Owens, Zappa Nardelli, Myreen, "x86-TSO: A Rigorous and Usable Programmer's Model for x86 Multiprocessors", CACM 2010. <https://www.cl.cam.ac.uk/~pes20/weakmemory/cacm.pdf>
- **Ulrich Drepper, "Futexes Are Tricky"**. <https://www.akkadia.org/drepper/futex.pdf>
- **futex(2)**, **perf_event_open(2)** man pages. <https://man7.org/linux/man-pages/man2/futex.2.html>, <https://man7.org/linux/man-pages/man2/perf_event_open.2.html>
- **GCC manual: Extended Asm, constraints and x86 operand modifiers**. <https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html>, <https://gcc.gnu.org/onlinedocs/gcc/Machine-Constraints.html>
- **GCC instrumentation and hardening options** (`-fstack-protector`, `-fcf-protection`, `-mindirect-branch`). <https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html>, <https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html>
- **GNU assembler, x86-dependent features** (pseudo-prefixes, Intel syntax). <https://sourceware.org/binutils/docs/as/i386_002dDependent.html>
- **GDB manual**. <https://sourceware.org/gdb/current/onlinedocs/gdb/>
- **Linux kernel: CET shadow stack**. <https://docs.kernel.org/arch/x86/shstk.html>; **Spectre mitigations**: <https://docs.kernel.org/admin-guide/hw-vuln/spectre.html>
- **perf wiki** and **Valgrind manual**. <https://perfwiki.github.io/main/>, <https://valgrind.org/docs/manual/manual.html>
- **llvm-mca**. <https://llvm.org/docs/CommandGuide/llvm-mca.html>
- **uops.info** (instruction latency, throughput and ports). <https://uops.info>
- **Agner Fog's optimization resources**. <https://www.agner.org/optimize/>
- **Apple: Writing x86-64 assembly for macOS / Mach-O** (in the *OS X ABI Mach-O File Format Reference* and Xcode docs); **Microsoft: x64 software conventions, MASM reference, PE format**. <https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions>, <https://learn.microsoft.com/en-us/cpp/assembler/masm/microsoft-macro-assembler-reference>, <https://learn.microsoft.com/en-us/windows/win32/debug/pe-format>
- **Compiler Explorer**. <https://godbolt.org>
