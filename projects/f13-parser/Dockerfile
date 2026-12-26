# Build the F13 Parser for Anthropic's OSS Scanner.
# The scanner uses the repository root as the build context and audits /src offline, so everything the
# tests need is installed here. This follows the project's own Dockerfile (same base image, same system
# packages, same locked dependencies), with two differences: the checkout lives in /src, and the
# development dependencies (pytest, schemathesis) are installed as the project's test image does.
FROM registry.opencode.de/f13/microservices/builder-images/python/main:py3.13-uv-latest

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV DEBIAN_FRONTEND=noninteractive \
    TZ="Europe/Berlin" \
    UV_PROJECT_ENVIRONMENT=/opt/venv

# System packages of the service: tesseract with the language data the service offers, and the shared
# libraries its extraction engine links against. patchelf is needed by scripts/replace-bundled-libs.sh.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl wget git \
        tesseract-ocr-osd tesseract-ocr-eng tesseract-ocr-fra tesseract-ocr-spa tesseract-ocr-deu \
        libgomp1 libx11-6 libheif1 libaom3 patchelf \
    && rm -rf /var/lib/apt/lists/*

# Scanner contract: the checkout lives inside the image, at /src.
COPY . /src
WORKDIR /src

# Locked dependencies including the dev group, then the same library replacement as the production image.
# LD_BIND_NOW makes a missing symbol fail the build instead of the first request.
RUN UV_COMPILE_BYTECODE=1 uv sync --locked --no-install-project --dev \
    && ./scripts/replace-bundled-libs.sh \
        "$(/opt/venv/bin/python -c 'import pathlib, xberg; print(pathlib.Path(xberg.__file__).parent)')" \
    && LD_BIND_NOW=1 /opt/venv/bin/python -c "import xberg"
ENV PATH="/opt/venv/bin:$PATH"

# Tesseract language data where the service expects it.
ENV TESSDATA_PREFIX="/usr/share/tesseract-ocr/5/tessdata/" \
    XBERG_TESSDATA_PATH="/opt/tessdata/v1/"
RUN mkdir -p "${XBERG_TESSDATA_PATH}" && cp -a "${TESSDATA_PREFIX}." "${XBERG_TESSDATA_PATH}"

# Run the test suite so a broken image is visible in the build log, without letting a failing test abort
# the build. It needs no network and takes about a minute.
RUN pytest -q -p no:cacheprovider || echo "WARNING: pytest reported failures"
