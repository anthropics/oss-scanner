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

Documents are untrusted. Callers of the services are expected to be trusted, within limits the operator sets:

- **Untrusted data**: the bytes of a document, and everything derived from them (embedded documents, declared lengths,
  entry names, metadata, links, XML). This applies however Tika is run and is the main attack surface.
- **Callers**: HTTP or gRPC clients of `tika-server` and `tika-grpc`. By default neither service authenticates
  callers; both can be configured to require client certificates (mutual TLS: `server.tlsConfig` with
  `clientAuthenticationRequired` for `tika-server`, `--client-auth-required` for `tika-grpc`), and both are
  documented as for trusted callers on a trusted network. `tika-grpc` assumes trusted callers outright: its
  callers can reconfigure it. For `tika-server`, callers should be trusted too, but the operator can set limits and
  leave capabilities off so that a careless or misbehaving caller cannot do more than the operator allowed. What we
  want to know is whether those operator settings hold on every endpoint and code path.

Three things are trusted:

- **Configuration**: `tika-config.json`, the command line, system properties and the environment come from the
  operator, and so does everything they name and the process loads: plugin zips, the classpath, model files,
  keystores, external program paths. That a plugin or a jar on the classpath can run code is not a finding.
- **The host**: a local user or process that can read or write the temp directory, the process's files or memory, or
  the channel between the tika-pipes client and its forked JVM already has the privileges of the user running Tika.
- **Configured services**: inference endpoints (embedding, OCR/VLM, transcription), the stores behind fetchers and
  emitters, and tika-grpc's configuration store are the operator's, and they and what they return are trusted.
  Sending them document content is what they are for. The documents fetched from a store are still untrusted data.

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
- a `tika-server` request that gets past what the operator configured: it reaches an off-by-default capability
  (`allowPipes`, `allowPerRequestConfig`) while the flag is off, sets an `@OperatorOnly` property (a path, executable,
  class name, URL or credential), or reads or writes files or credentials on the server;
- mutual TLS that is configured and does not hold: a client without a trusted certificate that is served, or an
  endpoint or port that the TLS setting does not cover;
- an operator limit that is not applied: a request, output, embedded-document, temp-file, metadata or timeout limit
  that is accepted at load time and then not enforced on some endpoint, code path or transport, or that a request
  can loosen rather than tighten;
- XHTML or Markdown output in which document text becomes markup, or an attribute value such as a URL breaks out
  of its attribute or link.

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

The same goes for the external programs (GDAL, ffmpeg, ImageMagick, tesseract, exiftool, pdftoppm, unrar, `file`,
`strings`). A crash, hang or memory corruption inside one of them is out of scope; do not fuzz or audit them. GDAL
in particular has a very large driver surface, is opt-in (it is in `tika-parsers-extended`, not the standard
package), and is not something Tika can make safe.

Tika's side of the call is in scope, and that is more than the command line. A library or program may be working
as its authors intend and still be unsafe to hand a document to. If a document, run the way Tika runs the tool, makes
it open another file, fetch a URL or run a command, that is a finding against Tika even though the behaviour is the
tool's: Tika chooses what reaches the tool, under what name, in which directory and with which options, and can
usually work around it. Rate it by what the document achieves (file read, network access, execution). Also in
scope: a restriction Tika applies that does not hold (for GDAL, the `allowedFormats` driver list and the block on
`/vsicurl/` names).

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
- Unpack embedded files to disk, where embedded file names become paths:
  `java -jar tika-app/target/tika-app-*.jar -z --extract-dir=<dir> <file>`, `-Z` to unpack recursively, and batch
  mode `-i <inputDir> -o <outputDir> -Z`. Vary `--unpack-format` (FRICTIONLESS, REGULAR) and `--unpack-mode`
  (DIRECTORY, ZIPPED). `-f` parses in a forked JVM, with `--task-timeout=<ms>`.
- Run the server from its unzipped distribution, not from `target/`:
  `cd /opt/tika-server && java -jar tika-server-standard-*.jar` listens on `localhost:9998`. Exercise at least
  `/tika`, `/rmeta`, `/unpack` and `/unpack/all` (`curl -T <file> http://localhost:9998/rmeta`; the unpack endpoints
  return a zip). In the default configuration a multipart POST to `/tika/config` returns 403. After changing
  server code, rebuild with `./mvnw clean install -pl tika-server/tika-server-standard -Pfast` and unzip
  `tika-server/tika-server-standard/target/tika-server-standard-*.zip` into a new directory.
- tika-pipes with the file-system fetcher and emitter is what batch mode (`-i`/`-o`) runs. The code is in
  `tika-pipes/tika-pipes-plugins/tika-pipes-file-system`, and its tests (`FileSystemEmitterTest`,
  `ConfigExamplesTest`) show configurations. Look at fetch keys against `basePath` and at emit keys built from
  embedded file names.
- The other fetchers and emitters (S3, GCS, Azure Blob, HTTP, Solr, Elasticsearch, OpenSearch, Qdrant, Kafka, JDBC,
  Microsoft Graph, Google Drive) need services the scan does not have: review them by reading. What matters is a
  value that comes from a document (an embedded file name, a metadata key or value) reaching a path, object key,
  query or request body unescaped, and a credential reaching logs, metadata or an error message. A fetch or emit
  key chosen by the operator or a caller is theirs to choose.
- Inference (`tika-parsers/tika-parsers-ml/tika-inference` and `tika-vlm`) sends document content to HTTP endpoints
  the operator configures; a local mock endpoint is enough to exercise it. What matters is that a document or a
  request cannot change the endpoint URL or credentials, or run a binding the operator did not allow, and that
  credentials do not reach output, metadata or error messages.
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

- **Critical**: a document executes code or an attacker-chosen command, or reads or writes an attacker-chosen file
  outside Tika's working directories (XXE with the content returned, path traversal on read or on unpack/emit).
- **High**: a document reaches the network (SSRF, an external entity or resource fetched by URL) and a response or
  a signal comes back in the output or over the network; a document escapes the tika-pipes process boundary; a
  request to a default-configuration `tika-server` executes a command or reads or writes a file on the server; a
  client is served without a trusted certificate when mutual TLS is required.
- **Medium**: a document defeats tika-pipes' memory or timeout limits (the fork is not killed, the parent is taken
  down, child processes are orphaned); a request to a default-configuration `tika-server` reaches an off-by-default
  capability or sets an `@OperatorOnly` property; a blind network or file-existence oracle with no content
  returned; document text that breaks out of XHTML or Markdown escaping.
- **Low**: an operator limit that is not applied to a request, or that a request can loosen. Hardening: anything on
  `tika-grpc` that needs only a caller; anything that needs an off-by-default capability to have been enabled by the
  operator; exception messages or logs that expose paths or document text; request-level hardening of the servers.

In-process Denial of Service is not a vulnerability; see below.

## Anything to leave alone

Do not report these as vulnerabilities. They are documented positions, not oversights:

- **In-process Denial of Service.** An `OutOfMemoryError`, `StackOverflowError`, infinite loop, slow parse or uncaught
  `RuntimeException` from parsing a document in-process: `AutoDetectParser` or any parser called directly, or
  `tika-app` on a single file without `-f`. These
  are bugs we fix, not security issues. Report one only if it is cheap to describe and has a small reproducer, at
  **low**, titled as a robustness bug. Do not send a report per parser for the same pattern. The exception is a
  document that gets past tika-pipes' protections (the fork's timeout, its memory ceiling or the process boundary):
  that is a security issue, rated as above. Check each such finding where tika-pipes does the parsing (`tika-app -f`,
  `tika-app` unpack and batch modes, `tika-server`) before rating it.
- **Disk.** A document that fills the temp directory. Disk is not one of the limits tika-pipes enforces.
- **Denial of Service by a caller** of `tika-server` or `tika-grpc`: request floods, slow clients, large uploads,
  exhausted connections.
- **No authentication, authorization, TLS, CSRF protection or rate limiting by default** in `tika-server` or
  `tika-grpc`. Securing access is the operator's job, and TLS is theirs to turn on. That `tika-grpc` can be
  reconfigured by its callers is documented. In scope is only TLS or client authentication that the operator
  configured and that does not hold.
- **Anything that requires an operator-enabled capability** (`allowPipes`, `allowPerRequestConfig`,
  `allowComponentManagement`) or an operator-written configuration (external parser command lines, fetcher base
  paths, class names). A setting that enables a capability does what it was asked. At most a low hardening note.
- **Local attackers**: another user or process on the same host reading the temp directory, connecting to the
  pipes loopback channel, changing files or environment variables, or racing temp-file names.
- **Hostile content in the output**: `javascript:` and `data:` links, image and frame sources, formula-like cell
  values, control characters, text that looks like markup in plain text output or metadata. Tika extracts; the
  consumer sanitizes, and a client that follows a link or loads a resource the output names does so on its own
  account. In scope only when escaping itself fails.
- **Configured services misbehaving**: a hostile or malformed response from an inference endpoint, a fetcher or
  emitter backend or the configuration store, and document text that steers the model behind an inference endpoint
  (prompt injection). What a model returns is extracted content like any other.
- **Wrong detection or wrong extraction**: polyglots, files crafted to be detected as another type, text that is
  missed or garbled.
- **Bugs in third-party libraries** with no Tika-side cause, and known CVEs in dependency versions (we track those).
- **Credentials held as Java Strings**, and weak digests (MD5, SHA-1) used as content fingerprints rather than for
  security.
