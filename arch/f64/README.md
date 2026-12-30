# arch/f64 — skeleton, not a port yet

30 Dec 2026. This directory is the minimal `ARCH=f64` entry point
(Kconfig, Makefile, defconfig) modelled on `arch/riscv`. It does
**not** build a kernel and nothing here boots. It exists so the
queue position GCC → Linux → Buildroot has a concrete starting
point and so the plan in `../../LINUX-PORT-PLAN.md` has somewhere
to land, file by file, each behind its gate.

Rules carried from the rest of the F64 toolchain work:

- No `select ARCH_HAS_*` / `ARCH_SUPPORTS_*` until the code exists
  and is tested. A select is a claim.
- No copied RISC-V code with the names changed where F64 differs:
  audit deltas are sstatus/SPP handling, ptbr page tables, no SBI
  (timer and PLIC are direct), provisional ELF machine 0xFE64.
- Emulator first (initramfs to shell), hardware only after DDR+SD
  bring-up; the 64 KiB BRAM Tang bitstream cannot hold Linux.
- Warnings as errors; every stage gate is a transcript/test, not
  "it compiled".
