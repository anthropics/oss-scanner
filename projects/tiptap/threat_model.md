# Threat model

## What this project does and where untrusted input enters

Tiptap is a headless rich text editor framework built on ProseMirror. It is a pnpm monorepo of TypeScript libraries published to npm as `@tiptap/*`: a framework-agnostic core, about fifty extensions, React and Vue bindings, and utilities that convert documents between JSON, HTML and Markdown. The libraries run in the end user's browser, and some of them (`@tiptap/html`, `@tiptap/static-renderer`, `@tiptap/markdown`) also run in Node.js on an application's server.

Tiptap is a library, not an application. The application that embeds it chooses the extensions, configures them, stores the documents and decides who may edit. The typical deployment is a multi-user product: one user writes a document, and another user's browser or the application's server later loads and renders it. Treat document content as attacker-controlled wherever it comes from. Untrusted input enters through:

- **Document content set by the application**: HTML strings and JSON documents passed to `content`, `setContent`, `insertContent` and `insertContentAt`, parsed against the schema (`packages/core`, each extension's `parseHTML` and `addAttributes`). A stored document written by one user is loaded in another user's editor.
- **Paste and drop**: clipboard HTML and plain text, dropped content, and dropped or pasted files (`packages/core` paste rules and clipboard handling, `packages/extension-file-handler`, `packages/extension-image`).
- **Rendering to the DOM and to HTML strings**: each extension's `renderHTML` and node views, `getHTML()`, `packages/html` (`generateHTML`, `generateJSON`, including the server build that uses happy-dom) and `packages/static-renderer` (HTML string, React and Markdown output from a JSON document, with no editor instance). Output of these functions is commonly inserted into pages without further sanitising.
- **URLs in attributes**: link `href` (`packages/extension-link`, including `isAllowedUri`, autolink, paste handling and click handling), image `src` (`packages/extension-image`), audio `src` (`packages/extension-audio`), and embed URLs (`packages/extension-youtube`, `packages/extension-twitch`).
- **Markdown**: parsing and serialising with `packages/markdown` (built on `marked`) and each extension's Markdown handlers.
- **Collaboration**: Yjs updates and awareness state from other clients (`packages/y-tiptap`, `packages/extension-collaboration`, `packages/extension-collaboration-caret`). A remote peer controls document structure, attributes, and their own user name and colour.
- **Math**: LaTeX source rendered with KaTeX (`packages/extension-mathematics`).
- **Mentions, suggestions and emoji**: item data rendered into the editor and into popups (`packages/extension-mention`, `packages/suggestion`, `packages/extension-emoji`).
- **AI output**: streamed model output applied to the document (`packages/ai-toolkit`). Treat it as attacker-controlled (prompt injection).
- **Framework bindings**: node views, mark views and menus rendered through React and Vue (`packages/react`, `packages/vue`, `packages/extension-bubble-menu`, `packages/extension-floating-menu`, the drag handle packages).

What we want to hear about:

- **Cross-site scripting**: content that executes script, or produces script-capable markup or a `javascript:`, `vbscript:` or script-capable `data:` URL, in the editor DOM or in the output of `getHTML()`, `generateHTML` or the static renderer, when the application uses the extension as documented. This includes bypasses of `isAllowedUri` and of the URL checks in the image, audio, YouTube and Twitch extensions, attribute or tag injection through `HTMLAttributes` merging or attribute rendering, CSS injection through style attributes, and unescaped output in the static renderer's HTML string mode.
- **Schema bypass**: content that survives parsing although the configured schema should reject or strip it, or that differs between `generateJSON` and `generateHTML` in a way that lets markup through (mutation XSS, parser differentials between the browser and happy-dom).
- **Prototype pollution**: through JSON documents, attributes, extension options or Yjs data.
- **Denial of service**: a small document, pasted text or collaboration update that hangs or crashes the editor or a server-side render, such as catastrophic backtracking in input rules, paste rules, autolink or URL regular expressions, or unbounded recursion on nested content.
- **Collaboration**: a remote peer that executes script in other clients, corrupts their state beyond the shared document, or makes the document permanently unloadable for others.
- **Server side**: anything in `packages/html` (server build), `packages/static-renderer` or `packages/markdown` that reads files, makes network requests, executes code or exhausts resources when given an untrusted document.

## Components that matter most / least

Most important, in this order:

1. `packages/core`: schema construction, HTML and JSON parsing, `getHTML`, commands, input and paste rules, attribute merging.
2. `packages/extension-link`, `packages/extension-image`, `packages/extension-audio`, `packages/extension-youtube`, `packages/extension-twitch`: every extension that puts a URL in the DOM.
3. `packages/html` and `packages/static-renderer`: they run on servers and their output is trusted by applications.
4. `packages/markdown`.
5. `packages/y-tiptap`, `packages/extension-collaboration`, `packages/extension-collaboration-caret`.
6. `packages/starter-kit` and the extensions it bundles, because most users install them.
7. `packages/react` and `packages/vue`.
8. All other extensions under `packages/`.

In scope but less important:

- `packages/ai-toolkit`: the client SDK only. The service it connects to is not in this repository.
- `codemods/`: migration scripts that a developer runs on their own source code. Only report code execution or writes outside the target directory.

Out of scope:

- `demos/`: a playground and the target of the e2e tests. It is not published. Use it to reproduce findings, but do not report bugs in the demo code itself.
- `.github/`, `scripts/`, `.changeset/`, `docs/` and other tooling and configuration, except a flaw that could compromise a published package (for example, in the release workflow).
- Third-party dependencies, including the ProseMirror packages re-exported by `packages/pm`, Yjs, `marked`, KaTeX, happy-dom, React and Vue. Report a dependency bug only if Tiptap's own use of the dependency makes it exploitable, and say so.
- Tiptap Cloud, Tiptap Pro extensions and the tiptap.dev website. They are not in this repository.

## How to exercise it

The image has the checkout at `/src` with every package built (`packages/*/dist`) and all dependencies installed. Node.js 24 and pnpm are on the `PATH`. No network is needed.

- **Unit tests**: Vitest on happy-dom. Run all with `pnpm exec vp test`, or one package with `pnpm exec vp test packages/extension-link`. Tests sit next to the source as `<basename>.test.ts`, and package-wide tests are in `packages/<name>/tests/`.
- **Writing a reproducer**: the simplest reproducer is a new Vitest test next to the affected source file. Create an `Editor` with the relevant extensions, feed it the content, and assert on `editor.getHTML()`, `editor.getJSON()` or the rendered DOM. Imports such as `@tiptap/core` resolve to the local package sources inside the test runner. Existing tests in `packages/core`, `packages/html` and `packages/extension-link` are good starting points.
- **Real browser**: happy-dom does not execute or parse exactly as a browser does, so confirm XSS in Chromium when it is available. The Playwright e2e tests drive the demo app: `pnpm exec playwright test --project=chromium` starts the demo server on `127.0.0.1:4080` by itself. Specs are at `demos/src/**/index.spec.ts`, and `demos/src/Commands/Cut/index.spec.ts` is a template. A static build of the demos is in `demos/dist`.
- **After changing source**: rebuild one package with `pnpm exec vp run -F @tiptap/core build`, or all with `pnpm exec vp run build`.

## How you rate severity

Rate a finding for an application that uses the affected extension as documented, with default options unless the report says otherwise.

- **Critical**: script execution in another user's browser, or code execution on a server, from document content alone, with default configuration of `packages/core`, `packages/starter-kit` or an extension that StarterKit includes, and no interaction from the victim beyond opening the document. Also a compromise of the release process that could publish malicious `@tiptap/*` packages.
- **High**: the same in an extension outside StarterKit or in `packages/html`, `packages/static-renderer` or `packages/markdown`. XSS that needs one ordinary action from the victim, such as clicking a link or pasting content. Bypasses of `isAllowedUri` or of another URL check that yield a script-capable URL. Script execution in other clients through collaboration data. Prototype pollution with a demonstrated security impact. File read or request forgery in a server-side render.
- **Medium**: denial of service from a small input (a hang of several seconds or more, or a crash) in the editor or a server-side render. XSS that needs a non-default, documented option. Prototype pollution without a demonstrated impact. CSS or attribute injection that enables UI redress, data exfiltration through styles, or tracking but not script execution. A collaboration peer that can make a document unloadable for others.
- **Low**: issues that need an unusual configuration or unlikely interaction, content that bypasses the schema without a security impact, and hardening suggestions.

A finding without a working reproducer is at most medium.

## Anything to leave alone

- **Application choices are not Tiptap bugs.** Do not report behaviour that depends on the application passing attacker-controlled values to developer-facing options: `HTMLAttributes`, `renderHTML` or `parseHTML` overrides, custom node views, custom extensions, a custom `isAllowedUri`, or a `protocols` list that adds a dangerous scheme.
- **Documented opt-ins.** `allowBase64` on the image and audio extensions, and KaTeX options such as `trust`, are the application's decision.
- **Local users.** A user who can already run script in their own browser, or who uses the developer tools on their own session, is not an attacker. Self-XSS that cannot reach another user is not a finding.
- **Collaborators editing the document.** A collaboration peer changing or deleting shared content is the product working as designed. Access control belongs to the collaboration backend.
- **Outbound requests the user chose.** Images, audio and embeds load from the URL in the document. Do not report that as tracking or request forgery in the browser.
- **Missing sanitisation of input the schema already drops.** Tiptap relies on the schema, not on an HTML sanitiser: unknown tags and attributes are discarded during parsing. Report it only when something dangerous gets through.
- **Dependency advisories** with no reachable path through Tiptap, and findings in development-only dependencies.
- **Typing, linting and code quality** issues with no security impact.
