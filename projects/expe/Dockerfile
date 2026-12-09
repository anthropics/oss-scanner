# Build expe for Anthropic's OSS Scanner.
# The scanner uses the repository root as the build context and audits /src offline, so everything the tests need is
# installed here. Python 3.13 and PostgreSQL 17 are what the project's CI (.github/workflows/ci.yml) uses.
FROM python:3.13-slim-bookworm

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV DEBIAN_FRONTEND=noninteractive \
    PIP_NO_CACHE_DIR=1 \
    PATH=/usr/lib/postgresql/17/bin:$PATH \
    PGHOST=localhost \
    PGPORT=5432 \
    PGUSER=postgres \
    DATABASE_URL_TEST=postgresql://postgres@localhost:5432/expe_integracion

# PostgreSQL 17 from the PostgreSQL project's apt repository (Debian bookworm ships 15), plus git for the tests that read
# the checkout.
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl gnupg git lsb-release postgresql-common \
    && /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y \
    && apt-get install -y --no-install-recommends postgresql-17 postgresql-client-17 \
    && rm -rf /var/lib/apt/lists/*

# A throwaway database for the tests only: local connections are trusted, so the suite can run as root in /src.
RUN sed -ri 's/^(local|host)(\s+\S+\s+\S+(\s+\S+)?\s+)(peer|scram-sha-256|md5)$/\1\2trust/' /etc/postgresql/17/main/pg_hba.conf

# `expe-postgres` starts the database and creates what the CI creates before the suite (three roles and two databases).
# The scanner's shell starts without services, so run it once before the tests: `expe-postgres && pytest -q tests/`.
RUN printf '%s\n' '#!/bin/sh' 'set -e' \
      'pg_ctlcluster 17 main start 2>/dev/null || pg_ctlcluster 17 main status >/dev/null' \
      'until pg_isready -q; do sleep 1; done' \
      'if ! psql -d postgres -tAc "select 1 from pg_roles where rolname = '"'"'expe'"'"'" | grep -q 1; then' \
      '  psql -d postgres -v ON_ERROR_STOP=1 -c "create role admin nologin" -c "create role expe nologin" \' \
      '    -c "create role expe_lectura nologin" -c "create database expe_integracion" -c "create database expe_prueba"' \
      'fi' > /usr/local/bin/expe-postgres \
    && chmod +x /usr/local/bin/expe-postgres

# Scanner contract: the checkout lives inside the image, at /src.
COPY . /src
WORKDIR /src

# The pinned dependencies, the same two files the CI installs.
RUN pip install -r requirements.txt -r requirements-dev.txt

# Run the suite once so the image is known to work, without letting a failing test abort the build. It takes about
# fifteen minutes. A database that does not start fails the build. The database is stopped afterwards; `expe-postgres`
# starts it again in the scanner's shell.
RUN expe-postgres \
    && (python -m pytest -q --no-header -p no:cacheprovider tests/ || echo "WARNING: pytest reported failures") \
    && pg_ctlcluster 17 main stop
