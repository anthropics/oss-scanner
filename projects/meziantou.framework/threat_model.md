# Meziantou.Framework threat model

Meziantou.Framework is a collection of about 190 independent .NET libraries, each published as its own NuGet package (`src/<Package>`). Applications pick the packages they need, so a flaw matters when an application that uses the package in the documented way can be attacked through it. There is no single deployed service.

## What matters most

Prioritize the libraries that read input an application is likely to receive from an untrusted source:

- Parsers, decoders and file formats: `Csv`, `Yaml`, `Toml`, `Bencode`, `JsonPath`, `Markdown`, `Language.*`, `SimpleQueryLanguage`, `Globbing`, `CodeOwners`, `RobotsTxt`, `Uri`, `Versioning`, `Email`, `MediaTags`, `Fonts`, `Compression`, `Imaging` (and its codecs), `Pdf`, `VectorGraphics`, `Geo.*`, `AtlassianDataFormat`.
- Engines that run untrusted content: `JavaScriptEngine`, `WasmEngine` and `WasmEngine.Wasi`, `WebPlatform` (HTML/CSS layout and rendering), `Templating`. Escaping the sandbox these engines provide (reaching the file system, the network, .NET reflection or host objects that were not exposed to them), or making the host process crash, is in scope.
- Security components: `HtmlSanitizer` (any input that produces script execution or unsafe markup in the output is a vulnerability), `Http.ServerSideRequestForgery` (any request that reaches a blocked address is a vulnerability), `Http.Htpasswd`, `AspNetCore.Authentication.HttpBasic`, `SensitiveData`, `Http.Hsts`.
- Network servers and protocols: `DnsServer`, `DnsClient`, `DnsFilter`, `DnsProxy`, `NtpServer`, `NtpClient`, `TdsServer`, `MsQuic`, `WebTransport`, `Http`, `Http.Caching` (cache poisoning, mixing responses between users), `OpenTelemetryCollector`.
- Converters that produce markup from untrusted input: `HtmlToMarkdown`, `HumanReadableSerializer.Html`, `SyntaxHighlighting`, `Charts`, `Diagrams`, `Mermaid`, `Graphviz` (injection into the generated HTML, SVG or DOT).

Lower priority, but in scope: the `Win32.*` libraries (Windows only, so they cannot be exercised in the Linux image; reason from the code), `ProcessWrapper` and `NodeJs` (argument or command injection when the documented API is used), `TemporaryDirectory` and `FullPath` (path traversal, symbolic link following).

Out of scope or least important:
- Source generators, analyzers and code fixers (`*.SourceGenerator`, `*.Analyzer`, `*.CodeFix`): they run in the developer's build on the developer's code.
- Test helpers and testing libraries (`Meziantou.Xunit`, `Extensions.Logging.Xunit.v3`, `AspNetCore.Testing`, `HttpClientMock`, `SnapshotTesting*`, `InlineSnapshotTesting`, `TemporaryContainers`, `Assertions`), command-line tools (`*.Tool`), `benchmarks/`, `samples/`, `tools/` and `eng/`, unless the flaw is reachable from data a test or a tool downloads.
- `common/` is code shared by the libraries: report a flaw there against the libraries that use it.

## Attacker model

Treat the bytes or text given to a parser, a decoder, an engine or a network server as attacker-controlled. Treat options, configuration, file paths and callbacks chosen by the application as trusted, unless the documentation says the value may come from a user. An application that reads attacker input with an option the documentation describes as unsafe (for example, enabling file access in an engine) is not vulnerable through this library.

For each finding, state the package, the public API that reaches the faulty code, the options it needs, and the input.

## How to rate severity

- Critical: remote code execution, or a sandbox escape of `JavaScriptEngine`, `WasmEngine` or `WebPlatform` that reaches the host, reachable with default options.
- High: a bypass of `HtmlSanitizer` or `Http.ServerSideRequestForgery` with default options; an authentication bypass in `AspNetCore.Authentication.HttpBasic` or `Http.Htpasswd`; memory corruption in `unsafe` code; reading or writing files outside the intended directory; cache poisoning or cross-user disclosure in `Http.Caching`.
- Medium: a crash of the process (stack overflow, `AccessViolationException`, unhandled exception on a background thread) from a small input; unbounded memory or CPU use from a small input (quadratic or worse algorithms, decompression bombs, unbounded recursion) in a parser or a server; injection into generated markup.
- Low: an exception that the documentation does not list for invalid input (for example `IndexOutOfRangeException` instead of `FormatException`), incorrect results without a security impact, and defense-in-depth issues.

Slow processing of large inputs, proportional to their size, is not a vulnerability.

## How to exercise it

The image contains the source in `/src`, the .NET SDK that `global.json` pins, Node.js, and the Debug build of the libraries, their tests and their fuzz targets (`src/`, `tests/`, `fuzz/`) for net11.0 only. The libraries also target net10.0 in their packages: the code differs only in the `#if NET11_0_OR_GREATER` blocks (64 files), whose net10.0 side is not built here, so reason about it from the source. `benchmarks/`, `samples/` and `tools/` are not built, except the projects the others reference. Nothing has to be restored or downloaded.

- `mfx-test <project folder>` runs the tests of a test project or a fuzz project on net11.0 without building it again. For example `mfx-test tests/Meziantou.Framework.Yaml.Tests`.
- `fuzz/<Library>.Fuzz` holds the fuzz targets of most parsers, with their seeds and the inputs of past fuzz failures under `Regressions/`. Their tests replay these inputs. A new crashing input is the best reproducer: add it next to them.
- After changing a project, rebuild it with `dotnet build <project> --configuration Debug`. `/src/Directory.Build.rsp` (added by the image, not in the repository) applies the settings of the image's build to every build: net11.0 only, no analyzers, and hard links instead of copies in the output folders.

Some test suites need data that is downloaded in CI and is not in the image (test262 and the web-tooling benchmark for `JavaScriptEngine`, the WPT tests for `WebPlatform`, and the PDF, WebAssembly and image corpora), and the `TemporaryContainers` tests need Docker. Those tests are skipped or fail offline; this is expected.

## Anything to leave alone

- Vendored data and test suites (Unicode and CLDR data, the public suffix list, the HSTS preload list, emoji shortcodes, URL test data, the YAML test suite) are copies of upstream data: do not report their content.
- Do not report vulnerable versions of NuGet packages unless the vulnerable code is reachable through a library of this repository.
