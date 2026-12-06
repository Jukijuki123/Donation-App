# Rancangan Pengembangan Proyek Donation App + Learning Path Docker & CI/CD

---

## 📋 Ringkasan Proyek Saat Ini

| Komponen | Teknologi | Status |
|----------|-----------|--------|
| **Backend** | Laravel 12 (PHP) | ✅ Basic CRUD + Auth |
| **Frontend** | React 19 + Vite + React Router v7 | ✅ Basic Pages |
| **Database** | MySQL | ✅ Migrations + Seeder |
| **Styling** | Bootstrap 5.3 (via CDN/template) | ⚠️ Perlu migrasi ke package |
| **API** | RESTful (prefix `/api/v1`) | ✅ Basic endpoints |

**Fitur Existing:**
- Admin login (email: `admin`, password: `admin`)
- List donasi (GET `/donation`)
- Detail donasi (GET `/donation/{id}`)
- Create donasi (POST `/donation`)
- Delete donasi (DELETE `/donation/{id}` - admin only)

---

## 🎯 Fase 1: Fondasi & Perbaikan Kode (Minggu 1-2)

### 1.1 Backend Improvements
- [ ] **Validasi & Error Handling** - Tambahkan form request classes, custom exception handler
- [ ] **Authentication** - Implementasi Sanctum token-based auth (ganti basic auth)
- [ ] **Authorization** - Policy/Gate untuk delete donasi (admin only)
- [ ] **API Resources** - Transformasi response konsisten (pagination, meta)
- [ ] **Testing** - Unit & Feature tests (Pest/PHPUnit)
- [ ] **Database** - Soft deletes, indexes, foreign keys

### 1.2 Frontend Improvements
- [ ] **State Management** - React Context / TanStack Query untuk server state
- [ ] **Form Handling** - React Hook Form + Zod validation
- [ ] **UI Components** - Extract reusable components (Button, Card, Modal, FormInput)
- [ ] **Routing** - Protected routes, lazy loading
- [ ] **Error Boundary** - Global error handling
- [ ] **TypeScript** - Migrasi ke TS untuk type safety

### 1.3 DevOps Preparation
- [ ] **Environment Config** - `.env.example` lengkap untuk FE & BE
- [ ] **Linting & Formatting** - ESLint + Prettier (FE), Laravel Pint (BE)
- [ ] **Git Hooks** - Husky + lint-staged
- [ ] **Commit Convention** - Conventional Commits

---

## 🐳 Fase 2: Docker & Containerization (Minggu 3-4)

### Learning Objectives
- Memahami konsep container vs VM
- Membuat Dockerfile multi-stage untuk FE & BE
- Menggunakan Docker Compose untuk development
- Volume mapping & hot reload
- Network & service discovery
- Environment variables management

### 2.1 Dockerfile Backend (Laravel)
```dockerfile
# Multi-stage: builder -> runtime
FROM php:8.3-fpm-alpine AS builder
# Install dependencies, composer, build assets

FROM php:8.3-fpm-alpine AS runtime
# Copy only production artifacts
# Configure php-fpm, nginx
```

### 2.2 Dockerfile Frontend (React + Vite)
```dockerfile
# Multi-stage: builder -> nginx
FROM node:20-alpine AS builder
# Install deps, build

FROM nginx:alpine AS runtime
# Copy build output, nginx config
```

### 2.3 Docker Compose (Development)
```yaml
services:
  mysql:
  backend:
  frontend:
  nginx: (reverse proxy)
```

### 2.4 Practice Tasks
1. **Setup lokal dengan Docker Compose** - `docker compose up -d`
2. **Hot reload development** - Volume mapping source code
3. **Database migration & seeding** via container
4. **Debugging** - Xdebug untuk Laravel, React DevTools
5. **Multi-environment** - `docker-compose.override.yml` untuk local vs prod

---

## 🚀 Fase 3: CI/CD dengan GitHub Actions (Minggu 5-6)

### Learning Objectives
- Memahami CI vs CD
- Workflow syntax: triggers, jobs, steps, actions
- Caching dependencies
- Matrix testing (PHP versions, Node versions)
- Artifacts & reports
- Deployment strategies

### 3.1 CI Pipeline (Continuous Integration)
```yaml
# .github/workflows/ci.yml
on: [push, pull_request]
jobs:
  backend-test:
    - Laravel Pint (code style)
    - Static analysis (PHPStan/Larastan)
    - Unit & Feature tests (Pest)
    - Coverage report
  
  frontend-test:
    - ESLint + Prettier
    - TypeScript check
    - Unit tests (Vitest)
    - Build verification
  
  docker-build:
    - Build images (multi-arch) 
    - Push to GHCR (on main branch)
```

### 3.2 CD Pipeline (Continuous Deployment)
```yaml
# .github/workflows/cd.yml
on:
  release:
    types: [published]
jobs:
  deploy-staging:
    - Deploy to staging server
    - Run smoke tests
  
  deploy-production:
    - Manual approval
    - Blue-green / rolling deployment
    - Health checks
    - Rollback strategy
```

### 3.3 Practice Tasks
1. **Setup GitHub Actions** - Enable di repository
2. **Secret Management** - GHCR token, server SSH, DB credentials
3. **Self-hosted Runner** (opsional) - Untuk deployment ke VPS sendiri
4. **Notifications** - Slack/Discord webhook untuk status build
5. **Badge** - Tambahkan status badge ke README

---

## 🎨 Fase 4: Feature & UI Enhancement (Minggu 7-10)

### 4.1 Feature Prioritas Tinggi
- [ ] **Dashboard Admin** - Statistik donasi (total, hari ini, chart)
- [ ] **Export Data** - CSV/Excel/PDF laporan donasi
- [ ] **Search & Filter** - By name, email, date range, amount range
- [ ] **Pagination** - Server-side pagination
- [ ] **Donation Categories** - Kategori donasi (zakat, infaq, sedekah, dll)
- [ ] **Payment Integration** - Midtrans/Xendit (simulasi)

### 4.2 Feature Prioritas Medium
- [ ] **User Profile** - Admin bisa ganti password
- [ ] **Email Notification** - Konfirmasi donasi ke donor
- [ ] **Dark Mode** - Toggle theme
- [ ] **Multi-language** - ID/EN (i18n)
- [ ] **Audit Log** - Aktivitas admin

### 4.3 UI/UX Improvements
- [ ] **Design System** - Consistent color, spacing, typography
- [ ] **Responsive Design** - Mobile-first approach
- [ ] **Loading States** - Skeleton loaders, spinners
- [ ] **Empty States** - Illustrations untuk data kosong
- [ ] **Toast Notifications** - Success/error feedback
- [ ] **Modal Confirmations** - Delete, logout
- [ ] **Accessibility** - ARIA labels, keyboard navigation

---

## 📚 Learning Roadmap: Docker & CI/CD (Parallel dengan Development)

### Phase A: Docker Fundamentals (Minggu 1-2, paralel Fase 1)
| Hari | Topik | Praktik |
|------|-------|---------|
| 1-2 | Konsep container, image, layer | `docker run`, `docker ps`, `docker logs` |
| 3-4 | Dockerfile basics | Buat Dockerfile sederhana untuk Node/PHP |
| 5-6 | Multi-stage builds | Optimize image size (alpine, distroless) |
| 7 | Docker Compose | Orchestrate multi-container app |
| 8-9 | Volumes & Networks | Persist data, service communication |
| 10 | Debugging & Best Practices | `.dockerignore`, layer caching, security |

**Resources:**
- [Docker Official Tutorial](https://docs.docker.com/get-started/)
- [Docker for PHP Developers](https://php.docker.com/)
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker)

### Phase B: CI/CD Fundamentals (Minggu 3-4, paralel Fase 2)
| Hari | Topik | Praktik |
|------|-------|---------|
| 1-2 | GitHub Actions syntax | Hello world workflow |
| 3-4 | Triggers & Events | Push, PR, schedule, manual |
| 5-6 | Jobs, Steps, Actions | Matrix strategy, caching |
| 7-8 | Artifacts & Reports | Test coverage, build artifacts |
| 9 | Secrets & Environments | Encrypted secrets, deployment protection |
| 10 | Self-hosted Runners | Setup runner di VPS lokal |

**Resources:**
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [GitHub Actions Awesome List](https://github.com/sdras/awesome-actions)
- [CI/CD Best Practices](https://docs.github.com/en/actions/learn-github-actions/best-practices-for-github-actions)

### Phase C: Advanced Topics (Minggu 5-6, paralel Fase 3)
| Topik | Deskripsi |
|-------|-----------|
| **Container Security** | Trivy scanning, non-root user, read-only fs |
| **Kubernetes Basics** | K8s concepts, kubectl, helm charts (opsional) |
| **Observability** | Logging (Loki), Metrics (Prometheus), Tracing (Tempo) |
| **GitOps** | ArgoCD/Flux untuk deployment deklaratif |
| **Cost Optimization** | Spot instances, image layer optimization |

---

## 🗓️ Timeline Gabungan (12 Minggu)

```
Minggu 1-2:  ████████░░░░░░░░░░░░░░  Fase 1: Code Quality + Docker Basics
Minggu 3-4:  ░░░░████████░░░░░░░░░░  Fase 2: Docker Compose + CI/CD Basics
Minggu 5-6:  ░░░░░░░░████████░░░░░░  Fase 3: Full CI/CD Pipeline + Advanced Docker
Minggu 7-8:  ░░░░░░░░░░░░████████░░  Fase 4: Feature Development
Minggu 9-10: ░░░░░░░░░░░░░░░░██████  Fase 4: UI/UX Polish
Minggu 11-12:░░░░░░░░░░░░░░░░░░░░██  Polish, Documentation, Deploy Production
```

---

## 🎯 Milestone Checklist

### Milestone 1: "Run Anywhere" (Akhir Minggu 4)
- [ ] `docker compose up` menjalankan full stack (FE + BE + DB)
- [ ] Hot reload bekerja untuk FE & BE
- [ ] Database persist via volume
- [ ] Bisa akses via `localhost` (nginx reverse proxy)

### Milestone 2: "Green Pipeline" (Akhir Minggu 6)
- [ ] PR otomatis jalan test + lint
- [ ] Coverage report tergenerate
- [ ] Docker image ter-build & push ke GHCR
- [ ] Badge status di README

### Milestone 3: "Production Ready" (Akhir Minggu 10)
- [ ] Deploy ke staging via GitHub Actions
- [ ] Smoke test otomatis post-deploy
- [ ] Rollback mechanism tested
- [ ] Monitoring & alerting basic

### Milestone 4: "Feature Complete" (Akhir Minggu 12)
- [ ] Semua fitur core selesai
- [ ] UI/UX polish selesai
- [ ] Documentation lengkap (API docs, deployment guide)
- [ ] Deploy production

---

## 🛠️ Tools & Services yang Akan Digunakan

| Kategori | Tools |
|----------|-------|
| **Container** | Docker, Docker Compose, Buildx |
| **Registry** | GitHub Container Registry (GHCR) |
| **CI/CD** | GitHub Actions |
| **Database** | MySQL 8 (container), phpMyAdmin (dev) |
| **Reverse Proxy** | Nginx (container) |
| **Code Quality** | Laravel Pint, ESLint, Prettier, PHPStan |
| **Testing** | Pest (PHP), Vitest (React) |
| **Monitoring** | Laravel Telescope (dev), Sentry (prod) |

---

## 📝 Next Steps (Action Items)

1. **Setup Git Repository** (jika belum)
   ```bash
   git init
   git add .
   git commit -m "feat: initial commit - donation app baseline"
   ```

2. **Buat Branch Strategy**
   - `main` - production ready
   - `develop` - integration branch
   - `feature/*` - feature branches
   - `hotfix/*` - urgent fixes

3. **Mulai Fase 1** - Perbaikan kode & setup tooling

4. **Dokumentasi Learning** - Buat journal harian di `docs/learning-journal.md`

---

## 💡 Tips Sukses

1. **Commit sering** - Setiap perubahan kecil, commit dengan pesan jelas
2. **PR kecil** - Review mudah, CI cepat
3. **Dokumentasikan** - Tulis apa yang dipelajari setiap hari
4. **Jangan skip testing** - Test adalah safety net untuk refactor
5. **Iterasi Dockerfile** - Mulai simple, optimize bertahap
6. **Monitor CI time** - Target < 10 menit untuk full pipeline

---

*Dokumen ini adalah living document. Update seiring perkembangan proyek.*