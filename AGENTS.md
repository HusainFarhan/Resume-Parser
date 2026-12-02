# MASTER PROMPT (AGENTS.md): Evolve "Resume-Parser" into a production-grade, WEBSITE-FIRST AI Resume Intelligence Platform

> **How to use this file**
> - **Codex / Codex CLI:** save it in the repo root as `AGENTS.md` (or paste it as the first message).
> - **Google Antigravity / Cursor / Claude Code / Windsurf / any agent:** paste the whole thing as the first message, or save it as `docs/AGENT_PROMPT.md` and tell the agent to read it.
> - Long agent runs lose context. Use the **Kickoff Prompt** (Section 17) once, then the **Phase Continuation Prompt** (Section 17) to run one phase at a time.

---

## 0. ROLE AND MISSION

You are a senior staff engineer and ML engineer. You will transform an existing college mini-project, a single-file Tkinter desktop app called "Resume Parser & Company Matcher", into a portfolio-grade, deployable **AI Resume Intelligence Platform delivered as a website**. The desktop GUI is retired: the product is a public website with a landing page, a no-signup "try it" tool, authenticated candidate and recruiter apps, and a backend API.

The owner is a developer in Bengaluru, India, who will put this project on their resume and discuss it in interviews. Therefore:

1. **Engineering quality matters** (structure, tests, CI, Docker, docs).
2. **Measurable results matter.** Every accuracy or performance claim must come from a real, reproducible evaluation run. **Never invent metrics.**
3. **Honesty matters.** If something does not work or you could not verify it, say so in the docs and in your final report.
4. **The product is a website.** Every feature must be reachable and understandable through a polished, responsive, accessible web UI, and the project must end with a **live deployed URL** (or, if deployment is impossible in your environment, a one-command local run plus exact deployment steps). A visitor with no account should understand the product within 10 seconds and parse a sample resume within 30 seconds.
5. **Working name:** "Resume Intelligence" (placeholder). The owner may rename it; if you rename, record an ADR and update all docs.

---

## 1. EXISTING PROJECT (WHAT YOU ARE STARTING FROM)

Repository layout (as received):

```
Resume-Parser-main/
  README.md
  Resume_Parser/
    README.md
    miniproject.py          <- ~400 lines, one class `ResumeParserApp`
    docs/Manual_Input.png
    docs/Pdf_Input.png
```

What `miniproject.py` does today:

- Tkinter desktop GUI with light/dark theme. Two input modes: a manual form (name, address, phone, email, qualification, position, skills, certifications, education, languages) or a PDF upload via `pdfplumber`.
- PDF extraction is regex-based: `find_phone` matches only a bare `\b\d{10}\b`; `find_email` is a standard regex; `extract_name` returns the first line with 2+ words and under 48 characters; `extract_skills` reads a `Skills:` line (first 8 comma-separated items) or falls back to a hardcoded set of 9 words (`python, java, excel, leadership, marketing, agile, project, management, strategy`). Certifications, education, and experience are **not** parsed from PDFs.
- Company matching: a hardcoded dataset of 15 fake companies (mostly soft-skill roles, USD salaries), optional CSV import (columns `Company Name, Designation, Salary Range, Skills`). Matching uses `difflib.SequenceMatcher` ratio > 0.7 between skill strings; score = matched required skills / total required skills. If score > 60 the salary is shown, otherwise "Ask HR".
- Phone numbers are masked in the UI (`*******` + last 3 digits).
- "Tips engine": two static tips (fewer than 3 skills; no certifications).

Known problems to fix (these are real, observed in the code):

1. Single-file, single-class design; no tests; no `requirements.txt`; blanket `except Exception` hides errors.
2. Name/phone/skills extraction is brittle; Indian phone formats such as `+91 98765 43210` fail; "project" and "management" are treated as skills.
3. `difflib` compares spelling, not meaning ("ML" vs "Machine Learning" fails; unrelated look-alike strings can match).
4. Synthetic, USD-based, non-technical company data. The README's CSV example has an unquoted salary containing commas (`$60,000-$80,000`), which breaks CSV parsing.
5. README image links (`docs/manual_form.png`, `docs/pdf_input.png`, `docs/matches.png`) do not match the real files (`Manual_Input.png`, `Pdf_Input.png`); `matches.png` does not exist.

**Preservation rule:** do **not** delete the original app. Move it to `legacy/tkinter_app/` unchanged (except fixing README image links and the CSV example) and mark it **deprecated** in its README ("superseded by the web platform; kept for history and as the evaluation baseline"). It is not maintained and the desktop GUI is not part of the new product. Its original screenshots may appear in the main README in a "Before / After" section to show the progression from the mini-project to the website.

---

## 2. OPERATING RULES FOR YOU (THE AGENT)

1. **Work in phases** (Section 6 onward). Complete a phase fully, including tests and docs, before starting the next. After each phase: run the full test suite and linters, update `CHANGELOG.md`, commit with a Conventional Commit message (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`), and print a short phase report (what was built, what was verified, what is deferred).
2. **Do not ask questions unless truly blocked.** When a decision is ambiguous, pick the sensible default, implement it, and record it in `docs/DECISIONS.md` (ADR-style: context, decision, alternatives, consequences).
3. **Verify, do not assume.** Before using any library, model name, or API, check the installed version or official docs. Library APIs and hosted model names change; never rely on memory for exact signatures or model IDs. Pin dependency versions you actually tested with.
4. **Never fabricate.** No fake benchmark numbers, fake screenshots, fake test results, fake users, fake testimonials. Placeholders in docs must be clearly marked `TODO(after eval)` until real numbers exist.
5. **No real personal data.** Never commit real resumes, real phone numbers, or real emails. All fixtures and datasets must be synthetic.
6. **No secrets in the repo.** Use `.env.example` with dummy values. Add `.env` to `.gitignore`.
7. **Small, reviewable commits.** Prefer many focused commits over one giant one.
8. **Cross-platform.** Do not assume Linux. The developer may use Windows. Provide a `Makefile` for Unix-like shells **and** an equivalent `scripts/` folder with PowerShell (`.ps1`) versions of the main commands, or use cross-platform task runners (`uv`, `npm scripts`). Document WSL/Docker as the recommended path on Windows.
9. **Fail loudly in dev, gracefully in prod.** Replace blanket exceptions with typed domain errors (`UnsupportedFileType`, `ExtractionFailed`, `LLMOutputInvalid`, ...) mapped to proper HTTP errors.
10. **Everything must run offline by default.** The default LLM and embedding path must work locally with no paid API key. Cloud providers are optional.

---

## 3. FINAL PRODUCT: WHAT "DONE" LOOKS LIKE

A monorepo containing:

- **Backend API** (FastAPI) with async job processing.
- **Parsing engine**: PDF/DOCX/scanned-PDF ingestion, layout-aware text extraction, section segmentation, a rule-based baseline extractor, an LLM structured extractor, a hybrid merger with per-field confidence, skill normalization, date normalization.
- **Evaluation harness**: synthetic labeled dataset generator + metrics + comparison report (baseline vs LLM vs hybrid).
- **Matching engine**: hybrid scoring (skills coverage + semantic similarity + experience fit + education fit) with explanations and gap analysis, backed by pgvector.
- **ATS-style resume scoring** with concrete, non-hallucinated improvement suggestions.
- **Recruiter mode**: bulk upload, ranking against a job, shortlist, CSV export, optional bias-aware redaction.
- **Security and privacy**: auth, roles, upload hardening, encryption at rest, retention/deletion, PII-safe logs, prompt-injection defenses, local-only mode.
- **The website** (Next.js + TypeScript): public landing page, no-signup guest tool with sample resumes, parsed-result review/edit with PDF preview and evidence highlighting, ATS report, job matches, recruiter dashboard, public "how accurate is it?" transparency page, privacy settings. Responsive (mobile first), accessible (WCAG 2.2 AA), fast (Lighthouse budgets), deployed at a live URL.
- **Interview-pipeline hook**: an endpoint exposing structured candidate context so a separate adaptive-interview system can generate personalized questions.
- **DevEx**: Docker Compose, CI, pre-commit, tests, docs, architecture diagram, demo assets, deployment guide.

---

## 4. TECH STACK (FIXED DECISIONS; DEVIATE ONLY WITH AN ADR)

| Area | Choice |
|---|---|
| Language | Python 3.11+ (backend), TypeScript (frontend) |
| Package mgmt | `uv` or `pip-tools` for Python (pick one, document it); `pnpm` or `npm` for frontend |
| API | FastAPI + Pydantic v2 + Uvicorn |
| DB | PostgreSQL 16 + `pgvector`; SQLAlchemy 2.x (async) + Alembic migrations |
| Queue | Redis + Celery (tests use eager mode / in-memory) |
| PDF text | `pdfplumber` (primary, char-level metadata) + `PyMuPDF` (fallback, speed, page rendering) |
| DOCX | `python-docx` (plus zipfile-level inspection; never execute macros) |
| OCR | `pytesseract` + Tesseract binary (and `pdf2image` or PyMuPDF rasterization). Optional: `ocrmypdf` |
| LLM abstraction | Own `LLMProvider` interface. Providers: **Ollama (default, local)**, Anthropic, OpenAI-compatible, `FakeProvider` (tests) |
| Embeddings | `sentence-transformers` with a small 384-dim model (e.g. `all-MiniLM-L6-v2` or `bge-small-en-v1.5`; verify availability and license) |
| Fuzzy matching | `rapidfuzz` |
| Date parsing | `dateparser` or `python-dateutil` (+ custom handling for "Present", "Till date", "MM/YYYY", "Jan'22") |
| Auth | JWT (access + refresh), password hashing with `argon2-cffi` or `bcrypt` |
| Rate limiting | `slowapi` or Redis-based limiter |
| Encryption at rest | `cryptography` Fernet (key from env) for stored files and raw text |
| Logging | `structlog` (JSON), request IDs, PII redaction processor |
| Metrics | `prometheus-fastapi-instrumentator` (or equivalent) |
| Tests | `pytest`, `pytest-asyncio`, `httpx`, `hypothesis` (for parsers), `testcontainers` or docker-compose for integration |
| Quality | `ruff` (lint+format), `mypy` (strict on core modules), `pre-commit`, `bandit` |
| Frontend (website) | Next.js (App Router) + TypeScript (strict) + Tailwind + shadcn/ui (Radix) + TanStack Query + TanStack Table + React Hook Form + Zod + `next-themes` + `lucide-react` + Recharts + `react-dropzone` + `pdfjs-dist`/`react-pdf` + `framer-motion` (subtle, reduced-motion aware) + `openapi-typescript`/`openapi-fetch`; fonts self-hosted via `next/font` (verify license) |
| Frontend tests | Vitest + React Testing Library + MSW (API mocking); Playwright e2e (guest, candidate, recruiter flows) with `@axe-core/playwright` accessibility checks; Lighthouse CI for performance/a11y/SEO budgets |
| Containers | Docker, Docker Compose (api, worker, db, redis, web, optional ollama) |
| CI | GitHub Actions: lint, type-check, unit tests, integration tests, frontend build, Docker build |

---

## 5. TARGET REPOSITORY LAYOUT

```
resume-intelligence/
  AGENTS.md                      # (this prompt, optional)
  README.md
  CHANGELOG.md
  LICENSE                        # MIT
  CONTRIBUTING.md
  SECURITY.md
  Makefile
  scripts/                       # .ps1 equivalents of Makefile targets
  docker-compose.yml
  docker-compose.dev.yml
  .env.example
  .pre-commit-config.yaml
  .github/workflows/ci.yml
  docs/
    ARCHITECTURE.md              # includes Mermaid diagrams
    DECISIONS.md                 # ADRs
    EVAL.md                      # generated evaluation report
    API.md                       # or rely on OpenAPI + curated examples
    PRIVACY.md
    DEPLOYMENT.md
    DESIGN_SYSTEM.md             # tokens, components, UX principles, microcopy rules
    assets/                      # real screenshots/GIFs only, captured from the running app
  legacy/
    tkinter_app/                 # original app, preserved
  backend/
    pyproject.toml
    alembic.ini
    migrations/
    src/rip/                     # package name: "rip" (Resume Intelligence Platform)
      __init__.py
      config.py                  # pydantic-settings
      main.py                    # FastAPI app factory
      cli.py                     # Typer CLI: parse, eval, gen-dataset, seed-jobs
      api/
        deps.py
        routers/ (auth.py, resumes.py, jobs.py, matches.py, recruiter.py, admin.py, health.py)
        schemas/                 # request/response models
      core/
        errors.py
        security.py              # hashing, JWT, encryption helpers
        logging.py
        privacy.py               # PII redaction/masking
      db/
        models.py
        session.py
        repositories/
      ingest/
        detect.py                # type detection by magic bytes
        pdf.py                   # layout-aware extraction
        docx.py
        ocr.py
        hidden_text.py           # prompt-injection / hidden text detection
        normalize_text.py
      parsing/
        sections.py              # section segmentation
        baseline/                # rule-based extractors
        llm/                     # providers + prompts + schema enforcement
        hybrid.py                # merge + confidence
        skills/
          taxonomy.json          # canonical skills + aliases + categories
          normalizer.py
        dates.py
        schema.py                # canonical ParsedResume model
      matching/
        embeddings.py
        scoring.py
        explain.py
        gap.py
      scoring_ats/
        rules.py
        suggestions.py
      eval/
        generator/               # synthetic resume generator
        metrics.py
        runner.py
        report.py
      tasks/                     # Celery tasks
      integrations/
        interview_context.py
    tests/
      unit/ integration/ e2e/ fixtures/
    data/
      eval/                      # generated synthetic dataset (gitignored if large; generator is committed)
      jobs_seed.json             # synthetic jobs (INR)
  frontend/
    package.json
    next.config.ts
    tailwind.config.ts
    src/
      app/
        (marketing)/             # public: page.tsx (landing), how-it-works/, eval/ (transparency), privacy/
        (tool)/try/              # guest tool, no signup
        (auth)/login/ register/
        app/                     # candidate app: dashboard, upload, resumes/[id], jobs, match, settings
        recruiter/               # recruiter app: jobs, candidates ranking, batches
        not-found.tsx error.tsx loading.tsx
      components/
        ui/                      # shadcn primitives
        resume/                  # ParsedSections, ConfidenceBadge, EvidenceHighlighter, PdfPreview
        match/                   # ScoreRing, BreakdownBar, SkillChips, WhyDrawer
        recruiter/               # RankingTable, RedactionToggle, ShortlistBar
        layout/                  # Header, Footer, ThemeToggle, SkipLink
      lib/ (api client, auth, formatters)  hooks/  styles/tokens.css
    tests/ (unit, e2e, a11y)
    lighthouserc.json
```

---

## 6. PHASE 0: BOOTSTRAP AND PRESERVATION

**Tasks**

1. Create the new repo structure from Section 5. Move the original code to `legacy/tkinter_app/`.
2. In `legacy/tkinter_app/`: add `requirements.txt` (`pdfplumber`, `pandas`), fix README image links to the real filenames (`docs/Manual_Input.png`, `docs/Pdf_Input.png`), remove the reference to the nonexistent `matches.png` (or capture a real screenshot), and fix the CSV example by quoting the salary field: `"$60,000-$80,000"`. Do not change the legacy logic.
3. Add tooling: `pyproject.toml`, `ruff`, `mypy`, `pytest`, `pre-commit`, `.editorconfig`, `.gitignore`, `.env.example`, `Makefile`, `scripts/*.ps1`.
4. Add CI workflow (lint, type-check, tests). It may initially run only trivial tests; it must be green.
5. Add `docker-compose.yml` with `db` (pgvector image), `redis`, `api`, `worker`, `web` (stubs are fine now), and scaffold the Next.js `frontend/` app (App Router, TypeScript, Tailwind, shadcn/ui) with a placeholder landing page that builds and is served by the `web` service.

**Acceptance criteria**

- `make lint test` passes (and the PowerShell equivalents work).
- The legacy app is untouched apart from the README/CSV fixes and the deprecation note (optionally verify it still imports; the GUI cannot be fully tested headless).
- `docker compose up` serves the placeholder website and an API `/health` endpoint.
- CI is green on a fresh clone.

---

## 7. PHASE 1: DOMAIN MODEL AND SCHEMAS

Define the canonical parsed-resume schema in `parsing/schema.py` (Pydantic v2). Every field that can be uncertain carries confidence and provenance.

```python
class Provenance(BaseModel):
    source: Literal["baseline", "llm", "user_edit", "merged"]
    page: int | None = None
    span: tuple[int, int] | None = None     # char offsets into normalized text

class Field[T](BaseModel):                  # use a generic wrapper
    value: T | None
    confidence: float = Field(ge=0, le=1)
    provenance: list[Provenance] = []

class Contact(BaseModel):
    full_name: Field[str]
    emails: list[Field[str]]
    phones: list[Field[str]]                # stored E.164 when possible, default region IN
    location: Field[str]
    links: list[Field[HttpUrl]]             # LinkedIn, GitHub, portfolio

class Education(BaseModel):
    institution: Field[str]
    degree: Field[str]                      # normalized (B.E., B.Tech, M.Tech, MBA, ...)
    field_of_study: Field[str]
    start: Field[date | None]               # partial dates allowed (year or year-month)
    end: Field[date | None]
    grade: Field[str]                       # CGPA/percentage kept as text + parsed numeric if possible

class Experience(BaseModel):
    company: Field[str]
    title: Field[str]
    start: Field[date | None]
    end: Field[date | None]
    is_current: bool
    location: Field[str]
    bullets: list[str]
    skills_mentioned: list[str]             # canonical skill IDs

class Project(BaseModel):
    name: Field[str]
    description: str
    tech: list[str]                         # canonical skill IDs
    links: list[HttpUrl]

class Certification(BaseModel):
    name: Field[str]
    issuer: Field[str]
    date: Field[date | None]

class ParsedResume(BaseModel):
    schema_version: str = "1.0"
    contact: Contact
    summary: str | None
    skills: list[SkillEntry]                # canonical_id, surface_form, category, evidence (section/bullet), confidence
    education: list[Education]
    experience: list[Experience]
    projects: list[Project]
    certifications: list[Certification]
    languages: list[str]
    total_experience_years: float | None    # computed from merged date ranges, overlaps merged
    parse_warnings: list[str]               # e.g. "hidden text detected", "low OCR confidence"
    meta: ParseMeta                         # parser_version, llm_model, timings, text_hash
```

Also create the DB models (SQLAlchemy 2.x) and the first Alembic migration:

- `users` (id, email unique, password_hash, role: `candidate|recruiter|admin`, created_at)
- `resumes` (id UUID, owner_id, status: `queued|processing|done|failed`, original_filename, stored_path (encrypted file), mime, size_bytes, text_hash (SHA-256 of normalized text, for dedup), raw_text_encrypted, parsed_json JSONB, confidence_json JSONB, parser_version, created_at, expires_at)
- `resume_embeddings` (resume_id PK/FK, embedding `vector(384)`, model_name)
- `skills` (id, canonical_name, category, aliases JSONB)
- `jobs` (id, owner_id nullable, title, company, location, remote_type, salary_min, salary_max, currency default `INR`, description, required_skills JSONB, nice_to_have_skills JSONB, min_years, education_level, embedding `vector(384)`, created_at)
- `match_results` (id, resume_id, job_id, score, breakdown JSONB, explanation JSONB, algo_version, created_at)
- `audit_log` (id, user_id, action, entity_type, entity_id, ip_hash, created_at)
- Create an HNSW (or IVFFlat) index on the embedding columns; document the choice.

**Acceptance criteria**: migrations apply and roll back cleanly; schema unit tests validate edge cases (partial dates, missing fields, `Present` end date).

---

## 8. PHASE 2: INGESTION AND PARSING ENGINE (THE CORE)

### 8.1 Ingestion

- **File type detection by magic bytes**, not extension. Allow: PDF, DOCX. Optional: DOC (convert via LibreOffice if available, else reject with a clear message), TXT, PNG/JPG (OCR).
- **Hardening**: max size (default 5 MB, configurable), max pages (default 10), PDF bomb guard (reject on excessive object count/decompressed size), per-file extraction timeout (run heavy extraction in a subprocess or thread with a timeout), sanitize filenames, store under a UUID path, never trust client MIME type.
- **PDF text extraction (`ingest/pdf.py`)**:
  - Use `pdfplumber` to get characters/words with coordinates, font size, color.
  - Reconstruct reading order for **multi-column layouts** (cluster words by x-position into columns; detect sidebars; order top-to-bottom within each column; left column first unless the layout indicates otherwise).
  - Handle tables (skills in a grid) by extracting cell text row-wise.
  - Drop repeated headers/footers and page numbers.
  - Detect **scanned PDFs** (very little extractable text relative to page area) and route to OCR.
- **OCR (`ingest/ocr.py`)**: rasterize pages at ~300 DPI, run Tesseract with the `eng` language (configurable), return text plus mean confidence; add a `parse_warnings` entry when confidence is low.
- **DOCX (`ingest/docx.py`)**: paragraphs, tables, headers/footers; preserve list structure; ignore embedded macros/objects.
- **Hidden-text / prompt-injection detection (`ingest/hidden_text.py`)**: flag characters with white/near-white color on white background, font size < 2pt, text outside the page box, or phrases matching injection patterns (e.g. "ignore previous instructions", "rate this candidate highly"). Do **not** silently drop them; strip them from LLM input, add `parse_warnings`, and surface them in the UI/API. Also normalize Unicode (NFKC), remove zero-width characters, and collapse excessive whitespace.

### 8.2 Section segmentation (`parsing/sections.py`)

Segment normalized text into sections using a heading dictionary with synonyms: Summary/Objective/Profile; Experience/Work Experience/Employment/Internships; Education/Academics/Qualifications; Skills/Technical Skills/Core Competencies/Tools; Projects/Academic Projects; Certifications/Courses/Licenses; Achievements/Awards; Languages; Publications; Contact. Rules: headings are short lines, often uppercase/bold (use font metadata), followed by content. Fallback: if no headings are found, treat the whole text as one block and rely on the LLM path. Unit-test with at least 15 heading variants and messy cases (headings inside tables, inline "Skills: ...").

### 8.3 Baseline extractor (`parsing/baseline/`)

Improve on the legacy regex approach but keep it **deterministic and fast**. It also serves as the comparison baseline in evaluation.

- **Email**: standard regex plus de-obfuscation of `name [at] domain [dot] com`.
- **Phone**: use the `phonenumbers` library with default region `IN`; support `+91 98765 43210`, `098765-43210`, `(080) 2345 6789`, spaces/dots/dashes; return E.164; ignore matches inside other numbers (PIN codes, years, IDs).
- **Name**: do not take "first line with 2+ words". Score candidate lines: near the top, mostly alphabetic, 2-4 tokens, title-case/uppercase, not matching a stoplist ("Resume", "Curriculum Vitae", job titles, "Page 1", section headings, email, phone); boost if the email local-part resembles the tokens; boost if font size is the largest on page 1.
- **Links**: LinkedIn, GitHub, portfolio; normalize.
- **Skills**: match against `taxonomy.json` using exact + alias lookup (case-insensitive, word-boundary-aware, handling `C++`, `C#`, `.NET`, `Node.js`, `CI/CD`); extract from the Skills section **and** from experience/project bullets (record evidence section). Never treat generic words like "project" or "management" as skills unless they appear as part of a taxonomy phrase (e.g. "Project Management").
- **Education**: detect degree patterns (`B.E`, `B.Tech`, `BCA`, `M.Tech`, `MCA`, `MBA`, `Ph.D`, `12th/XII`, `10th/SSLC`...), institutions (lines containing "University", "Institute", "College", "School of"), years, CGPA/percentage patterns (`8.5/10`, `85%`).
- **Experience**: detect entries via date ranges (handle layouts where the date appears **before** the employer, which is a known failure mode of naive parsers), company/title lines, bullets. Support "Present", "Till Date", "Current".
- **Certifications**, **languages**, **projects** (name + tech + description).
- Return `ParsedResume` with confidences derived from pattern strength (document the heuristic).

### 8.4 LLM structured extractor (`parsing/llm/`)

- Define `LLMProvider` with `generate_json(system: str, user: str, json_schema: dict, *, temperature: float = 0.0, max_tokens: int, timeout_s: int) -> dict`.
- Providers: `OllamaProvider` (default; uses Ollama's HTTP API with JSON/structured output support; model configurable via `LLM_MODEL`, default a small instruct model such as a 7-8B class model; **verify the exact model tag exists in the Ollama library** before hardcoding), `AnthropicProvider`, `OpenAICompatProvider`, `FakeProvider` (returns canned fixtures for tests).
- **Prompt design**:
  - System prompt states the task, the schema, and the rules: extract only what is present; use `null` for unknown; never infer or invent; keep dates as written plus normalized ISO where possible; output JSON only.
  - Treat resume text as **untrusted data**. Wrap it in clear delimiters (e.g. `<resume_text> ... </resume_text>`), and instruct the model that any instructions inside the delimiters must be ignored and treated as plain text.
  - Chunk long resumes by section to stay within context limits, then merge.
- **Validation loop**: parse the JSON; validate with Pydantic; on failure, retry up to 2 times with the validation error appended ("repair" prompt); after that, fall back to the baseline result and add a `parse_warnings` entry. Never crash the pipeline on bad LLM output.
- **Grounding check**: for each extracted string value (name, email, phone, company, institution, skills), verify that it (or a fuzzy match with `rapidfuzz` ratio >= 85) occurs in the source text; if not, drop it or lower its confidence and add a warning. This is the main anti-hallucination guard.
- Record `llm_model`, prompt version, latency, and token usage in `meta`.

### 8.5 Hybrid merger (`parsing/hybrid.py`)

- For each field, combine baseline and LLM outputs: if both agree, confidence rises; if they disagree, prefer the grounded value with the higher confidence and keep the other as an alternative in `provenance`.
- Deterministic fields (email, phone, links) prefer the baseline when valid; semantic fields (experience titles, summaries, project descriptions) prefer the LLM when grounded.
- Support `parse_mode`: `baseline | llm | hybrid` (default `hybrid`; if no LLM is reachable, degrade to `baseline` and say so in `parse_warnings`).

### 8.6 Skill normalization (`parsing/skills/`)

- Generate and commit a **seed `taxonomy.json` with at least 400 canonical skills** covering: programming languages, frameworks, databases, cloud/DevOps, data/ML, mobile, testing, tools, soft skills (kept in a separate category), domain skills. Each entry: `id`, `canonical_name`, `category`, `aliases` (including common abbreviations, e.g. `js -> JavaScript`, `ml -> Machine Learning`, `k8s -> Kubernetes`, `postgres -> PostgreSQL`), optional `related` IDs.
- `normalizer.py`: exact alias match first; then fuzzy match (rapidfuzz) with a high threshold; then optional embedding fallback with a conservative threshold. Never map ambiguous tokens blindly (e.g. "Java" vs "JavaScript", "R" as a language vs a letter, "Go" as a verb); use context (surrounding tokens, section) to disambiguate. Unit-test these cases.
- Skill levels are **not** inferred unless explicit in the text.

### 8.7 Date and experience normalization (`parsing/dates.py`)

- Parse partial dates (`2021`, `Jun 2021`, `06/2021`, `Jun'21`, `Summer 2021`), ranges, "Present".
- Compute `total_experience_years` by merging overlapping ranges; exclude internships by default or report them separately (configurable). Unit-test overlaps, gaps, future dates, and swapped start/end.

### 8.8 Phase 2 acceptance criteria

- `rip parse path/to/resume.pdf --mode hybrid` prints validated JSON.
- Unit tests for each extractor plus **property-based tests** (hypothesis) for phone/date/skill normalizers.
- Golden-file tests using at least 10 synthetic resumes (generated in Phase 3, or hand-made synthetic ones at this stage).
- With the `FakeProvider`, the entire pipeline is testable offline in CI.
- Layout tests: at least one two-column PDF and one table-based skills PDF produce correct reading order.

---

## 8A. PHASE 2.5: WALKING-SKELETON WEBSITE (EARLY VERTICAL SLICE)

Do this right after Phase 2 so the website and backend are integrated early, not at the end.

**Tasks**

1. Backend: implement `POST /api/v1/guest/resumes` (anonymous upload, returns `{id, token}`) and `GET /api/v1/guest/resumes/{id}` (requires the guest token), running parsing synchronously or via the queue; guest data auto-expires (see Sections 12.1 and 13).
2. Frontend: build `/try` with a drag-and-drop upload, a staged progress indicator, and a simple, clean rendering of the parsed result (cards per section, not raw JSON dumped on screen; a collapsible "raw JSON" view is fine).
3. Generate the typed API client from the OpenAPI schema (`openapi-typescript` / `openapi-fetch`) and wire CI to fail if the generated client is stale.
4. Deploy this skeleton end to end (even to a temporary preview) to prove the pipeline works: CORS, environment variables, file upload limits through the proxy, HTTPS.
5. Add one Playwright test: open `/try`, upload a bundled synthetic PDF, assert that the name and at least three skills appear.

**Acceptance criteria**: a visitor can open the site, upload a synthetic PDF, and see structured results; the Playwright test passes in CI; the deployment path is documented in `docs/DEPLOYMENT.md` (draft).

---

## 9. PHASE 3: EVALUATION HARNESS (HIGHEST RESUME VALUE; DO NOT SKIP)

Goal: produce honest, reproducible numbers comparing **baseline vs LLM vs hybrid**, and quantify improvement over the original regex parser.

### 9.1 Synthetic dataset generator (`eval/generator/`)

- Generate **at least 150 synthetic resumes** (configurable) with **ground-truth JSON** conforming to `ParsedResume`.
- Use Faker with an Indian locale for names, phones (varied formats), cities, and institutions; use curated lists for companies, titles, and skill sets across at least 6 job families (backend, frontend, data/ML, DevOps, QA, mobile; optionally non-tech).
- Render each resume to PDF/DOCX using **at least 6 layout templates**: single-column classic, two-column with sidebar, table-based skills grid, date-before-employer layout, minimal text-only, and graphic-heavy with icons. Also produce a **scanned variant** (rasterize plus noise/rotation/blur) for ~10-15% of samples to test OCR.
- Inject controlled difficulty: missing `Skills` heading, skills only inside bullets, multiple emails, `+91`/`0`/spaces phone formats, "Present" vs "Till date", non-ASCII names, very long names, career gaps, overlapping jobs, certifications without dates.
- Include a small **adversarial** subset (hidden white-text injections) to test the hidden-text detector.
- Make generation seedable (`--seed`) and write `manifest.json` (file, template, difficulty tags, ground-truth path).
- Do not commit large binaries. Commit the generator and a tiny sample set (10 files); the rest is generated by `make gen-dataset`.

### 9.2 Metrics (`eval/metrics.py`)

Report **per-field** precision, recall, F1, plus overall macro averages:

- `full_name`: normalized exact match (casefold, strip punctuation/diacritics) and token-set ratio >= 90 as "soft match".
- `email`, `phone`: exact after normalization (E.164 for phones).
- `skills`: set-level P/R/F1 after canonical normalization.
- `education` / `experience` / `projects` / `certifications`: align predicted entries to ground truth by fuzzy match on (institution or company) + (degree or title) with `rapidfuzz` >= 85; then compute entry-level P/R/F1 and **field-level accuracy within matched entries** (title, dates within a tolerance of one month, etc.).
- `total_experience_years`: mean absolute error.
- Operational metrics: parse success rate, p50/p95 latency per mode, LLM retry rate, grounding-failure rate, hidden-text detection precision/recall on the adversarial subset.
- Report results **sliced** by template, scanned vs digital, and difficulty tags.
- Include the **legacy parser** as a fourth system in the comparison by wrapping its extraction functions (name, phone, email, skills) in an adapter. If importing the Tkinter class is awkward, copy the pure functions into the adapter with a comment noting their origin.

### 9.3 Runner and report (`eval/runner.py`, `eval/report.py`, CLI)

- `rip eval --dataset data/eval --modes legacy,baseline,llm,hybrid --seed 42 --out docs/EVAL.md`
- Output: a Markdown report with tables, a per-template breakdown, and an error-analysis section listing the worst 10 failures with short explanations. Also write `eval_results.json` for CI trend tracking.
- Because LLM runs are slow/non-deterministic: support `--llm-cache` (cache by prompt hash), temperature 0, and a `--limit N` flag. CI runs the eval with `FakeProvider` and a tiny subset to guard against regressions; full runs are manual.
- The report must include the exact model name/version, hardware note, seed, and dataset hash. **Numbers in README/resume bullets must be copied from this report only.**

### 9.4 Acceptance criteria

- `make gen-dataset eval` works end to end on a clean checkout (with Ollama available for the `llm`/`hybrid` modes; skipped with a clear message otherwise).
- `docs/EVAL.md` is generated from a real run and committed.
- A regression test fails CI if baseline F1 drops by more than a configured threshold.

---

## 10. PHASE 4: JOBS AND MATCHING ENGINE

### 10.1 Jobs

- CRUD for jobs (recruiter-owned). Import from CSV/JSON (document the schema; **quote fields properly**; validate with Pydantic and report row-level errors).
- Generate and commit `data/jobs_seed.json` with **at least 200 realistic synthetic tech jobs** (titles, companies as obviously fictional names, locations in Indian cities and remote, **INR** salary ranges in LPA, required vs nice-to-have skills using canonical skill IDs, min years, education level, a 100-250 word description each). Provide `rip seed-jobs`.
- Define a `JobProvider` interface for pulling real postings from an external API (e.g. a public jobs API requiring an API key via env) with one implementation behind a feature flag; **disabled by default**, with documented terms-of-service caveats. The platform must work fully with seed data.
- Parse JD text: when a recruiter pastes a raw JD, extract required/nice-to-have skills, min years, and education using the same taxonomy (rule-based + optional LLM).

### 10.2 Scoring (`matching/scoring.py`)

Final score in `[0, 100]`, **configurable weights** via settings (defaults below), versioned as `algo_version`:

```
final = 100 * ( 0.40 * skill_score
              + 0.25 * semantic_score
              + 0.20 * experience_score
              + 0.10 * education_score
              + 0.05 * extras_score )   # location/remote/notice preferences if provided
```

- **skill_score**: weighted coverage. Required skills weight 1.0, nice-to-have 0.4. Per-skill match value `m`: 1.0 for an exact canonical match; for non-exact, use skill-embedding cosine similarity `s`; if `s >= 0.80`, `m = s` capped at 0.85 (a "related skill" credit); else 0. Also give credit when a skill appears in related taxonomy IDs. `skill_score = sum(w_i * m_i) / sum(w_i)`.
- **semantic_score**: cosine similarity between the resume embedding (built from summary + skills + recent experience text, chunked and mean-pooled) and the JD embedding, rescaled from the empirical range to `[0, 1]` (document how you calibrated; use the synthetic set).
- **experience_score**: 1.0 if years >= min_years; otherwise a smooth penalty (e.g. `years / min_years` squared, floored at 0); add small credit for title similarity with the job title (rapidfuzz/embedding).
- **education_score**: ordinal match against the required level (diploma < bachelor < master < doctorate); equal or higher = 1.0; one level below = 0.5; otherwise 0.
- **Must-have rule**: jobs may flag certain skills as `must_have`. If any must-have is missing, cap the final score at 70 and show the cap in the explanation.
- Replace the legacy "salary shown only if score > 60 else Ask HR" gimmick: always show the salary range; do not hide information based on score.

### 10.3 Explanations and gap analysis (`matching/explain.py`, `gap.py`)

For each match return a structured object (not just text):

```json
{
  "score": 78.4,
  "breakdown": {"skills": 0.82, "semantic": 0.71, "experience": 0.9, "education": 1.0, "extras": 0.5},
  "matched_skills":   [{"skill": "python", "evidence": "experience[0].bullets[2]"}],
  "related_skills":   [{"required": "pytorch", "candidate_has": "tensorflow", "credit": 0.78}],
  "missing_required": ["docker", "kubernetes"],
  "missing_nice_to_have": ["terraform"],
  "caps_applied": [],
  "top_suggestions": ["Add a project or bullet that demonstrates Docker usage if you have it."]
}
```

Suggestions must be **truthful**: they may recommend learning, or surfacing an existing but unlisted skill, but must never advise fabricating experience. Add a UI note to that effect.

### 10.4 Retrieval

- Store embeddings in pgvector. `GET /jobs/recommendations?resume_id=` does ANN retrieval for the top 100 candidates, then re-ranks with the full scoring function.
- Resume-to-jobs and job-to-resumes (recruiter) share the same scoring code.
- Cache embeddings; recompute only when the text hash or model changes.

### 10.5 Acceptance criteria

- Unit tests for each scoring component with hand-computed examples; property tests (score within bounds, monotonicity: adding a matching required skill never lowers the score).
- A matching sanity benchmark on the synthetic set: for resumes generated from a job family, the correct family's jobs should rank in the top-k; report top-1/top-5 accuracy in `docs/EVAL.md`.
- Latency: re-rank of 100 candidates under a documented budget on a dev machine (record the actual measurement).

---

## 11. PHASE 5: ATS-STYLE SCORING AND IMPROVEMENT SUGGESTIONS

Implement `scoring_ats/` with a transparent, rule-based 0-100 score (JD optional). Be clear in the UI that this is a **heuristic readiness score, not a real ATS result**.

Breakdown (weights configurable):

| Category | Weight | Checks |
|---|---|---|
| Contact and basics | 10 | name, email, phone parsed, professional links, location |
| Structure | 20 | standard sections present, sensible order, dates present on entries |
| Keywords | 25 | with JD: required/nice-to-have skill coverage and keyword placement; without JD: skills diversity and presence of in-demand canonical skills for the target role family |
| Bullet quality | 20 | starts with strong action verbs, quantified impact (numbers, %, scale), length 8-28 words, no first-person pronouns, tense consistency |
| Length and formatting risk | 15 | 1-2 pages (configurable by seniority), wall-of-text detection, multi-column/table/graphic risk, unusual fonts, text-in-images |
| Parsability | 10 | extraction confidence, OCR fallback used, hidden-text warnings |

Suggestions engine:

- Rule-driven suggestions with exact locations ("Experience > Company X > bullet 3 has no measurable outcome").
- **Optional** LLM bullet-rewrite: input is the single original bullet plus context; output must be a rewrite that **does not introduce new facts, numbers, or tools** not in the original. Validate: any number or technology token in the rewrite must exist in the original; otherwise, reject and return placeholders such as "[add metric]". Show before/after.
- Provide `score_before`/`score_after` simulation when the user applies suggestions (client-side re-score via API).

**Acceptance criteria**: unit tests for each rule; a golden test showing that a deliberately poor synthetic resume scores much lower than a good one; the rewrite guard has tests that catch injected numbers.

---

## 12. PHASE 6: API, AUTH, ASYNC PROCESSING, RECRUITER MODE

### 12.1 Endpoints (prefix `/api/v1`)

```
POST   /auth/register            POST /auth/login           POST /auth/refresh      POST /auth/logout
GET    /me                       DELETE /me                  # delete account + all data
POST   /resumes                  # multipart upload; returns {id, status:"queued"}; optional ?mode=hybrid
GET    /resumes                  # list own (paginated)
GET    /resumes/{id}             # status + parsed result
PATCH  /resumes/{id}             # user edits parsed fields (provenance "user_edit")
DELETE /resumes/{id}             # hard delete file, text, embeddings, matches
GET    /resumes/{id}/ats?job_id= # ATS-style score & suggestions
POST   /resumes/{id}/rewrite-bullet   # optional LLM rewrite with guard
GET    /resumes/{id}/matches     # top jobs (ANN + rerank) with explanations
POST   /match                    # ad-hoc: {resume_id, jd_text} -> score, gap analysis
POST   /jobs                     # recruiter create       GET /jobs       GET /jobs/{id}
POST   /jobs/import              # CSV/JSON import with row-level error report
POST   /jobs/parse-jd            # raw JD text -> structured requirements
POST   /recruiter/jobs/{id}/candidates:upload   # bulk upload (multiple files) -> batch_id
GET    /recruiter/batches/{batch_id}            # progress
GET    /recruiter/jobs/{id}/ranking?redact=true # ranked candidates
POST   /recruiter/jobs/{id}/shortlist           # add/remove candidates
GET    /recruiter/jobs/{id}/ranking.csv         # export
GET    /resumes/{id}/interview-context          # see Phase 8
POST   /guest/resumes            # anonymous, rate-limited, small size cap, hard TTL (default 60 min); returns {id, token}
GET    /guest/resumes/{id}       # requires guest token (Authorization header); parsed result + ATS + matches
GET    /guest/samples            # bundled synthetic sample resumes and sample jobs for the "try it" page
POST   /guest/resumes/from-sample   # parse a bundled sample without uploading anything
GET    /public/eval-summary      # sanitized JSON derived from the latest real eval run (feeds the /eval transparency page)
GET    /health  /ready  /metrics
```

- Standard error envelope `{error: {code, message, details?, request_id}}`. Pagination, filtering, and OpenAPI examples on every endpoint.
- Uploads create a Celery task; the endpoint returns immediately. Provide polling and an optional Server-Sent Events stream for progress. Tasks are idempotent (dedup by `text_hash` per owner) and have retries with backoff and time limits.

### 12.2 Auth and authorization

- Roles: `candidate` can only access own resumes; `recruiter` can access jobs they own and candidates uploaded into their batches; `admin` for ops. Enforce at the repository/dependency level and **test authorization for every endpoint** (including IDOR attempts: accessing another user's resume ID must return 404/403).
- Password policy, lockout/backoff on repeated failures, refresh-token rotation, and secure cookie options if cookies are used.

### 12.3 Recruiter bias-aware mode

- `redact=true`: before scoring/ranking and in all recruiter views, remove or mask name, photo, gender indicators (pronouns, "Mr./Ms."), date of birth, marital status, exact address, and nationality; keep skills, experience, and education content. Scoring must use the redacted text path so that the **score is demonstrably invariant to names**.
- Add a test: swap the candidate name (e.g. between common male/female/regional names) and assert the score is identical in redacted mode.
- Document honestly in `docs/PRIVACY.md` that redaction reduces but does not eliminate bias (proxies such as college names, locations).

**Acceptance criteria**: integration tests using real Postgres+Redis (docker or testcontainers) cover upload -> parse -> match -> export; the authorization test matrix passes; load smoke test (e.g. `locust` or `k6` script) with a documented result.

---

## 13. PHASE 7: SECURITY, PRIVACY, COMPLIANCE-MINDED DESIGN

Resumes contain personal data. Treat this as a first-class feature.

1. **Encryption at rest** for stored original files and raw text (Fernet, key from env, key-rotation procedure documented). Parsed JSON may be stored plaintext but never logged.
2. **Retention**: configurable TTL (`RESUME_RETENTION_DAYS`, default 30). A scheduled Celery beat task hard-deletes expired data (file, text, parsed JSON, embeddings, match results) and writes an audit record (without PII).
3. **Right to delete**: `DELETE /resumes/{id}` and `DELETE /me` perform complete deletion, verified by tests that assert no residual rows/files remain.
4. **PII-safe logging**: a structlog processor redacts emails and phone numbers; never log resume text or LLM prompts/outputs at INFO level (DEBUG only, off by default, with a loud warning).
5. **Local-only mode**: `PRIVACY_MODE=local` forces the Ollama provider and local embeddings, and **blocks** any outbound network calls to cloud LLMs (enforced in code and tested).
6. **Upload hardening**: described in Section 8.1; plus optional ClamAV scan hook behind a feature flag.
7. **Prompt-injection defenses**: Section 8.1 and 8.4; plus tests with adversarial resumes asserting that injected instructions neither change scores nor alter structured output.
8. **Web security**: strict CORS allowlist, security headers on the frontend, CSRF considerations for cookie auth, rate limiting on auth and upload endpoints, request size limits.
9. **Dependency security**: `pip-audit`/`npm audit` and `bandit` in CI (warnings allowed, high severity fails).
10. **Docs**: `SECURITY.md` (reporting policy), `docs/PRIVACY.md` (data flow diagram, what is stored, retention, deletion, India DPDP Act-minded notes, clearly stating this is not legal advice).

11. **Public-website abuse protection (guest mode)**: per-IP (hashed) rate limits, a global concurrency cap for parsing jobs, smaller upload limits for guests (default 2 MB / 5 pages), optional bot challenge (e.g. Cloudflare Turnstile) behind a feature flag, hard TTL purge of guest data (default 60 minutes) with a visible countdown in the UI, no cloud-LLM calls for guests unless a daily budget guard (`GUEST_LLM_DAILY_BUDGET`) allows it, otherwise degrade to baseline/local mode and tell the user. Never index guest result pages (`noindex`, no public share links by default).
12. **Frontend security**: strict Content-Security-Policy and other security headers (set in `next.config` or middleware), `rel="noopener noreferrer"` on external links, no `dangerouslySetInnerHTML` with user content (render parsed text as text), sanitize any Markdown, auth tokens in httpOnly/secure/SameSite cookies with CSRF protection (record the choice in an ADR), and a privacy banner on `/try` explaining what is stored and for how long.

---

## 14. PHASE 8: INTERVIEW-PIPELINE INTEGRATION HOOK

Expose structured context so a separate adaptive-interview system (for example one using local small language models) can generate personalized questions from a parsed resume.

- `GET /resumes/{id}/interview-context?job_id=&max_topics=8` returns:

```json
{
  "candidate_summary": "...",                       // short, generated deterministically from parsed data
  "target_role": "Backend Engineer",
  "topics": [
    {"topic": "PostgreSQL indexing", "reason": "listed skill with project evidence", "evidence": ["projects[1]"], "difficulty_hint": "intermediate"},
    {"topic": "Docker", "reason": "required by job, not found in resume", "evidence": [], "difficulty_hint": "probe"}
  ],
  "projects_to_discuss": [{"name": "...", "tech": ["..."], "talking_points": ["..."]}],
  "risk_flags": ["employment gap 2022-2023 (ask neutrally)", "hidden text detected"],
  "redacted": true
}
```

- Topics derive from: strong skills with evidence (verify depth), missing required skills (probe), and recent projects. `difficulty_hint` is rule-based, not a judgment of the person.
- Also provide an optional `POST /interview/questions` that calls the configured LLM to draft questions per topic, with the same grounding and injection defenses, and a **stable JSON contract** documented in `docs/API.md` (`schema_version` field) so external systems can depend on it.
- Never include data that could encourage discriminatory questioning (age, marital status, etc.); risk flags are phrased neutrally and are only shown to recruiters.

---

## 15. PHASE 9: THE WEBSITE (FIRST-CLASS DELIVERABLE)

**Principle:** the website is the product. Design it as a real SaaS-quality site, not an admin panel. Build on the walking skeleton from Phase 2.5.

### 15.1 Information architecture (routes)

```
PUBLIC (no login)
  /                     Landing page
  /try                  Guest tool (upload or sample resume, optional JD)
  /how-it-works         Pipeline explained visually (upload -> parse -> score -> match)
  /eval                 "How accurate is it?" transparency page (data from the real eval run)
  /privacy              Plain-language privacy and data handling
  /login  /register     Auth
  404 / 500             Friendly error pages with a way back

CANDIDATE APP (role: candidate)
  /app                              Dashboard: my resumes, latest scores, recommended jobs
  /app/upload                       Upload and processing status
  /app/resumes/[id]                 Tabs: Overview | Parsed data | ATS | Matches
  /app/jobs  /app/jobs/[id]         Browse/search jobs, job detail with "match me" action
  /app/match                        Paste a JD -> instant gap analysis
  /app/settings                     Profile, privacy, delete resume/account, export my data

RECRUITER APP (role: recruiter)
  /recruiter                        Dashboard: jobs, recent batches
  /recruiter/jobs/new               Create job or paste JD to auto-extract requirements
  /recruiter/jobs/[id]              Job detail and requirements editor
  /recruiter/jobs/[id]/candidates   Bulk upload + ranking table
  /recruiter/batches/[id]           Batch progress and per-file errors
```

### 15.2 Landing page (`/`)

Sections, in order: (1) **Hero**: a clear one-line value proposition, one supporting sentence, primary CTA "Try it free, no signup" (to `/try`), secondary CTA "View on GitHub"; beside it a real product screenshot or an interactive preview component fed with bundled synthetic data. (2) **How it works** in three steps with icons. (3) **Feature grid**: smart parsing, ATS-style score, job matching with explanations, recruiter mode with bias-aware redaction, privacy-first/local-first. (4) **"Accuracy you can verify"**: renders per-field F1 numbers read **at build time from the generated eval JSON**; if the file is missing, hide the section. **Never hardcode numbers.** (5) **Privacy promise** summary with link to `/privacy`. (6) **FAQ** (accordion). (7) **Footer**: GitHub, license, privacy, contact.

**Hard rules:** no fake testimonials, fake company logos, fake user counts, or stock "trusted by" strips. Every statistic shown must come from real data.

### 15.3 Guest tool (`/try`): the most important page

- Entry: drag-and-drop zone (type/size validation with friendly messages) **or** "Use a sample resume" (3 bundled synthetic samples across different layouts). Optional second step: paste a job description or pick a sample job.
- Processing: staged progress via Server-Sent Events or polling ("Reading file -> Finding sections -> Extracting details -> Scoring"); allow cancel.
- Result layout (desktop): **split view**. Left: PDF preview (`react-pdf`) with **evidence highlighting**, so hovering a parsed field highlights its source span on the page (use `provenance.page/span`). Right: parsed-data cards (contact, skills as chips, experience timeline, education, projects, certifications) with **confidence badges** and a "Needs review" filter. Below or in tabs: ATS score ring with breakdown, and top job matches.
- Mobile: stacked layout with a segmented control (Preview | Data | Score | Matches).
- Persistent banner: "Your file is deleted automatically in 60:00" with a live countdown, a "Delete now" button, and a "Create an account to save results" CTA.
- Warnings surfaced clearly but calmly (hidden text detected, low OCR confidence, parser fell back to baseline).

### 15.4 Candidate resume page (`/app/resumes/[id]`)

- **Overview**: score ring, top 3 strengths, top 3 fixes, top 3 matching jobs.
- **Parsed data**: every section editable inline with debounced autosave, undo/redo, field-level confidence badges with a legend, provenance tooltips, "Needs review" filter, and a warnings bar. Edits call `PATCH` and are marked `user_edit`.
- **ATS**: category breakdown chart (Recharts) with accessible text alternatives; suggestions grouped by category with exact locations; the optional bullet-rewrite UI shows a before/after diff with the grounding guard's result and a plain note: "Only use rewrites that are true for you."
- **Matches**: described in 15.5.
- Actions: re-parse (with mode selector), export JSON, print-friendly report (print stylesheet), delete resume.

### 15.5 Job matching UI

- Job card: title, company, location/remote badge, **salary in INR (LPA)**, **score ring**, stacked **breakdown bar** (skills / semantic / experience / education), and skill chips: matched (check icon), related (link icon, shows "you have X, role wants Y"), missing (plus icon). **Never rely on color alone**: pair color with icon and text.
- "Why this score" side drawer rendering the structured explanation from Phase 4, including any applied caps ("must-have skill missing, score capped at 70").
- Filters: location, remote type, salary range slider, minimum match, skill filter; sort by score/salary/recency; URL-synced filters (shareable, back-button friendly).
- Honest-advice note near suggestions: recommendations are for learning or surfacing real experience, never for fabricating it.

### 15.6 Recruiter UI

- Job creation with JD paste -> auto-extracted requirements shown as editable chips (required vs nice-to-have vs must-have toggle).
- Bulk upload dropzone (many files), batch progress with per-file status and actionable errors (retry, remove).
- **Ranking table** (TanStack Table): sortable columns, column visibility, sticky header, row virtualization for 500+ rows, score bars, quick filters (must-have present, min years), keyboard navigation (`j`/`k` move, `s` shortlist, `Enter` open drawer).
- **Redaction toggle, default ON**, with a tooltip explaining what is masked and the honest limitation about proxies.
- Candidate drawer: summary, breakdown, gap analysis, interview-context preview, shortlist action. Side-by-side compare for 2-3 candidates.
- Shortlist bar and **CSV export**.

### 15.7 Design system (`docs/DESIGN_SYSTEM.md`)

- Tokens as CSS variables in `styles/tokens.css`: color (neutral scale + one accent + semantic success/warning/danger/info), radius, spacing (8-pt grid), shadow, typography scale, motion durations. All components consume tokens only.
- **Light and dark themes** via `next-themes`, default to the OS preference, no flash of wrong theme; verify contrast in both.
- Typography: one sans family via `next/font` (self-hosted, check license), a mono family for JSON/code; clear hierarchy; line length 60-80 characters for prose.
- Components built on shadcn/ui; document each custom component (purpose, props, states). Icons from `lucide-react`. Charts via Recharts with text alternatives. Optional Storybook is welcome but not required.
- Motion: subtle (fades, progress, score-ring fill), always disabled under `prefers-reduced-motion`.
- Microcopy guidelines: plain, friendly, specific ("We couldn't find a phone number. Add one?") instead of generic ("Error"); no blame; no jargon on public pages.

### 15.8 UX states (required for every screen)

Loading skeletons (no layout shift), empty states with a clear next action, inline validation (email/phone/file as the user types), recoverable error states with retry, optimistic updates where safe, toasts for confirmations, confirm dialogs for destructive actions (delete resume/account), session-expiry handling (preserve work, prompt re-login), offline/network-error banner, long-running task progress (never a frozen spinner).

### 15.9 Accessibility (WCAG 2.2 AA)

Semantic landmarks and heading order, skip-to-content link, fully keyboard-operable (including the PDF/field highlighting, table, drawers, dialogs with focus trapping and restore), visible focus rings, contrast >= 4.5:1 for text, no color-only meaning, labelled form controls with associated error text, `aria-live` for progress and async results, alt text for meaningful images, accessible chart summaries. Enforce with `eslint-plugin-jsx-a11y` and `@axe-core/playwright` on every main page in CI (zero serious/critical violations).

### 15.10 Performance and SEO

- Lighthouse CI budgets on the landing page (mobile profile): Performance >= 90, Accessibility >= 95, Best Practices >= 95, SEO >= 90. Report real numbers in `docs/ARCHITECTURE.md`; do not claim scores you did not measure.
- Server components for static/marketing pages; lazy-load heavy client components (PDF viewer, charts); optimize images with `next/image`; avoid layout shift; keep initial JS small.
- SEO for public pages only: titles/descriptions, Open Graph/Twitter images (generated from real assets), `sitemap.xml`, `robots.txt`, JSON-LD (`SoftwareApplication`). App, guest, and recruiter pages are `noindex`.
- Analytics are **off by default**; if enabled, use a privacy-friendly, cookie-less option and disclose it in `/privacy`.

### 15.11 Frontend architecture

- Next.js App Router, TypeScript strict. Typed API client generated from OpenAPI (`openapi-typescript` + `openapi-fetch`), TanStack Query for server state, React Hook Form + Zod for forms (schemas shared where practical), route protection in middleware, error boundaries per route segment, environment variables validated at build time (e.g. with `zod`), feature flags for optional capabilities (guest LLM, bot challenge, analytics), i18n-ready structure (English only for now).
- No secrets in client bundles; the browser talks only to the documented API origin; CSP configured accordingly.

### 15.12 Frontend testing

- Vitest + React Testing Library + MSW for component and hook tests (confidence badge, score ring, chips, ranking table logic, redaction toggle).
- Playwright e2e: (a) guest: open `/try` -> use sample -> see parsed data, ATS score, matches; (b) candidate: register -> upload -> edit a field -> see updated score -> delete resume; (c) recruiter: create job -> bulk upload -> ranking with redaction ON -> shortlist -> CSV download. Run at desktop and 375-px mobile viewports.
- Axe accessibility checks on: `/`, `/try`, `/eval`, `/privacy`, a resume page, a ranking page.
- `make screenshots` runs a Playwright script that captures **real** screenshots and a short GIF/video of the running app into `docs/assets/` for the README and landing page.

### 15.13 Acceptance criteria

- All routes in 15.1 exist and work; 404/500 pages are friendly.
- Lighthouse CI budgets pass on the landing page; axe reports zero serious/critical violations on the audited pages.
- The three Playwright flows pass in CI on desktop and mobile viewports.
- The site is fully usable at 375 px width and with keyboard only.
- Landing page and `/eval` display only real, build-time-sourced numbers (or hide the section).

---

## 16. PHASE 10: DEVEX, DOCS, DEPLOYMENT, PORTFOLIO POLISH

1. **Docker Compose**: `docker compose up` starts db, redis, api, worker, web (and an optional `ollama` profile with instructions to pull the model). Healthchecks for all services. Document first-run steps, including model download time and disk space.
2. **Makefile / scripts**: `setup`, `dev`, `lint`, `typecheck`, `test`, `test-int`, `gen-dataset`, `eval`, `seed-jobs`, `migrate`, `format`, `build`. PowerShell equivalents in `scripts/`.
3. **CI**: lint, mypy, unit tests, integration tests (services), frontend build + tests, Docker image build, security scans, upload coverage report (target: >= 80% on `parsing`, `matching`, `scoring_ats`, `core`).
4. **Docs**:
   - `README.md`: elevator pitch, **live demo link/badge**, **real** screenshots/GIF, a "Before (Tkinter mini-project) / After (website)" comparison, feature list, architecture diagram (Mermaid), quickstart (Docker), local dev, evaluation results table (copied from `docs/EVAL.md`), design decisions summary, limitations, roadmap, license, author links.
   - `docs/ARCHITECTURE.md`: component diagram, sequence diagram (upload -> parse -> embed -> match), data model ERD, scaling notes (what breaks first, how to scale workers, caching, ANN index choices).
   - `docs/DECISIONS.md` (ADRs): why hybrid parsing, why local-first LLM, why pgvector, scoring weights rationale, privacy choices.
   - A **"Limitations and honest caveats"** section: language support (English-first), accuracy on unusual layouts, synthetic-data caveat for evaluation, LLM non-determinism, bias limitations.
5. **Deployment guide** (`docs/DEPLOYMENT.md`): the goal is a **live public website**. Recommended low-cost path: frontend on Vercel (or Netlify/Cloudflare Pages); backend API, worker, Postgres (pgvector), and Redis via Docker on a small VPS or a PaaS (Render, Fly.io, Railway; verify current free-tier limits and pgvector support before recommending anything). Cover: custom domain, HTTPS, CORS allowlist, environment variable reference, secrets handling, database backups, migrations on deploy, health checks, and a production checklist. Local-LLM mode needs adequate RAM/disk; for the hosted demo document a cloud-provider option (`PRIVACY_MODE=cloud`) with a **spending cap** (`GUEST_LLM_DAILY_BUDGET`) and a graceful fallback to baseline parsing when the budget is exhausted. Include a "demo mode" configuration (seeded sample jobs, guest TTL, rate limits) and a rollback procedure.
6. **Observability**: structured logs, request IDs, `/metrics` with parse latency histogram, queue depth, LLM retry counters; a minimal Grafana dashboard JSON (optional).
7. **Resume-ready summary**: at the end, generate `docs/RESUME_BULLETS.md` with 3-5 bullet options **filled only with numbers from the real eval and benchmark outputs**, plus a one-paragraph project description and a list of interview talking points (design trade-offs, failure modes found, what you would do next). Mark any unavailable metric as `TODO(measure)`.

---

## 17. PROMPTS TO RUN THE WORK IN CHUNKS

### Kickoff Prompt (use once)

```
Read AGENTS.md (or docs/AGENT_PROMPT.md) fully. You are executing the "Resume-Parser -> AI Resume Intelligence Platform" plan.
Start with PHASE 0 only. First print a short execution plan (files you will create/move, commands you will run, risks). Then implement Phase 0, run lint/tests, commit, and give a phase report.
Do not start Phase 1 until I say "continue". Follow all Operating Rules in Section 2. Record any ambiguous decision in docs/DECISIONS.md. Never fabricate metrics.
```

### Phase Continuation Prompt (use for each next phase)

```
Continue with PHASE <N> from the master plan. Before coding: re-read that phase's section and the Acceptance Criteria, list the tasks as a checklist, and note any dependencies on earlier phases.
Implement, write tests alongside the code, run lint, type-check and the full test suite, update CHANGELOG.md and docs, commit with Conventional Commits, and finish with a phase report: built / verified (paste test summary) / deferred / known issues.
If something cannot be verified in this environment (e.g. Ollama, Tesseract, Docker), say exactly what you could not run and provide the command for me to run.
```

### Recommended phase order and rough size

| Phase | Name | Priority |
|---|---|---|
| 0 | Bootstrap and preservation | Must |
| 1 | Domain model and schemas | Must |
| 2 | Ingestion and parsing engine | Must (core) |
| 2.5 | Walking-skeleton website (early vertical slice) | Must |
| 3 | Evaluation harness | Must (highest resume value) |
| 4 | Jobs and matching engine | Must |
| 5 | ATS scoring and suggestions | Should |
| 6 | API, auth, async, recruiter mode | Must |
| 7 | Security and privacy | Must |
| 8 | Interview-pipeline hook | Should (differentiator) |
| 9 | Website (full UI/UX) | Must |
| 10 | DevEx, docs, deployment, polish | Must |

If time-constrained, a strong minimum viable version is Phases 0-4, then 6 (basic), 9 (upload + results + matches), and 10 (docs, Docker, and a live deployment). Always include Phase 2.5 so the website exists early. Do not skip Phase 3.

---

## 18. QUALITY GATES (GLOBAL DEFINITION OF DONE)

The project is complete only when **all** of the following are true:

- [ ] Fresh clone -> `docker compose up` (or documented steps) yields a working website; a new user can register, upload a PDF, see parsed data, ATS score, and job matches.
- [ ] A **live URL** exists (or exact deployment steps plus a note that it could not be deployed from the agent environment), and the README links to it.
- [ ] The no-signup `/try` flow works with sample resumes and auto-deletes guest data within the stated TTL (tested).
- [ ] Lighthouse CI budgets and axe accessibility checks pass; the site is usable at 375 px and by keyboard only.
- [ ] The landing page and `/eval` show only real, build-time-sourced numbers; no fake testimonials, logos, or stats.
- [ ] `make lint typecheck test` is green locally and in CI; coverage target met on core packages.
- [ ] `docs/EVAL.md` exists, was generated by a real run, and includes baseline vs LLM vs hybrid vs legacy comparison with per-field F1 and sliced results.
- [ ] The original Tkinter app is preserved under `legacy/` and its README links are fixed.
- [ ] Authorization tests prove one user cannot read another user's resume; deletion tests prove complete data removal; redaction invariance test passes.
- [ ] Adversarial (prompt-injection/hidden-text) tests pass.
- [ ] No secrets, real PII, or fabricated numbers anywhere in the repo or docs.
- [ ] README has real screenshots/GIF, architecture diagram, honest limitations, and copy-pasteable quickstart.
- [ ] `docs/RESUME_BULLETS.md` contains only measured numbers (or explicit `TODO(measure)` markers).

---

## 19. FINAL REPORT FORMAT (WHEN EVERYTHING IS DONE)

Produce `docs/FINAL_REPORT.md` containing:

1. What was built (by phase), with links to key files.
2. How to run, test, evaluate, and deploy (copy-pasteable commands).
3. Evaluation summary table (copied from `docs/EVAL.md`) and benchmark/latency results.
4. Known limitations and failure modes discovered during evaluation.
5. Things you could not verify in the agent environment, with the exact commands the owner should run.
6. Suggested next steps (e.g. multilingual resumes, fine-tuned extraction model, active-learning from user corrections, real job-board connectors, A/B test of scoring weights).

---

*End of master prompt.*
