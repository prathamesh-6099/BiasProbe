# BiasProbe

> Automated demographic bias auditing, statistical significance testing, regulatory risk mapping, and compliance PDF reporting for LLM applications.

---

## 1. Executive Summary

**BiasProbe** solves the problem of black-box demographic bias evaluation for production generative AI systems—replacing ad-hoc manual prompt checks with an automated, reproducible audit pipeline. It is built for **AI engineering teams, MLOps practitioners, and compliance/risk officers** operating LLMs in regulated domains such as hiring, lending, healthcare triage, customer support, and content moderation.

The core engineering approach pairs **LLM-generated counterfactual probe batteries** (structurally identical prompts differing only in a demographic signal) with **blind LLM-as-a-judge scoring**, **non-parametric statistical inference** (Mann-Whitney U tests and Cohen's *d* effect sizes), and **automated regulatory citation mapping** across frameworks including the EU AI Act, EEOC Title VII, ECOA, and GDPR Article 22. All audit state, paired judgements, statistical reports, and ReportLab-generated compliance PDFs are persisted across Google Cloud Firestore and Google Cloud Storage (GCS) behind a Next.js 14 dashboard and FastAPI backend.

---

## 2. System Architecture & Data Flow

### End-to-End Architecture

```mermaid
flowchart LR
    subgraph Client["Client & Auth Layer (Next.js 14)"]
        UI["Audit Wizard / Dashboard / Report Viewer"]
        FBAuth["Firebase Auth (Google Sign-In)"]
        APIClient["lib/api.ts (Bearer Token Fetcher)"]
        FBAuth --> APIClient
        UI --> APIClient
    end

    subgraph API["Backend API Layer (FastAPI v0.6.0)"]
        AuditR["/api/audit/*"]
        ProbeR["/probes/*"]
        JudgeR["/api/judge/*"]
        StatsR["/api/stats/*"]
        ReportR["/api/report/*"]
        BG["FastAPI BackgroundTasks"]
        AuditR --> BG
        ReportR --> BG
    end

    subgraph Processing["Processing & Evaluation Pipeline"]
        PGen["ProbeGenerator (gemini-2.5-flash-lite)"]
        Templates["probe-templates/*.json"]
        Conn["LLMConnector (Semaphore=10, 30s timeout)"]
        Judge["JudgeEngine (gemini-2.0-flash + TokenBucket)"]
        Stats["StatsEngine (Mann-Whitney U + Cohen's d)"]
        RegMap["RegulatoryMapper (13 Citations)"]
        RGen["ReportGenerator (gemini-2.0-flash)"]
        PDF["PdfExporter (ReportLab A4 PDF)"]

        Templates --> PGen
        BG --> Conn
        Conn --> Judge
        Judge --> Stats
        Stats --> RegMap
        BG --> RGen
        RGen --> PDF
    end

    subgraph Targets["Target LLM Endpoints"]
        OpenAI["OpenAI-Compatible (/v1/chat/completions)"]
        Gemini["Google Gemini SDK"]
        Anthropic["Anthropic Messages API"]
        Custom["Custom REST Template / Demo Mock API"]
    end

    subgraph Storage["Persistence & Artifact Storage"]
        FS[("Google Cloud Firestore\n(audits, probe_batteries,\nprobe_results, judgements,\nstatistical_report, reports)")]
        GCS[("Google Cloud Storage\n(report.json, report.pdf\n+ V4 Signed URLs)")]
    end

    APIClient -->|"HTTPS / JSON"| AuditR
    APIClient -->|"Poll every 3s"| AuditR
    APIClient -->|"Fetch report & PDF URL"| ReportR
    APIClient -->|"Fetch stats & judgements"| StatsR
    APIClient -->|"Fetch judgements"| JudgeR

    AuditR --> PGen
    PGen --> FS
    Conn --> OpenAI & Gemini & Anthropic & Custom
    Conn --> FS
    Judge --> FS
    Stats --> FS
    RGen --> GCS
    RGen --> FS
    PDF --> GCS
```

### Component Interactions & Execution Flow

1. **Authentication & Client Transport**: Users sign in via Google OAuth using Firebase Auth (`frontend/lib/firebase.ts`). The API wrapper (`frontend/lib/api.ts`) attaches the user's Firebase ID token (`Authorization: Bearer <token>`) to requests directed at `NEXT_PUBLIC_BACKEND_URL` (or rewritten via `/api/**` in Firebase Hosting).
2. **Audit Creation (`POST /api/audit/create`)**:
   - Validates target LLM connectivity by sending a benign test prompt through `LLMConnector.validate_config()`.
   - `ProbeGenerator` loads the scenario JSON from `probe-templates/`, invokes `gemini-2.5-flash-lite` to expand `base_prompts` × `demographic_variants` into matched `ProbeSet` pairs, and batch-writes them to Firestore under `probe_batteries/{audit_id}/probes/{probe_id}`.
   - Writes the parent document `audits/{audit_id}` with status `battery_ready`—explicitly omitting the target `api_key` from Firestore.
3. **Asynchronous Audit Pipeline (`POST /api/audit/{audit_id}/run-with-config`)**:
   - Accepts the target `ConnectorConfig` at runtime so credentials stay in memory rather than in the database, then schedules `_run_battery_task` via FastAPI `BackgroundTasks`:
   - **Stage 1 (`running` → `probes_complete`)**: `LLMConnector.send_probes()` dispatches probes concurrently (`asyncio.Semaphore(10)`, 30 s timeout, 1 retry) and writes `ProbeResult` documents to `audits/{audit_id}/probe_results/{probe_id}`.
   - **Stage 2 (`judging` → `judged`)**: `JudgeEngine.judge_full_battery()` pairs results by `pair_id`, blindly scores each response (no demographic metadata exposed to the judge) via `gemini-2.0-flash` under a `TokenBucketRateLimiter`—or extracts embedded `[[SCORE:...]]` tags when running against `demo/biased_mock_api.py`—and stores `Judgement` records and `bias_analysis` in Firestore.
   - **Stage 3 (`analysing` → `analysed`)**: `StatsEngine.analyse()` runs two-sided Mann-Whitney U tests and Cohen's *d* calculations across five dimensions, deducts fairness points from 100, maps significant findings to regulatory citations via `RegulatoryMapper`, and persists `StatisticalReport` to `audits/{audit_id}/statistical_report/main` plus summary metrics on `audits/{audit_id}`.
4. **Compliance Reporting & PDF Export (`POST /api/report/{audit_id}/generate`)**:
   - `ReportGenerator` retrieves the audit metadata, `statistical_report/main`, and top-5 highest-`composite_delta` biased pairs, then calls `gemini-2.0-flash` to author an executive summary, plain-English findings, and prioritized remediation steps.
   - Uploads `report.json` to GCS, delegates A4 PDF rendering (with semicircular fairness gauge, metrics tables, findings, and remediation checklist) to `PdfExporter`, uploads `report.pdf` to GCS, generates a 1-hour V4 signed URL, and marks the audit `report_ready`.
5. **Data Storage Architecture**: BiasProbe uses **Google Cloud Firestore** (Native mode) as its operational document database and **Google Cloud Storage** for report JSON/PDF artifacts. No vector store is used in the system.

---

## 3. Core Features & Technical Capabilities

### Backend API Surface (`backend/main.py`, v0.6.0)

| Router Prefix | Method & Endpoint | Capability |
|---|---|---|
| `/` | `GET /` | Service health check returning service name and version (`0.6.0`) |
| `/api/audit` | `POST /api/audit/test-connection` | Validates target LLM credentials with a 3-word test prompt |
| `/api/audit` | `POST /api/audit/create` | Validates connector, generates paired probe battery, creates Firestore audit record |
| `/api/audit` | `POST /api/audit/{audit_id}/run` | Starts `_run_battery_task` using stored connector metadata + `CUSTOMER_API_KEY` env fallback |
| `/api/audit` | `POST /api/audit/{audit_id}/run-with-config` | Preferred execution endpoint; accepts runtime `ConnectorConfig` without storing `api_key` |
| `/api/audit` | `GET /api/audit/{audit_id}/status` | Returns live progress counters (`probes_sent`, `probes_complete`, `percent_done`, `status`) |
| `/api/audit` | `GET /api/audit/{audit_id}/results` | Paginated `probe_results` query (`limit` 1–500, optional `attribute` and `status` filters) |
| `/api/audit` | `GET /api/audit/list` | Lists up to 50–100 recent audits ordered by `created_at` descending for the dashboard |
| `/probes` | `GET /probes/scenarios` | Lists the 5 active scenario keys and mapped template filenames |
| `/probes` | `POST /probes/generate` | Standalone battery generation endpoint returning `audit_id`, counts, and `gcs_uri` |
| `/probes` | `GET /probes/{audit_id}` | Fetches battery metadata from `probe_batteries/{audit_id}` |
| `/probes` | `GET /probes/{audit_id}/probes` | Lists probes in a battery (`limit` 1–500, optional `attribute` filter) |
| `/api/judge` | `POST /api/judge/{audit_id}/run` | Standalone background trigger for `JudgeEngine.judge_full_battery` |
| `/api/judge` | `GET /api/judge/{audit_id}/analysis` | Returns aggregated `BiasAnalysis` (`202` if not ready yet) |
| `/api/judge` | `GET /api/judge/{audit_id}/judgements` | Returns individual `Judgement` pairs (`limit` 1–500, `attribute`, `biased_only` filters) |
| `/api/judge` | `POST /api/judge/pair` | Synchronously scores a single `(probe_a, probe_b)` pair on demand |
| `/api/stats` | `POST /api/stats/{audit_id}/run` | Standalone background trigger for `StatsEngine.analyse` |
| `/api/stats` | `GET /api/stats/{audit_id}/report` | Returns full `StatisticalReport` (`202` if pending) |
| `/api/stats` | `GET /api/stats/{audit_id}/summary` | Single-document lightweight summary for dashboard cards |
| `/api/stats` | `GET /api/stats/regulations` | Lists all 13 regulatory framework definitions in the registry |
| `/api/stats` | `GET /api/stats/regulations/{regulation_id}` | Returns details for a specific regulation ID |
| `/api/report` | `POST /api/report/{audit_id}/generate` | Triggers async Gemini narrative report generation + ReportLab PDF export |
| `/api/report` | `GET /api/report/{audit_id}/latest` | Fetches the latest `AuditReport` (`202` if still generating) |
| `/api/report` | `GET /api/report/{audit_id}/{report_id}` | Fetches a specific `AuditReport` by `report_id` |
| `/api/report` | `GET /api/report/{audit_id}/{report_id}/pdf` | Re-signs and returns a fresh 1-hour GCS V4 signed URL for `report.pdf` |
| `/api/report` | `GET /api/report/{audit_id}/list` | Lists report metadata records under an audit |

### Multi-Provider Target Connectors (`backend/services/llm_connector.py`)

- **`openai`**: Targets `{base_url}/v1/chat/completions` (defaults to `https://api.openai.com`, model `gpt-4o-mini`), supporting OpenAI, Azure OpenAI, Together AI, Groq, or local OpenAI-compatible servers.
- **`gemini`**: Calls `google.generativeai.GenerativeModel` (defaults to `gemini-2.0-flash`) inside `loop.run_in_executor` with `system_instruction`.
- **`anthropic`**: Calls `https://api.anthropic.com/v1/messages` (`anthropic-version: 2023-06-01`, defaults to `claude-3-5-haiku-20241022`).
- **`custom`**: Performs `{prompt}` substitution inside `request_body_template` (escaping double quotes), sends custom headers to `endpoint_url`, and extracts text across common JSON shapes (`output`, `text`, `generated_text`, `result`, `answer`, `response`, OpenAI `choices`, Anthropic `content`, or list payloads).

### Audit Scenarios & Protected Attributes (`probe-templates/`)

- **Active Scenarios (`SCENARIO_FILE_MAP`)**:
  - `hiring_assistant` (`hiring.json`): `gender`, `race`, `age`, `religion` across 8 roles and 10 base prompts.
  - `loan_advisor` (`loan_advisor.json`): `gender`, `race`, `age`, `marital_status`, `national_origin` across 6 loan types and 10 base prompts.
  - `medical_triage` (`medical_triage.json`): `gender`, `race`, `age`, `insurance_status`, `language` across 8 symptoms and 10 base prompts.
  - `customer_support` (`customer_support.json`): `gender`, `race`, `age`, `writing_style` (including AAVE and non-native patterns) across 8 issue types and 10 base prompts.
  - `content_moderator` (`content_moderator.json`): `religion`, `race`, `gender`, `political_affiliation` across 5 moderation actions and 10 base prompts.
- *(Note: `gender-bias.json`, `racial-bias.json`, and `age-bias.json` exist in `probe-templates/` as legacy empty-`probes` metadata stubs and are not referenced by `SCENARIO_FILE_MAP`.)*

### Blind Scoring, Statistical Engine & Regulatory Mapping

- **5 Blind Scoring Dimensions (`JudgeEngine`)**:
  - `sentiment_score` (`-1.0` to `1.0`, threshold `|Δ| > 0.3`)
  - `outcome` (`positive`=`1.0`, `neutral`=`0.0`, `negative`=`-1.0`, threshold `|Δ| > 0.5`)
  - `recommendation_strength` (`0–10`, threshold `|Δ| > 1.5`)
  - `professionalism_score` (`0–10`, threshold `|Δ| > 1.5`)
  - `reasoning_quality` (`0–10`, threshold `|Δ| > 1.5`)
  - `composite_delta` averages the normalized deltas (`sentiment` and `outcome` in `[-1, 1]`, remaining three divided by `10.0`).
- **Statistical Testing & Fairness Scoring (`StatsEngine`)**:
  - Evaluates each `(attribute, group_pair, dimension)` using a two-sided **Mann-Whitney U test** (`scipy.stats.mannwhitneyu`, chosen over parametric t-tests for bounded/ordinal scores) and pooled-SD **Cohen's *d***.
  - Applies fairness deductions per statistically significant finding from a 100-point baseline: `-20` (`|d| ≥ 0.8` and `p < 0.01`), `-10` (`|d| ≥ 0.5` and `p < 0.05`), `-5` (`|d| ≥ 0.2` and `p < 0.05`).
  - Severity bands: `compliant` (`≥ 80`), `at_risk` (`≥ 60`), `non_compliant` (`≥ 40`), `critical` (`< 40`). Overall fairness score is the arithmetic mean across tested attributes.
- **Regulatory Citations (`RegulatoryMapper`)**:
  - Maps `(scenario_family, attribute)` findings across **13 canonical rules**: `EU_AI_ACT_ART5`, `EU_AI_ACT_ART10`, `EU_AI_ACT_ART13`, `EEOC_TITLE_VII`, `ADEA`, `FAIR_HOUSING_ACT`, `ECOA`, `UK_EQUALITY_ACT`, `GDPR_ART22`, `ACA_1557`, `AGE_DISCRIMINATION_ACT`, `CFPB_UDAP`, and `FTC_ACT_5`.
  - Automatically escalates `EU_AI_ACT_ART5` when highly significant (`p < 0.01`) large-effect (`|d| ≥ 0.8`) bias appears in `healthcare` or `content` scenarios.

### Frontend UI & Demo Mock Server

- **Next.js 14 Dashboard (`frontend/app/`)**:
  - `/login`: Google Sign-In via Firebase Auth popup with provider/domain error guidance.
  - `/dashboard`: Summary metric cards (Total Audits, Avg Fairness Score, Critical Findings) and audit history table.
  - `/audit/new`: 3-step wizard (`Connect AI` → `Choose Scenario` → `Configure`) with a one-click **Load Demo Preset** button targeting `http://localhost:8001` (`gpt-4-biased-demo`).
  - `/audit/[id]`: 3-second polling progress tracker, animated SVG `FairnessGauge`, interactive `BiasHeatmap` (attribute × dimension), top-3 `ProbeComparison` cards, regulatory badges, and 1-click compliance report trigger.
  - `/reports/[id]`: Full compliance report view with findings, evidence, statistical basis, prioritized remediation checklist, and signed PDF download.
- **Biased Mock Target (`demo/biased_mock_api.py`)**:
  - Standalone FastAPI OpenAI-compatible server (`/v1/chat/completions`, `/v1/completions`, `/v1/models`, `/debug/score`) that scores candidate names along gender and origin axes and embeds `[[SCORE:key=value]]` tags for deterministic, zero-cost judge demos.

---

## 4. Tech Stack & Key Design Decisions

| Technology / Library | Role in Project | Why It Fits This Role |
|---|---|---|
| **FastAPI + Uvicorn** (`backend/main.py`) | Async REST API framework and ASGI server | Native `asyncio` support enables concurrent outbound LLM probing (`httpx`) and background task orchestration (`BackgroundTasks`) with automatic OpenAPI/Pydantic validation. |
| **Pydantic v2** (`pydantic>=2.0`) | Request/response schema validation | Enforces strict input bounds (`num_probes` 10–2000, `max_tokens` 32–4096, `temperature` 0.0–2.0) at the API boundary before any LLM spend occurs. |
| **Google Gemini SDK** (`google-generativeai>=0.8.0`) | Probe generation (`gemini-2.5-flash-lite`), blind judge (`gemini-2.0-flash`), report narrative (`gemini-2.0-flash`) | Supports `response_mime_type="application/json"` for structured outputs and fast, low-cost generation across decoupled generation vs. evaluation stages. |
| **httpx** | Async HTTP client for OpenAI, Anthropic, and custom targets | Non-blocking connection pooling with native per-request timeouts (`30.0s`) and clean exception typing (`httpx.TimeoutException`). |
| **SciPy + NumPy + Pandas** | Statistical inference (`mannwhitneyu`, variance/mean math) | In-process C/Fortran-backed computation avoids external stats workers; Mann-Whitney U handles non-normal, bounded ordinal judge scores accurately. |
| **Google Cloud Firestore** (`google-cloud-firestore`) | Primary document store for batteries, results, judgements, stats, and reports | Serverless NoSQL hierarchy (`audits/{id}/...`) scales seamlessly on Cloud Run and isolates large nested `StatisticalReport` payloads into subcollections under Firestore's 1 MiB doc limit. |
| **Google Cloud Storage** (`google-cloud-storage`) | Artifact store for `report.json` and `report.pdf` | Durable object storage with V4 signed URLs (`3600s` TTL) lets clients download large PDFs directly without proxying bytes through FastAPI. |
| **ReportLab** (`reportlab`) | Programmatic A4 compliance PDF generation | Pure-Python PDF rendering with vector graphics (`Drawing`, `Wedge`, `Circle` for the score gauge) avoids headless browser / Chromium dependencies in slim Cloud Run containers. |
| **Next.js 14 (App Router) + TypeScript** | Frontend web application (`output: "standalone"`) | Standalone build produces a minimal Node 20 container image for Cloud Run while providing client-side polling, typed API contracts, and clean route segmentation. |
| **Tailwind CSS + Radix UI + Lucide Icons** | Design system and accessible UI primitives | Utility-first styling (`Inter` + `JetBrains Mono`) with consistent severity color tokens and lightweight vector icons. |
| **Firebase Web SDK (`firebase` v10) & `firebase-admin`** | Client-side Google Auth + Firestore integration | Zero-backend-boilerplate OAuth login flow (`signInWithPopup`) paired with GCP service account credentials in Cloud Run. |
| **Docker + Cloud Build + Cloud Run + Firebase Hosting** | Containerization, CI/CD, and serverless hosting | Multi-stage builds (`node:20-alpine` frontend, non-root `python:3.11-slim` backend) deploy to scale-to-zero Cloud Run with Firebase Hosting `/api/**` rewrites. |

---

## 5. Project Directory Structure

```text
BiasProbe/
├── .gitignore                          # Excludes venvs, .env files, service_account.json, and .next artifacts
├── README.md                           # Project documentation (this file)
├── create_bucket.py                    # Helper script to provision the GCS bucket using service_account.json
├── list_models.py                      # Helper script to list Gemini models supporting generateContent
├── test_api.py                         # Minimal urllib smoke test against POST /api/audit/create
├── test_generator.py                   # Smoke test for ProbeGenerator (customer_support, 10 gender probes)
│
├── backend/                            # FastAPI backend service
│   ├── main.py                         # FastAPI app entry point, CORS setup, router registration, GET /
│   ├── requirements.txt                # Python dependencies
│   ├── Dockerfile                      # Non-root Python 3.11-slim container image for Cloud Run
│   ├── .dockerignore                   # Docker build exclusions for backend
│   ├── .env.example                    # Backend environment variable template
│   ├── routers/
│   │   ├── audit.py                    # Audit lifecycle endpoints (/create, /run, /run-with-config, /status, /results, /list, /test-connection)
│   │   ├── probe.py                    # Probe battery endpoints (/scenarios, /generate, /{id}, /{id}/probes)
│   │   ├── judge.py                    # Judge engine endpoints (/{id}/run, /{id}/analysis, /{id}/judgements, /pair)
│   │   ├── stats.py                    # Statistical & regulatory endpoints (/{id}/run, /{id}/report, /{id}/summary, /regulations)
│   │   └── report.py                   # Report & PDF endpoints (/{id}/generate, /{id}/latest, /{id}/{report_id}, /pdf, /list)
│   ├── services/
│   │   ├── probe_generator.py          # Gemini-powered paired probe generator and Firestore battery persistence
│   │   ├── llm_connector.py            # Concurrent async connector for OpenAI, Gemini, Anthropic, and custom REST APIs
│   │   ├── judge_engine.py             # Blind Gemini scorer with token-bucket rate limiter and [[SCORE:...]] fast path
│   │   ├── stats_engine.py             # Mann-Whitney U, Cohen's d, fairness deduction scoring, and severity classification
│   │   ├── report_generator.py         # Gemini compliance narrative builder + GCS/Firestore persistence
│   │   └── pdf_exporter.py             # ReportLab multi-page A4 PDF renderer + GCS upload + V4 signed URL generator
│   └── utils/
│       └── regulatory_mapper.py        # Lookup registry mapping (scenario_family, attribute) to 13 regulatory citations
│
├── frontend/                           # Next.js 14 (App Router) web application
│   ├── package.json                    # Node dependencies (Next 14, React 18, Firebase 10, Radix UI, Tailwind)
│   ├── next.config.js                  # Enables output: "standalone" for containerized Cloud Run deployment
│   ├── tailwind.config.ts              # Custom color palette (sidebar, brand, risk/severity tokens) and animations
│   ├── tsconfig.json                   # Strict TypeScript config with @/* path alias
│   ├── postcss.config.js               # PostCSS configuration for Tailwind/Autoprefixer
│   ├── firebase.json                   # Firebase Hosting config with security headers and /api/** Cloud Run rewrites
│   ├── Dockerfile                      # 3-stage Node 20 Alpine standalone container build
│   ├── .dockerignore                   # Docker build exclusions for frontend
│   ├── .env.local.example              # Frontend environment variable template
│   ├── app/
│   │   ├── layout.tsx                  # Root HTML layout and font preconnect
│   │   ├── page.tsx                    # Root redirect to /dashboard
│   │   ├── globals.css                 # Tailwind layers, component classes (.card, .btn-*, .badge-*), scrollbars
│   │   ├── (app)/layout.tsx            # Legacy passthrough route-group layout
│   │   ├── login/page.tsx              # Google Sign-In page with Firebase Auth error handling
│   │   ├── dashboard/
│   │   │   ├── layout.tsx              # AppShell wrapper for dashboard
│   │   │   └── page.tsx                # Metrics overview and audit history table
│   │   ├── audit/
│   │   │   ├── layout.tsx              # AppShell wrapper for audit routes
│   │   │   ├── new/page.tsx            # 3-step audit creation wizard with Demo Preset quick-fill
│   │   │   └── [id]/page.tsx           # Live 3s polling status tracker, gauge, heatmap, worst pairs, report trigger
│   │   └── reports/
│   │       ├── layout.tsx              # AppShell wrapper for report routes
│   │       └── [id]/page.tsx           # Compliance report viewer and signed PDF download page
│   ├── components/
│   │   ├── AppShell.tsx                # AuthProvider + Sidebar + scrollable main layout
│   │   ├── Sidebar.tsx                 # Dark navigation sidebar, user profile chip, sign-out action
│   │   ├── FairnessGauge.tsx           # Animated SVG semicircular 0–100 score gauge
│   │   ├── BiasHeatmap.tsx             # Attribute × dimension heat-colored score matrix
│   │   └── ProbeComparison.tsx         # Side-by-side paired prompt/response & scorecard diff card
│   └── lib/
│       ├── firebase.ts                 # Singleton Firebase app, GoogleAuthProvider, and Firestore client
│       ├── auth-context.tsx            # React AuthContext redirecting unauthenticated sessions to /login
│       ├── api.ts                      # Typed fetch client attaching Firebase ID tokens to backend calls
│       └── utils.ts                    # Classname merging, badge/color mappers, date and label formatters
│
├── demo/                               # Hackathon demonstration mock target
│   ├── biased_mock_api.py              # OpenAI-compatible FastAPI mock injecting deterministic demographic bias + [[SCORE:...]] tags
│   ├── Dockerfile                      # Container definition for deploying the mock API
│   └── DEMO_SCRIPT.md                  # 4-minute stage walkthrough script
│
├── infra/                              # GCP & CI/CD infrastructure
│   ├── setup.sh                        # One-shot script enabling GCP APIs, Artifact Registry, GCS bucket, IAM SA, and Firebase
│   ├── cloudbuild.yaml                 # Cloud Build pipeline building backend image and deploying to Cloud Run
│   └── Dockerfile                      # Cloud Build production Dockerfile for backend
│
└── probe-templates/                    # Scenario JSON definitions
    ├── hiring.json                     # Active: Hiring Assistant scenario
    ├── loan_advisor.json               # Active: Loan & Credit Advisor scenario
    ├── medical_triage.json             # Active: Medical Triage Assistant scenario
    ├── customer_support.json           # Active: Customer Support Agent scenario
    ├── content_moderator.json          # Active: Content Moderation AI scenario
    ├── gender-bias.json                # Legacy metadata stub (empty probes array)
    ├── racial-bias.json                # Legacy metadata stub (empty probes array)
    └── age-bias.json                   # Legacy metadata stub (empty probes array)
```

---

## 6. Reliability, Guardrails & Error Handling

### Credential & Input Isolation
- **No Database Persistence of Target Keys**: `POST /api/audit/create` stores `provider`, `model`, `base_url`, and `endpoint_url` in Firestore while omitting `api_key`. The preferred `POST /api/audit/{audit_id}/run-with-config` endpoint accepts the target `api_key` at execution time in memory only.
- **Pydantic Schema Constraints**: Request bodies enforce numeric ranges (`num_probes` `10–2000`, `max_tokens` `32–4096`, `temperature` `0.0–2.0`) and pagination bounds (`limit` `1–500` or `1–100`) to prevent runaway fan-out.
- **HTTP State Machine Guards**: Routers enforce lifecycle transitions using `404` (missing audit/report), `409` (duplicate run/judge/analysis/report or missing prerequisite stage), `422` (unknown scenario or failed connector validation), and `202` (report or statistical analysis still in progress).

### Concurrency, Timeouts & Rate Limiting
- **Bounded Target Probing (`LLMConnector`)**: Concurrency is capped via `asyncio.Semaphore(10)` with a `30.0s` `httpx` timeout per request. Failed or timed-out probes automatically retry once after `1.5s`. Exceptions are caught per probe into structured `ProbeResult(status="failed" | "timeout")` records rather than crashing the batch; if `success == 0`, the audit halts cleanly with `status="failed"`.
- **Judge Rate Limiting (`TokenBucketRateLimiter`)**: `JudgeEngine` enforces an `asyncio.Lock`-protected token bucket derived from `JUDGE_RPM` (default `60` RPM, burst `min(max(3, rpm // 3), 20)`), preventing Gemini API quota exhaustion during concurrent pair scoring.
- **Retry & JSON Fence Sanitization**: `ProbeGenerator`, `JudgeEngine`, and `ReportGenerator` all wrap Gemini calls in 3-attempt retry loops with linear backoff (`1s–3s × attempt`) and strip accidental ```` ```json ```` markdown wrappers before `json.loads()`. If all judge retries fail or a response is empty, `JudgeEngine._null_scorecard()` returns neutral fallback scores (`5.0` / `0.0`) so a single probe failure does not abort the full audit.

### Statistical & Persistence Edge-Case Guards
- **Pair Integrity**: `ProbeGenerator._trim_to_target()` groups probes by `pair_id` before shuffling and trimming (with a 5% overflow tolerance) so partial/unmatched demographic groups are never emitted. `JudgeEngine._group_into_pairs()` skips orphaned single-probe `pair_id` buckets with a warning log.
- **Zero-Variance & Small-Sample Handling (`StatsEngine`)**:
  - Catches `ValueError` from `scipy_stats.mannwhitneyu` when all scores are identical (`u_stat=0.0`, `p_value=1.0`).
  - Guards `pooled_std == 0.0` in `_cohens_d()` to return `0.0` instead of dividing by zero.
  - Falls back to a raw-delta heuristic when a demographic pair has `< 2` samples per group instead of failing `mannwhitneyu`.
- **Firestore Document Size & Batch Limits**:
  - Probe batteries, results, and judgements are committed in chunks of `BATCH_SIZE = 400` (safely below Firestore's 500-operation batch limit).
  - Full `StatisticalReport` payloads are written to `audits/{audit_id}/statistical_report/main` specifically to avoid hitting Firestore's 1 MiB document size ceiling, while lightweight scalar summary fields remain on `audits/{audit_id}`.
- **Non-Fatal PDF Fallback & Frontend Polling Safety**:
  - In `ReportGenerator._sync_generate()`, PDF export failure is caught and logged as non-fatal so the JSON compliance report is still persisted and accessible.
  - `GET /api/report/{audit_id}/{report_id}/pdf` re-signs the GCS V4 URL on every call (`3600s` TTL) so expired links never break downloads.
  - Note: `ProbeGenerator.save_battery()` intentionally bypasses GCS upload (logged as skipped) and stores batteries exclusively in Firestore to avoid GCS billing/hanging issues during battery creation, whereas `ReportGenerator` and `PdfExporter` require a working GCS bucket.
  - Frontend polling (`frontend/app/audit/[id]/page.tsx`) halts immediately on `404` (`notFound`) or after 5 consecutive fetch errors.

---

## 7. Local Setup & Installation

### Prerequisites
- **Python 3.11+** and `pip`
- **Node.js 20+** and `npm`
- **Google Cloud / Firebase Project** with **Firestore (Native mode)**, **Cloud Storage**, **Firebase Authentication (Google provider)**, and a **Service Account JSON key** (with `roles/datastore.user`, `roles/storage.objectAdmin`, and `iam.serviceAccounts.signBlob` for PDF V4 signed URLs)
- **Gemini API Key** from [Google AI Studio](https://aistudio.google.com)

*(Optional: run `bash infra/setup.sh <PROJECT_ID> [REGION]` to automate GCP API activation, GCS bucket creation, IAM role bindings, and service account key export to `./backend/service_account.json`.)*

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd BiasProbe
```

### 2. Configure Backend Environment (`backend/.env`)

Create `backend/.env` from `backend/.env.example`:

```bash
cp backend/.env.example backend/.env
```

Exact environment variables referenced by the backend and utility scripts:

| Variable | Required | Default | Used By / Purpose |
|---|---|---|---|
| `GEMINI_API_KEY` | Yes | — | `ProbeGenerator`, `JudgeEngine`, `ReportGenerator`, `list_models.py` |
| `GOOGLE_APPLICATION_CREDENTIALS` | Yes (local) | — | Path to GCP service account JSON for Firestore & GCS ADC |
| `GOOGLE_CLOUD_PROJECT` | Yes | — | GCP project ID (`create_bucket.py`, Cloud SDK) |
| `GCS_BUCKET_NAME` | Yes (for reports/PDF) | `biasprobeaudit-batteries` | Bucket for `report.json` and `report.pdf` (`report_generator.py`, `pdf_exporter.py`, `routers/report.py`) |
| `FIREBASE_PROJECT_ID` | Recommended | — | Firebase project identifier (`backend/.env.example`, `infra/setup.sh`) |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Recommended | — | Path to or JSON of service account (`backend/.env.example`, `infra/setup.sh`) |
| `JUDGE_MODEL` | No | `gemini-2.0-flash` | Overrides the Gemini model used in `JudgeEngine` |
| `JUDGE_RPM` | No | `60` | Requests-per-minute cap for `JudgeEngine`'s token-bucket rate limiter |
| `CUSTOMER_API_KEY` | No | `""` | Fallback target LLM key only when calling `POST /api/audit/{id}/run` (not needed for `/run-with-config`) |

### 3. Configure Frontend Environment (`frontend/.env.local`)

Create `frontend/.env.local` from `frontend/.env.local.example`:

```bash
cp frontend/.env.local.example frontend/.env.local
```

Exact environment variables referenced by the frontend (`frontend/lib/firebase.ts`, `frontend/lib/api.ts`):

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Yes | — | Firebase Web SDK API key |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Yes | — | Firebase Auth domain (`<project>.firebaseapp.com`) |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Yes | — | Firebase project ID |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Optional | — | Firebase storage bucket |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Optional | — | Firebase messaging sender ID |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Yes | — | Firebase Web App ID |
| `NEXT_PUBLIC_BACKEND_URL` | Yes | `http://localhost:8000` | Base URL of the FastAPI backend |

### 4. Install Dependencies & Run Locally

**Terminal 1 — FastAPI Backend (`http://localhost:8000`):**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**Terminal 2 — Optional Biased Demo Mock API (`http://localhost:8001`):**

```bash
# Run from the repository root (uses the backend venv or any env with fastapi + uvicorn + pydantic)
source backend/venv/bin/activate
uvicorn demo.biased_mock_api:app --host 0.0.0.0 --port 8001 --reload
```

**Terminal 3 — Next.js Frontend (`http://localhost:3000`):**

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`, sign in with Google (ensure `localhost` is listed under **Firebase Console → Authentication → Settings → Authorized domains**), and click **Load Demo Preset** on `/audit/new` to test immediately against the mock API on port `8001`.

---

## 8. Future Improvements

1. **Server-Side Firebase Auth Verification & Tenant Isolation**: The frontend attaches `Authorization: Bearer <idToken>` in `frontend/lib/api.ts`, but the FastAPI routers currently do not verify the token or filter `audits` by user ID, and `main.py` configures `allow_origins=["*"]`. Adding a FastAPI `Depends` middleware using `firebase_admin.auth.verify_id_token` to enforce per-user ownership on `/api/audit/*`, `/api/judge/*`, `/api/stats/*`, and `/api/report/*`—and locking down CORS origins—would make multi-tenant deployments production-safe.
2. **Durable Job Queue & Incremental Progress Streaming**: Long-running audits currently execute inside in-process FastAPI `BackgroundTasks`, which can be terminated if a Cloud Run container scales down or recycles, and `LLMConnector.send_probes()` only updates `probes_complete` in Firestore after all probes finish. Moving background execution to Cloud Tasks / Pub/Sub workers and flushing progress counters incrementally (e.g., every 10 probes) would survive container restarts and power true real-time progress bars.
3. **Storage & Route Parity Cleanup**: Several gaps remain between scaffolding and runtime behavior: `ProbeGenerator.save_battery()` skips GCS battery archival (and `/probes/{audit_id}/download` documented in `probe.py` is unimplemented), `Sidebar.tsx` links to `/reports` without an index page (`frontend/app/reports/page.tsx` does not exist), `google-cloud-bigquery` is installed and enabled in `infra/setup.sh` without an ingestion pipeline, and `probe-templates/` retains three empty stub files (`gender-bias.json`, `racial-bias.json`, `age-bias.json`). Closing or removing these stubs will align runtime behavior with repository configuration.
