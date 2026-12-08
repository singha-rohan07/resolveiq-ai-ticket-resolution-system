# AI-Powered Ticket Resolution Platform

![Coverage](https://img.shields.io/badge/coverage-71%25-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![React](https://img.shields.io/badge/frontend-react%2019-61DAFB.svg)
![Cloud](https://img.shields.io/badge/cloud-azure%20%7C%20aws-0078D4.svg)
![AI](https://img.shields.io/badge/AI-LLM%20Powered-purple.svg)
![Testing](https://img.shields.io/badge/testing-pytest%20%7C%20playwright-green.svg)

An intelligent support-ticket resolution system built with **FastAPI** and **React**. It uses LLMs to cluster tickets by intent, organise them into a 3-level category taxonomy, auto-generate knowledge-base articles, and answer from company documents using RAG.

**Author:** [singha-rohan07](https://github.com/singha-rohan07)

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Ticket Processing Workflow](#ticket-processing-workflow)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Production Deployment](#production-deployment)
- [Testing](#testing)
- [CI Pipeline](#ci-pipeline)
- [Documentation](#documentation)
- [License](#license)

---

## Features

**Core**
- Async FastAPI backend
- React 19 + TypeScript frontend (Vite, Tailwind, Radix UI)
- LLM-based ticket clustering and intent matching
- Hierarchical category taxonomy (L1 / L2 / L3)
- Automated article generation with LangGraph workflows
- Company-document RAG with ChromaDB vector search
- Background processing with Redis Queue (RQ)
- Firebase authentication

**DevOps**
- 6-stage CI pipeline (lint, unit, smoke, integration, regression, E2E)
- 508+ unit tests, 71% coverage
- Infrastructure as Code with Terraform and Ansible
- Docker Compose orchestration
- Azure / AWS deployment

---

## Architecture

```mermaid
graph TB
    subgraph Frontend
        React["React 19 App<br/>TypeScript + Vite"]
    end

    Nginx["Nginx Reverse Proxy<br/>:80 / :443"]

    subgraph Backend
        FastAPI["FastAPI<br/>Uvicorn / Gunicorn"]
        Clustering["Ticket Clustering<br/>LLM intent matching"]
        ArticleGen["Article Generation<br/>LangGraph"]
        DocProc["Document Processing<br/>PDF + embeddings"]
        RQ["RQ Workers<br/>background jobs"]
    end

    subgraph Data
        MySQL[("MySQL 8<br/>async SQLAlchemy")]
        Redis[("Redis 7<br/>cache + queue")]
        Chroma[("ChromaDB<br/>vector store")]
        Blob["Object storage<br/>company documents"]
    end

    subgraph External
        Firebase["Firebase Auth"]
        LLM["LLM APIs<br/>OpenRouter / Gemini"]
    end

    React --> Nginx --> FastAPI
    FastAPI --> Clustering & ArticleGen & DocProc & RQ
    FastAPI --> Redis
    FastAPI --> Firebase
    Clustering & ArticleGen & DocProc --> MySQL
    RQ --> MySQL
    RQ --> Redis
    DocProc --> Chroma
    DocProc --> Blob
    Clustering & ArticleGen & DocProc --> LLM
```

---

## Ticket Processing Workflow

```mermaid
flowchart LR
    subgraph Ingestion
        CSV[CSV upload] --> Q1[RQ job queue]
        API[API create] --> Q1
    end

    subgraph "Stage 1: Clustering"
        Q1 --> Batch[Batch processor]
        Batch --> Intent[LLM intent matcher]
        Intent --> D{Match or create?}
        D -->|Match| Reuse[Reuse intent + category]
        D -->|Create| New[Create intent + L1/L2/L3 categories]
    end

    subgraph "Stage 2: Article generation"
        Reuse --> Q2[Article queue]
        New --> Q2
        Q2 --> Exists{Article exists?}
        Exists -->|No| Gen[LangGraph workflow]
        Exists -->|Yes| Skip[Skip]
        Gen --> Review[Review: pending]
    end

    subgraph "Stage 3: RAG enhancement"
        Review --> Approved{Approved?}
        Approved -->|Yes| Index[Embed + index in ChromaDB]
        Approved -->|No| Regen[Regenerate article]
        Regen --> Review
    end

    Index --> Done[Available for ticket resolution]
```

---

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Backend** | Python, FastAPI, Uvicorn, Gunicorn, Pydantic, SQLAlchemy (async), Alembic, MySQL 8, Redis 7, RQ |
| **AI / RAG** | LangChain, LangGraph, ChromaDB, PDFPlumber, Google Gemini, OpenRouter |
| **Frontend** | React 19, TypeScript, Vite, React Router, Tailwind CSS, Radix UI, Lucide, React Markdown |
| **Auth** | Firebase |
| **Cloud SDKs** | Azure SDK (Blob Storage, Key Vault), Boto3 |
| **Infrastructure** | Docker, Docker Compose, Nginx, Terraform, Ansible |
| **Testing / Quality** | Pytest, pytest-asyncio, Playwright, k6, Ruff, Bandit, ESLint, Prettier, pre-commit |
| **Observability** | Prometheus FastAPI Instrumentator |

---

## Getting Started

### Prerequisites

- Python 3.8+ (3.11 recommended)
- Node.js 18+ and npm
- Docker and Docker Compose
- Terraform and Ansible (production only)
- An AWS or Azure account (production only)

### 1. Configure environment variables

**Backend** — create `backend/env_config/synced/.env.dev`:

```bash
ENVIRONMENT="dev"
REDIS_URL="redis://redis:6379"

MYSQL_USER="root"
MYSQL_PASSWORD="<your-password>"
MYSQL_HOST="database"
MYSQL_PORT=3306
MYSQL_DATABASE="ai_ticket_platform"
MYSQL_SYNC_DRIVER="mysql+pymysql"
MYSQL_ASYNC_DRIVER="mysql+aiomysql"

CLOUD_PROVIDER="aws"
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_MAIN_REGION="us-east-1"
S3_MAIN_BUCKET_NAME=          # Terraform output

GEMINI_API_KEY=
GEMINI_MODEL="gemini-2.5-flash"

CHROMA_HOST="chromadb"
CHROMA_PORT=8000
CHROMA_COLLECTION_NAME="company-docs"

SLACK_WEBHOOK_URL=
GF_SECURITY_ADMIN_PASSWORD=<your-password>
```

**Frontend** — create `frontend/app/env_config/synced/.env.dev`:

```bash
apiKey=
authDomain=
projectId=
storageBucket=
messagingSenderId=
appId=
measurementId=
VITE_BASE_URL=http://localhost/api/
```

> Never commit `.env` files or real credentials.

### 2. Install and run

```bash
make install
export ENVIRONMENT=dev
make dev-start
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost/api |
| API docs | http://localhost/api/docs |

Stop the environment with:

```bash
make dev-stop
```

---

## Production Deployment

### Deployment architecture (Azure)

```mermaid
graph TB
    subgraph VNet["Virtual Network 10.0.0.0/16"]
        subgraph Public["Public subnet 10.0.1.0/24"]
            VM["Application VM<br/>Docker Compose"]
        end
        subgraph Private["Private subnet 10.0.2.0/24"]
            MySQL[("MySQL Flexible Server")]
        end
    end

    subgraph Containers["Containers on VM"]
        Frontend["Frontend<br/>Nginx + React build"]
        Backend["Backend<br/>FastAPI"]
        Worker["RQ worker"]
        Redis[("Redis")]
        Chroma[("ChromaDB")]
    end

    NSG["Network Security Group<br/>22 / 80 / 443"] --> VM
    KV["Key Vault<br/>DB credentials + API keys"]
    Blob["Blob Storage<br/>company documents"]
    State[("Storage account<br/>Terraform state")]

    VM --> Frontend & Backend & Worker & Redis & Chroma
    Backend --> MySQL
    Worker --> MySQL
    Backend --> Redis
    Worker --> Redis
    Worker --> Chroma
    Backend -.reads secrets.-> KV
    Worker -.uploads PDFs.-> Blob
    State -.state locking.-> VNet
```

### Steps

**1. Set credentials.** You need admin-level cloud credentials. Prefer a local credentials file over environment variables:

```ini
# ~/.aws/credentials
[default]
aws_access_key_id = <your-key-id>
aws_secret_access_key = <your-secret>
```

**2. Set environment variables.**

```bash
export ENVIRONMENT="production"   # or "staging"
export CLOUD_PROVIDER="aws"       # or "azure"
export BACKEND_VERSION="v0.0.1"
```

**3. Initialise remote Terraform state.**

```bash
cd infra
make start-remote-state           # note the bucket name it outputs
```

**4. Point Terraform at the remote state.** In `infra/terraform{CLOUD_PROVIDER}/environment/{ENVIRONMENT}/main.tf`:

```hcl
backend "s3" {
  bucket  = "<remote-state-bucket-name>"   # change
  key     = "remote-state/dev/terraform.tfstate"
  region  = "us-east-1"                    # change if needed
  encrypt = true
}
```

**5. Install and configure variables.**

```bash
make install
```

In `infra/terraform{CLOUD_PROVIDER}/environment/{ENVIRONMENT}/terraform.tfvars`:

```hcl
environment  = "production"
main_region  = "us-east-1"
db_username  = "root"
project_name = "ai_ticket_platform"
```

**6. Deploy** (from the repo root):

| Command | What it does |
|---------|--------------|
| `make deploy-start-infra` | Provision infra, build artifacts, run Ansible |
| `make deploy-start-artifacts` | Build artifacts, run Ansible |
| `make deploy-start-ansible` | Run Ansible only |
| `make deploy-stop-infra` | Tear down infrastructure |

---

## Testing

### Backend

```bash
cd backend
make test-start          # start MySQL, Redis, ChromaDB test services

make unit-test           # unit tests (71% coverage target)
make integration-test    # real services
make regression-test     # historical bugs
make smoke-test          # health checks
make load-tests          # k6 load tests

make test-stop
```

### Frontend

```bash
cd frontend/app
npm run lint
npm run format:check
npm run format           # auto-fix
```

### End-to-end

```bash
cd backend
make e2e-test            # Playwright browser tests
```

---

## CI Pipeline

Stages 3–6 run only for pull requests to `main`.

```mermaid
flowchart TB
    Push[Push to branch] --> S1["Stage 1: Lint & security<br/>Ruff format, Ruff lint, Bandit"]
    S1 -->|pass| S2["Stage 2: Unit tests<br/>508+ tests, 71% min coverage"]
    S1 -->|fail| Fail[Block merge]
    S2 -->|fail| Fail
    S2 -->|pass| PR{PR to main?}
    PR -->|no| Ok[Complete]
    PR -->|yes| S3["Stage 3: Smoke tests<br/>Docker Compose, health checks"]
    S3 -->|fail| Fail
    S3 -->|pass| S4["Stage 4: Integration tests<br/>MySQL + Redis + ChromaDB"]
    S4 -->|fail| Fail
    S4 -->|pass| S5["Stage 5: Regression tests<br/>bugs, edge cases, races"]
    S5 -->|fail| Fail
    S5 -->|pass| S6["Stage 6: E2E tests<br/>Playwright user journeys"]
    S6 -->|fail| Fail
    S6 -->|pass| Ok

    style Fail fill:#f8d7da,stroke:#c0392b,color:#000
    style Ok fill:#d4edda,stroke:#27ae60,color:#000
```

---

## Documentation

- [Business documentation](https://docs.google.com/document/d/1GDx8ERpdd2Bapt1hQfTBkYGhXiyvSLgq6holw6LnoTM/edit?usp=sharing)
- [Architecture diagrams](https://drive.google.com/drive/folders/1_ayexeN45BHkkeS20wgo95ZOYBF-JX6T?usp=drive_link)
- [Coding standards](CLAUDE.md)
- [PR approval guidelines](PRAPPROVAL.md)

---

## License

Released under the [MIT License](LICENSE).

---

Built by [singha-rohan07](https://github.com/singha-rohan07)
