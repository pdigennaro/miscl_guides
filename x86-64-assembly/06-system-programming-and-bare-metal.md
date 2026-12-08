# System Programming and Bare Metal

This guide is about the parts of x86-64 that an operating system sees and an application never does: privilege rings, the CPU's operating modes, how a PC boots (BIOS and UEFI), the GDT, the IDT, interrupts and exceptions, paging, control registers and MSRs, port I/O, interrupt controllers and timers, and the `syscall`/`sysret` path between user programs and the kernel. It also covers virtualization (VMX, SVM, KVM), System Management Mode, microcode, and how Linux boots.

Everything is built and **really booted** in QEMU. You will write:

- a 512-byte BIOS boot sector that prints on the serial port;
- a two-stage BIOS bootloader that reads the disk, asks the BIOS for the memory map, and walks from 16-bit real mode through 32-bit protected mode into 64-bit long mode;
- a Multiboot kernel that QEMU loads directly, and a variant that turns on **5-level paging**;
- a small **higher-half 64-bit kernel** in assembly and C, with a GDT, a TSS, an IDT, handlers for divide errors, breakpoints, page faults, general protection faults and double faults, a timer interrupt from the PIT and from the local APIC, PCI enumeration, and a ring-3 user program that makes system calls;
- a **UEFI application** (PE/COFF, Microsoft ABI) in C and in assembly, booted with the OVMF firmware;
- a tiny **hypervisor** on the Linux KVM API.

User-space topics that this guide only touches are elsewhere in the series: the System V ABI, Linux system calls from user space and signals are in [guide 03](03-functions-abi-and-os.md); inline assembly, instruction encoding, debugging with GDB in general, and security features (NX, SMEP-like protections from the application's side, CET) are in [guide 05](05-advanced-topics.md). The ARM64 counterpart of this guide is section 29, *System Programming and Exception Levels*, of the [ARM64 guide](../arm64-assembly-guide.md); comparisons appear where they help.

> **Every example was run.** Each file starts with a `// file:`, `; file:` or `# file:` comment. The `console` blocks show the real commands and their real output, produced on an Intel Core i7-9750H (Coffee Lake) running Linux 7.3, with GCC 16.2, Clang 23.1, GNU binutils 2.47, NASM 3.02 and QEMU 11.1.3 (SeaBIOS and the OVMF build shipped with openSUSE Tumbleweed). Bare-metal programs run in `qemu-system-x86_64` with the TCG emulator (no KVM) so that the results do not depend on the host CPU; they print to an emulated serial port and end by writing to QEMU's `isa-debug-exit` device, so every run has a deterministic end and exit status. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (addresses chosen by ASLR, timestamps). The KVM example needs `/dev/kvm`.

Versions and documents (December 2026): Intel® 64 and IA-32 Architectures Software Developer's Manual (SDM), AMD64 Architecture Programmer's Manual (APM), UEFI Specification 2.11, Multiboot Specification 0.6.96, Linux x86 boot protocol 2.15.

## Table of Contents

1. [Bare metal in one page](#1-bare-metal-in-one-page)
2. [Privilege rings and CPU modes](#2-privilege-rings-and-cpu-modes)
3. [Running bare-metal code in QEMU](#3-running-bare-metal-code-in-qemu)
4. [Real mode and the BIOS boot sector](#4-real-mode-and-the-bios-boot-sector)
5. [Segmentation and the GDT](#5-segmentation-and-the-gdt)
6. [From real mode to long mode: a two-stage bootloader](#6-from-real-mode-to-long-mode-a-two-stage-bootloader)
7. [Paging](#7-paging)
8. [Control registers and MSRs](#8-control-registers-and-msrs)
9. [Multiboot: letting a loader do the 16-bit part](#9-multiboot-letting-a-loader-do-the-16-bit-part)
10. [A tiny 64-bit higher-half kernel](#10-a-tiny-64-bit-higher-half-kernel)
11. [Interrupts and exceptions: the IDT](#11-interrupts-and-exceptions-the-idt)
12. [Port I/O and devices](#12-port-io-and-devices)
13. [Interrupt controllers and timers](#13-interrupt-controllers-and-timers)
14. [User mode, syscall and sysret](#14-user-mode-syscall-and-sysret)
15. [UEFI](#15-uefi)
16. [How Linux boots](#16-how-linux-boots)
17. [Virtualization: VMX, SVM and KVM](#17-virtualization-vmx-svm-and-kvm)
18. [SMM, microcode and other hidden layers](#18-smm-microcode-and-other-hidden-layers)
19. [Debugging bare-metal code](#19-debugging-bare-metal-code)
20. [Common pitfalls](#20-common-pitfalls)
21. [Cheat sheet](#21-cheat-sheet)
22. [Official references](#22-official-references)

---
## 1. Bare metal in one page

"Bare metal" means code that runs with no operating system under it. Nobody has set up memory protection, nobody handles interrupts, there is no `printf` and no `exit`. Your code talks to the CPU through special registers and instructions, and to devices through I/O ports and memory-mapped registers.

### 1.1 What happens at power-on

1. **Reset.** Every core starts in **real mode** (16-bit) with a fixed state. The bootstrap processor (BSP) fetches its first instruction at physical address **`0xFFFFFFF0`**, 16 bytes below 4 GiB. This works in 16-bit mode because after reset the hidden base of `CS` is `0xFFFF0000` while the visible selector is `0xF000`, and `IP` is `0xFFF0`. The chipset maps the firmware flash chip there. The other cores (application processors, APs) wait for an *INIT-SIPI-SIPI* message from the BSP.
2. **Firmware.** The firmware (legacy **BIOS**, or **UEFI**, today almost always UEFI with an optional *Compatibility Support Module* for BIOS boot) runs from flash. It initializes the memory controller (before that, it runs with the cache used as RAM), finds PCI devices, sets up interrupt controllers and ACPI tables, and builds a memory map.
3. **Boot loader.** A BIOS loads the first 512-byte sector of the boot disk to `0x7C00` and jumps to it in real mode. UEFI instead reads a FAT file system, loads a PE/COFF executable (`\EFI\BOOT\BOOTX64.EFI` by default) and calls it in **64-bit long mode** with paging already on.
4. **Kernel.** The boot loader (GRUB, systemd-boot, the Linux EFI stub, Windows Boot Manager) loads the kernel, collects information (memory map, command line, framebuffer, ACPI pointer) and jumps to the kernel's entry point.
5. **The kernel** builds its own GDT, IDT, page tables, enables interrupts, starts the other cores, and finally starts the first user process.

### 1.2 The building blocks

| Thing | What it is | Section |
|---|---|---|
| **CPL / rings** | current privilege level, 0 (kernel) to 3 (user), in the low bits of `CS` | [2](#2-privilege-rings-and-cpu-modes) |
| **Modes** | real (16-bit), protected (32-bit), long (64-bit + compatibility), plus SMM and VMX | [2](#2-privilege-rings-and-cpu-modes) |
| **GDT** | Global Descriptor Table: segment descriptors, the TSS descriptor | [5](#5-segmentation-and-the-gdt) |
| **TSS** | Task State Segment: in 64-bit mode only stack pointers for privilege changes (RSP0) and the Interrupt Stack Table (IST) | [5](#5-segmentation-and-the-gdt), [11](#11-interrupts-and-exceptions-the-idt) |
| **Page tables** | translate virtual to physical addresses, with permissions | [7](#7-paging) |
| **CR0, CR2, CR3, CR4, CR8, XCR0** | control registers: protection, paging, feature enables | [8](#8-control-registers-and-msrs) |
| **MSRs** | model-specific registers (`rdmsr`/`wrmsr`): EFER, syscall entry, APIC base, FS/GS base, ... | [8](#8-control-registers-and-msrs) |
| **IDT** | Interrupt Descriptor Table: 256 entries, one per vector | [11](#11-interrupts-and-exceptions-the-idt) |
| **I/O ports** | a separate 64 KiB address space accessed with `in`/`out` | [12](#12-port-io-and-devices) |
| **PIC, APIC, I/O APIC** | interrupt controllers | [13](#13-interrupt-controllers-and-timers) |
| **PIT, APIC timer, HPET, TSC** | timers | [13](#13-interrupt-controllers-and-timers) |

### 1.3 The low 1 MiB of a PC

Real-mode code can only address about 1 MiB, and the PC put a lot of things there. Even 64-bit kernels must know this map, because firmware still lives in it:

| Physical address | Contents |
|---|---|
| `0x00000`–`0x003FF` | real-mode Interrupt Vector Table (256 × 4-byte `segment:offset` pointers) |
| `0x00400`–`0x004FF` | BIOS Data Area (BDA): COM port addresses, equipment flags, timer tick count |
| `0x00500`–`0x07BFF` | free (conventional memory) |
| `0x07C00`–`0x07DFF` | the boot sector is loaded here |
| `0x07E00`–`0x9FBFF` | free (up to the EBDA; its start varies) |
| `0x9FC00`–`0x9FFFF` | Extended BIOS Data Area (EBDA), typical position |
| `0xA0000`–`0xBFFFF` | VGA memory (`0xB8000`: the 80×25 text screen) |
| `0xC0000`–`0xC7FFF` | VGA BIOS ROM |
| `0xF0000`–`0xFFFFF` | system BIOS ROM |
| `0x100000` and up | "extended memory": where kernels are loaded (1 MiB) |

You will see this map again, reported by the firmware itself, in [section 6](#6-from-real-mode-to-long-mode-a-two-stage-bootloader).

### 1.4 What you give up without an OS

- **No safety net.** A bad pointer does not cause `SIGSEGV`; it reads garbage or, with paging on, raises an exception that you must handle. With no handler, the CPU escalates to a *double fault* and then a *triple fault*, which resets the machine. On real hardware this looks like an instant reboot; under QEMU with `-no-reboot` it looks like QEMU exiting silently.
- **No libc.** Compile with `-ffreestanding -nostdlib`, and write `memcpy`, `memset` and `printf` yourself (the compiler may emit calls to `memcpy`/`memset` even if you never write them).
- **No floating point or SIMD by default.** SSE needs `CR4.OSFXSR` set, and every interrupt handler would have to save the vector registers. Kernels compile with `-mgeneral-regs-only` (GCC/Clang) so the compiler never emits SSE.
- **No red zone.** The System V ABI lets leaf functions use 128 bytes below `RSP` ([guide 03](03-functions-abi-and-os.md)). An interrupt in ring 0 pushes its frame right there, on the same stack, and destroys that data. Kernel code is compiled with `-mno-red-zone`.

---

## 2. Privilege rings and CPU modes

### 2.1 Rings

x86 has four privilege levels, **rings 0 to 3**. Ring 0 is the most privileged. Real systems use only two: the kernel in ring 0 and applications in ring 3 (rings 1 and 2 were used by OS/2 and by old Xen paravirtualization; in 64-bit paging the page tables only distinguish *supervisor* = rings 0–2 from *user* = ring 3).

Three related numbers appear everywhere:

| Name | Where | Meaning |
|---|---|---|
| **CPL** (current privilege level) | bits 1:0 of `CS` (and `SS`) | the ring the CPU runs in now |
| **DPL** (descriptor privilege level) | in a segment descriptor or gate | the privilege needed to use it |
| **RPL** (requested privilege level) | bits 1:0 of a selector | lets a kernel use a selector "with the caller's privilege" |

What ring 0 can do and ring 3 cannot:

- execute **privileged instructions**: `cli`, `sti` (unless IOPL allows), `hlt`, `lgdt`, `lidt`, `ltr`, `mov` to/from control and debug registers, `rdmsr`, `wrmsr`, `invlpg`, `wbinvd`, `in`/`out` (unless IOPL or the TSS I/O bitmap allows), `swapgs`, `sysret`, `iretq` to a more privileged level;
- access pages whose page-table entries have the **U/S bit clear** (supervisor pages);
- use interrupt gates whose DPL is below 3 with `int n`.

A ring-3 program that tries any of these gets an exception (usually **#GP**, the *general protection fault*, vector 13), and Linux turns the exception into a signal. You can watch the mapping from user space: the kernel stores the CPU's vector number and error code in the signal context (`REG_TRAPNO`, `REG_ERR`).

```c
// file: linux/priv.c
// What happens when ring-3 code executes privileged or faulting instructions:
// the CPU raises an exception, the kernel turns it into a signal.
#define _GNU_SOURCE
#include <setjmp.h>
#include <signal.h>
#include <stdio.h>
#include <string.h>
#include <ucontext.h>

static sigjmp_buf env;

static void handler(int sig, siginfo_t *si, void *ctx) {
    ucontext_t *uc = ctx;               // the kernel saves the CPU's vector and error code
    printf("%-5s si_code=%-3d vector=%2lld error=%#llx\n", sigabbrev_np(sig), si->si_code,
           (long long)uc->uc_mcontext.gregs[REG_TRAPNO], (long long)uc->uc_mcontext.gregs[REG_ERR]);
    siglongjmp(env, 1);
}

#define TRY(name, insn) do {                                              \
        printf("%-24s -> ", name); fflush(stdout);                       \
        if (!sigsetjmp(env, 1)) {                                         \
            __asm__ volatile(insn ::: "rax", "rcx", "rdx", "memory");     \
            printf("no fault\n");                                         \
        }                                                                 \
    } while (0)

int main(void) {
    struct sigaction sa = { .sa_sigaction = handler, .sa_flags = SA_SIGINFO | SA_NODEFER };
    int sigs[] = { SIGSEGV, SIGILL, SIGTRAP, SIGFPE, SIGBUS };
    for (unsigned i = 0; i < sizeof sigs / sizeof *sigs; i++) sigaction(sigs[i], &sa, 0);

    TRY("cli",                  "cli");
    TRY("hlt",                  "hlt");
    TRY("in al, 0x60",          "inb $0x60, %%al");
    TRY("mov rax, cr0",         "mov %%cr0, %%rax");
    TRY("rdmsr (EFER)",         "mov $0xC0000080, %%ecx; rdmsr");
    TRY("lgdt [0]",             "lgdt 0");
    TRY("ud2",                  "ud2");
    TRY("int3",                 "int3");
    TRY("div by zero",          "xor %%ecx, %%ecx; div %%ecx");
    TRY("read address 0",       "mov 0, %%rax");
    TRY("non-canonical read",   "movabs $0x0000800000000000, %%rax; mov (%%rax), %%rax");
    TRY("int 0x0d",             "int $0x0d");
    TRY("smsw eax",             "smsw %%eax");
    TRY("rdtsc",                "rdtsc");
    return 0;
}
```

```console
$ cd linux
$ gcc -O2 -Wall priv.c -o priv
$ ./priv
cli                      -> SEGV  si_code=128 vector=13 error=0
hlt                      -> SEGV  si_code=128 vector=13 error=0
in al, 0x60              -> SEGV  si_code=128 vector=13 error=0
mov rax, cr0             -> SEGV  si_code=128 vector=13 error=0
rdmsr (EFER)             -> SEGV  si_code=128 vector=13 error=0
lgdt [0]                 -> SEGV  si_code=128 vector=13 error=0
ud2                      -> ILL   si_code=2   vector= 6 error=0
int3                     -> TRAP  si_code=128 vector= 3 error=0
div by zero              -> FPE   si_code=1   vector= 0 error=0
read address 0           -> SEGV  si_code=1   vector=14 error=0x4
non-canonical read       -> SEGV  si_code=128 vector=13 error=0
int 0x0d                 -> SEGV  si_code=128 vector=13 error=0x6a
smsw eax                 -> no fault
rdtsc                    -> no fault
```

What the output teaches:

- Privileged instructions all raise **#GP(0)** (vector 13, error code 0). Linux reports them as `SIGSEGV` with `si_code=128` (`SI_KERNEL`): "the kernel sent this, there is no faulting address".
- `ud2` raises **#UD** (vector 6) → `SIGILL`. `int3` raises **#BP** (vector 3) → `SIGTRAP`. Division by zero raises **#DE** (vector 0) → `SIGFPE` with `si_code=1` (`FPE_INTDIV`).
- Reading address 0 raises a **page fault #PF** (vector 14) with error code `0x4`: bit 2 (U/S) says "the access came from user mode", bit 0 (P) is clear, so "the page is not present". `si_code=1` is `SEGV_MAPERR`.
- A **non-canonical** address (see [section 7](#7-paging)) does not even reach the page tables: it is a #GP, not a #PF.
- `int 0x0d` is a software interrupt to vector 13. The IDT gate for vector 13 has DPL 0, so ring 3 may not use it: the CPU raises #GP with error code `0x6a` = `(13 << 3) | 2`. Bit 1 (IDT) of a *selector error code* says "the index refers to the IDT", and the index is 13. You will build such gates in [section 11](#11-interrupts-and-exceptions-the-idt).
- `smsw` and `rdtsc` are **not** privileged (unless the OS sets `CR4.UMIP` or `CR4.TSD`). `smsw` reads the low bits of CR0: a leftover from the 80286.

### 2.2 Operating modes

| Mode | Code size | Addressing | Paging | Entered by |
|---|---|---|---|---|
| **Real mode** | 16-bit | `segment × 16 + offset`, 1 MiB (+64 KiB with A20) | no | reset |
| **Protected mode** | 16- or 32-bit (per code segment `D` bit) | segments with base/limit, 4 GiB | optional (32-bit, PAE) | `CR0.PE = 1` and a far jump |
| **Virtual-8086 mode** | 16-bit real-mode tasks inside protected mode | as real mode | yes | `EFLAGS.VM = 1` (not available in long mode) |
| **Long mode, 64-bit submode** | 64-bit (code segment `L = 1`) | flat, 48- or 57-bit virtual | required (4- or 5-level) | `EFER.LME = 1`, `CR4.PAE = 1`, `CR0.PG = 1`, then `L=1` code segment |
| **Long mode, compatibility submode** | 16- or 32-bit | as protected mode, under 64-bit paging | required | a code segment with `L = 0` while in long mode |
| **System Management Mode (SMM)** | 16-bit "big real" at first | SMRAM | firmware's choice | SMI interrupt only ([section 18](#18-smm-microcode-and-other-hidden-layers)) |
| **VMX root / non-root** | any of the above | | | `vmxon`, `vmlaunch` ([section 17](#17-virtualization-vmx-svm-and-kvm)) |

AMD's name for long mode is *long mode*; Intel calls it **IA-32e mode**. The bit that says long mode is active is **`EFER.LMA`** (Long Mode Active, bit 10): the CPU sets it itself when you enable paging with `EFER.LME` set.

The path every 64-bit kernel takes at boot:

```text
            CR0.PE=1, far jmp            CR4.PAE=1, CR3=PML4, EFER.LME=1, CR0.PG=1
 real mode -----------------> protected ------------------------------------------> compatibility
 (16-bit)                     mode (32-bit)                                          mode (32-bit, LMA=1)
                                                                                          |
                                                                     far jmp to CS with L=1
                                                                                          v
                                                                                     64-bit mode
```

UEFI firmware already did all of this before it calls your program; a BIOS did none of it. Intel published a proposal in 2023 called **X86S** that would have removed real mode, 32-bit protected mode and ring 1/2 and started CPUs directly in 64-bit mode; Intel stopped work on it in December 2024, so every x86-64 CPU still starts in real mode.

**ARM64 comparison.** AArch64 has *exception levels* EL0 (user) to EL3 (secure monitor), and the number grows with privilege, the opposite of x86 rings. There are no segments and no modes like real mode; AArch32 (the 32-bit state) is the closest equivalent of compatibility mode. See section 29 of the [ARM64 guide](../arm64-assembly-guide.md).

### 2.3 Compatibility mode from a Linux process

Linux has two user code segments in its GDT: selector `0x33` (64-bit, `L = 1`) and selector `0x23` (32-bit, `L = 0`, for 32-bit programs). A 64-bit process can far-call through `0x23` and run 32-bit code (the same trick, used in the opposite direction by 32-bit Windows programs, is known as "Heaven's Gate"). It is a nice proof that the mode is just a property of the current code segment:

```asm
// file: linux/compat.S
// Switch a 64-bit Linux process into 32-bit compatibility mode and back,
// with a far call through Linux's 32-bit user code segment (selector 0x23).
    .intel_syntax noprefix
    .text
    .global run32
run32:                                   // uint32_t run32(void)
    push    rbx
    push    rbp
    mov     rbp, rsp
    lea     rsp, [rip + low_stack_top]   // 32-bit code can only address a stack below 4 GiB
    lcall   [rip + gate]                 // far call through an m16:32 pointer -> CS = 0x23
    mov     rsp, rbp
    pop     rbp
    pop     rbx
    ret

    .code32                              // assembled as 32-bit code
code32:
    mov     eax, 4                       // 32-bit Linux ABI: __NR_write = 4, via int 0x80
    mov     ebx, 1
    mov     ecx, offset msg32
    mov     edx, offset msg32_end - msg32
    int     0x80
    mov     eax, 0
    .byte   0x48                         // 32-bit mode: DEC EAX. (64-bit mode: a REX.W prefix!)
    lret                                 // pop EIP and CS: back to CS = 0x33, 64-bit mode
    .code64

    .data
gate:   .long   code32                   // offset ...
        .word   0x23                     // ... and selector
msg32:  .ascii  "hello from 32-bit compatibility mode (int 0x80)\n"
msg32_end:
    .bss
    .align 16
low_stack:      .skip 4096
low_stack_top:
    .section .note.GNU-stack, "", @progbits
```

```c
// file: linux/compat_main.c
#include <stdint.h>
#include <stdio.h>

uint32_t run32(void);

int main(void) {
    setvbuf(stdout, NULL, _IONBF, 0);       // unbuffered: keep output in order with write()
    uint16_t cs, ss;
    __asm__("mov %%cs, %0; mov %%ss, %1" : "=r"(cs), "=r"(ss));
    printf("64-bit mode: cs=%#x ss=%#x\n", cs, ss);
    uint32_t r = run32();
    printf("back in 64-bit mode, run32 returned %#x\n", r);
    return 0;
}
```

```console
$ cd linux
$ gcc -O2 -Wall -no-pie compat_main.c compat.S -o compat
$ ./compat
64-bit mode: cs=0x33 ss=0x2b
hello from 32-bit compatibility mode (int 0x80)
back in 64-bit mode, run32 returned 0xffffffff
```

Notes:

- The program is built with `-no-pie` so that `code32`, `msg32` and the stack are below 4 GiB: in 32-bit mode `EIP` and `ESP` are 32 bits wide.
- In compatibility mode the 32-bit system call path (`int 0x80`, number 4 = `write`) is used. The 64-bit `syscall` instruction with 64-bit numbers would not work from 32-bit code.
- `mov eax, 0` followed by the byte `0x48` gives `EAX = 0xffffffff`: in 32-bit mode `0x48` is `dec eax`. In 64-bit mode the same byte is the `REX.W` prefix, which is why `dec eax` has a different encoding (`FF C8`) in 64-bit code. `objdump` shows the difference if you ask it to decode the same bytes both ways:

```console
$ cd linux
$ printf '\x48\xb8\x01\x00\x00\x00\xc3\xc3\xc3\xc3' > bytes.bin
$ objdump -D -b binary -m i386 -M intel bytes.bin | tail -n +8
   0:	48                   	dec    eax
   1:	b8 01 00 00 00       	mov    eax,0x1
   6:	c3                   	ret
   7:	c3                   	ret
   8:	c3                   	ret
   9:	c3                   	ret
$ objdump -D -b binary -m i386:x86-64 -M intel bytes.bin | tail -n +8
   0:	48 b8 01 00 00 00 c3 	movabs rax,0xc3c3c3c300000001
   7:	c3 c3 c3 
```

The same ten bytes are six instructions in 32-bit mode and one in 64-bit mode. Instruction encoding is covered in depth in [guide 05](05-advanced-topics.md).

### 2.4 The I/O privilege level and other knobs

- **IOPL** (bits 13:12 of `RFLAGS`): if `CPL <= IOPL`, the code may use `in`/`out`/`cli`/`sti`. Linux keeps IOPL = 0. The `iopl(3)` system call used to raise it; modern kernels emulate it (only I/O ports, never `cli`).
- **The TSS I/O permission bitmap** allows individual ports for ring 3 even when `CPL > IOPL`; Linux exposes it with `ioperm(2)` (needs `CAP_SYS_RAWIO`).
- **`CR4.TSD`** makes `rdtsc` privileged, **`CR4.UMIP`** makes `sgdt`, `sidt`, `sldt`, `smsw` and `str` privileged, **`CR4.PCE`** allows `rdpmc` in ring 3.
- **SMEP and SMAP** (`CR4` bits 20 and 21) stop the *kernel* from executing or touching user pages by accident; see [section 7.6](#76-protection-nx-smep-smap-wp-and-protection-keys).

---
## 3. Running bare-metal code in QEMU

`qemu-system-x86_64` emulates a whole PC: CPU, RAM, chipset (the default machine type `pc` is an Intel 440FX with a PIIX3 south bridge; `-machine q35` gives a newer Q35/ICH9), firmware (SeaBIOS by default, OVMF for UEFI), and devices. That makes it the ideal place to learn: a mistake costs one restart, and QEMU can tell you exactly what the CPU did.

The options used in this guide:

| Option | Meaning |
|---|---|
| `-drive format=raw,file=disk.img` | attach a raw disk image as the first IDE disk; the BIOS boots from it |
| `-kernel file` | load a **Linux bzImage**, a **Multiboot 1** kernel, or a PVH ELF kernel directly, without a boot loader |
| `-append "text"` | kernel command line (for Multiboot: passed in the Multiboot info) |
| `-display none -serial stdio` | no window; COM1 is connected to QEMU's standard input/output |
| `-nographic` | no window; serial port *and* QEMU monitor multiplexed on stdio; SeaBIOS also mirrors the text screen to the serial port |
| `-device isa-debug-exit,iobase=0xf4,iosize=0x04` | writing a value *v* to port `0xF4` makes QEMU exit with status `(v << 1) \| 1` |
| `-no-reboot` | exit instead of rebooting (a triple fault then ends QEMU with status 0) |
| `-m 128M` | RAM size (the default is 128 MiB) |
| `-cpu max` | enable every CPU feature the emulator supports (for example LA57 under TCG) |
| `-accel kvm` / `-accel tcg` | hardware virtualization or the portable emulator (TCG is the default without `-accel`) |
| `-d int,cpu_reset -D log.txt` | log every interrupt/exception and CPU reset to a file |
| `-s -S` | start a GDB server on TCP port 1234 (`-gdb tcp:...` to choose) and wait for the debugger |
| `-bios file` / `-drive if=pflash,...` | use different firmware, for example OVMF for UEFI |

**The exit status.** `isa-debug-exit` cannot produce an even exit status, so a "success" status is a convention. In this guide every program writes `0x10` on success (QEMU exits with **33**) and `0x11` on failure (exit status **35**). Status 0 means QEMU exited on its own, which with `-no-reboot` usually means a **triple fault**; status 124 comes from the `timeout` command that guards every run here, so a hung kernel cannot hang the build.

**Serial output** is the most useful tool you have. The 16550 UART at I/O port `0x3F8` (COM1) needs only one `out` instruction per character in QEMU; on real hardware you must initialize it and wait for the transmitter ([section 12](#12-port-io-and-devices)). QEMU converts nothing: send `"\r\n"` if you want clean line ends in a terminal (the outputs below are shown without the `\r`).

---

## 4. Real mode and the BIOS boot sector

### 4.1 Real-mode addressing

In real mode every memory access uses a 16-bit **segment** register and a 16-bit **offset**:

```text
physical address = segment * 16 + offset          e.g.  07C0:0000 = 0000:7C00 = 0x07C00
```

Many `segment:offset` pairs name the same byte. The largest address is `FFFF:FFFF = 0x10FFEF`, just above 1 MiB. On the 8086 (20 address lines) it wrapped around to `0x0FFEF`; some old software depended on the wrap, so the IBM AT added a gate on address line 20, the **A20 line**, which is *off* (wrapping) by default on old machines. Any code that wants memory above 1 MiB must enable A20 ([section 6](#6-from-real-mode-to-long-mode-a-two-stage-bootloader)); QEMU and most modern firmware already enable it.

Other real-mode facts:

- Registers are 16-bit (`AX`, `BX`, ..., `SP`, `IP`), but 386+ CPUs allow 32-bit registers (`EAX`) and 32-bit addressing with an operand-size (`66`) or address-size (`67`) prefix, which NASM adds for you.
- There is no protection: any code can execute any instruction and write anywhere, including the interrupt vector table at address 0.
- Interrupts go through the **Interrupt Vector Table** (IVT): 256 four-byte `offset:segment` pointers at physical address 0. `int 0x10` jumps to the BIOS video service, `int 0x13` to the disk service, and so on.

| BIOS service | Function |
|---|---|
| `int 0x10`, `AH=0x0E` | teletype output of `AL` |
| `int 0x13`, `AH=0x02` | read sectors by cylinder/head/sector (CHS) |
| `int 0x13`, `AH=0x42` | read sectors by LBA using a *Disk Address Packet* |
| `int 0x15`, `EAX=0xE820` | the memory map ("E820 map") |
| `int 0x15`, `AH=0x86` | wait `CX:DX` microseconds |
| `int 0x16`, `AH=0x00` | read a key |
| `int 0x1A`, `AH=0x00` | read the tick counter (18.2 Hz) |

### 4.2 The Master Boot Record

The BIOS reads sector 0 (LBA 0) of the boot disk to `0x7C00`, checks that bytes 510–511 are `0x55 0xAA`, and jumps to `0000:7C00` (some old BIOSes jump to `07C0:0000`, the same physical address with a different `CS`). In `DL` it passes the BIOS drive number (`0x80` = first hard disk, `0x00` = first floppy). Nothing else is guaranteed: not the segment registers, not the stack, not the direction flag.

| Offset | Size | Contents |
|---|---|---|
| `0x000` | 446 | boot code |
| `0x1BE` | 4 × 16 | four partition entries (status, CHS start, type, CHS end, LBA start, sector count) |
| `0x1FE` | 2 | signature `55 AA` |

GPT-partitioned disks keep a "protective MBR" in sector 0 so that old tools see one big partition; UEFI does not use the boot code at all.

### 4.3 Hello from the boot sector

This boot sector prints to COM1 by polling the UART's *line status register* (bit 5: ready to send), then exits QEMU through `isa-debug-exit`:

```nasm
; file: boot-sector/hello.asm
; The smallest useful BIOS boot sector: print on COM1, then exit QEMU.
; Build: nasm -f bin hello.asm -o hello.img   (exactly 512 bytes)
        bits    16                      ; the CPU starts the boot sector in real mode
        org     0x7C00                  ; ... and the BIOS loads it at 0000:7C00

start:
        cli
        xor     ax, ax                  ; segment registers are NOT set by the BIOS:
        mov     ds, ax                  ; set DS (used by lodsb) and the stack ourselves
        mov     ss, ax
        mov     sp, 0x7C00              ; stack grows down, below our code
        cld                             ; lodsb must increment SI

        mov     si, msg
.next:  lodsb                           ; AL = [DS:SI], SI += 1
        test    al, al
        jz      .done
        mov     ah, al                  ; keep the character
        mov     dx, 0x3FD               ; COM1 line status register
.wait:  in      al, dx
        test    al, 0x20                ; bit 5: transmitter holding register empty
        jz      .wait
        mov     dx, 0x3F8               ; COM1 data register
        mov     al, ah
        out     dx, al
        jmp     .next

.done:  mov     dx, 0xF4                ; QEMU isa-debug-exit device
        mov     al, 0x10                ; QEMU exits with status (0x10 << 1) | 1 = 33
        out     dx, al
        hlt                             ; not reached under QEMU

msg:    db      "Hello from the boot sector", 13, 10, 0

        times   510 - ($ - $$) db 0     ; pad to 510 bytes ($$ = start of the section)
        dw      0xAA55                  ; the boot signature: bytes 55 AA at offset 510
```

```console
$ cd boot-sector
$ nasm -f bin hello.asm -o hello.img
$ ls -l hello.img | cut -d' ' -f5
512
$ od -A x -t x1 -j 0x1f0 hello.img
0001f0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa
000200
$ timeout 20 qemu-system-x86_64 -drive format=raw,file=hello.img -display none -serial stdio -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot; echo "exit status $?"
Hello from the boot sector
exit status 33
```

`-f bin` makes NASM output raw bytes with no file format; `org 0x7C00` tells it where the bytes will be in memory, so that `mov si, msg` gets the right address. GAS can do the same (`.code16`, a linker script with `. = 0x7C00`, and `objcopy -O binary`), but for raw boot sectors NASM is the usual tool.

`objdump` can disassemble the raw image as 16-bit code (`-m i8086`); here in its default AT&T syntax, which is what you will see in most debuggers and in compiler output:

```console
$ cd boot-sector
$ objdump -D -b binary -m i8086 --stop-address=0x13 hello.img | tail -n +8
   0:	fa                   	cli
   1:	31 c0                	xor    %ax,%ax
   3:	8e d8                	mov    %ax,%ds
   5:	8e d0                	mov    %ax,%ss
   7:	bc 00 7c             	mov    $0x7c00,%sp
   a:	fc                   	cld
   b:	be 2c 7c             	mov    $0x7c2c,%si
   e:	ac                   	lods   %ds:(%si),%al
   f:	84 c0                	test   %al,%al
  11:	74 12                	je     0x25
```

`mov $0x7c2c,%si` is `mov si, msg`: thanks to `org 0x7C00`, the address of `msg` (offset `0x2C` in the file) is `0x7C2C`. Without the `org`, NASM would assume the code starts at address 0, and `SI` would point into the interrupt vector table.

### 4.4 Printing with the BIOS

Most boot-sector tutorials print with `int 0x10`. The BIOS writes the text to the *VGA* screen, not to the serial port, so with `-display none` you would see nothing. With `-nographic`, QEMU's SeaBIOS also mirrors the text screen to the serial port ("sercon"), so this works:

```nasm
; file: boot-sector/bios.asm
; Printing with the BIOS: INT 10h, AH=0Eh ("teletype output").
        bits    16
        org     0x7C00
        xor     ax, ax
        mov     ds, ax
        mov     si, msg
.next:  lodsb
        test    al, al
        jz      .done
        mov     ah, 0x0E                ; teletype: write AL, advance the cursor
        xor     bx, bx                  ; BH = page 0, BL = color (graphics modes only)
        int     0x10                    ; video services
        jmp     .next
.done:  mov     ah, 0x86                ; INT 15h AH=86h: wait CX:DX microseconds
        mov     cx, 1                   ; 0x10000 us = 65 ms: lets SeaBIOS flush its
        xor     dx, dx                  ; serial mirror of the screen before we exit
        int     0x15
        mov     dx, 0xF4
        mov     al, 0x10
        out     dx, al
msg:    db      "Hello via INT 10h", 13, 10, 0
        times   510 - ($ - $$) db 0
        dw      0xAA55
```

```console
$ cd boot-sector
$ nasm -f bin bios.asm -o bios.img
$ timeout 20 qemu-system-x86_64 -drive format=raw,file=bios.img -nographic -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot | tr -d '\r' | grep -a -E 'Booting|Hello'
Booting from Hard Disk...
Hello via INT 10h
```

Two lessons hide in this example. First, the mirroring is not instant: without the 65 ms wait (`int 0x15`, `AH=0x86`) QEMU exits before SeaBIOS has copied the last characters, and the output ends with `Hello via INT 10`. Second, the BIOS output is mixed with SeaBIOS's own messages (and escape sequences), which is why the command filters it. Direct UART output, as in 4.3, is simpler and works the same with any firmware, which is why the rest of this guide uses it.

---
## 5. Segmentation and the GDT

### 5.1 Selectors and descriptors

In protected and long mode a segment register does not hold a paragraph number any more; it holds a **selector**, an index into a descriptor table:

```text
 15                              3   2   1 0
+----------------------------------+----+-----+
|  index (13 bits)                 | TI | RPL |      TI = 0: GDT, 1: LDT
+----------------------------------+----+-----+
```

So selector `0x08` is GDT entry 1 with RPL 0, `0x23` is entry 4 with RPL 3, `0x2b` is entry 5 with RPL 3. Entry 0 of the GDT is the **null descriptor**: loading selector 0 into `DS`/`ES`/`FS`/`GS` is allowed (in 64-bit mode also into `SS` at CPL 0), but using it for a memory access in 32-bit mode faults.

When a selector is loaded, the CPU copies the 8-byte **descriptor** into a hidden part of the segment register (base, limit, attributes). Changing the GDT afterwards has no effect until the register is reloaded, which is why every mode switch reloads all segment registers.

The format of a code or data descriptor is the same since the 80386 and is famously scrambled for compatibility with the 80286:

```text
 63      56 55 54 53 52 51    48 47 46 45 44 43   40 39        16 15         0
+----------+--+--+--+--+--------+--+-----+--+-------+------------+------------+
|base 31:24| G|DB| L|AV|lim 19:16| P| DPL | S| type  | base 23:0  | limit 15:0 |
+----------+--+--+--+--+--------+--+-----+--+-------+------------+------------+
```

| Field | Meaning |
|---|---|
| base, limit | segment start and size − 1 (limit in bytes, or in 4 KiB units if `G = 1`) |
| `P` | present |
| `DPL` | privilege level of the segment |
| `S` | 1 = code/data, 0 = system (TSS, LDT, gates) |
| type | code: bit 3 = 1, bit 1 = readable, bit 2 = conforming; data: bit 3 = 0, bit 1 = writable, bit 2 = expand-down; bit 0 = accessed |
| `L` | 1 = 64-bit code segment (long mode only) |
| `D/B` | 1 = 32-bit code / 32-bit stack; must be 0 when `L = 1` |
| `G` | granularity: limit in 4 KiB pages |

A small decoder makes the hex constants that every OS tutorial copies less magic:

```c
// file: linux/gdtdecode.c
// Decode 8-byte segment descriptors (the values used in this guide's GDTs).
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

static void decode(uint64_t d) {
    uint32_t limit = (d & 0xFFFF) | ((d >> 32) & 0xF0000);
    uint32_t base  = ((d >> 16) & 0xFFFFFF) | ((d >> 32) & 0xFF000000);
    unsigned access = (d >> 40) & 0xFF, flags = (d >> 52) & 0xF;
    unsigned p = access >> 7, dpl = (access >> 5) & 3, s = (access >> 4) & 1, type = access & 0xF;
    unsigned g = flags >> 3, db = (flags >> 2) & 1, l = (flags >> 1) & 1;
    printf("%016lx: base=%#x limit=%#x%s P=%u DPL=%u S=%u type=%x", d, base, limit,
           g ? " (x4K)" : "", p, dpl, s, type);
    if (s) printf(" %s%s", type & 8 ? "code" : "data",
                  type & 8 ? (type & 2 ? ",readable" : "") : (type & 2 ? ",writable" : ""));
    else   printf(" system");
    printf(" G=%u D/B=%u L=%u -> %s\n", g, db, l,
           !s ? "system descriptor (TSS/LDT/gate)" :
           !(type & 8) ? "data segment" :
           l ? "64-bit code" : db ? "32-bit code" : "16-bit code");
}

int main(int argc, char **argv) {
    for (int i = 1; i < argc; i++) decode(strtoull(argv[i], 0, 16));
    return 0;
}
```

```console
$ cd linux
$ gcc -O2 -Wall gdtdecode.c -o gdtdecode
$ ./gdtdecode 00CF9A000000FFFF 00AF9A000000FFFF 00CF92000000FFFF 00AFFA000000FFFF 00CFF2000000FFFF 00009A000000FFFF
00cf9a000000ffff: base=0 limit=0xfffff (x4K) P=1 DPL=0 S=1 type=a code,readable G=1 D/B=1 L=0 -> 32-bit code
00af9a000000ffff: base=0 limit=0xfffff (x4K) P=1 DPL=0 S=1 type=a code,readable G=1 D/B=0 L=1 -> 64-bit code
00cf92000000ffff: base=0 limit=0xfffff (x4K) P=1 DPL=0 S=1 type=2 data,writable G=1 D/B=1 L=0 -> data segment
00affa000000ffff: base=0 limit=0xfffff (x4K) P=1 DPL=3 S=1 type=a code,readable G=1 D/B=0 L=1 -> 64-bit code
00cff2000000ffff: base=0 limit=0xfffff (x4K) P=1 DPL=3 S=1 type=2 data,writable G=1 D/B=1 L=0 -> data segment
00009a000000ffff: base=0 limit=0xffff P=1 DPL=0 S=1 type=a code,readable G=0 D/B=0 L=0 -> 16-bit code
```

Read the second byte from the left (`C`, `A`) as the flags nibble `G D/B L AVL`: `C` = `1100` = 4 KiB granularity + 32-bit; `A` = `1010` = 4 KiB granularity + 64-bit. The third byte (`9A`, `92`, `FA`, `F2`) is the access byte `P DPL S type`: `9A` = present, DPL 0, code, readable; `F2` = present, DPL 3, data, writable.

### 5.2 Segmentation in long mode

In 64-bit mode segmentation is mostly switched off:

- the **base and limit of `CS`, `DS`, `ES`, `SS` are ignored** (treated as base 0, no limit);
- the code segment still matters for its `L`, `D` and `DPL` bits: it decides between 64-bit and compatibility mode, and its DPL *is* the CPL;
- **`FS` and `GS` keep a base address**, used for thread-local storage (user space) and per-CPU data (kernel). The 64-bit bases are not in the descriptor but in MSRs: `IA32_FS_BASE` (`0xC0000100`), `IA32_GS_BASE` (`0xC0000101`), and `IA32_KERNEL_GS_BASE` (`0xC0000102`), which `swapgs` exchanges with `GS_BASE` on kernel entry ([section 14](#14-user-mode-syscall-and-sysret));
- system descriptors (TSS, LDT) grow to **16 bytes** to hold a 64-bit base;
- the hardware task switching of 32-bit mode is gone. The **TSS** remains only as a container for the ring-0/1/2 stack pointers (`RSP0`–`RSP2`), the seven **Interrupt Stack Table** pointers (`IST1`–`IST7`) and the I/O permission bitmap.

Linux's GDT, seen from user space. `sgdt`, `sidt`, `sldt` and `str` are not privileged on CPUs without UMIP (like the one used here); on a CPU with UMIP, Linux (since 5.4 also for 64-bit programs) emulates them and returns dummy values:

```c
// file: linux/sdt.c
// Read the descriptor-table registers from ring 3. Only the WRITES (lgdt, lidt,
// ltr) are privileged; these reads are blocked only on CPUs with UMIP enabled.
#include <stdint.h>
#include <stdio.h>

struct __attribute__((packed)) dtr { uint16_t limit; uint64_t base; };

int main(void) {
    struct dtr gdtr, idtr;
    uint16_t tr, ldtr, cs, ss, ds;
    __asm__ volatile("sgdt %0; sidt %1; str %2; sldt %3"
                     : "=m"(gdtr), "=m"(idtr), "=r"(tr), "=r"(ldtr));
    __asm__ volatile("mov %%cs, %0; mov %%ss, %1; mov %%ds, %2" : "=r"(cs), "=r"(ss), "=r"(ds));
    printf("GDTR base=%#lx limit=%#x (%u descriptors)\n", gdtr.base, gdtr.limit, (gdtr.limit + 1) / 8);
    printf("IDTR base=%#lx\n", idtr.base);
    printf("TR=%#x (GDT index %u)  LDTR=%#x\n", tr, tr >> 3, ldtr);
    printf("CS=%#x: index %u, TI=%u, RPL=%u\n", cs, cs >> 3, (cs >> 2) & 1, cs & 3);
    printf("SS=%#x: index %u, TI=%u, RPL=%u\n", ss, ss >> 3, (ss >> 2) & 1, ss & 3);
    printf("DS=%#x (a null selector is fine in 64-bit mode)\n", ds);
    return 0;
}
```

```console
$ cd linux
$ gcc -O2 -Wall sdt.c -o sdt
$ ./sdt
GDTR base=<any> limit=0x7f (16 descriptors)
IDTR base=0xfffffe0000000000
TR=0x40 (GDT index 8)  LDTR=0
CS=0x33: index 6, TI=0, RPL=3
SS=0x2b: index 5, TI=0, RPL=3
DS=0 (a null selector is fine in 64-bit mode)
```

- The GDT is per CPU and lives in the *CPU entry area*, whose address is randomized since Linux 6.2; the IDT is shared and mapped read-only at the fixed address `0xfffffe0000000000`.
- Linux's GDT layout (from `arch/x86/include/asm/segment.h`): 1 = 32-bit kernel code, 2 = kernel code (`0x10`), 3 = kernel data (`0x18`), 4 = 32-bit user code (`0x23`), 5 = user data (`0x2b`), 6 = 64-bit user code (`0x33`), 8–9 = the 16-byte TSS (`0x40`), 10–11 = LDT, 12–14 = TLS segments for 32-bit programs, 15 = a descriptor whose limit encodes the CPU and node number (the vDSO's `getcpu` reads it with `lsl` when `rdpid` is not available). The odd order "user data, then user code" is required by `sysret`, as [section 14](#14-user-mode-syscall-and-sysret) explains.

The `FS` base is the thread pointer. glibc keeps the thread control block there, and `__thread` variables sit just below it:

```c
// file: linux/fsbase.c
// In 64-bit mode FS and GS still have a base address: that is how thread-local
// storage works. Linux (5.9+) lets user space read it with rdfsbase if the CPU
// has FSGSBASE; arch_prctl is the older, always-available system call.
#include <asm/prctl.h>
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <sys/auxv.h>
#include <sys/syscall.h>
#include <unistd.h>

static __thread int tls_var = 42;

int main(void) {
    unsigned long base = 0;
    syscall(SYS_arch_prctl, ARCH_GET_FS, &base);
    printf("arch_prctl(ARCH_GET_FS) = %#lx\n", base);
    printf("pthread_self()          = %#lx\n", (unsigned long)pthread_self());
    if (getauxval(AT_HWCAP2) & 2) {                 // HWCAP2_FSGSBASE: kernel enabled CR4.FSGSBASE
        uint64_t fs;
        __asm__ volatile("rdfsbase %0" : "=r"(fs));
        printf("rdfsbase                = %#lx\n", fs);
    }
    uint64_t self;
    __asm__("mov %%fs:0, %0" : "=r"(self));          // glibc: the TCB's first word points to itself
    printf("fs:[0]                  = %#lx\n", self);
    printf("&tls_var = %p, fs base - &tls_var = %ld\n", (void *)&tls_var, (long)(base - (unsigned long)&tls_var));
    return 0;
}
```

```console
$ cd linux
$ gcc -O2 -Wall fsbase.c -o fsbase
$ ./fsbase
arch_prctl(ARCH_GET_FS) = <any>
pthread_self()          = <any>
rdfsbase                = <any>
fs:[0]                  = <any>
&tls_var = <any>, fs base - &tls_var = 4
```

All four values are the same address (randomized by ASLR, so it is not shown): the `FS` base, the `pthread_t` of the main thread, and the self-pointer at `fs:[0]`. `rdfsbase` works because the CPU has FSGSBASE and Linux sets `CR4.FSGSBASE`; without it, the instruction raises `#UD`. The thread-local variable is 4 bytes below the thread pointer (the x86-64 TLS "variant II" layout; [guide 03](03-functions-abi-and-os.md) covers TLS from the ABI side).

### 5.3 Loading a GDT

`lgdt` takes a 10-byte operand in long mode (6 bytes in 32-bit mode): a 16-bit limit (size − 1) and the base address. After `lgdt` you must reload the segment registers. Data segments are reloaded with `mov`; `CS` cannot be the target of `mov`, so it is reloaded with a far jump (`ljmp 0x08, offset label` in 32-bit code), or in 64-bit code with a far return (`push` the selector, `push` the address, `lretq`), because a far jump with a 64-bit immediate does not exist. The kernel in [section 10](#10-a-tiny-64-bit-higher-half-kernel) does exactly this.

---

## 6. From real mode to long mode: a two-stage bootloader

A real boot loader does several things before the kernel can run: load more code from disk (512 bytes is not enough), ask the BIOS for the memory map (the BIOS is not callable once you leave real mode), enable A20, and switch modes. The following loader does all of that in 1024 bytes: stage 1 is the boot sector, stage 2 is the next sector.

```nasm
; file: loader/loader.asm
; A two-stage BIOS bootloader: real mode -> protected mode -> long mode.
; Build: nasm -f bin loader.asm -o disk.img
        bits    16
        org     0x7C00
COM1    equ     0x3F8
STAGE2_SECTORS equ (stage2_end - stage2) / 512

; ======================= stage 1: the 512-byte boot sector =====================
stage1:
        jmp     0:.flush                ; force CS = 0 (some BIOSes jump to 07C0:0000)
.flush: xor     ax, ax
        mov     ds, ax
        mov     es, ax
        mov     ss, ax
        mov     sp, 0x7C00              ; the stack grows down below the boot sector
        cld
        mov     [boot_drive], dl        ; the BIOS passes the boot drive in DL

        mov     si, msg_stage1
        call    puts16
        mov     al, dl
        call    hex8
        call    newline

        ; Read the stage-2 sectors (LBA 1..) to 0x7E00 with INT 13h AH=42h (LBA read).
        mov     si, dap
        mov     ah, 0x42
        mov     dl, [boot_drive]
        int     0x13
        jc      .disk_error
        jmp     stage2

.disk_error:
        mov     si, msg_disk
        call    puts16
        jmp     $

; ---- 16-bit serial helpers (polling the 16550 line status register) ----
putc16: push    dx
        push    ax
        mov     dx, COM1 + 5
.wait:  in      al, dx
        test    al, 0x20                ; THR empty?
        jz      .wait
        pop     ax
        mov     dx, COM1
        out     dx, al
        pop     dx
        ret
puts16: lodsb                           ; AL = [DS:SI++]
        test    al, al
        jz      .done
        call    putc16
        jmp     puts16
.done:  ret
newline: mov    al, 13
        call    putc16
        mov     al, 10
        jmp     putc16
hex8:   push    ax                      ; print AL as two hex digits
        shr     al, 4
        call    .nib
        pop     ax
.nib:   and     al, 0x0F
        add     al, '0'
        cmp     al, '9'
        jbe     putc16
        add     al, 'a' - '0' - 10
        jmp     putc16
hex16:  xchg    al, ah                  ; print AX
        call    hex8
        xchg    al, ah
        jmp     hex8

dap:                                    ; Disk Address Packet for AH=42h
        db      16, 0                   ; size, reserved
        dw      STAGE2_SECTORS          ; number of sectors
        dw      stage2, 0               ; destination offset:segment
        dq      1                       ; first LBA
boot_drive: db  0
msg_stage1: db  "stage 1: BIOS loaded us at 0x7c00, boot drive 0x", 0
msg_disk:   db  "disk read error", 0

        times   446 - ($ - $$) db 0     ; the MBR partition table would start here
        times   64 db 0                 ; four empty 16-byte partition entries
        dw      0xAA55                  ; boot signature at offset 510

; ======================= stage 2: loaded at 0x7E00 =============================
stage2:
        mov     si, msg_stage2
        call    puts16
        mov     ax, STAGE2_SECTORS
        call    hex16
        call    newline

        ; ---- the E820 memory map (INT 15h, EAX=E820h) ----
        xor     ebx, ebx                ; continuation value: 0 = start
        mov     di, e820_buf
.e820:  mov     eax, 0xE820
        mov     edx, 0x534D4150         ; 'SMAP'
        mov     ecx, 24
        int     0x15
        jc      .e820_done
        mov     si, msg_e820
        call    puts16
        mov     ax, [di + 2]            ; base: qword at +0 (print the low 32 bits)
        call    hex16
        mov     ax, [di + 0]
        call    hex16
        mov     si, msg_len
        call    puts16
        mov     ax, [di + 10]           ; length: qword at +8 (low 32 bits)
        call    hex16
        mov     ax, [di + 8]
        call    hex16
        mov     si, msg_type
        call    puts16
        mov     al, [di + 16]           ; type: 1 = usable RAM, 2 = reserved, ...
        call    hex8
        call    newline
        test    ebx, ebx                ; EBX = 0 after the last entry
        jnz     .e820
.e820_done:

        ; ---- enable the A20 line ("fast A20" via port 0x92) ----
        in      al, 0x92
        or      al, 2
        and     al, 0xFE                ; never set bit 0: it resets the machine
        out     0x92, al

        ; ---- real mode -> 32-bit protected mode ----
        cli                             ; no BIOS interrupts from now on
        lgdt    [gdt_desc]
        mov     eax, cr0
        or      eax, 1                  ; CR0.PE
        mov     cr0, eax
        jmp     0x08:pmode              ; far jump loads CS with a 32-bit code segment

        bits    32
pmode:  mov     ax, 0x10
        mov     ds, ax
        mov     es, ax
        mov     ss, ax
        mov     esp, 0x7C00
        mov     esi, msg_pmode
        call    puts32

        ; ---- identity map the first 2 MiB with one 2 MiB page, at 0x1000 ----
        mov     edi, 0x1000
        mov     ecx, 3 * 4096 / 4
        xor     eax, eax
        rep stosd
        mov     dword [0x1000], 0x2003  ; PML4[0] -> PDPT at 0x2000 (P|W)
        mov     dword [0x2000], 0x3003  ; PDPT[0] -> PD at 0x3000
        mov     dword [0x3000], 0x0083  ; PD[0]   -> 0..2 MiB (P|W|PS)
        mov     eax, 0x1000
        mov     cr3, eax
        mov     eax, cr4
        or      eax, 1 << 5             ; PAE
        mov     cr4, eax
        mov     ecx, 0xC0000080         ; EFER
        rdmsr
        or      eax, 1 << 8             ; LME
        wrmsr
        mov     eax, cr0
        or      eax, 1 << 31            ; PG -> long mode active (compatibility mode)
        mov     cr0, eax
        jmp     0x18:lmode              ; 64-bit code segment

puts32: mov     dx, COM1
.l:     lodsb
        test    al, al
        jz      .d
        out     dx, al
        jmp     .l
.d:     ret

        bits    64
lmode:  mov     ax, 0x10
        mov     ds, ax
        mov     ss, ax
        lea     rsi, [rel msg_lmode]
        mov     dx, COM1
.l:     lodsb
        test    al, al
        jz      .exit
        out     dx, al
        jmp     .l
.exit:  mov     dx, 0xF4                ; isa-debug-exit
        mov     al, 0x10
        out     dx, al
        hlt

        align   8
gdt:    dq      0                       ; 0x00 null descriptor
        dq      0x00CF9A000000FFFF      ; 0x08 32-bit code, base 0, limit 4 GiB
        dq      0x00CF92000000FFFF      ; 0x10 data, base 0, limit 4 GiB
        dq      0x00AF9A000000FFFF      ; 0x18 64-bit code (L = 1)
gdt_desc:
        dw      gdt_desc - gdt - 1      ; limit
        dd      gdt                     ; base
msg_stage2: db  "stage 2: running, sectors loaded: 0x", 0
msg_e820:   db  "  e820: base 0x", 0
msg_len:    db  " length 0x", 0
msg_type:   db  " type ", 0
msg_pmode:  db  "protected mode: 32-bit, CR0.PE = 1", 13, 10, 0
msg_lmode:  db  "long mode: 64-bit, paging on", 13, 10, 0
e820_buf:   times 24 db 0
        align   512, db 0               ; pad stage 2 to whole sectors
stage2_end:
```

```console
$ cd loader
$ nasm -f bin loader.asm -o disk.img
$ ls -l disk.img | cut -d' ' -f5
1024
$ timeout 20 qemu-system-x86_64 -m 128M -drive format=raw,file=disk.img -display none -serial stdio -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot; echo "exit status $?"
stage 1: BIOS loaded us at 0x7c00, boot drive 0x80
stage 2: running, sectors loaded: 0x0001
  e820: base 0x00000000 length 0x0009fc00 type 01
  e820: base 0x0009fc00 length 0x00000400 type 02
  e820: base 0x000f0000 length 0x00010000 type 02
  e820: base 0x00100000 length 0x07ee0000 type 01
  e820: base 0x07fe0000 length 0x00020000 type 02
  e820: base 0xfffc0000 length 0x00040000 type 02
protected mode: 32-bit, CR0.PE = 1
long mode: 64-bit, paging on
exit status 33
```

Step by step:

1. **`jmp 0:.flush`** normalizes `CS` to 0, so that `CS`-relative addressing and the `org 0x7C00` assumption hold whatever the BIOS did.
2. **INT 13h AH=42h** reads sectors by LBA (logical block address). The *Disk Address Packet* (DAP) gives the count, the destination `offset:segment` and the first LBA. The older `AH=02h` call uses cylinder/head/sector numbers and is limited to about 8 GiB.
3. **INT 15h EAX=E820h** returns one memory-map entry per call: a 64-bit base, a 64-bit length and a type (1 = usable RAM, 2 = reserved, 3 = ACPI reclaimable, 4 = ACPI NVS, 5 = bad). `EBX` carries a continuation value; it is 0 after the last entry. The map shows the PC layout of [section 1.3](#13-the-low-1-mib-of-a-pc): 639 KiB of low RAM, the EBDA at `0x9FC00`, the BIOS ROM at `0xF0000`, 127 MiB of RAM from 1 MiB, a reserved block at the top of RAM (firmware data), and the firmware flash just below 4 GiB. A kernel must never use memory that the map does not list as type 1. (Linux prints the same table at boot; compare with [section 16](#16-how-linux-boots).)
4. **A20** is enabled with the "fast A20" bit of port `0x92`. Other methods are the keyboard controller (ports `0x64`/`0x60`) and BIOS `INT 15h AX=2401h`; robust loaders try them in turn and test whether memory wraps.
5. **`lgdt`, `CR0.PE = 1`, far jump** enter protected mode. The jump loads `CS` with selector `0x08` (a 32-bit code segment) and flushes the prefetched 16-bit instructions. Interrupts stay disabled (`cli`): the real-mode IVT is meaningless now, and there is no IDT yet.
6. **Long mode** follows the same four steps as every 64-bit kernel: page tables (one 2 MiB page identity-mapping the first 2 MiB, enough for this code), `CR4.PAE`, `EFER.LME`, `CR0.PG`, then a far jump to a code segment with `L = 1`.

What `bits 16`, `bits 32` and `bits 64` do: they tell NASM how to encode the instructions that follow. They do not change the CPU's mode; the far jumps do. Encoding code for the wrong mode is a classic mistake: it does not fail at assembly time, it executes garbage.

Why not stay with BIOS calls? Once the CPU leaves real mode, the BIOS services are unusable: they are 16-bit code that expects real-mode segments and the IVT. Collect everything you need from the BIOS (memory map, video mode, disk data) *before* the switch. UEFI avoids this problem: its services are 64-bit functions you call with the normal (Microsoft) calling convention ([section 15](#15-uefi)).

---
## 7. Paging

Paging translates every **virtual address** that a program uses into a **physical address**, page by page, and attaches permissions to each page. In long mode it is mandatory. The translation is described by **page tables** in memory, which the CPU walks by itself (in hardware) when it misses in its cache of translations, the **TLB** (translation lookaside buffer).

### 7.1 The 4-level walk

With 4-level paging a virtual address has 48 meaningful bits, split into four 9-bit table indexes and a 12-bit page offset:

```text
 63        48 47      39 38      30 29      21 20      12 11           0
+------------+----------+----------+----------+----------+--------------+
| sign ext.  | PML4 idx | PDPT idx |  PD idx  |  PT idx  | page offset  |
+------------+----------+----------+----------+----------+--------------+
                  |          |          |          |
CR3 --> PML4 -----+          |          |          |       each table: 4 KiB,
        entry --> PDPT ------+          |          |       512 entries of 8 bytes
                  entry --> PD ---------+          |
                            entry --> PT ----------+
                                      entry --> 4 KiB page frame + offset
```

- `CR3` holds the physical address of the top table, the **PML4** (page map level 4).
- Each table has 512 entries of 8 bytes and fills exactly one 4 KiB page.
- Each level covers 9 bits: a PML4 entry maps 512 GiB, a PDPT entry 1 GiB, a PD entry 2 MiB, a PT entry 4 KiB.
- A PDPT or PD entry with the **PS** bit (bit 7) set maps a **1 GiB** or **2 MiB** page directly and ends the walk ("huge pages"). 2 MiB pages are always available in long mode; 1 GiB pages need CPUID `pdpe1gb`.

**Canonical addresses.** Bits 63:48 must be copies of bit 47. That leaves two halves: `0x0000000000000000`–`0x00007FFFFFFFFFFF` (the lower half, user space on Linux) and `0xFFFF800000000000`–`0xFFFFFFFFFFFFFFFF` (the upper half, the kernel). Any other address is **non-canonical**, and using it raises **#GP** (or **#SS** for stack accesses) before any page table is read: you saw this in [section 2](#2-privilege-rings-and-cpu-modes).

A small calculator for the indexes (with 5-level paging there is one more level, the PML5, using bits 56:48):

```c
// file: linux/vasplit.c
// Split virtual addresses into page-table indexes (4-level and 5-level paging).
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

static int canonical(uint64_t va, int bits) {      // bits 63..(bits-1) all equal
    int64_t s = (int64_t)(va << (64 - bits)) >> (64 - bits);
    return (uint64_t)s == va;
}

int main(int argc, char **argv) {
    for (int i = 1; i < argc; i++) {
        uint64_t va = strtoull(argv[i], 0, 16);
        printf("%#018lx  PML5=%3lu PML4=%3lu PDPT=%3lu PD=%3lu PT=%3lu offset=0x%03lx  "
               "canonical: 48-bit %s, 57-bit %s\n", va,
               (va >> 48) & 511, (va >> 39) & 511, (va >> 30) & 511, (va >> 21) & 511,
               (va >> 12) & 511, va & 0xFFF,
               canonical(va, 48) ? "yes" : "no ", canonical(va, 57) ? "yes" : "no");
    }
    return 0;
}
```

```console
$ cd linux
$ gcc -O2 -Wall vasplit.c -o vasplit
$ ./vasplit ffffffff80100000 00000000000b8000 00007fffffffe000 0000100000000000 0000800000000000 0080000000000000
0xffffffff80100000  PML5=511 PML4=511 PDPT=510 PD=  0 PT=256 offset=0x000  canonical: 48-bit yes, 57-bit yes
0x00000000000b8000  PML5=  0 PML4=  0 PDPT=  0 PD=  0 PT=184 offset=0x000  canonical: 48-bit yes, 57-bit yes
0x00007fffffffe000  PML5=  0 PML4=255 PDPT=511 PD=511 PT=510 offset=0x000  canonical: 48-bit yes, 57-bit yes
0x0000100000000000  PML5=  0 PML4= 32 PDPT=  0 PD=  0 PT=  0 offset=0x000  canonical: 48-bit yes, 57-bit yes
0x0000800000000000  PML5=  0 PML4=256 PDPT=  0 PD=  0 PT=  0 offset=0x000  canonical: 48-bit no , 57-bit yes
0x0080000000000000  PML5=128 PML4=  0 PDPT=  0 PD=  0 PT=  0 offset=0x000  canonical: 48-bit no , 57-bit yes
```

The first address, `0xffffffff80100000`, is where the kernel of [section 10](#10-a-tiny-64-bit-higher-half-kernel) is linked: PML4 entry 511, PDPT entry 510. That is the "top 2 GiB" of the address space, the area that GCC's `-mcmodel=kernel` expects.

### 7.2 Page table entries

All levels use the same 64-bit entry format, with a few level-specific bits:

| Bit(s) | Name | Meaning |
|---|---|---|
| 0 | **P** | present; if 0, the CPU ignores all other bits (the OS can use them, e.g. for swap info) and an access faults |
| 1 | **R/W** | 1 = writable |
| 2 | **U/S** | 1 = user (ring 3) may access; 0 = supervisor only |
| 3 | PWT | page-level write-through (cache policy, with PCD and PAT) |
| 4 | PCD | page-level cache disable |
| 5 | **A** | accessed: set by the CPU when the entry is used |
| 6 | **D** | dirty: set by the CPU on the first write (leaf entries only) |
| 7 | **PS** / PAT | in PDPT/PD entries: 1 = this entry maps a 1 GiB / 2 MiB page; in a PT entry: the PAT bit |
| 8 | **G** | global: not flushed from the TLB when CR3 changes (needs `CR4.PGE`; leaf entries) |
| 9–11 | — | ignored, free for the OS |
| 12 (huge pages) | PAT | the PAT bit of a 1 GiB / 2 MiB page |
| 12–51 | address | physical address of the next table or of the page (up to `MAXPHYADDR` bits) |
| 52–58 | — | ignored, free for the OS |
| 59–62 | PK | protection key (if `CR4.PKE`/`PKS` is set; leaf entries) |
| 63 | **XD / NX** | execute disable (needs `EFER.NXE`; otherwise this bit is reserved and setting it faults) |

The effective permission of a page is the **most restrictive** combination along the path: a page is writable only if R/W is set at every level, user-accessible only if U/S is set at every level, executable only if no level has NX. That is why the kernel in [section 14](#14-user-mode-syscall-and-sysret) sets the U bit on the PML4 and PDPT entries above the user page, and only the leaf entry decides.

The **A** and **D** bits are written by the CPU. You will see them in the walk of [section 10](#10-a-tiny-64-bit-higher-half-kernel): the 2 MiB entries were written as `0x83` (P, R/W, PS) and read back as `0xe3` (A and D set too), because the kernel had already used and written those pages. Operating systems use A to find pages that were not used recently (page reclaim) and D to know which pages must be written back to disk.

### 7.3 CR3, PCID and the TLB

```text
CR3 (CR4.PCIDE = 0):  bits 51:12 = PML4 physical address, bit 3 PWT, bit 4 PCD
CR3 (CR4.PCIDE = 1):  bits 51:12 = PML4 address, bits 11:0 = PCID; writing with bit 63 = 1 keeps the TLB entries
```

- Writing CR3 switches address spaces and flushes all non-global TLB entries (without PCIDs).
- **`invlpg [addr]`** removes the translation of one page. You must use it (or reload CR3) after changing or removing a present mapping; the CPU does not watch page-table memory. Adding a mapping where nothing was present does not strictly need a flush, but some CPUs may have cached the "not present" result in paging-structure caches, so OSes flush anyway when in doubt.
- **PCID** (process-context identifiers, 12 bits) tags TLB entries with an address-space number so that switching CR3 does not have to flush. Linux uses PCIDs, which also made the *Meltdown* mitigation (KPTI, two page-table sets per process) affordable. `invpcid` flushes by PCID.
- On a multi-core machine, each core has its own TLB. Changing a mapping that other cores may have cached requires a **TLB shootdown**: an inter-processor interrupt asking the other cores to `invlpg`. This is one of the expensive parts of `munmap` and `mprotect`.

### 7.4 Identity mapping and the higher half

**Identity mapping** means virtual address = physical address. It is needed at the moment paging is turned on: the instruction after `mov cr0, eax` is fetched with paging enabled, from the same address as before, so the code doing the switch must be mapped at its physical address. The loader in section 6 and the kernels in sections 9 and 10 all identity map the low memory.

A **higher-half kernel** is linked at a high virtual address (Linux: `0xffffffff80000000` + offset, i.e. the top 2 GiB), while it is *loaded* at a low physical address (1 MiB here, 16 MiB on Linux by default, randomized with KASLR). Reasons:

- user programs get the whole lower half, starting at 0, with the kernel mapped in every address space at the same place;
- `-mcmodel=kernel` lets the compiler use sign-extended 32-bit addresses for kernel symbols (short instructions), which only works in the top 2 GiB;
- a NULL pointer dereference in the kernel hits the (unmapped) user half, not kernel data.

The boot code must therefore run at its *physical* address first, build page tables that map the kernel at *both* addresses, jump to the high address, and (in a real kernel) remove the identity mapping later. The linker script of [section 10](#10-a-tiny-64-bit-higher-half-kernel) gives each section a *VMA* (virtual memory address, where it runs) and an *LMA* (load memory address, where it is loaded) to make that possible.

Linux's x86-64 layout with 4-level paging (from `Documentation/arch/x86/x86_64/mm.rst`): user space up to `0x00007fffffffffff`; a 64 TiB *direct map* of all physical memory at `0xffff888000000000`; `vmalloc`/`ioremap` space at `0xffffc90000000000`; the virtual memory map (`struct page` array) at `0xffffea0000000000`; the CPU entry area at `0xfffffe0000000000` (seen in section 5); kernel text at `0xffffffff80000000`; modules above it. With `CONFIG_RANDOMIZE_MEMORY` (KASLR for memory regions) the bases of the direct map, vmalloc space and vmemmap are randomized.

### 7.5 5-level paging (LA57)

Forty-eight bits give 256 TiB of virtual address space, which large servers outgrew. **5-level paging** adds a fifth table, the **PML5**, and makes virtual addresses **57 bits** wide (128 PiB); canonical addresses then copy bit 56 into bits 63:57. It is enabled by **`CR4.LA57`** (bit 12) and advertised by CPUID leaf 7, `ECX` bit 16. Intel CPUs have it since the Ice Lake generation, AMD CPUs since Zen 4.

The catch: `CR4.LA57` cannot be changed while long mode is active (the write raises #GP), so the boot code must choose the paging depth while paging is still off, or briefly drop back to 32-bit mode. Linux decides early at boot; the kernel used here has `CONFIG_PGTABLE_LEVELS=5` and falls back to 4 levels at run time on CPUs without LA57 (recent kernels removed the old `CONFIG_X86_5LEVEL` option and always include the support). User programs still get 47-bit addresses by default; `mmap` returns addresses above `0x00007fffffffffff` only if you pass a hint address above it.

The host CPU here has no LA57, but QEMU's TCG emulates it with `-cpu max`. This Multiboot kernel (Multiboot is explained in [section 9](#9-multiboot-letting-a-loader-do-the-16-bit-part); for now: QEMU loads it at 1 MiB and jumps to `start` in 32-bit protected mode) checks CPUID, builds a PML5 if it can, and proves that 57-bit addresses work by reading memory through an address that is non-canonical with 48 bits:

```nasm
; file: la57/la57.asm
; Multiboot 1 kernel as a flat binary (NASM -f bin, "a.out kludge" header).
; Enters long mode with 5-level paging if the CPU has LA57, else 4-level.
        org     0x100000
        bits    32
MB_FLAGS equ    1 << 16
mb_header:
        dd      0x1BADB002, MB_FLAGS, -(0x1BADB002 + MB_FLAGS)
        dd      mb_header, mb_header, load_end, bss_end, start

start:
        mov     esp, stack_top
        ; zero the page tables
        mov     edi, tables
        mov     ecx, (bss_end - tables) / 4
        xor     eax, eax
        rep stosd
        ; identity map 1 GiB: PML4[0] -> PDPT, PDPT[0] -> PD (2 MiB pages)
        mov     dword [pml4], pdpt + 3
        mov     dword [pdpt], pd + 3
        xor     ecx, ecx
.fill:  mov     eax, ecx
        shl     eax, 21
        or      eax, 0x83
        mov     [pd + ecx*8], eax
        inc     ecx
        cmp     ecx, 512
        jne     .fill

        mov     eax, 7                  ; CPUID.(EAX=7,ECX=0):ECX bit 16 = LA57
        xor     ecx, ecx
        cpuid                           ; (clobbers EBX: set the CR3 candidate after it)
        mov     ebx, pml4               ; CR3 for 4-level paging
        bt      ecx, 16
        jnc     .no57
        ; 5-level: PML5[0] and PML5[128] both point to the same PML4, so
        ; VA 0x0080000000000000 + x aliases VA x.
        mov     dword [pml5], pml4 + 3
        mov     dword [pml5 + 128*8], pml4 + 3
        mov     ebx, pml5
        mov     eax, cr4
        or      eax, 1 << 12            ; CR4.LA57: only settable while paging is OFF
        mov     cr4, eax
        mov     byte [la57_on], 1
.no57:
        mov     cr3, ebx
        mov     eax, cr4
        or      eax, 1 << 5             ; PAE
        mov     cr4, eax
        mov     ecx, 0xC0000080
        rdmsr
        or      eax, 1 << 8             ; EFER.LME
        wrmsr
        mov     eax, cr0
        or      eax, 1 << 31            ; PG
        mov     cr0, eax
        lgdt    [gdtr]
        jmp     0x08:long_mode

        bits    64
        default rel                     ; [label] means [rip + label] from here on
long_mode:
        cmp     byte [la57_on], 0
        je      .four
        lea     rsi, [msg5]
        call    puts
        mov     qword [value], 0x1234
        mov     rax, 0x0080000000000000 ; bit 55 set: non-canonical with 48-bit addresses
        mov     rdx, [rax + value]      ; read 'value' through the high alias
        cmp     rdx, 0x1234
        jne     .fail
        lea     rsi, [msg_alias]
        call    puts
        jmp     .exit
.four:  lea     rsi, [msg4]
        call    puts
.exit:  mov     dx, 0xF4
        mov     al, 0x10
        out     dx, al
.fail:  hlt
        jmp     .fail

puts:   mov     dx, 0x3F8
.l:     lodsb
        test    al, al
        jz      .r
        out     dx, al
        jmp     .l
.r:     ret

msg4:      db "4-level paging (no LA57 on this CPU)", 10, 0
msg5:      db "5-level paging: CR4.LA57 = 1, 57-bit virtual addresses", 10, 0
msg_alias: db "read 0x1234 through 0x0080000000000000 + value", 10, 0
align 8
gdt:    dq 0, 0x00AF9A000000FFFF
gdtr:   dw gdtr - gdt - 1
        dd gdt
la57_on: db 0
align 8
value:  dq 0
load_end:

        section .bss align=4096 ; (nobits: placed after load_end, not in the file)
tables:
pml5:   resb 4096
pml4:   resb 4096
pdpt:   resb 4096
pd:     resb 4096
        resb 4096
stack_top:
bss_end:
```

```console
$ cd la57
$ nasm -f bin la57.asm -o la57.bin
$ timeout 20 qemu-system-x86_64 -cpu qemu64 -kernel la57.bin -display none -serial stdio -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot; echo "exit status $?"
4-level paging (no LA57 on this CPU)
exit status 33
$ timeout 20 qemu-system-x86_64 -cpu max -kernel la57.bin -display none -serial stdio -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot; echo "exit status $?"
5-level paging: CR4.LA57 = 1, 57-bit virtual addresses
read 0x1234 through 0x0080000000000000 + value
exit status 33
```

Points to notice:

- The PML5 entry 128 points to the *same* PML4 as entry 0, so the whole low 1 GiB appears a second time at `0x0080000000000000`. Sharing page tables like this is legal and common (Linux shares kernel page tables among all processes).
- **`cpuid` overwrites `EBX`.** The first version of this program set `EBX` to the PML4 address *before* `cpuid` and then loaded `CR3` from it; it worked with `-cpu max` (where the LA57 path sets `EBX` again) and triple-faulted with `-cpu qemu64`. QEMU just exited with status 0. A register clobbered by an instruction you think of as harmless is one of the most common bare-metal bugs.
- With NASM's `-f bin`, a `section .bss` is placed after the code and is not written to the file, like the ELF `.bss`. The Multiboot header tells the loader to clear it (`bss_end`); the program also zeroes its tables itself, which is the safe habit.
- `default rel` makes NASM use RIP-relative addressing for plain `[label]` operands in 64-bit code. NASM 3 warns when you rely on the old default (absolute addressing).

### 7.6 Protection: NX, SMEP, SMAP, WP and protection keys

| Feature | Enable bit | Effect |
|---|---|---|
| **NX / XD** | `EFER.NXE` (bit 11) | page-table bit 63 makes a page non-executable (data cannot be executed; [guide 05](05-advanced-topics.md) covers W^X from user space) |
| **WP** | `CR0.WP` (bit 16) | ring 0 also respects read-only pages (needed for copy-on-write) |
| **SMEP** | `CR4.SMEP` (bit 20) | ring 0 may not *execute* user pages (stops "ret2usr" exploits) |
| **SMAP** | `CR4.SMAP` (bit 21) | ring 0 may not *access* user pages unless `EFLAGS.AC` is set; the kernel wraps `copy_from_user` in `stac` ... `clac` |
| **PKU** | `CR4.PKE` (bit 22) | 4-bit protection keys in user PTEs; the `PKRU` register (`rdpkru`/`wrpkru`, ring 3) disables access or writes per key without a system call (`pkey_mprotect(2)`) |
| **PKS** | `CR4.PKS` (bit 24) | the same for supervisor pages, through an MSR |
| **UMIP** | `CR4.UMIP` (bit 11) | `sgdt`, `sidt`, `sldt`, `smsw`, `str` become privileged |

When an access violates the page tables, the CPU raises **#PF** (vector 14), puts the faulting linear address in **CR2**, and pushes an error code:

| Bit | Name | Set when |
|---|---|---|
| 0 | P | the page was present (protection violation); clear = not present |
| 1 | W/R | the access was a write |
| 2 | U/S | the access came from ring 3 |
| 3 | RSVD | a reserved bit was set in a paging entry |
| 4 | I/D | the access was an instruction fetch (with NX or SMEP) |
| 5 | PK | protection-key violation |
| 6 | SS | shadow-stack access (CET) |
| 15 | SGX | SGX-specific violation |

You have already seen error code `0x4` (user read, not present) from Linux, and you will see `0x0` (kernel read, not present) and `0x5` (user read of a present supervisor page) from our own kernel.

### 7.7 Memory types: PAT and MTRRs

Each access also has a **memory type** that controls caching: write-back (WB, normal RAM), write-combining (WC, framebuffers), write-through (WT), write-protected (WP), uncacheable (UC, device registers). It is the combination of the **MTRRs** (memory type range registers, MSRs set by the firmware for physical ranges) and the **PAT** (page attribute table, `IA32_PAT` MSR `0x277`), indexed by the PTE bits PAT, PCD and PWT. Device registers (MMIO), like the local APIC in [section 13](#13-interrupt-controllers-and-timers), must be mapped uncacheable. QEMU does not emulate caches, so getting this wrong is invisible there and fatal on real hardware.

---

## 8. Control registers and MSRs

### 8.1 Control registers

| Register | Important bits |
|---|---|
| **CR0** | 0 **PE** protected mode; 1 MP; 2 EM (emulate x87); 3 TS (task switched, lazy FPU); 5 NE (native x87 errors); 16 **WP** write protect; 18 AM (alignment mask); 29 NW, 30 CD (caching); 31 **PG** paging |
| **CR2** | the linear address of the last page fault |
| **CR3** | page-table root and PCID (section 7.3) |
| **CR4** | 0 VME; 1 PVI; 2 TSD (`rdtsc` privileged); 3 DE; 4 PSE; 5 **PAE**; 6 MCE; 7 **PGE** global pages; 8 PCE; 9 **OSFXSR** (SSE allowed); 10 OSXMMEXCPT; 11 UMIP; 12 **LA57**; 13 VMXE; 14 SMXE; 16 FSGSBASE; 17 PCIDE; 18 **OSXSAVE**; 19 KL; 20 SMEP; 21 SMAP; 22 PKE; 23 CET; 24 PKS; 25 UINTR; 32 FRED |
| **CR8** | task priority register (TPR) of the local APIC: interrupts with a lower priority class are blocked (64-bit mode only) |
| **XCR0** | which register state `XSAVE` manages and which instructions are enabled: bit 0 x87, 1 SSE, 2 AVX, 5–7 AVX-512, 9 PKRU, ... (read with `xgetbv`, write with `xsetbv` in ring 0) |
| **DR0–DR7** | hardware breakpoints: four addresses (DR0–DR3), status (DR6), control (DR7). GDB's `hbreak` and `watch` use them |

Control registers are read and written with `mov` (only in ring 0): `mov rax, cr0`, `mov cr3, rax`. The kernel of [section 10](#10-a-tiny-64-bit-higher-half-kernel) prints `CR0=80010011`: PG, WP, ET (bit 4, always 1 on modern CPUs) and PE; `CR4=20`: only PAE. Compare with the values UEFI firmware leaves you in [section 15](#15-uefi), and with Linux (`smsw` in [section 2](#2-privilege-rings-and-cpu-modes) showed `CR0=0x80050033`: PG, AM, WP, NE, ET, MP, PE).

### 8.2 MSRs

**Model-specific registers** are 64-bit registers addressed by a 32-bit number in `ECX`: `rdmsr` reads `EDX:EAX`, `wrmsr` writes it; both need ring 0, and an unknown MSR number raises #GP. Many started as "model specific" and became *architectural* (names starting with `IA32_`):

| MSR | Number | Use |
|---|---|---|
| `IA32_TIME_STAMP_COUNTER` | `0x10` | the TSC (normally read with `rdtsc`) |
| `IA32_APIC_BASE` | `0x1B` | local APIC base address, enable bit, x2APIC enable, BSP flag |
| `IA32_FEATURE_CONTROL` | `0x3A` | lock bit and VMX enable (set by firmware) |
| `IA32_SPEC_CTRL` / `IA32_PRED_CMD` | `0x48` / `0x49` | speculation controls (IBRS, STIBP, SSBD) and the IBPB barrier |
| `IA32_BIOS_SIGN_ID` | `0x8B` | microcode revision ([section 18](#18-smm-microcode-and-other-hidden-layers)) |
| `IA32_SYSENTER_CS/ESP/EIP` | `0x174`–`0x176` | the `sysenter` entry point (32-bit) |
| `IA32_MISC_ENABLE` | `0x1A0` | fast strings, turbo disable, ... |
| `IA32_PAT` | `0x277` | page attribute table |
| `IA32_EFER` | `0xC0000080` | 0 **SCE** syscall enable; 8 **LME** long mode enable; 10 **LMA** long mode active; 11 **NXE**; 12 SVME (AMD) |
| `IA32_STAR` | `0xC0000081` | segment selectors for `syscall`/`sysret` |
| `IA32_LSTAR` | `0xC0000082` | 64-bit `syscall` entry point |
| `IA32_CSTAR` | `0xC0000083` | compatibility-mode `syscall` entry (AMD) |
| `IA32_FMASK` | `0xC0000084` | RFLAGS bits cleared on `syscall` |
| `IA32_FS_BASE` / `IA32_GS_BASE` / `IA32_KERNEL_GS_BASE` | `0xC0000100`–`0xC0000102` | segment bases (section 5.2) |
| `IA32_TSC_AUX` | `0xC0000103` | value returned in `ECX` by `rdtscp` and by `rdpid` (Linux stores the CPU number) |

On Linux, root can read MSRs through the `msr` driver (`/dev/cpu/N/msr`, read at offset = MSR number) or with `rdmsr` from msr-tools; this was not run here because it needs root. Our kernels read them directly.

### 8.3 What the CPU offers: CPUID from user space

`cpuid` is not privileged, so you can check every system-level feature from a normal program. `xgetbv` with `ECX = 0` reads XCR0 (allowed in ring 3 when `CR4.OSXSAVE` is set):

```c
// file: linux/sysfeat.c
// CPUID bits that matter to an OS, and XCR0 (readable from ring 3 with xgetbv).
#include <cpuid.h>
#include <stdint.h>
#include <stdio.h>

struct feat { const char *name; unsigned leaf, sub; char reg; int bit; };

static const struct feat feats[] = {
    { "pae",          1,          0, 'd',  6 }, { "apic",        1,          0, 'd',  9 },
    { "pge",          1,          0, 'd', 13 }, { "pat",         1,          0, 'd', 16 },
    { "pcid",         1,          0, 'c', 17 }, { "x2apic",      1,          0, 'c', 21 },
    { "tsc-deadline", 1,          0, 'c', 24 }, { "xsave",       1,          0, 'c', 26 },
    { "osxsave",      1,          0, 'c', 27 }, { "hypervisor",  1,          0, 'c', 31 },
    { "vmx",          1,          0, 'c',  5 }, { "svm",         0x80000001, 0, 'c',  2 },
    { "fsgsbase",     7,          0, 'b',  0 }, { "smep",        7,          0, 'b',  7 },
    { "invpcid",      7,          0, 'b', 10 }, { "smap",        7,          0, 'b', 20 },
    { "umip",         7,          0, 'c',  2 }, { "pku",         7,          0, 'c',  3 },
    { "la57",         7,          0, 'c', 16 }, { "cet-ss",      7,          0, 'c',  7 },
    { "cet-ibt",      7,          0, 'd', 20 }, { "fred",        7,          1, 'a', 17 },
    { "syscall",      0x80000001, 0, 'd', 11 }, { "nx",          0x80000001, 0, 'd', 20 },
    { "1g-pages",     0x80000001, 0, 'd', 26 }, { "rdtscp",      0x80000001, 0, 'd', 27 },
    { "long-mode",    0x80000001, 0, 'd', 29 },
};

int main(void) {
    unsigned a, b, c, d;
    for (unsigned i = 0; i < sizeof feats / sizeof *feats; i++) {
        const struct feat *f = &feats[i];
        __cpuid_count(f->leaf, f->sub, a, b, c, d);
        unsigned r = f->reg == 'a' ? a : f->reg == 'b' ? b : f->reg == 'c' ? c : d;
        printf("%-13s %s%s", f->name, (r >> f->bit) & 1 ? "yes" : "no ", i % 4 == 3 ? "\n" : "   ");
    }
    __cpuid(0x80000008, a, b, c, d);
    printf("\naddress sizes: %u bits physical, %u bits virtual\n", a & 0xFF, (a >> 8) & 0xFF);
    uint32_t lo, hi;
    __asm__("xgetbv" : "=a"(lo), "=d"(hi) : "c"(0));     // XCR0: which state XSAVE manages
    uint64_t xcr0 = (uint64_t)hi << 32 | lo;
    printf("XCR0 = %#lx: x87=%lu SSE=%lu AVX=%lu MPX=%lu AVX-512=%lu PKRU=%lu\n", xcr0,
           xcr0 & 1, xcr0 >> 1 & 1, xcr0 >> 2 & 1, xcr0 >> 3 & 3, xcr0 >> 5 & 7, xcr0 >> 9 & 1);
    return 0;
}
```

```console
$ cd linux
$ gcc -O2 -Wall sysfeat.c -o sysfeat
$ ./sysfeat
pae           yes   apic          yes   pge           yes   pat           yes
pcid          yes   x2apic        yes   tsc-deadline  yes   xsave         yes
osxsave       yes   hypervisor    no    vmx           yes   svm           no
fsgsbase      yes   smep          yes   invpcid       yes   smap          yes
umip          no    pku           no    la57          no    cet-ss        no
cet-ibt       no    fred          no    syscall       yes   nx            yes
1g-pages      yes   rdtscp        yes   long-mode     yes
address sizes: 39 bits physical, 48 bits virtual
XCR0 = 0x1f: x87=1 SSE=1 AVX=1 MPX=3 AVX-512=0 PKRU=0
```

This Coffee Lake CPU has VMX (Intel virtualization) but no UMIP, PKU, LA57, CET or FRED. `MAXPHYADDR` is 39 bits (512 GiB of physical address space), which limits the address field of page-table entries. XCR0 still enables the MPX state components (bits 3 and 4) although Linux removed MPX support in version 5.6. `hypervisor` (CPUID leaf 1, `ECX` bit 31) is the bit a hypervisor sets for its guests: run the same program under `qemu-x86_64 -cpu max` and it says `yes`.

---
## 9. Multiboot: letting a loader do the 16-bit part

Writing the real-mode part yourself teaches a lot, but OS projects usually delegate it to a boot loader. The **Multiboot specification** (version 0.6.96, written for GNU GRUB) defines an interface between a boot loader and a kernel: the kernel contains a small header, and the loader starts it in a defined state. QEMU's `-kernel` option implements Multiboot 1 directly, so you can boot a kernel file without making a disk image.

### 9.1 The header and the machine state

The header must be 4-byte aligned within the first 8192 bytes of the file:

| Offset | Field | Notes |
|---|---|---|
| 0 | `magic` | `0x1BADB002` |
| 4 | `flags` | bit 0: align modules on pages; bit 1: provide memory info; bit 2: provide video mode info; **bit 16: the address fields below are valid** ("a.out kludge") |
| 8 | `checksum` | `-(magic + flags)`: the three fields must add up to 0 |
| 12–28 | `header_addr`, `load_addr`, `load_end_addr`, `bss_end_addr`, `entry_addr` | physical addresses, used only with flag bit 16 |

When the loader jumps to the kernel:

- `EAX = 0x2BADB002` (this proves a Multiboot loader started you), `EBX` = physical address of the **Multiboot information** structure (flags, memory sizes, boot device, command line, modules, memory map, ...);
- 32-bit protected mode, paging off, A20 enabled, interrupts disabled;
- `CS` and the data segments are flat 4 GiB segments, but **`GDTR` may be invalid**: you must load your own GDT before reloading any segment register;
- `ESP` is undefined: set up a stack first.

### 9.2 Up to long mode

This is the shortest path from a Multiboot entry to 64-bit code: identity map 1 GiB with 2 MiB pages, the four steps, a far jump.

```asm
// file: multiboot/mb.S
// A Multiboot 1 kernel: QEMU starts it in 32-bit protected mode; it enables
// paging and long mode and prints from 64-bit code.
    .intel_syntax noprefix
    .set MB_MAGIC, 0x1BADB002
    .set MB_FLAGS, 0
    .section .multiboot, "a"
    .align 4
    .long MB_MAGIC, MB_FLAGS, -(MB_MAGIC + MB_FLAGS)   // the three must sum to 0

    .section .bss
    .align 4096                     // page tables must be 4 KiB aligned
pml4:   .skip 4096
pdpt:   .skip 4096
pd:     .skip 4096
stack:  .skip 16384
stack_top:

    .section .rodata
    .align 8
gdt64:
    .quad 0                         // 0x00: the null descriptor
    .quad 0x00AF9A000000FFFF        // 0x08: 64-bit code (L = 1)
    .quad 0x00CF92000000FFFF        // 0x10: data
gdtr:
    .word gdtr - gdt64 - 1          // limit = size - 1
    .long gdt64                     // base (32 bits are enough in protected mode)

    .text
    .code32                         // the loader enters here in 32-bit protected mode
    .global _start
_start:
    mov     esp, offset stack_top
    // Identity map the first 1 GiB with 512 x 2 MiB pages:
    // PML4[0] -> PDPT, PDPT[0] -> PD, PD[i] = i * 2 MiB | PS | RW | P
    // (QEMU's loader zeroed .bss for us: Multiboot requires it.)
    mov     eax, offset pdpt
    or      eax, 3                  // present + writable
    mov     [pml4], eax
    mov     eax, offset pd
    or      eax, 3
    mov     [pdpt], eax
    xor     ecx, ecx
1:  mov     eax, ecx
    shl     eax, 21
    or      eax, 0x83               // present + writable + PS (2 MiB page)
    mov     [pd + ecx*8], eax
    inc     ecx
    cmp     ecx, 512
    jne     1b

    mov     eax, offset pml4        // step 1: CR3 = PML4
    mov     cr3, eax
    mov     eax, cr4                // step 2: CR4.PAE = 1
    or      eax, 1 << 5
    mov     cr4, eax
    mov     ecx, 0xC0000080         // step 3: EFER.LME = 1
    rdmsr
    or      eax, 1 << 8
    wrmsr
    mov     eax, cr0                // step 4: CR0.PG = 1 -> long mode is active
    or      eax, 1 << 31
    mov     cr0, eax
    lgdt    [gdtr]
    ljmp    0x08, offset long_mode  // load a 64-bit CS: from here on, 64-bit code

    .code64
long_mode:
    mov     ax, 0x10
    mov     ds, ax
    mov     es, ax
    mov     ss, ax
    lea     rsi, [rip + msg]
2:  lodsb
    test    al, al
    jz      3f
    mov     dx, 0x3F8               // COM1 (QEMU's UART does not need initialization)
    out     dx, al
    jmp     2b
3:  mov     dx, 0xF4
    mov     al, 0x10
    out     dx, al
    hlt
msg: .asciz "Hello from 64-bit long mode\n"
```

```ld
// file: multiboot/linker.lds.S
// A linker script run through the C preprocessor first (like Linux's vmlinux.lds.S).
ENTRY(_start)
SECTIONS
{
    . = 1M;                         /* load at 1 MiB: below is BIOS, VGA and ROM space */
    .text   : { KEEP(*(.multiboot)) *(.text*) }   /* header must be in the first 8 KiB */
    .rodata : { *(.rodata*) }
    .data   : { *(.data*) }
    .bss    : { *(.bss*) *(COMMON) }
}
```

```console
$ cd multiboot
$ gcc -E -P -x c linker.lds.S -o linker.ld
$ gcc -c mb.S -o mb.o
$ ld -n -z noexecstack --no-warn-rwx-segments -T linker.ld mb.o -o mb64.elf
$ objcopy -O elf32-i386 mb64.elf mb.elf
$ file mb64.elf mb.elf
mb64.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, not stripped
mb.elf:   ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), statically linked, not stripped
$ timeout 20 qemu-system-x86_64 -kernel mb.elf -display none -serial stdio -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot; echo "exit status $?"
Hello from 64-bit long mode
exit status 33
$ timeout 20 qemu-system-x86_64 -kernel mb64.elf -display none -serial stdio -no-reboot; echo "exit status $?"
qemu-system-x86_64: Cannot load x86-64 image, give a 32bit one.
exit status 1
```

Things worth knowing:

- **QEMU refuses 64-bit ELF files** for Multiboot. The code mixes `.code32` and `.code64` in one object, which needs a 64-bit ELF object for the 64-bit relocations; the usual fix is to link as 64-bit and convert the *container* with `objcopy -O elf32-i386`. The machine code is not changed: only the ELF headers are rewritten. GRUB's Multiboot loader accepts both.
- `-n` (`--nmagic`) tells `ld` not to page-align sections in the file, which keeps the Multiboot header near the start of the file. `-z noexecstack` and `--no-warn-rwx-segments` silence two warnings that matter for user programs but not for a kernel whose single segment is readable, writable and executable.
- The linker script is written as `linker.lds.S` and run through the C preprocessor (`gcc -E -P -x c`) before `ld` sees it, the way Linux builds `vmlinux.lds` from `vmlinux.lds.S`. This lets you use `//` comments, `#include` and `#define` in linker scripts; here it also lets the file start with the same `// file:` marker as every other file in this guide.
- `ljmp 0x08, offset long_mode` is the far jump; in AT&T syntax it is `ljmp $0x08, $long_mode`. In NASM, `jmp 0x08:long_mode`.
- QEMU's serial port needs no initialization, which is why this example simply writes bytes to `0x3F8`. The kernel in the next section initializes the UART properly.

### 9.3 Multiboot 2, PVH and the a.out kludge

**Multiboot 2** (magic `0xE85250D6`, tag-based header, supports 64-bit ELF and UEFI) is what GRUB recommends today, but QEMU's `-kernel` does not implement it. QEMU 11.1 does not even recognize the header; it falls through to its other loaders:

```asm
// file: multiboot/mb2.S
// Only a Multiboot 2 header (no Multiboot 1 header): will QEMU load it?
    .section .multiboot, "a"
    .align 8
mb2_header:
    .long 0xE85250D6                            // magic
    .long 0                                     // architecture: 0 = i386 protected mode
    .long mb2_end - mb2_header                  // header length
    .long -(0xE85250D6 + 0 + (mb2_end - mb2_header))   // checksum
    .short 0, 0                                 // end tag: type 0, flags 0
    .long 8                                     //          size 8
mb2_end:
    .text
    .code32
    .global _start
_start:
    hlt
```

```console
$ cd multiboot
$ gcc -m32 -c mb2.S -o mb2.o
$ ld -m elf_i386 -n -T linker.ld mb2.o -o mb2.elf
$ timeout 20 qemu-system-x86_64 -kernel mb2.elf -display none -no-reboot; echo "exit status $?"
qemu-system-x86_64: Error loading uncompressed kernel without PVH ELF Note
exit status 1
```

The error mentions the third format QEMU's `-kernel` accepts: **PVH**, an ELF note (`XEN_ELFNOTE_PHYS32_ENTRY`) naming a 32-bit entry point, originally from Xen; Linux and FreeBSD kernels can be booted that way. To boot a Multiboot 2 kernel in QEMU, put GRUB on a disk image (`grub-mkrescue`).

The **a.out kludge** (flag bit 16) is the other way around the ELF64 problem: the header itself says where to load the file and where to jump, so the loader ignores the file format completely. The kernel in the next section uses it with a flat binary, because a higher-half kernel cannot be expressed as a 32-bit ELF file at all (its virtual addresses do not fit in 32 bits). The NASM program in [section 7.5](#75-5-level-paging-la57) used it too.

---
## 10. A tiny 64-bit higher-half kernel

The rest of the bare-metal part of this guide builds one small kernel, step by step. It boots through Multiboot (with the a.out kludge), switches to long mode, jumps to the higher half and calls C. Later sections add a GDT and TSS, an IDT with exception handlers, device access, timers and a user-mode program. Each step is a new version of `main.c` plus new files; the `Makefile` builds every `.S` and `.c` file in the directory, so adding a file is enough.

Files of the first version:

| File | Contents |
|---|---|
| `boot.S` | Multiboot header, 32-bit entry, page tables, long-mode switch, jump to the higher half |
| `linker.lds.S` | the memory layout: boot code at 1 MiB, everything else at `0xffffffff80100000` and up |
| `io.h` | inline-assembly wrappers: `in`/`out`, `rdmsr`/`wrmsr`, control registers |
| `serial.c` | a 16550 UART driver and a small `kprintf` |
| `paging.c` | a software page-table walk |
| `main.c` | `kmain`, the C entry point |
| `Makefile`, `run.sh` | build and boot |

### 10.1 The boot code

```asm
// file: kernel/boot.S
// Multiboot 1 entry (32-bit protected mode) -> 64-bit long mode -> higher half.
    .intel_syntax noprefix
    .set KV,        0xffffffff80000000      // KERNEL_VMA
    .set MB_MAGIC,  0x1BADB002
    .set MB_FLAGS,  (1 << 16)               // bit 16: "a.out kludge", addresses below are valid
    .set PRESENT,   1 << 0
    .set WRITABLE,  1 << 1
    .set USER,      1 << 2
    .set HUGE,      1 << 7                  // PS bit: 2 MiB page in a PD entry

// ---------------------------------------------------------------- header
    .section .multiboot, "a"
    .align 4
mb_header:
    .long MB_MAGIC, MB_FLAGS, -(MB_MAGIC + MB_FLAGS)
    .long mb_header                         // header_addr   (physical)
    .long _load_start                       // load_addr
    .long _load_end                         // load_end_addr
    .long _bss_end                          // bss_end_addr
    .long _start                            // entry_addr

// ---------------------------------------------------------------- 32-bit code
    .section .boot.text, "ax"
    .code32
    .global _start
_start:
    cli
    mov     esp, offset boot_stack_top
    cmp     eax, 0x2BADB002                 // did a Multiboot loader start us?
    jne     .Lno_multiboot
    mov     edi, ebx                        // keep the multiboot info pointer

    // Zero .bss (page tables live there). Physical range [_load_end, _bss_end).
    push    edi
    mov     edi, offset _load_end
    mov     ecx, offset _bss_end
    sub     ecx, edi
    shr     ecx, 2
    xor     eax, eax
    rep stosd
    pop     edi

    // Is long mode available? CPUID 0x80000001: EDX bit 29 = LM.
    mov     eax, 0x80000000
    cpuid
    cmp     eax, 0x80000001
    jb      .Lno_long_mode
    mov     eax, 0x80000001
    cpuid
    bt      edx, 29
    jnc     .Lno_long_mode

    // ---- build the page tables (all addresses physical here) ----
    // PML4[0]   -> pdpt_low   (identity map of 0..4 GiB)
    // PML4[511] -> pdpt_high  (0xffffffff80000000.. -> 0..1 GiB)
    mov     eax, offset pdpt_low - KV
    or      eax, PRESENT | WRITABLE | USER
    mov     [pml4 - KV], eax
    mov     eax, offset pdpt_high - KV
    or      eax, PRESENT | WRITABLE
    mov     [pml4 - KV + 511*8], eax

    // pdpt_low[0..3] -> pd[0..3]; pdpt_high[510] -> pd[0]
    mov     eax, offset pds - KV
    or      eax, PRESENT | WRITABLE | USER
    xor     ecx, ecx
1:  mov     [pdpt_low - KV + ecx*8], eax
    add     eax, 4096
    inc     ecx
    cmp     ecx, 4
    jne     1b
    mov     eax, offset pds - KV
    or      eax, PRESENT | WRITABLE
    mov     [pdpt_high - KV + 510*8], eax

    // 4 PDs x 512 entries x 2 MiB = 4 GiB identity map with huge pages.
    // The entries are 64-bit; for addresses < 4 GiB the high dword stays 0.
    xor     ecx, ecx
2:  mov     eax, ecx
    shl     eax, 21                         // physical address = index * 2 MiB
    or      eax, PRESENT | WRITABLE | HUGE
    mov     [pds - KV + ecx*8], eax
    inc     ecx
    cmp     ecx, 4 * 512
    jne     2b

    // ---- the four steps into long mode ----
    mov     eax, offset pml4 - KV
    mov     cr3, eax                        // 1. CR3 = physical address of the PML4
    mov     eax, cr4
    or      eax, (1 << 5)                   // 2. CR4.PAE = 1
    mov     cr4, eax
    mov     ecx, 0xC0000080                 // 3. EFER.LME = 1 (and NXE for the NX bit)
    rdmsr
    or      eax, (1 << 8) | (1 << 11)
    wrmsr
    mov     eax, cr0
    or      eax, (1 << 31) | (1 << 16)      // 4. CR0.PG = 1 (and WP: ring 0 obeys R/O pages)
    mov     cr0, eax                        //    now in compatibility mode (EFER.LMA = 1)

    lgdt    [gdt_ptr]                       // a GDT with a 64-bit code segment
    ljmp    0x08, offset long_mode_low      // load CS.L = 1: now in 64-bit mode

.Lno_multiboot:
    mov     esi, offset msg_no_mb
    jmp     .Lfail
.Lno_long_mode:
    mov     esi, offset msg_no_lm
.Lfail:                                     // print [esi] on COM1, then exit QEMU
    mov     dx, 0x3F8
3:  lodsb
    test    al, al
    jz      4f
    out     dx, al
    jmp     3b
4:  mov     dx, 0xF4
    mov     al, 0x11
    out     dx, al
    hlt
    jmp     4b

// ---------------------------------------------------------------- 64-bit, still low
    .code64
long_mode_low:
    mov     ax, 0x10
    mov     ds, ax
    mov     es, ax
    mov     ss, ax
    xor     eax, eax
    mov     fs, ax
    mov     gs, ax
    movabs  rax, offset higher_half         // an absolute 64-bit address
    jmp     rax

    .section .boot.data, "aw"
    .align 8
gdt:                                        // temporary GDT; the kernel installs its own
    .quad 0                                 // 0x00 null
    .quad 0x00AF9A000000FFFF                // 0x08 code: P, DPL0, L=1
    .quad 0x00CF92000000FFFF                // 0x10 data: P, DPL0, writable
gdt_ptr:
    .word gdt_ptr - gdt - 1
    .long gdt
msg_no_mb: .asciz "boot: not started by a Multiboot loader\n"
msg_no_lm: .asciz "boot: this CPU has no long mode\n"
    .align 16
boot_stack: .skip 1024
boot_stack_top:

// ---------------------------------------------------------------- higher half
    .text
higher_half:
    lea     rsp, [rip + kernel_stack_top]   // the stack is now a higher-half address
    mov     edi, edi                        // arg 1: multiboot info (physical, identity-mapped)
    call    kmain
5:  cli
    hlt
    jmp     5b

    .bss
    .align 4096
    .global pml4, pdpt_low, pds
pml4:       .skip 4096
pdpt_low:   .skip 4096
pdpt_high:  .skip 4096
pds:        .skip 4 * 4096
    .align 16
kernel_stack:     .skip 16384
    .global kernel_stack_top
kernel_stack_top:
```

The page tables map physical 0–4 GiB twice:

```text
virtual 0x0000000000000000 .. 0x00000000FFFFFFFF  ->  physical 0 .. 4 GiB  (PML4[0], identity, U=1 on upper levels)
virtual 0xFFFFFFFF80000000 .. 0xFFFFFFFFBFFFFFFF  ->  physical 0 .. 1 GiB  (PML4[511] -> PDPT[510])
```

The identity map is needed because the switch happens at low addresses; it also gives the kernel easy access to physical memory (the page tables themselves, the Multiboot info, the local APIC at `0xFEE00000`). Mapping 4 GiB with 2 MiB pages costs only four page directories (16 KiB).

The 32-bit code runs before paging and must use **physical** addresses, but every symbol outside `.boot` has a higher-half address. `offset pml4 - KV` subtracts the kernel's virtual base at link time. The result fits in 32 bits, so a normal 32-bit relocation works.

After `ljmp 0x08, offset long_mode_low` the CPU runs 64-bit code, still at a low address. `movabs rax, offset higher_half; jmp rax` is an *absolute* jump to the high address; a normal `jmp higher_half` would be RIP-relative and would land at the low alias, which happens to work here (both are mapped) but leaves the kernel running at the wrong addresses.

### 10.2 The linker script: VMA and LMA

```ld
// file: kernel/linker.lds.S
// Preprocessed with "gcc -E -P -x c" (like Linux's vmlinux.lds.S), then given to ld.
ENTRY(_start)
KERNEL_VMA = 0xffffffff80000000;

SECTIONS
{
    . = 1M;                          /* physical load address */
    _load_start = .;
    .boot : {                        /* runs at its physical address */
        KEEP(*(.multiboot))
        *(.boot.text)
        *(.boot.data)
    }

    . += KERNEL_VMA;                 /* everything else: higher half */
    .text ALIGN(4096) : AT(ADDR(.text) - KERNEL_VMA) {
        *(.text .text.*)
    }
    .rodata ALIGN(4096) : AT(ADDR(.rodata) - KERNEL_VMA) {
        *(.rodata .rodata.*)
        __ex_table_start = .;
        KEEP(*(__ex_table))
        __ex_table_end = .;
    }
    .data ALIGN(4096) : AT(ADDR(.data) - KERNEL_VMA) {
        *(.data .data.*)
    }
    _load_end = . - KERNEL_VMA;
    .bss ALIGN(4096) : AT(ADDR(.bss) - KERNEL_VMA) {
        *(.bss .bss.*) *(COMMON)
    }
    _bss_end = . - KERNEL_VMA;

    /DISCARD/ : { *(.comment) *(.note*) *(.eh_frame*) }
}
```

- `. += KERNEL_VMA` moves the location counter, the *virtual* address, to the higher half. `AT(ADDR(.text) - KERNEL_VMA)` sets the *load* address (LMA) of each section to its physical address. The program headers of the ELF file show both (see 10.4).
- `__ex_table_start` / `__ex_table_end` delimit the exception table used in [section 11](#11-interrupts-and-exceptions-the-idt).
- `_load_start`, `_load_end` and `_bss_end` are physical addresses for the Multiboot header (they are defined *outside* the higher-half address arithmetic or have `KERNEL_VMA` subtracted).
- `/DISCARD/` drops sections a kernel does not want (`.eh_frame` unwind tables, compiler notes).

### 10.3 Freestanding C

```c
// file: kernel/io.h
// Tiny wrappers around privileged instructions (inline asm: see guide 05).
#pragma once
#include <stdint.h>
#include <stddef.h>

static inline void outb(uint16_t port, uint8_t v) { __asm__ volatile("outb %0, %1" :: "a"(v), "Nd"(port)); }
static inline uint8_t inb(uint16_t port) { uint8_t v; __asm__ volatile("inb %1, %0" : "=a"(v) : "Nd"(port)); return v; }
static inline void outl(uint16_t port, uint32_t v) { __asm__ volatile("outl %0, %1" :: "a"(v), "Nd"(port)); }
static inline uint32_t inl(uint16_t port) { uint32_t v; __asm__ volatile("inl %1, %0" : "=a"(v) : "Nd"(port)); return v; }
static inline void io_wait(void) { outb(0x80, 0); }          // write to an unused port: ~1 us delay

static inline uint64_t rdmsr(uint32_t msr) {
    uint32_t lo, hi;
    __asm__ volatile("rdmsr" : "=a"(lo), "=d"(hi) : "c"(msr));
    return ((uint64_t)hi << 32) | lo;
}
static inline void wrmsr(uint32_t msr, uint64_t v) {
    __asm__ volatile("wrmsr" :: "c"(msr), "a"((uint32_t)v), "d"((uint32_t)(v >> 32)));
}

#define READ_CR(n) ({ uint64_t _v; __asm__ volatile("mov %%cr" #n ", %0" : "=r"(_v)); _v; })
static inline void write_cr3(uint64_t v) { __asm__ volatile("mov %0, %%cr3" :: "r"(v) : "memory"); }
static inline void invlpg(uintptr_t va) { __asm__ volatile("invlpg (%0)" :: "r"(va) : "memory"); }
static inline void sti(void) { __asm__ volatile("sti"); }
static inline void cli(void) { __asm__ volatile("cli"); }
static inline void hlt(void) { __asm__ volatile("hlt"); }

static inline void qemu_exit(uint8_t code) {   // isa-debug-exit: QEMU exits with (code << 1) | 1
    outb(0xF4, code);
    for (;;) { cli(); hlt(); }
}

#define KERNEL_VMA 0xffffffff80000000UL
#define PHYS(p)    ((uint64_t)(uintptr_t)(p) - KERNEL_VMA)   // higher-half symbol -> physical

// serial.c
void serial_init(void);
void serial_putc(char c);
void kprintf(const char *fmt, ...);
void *memset(void *d, int c, size_t n);
void *memcpy(void *d, const void *s, size_t n);
```

`READ_CR(n)` uses a GNU *statement expression* (`({ ... })`) to read any control register. `"Nd"(port)` lets the compiler use the immediate form of `in`/`out` for port numbers below 256 and `DX` otherwise. Inline assembly is explained in [guide 05](05-advanced-topics.md).

```c
// file: kernel/serial.c
// 16550 UART driver for COM1 and a minimal printf.
#include <stdarg.h>
#include "io.h"

#define COM1 0x3F8
enum { DATA = 0, IER = 1, DLL = 0, DLM = 1, FCR = 2, LCR = 3, MCR = 4, LSR = 5 };

void serial_init(void) {
    outb(COM1 + IER, 0x00);        // no UART interrupts (we poll)
    outb(COM1 + LCR, 0x80);        // DLAB = 1: the next two registers are the divisor
    outb(COM1 + DLL, 1);           // divisor 1 = 115200 baud (115200 / divisor)
    outb(COM1 + DLM, 0);
    outb(COM1 + LCR, 0x03);        // DLAB = 0, 8 data bits, no parity, 1 stop bit (8N1)
    outb(COM1 + FCR, 0xC7);        // enable and clear the FIFOs, 14-byte threshold
    outb(COM1 + MCR, 0x03);        // DTR + RTS
}

void serial_putc(char c) {
    if (c == '\n') serial_putc('\r');
    while (!(inb(COM1 + LSR) & 0x20)) { }   // LSR bit 5: transmit holding register empty
    outb(COM1 + DATA, (uint8_t)c);
}

void *memset(void *d, int c, size_t n) { uint8_t *p = d; while (n--) *p++ = (uint8_t)c; return d; }
void *memcpy(void *d, const void *s, size_t n) {
    uint8_t *p = d; const uint8_t *q = s; while (n--) *p++ = *q++; return d;
}

static void put_num(uint64_t v, unsigned base, int width, char pad, int neg) {
    char buf[24]; int i = 0;
    do { buf[i++] = "0123456789abcdef"[v % base]; v /= base; } while (v);
    if (neg) buf[i++] = '-';
    while (i < width) buf[i++] = pad;
    while (i) serial_putc(buf[--i]);
}

// Supports %s %c %d %u %x %p, an optional 0 flag, a width and the l modifier.
void kprintf(const char *fmt, ...) {
    va_list ap; va_start(ap, fmt);
    for (; *fmt; fmt++) {
        if (*fmt != '%') { serial_putc(*fmt); continue; }
        char pad = ' '; int width = 0, lng = 0;
        if (*++fmt == '0') { pad = '0'; fmt++; }
        while (*fmt >= '0' && *fmt <= '9') width = width * 10 + (*fmt++ - '0');
        while (*fmt == 'l') { lng = 1; fmt++; }
        switch (*fmt) {
        case 's': { const char *s = va_arg(ap, const char *); while (*s) serial_putc(*s++); break; }
        case 'c': serial_putc((char)va_arg(ap, int)); break;
        case 'd': { int64_t v = lng ? va_arg(ap, long) : va_arg(ap, int);
                    put_num(v < 0 ? -(uint64_t)v : (uint64_t)v, 10, width, pad, v < 0); break; }
        case 'u': put_num(lng ? va_arg(ap, unsigned long) : va_arg(ap, unsigned), 10, width, pad, 0); break;
        case 'x': put_num(lng ? va_arg(ap, unsigned long) : va_arg(ap, unsigned), 16, width, pad, 0); break;
        case 'p': serial_putc('0'); serial_putc('x');
                  put_num((uintptr_t)va_arg(ap, void *), 16, 16, '0', 0); break;
        default:  serial_putc('%'); serial_putc(*fmt); break;
        }
    }
    va_end(ap);
}
```

The 16550 UART is programmed through eight I/O ports starting at `0x3F8`. The details are in [section 12](#12-port-io-and-devices); for now note `serial_putc` waits for bit 5 of the line status register, and translates `\n` to `\r\n` for terminals.

`kprintf` handles the `l` modifier properly. In a variadic call an `int` argument occupies a 64-bit register or stack slot, but its upper 32 bits are **undefined**; reading it with `va_arg(ap, long)` would sometimes print garbage. GCC also needs `memcpy` and `memset` even in freestanding code (it may call them for structure copies and initializations), so they are defined here.

```c
// file: kernel/paging.c
#include "io.h"

// Walk the 4-level page tables by hand for one virtual address.
void page_walk(uint64_t va) {
    uint64_t *table = (uint64_t *)(READ_CR(3) & ~0xFFFUL);   // physical == identity-mapped
    static const char *lvl[] = { "PML4", "PDPT", "PD", "PT" };
    kprintf("  walk %p:", (void *)va);
    for (int i = 0; i < 4; i++) {
        unsigned idx = (va >> (39 - 9 * i)) & 0x1FF;
        uint64_t e = table[idx];
        kprintf(" %s[%u]=%lx", lvl[i], idx, e);
        if (!(e & 1)) { kprintf(" (not present)\n"); return; }
        if (i > 0 && (e & 0x80)) {              // PS bit: a 1 GiB or 2 MiB page ends the walk
            uint64_t size = 1UL << (39 - 9 * i);
            uint64_t pa = (e & 0x000FFFFFFFFFF000UL & ~(size - 1)) | (va & (size - 1));
            kprintf(" -> %s page, phys %lx\n", i == 1 ? "1 GiB" : "2 MiB", pa);
            return;
        }
        table = (uint64_t *)(e & 0x000FFFFFFFFFF000UL);
    }
    kprintf("\n");
}
```

```c
// file: kernel/main.c
// Version 1: serial output, CPU state, and a walk through the page tables.
#include "io.h"

void page_walk(uint64_t va);

struct multiboot_info { uint32_t flags, mem_lower, mem_upper, boot_device, cmdline; };

void kmain(struct multiboot_info *mbi) {
    serial_init();
    const char *cmd = (mbi->flags & 4) ? (const char *)(uintptr_t)mbi->cmdline : "";
    kprintf("kernel: running at %p, cmdline \"%s\"\n", (void *)kmain, cmd);
    kprintf("  multiboot: %u KiB low memory, %u KiB above 1 MiB\n", mbi->mem_lower, mbi->mem_upper);
    uint16_t cs;
    __asm__("mov %%cs, %0" : "=r"(cs));
    kprintf("  CS=%x (CPL %u) CR0=%lx CR3=%lx CR4=%lx EFER=%lx\n",
            cs, cs & 3, READ_CR(0), READ_CR(3), READ_CR(4), rdmsr(0xC0000080));

    kprintf("paging:\n");
    page_walk((uint64_t)kmain);                 // higher half -> PML4[511]
    page_walk(0xB8000);                         // identity map -> PML4[0]
    page_walk(0x0000100000000000);              // nothing there

    qemu_exit(0x10);                            // QEMU exit status (0x10 << 1) | 1 = 33
}
```

```make
# file: kernel/Makefile
CC      := gcc
# Kernel code: no libc, no red zone (interrupts would clobber it), no SSE
# (we never enable or save it), addresses in the top 2 GiB (-mcmodel=kernel).
CFLAGS  := -std=gnu11 -O2 -Wall -Wextra -ffreestanding -fno-pic -fno-pie \
           -mcmodel=kernel -mno-red-zone -mgeneral-regs-only \
           -fno-stack-protector -fno-asynchronous-unwind-tables -fcf-protection=none
LDFLAGS := -nostdlib -static -no-pie -z max-page-size=0x1000 -z noexecstack \
           --no-warn-rwx-segments
# Every .S and .c file in the directory (except the linker script) is part of the kernel.
OBJS    := $(patsubst %.S,%.o,$(filter-out linker.lds.S,$(wildcard *.S))) \
           $(patsubst %.c,%.o,$(wildcard *.c))

kernel.bin: kernel.elf
	objcopy -O binary $< $@

kernel.elf: $(OBJS) linker.ld
	ld $(LDFLAGS) -T linker.ld $(OBJS) -o $@

linker.ld: linker.lds.S
	$(CC) -E -P -x c $< -o $@

%.o: %.S
	$(CC) $(CFLAGS) -c $< -o $@
%.o: %.c $(wildcard *.h)
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f *.o linker.ld kernel.elf kernel.bin
```

```sh
# file: kernel/run.sh
# Boot kernel.bin in QEMU; extra arguments are passed to QEMU (e.g. -append df).
exec timeout 60 qemu-system-x86_64 -kernel kernel.bin -display none -serial stdio \
     -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot "$@"
```

The compiler flags, one by one:

| Flag | Why |
|---|---|
| `-ffreestanding` | no hosted C library; `main` is not special; built-ins like `printf` are not assumed |
| `-fno-pic -fno-pie` | absolute addresses, no GOT (there is no dynamic loader) |
| `-mcmodel=kernel` | code and data live in the top 2 GiB; addresses fit in sign-extended 32-bit immediates |
| `-mno-red-zone` | interrupts push onto the current stack; the 128-byte red zone would be overwritten |
| `-mgeneral-regs-only` | never use SSE/AVX registers (not enabled, not saved by our interrupt code) |
| `-fno-stack-protector` | the canary needs `fs:0x28` (TLS), which does not exist here |
| `-fno-asynchronous-unwind-tables` | no `.eh_frame` |
| `-fcf-protection=none` | no `endbr64` instructions (this distribution's GCC enables CET markings by default; see [guide 05](05-advanced-topics.md)) |
| `-nostdlib -static -no-pie` (ld) | no start files, no libraries, a fixed-address executable |
| `-z max-page-size=0x1000` | 4 KiB alignment in the file instead of 2 MiB (keeps the image small) |

### 10.4 Build and boot

```console
$ cd kernel
$ make
gcc -std=gnu11 -O2 -Wall -Wextra -ffreestanding -fno-pic -fno-pie -mcmodel=kernel -mno-red-zone -mgeneral-regs-only -fno-stack-protector -fno-asynchronous-unwind-tables -fcf-protection=none -c boot.S -o boot.o
gcc -std=gnu11 -O2 -Wall -Wextra -ffreestanding -fno-pic -fno-pie -mcmodel=kernel -mno-red-zone -mgeneral-regs-only -fno-stack-protector -fno-asynchronous-unwind-tables -fcf-protection=none -c main.c -o main.o
gcc -std=gnu11 -O2 -Wall -Wextra -ffreestanding -fno-pic -fno-pie -mcmodel=kernel -mno-red-zone -mgeneral-regs-only -fno-stack-protector -fno-asynchronous-unwind-tables -fcf-protection=none -c paging.c -o paging.o
gcc -std=gnu11 -O2 -Wall -Wextra -ffreestanding -fno-pic -fno-pie -mcmodel=kernel -mno-red-zone -mgeneral-regs-only -fno-stack-protector -fno-asynchronous-unwind-tables -fcf-protection=none -c serial.c -o serial.o
gcc -E -P -x c linker.lds.S -o linker.ld
ld -nostdlib -static -no-pie -z max-page-size=0x1000 -z noexecstack --no-warn-rwx-segments -T linker.ld boot.o main.o paging.o serial.o -o kernel.elf
objcopy -O binary kernel.elf kernel.bin
$ readelf -lW kernel.elf | grep -E 'Type|LOAD'
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align
  LOAD           0x001000 0x0000000000100000 0x0000000000100000 0x0005b0 0x0005b0 RWE 0x1000
  LOAD           0x002000 0xffffffff80101000 0x0000000000101000 0x000955 0x000955 R E 0x1000
  LOAD           0x003000 0xffffffff80102000 0x0000000000102000 0x0002a0 0x0002a0 R   0x1000
  LOAD           0x001000 0xffffffff80103000 0x0000000000103000 0x000000 0x00b000 RW  0x1000
$ ls -l kernel.bin | cut -d' ' -f5
8864
$ sh run.sh; echo "exit status $?"
kernel: running at 0xffffffff80101020, cmdline "kernel.bin "
  multiboot: 639 KiB low memory, 129920 KiB above 1 MiB
  CS=8 (CPL 0) CR0=80010011 CR3=103000 CR4=20 EFER=d00
paging:
  walk 0xffffffff80101020: PML4[511]=105023 PDPT[510]=106023 PD[0]=e3 -> 2 MiB page, phys 101020
  walk 0x00000000000b8000: PML4[0]=104027 PDPT[0]=106027 PD[0]=e3 -> 2 MiB page, phys b8000
  walk 0x0000100000000000: PML4[32]=0 (not present)
exit status 33
```

Reading the output:

- `kmain` runs at `0xffffffff80101020` (virtual) and the walk shows it is physical `0x101020`, exactly where the linker script put it (LMA = VMA − `KERNEL_VMA`). The program headers show the same: `VirtAddr` and `PhysAddr` differ only for the higher-half segments. The last segment has `FileSiz` 0: `.bss`, which takes no space in the file.
- `kernel.bin` is 8864 bytes: `objcopy -O binary` writes the loadable bytes from the lowest LMA (1 MiB) to the end of `.rodata`, nothing else. That is the "a.out kludge" image: the Multiboot header's `load_end_addr` (`_load_end`) is `0x1022a0` = 1 MiB + 8864.
- QEMU passes the kernel file name as the start of the command line (`"kernel.bin "`): `-append` adds to it. The Multiboot memory info says 639 KiB below 1 MiB and 129920 KiB (126.9 MiB) above, for the default 128 MiB machine.
- `EFER=d00`: `LME` (bit 8), `LMA` (bit 10, set by the CPU), `NXE` (bit 11).
- `PML4[511]=105023` points to the table at `0x105000` with flags `0x23`: P, R/W, and A (bit 5) set by the CPU during the walk. `PML4[0]=104027` also has U/S (bit 2). `PD[0]=e3`: the 2 MiB entry got A and D (bits 5 and 6) as described in [section 7.2](#72-page-table-entries).
- `0x0000100000000000` (16 TiB) is not mapped: PML4 entry 32 is empty. The next section reads from it on purpose.

---
## 11. Interrupts and exceptions: the IDT

### 11.1 Vectors

Everything that interrupts the normal flow of instructions has a **vector number** from 0 to 255:

- **exceptions** (0–31, reserved by Intel/AMD): the CPU detected a condition while executing an instruction;
- **hardware interrupts**: a device signals through an interrupt controller ([section 13](#13-interrupt-controllers-and-timers)), which delivers a vector the OS chose (32–255);
- **software interrupts**: `int n`, `int3` (vector 3), `into` (4, 32-bit only), `int1`/`icebp` (1).

| Vector | Name | Type | Error code | Cause |
|---|---|---|---|---|
| 0 | **#DE** divide error | fault | no | `div`/`idiv` by zero or quotient too large |
| 1 | #DB debug | fault/trap | no | single step (`RFLAGS.TF`), hardware breakpoints (DR0–DR7) |
| 2 | NMI | interrupt | no | non-maskable interrupt (hardware errors, watchdogs, perf counters) |
| 3 | **#BP** breakpoint | trap | no | `int3` (`0xCC`), what debuggers insert |
| 4 | #OF overflow | trap | no | `into` (not valid in 64-bit mode) |
| 5 | #BR bound range | fault | no | `bound` (not valid in 64-bit mode) |
| 6 | **#UD** invalid opcode | fault | no | undefined instruction, `ud2`, instruction not enabled (SSE with `CR4.OSFXSR = 0`) |
| 7 | #NM device not available | fault | no | FPU/SSE use with `CR0.TS = 1` (lazy FPU switching) |
| 8 | **#DF** double fault | abort | yes (0) | an exception while delivering another one (see 11.6) |
| 9 | — | — | — | coprocessor segment overrun (386 only) |
| 10 | #TS invalid TSS | fault | yes | bad TSS during a task switch / stack switch |
| 11 | #NP segment not present | fault | yes | loading a descriptor with `P = 0`, or a gate with `P = 0` |
| 12 | #SS stack fault | fault | yes | stack-segment limit or non-canonical stack address |
| 13 | **#GP** general protection | fault | yes | almost any protection violation: privileged instruction, non-canonical address, bad selector, writing reserved bits of CR4/MSRs, ... |
| 14 | **#PF** page fault | fault | yes | page not present, or access not allowed by the page tables; address in CR2 |
| 16 | #MF x87 FP error | fault | no | unmasked x87 exception |
| 17 | #AC alignment check | fault | yes (0) | misaligned access with `CR0.AM` and `RFLAGS.AC` in ring 3 |
| 18 | #MC machine check | abort | no | hardware error (memory, cache, bus) |
| 19 | #XM SIMD FP | fault | no | unmasked SSE/AVX floating-point exception |
| 20 | #VE virtualization | fault | no | EPT violations reflected to the guest |
| 21 | #CP control protection | fault | yes | CET: shadow-stack mismatch or missing `endbr64` |
| 28–30 | #HV, #VC, #SX | | | AMD SEV-SNP / SEV-ES / security exceptions |

- A **fault** is reported *before* the faulting instruction completes: the saved RIP points **at** it, so returning re-executes it (after the OS fixed the problem, e.g. loaded the page).
- A **trap** is reported *after* the instruction: the saved RIP points to the **next** one (`int3`, single-step after an instruction).
- An **abort** cannot be resumed reliably (#DF, #MC).

Linux uses the remaining vectors 32–255 for device interrupts, IPIs (inter-processor interrupts: reschedule, TLB shootdown, function calls) and the local APIC timer; vector `0x80` is the legacy 32-bit system call gate, the only gate with DPL 3 besides `int3` and `into`.

### 11.2 IDT gate descriptors

The IDT is an array of up to 256 **gate descriptors**, 16 bytes each in long mode. `lidt` loads its base and limit.

```text
 127                        96 95                                64
+-----------------------------+------------------------------------+
|          reserved           |         offset 63:32               |
+-----------------------------+------------------------------------+
 63              48 47 46 45 44 43  40 39   35 34 32 31          16 15            0
+------------------+--+-----+--+------+-------+-----+--------------+---------------+
|  offset 31:16    | P| DPL | 0| type | 0 0 0 | IST |   selector   | offset 15:0   |
+------------------+--+-----+--+------+-------+-----+--------------+---------------+
```

- **type** `0xE` = 64-bit *interrupt gate*: the CPU clears `RFLAGS.IF` on entry, so the handler starts with interrupts disabled. `0xF` = *trap gate*: `IF` is unchanged. Most kernels use interrupt gates everywhere and re-enable interrupts in software when it is safe.
- **DPL** is checked only for software interrupts (`int n`, `int3`): `CPL <= DPL` is required, otherwise #GP. Hardware interrupts and exceptions ignore it. Our kernel gives vector 3 DPL 3 so that a user program may execute `int3`, like Linux.
- **IST** (0–7): if non-zero, the CPU switches to that Interrupt Stack Table entry of the TSS, unconditionally. Used for exceptions that may happen when the current stack is unusable: #DF, NMI, #MC, #DB (Linux uses IST for all four).
- **selector**: the code segment for the handler (kernel CS).

### 11.3 What the CPU does on an interrupt

In 64-bit mode, for a gate in the IDT:

1. If the gate's IST field is non-zero, load RSP from `TSS.IST[n]`. Otherwise, if the handler runs at a more privileged level (ring 3 → ring 0), load RSP from `TSS.RSP0` and SS with a null selector. Otherwise keep the current RSP.
2. Align RSP down to 16 bytes.
3. Push **SS, RSP, RFLAGS, CS, RIP** (always all five in 64-bit mode, even without a privilege change), then the **error code** if the vector has one.
4. Clear `IF` (interrupt gate), `TF`, `NT`, `RF`; load CS:RIP from the gate.

`iretq` pops RIP, CS, RFLAGS, RSP and SS, returning to the interrupted code and its privilege level. It does **not** pop the error code: the handler must remove it first.

Because only some vectors push an error code, the usual trick is to push a dummy 0 for the others, so all handlers see the same frame:

```text
higher addresses
  SS            <- pushed by the CPU
  RSP
  RFLAGS
  CS
  RIP
  error code    <- by the CPU, or a dummy 0 by the stub
  vector        <- by the stub
  RAX ... R15   <- by isr_common
lower addresses  (RSP points here: struct trap_frame *)
```

### 11.4 The code: GDT, TSS, IDT and handlers

```c
// file: kernel/cpu.h
#pragma once
#include "io.h"

// Selectors of the final GDT (cpu.c). Order matters for syscall/sysret: see user.c.
#define KERNEL_CS 0x08
#define KERNEL_DS 0x10
#define USER_DS   (0x18 | 3)
#define USER_CS   (0x20 | 3)
#define TSS_SEL   0x28

// What isr.S pushes, from the lowest address up: our saved registers, the vector,
// the error code, then the frame the CPU pushed.
struct trap_frame {
    uint64_t r15, r14, r13, r12, r11, r10, r9, r8;
    uint64_t rbp, rdi, rsi, rdx, rcx, rbx, rax;
    uint64_t vector, error;
    uint64_t rip, cs, rflags, rsp, ss;          // pushed by the CPU
};

void gdt_init(void);
void idt_init(void);
void set_irq_handler(int vector, void (*fn)(struct trap_frame *));
void set_trap_hook(int vector, int (*fn)(struct trap_frame *));
```

```c
// file: kernel/cpu.c
// The final GDT (with user segments and a TSS) and the IDT.
#include "cpu.h"

struct __attribute__((packed)) tss {
    uint32_t reserved0;
    uint64_t rsp[3];          // stacks loaded on a privilege change to ring 0/1/2
    uint64_t reserved1;
    uint64_t ist[7];          // Interrupt Stack Table: IST1..IST7
    uint64_t reserved2;
    uint16_t reserved3, iomap_base;
};

static struct tss tss;
static uint64_t gdt[7];
static uint8_t ist1_stack[8192] __attribute__((aligned(16)));
uint8_t rsp0_stack[8192] __attribute__((aligned(16)));   // also used by syscall_entry

struct __attribute__((packed)) desc_ptr { uint16_t limit; uint64_t base; };

void gdt_init(void) {
    gdt[0] = 0;
    gdt[1] = 0x00AF9A000000FFFF;   // 0x08 kernel code: P=1 DPL=0 S=1 type=execute/read, L=1
    gdt[2] = 0x00CF92000000FFFF;   // 0x10 kernel data: P=1 DPL=0 type=read/write
    gdt[3] = 0x00CFF2000000FFFF;   // 0x18 user data:   DPL=3
    gdt[4] = 0x00AFFA000000FFFF;   // 0x20 user code:   DPL=3, L=1
    // 0x28: the TSS descriptor is 16 bytes in long mode (base is 64 bits).
    uint64_t base = (uint64_t)&tss, limit = sizeof tss - 1;
    gdt[5] = (limit & 0xFFFF) | ((base & 0xFFFFFF) << 16) | (0x89UL << 40)   // P=1, type 9 = available 64-bit TSS
           | (((limit >> 16) & 0xF) << 48) | (((base >> 24) & 0xFF) << 56);
    gdt[6] = base >> 32;

    tss.rsp[0] = (uint64_t)(rsp0_stack + sizeof rsp0_stack);  // ring 3 -> 0 switches to this stack
    tss.ist[0] = (uint64_t)(ist1_stack + sizeof ist1_stack);   // IST1, used by #DF
    tss.iomap_base = sizeof tss;                   // no I/O permission bitmap

    struct desc_ptr p = { sizeof gdt - 1, (uint64_t)gdt };
    __asm__ volatile(
        "lgdt %0\n\t"
        "mov %1, %%ds\n\t mov %1, %%es\n\t mov %1, %%ss\n\t"
        "pushq %2\n\t"                             // reload CS with a far return:
        "lea 1f(%%rip), %%rax\n\t"                 // push CS, push RIP, lretq
        "pushq %%rax\n\t"
        "lretq\n"
        "1: ltr %w3"                               // load the task register
        :: "m"(p), "r"(KERNEL_DS), "i"(KERNEL_CS), "r"(TSS_SEL) : "rax", "memory");
}

// ---------------------------------------------------------------- IDT
struct __attribute__((packed)) idt_entry {
    uint16_t offset_lo, selector;
    uint8_t  ist, type_attr;       // type_attr: P | DPL(2) | 0 | type(4)
    uint16_t offset_mid;
    uint32_t offset_hi, zero;
};
static struct idt_entry idt[256];
extern char isr_stubs[];           // isr.S: 256 stubs, 16 bytes apart

static void set_gate(int v, uint64_t addr, int dpl, int ist) {
    idt[v] = (struct idt_entry){
        .offset_lo = addr & 0xFFFF, .selector = KERNEL_CS, .ist = ist,
        .type_attr = 0x80 | (dpl << 5) | 0xE,   // P=1, type 0xE = 64-bit interrupt gate (clears IF)
        .offset_mid = (addr >> 16) & 0xFFFF, .offset_hi = addr >> 32 };
}

void idt_init(void) {
    for (int v = 0; v < 256; v++)
        set_gate(v, (uint64_t)isr_stubs + 16 * v, 0, 0);
    set_gate(3, (uint64_t)isr_stubs + 16 * 3, 3, 0);   // int3 allowed from ring 3 (DPL=3)
    set_gate(8, (uint64_t)isr_stubs + 16 * 8, 0, 1);   // #DF runs on IST1: a known-good stack
    struct desc_ptr p = { sizeof idt - 1, (uint64_t)idt };
    __asm__ volatile("lidt %0" :: "m"(p));
}
```

- The GDT has kernel code/data, user data/code (DPL 3) and a 16-byte TSS descriptor (type `9` = available 64-bit TSS). `ltr` loads the task register with the TSS selector; the CPU marks the descriptor busy (type `B`).
- `TSS.RSP0` is the stack the CPU switches to when an interrupt arrives in ring 3 ([section 14](#14-user-mode-syscall-and-sysret)); `TSS.IST[0]` is IST1, the #DF stack. An `iomap_base` beyond the TSS limit means "no I/O bitmap": ring 3 gets no port access.
- `CS` is reloaded with `lretq`: push the new selector and the return address, then a far return pops both.

```asm
// file: kernel/isr.S
// 256 interrupt entry stubs and the common save/restore path.
    .intel_syntax noprefix
    .text

// Vectors for which the CPU pushes an error code.
#define HAS_ERR(v) ((v)==8 || (v)==10 || (v)==11 || (v)==12 || (v)==13 || (v)==14 || (v)==17 || (v)==21 || (v)==29 || (v)==30)

    .global isr_stubs
    .balign 16
isr_stubs:
    .set vec, 0
    .rept 256
    .balign 16                      // stub n is at isr_stubs + 16*n
    .if !HAS_ERR(vec)
    push    0                       // fake error code: every frame has the same layout
    .endif
    push    vec
    jmp     isr_common
    .set vec, vec + 1
    .endr

isr_common:
    push    rax
    push    rbx
    push    rcx
    push    rdx
    push    rsi
    push    rdi
    push    rbp
    push    r8
    push    r9
    push    r10
    push    r11
    push    r12
    push    r13
    push    r14
    push    r15
    mov     rdi, rsp                // arg 1: struct trap_frame *
    cld                             // the ABI requires DF = 0 on function entry
    call    trap_dispatch           // 15*8 + 7*8 = 176 bytes pushed: rsp is 16-byte aligned
    pop     r15
    pop     r14
    pop     r13
    pop     r12
    pop     r11
    pop     r10
    pop     r9
    pop     r8
    pop     rbp
    pop     rdi
    pop     rsi
    pop     rdx
    pop     rcx
    pop     rbx
    pop     rax
    add     rsp, 16                 // drop vector and error code
    iretq                           // pops RIP, CS, RFLAGS, RSP, SS
```

The stubs are generated with `.rept` and a `.set` counter; `.balign 16` places stub *n* at `isr_stubs + 16*n`, so `cpu.c` can compute addresses without a table of 256 pointers. `HAS_ERR` is a C-preprocessor macro (the file is `.S`, so `gcc` runs `cpp` first) used inside the assembler's `.if`. `objdump` confirms the layout. Stub 7 pushes a dummy error code, stub 8 (#DF) does not, and the assembler fills the gaps with multi-byte `nop` instructions:

```console
$ cd kernel
$ gcc -c isr.S -o isr.o
$ objdump -d -M intel --start-address=0x70 --stop-address=0x87 isr.o | tail -n +8
      70:	6a 00                	push   0x0
      72:	6a 07                	push   0x7
      74:	e9 80 0f 00 00       	jmp    ff9 <isr_common>
      79:	0f 1f 80 00 00 00 00 	nop    DWORD PTR [rax+0x0]
      80:	6a 08                	push   0x8
      82:	e9 72 0f 00 00       	jmp    ff9 <isr_common>
```

The common path saves the 15 general-purpose registers, passes `RSP` as the `struct trap_frame *` argument, and clears the direction flag (the ABI requires `DF = 0` at every call, and the interrupted code may have set it). The comment about alignment is worth checking: the CPU aligned RSP to 16 before pushing its 5 quadwords (40 bytes); error code + vector (16) and 15 registers (120) make 176 bytes = 11 × 16, so `RSP` is 16-byte aligned at the `call`, as the ABI requires.

```c
// file: kernel/traps.c
// Exception and interrupt dispatch, with a Linux-style exception table.
#include "cpu.h"

static const char *const names[32] = {
    "#DE divide error", "#DB debug", "NMI", "#BP breakpoint", "#OF overflow",
    "#BR bound range", "#UD invalid opcode", "#NM device not available",
    "#DF double fault", "coprocessor overrun", "#TS invalid TSS", "#NP segment not present",
    "#SS stack fault", "#GP general protection", "#PF page fault", "reserved",
    "#MF x87 FP error", "#AC alignment check", "#MC machine check", "#XM SIMD FP",
    "#VE virtualization", "#CP control protection",
};

// __ex_table entries: "if instruction <insn> faults, continue at <fixup>".
struct extable { uint64_t insn, fixup; };
extern struct extable __ex_table_start[], __ex_table_end[];

static void (*irq_handlers[256])(struct trap_frame *);
static int (*trap_hooks[32])(struct trap_frame *);

void set_irq_handler(int v, void (*fn)(struct trap_frame *)) { irq_handlers[v] = fn; }
void set_trap_hook(int v, int (*fn)(struct trap_frame *)) { trap_hooks[v] = fn; }

void trap_dispatch(struct trap_frame *f) {
    uint64_t v = f->vector;
    if (v >= 32) {                                  // hardware or software interrupt
        if (irq_handlers[v]) { irq_handlers[v](f); return; }
        kprintf("unexpected interrupt %lu\n", v);
        return;
    }
    if (trap_hooks[v] && trap_hooks[v](f))          // a subsystem handled it (user.c)
        return;
    if (v == 3) {                                   // #BP is a trap: RIP is already past int3
        kprintf("  #BP breakpoint at rip=%p cs=%lx, resuming\n", (void *)f->rip, f->cs);
        return;
    }
    for (struct extable *e = __ex_table_start; e < __ex_table_end; e++) {
        if (e->insn == f->rip) {                    // a fault we expected: recover
            kprintf("  %s, error code %lx, rip=%p", names[v], f->error, (void *)f->rip);
            if (v == 14) kprintf(", cr2=%p", (void *)READ_CR(2));
            kprintf(" -> fixup\n");
            f->rip = e->fixup;
            return;
        }
    }
    kprintf("\n*** KERNEL PANIC: %s (vector %lu) error=%lx\n", v < 22 ? names[v] : "?", v, f->error);
    kprintf("    rip=%p cs=%lx rflags=%lx rsp=%p ss=%lx\n",
            (void *)f->rip, f->cs, f->rflags, (void *)f->rsp, f->ss);
    if (v == 14) kprintf("    cr2=%p\n", (void *)READ_CR(2));
    qemu_exit(0x11);
}
```

```asm
// file: kernel/fault.S
// Functions that may fault on purpose. Each risky instruction gets an
// __ex_table entry, so trap_dispatch() resumes at the fixup label instead of panicking.
    .intel_syntax noprefix
    .text

.macro EXTABLE insn, fixup
    .pushsection __ex_table, "a"
    .quad \insn, \fixup
    .popsection
.endm

// long try_div(long a, long b): a / b, or -1 if the division faults (#DE)
    .global try_div
try_div:
    mov     rax, rdi
    cqo                             // sign-extend RAX into RDX:RAX
1:  idiv    rsi                     // faults if rsi == 0 or the quotient overflows
    ret
2:  mov     rax, -1
    ret
    EXTABLE 1b, 2b

// long try_read(const long *p): *p, or -1 if the load faults (#PF or #GP)
    .global try_read
try_read:
1:  mov     rax, [rdi]
    ret
2:  mov     rax, -1
    ret
    EXTABLE 1b, 2b

// void stack_overflow(void): point RSP at unmapped memory and push.
// The #PF cannot be delivered (the CPU cannot push its frame) -> #DF.
    .global stack_overflow
stack_overflow:
    movabs  rsp, 0x0000100000000000 // 16 TiB: not mapped
    push    rax
    ud2
```

The **exception table** is the technique Linux uses for `copy_from_user`, `get_user` and the `rdmsr_safe`-style helpers: the few instructions allowed to fault are listed with a recovery address in a special section (`__ex_table`, collected by the linker script between `__ex_table_start` and `__ex_table_end`). When a fault happens, the handler searches the table for the faulting RIP; if it finds it, it changes the saved RIP to the fixup code and returns. Any other kernel fault is a panic. `.pushsection`/`.popsection` let the `EXTABLE` macro emit the table entry right next to the instruction.

```c
// file: kernel/main.c
// Version 2: + GDT/TSS, IDT, exceptions (and two ways to die: "df", "triple").
#include "cpu.h"

void page_walk(uint64_t va);
long try_div(long a, long b);
long try_read(const long *p);
void stack_overflow(void);

struct multiboot_info { uint32_t flags, mem_lower, mem_upper, boot_device, cmdline; };

static int has_word(const char *s, const char *w) {     // is w a word of s?
    for (const char *p = s; *p; p++) {
        const char *a = p, *b = w;
        while (*b && *a == *b) a++, b++;
        if (!*b && (*a == ' ' || !*a) && (p == s || p[-1] == ' ')) return 1;
    }
    return 0;
}

void kmain(struct multiboot_info *mbi) {
    serial_init();
    const char *cmd = (mbi->flags & 4) ? (const char *)(uintptr_t)mbi->cmdline : "";
    kprintf("kernel: running at %p, cmdline \"%s\"\n", (void *)kmain, cmd);

    gdt_init();
    idt_init();

    if (has_word(cmd, "triple")) {              // no usable IDT: #BP -> #GP -> #DF -> reset
        kprintf("loading an empty IDT and executing int3...\n");
        struct __attribute__((packed)) { uint16_t limit; uint64_t base; } empty = { 0, 0 };
        __asm__ volatile("lidt %0; int3" :: "m"(empty));
    }
    if (has_word(cmd, "df")) {
        kprintf("overflowing the stack...\n");
        stack_overflow();
    }

    kprintf("exceptions:\n");
    __asm__ volatile("int3");
    kprintf("  100 / 7 = %ld\n", try_div(100, 7));
    kprintf("  1 / 0 = %ld\n", try_div(1, 0));
    kprintf("  LONG_MIN / -1 = %ld\n", try_div((long)(1UL << 63), -1));
    kprintf("  read unmapped = %ld\n", try_read((const long *)0x0000100000000000));
    kprintf("  read non-canonical = %ld\n", try_read((const long *)0x0000800000000000));
    kprintf("all tests passed\n");
    qemu_exit(0x10);
}
```

```console
$ cd kernel
$ make -s
$ sh run.sh; echo "exit status $?"
kernel: running at 0xffffffff80102330, cmdline "kernel.bin "
exceptions:
  #BP breakpoint at rip=0xffffffff801023ad cs=8, resuming
  100 / 7 = 14
  #DE divide error, error code 0, rip=0xffffffff80101017 -> fixup
  1 / 0 = -1
  #DE divide error, error code 0, rip=0xffffffff80101017 -> fixup
  LONG_MIN / -1 = -1
  #PF page fault, error code 0, rip=0xffffffff80101023, cr2=0x0000100000000000 -> fixup
  read unmapped = -1
  #GP general protection, error code 0, rip=0xffffffff80101023 -> fixup
  read non-canonical = -1
all tests passed
exit status 33
```

- `int3` is a trap: the reported RIP is the instruction *after* it, so returning simply continues.
- **`LONG_MIN / -1` is a #DE too**, not only division by zero: the quotient `+2^63` does not fit in a signed 64-bit register. This is why C calls `LONG_MIN / -1` undefined behaviour, and why on Linux it kills the process with `SIGFPE`.
- The page fault reports `cr2=0x0000100000000000` and error code 0: a supervisor read of a non-present page (compare the table in [section 7.6](#76-protection-nx-smep-smap-wp-and-protection-keys)).
- The non-canonical address `0x0000800000000000` gives **#GP(0)**, not #PF, and CR2 is not updated.
- `#DE` and `#PF` are faults: the RIP they report is the `idiv` and the `mov` themselves (`try_div+5`, `try_read`), which is what the exception table needs.

### 11.5 AT&T syntax

GCC's inline assembly and `objdump`'s default use AT&T syntax: operands reversed (source first), `%` before registers, `$` before immediates, size suffixes, and `disp(base, index, scale)` for memory. The interrupt stub and an `idt` load look like this:

```asm
    pushq   $0                  # push 0
    pushq   $14                 # push 14
    jmp     isr_common
    lidt    (%rdi)              # lidt [rdi]
    movq    %cr2, %rax          # mov rax, cr2
    ljmp    $0x08, $long_mode   # ljmp 0x08, offset long_mode
    lretq                       # far return (Intel: retfq / lretq)
```

`io.h` uses AT&T inside its inline assembly (`"outb %0, %1"`) because that is GCC's default; `-masm=intel` switches it ([guide 05](05-advanced-topics.md)).

### 11.6 Double faults and the IST

If an exception happens *while the CPU is delivering another exception*, the CPU does not always simply deliver the second one. The rules (SDM vol. 3, "Interrupt 8"):

| First exception | Second exception | Result |
|---|---|---|
| benign (#DB, NMI, #BP, #UD, #NM, ...) | anything | handle both serially |
| contributory (#DE, #TS, #NP, #SS, #GP) | contributory | **#DF** |
| contributory | #PF | handle serially |
| #PF | contributory or #PF | **#DF** |
| #DF | contributory or #PF | **triple fault**: shutdown/reset |

The classic double fault is a **kernel stack overflow**: a push touches an unmapped page → #PF; to deliver the #PF the CPU pushes the exception frame onto the *same* broken stack → another #PF → #DF. If the #DF handler also used that stack, it would fault a third time and reset the machine. That is why #DF must use an **IST** stack. `stack_overflow()` in `fault.S` reproduces it:

```console
$ cd kernel
$ sh run.sh -append df; echo "exit status $?"
kernel: running at 0xffffffff80102330, cmdline "kernel.bin df"
overflowing the stack...

*** KERNEL PANIC: #DF double fault (vector 8) error=0
    rip=0xffffffff80101039 cs=8 rflags=82 rsp=0x0000100000000000 ss=10
exit status 35
```

The handler ran on IST1 and could print the state: the stack pointer `0x0000100000000000` explains everything. (The RIP saved with #DF is officially undefined; QEMU reports the `push`.) Linux prints "PANIC: double fault" in exactly this situation, and its "kernel stack guard pages" exist to turn silent stack corruption into this clean #DF.

### 11.7 Triple faults

With no usable #DF handler, the CPU gives up: a **triple fault** sends a *shutdown* cycle to the chipset, which resets the machine. To see it, the `triple` option loads an empty IDT (limit 0) and executes `int3`:

```console
$ cd kernel
$ sh run.sh -append triple -d int,cpu_reset -D int.log; echo "exit status $?"
kernel: running at 0xffffffff80102330, cmdline "kernel.bin triple"
loading an empty IDT and executing int3...
exit status 0
$ grep -E 'check_exception|Triple|^ +[0-9]+: v=' int.log | sed -E 's/ pc=.*//'
     0: v=03 e=0000 i=1 cpl=0 IP=0008:ffffffff80102495
check_exception old: 0xffffffff new 0xd
     1: v=0d e=001a i=0 cpl=0 IP=0008:ffffffff80102495
check_exception old: 0xd new 0xd
     2: v=08 e=0000 i=0 cpl=0 IP=0008:ffffffff80102495
check_exception old: 0x8 new 0xd
Triple fault
```

QEMU's `-d int,cpu_reset` log tells the whole story: the `int3` (`v=03`, `i=1` = software interrupt) finds gate 3 beyond the IDT limit, which raises **#GP with error code `0x1a`** = `(3 << 3) | 2` ("IDT entry 3"); delivering that #GP needs gate 13, also missing → #GP during #GP = #DF (`v=08`); delivering the #DF needs gate 8 → triple fault. With `-no-reboot`, QEMU exits with status 0 instead of resetting. On real hardware, an unexplained instant reboot during early boot is almost always a triple fault.

### 11.8 NMI, machine checks and FRED

- **NMI** (vector 2) cannot be masked with `cli`. It can arrive anywhere, even at the first instruction of another handler, which is why Linux gives it an IST stack and an elaborate "nested NMI" protocol. The CPU blocks further NMIs until the next `iret`.
- **#MC** (machine check) reports hardware errors through the MCA banks (MSRs); if the kernel cannot recover, it panics.
- **FRED** (*Flexible Return and Event Delivery*, Intel, 2023) replaces IDT-based delivery, the TSS stack switching and `iret`/`sysret` with new mechanisms (`ERETU`/`ERETS`, a full saved state on every event, stack levels instead of IST). Linux supports it since 6.9 (`CONFIG_X86_FRED`); CPUs with FRED appeared after the one used here, so it is not demonstrated.

---
## 12. Port I/O and devices

### 12.1 Two ways to talk to devices

x86 has two address spaces for devices:

- **I/O ports**: a separate 64 KiB space, accessed only with `in` and `out` (and the string forms `ins`/`outs`). Each access is 8, 16 or 32 bits. Port numbers below 256 can be an immediate (`out 0x80, al`); otherwise the port must be in `DX` (`out dx, al`). The data register is always `AL`/`AX`/`EAX`.
- **Memory-mapped I/O (MMIO)**: device registers appear at physical addresses (the local APIC at `0xFEE00000`, PCI device BARs, the VGA text buffer at `0xB8000`). You access them with normal `mov` instructions through a mapping that must be uncacheable, and through `volatile` pointers in C so the compiler does not merge or remove accesses.

Port I/O is the legacy interface but it is still everywhere in early boot and in virtual machines. In ring 3, `in`/`out` raise #GP unless IOPL or the TSS I/O bitmap allow them ([section 2.4](#24-the-io-privilege-level-and-other-knobs)).

```asm
    mov     dx, 0x3F8
    out     dx, al              # write AL to port 0x3F8          AT&T: outb %al, %dx
    in      al, dx              # read port 0x3F8 into AL         AT&T: inb %dx, %al
    in      eax, 0x60           # 32-bit read from port 0x60       AT&T: inl $0x60, %eax
    out     0x80, al            # the "POST code" port: a ~1 us delay on PCs
```

Common PC I/O ports:

| Port(s) | Device |
|---|---|
| `0x20`–`0x21`, `0xA0`–`0xA1` | 8259 PIC, master and slave |
| `0x40`–`0x43` | 8254 PIT (timer) |
| `0x60`, `0x64` | 8042 keyboard controller (data, status/command) |
| `0x70`–`0x71` | CMOS RAM and real-time clock (index, data; bit 7 of the index disables NMI) |
| `0x80` | POST diagnostic code (used as a delay) |
| `0x92` | "fast A20" and fast reset |
| `0x1F0`–`0x1F7`, `0x3F6` | primary ATA/IDE controller |
| `0x2F8`, `0x3E8`, `0x2E8`, **`0x3F8`** | COM2, COM3, COM4, **COM1** |
| `0x3C0`–`0x3DF` | VGA registers |
| `0x402` | QEMU/OVMF debug console (`-debugcon`) |
| `0xCF8`, `0xCFC` | PCI configuration space address and data |
| `0xF4` | QEMU `isa-debug-exit` (as configured in this guide) |

### 12.2 The 16550 UART

The serial port that all examples print to is a National Semiconductor 16550 compatible UART. Its eight registers sit at `base + 0` to `base + 7`:

| Offset | DLAB = 0, read | DLAB = 0, write | DLAB = 1 |
|---|---|---|---|
| 0 | RBR: received byte | THR: byte to send | DLL: divisor low byte |
| 1 | IER: interrupt enable | IER | DLM: divisor high byte |
| 2 | IIR: interrupt identification | FCR: FIFO control | |
| 3 | LCR: line control (data bits, parity, stop bits, **bit 7 = DLAB**) | LCR | |
| 4 | MCR: modem control (DTR, RTS, OUT2 = interrupt enable on PCs, loopback) | MCR | |
| 5 | LSR: line status (bit 0 = data ready, **bit 5 = THR empty**, bit 6 = idle) | | |
| 6 | MSR: modem status | | |
| 7 | SCR: scratch register | SCR | |

The baud rate is `115200 / divisor`. `serial_init` in [section 10](#10-a-tiny-64-bit-higher-half-kernel) sets divisor 1 (115200 baud), 8 data bits, no parity, 1 stop bit ("8N1"), enables the FIFOs, and keeps interrupts off: we poll LSR bit 5 before each byte. Linux's early console (`earlyprintk=serial` or `earlycon=uart8250,io,0x3f8`) does the same thing before its real driver is up. On QEMU none of this is needed (the emulated UART sends at any "speed"), but real hardware and some hypervisors need it, and a UART that was never initialized often prints garbage at the wrong baud rate.

### 12.3 CMOS and PCI configuration space

The **CMOS** is a 128-byte battery-backed RAM next to the real-time clock. Write a register index to port `0x70`, then read or write port `0x71`. Registers 0–9 are the clock (seconds to year, often in BCD), `0x0A`–`0x0D` status registers, `0x15`/`0x16` the base memory size in KiB.

**PCI configuration space** is 256 bytes per device function (4 KiB with PCI Express), holding the vendor and device IDs, the class code, the BARs (where the device's registers are mapped) and the interrupt routing. The legacy access method writes an address to port `0xCF8` and reads the data from `0xCFC`:

```text
0xCF8:  bit 31 = enable | bits 23:16 bus | bits 15:11 device | bits 10:8 function | bits 7:2 register
```

PCI Express adds the **ECAM** method (enhanced configuration access mechanism): the whole configuration space is memory-mapped at an address the ACPI `MCFG` table gives. Linux uses ECAM when it is available and the ports otherwise.

```c
// file: kernel/devices.c
// Port I/O examples: the CMOS and PCI configuration space.
#include "io.h"

// PCI configuration space through the legacy ports 0xCF8 (address) and 0xCFC (data).
static uint32_t pci_read(unsigned bus, unsigned dev, unsigned fn, unsigned reg) {
    outl(0xCF8, 0x80000000u | bus << 16 | dev << 11 | fn << 8 | (reg & 0xFC));
    return inl(0xCFC);
}
void pci_scan(void) {
    for (unsigned dev = 0; dev < 32; dev++)
        for (unsigned fn = 0; fn < 8; fn++) {
            uint32_t id = pci_read(0, dev, fn, 0);
            if ((id & 0xFFFF) == 0xFFFF) { if (fn == 0) break; continue; }   // no device
            uint32_t cls = pci_read(0, dev, fn, 8);
            kprintf("  pci 00:%02x.%u %04x:%04x class %02x.%02x\n", dev, fn,
                    id & 0xFFFF, id >> 16, cls >> 24, (cls >> 16) & 0xFF);
            if (fn == 0 && !(pci_read(0, dev, 0, 0xC) & 0x800000)) break;    // single-function
        }
}

uint8_t cmos_read(uint8_t reg) { outb(0x70, reg); return inb(0x71); }
```

```c
// file: kernel/main.c
// Version 3: + port I/O (CMOS, PCI).
#include "cpu.h"

void page_walk(uint64_t va);
long try_div(long a, long b);
long try_read(const long *p);
void stack_overflow(void);
uint8_t cmos_read(uint8_t reg);
void pci_scan(void);

struct multiboot_info { uint32_t flags, mem_lower, mem_upper, boot_device, cmdline; };

static int has_word(const char *s, const char *w) {     // is w a word of s?
    for (const char *p = s; *p; p++) {
        const char *a = p, *b = w;
        while (*b && *a == *b) a++, b++;
        if (!*b && (*a == ' ' || !*a) && (p == s || p[-1] == ' ')) return 1;
    }
    return 0;
}

void kmain(struct multiboot_info *mbi) {
    serial_init();
    const char *cmd = (mbi->flags & 4) ? (const char *)(uintptr_t)mbi->cmdline : "";
    kprintf("kernel: running at %p, cmdline \"%s\"\n", (void *)kmain, cmd);

    gdt_init();
    idt_init();

    if (has_word(cmd, "triple")) {              // no usable IDT: #BP -> #GP -> #DF -> reset
        kprintf("loading an empty IDT and executing int3...\n");
        struct __attribute__((packed)) { uint16_t limit; uint64_t base; } empty = { 0, 0 };
        __asm__ volatile("lidt %0; int3" :: "m"(empty));
    }
    if (has_word(cmd, "df")) {
        kprintf("overflowing the stack...\n");
        stack_overflow();
    }

    kprintf("port I/O:\n");
    kprintf("  CMOS: base memory %u KiB\n", cmos_read(0x15) | cmos_read(0x16) << 8);
    pci_scan();

    kprintf("exceptions:\n");
    __asm__ volatile("int3");
    kprintf("  100 / 7 = %ld\n", try_div(100, 7));
    kprintf("  1 / 0 = %ld\n", try_div(1, 0));
    kprintf("  LONG_MIN / -1 = %ld\n", try_div((long)(1UL << 63), -1));
    kprintf("  read unmapped = %ld\n", try_read((const long *)0x0000100000000000));
    kprintf("  read non-canonical = %ld\n", try_read((const long *)0x0000800000000000));
    kprintf("all tests passed\n");
    qemu_exit(0x10);
}
```

```console
$ cd kernel
$ make -s
$ sh run.sh | sed -n '/port I\/O/,/exceptions/p'
port I/O:
  CMOS: base memory 640 KiB
  pci 00:00.0 8086:1237 class 06.00
  pci 00:01.0 8086:7000 class 06.01
  pci 00:01.1 8086:7010 class 01.01
  pci 00:01.3 8086:7113 class 06.80
  pci 00:02.0 1234:1111 class 03.00
  pci 00:03.0 8086:100e class 02.00
exceptions:
$ sh run.sh -machine q35 | sed -n '/port I\/O/,/exceptions/p'
port I/O:
  CMOS: base memory 640 KiB
  pci 00:00.0 8086:29c0 class 06.00
  pci 00:01.0 1234:1111 class 03.00
  pci 00:02.0 8086:10d3 class 02.00
  pci 00:1f.0 8086:2918 class 06.01
  pci 00:1f.2 8086:2922 class 01.06
  pci 00:1f.3 8086:2930 class 0c.05
exceptions:
```

These are the devices of QEMU's two PC machine types, exactly what `lspci` would show inside a Linux guest:

- `pc`: 8086:1237 is the i440FX host bridge (class 06.00), 8086:7000 the PIIX3 ISA bridge (06.01), 8086:7010 its IDE controller (01.01), 8086:7113 the PIIX4 ACPI/power management function (06.80 = "other bridge"), 1234:1111 QEMU's standard VGA (03.00), 8086:100e an Intel e1000 network card (02.00).
- `q35`: 8086:29c0 the Q35 host bridge, VGA, an e1000e (8086:10d3), and the ICH9 functions at device 31 (`0x1f`): LPC bridge, AHCI SATA controller (01.06), SMBus (0c.05).

The scan skips functions 1–7 of single-function devices: bit 7 of the *header type* byte (offset `0x0E`) says whether a device has several functions. Reading a non-existent device returns all ones (`0xFFFF` vendor ID): the bus has no device to answer, and the bridge returns ones.

---
## 13. Interrupt controllers and timers

### 13.1 From a device to a vector

A device raises an **IRQ** (interrupt request) line or sends a message; an **interrupt controller** turns it into a vector number and interrupts the CPU, which looks up the vector in the IDT. The CPU accepts maskable interrupts only when `RFLAGS.IF = 1` (`sti`/`cli`). After the handler, the OS must send an **EOI** (end of interrupt) to the controller, or it will not deliver more interrupts of the same or lower priority.

Three generations of controllers coexist in every PC:

| Controller | Where | What it does |
|---|---|---|
| **8259A PIC** (two, cascaded) | chipset, I/O ports `0x20`/`0xA0` | 15 IRQ lines; the 1981 design, still emulated |
| **Local APIC** (one per core) | MMIO at `0xFEE00000` (xAPIC) or MSRs `0x800`+ (x2APIC) | receives interrupts for its core, has a timer, sends IPIs to other cores |
| **I/O APIC** | MMIO, usually `0xFEC00000` | routes the external IRQ lines (24+) to any local APIC with any vector |
| **MSI / MSI-X** | in PCI devices | the device writes a message to the local APIC's address directly, no IRQ line at all |

Modern OSes mask the PICs entirely and use the I/O APIC and MSI-X (each NVMe queue or network queue gets its own vector). The PIC remains in every tutorial because it needs only a few `out` instructions.

### 13.2 The 8259 PIC

After reset, the BIOS programs the master PIC to deliver IRQ 0–7 as **vectors 8–15**. In protected and long mode those vectors are CPU exceptions (#DF is 8, #GP is 13): a timer interrupt would look like a double fault. The first thing a kernel does with the PIC is therefore to **remap** it, by sending the four *initialization command words* again with new vector offsets. `pic_init` maps IRQ 0–7 to `0x20`–`0x27` and IRQ 8–15 to `0x28`–`0x2F`, the same as Linux.

Other PIC facts:

- The master's IRQ 2 is the cascade input from the slave; an interrupt from the slave needs an EOI to both PICs.
- The *interrupt mask register* (`OCW1`, written to the data port) masks lines individually; `0xFF` masks all.
- A **spurious interrupt** (IRQ 7 or 15) happens when a request disappears before the CPU acknowledges it. The handler must check the *in-service register* and must not send an EOI for it.

### 13.3 Timers

| Timer | Frequency | Notes |
|---|---|---|
| **8254 PIT** | 1.193182 MHz input, 16-bit divider | 3 channels; channel 0 drives IRQ 0; the classic tick source |
| **RTC** | 32.768 kHz, periodic 2 Hz–8 kHz | IRQ 8; also the wall clock |
| **HPET** | ≥ 10 MHz, 64-bit counter | MMIO; replaced the PIT in the 2000s |
| **Local APIC timer** | bus or core crystal clock / divider | per core: one-shot, periodic, or **TSC-deadline** mode |
| **TSC** | constant rate (invariant TSC) | a 64-bit counter read with `rdtsc`; not an interrupt source by itself, but the deadline for the APIC timer in TSC-deadline mode |

The PIT input clock, 1.193182 MHz, is one third of the NTSC color-burst frequency (3.579545 MHz), a reminder that the original PC reused TV crystals. A divider of 11931 gives 100.007 Hz.

Linux today uses the local APIC timer in TSC-deadline mode for its per-CPU scheduler tick and the TSC as its main clock source; the PIT and HPET are used only to calibrate the TSC and APIC timer at boot (when the CPU does not report the frequencies through CPUID leaves `0x15`/`0x16`).

### 13.4 The code

```c
// file: kernel/timer.c
// Legacy 8259 PIC + 8254 PIT, and the local APIC timer.
#include "cpu.h"

// ---- 8259A PIC: remap IRQ 0-15 to vectors 0x20-0x2F ----
#define PIC1_CMD 0x20
#define PIC1_DATA 0x21
#define PIC2_CMD 0xA0
#define PIC2_DATA 0xA1

void pic_init(void) {
    outb(PIC1_CMD, 0x11);  io_wait();   // ICW1: start initialization, expect ICW4
    outb(PIC2_CMD, 0x11);  io_wait();
    outb(PIC1_DATA, 0x20); io_wait();   // ICW2: master vector offset (IRQ0 -> 0x20)
    outb(PIC2_DATA, 0x28); io_wait();   //       slave vector offset  (IRQ8 -> 0x28)
    outb(PIC1_DATA, 0x04); io_wait();   // ICW3: slave on IRQ2 of the master
    outb(PIC2_DATA, 0x02); io_wait();   //       slave identity 2
    outb(PIC1_DATA, 0x01); io_wait();   // ICW4: 8086 mode
    outb(PIC2_DATA, 0x01); io_wait();
    outb(PIC1_DATA, 0xFE);              // mask all but IRQ0 (timer)
    outb(PIC2_DATA, 0xFF);
}
void pic_disable(void) { outb(PIC1_DATA, 0xFF); outb(PIC2_DATA, 0xFF); }
static void pic_eoi(void) { outb(PIC1_CMD, 0x20); }   // End Of Interrupt (OCW2)

// ---- 8254 PIT channel 0: 1.193182 MHz input clock ----
static volatile uint64_t pit_ticks;
static void pit_irq(struct trap_frame *f) { (void)f; pit_ticks++; pic_eoi(); }

void pit_demo(void) {
    unsigned hz = 100, divisor = 1193182 / hz;    // 11931 -> 100.007 Hz
    outb(0x43, 0x36);                   // channel 0, lobyte/hibyte, mode 3 (square wave)
    outb(0x40, divisor & 0xFF);
    outb(0x40, divisor >> 8);
    set_irq_handler(0x20, pit_irq);
    pic_init();
    sti();
    while (pit_ticks < 10) hlt();       // sleep until the next interrupt, 10 times
    cli();
    pic_disable();
    kprintf("  PIT: %lu ticks at %u Hz (vector 0x20 via the 8259 PIC)\n", pit_ticks, hz);
}

// ---- Local APIC timer ----
#define LAPIC_BASE 0xFEE00000UL                 // default physical address (identity-mapped)
#define LAPIC(reg) (*(volatile uint32_t *)(LAPIC_BASE + (reg)))
enum { APIC_ID = 0x20, APIC_VER = 0x30, APIC_EOI = 0xB0, APIC_SVR = 0xF0,
       APIC_LVT_TIMER = 0x320, APIC_TIMER_INIT = 0x380, APIC_TIMER_CUR = 0x390,
       APIC_TIMER_DIV = 0x3E0 };

static volatile uint64_t apic_ticks;
static void apic_timer_irq(struct trap_frame *f) { (void)f; apic_ticks++; LAPIC(APIC_EOI) = 0; }
static void apic_spurious(struct trap_frame *f) { (void)f; }   // no EOI for spurious

void apic_timer_demo(void) {
    uint64_t base = rdmsr(0x1B);                // IA32_APIC_BASE
    kprintf("  IA32_APIC_BASE=%lx (BSP=%lu, enabled=%lu), LAPIC id=%u version=%x\n",
            base, (base >> 8) & 1, (base >> 11) & 1, LAPIC(APIC_ID) >> 24, LAPIC(APIC_VER) & 0xFF);
    set_irq_handler(0xEF, apic_timer_irq);
    set_irq_handler(0xFF, apic_spurious);
    LAPIC(APIC_SVR) = 0x100 | 0xFF;             // bit 8: APIC software enable; spurious vector 0xFF
    LAPIC(APIC_TIMER_DIV) = 0x3;                // divide the bus clock by 16
    LAPIC(APIC_LVT_TIMER) = (1 << 17) | 0xEF;   // periodic mode, vector 0xEF
    LAPIC(APIC_TIMER_INIT) = 100000;            // start counting down
    sti();
    while (apic_ticks < 5) hlt();
    cli();
    LAPIC(APIC_LVT_TIMER) = 1 << 16;            // mask the timer
    kprintf("  LAPIC timer: %lu interrupts on vector 0xef\n", apic_ticks);
}
```

```c
// file: kernel/main.c
// Version 4: + timers (PIT through the 8259 PIC, local APIC timer).
#include "cpu.h"

void page_walk(uint64_t va);
long try_div(long a, long b);
long try_read(const long *p);
void stack_overflow(void);
uint8_t cmos_read(uint8_t reg);
void pci_scan(void);
void pit_demo(void), apic_timer_demo(void);

struct multiboot_info { uint32_t flags, mem_lower, mem_upper, boot_device, cmdline; };

static int has_word(const char *s, const char *w) {     // is w a word of s?
    for (const char *p = s; *p; p++) {
        const char *a = p, *b = w;
        while (*b && *a == *b) a++, b++;
        if (!*b && (*a == ' ' || !*a) && (p == s || p[-1] == ' ')) return 1;
    }
    return 0;
}

void kmain(struct multiboot_info *mbi) {
    serial_init();
    const char *cmd = (mbi->flags & 4) ? (const char *)(uintptr_t)mbi->cmdline : "";
    kprintf("kernel: running at %p, cmdline \"%s\"\n", (void *)kmain, cmd);

    gdt_init();
    idt_init();

    if (has_word(cmd, "triple")) {              // no usable IDT: #BP -> #GP -> #DF -> reset
        kprintf("loading an empty IDT and executing int3...\n");
        struct __attribute__((packed)) { uint16_t limit; uint64_t base; } empty = { 0, 0 };
        __asm__ volatile("lidt %0; int3" :: "m"(empty));
    }
    if (has_word(cmd, "df")) {
        kprintf("overflowing the stack...\n");
        stack_overflow();
    }

    kprintf("port I/O:\n");
    kprintf("  CMOS: base memory %u KiB\n", cmos_read(0x15) | cmos_read(0x16) << 8);
    pci_scan();

    kprintf("exceptions:\n");
    __asm__ volatile("int3");
    kprintf("  100 / 7 = %ld\n", try_div(100, 7));
    kprintf("  1 / 0 = %ld\n", try_div(1, 0));
    kprintf("  LONG_MIN / -1 = %ld\n", try_div((long)(1UL << 63), -1));
    kprintf("  read unmapped = %ld\n", try_read((const long *)0x0000100000000000));
    kprintf("  read non-canonical = %ld\n", try_read((const long *)0x0000800000000000));

    kprintf("timers:\n");
    pit_demo();
    apic_timer_demo();
    kprintf("all tests passed\n");
    qemu_exit(0x10);
}
```

```console
$ cd kernel
$ make -s
$ sh run.sh | sed -n '/timers/,$p'; echo "exit status $?"
timers:
  PIT: 10 ticks at 100 Hz (vector 0x20 via the 8259 PIC)
  IA32_APIC_BASE=fee00900 (BSP=1, enabled=1), LAPIC id=0 version=14
  LAPIC timer: 5 interrupts on vector 0xef
all tests passed
exit status 0
```

(The exit status is `sed`'s: the pipe hides QEMU's.)

- `IA32_APIC_BASE = 0xfee00900`: base `0xFEE00000`, bit 8 = this is the bootstrap processor, bit 11 = APIC globally enabled (bit 10 would enable x2APIC mode). Version `0x14` is an integrated APIC (≥ `0x10`).
- The APIC must also be *software*-enabled, with bit 8 of the **spurious interrupt vector register**; the low byte chooses the spurious vector (`0xFF` here). The timer's **LVT** (local vector table) entry chooses the vector, the mode (bit 17: periodic) and a mask bit (16).
- The APIC timer counts down from `TIMER_INIT` at the bus clock divided by 16. Its real frequency is unknown to us; a kernel would calibrate it against the PIT, the HPET or the TSC (or read it from CPUID). For a demo, counting interrupts is enough.
- **EOI**: the PIT handler writes `0x20` to the PIC command port; the APIC handler writes 0 to the APIC's EOI register. A forgotten EOI is a classic bug: you get exactly *one* interrupt.
- Linux uses vector `0xEC` (`LOCAL_TIMER_VECTOR`) for its APIC timer and `0xFF` for spurious interrupts, like this kernel. Higher vectors have higher priority: the priority class is `vector >> 4`, compared with the task priority register (CR8).

### 13.5 Finding the hardware: ACPI

The addresses used here (`0xFEE00000` for the local APIC, IRQ 0 for the PIT, `0xCF8` for PCI) are PC conventions that QEMU follows. A real kernel discovers them from the **ACPI tables** that the firmware leaves in memory: the RSDP (found by scanning `0xE0000`–`0xFFFFF` on BIOS systems, or given by UEFI in its configuration table) points to the RSDT/XSDT, which lists tables such as the **MADT** (`APIC`: the local APIC address, one entry per CPU, the I/O APICs and the IRQ overrides, for example "ISA IRQ 0 is I/O APIC input 2"), the **HPET** table, the **MCFG** (PCI Express ECAM base) and the **FADT** (power management ports, the century register of the RTC, the "no legacy PIC/8042" flags). Older systems used the Intel *MultiProcessor Specification* table instead. Parsing ACPI is mostly data-structure work and is not shown here.

### 13.6 Waiting for interrupts: `sti; hlt`

`hlt` stops the core until the next interrupt (saving power). The loop `while (ticks < 10) hlt();` runs with interrupts enabled; if the last interrupt arrives *between* the check and the `hlt`, the core sleeps until the following interrupt. With a periodic timer that only costs one tick, but in a scheduler's idle loop it can sleep forever. The fix uses a special property of `sti`: interrupts are enabled only **after the next instruction**, so

```asm
    cli
    ; ... check whether there is work; if so, sti and go do it ...
    sti
    hlt                 ; no interrupt can arrive between sti and hlt
```

makes "enable interrupts and sleep" atomic. Linux's idle loop (`native_safe_halt`) is exactly `sti; hlt`. A `mov ss` or `pop ss` also blocks interrupts for one instruction, which is why the old way of switching stacks was `mov ss, ax` followed immediately by `mov sp, ...`.

---
## 14. User mode, syscall and sysret

### 14.1 Doors into the kernel

| Mechanism | Mode | Entry | Return | Notes |
|---|---|---|---|---|
| `int n` through an IDT gate with DPL 3 | any | IDT | `iret` | slow (full interrupt delivery); `int 0x80` is Linux's 32-bit ABI |
| `sysenter` / `sysexit` | 32-bit (Intel; AMD only in legacy mode) | `IA32_SYSENTER_*` MSRs | `sysexit` | the fast 32-bit path, used by the vDSO for 32-bit programs |
| **`syscall` / `sysret`** | 64-bit (and compatibility mode on AMD) | `IA32_LSTAR` | `sysret` | the 64-bit Linux ABI; designed by AMD |
| exceptions and interrupts | any | IDT | `iret` | involuntary entries |
| vDSO | — | — | — | not an entry at all: `clock_gettime` and friends run in user space with kernel-provided data |

### 14.2 What `syscall` and `sysret` do

`syscall` is fast because it does almost nothing:

```text
RCX    <- RIP (the next instruction)          the user's RCX and R11 are lost: that is why
R11    <- RFLAGS                              the Linux ABI clobbers them
RFLAGS <- RFLAGS & ~IA32_FMASK                 typically clears IF, DF, TF, AC
CS     <- IA32_STAR[47:32]       (CPL = 0)    flat descriptors are assumed; the GDT is not read
SS     <- IA32_STAR[47:32] + 8
RIP    <- IA32_LSTAR
```

It does **not** change RSP, does not save anything on a stack, and does not touch `GS`. `sysret` (with a REX.W prefix, `sysretq`, for a 64-bit return) does the reverse:

```text
RIP    <- RCX
RFLAGS <- R11 (with some bits forced)
CS     <- IA32_STAR[63:48] + 16, RPL 3        64-bit user code
SS     <- IA32_STAR[63:48] + 8,  RPL 3        user data
```

This fixed arithmetic dictates the GDT layout: with a base of `0x10`, user **data** must be at `0x18` and user **code** at `0x20`, the order this kernel uses. Linux sets the base to `0x20` (entry 4, its 32-bit user code): `sysretq` then loads CS = `0x30 | 3 = 0x33` and SS = `0x28 | 3 = 0x2b`, the selectors you saw in [section 5](#5-segmentation-and-the-gdt), and a 32-bit `sysretl` would load the base itself, `0x23`. The `syscall` must be enabled with `EFER.SCE`, or it raises #UD.

Since `syscall` leaves RSP pointing to the *user* stack, the entry code must switch stacks before it can push anything, without using any register it has not saved first. On a multi-core machine each CPU needs its own kernel stack, so Linux begins with **`swapgs`**, which exchanges `GS_BASE` with `IA32_KERNEL_GS_BASE`, making `gs:` point to per-CPU data where the user RSP can be stored and the kernel RSP found:

```asm
entry_SYSCALL_64:                      # simplified from arch/x86/entry/entry_64.S
    swapgs
    mov     gs:[cpu_tss_rw + TSS_sp2], rsp      # save the user RSP in a per-CPU slot
    mov     rsp, gs:[pcpu_hot + top_of_stack]   # load this CPU's kernel stack
    ...                                         # (switch CR3 if KPTI is on, push pt_regs, call do_syscall_64)
```

Our single-CPU kernel uses plain global variables instead.

Two famous `sysret` problems:

- **Non-canonical RCX.** If RCX is non-canonical, Intel CPUs raise the #GP *in ring 0*, after loading the user's RSP: the #GP handler then runs on a user-controlled stack. This was CVE-2012-0217, which affected FreeBSD, NetBSD, Xen and Windows. Linux checks RCX (and a few other conditions) and returns through the slower `iret` path when in doubt.
- **Interrupts and NMIs** between `swapgs` and the stack switch see a strange state; this is why `IA32_FMASK` clears IF, and why NMI handlers must check whether `GS` was already swapped.

### 14.3 Entering ring 3 for the first time

There is no "go to user mode" instruction. The kernel builds the stack frame that an interrupt from ring 3 *would* have pushed (SS, RSP, RFLAGS, CS, RIP) and executes `iretq`. The CPL changes to the RPL of the new CS. After that, ring 3 returns to ring 0 through `syscall`, `int`, exceptions and interrupts: the CPU takes the kernel stack from `TSS.RSP0` for interrupts and exceptions, and from wherever the `syscall` entry code finds it.

### 14.4 The code

`entry.S` has three parts: `enter_user` (save the kernel context, build the `iretq` frame, clear all registers so no kernel data leaks to user space, `iretq`), `exit_to_kernel` (throw away the user context and return from `enter_user`, used for `exit` and for killing a faulting program), and `syscall_entry`. The user program itself is position-independent code in `.rodata`; the kernel copies it to `0x400000` and marks that 2 MiB page as user-accessible.

```asm
// file: kernel/entry.S
// Entering ring 3 with iretq, the syscall entry point, and a tiny user program.
    .intel_syntax noprefix
    .set USER_CS, 0x23
    .set USER_DS, 0x1b
    .text

// long enter_user(uint64_t entry, uint64_t user_rsp, long arg)
// Returns when the user program calls exit or faults (see exit_to_kernel).
    .global enter_user
enter_user:
    push    rbx                         // save the callee-saved registers ...
    push    rbp
    push    r12
    push    r13
    push    r14
    push    r15
    mov     [rip + kernel_ctx_rsp], rsp // ... and the stack pointer
    push    USER_DS                     // SS     the frame that iretq pops
    push    rsi                         // RSP
    push    0x202                       // RFLAGS (IF = 1, bit 1 is always 1)
    push    USER_CS                     // CS: RPL 3 -> privilege change to ring 3
    push    rdi                         // RIP
    mov     rdi, rdx                    // the user program's argument
    xor     eax, eax                    // do not leak kernel register values to user space
    xor     ebx, ebx
    xor     ecx, ecx
    xor     edx, edx
    xor     esi, esi
    xor     ebp, ebp
    xor     r8d, r8d
    xor     r9d, r9d
    xor     r10d, r10d
    xor     r11d, r11d
    xor     r12d, r12d
    xor     r13d, r13d
    xor     r14d, r14d
    xor     r15d, r15d
    iretq

// noreturn void exit_to_kernel(long code): back to enter_user's caller.
    .global exit_to_kernel
exit_to_kernel:
    mov     rsp, [rip + kernel_ctx_rsp]
    mov     rax, rdi
    pop     r15
    pop     r14
    pop     r13
    pop     r12
    pop     rbp
    pop     rbx
    ret

// syscall: RCX = user RIP, R11 = user RFLAGS, RSP is still the USER stack.
    .global syscall_entry
syscall_entry:
    mov     [rip + user_rsp], rsp       // single CPU: a global is enough (Linux uses swapgs + per-CPU data)
    lea     rsp, [rip + rsp0_stack + 8192]
    push    rcx
    push    r11
    push    rdi
    push    rsi
    push    rdx
    push    r8
    push    r9
    push    r10
    mov     rcx, rax                    // 4th C argument: the syscall number
    call    syscall_dispatch            // long syscall_dispatch(a1, a2, a3, nr)
    pop     r10
    pop     r9
    pop     r8
    pop     rdx
    pop     rsi
    pop     rdi
    pop     r11
    pop     rcx
    mov     rsp, [rip + user_rsp]
    sysretq                             // RIP = RCX, RFLAGS = R11, CS/SS from STAR, CPL = 3

    .bss
kernel_ctx_rsp: .quad 0
user_rsp:       .quad 0

// ---------------------------------------------------------------- the user program
// Position-independent; the kernel copies it to 0x400000. RDI = which test.
    .section .rodata
    .global user_prog, user_prog_end
user_prog:
    mov     r12, rdi
    mov     eax, 1                      // write(1, msg, len) -- Linux numbers, our kernel
    mov     edi, 1
    lea     rsi, [rip + umsg]
    mov     edx, umsg_end - umsg
    syscall
    cmp     r12, 1
    je      .Lpriv
    cmp     r12, 2
    je      .Lkread
    cmp     r12, 3
    je      .Lint3
    cmp     r12, 4
    je      .Lint13
    mov     rdi, cs                     // exit(CPL): the low 2 bits of CS are the CPL
    and     edi, 3
    mov     eax, 60
    syscall
    ud2                                 // not reached
.Lpriv:
    cli                                 // privileged: #GP(0) in ring 3
.Lkread:
    movabs  rax, 0xffffffff80100000     // kernel memory: present, but supervisor-only
    mov     rax, [rax]                  // #PF with the U bit set in the error code
.Lint3:
    int3                                // allowed: IDT gate 3 has DPL 3
    mov     edi, 42
    mov     eax, 60
    syscall
.Lint13:
    int     13                          // gate 13 has DPL 0: #GP, error code = (13 << 3) | 2
umsg:   .ascii "  hello from ring 3 via syscall\n"
umsg_end:
user_prog_end:
```

```c
// file: kernel/user.c
// syscall/sysret setup, two system calls, and killing a faulting user program.
#include "cpu.h"

enum { MSR_EFER = 0xC0000080, MSR_STAR = 0xC0000081, MSR_LSTAR = 0xC0000082, MSR_FMASK = 0xC0000084 };
#define USER_BASE 0x400000UL                     // one 2 MiB page for user code + stack

extern char syscall_entry[], user_prog[], user_prog_end[];
extern uint64_t pds[];                           // boot.S: the 4 page directories
long enter_user(uint64_t entry, uint64_t rsp, long arg);
__attribute__((noreturn)) void exit_to_kernel(long code);

long syscall_dispatch(long a1, long a2, long a3, long nr) {
    switch (nr) {
    case 1:                                      // write(fd, buf, len)
        // A real kernel must check that [a2, a2+a3) is user memory (access_ok)!
        for (long i = 0; i < a3; i++) serial_putc(((const char *)a2)[i]);
        return a3;
    case 60:                                     // exit(code)
        exit_to_kernel(a1);
    }
    return -38;                                  // -ENOSYS
}

static int user_fault(struct trap_frame *f) {
    if ((f->cs & 3) != 3) return 0;              // kernel fault: not ours
    kprintf("  user fault: vector %lu error %lx at rip=%p -> killed\n",
            f->vector, f->error, (void *)f->rip);
    exit_to_kernel(-(long)f->vector);
}

void user_init(void) {
    wrmsr(MSR_EFER, rdmsr(MSR_EFER) | 1);        // EFER.SCE: enable syscall/sysret
    // STAR[47:32]: syscall CS = 0x08, SS = 0x08+8 = 0x10
    // STAR[63:48]: sysret base 0x10 -> 64-bit CS = 0x10+16 = 0x20|3, SS = 0x10+8 = 0x18|3
    wrmsr(MSR_STAR, (0x10UL << 48) | (0x08UL << 32));
    wrmsr(MSR_LSTAR, (uint64_t)syscall_entry);
    wrmsr(MSR_FMASK, 0x200 | 0x400 | 0x100);     // clear IF, DF and TF on entry
    pds[USER_BASE >> 21] |= 1 << 2;              // set the U/S bit of the 2 MiB page at 4 MiB
    invlpg(USER_BASE);
    memcpy((void *)USER_BASE, user_prog, user_prog_end - user_prog);
    set_trap_hook(13, user_fault);
    set_trap_hook(14, user_fault);
    set_trap_hook(6, user_fault);
}

void user_demo(void) {
    user_init();
    for (long test = 0; test < 5; test++) {
        long r = enter_user(USER_BASE, USER_BASE + 0x200000, test);
        kprintf("  user program %ld returned %ld\n", test, r);
    }
}
```

```c
// file: kernel/main.c
// Version 5 (final): + user mode and system calls.
#include "cpu.h"

void page_walk(uint64_t va);
long try_div(long a, long b);
long try_read(const long *p);
void stack_overflow(void);
uint8_t cmos_read(uint8_t reg);
void pci_scan(void);
void pit_demo(void), apic_timer_demo(void);
void user_demo(void);

struct multiboot_info { uint32_t flags, mem_lower, mem_upper, boot_device, cmdline; };

static int has_word(const char *s, const char *w) {     // is w a word of s?
    for (const char *p = s; *p; p++) {
        const char *a = p, *b = w;
        while (*b && *a == *b) a++, b++;
        if (!*b && (*a == ' ' || !*a) && (p == s || p[-1] == ' ')) return 1;
    }
    return 0;
}

void kmain(struct multiboot_info *mbi) {
    serial_init();
    const char *cmd = (mbi->flags & 4) ? (const char *)(uintptr_t)mbi->cmdline : "";
    kprintf("kernel: running at %p, cmdline \"%s\"\n", (void *)kmain, cmd);

    gdt_init();
    idt_init();

    if (has_word(cmd, "triple")) {              // no usable IDT: #BP -> #GP -> #DF -> reset
        kprintf("loading an empty IDT and executing int3...\n");
        struct __attribute__((packed)) { uint16_t limit; uint64_t base; } empty = { 0, 0 };
        __asm__ volatile("lidt %0; int3" :: "m"(empty));
    }
    if (has_word(cmd, "df")) {
        kprintf("overflowing the stack...\n");
        stack_overflow();
    }

    kprintf("port I/O:\n");
    kprintf("  CMOS: base memory %u KiB\n", cmos_read(0x15) | cmos_read(0x16) << 8);
    pci_scan();

    kprintf("exceptions:\n");
    __asm__ volatile("int3");
    kprintf("  100 / 7 = %ld\n", try_div(100, 7));
    kprintf("  1 / 0 = %ld\n", try_div(1, 0));
    kprintf("  LONG_MIN / -1 = %ld\n", try_div((long)(1UL << 63), -1));
    kprintf("  read unmapped = %ld\n", try_read((const long *)0x0000100000000000));
    kprintf("  read non-canonical = %ld\n", try_read((const long *)0x0000800000000000));

    kprintf("timers:\n");
    pit_demo();
    apic_timer_demo();

    kprintf("user mode:\n");
    user_demo();
    kprintf("all tests passed\n");
    qemu_exit(0x10);
}
```

```console
$ cd kernel
$ make -s
$ sh run.sh | sed -n '/user mode/,$p'
user mode:
  hello from ring 3 via syscall
  user program 0 returned 3
  hello from ring 3 via syscall
  user fault: vector 13 error 0 at rip=0x0000000000400041 -> killed
  user program 1 returned -13
  hello from ring 3 via syscall
  user fault: vector 14 error 5 at rip=0x000000000040004c -> killed
  user program 2 returned -14
  hello from ring 3 via syscall
  #BP breakpoint at rip=0x0000000000400050 cs=23, resuming
  user program 3 returned 42
  hello from ring 3 via syscall
  user fault: vector 13 error 6a at rip=0x000000000040005c -> killed
  user program 4 returned -13
all tests passed
$ objdump -D -M intel -j .rodata --start-address=0xffffffff80104041 --stop-address=0xffffffff8010405e kernel.elf | tail -n +8
ffffffff80104041:	fa                   	cli
ffffffff80104042:	48 b8 00 00 10 80 ff 	movabs rax,0xffffffff80100000
ffffffff80104049:	ff ff ff 
ffffffff8010404c:	48 8b 00             	mov    rax,QWORD PTR [rax]
ffffffff8010404f:	cc                   	int3
ffffffff80104050:	bf 2a 00 00 00       	mov    edi,0x2a
ffffffff80104055:	b8 3c 00 00 00       	mov    eax,0x3c
ffffffff8010405a:	0f 05                	syscall
ffffffff8010405c:	cd 0d                	int    0xd
```

Each test, matched with the disassembly of the user program (it starts at `user_prog`, offset 0 = address `0x400000` once copied):

0. `write` through `syscall`, then `exit(CPL)`: the program reads its own `CS` (`0x23`) and returns `0x23 & 3 = 3`. It really ran in ring 3.
1. `cli` at offset `0x41` → **#GP(0)** in ring 3. `user_fault` sees `CS & 3 == 3` and kills the program instead of panicking.
2. A read of `0xffffffff80100000` at offset `0x4c` → **#PF with error code 5**: P = 1 (the page exists: it is the kernel), U/S = 1 (a user access). The supervisor-only page protects the kernel even though it is mapped in the same address space.
3. `int3` is allowed from ring 3 because gate 3 has DPL 3; the handler prints `cs=23` and the program continues with `exit(42)`. The reported RIP `0x400050` is *after* the `int3` (a trap).
4. `int 13` from ring 3 → #GP with error code `0x6a` = `(13 << 3) | 2`, the same as under Linux in [section 2](#2-privilege-rings-and-cpu-modes). Our IDT behaves like Linux's because the rule is the CPU's.

The syscall handler trusts the user's pointer. A real kernel checks that `[buf, buf + len)` is entirely in user space (`access_ok`), and copies with the exception-table-protected `copy_from_user` from [section 11](#11-interrupts-and-exceptions-the-idt), with SMAP's `stac`/`clac` around it. Without the check, `write(1, kernel_address, n)` would print kernel memory: the user program cannot read `0xffffffff80100000` itself (test 2), but it could ask the kernel to read it.

---
## 15. UEFI

### 15.1 What UEFI gives you

The **Unified Extensible Firmware Interface** replaced the BIOS on PCs during the 2010s. For a boot loader or OS the differences are large:

| | Legacy BIOS | UEFI |
|---|---|---|
| CPU state at hand-off | 16-bit real mode, no paging | **64-bit long mode**, paging on with an identity map, interrupts on (timer only), one CPU |
| What is loaded | 512 bytes from sector 0 to `0x7C00` | a **PE/COFF executable** from a FAT file system (the *EFI System Partition*, ESP) |
| Default file | — | `\EFI\BOOT\BOOTX64.EFI` (removable media path), or a path in a `Boot####` variable |
| Services | `int 0x10`, `int 0x13`, `int 0x15` | function pointers in tables: **Boot Services** (memory, protocols, events, loading images) and **Runtime Services** (variables, time, reset) |
| Calling convention | registers, per interrupt | the **Microsoft x64 ABI** (args in RCX, RDX, R8, R9; 32 bytes of shadow space; see [guide 03](03-functions-abi-and-os.md)) |
| Console | `int 0x10` text | `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` (UTF-16 strings), Graphics Output Protocol (framebuffer) |
| Memory map | `int 0x15, E820` | `GetMemoryMap()` |
| Security | none | Secure Boot (signature checks of every loaded image) |
| Partitions | MBR | GPT (MBR still readable) |

An application gets two arguments: its own *image handle* and a pointer to the **EFI System Table**, which leads to everything else. Its lifetime has two phases:

1. **Boot-services time**: the firmware owns the machine (its timer interrupt runs, its drivers run). You allocate memory with `AllocatePool`/`AllocatePages`, find devices through protocols (`LocateProtocol`, `HandleProtocol`), print with `ConOut`.
2. After **`ExitBootServices(image, map_key)`**: the firmware gives up the hardware. Boot services are gone, only Runtime Services remain. The `map_key` must come from the *latest* `GetMemoryMap` call: any allocation in between (even a `print`, which may allocate) changes the map and makes `ExitBootServices` fail with `EFI_INVALID_PARAMETER`, so loaders retry. This is what an OS loader does right before jumping to the kernel.

There is no gnu-efi or EDK II on this machine, and none is needed: the few definitions we use fit in a small header, Clang can compile C for the Windows (COFF) target, and GNU `ld` can link PE32+ images (emulation `i386pep`).

### 15.2 A UEFI application in assembly

```asm
// file: uefi/hello.S
// The smallest UEFI application, in assembly. UEFI uses the Microsoft x64 ABI.
    .intel_syntax noprefix
    .text
    .global efi_main
efi_main:                           // RCX = ImageHandle, RDX = SystemTable
    sub     rsp, 40                 // 32 bytes of shadow space + 8 to realign to 16
    mov     rcx, [rdx + 64]         // SystemTable->ConOut (offset 64, see uefi.h)
    lea     rdx, [rip + msg]        // arg 2: a UTF-16 string
    call    [rcx + 8]               // ConOut->OutputString(ConOut, msg)
    mov     al, 0x10                // exit QEMU (isa-debug-exit) so the test ends
    out     0xF4, al
    xor     eax, eax                // EFI_SUCCESS
    add     rsp, 40
    ret
    .data
    .balign 2
msg: .short 'H','e','l','l','o',' ','f','r','o','m',' ','a','s','s','e','m','b','l','y','\r','\n',0
```

`efi_main` receives the arguments in RCX and RDX (Microsoft ABI). The System Table layout gives `ConOut` at offset 64 (a 24-byte header, then `FirmwareVendor`, `FirmwareRevision` + padding, `ConsoleInHandle`, `ConIn`, `ConsoleOutHandle` at 56, `ConOut` at 64), and `OutputString` is the second function pointer of the protocol (offset 8). Before calling it, the caller must reserve 32 bytes of *shadow space* and keep RSP 16-byte aligned: at entry RSP is 8 mod 16 (the return address), so `sub rsp, 40` fixes both.

```console
$ cd uefi
$ gcc -c -Wa,-mx86-used-note=no hello.S -o hello.o
$ ld -m i386pep --subsystem 10 -e efi_main -nostdlib hello.o -o hello.efi
$ file hello.efi
hello.efi: PE32+ executable for EFI (application), x86-64 (stripped to external PDB), 4 sections
$ mkdir -p esp-asm/EFI/BOOT && cp hello.efi esp-asm/EFI/BOOT/BOOTX64.EFI
$ timeout 120 qemu-system-x86_64 -bios /usr/share/qemu/ovmf-x86_64-4m.bin -drive format=raw,file=fat:rw:esp-asm -display none -serial stdio -debugcon file:debug-asm.log -global isa-debugcon.iobase=0x402 -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot -net none | tr -d '\033\r' | grep -a -v -e BdsDxe -e '^$'; echo "exit status ${PIPESTATUS[0]}"
Hello from assembly
exit status 33
```

- `gcc -c` produces an **ELF** object, and `ld -m i386pep` reads it and writes a **PE32+** image: BFD converts the formats. (`-Wa,-mx86-used-note=no` stops the assembler from adding a `.note.gnu.property` section, which would end up as a useless section named `.note.gn` in the PE file, because PE section names are limited to 8 characters.)
- `--subsystem 10` sets the PE subsystem to *EFI application* (11 = boot service driver, 12 = runtime driver); `-e efi_main` sets the entry point.
- `-drive file=fat:rw:DIR` is QEMU's **virtual FAT** (vvfat) driver: it presents a host directory as a FAT disk, so no disk image, `mkfs.fat` or mtools are needed. (A read-only vvfat cannot be attached to the default IDE controller, hence `rw`.)
- `-bios ovmf-x86_64-4m.bin` uses the combined OVMF image as firmware; for persistent UEFI variables use two `-drive if=pflash` options with the `-code` file (read-only) and a private copy of the `-vars` file.
- OVMF prints escape sequences and its boot manager's messages (`BdsDxe: loading Boot0002 ...`) on the serial console; the `tr`/`grep` keep only our text.
- **`-debugcon file:... -global isa-debugcon.iobase=0x402` matters for speed.** This OVMF build is a debug build that writes its log to port `0x402`. With a debug console device attached, the boot took 5 to 10 seconds here; without it, 25 to 40 seconds. The log is also very useful when an application does not start (see below).

### 15.3 A UEFI application in C, up to ExitBootServices

```c
// file: uefi/uefi.h
// The few UEFI 2.x definitions we need (normally from EDK II or gnu-efi headers).
#pragma once
#include <stdint.h>
#include <stddef.h>

typedef uint64_t EFI_STATUS;
typedef void    *EFI_HANDLE;
typedef uint16_t CHAR16;
#define EFIAPI __attribute__((ms_abi))       // UEFI uses the Microsoft x64 calling convention
#define EFI_SUCCESS 0
#define EFI_BUFFER_TOO_SMALL (0x8000000000000000ULL | 5)

typedef struct { uint64_t Signature; uint32_t Revision, HeaderSize, CRC32, Reserved; } EFI_TABLE_HEADER;

typedef struct EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL {
    EFI_STATUS (EFIAPI *Reset)(struct EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *, uint8_t);
    EFI_STATUS (EFIAPI *OutputString)(struct EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *, const CHAR16 *);
} EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL;

typedef struct {
    uint32_t Type, Pad;
    uint64_t PhysicalStart, VirtualStart, NumberOfPages, Attribute;
} EFI_MEMORY_DESCRIPTOR;

typedef struct {
    EFI_TABLE_HEADER Hdr;
    void *RaiseTPL, *RestoreTPL, *AllocatePages, *FreePages;
    EFI_STATUS (EFIAPI *GetMemoryMap)(uint64_t *MapSize, EFI_MEMORY_DESCRIPTOR *Map,
                                      uint64_t *MapKey, uint64_t *DescSize, uint32_t *DescVersion);
    EFI_STATUS (EFIAPI *AllocatePool)(uint32_t PoolType, uint64_t Size, void **Buffer);
    void *FreePool;
    void *CreateEvent, *SetTimer, *WaitForEvent, *SignalEvent, *CloseEvent, *CheckEvent;
    void *InstallProtocolInterface, *ReinstallProtocolInterface, *UninstallProtocolInterface;
    void *HandleProtocol, *Reserved, *RegisterProtocolNotify, *LocateHandle;
    void *LocateDevicePath, *InstallConfigurationTable;
    void *LoadImage, *StartImage, *Exit, *UnloadImage;
    EFI_STATUS (EFIAPI *ExitBootServices)(EFI_HANDLE ImageHandle, uint64_t MapKey);
    // ... more services follow; we do not need them
} EFI_BOOT_SERVICES;

typedef struct {
    EFI_TABLE_HEADER Hdr;
    CHAR16 *FirmwareVendor;
    uint32_t FirmwareRevision;
    EFI_HANDLE ConsoleInHandle;  void *ConIn;
    EFI_HANDLE ConsoleOutHandle; EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *ConOut;
    EFI_HANDLE StandardErrorHandle; EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *StdErr;
    void *RuntimeServices;
    EFI_BOOT_SERVICES *BootServices;
    uint64_t NumberOfTableEntries;
    void *ConfigurationTable;
} EFI_SYSTEM_TABLE;
```

```c
// file: uefi/main.c
// A UEFI application: print through the firmware, read the memory map,
// call ExitBootServices, then drive the hardware ourselves (COM1, isa-debug-exit).
#include "uefi.h"

static EFI_SYSTEM_TABLE *ST;

static void print(const CHAR16 *s) { ST->ConOut->OutputString(ST->ConOut, s); }

static void print_hex(uint64_t v) {          // firmware console: UTF-16 strings
    CHAR16 buf[19] = u"0x";
    for (int i = 0; i < 16; i++) buf[2 + i] = u"0123456789abcdef"[(v >> (60 - 4 * i)) & 0xF];
    buf[18] = 0;
    print(buf);
}

static inline void outb(uint16_t port, uint8_t v) { __asm__ volatile("outb %0, %1" :: "a"(v), "Nd"(port)); }
static inline uint8_t inb(uint16_t port) { uint8_t v; __asm__ volatile("inb %1, %0" : "=a"(v) : "Nd"(port)); return v; }
static void serial_puts(const char *s) {     // after ExitBootServices: no firmware, plain ASCII
    for (; *s; s++) { while (!(inb(0x3FD) & 0x20)) { } outb(0x3F8, (uint8_t)*s); }
}
static void serial_hex(uint64_t v) {
    char buf[17];
    for (int i = 0; i < 16; i++) buf[i] = "0123456789abcdef"[(v >> (60 - 4 * i)) & 0xF];
    buf[16] = 0;
    serial_puts("0x"); serial_puts(buf);
}

EFI_STATUS EFIAPI efi_main(EFI_HANDLE image, EFI_SYSTEM_TABLE *st) {
    ST = st;
    print(u"Hello from a UEFI application\r\n");
    print(u"firmware vendor: "); print(st->FirmwareVendor);
    print(u", UEFI revision "); print_hex(st->Hdr.Revision); print(u"\r\n");

    uint64_t cr0, cr4, cs;
    __asm__("mov %%cr0, %0; mov %%cr4, %1; mov %%cs, %2" : "=r"(cr0), "=r"(cr4), "=r"(cs));
    print(u"CR0="); print_hex(cr0); print(u" CR4="); print_hex(cr4);
    print(u" CS="); print_hex(cs); print(u"\r\n");
    print(u"efi_main is at "); print_hex((uint64_t)efi_main); print(u"\r\n");

    // GetMemoryMap: ask for the size first, then allocate a bit more (the
    // allocation itself can add descriptors) and call again.
    EFI_BOOT_SERVICES *bs = st->BootServices;
    uint64_t size = 0, key, dsize; uint32_t dver;
    EFI_MEMORY_DESCRIPTOR *map = 0;
    EFI_STATUS s = bs->GetMemoryMap(&size, map, &key, &dsize, &dver);
    if (s != EFI_BUFFER_TOO_SMALL) return s;
    size += 4 * dsize;
    bs->AllocatePool(2 /* EfiLoaderData */, size, (void **)&map);
    s = bs->GetMemoryMap(&size, map, &key, &dsize, &dver);
    if (s != EFI_SUCCESS) return s;
    print(u"memory map: descriptor size "); print_hex(dsize);
    print(u" (sizeof EFI_MEMORY_DESCRIPTOR is "); print_hex(sizeof(EFI_MEMORY_DESCRIPTOR));
    print(u")\r\n");

    uint64_t conventional = 0;
    for (uint64_t off = 0; off < size; off += dsize) {   // step by dsize, never by sizeof!
        EFI_MEMORY_DESCRIPTOR *d = (EFI_MEMORY_DESCRIPTOR *)((char *)map + off);
        if (d->Type == 7) conventional += d->NumberOfPages * 4096;   // EfiConventionalMemory
    }

    // The map key must be current: no prints, no allocations between these two calls.
    s = bs->ExitBootServices(image, key);
    if (s != EFI_SUCCESS) {                   // the map changed: fetch it again and retry once
        bs->GetMemoryMap(&size, map, &key, &dsize, &dver);
        s = bs->ExitBootServices(image, key);
    }
    // From here on: no boot services, no ConOut. We own the machine.
    serial_puts("ExitBootServices: ");
    serial_puts(s == EFI_SUCCESS ? "ok" : "FAILED");
    serial_puts(", free memory: "); serial_hex(conventional >> 20); serial_puts(" MiB\r\n");
    outb(0xF4, 0x10);                         // isa-debug-exit
    for (;;) __asm__ volatile("hlt");
}
```

```console
$ cd uefi
$ clang -target x86_64-unknown-windows -ffreestanding -fshort-wchar -mno-red-zone -mgeneral-regs-only -O2 -Wall -c main.c -o main.obj
$ file main.obj
main.obj: x86-64 COFF object file, not stripped, <any>
$ ld -m i386pep --subsystem 10 -e efi_main -nostdlib main.obj -o main.efi
$ objdump -p main.efi | grep -E '^(Magic|AddressOfEntryPoint|ImageBase|Subsystem)'
Magic			020b	(PE32+)
AddressOfEntryPoint	0000000000001000
ImageBase		0000000140000000
Subsystem		0000000a	(EFI application)
$ mkdir -p esp/EFI/BOOT && cp main.efi esp/EFI/BOOT/BOOTX64.EFI
$ timeout 120 qemu-system-x86_64 -bios /usr/share/qemu/ovmf-x86_64-4m.bin -drive format=raw,file=fat:rw:esp -display none -serial stdio -debugcon file:debug.log -global isa-debugcon.iobase=0x402 -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot -net none | tr -d '\033\r' | grep -a -v -e BdsDxe -e '^$'; echo "exit status ${PIPESTATUS[0]}"
Hello from a UEFI application
firmware vendor: EDK II, UEFI revision 0x0000000000020046
CR0=0x0000000080010033 CR4=0x0000000000000668 CS=0x0000000000000038
efi_main is at <any>
memory map: descriptor size 0x0000000000000030 (sizeof EFI_MEMORY_DESCRIPTOR is 0x0000000000000028)
ExitBootServices: ok, free memory: 0x0000000000000048 MiB
exit status 33
$ grep -a -A6 "BOOTX64.EFI' Success" debug.log | grep -a -e Success -e 'Loading driver'
FSOpen: Open '\EFI\BOOT\BOOTX64.EFI' Success
Loading driver at <any> EntryPoint=<any>
```

What the output shows:

- **UEFI revision `0x20046`** is 2.70 (major in the high 16 bits, minor × 10 in the low ones) for this EDK II build. `-fshort-wchar` with the Windows target is not even needed (wchar_t is already 16 bits there), and `u"..."` literals are UTF-16 by definition.
- **The CPU state UEFI hands over**: `CR0 = 0x80010033` (PG, WP, NE, ET, MP, PE: paging and protection on), `CR4 = 0x668` (bits 3, 5, 6, 9, 10: DE, PAE, MCE, OSFXSR, OSXMMEXCPT): SSE is enabled, unlike in our Multiboot kernel. `CS = 0x38` is a 64-bit code segment in OVMF's own GDT. All of this is the firmware's, and an OS replaces it after `ExitBootServices`.
- **The image was relocated.** The PE header asks for `ImageBase 0x140000000` (the Windows default for executables), but the firmware loaded it below 128 MiB, as `efi_main is at ...` and the firmware log show. It works because Clang generated only RIP-relative code. If the program had absolute addresses (for example a static table of string pointers), `ld` would add a `.reloc` section (base relocations) automatically, and the firmware would apply them; an image with absolute addresses and *no* `.reloc` would crash.
- **The descriptor size is 48, not 40.** The firmware may return memory descriptors larger than the structure in your header (newer specifications can append fields), so the loop steps by the returned `DescriptorSize`. Stepping by `sizeof` is a classic UEFI bug.
- After `ExitBootServices`, the program prints with direct port I/O, the only way left, and the free memory count (EfiConventionalMemory, type 7) is what an OS would get to use.

Booting with **Secure Boot** enabled (the `-ms-` OVMF variants ship Microsoft's keys) would refuse this unsigned image; signing needs `sbsign` and enrolled keys, which is out of scope here.

---
## 16. How Linux boots

### 16.1 The bzImage

The file `/boot/vmlinuz-*` is a **bzImage**: a small real-mode *setup* program, followed by a compressed kernel with its own *decompressor*. It follows the **Linux/x86 boot protocol** (`Documentation/arch/x86/boot.rst`): a header at offset `0x1F1` that boot loaders read and fill in. It is also a valid **PE/COFF** executable, so UEFI firmware can start it directly (the *EFI stub*). One file, three entry points.

```python
# file: linux-boot/bzhdr.py
# Print the interesting fields of a Linux bzImage header (x86 boot protocol).
import struct, sys

data = open(sys.argv[1], "rb").read(0x4000)
u8  = lambda off: data[off]
u16 = lambda off: struct.unpack_from("<H", data, off)[0]
u32 = lambda off: struct.unpack_from("<I", data, off)[0]
u64 = lambda off: struct.unpack_from("<Q", data, off)[0]

print(f"offset 0x000: {data[0:2]!r}  (DOS 'MZ' header: the file is also a PE/COFF image)")
pe = u32(0x3C)
print(f"offset 0x03c: PE header at {pe:#x}: {data[pe:pe+4]!r}, machine {u16(pe+4):#06x} (0x8664 = x86-64)")
print(f"offset 0x1f1: setup_sects   = {u8(0x1F1)} (real-mode setup code: {u8(0x1F1) + 1} sectors)")
print(f"offset 0x1fe: boot_flag     = {u16(0x1FE):#06x}")
print(f"offset 0x202: header        = {data[0x202:0x206]!r}")
v = u16(0x206)
print(f"offset 0x206: version       = {v >> 8}.{v & 0xFF:02d}")
print(f"offset 0x211: loadflags     = {u8(0x211):#04x} (bit 0: LOADED_HIGH, load the kernel at 1 MiB)")
print(f"offset 0x230: kernel_alignment = {u32(0x230):#x}")
print(f"offset 0x234: relocatable_kernel = {u8(0x234)}")
x = u16(0x236)
flags = [n for b, n in [(0, "KERNEL_64"), (1, "CAN_BE_LOADED_ABOVE_4G"), (2, "EFI_HANDOVER_32"),
                        (3, "EFI_HANDOVER_64"), (4, "EFI_KEXEC")] if x >> b & 1]
print(f"offset 0x236: xloadflags    = {x:#x} {' '.join(flags)}")
print(f"offset 0x238: cmdline_size  = {u32(0x238)}")
print(f"offset 0x258: pref_address  = {u64(0x258):#x}")
```

```console
$ cd linux-boot
$ python3 bzhdr.py /boot/vmlinuz
offset 0x000: b'MZ'  (DOS 'MZ' header: the file is also a PE/COFF image)
offset 0x03c: PE header at 0x40: b'PE\x00\x00', machine 0x8664 (0x8664 = x86-64)
offset 0x1f1: setup_sects   = 39 (real-mode setup code: 40 sectors)
offset 0x1fe: boot_flag     = 0xaa55
offset 0x202: header        = b'HdrS'
offset 0x206: version       = 2.15
offset 0x211: loadflags     = 0x01 (bit 0: LOADED_HIGH, load the kernel at 1 MiB)
offset 0x230: kernel_alignment = 0x200000
offset 0x234: relocatable_kernel = 1
offset 0x236: xloadflags    = 0x7f KERNEL_64 CAN_BE_LOADED_ABOVE_4G EFI_HANDOVER_32 EFI_HANDOVER_64 EFI_KEXEC
offset 0x238: cmdline_size  = 2047
offset 0x258: pref_address  = 0x1000000
```

(This is the openSUSE kernel 7.3.7 on the machine used for this guide; other kernels show other sizes.) The boot sector signature `0xAA55` at `0x1FE` is a fossil: old kernels could boot from a floppy themselves; today the first sector just prints "use a boot loader" if a BIOS runs it. `HdrS` and the version 2.15 identify the protocol. `KERNEL_64` says the image has a **64-bit entry point** at offset `0x200` of the protected-mode part, which a 64-bit loader can call with paging already enabled; `EFI_HANDOVER_*` are the older EFI entry points; `pref_address` (16 MiB) and `kernel_alignment` (2 MiB) guide where the kernel is placed.

### 16.2 From firmware to `start_kernel`

**BIOS + GRUB** (legacy):

1. The BIOS loads GRUB's 512-byte `boot.img` from the MBR, which loads `core.img` from the gap after the MBR (or a BIOS boot partition on GPT).
2. GRUB reads `/boot/vmlinuz` and the initramfs from the file system, loads the setup sectors to low memory and the protected-mode kernel to 1 MiB (or wherever it fits), fills the header fields (`cmd_line_ptr`, `ramdisk_image`, `type_of_loader`...), and runs the setup code in real mode (or, with the 32-bit or 64-bit protocol, builds the **`boot_params`** structure, the "zero page", itself and jumps straight to the protected-mode entry).
3. The **setup code** (`arch/x86/boot/`) queries the BIOS (E820 memory map, video mode, EDD disk data), stores the results in `boot_params`, enables A20, switches to protected mode and jumps to the decompressor.

**UEFI** (today's normal path):

1. The firmware (or systemd-boot, or GRUB) loads the bzImage as a PE application. The **EFI stub** (`drivers/firmware/efi/libstub/`) runs as a UEFI application: it reads the command line and initrd, gets the memory map and the framebuffer from UEFI, calls `ExitBootServices`, and jumps to the decompressor in 64-bit mode. The `boot_params` are filled from UEFI data instead of BIOS calls.

**Common part:**

4. The **decompressor** (`arch/x86/boot/compressed/head_64.S`, `misc.c`) builds identity page tables, chooses a random physical and virtual address (**KASLR**), decompresses `vmlinux` (zstd, xz, gzip, ...), applies relocations, and jumps to it.
5. **`startup_64`** (`arch/x86/kernel/head_64.S`) sets up the early page tables (the kernel at `0xffffffff80000000 + KASLR offset`, the direct map), the GDT, the IDT with early exception handlers, chooses 4- or 5-level paging, and calls `x86_64_start_kernel` → **`start_kernel`** (C, `init/main.c`).
6. `start_kernel` initializes memory management, the real IDT, the APICs and timers, the scheduler, ..., brings up the other CPUs (`smpboot`: INIT-SIPI-SIPI with a real-mode trampoline, because APs start in real mode too), mounts the root file system (or the initramfs), and runs `/init` or `/sbin/init` as PID 1.

### 16.3 Watching it

QEMU's `-kernel` implements the boot protocol (QEMU puts a small option ROM, `linuxboot_dma.bin`, in front that does GRUB's job), so you can boot the host's own kernel and watch it reach the point where it needs a root file system. This run uses **KVM** for speed (`-accel kvm`, about 12 seconds instead of more than a minute), so it needs `/dev/kvm`:

```console
$ timeout 120 qemu-system-x86_64 -accel kvm -cpu host -m 512M -kernel /boot/vmlinuz -append "console=ttyS0 panic=-1" -display none -serial stdio -no-reboot | tr -d '\r' | sed -E 's/^\[[^]]*\](\[ *T[0-9]+\])? //' | grep -a -E '^(Linux version|Command line|BIOS-e820|NX |Hypervisor detected|Kernel panic)'
Linux version <any>
Command line: console=ttyS0 panic=-1
BIOS-e820: [mem 0x0000000000000000-0x000000000009fbff]  System RAM
BIOS-e820: [mem 0x000000000009fc00-0x000000000009ffff]  device reserved
BIOS-e820: [gap 0x00000000000a0000-0x00000000000effff]
BIOS-e820: [mem 0x00000000000f0000-0x00000000000fffff]  device reserved
BIOS-e820: [mem 0x0000000000100000-0x000000001ffdffff]  System RAM
BIOS-e820: [mem 0x000000001ffe0000-0x000000001fffffff]  device reserved
BIOS-e820: [gap 0x0000000020000000-0x00000000feffbfff]
BIOS-e820: [mem 0x00000000feffc000-0x00000000feffffff]  device reserved
BIOS-e820: [gap 0x00000000ff000000-0x00000000fffbffff]
BIOS-e820: [mem 0x00000000fffc0000-0x00000000ffffffff]  device reserved
NX (Execute Disable) protection: active
Hypervisor detected: KVM
Kernel panic - not syncing: VFS: Unable to mount root fs on "" or unknown-block(0,0)
```

- `console=ttyS0` sends the kernel log to COM1 (our serial port); `panic=-1` reboots immediately on panic, and `-no-reboot` turns the reboot into an exit. The `sed` removes the timestamps.
- The **E820 map** is the same one our bootloader printed in [section 6](#6-from-real-mode-to-long-mode-a-two-stage-bootloader), for 512 MiB instead of 128 MiB (the setup code asked SeaBIOS with the same `int 0x15` call). Recent kernels also print the gaps. The extra reserved 16 KiB at `0xfeffc000` were not in the TCG run of section 6: QEMU reserves them only with KVM, which needs an identity-map page table and a TSS for running real-mode guest code on Intel CPUs.
- `NX protection: active` is `EFER.NXE`; `Hypervisor detected: KVM` comes from the CPUID hypervisor bit and leaf `0x40000000` ([section 17](#17-virtualization-vmx-svm-and-kvm)).
- The panic is expected: there is no disk and no initramfs. Everything up to mounting the root file system worked. Add `-initrd` with an initramfs to go further.

---
## 17. Virtualization: VMX, SVM and KVM

### 17.1 Why x86 needed hardware help

The classic way to virtualize a CPU is *trap and emulate*: run the guest kernel with less privilege, and let every privileged instruction trap to the hypervisor, which emulates it. The original x86 broke the rule (Popek and Goldberg, 1974) that every *sensitive* instruction must trap: `popf` in ring 1 silently ignores changes to `IF`; `sgdt`, `smsw` and `mov` from `CS` reveal the real state without trapping. Early hypervisors worked around it with **binary translation** (VMware, 1999: rewrite the guest kernel's code on the fly) or **paravirtualization** (Xen, 2003: modify the guest kernel to call the hypervisor). Then both vendors added a new CPU mode:

| | Intel **VT-x** (VMX), 2005 | AMD **AMD-V** (SVM), 2006 |
|---|---|---|
| Enable | `CR4.VMXE`, `vmxon` (and `IA32_FEATURE_CONTROL` set by firmware) | `EFER.SVME` |
| Guest state | **VMCS** (VM control structure), accessed only with `vmread`/`vmwrite` | **VMCB**, a normal memory page |
| Enter guest | `vmlaunch`, `vmresume` | `vmrun` |
| Exit to host | **VM exit** (exit reason + qualification in the VMCS) | **#VMEXIT** (exit code in the VMCB) |
| Guest call | `vmcall` | `vmmcall` |
| Second-level paging | **EPT** (extended page tables) | **NPT** (nested page tables, RVI) |
| TLB tags | VPID | ASID |
| Interrupt virtualization | APICv, posted interrupts | AVIC |

The host runs in **VMX root operation**, the guest in **VMX non-root operation**. A guest has its own rings 0–3, so the guest kernel runs in (non-root) ring 0, unmodified. Sensitive events cause a **VM exit**: `cpuid` (always), I/O instructions and MSR accesses (configurable by bitmaps), `hlt`, control-register writes (configurable), EPT violations (the guest touched guest-physical memory that has no host mapping, such as an emulated device), external interrupts, and so on. The hypervisor handles the exit and resumes the guest.

**Two-dimensional paging**: with EPT/NPT, the guest's own page tables translate guest-virtual to guest-physical addresses, and the hypervisor's EPT translates guest-physical to host-physical. A TLB miss can then need up to 24 memory accesses (5 × 5 − 1 with 4-level tables) instead of 4, which is why huge pages matter even more in VMs.

**Nested virtualization** (a hypervisor inside a VM) is supported by KVM: the outer hypervisor emulates VMX for the inner one ("VMCS shadowing" helps).

### 17.2 KVM

**KVM** is the Linux kernel's hypervisor (since 2.6.20, 2007). The kernel modules (`kvm`, `kvm_intel`/`kvm_amd`) implement the CPU and memory virtualization; a user-space program (QEMU, Firecracker, Cloud Hypervisor, crosvm) provides the devices and drives the VM through ioctls on `/dev/kvm`:

```text
/dev/kvm  --KVM_CREATE_VM-->  VM fd  --KVM_CREATE_VCPU-->  vCPU fd  --mmap--> struct kvm_run
                                 |                            |
                 KVM_SET_USER_MEMORY_REGION            KVM_RUN (loop): returns on exits KVM
                 (guest RAM = host user memory)        cannot handle itself (I/O, MMIO, HLT...)
```

The machine used here supports VMX with EPT, VPID and "unrestricted guest" (real-mode guests run natively), and KVM's nested support is on:

```console
$ grep -m1 -o -w -E 'vmx|svm' /proc/cpuinfo
vmx
$ cat /sys/module/kvm_intel/parameters/nested /sys/module/kvm_intel/parameters/ept /sys/module/kvm_intel/parameters/unrestricted_guest
Y
Y
Y
```

### 17.3 A hypervisor in 100 lines

This program creates a VM with 64 KiB of RAM and one vCPU, loads 16-bit guest code at guest-physical address `0x1000`, and runs it. Each `out` instruction of the guest causes a VM exit that KVM forwards to user space as `KVM_EXIT_IO`; the host prints the byte, as an emulated serial port would. `hlt` ends the run.

```nasm
; file: kvm/guest.asm
; Guest code: 16-bit real mode, loaded at guest physical address 0x1000.
        bits    16
        org     0x1000
        mov     dx, 0x3F8               ; "COM1": every OUT is a VM exit the host handles
        mov     si, msg
.next:  lodsb
        test    al, al
        jz      .sum
        out     dx, al
        jmp     .next
.sum:   mov     ax, 2                   ; compute something: 2 + 3
        add     ax, 3
        add     al, '0'
        out     dx, al
        mov     al, 10
        out     dx, al
        mov     ax, 0x1234
        out     0x10, ax                ; a 16-bit write to another port
        hlt                             ; HLT -> KVM_EXIT_HLT: the host stops the VM
msg:    db      "hello from a KVM guest, 2 + 3 = ", 0
```

```c
// file: kvm/kvm_host.c
// A minimal hypervisor with the Linux KVM API: one vCPU in real mode.
#include <fcntl.h>
#include <linux/kvm.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <unistd.h>

#define CHECK(x) do { if ((x) < 0) { perror(#x); exit(1); } } while (0)

int main(int argc, char **argv) {
    int kvm = open("/dev/kvm", O_RDWR | O_CLOEXEC);
    CHECK(kvm);
    printf("KVM API version %d\n", ioctl(kvm, KVM_GET_API_VERSION, 0));   // always 12

    int vm = ioctl(kvm, KVM_CREATE_VM, 0);                  // a VM is a file descriptor
    CHECK(vm);

    // Guest RAM: 64 KiB of host memory mapped at guest physical address 0.
    size_t mem_size = 0x10000;
    uint8_t *mem = mmap(NULL, mem_size, PROT_READ | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    FILE *f = fopen(argc > 1 ? argv[1] : "guest.bin", "rb");
    if (!f) { perror("guest.bin"); return 1; }
    size_t n = fread(mem + 0x1000, 1, mem_size - 0x1000, f);
    fclose(f);
    struct kvm_userspace_memory_region region = {
        .slot = 0, .guest_phys_addr = 0, .memory_size = mem_size, .userspace_addr = (uint64_t)mem };
    CHECK(ioctl(vm, KVM_SET_USER_MEMORY_REGION, &region));

    int vcpu = ioctl(vm, KVM_CREATE_VCPU, 0);
    CHECK(vcpu);
    int run_size = ioctl(kvm, KVM_GET_VCPU_MMAP_SIZE, 0);
    struct kvm_run *run = mmap(NULL, run_size, PROT_READ | PROT_WRITE, MAP_SHARED, vcpu, 0);

    // The vCPU starts like a real CPU after reset (CS:IP = F000:FFF0). Point it at our code.
    struct kvm_sregs sregs;
    CHECK(ioctl(vcpu, KVM_GET_SREGS, &sregs));
    sregs.cs.base = 0; sregs.cs.selector = 0;
    sregs.ds.base = 0; sregs.ds.selector = 0;
    CHECK(ioctl(vcpu, KVM_SET_SREGS, &sregs));
    struct kvm_regs regs = { .rip = 0x1000, .rflags = 0x2 };   // bit 1 of RFLAGS is always 1
    CHECK(ioctl(vcpu, KVM_SET_REGS, &regs));
    printf("loaded %zu bytes of guest code, running...\n", n);

    for (int exits = 1;; exits++) {
        CHECK(ioctl(vcpu, KVM_RUN, 0));                     // enter the guest (VMLAUNCH/VMRESUME)
        switch (run->exit_reason) {
        case KVM_EXIT_IO: {
            uint8_t *data = (uint8_t *)run + run->io.data_offset;
            if (run->io.direction == KVM_EXIT_IO_OUT && run->io.port == 0x3F8)
                putchar(*data);
            else
                printf("[exit %d: OUT port 0x%x, size %d, value 0x%x]\n", exits, run->io.port,
                       run->io.size, run->io.size == 2 ? *(uint16_t *)data : *data);
            break;
        }
        case KVM_EXIT_HLT:
            CHECK(ioctl(vcpu, KVM_GET_REGS, &regs));
            printf("guest halted after %d exits, rip=0x%llx ax=0x%llx\n", exits, regs.rip, regs.rax);
            return 0;
        default:
            fprintf(stderr, "unexpected exit reason %d\n", run->exit_reason);
            return 1;
        }
    }
}
```

```console
$ cd kvm
$ nasm -f bin guest.asm -o guest.bin
$ gcc -O2 -Wall kvm_host.c -o kvm_host
$ ./kvm_host guest.bin
KVM API version 12
loaded 65 bytes of guest code, running...
hello from a KVM guest, 2 + 3 = 5
[exit 35: OUT port 0x10, size 2, value 0x1234]
guest halted after 36 exits, rip=0x1020 ax=0x1234
```

Each character costs a full VM exit and a return to user space (`ioctl` returns, the loop runs, `ioctl` again): 34 exits for 34 characters, one for the 16-bit write, one for `hlt`. That is why real VMs avoid emulated port I/O for anything fast and use **virtio** devices: the guest puts requests in shared-memory queues and notifies the host once per batch. The arithmetic (`2 + 3`) and the memory reads by `lodsb` ran natively at full speed, with no exit.

The vCPU starts in the same state as a real CPU after reset (`CS:IP = F000:FFF0`, real mode); the program only moves `CS` to base 0 and `RIP` to `0x1000`. To run 64-bit guest code you would set up a GDT, page tables, `CR0`, `CR4` and `EFER` in `kvm_sregs`, exactly the steps of [section 6](#6-from-real-mode-to-long-mode-a-two-stage-bootloader), but done from outside the guest.

### 17.4 Detecting a hypervisor

Inside a VM, `cpuid` leaf 1 sets `ECX` bit 31 (the "hypervisor present" bit, seen in [section 8.3](#83-what-the-cpu-offers-cpuid-from-user-space)), and leaf `0x40000000` returns the hypervisor's vendor signature in `EBX:ECX:EDX`: `"KVMKVMKVM\0\0\0"`, `"Microsoft Hv"` (Hyper-V), `"VMwareVMware"`, `"TCGTCGTCGTCG"` (QEMU's emulator), `"XenVMMXenVMM"`. Linux prints the result at boot (`Hypervisor detected: KVM` in [section 16](#16-how-linux-boots)) and enables paravirtual features: kvmclock, paravirtual spinlocks, PV TLB flushes, and the virtio drivers.

Confidential-computing extensions go further and protect the guest *from* the hypervisor: AMD **SEV** (encrypted guest memory, SEV-ES encrypted registers, SEV-SNP integrity) and Intel **TDX** (trust domains managed by a TDX module in a new CPU mode, SEAM). The OVMF images named `-sev` and `-tdx` in `/usr/share/qemu` are firmware builds for such guests.

---

## 18. SMM, microcode and other hidden layers

Below ring 0 there are several layers that the OS does not control.

### 18.1 System Management Mode

**SMM** is a CPU mode entered only through a **System Management Interrupt** (SMI), triggered by the chipset (power events, a write to I/O port `0xB2`, thermal events, firmware timers). On an SMI the CPU saves its whole state into **SMRAM**, a memory region invisible outside SMM, and runs firmware code there; `rsm` restores the state and resumes, and the OS never sees the interruption except as a gap in time. Firmware uses SMM for power management, legacy USB keyboard emulation, flash write protection and UEFI variable storage (`ovmf-x86_64-smm*.bin` in `/usr/share/qemu` are OVMF builds that protect their variable store with SMM; QEMU emulates SMM with `-machine q35,smm=on`).

Because SMM code is more privileged than the kernel and the hypervisor ("ring −2"), it is a valuable attack target; vulnerabilities in SMI handlers are a recurring class of firmware bugs. Long SMIs also cause latency spikes that real-time systems must account for.

### 18.2 Microcode

Modern x86 CPUs decode complex instructions into internal micro-operations, and part of that machinery is a writable **microcode** store that the vendor can patch. Microcode updates fix CPU errata and added most of the speculative-execution mitigations (`IBRS`, `IBPB`, `MD_CLEAR`'s `verw` behaviour, ...). The update is volatile: the firmware loads one at every boot, and the OS loads a newer one early (Linux: from the initramfs, `CONFIG_MICROCODE`, files from the `linux-firmware`/`ucode-intel` packages), with `wrmsr` to `IA32_BIOS_UPDT_TRIG` (`0x79`). The current revision is in `IA32_BIOS_SIGN_ID` (`0x8B`), which Linux shows:

```console
$ grep -m1 microcode /proc/cpuinfo
microcode	: <any>
$ cat /sys/devices/system/cpu/cpu0/microcode/version
<any>
```

(Both show `0x104` on the machine used here; the value depends on the CPU model and the installed update.) Updates are signed and encrypted by the vendor; the OS cannot inspect or write its own microcode.

### 18.3 Management engines and platform security processors

Intel CPUs ship with the **Management Engine** (ME, a separate microcontroller in the chipset running its own OS, used for AMT remote management, Boot Guard and DRM), AMD with the **Platform Security Processor** (PSP, an ARM core inside the CPU that starts before the x86 cores and verifies the firmware). Both run before the x86 reset vector executes and while the OS runs. You cannot program them, but they explain some of the platform behaviour (for example why the firmware is verified before the CPU fetches its first instruction).

### 18.4 The full privilege picture

```text
 ring 3          applications
 ring 0          OS kernel                        (guest kernel in VMX non-root)
 "ring -1"       hypervisor (VMX root / SVM host)
 "ring -2"       SMM firmware
 "ring -3"       ME / PSP (separate processors)
```

Compare ARM: EL0 applications, EL1 kernel, EL2 hypervisor, EL3 secure monitor (TrustZone firmware), plus Realm management with RME ([ARM64 guide](../arm64-assembly-guide.md), section 29).

---
## 19. Debugging bare-metal code

Without an OS there is no core dump and no `strace`. QEMU replaces both. (General GDB use, `strace`, `perf` and friends for user programs are in [guide 05](05-advanced-topics.md).)

### 19.1 GDB attached to QEMU

QEMU contains a GDB server. `-s` opens it on TCP port 1234 and `-S` stops the CPU before the first instruction; or, as below, `-gdb stdio` lets GDB start QEMU itself through a pipe (`target remote | command`), with no network port and no race between starting QEMU and connecting. Load the ELF file (`kernel.elf`, not the flat `kernel.bin`) so GDB knows the symbols:

```console
$ cd kernel
$ timeout 60 gdb -q -batch -ex 'set disassembly-flavor intel' -ex 'target remote | exec qemu-system-x86_64 -S -gdb stdio -kernel kernel.bin -display none -serial file:serial.log -no-reboot' -ex 'hbreak user_demo' -ex continue -ex 'info registers rip cs cr3 efer' -ex 'x/3i $pc' -ex 'bt' -ex 'monitor info mem' -ex kill kernel.elf 2>&1 | sed '/Kill the program/,$d'
0x000000000000fff0 in ?? ()
Hardware assisted breakpoint 1 at 0xffffffff80103540

Breakpoint 1, 0xffffffff80103540 in user_demo ()
rip            0xffffffff80103540  0xffffffff80103540 <user_demo>
cs             0x8                 8
cr3            0x105000            [ PDBR=261 PCID=0 ]
efer           0xd00               [ NXE LMA LME ]
=> 0xffffffff80103540 <user_demo>:	push   rbx
   0xffffffff80103541 <user_demo+1>:	xor    ebx,ebx
   0xffffffff80103543 <user_demo+3>:	call   0xffffffff80103480 <user_init>
#0  0xffffffff80103540 in user_demo ()
#1  0xffffffff8010267c in kmain ()
#2  0x0000000000000000 in ?? ()
0000000000000000-0000000100000000 0000000100000000 -rw
ffffffff80000000-ffffffffc0000000 0000000040000000 -rw
```

- The first stop is at `0xfff0`: the reset vector. GDB shows only `IP`; the hidden `CS` base is `0xFFFF0000`, so the real address is `0xFFFFFFF0` ([section 1.1](#11-what-happens-at-power-on)).
- **Use `hbreak`** (a hardware breakpoint, DR0–DR3 in the emulated CPU) rather than `break` for early code. A software breakpoint writes an `int3` byte into memory; if the loader copies the kernel there later, or the address is mapped differently when the CPU gets there, the breakpoint silently disappears.
- GDB reads control registers and `EFER` through QEMU and even decodes them.
- **`monitor` commands** go to the QEMU monitor: `info mem` lists the mapped virtual ranges from the current page tables (our identity map of 4 GiB and the 1 GiB higher-half map), `info tlb` lists every page, `info registers` shows everything including segment caches, GDT/IDT bases and `CR2`, `x/10i addr` disassembles guest memory, `info pic` and `info lapic` show the interrupt controllers.
- When paging is turned on in the middle of the code you are stepping, GDB may lose track of where it is; QEMU's GDB stub reports a 64-bit architecture from the start, and GDB may print confused disassembly for 16- or 32-bit code (`set architecture i8086` or `i386` helps).

### 19.2 QEMU's logs

`-d` enables QEMU's internal logs (to stderr, or to a file with `-D`):

| Option | Logs |
|---|---|
| `-d int` | every interrupt and exception, with the vector, error code, CPL and registers |
| `-d cpu_reset` | the state at each reset (and "Triple fault") |
| `-d guest_errors` | invalid accesses QEMU noticed (unassigned I/O ports, bad device programming) |
| `-d in_asm` | each translated block of guest code (TCG only) |
| `-d exec,nochain` | each executed block (slow, very detailed) |
| `-d mmu` | page-table walks |
| `-d unimp` | unimplemented device features the guest used |

You already used `-d int,cpu_reset` to follow a triple fault in [section 11.7](#117-triple-faults). On a normal run of the final kernel, the log shows every interrupt; counting them by vector is a quick sanity check:

```console
$ cd kernel
$ sh run.sh -d int -D int-all.log > /dev/null; echo "exit status $?"
exit status 33
$ grep -E '^ +[0-9]+: v=' int-all.log | awk '{print $2}' | sort | uniq -c
      2 v=00
      2 v=03
      4 v=0d
      2 v=0e
     10 v=20
      5 v=ef
```

Every number can be checked against the program: two `#DE` (`1 / 0` and `LONG_MIN / -1`); two `#BP` (the kernel's `int3` and user test 3); four `v=0d` (the non-canonical read, the user's `cli`, and user test 4 twice: QEMU logs the software interrupt `int 13` itself, then the #GP it causes); two `#PF` (the unmapped kernel read and the user's read of kernel memory); ten PIT ticks (`0x20`) and five APIC timer interrupts (`0xef`). The seven `syscall` instructions of the user programs do not appear: `syscall` is not an interrupt and does not go through the IDT.

### 19.3 Common debugging tricks

- **Print early.** Get a serial `putc` working first; everything else is easier after that. Before paging works, write a single character to `0x3F8` at each step to see how far you get.
- **`outb 0xE9`** is the Bochs/QEMU "port E9 hack" (`-debugcon stdio` with the default `iobase` `0xE9`): a one-instruction debug output, even simpler than the UART.
- **Halt instead of crash.** `cli; hlt` in a loop at a suspicious point, then inspect with `info registers` in the monitor (`-monitor stdio`) or GDB.
- **Triple fault = look at the last exceptions in `-d int`.**
- **Check the `.S` vs `.s` difference**: `.S` files go through the C preprocessor (`#define`, `#include`, C comments); `.s` files do not.
- **Disassemble what the loader will see**: `objdump -d -M intel kernel.elf` for code, `objdump -D -b binary -m i386:x86-64 kernel.bin` for the flat image, `-m i8086` or `-m i386` for 16-/32-bit code.

---
## 20. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Not setting `DS`, `SS`, `SP` in a boot sector | works in one emulator, garbage or reboot in another | set every segment register and the stack yourself; `jmp 0:label` to normalize `CS`; `cld` |
| Forgetting the `0x55 0xAA` signature or `org 0x7C00` | "No bootable device", or strings print as garbage | `times 510-($-$$) db 0` + `dw 0xAA55`; `org 0x7C00` in NASM |
| Calling BIOS services after leaving real mode | instant crash (#GP or triple fault) | collect the E820 map, video info and disk data *before* switching modes |
| Encoding code for the wrong mode (`bits 16/32/64`, `.code16/32/64`) | random instructions execute, crash a few instructions later | the directive must match the mode the CPU is in at that address; check with `objdump -m i8086/i386/i386:x86-64` |
| Reloading segment registers before `lgdt` (Multiboot leaves `GDTR` undefined) | #GP or triple fault on the first `mov ds` | load your own GDT first, then reload all segment registers and `CS` |
| Enabling paging without identity-mapping the current code | triple fault at the instruction after `mov cr0` | identity map the switch code (and the stack, and the GDT) |
| Page tables not 4 KiB aligned, or not zeroed | strange mappings, #PF on addresses you never mapped, or reserved-bit #PF (error bit 3) | `.align 4096` / `align 4096`; zero `.bss` yourself |
| Setting NX (bit 63) without `EFER.NXE` | #PF with the RSVD bit (error code bit 3) | set `EFER.NXE` before using bit 63 |
| Forgetting the U/S bit on *upper* levels | user access to a user page still faults (#PF error 5 or 7) | permissions are the AND of all levels: set U on the PML4/PDPT/PD entries above user pages |
| Changing a page-table entry without `invlpg` | the old mapping keeps being used for a while | `invlpg` the page (or reload CR3); shoot down other CPUs' TLBs |
| `cpuid` (or `rdmsr`, `mul`, `div`) clobbering a register you still need | wrong CR3, wrong pointer, crash only on some CPUs | `cpuid` writes EAX, EBX, ECX, EDX; save what you need (section 7.5) |
| Trying to set `CR4.LA57` in long mode | #GP | choose 4- or 5-level paging before enabling paging |
| QEMU `-kernel` with a 64-bit ELF Multiboot kernel | `Cannot load x86-64 image, give a 32bit one` | `objcopy -O elf32-i386`, or use the a.out kludge (flag bit 16) with a flat binary |
| Multiboot 2 kernel with QEMU `-kernel` | `Error loading uncompressed kernel without PVH ELF Note` | QEMU only implements Multiboot 1 (and PVH); boot Multiboot 2 through GRUB |
| PIC not remapped | the first timer interrupt runs the #DF handler (vector 8) | remap IRQs 0–15 to 0x20–0x2F, or mask the PIC completely |
| No EOI | exactly one interrupt, then silence | EOI to the PIC (`out 0x20, 0x20`) or write 0 to the APIC EOI register |
| Kernel code compiled with the red zone | random corruption of locals when interrupts arrive | `-mno-red-zone` |
| Kernel code using SSE without enabling or saving it | #UD on the first `movaps`/`movups` (struct copies!) or corrupted user registers | `-mgeneral-regs-only` (or enable `CR4.OSFXSR` and save the state on every switch) |
| `va_arg(ap, long)` for an `int` argument | printf prints huge numbers sometimes | read with the promoted type of the argument (`int`), handle `l` properly |
| Missing `memcpy`/`memset` in freestanding code | `undefined reference to memset` from code that never calls it | provide them; the compiler emits calls for struct copies and initialization |
| Forgetting that #DF needs its own stack | a kernel stack overflow reboots the machine (triple fault) | give #DF (and NMI, #MC) an IST stack |
| Assuming every exception pushes an error code (or none does) | `iretq` returns to a garbage address | push a dummy 0 for vectors without one; pop the error code before `iretq` |
| `iretq` to ring 3 with a wrong RPL in CS/SS, or a kernel-only page | #GP at `iretq`, or #PF right after | CS = user code selector with RPL 3, SS = user data selector with RPL 3; pages mapped with U at every level |
| `TSS.RSP0` pointing to the stack you are using | kernel data overwritten when an interrupt comes from ring 3 | a separate kernel stack per thread for RSP0 |
| GDT order wrong for `sysret` | `sysret` loads a data segment as CS: #GP or wrong mode | user data at STAR[63:48]+8, 64-bit user code at +16 |
| Forgetting `EFER.SCE` | `syscall` raises #UD | set bit 0 of `IA32_EFER` |
| Trusting user pointers in system calls | user programs read or write kernel memory through the kernel | check ranges (`access_ok`), copy with fault-tolerant routines |
| UEFI: printing or allocating between `GetMemoryMap` and `ExitBootServices` | `ExitBootServices` fails with `EFI_INVALID_PARAMETER` | get the map last, call `ExitBootServices` immediately, retry once if it fails |
| UEFI: walking the memory map with `sizeof(EFI_MEMORY_DESCRIPTOR)` | garbage entries | step by the returned `DescriptorSize` |
| UEFI: wrong calling convention for firmware calls | crashes inside the firmware | Microsoft x64 ABI: `__attribute__((ms_abi))` or a Windows target; 32 bytes of shadow space; 16-byte aligned RSP |
| OVMF debug build without a debug console | 25–40 s boot under TCG | add `-debugcon file:debug.log -global isa-debugcon.iobase=0x402` |
| Exiting QEMU before slow output is flushed | the last characters are missing (SeaBIOS sercon) | wait a little, or write to the UART directly |
| A software breakpoint in code that is loaded or remapped later | GDB never stops | `hbreak` |

---

## 21. Cheat sheet

```asm
# ---- 16-bit boot sector skeleton (NASM) ----
#   bits 16 / org 0x7C00 / xor ax,ax / mov ds,ax / mov ss,ax / mov sp,0x7C00 / ...
#   times 510-($-$$) db 0 / dw 0xAA55

# ---- protected mode (from real mode) ----
    cli
    lgdt    [gdt_desc]
    mov     eax, cr0
    or      eax, 1                      # CR0.PE
    mov     cr0, eax
    jmp     0x08:pmode                  # NASM; GAS: ljmp 0x08, offset pmode

# ---- long mode (from 32-bit protected mode, paging off) ----
    mov     eax, offset pml4            # identity-mapped page tables
    mov     cr3, eax
    mov     eax, cr4
    or      eax, 1 << 5                 # CR4.PAE   (and 1 << 12 for LA57, now or never)
    mov     cr4, eax
    mov     ecx, 0xC0000080             # IA32_EFER
    rdmsr
    or      eax, (1 << 8) | (1 << 11)   # LME, NXE      (SCE = bit 0 for syscall)
    wrmsr
    mov     eax, cr0
    or      eax, (1 << 31) | (1 << 16)  # PG, WP
    mov     cr0, eax
    lgdt    [gdt64_ptr]
    ljmp    0x08, offset long_mode      # CS with L = 1

# ---- reload CS in 64-bit mode ----
    push    0x08
    lea     rax, [rip + 1f]
    push    rax
    lretq
1:
```

GDT descriptors:

| Value | Segment |
|---|---|
| `0x00CF9A000000FFFF` | 32-bit code, ring 0, 4 GiB |
| `0x00AF9A000000FFFF` | 64-bit code, ring 0 |
| `0x00CF92000000FFFF` | data, ring 0 |
| `0x00AFFA000000FFFF` | 64-bit code, ring 3 |
| `0x00CFF2000000FFFF` | data, ring 3 |
| `0x00009A000000FFFF` | 16-bit code (for returning to real mode) |
| type `0x89` in a 16-byte descriptor | available 64-bit TSS |

Page-table entry flags: `P=0x1 RW=0x2 US=0x4 PWT=0x8 PCD=0x10 A=0x20 D=0x40 PS=0x80 G=0x100 NX=1<<63`. Index of level *L* (PML4 = 4): `(va >> (12 + 9*(L-1))) & 511`.

IDT gate: `offset[15:0] | selector << 16 | ist << 32 | type_attr << 40 | offset[31:16] << 48`, then `offset[63:32]`; `type_attr` = `0x8E` (interrupt gate, DPL 0), `0xEE` (DPL 3), `0x8F` (trap gate).

Exceptions with an error code: 8, 10, 11, 12, 13, 14, 17, 21, 29, 30. #PF error bits: P W U RSVD I/D PK SS. Selector error code: `index << 3 | TI << 2 | IDT << 1 | EXT`.

Registers and MSRs:

| What | Where |
|---|---|
| long mode on/active | `EFER.LME` (bit 8) / `EFER.LMA` (bit 10), MSR `0xC0000080` |
| syscall | `EFER.SCE`; `STAR` `0xC0000081` = sysret base << 48 \| kernel CS << 32; `LSTAR` `0xC0000082` = entry; `FMASK` `0xC0000084` = RFLAGS bits to clear |
| FS/GS base | `0xC0000100` / `0xC0000101`; `KERNEL_GS_BASE` `0xC0000102` (`swapgs`) |
| local APIC | `IA32_APIC_BASE` `0x1B`; MMIO `0xFEE00000`: ID `0x20`, EOI `0xB0`, SVR `0xF0`, LVT timer `0x320`, initial count `0x380`, current `0x390`, divide `0x3E0` |
| page fault address | `CR2` |

Ports: COM1 `0x3F8` (LSR `0x3FD`, bit 5 = ready), PIC `0x20/0x21`, `0xA0/0xA1` (EOI = `0x20`), PIT `0x40`/`0x43` (`0x36` = channel 0 mode 3, divisor 1193182/Hz), CMOS `0x70/0x71`, PCI `0xCF8/0xCFC`, fast A20 `0x92`, QEMU exit `0xF4` (with the device), QEMU debugcon `0xE9`/`0x402`.

QEMU:

```sh
qemu-system-x86_64 -drive format=raw,file=disk.img -display none -serial stdio \
    -device isa-debug-exit,iobase=0xf4,iosize=0x04 -no-reboot          # BIOS boot
qemu-system-x86_64 -kernel kernel.bin -append "args" ...               # Multiboot 1 / bzImage / PVH
qemu-system-x86_64 -bios /usr/share/qemu/ovmf-x86_64-4m.bin -drive format=raw,file=fat:rw:esp \
    -debugcon file:debug.log -global isa-debugcon.iobase=0x402 ...    # UEFI (esp/EFI/BOOT/BOOTX64.EFI)
... -d int,cpu_reset -D log.txt          # exceptions and triple faults
... -s -S   /  gdb -ex 'target remote :1234' kernel.elf   /   target remote | qemu... -gdb stdio
```

Builds:

```sh
nasm -f bin boot.asm -o boot.img                                   # raw boot sector / flat binary
gcc -c mb.S && ld -n -T linker.ld mb.o -o k.elf && objcopy -O elf32-i386 k.elf k32.elf   # Multiboot ELF
objcopy -O binary kernel.elf kernel.bin                             # flat image (a.out kludge)
clang -target x86_64-unknown-windows -ffreestanding -mno-red-zone -c main.c -o main.obj
ld -m i386pep --subsystem 10 -e efi_main -nostdlib main.obj -o BOOTX64.EFI          # UEFI app
gcc -E -P -x c linker.lds.S -o linker.ld                            # preprocessed linker script
```

Kernel C flags: `-ffreestanding -fno-pic -mcmodel=kernel -mno-red-zone -mgeneral-regs-only -fno-stack-protector -fno-asynchronous-unwind-tables -fcf-protection=none`, link with `-nostdlib -static -no-pie -z max-page-size=0x1000`.

---

## 22. Official references

- Intel® 64 and IA-32 Architectures Software Developer's Manual, Volume 3 (System Programming Guide): protected mode, paging, interrupts, APIC, VMX, SMM — <https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html>
- AMD64 Architecture Programmer's Manual, Volume 2: System Programming (long mode, SVM, SEV) — <https://www.amd.com/en/search/documentation/hub.html> (document 24593)
- Intel *5-Level Paging and 5-Level EPT* white paper and the FRED specification — linked from the SDM page above
- Multiboot Specification 0.6.96 — <https://www.gnu.org/software/grub/manual/multiboot/multiboot.html>; Multiboot2 — <https://www.gnu.org/software/grub/manual/multiboot2/multiboot.html>
- UEFI Specifications — <https://uefi.org/specifications>
- Linux x86 boot protocol — <https://docs.kernel.org/arch/x86/boot.html>; x86-64 memory map — <https://docs.kernel.org/arch/x86/x86_64/mm.html>; 5-level paging — <https://docs.kernel.org/arch/x86/x86_64/5level-paging.html>; FRED — <https://docs.kernel.org/arch/x86/x86_64/fred.html>
- Linux entry code — `arch/x86/entry/entry_64.S`; vectors — `arch/x86/include/asm/irq_vectors.h`; segments — `arch/x86/include/asm/segment.h` (<https://git.kernel.org/>)
- KVM API — <https://docs.kernel.org/virt/kvm/api.html>
- QEMU documentation: invocation — <https://www.qemu.org/docs/master/system/invocation.html>; GDB usage — <https://www.qemu.org/docs/master/system/gdb.html>; `isa-debug-exit` and the other devices — `qemu-system-x86_64 -device help`
- OVMF / EDK II — <https://github.com/tianocore/edk2/tree/master/OvmfPkg>
- NASM manual — <https://www.nasm.us/doc/>; GNU `as` and `ld` manuals — <https://sourceware.org/binutils/docs/>
- OSDev wiki (community documentation of PC hardware: 8259 PIC, PIT, APIC, 16550, PCI, A20, E820) — <https://wiki.osdev.org/>
- Datasheets: Intel 8259A PIC, Intel 8254 PIT, National Semiconductor/TI PC16550D UART, PCI Local Bus Specification 3.0 (PCI-SIG)
- The ARM64 counterpart: section 29 of the [ARM64 assembly guide](../arm64-assembly-guide.md)
