# Threat model

## What this project does and where untrusted input enters
- AkariSub renders SSA/ASS subtitles in the browser. It compiles libass (C/C++) and its dependencies (FreeType, HarfBuzz, fontconfig, FriBidi, expat, Brotli) to WebAssembly with Emscripten, wraps them in `src/AkariSub.cpp`, and drives them from a TypeScript worker and renderer in `src/ts/`.
- Untrusted input: subtitle files and streamed subtitle fragments (ASS text, Matroska packets, events appended at run time), fonts (embedded in the subtitle, fetched from URLs, or font subset slices), and encrypted subtitle payloads before they are authenticated.
- Trusted input: options from the embedding application (worker and WASM URLs, font lists, decryption keys, renderer choice).

## Components that matter most / least
- Most important: `src/AkariSub.cpp` (the C++ glue around libass), the worker and message handling in `src/ts/worker.ts`, the loaders and admission budgets (`asset-loader.ts`, `subtitle-budget.ts`, `streaming.ts`, `font-subsets.ts`), and `encrypted-payload.ts`.
- In scope: the WebGPU, WebGL2 and Canvas2D renderers in `src/ts/`.
- Third-party code under `lib/` (libass is AkariSub's own fork at github.com/altqx/libass; the others are upstream) matters as it is used here. Report a bug there if it is reachable through AkariSub's API, and say whether it is also in upstream.
- Out of scope: `third_party/` (fonts and Emscripten files), `build/` scripts and patches, and the HTML test harnesses in `tests/`.

## How to exercise it
- `bun test ./tests` runs the unit tests (they do not need the WASM build).
- `bun run build` builds the native libraries into `build/prefix`, the WASM into `pkg/` and TypeScript into `dist/`.
- `tests/security-budgets.test.ts` shows the size limits that are meant to hold for subtitle files, streamed packets and encrypted chunks.

## How you rate severity
- Code runs inside the browser's WebAssembly sandbox and a Web Worker. Memory corruption reachable from a crafted subtitle or font (out-of-bounds write, use-after-free, double free) is high.
- Anything that leaks data across origins, runs script in the embedding page, or lets an unauthenticated encrypted payload be accepted as authentic is critical.
- Bypassing an admission budget so that a crafted file causes unbounded memory or CPU use is medium; a plain crash or hang of the worker is medium.
- Rendering differences from libass with no security impact are not vulnerabilities.

## Anything to leave alone
- Known upstream issues in the third-party libraries that AkariSub cannot reach through its own API.
