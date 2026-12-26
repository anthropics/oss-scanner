FROM node:24-bookworm

COPY . /src
WORKDIR /src

ENV CYPRESS_INSTALL_BINARY=0
RUN corepack enable && yarn install
ENV REQ_VALIDATION_MODE=enforce-log TEST_NAME_PATTERN=
