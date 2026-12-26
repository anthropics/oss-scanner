# Threat model

## What Ajv does and where untrusted input enters

Ajv compiles JSON Schema (draft-06, draft-07, 2019-09, 2020-12) and JSON Type Definition (RFC 8927) schemas
into JavaScript functions: validators (`compile`, `compileAsync`, `validate`) and, for JTD, parsers
(`compileParser`) and serializers (`compileSerializer`). The generated code is evaluated with `new Function`
(`lib/compile/index.ts`, `lib/compile/jtd/parse.ts`, `lib/compile/jtd/serialize.ts`) or emitted as a module by
`lib/standalone/`. Applications use these functions on data from the network: request bodies, API payloads,
messages, configuration.

Untrusted:

- data passed to validators: any JSON value, and any JavaScript value produced by a JSON parser;
- strings passed to JTD parsers;
- string values inside data passed to JTD serializers that is valid for the schema;
- values that keywords read from the data through `$data` references (option `$data: true`).

Trusted, as application code (`docs/security.md`, "Untrusted schemas"):

- schemas, including referenced schemas and schemas returned by `loadSchema`;
- options, custom keywords, formats, `code.process`, `code.regExp` and `loadSchema`.

The worst case of an untrusted schema should be denial of service, not code execution (advisory of
CVE-2020-15366).

## Components that matter most / least

Most:

- `lib/core.ts`: the `Ajv` class, its registries (`formats`, `schemas`, `refs`) and option defaults.
- `lib/compile/codegen/`: code generation and escaping (`_`, `str`, `safeStringify`, `getProperty`, `Name`).
  Any path by which a schema value or a data value reaches generated code unescaped.
- `lib/compile/validate/` and `lib/vocabularies/`: keyword code; `$data` resolution (`getData` in
  `lib/compile/validate/index.ts`); data mutation by `removeAdditional`, `useDefaults` and `coerceTypes`;
  `unevaluatedProperties`, `unevaluatedItems` and `discriminator`.
- `lib/compile/jtd/parse.ts` and `lib/runtime/parseJson.ts`: JTD parsers of untrusted strings.
- `lib/compile/jtd/serialize.ts` and `lib/runtime/quote.ts`: JSON output of JTD serializers.
- `lib/runtime/`: `equal`, `ucs2length`, `timestamp`, `uri`, `validation_error`.
- `lib/compile/index.ts` and `lib/compile/resolve.ts`: `$ref`, `$id`, `$dynamicRef` and `$recursiveRef`
  resolution.
- `lib/standalone/`: module code of compiled validators.

Out of scope:

- `spec/`, `benchmark/`, `scripts/`, `docs/`, `.github/`;
- the dependencies `fast-deep-equal`, `fast-uri`, `json-schema-traverse` and `require-from-string`, except a
  fault in how Ajv uses them;
- `ajv-formats`, `ajv-keywords`, `ajv-errors` and `ajv-cli`, which are separate repositories.

## How to exercise it

- `/src` is built: `require("/src")` is the draft-07 `Ajv` class; `/src/dist/2019`, `/src/dist/2020`,
  `/src/dist/jtd` and `/src/dist/standalone` are the other entry points. The tests and `require("/src")`
  load `dist/`: after a change under `lib/`, run `npm run build`.
- `npm run test-spec` runs the whole suite offline, with the JSON-Schema-Test-Suite and json-typedef-spec
  submodules checked out; `AJV_FULL_TEST=true` adds option combinations. One file:
  `TS_NODE_PROJECT=spec/tsconfig.json npx mocha -r ts-node/register spec/issues/<file>.spec.ts`.
  `npm test` runs prettier, eslint and `npm link` first: use `npm run test-spec`.
- `spec/issues/` holds regression tests, among them `cve_2025_69873_redos_attack.spec.ts`,
  `format_prototype_pollution.spec.ts` and `743_removeAdditional_to_remove_proto.spec.ts`; a reproducer is
  best written in the same form.
- `new Ajv({code: {source: true, lines: true}})` keeps readable generated code in `validate.source`;
  `require("/src/dist/standalone").default(ajv, validate)` returns it as a module.

## How we rate severity

- Critical: code execution or prototype pollution from untrusted data with default options.
- High:
  - code execution or prototype pollution from untrusted data with a documented option, such as `$data`,
    `removeAdditional`, `useDefaults`, `coerceTypes` or `ownProperties`;
  - a validator, a standalone module or a JTD parser that accepts data its schema rejects;
  - a JTD parser that returns a value its schema rejects, or a JTD serializer whose output does not parse back
    to the valid data it was given.
- Medium:
  - denial of service from untrusted data with a schema that follows `docs/security.md`: super-linear time in
    Ajv's own code, an uncaught exception, or stack exhaustion on data without circular references;
  - ReDoS through a `$data` value on a path that ignores `code.regExp` (precedent: CVE-2025-69873, rated
    medium);
  - code execution or prototype pollution from an untrusted schema (precedent: CVE-2020-15366, rated medium).
- Low: wrong error objects, messages or `instancePath`; a validator that rejects data its schema accepts.

## Anything to leave alone

- Stack overflow or slow compilation from untrusted schemas.
- ReDoS from `pattern`, `patternProperties` or `format` in trusted schemas, the cost of `uniqueItems`, and
  slow validation with `allErrors: true`: `docs/security.md` documents all of them.
- ReDoS through a `$data` pattern with the default engine: `code.regExp` set to RE2 is the mitigation of
  CVE-2025-69873 (`docs/security.md`, "ReDoS attack").
- Circular references in data or schemas (`docs/security.md`).
- The need for `unsafe-eval` under a Content Security Policy (`docs/security.md`; standalone code avoids it).
- Faults in user keywords, user formats, `code.process`, `code.regExp`, `loadSchema` and `ajv-formats`.
