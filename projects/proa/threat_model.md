# Proa security scope

Proa is an open-source Rust web framework with compiled HTML and Markdown rendering, server-side streaming and browser interactivity. Focus on vulnerabilities in Proa's maintained code, consistent with its public SECURITY.md. This includes proa_core, proa_dsl, proa_macros, proa_stream, proa_framework_core, proa_framework_axum, rsjs, rsjs_ir, rsjs_macros and proa_cli.

Prioritize security boundaries for internet-facing applications: untrusted HTTP input and application data rendered into HTML, Markdown, JavaScript or attributes; escaping and content security policy; routing and request handling; streaming and request isolation; generated client/server code and the CLI's handling of untrusted inputs. Distinguish a framework bug from an intentional application-level trust decision, an issue in an unrelated dependency, or a developer-only demo or benchmark configuration.

Assess severity based on realistic impact to users of the framework, including whether a remote or unauthenticated attacker can cross a trust boundary. Prefer minimal regression tests and a narrow patch consistent with public repository conventions. Do not publish findings or include sensitive details in public GitHub issues; use the private security advisory workflow.

The image builds the default workspace members and runs their library tests plus the selected core framework, rendering and RSJS integration tests. More extensive linked application and browser tests are documented in the repository's CI and README.
