<div align="center">

<img src="docs/assets/hero-banner.png" alt="Course Q&A Agent — Grounded AI Assistant with Verified Source Citations" width="100%" />

<p>
  <strong>An AI course assistant that answers from approved class materials — with verified source citations, not guesses.</strong>
</p>

<p>
  <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-16-1F3A5F?style=flat-square&labelColor=0F172A&logo=nextdotjs&logoColor=white" alt="Next.js 16" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-1F3A5F?style=flat-square&labelColor=0F172A&logo=react&logoColor=61DAFB" alt="React 19" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5-1F3A5F?style=flat-square&labelColor=0F172A&logo=typescript&logoColor=3178C6" alt="TypeScript 5" /></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-0.142-1F3A5F?style=flat-square&labelColor=0F172A&logo=fastapi&logoColor=009688" alt="FastAPI" /></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.12-1F3A5F?style=flat-square&labelColor=0F172A&logo=python&logoColor=3776AB" alt="Python 3.12" /></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-16-1F3A5F?style=flat-square&labelColor=0F172A&logo=postgresql&logoColor=4169E1" alt="PostgreSQL 16" /></a>
  <a href="https://qdrant.tech/"><img src="https://img.shields.io/badge/Qdrant-Vector%20DB-1F3A5F?style=flat-square&labelColor=0F172A&logo=qdrant&logoColor=DC244C" alt="Qdrant" /></a>
  <a href="https://ai.google.dev/"><img src="https://img.shields.io/badge/Google-Gemini-1F3A5F?style=flat-square&labelColor=0F172A&logo=googlegemini&logoColor=8E75B2" alt="Google Gemini" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-Compose-1F3A5F?style=flat-square&labelColor=0F172A&logo=docker&logoColor=2496ED" alt="Docker Compose" /></a>
</p>

<p>
  <a href="https://learnhub.id.vn"><strong>Live UI Showcase</strong></a>
  &nbsp;·&nbsp;
  <a href="#engineering-highlights">Highlights</a>
  &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a>
  &nbsp;·&nbsp;
  <a href="#getting-started">Quick Start</a>
  &nbsp;·&nbsp;
  <a href="#contributions">Contributions</a>
</p>

</div>

---

Students ask questions inside their class workspace and receive streamed responses grounded
strictly in trainer-approved materials, linked back to the exact document, chapter, and page.
Trainers curate materials, generate skill-mapped quizzes, track attendance, and identify
content gaps; admins manage onboarding, LLM configuration, and system health.

## Engineering Highlights

- **Measured Retrieval Quality:** Benchmarked with `eval/retrieval/run_eval.py` (`chunk_size=800`, `threshold=0.45`) achieving **100% Hit@3**, **1.000 MRR**, and **100% out-of-scope rejection** via cross-encoder reranking (`cross-encoder/mmarco-mMiniLMv2-L12-H384-v1`).
- **Strict Source Grounding:** Hard `class_id` tenant filtering in Qdrant, pre-retrieval scope gating, and page/slide citation extraction with inline PDF excerpt highlighting.
- **Full-Stack Modular Monolith:** Layered FastAPI backend backed by **81 Alembic migrations**, role-based access control (`student`, `trainer`, `admin`), and automated `pytest` + `Vitest` test suites.

## Features

### Student
- Class-scoped chat over approved course materials, streamed token by token, with **every
  course answer cited** back to the source chapter/page (with PDF highlight)
- Persisted chat history: cursor-paginated list, keyword search, save / delete / reopen
  conversations, and suggested follow-up questions
- Timed quizzes with autosave, auto-grading, and detailed result review
- Class workspace: materials, syllabus skills, attendance, weekly/monthly schedule, and skill profile
- Question tickets and escalation threads to the trainer

### Trainer / Teaching Assistant
- Class workspace: materials upload → review → approve, syllabus roadmap, prerequisites,
  and co-teachers
- Teacher home analytics: usage and satisfaction trends, skill attainment, and weekly
  content-gap digest with AI-synthesized resolution suggestions
- Blueprint-based quiz generator, question bank, review/approve/export, and Excel import
- Ticket queue, per-session attendance, holiday/leave calendar, and absence handover

### Admin
- Accounts onboarding: single creation and bulk Excel import with rate-limited credential emails
  (Gmail SMTP)
- Courses, classes, holidays, global skill taxonomy, and operational reports
- LLM / email configuration, Gemini API-key pool with model cooldown rotation, and system health monitoring

### How Answers Stay Grounded
- **Class-scoped retrieval:** A scope gate validates whether a query belongs to the class before
  retrieval, blocking generic off-topic answers from leaking into course chat.
- **Context-aware rewriting:** Follow-up questions are rewritten into standalone queries within
  a bounded token budget, with deterministic fallbacks on provider degradation.
- **Hybrid retrieval:** Qdrant vector search over approved chunks followed by cross-encoder
  reranking (`cross-encoder/mmarco-mMiniLMv2-L12-H384-v1`).
- **Strict source grounding:** Course answers ship only with verified source documents and
  page/slide references.
- **Consent-gated web search:** Optional SerpAPI / Tavily lookup with relevance filtering when
  course materials lack coverage, plus bounded LLM retries with exponential backoff.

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

The backend is structured as a layered **modular monolith** (`app/routers/` → `app/services/` → `app/models/`)
organized by domain module; the frontend uses Next.js App Router route groups under
`frontend/app/(shell)/` with shared primitives in `frontend/components/ui/` and domain modules
in `frontend/features/<module>/`.

## Repository Layout

```
course-qa-agent/
├── frontend/          # Next.js 16 + React 19 + TypeScript web application
│   ├── app/           # App Router routes: (shell) role workspaces, login, landing
│   ├── components/    # Shared UI primitives, AppShell, navigation & auth guard
│   ├── features/      # Domain modules: chat, citations, history, quizzes, tickets, ...
│   ├── lib/           # API client and shared utilities
│   └── docs/design/   # UI design specifications
├── backend/           # FastAPI modular monolith
│   ├── app/           # Routers, services, schemas, SQLAlchemy models, config
│   ├── alembic/       # Database migrations (PostgreSQL)
│   ├── tests/         # Pytest test suite
│   ├── docs/design/   # API and architecture design specifications
│   └── eval/          # Retrieval evaluation harness and benchmark datasets
├── docs/assets/       # Repository visual assets
├── docker-compose.yml # Full local stack: frontend + backend + PostgreSQL + Qdrant + pgAdmin
└── README.md
```

Package-level guides: [`frontend/README.md`](frontend/README.md) · [`backend/README.md`](backend/README.md).

## Getting Started

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for the one-command full stack)
- Or for local development: Node.js 20+, Python 3.12+ with [uv](https://docs.astral.sh/uv/)

### Option A — Docker (Whole Stack)

```bash
# 1. Environment files (never commit real keys)
cp frontend/.env.example frontend/.env.local
cp backend/.env.example backend/.env      # add your GEMINI_API_KEY

# 2. Build and start all services
docker compose up -d --build

# 3. (Optional) seed demo accounts and the TEST101 sample class
docker compose exec backend python -m app.core.seed --dev
```

| Service | URL / Port | Notes |
|---|---|---|
| Frontend | <http://localhost:3000> | Next.js standalone container |
| Backend API | <http://localhost:8000> | Swagger UI at `/docs`, health at `/health` |
| PostgreSQL 16 | `localhost:5432` | user `qa` / password `qa` / db `course_qa` |
| Qdrant | <http://localhost:6333> | REST `6333`, gRPC `6334` |
| pgAdmin | <http://localhost:5050> | `admin@local.dev` / `admin` |

> **Port rule:** Local processes and containers share the same ports—run either the Docker stack
> **or** local dev servers at a time. Stop with `docker compose down` (add `-v` only to reset volumes).

Demo accounts after seeding: `admin@academic.edu.vn` / `Admin@123`,
`teacher@academic.edu.vn` / `Teacher@123`, `student@academic.edu.vn` / `Student@123`.

### Option B — Local Development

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

| Package | File | Key Variables |
|---|---|---|
| `frontend/` | `.env.local` | `NEXT_PUBLIC_API_URL` (default `http://localhost:8000`, baked in at build time) |
| `backend/` | `.env` | `DATABASE_URL`, `QDRANT_URL`, `GEMINI_API_KEY`, `JWT_SECRET`, `CORS_ORIGINS`, `SMTP_*`, `RERANKER_*` |

Full variable reference: [`backend/README.md`](backend/README.md) and [`frontend/README.md`](frontend/README.md).

## Testing & Quality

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

| Component | Platform | Details |
|---|---|---|
| Frontend | Vercel | [learnhub.id.vn](https://learnhub.id.vn) · Production web app (`npx vercel`) |
| Backend | AWS ECS Fargate | Containerized FastAPI service built via AWS CodeBuild → ECR *(cloud endpoint currently scaled down; run via Docker Compose for full-stack demo)* |

Production secrets live strictly in Vercel project settings and the AWS ECS task definition—never in this repository.

## Documentation

- Frontend architecture & UI guide: [`frontend/README.md`](frontend/README.md)
- Backend setup & configuration: [`backend/README.md`](backend/README.md)
- System & feature design specifications: [`frontend/docs/design/`](frontend/docs/design) and [`backend/docs/design/`](backend/docs/design)

<a id="contributions"></a>

## My Key Contributions (Bùi Trọng Sửu)

Delivered end-to-end features across the Next.js frontend, FastAPI backend, PostgreSQL/Alembic schema, and automated tests:

- **Real-Time Q&A Chat & History Lifecycle:** Built the initial student chat workspace with SSE token streaming, 3-column layout, conversation persistence and reopening, accessible session deletion, full-text history search, and cursor-based pagination.
- **Class Attendance & Schedule Automation:** Implemented per-session attendance APIs, schedule generation, idempotent Alembic migration fixes, teacher session sheets, and the student attendance workspace.
- **Teacher Absence & Ticket Handover:** Built cross-stack absence handover workflows, admin ticket-queue navigation, and owner-scoped trainer inbox filtering.
- **Teacher Analytics & Syllabus Skills:** Implemented backend analytics aggregation queries, benchmark evaluation scripts, the teacher-home analytics dashboard, and course skill mapping on the student syllabus.

## Engineering Team

Built collaboratively by a 7-engineer team (`HCM26_CPL_AI_03`, Group 01 — FPT Software Academy):

| Engineer | Core Focus |
|---|---|
| **Bùi Trọng Sửu** | Chat streaming & history lifecycle, class attendance, absence handover, teacher analytics, syllabus skills |
| **Nguyễn Chí Trung** | UI foundation, quiz review/export & quality checks, web relevance filtering, Vercel & AWS ECS deployment |
| **Lê Văn An** | Structure-aware document chunking, LLM key rotation & scope gate, answer feedback, holiday & leave calendars |
| **Hoàng Nghĩa Hào** | Citation & PDF excerpt viewer, content gap analytics, Dreyfus skill rubrics, question bank & quiz blueprint |
| **Nguyễn Duy Vũ** | Helpdesk ticket threads & lifecycle, quiz auto-grading & statistics, follow-up rewriting, unified error handling |
| **Phạm Doãn Đông** | Class-scoped RAG & web search isolation, student skill profile & badges, quiz Excel import, syllabus unit materials |
| **Vũ Tuấn Khang** | Retrieval & reranker evaluation, LLM retry policy, weekly content-gap digest, timed quiz autosave, student schedules |
