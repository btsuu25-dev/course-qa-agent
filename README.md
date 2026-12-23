# Course Q&A Agent

**An AI course assistant that answers from a class's own materials — with citations, not guesses.**

Students ask questions inside their class workspace and get streamed answers grounded in
the materials their trainer approved, with a citation to the exact chapter and page.
Trainers and teaching assistants curate the corpus, generate and grade quizzes, run
attendance, and see where a class is struggling. Admins onboard accounts and watch the
system.

| | |
|---|---|
| **Live frontend** | <https://learnhub.id.vn> *(Vercel landing & UI; AWS ECS backend is currently offline — run via Docker below for full-stack demo)* |
| **Frontend** | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 |
| **Backend** | Python 3.12 · FastAPI · SQLAlchemy 2 · Alembic · PostgreSQL 16 · Qdrant |
| **AI** | Google Gemini (scope decisions, query rewriting, answers) · cross-encoder reranking · optional web search |

## Features

### Student
- Class-scoped chat over approved course materials, streamed token by token, **every answer
  cited** back to the source chapter/page (with PDF highlight)
- Persisted chat history: cursor-paginated list, keyword search, save / delete / reopen
  conversations, suggested follow-up questions
- Quizzes: take, get auto-graded, review results
- Class workspace: materials, syllabus, attendance, schedule, skill profile and attainment
- Question tickets and proposals to the trainer

### Trainer / Teaching assistant
- Class workspace: materials upload → review → approve, syllabus roadmap, prerequisites,
  co-teachers
- Analytics on the teacher home: usage and satisfaction trends, skill attainment, weekly
  content-gap digest with AI-synthesized resolution suggestions
- Quiz generator, review/approve/export, Excel import
- Question bank, ticket queue, attendance, holiday/leave calendar, absence handover
- Student analytics and attendance reports

### Admin
- Accounts onboarding: single create and bulk Excel import, queued credential emails
  (Gmail SMTP with rate limiting)
- Courses, classes, holidays, skill taxonomy, reports
- LLM / email configuration and Gemini API-key pool
- System health monitoring (database, Qdrant, LLM) and email queue status

### How answers stay grounded
- **Class-scoped retrieval**: a scope gate decides whether a question belongs to the class
  before retrieving, so a generic chatbot cannot answer from outside the approved corpus
- **Context-aware rewriting**: follow-up questions are rewritten into standalone queries
  within a bounded token budget, with fallbacks when the model degrades
- **Hybrid retrieval**: Qdrant vector search over approved chunks + cross-encoder reranking
  (`cross-encoder/mmarco-mMiniLMv2-L12-H384-v1`)
- **Citations or it didn't happen**: an answer only ships with the source it came from
- **Consent-gated web search** (SerpAPI / Tavily) with relevance filtering for questions
  outside the course, and bounded LLM retries with backoff for provider failures

## Architecture

```mermaid
flowchart LR
  subgraph FE["frontend/ — Next.js 16 App Router"]
    UI["Student · Trainer · Admin workspaces"]
  end

  subgraph BE["backend/ — FastAPI modular monolith"]
    API["REST + SSE chat"]
    AUTH["Auth & RBAC"]
    RAG["Chat / RAG orchestration"]
    ING["Document ingestion"]
    QUIZ["Quiz engine"]
    OPS["Analytics · Tickets · Attendance"]
  end

  PG[("PostgreSQL 16<br/>+ Alembic")]
  QD[("Qdrant<br/>vector store")]
  GEM["Google Gemini"]
  WEB["Web search<br/>SerpAPI / Tavily"]
  SMTP["Gmail SMTP"]

  UI -->|JWT| API
  API --> AUTH & RAG & ING & QUIZ & OPS
  AUTH --> PG
  RAG --> QD & GEM & WEB & PG
  ING --> GEM & QD & PG
  QUIZ --> GEM & PG
  OPS --> PG & SMTP
```

The backend is a layered **modular monolith** (`app/routers/` → `app/services/` → `app/models/`)
with one module per epic; the frontend is a route-grouped App Router app under
`frontend/app/(shell)/` with shared primitives in `frontend/components/ui/` and feature
widgets in `frontend/features/<module>/`.

## Repository layout

```
course-qa-agent/
├── frontend/          # Next.js 16 + React 19 + TypeScript web app (was course-qa-agent-fe)
│   ├── app/           # routes: (shell) role workspaces, login, landing
│   ├── components/    # shared UI primitives, AppShell, nav config, auth guard
│   ├── features/      # feature modules: chat, citations, history, quizzes, tickets, ...
│   ├── lib/           # API client and helpers
│   └── docs/design/   # UI design specs (AI-xxx)
├── backend/           # FastAPI backend (was course-qa-agent-be)
│   ├── app/           # routers, services, schemas, models, config, core
│   ├── alembic/       # database migrations
│   ├── tests/         # pytest suite
│   ├── docs/design/   # API design specs (AI-xxx)
│   └── eval/          # retrieval evaluation assets
├── docker-compose.yml # full stack: frontend + backend + PostgreSQL + Qdrant + pgAdmin
└── README.md
```

Each package keeps its own detailed README:
[`frontend/README.md`](frontend/README.md) · [`backend/README.md`](backend/README.md).
Both repositories preserve their full commit history — `frontend/` and `backend/` were
imported from the previously split repositories (`course-qa-agent-fe`,
`course-qa-agent-be`) with `git-filter-repo`.

## Getting started

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — for the one-command stack
- Or for local development: Node.js 20+, Python 3.12+ with [uv](https://docs.astral.sh/uv/)

### Option A — Docker (whole stack)

```bash
# 1. Environment files (never commit real keys)
cp frontend/.env.example frontend/.env.local
cp backend/.env.example backend/.env      # add your GEMINI_API_KEY

# 2. Build and start everything
docker compose up -d --build

# 3. (optional) create demo accounts and the TEST101 sample class
docker compose exec backend python -m app.core.seed --dev
```

| Service | URL / port | Notes |
|---|---|---|
| Frontend | <http://localhost:3000> | Next.js standalone container |
| Backend API | <http://localhost:8000> | Swagger UI at `/docs`, health at `/health` |
| PostgreSQL 16 | `localhost:5432` | user `qa` / password `qa` / db `course_qa` |
| Qdrant | <http://localhost:6333> | REST `6333`, gRPC `6334` |
| pgAdmin | <http://localhost:5050> | `admin@local.dev` / `admin` |

> **Port rule** — local processes and containers use the same ports: run either the Docker
> stack **or** local dev servers, never both at once. Stop with `docker compose down`
> (add `-v` only to wipe data).

Demo accounts after seeding: `admin@academic.edu.vn` / `Admin@123`,
`teacher@academic.edu.vn` / `Teacher@123`, `student@academic.edu.vn` / `Student@123`.

### Option B — Local dev

```bash
# 1. Environment files (from repo root)
cp frontend/.env.example frontend/.env.local
cp backend/.env.example backend/.env      # add your GEMINI_API_KEY

# 2. Frontend (http://localhost:3000)
cd frontend && npm ci && npm run dev

# 3. Backend (http://localhost:8000) — see backend/README.md for full details
cd backend && uv sync
docker compose up -d postgres qdrant      # starts Postgres & Qdrant from backend/docker-compose.yml
uv run alembic upgrade head
uv run python -m app.core.seed --dev
uv run uvicorn app.main:app --reload --port 8000
```

### Configuration

| Package | File | Key variables |
|---|---|---|
| `frontend/` | `.env.local` | `NEXT_PUBLIC_API_URL` (default `http://localhost:8000`, baked in at build time) |
| `backend/` | `.env` | `DATABASE_URL`, `QDRANT_URL`, `GEMINI_API_KEY`, `JWT_SECRET`, `CORS_ORIGINS`, `SMTP_*`, `RERANKER_*`, token/retry budgets, ... |

Full variable reference and production notes: [`backend/README.md`](backend/README.md) and
[`frontend/README.md`](frontend/README.md).

## Testing & quality

```bash
# Frontend
cd frontend
npm run lint
npm test
npm run build

# Backend
cd backend
uv run pytest -q
uv run ruff check .
```

## Deployment

| Part | Platform | Status & Details |
|---|---|---|
| Frontend | Vercel | <https://learnhub.id.vn> · live landing & UI, manual deploys (`npx vercel`) |
| Backend | AWS ECS Fargate | Previously served at `api.learnhub.id.vn` *(currently spun down to save cloud costs)* · image built by CodeBuild → ECR |

Production env lives in the Vercel project (frontend) and the ECS task definition
(backend) — never in this repo.

## Documentation

- Frontend guide and UI foundation: [`frontend/README.md`](frontend/README.md)
- Backend guide and configuration: [`backend/README.md`](backend/README.md)
- Design specs per ticket (`AI-xxx`): [`frontend/docs/design/`](frontend/docs/design) and
  [`backend/docs/design/`](backend/docs/design)

## My Role & Key Contributions

Built collaboratively as a team project at **FPT Software Academy — HCM26 CPL AI 03, Group 01**,
delivered iteratively through Jira epic tickets (`AI-xxx`) documented in the design specs above.
Across both frontend and backend (API contracts, SQLAlchemy/Alembic migrations, FastAPI
services/routers, Next.js UI, and automated tests), my primary contributions include:

- **Student Chat Interface & Streaming**: Implemented the initial student chat interface with SSE
  token streaming and redesigned the 3-column chat layout.
- **Chat History Lifecycle (`AI-95`, `AI-97`, `AI-99`, `AI-101`, `AI-185`)**: Delivered full-stack
  session persistence, conversation reopening with `session_id` stream wiring, accessible delete
  confirmation with active session reset, full-text history search, and cursor-based pagination.
- **Class Attendance & Schedule Generation (`AI-136`)**: Built per-session attendance APIs, schedule
  generation, idempotent Alembic migration fixes, teacher attendance tab & session sheet, and
  student attendance workspace with class filtering.
- **Teacher Absence & Ticket Handover (`AI-158`)**: Implemented backend and frontend handover
  workflows for absent teachers, admin ticket queue navigation, and owner-scoped trainer inbox
  filtering.
- **Teacher Analytics (`AI-214`)**: Implemented backend analytics aggregation queries, benchmark
  evaluation scripts, and the teacher home analytics card UI.
- **Skills on Syllabus (`AI-209`)**: Exposed skill descriptions in the class skill payload and
  displayed course-delivered skills on the student syllabus view.
