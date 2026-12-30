# Apache Druid (https://github.com/apache/druid), a real-time analytics database.
# Built with the Maven wrapper on JDK 25, the JDK the Druid CI builds and tests with.
# curl and unzip: the Maven wrapper (distributionType=only-script) needs them to fetch Maven.
FROM eclipse-temurin:25-jdk-noble
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends git curl unzip \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

ENV MAVEN_OPTS="-Xmx3g"

# Compile every default module, including test classes, and install into the image's local repository so later
# offline builds of a single module resolve their siblings. The web console's npm build and the static checks
# add nothing to a security analysis; the console's TypeScript source stays readable under web-console/.
RUN ./mvnw --batch-mode --no-transfer-progress -T1C install \
      -DskipTests -Dweb.console.skip=true \
      -Dforbiddenapis.skip=true -Dcheckstyle.skip=true -Dpmd.skip=true -Dspotbugs.skip=true \
      -Danimal.sniffer.skip=true -Denforcer.skip=true -Dmaven.javadoc.skip=true -Djacoco.skip=true

# Run a few unit tests while the network is up so Surefire and its providers are cached. A failing test does not
# abort the build. embedded-tests need Docker/Testcontainers and are not usable in the scan.
RUN ./mvnw --batch-mode --no-transfer-progress -pl processing,server test \
      -Dtest='StringUtilsTest,AuthorizationUtilsTest' -Dsurefire.failIfNoSpecifiedTests=false \
      -Djacoco.skip=true -Dforbiddenapis.skip=true -Dcheckstyle.skip=true -Dpmd.skip=true -Dspotbugs.skip=true \
      -Danimal.sniffer.skip=true -Denforcer.skip=true \
    || echo "WARNING: the unit tests reported failures"

# The scan has no network. Make every later Maven run offline.
RUN echo "-o" >> /src/.mvn/maven.config

# Show that a test runs with what the image holds.
RUN ./mvnw --batch-mode --no-transfer-progress -pl server test -Dtest=AuthorizationUtilsTest \
      -Dsurefire.failIfNoSpecifiedTests=false -Djacoco.skip=true -Dforbiddenapis.skip=true -Dcheckstyle.skip=true \
      -Dpmd.skip=true -Dspotbugs.skip=true -Danimal.sniffer.skip=true -Denforcer.skip=true \
    || echo "WARNING: the offline test run reported failures"
