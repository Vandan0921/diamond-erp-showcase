# Diamond ERP (Pramukh Diamonds)

A full-stack, multi-role ERP platform for Android mobile and Windows desktop built for diamond manufacturing workshops (*karkhanas*).
It tracks rough-to-polished diamond production, inventory lineage, orders, jobwork billing, double-entry accounting, HR/payroll, and includes a multilingual (English, Hindi, Gujarati) voice-and-text AI assistant.

[Features](#key-features) • [Tech Stack](#tech-stack) • [Architecture](#architecture) • [Workflow](#main-workflow) • [Screenshots & UI](#screenshots--ui-showcase) • [Structure](#project-structure) • [Scale](#scale-snapshot-private-repository) • [Status](#status) • [Contact](#contact)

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
- `screenshots/` — Showcase UI screenshots (Android mobile & Windows desktop).

## Screenshots & UI Showcase

> All screenshots use demo/test accounts (`Demo Owner`, `Demo Karkhana Head`, `Demo Assorter`, `QA Supplier Ltd`, `KP-TEST-001`) with sensitive coordinates blurred.

**Flow:** Launch & Auth → Owner → Karkhana Head (Mobile & Desktop) → Assorter & Worker → Shared AI & Security

**Quick Jump:** [Launch & Auth](#1-launch-onboarding--login) • [Owner](#2-owner-experience-mobile) • [Karkhana Head (Mobile)](#3-karkhana-head-experience-mobile) • [Karkhana Head (Desktop)](#4-karkhana-head-experience-windows-desktop) • [Assorter & Worker](#5-assorter--worker-experience-mobile) • [Shared Features (AI & Security)](#6-shared-features-across-roles)

---

### 1. Launch, Onboarding & Login

![Splash, Onboarding & Login Screens](screenshots/01-login-and-splash.png)

- **Splash Screen:** Branded **Pramukh Diamonds** emblem on a light gradient canvas with `DIAMOND ERP` footer.
- **Onboarding Screen:** Dark manufacturing visual featuring *"From rough to polish, live — One connected workshop system."*, 4-step carousel pagination indicators, and primary **`Get Started →`** CTA (*"Secure access to your diamond business"*).
- **Login Screen:** Split hero banner (*"Every Stone. Every Record. In Control."*) above a rounded `Welcome Back` sheet with **`USERNAME OR WORK EMAIL`** and **`PASSWORD`** inputs (with visibility toggle), **`Forgot Username?`** and **`Forgot Password?`** recovery links, **`Sign In →`** button, and `SECURE ENTERPRISE ACCESS` badge.

---

### 2. Owner Experience (Mobile)

#### 2a. Dashboard, Payables & Sidebar Drawer

![Owner Mobile Dashboard, Payables & Sidebar Drawer](screenshots/02-owner-dashboard.png)

- **Header:** Circular avatar (`D`) with live green status dot opening the sidebar drawer, pill-framed **AI Assistant** shortcut (sparkle icon) and **Notifications** bell; switches to a compact floating pill header (`D | Pramukh Diamonds | Bell`) on scroll.
- **Bottom Navbar (5 Tabs):** `Home` • `Stock` • `Money` • `Reports` • `More`
- **Dashboard Overview (Top):**
  - `ACTION REQUIRED` carousel card (`0 Approvals · 0 Queries`, *"Pending owner sign-off and response"*, `Tap to view →`).
  - KPI split card: **`READY STOCK`** (`20` ready, `134 In Factory`) and **`LIVE WORKERS`** (`0 / 196`).
  - Quick action bar: **`Buy Packet`** • **`Merge`** • **`Assign`** • **`Payment`** • **`Receive`**.
  - **`THIS WEEK`:** `Purchased Weight` card (`58.0 ct` / `Today 58.0 ct`) with interactive line chart.
- **Dashboard (Scrolled):**
  - Weekly `Purchased Weight` chart (`Mon`–`Sun`).
  - **`SUPPLIER PAYABLES`** (`View All →`) with status chips: `Due Today ⚠️` (`P-2026-0005 CVD Parcel`) and `Overdue` (`P-2026-0004 Natural Parcel`).
  - **`QUICK UTILITY TOOLS`:** `Rate Calc` • `Stock PDF` • `Worker Msg` • `Party Ledger`.
  - **`HISTORY`** activity feed (`View All →`, e.g., `Purchased Packet Parcel`, `Combined into production lot`).
- **Sidebar Drawer:** Profile header (`Demo Owner`, `Owner` role badge), **Account** (`Profile`, `Settings`, `Change Password`), **Support** (`Help & Support`, `About App`), **`Logout`** action button, and footer (`Version 1.0.0 — Pramukh Diamonds`).

#### 2b. Parcel Purchase Entry (`Sauda Slip`)

![Owner Purchase Entry — Sauda Slip & Supplier Selection](screenshots/02b-owner-purchase-entry.png)

- **Header:** Pill-styled top bar with Back button, **`Purchase Entry`** title, and AI Assistant icon shortcut.
- **Live `SAUDA SLIP` Preview Card:** Dynamically reflects `Suppliers` (`QA Supplier Ltd`), `Dalal` (optional), `Diamond Type` (`Natural` / `CVD`), `Total Carat` (`58 ct`), `Rate / Carat` (`₹145 /ct`), date (`Today`), and auto-calculated **`Total Amount`** (`₹8,410`).
- **Parties & Entry Form:** `SUPPLIERS` selector (`QS` badge, checked state), optional `DALAL` dropdown (`Select Dalal`), `Total Carat` & `Rate / Carat` inputs, `Natural` / `CVD` segmented toggle, date picker (`Today`), optional `Remarks`, and pinned **`Save Purchase`** CTA.

#### 2c. Owner Reports (`Main Stock`, `4P` & `OUT`)

![Owner Reports — Main Stock, 4P & OUT Breakdown](screenshots/07-accounting-and-reports.png)

- **Header:** Pill-styled Back button, **`Reports`** title, and AI Assistant shortcut.
- **Bottom Navbar (5 Tabs):** `Home` • `Stock` • `Money` • **`Reports`** • `More`.
- **Category Tabs:** `Dalal` | `Supplier` | **`Main Stock`**.
- **Summary Card:** **`1028`** (`Completed Output`), **`WEIGHT`** (`152.50 ct`), **`TAIYYAAR`** (`24`), and **`MANUFACTURER`** (`560`).
- **Breakdown Filters & Cards:** `All` • `4P` • `OUT` filter chips with mini visual distribution bars for **`4P`** (`828 pcs`, `122.50 ct`, `49 process runs`) and **`OUT`** (`200 pcs`, `30.00 ct`, `12 process runs`).

---

### 3. Karkhana Head Experience (Mobile)

#### 3a. Pipeline Dashboard, Stock Explorer & Parcel Journey

![Karkhana Head — Pipeline Dashboard, Stock Explorer & Parcel Journey](screenshots/03-karkhana-manufacturing-flow.png)

- **Header:** Avatar (`D`) with status dot, AI Assistant shortcut, and Notifications bell (sub-screens use a pill header with Back button + centered screen title).
- **Bottom Navbar (5 Tabs):** `Home` • `Stock` • `Workers` • `Reports` • `More` *(floating live indicator strip above navbar: `Aaj: 0 active`)*.
- **Dashboard (`Packet Pipeline` / `Lot Pipeline`):**
  - Top status summary bar: `Present` (`0/0`) • `Active` (`0`) • `On Hold` (`7`) • `Expense` (`₹0`), plus clickable alert banner (`7 on hold`).
  - Segmented toggle: **`Packet Pipeline`** | **`Lot Pipeline`**.
  - Stage cards: **`Assorting Inbox`** • **`Charni`** • **`Sarin`** • **`Teaching`** • **`4P Laser`** • **`Cut Merge`**.
- **Stock Explorer:**
  - Search bar (`Search parcel, kapan or packet...`) and status filter chips: `All` • `Running` • `Overdue` • `On Hold` • `Idle` • `Ready`.
  - Summary KPIs: `KAPANS` • `RUNNING` • `OVERDUE` • `READY`.
  - `ATTENTION` cards highlighting kapans on hold (`KP-TEST-001`, linked parcel `P-2026-0001`, lots `LOT-1C4734` / `LOT-2882A7`).
  - **`Process Load`** bar chart (`Sarin`, `Teach`, `4P`, `Table`, `Wheel`, `Mfr`).
- **Parcel / Kapan Journey Modal (`KP-TEST-001`):**
  - Header showing Cut, parent Parcel, remarks, and status (`Created` / `Ready`).
  - End-to-end horizontal progress stepper: **`Sort → Sarin → Teach → 4P → Table → Wheel → Lots → Mfr → Ready`**.
  - Metrics: `MAIN KAPAN` (`50.00 ct`), `PCS` (`6445`), `PACKETS` (`0`), `LOTS` (`195`), and `TAIYYAR / FINISHED` (`946.97 ct`).
  - Expandable `PACKETS` and `LOTS` sections with `tap for journey` drill-downs.

#### 3b. Reports Studio, Workers & Attendance

![Karkhana Head — Reports Studio, Workers & Attendance](screenshots/03b-karkhana-reports-and-workers.png)

- **Reports Studio:**
  - Date range selector: `Today` • `7 Days` • `14 Days` • `30 Days`.
  - KPI strip: `PRESENT` • `OUTPUT CT` (`35.0`) • `LOSS CT` (`0.0`) • `ON FLOOR`.
  - **`175 PCS returned`** stage bar chart: `Assorting` • `4P` (`125`) • `OUT` (`50`) • `Sarin` • `Teaching` • `4P Laser` • `Table` • `Wheel` • `Mfg`.
  - Active floor load (`55 jobs on floor` — `Mfg`) and **`Top workers by carats`** leaderboard (`#1`, `#2`, anonymized worker codes).
- **Workers Overview:**
  - Header with Back & **Add Worker** icon; search (`Search name, phone or process...`).
  - Process filter pills: `All` • `Sorting` • `Sarin` • `Teaching` • `4P` • `Table` • `Wheel`.
  - KPIs (`WORKERS`, `PRESENT`, `ABSENT`, `ADV DUE ₹87.5k`), daily status bar chart (`Pre`, `Half`, `Abs`, `Lev`, `Hol`), primary **`Mark Attendance`** CTA, and payroll quick actions: **`Calculate`** • **`Records`** • **`Advances`** • **`Pay Salary`**.
- **Attendance Tracker:**
  - Blue date summary card (`Sunday, 20 Dec`, `Total 196`, `Present 0`, `Absent 196`, progress bar) + warning banner (`196 workers haven't checked in`).
  - Quick tiles: **`Approvals`** • **`Workers`** • **`Leaves`** • **`Report`** + **`Mark All`** button.
  - Status tabs: `All` • `Present` • `Half Day` • `Absent` • `Holiday` • `Leave` and process-grouped worker rows (`SORTING`, `SARIN`, etc.).

#### 3c. Sidebar Drawer & GPS Geofence Setup

![Karkhana Head — Sidebar Drawer & Geofence Location Setup](screenshots/03c-karkhana-geofence-and-drawer.png)

- **Sidebar Drawer:** Profile banner (`Demo Karkhana Head`, `Karkhana Head` badge), **Account** (`Profile`, `Settings`, `Change Password`, **`Karkhana Location — Attendance geofence setup`**), **Support** (`Help & Support`, `About App`), **`Logout`**, and app version footer.
- **Karkhana Location (Geofence Setup):**
  - Header: Back button, **`Karkhana Location`**, Refresh icon.
  - Status card: **`Geofence Active`** (`200m radius point saved`) with `SAVED`, latitude *(blurred for privacy)*, and `200m` chips.
  - **`STEP 1 · CAPTURE LOCATION`** — **`Use Current Location`** GPS button.
  - **`STEP 2 · ALLOWED DISTANCE`** — radius selector (`100m` • `200m` • `500m`).
  - **`Update Karkhana Location`** save button and policy note explaining QR attendance geofence enforcement + manual fallback.

---

### 4. Karkhana Head Experience (Windows Desktop)

![Windows Desktop Shell — Overview Dashboard & Diamond Flow Pipeline](screenshots/08-desktop-karkhana-shell.png)

- **Window Title Bar:** Dark branded header (`Pramukh Diamonds`), notification bell, user initials badge (`DH`), and custom Windows minimize/maximize/close controls.
- **Top Ribbon Navigation (14 Modules):** `Dashboard` • `Assorting` • `Process` • `Merge` • `Final Charni` • `Lots` • `Production` • `Manufacturer` • `Stock` • `Workers` • `Attendance` • `Salary` • `Expenses` • `Reports`.
- **Dashboard Sub-Ribbon Actions:** `Overview` • `Pending` • `Live Status` • `Activity` • `Stock`.
- **Multi-Tab Workspace Strip:** Openable/closable tabs (`Dashboard` × • `Dash Pending` × • `Dash Live` × • `Dash Activity` × • `Dash Stock` ×) plus date selector (`20/12/2026`).
- **Overview KPI Row (6 Cards):** `Rough Stock` (`20 pcs`) • `Active Lots` (`0`) • `Planning Pending` (`134`) • `In Manufacturing` (`0 pcs`) • `Workers` (`196`) • `Sold Diamonds` (`2 pcs`).
- **`Diamond Flow Pipeline` (`● Live`):** Visual stage tracker across **`Parcel` (`197 pcs`) → `Charni` (`0 pcs`) → `Kapaan` (`0 pcs`) → `Lot` (`97 pcs`) → `Production` (`0 pcs`) → `Stock` (`20 pcs`) → `Job Out` (`60 pcs`)**.
- **Analytics Row:** `Production Trend (7 Days)` line chart and `Stock Distribution` pie chart.

---

### 5. Assorter & Worker Experience (Mobile)

#### 5a. Assorter Dashboard

![Assorter Dashboard — Parcels, Cuts & Weekly Throughput](screenshots/04-assorter-parcels-cuts.png)

- **Header:** Profile avatar (`D`), AI Assistant shortcut, Notifications bell, greeting (`GOOD AFTERNOON — Demo Assorter`), date, and quick **`Check In`** pill (fingerprint icon).
- **Bottom Navbar (5 Tabs with Center Action):** `Home` • `Parcels` • **`Scan`** (raised circular QR button) • `Assorting` • `More`.
- **Dashboard Cards:**
  - KPI strip: `IN HAND` (`0.0 CRT`) • `CUTS TODAY` (`0.0 CRT split`) • `SORTED TODAY` (`0 pcs graded`) • `HOURS TODAY` (`shift ledger`).
  - Status banner: `ALL CLEAR — Ledger Balanced` (*"No pending work right now"*).
  - **`Weekly Throughput`** chart (`Cuts` vs `Sorted`, last 7 days) and **`Recent Journal`** (`Trace All →`).

#### 5b. QR Attendance Check-In Flow & History

![Worker & Assorter QR Attendance Flow — Scan, Confirm, Check-In & History](screenshots/05-worker-qr-attendance.png)

- **Step 1 — QR Scanner (`Mark Attendance`):** Dark camera viewfinder with blue targeting brackets, animated red scan line, *"Align QR Code within targets"*, and bottom **`Attendance Instructions`** sheet (fit QR inside brackets, wait for haptic confirmation, keep lens clean).
- **Step 2 — Confirmation Dialog:** Blurred background with centered **`Confirm Attendance`** modal (*"Are you sure you want to log your attendance for today?"*), `Cancel` and **`Confirm`** buttons.
- **Step 3 — Success Feedback:** Green checkmark confirmation — **`Check-In Successful!`** (*"Welcome, Demo Assorter! You are marked present for today."*), **`Back to Dashboard`** button, and `Scan Again` action.
- **Step 4 — Attendance History (`My Attendance`):**
  - Top tabs: `Today` | **`History`**; range switcher: `Week` | **`Month`** | `Custom`; date picker (`21 Nov 2026 – 20 Dec 2026`, `Change >`).
  - Summary KPIs: `Total Hours` (`0.0h`) • `Present Days` (`1`) • `Avg / Day` (`0.0h`).
  - **`Hours Graph`** trend card and **`Attendance Logs`** list showing date, `In` / `Out` timestamps, and approval status (`Pending Approval`).

---

### 6. Shared Features Across Roles

#### 6a. Pramukh AI (Multilingual Voice & Text Assistant)

![Pramukh AI — Multilingual Assistant Home, Clarification, Grounded Stock Reply & Attendance Query](screenshots/06-ai-assistant-chat.png)

- **Header:** Back button, **`Pramukh AI`** badge with active model subtitle (`gemini-flash-latest`), **Chat History / Saved** icon, and **Provider / Model Settings** icon.
- **Bottom Input Bar:** **`+`** attachment/action button, multilingual prompt field (*"Speak or type in Hindi / Gujarati..."* / *"Ask about workers, stock or salary..."*), and **Voice Microphone** button.
- **Home Screen:** Centered sparkle emblem, *"How can I help you today? — Ask about workers, stock, salary or reports"*, and one-tap suggestion chips (`Show today's attendance`, `How many workers are absent today?`, `Show today's stock overview`, `Who is absent today?`).
- **Smart Clarification (Hinglish):** When asked an ambiguous query (`Show today's stock overview`), Pramukh AI asks a natural follow-up in Hinglish: *"Stock se aap available stock, production stock, completed stock, ya worker-wise stock me se kiski baat kar rahe hain?"*
- **Grounded Live ERP Data Reply:** After clarifying `available stock`, returns structured real-time metrics (`Total Diamonds: 199 pcs`, `Total Carat Weight: 255.955 cts`, `Total Stock Value: ₹19,14,000.00`, `Total Parcels: 168 parcels`) and offers deeper breakdowns by shape, charni/sieve size, or lot.
- **Attendance Query:** Handles direct HR lookups (`How many workers are absent today?` → `"There are currently 0 attendance logs."`).

#### 6b. Account Security (`Change Password`)

![Shared Account Security — Change Password Screen](screenshots/09-change-password.png)

- **Header:** Pill-styled top bar with Back button and centered **`Change Password`** title (shared across Owner, Karkhana Head, Assorter, and Worker roles).
- **Form Card:** `Current Password`, `New Password`, and `Confirm New Password` inputs with visibility toggles, live password rule checklist (*Minimum 6 characters*, *At least one capital letter*, *At least one number or symbol (!@#$&\*)*), and full-width **`Update Password`** CTA.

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
