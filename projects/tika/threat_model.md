# Threat model

The authoritative version is Tika's published security model, https://tika.apache.org/security-model.html,
with `SECURITY.md` and `docs/modules/ROOT/pages/security.adoc` in the repository. This file summarises it
for the scanner. Where they disagree, the published model wins.

## What this project does and where untrusted input enters

Apache Tika detects the type of a file and extracts text and metadata from it: PDF, Microsoft Office, OpenDocument,
email, archives, images, audio/video, XML/HTML and several hundred other formats. Most parsing is done by third-party
libraries (PDFBox, POI, Commons Compress, ...) that Tika wraps. It is used as a Java library (`tika-core`,
`tika-parsers`), a command line tool (`tika-app`), an HTTP service (`tika-server`), a gRPC service (`tika-grpc`) and a
batch pipeline (`tika-pipes`, which parses each document in a forked JVM).

There are two kinds of untrusted input:

- **Untrusted data**: the bytes of a document, and everything derived from them (embedded documents, declared lengths,
  entry names, metadata, links, XML). This applies however Tika is run and is the main attack surface.
- **Untrusted callers**: HTTP or gRPC clients of `tika-server` and `tika-grpc`. Neither service authenticates callers;
  both are documented as for trusted networks only. In scope is what a caller can reach in the **default**
  configuration.

Two things are trusted:

- **Configuration**: `tika-config.json`, the command line, system properties and the environment come from the
  operator.
- **The host**: a local user or process that can read or write the temp directory, the process's files or memory, or
  the channel between the tika-pipes client and its forked JVM already has the privileges of the user running Tika.

The defects we want found:

- a document that makes Tika read a local file, open a network connection or fetch a URL (XXE, SSRF, external
  entities, DTDs, XInclude, remote resources named inside a file);
- a document that causes code or command execution: arguments or file names that reach an external program
  (tesseract, ffmpeg, exiftool, gdalinfo, ImageMagick, pdftoppm, unrar, `file`, `strings`), deserialization of
  untrusted objects, class loading or scripting driven by document content;
- a document that writes or reads outside where it should: path traversal through archive entry or attachment names
  in the unpack and emit paths, symlink or temp-file misuse that crosses out of Tika's own temp directory;
- a document that defeats tika-pipes' own limits: memory, time or the process boundary. A parse that survives its
  timeout, grows past the forked JVM's heap ceiling in the parent, kills or hangs the parent, or leaves processes
  behind that the parent does not reap;
- a caller of `tika-server` or `tika-grpc` in the default configuration reaching an off-by-default capability
  (`allowPipes`, `allowPerRequestConfig`, `allowComponentManagement`), setting an `@OperatorOnly` property (a path,
  executable, class name, URL or credential), loosening rather than tightening an operator limit, or reading or
  writing files or credentials on the server;
- configuration that does not do what it says: a limit or restriction that is accepted at load time and then silently
  not enforced on some code path or transport;
- XHTML or Markdown output in which document text escapes its escaping and becomes markup structure.

## Components that matter most / least

Most:

- `tika-core`: detection (`org.apache.tika.mime`, `org.apache.tika.detect`), `TikaInputStream` and the stream
  sources, `XMLReaderUtils` (the one place XML parsers are built), `ProcessUtils` and the external-process helpers,
  limits (`org.apache.tika.config`, write/embedded/temp/metadata limits), `XHTMLContentHandler`.
- `tika-parsers/tika-parsers-standard`: every parser module, especially the ones with Tika's own format code
  (microsoft, pdf, pkg/archives, mail, xml, html, image, ocr, crypto) and the ones that run external programs.
- `tika-serialization`: JSON config loading, `@OperatorOnly`, per-request `ParseContext` restrictions.
- `tika-pipes`: `tika-pipes-core` (the fork client/server protocol and its limits), `tika-pipes-fork-parser`,
  fetchers and emitters under `tika-pipes-plugins`.
- `tika-server` and `tika-grpc`: request handling, request limits, capability flags.
- `tika-plugins-core` and `tika-pipes/tika-plugin-maven-plugin`: plugin loading.

Less, but in scope: `tika-app`, `tika-langdetect`, `tika-translate`, `tika-handlers`, `tika-xmp`, `tika-ml`,
`tika-parsers/tika-parsers-extended`, `tika-parsers/tika-parsers-ml`.

Out of scope: `tika-example`, `tika-eval`, `tika-fuzzing`, `tika-e2e-tests`, `tika-integration-tests`, `tika-bundles`,
`release-tools`, `docs`, `.github`, `.skills`, and all code and fixtures under `src/test`. Third-party libraries
themselves are out of scope: report those upstream. In scope is how Tika calls them: a missing limit, an unsafe
option, a parser Tika configures to resolve external resources.

## How to exercise it

The repository is at `/src`, built on JDK 17. Every module is installed in `/root/.m2/repository`, and Maven is
offline (`/root/.m2/settings.xml`). Use `./mvnw`. The machine is small, so build one module at a time and do not pass
`-T`.

- Run one test class: `./mvnw clean test -pl <module> -Dtest=<TestClass> -Dcheckstyle.skip=true`
  (for example `-pl tika-core`, or
  `-pl tika-parsers/tika-parsers-standard/tika-parsers-standard-modules/tika-parser-pdf-module`).
- Always include `clean`. After changing a module that others depend on, install it before testing a dependent one:
  `./mvnw clean install -pl <module> -Pfast`. `-Pfast` skips tests, checkstyle and spotless; a green `-Pfast` build
  has run no tests. tika-pipes and tika-server tests fork JVMs that load classes from `/root/.m2`, not from
  `target/classes`.
- Parse a file from the command line:
  `java -jar tika-app/target/tika-app-*.jar --help`; `-J -t <file>` gives the recursive JSON output with every embedded
  document and parse exceptions in metadata.
- Run the server from its unzipped distribution, not from `target/`:
  `cd /opt/tika-server && java -jar tika-server-standard-*.jar` listens on `localhost:9998`;
  `curl -T <file> http://localhost:9998/rmeta`. After changing server code, rebuild with
  `./mvnw clean install -pl tika-server/tika-server-standard -Pfast` and unzip
  `tika-server/tika-server-standard/target/tika-server-standard-*.zip` into a new directory.
- Without a network the JVM logs `Could not determine local host name` at start-up; it is harmless.
- Test documents are under each module's `src/test/resources/test-documents`. Synthesize new inputs; the existing
  tests show how (`TikaTest.getXML`, `getRecursiveMetadata`).
- `TestXXEInXML` and `GeographicInformationXxeTest` are the oracles for external-entity behaviour and the model for
  demonstrating one.
- `tika-fuzzing` has Jazzer `@FuzzTest` targets for `AutoDetectParser`; see its `README.md`.
- tesseract, ffmpeg, exiftool, gdal, ImageMagick, pdftoppm, `file` and `strings` are installed (`unrar` if the image
  build could fetch it). With tesseract on the PATH, Tika runs OCR on every image it meets, which is slow; turn it
  off with a config when OCR is not what is being tested.

A finding should be shown through a public entry point (`AutoDetectParser`, `tika-app`, a `tika-server` endpoint, a
pipes run), not by calling an internal method with arguments no document can produce.

## How you rate severity

- **Critical**: a document, or a caller of a default-configuration `tika-server` or `tika-grpc`, executes code or an
  attacker-chosen command, or writes an attacker-chosen file outside Tika's working directories.
- **High**: a document reads a local file or reaches the network (XXE, SSRF) and the content or a signal comes back
  in the output or over the network; path traversal on read or on unpack/emit; a default-configuration caller
  reaches an off-by-default capability, sets an `@OperatorOnly` property or reads server credentials; a document
  escapes the tika-pipes process boundary.
- **Medium**: a document defeats tika-pipes' memory or timeout limits (the fork is not killed, the parent is taken
  down, child processes are orphaned); a limit or restriction that is configured and silently not enforced; a
  blind network or file-existence oracle with no content returned; document text that breaks out of XHTML or
  Markdown escaping.
- **Low**: hardening. Anything that needs an off-by-default capability to have been enabled by the operator; exception
  messages or logs that expose paths or document text; request-level hardening of the servers.

In-process Denial of Service is not a vulnerability; see below.

## Anything to leave alone

Do not report these as vulnerabilities. They are documented positions, not oversights:

- **In-process Denial of Service.** An `OutOfMemoryError`, `StackOverflowError`, infinite loop, slow parse or uncaught
  `RuntimeException` from parsing a document with `AutoDetectParser`, `tika-app` or any parser called directly. These
  are bugs we fix, not security issues. Report one only if it is cheap to describe and has a small reproducer, at
  **low**, titled as a robustness bug. Do not send a report per parser for the same pattern.
- **Disk.** A document that fills the temp directory. Disk is not one of the limits tika-pipes enforces.
- **Denial of Service by a caller** of `tika-server` or `tika-grpc`: request floods, slow clients, large uploads,
  exhausted connections.
- **Missing authentication, authorization, TLS, CSRF or rate limiting** in `tika-server` or `tika-grpc`. Securing
  access is the operator's job. That `tika-grpc` can be reconfigured by its callers is documented.
- **Anything that requires an operator-enabled capability** (`allowPipes`, `allowPerRequestConfig`,
  `allowComponentManagement`) or an operator-written configuration (external parser command lines, fetcher base
  paths, class names). A setting that enables a capability does what it was asked. At most a low hardening note.
- **Local attackers**: another user or process on the same host reading the temp directory, connecting to the
  pipes loopback channel, changing files or environment variables, or racing temp-file names.
- **Hostile content in the output**: `javascript:` and `data:` links, formula-like cell values, control characters,
  markup fragments carried as text or metadata. Tika extracts; the consumer sanitizes. In scope only when escaping
  itself fails.
- **Wrong detection or wrong extraction**: polyglots, files crafted to be detected as another type, text that is
  missed or garbled.
- **Bugs in third-party libraries** with no Tika-side cause, and known CVEs in dependency versions (we track those).
- **Credentials held as Java Strings**, and weak digests (MD5, SHA-1) used as content fingerprints rather than for
  security.
