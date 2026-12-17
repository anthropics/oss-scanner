# Threat model

The canonical policy is SECURITY.md in the repository root. This file summarizes it for the scanner.

## What this project does and where untrusted input enters
- Byte Buddy is a Java library for creating and changing classes at runtime and at build time. It is embedded in an application, framework, Java agent or build plugin; it is not a standalone server.
- Code that calls Byte Buddy's API is trusted. Classes that Byte Buddy generates or rewrites run with the privileges of the code that asked for them. Generating code that does something dangerous because the calling code asked it to is not a vulnerability.
- Untrusted input reaches Byte Buddy mainly as class files and jars that it parses but did not create:
  - `TypePool` and `ClassFileLocator` reading class files from jars, directories or class loaders, for example in a build plugin that processes third-party dependencies, or in a Java agent that sees every class the JVM loads.
  - `AgentBuilder` transformations, where the bytes of any class loaded into the JVM are parsed and possibly rewritten.
  - `Plugin.Engine` and the Maven and Gradle plugins, which read and rewrite every class of a build's input.
- The local operating system is an in-scope boundary for `byte-buddy-agent`: it attaches to running JVMs itself (HotSpot and OpenJ9 attach protocols over Unix sockets, Windows named pipes and files in the temporary directory, with JNA). Another local user must not be able to hijack, spoof or ride on an attachment.

## Components that matter most / least
- Most important: `byte-buddy-dep` (the core: `net.bytebuddy.pool`, `net.bytebuddy.dynamic` including class injection and class loading strategies, `net.bytebuddy.agent.builder`, `net.bytebuddy.asm` Advice and `net.bytebuddy.build`) and `byte-buddy-agent` (self-attachment and the attach emulation).
- Important: `byte-buddy-maven-plugin` and `byte-buddy-gradle-plugin`, which run Byte Buddy over build input.
- Lower: `byte-buddy-android`.
- `byte-buddy` is `byte-buddy-dep` with ASM repackaged; report against `byte-buddy-dep`. Bugs inside ASM itself are out of scope unless Byte Buddy's use of ASM causes them.
- Out of scope: `byte-buddy-benchmark`, `byte-buddy-android-test`, the harness code in `byte-buddy-fuzz`, and all test code.

## How to exercise it
- Unit tests live under each module's `src/test`. The image is built with the Maven wrapper and is offline; run one module with `./mvnw -pl byte-buddy-dep test`, or a single test with `-Dtest=<TestClass>`.
- `byte-buddy-fuzz` holds Jazzer harnesses: `ClassFileParsingFuzzer` (parsing of arbitrary class files) and `ClassGenerationFuzzer`. The module is only in the reactor with `-Pfuzz`.
- Every module is installed into the local Maven repository of the image, so a small reproducer project can depend on `net.bytebuddy:byte-buddy` at the version in the root `pom.xml`.

## How you rate severity
- Critical: arbitrary code execution through instrumentation that the calling code did not ask for, for example crafted class file input that makes Byte Buddy generate or load attacker-chosen code; unsafe class loading or injection that escapes an intended sandbox or module boundary.
- High: privilege escalation through agent attachment (for example another local user taking over or impersonating an attach); bypassing constraints that Byte Buddy documents and enforces in code generation, for example visibility or validation checks that let generated code reach members it should not.
- Medium: denial of service from malformed class files (unbounded recursion or memory, infinite loops, crashes instead of an exception); stability issues that affect runtime safety.
- Low: edge-case validation issues and incorrect behavior that cannot be exploited.

## Anything to leave alone
- Byte Buddy uses `sun.misc.Unsafe`, reflection, `MethodHandles.Lookup`, `Instrumentation` and similar powerful APIs on purpose, so that trusted code can define and change classes. Using them is not a finding; exposing them to code that should not have them is.
- Anything that requires control of the calling code, the build configuration, the Java agent itself, the JVM or the local account that runs it.
- Running an untrusted Java agent or build plugin. That is full trust by design.
- Bugs in the JDK, in ASM or in JNA, unless Byte Buddy's use of them causes the issue.
- Outdated or vulnerable versions of Maven or Gradle libraries that `byte-buddy-maven-plugin` and `byte-buddy-gradle-plugin` compile against. Those libraries are largely provided at runtime by the Maven or Gradle installation that runs the plugin, so the versions used when building the plugins are, to a large degree, not what users run.
- Behavior on JDK versions or VMs that are not supported, and features that are marked experimental.
