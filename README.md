# AMLens

**AMLens** is an AI-assisted workspace for reviewing transaction-monitoring alerts. It combines rule-based transaction findings with an investigation workflow that gathers transaction context and AML guidance, drafts a report, and checks it before an analyst reviews it.

> **Important:** AMLens is a development/demo project, not a production-ready AML compliance system. Alerts and AI-generated reports are review aids, not findings of wrongdoing or substitutes for an investigator’s judgment.

## What it does

- Accepts transaction CSV files and validates rows against the expected schema.
- Generates review alerts for patterns such as high-value payments, repeated account pairs, and rapid movement candidates.
- Tokenizes account identifiers before they are used downstream.
- Lets analysts review alerts and account transaction history.
- Runs a LangGraph investigation workflow that analyzes transaction context, retrieves AML guidance, identifies evidence and information gaps, drafts a report, and verifies the report.
- Lets analysts record decisions and review an investigation’s audit trail.
- Supports AML guidance retrieval using Azure AI Search or a local FAISS index.

## How it works

```text
Analyst
  │
  ▼
Next.js frontend ── server-side proxy ──► FastAPI backend
                                             │
                            ┌────────────────┼─────────────────┐
                            ▼                ▼                 ▼
                       PostgreSQL      LangGraph agents   RAG service
                                                            │
                                                Azure AI Search or FAISS
```

The backend validates uploaded data, stores transactions and alerts in PostgreSQL, and calls the investigation agents. The agents gather context through the backend and guidance through the RAG service. Investigation reports are drafts that require human review.

## Repository layout

| Directory | Purpose |
|---|---|
| `frontend/` | Next.js analyst workspace |
| `backend/` | FastAPI API, CSV ingestion, alert generation, PostgreSQL models, and migrations |
| `agents/` | LangGraph investigation workflow and supporting services; runs with the backend |
| `RAG/` | FastAPI AML guidance retrieval service; supports Azure AI Search and local FAISS |
| `docs/` | User, developer, deployment, and reference documentation |
| `deploy/` and `infra/` | Deployment assets and infrastructure definitions |

## Technology stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Python, FastAPI, SQLAlchemy, Alembic
- **Database:** PostgreSQL; SQLite is also used for local agent runtime and tests
- **Investigation workflow:** LangGraph
- **Guidance retrieval:** Azure AI Search or FAISS with Sentence Transformers
- **AI integrations:** Azure OpenAI; mock providers are available for local development
- **Docs:** MkDocs Material
- **Deployment:** Docker Compose and Azure deployment assets

## Run locally on Windows

The developer guide has fuller setup and configuration details in [`docs/developer-guide/getting-started/`](docs/developer-guide/getting-started/). The steps below describe a local development setup using PowerShell.

### Prerequisites

- Git
- Python 3.11 or newer
- Node.js 18 or newer
- Docker Desktop

### 1. Get the code and start PostgreSQL

```powershell
git clone https://github.com/silvrfur/AMLens.git
cd AMLens

cd backend
docker compose up -d
cd ..
```

This starts the local PostgreSQL database on port `5433`.

### 2. Install backend and agent dependencies

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r backend\requirements.txt -r agents\requirements.txt
```

Copy the backend settings template and set a private tokenization secret:

```powershell
Copy-Item backend\.env.example backend\.env
python -c "import secrets; print(secrets.token_hex(32))"
```

Put the generated value in `backend\.env` as `TOKEN_SECRET`. Do not commit `.env` files or share secrets publicly. The template uses mock LLM and RAG settings by default, so Azure credentials are not required for a mock-based local run.

### 3. Create the database tables

From the repository root, run:

```powershell
$env:PYTHONPATH = (Get-Location).Path
cd backend
..\.venv\Scripts\alembic upgrade head
cd ..
```

### 4. Install and configure the frontend

```powershell
cd frontend
corepack enable
pnpm install
```

Create `frontend\.env.local` with:

```env
NEXT_PUBLIC_USE_MOCKS=false
AMLENS_BACKEND_URL=http://127.0.0.1:8000
AMLENS_RAG_URL=http://127.0.0.1:8001
```

Then return to the repository root:

```powershell
cd ..
```

### 5. Start the services

Start the backend in one PowerShell window:

```powershell
$env:PYTHONPATH = (Get-Location).Path
cd backend
..\.venv\Scripts\python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Start the frontend in a second window:

```powershell
cd C:\path\to\AMLens\frontend
pnpm dev
```

Open **http://localhost:3000**.

The backend API documentation is available at **http://127.0.0.1:8000/docs**.

### Optional: use the RAG service

The backend uses mock guidance retrieval by default. To run the RAG service, install its dependencies, configure `RAG\.env` with the selected search backend’s settings, and set `USE_MOCK_RAG=false` and `RAG_SERVICE_URL=http://127.0.0.1:8001` in `backend\.env`. Then start it in another PowerShell window:

```powershell
cd C:\path\to\AMLens\RAG
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python -m uvicorn app.main:app --host 127.0.0.1 --port 8001
```

The local FAISS mode may download its embedding model the first time it runs. Azure AI Search mode requires Azure configuration.

## Sample data

Example transaction CSVs are in [`backend/examples/`](backend/examples/). Use them to try the upload flow. Uploads are limited by the backend, and the CSV must use the expected transaction columns; see [`backend/app/services/validation.py`](backend/app/services/validation.py) for validation rules.

The backend does not persist the original uploaded CSV or its ground-truth labels. Avoid uploading direct customer identifiers.

## Tests

From the repository root:

```powershell
$env:PYTHONPATH = (Get-Location).Path
.\.venv\Scripts\python -m pytest agents\tests -q

cd backend
..\.venv\Scripts\python -m pytest -q
cd ..

cd frontend
pnpm exec tsc --noEmit
cd ..
```

Backend tests that use the database require the local PostgreSQL service.

## Documentation

The documentation source is in [`docs/`](docs/index.md). To preview the documentation site:

```powershell
python -m venv .venv-docs
.\.venv-docs\Scripts\python -m pip install -r docs\requirements.txt
.\.venv-docs\Scripts\mkdocs serve
```

Open **http://127.0.0.1:8000**. Build the static documentation site with:

```powershell
.\.venv-docs\Scripts\mkdocs build
```

## Deployment

For the production-like local Docker setup and Azure deployment information, see [`DEPLOY.md`](DEPLOY.md) and the [developer deployment guide](docs/developer-guide/deployment/index.md).

## Security and responsible use

- Treat alerts and generated reports as investigation support, not automated conclusions.
- Have a qualified analyst review evidence and decisions.
- Do not upload unmasked customer identifiers or real sensitive data into an unapproved environment.
- Keep secrets in local or managed secret stores; never commit them to the repository.
