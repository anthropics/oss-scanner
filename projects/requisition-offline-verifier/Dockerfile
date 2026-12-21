# Debian trixie ships OpenSSL 3.5, which the ML-DSA-87 tests of the Elixir package need.
FROM hexpm/elixir:1.19.7-erlang-28.5.0.9-debian-trixie-20261123@sha256:97f9d12cead8cf88abf000f8dbd1730096d9b379461fc43cd6d2abdac60b96fd

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates build-essential git openssl python3 \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src
RUN git config --system --add safe.directory /src

# The Python verifiers use the standard library only. The Elixir package has no dependencies to fetch.
RUN cd elixir && mix local.hex --force && MIX_ENV=test mix compile --warnings-as-errors

# Shows in the build log whether the checks pass; a failing check does not stop the build.
RUN sh pass-test.sh && sh tamper-test.sh && sh checkpoint-test.sh && sh conformance/run.sh \
    || echo "WARNING: a check script reported failures"
RUN cd elixir && mix test --max-cases 4 || echo "WARNING: mix test reported failures"
