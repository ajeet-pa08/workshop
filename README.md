# Three-Tier Chatbot Application — Docker, Nginx & Self-Hosted CI/CD

A production-style three-tier containerized chatbot stack built and deployed with **Docker Compose**, **Nginx reverse proxy**, **Node.js API**, **MySQL 8.0**, and **GitHub Actions on a self-hosted runner**.

![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-success)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-green)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange)
![Node.js](https://img.shields.io/badge/Node.js-18-339933)

---

## Architecture

```mermaid
flowchart LR
    User[Browser / Client] -->|HTTP :8080| FE[Frontend Container<br/>Nginx :80]
    FE -->|/ static files| UI[index.html / app.js / style.css]
    FE -->|/api/* and /health<br/>proxy_pass| BE[Backend Container<br/>Node.js :3000]
    BE -->|MySQL :3306<br/>service name: database| DB[(Database Container<br/>MySQL 8.0)]

    subgraph Host [Linux VM — ubuntuap08]
        subgraph Net [Docker Bridge Network — chatbot-net]
            FE
            BE
            DB
        end
        VOL[(Named Volume<br/>mysql_data)]
        DB --- VOL
        RUNNER[GitHub Self-Hosted Runner<br/>label: docker-deploy]
    end

    GH[GitHub Actions] -->|push to main / manual dispatch| RUNNER
    RUNNER -->|docker compose up -d| Net
```

### Traffic Flow
1. **Browser** connects only to **Nginx** on host port `8080` (container port `80`).
2. **Nginx** serves the static frontend (`index.html`, `style.css`, `app.js`) and reverse-proxies `/api/*` and `/health` to `backend:3000`.
3. **Backend** (Node.js/Express) connects to MySQL using the Compose service name `database` on port `3306` over the private bridge network.
4. **MySQL** stores chat history and persists data in the named Docker volume `mysql_data`.
5. Only the frontend port is published to the host. Backend and database ports remain internal.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Nginx Alpine, HTML/CSS/JS |
| Backend | Node.js 18 Alpine, Express, mysql2 |
| Database | MySQL 8.0 (official image) |
| Containerization | Docker Engine, Docker Compose |
| CI/CD | GitHub Actions, self-hosted runner (`docker-deploy`) |
| Networking | User-defined Docker bridge network (`chatbot-net`) |
| Persistence | Named Docker volume (`mysql_data`) |

---

## Project Structure

```text
workshop/
├── .env.example                 # Safe environment template
├── .gitignore                   # Excludes .env, node_modules, logs
├── docker-compose.yml           # Three-service stack + health checks
├── README.md
├── backend/
│   ├── Dockerfile               # Node 18 Alpine image
│   ├── .dockerignore
│   ├── package.json
│   └── server.js                # Express API + /health + MySQL connection
├── frontend/
│   ├── Dockerfile               # Nginx Alpine image
│   ├── nginx.conf               # Static serving + reverse proxy
│   ├── .dockerignore
│   ├── index.html
│   ├── style.css
│   └── app.js
└── .github/
    └── workflows/
        └── deploy.yml           # Self-hosted CI/CD deployment pipeline
```

---

## Environment Variables

Copy `.env.example` to `.env` and update passwords:

```bash
cp .env.example .env
```

```dotenv
MYSQL_ROOT_PASSWORD=your_root_password_here
MYSQL_DATABASE=chatbot_db
MYSQL_USER=chatbot_user
MYSQL_PASSWORD=your_password_here

DB_HOST=database
DB_USER=chatbot_user
DB_PASSWORD=your_password_here
DB_NAME=chatbot_db
```

> Never commit `.env`. In CI/CD, `.env` is generated at runtime from GitHub Actions secrets (`MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`).

---

## Run Locally

### Prerequisites
- Docker Engine + Docker Compose plugin

### Start the stack

```bash
cp .env.example .env
# edit .env with strong passwords
docker compose up --build -d
docker compose ps
```

Wait until `database` and `backend` show **healthy**, then open:

```text
http://localhost:8080
```

### Verify health and services

```bash
curl http://localhost:8080/health
# {"status":"ok","message":"Backend is running"}

curl -I http://localhost:8080/
curl -I http://localhost:8080/style.css
docker compose port database 3306   # :0  → not published
docker compose port frontend 80     # 0.0.0.0:8080
```

### Stop and clean up

```bash
docker compose down
# To also remove the MySQL volume (deletes data):
docker compose down -v
```

---

## CI/CD Pipeline

Workflow file: `.github/workflows/deploy.yml`

### Trigger
- **Push to `main`**
- **Manual `workflow_dispatch`**

### Runner
- Self-hosted GitHub Actions runner on the deployment VM
- Labels: `self-hosted`, `Linux`, `X64`, `docker-deploy`
- Runs with `timeout-minutes: 15` and minimal `permissions: contents: read`

### Pipeline Steps

| Step | Purpose |
|---|---|
| Checkout code | Pulls repo onto the runner |
| Create `.env` from secrets | Writes `.env` with `chmod 600`; secrets never committed |
| Validate Compose config | `docker compose config -q` |
| Build images | `docker compose build` |
| Deploy stack | `docker compose up -d --remove-orphans` |
| Health smoke test | Polls `http://localhost:8080/health` for `"status":"ok"`; fails logs on failure |
| Cleanup on failure | Removes `.env` if the job fails |

### Required Repository Secrets

| Secret | Purpose |
|---|---|
| `MYSQL_ROOT_PASSWORD` | MySQL root password |
| `MYSQL_PASSWORD` | App user password (used for `MYSQL_PASSWORD` and `DB_PASSWORD`) |

---

## Engineering Decisions

- **Service discovery via Compose DNS:** Nginx proxies to `http://backend:3000`, and the backend uses `DB_HOST=database`. `localhost` inside a container refers to the container itself, not sibling services.
- **Readiness over start order:** `depends_on` with `condition: service_healthy` ensures the backend waits for MySQL readiness, not just container start.
- **Minimal host exposure:** Only `frontend:80` is published as host port `8080`; backend and database are reachable only inside `chatbot-net`.
- **Build cache optimization:** Backend Dockerfile copies `package*.json` and installs dependencies before copying source, so code changes don't invalidate dependency layers.
- **Persistence:** Named volume `mysql_data` survives container recreation.
- **Secret hygiene:** `.env` is gitignored; GitHub Actions recreates it from secrets during the job.

---

## Verification Checklist

- [x] Three services start and become healthy via `docker compose up --build -d`
- [x] Nginx serves static frontend on `http://localhost:8080`
- [x] `/health` returns `{"status":"ok","message":"Backend is running"}`
- [x] Chat messages persist in MySQL and load via history
- [x] Database port is not published to the host
- [x] GitHub Actions runs on self-hosted runner and deploys the stack
- [x] Workflow fails if health check fails
- [x] No secrets committed to the repository

---

---

## Screenshots

### Healthy Containers
![Healthy containers](docs/screenshots/01-containers-healthy.png)

### Health Endpoint & Port Checks
![Health endpoint](docs/screenshots/02-health-endpoint.png)

### Frontend UI
![Frontend UI](docs/screenshots/03-frontend-ui.png)

### GitHub Actions — Self-Hosted Deployment
![GitHub Actions](docs/screenshots/04-github-actions-success.png)

### Self-Hosted Runner Online
![Runner online](docs/screenshots/05-runner-online.png)

## Author

**Ajeet Pa** — DevOps Training Portfolio Project
