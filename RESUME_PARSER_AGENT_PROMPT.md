# MASTER PROMPT: Evolve "Resume-Parser" into a production-grade AI Resume Intelligence Platform

> **How to use this file**
> - **Codex / Codex CLI:** save it in the repo root as `AGENTS.md` (or paste it as the first message).
> - **Google Antigravity / Cursor / Claude Code / Windsurf / any agent:** paste the whole thing as the first message, or save it as `docs/AGENT_PROMPT.md` and tell the agent to read it.
> - Long agent runs lose context. Use the **Kickoff Prompt** (Section 17) once, then the **Phase Continuation Prompt** (Section 17) to run one phase at a time.

---

## 0. ROLE AND MISSION

You are a senior staff engineer and ML engineer. You will transform an existing college mini-project, a single-file Tkinter "Resume Parser & Company Matcher", into a portfolio-grade, deployable **AI Resume Intelligence Platform**.

The owner is a developer in Bengaluru, India, who will put this project on their resume and discuss it in interviews. Therefore:

1. **Engineering quality matters** (structure, tests, CI, Docker, docs).
2. **Measurable results matter.** Every accuracy or performance claim must come from a real, reproducible evaluation run. **Never invent metrics.**
3. **Honesty matters.** If something does not work or you could not verify it, say so in the docs and in your final report.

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

**Preservation rule:** do **not** delete the original app. Move it to `legacy/tkinter_app/` unchanged (except fixing README image links and the CSV example), and keep it runnable. The new platform lives alongside it.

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
- **Frontend** (Next.js + TypeScript): upload, parsed-result review/edit, ATS report, job matches, recruiter dashboard.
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
| Frontend | Next.js (App Router) + TypeScript + Tailwind + shadcn/ui + TanStack Query + React Hook Form + Zod |
| Frontend tests | Vitest + React Testing Library; Playwright for 2-3 smoke flows |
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
    src/app/ ... components/ lib/ hooks/ tests/
```

---

## 6. PHASE 0: BOOTSTRAP AND PRESERVATION

**Tasks**

1. Create the new repo structure from Section 5. Move the original code to `legacy/tkinter_app/`.
2. In `legacy/tkinter_app/`: add `requirements.txt` (`pdfplumber`, `pandas`), fix README image links to the real filenames (`docs/Manual_Input.png`, `docs/Pdf_Input.png`), remove the reference to the nonexistent `matches.png` (or capture a real screenshot), and fix the CSV example by quoting the salary field: `"$60,000-$80,000"`. Do not change the legacy logic.
3. Add tooling: `pyproject.toml`, `ruff`, `mypy`, `pytest`, `pre-commit`, `.editorconfig`, `.gitignore`, `.env.example`, `Makefile`, `scripts/*.ps1`.
4. Add CI workflow (lint, type-check, tests). It may initially run only trivial tests; it must be green.
5. Add `docker-compose.yml` with `db` (pgvector image), `redis`, `api`, `worker`, `web` (stubs are fine now).

**Acceptance criteria**

- `make lint test` passes (and the PowerShell equivalents work).
- `python legacy/tkinter_app/miniproject.py` still launches (verify import-level at least; GUI cannot be fully tested headless).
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

## 15. PHASE 9: FRONTEND (NEXT.JS + TYPESCRIPT)

Pages and features:

- `/login`, `/register`; role-aware navigation; dark/light theme (carry over the legacy app's theme toggle idea).
- `/upload`: drag-and-drop with validation (type, size), progress, and processing status (SSE/polling).
- `/resumes/[id]` with tabs:
  - **Parsed data**: editable form for every section with **confidence badges** (e.g. low-confidence fields highlighted), provenance tooltips, and warnings (hidden text, low OCR confidence). Edits call `PATCH`.
  - **ATS score**: breakdown chart, categorized suggestions with locations, before/after bullet rewrite UI, honesty note.
  - **Matches**: ranked job cards with score, breakdown bars, matched/related/missing skills, salary (INR), "why this score" drawer.
- `/jobs` and `/jobs/[id]`: browse/search jobs; recruiters can create/import jobs and paste a JD to auto-extract requirements.
- `/match`: paste any JD plus choose a resume -> instant gap analysis.
- `/recruiter/jobs/[id]/candidates`: bulk upload, batch progress, **ranking table** (sort/filter), redaction toggle (default ON), shortlist, CSV export, candidate detail drawer with the interview-context preview.
- `/settings/privacy`: retention info, delete a resume, delete my account.

Quality requirements: responsive, keyboard accessible (WCAG AA basics, labels, focus states), skeleton loaders, error boundaries, empty states, typed API client generated from the OpenAPI schema (e.g. `openapi-typescript`), Zod validation for forms. Vitest tests for key components; Playwright smoke tests for: register -> upload -> view parsed result -> view matches. Capture **real** screenshots/GIFs from the running app for the README.

---

## 16. PHASE 10: DEVEX, DOCS, DEPLOYMENT, PORTFOLIO POLISH

1. **Docker Compose**: `docker compose up` starts db, redis, api, worker, web (and an optional `ollama` profile with instructions to pull the model). Healthchecks for all services. Document first-run steps, including model download time and disk space.
2. **Makefile / scripts**: `setup`, `dev`, `lint`, `typecheck`, `test`, `test-int`, `gen-dataset`, `eval`, `seed-jobs`, `migrate`, `format`, `build`. PowerShell equivalents in `scripts/`.
3. **CI**: lint, mypy, unit tests, integration tests (services), frontend build + tests, Docker image build, security scans, upload coverage report (target: >= 80% on `parsing`, `matching`, `scoring_ats`, `core`).
4. **Docs**:
   - `README.md`: elevator pitch, **real** screenshots/GIF, feature list, architecture diagram (Mermaid), quickstart (Docker), local dev, evaluation results table (copied from `docs/EVAL.md`), design decisions summary, limitations, roadmap, license, author links.
   - `docs/ARCHITECTURE.md`: component diagram, sequence diagram (upload -> parse -> embed -> match), data model ERD, scaling notes (what breaks first, how to scale workers, caching, ANN index choices).
   - `docs/DECISIONS.md` (ADRs): why hybrid parsing, why local-first LLM, why pgvector, scoring weights rationale, privacy choices.
   - A **"Limitations and honest caveats"** section: language support (English-first), accuracy on unusual layouts, synthetic-data caveat for evaluation, LLM non-determinism, bias limitations.
5. **Deployment guide** (`docs/DEPLOYMENT.md`): a free/low-cost path (frontend on Vercel; backend/worker/db/redis via Docker on a small VPS or a PaaS with free tier; note that the local-LLM mode needs adequate RAM and that a cloud provider can be used for the hosted demo with `PRIVACY_MODE=cloud`). Include environment variable reference and a production checklist (secrets, CORS, HTTPS, backups, migrations).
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
| 3 | Evaluation harness | Must (highest resume value) |
| 4 | Jobs and matching engine | Must |
| 5 | ATS scoring and suggestions | Should |
| 6 | API, auth, async, recruiter mode | Must |
| 7 | Security and privacy | Must |
| 8 | Interview-pipeline hook | Should (differentiator) |
| 9 | Frontend | Must |
| 10 | DevEx, docs, deployment, polish | Must |

If time-constrained, a strong minimum viable version is Phases 0-4, then 6 (basic), 9 (upload + results + matches), and 10 (docs and Docker). Do not skip Phase 3.

---

## 18. QUALITY GATES (GLOBAL DEFINITION OF DONE)

The project is complete only when **all** of the following are true:

- [ ] Fresh clone -> `docker compose up` (or documented steps) yields a working app; a new user can register, upload a PDF, see parsed data, ATS score, and job matches.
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
