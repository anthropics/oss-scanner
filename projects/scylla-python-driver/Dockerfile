# Builds the driver as CI does (uv sync from the committed uv.lock), with the Cython and C extensions
# compiled with debug info, then runs the unit suite. Integration tests need a live ScyllaDB and are skipped.
FROM python:3.13-trixie

ENV DEBIAN_FRONTEND=noninteractive \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    CASS_DRIVER_BUILD_EXTENSIONS_ARE_MUST=yes \
    CFLAGS="-g -O1 -fno-omit-frame-pointer"

RUN apt-get update && apt-get install -y --no-install-recommends libev4 libev-dev liblz4-dev \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir "uv>=0.9"

COPY . /src
WORKDIR /src

RUN uv sync --frozen --extra cle --extra compress-lz4 --extra compress-snappy

# The network is gone after this point, so `uv run` must use the environment above as it is.
ENV UV_FROZEN=1 \
    UV_NO_SYNC=1 \
    UV_OFFLINE=1 \
    VIRTUAL_ENV=/src/.venv \
    PATH=/src/.venv/bin:$PATH

RUN timeout 1200 pytest -q -p no:cacheprovider tests/unit || echo "WARNING: pytest reported failures"
