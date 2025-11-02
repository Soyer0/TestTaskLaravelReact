FROM php:8.2-fpm-alpine

RUN apk add --no-cache git zip unzip libzip-dev oniguruma-dev bash \
    && docker-php-ext-install pdo_mysql mbstring bcmath zip

COPY docker/php/php.ini /usr/local/etc/php/conf.d/custom.ini

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www
