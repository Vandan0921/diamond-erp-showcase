# Diamond ERP (Pramukh Diamonds)

A full-stack, multi-role ERP platform for Android mobile and Windows desktop built for diamond manufacturing workshops (*karkhanas*).
It tracks rough-to-polished diamond production, inventory lineage, orders, jobwork billing, double-entry accounting, HR/payroll, and includes a multilingual (English, Hindi, Gujarati) voice-and-text AI assistant.

## Key Features

- **20-Step Diamond Manufacturing Pipeline:** Covers parcel purchase and confirmation, parcel merging, assorter assignment, cut and *kapan* tracking, packet assorting and self-referential splits, temporary *charni*, generic internal process tracking (Sarin, Teaching, 4P, Table, Wheel), expected and actual *takavari* (yield/recovery), final *charni*, lot creation, outside manufacturer issue/return, and jobwork billing/settlement APIs.
- **Inventory & Split Genealogy:** Search and filter diamonds across statuses and attributes, record parent-child split lineage across generations, maintain price history, manage reservations (with scheduled expiry cleanup), and keep a full status-change movement trail.
- **Commerce & Memo Tracking:** Purchase orders, sales orders, customer payments, and memo issue/return/sold/lost lifecycle tracking.
- **Double-Entry Accounting & Cash:** Automated balanced debit/credit journal postings for purchases, sales, payments, expenses, and salaries, alongside cash accounts, transfers, expense records, and 6-month retention archiving.
- **HR, QR Attendance & Payroll:** Worker records, certifications, process rates, salary advances, salary calculation records, worker self-service portal and notifications, and QR-code check-in with GPS geofencing and server-time clock-skew checks.
- **Role-Based Dashboards, Reports & Exports:** Role-specific mobile and desktop shells with charts, read-only database views, Excel exports (diamonds, sales, purchases, stock summary, trial balance, yield, attendance), and PDF generation (sales invoices, salary slips, payment receipts).
- **Bulk Import & Database Backups:** Allowlist-validated, atomic CSV/XLSX imports with downloadable templates, plus PostgreSQL backup creation and listing.
- **Multilingual AI Assistant & Voice:** Grounded text-to-SQL chat in English, Hindi, and Gujarati with speech-to-text and text-to-speech support, Gemini API key-rotation pool with cooldown failover, and bring-your-own-key (BYOK) routing across Gemini, Groq, OpenAI, Claude, and custom OpenAI-compatible endpoints.
- **Automated Background Jobs:** 7 scheduled jobs covering overdue memo/payment/jobwork alerts, hourly dashboard cache refresh, expired reservation cleanup, daily archiving, and periodic schema-change detection.
- **Mobile Operations UX:** Sideloaded Android APK auto-update flow (streaming or validated HTTPS redirect), global offline/no-internet overlay gate, adaptive status bar styling, English/Gujarati UI strings, and centralized haptic feedback.

## Tech Stack

- **Frontend (Mobile & Desktop):** Flutter 3.x (Dart), Provider (state management), Dio (HTTP client with JWT interceptors), SharedPreferences, Flutter Secure Storage, `fl_chart`, `mobile_scanner` (QR), `geolocator` (GPS), `speech_to_text`, `flutter_tts`, `connectivity_plus`, `window_manager`, `package_info_plus`, `open_filex`, bundled `NotoSansGujarati` font
- **Backend:** Python 3.11, FastAPI, Starlette middleware, Uvicorn, Pydantic v2, SQLAlchemy 2.0, Alembic, APScheduler
- **AI / ML & Voice:** Google Gemini (`google-genai`), Groq (`groq`), OpenAI (`openai`), Anthropic Claude (`anthropic`), custom OpenAI-compatible endpoints, grounded text-to-SQL compiler, self-adaptive schema discovery engine
- **Database:** PostgreSQL (`psycopg2-binary`) — cloud PostgreSQL (Neon) and local PostgreSQL with `public` and `archive` schemas, PL/pgSQL functions, and triggers
- **Documents, Security & Tools:** JWT (`python-jose`), bcrypt (`passlib`), SMTP email OTP delivery (Python stdlib), ReportLab (PDF), OpenPyXL (Excel), PyPDF2, `qrcode`, Pillow, `cachetools`, `pg_dump` backups, `pytest`, `httpx`, `flutter_test`, Render (backend hosting), Git and GitHub

## Architecture

The Flutter mobile and desktop clients communicate over HTTPS with a FastAPI REST backend through a singleton Dio client that attaches JWT bearer tokens and tenant headers and handles token refresh. Requests pass through audit and authentication middleware before reaching domain services, CRUD modules, and PostgreSQL.

```mermaid
flowchart TD
    Mobile["Flutter Mobile App (Android)"]
    Desktop["Flutter Desktop App (Windows)"]
    API["FastAPI Backend (Audit + Auth Middleware)"]
    Routers["Domain Routers (/api/v1) and AI Routers (/api/ai)"]
    Services["Domain Services (StockEngine, LedgerEngine, Genealogy, Import, PDF, Export)"]
    AI["AI Platform (Key Pool, BYOK Router, Text-to-SQL, DB Intelligence)"]
    Scheduler["APScheduler (7 Background Jobs)"]
    DB["PostgreSQL (Core + Archive + AI Tables)"]
    SMTP["SMTP Email Service (OTP Recovery)"]

    Mobile --> API
    Desktop --> API
    API --> Routers
    Routers --> Services
    Routers --> AI
    Routers --> SMTP
    Services --> DB
    AI --> DB
    Scheduler --> Services
    Scheduler --> AI
    Scheduler --> DB
```

For a deeper breakdown of layers, concurrency, security, and data flow, see [docs/architecture.md](docs/architecture.md).

## Main Workflow

The core diamond manufacturing flow tracks material from raw parcel purchase through finishing, outside jobwork, and yield reconciliation:

```mermaid
flowchart LR
    A["Purchase & Confirm Parcel"] --> B["Merge / Assign to Assorter"]
    B --> C["Create Cuts & Kapan Name"]
    C --> D["Assort into Packets & Splits"]
    D --> E["Temporary Charni"]
    E --> F["Sarin / Teaching / 4P Processes"]
    F --> G["Merge Cut & Expected Takavari"]
    G --> H["Final Charni & Create Lots"]
    H --> I["Table & Wheel Processes"]
    I --> J["Outside Manufacturer Issue & Return"]
    J --> K["Jobwork Billing & Actual Takavari"]
```

## Project Structure

High-level folder layout (folder names only; private source code is not included in this showcase):

- `backend/` — FastAPI server root containing app code, Alembic migrations, test suite, and deployment configuration.
- `backend/app/auth/` — JWT token handling, password hashing, RBAC permission definitions, and login/OTP recovery routes.
- `backend/app/middleware/` — Global authentication validation and request audit logging/telemetry middleware.
- `backend/app/routers/` — REST API modules covering inventory, manufacturing, commerce, accounting, HR, reports, imports, exports, backups, PDFs, worker portal, and app updates.
- `backend/app/models/` — SQLAlchemy ORM entity definitions across core ERP, manufacturing, accounting, and system domains.
- `backend/app/schemas/` — Pydantic request and response validation schemas.
- `backend/app/crud/` — Entity-level database access modules.
- `backend/app/services/` — Core business logic engines (stock movement locking, double-entry ledger, genealogy, PDF/Excel export, bulk import, email, notifications, backups).
- `backend/app/scheduler/` — APScheduler configuration and 7 recurring background jobs.
- `backend/app/ai/` — Multilingual AI assistant, voice routes, grounded text-to-SQL compiler, schema intelligence engine, multi-provider LLM registry, Gemini key-rotation pool, alerts, workflows, and governance layers.
- `backend/alembic/` — Versioned database schema migrations.
- `backend/tests/` — Automated backend test suite covering RBAC, key rotation, BYOK fallback, text-to-SQL safety, and workflows.
- `pramukh_diamonds/lib/core/` — Shared Flutter networking, themes, constants, localization strings, haptics, offline gate, and status bar helpers.
- `pramukh_diamonds/lib/models/` — Dart data models matching backend API schemas.
- `pramukh_diamonds/lib/services/` — API service clients wrapping REST and AI endpoints.
- `pramukh_diamonds/lib/providers/` — Provider state classes coordinating UI screens and backend data.
- `pramukh_diamonds/lib/mobile/` — Role-based Android shells and feature screens (Owner, Karkhana Head, Assorter, Worker, System Admin).
- `pramukh_diamonds/lib/desktop/` — Windows desktop shells and screens (Karkhana Head V2 and Admin).
- `pramukh_diamonds/lib/shared/` — Shared cross-role screens and reusable widgets.
- `docs/` — Showcase architecture documentation (private project also keeps reference, audit, and QA docs).
- `screenshots/` — Showcase screenshots folder (see checklist inside).

## Screenshots

Screenshots are stored in `screenshots/`. See [screenshots/SCREENSHOTS_NEEDED.md](screenshots/SCREENSHOTS_NEEDED.md) for capture guidelines.

- `screenshots/01-login-and-splash.png` — Branded launch experience and login screen
- `screenshots/02-owner-dashboard.png` — Owner mobile dashboard with KPIs and navigation
- `screenshots/03-karkhana-manufacturing-flow.png` — Karkhana Head manufacturing workflow tracking parcels, cuts, packets, and lots
- `screenshots/04-assorter-parcels-cuts.png` — Assorter screen for parcel handling, cut creation, and assorting submission
- `screenshots/05-worker-qr-attendance.png` — Worker self-service view and QR attendance check-in screen
- `screenshots/06-ai-assistant-chat.png` — Multilingual AI assistant chat interface (English/Hindi/Gujarati)
- `screenshots/07-accounting-and-reports.png` — Financial reporting, ledger/payment tracking, or export view
- `screenshots/08-desktop-karkhana-shell.png` — Windows desktop shell for workshop operations

## Scale Snapshot (Private Repository)

- **Backend:** 61 REST routers, 52 ORM models, 49 Pydantic schemas, 48 CRUD modules, 15 domain services, 41 Alembic migrations, and 99 `test_*.py` test files
- **API & Schema:** 721 route decorators across core ERP (404) and AI platform (317); 85 SQLAlchemy table declarations (71 core, 14 AI); 80 tables, 83 functions, and 72 triggers in the baseline SQL schema
- **Frontend:** 475 Dart files across mobile (195), desktop (107), models (52), services (51), providers (29), core (27), shared (12), and features (1), plus 7 Flutter test files

## My Role

I architected and developed Diamond ERP end-to-end across the FastAPI backend, PostgreSQL schema, Flutter Android and Windows clients, and the embedded AI assistant platform.
Through this project, I gained hands-on experience designing multi-role RBAC systems, deadlock-safe inventory locking, double-entry accounting engines, geofenced QR attendance, multi-provider LLM key rotation with failover, and non-blocking startup warm-up against cloud PostgreSQL.
TODO: Add personal timeline, team context, or portfolio background you want to highlight.

## Status

- **Complete / Substantially Working:** Backend ERP API covering manufacturing, inventory, orders, memo, accounting, HR, reports, PDF/Excel export, bulk import, and worker portal; JWT auth, RBAC, and OTP recovery logic; Owner, Karkhana Head, and Assorter mobile workflows; QR attendance permission flow; APK auto-update flow; global offline gate; adaptive status bar; logout/back-stack handling; and role-gated AI assistant access.
- **In Progress / Known Gaps:** Wiring already-built System Admin mobile screens (Users, Roles, Audit Logs, Backups, Settings) into the admin shell to replace placeholder routes; adding a backend `/settings` router and replacing the frontend stub; adding a database backup restore endpoint; aligning client-side permission checks with backend admin bypass rules; building UI screens over the existing manufacturer jobwork billing settlement APIs and error-log endpoints; completing the Worker "My Work" screen; retiring or re-scoping the obsolete Branch Manager stub screens; and finishing production SMTP configuration and deploy sync.

---

Source code is private. Available for review on request.

## Contact

- **Email:** TODO — add your email address
- **LinkedIn:** TODO — add your LinkedIn profile URL
- **GitHub (Showcase Repo):** TODO — add the public showcase repository URL once published
