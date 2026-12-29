# F64 GCC + Linux — setup and backend skeleton assessment

29 December 2026. Jeff approved: fork GCC and Linux, do what's
necessary. Estimates are labelled, from the 29 Dec feasibility
report (sessions ≈ focused half-days of agent work + Jeff review).

## Done tonight

- Forks exist: https://github.com/hipparchus2000/gcc (from
  gcc-mirror/gcc, master) and https://github.com/hipparchus2000/linux
  (from torvalds/linux, master, ec4bfec 28 Dec 2026).
- Branch `f64` created on both forks from master
  (gcc 3ddea079, linux ec4bfec8). All F64 work goes on `f64`;
  master stays a clean upstream mirror for rebasing.
- No local clone taken: both trees are gigabytes and nothing needs
  them until backend work starts. Shallow/sparse clone then.
- ABI freeze candidate: F64-ABI-FREEZE.md (same folder).

## Honest assessment (unchanged from feasibility report)

GCC is the most expensive native route: est. 20–40 sessions GCC
backend + 15–30 binutils (BFD/opcodes/gas/ld), because GCC emits
assembly text and needs a whole binutils port first. LLVM est.
15–30 MVP / 40–80 full; rv2f64 hardening 2–4 and already runs
FreeRTOS+lwIP 15/15 in simulation. Jeff asked for GCC anyway;
forks cost nothing to hold, and GCC remains useful for differential
testing. Recommendation stands: **do not start the backend now.**
Sequence: rv2f64 hardening → 12 Jan 2027 Linux translator
experiment (emulator, demonstration) → ABI freeze decisions →
only then, gated on funding + DDR/SD bring-up, backend skeleton.

## Backend skeleton, when started (order matters)

1. binutils: `bfd/cpu-f64.c`, opcodes disassembler, gas config,
   ld emulation, ELF relocations per ABI freeze item 3.
   Gate: assemble/link/objdump a hand-written hello, run in emulator.
2. GCC: `gcc/config/f64/` — f64.md machine description (integer
   core first), f64.h/f64.cc target hooks, register classes,
   calling convention per ABI freeze, libgcc (mul/div/soft-float).
   Gate: freestanding C hello in emulator; then FreeRTOS suite
   rebuilt natively, transcript diffed against rv2f64 golden.
3. libc: musl port (smaller than glibc, static first).
   Gate: printf + malloc + file I/O on emulator.
4. Linux: `arch/f64` modelled on arch/riscv, applying the audit
   deltas (sstatus, SPP, ptbr, no SBI, timer/PLIC direct),
   device tree, initramfs to shell in emulator first.
   Hardware gated on DDR+SD (queued); Tang bitstream has 64 KiB
   BRAM, Linux needs megabytes.
5. Testing at every stage: c-testsuite, GCC torture execute subset
   at -O0..-O2, Csmith differential vs host clang, ABI layout tests.
   Mismatches become regression tests before fixes.

## Queue entry

Later project, behind: F00 PSRAM, Piranha SD+DDR, F64 in-order
HDMI+SD, BareMetalMind slices, rv2f64 hardening, 12 Jan Linux
translator experiment. Revisit when funding (NLnet 397 / Innovate
UK) or DDR bring-up lands. Upstreaming unrealistic pre-silicon;
carry the `f64` branches and rebase master occasionally.
