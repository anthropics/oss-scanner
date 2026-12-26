# Threat model: OpenFGA Language

## What this project does and where untrusted input enters

This repository defines the OpenFGA modelling language. It holds one ANTLR grammar (`OpenFGALexer.g4`, `OpenFGAParser.g4`) and three libraries built on it, in Go (`pkg/go`), JavaScript (`pkg/js`) and Java (`pkg/java`).

**This enrolment covers the grammar and the Go library only.** The Go library is `github.com/openfga/language/pkg/go`:

- `transformer/`: DSL to JSON or protobuf and back, `fga.mod` files, modular models.
- `validation/`: model validation and the tuple field rules.
- `graph/`: the authorization model graph and the weighted graph.
- `utils/`, `errors/`, and the generated parser in `gen/`.

It is a library. It opens no file, opens no socket and starts no process. What it does is turn text or JSON written by someone else into an authorization model, decide whether it is valid, and derive a graph from it. Other programs then act on the result: the OpenFGA server (`github.com/openfga/openfga`) uses `graph/` for its typesystem and for the Check and ListObjects algorithms, and the `fga` CLI uses `transformer/` to convert models. A model that is parsed, transformed or graphed wrongly can become a wrong authorization answer in every application that relies on that server.

Treat the following as attacker-controlled:

- **DSL text** given to `ParseDSL`, `TransformDSLToProto`, `TransformDSLToJSON`, `TransformModularDSLToProto` and `TransformModuleFilesToModel`.
- **JSON models and `AuthorizationModel` protobuf messages** given to `LoadJSONStringToProto`, `TransformJSONStringToDSL`, `TransformJSONProtoToDSL`, `ValidateJSON`, `NewAuthorizationModelGraph` and `WeightedAuthorizationModelGraphBuilder.Build`. In the server, a model comes from any client allowed to call `WriteAuthorizationModel`, which is often the same tenant that writes tuples. Do not assume a model reaching `graph/` was produced by the transformer or passed validation first; state in the report which of the two the reproducer needs.
- **`fga.mod` files and the module files they name** (`TransformModFile`). The library reads no files itself, but its callers open the paths it returns, so the checks on `contents` entries (no `../`, no absolute path, `.fga` extension, percent-decoding, backslashes) are a security boundary.
- **The strings given to the object, user, relation and condition rules** (`ValidateObject`, `ValidateUser` and the rest of `validation/validation-rules.go`), which callers use to check tuples.
- **Every name inside those inputs**: type, relation, condition, parameter, module and file names, including ones chosen to collide with separators (`#`, `:`, `*`), with the labels the graph builds from them, or with regular expression syntax.

Trusted: the application calling the library and the options it passes, and the shared test data in `tests/data/`.

## Components that matter most / least

Most important, in this order:

1. **`pkg/go/graph/`**, above all the weighted graph (`weighted_graph.go`, `weighted_graph_builder.go`, the node and edge types). The server plans queries from its weights, edges, wildcards, direct-assignment lists and cycle flags (recursive relation, tuple cycle). Look for a model where any of these is wrong, missing or attributed to the wrong node: a missing edge or type, a weight that is too low, a wildcard not propagated, a cycle not flagged, an operator node (`union`, `intersection`, `exclusion`) with the wrong children or order, or two different relations that map to one node label. Userset weights are not computed by `Build`: `GetNodeWeight` and `GetEdgeWeight` compute them on first use, for a `type#relation` key that can come from a request, and store them in the node or edge. Wrong values there count the same. Also in scope: a panic, unbounded recursion or super-linear time or memory while building the graph from a small model or answering one of those lookups, and data races when a built graph is used from several goroutines (the server shares one graph across requests).
2. **`pkg/go/transformer/`**. The DSL is what people review; the JSON is what the server stores. A model whose DSL and JSON mean different things is a finding: wrong operator precedence or grouping with `or`, `and`, `but not` and parentheses, a dropped or added type restriction, wildcard or condition, a relation attached to the wrong type, a module or `extend type` merge that changes another module's relations, or DSL that does not survive DSL to JSON to DSL. So is a crash, hang or runaway memory from crafted DSL, JSON or `fga.mod` content, and a `fga.mod` entry that passes the path checks but resolves outside the module directory.
3. **`pkg/go/validation/`**. A model it accepts that it should reject, when the accepted model then makes the graph or the server behave unsoundly; a tuple field rule that accepts a string with an embedded separator or control character; and crashes or runaway time (cycle and entry-point detection, duplicate detection, regular expressions built from input).
4. **The grammar** (`OpenFGALexer.g4`, `OpenFGAParser.g4`), where an ambiguity or an over-permissive rule makes the Go parser accept text and read it as something other than what it says.

Less important: `pkg/go/utils/` and `pkg/go/errors/` (line and column lookup, error text), the generated parser in `pkg/go/gen/` (do not report on the generated code itself; if the grammar is at fault, report it against the `.g4` files), `docs/`, the Makefiles, `antlr.Containerfile`, `.github/` and the release configuration.

Not in scope:

- **The JavaScript and Java libraries, `pkg/js/` and `pkg/java/`.** They are not built in this image; do not audit them and do not report findings that exist only there. Much of their logic is a port of the Go library, so when a Go finding plainly applies to the same code in one of them, say so in one line of the Go report instead of opening a second one.
- Bugs in the OpenFGA server or the `fga` CLI. They belong to the `openfga` and `openfga-cli` enrolments. A finding belongs here when the wrong value comes out of this repository's code, whichever program shows the effect.
- Flaws wholly inside a dependency (the ANTLR runtime, `gonum`, `protobuf`, `yaml`, the OpenFGA API module). Report them only if input to this library reaches the flaw, and say how.
- Test files, and anything that needs the calling application to pass hostile options.

## How to exercise it

The source is at `/src` and the Go module is `/src/pkg/go`. There is no network, and everything below works without it.

- **Tests** (Go 1.27): `cd /src/pkg/go && go test ./...`, or with `-race` (the build cache is warm for both). One test: `go test ./transformer/... -run TestDSLToJSONTransformerForValidCases -v`. Do not use the root `make test-go`, which runs ANTLR through Docker first.
- **Reproducers**: add a `_test.go` file in the package concerned. `go test -fuzz` works too. Every module the library needs is in the module cache, but no others can be fetched.
- **Test data** shared with the other libraries is in `/src/tests/data/`: `transformer/` and `transformer-module/` hold DSL and JSON pairs, the `*-validation-cases.yaml` files hold invalid models with the errors expected, and `equivalent-checks-cases.yaml` holds models paired with tuples and the check results expected. They are the quickest source of seed inputs.
- **Grammar**: after editing a `.g4` file, regenerate the Go parser with `antlr4` (ANTLR 4.13.1). `/app` is a link to `/src`, as in the Makefile's container; use this exact command and the output for an unchanged grammar is byte-identical to the checked-in parser, so a patch shows only what the grammar change caused. Do not run `gofmt` on `pkg/go/gen`.
  - `cd /src && antlr4 -Dlanguage=Go -o pkg/go/gen /app/OpenFGALexer.g4 /app/OpenFGAParser.g4`
  - A grammar change also needs the JavaScript and Java parsers regenerated before it can merge (`make antlr-gen-js antlr-gen-java`). They cannot be built or tested here; say in the report that this step is left to the maintainers.
- There is no OpenFGA server in this image. To show that a wrong graph changes a server answer, say which weight, edge or flag is wrong and what the model's semantics require; the `openfga` enrolment has a running server.

## How you rate severity

Rate a finding by what an attacker who controls only the input (DSL, JSON, protobuf model, `fga.mod`, tuple fields) gains in a program that uses the library as documented.

- **Critical**: crafted input makes the library execute code or commands; or a simple, common model for which `graph/` or `transformer/` produces a result that makes the server grant access the model does not grant.
- **High**: an incorrect graph or transformation that grants access for a realistic model (a missing exclusion or intersection operand, a wildcard or type restriction that widens, a tuple-to-userset edge to the wrong type). A panic, stack overflow or runaway CPU or memory in `graph/`, `transformer/` or `validation/` from a small model, since the server builds the graph from models its clients write. A `fga.mod` entry that passes the path checks and names a file outside the module directory.
- **Medium**: the same incorrect results when they need an unusual model, or when they only deny access that should be granted. A model accepted by `validation/` that it should reject for a security-relevant reason. A data race in the graph when goroutines only call its documented read methods.
- **Low**: an invalid model accepted with no effect on its meaning. Wrong line or column numbers, or error text built from input that misleads the reader.
- Informational findings with no demonstrated path from attacker input are not worth reporting.

Resource use that grows in proportion to the size of the input is not a finding; the caller limits the size. Report it when a small input costs far more than its size suggests.

## Anything to leave alone

- `MustTransformDSLToProto` and `MustTransformDSLToJSON` panic on invalid input by design.
- Schema 1.0 is not supported, and nested rewrites are only partly supported in the DSL (`UnsupportedDSLNestingError`, issue #113). Both are documented.
- The Go and JavaScript validators do not always report the same number of findings, or in the same order, for an invalid model; the comment on `validate` in `pkg/go/validation/validate.go` explains why. It is not a finding.
- The feature tables in the README and `AGENTS.md` lag behind the code (for example, on which libraries have semantic validation). Do not report documentation that is out of date.
- Do not report that the library sets no limit on input size, or that `LoadJSONStringToProto` discards unknown JSON fields.
- Do not report issues in test files, in `tests/data/`, or in the generated parser.
