# Quick Start: Docker & CI/CD untuk Donation App

> Panduan cepat untuk mulai **hari ini** - copy-paste & jalanin!

---

## 🎯 Target Hari Ini
1. ✅ Full stack jalan dengan `docker compose up`
2. ✅ Hot reload working (FE & BE)
3. ✅ First GitHub Actions workflow passing

---

## 1️⃣ PERSIAPAN (5 menit)

### Install Docker Desktop
- Windows/Mac: Download dari [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/)
- Linux: `curl -fsSL https://get.docker.com | sh`

### Verify Installation
```bash
docker --version
docker compose version
# Should show versions without error
```

### Clone & Setup Project (jika belum)
```bash
cd C:\laragon\www\LKS Web Tech 2025-2026\WEB8_RESULT

# Init git jika belum
git init
git add .
git commit -m "chore: initial commit - donation app baseline"
```

---

## 2️⃣ DOCKERIZE BACKEND (Laravel)

### Buat folder docker di backend
```bash
mkdir -p backend/docker/mysql backend/docker/php
```

### Buat file-file berikut:

#### `backend/Dockerfile`
```dockerfile
# backend/Dockerfile
# Multi-stage build untuk production optimization
FROM php:8.3-fpm-alpine AS builder

# Install system dependencies
RUN apk add --no-cache \
    git \
    unzip \
    libzip-dev \
    linux-headers \
    $PHPIZE_DEPS \
    && docker-php-ext-install zip pdo_mysql opcache

# Install Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Copy composer files FIRST (cache layer!)
COPY composer.json composer.lock ./

# Install PHP dependencies
RUN composer install --no-dev --optimize-autoloader --no-interaction --no-progress

# Copy application code
COPY . .

# Optimize Laravel
RUN php artisan key:generate \
    && php artisan config:cache \
    && php artisan route:cache \
    && php artisan view:cache

# ============================================
# STAGE 2: Runtime
# ============================================
FROM php:8.3-fpm-alpine AS runtime

RUN apk add --no-cache libzip zip \
    && docker-php-ext-install pdo_mysql opcache

# Non-root user
RUN addgroup -g 1000 -S www \
    && adduser -u 1000 -S www -G www

WORKDIR /var/www/html

COPY --from=builder --chown=www:www /var/www/html /var/www/html
COPY docker/php.ini /usr/local/etc/php/conf.d/custom.ini

USER www
EXPOSE 9000
CMD ["php-fpm"]
```

#### `backend/docker/php.ini`
```ini
memory_limit = 256M
max_execution_time = 60
upload_max_filesize = 10M
post_max_size = 10M

opcache.enable = 1
opcache.memory_consumption = 128
opcache.interned_strings_buffer = 8
opcache.max_accelerated_files = 10000
opcache.validate_timestamps = 0
opcache.save_comments = 1

date.timezone = "Asia/Jakarta"
```

#### `backend/.dockerignore`
```gitignore
.git
.github
.gitignore
README.md
.env
.env.*
!.env.example
storage/logs/*
storage/framework/cache/*
storage/framework/sessions/*
storage/framework/views/*
bootstrap/cache/*
vendor/
node_modules/
npm-debug.log
docker-compose*.yml
Dockerfile*
docker/
*.log
tests/
.phpunit.result.cache
phpunit.xml
```

---

## 3️⃣ DOCKERIZE FRONTEND (React + Vite)

```bash
mkdir -p frontend/docker
```

#### `frontend/Dockerfile`
```dockerfile
# frontend/Dockerfile
# STAGE 1: Builder
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# STAGE 2: Runtime (Nginx)
FROM nginx:alpine AS runtime

COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

RUN addgroup -g 1000 -S appgroup \
    && adduser -u 1000 -S appuser -G appgroup \
    && chown -R appuser:appgroup /usr/share/nginx/html \
    && chown -R appuser:appgroup /var/cache/nginx \
    && chown -R appuser:appgroup /var/log/nginx \
    && chown -R appuser:appgroup /etc/nginx/conf.d

USER appuser
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### `frontend/docker/nginx.conf`
```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    # SPA Fallback
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

#### `frontend/.dockerignore`
```gitignore
.git
.github
.gitignore
README.md
.env
.env.*
!.env.example
node_modules/
dist/
build/
*.log
npm-debug.log*
docker-compose*.yml
Dockerfile*
docker/
coverage/
.vercel
.netlify
```

---

## 4️⃣ DOCKER COMPOSE (Development)

#### `docker-compose.yml` (di root project)
```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: donation_mysql
    environment:
      MYSQL_DATABASE: donation_app
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_USER: donation_user
      MYSQL_PASSWORD: donation_pass
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-psecret"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - donation_network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
      target: builder
    container_name: donation_backend
    environment:
      APP_ENV: local
      APP_DEBUG: "true"
      APP_URL: http://localhost:8000
      DB_CONNECTION: mysql
      DB_HOST: mysql
      DB_PORT: 3306
      DB_DATABASE: donation_app
      DB_USERNAME: donation_user
      DB_PASSWORD: donation_pass
    volumes:
      - ./backend:/var/www/html
      - /var/www/html/vendor
      - ./backend/storage:/var/www/html/storage
      - ./backend/bootstrap/cache:/var/www/html/bootstrap/cache
    ports:
      - "9000:9000"
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - donation_network
    command: >
      sh -c "php artisan migrate --force &&
             php artisan db:seed --force &&
             php-fpm"

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      target: builder
    container_name: donation_frontend
    environment:
      VITE_API_URL: http://localhost:8000/api/v1
      CHOKIDAR_USEPOLLING: "true"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    ports:
      - "5173:5173"
    depends_on:
      - backend
    networks:
      - donation_network
    command: npm run dev -- --host 0.0.0.0

  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: donation_phpmyadmin
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      PMA_USER: donation_user
      PMA_PASSWORD: donation_pass
    ports:
      - "8080:80"
    depends_on:
      - mysql
    networks:
      - donation_network

volumes:
  mysql_data:

networks:
  donation_network:
    driver: bridge
```

---

## 5️⃣ JALANKAN! 🚀

```bash
# Di root project
docker compose up -d --build

# Tunggu 30-60 detik untuk pertama kali (download images, install deps)
# Cek logs:
docker compose logs -f backend
docker compose logs -f frontend
```

### Verifikasi:
| Service | URL | Keterangan |
|---------|-----|------------|
| **Frontend (Vite)** | http://localhost:5173 | Hot reload aktif |
| **Backend API** | http://localhost:8000/api/v1 | Butuh nginx proxy |
| **phpMyAdmin** | http://localhost:8080 | User: donation_user, Pass: donation_pass |
| **MySQL** | localhost:3306 | Direct connection |

### Test API:
```bash
# Test backend health
curl http://localhost:8000/api/v1/donation

# Test frontend
curl http://localhost:5173
```

---

## 6️⃣ DEVELOPMENT WORKFLOW

### Daily Commands:
```bash
# Start
docker compose up -d

# Logs real-time
docker compose logs -f backend
docker compose logs -f frontend

# Shell ke container
docker compose exec backend bash
docker compose exec frontend sh

# Artisan commands
docker compose exec backend php artisan migrate
docker compose exec backend php artisan make:model Post -m
docker compose exec backend php artisan tinker

# NPM commands
docker compose exec frontend npm install package-name
docker compose exec frontend npm run build

# Stop
docker compose down

# Reset total (hapus DB & volumes)
docker compose down -v
docker compose up -d --build
```

### Hot Reload Test:
1. Edit `frontend/src/Pages/DonationAll.jsx` → save → browser auto-refresh
2. Edit `backend/app/Http/Controllers/DonationController.php` → save → API updated

---

## 7️⃣ SETUP GITHUB ACTIONS (CI)

### Buat workflow file:
```bash
mkdir -p .github/workflows
```

#### `.github/workflows/ci.yml`
```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # ============================================
  # Backend: Lint + Test
  # ============================================
  backend:
    name: Backend - Lint & Test
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: mbstring, pdo_mysql, zip, opcache
          tools: composer:v2
      
      - name: Cache Composer
        uses: actions/cache@v4
        with:
          path: vendor
          key: ${{ runner.os }}-php-${{ hashFiles('composer.lock') }}
      
      - name: Install Dependencies
        run: composer install --prefer-dist --no-progress
      
      - name: Laravel Pint (Code Style)
        run: ./vendor/bin/pint --test
      
      - name: Prepare Laravel
        run: |
          cp .env.example .env
          php artisan key:generate
      
      - name: Run Tests (SQLite Memory)
        run: ./vendor/bin/pest
        env:
          DB_CONNECTION: sqlite
          DB_DATABASE: :memory:

  # ============================================
  # Frontend: Lint + TypeCheck + Build
  # ============================================
  frontend:
    name: Frontend - Lint & Build
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      
      - name: Install Dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: TypeScript Check
        run: npx tsc --noEmit
      
      - name: Build Production
        run: npm run build
```

### Push ke GitHub & Lihat Action Menjalankan:
```bash
# Buat repo di GitHub dulu (github.com/new)
# Lalu:
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git branch -M main
git push -u origin main
```

Buka tab **Actions** di GitHub repo - lihat workflow berjalan! ✅

---

## 8️⃣ TROUBLESHOOTING CEPAT

| Masalah | Solusi |
|---------|--------|
| `Port 3306 already in use` | Stop MySQL local: `net stop mysql` (Windows) / `sudo systemctl stop mysql` (Linux) |
| `Permission denied storage` | `docker compose exec backend chmod -R 775 storage bootstrap/cache` |
| `Vendor not found` | `docker compose exec backend composer install` |
| `Frontend not hot reload` | Pastikan `CHOKIDAR_USEPOLLING=true` di docker-compose.yml |
| `Database connection refused` | Tunggu mysql healthy: `docker compose ps` cek STATUS |
| `GitHub Actions: composer not found` | Pastikan `tools: composer:v2` di setup-php action |

---

## 9️⃣ NEXT STEPS (Minggu Depan)

1. **Add PHPStan** ke backend CI untuk static analysis
2. **Add Vitest** ke frontend CI untuk unit testing
3. **Add Docker Build** job yang push ke GHCR
4. **Setup Staging Server** untuk CD
5. **Add Coverage Reporting** (Codecov)

---

## 📁 STRUKTUR FILE YANG DITAMBAHKAN

```
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── docker/
│       ├── php.ini
│       └── mysql/
│           └── init.sql
├── frontend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── docker/
│       └── nginx.conf
├── docker-compose.yml
└── .github/
    └── workflows/
        └── ci.yml
```

---

## 🆘 BUTUH BANTUAN?

1. **Logs**: `docker compose logs -f [service_name]`
2. **Shell**: `docker compose exec [service] bash/sh`
3. **Inspect**: `docker inspect [container_name]`
4. **Restart**: `docker compose restart [service]`

**Happy Coding! 🎉** - Sekarang kamu punya development environment yang konsisten, portable, dan siap untuk CI/CD!