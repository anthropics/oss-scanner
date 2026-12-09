# Apache Camel (https://github.com/apache/camel), an integration framework.
# A large multi-module Maven build: camel-core, 350+ components, the DSLs and the
# Camel CLI. Built with the project's own Maven wrapper on JDK 21, the JDK the
# main CI matrix builds and tests with (temurin).
#
# scanner contract: this Dockerfile is built with the Camel checkout as the build
# context, so the source tree is at /src. The network is available while the image
# builds and is removed for the scan, so everything a later offline build or test
# needs is fetched here.
FROM eclipse-temurin:21-jdk-noble

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# git: some Maven plugins read the checkout's .git. libtinfo6: the only extra OS
# package the Camel CI build installs (.github/actions/install-packages).
# apt-get update is retried: the Ubuntu archive occasionally serves a half-synced
# index ("File has unexpected size ... Mirror sync in progress"), which is transient.
RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      apt-get update -o Acquire::Retries=5 && break; \
      echo "apt-get update failed (attempt ${attempt}); retrying in 15s"; sleep 15; \
    done; \
    apt-get install -y --no-install-recommends ca-certificates git libtinfo6; \
    rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src.
COPY . /src
WORKDIR /src

# The Maven build process reads its own heap and flags from /src/.mvn/jvm.config
# (-Xmx3584m) and /src/.mvn/maven.config, so MAVEN_OPTS is left unset. Develocity is
# left as the project configures it in /src/.mvn/develocity.xml: the remote build
# cache is off and a build scan is published only when authenticated, so nothing is
# uploaded here.

# Build and install every module into the image's own local Maven repository, so
# that a later offline build or test of a single module resolves its sibling
# modules. This is Camel's documented quick build: -Dquickly skips the tests,
# checkstyle, the enforcer, javadoc and source jars, matching the main CI
# (install -B -DskipTests -Dquickly). It still runs the code generators and
# packages every artifact. This is the long step; on a constrained host add
# -T1C for one thread per core, or -rf :<module> to resume after a fix.
RUN ./mvnw --batch-mode --no-transfer-progress -DskipTests -Dquickly install

# Compile and run camel-core's unit tests while the network is up, so Surefire,
# its providers and the test-scoped dependencies are cached in the image. This is
# the routing engine, where the core invariants in the threat model live. A
# failing test does not abort the build.
RUN ./mvnw --batch-mode --no-transfer-progress -pl core/camel-core test \
    || echo "WARNING: the camel-core unit tests reported failures"

# The scan has no network. Make every later Maven run offline.
RUN echo "-o" >> /src/.mvn/maven.config

# Show that a test runs offline with what the image holds. To reproduce a finding in
# another module, build it offline from its installed siblings, for example:
#   ./mvnw -o -pl components/camel-<name> test
# A module whose unit tests need a server or container the scan cannot provide, or a
# test-scoped dependency not pulled in above, may need its own cache step added here.
RUN ./mvnw --batch-mode --no-transfer-progress -o -pl core/camel-core \
      -Dtest=CaseInsensitiveMapTest test \
    || echo "WARNING: the offline test run reported failures"
