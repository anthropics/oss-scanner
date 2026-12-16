# How we would like reports written

## Layout and length

Plain text, wrapped at 75 columns, as it will be read and quoted in
plain-text mail. No Markdown tables, no HTML. One root cause per report;
if one mistake shows in several places, list the places in one report.

Start the title with the component, in the form the commit subjects of
the tree use, for example `x86/hvm:`, `x86/pv:`, `xen/gnttab:`,
`arm/vgic:`, `tools/xenstored:`.

Use these sections, in this order. They follow the layout of a Xen
Security Advisory, so that a confirmed report can be turned into one:

1. ISSUE DESCRIPTION: what is wrong, in a few sentences, without
   assuming the reader has the code open.
2. IMPACT: what an attacker gains, in one or two sentences.
3. VULNERABLE SYSTEMS: see below.
4. ANALYSIS: the path from the entry point to the fault.
5. REPRODUCER: what was run and what it printed.
6. MITIGATION: a configuration that avoids the issue, if there is one.
7. FIX: a reference to the proposed patch, or what a fix needs to do.

Keep it to what a maintainer needs to confirm the issue. Two pages is
long.

## What every report should state

Under VULNERABLE SYSTEMS:

* the architecture (x86 or Arm) and, on x86, the vendor if it matters
  (the code is under `svm/` or `vmx/`, or depends on a CPU feature);
* the guest type that can trigger it: 64-bit PV, 32-bit PV, HVM, PVH,
  or an Arm guest;
* where the attacker has to be: guest kernel, guest user space, or a
  domain with some privilege (a device model stub domain, a driver
  domain, dom0). Say so plainly if dom0 or the administrator is needed;
* the configuration it needs: HAP or shadow paging, a passed-through
  device, a command line option, a Kconfig option that is not in the
  default configuration. Give the status `SUPPORT.md` gives the feature;
* the commit of the tree that was examined, and the commit that
  introduced the problem if it was found. Only call a release or a
  stable branch affected if its code was read; otherwise say that only
  the examined commit was checked.

Under ANALYSIS:

* the entry point a guest uses (the hypercall and sub-operation, the VM
  exit, the trap, the emulated instruction or register, the xenstore
  node) and each function from there to the faulty line, as
  `path/file.c:function()`, with the checks on the way and why they do
  not stop the input;
* what the guest controls at the faulty line: which values, with which
  limits.

Under REPRODUCER:

* prefer an XTF test, in the style of the `xsa-*` tests of XTF, and
  include its source;
* the hypervisor build it was run on (release or debug) and the console
  output that shows the fault. A fault seen only on the debug build
  needs an explanation of what the release build does;
* whether it ran as dom0. If it did, state why an unprivileged guest
  reaches the same code;
* if nothing was run, say that the report rests on reading the code.

Separate what was observed from what is inferred. Do not state a
consequence (code execution, information leak) that the analysis does
not show; "memory corruption with guest-controlled length, exploitation
not attempted" is a useful statement.

## Style

Neutral and specific. No severity adjectives in the title. No
introduction about what Xen is. Quote code sparingly: a few lines around
the fault, with the file and function, are enough.

Before reporting, check that the tree does not already fix the issue,
and that it is not one of the cases the threat model lists as trusted
or not security supported. A bug of that kind is still welcome, written
as an ordinary bug report: say at the top that it is not believed to be
a security issue, and why.
