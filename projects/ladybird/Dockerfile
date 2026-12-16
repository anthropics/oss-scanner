# This image holds the Ladybird source at /src, and the latest Linux release of Ladybird, from the project's apt
# repository, for reproducing findings at runtime. Nothing is compiled here. The release may trail the source by a week.
FROM ubuntu:26.04
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl gdb git python3 ripgrep \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The release, as https://ladybird.org/download/ installs it on Ubuntu. It runs without a display as
#   ladybird --headless=text --temporary-profile <url>
# and prints the page's text; --headless=layout-tree and --headless=screenshot work too.
RUN install -d -m 0755 /etc/apt/keyrings \
    && curl -fsSL -o /etc/apt/keyrings/ladybird.asc https://apt.ladybird.org/ladybird.asc \
    && curl -fsSL -o /etc/apt/sources.list.d/ladybird.sources https://apt.ladybird.org/ladybird-resolute.sources \
    && apt-get update && apt-get install -y --no-install-recommends ladybird \
    && rm -rf /var/lib/apt/lists/* \
    && (ladybird --headless=text --temporary-profile 'data:text/html,Ladybird starts' \
        || echo "WARNING: ladybird failed to start")
