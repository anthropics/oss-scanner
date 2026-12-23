# How we would like reports written

## Layout and length
- Keep it to about a page, with these sections in this order: Summary, Affected
  component and versions, Trust boundary crossed, Reproduction, Suggested fix.
- One root cause per report. If several findings share a root cause, group them
  in one report and list the affected modules or code paths together.

## What every report should state
- The branch and the exact commit that was scanned, and, where you can tell,
  which supported release lines (4.2.x, 4.1.x, 3.6.x) contain the same code.
- The Maven module (for example `rt/frontend/jaxrs`, `rt/ws/security` or
  `core`) and the file and line.
- Which trust boundary is crossed, in the terms of THREAT_MODEL.md: name the
  section 8 property that is broken, and the starting position of the attacker
  (an unauthenticated remote client sending a SOAP or REST message, an
  authenticated client, or a remote server answering a CXF client, for example
  a WSDL, schema or redirect it serves).
- The configuration the finding needs. CXF is a framework, and most security
  mechanisms are enabled by the integrator. Say whether the faulty path is
  reached in the default configuration or a documented secure one, and name any
  non-default option, interceptor or provider that has to be enabled
  (section 5a).
- A reproducer: ideally a focused unit test against the affected module that
  fails before the fix and passes after, since the scan environment has no
  network. A crafted request plus the endpoint configuration is fine when a
  unit test is not practical.

## Style
- Plain text, no Markdown tables.
- Start the title with the module or feature, for example
  `ws-security: signature accepted over an unsigned wrapped element`.
- State severity as a tier (low, medium, high, critical) and, where you can, a
  CVSS 3.1 vector, but note that the CXF PMC assigns the definitive rating.
- Please check a candidate against the out-of-scope list (section 3), the
  disclaimed properties (section 9) and the known non-findings (section 11a) of
  THREAT_MODEL.md before sending, and say which section 13 triage disposition
  you expect it to receive. Findings only in systests, samples, test
  utilities or the build tooling are out of scope.
