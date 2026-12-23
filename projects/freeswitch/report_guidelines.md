# How we would like reports written

## Layout and length
- Under one page, with these sections in this order: Summary, Preconditions, Reproduction, Impact,
  Suggested fix.
- One root cause per report. If one defect has several call paths, list them in the same report.

## What every report should state
- The affected module or core file and function, with file and line numbers at the scanned commit, and
  that commit's hash.
- Preconditions exactly: transport and port, whether it needs authentication, a registered account or an
  established call, which modules must be loaded, and every configuration setting or channel variable it
  depends on, compared with the sample configuration.
- What happens on well-formed traffic (usually nothing) separately from what the crafted input does.
- The exact triggering messages or packets (SIP text, SDP, a hex dump of RTP/RTCP/STUN, the JSON-RPC
  message), and the commands that reproduce it in the image: a sipp scenario, a Python script, or a unit
  test under `tests/unit/`, with the backtrace or valgrind output.

## Style
- Plain text and short code blocks; no Markdown tables.
- Title in the form "component: what goes wrong", for example "mod_sofia: REFER handler reads past the
  Refer-To value". Use "Core" for code in `src/switch_*.c`.
- State facts; leave out speculation about exploitability beyond what the reproduction shows.
