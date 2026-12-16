# Threat model: Xen

Authoritative documents: `SUPPORT.md` at the root of the tree says which
features are security supported. The security response process is at
https://xenproject.org/developers/security-policy/. Where this file and
`SUPPORT.md` disagree, `SUPPORT.md` wins.

## What this project does and where untrusted input enters

Xen is a type-1 hypervisor. The repository holds the hypervisor (`xen/`)
and the toolstack and daemons that run in the control domain (`tools/`).
QEMU, SeaBIOS, OVMF, iPXE, Mini-OS and the guest kernels are separate
projects and are not part of this scan.

The security boundary is between a guest and everything else: the
hypervisor, the control domain (dom0) and the other guests.

Untrusted:

* An unprivileged guest (domU), both its kernel and its user space. On
  x86 the security supported guest types are 64-bit PV, HVM and PVH;
  32-bit PV guests are security supported only inside the PV shim. On
  Arm there is one guest type.
* Everything such a guest controls:
  - hypercall numbers and arguments, and the guest memory they point to;
  - its own page tables, descriptor tables and register state;
  - the instructions it executes, including those Xen decodes and
    emulates (`xen/arch/x86/x86_emulate/`, the Arm trap handlers);
  - accesses to emulated or trapped resources: I/O ports, MMIO, MSRs,
    CPUID, the virtual interrupt controllers and timers;
  - grant table entries, event channels, and the contents of shared
    rings (xenstore, console, the PV device protocols);
  - what it writes to the parts of xenstore it owns, which the
    toolstack and the backends later read;
  - the kernel, ramdisk and ELF notes of a guest image, which
    libxenguest parses and decompresses in dom0 when the guest is built
    (`tools/libs/guest/`, `xen/common/libelf/`, the decompressors under
    `xen/common/`), and which pygrub reads from the guest's disk.
* Guest user space with respect to its own guest kernel. Xen must not
  give guest user space a way to raise its privilege inside the guest,
  or to crash the guest, that the guest kernel did not offer.

Trusted:

* The control domain and the hardware domain (dom0), their kernel, and
  the administrator running the toolstack. With the default (dummy) XSM
  policy dom0 is all-powerful. Hypercalls only dom0 can make (domctl,
  sysctl, platform_op, most of physdev_op, the kexec and livepatch
  interfaces) are not an attack surface.
* The host: hardware, firmware, ACPI tables, EFI variables, the device
  tree, the boot loader, the Xen command line, and for dom0less the
  configuration that describes the boot domains.
* Live patch payloads, the domain configuration given to `xl`, and
  anything else the host administrator supplies.
* A domain that has been given privilege over another one: a device
  model stub domain over the guest it serves, or a domain given
  control through an XSM policy. A bug that can only be reached with
  device model privileges over the target is treated as a hardening
  matter, not as a vulnerability: an unprivileged guest needs another
  vulnerability first to get there. Delegating control hypercalls with
  FLASK is excluded from security support as well (XSA-77).
* Driver domains only to the extent `SUPPORT.md` describes ("Driver
  Domains", "Device Model Stub Domains", "x86/PCI Device Passthrough").
  Passing a physical device to a completely untrusted guest is not
  generally safe because of hardware limitations, and devices sharing
  resources with another device are not security supported.

What a vulnerability looks like:

* a guest executes code in, or corrupts memory of, the hypervisor, dom0
  or another guest;
* a guest reads memory or state of the hypervisor, dom0 or another
  guest, including uninitialised hypervisor memory copied to it;
* a guest crashes or hangs the host or another guest, or starves them:
  a hypercall that runs for an unbounded time without preemption, a
  loop or a lock a guest can keep Xen in, hypervisor or dom0 memory a
  guest can make grow without limit;
* guest user space raises its privilege in, or crashes, its own guest
  through Xen;
* a guest makes a dom0 daemon or library (xenstored, xenconsoled,
  libxl, libxenguest) misbehave through data it controls.

## Components that matter most / least

Most, because unprivileged guests reach them directly:

* `xen/arch/x86/`: `hvm/` (including `svm/`, `vmx/`, the emulated
  devices and the I/O request path), `pv/`, `mm/` and `mm.c`,
  `x86_emulate/`, `traps.c`, `msr.c`, `cpuid.c`, `cpu-policy.c`,
  `irq.c`, `physdev.c` for what a domU may call, `time.c`.
* `xen/arch/arm/`: the trap and emulation code, `vgic*`, the virtual
  timer and UART, the stage-2 page table code.
* `xen/common/`: `grant_table.c`, `event_channel.c`, `event_fifo.c`,
  `memory.c`, `domain.c`, `sched/`, `multicall.c` and the other
  hypercalls a domU may call, and the copy to and from guest helpers.
* `xen/drivers/passthrough/` (the IOMMU drivers) and `xen/drivers/vpci/`.
* In dom0: `tools/xenstored/` and `tools/ocaml/xenstored/`,
  `tools/console/daemon/`, the guest image handling in
  `tools/libs/guest/`, and the parts of `tools/libs/light/` that read
  guest-writable xenstore nodes.

Less important, but in scope:

* Boot code and code only dom0 or the administrator can drive. Bugs
  there are welcome as ordinary bug reports, not as vulnerabilities.
* `tools/firmware/hvmloader/` and the other firmware under
  `tools/firmware/`: it runs inside the guest, with the guest's
  privilege, so a bug there affects only that guest.
* `tools/xl/`, `tools/misc/`, `tools/xentrace/`, the Python, OCaml and
  Go bindings: they act on behalf of the administrator.

Not security supported, according to `SUPPORT.md` at the time of
writing; check the file, as this list changes: anything under an
`EXPERT`, `UNSUPPORTED` or `DEBUG` Kconfig option, shadow paging, nested
virtualisation, memory sharing and memory paging, alternative p2m,
virtual machine introspection, vPMU, Argo, the RTDS scheduler, FLASK,
gdbsx, gcov, 32-bit PV guests outside the shim, the Arm SMMU drivers and
non-PCI passthrough on Arm, and the RISC-V and PowerPC ports. Report
bugs in these as ordinary bugs.

Out of scope: `docs/`, `automation/`, `stubdom/`, `misc/`, the test and
fuzzing harnesses under `tools/tests/` and `tools/fuzz/` themselves, and
MISRA C compliance.

## How to exercise it

The image holds:

* `/src`: the checkout, with the toolstack built in tree and installed
  under `/src/dist/install`.
* `/build/xen-release`: the x86-64 hypervisor as shipped (`xen`,
  `xen-syms`). A finding has to hold on this build.
* `/build/xen-debug`: the same with `CONFIG_DEBUG` and `CONFIG_UBSAN`:
  assertions, frame pointers, and the forced emulation prefix
  (`CONFIG_HVM_FEP`, turned on with `hvm_fep` on the Xen command line).
  Use it to diagnose. An assertion that only fails in this build is not
  by itself a vulnerability: say what the release build does instead.
* `/build/xen-arm64` and `/build/xen-arm32`: the Arm hypervisors,
  cross-compiled with `XEN_TARGET_ARCH=arm64
  CROSS_COMPILE=aarch64-linux-gnu-` and `XEN_TARGET_ARCH=arm32
  CROSS_COMPILE=arm-linux-gnueabihf-`. They cannot be run in the image;
  use them to compile-test changes.
* `/xtf`: the Xen Test Framework, built. Each test is a small guest
  kernel, `/xtf/tests/<name>/test-<env>-<name>`, where `<env>` is
  `pv64`, `pv32pae`, `hvm64`, `hvm32`, `hvm32pae` or `hvm32pse`. The
  tests named `xsa-*` are reproducers of past advisories and are good
  models for a new one; `/xtf/make-new-test.sh` creates a skeleton.

To rebuild a hypervisor after a change:
`make -C /src/xen O=/build/xen-debug -j"$(nproc)"`.

To run Xen: `xen-qemu-xtf /build/xen-debug/xen
/xtf/tests/example/test-pv64-example [more Xen options]`. It boots Xen
under QEMU with the test as dom0, prints the console, and exits 0 if
the test printed `Test result: SUCCESS`. A `pv*` test is booted as a PV
dom0, an `hvm*` test as a PVH dom0; `pv64` and `hvm64` are the two
environments the project's own CI runs this way. A Xen crash shows as a
register dump and `Panic on CPU` on the console.

Limits of this setup, which a report must take into account:

* The test runs as dom0, which is privileged. Use it to drive code a
  domU reaches in the same way (instruction emulation, page table and
  descriptor handling, grant tables, event channels, most of memory_op,
  MSR and CPUID handling). It proves nothing about a path that checks
  for the hardware or control domain: read the code to make sure a domU
  gets there too, and say so in the report.
* QEMU emulates the processor (no KVM): AMD SVM is available to Xen,
  Intel VT-x is not, so `xen/arch/x86/hvm/vmx/` cannot be executed.
* There is no second guest, no device model and no passed-through
  device.

Without booting Xen: `tools/tests/x86_emulator` (the instruction
emulator test harness), `tools/tests/cpu-policy`, `pdx`, `rangeset`,
`vpci` and `domid` run with `make -C tools/tests/<name> run`.
`tools/fuzz/` holds fuzzing harnesses for the instruction emulator,
libelf and the CPU policy code. The decompressors and libelf can also
be driven through libxenguest from a small program linked against
`/src/dist/install`.

## How you rate severity

The Xen Project does not publish severity ratings with its advisories.
For this scanner:

* critical: an unprivileged guest, from its kernel or its user space,
  executes code in the hypervisor or dom0, or writes memory it does not
  own (the hypervisor's, dom0's or another guest's), in a security
  supported configuration.
* high: an unprivileged guest crashes or hangs the host; reads memory
  of the hypervisor, dom0 or another guest; or guest user space raises
  its privilege inside its guest through Xen.
* medium: an unprivileged guest degrades the host or other guests
  without stopping them (resource exhaustion with a bound, long but
  finite operations); leaks a small amount of uninitialised hypervisor
  data; guest user space crashes its own guest through Xen; or any of
  the above that needs a security supported but non-default
  configuration or a specific device.
* low: hardening. This includes a bug that needs device model or
  driver domain privileges over the target, a bug that shows only in a
  debug build, a bug in a feature that is not security supported, and a
  race or overflow with no input found that reaches it.

A memory safety bug counts by what the attacker controls. Rate an
out-of-bounds access or a use-after-free a guest can trigger as high
unless the report shows the write is controlled, in which case it is
critical, or shows that it cannot do harm.

## Anything to leave alone

* A guest that harms only itself: a guest kernel that crashes, corrupts
  or slows down its own domain.
* Debug key handlers, `gdbsx`, `gcov`, tracing, and other debugging
  facilities.
* Speculative execution side channels, unless the report shows a
  concrete gadget that guest-controlled input steers; do not report
  the generic absence of a speculation barrier.
* Processor errata and their workarounds, unless Xen applies one
  wrongly.
* Coding style, MISRA C rules, compiler warnings and dead code.
* Imported code that keeps its upstream style (the decompressors,
  libfdt, the Linux-derived headers): report the bug, and leave
  reformatting alone.
