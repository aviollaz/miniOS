# miniOS

A small 32-bit x86 operating system in C and assembly: a
bootloader-loaded kernel that switches from real mode to protected mode, sets up
segmentation, interrupts and paging, and runs **four user tasks concurrently** with a
preemptive scheduler.

Built for the System Programming workshop of *Arquitectura y Organización de
Computadoras* (Computer Science, University of Buenos Aires), on top of the course's
starter skeleton.

<p align="center">
  <img src="docs/minios.gif" width="720" alt="miniOS running in QEMU: three Matrix tasks and a Game of Life task, each in its own quadrant">
  <br><sub>Running in QEMU. Each quadrant is a separate ring-3 task with its own page directory; the
  scheduler switches between them on every timer tick ("Corriendo" marks the task on the CPU, "Ticks" is the timer count).</sub>
</p>

## Boot sequence

```mermaid
flowchart LR
    A[BIOS loads<br/>bootloader] --> B[kernel.asm<br/>real mode, 16-bit]
    B --> C[Enable A20<br/>load GDT]
    C --> D[Protected mode<br/>32-bit]
    D --> F[Paging on<br/>kernel identity-mapped]
    F --> G[TSS, scheduler, tasks<br/>page directory per task]
    G --> E[IDT + PIC remap<br/>exceptions, timer, keyboard]
    E --> H[Enable interrupts<br/>jump to idle task]
    H --> I((Scheduler<br/>on every tick))
    I --> T1[Task 1] & T2[Task 2] & T3[Task 3] & T4[Task 4]
```

### Privilege and memory layout

```mermaid
flowchart TB
    subgraph R3["Ring 3 · user tasks"]
        T["Task code + stack<br/>(own page directory)"]
        S["Shared area<br/>mapped on first access (page fault)"]
    end
    subgraph R0["Ring 0 · kernel"]
        K["Kernel code/data<br/>identity-mapped in every directory"]
        V["Video memory"]
    end
    T -- "int 88 (draw syscall)" --> K
    K --> V
    T -. "#PF on first touch" .-> K
    K -. "maps page" .-> S
```

## What it does

- **Boot and mode switch.** `kernel.asm` enables the A20 line, loads a GDT and jumps
  from 16-bit real mode into 32-bit protected mode.
- **Segmentation.** Flat code and data segments for ring 0 (kernel) and ring 3 (user
  tasks), plus one TSS descriptor per task (`gdt.c`, `tss.c`).
- **Interrupts.** An IDT with handlers for CPU exceptions, the timer (IRQ 0) and the
  keyboard (IRQ 1), with the 8259 PIC remapped so hardware interrupts don't collide
  with exceptions (`idt.c`, `isr.asm`, `pic.c`).
- **Paging.** Identity-mapped kernel memory and a separate page directory per task,
  so each task runs in its own address space (`mmu.c`). A page-fault handler maps a
  shared memory area **on demand** the first time a task touches it.
- **Preemptive scheduling.** On every clock tick the scheduler picks the next runnable
  task and switches to it through its TSS (`sched.c`). Tasks can be paused and resumed.
- **System calls.** Tasks run in ring 3 and draw to their region of the screen through
  a software interrupt (`int 88`) instead of touching video memory directly.
- **User tasks.** The default build runs three instances of a "Matrix" rain animation
  and one Game of Life, side by side. Pong, Snake and a typing test are also in
  `src/tareas/` and can be swapped in from the `Makefile` (`TASKA`/`TASKB`).

## What I wrote and what came with the course

The course hands out a skeleton: the build, the bootloader, headers with the hardware
structures, helpers, and files where some functions are only declared, with `COMPLETAR`
comments ("complete this") saying what each one must do. Some of them are still in the
code, next to what I wrote.

| Part | Course skeleton | My work |
|---|---|---|
| Boot (`kernel.asm`) | Step-by-step comments, A20 routines (`a20.asm`), print macros | The real-to-protected mode switch, segment registers, kernel stack, initialization order, and reprogramming the PIT to change the timer frequency |
| GDT (`gdt.c`) | Descriptor struct and null descriptor | Ring 0 and ring 3 code/data descriptors |
| Interrupts (`idt.c`, `idt.h`, `pic.c`) | Entry macros to complete, exception names | IDT gates for exceptions, timer, keyboard and the two syscalls (ring 3 for those), and the PIC remap (`pic_reset`, `pic_enable`) |
| Paging (`mmu.c`) | Function signatures and their specifications | All of it: kernel identity mapping, `mmu_map_page`/`unmap`, `copy_page`, a page directory per task, and the on-demand page-fault handler |
| Tasks (`tss.c`) | TSS structure and table | TSS descriptors in the GDT and each user task's TSS, with its own address space and ring 0 stack |
| Interrupt handlers (`isr.asm`) | Macros and the register dump for exceptions | The timer handler (acknowledge the PIC, ask the scheduler, switch tasks through their TSS), the page-fault handler and the syscalls |
| Scheduler, screen, keyboard (`sched.c`, `tasks.c`, `screen.c`, `keyboard_input.c`) | Provided | |
| User tasks (`tareas/`) | Runtime (`task_lib.h`, `syscall.h`) and the other example tasks | The Matrix rain task (`taskMatrix.c`) |

## Project layout

| File | Responsibility |
|---|---|
| `kernel.asm` | Entry point, A20, protected-mode switch, initialization order |
| `gdt.c` / `gdt.h` | Global Descriptor Table |
| `idt.c`, `isr.asm`, `pic.c` | Interrupt table, handlers and PIC setup |
| `mmu.c` | Page directories, page mapping and the page-fault handler |
| `tss.c`, `sched.c`, `tasks.c` | Task state segments, scheduler and task creation |
| `keyboard_input.c`, `screen.c` | Keyboard decoding and text-mode output |
| `tareas/` | User-space tasks and their small runtime (`task_lib.h`, `syscall.h`) |

## Building and running

Requirements (Linux): `gcc` with 32-bit support (`gcc-multilib`), `nasm`,
`qemu-system-i386`, `gdb`, `mtools` and `bzip2`.

```bash
cd src
make gdb
```

This builds the kernel and tasks, writes them to a floppy image, starts QEMU paused
and attaches GDB to it. Type `continue` (or `c`) in GDB to boot. To rebuild only the
image without running it, use `make image`.

To boot it straight away, without the debugger:

```bash
cd src
make image
qemu-system-i386 -drive format=raw,if=floppy,file=diskette.img
```
