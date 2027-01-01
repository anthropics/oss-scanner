# Node.js matching bundles/org.openhab.ui/web/.nvmrc and the Main UI CI workflow, so the web test suites can be run
# directly in the offline shell without relying on the copy that frontend-maven-plugin downloads.
ARG NODE_VERSION=24.22.1
FROM node:${NODE_VERSION}-bookworm-slim AS node

FROM eclipse-temurin:21-jdk-resolute
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    MAVEN_OPTS="-Xmx2g -Dmaven.wagon.http.retryHandler.count=5 -Dmaven.wagon.httpconnectionManager.ttlSeconds=25 -Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=warn"
RUN apt-get update && apt-get install -y --no-install-recommends \
      git ca-certificates bc unzip curl python3 build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
    && node --version && npm --version

# Scanner contract: the checkout lives inside the image at /src.
COPY . /src
WORKDIR /src

# Same command as openHAB Web UI's CI build (.github/workflows/ci-build.yml), with formatting and static-analysis
# checks skipped. This builds the Java bundles and, through frontend-maven-plugin, the Main UI, Basic UI and HABot
# web apps, leaving their node_modules in place.
RUN ./.github/scripts/maven-build install -B -T 1.25C -U \
      -Dspotless.check.skip=true -Dmaven.test.skip=true -Dfeatures.verify.skip=true

# Run tests while build networking is available; tools/check disables networking in its shell.
RUN ./mvnw -am \
      -Dspotless.check.skip=true test
