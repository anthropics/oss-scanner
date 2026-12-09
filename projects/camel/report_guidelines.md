# How we would like reports written

## Layout and length
- Keep it to about a page, with these sections in this order: Summary, Affected
  component and versions, Trust boundary crossed, Reproduction, Suggested fix.
- One root cause per report. If several findings share a root cause, group them
  in one report and list the affected endpoints or modules together.

## What every report should state
- The branch and the exact commit that was scanned.
- The Maven module (for example `components/camel-ftp` or `core/camel-core`) and
  the file and line.
- Which trust boundary is crossed, in the terms of the Security Model page: name
  the property that is broken or the in-scope class it falls under, and the
  starting position of the attacker (an external message sender, a name a remote
  store reported back, model output, or a local account on the host).
- How an untrusted message reaches the faulty code: the consumer, data format,
  type converter or producer on the path, and the default or documented
  configuration that reaches it. If a non-default option is required, say so.
- A reproducer: ideally a focused unit test against the affected module that
  fails before the fix and passes after, since the scan environment has no
  network, no brokers and no containers. A route snippet plus a crafted message
  is fine when a unit test is not practical.

## Style
- Plain text, no Markdown tables.
- Start the title with the component name, for example
  `camel-ftp: path traversal from server-supplied file name`.
- State severity as a tier (low, medium, high, critical) and, where you can, a
  CVSS 3.1 vector, but note that the Camel PMC assigns the definitive vector.
- Please check a candidate against the "Anything to leave alone" list in the
  threat model and the "Known non-findings" section of the Security Model page
  before sending, and say which in-scope class it belongs to.
