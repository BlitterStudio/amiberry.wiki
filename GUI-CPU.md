# CPU Panel

![PanelCPU](images/panel_cpu.png)

Configures the emulated Motorola 680x0 processor, floating-point unit, memory management unit, JIT compiler, and CPU speed settings.

## CPU

### CPU Model
Selects the 680x0 processor to emulate:
* **68000** — Original Amiga 500/1000/2000 CPU
* **68010** — Slightly faster variant of the 68000, used in some accelerators
* **68020** — 32-bit CPU used in the Amiga 1200
* **68030** — Amiga 3000/4000 CPU; includes an MMU
* **68040** — Faster 32-bit CPU with integrated FPU and MMU
* **68060** — Fastest Amiga CPU

### 24-bit addressing
* Restricts the address bus to 24 bits, matching the original A500/A1200 hardware
* Required for compatibility with software that relies on the 24-bit address space
* Disable when using Zorro III (Z3) RAM expansions

### More compatible
* Emulates the prefetch pipeline of the 68000/010, and the prefetch and instruction cache of the 68020 and later (slower)
* Required for some timing-sensitive games and for programs that modify their own code
* Always on in cycle-exact modes, and always off for a 68040 or 68060 with the JIT

### Unimplemented CPU emu
* Emulates unimplemented 68060 instructions in software
* Only available when the 68060 CPU model is selected without JIT

### Data cache emulation
* Emulates the CPU data cache present in 68030 and later processors
* Required for some 68030+ software; only available when JIT is disabled

### JIT
* Enables Just-In-Time compilation of 68k code to native host code
* Greatly speeds up CPU emulation but reduces compatibility
* Requires a 68020 or higher CPU model with 32-bit addressing

## MMU

### None
* Disables Memory Management Unit emulation

### MMU
* Enables full MMU emulation
* Required for operating systems that use virtual memory (e.g., NetBSD, Linux/m68k)

### EC
* Enables the EC (Economy) variant of the MMU, which has a reduced address bus

## FPU

### None
* Disables the Floating Point Unit

### 68881
* External Motorola 68881 FPU; used with 68020 or 68030 CPUs

### 68882
* External Motorola 68882 FPU; faster version of the 68881

### CPU internal
* Uses the FPU built into the 68040 or 68060 CPU

### More compatible
* Applies to the Host FPU core. Rounds results to the FPCR precision and compares special values like the 68k, at some cost in speed
* The Exact core always does this, so the option is disabled when Exact is selected, or when Automatic picks Exact (see below)

### FPU core
* **Automatic** — Uses Exact unless JIT FPU support is on, in which case it uses Host
* **Host (64-bit)** — Uses the host's 64-bit double precision. Faster, most of all with JIT FPU support
* **Exact (80-bit)** — Computes in 80-bit extended precision like a real 68881/68882/68040/68060. With the JIT, FPU-heavy programs (for example 3D rendering) run several times slower than with the Host core. The panel shows a warning below the combo when Exact is selected with the JIT on
* The configuration option is `fpu_core` (`auto`, `host`, `exact`). Older configurations that set `fpu_softfloat=true` select Exact

### FPU timing in cycle-exact mode
* Amiberry 8.6.0 and later charge each FPU instruction its execution time from the Motorola timing tables when cycle-exact emulation runs a 68020 or later. Earlier versions gave FPU instructions no time beyond their bus accesses
* There is no setting for this

### Unimplemented FPU emu
* Emulates unimplemented FPU instructions in software
* Only available when an FPU is selected and JIT is disabled

## CPU Speed

### Fastest Possible
* Runs the CPU as fast as the host system allows
* Best for Workbench use and applications; not suitable for most games

### Approximate A500/A1200 or cycle-exact
* Matches the original Amiga CPU speed
* Required for most games and demos

### CPU Speed (slider)
* Fine-tunes the CPU speed as a percentage offset from the base speed
* Range: -90% to +500%; disabled when cycle-exact mode is active

### CPU Idle (slider)
* Controls how aggressively the emulator yields CPU time when the emulated CPU is idle
* Range: 0% to 100%; higher values reduce host CPU usage at the cost of emulation responsiveness (available when "Fastest Possible" is selected)

## Cycle-Exact CPU Emulation Speed

### CPU Frequency
* Sets the clock multiplier for cycle-exact or compatible emulation
* Options: 1x, 2x (A500), 4x (A1200), 8x, 16x
* A read-only field next to the combo shows the resulting frequency in MHz

### Multi-threaded CPU
* Runs the CPU emulation on a thread of its own while the main thread runs the chipset
* On by default (`cpu_threaded`). Amiberry uses the thread automatically for a 68020 or later at the **Fastest Possible** speed, when the host has two or more usable CPU cores and neither cycle-exact nor PPC emulation is active. More compatible mode, the MMU and any FPU do not prevent it
* Beam racing, the GDB server and an active freezer cartridge (Action Replay and similar) keep the CPU on the main thread
* A guest that floods the hardware with accesses can also move the CPU back to the main thread for a while
* The checkbox is available only when the CPU model and speed allow the thread. Clearing it keeps the CPU on the main thread. A change takes effect without a restart

## PowerPC CPU Options

### PPC CPU emulation
* Enables PowerPC CPU emulation for CyberStorm PPC or Blizzard PPC accelerator boards
* Requires a 68040 or higher CPU model

### PPC implementation
* Selects the PPC backend.
* **Automatic** tries QEMU first when QEMU-UAE plugin support is compiled in, then falls back to another available implementation.
* **Dummy** provides a fallback implementation only.
* **PearPC** uses the built-in PearPC-derived implementation when available.
* **QEMU** requires a compatible external `qemu-uae` plugin in the configured plugins directory.
* See [QEMU-UAE PPC Plugin](QEMU-UAE-PPC-Plugin) for plugin placement, build options, and troubleshooting.

### Stopped M68K CPU idle mode (slider)
* Controls how much host CPU time is used when the M68K is stopped waiting for the PPC
* Range: 0–10; only active when PPC emulation is enabled

## x86 Bridgeboard CPU options

### CPU Speed (slider)
* Adjusts the speed of the emulated x86 bridgeboard CPU as a percentage
* Only active when an x86 bridgeboard is configured

## Advanced JIT Settings

### Cache size (slider)
* Sets the size of the JIT translation cache
* Range: 0 (disabled) to 5 steps (1 MB, 2 MB, 4 MB, 8 MB, 16 MB)
* The current size in MB is shown next to the slider

### FPU Support
* Enables JIT compilation for FPU instructions

### Constant jump
* Enables a JIT optimization for constant branch targets

### Hard flush
* Flushes the entire JIT cache on every reset or resize

### No flags
* Skips updating CPU status flags in compiled code; faster but less compatible

### Catch exceptions
* Catches memory access faults in JIT-compiled code

### Memory Access
* **Direct** — JIT accesses emulated memory directly; faster but less compatible
* **Indirect** — JIT uses indirect memory access; slower but more compatible
* While the emulation runs with Direct selected, a warning below the buttons says when Indirect is used instead: until the next reset, or because the memory configuration does not allow direct access
