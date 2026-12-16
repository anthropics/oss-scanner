FROM node:24-bookworm-slim AS node
FROM composer:2 AS composer
FROM php:8.4-cli-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    COMPOSER_ALLOW_SUPERUSER=1 \
    PUPPETEER_SKIP_DOWNLOAD=true \
    PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium

RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates chromium chromium-sandbox fonts-liberation git unzip poppler-utils \
        libfreetype6-dev libjpeg62-turbo-dev libpng-dev libmagickwand-dev \
        libonig-dev libxml2-dev libzip-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j2 dom exif gd mbstring zip \
    && pecl install imagick \
    && docker-php-ext-enable imagick \
    && rm -rf /var/lib/apt/lists/*

COPY --from=node /usr/local/ /usr/local/
COPY --from=composer /usr/bin/composer /usr/local/bin/composer

COPY . /src
WORKDIR /src

RUN composer install --prefer-dist --no-interaction --no-progress \
    && npm install --no-audit --no-fund puppeteer \
    && useradd --create-home scanner \
    && chown -R scanner:scanner /src

USER scanner
