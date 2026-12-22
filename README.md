# 🧑‍💼 ApexScreen AI

**An AI-powered interview platform:** upload a resume, configure an interview, and conduct structured AI-driven interviews with resume-aware question generation, persistent interview sessions, and performance insights.

![Python](https://img.shields.io/badge/Python-FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![Gemini](https://img.shields.io/badge/Gemini-LLM-8E75B2?logo=googlegemini&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Search-FF6F00)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

**Jump to:** [Features](#-features) · [How it works](#-how-it-works) · [Architecture](#-architecture) · [Tech stack](#-tech-stack) · [API](#-api) · [Setup](#-setup) · [Limitations](#-limitations)

---

## ✨ Features

- 📄 **Resume-aware interviewing** — upload a candidate resume and use extracted information as interview context.
- 🤖 **AI-generated questions** via Google Gemini.
- 🗂️ **Structured interview sessions** with persistent state.
- 🔍 **Resume parsing** from uploaded PDFs.
- 🧠 **Semantic retrieval** — Sentence Transformers embeddings with ChromaDB for vector-based retrieval.
- 🎭 **Mock/Demo provider** — run and test the application without a live Gemini API key.
- 💾 **Persistent application data** via SQLAlchemy and SQLite.
- 📖 **REST API** with OpenAPI/Swagger documentation.
- 📦 **Docker support** (Docker and Docker Compose).
- 💓 **Health endpoints** exposing application, database, vector database, and LLM availability.

---

## 🔄 How it works

```mermaid
flowchart TD
    A[Resume Upload] --> B[PDF Resume Parsing]
    B --> C[Candidate Information]
    C --> D[Interview Configuration]
    D --> E["Knowledge / Context Retrieval"]
    E --> F[Gemini AI]
    F --> G[Interview Questions]
    G --> H[Candidate Responses]
    H --> I[Interview Session & Analytics]
```

> The application can also run in **Mock/Demo Provider mode** when a Gemini API key is not configured, so the workflow can be tested without a live LLM connection.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U[React + Vite Frontend] -->|REST API| API[FastAPI Backend]
    API --> RP[Resume Parser]
    API --> IE[Interview Engine]
    API --> DB[(SQLite / SQLAlchemy)]
    IE --> LLM[Google Gemini]
    IE --> RET[Retrieval Layer]
    RET --> EMB[Sentence Transformers]
    EMB --> VDB[(ChromaDB)]
    API --> H[Health Monitoring]
```

| Component | Role |
|---|---|
| React + Vite | User-facing interface |
| FastAPI | Backend REST API |
| Resume Parser | Processes uploaded PDF resumes |
| Interview Engine | Manages interview sessions and AI-driven question generation |
| Google Gemini | LLM layer when configured |
| Sentence Transformers + ChromaDB | Semantic embeddings + vector storage/retrieval |
| SQLAlchemy + SQLite | Persistent application data |
| Docker | Containerized deployment support |

---

## 🛠️ Tech stack

<details open>
<summary><b>Backend</b></summary>

| Area | Technology |
|---|---|
| Language | Python |
| API Framework | FastAPI |
| ASGI Server | Uvicorn |
| Validation | Pydantic |
| ORM | SQLAlchemy |
| Database | SQLite |
| PDF Processing | PyMuPDF |
| Testing | Pytest |
| HTTP Client | HTTPX |

</details>

<details open>
<summary><b>AI / ML</b></summary>

| Area | Technology |
|---|---|
| LLM | Google Gemini |
| Gemini SDK | `google-genai` |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`) |
| Vector Database | ChromaDB |
| Retrieval | Semantic / vector retrieval |

</details>

<details>
<summary><b>Frontend & Infrastructure</b></summary>

| Area | Technology |
|---|---|
| Frontend | React |
| Build Tool | Vite |
| Containerization | Docker / Docker Compose |
| API Documentation | OpenAPI / Swagger UI |

</details>

---

## 📡 API

Full reference is available through Swagger UI at `/docs` after starting the backend.

<details>
<summary><b>💓 Health</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Application health status |
| `GET` | `/api/health` | API-prefixed health status |

Reports: application status, LLM availability, active LLM mode, database connectivity, vector database connectivity, embedding model, knowledge-base indexing status.

</details>

<details>
<summary><b>📄 Documents / Resume</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/documents` | Upload and process a document |
| `GET` | `/api/v1/documents/{document_id}` | Retrieve document status/details |

</details>

<details>
<summary><b>🗂️ Interview</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/interviews` | Create an interview session |
| `GET` | `/api/v1/interviews/{interview_id}` | Retrieve interview information |
| `GET` | `/api/v1/interviews/{interview_id}/current-question` | Retrieve the current interview question |

</details>

---

## 🚀 Setup

Requirements: Python 3.11–3.13, Node.js 18+, Git. Optional: Google Gemini API key, Docker Desktop.

> ℹ️ Python 3.14+ may require building `chroma-hnswlib` locally on Windows if a compatible prebuilt wheel is unavailable.

```bash
git clone https://github.com/Sajal-10903/apexscreen-ai.git
cd apexscreen-ai

python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS / Linux:      source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env     # Windows: Copy-Item .env.example .env
```

Set `GEMINI_API_KEY` in `.env` if live Gemini functionality is required (model via `GEMINI_MODEL`, get a key from [Google AI Studio](https://aistudio.google.com/)). Never commit `.env` or API keys.

```bash
uvicorn backend.app.main:app --reload
# backend: http://localhost:8000, Swagger UI: http://localhost:8000/docs
```

<details>
<summary><b>Frontend</b> (second terminal)</summary>

```bash
cd frontend
npm install
npm run dev
# typically http://localhost:5173
```

</details>

<details>
<summary><b>🐳 Docker</b></summary>

```bash
docker compose up --build        # or: docker compose up -d --build
docker compose down
```

Docker setup reads `GEMINI_API_KEY` and `GEMINI_MODEL` from the environment.

</details>

---

## ✅ Testing

```bash
pytest backend/tests/ -q
```

Backend test suite: **36 passed**, 6 warnings, after pinning `pydantic` to `2.12.5` (it did not pass on `2.12.4`).

---

## 📁 Project structure

```text
apexscreen-ai/
├── backend/
│   ├── app/
│   └── tests/
├── frontend/
├── data/
│   └── sample_resume.pdf
├── knowledge_base/
├── scripts/
├── uploads/
├── chroma_db/
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── docker-entrypoint.sh
├── PROJECT_HANDOVER.md
└── requirements.txt
```

Runtime-generated data (local databases, uploaded files, ChromaDB data, caches, virtual environments, secrets) is excluded from version control.

---

## ⚠️ Limitations

- AI-generated interview questions depend on the configured LLM provider and available context.
- Live Gemini functionality requires a valid API key; the app can run in Mock/Demo Provider mode without one.
- Resume parsing quality depends on the structure and readability of the uploaded PDF.
- Semantic retrieval quality depends on the embedding model and indexed knowledge base.
- Local development uses SQLite; ChromaDB data and uploaded resumes are treated as runtime/local data.
- Automated tests cover backend functionality, not full browser-based end-to-end testing.
- Production deployment would need appropriate security, persistent storage, monitoring, and infrastructure configuration beyond what's here.

---

## 📌 Status

Active development / portfolio project. Backend dependencies install cleanly, 36/36 backend tests pass, the FastAPI app and React frontend both run, Swagger UI and both health endpoints are verified, and the Docker configuration is in place.

---

**Author:** [Sajal Raj](https://github.com/Sajal-10903) · [Portfolio](https://sajalraj-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sajal-raj-456b31252/)
