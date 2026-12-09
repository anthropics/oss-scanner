# Threat model: expe

## What this project does and where untrusted input enters

expe follows court cases in Uruguay for ordinary people (most users are not lawyers). It reads the Judiciary's public
web services, and when a case someone follows has a new entry it tells them by Telegram or by email, in plain Spanish.
It can also tell someone when a court notice ("edicto") with their own name is published. The code, comments and user
texts are in Spanish.

It is a Flask web app (`web/`), a Telegram bot that uses long polling (`telegram/`, `bot/`), and scheduled jobs: the
worker that checks cases (`worker/`), the sender that delivers notices (`sender/`), and the jobs that download and read
the published notices (`edictos.py`, `tanda_edictos.py`). Everything stores in PostgreSQL (`db/`).

Untrusted input enters through:
- **The web**: the sign-up forms (`/alta`, `/edictos/alta`, `web/alta.py`), the contact form (`web/contacto.py`) and
  every page addressed by a token in the URL (`/v/<token>`, `/e/<token>`, `/m/<token>`, `/b/<token>`, `/borrar/<token>`,
  `/s/<token>`). Anyone on the Internet can reach them.
- **Telegram**: any message or button press (callback) from any Telegram account.
- **The Judiciary's responses**: SOAP and HTML from its web services, and the PDF files of published notices. They are
  public data, but expe parses them, so a malformed or hostile response is in scope.
- **Email links**: verification and unsubscribe links carry signed or random tokens.

## The security goals, from the project's own rules

These are the rules the project holds itself to; a way around any of them is a real finding.

1. **The case title ("carátula") never leaves the backend.** It carries the full names of both parties and can reveal
   the subject of the case. It must not appear in a Telegram message, an email subject or body, a link preview or a log.
   It is shown only behind a token page. The one exception: the "Is this your case?" screen shows its first 15
   characters, only after the person has proved they control the channel (a verified email or their Telegram chat).
2. **The text of court decrees is not stored.** It is fetched, shown and discarded. There is no table for it, on
   purpose. Anything that writes decree text to the database, to a file or to a log breaks this rule.
3. **There is no index of names from the published notices.** The notice text is kept only to tell the person who asked
   about their own name. A way to list, search or enumerate the names in the notices, or to learn which names other
   accounts are watching, is a finding. The attack log keeps, for flagged connections only, an encrypted record that
   only the project's maintainer can read; a way to read it without the key is a finding.
4. **One account cannot see or change another account's data.** Tokens are 256 bits (`secrets.token_urlsafe(32)`), they
   expire, and a wrong, expired or someone else's token returns the same 404. A difference in status, body or timing
   that tells them apart is a finding. Telegram callbacks must check that the subscription belongs to the chat that
   pressed the button (`telegram/adaptador.py`).
5. **Abuse limits hold.** The web sign-up requires a proof of work and a signed form ticket (`prueba_de_trabajo.py`,
   `firmas.py`); there are limits per account, per IP address and global per day (`topes.py`, `politicas.py`), and a
   name search with results is limited to one per account. A way to skip the proof of work, forge a ticket, or get past
   a limit without many accounts or many addresses is a finding.
6. **Nothing secret reaches a log.** The Telegram bot token, email credentials, the signing key and database error
   details (which can contain the values of a key) must not be logged. `errores.py` turns database errors into class
   and constraint names only.

## Components that matter most / least

- Most: `web/` (public pages and forms), `telegram/` and `bot/` (public bot), the token handling in `bot/repositorio.py`
  and `web/repositorio.py`, `firmas.py`, `prueba_de_trabajo.py`, `topes.py`, `ataques.py` and `registro_busquedas.py`.
- Also in scope: the parsers of the Judiciary's responses (`genexus.py`, `fuentes_pj.py`, `ventanilla.py`) and the PDF
  reading, which runs in a child process with a memory limit (`pdf_hijo.py`, `pdf_acotado.py`).
- Less: `scripts/` (tools run by the maintainer on their own machine), `informes/` (documents), `despliegue/` (server
  setup run by the maintainer).

## How to exercise it

- `expe-postgres` (installed by the Dockerfile) starts PostgreSQL and creates the roles and databases the suite expects.
  Then `python -m pytest -q tests/` runs the whole suite (about fifteen minutes).
- `tests/test_web.py` has the `montar` fixture, which gives a Flask test client over a fake repository instead of the
  database; most web tests start from it. `tests/dobles.py` has fakes shared by several test files.
- `tests/test_integracion.py` runs against the real PostgreSQL, including the migrations.

## How we rate severity

- **Critical:** reading another person's data (their cases, their watched name, their email or chat) without their
  token; reading the encrypted attack log; running code on the server.
- **High:** any break of goals 1, 2 or 3 above, even without another account involved (for example, the case title or a
  decree text ending up in a log or in an email subject); forging a signed ticket; a token that can be guessed or that
  still works after it expired or was revoked.
- **Medium:** getting past an abuse limit at scale; a 404 that tells an existing token from a missing one; stored or
  reflected XSS in a page that only the attacker sees.
- **Low:** a denial of service that needs many requests (the server is small, and the limits are there for that);
  missing hardening headers with no exploit.

## Anything to leave alone

- **Case numbers ("IUE") and anything the Judiciary publishes are public by design.** That a case number, a court, a
  hearing date or the text of a published notice is visible is not a finding. The case title and the decree texts are
  the exception (goals 1 and 2).
- The project's own test data (`tests/`, `edictos_inventados.py`) is invented, including names and case numbers.
- Do not report that the server runs a single small machine, or that the bot uses long polling instead of a webhook.
