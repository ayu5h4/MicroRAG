Created d:\fuck around\v25-microRAG\ragflow\LOCAL_SETUP.md
Ran command: `@'
# MicroRAG — Local Setup & Operations Guide

This guide covers everything you need to run, configure, and troubleshoot **MicroRAG** on your local machine.

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Option A: Full Docker Setup (Recommended)](#2-option-a-full-docker-setup-recommended)
3. [Option B: Local Hybrid Setup (Docker DBs + Local Python + Vite Frontend)](#3-option-b-local-hybrid-setup-docker-dbs--local-python--vite-frontend)
4. [Default Credentials & Customization](#4-default-credentials--customization)
5. [Viewing Server & Container Logs](#5-viewing-server--container-logs)
6. [Free Reranking Models Setup](#6-free-reranking-models-setup)
7. [Troubleshooting & Common Fixes](#7-troubleshooting--common-fixes)

---

## 1. Prerequisites

- **Docker Desktop** installed and running.
- **Node.js 18+** & **npm** (for the frontend).
- **Python 3.13+** & **uv** (only required if running the Python backend locally without Docker).

---

## 2. Option A: Full Docker Setup (Recommended)

This starts all services (MySQL, Redis, MinIO, Elasticsearch, and the MicroRAG backend) inside Docker containers.

### Step 1: Start the Docker Stack
Open PowerShell and navigate to the `docker/` folder:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow\docker"
docker compose up -d
```

### Step 2: Start the Rebranded Frontend Dev Server
In a separate terminal:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow\web"
npm install
npm run dev
```

### Step 3: Access MicroRAG
- **Frontend UI (Dev Server):** http://localhost:9222
- **Containerized Web Port:** http://localhost
- **Admin Login:** http://localhost:9222/admin

---

## 3. Option B: Local Hybrid Setup (Docker DBs + Local Python + Vite Frontend)

Use this setup if you are developing Python backend code directly on your host machine.

### Step 1: Start the Base Databases (Docker)
```powershell
cd "d:\fuck around\v25-microRAG\ragflow\docker"
docker compose -f docker-compose-base.yml --profile mysql --profile elasticsearch up -d
```
*(Wait ~15–20 seconds for `mysql` and `es01` to report `(healthy)` in `docker ps`)*

### Step 2: Set up & Run Python Backend
In the project root directory:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow"

# 1. Activate Python virtual environment
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1

# 2. Set PYTHONPATH to root
$env:PYTHONPATH = (Get-Location).Path

# 3. Start Python API server
python api/ragflow_server.py
```
*(You will see: `INFO: Running on http://0.0.0.0:9380`)*

### Step 3: Start the Frontend (Vite)
In a separate terminal:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow\web"
$env:API_PROXY_SCHEME = "python"
npm run dev
```

---

## 4. Default Credentials & Customization

### Default Login
- **Email:** `admin@ragflow.io`
- **Password:** `admin`

### Changing Credentials:
1. **Via UI (Easiest):**
   - Log in at `http://localhost:9222`.
   - Click avatar (bottom-left) ➔ **User Settings** ➔ update Email, Username, or Password.
2. **Via Environment Variables (Before initial server start):**
   ```powershell
   $env:DEFAULT_SUPERUSER_EMAIL = "admin@microrag.io"
   $env:DEFAULT_SUPERUSER_PASSWORD = "YourSecurePassword"
   $env:DEFAULT_SUPERUSER_NICKNAME = "MicroRAG Admin"
   python api/ragflow_server.py
   ```
3. **Via Python Script:**
   ```powershell
   python -c "from api.db.services.user_service import UserService; from api.common.base64 import encode_to_base64; u = UserService.query(email='admin@ragflow.io'); UserService.update_by_id(u[0].id, {'email': 'admin@microrag.io', 'password': encode_to_base64('YourNewPassword')}) if u else None; print('Admin credentials updated!')"
   ```

---

## 5. Viewing Server & Container Logs

### View Docker Logs (Live Follow)
```powershell
# All containers:
docker compose logs -f

# Specific container:
docker compose logs -f mysql
docker compose logs -f es01
docker compose logs -f redis
docker compose logs -f minio
```

### View Python Server Logs on Disk (PowerShell)
```powershell
# Main API server log:
Get-Content -Path ".\logs\ragflow_server.log" -Wait -Tail 50

# Document Ingestion & Task Executor log:
Get-Content -Path ".\logs\task_executor*.log" -Wait -Tail 50
```

---

## 6. Free Reranking Models Setup

Reranking improves document search accuracy by re-ordering chunks based on semantic relevance to the user's query.

### 1. Jina AI Reranker (100% Free Cloud API — 1M Tokens Free)
1. Sign up at https://jina.ai/reranker/ (No credit card needed).
2. Copy your API key.
3. In MicroRAG ➔ **User Settings** ➔ **Model Providers** ➔ **Jina AI** ➔ Paste API Key.
4. In your Knowledge Base / Dataset settings, select `jina-reranker-v2-base-multilingual`.

### 2. Cohere Rerank (Free Trial Key)
1. Sign up at https://dashboard.cohere.com/ ➔ copy Trial Key.
2. In MicroRAG ➔ **User Settings** ➔ **Model Providers** ➔ **Cohere** ➔ Paste Key.
3. Select `rerank-v3.5` or `rerank-english-v3.0`.

### 3. Built-in Hybrid Search (Zero Setup / 100% Free)
- Leave the **Rerank Model** dropdown **EMPTY** in your Dataset configuration.
- MicroRAG will automatically execute built-in Hybrid Search (Vector Cosine Embedding + BM25 keyword fusion) locally at zero cost.

---

## 7. Troubleshooting & Common Fixes

### Issue 1: "Request error 500: A server error occurred"
- **Cause:** Backend cannot connect to MySQL or Redis.
- **Fix:** Ensure Docker database containers are running:
  ```powershell
  cd "d:\fuck around\v25-microRAG\ragflow\docker"
  docker compose -f docker-compose-base.yml --profile mysql --profile elasticsearch up -d
  ```

### Issue 2: "502 Bad Gateway" on port 80 / 9380
- **Cause:** Search engine (`es01`) is not started or backend is still booting.
- **Fix:** Make sure `docker compose up -d` has started `es01` and wait 20–30 seconds for services to report `(healthy)` in `docker ps`.

### Issue 3: "Warning: Numpy built with MINGW-W64 on Windows" / Instant Crash
- **Cause:** A MinGW-compiled NumPy build was installed in the virtual environment.
- **Fix:** Force-reinstall standard Windows MSVC wheels:
  ```powershell
  uv pip install --force-reinstall numpy
  ```

### Issue 4: "http proxy error: socket hang up" in Vite
- **Cause:** Frontend is running, but the backend is not started yet.
- **Fix:** Keep `npm run dev` running in Terminal 1, and start `python api/ragflow_server.py` (or `docker compose up -d`) in Terminal 2.
'@ | Out-File -FilePath "d:\fuck around\v25-microRAG\ragflow\LOCAL_SETUP.md" -Encoding utf8`

I have created the [`LOCAL_SETUP.md`](file:///d:/fuck%20around/v25-microRAG/ragflow/LOCAL_SETUP.md) file in your project root directory.

Here is the complete documentation in Markdown format:

```markdown
# MicroRAG — Local Setup & Operations Guide

This guide covers everything you need to run, configure, and troubleshoot **MicroRAG** on your local machine.

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Option A: Full Docker Setup (Recommended)](#2-option-a-full-docker-setup-recommended)
3. [Option B: Local Hybrid Setup (Docker DBs + Local Python + Vite Frontend)](#3-option-b-local-hybrid-setup-docker-dbs--local-python--vite-frontend)
4. [Default Credentials & Customization](#4-default-credentials--customization)
5. [Viewing Server & Container Logs](#5-viewing-server--container-logs)
6. [Free Reranking Models Setup](#6-free-reranking-models-setup)
7. [Troubleshooting & Common Fixes](#7-troubleshooting--common-fixes)

---

## 1. Prerequisites

- **Docker Desktop** installed and running.
- **Node.js 18+** & **npm** (for the frontend).
- **Python 3.13+** & **uv** (only required if running the Python backend locally without Docker).

---

## 2. Option A: Full Docker Setup (Recommended)

This starts all services (MySQL, Redis, MinIO, Elasticsearch, and the MicroRAG backend) inside Docker containers.

### Step 1: Start the Docker Stack
Open PowerShell and navigate to the `docker/` folder:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow\docker"
docker compose up -d
```

### Step 2: Start the Rebranded Frontend Dev Server
In a separate terminal:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow\web"
npm install
npm run dev
```

### Step 3: Access MicroRAG
- **Frontend UI (Dev Server):** http://localhost:9222
- **Containerized Web Port:** http://localhost
- **Admin Login:** http://localhost:9222/admin

---

## 3. Option B: Local Hybrid Setup (Docker DBs + Local Python + Vite Frontend)

Use this setup if you are developing Python backend code directly on your host machine.

### Step 1: Start the Base Databases (Docker)
```powershell
cd "d:\fuck around\v25-microRAG\ragflow\docker"
docker compose -f docker-compose-base.yml --profile mysql --profile elasticsearch up -d
```
*(Wait ~15–20 seconds for `mysql` and `es01` to report `(healthy)` in `docker ps`)*

### Step 2: Set up & Run Python Backend
In the project root directory:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow"

# 1. Activate Python virtual environment
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1

# 2. Set PYTHONPATH to root
$env:PYTHONPATH = (Get-Location).Path

# 3. Start Python API server
python api/ragflow_server.py
```
*(You will see: `INFO: Running on http://0.0.0.0:9380`)*

### Step 3: Start the Frontend (Vite)
In a separate terminal:

```powershell
cd "d:\fuck around\v25-microRAG\ragflow\web"
$env:API_PROXY_SCHEME = "python"
npm run dev
```

---

## 4. Default Credentials & Customization


### Changing Credentials:
1. **Via UI (Easiest):**
   - Log in at `http://localhost:9222`.
   - Click avatar (bottom-left) ➔ **User Settings** ➔ update Email, Username, or Password.
2. **Via Environment Variables (Before initial server start):**
   ```powershell
   $env:DEFAULT_SUPERUSER_EMAIL = "admin@microrag.io"
   $env:DEFAULT_SUPERUSER_PASSWORD = "YourSecurePassword"
   $env:DEFAULT_SUPERUSER_NICKNAME = "MicroRAG Admin"
   python api/ragflow_server.py
   ```
3. **Via Python Script:**
   ```powershell
   python -c "from api.db.services.user_service import UserService; from api.common.base64 import encode_to_base64; u = UserService.query(email='admin@ragflow.io'); UserService.update_by_id(u[0].id, {'email': 'admin@microrag.io', 'password': encode_to_base64('YourNewPassword')}) if u else None; print('Admin credentials updated!')"
   ```

---

## 5. Viewing Server & Container Logs

### View Docker Logs (Live Follow)
```powershell
# All containers:
docker compose logs -f

# Specific container:
docker compose logs -f mysql
docker compose logs -f es01
docker compose logs -f redis
docker compose logs -f minio
```

### View Python Server Logs on Disk (PowerShell)
```powershell
# Main API server log:
Get-Content -Path ".\logs\ragflow_server.log" -Wait -Tail 50

# Document Ingestion & Task Executor log:
Get-Content -Path ".\logs\task_executor*.log" -Wait -Tail 50
```

---

## 6. Free Reranking Models Setup

Reranking improves document search accuracy by re-ordering chunks based on semantic relevance to the user's query.

### 1. Jina AI Reranker (100% Free Cloud API — 1M Tokens Free)
1. Sign up at https://jina.ai/reranker/ (No credit card needed).
2. Copy your API key.
3. In MicroRAG ➔ **User Settings** ➔ **Model Providers** ➔ **Jina AI** ➔ Paste API Key.
4. In your Knowledge Base / Dataset settings, select `jina-reranker-v2-base-multilingual`.

### 2. Cohere Rerank (Free Trial Key)
1. Sign up at https://dashboard.cohere.com/ ➔ copy Trial Key.
2. In MicroRAG ➔ **User Settings** ➔ **Model Providers** ➔ **Cohere** ➔ Paste Key.
3. Select `rerank-v3.5` or `rerank-english-v3.0`.

### 3. Built-in Hybrid Search (Zero Setup / 100% Free)
- Leave the **Rerank Model** dropdown **EMPTY** in your Dataset configuration.
- MicroRAG will automatically execute built-in Hybrid Search (Vector Cosine Embedding + BM25 keyword fusion) locally at zero cost.

---

## 7. Troubleshooting & Common Fixes

### Issue 1: "Request error 500: A server error occurred"
- **Cause:** Backend cannot connect to MySQL or Redis.
- **Fix:** Ensure Docker database containers are running:
  ```powershell
  cd "d:\fuck around\v25-microRAG\ragflow\docker"
  docker compose -f docker-compose-base.yml --profile mysql --profile elasticsearch up -d
  ```

### Issue 2: "502 Bad Gateway" on port 80 / 9380
- **Cause:** Search engine (`es01`) is not started or backend is still booting.
- **Fix:** Make sure `docker compose up -d` has started `es01` and wait 20–30 seconds for services to report `(healthy)` in `docker ps`.

### Issue 3: "Warning: Numpy built with MINGW-W64 on Windows" / Instant Crash
- **Cause:** A MinGW-compiled NumPy build was installed in the virtual environment.
- **Fix:** Force-reinstall standard Windows MSVC wheels:
  ```powershell
  uv pip install --force-reinstall numpy
  ```

### Issue 4: "http proxy error: socket hang up" in Vite
- **Cause:** Frontend is running, but the backend is not started yet.
- **Fix:** Keep `npm run dev` running in Terminal 1, and start `python api/ragflow_server.py` (or `docker compose up -d`) in Terminal 2.
```
