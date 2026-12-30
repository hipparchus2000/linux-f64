# SPDX-License-Identifier: GPL-2.0
#
# arch/f64/Makefile -- SKELETON ONLY (30 Dec 2026).
# Modelled on arch/riscv/Makefile, reduced to what is true today:
# 64-bit, little-endian, binutils emulation elf64f64 (see the
# binutils-f64 port, ld/emulparams/elf64f64.sh, TEXT_START 0x10000
# for bare-metal; kernel load address is a later decision).
# No kernel code exists behind this yet; see LINUX-PORT-PLAN.md.
#

BITS := 64
export BITS

UTS_MACHINE := f64

# TODO(port): confirm against the GCC backend once it exists.
# ABI naming is not frozen: ABI-DECISIONS.md (30 Dec 2026) has
# hard-FP as "-mabi=lp64d-f64 naming TBD", soft-float lp64.
# Do not hard-code an -mabi here until GCC accepts it; kernel
# code is soft-float/no-FP in kernel context regardless.
# KBUILD_CFLAGS += -mabi=lp64
# KBUILD_AFLAGS += -mabi=lp64

KBUILD_LDFLAGS += -melf64f64

# TODO(port): -mcmodel equivalent, relaxation flags, stack
# protector / shadow call stack / CFI support: only when the
# GCC backend implements them and tests prove them.

head-y := arch/f64/kernel/head.o

core-y += arch/f64/kernel/
core-y += arch/f64/mm/
libs-y += arch/f64/lib/

# TODO(port): boot image target, e.g.
# all: Image
# Image: vmlinux
#	$(Q)$(MAKE) $(build)=arch/f64/boot $@
# plus arch/f64/boot/Makefile + install.sh when head.S exists.
