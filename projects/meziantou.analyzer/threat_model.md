# Meziantou.Analyzer threat model

Meziantou.Analyzer is a set of Roslyn analyzers, diagnostic suppressors and code fixes for C#, published as the `Meziantou.Analyzer` NuGet package. They run inside the C# compiler during `dotnet build`, and inside the IDE (Visual Studio, Rider, VS Code) while the developer edits code. `Meziantou.Analyzer.Annotations` is a small runtime package that only declares attributes.

## Where untrusted input enters

The analyzers and code fixes read the source code, the `.editorconfig`/`.globalconfig` options and the referenced assemblies of the project being compiled. Building or opening a project already runs code chosen by its author (MSBuild targets, source generators, other analyzers), so source code alone is not a privilege boundary. A finding must not depend on "the attacker controls the build".

In scope:
- Code that reviewers would accept but that makes an analyzer, a suppressor or a code fix misbehave: a hang, a crash of the compiler or of the IDE process (stack overflow, `OutOfMemoryException`), or CPU or memory use that grows much faster than the size of the code. This matters most in the IDE, where analyzers run on every edit of every open file, including files of a repository the developer has just cloned.
- Code fixes that silently change the behavior of correct code in a way that weakens it: for example a fix that changes string comparison semantics (culture versus ordinal) in a security check, removes a `ConfigureAwait`, an argument validation or a `using`, or changes which overload is called. A code fix is applied by a developer who trusts it, often in bulk with "Fix all".
- Diagnostic suppressors that hide a compiler or analyzer warning that is not a false positive.
- Regular expressions built from options (see `MA0220`): a pattern or an input that makes them run for a very long time.

Out of scope:
- An analyzer that does not report a problem (a false negative), including a security-related rule such as the ones about `Regex` timeouts or culture-sensitive comparisons. Report these only as low severity when the rule documentation promises the case is detected.
- False positives that do not lead to a harmful code fix.
- `src/DocumentationGenerator`, `src/ListDotNetTypes` and `tests/` are repository tools, not shipped.

## Components

- `src/Meziantou.Analyzer/Rules/`: the analyzers and suppressors.
- `src/Meziantou.Analyzer.CodeFixers/Rules/`: the code fixes.
- `src/Meziantou.Analyzer.Pack/`: the NuGet package, which contains one build per supported Roslyn version (`roslyn5.0`, `roslyn5.6`, `roslyn5.9`).
- `src/Meziantou.Analyzer.Annotations/`: runtime attributes.
- `docs/Rules/MAxxxx.md`: what each rule is meant to report.

## How to exercise it

The image contains the source in `/src`, the .NET SDK that `global.json` pins, and the Debug build of the solution for the three Roslyn versions. The tests ran once during the build, so the reference assemblies and NuGet packages they use are cached.

- `ma-test [roslyn5.0|roslyn5.6|roslyn5.9] [test runner arguments]` runs the tests without building them again, for example `ma-test roslyn5.9 --filter-class "*UseStringComparerAnalyzerTests"`.
- A reproducer is a test in `tests/Meziantou.Analyzer.Test/Rules/<Rule>Tests.cs` that uses the existing harness (`Meziantou.Analyzer.Test.Harness.CSharpAnalyzerTest` and `CSharpCodeFixTest`, built on Microsoft.CodeAnalysis.Testing: set `TestCode` and, for a code fix, `FixedCode`). A test that needs a NuGet package that the existing tests do not use cannot download it offline.
- `tests/Meziantou.Analyzer.Fuzz` runs every analyzer and code fix on mutated C# code and reports crashes, hangs, and code fixes that break or do not change the code. Its `README.md` explains how to run it and how to replay a finding.
- After a change, rebuild with `dotnet build Meziantou.Analyzer.slnx --configuration Debug`.

## How to rate severity

- High: a code fix that, applied to correct code, introduces a security weakness without any visible sign (no compiler error, no test change expected), with default options.
- Medium: a crash or a hang of the compiler or of the IDE process, or a CPU or memory blowup, caused by small, plausible code; a suppressor that hides a real security warning.
- Low: an analyzer exception that Roslyn catches and reports as `AD0001`; a code fix that produces code that does not compile; a code fix that changes behavior in an obvious way; slow analysis of unusual code.

Nothing in this repository is expected to be critical.
