# How we would like reports written

## Layout and length

Keep a report to about one page, with these sections in this order:

1. Summary: two or three sentences on what is wrong and what an attacker gains.
2. Affected packages: the `@tiptap/*` package names and the source files and functions involved.
3. Preconditions: the extensions and options that must be enabled, and whether they are defaults.
4. Reproduction: the smallest input that shows the problem and how to run it.
5. Impact and severity: the rating from our threat model and one sentence on why.
6. Suggested fix: a short description, with the patch attached where there is one.

## What every report should state

- The package version from `packages/<name>/package.json` and the commit that was scanned.
- The attacker's starting position: for example, author of a stored document, sender of pasted content, collaboration peer, or source of Markdown or AI output.
- What the victim has to do, if anything: open the document, click a link, paste.
- The public API that reaches the faulty code, such as `setContent`, `getHTML`, `generateHTML`, `renderToHTMLString` or a named command.
- The exact input, as an HTML string, a JSON document or Markdown, in a code block.
- The observed output and the expected output.
- Where it was confirmed: in the Vitest and happy-dom environment only, or also in Chromium. Say clearly if a browser was not used, because happy-dom parses differently from browsers.
- Whether the same root cause affects other extensions or the `release/v*` branches, if that is known.

## Style

- Short, simple English. Most important information first. No filler.
- One root cause per report. If one flaw affects several extensions, send one report and list them.
- Start the title with the package's short name, in the form `extension-link: javascript: URL passes isAllowedUri with ...`.
- Give the reproducer as a Vitest test where possible, so we can paste it next to the source file and run it.
- Do not include general security advice or background on what XSS is.
