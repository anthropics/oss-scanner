# A2A Java SDK (https://github.com/a2aproject/a2a-java), the Java implementation of the
# Agent2Agent (A2A) Protocol: client, server-common, the JSON-RPC / REST / gRPC transports,
# the Quarkus reference servers and the extras (JPA stores, replicated queue manager, ...).
# A multi-module Maven build compiled with --release 17; built here on JDK 17, the JDK the
# release workflow uses (the CI matrix also covers 21 and 25). The project has no Maven
# wrapper, so the image ships Maven 3.9.
#
# scanner contract: this Dockerfile is built with the a2a-java checkout as the build context,
# so the source tree is at /src. The network is available while the image builds and is
# removed for the scan, so everything a later offline build or test needs is fetched here.
FROM docker.io/library/maven:3.9-eclipse-temurin-17

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# The base image already ships git (some Maven plugins read the checkout's .git) and the CA
# certificates, so no OS package is installed.

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Build and install every module of the default reactor into the image's local Maven
# repository, so that a later offline build or test of a single module resolves its sibling
# modules. The itk profile is left off: it needs a sibling a2a-itk checkout.
RUN mvn --batch-mode --no-transfer-progress -DskipTests install

# Run the unit and Quarkus tests while the network is up, so Surefire, its providers and every
# test-scoped dependency are cached in the image. Tests annotated @RequiresDocker
# (Testcontainers: PostgreSQL, MySQL, Kafka) need a container runtime the build and the scan
# do not have, so they are skipped with -DskipDockerTests=true, as the Windows CI job does.
# A failing test does not abort the build.
RUN mvn --batch-mode --no-transfer-progress -fae -DskipDockerTests=true verify \
    || echo "WARNING: the tests reported failures"

# The scan has no network. Make every later Maven run offline.
RUN mkdir -p /src/.mvn && echo "-o" >> /src/.mvn/maven.config

# Show that a test runs offline with what the image holds. To reproduce a finding in another
# module, build it offline from its installed siblings, for example:
#   mvn -o -pl transport/jsonrpc test
RUN mvn --batch-mode --no-transfer-progress -pl server-common \
      -Dtest=InMemoryTaskStoreTest -Dsurefire.failIfNoSpecifiedTests=false test \
    || echo "WARNING: the offline test run reported failures"
