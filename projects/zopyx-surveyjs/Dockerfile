# OSS Scanner build environment for zopyx.surveyjs.
#
# The scanner uses this repository checkout as the build context (COPY . /src),
# keeps the network available while this file runs and removes it afterwards, so
# every dependency the audit needs is fetched here: CPython 3.14, the buildout
# toolchain, Plone 6.2.3, the add-on's eggs (including the zopyx packages that
# mr.developer checks out) and the test tooling.
#
# It mirrors the repository's own Dockerfile up to the point where that file
# bootstraps a demo Plone site from secrets (scripts/init_plone.py). The scanner
# does not need a running demo instance: the test suites create their own Plone
# sites through plone.app.testing.
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    PATH="/root/.local/bin:${PATH}" \
    PIP_NO_INPUT=1 \
    PYTHONWARNINGS=ignore \
    TZ=UTC

# Build toolchain for the eggs buildout compiles, plus the native libraries
# Python, Pillow, lxml (libxml2/libxslt) and the PDF stack (cairo/pango,
# Ghostscript, ImageMagick) require. fonts-dejavu-core and shared-mime-info are
# needed by the PDF and XLSX/DOCX export paths.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        fonts-dejavu-core \
        ghostscript \
        git \
        imagemagick \
        libbz2-dev \
        libcairo2 \
        libffi-dev \
        libgdk-pixbuf-2.0-0 \
        libglib2.0-0 \
        libjpeg-dev \
        liblzma-dev \
        libncurses-dev \
        libpango-1.0-0 \
        libpangocairo-1.0-0 \
        libpangoft2-1.0-0 \
        libreadline-dev \
        libsqlite3-dev \
        libssl-dev \
        libxml2-dev \
        libxslt1-dev \
        shared-mime-info \
        xz-utils \
        zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# Scanner contract: the checkout lives at /src.
COPY . /src
WORKDIR /src

# uv manages the interpreter (pyproject.toml is uv bootstrap config only; this
# is a zc.buildout project). requirements.txt pins the buildout toolchain.
RUN curl -LsSf https://astral.sh/uv/install.sh | sh \
    && uv venv /src/.venv --python 3.14 --clear \
    && uv pip install --python /src/.venv/bin/python -r /src/requirements.txt

# Build Plone 6.2.3 and the add-on. buildout.cfg extends test_plone60.cfg, so
# this also produces bin/test (zope.testrunner) and bin/zopepy. mr.developer
# clones the zopyx dependency packages listed under [sources] here, while the
# network is still available.
RUN ./.venv/bin/buildout

# Test tooling for the Plone-free pytest subset. `make test` installs these at
# test time, which cannot work after the scanner has removed the network.
RUN uv pip install --python /src/.venv/bin/python pytest pytest-coverage

# Server-side submission validation needs the platform validator binary next to
# the module (data_validation/validate-linux, plus its .sha256 and build
# manifest). Without it every @@save-poll answers 500
# external_validator_missing, because the add-on only builds the binary at
# runtime, which requires the network. Build it here, for the platform this
# image runs on: the script downloads its pinned Deno toolchain (2.9.5,
# SHA-256 checked) and runs `deno compile`.
RUN ./.venv/bin/python src/zopyx/surveyjs/data_validation/deno_build.py --targets current \
    && ls -l src/zopyx/surveyjs/data_validation/validate-*

# Cheap smoke test: it must not abort the build, its job is to report whether
# the image is usable. The full suite is left for the audit shell.
# Note: bin/zopepy is a zc.recipe.egg interpreter wrapper that parses its own
# options, so pytest options cannot be passed after `-m pytest`.
RUN (TZ=UTC bin/zopepy -m pytest \
        src/zopyx/surveyjs/converters/tests/test_converters.py \
        src/zopyx/surveyjs/schema/tests/test_converter.py \
        src/zopyx/surveyjs/schema/tests/test_converters_formats.py \
     || echo "WARNING: pytest subset reported failures") \
    && echo "Ready: bin/test -s zopyx.surveyjs (full suite), bin/zopepy -m pytest (offline subset)"
