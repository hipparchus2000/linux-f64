# F64 Linux port plan

30 Dec 2026. Queue position: GCC backend → **Linux** → Buildroot.
Local work only; nothing pushed. Companion: `BUILDROOT-PORT-PLAN.md`
in the parent toolchain directory (not in this tree).

## Assessment of the existing f64 branch (verified 30 Dec 2026)

- `github.com/hipparchus2000/linux-f64`: `master` = `ec4bfec84a86`,
  `f64` = `dc6a169d4e3f` (ls-remote).
- The `f64` branch is exactly **one commit** on top of master:
  `dc6a169d4 "F64: Linux port plan and assessment (29 Dec 2026)"`,
  adding only `F64-PLAN.md` (59 lines). No arch code, no config,
  no patches to shared code. Clean base to build on; nothing to
  salvage or undo.
- Base kernel: Makefile `VERSION=7 PATCHLEVEL=4`, with 7.5-rc1
  merge commits on top (master `ec4bfec8` is a scsi-misc merge).
  Treat as "7.4 + early 7.5 merge window", not a release.
- `F64-PLAN.md` (29 Dec) said do not start the backend then;
  Jeff reversed that 30 Dec (GCC started, binutils port built and
  its delta pushed, all five ABI recommendations approved
  14:09 GMT). This plan supersedes the sequencing in F64-PLAN.md,
  not its technical audit deltas.
- Local clone: shallow (depth 50) + blob-filtered + sparse,
  branch `f64`, in `linux-f64/` beside the GCC/binutils work.
  Sparse set: `arch/riscv include scripts kernel lib mm init`
  (179 MB on disk). Widen with `git sparse-checkout add <dir>`
  as stages need `drivers/`, `fs/`, `net/`, `Documentation/`.
  Note: a sparse tree cannot do a full kernel build until the
  missing directories are added; that is deliberate for now.

## Model and known deltas

Model is `arch/riscv` (checked out in this tree). F64 is not
RISC-V; copy structure, not assumptions. Known audit deltas
(from F64-PLAN.md / ABI decisions, to re-verify against the ISA
spec before writing code — no CSR numbers or MMIO addresses are
asserted in this plan):

- Privilege/trap CSRs differ: sstatus/SPP handling is F64's own.
- Page tables rooted in `ptbr`, format TBD from ISA spec.
- **No SBI**: no firmware call layer. Timer and PLIC are
  programmed directly by the kernel; there is no OpenSBI stage.
  Boot contract (who loads the kernel, in what mode, with what
  in which registers, DTB pointer where) is an open decision.
- ELF identity provisional: `EM_F64_PROVISIONAL 0xFE64`, flagged
  unverified in every emitted object (ABI decision 3). Kernel
  `elf.h` must use the same value as binutils/GCC or module and
  binfmt loading will disagree. Assignment/application is a
  separate later step.
- ABI (approved 30 Dec): hard-FP in v8–v15 args/return,
  v16–v23 callee-saved; RV64 psABI varargs/aggregate rules;
  DWARF GPR 0–31, v 32–63, k 64–71, pc 72, fcsr 73; long double
  IEEE binary128 soft; TLS initial/local-exec only, tp=r4.
  Kernel context is no-FP regardless; FP/vector state save is
  for user tasks (`sstatus.FS=0` at reset traps FP — ISA §7
  per GCC prep notes).
- Syscall numbers: bare-metal hello already uses RISC-V Linux
  ecall numbers. Adopting the asm-generic/riscv numbering for
  Linux is the obvious default but is a decision to record,
  not an accident to inherit.
- Hardware gate: Linux needs megabytes. Tang bitstream has
  64 KiB BRAM; hardware boot is gated on DDR+SD bring-up.
  Emulator first, always.

## Skeleton landed with this plan (local commit, not pushed)

- `arch/f64/Kconfig` — `64BIT`/`F64` def_bool, `MMU` prompt
  default y, **no** `ARCH_HAS_*` selects (none implemented).
- `arch/f64/Makefile` — `BITS=64`, `UTS_MACHINE=f64`,
  `KBUILD_LDFLAGS += -melf64f64` (binutils emulation name),
  `head-y`/`core-y`/`libs-y` pointing at not-yet-existing dirs.
  `-mabi` deliberately commented out: ABI naming TBD in GCC.
- `arch/f64/configs/defconfig` — near-empty on purpose.
- `arch/f64/README.md` — skeleton-not-a-port warning + rules.
- Empty stage directories are **not** committed (git does not
  track them); they appear when their first file lands.

Not verified: `make ARCH=f64 defconfig` has not been run.
Running the cloned kernel build system, and any build at all,
waits for (a) Jeff's go-ahead to execute the cloned tree, per
the pattern on the binutils/GCC clones, and (b) a working
`f64-*-gcc` from the GCC slice. Kconfig syntax above is
hand-checked against `arch/riscv/Kconfig` only.

## File list by stage (arch/riscv analogue in brackets)

Stage L1 — configures and links an empty-ish vmlinux in emulator
- `arch/f64/kernel/head.S`, `vmlinux.lds.S`, `setup.c`,
  `Makefile` [kernel/head.S, vmlinux.lds.S, setup.c]
- `arch/f64/include/asm/{asm.h,csr.h,ptrace.h,thread_info.h,
  current.h,page.h,pgtable.h,mmu.h,elf.h,setup.h,io.h,
  barrier.h,atomic.h,cmpxchg.h,bitops.h,delay.h,uaccess.h,
  syscall.h,unistd.h}` + `include/uapi/asm/{unistd.h,ptrace.h,
  sigcontext.h,elf.h}` + `include/asm/Kbuild` generic-y list
- `arch/f64/mm/{init.c,fault.c,pgtable.c}` [mm/]
- `arch/f64/lib/{memcpy.S,memset.S,memmove.S}` or generic-y
  equivalents first [lib/]
- Gate: `ARCH=f64 defconfig` + build with warnings-as-errors for
  arch code; vmlinux links; emulator reaches `start_kernel`
  banner on early UART. Transcript kept.

Stage L2 — traps, interrupts, timer, console
- `arch/f64/kernel/{entry.S,trap.c,irq.c,process.c,signal.c,
  ptrace.c,syscall_table.c,asm-offsets.c,time.c}` [same names]
- irqchip driver for PLIC-direct (`drivers/irqchip/irq-f64-plic.c`
  or arch-local first), clocksource/clockevent for direct timer
  (`drivers/clocksource/timer-f64.c`) — no SBI anywhere.
- Earlycon/UART driver for the F64 UART (16550-compatible? TBD).
- Gate: timer tick + interrupt-driven console in emulator;
  `panic` path and oops register dump readable.

Stage L3 — userspace
- Syscall entry/exit complete, `arch/f64/kernel/{entry-common.c,
  vdso/}` (vDSO later; not L3-blocking), ELF binfmt with
  provisional machine value, FP/vector context switch
  (`kernel/fpu.S` analogue), signal frames.
- Needs musl port (separate tree/queue item) + GCC hard-FP ABI.
- Gate: static musl hello, then busybox initramfs to shell in
  emulator. This is the first "Linux runs" claim allowed.

Stage L4 — device tree, SMP, real drivers
- `arch/f64/boot/dts/` + DT bindings doc, OF selects in Kconfig
  in the same commit; SMP (`kernel/smp.c`, cpu_ops without SBI —
  secondary-hart bring-up mechanism TBD from hardware),
  SD/block, Ethernet (queued F64 Ethernet), HDMI/fb later.
- Gate: same initramfs shell on DDR hardware via SD; DT describes
  the actual board, not the emulator.

Stage L5 — distro
- Buildroot `f64` arch + defconfig (see BUILDROOT-PORT-PLAN.md),
  rootfs on SD, kernel+DTB+rootfs image recipe.
- Gate: cold boot to login on hardware from SD, repeatable.

Later/optional, each its own decision: modules (needs ELF
relocation handling in `kernel/module.c` + GOT/TLS in binutils),
KASLR, perf, kexec, EFI, nommu variant, upstreaming (unrealistic
pre-silicon; carry branch, rebase master occasionally).

## Blockers / decisions needed before L1 code

1. GCC backend produces a working `f64-*-gcc` + agreed `-mabi`
   spelling and kernel code model (medany equivalent?).
2. ISA facts verified from spec, not memory: trap entry/return,
   CSR map (sstatus/SPP/sepc/stvec/scause equivalents), ptbr
   page-table format + TLB flush, PLIC + timer MMIO map, UART
   type/address, secondary-hart start, cache maintenance ops.
3. Boot contract: loader (emulator / SD bootloader / LenaOS?),
   privilege mode at entry, DTB location convention, load address
   (bare-metal TEXT_START is 0x10000; kernel address TBD).
4. Syscall numbering decision recorded (riscv/asm-generic clone
   vs F64-native).
5. Jeff go-ahead to run/build the cloned kernel tree (execution
   check pattern), and later to push the `f64` branch. Local
   commits only until then.
6. musl port queue position (needed at L3, not before).

## Estimates (labelled, agent sessions + Jeff review)

L1: 3–6 sessions. L2: 3–6. L3: 4–8 (musl excluded).
L4: gated on DDR/SD hardware, not estimable until bring-up.
These assume GCC+binutils already work; they are not a promise.
