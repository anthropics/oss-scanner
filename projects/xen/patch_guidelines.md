# How we would like patches made

## Size and scope of a fix

As narrow as possible. A security fix is applied to every supported
stable branch, so it has to be easy to review and to backport: change
what is needed to close the issue and nothing else. No refactoring, no
renaming, no style clean-up of the surrounding code, no unrelated fixes
noticed on the way.

If the same mistake exists in several places, fix all of them, as one
patch if they share a cause. If a fix needs a preparatory change, make
that a separate patch that comes first and changes no behaviour.

Fix the cause where that is no larger than fixing the symptom: a missing
bound belongs where the value enters, not at each later use.

Do not weaken an existing check, remove an assertion, or change a public
interface (`xen/include/public/`) to make a problem go away.

## Code style

Follow `CODING_STYLE` at the root of the tree for the hypervisor (`xen/`)
and the low-level libraries: four spaces and no tabs, braces on their
own line, spaces inside the parentheses of `if`, `for`, `while` and
`switch`, lines shorter than 80 characters. `tools/libs/light/` has its own
`CODING_STYLE`. Files imported from elsewhere, many of them from Linux,
keep the style they came with. In every case, copy the style of the code
around the change.

The hypervisor follows a set of MISRA C rules, listed in
`docs/misra/rules.rst`. Do not add a violation of one of them.

Few comments. Write one where the code cannot say why it is the way it
is, for example why a bound is the right one. Do not write comments that
describe the bug being fixed or the history of the change; that belongs
in the commit message.

Use the helpers the surrounding code uses (`array_index_nospec()`,
`copy_from_guest()`, the `gfn_t` and `mfn_t` types, `ASSERT()` versus
`BUG_ON()` as the neighbouring code does) instead of open-coding.

## Tests

A patch has to build. Build the x86-64 hypervisor in both the release
and the debug configuration, and the arm64 and arm32 hypervisors when
the change touches `xen/common/`, `xen/drivers/`, `xen/include/` or
`xen/arch/arm/`.
For a change under `tools/`, build the directory that changed.

Where an existing harness covers the code, extend it in the same patch:
`tools/tests/x86_emulator/` for the instruction emulator,
`tools/tests/cpu-policy/`, `tools/tests/vpci/`, and the others under
`tools/tests/`.

A reproducer written as an XTF test is not part of the Xen patch: XTF is
a separate repository. Send it with the report.

Say in the report what was run with the patch applied: which builds,
which tests, and whether the reproducer stops triggering.

## Branch and commit message

Against the `staging` branch, as `git format-patch` output.

Subject: `<component>: <what changes>`, at most 80 characters, with the
component written as the existing commits to the same file write it, for
example `x86/hvm:`, `x86/pv:`, `xen/sched:`, `arm/vgic:`,
`tools/xenstored:`. `git log --oneline -- <file>` shows the prefix in
use.

Body, wrapped at 75 columns: what is wrong and how it is reached, then
what the patch does about it and why that is sufficient. Describe the
change, not how it was arrived at.

Tags, as `docs/process/sending-patches.pandoc` defines them:

* `Fixes: <first 12 characters of the commit id> ("<subject>")` when the
  commit that introduced the problem is known. Leave the tag out if it
  is not known; do not guess.
* `Assisted-by:` for the tool that wrote the patch or found the issue.
* No `Signed-off-by:`, `Reported-by:` or `Reviewed-by:` in a person's
  name: the people involved add their own.
* No advisory or CVE number: the security team adds the
  `This is XSA-nnn / CVE-...` line.
