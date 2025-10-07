# ---------- Stage 1: Build ----------
FROM node:20 AS node_builder

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run prod

# ---------- Stage 2: PHP + Composer ----------
FROM php:8.4-fpm

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git curl zip unzip libpng-dev libonig-dev libxml2-dev libzip-dev \
    && docker-php-ext-install pdo pdo_mysql zip gd bcmath intl

# Install Composer
COPY --from=composer:2.8 /usr/bin/composer /usr/bin/composer

# Copy source code
WORKDIR /var/www/html
COPY . .

# Copy built frontend assets
COPY --from=node_builder /app/public/js ./public/js
COPY --from=node_builder /app/public/css ./public/css
COPY --from=node_builder /app/mix-manifest.json ./public/mix-manifest.json

# Set permissions for Laravel storage
RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache

# Expose PHP-FPM port
EXPOSE 9000

CMD ["php-fpm"]
