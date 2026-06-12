FROM php:8.3-fpm
# Installer Composer
RUN apt-get update && apt-get install -y curl unzip git

# Correction de l'erreur
RUN docker-php-ext-install pdo pdo_mysql

RUN curl -sS https://getcomposer.org/installer | php \
&& mv composer.phar /usr/local/bin/composer