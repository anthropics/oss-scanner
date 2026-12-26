# Scanner image for https://github.com/Christina-Assistant/Vesper (main branch).
# Vesper is a Rust (Axum + Anthropic SDK) inference runtime/API with a Python/PyTorch
# inference worker and LoRA training scripts. While the network is available this build
# fetches all Cargo and Python dependencies, builds every Rust binary, and runs the offline
# Rust and Python test suites so the audit can rebuild and rerun everything without network.

FROM rust:1-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    PIP_NO_CACHE_DIR=1 \
    PYTHONUNBUFFERED=1 \
    HF_HUB_OFFLINE=1 \
    TRANSFORMERS_OFFLINE=1

# cmake is needed by aws-lc-sys (pulled in by the anthropic SDK's TLS stack).
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential cmake clang pkg-config libssl-dev \
      ca-certificates git curl file \
      python3 python3-pip python3-venv \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Build all Rust binaries (vesper-api, vesper-mcp, vesper) and compile + run unit tests.
# The live call_agent test is #[ignore]d, so the suite needs no network or model weights.
RUN cargo build --locked --bins \
    && { cargo test --locked > /tmp/rust-test.log 2>&1 \
         || { echo "WARNING: cargo test reported failures; last lines:"; tail -n 30 /tmp/rust-test.log; }; }

# Python stack for training/inference_worker.py: CPU-only torch to keep the image small.
RUN python3 -m pip install --break-system-packages --upgrade pip \
    && python3 -m pip install --break-system-packages --index-url https://download.pytorch.org/whl/cpu torch \
    && python3 -m pip install --break-system-packages -r requirements.txt

# Worker unit tests (message normalisation + Qwen tool chat template), no weights loaded.
RUN { python3 -m unittest training/test_inference_worker.py > /tmp/py-test.log 2>&1 \
      || { echo "WARNING: python tests reported failures; last lines:"; tail -n 30 /tmp/py-test.log; }; }
