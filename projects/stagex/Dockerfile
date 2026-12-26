# stagex (CGNT-1/stagex): staged, verified migration/backup tool --
# discover -> plan -> approve -> copy -> verify -> report.
# Python 3.9+, standard library only (pyproject.toml: dependencies = []),
# so there is nothing to fetch for the project itself. Its README states it
# needs GNU coreutils/findutils on the hosts and git for repo items.
# CI (.circleci/config.yml) runs the test suite on Python 3.12 with
# `python -m unittest discover -s tests -v`; this image mirrors that.
FROM python:3.12-slim-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates coreutils findutils git \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Build/install the project the way its packaging defines it
# (pyproject.toml: setuptools backend, console script stagex = stagex.cli:main).
# Network is available during this build and removed afterwards; the
# setuptools build requirement is fetched here, nothing is needed later.
RUN python3 -m pip install --no-cache-dir . \
    && stagex --help >/dev/null \
    && python3 -m stagex --help >/dev/null

# The unit tests (stdlib unittest, ~80s per the README). A failing test
# should not abort the image build; the scanner can run them again offline.
RUN python3 -m unittest discover -s tests -v \
    || echo "WARNING: unittest reported failures"
