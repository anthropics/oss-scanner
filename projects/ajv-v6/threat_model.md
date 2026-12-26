# Threat model

## What Ajv 6 does and where untrusted input enters

This is the `v6` branch of Ajv, published on npm as `ajv@6` (dist-tag `legacy`). It validates data against
JSON Schema draft-07 and, with their meta-schemas, draft-06 and draft-04 (draft-04 also with the `schemaId`
option). It compiles each schema into a
JavaScript function: the keyword code comes from the doT templates in `lib/dot/`, which `npm run build` compiles
into `lib/dotjs/`, and `lib/compile/index.js` evaluates the assembled code with `new Function`. Applications use
the validators on data from the network: request bodies, API payloads, messages, configuration.

Untrusted:

- data passed to validators: any JSON value, and any JavaScript value produced by a JSON parser;
- values that keywords read from the data through `$data` references (option `$data: true`).

Trusted, as application code (`README.md`, "Untrusted schemas"):

- schemas, including referenced schemas and schemas returned by `loadSchema`;
- options, custom keywords (`addKeyword`), formats added with `addFormat`, `processCode`, `regExp`,
  `serialize` and `loadSchema`.

The worst case of an untrusted schema should be denial of service, not code execution (advisory of
CVE-2020-15366).

## Components that matter most / least

Most:

- `lib/dot/*.jst` and `lib/dot/*.def`: keyword code templates. A fix goes into the template; `lib/dotjs/` is
  generated.
- `lib/compile/index.js` and `lib/compile/util.js`: code assembly and escaping (`toQuotedString`,
  `escapeQuotes`, `getProperty`, `getPathExpr`, `getData`). Any path by which a schema value or a data value
  reaches generated code unescaped.
- `$data` resolution (`getData` in `lib/compile/util.js`) and the keywords that accept it (`lib/data.js`);
  data mutation by `removeAdditional`, `useDefaults` and `coerceTypes`.
- `lib/compile/formats.js`: the built-in formats and their lookup by name.
- `lib/compile/resolve.js`, `lib/compile/schema_obj.js` and `lib/ajv.js`: `$ref` and `$id` resolution, schema
  registry.
- `lib/compile/equal.js`, `lib/compile/ucs2length.js`, `lib/compile/async.js`, `lib/keyword.js`.

Out of scope:

- `spec/`, `scripts/`, `dist/` (browser bundles built from `lib/`), the Markdown files;
- the dependencies `fast-deep-equal`, `fast-json-stable-stringify`, `json-schema-traverse` and `uri-js`,
  except a fault in how Ajv uses them;
- `ajv-keywords`, `ajv-errors`, `ajv-async` and `ajv-pack`, which are separate packages.

## How to exercise it

- `/src` is built: `lib/dotjs/` is generated, and `require("/src")` is the `Ajv` class. The tests load
  `lib/`: after a change under `lib/dot/`, run `npm run build` to regenerate `lib/dotjs/`.
- `npm run test-spec` runs the whole suite offline, with the JSON-Schema-Test-Suite submodule checked out;
  `AJV_FAST_TEST=true` drops most option combinations. One file: `npx mocha spec/issues/<file>.spec.js`.
  `npm test` runs the linters first: use `npm run test-spec`.
- `spec/issues/` and `spec/options/` hold regression tests, among them `spec/issues/cve_2025_69873.spec.js`,
  `spec/issues/format_prototype_pollution.spec.js`, `spec/issues/743_removeAdditional_to_remove_proto.spec.js`
  and `spec/options/regExp.spec.js`; a reproducer is best written in the same form.
- `new Ajv({sourceCode: true})` keeps the generated code in `validate.source.code`; `processCode` receives it
  before evaluation.

## How we rate severity

- Critical: code execution or prototype pollution from untrusted data with default options.
- High:
  - code execution or prototype pollution from untrusted data with a documented option, such as `$data`,
    `removeAdditional`, `useDefaults`, `coerceTypes` or `ownProperties`;
  - a validator that accepts data its schema rejects.
- Medium:
  - denial of service from untrusted data with a schema that follows the README's "Security considerations":
    super-linear time in Ajv's own code, an uncaught exception, or stack exhaustion on data without circular
    references;
  - ReDoS through a `$data` value on a path that ignores the `regExp` option (precedent: CVE-2025-69873, rated
    medium);
  - code execution or prototype pollution from an untrusted schema (precedent: CVE-2020-15366, rated medium).
- Low: wrong error objects, messages or `dataPath`; a validator that rejects data its schema accepts.

## Anything to leave alone

- Stack overflow or slow compilation from untrusted schemas.
- ReDoS from `pattern`, `patternProperties` or `format` in trusted schemas, the cost of `uniqueItems`, and
  slow validation with `allErrors: true`: the README documents all of them.
- ReDoS in the regular expressions of the built-in formats: the README says to assume every built-in format
  potentially unsafe.
- ReDoS through a `$data` pattern with the default engine: the `regExp` option set to RE2 is the mitigation of
  CVE-2025-69873.
- Circular references in data or schemas (README, "Circular references in JavaScript objects").
- The need for `unsafe-eval` under a Content Security Policy (README, "Ajv and Content Security Policies (CSP)").
- Faults in user keywords, user formats, `processCode`, `regExp`, `serialize` and `loadSchema`.
