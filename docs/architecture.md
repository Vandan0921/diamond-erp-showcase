# Diamond ERP — Architecture Overview

This document describes the architecture, module responsibilities, security model, AI subsystem, and data flows of Diamond ERP (Pramukh Diamonds) without exposing private source code.

## High-Level Design

Diamond ERP uses a client-server architecture with:
- A cross-platform **Flutter** client targeting **Android** (mobile operations across roles) and **Windows** (desktop workshop and admin operations).
- A **FastAPI** backend exposing versioned REST endpoints under `/api/v1` and AI platform endpoints under `/api/ai`.
- A **PostgreSQL** database (hosted on Neon for cloud deployments and local PostgreSQL for development) separated into `public` and `archive` schemas, backed by PL/pgSQL functions and triggers.
- An **APScheduler** background worker running inside the FastAPI process lifecycle for recurring maintenance, cache refresh, archiving, and overdue alerts.

## Request & System Flow

```mermaid
flowchart TD
    Client["Flutter Client (Dio Singleton, MultiProvider)"]
    CORS["CORS Middleware"]
    Audit["AuditMiddleware (audit.log, activity_logs, telemetry)"]
    Auth["AuthMiddleware (JWT Validation, User & Role Context)"]
    ERP["Core ERP Routers (/api/v1/*)"]
    AIAPI["AI Platform Routers (/api/ai/*)"]
    Domain["Domain Services (StockEngine, LedgerEngine, Concurrency, Genealogy)"]
    AIEngine["AI Core (Key Pool, BYOK Router, Text-to-SQL, DB Intelligence)"]
    PG["PostgreSQL (Neon / Local)"]
    Jobs["APScheduler (7 Jobs)"]

    Client --> CORS
    CORS --> Audit
    Audit --> Auth
    Auth --> ERP
    Auth --> AIAPI
    ERP --> Domain
    AIAPI --> AIEngine
    Domain --> PG
    AIEngine --> PG
    Jobs --> Domain
    Jobs --> AIEngine
    Jobs --> PG
```

## Module Responsibilities

### Backend API & Middleware (`backend/app/`)
- **Entrypoint & Lifespan:** Initializes logging, registers all ERP and AI routers, configures custom OpenAPI OAuth2 bearer docs, exposes liveness/readiness/health probes, starts APScheduler, and triggers AI cache warm-up on a background daemon thread so HTTP binding is never blocked by remote schema reflection.
- **Audit Middleware:** Measures request latency, logs access details (method, path, user ID if present, client IP, status code, duration) to audit logs, records mutating requests (POST/PATCH/PUT/DELETE) into the `activity_logs` table, and emits latency/error/throughput telemetry metrics.
- **Auth Middleware:** Rejects unauthenticated requests with HTTP 401 outside explicit public paths (login, refresh, password/username recovery, app-update check/download, health/docs), verifies access-token type, checks that the user is active and role exists, and attaches normalized permissions to request state.

### Authentication & Role-Based Access Control (`backend/app/auth/`)
- Uses JWT access tokens (30 minutes) and refresh tokens (7 days) with bcrypt password hashing.
- Defines default permissions for 7 roles: System Admin, Owner, Karkhana Head, Branch Manager (legacy/stub), Assorter, Dalal, and Worker.
- Supports JSONB role permissions with module/action checks and name-based super-admin bypass on the backend.
- Password recovery generates a cryptographically random 6-digit OTP, stores its SHA-256 hash with a 10-minute TTL, enforces a 60-second resend cooldown and 5-attempt limit, validates registered email format before sending, masks the destination email for confirmation, and delivers branded emails over SMTP.

### Domain Services (`backend/app/services/`)
- **StockEngine:** Centralizes status transitions across purchases, sales, memos, reservations, and movements. Creates `DiamondMovement` audit records and triggers ledger postings.
- **Concurrency Protection:** Acquires PostgreSQL row-level `SELECT ... FOR UPDATE` locks before mutating diamond records. Batch locking sorts diamond UUIDs first to prevent deadlocks and double-booking.
- **LedgerEngine:** Posts balanced double-entry journal entries (debits and credits across Asset, Liability, Revenue, and Expense accounts) for purchases, sales, payments, expenses, and salaries.
- **Genealogy Service:** Tracks multi-generation parent-child diamond split relationships and builds lineage trees.
- **Bulk Import Service:** Provides CSV/XLSX templates and atomic all-or-nothing imports gated by entity field allowlists, role permissions, file size limits, and extension checks.
- **PDF & Excel Services:** Uses ReportLab to render A4 invoices, salary slips, and payment receipts on the fly, and OpenPyXL to export diamonds, sales, purchases, stock summaries, trial balances, yield reports, and attendance reports.
- **Backup Service:** Runs `pg_dump` in custom format via subprocess, passing credentials through `PGPASSWORD` in the environment (never on the command line or in logs) and safely parsing percent-encoded URLs.

### Manufacturing & Inventory Data Model (`backend/app/models/`, `full_schema.sql`)
- Core manufacturing tracks `parcels` → `cuts` (*kapan*) → `packets` (with self-referential parent packet splits) → `process_transactions` (polymorphic across Packet/Lot for Sarin, Teaching, 4P, Table, Wheel, and Outside steps) → `takavari` (expected vs actual recovery) → `charni_entries` → `lots` → `manufacturer_issues` and billing.
- Separate commerce and finance tables track `diamonds`, `diamond_genealogy`, `diamond_price_history`, `diamond_reservations`, `diamond_movements`, purchase/sales orders, memos, payments, accounts, journal entries, cash accounts/transfers, expenses, attendance, salary advances, and salary records.
- Historical records move to the `archive` schema through a scheduled PostgreSQL retention function.

### QR Attendance & Anti-Tamper Controls (`worker_checkin`)
- Generates and verifies configurable QR payloads stored in `system_settings`.
- Applies GPS geofencing (default 200 m radius around the workshop) using client coordinates from Flutter `geolocator`.
- Uses server time (`Asia/Kolkata`) as the source of truth whenever device clock skew exceeds 5 minutes, preventing workers from backdating check-ins.

### Embedded AI Assistant Platform (`backend/app/ai/`)
- **Multi-Provider Registry & BYOK:** Supports Google Gemini, Groq (Llama), OpenAI GPT, Anthropic Claude, and arbitrary OpenAI-compatible endpoints (such as custom gateways). Users can supply their own key when the free-tier pool is exhausted.
- **Gemini Key-Rotation Pool:** Owns multiple Gemini clients, rotates round-robin under an `asyncio.Lock` for concurrency safety, transparently fails over on HTTP 429 rate limits, applies escalating per-key cooldowns (2m → 5m → 15m → 30m cap), and emits masked-key switch events for admin usage monitoring without ever logging raw API keys.
- **Grounded Text-to-SQL & DB Intelligence:** Reflects live PostgreSQL tables, columns, enums, and relationships into a cached catalog (`DatabaseIntelligenceEngine`) and compiles validated SQL queries (`EnterpriseSQLCompiler`, `JoinOptimizer`, `ParameterBuilder`, `SQLValidator`).
- **Voice Pipeline:** Exposes speech-to-text, text-to-speech, and round-trip voice chat endpoints with safeguard checks, paired with on-device Flutter `speech_to_text` and `flutter_tts`.
- **Extended Enterprise Layers:** Includes modules and routers for RAG, monitoring, alert rules/subscriptions, notifications, actions, workflows, governance, security, data quality/reliability, decisioning, observability, root-cause intelligence, predictive risk, and resilience intelligence.

### Background Scheduler (`backend/app/scheduler/`)
Seven APScheduler jobs run continuously inside the backend:
1. Overdue memo notifications (every 6 hours)
2. Overdue payment notifications (every 6 hours)
3. Overdue jobwork notifications (every 6 hours)
4. Dashboard cache refresh (every 1 hour)
5. Expired diamond reservation cleanup (every 12 hours)
6. Archive retention run — 6-month policy (daily at 2:00 AM)
7. Database schema change detection (every 30 minutes)

### Mobile & Desktop Client (`pramukh_diamonds/lib/`)
- Uses `MultiProvider` at the app root with 29 `ChangeNotifier` providers.
- Routes authenticated users into role-specific shells (Owner, Karkhana Head, Assorter, Worker, System Admin on mobile; Karkhana Head V2 and Admin on Windows desktop).
- Centralizes logout and navigation stack clearing so auth screens never remain on the post-login back stack and logout always returns directly to login.
- Wraps the root navigator in a global offline overlay gate (`connectivity_plus`) and global adaptive status-bar styling.
- Gates AI assistant access through a central role whitelist (System Admin, Owner, Karkhana Head); other roles receive a branded coming-soon dialog.
- Integrates public `/api/v1/app-update/check` and `/download` endpoints with 512 KB chunked streaming or validated HTTPS `307` redirects to distribute Android APK updates.

## Data Flow: End-to-End Manufacturing & Accounting

1. A supplier rough parcel is purchased, confirmed, and optionally merged with related parcels.
2. An assorter receives the parcel, splits it into cuts (*kapan*), assorts cuts into packets (including split child packets), and submits them to the Karkhana Head.
3. Internal processes (Sarin, Teaching, 4P) run via polymorphic `ProcessTransaction` records tracking input/output pieces, weights, workers, and partial returns.
4. Expected *takavari* is recorded, final *charni* separates sieve sizes into lots, and Table/Wheel processes complete internal work.
5. Lots are issued to outside manufacturers with rate snapshots; returned work feeds jobwork billing and actual *takavari* reconciliation.
6. Finished diamonds enter inventory where reservations, memos, sales orders, and payments automatically record `DiamondMovement` trails and `LedgerEngine` double-entry journal postings.

## Known Architectural Gaps (In Progress)

- Several System Admin mobile screens exist and are wired to API services, but the admin shell still routes to placeholder screens pending final wiring.
- `/auth/me` returns raw empty role permissions for the bootstrapped admin while the backend grants access via role-name bypass; the Flutter client `hasPermission` check needs parity with the server rule.
- There is no `/settings` REST router yet (`system_settings` exists in the schema, and the client settings service is currently a stub).
- Database backup creation/listing/deletion exist, but a restore endpoint is not yet implemented.
- Manufacturer jobwork billing settlement and error-log endpoints are implemented on the backend without corresponding Flutter UI screens.
- The legacy Branch Manager role and screen stubs remain after branch tables were removed from the schema.
- Production CI/CD pipelines (`Dockerfile`, `render.yaml`, or GitHub Actions workflows) are not yet configured in the repository.
