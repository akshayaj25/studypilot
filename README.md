# StudyPilot — PDF Learning Assistant

StudyPilot turns academic PDFs and documents into subject workspaces, syllabus coverage reports, guided lessons, question-bank practice and progress analytics.

## Stack

- React 19, TypeScript, Vite, TanStack Router/Start
- Tailwind CSS 4, shadcn/ui primitives, Lucide icons
- Supabase authentication, PostgreSQL, storage and RLS
- FastAPI document processing with PDF, DOCX, PPTX and TXT extraction
- Configurable AI provider with a clearly labelled demo/manual mode

## Run the frontend

```bash
npm install
cp .env.example .env
npm run dev
```

The demo workspace runs without Supabase credentials. Supabase authentication and persistence are enabled when `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` are provided.

## Run the backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy ..\.env.example .env
uvicorn app.main:app --reload --port 8000
```

Open `http://localhost:8000/docs` for the API documentation.

## Environment

Copy `.env.example` to `.env`. Browser-safe values use `VITE_`. Supabase service-role keys, AI keys and provider URLs belong only in the backend environment.

`AI_PROVIDER=demo` performs real text/OCR extraction but deliberately does not claim AI analysis. Set `AI_PROVIDER`, `AI_API_KEY`, `AI_BASE_URL` and `AI_MODEL` to enable a configured provider.

## Workflows

- Dashboard: subject overview, continue-learning card and progress summary
- Documents: multi-file validation, drag-and-drop, search, status and subject association
- Subjects: create, edit, delete, search and subject detail workspaces
- Syllabus: upload official syllabus, compare against material and show COMPLETE/PARTIAL/MISSING/NEEDS VERIFICATION evidence
- Learning Studio: one-part-at-a-time lessons, command system, mode switching and understanding checks
- Question Bank: extracted/generated practice with model answers and an examination-safety notice
- Progress: subject analytics, quiz activity and pending work
- Settings: profile, mode and appearance preferences

## Database

The existing Lovable-managed Supabase schema and migrations in `drizzle/migrations/` cover profiles, subjects, documents, pages, analysis, modules/topics, syllabus coverage, learning progress, sessions, chat, quizzes and question-bank records with row-level security. Database changes must be made through the Lovable editor or its connected MCP, not edited by hand.

## Test

```bash
npm test
npx tsc --noEmit
npm run build
```

The current Vitest suite covers command parsing and route matching. The FastAPI service can be tested with `pytest` after adding test dependencies.

