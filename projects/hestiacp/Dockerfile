# Hestia Control Panel: shell CLI (bin/, func/), PHP web interface and API (web/), installer and service
# templates (install/), web terminal (src/deb/web-terminal).
#
# A real installation needs systemd and a fresh server, which a Docker build cannot provide. This image
# therefore lays the checkout out the way the hestia package installs it (/usr/local/hestia), builds the
# front-end assets, installs the Composer and npm dependencies and adds the interpreters and tools needed
# to read, lint and exercise the code offline. See threat_model.md for what can be run in it.
FROM node:24-bookworm-slim AS node
FROM composer:2 AS composer

# PHP 8.5 is the version Hestia ships for its own web interface (src/deb/php/control).
FROM php:8.5-cli-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    COMPOSER_ALLOW_SUPERUSER=1 \
    HESTIA=/usr/local/hestia

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git unzip sudo bc jq curl wget openssl dnsutils idn2 procps iproute2 iptables ipset \
      rsync zstd e2fsprogs acl shellcheck build-essential python3 \
      libzip-dev libgmp-dev libpq-dev libbz2-dev libpng-dev libjpeg62-turbo-dev \
    && docker-php-ext-configure gd --with-jpeg \
    && docker-php-ext-install -j"$(nproc)" mysqli gettext zip gmp pgsql bz2 gd \
    && rm -rf /var/lib/apt/lists/*

COPY --from=node /usr/local/ /usr/local/
COPY --from=node /opt/ /opt/
COPY --from=composer /usr/bin/composer /usr/local/bin/composer

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The BATS helpers are git submodules; fetch them if the checkout came without them.
RUN for m in bats-core bats-assert bats-support bats-file; do \
      [ -e "test/test_helper/$m/README.md" ] \
        || (rm -rf "test/test_helper/$m" && git clone --depth 1 "https://github.com/bats-core/$m" "test/test_helper/$m"); \
    done \
    && test/test_helper/bats-core/install.sh /usr/local

# Front-end bundle, as src/hst_autocompile.sh builds it for the hestia package.
RUN npm ci --ignore-scripts && npm run build

# PHP dependencies of the web interface (web/inc) and of the PHP CLI application (web/src).
RUN composer install --no-interaction --no-progress --prefer-dist --working-dir=web/inc \
    && composer install --no-interaction --no-progress --prefer-dist --working-dir=web/src

# Web terminal (Node.js, node-pty). A failed native build must not abort the image.
RUN cd src/deb/web-terminal && (npm ci --omit=dev || echo "WARNING: web-terminal dependencies not installed")

# Lay the tree out as the hestia package does, and add the web user with its sudo rule: the web interface
# runs as hestiaweb and reaches the root-owned CLI only through "sudo /usr/local/hestia/bin/v-*".
RUN mkdir -p "$HESTIA/conf" "$HESTIA/data/users" "$HESTIA/log" "$HESTIA/php/bin" \
    && for d in bin func install web; do ln -s "/src/$d" "$HESTIA/$d"; done \
    && ln -s /usr/local/bin/php "$HESTIA/php/bin/php" \
    && chmod +x /src/bin/* \
    && useradd --no-create-home --shell /usr/sbin/nologin hestiaweb \
    && install -m 440 install/common/sudo/hestiaweb /etc/sudoers.d/hestiaweb

# Cheap checks so the image is known to work; a failing check must not abort the build.
RUN (find web -name '*.php' -not -path '*/vendor/*' -print0 | xargs -0 -n1 -P"$(nproc)" php -l > /dev/null \
      || echo "WARNING: php -l reported errors") \
    && (for f in bin/v-* func/*.sh; do \
          head -n1 "$f" | grep -q bash || continue; \
          bash -n "$f" || echo "WARNING: bash -n failed for $f"; \
        done) \
    && (npm run docs:test || echo "WARNING: docs tests reported failures")

CMD ["bash"]
