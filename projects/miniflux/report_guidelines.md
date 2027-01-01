# How we would like reports written

- Under one page, code excluded, with one root cause per report.
- Sections, in this order: Summary, Impact, Conditions, Reproduction, Root cause, Suggested fix.
- The title says what can happen: "Any logged-in user can make Miniflux run out of memory", not "Missing limit in `client.go`".
- State who can exploit it (anyone, a feed author, a logged-in user, an administrator) and what they get.
- State the commit tested and every option that differs from the default.
- Give the exact steps for a running instance, such as `curl` commands or a feed document, and the output observed. Say which steps were not run.
- Plain and factual, in short sentences. No general security advice.
