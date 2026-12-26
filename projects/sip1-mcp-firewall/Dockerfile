FROM node:22-bookworm-slim

WORKDIR /src
COPY . /src

RUN node --check src/cli.mjs && npm test

CMD ["bash"]
