# Panduan Docker & CI/CD dengan Ubuntu Server VM sebagai Docker Host

> Setup: **Windows Host (Development)** → **Ubuntu Server VM (Docker Engine)**  
> Cocok untuk: Resource constrained, production-like environment, learning remote Docker

---

## 🏗️ ARSITEKTUR SETUP

```
┌─────────────────────────────────────────────────────────────────┐
│                    WINDOWS HOST (Dev Machine)                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ VS Code     │  │ Git Bash    │  │ Browser     │             │
│  │ + Dev       │  │ / Terminal  │  │ (Port Fwd)  │             │
│  │ Containers  │  │             │  │             │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
│         │                │                │                     │
│         │ SSH            │ SSH Tunnel     │ HTTP/HTTPS          │
│         ▼                ▼                ▼                     │
└─────────│────────────────│────────────────│─────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   UBUNTU SERVER VM (Docker Host)                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ Docker      │  │ Docker      │  │ Services    │             │
│  │ Engine      │  │ Compose     │  │ (MySQL,     │             │
│  │ (daemon)    │  │ Plugin      │  │  Backend,   │             │
│  │ Port 2376   │  │             │  │  Frontend,  │             │
│  └─────────────┘  └─────────────┘  │  Nginx)     │             │
│         ▲                ▲         └─────────────┘             │
│         │                │              ▲                      │
│         │ Docker API     │ Docker     │ Port 80/443/3306/5173  │
│         │ over SSH       │ Compose    │                        │
└─────────│────────────────│─────────────│──────────────────────┘
          │                │             │
          ▼                ▼             ▼
```

---

## 📋 PRASYARAT UBUNTU SERVER (Sudah Done ✅)

### Verifikasi Instalasi
```bash
# Di VM Ubuntu (SSH masuk)
docker --version           # Docker version 27.x.x
docker compose version     # Docker Compose version v2.x.x
systemctl status docker    # Active: active (running)
```

### Konfigurasi Docker Daemon untuk Remote Access (OPSIONAL - untuk Docker Context)

**Opsi A: SSH Only (Recommended - Simple & Secure)** ⭐
- Tidak perlu expose Docker daemon port
- Gunakan `docker context create` dengan SSH
- VS Code Dev Containers support native SSH

**Opsi B: TCP + TLS (Advanced - untuk CI/CD server)**
- Expose port 2376 dengan certificate
- Lebih kompleks setup certificate

> **Kami gunakan Opsi A (SSH Only)** - cukup untuk development & CI/CD via GitHub Actions.

---

## 🔧 SETUP WINDOWS HOST

### 1. Install Tools di Windows

```powershell
# Via Winget (Recommended)
winget install Microsoft.VisualStudioCode
winget install Git.Git
winget install Docker.DockerCLI        # Docker CLI only (no Desktop)
winget install Microsoft.OpenSSH.Client

# Atau Chocolatey
choco install vscode git docker-cli openssh
```

### 2. Setup SSH Key untuk Passwordless Login

```powershell
# Generate SSH key (jika belum punya)
ssh-keygen -t ed25519 -C "windows-dev@donation-app"

# Copy public key ke VM
ssh-copy-id user@vm-ip-address
# Atau manual:
# cat ~/.ssh/id_ed25519.pub | ssh user@vm-ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

# Test koneksi
ssh user@vm-ip "docker ps"
```

### 3. Buat Docker Context untuk VM

```powershell
# Buat context yang menunjuk ke VM via SSH
docker context create vm-ubuntu --docker "host=ssh://user@vm-ip"

# List context
docker context ls

# Gunakan context VM
docker context use vm-ubuntu

# Test - perintah ini jalan di VM!
docker ps
docker images

# Kembali ke local (jika perlu)
docker context use default
```

### 4. VS Code Setup (Best Developer Experience)

#### Install Extensions:
- **Dev Containers** (ms-vscode-remote.remote-containers)
- **Remote - SSH** (ms-vscode-remote.remote-ssh)
- **Docker** (ms-azuretools.vscode-docker)

#### Konfigurasi SSH di VS Code:
1. `Ctrl+Shift+P` → `Remote-SSH: Open SSH Configuration File`
2. Tambahkan:

```ssh
Host donation-vm
    HostName vm-ip-address
    User your-username
    IdentityFile ~/.ssh/id_ed25519
    ForwardAgent yes
```

#### Buka Project di VM via VS Code:
1. `Ctrl+Shift+P` → `Remote-SSH: Connect to Host` → `donation-vm`
2. `File > Open Folder` → `/home/user/projects/donation-app`
3. Terminal di VS Code sudah otomatis di VM!

---

## 🐳 WORKFLOW DEVELOPMENT HARIAN

### Opsi 1: VS Code Remote-SSH (Recommended) ⭐
```bash
# Di VS Code terminal (sudah di VM)
cd ~/projects/donation-app
docker compose up -d --build
docker compose logs -f backend
```
**Kelebihan:** Full Linux environment, IntelliSense kerja, file watcher native, no sync issues.

### Opsi 2: Docker Context + Local VS Code
```powershell
# Di Windows Terminal (PowerShell)
docker context use vm-ubuntu

# Build & run di VM dari Windows
docker compose -f docker-compose.yml up -d --build

# Logs
docker compose logs -f backend

# Shell ke container di VM
docker exec -it donation_backend bash
```

### Opsi 3: Git Push → CI/CD → Auto Deploy ke VM (Production Flow)
- Develop lokal (Windows)
- Push ke GitHub
- GitHub Actions build image → push GHCR
- GitHub Actions SSH ke VM → `docker compose pull && up`

---

## 📁 STRUKTUR PROJECT DI VM

```bash
# Di VM Ubuntu
mkdir -p ~/projects
cd ~/projects

# Clone repo (atau copy dari Windows via scp/rsync)
git clone https://github.com/username/donation-app.git
cd donation-app

# Struktur:
# donation-app/
# ├── backend/
# ├── frontend/
# ├── docker-compose.yml
# ├── docker-compose.prod.yml
# ├── .github/workflows/
# └── scripts/
```

---

## 🔄 DOCKER COMPOSE UNTUK VM (Development)

### `docker-compose.yml` (Optimized untuk VM Remote)

```yaml
# docker-compose.yml
version: '3.8'

services:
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
    # JANGAN expose port 3306 ke host (security)
    # Akses via docker network internal
    networks:
      - donation_network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${DB_ROOT_PASSWORD:-secret}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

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
      DB_USERNAME: ${DB_USERNAME:-donation_user}
      DB_PASSWORD: ${DB_PASSWORD:-donation_pass}
      SANCTUM_STATEFUL_DOMAINS: localhost:3000,localhost:5173,vm-ip:5173
      SESSION_DOMAIN: localhost
    volumes:
      - ./backend:/var/www/html
      - /var/www/html/vendor
      - ./backend/storage:/var/www/html/storage
      - ./backend/bootstrap/cache:/var/www/html/bootstrap/cache
    # Expose port 9000 hanya ke network internal
    networks:
      - donation_network
    depends_on:
      mysql:
        condition: service_healthy
    command: >
      sh -c "php artisan migrate --force &&
             php artisan db:seed --force &&
             php-fpm"
    restart: unless-stopped

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      target: builder
    container_name: donation_frontend
    environment:
      VITE_API_URL: http://vm-ip:8000/api/v1  # Ganti vm-ip dengan IP VM!
      CHOKIDAR_USEPOLLING: "true"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    # Expose Vite dev server ke host VM (bukan localhost!)
    ports:
      - "0.0.0.0:5173:5173"  # Bind ke semua interface
    networks:
      - donation_network
    depends_on:
      - backend
    command: npm run dev -- --host 0.0.0.0
    restart: unless-stopped

  # Nginx Reverse Proxy (Optional - untuk akses via port 80)
  nginx:
    image: nginx:alpine
    container_name: donation_nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./docker/nginx/dev.conf:/etc/nginx/conf.d/default.conf:ro
      - ./backend/public:/var/www/html/public:ro
    networks:
      - donation_network
    depends_on:
      - backend
      - frontend
    restart: unless-stopped

volumes:
  mysql_data:

networks:
  donation_network:
    driver: bridge
```

### `docker/nginx/dev.conf` (VM Version)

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
    server_name _;

    # Frontend (React SPA) - serve via proxy untuk hot reload
    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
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

---

## 🌐 AKSES DARI WINDOWS HOST (Port Forwarding)

### Opsi 1: SSH Tunnel (Sementara, untuk testing)

```powershell
# Di Windows Terminal - buka tunnel
# Frontend (Vite Dev Server)
ssh -L 5173:localhost:5173 user@vm-ip

# Backend API (via Nginx)
ssh -L 8000:localhost:80 user@vm-ip

# phpMyAdmin (jika di-enable)
ssh -L 8080:localhost:8080 user@vm-ip

# MySQL Direct (jika perlu)
ssh -L 3306:localhost:3306 user@vm-ip
```

**Akses di Browser Windows:**
- Frontend: http://localhost:5173
- API: http://localhost:8000/api/v1/donation
- phpMyAdmin: http://localhost:8080

### Opsi 2: SSH Config Permanen (Recommended)

```ssh
# ~/.ssh/config (Windows: C:\Users\USER\.ssh\config)
Host donation-vm
    HostName vm-ip-address
    User your-username
    IdentityFile ~/.ssh/id_ed25519
    # Local Forwarding
    LocalForward 5173 localhost:5173
    LocalForward 8000 localhost:80
    LocalForward 8080 localhost:8080
    LocalForward 3306 localhost:3306
```

```powershell
# Jalankan sekali, tunnel tetap hidup di background
ssh -f -N donation-vm

# Cek tunnel
ssh -O check donation-vm

# Tutup tunnel
ssh -O exit donation-vm
```

### Opsi 3: Akses Langsung IP VM (Jika Network Izinkan)

```bash
# Di VM firewall (jika perlu)
sudo ufw allow 5173/tcp   # Frontend Vite
sudo ufw allow 80/tcp     # Nginx
sudo ufw allow 443/tcp    # Nginx SSL
# JANGAN expose 3306, 9000 ke public!
```

**Akses:** `http://vm-ip:5173`, `http://vm-ip/api/v1/donation`

---

## 🚀 CI/CD PIPELINE UNTUK VM

### GitHub Actions Deploy ke VM Ubuntu

#### 1. Setup SSH Key di GitHub Secrets

```bash
# Di VM - generate deploy key (khusus CI/CD)
ssh-keygen -t ed25519 -f ~/.ssh/github_actions -C "github-actions@donation-app"
cat ~/.ssh/github_actions.pub >> ~/.ssh/authorized_keys
cat ~/.ssh/github_actions  # Copy private key!
```

**GitHub Repository Settings → Secrets → Actions:**
| Secret Name | Value |
|-------------|-------|
| `VM_HOST` | IP address VM |
| `VM_USER` | username VM |
| `VM_SSH_KEY` | Private key di atas (github_actions) |
| `VM_DEPLOY_PATH` | `/home/user/projects/donation-app` |

#### 2. Workflow CD (`.github/workflows/cd.yml`)

```yaml
# .github/workflows/cd.yml
name: Deploy to VM

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    name: Deploy to Ubuntu VM
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.VM_HOST }}
          username: ${{ secrets.VM_USER }}
          key: ${{ secrets.VM_SSH_KEY }}
          script: |
            cd ${{ secrets.VM_DEPLOY_PATH }}
            
            # Pull latest code
            git pull origin main
            
            # Pull latest images (built by CI)
            docker compose pull
            
            # Deploy dengan zero-downtime
            docker compose up -d --remove-orphans
            
            # Run migrations
            docker compose exec -T backend php artisan migrate --force
            
            # Health check
            sleep 10
            curl -f http://localhost/health || exit 1
            curl -f http://localhost/api/v1/donation || exit 1
            
            # Cleanup
            docker image prune -f
            
            echo "✅ Deployment successful!"

      - name: Notify (Optional)
        if: always()
        run: |
          echo "Deployment ${{ job.status }}"
```

#### 3. Workflow CI yang Build & Push Image (`.github/workflows/ci.yml`)

```yaml
# Tambahkan job ini di ci.yml existing
  docker-build-push:
    name: Build & Push to GHCR
    runs-on: ubuntu-latest
    needs: [backend-test, frontend-test]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build & Push Backend
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          file: ./backend/Dockerfile
          target: runtime
          push: true
          tags: ghcr.io/${{ github.repository }}-backend:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
      
      - name: Build & Push Frontend
        uses: docker/build-push-action@v5
        with:
          context: ./frontend
          file: ./frontend/Dockerfile
          target: runtime
          push: true
          tags: ghcr.io/${{ github.repository }}-frontend:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

#### 4. Update `docker-compose.prod.yml` di VM untuk Pakai GHCR

```yaml
# docker-compose.prod.yml (di VM)
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    # ... same as dev but with production env
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - donation_network
    restart: unless-stopped

  backend:
    image: ghcr.io/username/donation-app-backend:latest
    container_name: donation_backend
    environment:
      APP_ENV: production
      APP_DEBUG: "false"
      APP_URL: https://yourdomain.com
      APP_KEY: ${APP_KEY}
      DB_CONNECTION: mysql
      DB_HOST: mysql
      DB_PORT: 3306
      DB_DATABASE: donation_app
      DB_USERNAME: ${DB_USERNAME}
      DB_PASSWORD: ${DB_PASSWORD}
      LOG_CHANNEL: stack
    volumes:
      - ./storage:/var/www/html/storage
      - ./bootstrap/cache:/var/www/html/bootstrap/cache
    networks:
      - donation_network
    depends_on:
      - mysql
    restart: unless-stopped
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
    depends_on:
      - backend
      - frontend
    restart: unless-stopped

volumes:
  mysql_data:

networks:
  donation_network:
    driver: bridge
```

---

## 🛠️ MANAJEMEN VM (Daily Operations)

### Script Helper di VM (`~/scripts/deploy.sh`)

```bash
#!/bin/bash
# ~/scripts/deploy.sh
set -e

cd /home/user/projects/donation-app

echo "📥 Pulling latest code..."
git pull origin main

echo "🐳 Pulling latest images..."
docker compose -f docker-compose.yml -f docker-compose.prod.yml pull

echo "🚀 Deploying..."
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --remove-orphans

echo "⏳ Waiting for services..."
sleep 15

echo "🗄️ Running migrations..."
docker compose exec -T backend php artisan migrate --force

echo "🏥 Health checks..."
curl -f http://localhost/health
curl -f http://localhost/api/v1/donation

echo "🧹 Cleaning up..."
docker image prune -f

echo "✅ Deployment complete!"
```

### Monitoring & Logs

```bash
# View logs semua service
docker compose logs -f

# Specific service
docker compose logs -f backend
docker compose logs -f frontend

# Resource usage
docker stats

# Disk usage
docker system df
docker system prune -a  # Cleanup unused

# Backup database
docker compose exec mysql mysqldump -u root -p donation_app > backup_$(date +%F).sql
```

### Systemd Service untuk Auto-start (Optional)

```bash
# /etc/systemd/system/donation-app.service
[Unit]
Description=Donation App Docker Compose
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/user/projects/donation-app
ExecStart=/usr/bin/docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
ExecStop=/usr/bin/docker compose down
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable donation-app
sudo systemctl start donation-app
```

---

## 🔒 SECURITY BEST PRACTICES UNTUK VM

### 1. Firewall (UFW)
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
# sudo ufw allow 5173/tcp  # Hanya jika akses langsung tanpa nginx
sudo ufw enable
```

### 2. Docker Daemon Security
```bash
# /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true,
  "userland-proxy": false
}
sudo systemctl restart docker
```

### 3. Container Security
- ✅ Non-root user di Dockerfile (sudah di guide)
- ✅ Read-only root filesystem (tambahkan `read_only: true` di compose)
- ✅ Drop capabilities (tambahkan `cap_drop: [ALL]` + `cap_add` minimal)
- ✅ No privileged containers

### 4. Secrets Management
```bash
# Jangan hardcode di docker-compose.yml!
# Gunakan .env file (gitignored)
# Atau Docker Secrets (swarm mode)
# Atau External secrets operator (production)
```

---

## 📊 TROUBLESHOOTING UMUM

| Masalah | Solusi |
|---------|--------|
| **Port 5173 tidak accessible dari Windows** | Cek `ports: "0.0.0.0:5173:5173"` di compose, firewall VM `ufw allow 5173`, SSH tunnel benar |
| **Hot reload tidak kerja** | Pastikan `CHOKIDAR_USEPOLLING=true`, volume mount benar, Vite `--host 0.0.0.0` |
| **Database connection refused** | Cek `mysql` service healthy, `DB_HOST=mysql` (service name), network sama |
| **Permission denied storage** | `docker compose exec backend chown -R www:www storage bootstrap/cache` |
| **GitHub Actions SSH timeout** | Cek VM IP public/static, SSH key benar, firewall allow GitHub IP ranges |
| **Out of disk space** | `docker system prune -a --volumes`, setup log rotation, monitor `df -h` |
| **Slow build di VM** | Enable BuildKit `DOCKER_BUILDKIT=1`, cache di GHCR, upgrade VM specs |

---

## 🎯 CHECKLIST SETUP SELESAI

- [ ] Ubuntu VM: Docker Engine + Compose plugin installed
- [ ] SSH key setup: Windows → VM passwordless
- [ ] Docker Context `vm-ubuntu` created & tested
- [ ] VS Code Remote-SSH connected to VM
- [ ] Project cloned di VM (`~/projects/donation-app`)
- [ ] `docker-compose.yml` development created
- [ ] `docker compose up -d --build` berhasil
- [ ] SSH tunnel / port forwarding working (akses localhost:5173 dari Windows)
- [ ] Hot reload working (edit file di Windows/VM → browser update)
- [ ] GitHub Secrets configured (VM_HOST, VM_USER, VM_SSH_KEY)
- [ ] CI workflow build & push ke GHCR
- [ ] CD workflow deploy ke VM via SSH
- [ ] Firewall configured (UFW)
- [ ] Backup strategy defined

---

## 💡 TIPS PRO UNTUK SETUP INI

### 1. Gunakan `rsync` untuk Sync Cepat (Alternative ke Git)
```powershell
# Di Windows - sync ke VM tanpa git
rsync -avz --exclude='.git' --exclude='node_modules' --exclude='vendor' --exclude='.docker' ./ user@vm-ip:~/projects/donation-app/
```

### 2. VS Code Dev Container di VM (Advanced)
```json
// .devcontainer/devcontainer.json
{
  "name": "Donation App",
  "dockerComposeFile": ["../docker-compose.yml", "docker-compose.devcontainer.yml"],
  "service": "backend",
  "workspaceFolder": "/var/www/html",
  "remoteUser": "www",
  "customizations": {
    "vscode": {
      "extensions": [
        "bmewburn.vscode-intelephense-client",
        "vim.vim",
        "editorconfig.editorconfig"
      ]
    }
  }
}
```

### 3. tmux di VM untuk Session Persistent
```bash
# Di VM
tmux new -s donation
# Ctrl+B, D untuk detach
tmux attach -t donation
```

### 4. Watchtower untuk Auto-Update (Optional)
```yaml
# Tambahkan ke docker-compose.prod.yml
watchtower:
  image: containrrr/watchtower
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
    - /home/user/.docker/config.json:/config.json
  environment:
    - WATCHTOWER_CLEANUP=true
    - WATCHTOWER_POLL_INTERVAL=300
  restart: unless-stopped
```

---

## 📚 NEXT LEARNING PATH

| Minggu | Fokus | Praktik di VM |
|--------|-------|---------------|
| 1 | **Remote Docker Mastery** | Docker context, VS Code Remote, SSH tunnel, compose |
| 2 | **CI/CD Pipeline** | GH Actions build → GHCR → VM deploy via SSH |
| 3 | **Production Hardening** | SSL (Let's Encrypt), Nginx tuning, Monitoring, Backup |
| 4 | **Advanced** | Blue-green deploy, Database migration strategy, Disaster recovery |

---

*Setup ini memberi Anda experience **production-grade** dengan cost minimal. VM Ubuntu menjadi "server nyata" untuk belajar deployment, networking, security, dan operations. Selamat belajar! 🚀*