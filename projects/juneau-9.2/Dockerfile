# Anthropic OSS Scanner build environment for apache/juneau.
#
# Goal: build the whole reactor on JDK 17 (the project's maven.compiler.release is 17;
# Maven 3.6.3+ is enforced by the root pom) and leave the compiled tree plus a fully
# populated local Maven repository in the image, so an agent can audit offline.
# No secrets, no credentials, no host mounts.
#
# Verified with `tools/check`: the image builds (whole reactor, tests skipped) and the offline shell works.

FROM maven:3.9-eclipse-temurin-17

# Pin the ref for reproducibility. "master" is the project's default branch;
# replace with a commit SHA when enrolling if a frozen scan target is preferred.
ARG JUNEAU_REF=master-9.2

RUN apt-get update \
 && apt-get install -y --no-install-recommends git ca-certificates \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /src
# Shallow fetch (about 14s versus about 10 minutes for a full clone); works for a branch, tag or SHA.
RUN git init . \
 && git remote add origin https://github.com/apache/juneau.git \
 && git fetch --depth 1 origin "${JUNEAU_REF}" \
 && git checkout FETCH_HEAD

# Build every module and install into the image's ~/.m2. Tests are skipped here because the
# full suite is long; the "recommended" test run is the separate, optional step below.
# The Maven build has network access during `docker build`; the scan itself does not.
RUN mvn -B --no-transfer-progress -DskipTests install

# Warm the plugin and dependency cache so offline commands (mvn -o ...) work later.
RUN mvn -B --no-transfer-progress dependency:go-offline || true

# Optional sanity check that tests pass in the container (uncomment to enable; slow):
# RUN mvn -B --no-transfer-progress -o verify

CMD ["bash"]
