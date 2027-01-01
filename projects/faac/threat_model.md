# FAAC threat model

FAAC is a dependency-free AAC encoder/decoder suite: an encoder (`libfaac`), a
decoder (`libfaad`), a resampler (`libfaar`) and an MP4 muxer/demuxer (`libfaam`),
with the `faac`, `faad`, `faar` and `faam` command-line tools. Everything it reads
is attacker controlled: AAC bitstreams (ADTS and inside MP4/M4A), MP4/M4A/M4B
container metadata and tracks, WAV/PCM input, and resampler input. Treat every
byte of input as hostile.

## Trust boundaries

```text
input file -> demuxer (libfaam / frontend mp4read) -> decoder (libfaad)
  -> resampler (libfaar) -> output WAV
input WAV/PCM -> encoder (libfaac) -> muxer (libfaam / frontend mp4write) -> MP4/M4A
```

Trusted: the command line and everything the operator or the calling application
chooses, and the documented API contract (valid pointers, ownership, channel and
sample-rate rules). A crash that needs the caller to break that contract is API
misuse, not a vulnerability.

Untrusted: the input data at every stage and anything derived from it. In
particular MP4 box sizes, sample tables, track headers and channel configuration
are read from the file and must be validated before use; the muxer/demuxer and the
decoder's bit reader are the primary boundaries.

## Audit priorities

- `libfaad/`: the AAC decoder — spectral and scalefactor decoding, SBR/PS, DAB,
  DRC, the bit reader and Huffman/codebook tables, channel and element parsing,
  frame and PCE handling. Dimension/channel/sample-count arithmetic and bounds on
  every read from the bitstream.
- `libfaam/`: the MP4 muxer/demuxer — box parsing and size arithmetic, `moov`/
  `trak`/`mdia`/`stbl` handling, sample and chunk tables, tags, chapters,
  fragmented MP4, Annex-B conversion. Hostile box lengths and counts.
- `libfaac/`: the encoder fed with hostile or unusual PCM — rate control, SBR
  analysis, DRC metadata, and the quantizer/psy model arithmetic.
- `libfaar/`: the resampler — filter kernels and arithmetic on sample rates and
  channel counts.
- `frontend/`: handling of hostile input files, not of hostile arguments. File
  opening, WAV/ADTS/MP4 header parsing in the CLI paths.

Out of scope: `docs/`, the test harnesses in `tests/` and the fuzzers, and the
patent-encumbered feature flags that are compile-time gated off. The x86 SSE2
paths in the libraries are in scope where present.

## Severity

An out of bounds write, use after free or double free reachable from input is
high, critical when code execution is demonstrated. An out of bounds read or a
read of uninitialized memory is medium: either can be part of an ASLR bypass. A
null pointer dereference or infinite loop is low. Leaks, timeouts, large
allocations and other denial of service are normal bugs, not security issues.

A finding is invalid if it needs a build with a feature gated off by default
(`encoder-ps` is off by default) or input buffers that violate the API contract.

## Reporting

Do not provide unvalidated claims; reproduce and validate each finding. Be
concise. Clearly separate the issues you replicated from what you inferred.
Before reporting, check that no pull request already fixes the issue: if present,
`refs/pull/*/head` holds the head of every pull request, open and closed, and
`git log --glob='refs/pull/*' ^master -- <file>` lists their commits touching a
file.

A report contains:

- A reproducible test case, ideally something to copy and paste directly, such as
  a `faad`/`faac`/`faam` command line together with an attached input file. Give
  attached files unique names.
- An unambiguous source identifier (git commit hash). If you think it replicates
  with other versions, add that information.
- Stack traces with line numbers.
- An analysis of the issue, only if you understand and have validated it.
  Distinguish the root cause from symptoms or workarounds.
- The commit that introduced the vulnerability, if known.
- A script generating the input, if available.
- A fully tested and reviewed fix in the style of the project, with test cases
  that anchor every aspect of it: if the fix adds, removes or changes a specific
  part of the code, a test case should break if that change is not done. Fixes
  are minimal, easy to review and backportable. A fix must not break anything;
  verify it with `meson test -C build --print-errorlogs`.

## Build layout and how to exercise it

Two builds share the checkout. The sanitizer build uses clang,
AddressSanitizer and UndefinedBehaviorSanitizer (fatal), `-O1 -g`. There is no
coverage-guided fuzzing in this image: OSS-Fuzz fuzzes the same `tests/fuzz`
harnesses continuously, and this enrolment exists for code scanning. Use the
sanitizer build to reproduce and validate a finding, or to triage an OSS-Fuzz
crash report.

- `/src/build` is the reference build (gcc, debugoptimized) with the full upstream
  `meson test` suite. The CLI tools are `/src/build/frontend/faac`, `faad`,
  `faar` and `faam`. Run the suite with
  `meson test -C /src/build --print-errorlogs`.
- `/src/build-asan` is the same code under ASan/UBSan. The harnesses are
  `/src/build-asan/tests/fuzz/fuzz_*` (e.g. `fuzz_faad_adts`, `fuzz_faad_mp4`,
  `fuzz_faam_demux`, `fuzz_faac_encode`, `fuzz_faar_resampler`); with no fuzzing
  engine they replay the generated seed corpus, one directory per harness under
  `tests/fuzz/corpus` in each build tree. Replay with
  `meson test -C /src/build-asan --suite fuzz`, or feed a crash reproducer
  through a harness or the CLI tools directly.
- clang, meson and ninja are in the image, so a differently configured build
  (other sanitizers, other options) can be made offline from `/src`.

After changing code run `meson compile -C /src/build` and
`meson compile -C /src/build-asan`. The scanner has no network; any input is a
local file.