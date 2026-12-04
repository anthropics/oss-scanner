# Builds Neuron AI with every dev dependency, so the PHPUnit suite and the examples run offline.
# The scanner builds it with the repository as the context, so `COPY . /src` puts the checkout inside the image.
FROM composer:2 AS composer
FROM php:8.3-cli-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    COMPOSER_ALLOW_SUPERUSER=1

# poppler-utils gives PdfReader its pdftotext and pdfinfo binaries.
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates git unzip poppler-utils \
        libcurl4-openssl-dev libonig-dev libpq-dev libssl-dev libxml2-dev libzip-dev \
    && docker-php-ext-install -j"$(nproc)" bcmath calendar curl dom mbstring pcntl pdo_mysql pdo_pgsql sockets zip \
    && pecl install igbinary redis mongodb \
    && docker-php-ext-enable igbinary redis mongodb \
    && echo "memory_limit=-1" > "$PHP_INI_DIR/conf.d/memory-limit.ini" \
    && rm -rf /var/lib/apt/lists/* /tmp/pear

COPY --from=composer /usr/bin/composer /usr/local/bin/composer

COPY . /src
WORKDIR /src

RUN composer install --prefer-dist --no-interaction --no-progress

# Tests that need Redis, MySQL, Postgres or a vector store fail without those services; that must not fail the build.
RUN vendor/bin/phpunit --no-progress || echo "WARNING: phpunit reported failures"
