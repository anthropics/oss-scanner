# How we would like patches made

## Size and scope of a fix

- Small, single-purpose diffs. One patch fixes one clearly named problem.
- Fix the root cause where the faulty logic lives. If several extensions share the flaw through a helper, fix the helper. If they each copy the same pattern, fix each of them in the same patch and say so.
- No unrelated cleanup, refactoring, renaming or formatting changes.
- Do not change public API or default behaviour unless the fix needs it. If it does, say so clearly in the description, because that needs a major version and migration notes.
- Do not add new dependencies.

## Code style

- TypeScript. Follow the code around the change. The repository lints with oxlint and formats with oxfmt: run `pnpm exec vp check` and fix what it reports for the changed files.
- Prefer simple, readable code. Use early returns. Avoid deep nesting, nested ternaries and new abstractions.
- Clear, full names. No unclear abbreviations: `index`, not `i` or `idx`.
- One reusable utility per file, named after its export. A helper used in one file can stay in that file.
- Comments are a last resort. Default to no comment. Add one only when the reason for a decision is not clear from the code, and keep it to one short line, such as `// Reject control characters before the scheme`. Do not describe the vulnerability or its history in code comments. That belongs in the report.

## Tests

- Add a regression test with Vitest that fails before the fix and passes after it.
- Put a test for one source file next to that file as `<basename>.test.ts`. Put tests that cover several files in `packages/<name>/tests/integration/`.
- Use the smallest input that triggers the problem. Assert on the output (`getHTML()`, `getJSON()`, the returned string), not on internals.
- Prefer unit tests. Add a Playwright e2e test next to a demo only when the behaviour cannot be shown in happy-dom.
- Make sure `pnpm exec vp test` and `pnpm exec vp run build` still pass.

## Changeset

Add a changeset for every fix to a published package, as `.changeset/YYYY-MM-DD-short-description.md`:

```markdown
---
'@tiptap/extension-link': patch
---

One short sentence on what changed for the user.
```

Describe the behaviour users will notice. No internals and no exploit detail.

## Branch and commit message

- Make patches against the `main` branch. We cherry-pick fixes to the `release/v*` branches ourselves.
- Subject line in the form `type(scope): description`, where the scope is the short package name, for example `fix(extension-link): reject URLs with encoded control characters`.
- Start the description with an imperative verb. Keep exploit details out of the commit message.
