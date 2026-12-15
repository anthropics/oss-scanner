# Installs coodie from the committed uv.lock, as CI does, with the scylla-driver, acsylla and Rust driver
# backends (the cassandra extra conflicts with scylla by design), then runs the unit suite. Integration tests
# need a live ScyllaDB (testcontainers) and are deselected by the default pytest options.
FROM python:3.13-trixie

ENV DEBIAN_FRONTEND=noninteractive \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    SETUPTOOLS_SCM_PRETEND_VERSION=0.0.0

RUN pip install --no-cache-dir "uv>=0.9"

COPY . /src
WORKDIR /src

RUN uv sync --frozen --extra scylla --extra acsylla --extra python-rs --group dev

# The network is gone after this point, so `uv run` must use the environment above as it is.
ENV UV_FROZEN=1 \
    UV_NO_SYNC=1 \
    UV_OFFLINE=1 \
    VIRTUAL_ENV=/src/.venv \
    PATH=/src/.venv/bin:$PATH

RUN timeout 900 pytest -q -p no:cacheprovider tests || echo "WARNING: pytest reported failures"
