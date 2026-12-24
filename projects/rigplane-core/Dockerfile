# Build RigPlane Core for Anthropic's OSS Scanner.
# The scanner uses the repository root as the build context and audits /src offline, so every
# dependency - Python and Node.js alike - is installed here, while the network is available.
# The project's CI runs Python 3.11-3.13 and Node 20; this image uses Python 3.12 and Node 20.
FROM python:3.12-slim-bookworm

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV DEBIAN_FRONTEND=noninteractive \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never

# Node.js 20, the version the project's CI uses: building the package from source compiles the
# Svelte Web UI in frontend/ with npm (the hatchling build hook does this), and the web tests
# exercise the built assets.
COPY --from=node:20-bookworm-slim /usr/local/ /usr/local/

# Build tools for the few dependencies without wheels, plus the shared libraries the audio
# stack loads at runtime: opuslib dlopen()s libopus, and sounddevice needs PortAudio.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential ca-certificates curl git pkg-config \
        libffi-dev libssl-dev libopus0 libportaudio2 \
    && rm -rf /var/lib/apt/lists/*

# Scanner contract: the checkout lives inside the image, at /src.
COPY . /src
WORKDIR /src

RUN pip install --no-cache-dir uv

# Build the Web UI first so frontend/dist exists; the packaging hook then bundles it as is
# instead of invoking npm again during the Python build.
RUN cd /src/frontend && npm ci && npm run build

# Install the project with every optional extra (WebRTC, DSP, scope rendering, codegen) and
# the dev dependency group (pytest, hypothesis, contract-test tooling) from the committed
# lock file, into /src/.venv.
RUN uv sync --frozen --all-extras

# The network is gone after this point, so `uv run` must use the environment built above
# as it is, never try to re-resolve or re-sync it.
ENV UV_FROZEN=1 \
    UV_NO_SYNC=1 \
    UV_OFFLINE=1 \
    VIRTUAL_ENV=/src/.venv \
    PATH=/src/.venv/bin:$PATH

# Run the project's smoke tests so the image is known to work; a failing test must not abort
# the build. The full suite runs with `uv run pytest tests`; the hardware and integration
# tests self-skip when no radio is attached. Further entry points are in threat_model.md.
RUN uv run pytest tests/smoke -q -p no:cacheprovider \
    || echo "WARNING: pytest reported failures"
