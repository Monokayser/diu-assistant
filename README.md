<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg"><img src=".github/assets/banner-light.svg" width="100%" alt="DIU Assistant"></picture>
</p>

<p align="center">
  Ask about admissions, programs, scholarships and fees. The answer comes with an interactive dashboard when a table or calculator explains it better.
</p>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/project_report.pdf">Project report</a> ·
  <a href="docs/presentation.pdf">Presentation</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-1f2937?style=flat-square&labelColor=1f2937&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/React-18-1f2937?style=flat-square&labelColor=1f2937&logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/Vite-1f2937?style=flat-square&labelColor=1f2937&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Google_Gemini-1f2937?style=flat-square&labelColor=1f2937&logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/Supabase-optional-1f2937?style=flat-square&labelColor=1f2937&logo=supabase&logoColor=white" alt="Supabase optional">
</p>

![A question about GPA requirements, answered in the chat with an admission dashboard beside it](assets/preview.png)

## What it does

| Feature | Details |
|---|---|
| **Grounded answers** | Searches an index of 1,001 pages, split into 2,466 passages, built mainly from the university website in April 2026 |
| **Canvas** | Builds interactive dashboards, such as an eligibility and waiver calculator, next to the conversation |
| **Your documents** | Upload a handbook or notice and ask about it |
| **Specialist modes** | Admission, course and scholarship modes on one shared workflow |
| **Voice** | Speak a question instead of typing it |
| **History** | Conversations are saved in Supabase, or in the browser when Supabase is not set up |

The assistant can make mistakes. Confirm fees, deadlines and requirements with the university.

## How it works

```mermaid
flowchart LR
    U["Student"] --> F["React app<br>chat, canvas, voice"]
    F -->|"/api"| B["Python API"]
    B --> K["Retrieval"]
    K --> I[("University index<br>2,466 passages")]
    K --> D[("Uploaded documents")]
    K --> G["Gemini"]
    G --> A["Grounded answer"]
    G --> C["Canvas dashboard"]
    A --> F
    C --> F
```

## Quick start

You need Node.js, Python 3 and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
npm install
npm --prefix frontend install
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and `frontend/.env.example` to `frontend/.env`, add your key as `GEMINI_API_KEY`, then:

```bash
npm run dev
```

The app opens at http://localhost:5173 and the API at http://127.0.0.1:8765. The microphone needs `localhost` or HTTPS.

<details>
<summary><b>All environment variables</b></summary>

Root `.env`:

```bash
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_API_KEYS=
GEMINI_MODEL=gemini-3-flash-preview
GEMINI_FALLBACK_MODELS=
GEMINI_TRANSCRIBE_MODEL=gemini-3-flash-preview
GEMINI_TRANSCRIBE_FALLBACK_MODELS=
GEMINI_ENABLE_SEARCH=true
GEMINI_MAX_RETRY_AFTER_SECONDS=0
GEMINI_MAX_OUTPUT_TOKENS=32768
GEMINI_TRANSCRIBE_MAX_OUTPUT_TOKENS=160
GEMINI_CONTEXT_CHARS=0
GEMINI_TIMEOUT_SECONDS=60
GEMINI_TRANSCRIBE_TIMEOUT_SECONDS=15
ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173,http://localhost:5174,http://127.0.0.1:5174
MAX_JSON_BODY_BYTES=146800640
DIU_SITE_MAX_PAGES=1000
APP_TITLE=DIU Assistant
APP_TAGLINE=Gemini-powered DIU assistant for admissions, programs, scholarships, fees, and university documents.
API_HOST=127.0.0.1
API_PORT=8765
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
SUPABASE_ANON_KEY=your_anon_key_here
SUPABASE_SESSION_ID=default
SUPABASE_DOCUMENT_TABLE=document_chunks
SUPABASE_MATCH_RPC=match_document_chunks
```

`frontend/.env`:

```bash
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key_here
VITE_API_URL=
```

Leave `VITE_API_URL` blank for local development so the frontend talks to the local Python API at `http://127.0.0.1:8765`.

</details>

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Runs the app and the API together |
| `npm run dev:api`, `npm run dev:frontend` | Runs one of them |
| `npm run build` | Builds the frontend |
| `npm test` | Runs all tests |
| `npm run test:backend`, `npm run test:frontend` | Runs one test suite |
| `npm run refresh:knowledge` | Rebuilds the university index |

## Project structure

```text
app/          API entry point, plus a Streamlit version
src/          Retrieval, prompting and API logic
  api/        HTTP server, handlers and errors
  apps/       Canvas, chat and document features
  core/       Gemini client, knowledge search, settings, logging
frontend/     React app: chat, canvas, layout and voice
data/         Source data and the processed university index
docs/         Architecture, deployment, report and presentation
notebooks/    Experiments
scripts/      Index refresh, reports, deployment and log review
tests/        Backend tests
```

Uploaded text, canvas files and logs are written to `tmp/` while the app runs. Git ignores them and you can delete them safely.

## Course context

Built for the Group 1 "University Knowledge Assistant" track. It covers the three projects in the course handbook: a campus FAQ chatbot, a retrieval-based assistant and an agentic assistant.

## Documentation

- [Architecture](docs/architecture.md)
- [Deployment](docs/deployment.md)
- [Observability](docs/observability.md)
- [Submission checklist](docs/submission_checklist.md)
