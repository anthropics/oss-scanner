# How we would like reports written

## Layout and length

Under one page. Sections in this order: **Summary**, **Where** (file/function/route), **Attacker position** (unauthenticated / any registered user / admin-level), **Reproduction**, **Impact**, **Suggested fix**. Use plain Markdown; no tables.

## What every report should state

- The exact endpoint or function, and the line/route that lacks the check or mishandles the input.
- What the attacker needs (an account? a specific role? only a crafted upload?) and what they gain.
- Concrete reproduction: an HTTP request or a short Go/Flutter/Rust test that fails before the fix. For handler bugs, a failing `httptest` test against SQLite is ideal. For `link_core`, crafted image bytes.
- Confirmed facts only; mark anything untested as "not verified".

## Style

- One root cause per report; do not bundle unrelated findings.
- Start the title with the component, e.g. `handler/video.go: signed stream URL bypasses follower-only access`.
- Be brief and direct; quote only the code needed to show the flaw.
