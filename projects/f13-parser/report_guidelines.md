# How we would like reports written

## Layout and length
- At most one page, in English, with these sections in this order: Summary, Affected code, Attacker and
  preconditions, Reproduction, Impact, Suggested fix.
- One root cause per report. If the same defect is reachable through both `/parse/file` and `/parse/string`,
  write one report and name both routes.

## What every report should state
- The commit of `main` that was examined and the file and line of the faulty code.
- Which route and which request field or file format reaches the faulty code, and with which settings in
  `configs/general.yml` (say so if the defaults are enough).
- The attacker's starting position. The usual one is an end user who can upload a file through another F13
  service, with no direct network access to the parser.
- Whether the root cause is in this repository or in a third-party library (`xberg`, Tesseract, libheif,
  libaom, a Python dependency). For a third-party defect name the library and the version from `uv.lock`
  or the Debian package version, and say whether a fixed version exists.
- What the defect does in the default deployment: a crash of one worker that is replaced, the whole service
  down, data of another request disclosed, a file read or written, code execution.
- A reproduction that runs offline in the image: the exact command, and the input as a small file or as a
  short script that generates it. Do not attach large binaries.

## Style
- Plain Markdown without tables. Start the title with the component, for example
  `workers: ...`, `file validation: ...`, `xberg (upstream): ...`.
- State what you verified by running it and what you only read in the code.
- Do not include the content of the test documents beyond what the reproduction needs.
