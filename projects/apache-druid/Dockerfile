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
# offline builds of a single module resolve their siblings. These are the flags Druid's CI builds with
# (.github/scripts/compile): the skip-static-checks profile turns off checkstyle, PMD, forbiddenapis, SpotBugs,
# animal-sniffer, the enforcer, javadoc, CycloneDX and git-commit-id, and web.console.skip skips the console's npm
# build. The console's TypeScript source stays readable under web-console/.
RUN ./mvnw --batch-mode --no-transfer-progress -T1C install -DskipTests -P skip-static-checks -Dweb.console.skip=true

# Run a few unit tests while the network is up so Surefire, its providers and the JaCoCo agent are cached. A failing
# test does not abort the build. embedded-tests need Docker/Testcontainers and are not usable in the scan.
RUN ./mvnw --batch-mode --no-transfer-progress -pl processing,server test -P skip-static-checks \
      -Dtest='StringUtilsTest,AuthorizationUtilsTest' -Dsurefire.failIfNoSpecifiedTests=false \
    || echo "WARNING: the unit tests reported failures"

# The scan has no network. Make every later Maven run offline.
RUN echo "-o" >> /src/.mvn/maven.config

# Show that the test command threat_model.md gives runs with what the image holds.
RUN ./mvnw --batch-mode --no-transfer-progress -pl server test -P skip-static-checks -Dtest=AuthorizationUtilsTest \
    || echo "WARNING: the offline test run reported failures"
