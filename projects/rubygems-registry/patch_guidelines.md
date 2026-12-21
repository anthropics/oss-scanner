# How we would like patches made

## Size and scope of a fix

- As narrow as the bug allows. Fix it where the check belongs: the policy, the
  validation, or the controller filter that should have refused the request.
- If sibling actions or call sites have the same root cause, fix them in the
  same patch and say so.
- No refactoring, renaming or reformatting of lines the fix does not need.
- Do not add a gem. Do not change `Gemfile.lock` unless the fix is a dependency
  update, and then change only that dependency.
- A schema change is a migration under `db/migrate/`, in the form
  `bin/rails generate migration` produces, with the matching change to
  `db/schema.rb`, and it must pass strong_migrations. Changes to existing data
  belong in a `MaintenanceTasks::Task` (see `doc/maintenance-tasks.md`), not in
  a migration or a one-off script.

## Code style

- Follow the surrounding code. Ruby must pass `bin/rubocop` with the
  repository's `.rubocop.yml`; ERB must pass `bin/herb analyze`; JavaScript is
  formatted with `bin/prettier`.
- Do not add code comments. This is a project rule (`AGENTS.md`). Leave existing
  comments as they are unless the code they describe changes. Put the reasoning
  in the commit message instead.
- New Ruby files start with `# frozen_string_literal: true`.
- Text shown on the website or in emails goes in `config/locales/en.yml`, with
  the other locales filled in the way `bin/fill-locales` does. API-only
  messages, admin strings and log lines stay in plain English.

## Tests

- Every patch comes with a regression test. The project does not accept changes
  without tests.
- The test must fail without the fix and pass with it.
- Add it to the nearest existing file: `test/integration/` for full requests,
  `test/functional/` for controllers, `test/policies/` for authorization rules,
  `test/models/`, `test/jobs/`, or `test/system/` when a browser is needed.
  Match that file's style (Minitest with shoulda-context and FactoryBot).
- For a fix to a security check, test the check itself with cases that should
  be allowed and cases that should be denied. For each denial, assert the
  response and also that nothing changed: no record created or updated, no
  email sent, no job enqueued.

## Branch and commit message

- Against `master`.
- One logical change per commit.
- The subject is a short sentence in the imperative, capitalized, with no
  prefix and no full stop, that describes the change in behaviour, for example
  `Require confirmed ownership for org onboarding and gem transfer` or
  `Validate WebAuthn callback port`.
- The body says in a few lines what was wrong and what the fix does.
