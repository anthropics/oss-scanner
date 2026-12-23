# Threat model

## What this project does and where untrusted input enters

`eslint-plugin-jsdoc` is a set of ESLint rules which check, and with `--fix` rewrite, the JSDoc comments of JavaScript and TypeScript files. It runs inside ESLint on a developer's machine, in an editor, or in CI, with the privileges of that user.

- **Untrusted:** the content of the linted files, above all their comments: tags, `{types}`, names, descriptions and the code in `@example`. CI jobs often lint pull requests from strangers, so a crafted comment is the realistic attack.
- **Trusted:** the ESLint configuration (rule options, `settings.jsdoc`, regular expressions given in options, processors, parsers), command line arguments, environment variables, and the installed `node_modules`. A finding which needs control of one of these is not a vulnerability.

The plugin opens no network connection and starts no process.

## Components that matter most / least

- Most: the code which parses comments and types and runs for every rule (`src/iterateJsdoc.js`, `src/jsdocUtils.js`, `src/utils/`), and the fixers, which write to the user's files.
- Most: the code which reads files or resolves modules by names taken from a comment: `src/rules/importsAsDependencies.js`.
- Also in scope: `src/exportParser.js`, `src/getJsdocProcessorPlugin.js` (lints the code in `@example`) and the other rules in `src/rules/`.
- Out of scope: `src/bin/` (our own docs and types generators), `test/`, `docs/`, `.README/`, and everything in `node_modules`, ESLint and `@es-joy/jsdoccomment` included.

## How to exercise it

- The image has the repository at `/src`, with its dependencies installed and `dist/` built. `import jsdoc from '/src/src/index.js'` works without a build.
- The best reproducer is a short script which passes a code string to `new Linter().verify()` or `verifyAndFix()` from `eslint`, first with `jsdoc.configs['flat/recommended']` or `flat/recommended-typescript`.
- `npx mocha` runs all tests offline. `npx mocha test/rules/index.js --rule check-types` runs one rule.

## How you rate severity

- **Critical:** a linted file makes the plugin run code of the attacker's choice.
- **High:** a linted file makes the plugin read files outside of the project and expose their content; or `--fix` turns text of a comment into code which then runs.
- **Medium:** a small file (up to about 50 KB) makes ESLint hang for minutes, run out of memory or crash with one of the `recommended` configs.
- **Low:** the same, but only with an option or rule which is off by default, or only with a much larger file.

## Anything to leave alone

- A regular expression which is slow only because of a pattern in the user's own configuration.
- Wrong or missing reports, and fixes which only format badly. They are normal bugs, please do not report them here.
- Known advisories in development dependencies.
