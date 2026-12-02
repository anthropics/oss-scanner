# p4-mothership is a Claude Code plugin marketplace. Its code is POSIX sh scripts that need sh, awk, git and curl, so
# there is nothing to compile: the build installs what the scripts and their tests use and runs the tests.
FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
# sh is dash here, as it is on the project's CI. jq and python3 are for reading the JSON manifests and hooks.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git jq python3 \
    && rm -rf /var/lib/apt/lists/*

# The tests make commits in repositories they build in temporary directories.
RUN git config --system user.name "oss-scanner" \
    && git config --system user.email "oss-scanner@localhost" \
    && git config --system init.defaultBranch main

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Every manifest and hooks file is JSON that parses.
RUN find . -path ./.git -prune -o \( -name marketplace.json -o -name plugin.json -o -name hooks.json \) -print \
      | while read -r f; do jq empty "$f" || exit 1; done

# Each plugin's test builds every repository it reads or writes in a temporary directory and asks the network
# nothing. A failing test does not abort the build.
# The tests are found by name, so the build does not depend on the folder they are kept in.
RUN tests=$(find . -path ./.git -prune -o -name '*.test.sh' -print | sort); \
    [ -n "$tests" ] || { echo "no *.test.sh found"; exit 1; }; \
    for t in $tests; do \
      echo "== $t"; \
      sh "$t" || echo "WARNING: $t reported failures"; \
    done
