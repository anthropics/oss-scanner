# Build Apache Superset for Anthropic's OSS Scanner.
# The scanner uses the repository root as the build context and audits /src offline, so everything the
# application and its tests need is installed here. This follows the `dev` target of Superset's own
# Dockerfile: the same base image family, system packages and pinned requirements/development.txt.
FROM python:3.12-slim-trixie

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV DEBIAN_FRONTEND=noninteractive \
    UV_LINK_MODE=copy \
    PIP_NO_CACHE_DIR=1

# System packages from the `dev` target of Superset's Dockerfile (headers for mysqlclient, python-ldap
# and psycopg2), a compiler for Python packages without wheels and for native npm modules, and a local
# Redis for the cache, Celery and realtime paths, which the test configuration expects on localhost.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential ca-certificates curl git pkg-config xz-utils zstd \
        default-libmysqlclient-dev libsasl2-dev libsasl2-modules-gssapi-mit libldap2-dev libpq-dev \
        libatomic1 redis-server \
    && rm -rf /var/lib/apt/lists/*

# Scanner contract: the checkout lives inside the image, at /src.
COPY . /src
WORKDIR /src

# Node.js at the version the frontend pins in superset-frontend/.nvmrc.
RUN NODE_VERSION="$(tr -d '[:space:]' < superset-frontend/.nvmrc)" \
    && case "$(dpkg --print-architecture)" in \
         amd64) NODE_ARCH=x64 ;; \
         arm64) NODE_ARCH=arm64 ;; \
         *) echo "unsupported architecture" >&2; exit 1 ;; \
       esac \
    && curl -fsSL "https://nodejs.org/dist/${NODE_VERSION}/node-${NODE_VERSION}-linux-${NODE_ARCH}.tar.xz" \
       | tar -xJ -C /usr/local --strip-components=1 \
    && node --version && npm --version

# Python: the pinned development environment (Superset itself, superset-core and the extensions CLI as
# editable installs, plus every test dependency) in a virtualenv, installed with uv as upstream does.
RUN pip install "uv>=0.11.0" \
    && uv venv /opt/venv
ENV VIRTUAL_ENV=/opt/venv \
    PATH=/opt/venv/bin:$PATH
RUN uv pip install -r requirements/development.txt

# Frontend: install the locked dependencies and build the production assets into superset/static/assets,
# so the server renders the real UI and the Jest tests can run offline.
RUN cd superset-frontend \
    && npm ci \
    && npm run build

# The websocket server used for realtime notifications.
RUN cd superset-websocket \
    && npm ci \
    && npm run build

# Run against Superset's own test configuration: a SQLite metastore under /src/superset_home, a fixed
# test SECRET_KEY, and Redis on localhost:6379.
ENV SUPERSET_HOME=/src/superset_home \
    SUPERSET_CONFIG=tests.integration_tests.superset_test_config \
    SUPERSET_TESTENV=true \
    FLASK_APP="superset.app:create_app()" \
    PYTHONPATH=/src \
    npm_config_offline=true

# Create the metastore, the default roles and the test users (admin, alpha, gamma and the others that
# `superset load-test-users` defines; password "general"), so every principal in the security model
# exists without network access. To serve the application:
#   redis-server --daemonize yes && superset run -h 127.0.0.1 -p 8088
RUN mkdir -p "$SUPERSET_HOME" \
    && superset db upgrade \
    && superset init \
    && superset load-test-users

# Run a fast, database-free slice of the unit tests so the image is known to work; a failing test must
# not abort the build. Further tests: `pytest tests/unit_tests/<path>`, or for the integration tests
# `redis-server --daemonize yes && pytest tests/integration_tests/<path>`; frontend tests with
# `npm run test -- <path>` in superset-frontend.
RUN pytest tests/unit_tests/security -q -p no:cacheprovider \
    || echo "WARNING: pytest reported failures"
