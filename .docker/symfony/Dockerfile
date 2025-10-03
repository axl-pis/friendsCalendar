FROM php:8.2-fpm

RUN apt-get update && apt-get install -y \
    unzip \
    libpq-dev \
    libzip-dev \
    curl \
    && docker-php-ext-install pdo pdo_mysql

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# RUN chown -R www-data:www-data /var/www && chown -R www-data:www-data /var/www/html

# RUN chmod -R 775 /var/www
