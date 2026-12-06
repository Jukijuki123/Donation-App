# Panduan Praktik Docker & CI/CD untuk Proyek Donation App

---

## 🐳 BAGIAN 1: DOCKER - DARI NOL HINGGA PRODUCTION

### Prasyarat
- Docker Desktop terinstall (Windows/Mac) atau Docker Engine (Linux)
- Basic terminal knowledge
- Project sudah di-git-init

---

### MODUL 1: Konsep Dasar & CLI Essentials (Hari 1-2)

#### Teori Singkat
| Konsep | Analogia | Perintah Key |
|--------|----------|--------------|
| **Image** | Blueprint / Class | `docker build`, `docker pull` |
| **Container** | Running instance / Object | `docker run`, `docker ps` |
| **Layer** | Diff tiap instruksi Dockerfile | `docker history` |
| **Registry** | GitHub untuk image | `docker push/pull` |
| **Volume** | Persistent storage | `docker volume` |
| **Network** | Komunikasi antar container | `docker network` |

#### Latihan Hands-on (Clone ke folder terpisah untuk eksperimen)

```bash
# 1. Hello World
docker run hello-world

# 2. Interactive shell
docker run -it ubuntu bash
# Di dalam container: apt update && apt install -y curl

# 3. Run background service
docker run -d -p 8080:80 nginx
# Buka http://localhost:8080

# 4. Inspect & logs
docker ps
docker logs <container_id>
docker exec -it <container_id> bash

# 5. Cleanup
docker stop <container_id>
docker rm <container_id>
docker image prune -a
```

#### Eksperimen: Buat Image Sederhana
```bash
mkdir docker-lab && cd docker-lab

# Buat file index.html
echo '<h1>Hello from Custom Nginx!</h1>' > index.html

# Buat Dockerfile
cat > Dockerfile << 'EOF'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF

# Build & run
docker build -t my-nginx .
docker run -d -p 8081:80 my-nginx
# Test: curl http://localhost:8081
```

#### Checkpoint Modul 1 ✅
- [ ] Bisa menjelaskan beda image vs container
- [ ] Bisa build custom image dari Dockerfile
- [ ] Bisa run container dengan port mapping
- [ ] Bisa masuk ke container running (`exec`)
- [ ] Bisa cleanup resource tidak terpakai

---

### MODUL 2: Dockerfile Best Practices (Hari 3-4)

#### Anatomy Dockerfile untuk Laravel (Backend)

```dockerfile
# backend/Dockerfile
# ============================================
# STAGE 1: Builder - Install deps & build assets
# ============================================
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

# Set working directory
WORKDIR /var/www/html

# Copy composer files first (layer caching!)
COPY composer.json composer.lock ./

# Install PHP dependencies (no dev, optimize autoloader)
RUN composer install --no-dev --optimize-autoloader --no-interaction --no-progress

# Copy application code
COPY . .

# Generate key & optimize
RUN php artisan key:generate \
    && php artisan config:cache \
    && php artisan route:cache \
    && php artisan view:cache

# ============================================
# STAGE 2: Runtime - Minimal production image
# ============================================
FROM php:8.3-fpm-alpine AS runtime

# Install runtime dependencies only
RUN apk add --no-cache \
    libzip \
    zip \
    && docker-php-ext-install pdo_mysql opcache

# Create non-root user (security best practice)
RUN addgroup -g 1000 -S www \
    && adduser -u 1000 -S www -G www

WORKDIR /var/www/html

# Copy only production artifacts from builder
COPY --from=builder --chown=www:www /var/www/html /var/www/html

# Copy PHP config
COPY docker/php.ini /usr/local/etc/php/conf.d/custom.ini

# Switch to non-root user
USER www

EXPOSE 9000

CMD ["php-fpm"]
```

#### Anatomy Dockerfile untuk React + Vite (Frontend)

```dockerfile
# frontend/Dockerfile
# ============================================
# STAGE 1: Builder - Install deps & build
# ============================================
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files first (cache layer)
COPY package*.json ./

# Install dependencies (include dev for build)
RUN npm ci

# Copy source code
COPY . .

# Build production assets
RUN npm run build

# ============================================
# STAGE 2: Runtime - Nginx static server
# ============================================
FROM nginx:alpine AS runtime

# Copy custom nginx config
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf

# Copy built assets from builder
COPY --from=builder /app/dist /usr/share/nginx/html

# Non-root user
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

#### Nginx Config untuk Frontend (SPA Support)

```nginx
# frontend/docker/nginx.conf
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
    add_header X-XSS-Protection "1; mode=block";

    # SPA fallback - serve index.html for all routes
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Health check endpoint
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

#### PHP Config untuk Production

```ini
# backend/docker/php.ini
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

#### .dockerignore (PENTING - jangan skip!)

```gitignore
# backend/.dockerignore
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

```gitignore
# frontend/.dockerignore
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

#### Latihan: Build & Test Image

```bash
# Di root project
# Build backend
docker build -t donation-backend:dev ./backend

# Build frontend
docker build -t donation-frontend:dev ./frontend

# Check image size
docker images | grep donation

# Test run backend (butuh DB - skip dulu)
docker run --rm -p 9000:9000 donation-backend:dev

# Test run frontend
docker run --rm -p 8080:80 donation-frontend:dev
# Buka http://localhost:8080
```

#### Checkpoint Modul 2 ✅
- [ ] Paham multi-stage build & kenapa perlu
- [ ] Bisa tulis Dockerfile untuk Laravel & React
- [ ] Paham layer caching & urutan COPY
- [ ] Paham non-root user & security
- [ ] Bisa buat .dockerignore yang benar

---

### MODUL 3: Docker Compose untuk Development (Hari 5-7)

#### docker-compose.yml (Development)

```yaml
# docker-compose.yml
version: '3.8'

services:
  # ============================================
  # Database: MySQL 8
  # ============================================
  mysql:
    image: mysql:8.0
    container_name: donation_mysql
    environment:
      MYSQL_DATABASE: donation_app
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:-secret}
      MYSQL_USER: ${DB_USERNAME:-donation_user}
      MYSQL_PASSWORD: ${DB_PASSWORD:-donation_pass}
    volumes:
      - mysql_data:/var/lib/mysql
      - ./backend/docker/mysql/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${DB_ROOT_PASSWORD:-secret}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - donation_network

  # ============================================
  # Backend: Laravel + PHP-FPM
  # ============================================
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
      target: builder  # Gunakan builder stage untuk dev (include dev deps)
    container_name: donation_backend
    environment:
      APP_ENV: local
      APP_DEBUG: "true"
      APP_URL: http://localhost:8000
      DB_CONNECTION: mysql
      DB_HOST: mysql
      DB_PORT: 3306
      DB_DATABASE: donation_app
      DB_USERNAME: ${DB_USERNAME:-donation_user}
      DB_PASSWORD: ${DB_PASSWORD:-donation_pass}
      SANCTUM_STATEFUL_DOMAINS: localhost:3000,localhost:5173
      SESSION_DOMAIN: localhost
    volumes:
      # Source code mapping untuk hot reload
      - ./backend:/var/www/html
      # Override vendor (dari builder stage)
      - /var/www/html/vendor
      # Storage & cache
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

  # ============================================
  # Frontend: React + Vite Dev Server
  # ============================================
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      target: builder
    container_name: donation_frontend
    environment:
      VITE_API_URL: http://localhost:8000/api/v1
      CHOKIDAR_USEPOLLING: "true"  # Hot reload di Docker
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

  # ============================================
  # Nginx Reverse Proxy (Optional untuk dev)
  # ============================================
  nginx:
    image: nginx:alpine
    container_name: donation_nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./docker/nginx/dev.conf:/etc/nginx/conf.d/default.conf:ro
      - ./backend/public:/var/www/html/public:ro
      - ./frontend/dist:/usr/share/nginx/html:ro
    depends_on:
      - backend
      - frontend
    networks:
      - donation_network

  # ============================================
  # phpMyAdmin (Development only)
  # ============================================
  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: donation_phpmyadmin
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      PMA_USER: ${DB_USERNAME:-donation_user}
      PMA_PASSWORD: ${DB_PASSWORD:-donation_pass}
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

#### Environment File Template

```bash
# .env.docker (copy ke .env untuk development)
# Database
DB_ROOT_PASSWORD=secret
DB_USERNAME=donation_user
DB_PASSWORD=donation_pass

# Laravel
APP_KEY=base64:your-generated-key-here

# Frontend
VITE_API_URL=http://localhost:8000/api/v1
```

#### Nginx Dev Config (Reverse Proxy)

```nginx
# docker/nginx/dev.conf
upstream backend {
    server backend:9000;
}

upstream frontend {
    server frontend:5173;
}

server {
    listen 80;
    server_name localhost;

    # Frontend (React SPA)
    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Backend API
    location /api/ {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Laravel public assets
    location /storage/ {
        alias /var/www/html/public/storage/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

#### MySQL Init Script (Optional)

```sql
-- backend/docker/mysql/init.sql
CREATE DATABASE IF NOT EXISTS donation_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'donation_user'@'%' IDENTIFIED BY 'donation_pass';
GRANT ALL PRIVILEGES ON donation_app.* TO 'donation_user'@'%';
FLUSH PRIVILEGES;
```

#### Script Helper untuk Development

```bash
# scripts/dev.sh
#!/bin/bash
set -e

echo "🚀 Starting Donation App Development Environment..."

# Copy env if not exists
if [ ! -f .env ]; then
    cp .env.docker .env
    echo "📝 Created .env from template"
fi

# Build & start
docker compose up -d --build

echo "⏳ Waiting for services to be healthy..."
sleep 10

# Run migrations & seeders
docker compose exec backend php artisan migrate --force
docker compose exec backend php artisan db:seed --force

echo ""
echo "✅ Development environment ready!"
echo ""
echo "📱 Frontend:     http://localhost:5173"
echo "🔧 Backend API:  http://localhost:8000/api/v1"
echo "🗄️  phpMyAdmin:  http://localhost:8080"
echo "🌐 Via Nginx:    http://localhost"
echo ""
echo "📋 Useful commands:"
echo "  docker compose logs -f backend    # View backend logs"
echo "  docker compose logs -f frontend   # View frontend logs"
echo "  docker compose exec backend bash  # Shell into backend"
echo "  docker compose down               # Stop all"
echo "  docker compose down -v            # Stop & remove volumes"
```

```bash
# scripts/prod.sh (untuk production build test lokal)
#!/bin/bash
set -e

echo "🏗️  Building production images..."

docker compose -f docker-compose.yml -f docker-compose.prod.yml build

echo "🚀 Starting production stack..."
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

echo "✅ Production stack running on http://localhost"
```

#### docker-compose.prod.yml (Production Override)

```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  backend:
    build:
      target: runtime  # Gunakan runtime stage (lean)
    environment:
      APP_ENV: production
      APP_DEBUG: "false"
      LOG_CHANNEL: stack
    volumes:
      # Hanya volume yang diperlukan production
      - ./backend/storage:/var/www/html/storage
      - ./backend/bootstrap/cache:/var/www/html/bootstrap/cache
    command: php-fpm
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M

  frontend:
    build:
      target: runtime
    volumes: []  # Tidak perlu volume source code
    command: nginx -g "daemon off;"

  nginx:
    volumes:
      - ./docker/nginx/prod.conf:/etc/nginx/conf.d/default.conf:ro

  phpmyadmin:
    profiles: ["tools"]  # Hanya jalan jika dipanggil explicit
```

#### Latihan Development Workflow

```bash
# 1. Start development
chmod +x scripts/dev.sh
./scripts/dev.sh

# 2. Development loop - code changes auto-reload!
# Edit backend/app/Http/Controllers/DonationController.php
# Edit frontend/src/Pages/DonationAll.jsx
# Changes appear instantly

# 3. Run artisan commands
docker compose exec backend php artisan make:model Post -m
docker compose exec backend php artisan migrate
docker compose exec backend php artisan tinker

# 4. Run frontend commands
docker compose exec frontend npm install new-package
docker compose exec frontend npm run build

# 5. Debug database
docker compose exec mysql mysql -u donation_user -p donation_app

# 6. View logs
docker compose logs -f backend
docker compose logs -f frontend

# 7. Stop
docker compose down

# 8. Full reset (hapus volumes/db)
docker compose down -v
./scripts/dev.sh
```

#### Checkpoint Modul 3 ✅
- [ ] Bisa jalanin full stack dengan `docker compose up`
- [ ] Hot reload bekerja untuk FE & BE
- [ ] Bisa akses phpMyAdmin untuk debug DB
- [ ] Bisa jalanin artisan & npm commands di container
- [ ] Paham beda `docker-compose.yml` vs `docker-compose.prod.yml`
- [ ] Bisa reset environment bersih (`down -v`)

---

### MODUL 4: Docker Advanced & Best Practices (Hari 8-10)

#### 4.1 Multi-Arch Build (ARM64 + AMD64)

```bash
# Setup buildx (one-time)
docker buildx create --name multiarch --use --bootstrap

# Build multi-arch
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/username/donation-backend:latest \
  --push ./backend
```

#### 4.2 Image Scanning & Security

```bash
# Install Trivy
# Scan image
trivy image donation-backend:dev

# Scan filesystem
trivy fs ./backend
```

#### 4.3 Layer Caching Optimization

```dockerfile
# BAD - Cache invalidated on any file change
COPY . .
RUN composer install

# GOOD - Cache preserved if only source code changes
COPY composer.json composer.lock ./
RUN composer install --no-dev --optimize-autoloader
COPY . .
```

#### 4.4 Docker Image Size Optimization

```bash
# Check layer sizes
docker history donation-backend:dev --format "table {{.CreatedBy}}\t{{.Size}}"

# Use dive for interactive analysis
dive donation-backend:dev

# Target sizes:
# - PHP-FPM Alpine base: ~20MB
# - Laravel app: ~80-120MB total
# - Node builder: ~200MB (build only)
# - Nginx + React: ~25-40MB
```

#### 4.5 Health Checks & Graceful Shutdown

```dockerfile
# Backend Dockerfile - add healthcheck
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD php artisan health:check || exit 1
```

```php
// routes/console.php atau custom command
Artisan::command('health:check', function () {
    try {
        DB::connection()->getPdo();
        $this->info('OK');
        return 0;
    } catch (\Exception $e) {
        $this->error('FAIL: ' . $e->getMessage());
        return 1;
    }
})->describe('Health check for container orchestration');
```

---

## 🚀 BAGIAN 2: CI/CD - GITHUB ACTIONS DARI NOL HINGGA DEPLOY

### Prasyarat
- GitHub repository (public/private)
- Docker Hub atau GHCR account
- Server/VPS untuk deployment (opsional, bisa pakai GitHub Pages/Render/Railway untuk mulai)

---

### MODUL 5: GitHub Actions Fundamentals (Hari 1-2)

#### Anatomy Workflow File

```yaml
# .github/workflows/ci.yml
name: Continuous Integration

# Trigger events
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  # Manual trigger
  workflow_dispatch:

# Environment variables
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

# Jobs
jobs:
  # Job 1: Backend Tests
  backend-test:
    name: Backend - Test & Lint
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    
    steps:
      # Step 1: Checkout code
      - name: Checkout repository
        uses: actions/checkout@v4
      
      # Step 2: Setup PHP
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: mbstring, pdo_mysql, zip, opcache
          coverage: xdebug
          tools: composer:v2
      
      # Step 3: Cache Composer
      - name: Cache Composer packages
        uses: actions/cache@v4
        with:
          path: vendor
          key: ${{ runner.os }}-php-${{ hashFiles('**/composer.lock') }}
          restore-keys: |
            ${{ runner.os }}-php-
      
      # Step 4: Install dependencies
      - name: Install dependencies
        run: composer install --prefer-dist --no-progress --no-interaction
      
      # Step 5: Laravel Pint (Code Style)
      - name: Run Laravel Pint
        run: ./vendor/bin/pint --test
      
      # Step 6: Static Analysis (PHPStan)
      - name: Run PHPStan
        run: ./vendor/bin/phpstan analyse --memory-limit=256M
      
      # Step 7: Run Tests
      - name: Run Pest Tests
        run: ./vendor/bin/pest --coverage --min=80
        env:
          DB_CONNECTION: sqlite
          DB_DATABASE: :memory:
      
      # Step 8: Upload Coverage
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        if: always()
        with:
          files: ./backend/coverage/clover.xml
          flags: backend

  # Job 2: Frontend Tests
  frontend-test:
    name: Frontend - Test & Lint
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: Run TypeScript Check
        run: npx tsc --noEmit
      
      - name: Run Vitest
        run: npm run test -- --coverage
      
      - name: Build Production
        run: npm run build
      
      - name: Upload Coverage
        uses: codecov/codecov-action@v4
        if: always()
        with:
          files: ./frontend/coverage/lcov.info
          flags: frontend

  # Job 3: Docker Build (Matrix)
  docker-build:
    name: Docker Build & Push
    runs-on: ubuntu-latest
    needs: [backend-test, frontend-test]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
    
    strategy:
      matrix:
        context: [backend, frontend]
        include:
          - context: backend
            dockerfile: backend/Dockerfile
            image: ${{ env.REGISTRY }}/${{ github.repository }}-backend
          - context: frontend
            dockerfile: frontend/Dockerfile
            image: ${{ env.REGISTRY }}/${{ github.repository }}-frontend
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ matrix.image }}
          tags: |
            type=ref,event=branch
            type=sha,prefix=
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: ${{ matrix.context }}
          file: ${{ matrix.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64
```

#### Konsep Penting yang Dipakai

| Konsep | Penjelasan |
|--------|------------|
| `needs` | Dependency antar job (sequential/parallel) |
| `matrix` | Run job multiple times dengan config berbeda |
| `cache` | Speed up build dengan caching dependencies |
| `permissions` | Minimal permission untuk security |
| `secrets` | Sensitive data (token, password) |
| `outputs` | Pass data antar steps |
| `if` | Conditional execution |

#### Setup Repository Secrets

Di GitHub: Settings → Secrets and variables → Actions → New repository secret

| Secret Name | Value | Description |
|-------------|-------|-------------|
| `GITHUB_TOKEN` | Auto-provided | Untuk push ke GHCR |
| `CODECOV_TOKEN` | Dari codecov.io | Upload coverage (opsional) |
| `STAGING_SSH_KEY` | Private key | Deploy ke staging server |
| `STAGING_HOST` | IP/domain | Staging server address |
| `PROD_SSH_KEY` | Private key | Deploy ke production |
| `PROD_HOST` | IP/domain | Production server |

---

### MODUL 6: CI Pipeline Lengkap (Hari 3-5)

#### 6.1 Tambahkan Tooling ke Project

**Backend - composer.json (dev dependencies)**
```json
{
  "require-dev": {
    "pestphp/pest": "^3.0",
    "pestphp/pest-plugin-laravel": "^3.0",
    "laravel/pint": "^1.18",
    "phpstan/phpstan": "^1.11",
    "larastan/larastan": "^3.0"
  },
  "scripts": {
    "test": "pest",
    "test:coverage": "pest --coverage",
    "lint": "pint",
    "lint:fix": "pint --fix",
    "analyse": "phpstan analyse"
  }
}
```

**Backend - phpstan.neon**
```neon
includes:
    - ./vendor/larastan/larastan/extension.neon

parameters:
    paths:
        - app
        - config
        - routes
    level: 5
    ignoreErrors:
        - '#Magic method#'
    excludePaths:
        - .*/vendor/.*
        - .*/bootstrap/cache/.*
        - .*/storage/.*
```

**Frontend - package.json (scripts)**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "lint:fix": "eslint . --ext ts,tsx --fix",
    "preview": "vite preview",
    "test": "vitest",
    "test:coverage": "vitest run --coverage",
    "typecheck": "tsc --noEmit"
  },
  "devDependencies": {
    "vitest": "^2.0.0",
    "@vitest/coverage-v8": "^2.0.0",
    "typescript": "^5.5.0",
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0"
  }
}
```

**Frontend - vitest.config.ts**
```typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html', 'lcov'],
      exclude: ['node_modules/', 'src/test/', '**/*.d.ts', '**/*.config.*'],
    },
  },
})
```

#### 6.2 Workflow CI Lengkap dengan Semua Check

```yaml
# .github/workflows/ci.yml (Extended)
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ============================================
  # Lint & Format Check (Fast, run first)
  # ============================================
  lint:
    name: Code Style & Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Laravel Pint (Backend)
        uses: aglipanci/laravel-pint-action@v2
        with:
          path: backend
      
      - name: Run ESLint (Frontend)
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      
      - name: Install & Lint Frontend
        working-directory: ./frontend
        run: |
          npm ci
          npm run lint

  # ============================================
  # Type Check
  # ============================================
  typecheck:
    name: Type Checking
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: mbstring, pdo_mysql
          tools: composer:v2
      
      - name: Cache Composer
        uses: actions/cache@v4
        with:
          path: backend/vendor
          key: phpstan-${{ runner.os }}-${{ hashFiles('backend/composer.lock') }}
      
      - name: Install PHP Deps
        working-directory: ./backend
        run: composer install --prefer-dist --no-progress
      
      - name: Run PHPStan
        working-directory: ./backend
        run: ./vendor/bin/phpstan analyse --memory-limit=512M
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      
      - name: Install & Typecheck Frontend
        working-directory: ./frontend
        run: |
          npm ci
          npm run typecheck

  # ============================================
  # Backend Tests
  # ============================================
  backend-test:
    name: Backend Tests
    runs-on: ubuntu-latest
    needs: [lint, typecheck]
    defaults:
      run:
        working-directory: ./backend
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_DATABASE: testing
          MYSQL_ROOT_PASSWORD: password
        ports: [3306:3306]
        options: --health-cmd="mysqladmin ping" --health-interval=10s --health-timeout=5s --health-retries=3
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: mbstring, pdo_mysql, zip, opcache
          coverage: xdebug
          tools: composer:v2
      
      - name: Cache Composer
        uses: actions/cache@v4
        with:
          path: vendor
          key: ${{ runner.os }}-php-test-${{ hashFiles('composer.lock') }}
      
      - name: Install Dependencies
        run: composer install --prefer-dist --no-progress
      
      - name: Prepare Laravel
        run: |
          cp .env.example .env
          php artisan key:generate
          php artisan config:clear
      
      - name: Run Migrations
        run: php artisan migrate --force
        env:
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: testing
          DB_USERNAME: root
          DB_PASSWORD: password
      
      - name: Run Pest Tests
        run: ./vendor/bin/pest --coverage --min=70
        env:
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: testing
          DB_USERNAME: root
          DB_PASSWORD: password
      
      - name: Upload Coverage
        uses: codecov/codecov-action@v4
        if: always()
        with:
          files: ./backend/coverage/clover.xml
          flags: backend

  # ============================================
  # Frontend Tests
  # ============================================
  frontend-test:
    name: Frontend Tests
    runs-on: ubuntu-latest
    needs: [lint, typecheck]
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
      
      - name: Run Vitest
        run: npm run test:coverage
      
      - name: Build Production
        run: npm run build
      
      - name: Upload Coverage
        uses: codecov/codecov-action@v4
        if: always()
        with:
          files: ./frontend/coverage/lcov.info
          flags: frontend
      
      - name: Upload Build Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: frontend-dist
          path: frontend/dist
          retention-days: 1

  # ============================================
  # Docker Build (Only on main branch push)
  # ============================================
  docker-build:
    name: Build & Push Docker Images
    runs-on: ubuntu-latest
    needs: [backend-test, frontend-test]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write
    
    strategy:
      matrix:
        include:
          - context: backend
            dockerfile: backend/Dockerfile
            image: ${{ env.REGISTRY }}/${{ github.repository }}-backend
          - context: frontend
            dockerfile: frontend/Dockerfile
            image: ${{ env.REGISTRY }}/${{ github.repository }}-frontend
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract Metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ matrix.image }}
          tags: |
            type=ref,event=branch
            type=sha,prefix=
            type=raw,value=latest,enable={{is_default_branch}}
            type=raw,value={{date:YYYYMMDD}},enable={{is_default_branch}}
      
      - name: Build and Push
        uses: docker/build-push-action@v5
        with:
          context: ${{ matrix.context }}
          file: ${{ matrix.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64
          provenance: true
          sbom: true

  # ============================================
  # Security Scan (Trivy)
  # ============================================
  security-scan:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: [docker-build]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    
    steps:
      - name: Run Trivy Scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ github.repository }}-backend:latest
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
      
      - name: Upload Trivy Results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'
```

---

### MODUL 7: CD Pipeline - Deployment (Hari 6-8)

#### 7.1 Deployment Strategy Options

| Strategy | Cocok Untuk | Kompleksitas |
|----------|-------------|--------------|
| **Direct SSH** | VPS sederhana, 1 server | Rendah |
| **Docker Compose on Server** | Multi-container, VPS | Sedang |
| **Kubernetes (K3s/EKS/GKE)** | Scale, HA, microservices | Tinggi |
| **PaaS (Render, Railway, Fly.io)** | Quick start, managed | Rendah |
| **GitHub Pages + API terpisah** | Static frontend only | Rendah |

#### 7.2 Option A: Deploy ke VPS dengan Docker Compose (Recommended untuk Learning)

**Server Preparation (One-time)**
```bash
# Di server Ubuntu 22.04+
# 1. Install Docker & Compose
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# logout & login kembali

# 2. Install Docker Compose Plugin
sudo apt update && sudo apt install docker-compose-plugin

# 3. Setup deploy user & SSH key
sudo useradd -m -s /bin/bash deploy
sudo usermod -aG docker deploy
# Copy public key ke /home/deploy/.ssh/authorized_keys

# 4. Create app directory
sudo mkdir -p /opt/donation-app
sudo chown deploy:deploy /opt/donation-app
```

**GitHub Actions CD Workflow**

```yaml
# .github/workflows/cd.yml
name: Continuous Deployment

on:
  # Trigger on release published
  release:
    types: [published]
  # Manual trigger untuk hotfix
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production
      version:
        description: 'Image tag to deploy (empty = latest)'
        required: false
        type: string

permissions:
  contents: read
  packages: read

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ============================================
  # Deploy Staging
  # ============================================
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    if: github.event_name == 'release' || (github.event_name == 'workflow_dispatch' && github.event.inputs.environment == 'staging')
    environment: staging
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Deploy to Staging Server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: deploy
          key: ${{ secrets.STAGING_SSH_KEY }}
          script: |
            cd /opt/donation-app
            
            # Pull latest images
            docker compose pull
            
            # Update .env if needed
            # (manage via server-side .env file)
            
            # Deploy with zero-downtime
            docker compose up -d --remove-orphans
            
            # Wait for health checks
            sleep 10
            
            # Run migrations
            docker compose exec -T backend php artisan migrate --force
            
            # Cleanup old images
            docker image prune -f

  # ============================================
  # Deploy Production (Manual Approval)
  # ============================================
  deploy-production:
    name: Deploy to Production
    runs-on: ubuntu-latest
    if: github.event_name == 'workflow_dispatch' && github.event.inputs.environment == 'production'
    environment: production
    # Requires manual approval in GitHub Environments settings
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Deploy to Production Server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.PROD_HOST }}
          username: deploy
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            cd /opt/donation-app
            
            # Backup database sebelum deploy
            docker compose exec -T mysql mysqldump -u root -p"${DB_ROOT_PASSWORD}" donation_app > backup_$(date +%F_%H-%M-%S).sql
            
            # Pull images
            docker compose pull
            
            # Blue-green style: start new, test, switch
            # (Simplified: rolling update)
            docker compose up -d --remove-orphans
            
            # Wait & verify
            sleep 15
            
            # Run migrations
            docker compose exec -T backend php artisan migrate --force
            
            # Health check
            curl -f http://localhost/health || exit 1
            curl -f http://localhost/api/v1/donation || exit 1
            
            # Cleanup
            docker image prune -f
            
            echo "✅ Production deployment successful!"

  # ============================================
  # Notification
  # ============================================
  notify:
    name: Send Notification
    runs-on: ubuntu-latest
    needs: [deploy-staging, deploy-production]
    if: always()
    
    steps:
      - name: Discord/Slack Notification
        if: github.event_name == 'release'
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "🚀 Deployment ${{ job.status }}"
          description: "Donation App deployed to ${{ needs.deploy-staging.result == 'success' && 'Staging' || 'Production' }}"
          color: ${{ job.status == 'success' && '00ff00' || 'ff0000' }}
```

#### 7.3 Server-side docker-compose.yml (Production)

```yaml
# /opt/donation-app/docker-compose.yml (di server)
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: donation_mysql
    environment:
      MYSQL_DATABASE: donation_app
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_USER: ${DB_USERNAME}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
      - ./backups:/backups
    networks:
      - donation_network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 30s
      timeout: 10s
      retries: 3

  backend:
    image: ghcr.io/username/donation-app-backend:latest
    container_name: donation_backend
    environment:
      APP_ENV: production
      APP_DEBUG: "false"
      APP_URL: ${APP_URL}
      APP_KEY: ${APP_KEY}
      DB_CONNECTION: mysql
      DB_HOST: mysql
      DB_PORT: 3306
      DB_DATABASE: donation_app
      DB_USERNAME: ${DB_USERNAME}
      DB_PASSWORD: ${DB_PASSWORD}
      LOG_CHANNEL: stack
      LOG_LEVEL: error
    volumes:
      - ./storage:/var/www/html/storage
      - ./bootstrap/cache:/var/www/html/bootstrap/cache
    networks:
      - donation_network
    restart: unless-stopped
    depends_on:
      mysql:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "php", "artisan", "health:check"]
      interval: 30s
      timeout: 10s
      retries: 3

  frontend:
    image: ghcr.io/username/donation-app-frontend:latest
    container_name: donation_frontend
    networks:
      - donation_network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    container_name: donation_nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - ./backend/public:/var/www/html/public:ro
    networks:
      - donation_network
    restart: unless-stopped
    depends_on:
      - backend
      - frontend

volumes:
  mysql_data:

networks:
  donation_network:
    driver: bridge
```

#### 7.4 Nginx Production Config dengan SSL

```nginx
# /opt/donation-app/nginx/conf.d/default.conf
# HTTP -> HTTPS Redirect
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    
    # Let's Encrypt challenge
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    
    # Redirect all other traffic to HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS Server
server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;
    
    # SSL Certificates (Let's Encrypt)
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    
    # SSL Security
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
    ssl_prefer_server_ciphers off;
    
    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    
    # Gzip
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    
    # Frontend (React SPA)
    location / {
        proxy_pass http://frontend:80;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
    
    # Backend API
    location /api/ {
        proxy_pass http://backend:9000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # Laravel Public Assets
    location /storage/ {
        alias /var/www/html/public/storage/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # Health Check
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

---

### MODUL 8: Advanced CI/CD Topics (Hari 9-10)

#### 8.1 GitOps dengan ArgoCD (Opsional - Advanced)

```yaml
# Argocd Application manifest
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: donation-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/username/donation-app.git
    targetRevision: HEAD
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: donation-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

#### 8.2 Preview Deployments (PR Environments)

```yaml
# .github/workflows/preview.yml
name: Preview Deployment

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  deploy-preview:
    name: Deploy Preview
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Images
        # ... build dengan tag PR-${{ github.event.number }}
      
      - name: Deploy to Preview
        # Deploy ke namespace/environment unik per PR
        # URL: pr-123.donation-app.example.com
      
      - name: Comment PR
        # Post comment dengan preview URL
```

#### 8.3 Database Migration Strategy

```yaml
# Di CD workflow - safe migration pattern
steps:
  - name: Run Migrations Safely
    run: |
      # 1. Backup
      docker compose exec -T mysql mysqldump ... > backup.sql
      
      # 2. Run migrations (non-destructive first)
      docker compose exec -T backend php artisan migrate --force --pretend
      
      # 3. Actual migration
      docker compose exec -T backend php artisan migrate --force
      
      # 4. Verify
      docker compose exec -T backend php artisan migrate:status
```

#### 8.4 Rollback Strategy

```bash
# Manual rollback script (simpan di server /opt/donation-app/rollback.sh)
#!/bin/bash
set -e

PREVIOUS_TAG=${1:-$(docker images --format "{{.Tag}}" ghcr.io/username/donation-app-backend | grep -v latest | head -1)}

echo "Rolling back to: $PREVIOUS_TAG"

cd /opt/donation-app

# Update image tags in docker-compose.yml
sed -i "s|ghcr.io/username/donation-app-backend:.*|ghcr.io/username/donation-app-backend:$PREVIOUS_TAG|" docker-compose.yml
sed -i "s|ghcr.io/username/donation-app-frontend:.*|ghcr.io/username/donation-app-frontend:$PREVIOUS_TAG|" docker-compose.yml

# Deploy
docker compose pull
docker compose up -d

echo "Rollback complete!"
```

---

## 📋 CHECKLIST PROGRESS TRACKING

### Docker Mastery
- [ ] **Modul 1**: CLI basics, run containers, basic Dockerfile
- [ ] **Modul 2**: Multi-stage builds, .dockerignore, security (non-root)
- [ ] **Modul 3**: Docker Compose dev environment, hot reload, networking
- [ ] **Modul 4**: Multi-arch, image scanning, size optimization, health checks

### CI/CD Mastery
- [ ] **Modul 5**: Workflow syntax, triggers, jobs, steps, caching
- [ ] **Modul 6**: Complete CI pipeline (lint, typecheck, test, coverage, docker build)
- [ ] **Modul 7**: CD pipeline (staging + production, approvals, notifications)
- [ ] **Modul 8**: Preview deployments, GitOps, migration strategy, rollback

### Project Integration
- [ ] Full stack runs with `docker compose up`
- [ ] CI passes on every PR
- [ ] CD deploys to staging on release
- [ ] Production deploy requires approval
- [ ] Monitoring & alerting basic setup
- [ ] Documentation complete (README, deployment guide, architecture)

---

## 🎯 LATIHAN MANDIRI (Weekend Projects)

### Minggu 1: "Dockerize Everything"
1. Buat Dockerfile untuk project lain (Go, Python, dll)
2. Eksperimen dengan `docker build --target` untuk debug stage
3. Setup local registry: `docker run -d -p 5000:5000 --name registry registry:2`

### Minggu 2: "CI/CD Playground"
1. Fork repo contoh, tambah GitHub Actions
2. Eksperimen dengan `matrix` untuk test multi-version PHP/Node
3. Setup self-hosted runner di laptop/VPS

### Minggu 3: "Production Hardening"
1. Implement zero-downtime deploy dengan blue-green
2. Setup logging aggregation (Loki + Promtail)
3. Setup metrics (Prometheus + Grafana dashboards)

### Minggu 4: "Security & Compliance"
1. Cosign signing untuk image verification
2. SBOM generation & vulnerability scanning
3. Policy enforcement dengan Kyverno/OPA

---

## 📚 REFERENSI TERPILIH

### Docker
- [Docker Documentation](https://docs.docker.com/) - Official, always updated
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker) - Curated resources
- [Dive](https://github.com/wagoodman/dive) - Image layer analyzer

### GitHub Actions
- [GitHub Actions Docs](https://docs.github.com/en/actions) - Comprehensive
- [Actions Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Awesome Actions](https://github.com/sdras/awesome-actions) - Curated actions list
- [GitHub Actions Examples](https://github.com/actions/starter-workflows)

### CI/CD Concepts
- [Martin Fowler - Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- [Continuous Delivery Book](https://continuousdelivery.com/) - Jez Humble & Dave Farley
- [DORA Metrics](https://dora.dev/) - DevOps Research & Assessment

### Laravel + Docker
- [Laravel Sail](https://laravel.com/docs/sail) - Official Docker dev environment
- [Laravel Octane](https://laravel.com/docs/octane) - High performance (Swoole/RoadRunner)

### React + Docker
- [Vite Docker Guide](https://vitejs.dev/guide/docker.html)
- [Nginx for SPA](https://github.com/nginxinc/docker-nginx/blob/master/docs/configure-nginx-for-single-page-applications.md)

---

## 💡 TIPS SUKSES BELAJAR

1. **Tulis catatan** - Buat `learning-journal.md` di repo, catat setiap hari apa yang dipelajari, error apa, solusinya
2. **Break things** - Sengaja bikin error, terus perbaiki. Itu cara paling cepat paham
3. **Read the logs** - `docker logs`, `docker compose logs`, GitHub Actions logs - jangan takut error merah
4. **Small increments** - Jangan buat semua sekalinya. Satu file, satu workflow, satu service per waktu
5. **Pair programming** - Kalau bisa, ajak teman belajar bareng. Explain ke orang lain = paham lebih dalam
6. **Document decisions** - Kenapa pilih base image ini? Kenapa cache strategy ini? Tulis di README/ADR

---

*Guide ini akan di-update seiring project berkembang. Selamat belajar! 🚀*