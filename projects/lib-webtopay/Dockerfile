FROM php:8.3-cli-bookworm
ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_NO_INTERACTION=1
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates git unzip openssl \
    && rm -rf /var/lib/apt/lists/*
RUN pecl install xdebug && docker-php-ext-enable xdebug \
    && echo "xdebug.mode=develop" > /usr/local/etc/php/conf.d/oss-scanner.ini
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer
COPY . /src
WORKDIR /src
RUN composer install --no-progress
RUN composer run phpunit || echo "WARNING: phpunit reported failures"
