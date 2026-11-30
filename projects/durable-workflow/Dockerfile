FROM docker.io/library/composer@sha256:2cf275428757e5435a667bfc0d038b14520ca02be2b1b70d44a05c8c19e2de48 AS composer
FROM docker.io/library/php:8.4.28-cli-bookworm@sha256:85da896b3eeb8bcd83fe612e51a529b7d5983a1fab92ef5f63c7ac6e2842fc46

RUN printf 'Acquire::Retries "0";\n' > /etc/apt/apt.conf.d/99-no-retries \
    && apt-get update \
    && apt-get install -y --only-upgrade apt \
    && apt-get install -y --no-install-recommends git libicu-dev libpq-dev libzip-dev redis-server unzip \
    && docker-php-ext-install -j2 bcmath intl pcntl pdo_mysql pdo_pgsql zip \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer /usr/bin/composer /usr/local/bin/composer
COPY . /src
WORKDIR /src
RUN COMPOSER_ALLOW_SUPERUSER=1 composer install --no-interaction --no-progress --prefer-dist
