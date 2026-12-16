# syntax=docker/dockerfile:1

#
# Dockerfile: sets up the full build environment for the Frank!Framework,
# pre-installs/pre-fetches every Maven and pnpm dependency, and builds the
# complete Maven reactor (including the Angular console frontend). All
# dependency resolution and compilation happens at image-build time, so the
# resulting image contains a fully populated local Maven repository
# (/root/.m2/repository), a fully populated pnpm store/node_modules, the
# built artifacts, and generated CycloneDX/SPDX SBOMs. A fully offline agent
# can therefore run against this image to conduct a security audit without
# needing any further network access.
#
# Node.js/npm are taken from the official Node image, because Alpine's
# eclipse-temurin image does not ship a JavaScript runtime, which is needed
# to build the Angular console frontend (console/frontend). Node 25+ no
# longer bundles Corepack, so pnpm is installed explicitly via npm below.
FROM node:26-alpine AS node

# Pinned to match the runtime image used by docker/embedded/console/Dockerfile.
FROM eclipse-temurin:25.0.5.1_2-jdk-alpine

ARG PNPM_VERSION=11.25.0

ENV MAVEN_OPTS="-Xms1G -XX:+UseParallelGC" \
	CI=true \
	PATH="/opt/node/bin:${PATH}"

# git: required by the directory-maven-plugin/flatten-maven-plugin used throughout the reactor
# curl: required by the Maven Wrapper (mvnw) to download the pinned Maven distribution
# libstdc++/libatomic: required by the Node.js binary copied in below
RUN apk add --no-cache git curl libstdc++ libatomic

# Bring in Node.js and npm from the official Node image.
COPY --from=node /usr/local /opt/node

# Install the exact pnpm version used by CI (see .github/workflows/full-maven-build.yml)
RUN npm install -g pnpm@${PNPM_VERSION}

# scanner contract: the checkout lives inside the image, at /src.
COPY . /src
WORKDIR /src

# Normalize mvnw line endings (checked out with CRLF on Windows hosts would
# otherwise break its "#!/bin/sh" shebang) and make sure it is executable.
# RUN sed -i 's/\r$//' mvnw && chmod +x mvnw

# Build the entire default reactor (see the "default-modules" profile in
# pom.xml). This pre-installs/pre-fetches every Maven dependency needed by
# the reactor into the local repository (/root/.m2/repository), and runs the
# "pnpm install"/"pnpm build" steps for the console frontend
# (console/frontend/pom.xml), populating the pnpm store and node_modules.
#
# Tests, checkstyle and the (slow) copyright-notice check are skipped: they
# are not required to produce the build artifacts and resolved dependencies
# that are the subject of the security audit, and tests require external
# resources (databases, message brokers, proprietary systems, ...) that are
# unavailable in this image.

RUN ./mvnw --batch-mode --no-transfer-progress -T1 -Dmaven.repo.local=/root/.m2/repository \
		-DskipTests -Dcheckstyle.skip=true -Dcopyright.check.skip=true \
		clean package

# The scan has no network. Make every later Maven run offline.
RUN echo "-o" >> /src.mvn/maven.config