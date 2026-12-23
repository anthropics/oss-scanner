# Apache CXF (https://github.com/apache/cxf), an open-source services framework for
# SOAP (JAX-WS) and REST (JAX-RS) services, with WS-Security and the other WS-*
# specifications. A large multi-module Maven build: core, the runtime modules under
# rt/, tools, integration, services and the system tests. Built on JDK 21, one of
# the JDKs (17, 21, 25) the CXF pull-request build tests with (temurin). CXF has no
# Maven wrapper, so Maven comes from the base image.
#
# scanner contract: this Dockerfile is built with the CXF checkout as the build
# context, so the source tree is at /src. The network is available while the image
# builds and is removed for the scan, so everything a later offline build or test
# needs is fetched here.
FROM maven:3.9-eclipse-temurin-21-noble

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# git: some Maven plugins read the checkout's .git.
# apt-get update is retried: the Ubuntu archive occasionally serves a half-synced
# index ("File has unexpected size ... Mirror sync in progress"), which is transient.
RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      apt-get update -o Acquire::Retries=5 && break; \
      echo "apt-get update failed (attempt ${attempt}); retrying in 15s"; sleep 15; \
    done; \
    apt-get install -y --no-install-recommends ca-certificates git; \
    rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src.
COPY . /src
WORKDIR /src

# BUILDING.txt asks for a 2 GB heap for the Maven build. java.awt.headless matches
# the CI build.
ENV MAVEN_OPTS="-Xmx2048m -Djava.awt.headless=true"

# Build and install every default module into the image's own local Maven
# repository, so that a later offline build or test of a single module resolves
# its sibling modules. Tests are compiled but not run (-DskipTests rather than
# -Pfastinstall, which skips test compilation too), so test-scoped dependencies
# are downloaded now. Checkstyle and PMD are skipped; they add nothing to a
# security analysis. maven.test.skip.exec and invoker.skip together turn off the
# Maven plugins' integration tests, which run nested Maven builds: the CXF poms bind
# the invoker plugin's skipInvocation to maven.test.skip.exec, so invoker.skip alone
# does not stop them. The build resolves SNAPSHOT build plugins
# (org.apache.cxf.build-utils) from repository.apache.org. This is the long step.
RUN mvn --batch-mode --no-transfer-progress \
      -DskipTests -Dmaven.test.skip.exec=true -Dinvoker.skip \
      -Dcheckstyle.skip -Dpmd.skip \
      install

# Compile and run cxf-core's unit tests while the network is up, so Surefire, its
# providers and the test-scoped dependencies are cached in the image. cxf-core
# holds the interceptor chain, the message model and the StAX/XML handling where
# several of the threat model's core properties live. A failing test does not
# abort the build.
RUN mvn --batch-mode --no-transfer-progress -Dcheckstyle.skip -Dpmd.skip \
      -pl core test \
    || echo "WARNING: the cxf-core unit tests reported failures"

# The scan has no network. Make every later Maven run offline.
RUN mkdir -p /src/.mvn && echo "-o" >> /src/.mvn/maven.config

# Show that a test runs offline with what the image holds. To reproduce a finding
# in another module, build it offline from its installed siblings, for example:
#   mvn -o -Dcheckstyle.skip -Dpmd.skip -pl rt/frontend/jaxrs test
# A module whose unit tests need a server or container the scan cannot provide,
# or a test-scoped dependency not pulled in above, may need its own cache step
# added here.
RUN mvn --batch-mode --no-transfer-progress -o -Dcheckstyle.skip -Dpmd.skip \
      -pl core -Dtest=JavaUtilsTest -Dsurefire.failIfNoSpecifiedTests=false test \
    || echo "WARNING: the offline test run reported failures"
