# TeamSync

**Collaborative Study Group Scheduler, Task Coordinator & Google Calendar Sync Platform**

TeamSync is a full-stack web application built to help student study groups coordinate study sessions, manage shared tasks, invite members via shareable codes, and synchronize scheduled study sessions directly to Google Calendar with concurrency-safe background workers.

![Python](https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0%2B-D71F00)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-psycopg%203-4169E1?logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-F7DF1E)
![Firebase Hosting](https://img.shields.io/badge/Hosting-Firebase%20%26%20Render-FFCA28?logo=firebase&logoColor=black)

* **Live Frontend (Firebase Hosting):** [https://teamsync-ffda5.web.app](https://teamsync-ffda5.web.app)
* **Backend API (Render):** [https://teamsync-backend-g94o.onrender.com](https://teamsync-backend-g94o.onrender.com)
* **Backend Interactive API Docs (Swagger UI):** [https://teamsync-backend-g94o.onrender.com/docs](https://teamsync-backend-g94o.onrender.com/docs) *(locally: `http://127.0.0.1:8000/docs`)*
* **Repository:** [https://github.com/helloakansha/teamSync-project](https://github.com/helloakansha/teamSync-project)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Technology Stack](#technology-stack)
4. [System Architecture](#system-architecture)
5. [Project Directory Structure](#project-directory-structure)
6. [Prerequisites](#prerequisites)
7. [Installation and Local Setup](#installation-and-local-setup)
8. [Environment Variables](#environment-variables)
9. [Database Documentation](#database-documentation)
10. [Authentication and Security](#authentication-and-security)
11. [Google Calendar Integration](#google-calendar-integration)
12. [API Documentation](#api-documentation)
13. [Running the Application](#running-the-application)
14. [Testing](#testing)
15. [Deployment Documentation](#deployment-documentation)
16. [Troubleshooting](#troubleshooting)
17. [Limitations and Future Improvements](#limitations-and-future-improvements)
18. [Contributing Guidelines](#contributing-guidelines)
19. [License and Credits](#license-and-credits)

---

## Project Overview

Coordinating academic collaboration across multiple courses often fragments across chat threads, spreadsheets, and personal calendars. Group members struggle to track who owns which assignment, see upcoming sessions in one place, and keep shared study sessions aligned with their personal schedules without creating duplicate calendar entries.

**TeamSync** solves this by centralizing group organization in a single workspace:
* **Structured Study Groups:** Students create subject-based groups, invite peers using unique invite codes (`TS-XXXXXX`), and manage role-restricted group settings.
* **Shared Accountability:** Members create, assign, filter, and update group tasks (`pending`, `in_progress`, `completed`) with real-time completion percentages and overdue indicators.
* **Calendar-Backed Session Scheduling:** Group study sessions are persisted in PostgreSQL immediately and synchronized asynchronously to the creator's primary Google Calendar with retry safety and duplicate prevention.

**Intended Users:** University and college students, study cohorts, and peer project teams coordinating shared revision schedules and deliverables.

---

## Key Features

### Implemented Features

* **Authentication and User Accounts**
  * Account registration (`POST /api/signup`) and login (`POST /api/login`) with email normalization, `PBKDF2-HMAC-SHA256` salted password hashing, and 30-day `HS256` JWT access tokens.
  * Profile inspection (`GET /api/users/me`) and display name updates (`PUT` / `PATCH /api/users/me`).
  * Automatic client-side JWT expiration checks with stale token cleanup.

* **Dashboard and Activity Statistics**
  * Public landing page statistics (`GET /api/platform/stats`) showing total users, study groups, and sessions without exposing private user data.
  * Personalized landing preview cards for authenticated users.
  * Multi-view Dashboard (`Overview`, `My Groups`, `Sessions`, `Tasks`, `Settings`) with URL hash persistence (`#dashboard`, `#groups`, `#sessions`, `#tasks`, `#settings`).
  * Dynamic sidebar **Tasks** counter badge showing active (`pending` + `in_progress`) tasks across all groups the user belongs to, hidden when zero or logged out.

* **Group Creation, Membership, and Invitations**
  * Create, browse, open, edit, and delete study groups (`owner`-restricted updates and deletions).
  * Generate shareable 7-day invitation codes (`TS-XXXXXX`) and invite links (`#invite=CODE`) with automatic deep-link handling after login.
  * Member directory view showing roles (`owner` / `member`) and join dates.

* **Task Management and Filtering**
  * Group-scoped task creation, assignment (validated against group members), editing, status transitions (`pending`, `in_progress`, `completed`), and deletion.
  * Cross-group **Tasks** dashboard view (`GET /api/tasks`) with status filters, completion rate progress bar, and inline status dropdowns.
  * Automatic UTC overdue detection for incomplete tasks with due dates.

* **Study Session Scheduling & Google Calendar Synchronization**
  * Schedule, view, edit, and cancel group study sessions (`creator` or group `owner` permissions enforced for edits/cancellations/retries).
  * Aggregated **Sessions** view with `upcoming`, `past`, and `all` filters.
  * OAuth 2.0 PKCE connection flow, encrypted credential storage (Fernet), status diagnostics (`connected`, `disconnected`, `requires_reconnect`), and one-click disconnection.
  * Asynchronous background sync workers with PostgreSQL advisory locks, fencing tokens, deterministic event IDs, HTTP `409` conflict/tombstone recovery, and manual retry (`POST /api/groups/{group_id}/sessions/{session_id}/sync`).

* **Theme, Accessibility, and Privacy Compliance**
  * Light (editorial linen/burgundy) and dark (`#001514` teal surface) theme switcher persisted in `localStorage` (`teamsync-theme`) with pre-paint initialization to avoid flash of unstyled content.
  * Responsive layout with mobile slide-out navigation drawer.
  * Dedicated Privacy Policy page ([`frontend/privacy.html`](frontend/privacy.html)) linked from the landing page footer.

### Incomplete or Planned Features (Explicitly Not Implemented)

* **Notifications & Email Digests:** Marked as *not implemented* in the Settings view ([`frontend/index.html`](frontend/index.html)).
* **Self-Service Account Deletion:** No in-app account deletion button or `DELETE /api/users/me` endpoint exists; users request account deletion via support email as documented in [`frontend/privacy.html`](frontend/privacy.html).
* **Automated Schema Migration Tooling (e.g., Alembic):** Schema evolution currently runs via SQLAlchemy `Base.metadata.create_all` and idempotent startup SQL in [`backend/main.py`](backend/main.py).

---

## Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | HTML5, CSS3, Vanilla JavaScript | Multi-view single-page application without build tools or framework overhead |
| **Backend Framework** | Python 3.13, FastAPI, Pydantic v2, Uvicorn | REST API routing, dependency injection, request validation, OpenAPI docs, and background tasks |
| **Database & ORM** | PostgreSQL, SQLAlchemy 2.0+, `psycopg[binary]` v3 | Relational persistence (local PostgreSQL in dev; external/managed PostgreSQL via `DATABASE_URL` in production) and `pg_try_advisory_lock` concurrency control |
| **Authentication** | `python-jose[cryptography]`, `hashlib` PBKDF2-HMAC-SHA256 | Stateless 30-day `HS256` JWT Bearer tokens and salted password hashing |
| **Token & OAuth Security** | `cryptography` (Fernet), `itsdangerous`, PKCE (RFC 7636) | Symmetric AES-128-CBC + HMAC encryption of Google tokens at rest and tamper-proof signed OAuth state |
| **External Integration** | Google Calendar API v3 (`google-api-python-client`, `google-auth-oauthlib`, `httplib2`) | OAuth 2.0 authorization and primary-calendar event creation, updates, and deletions with 5s socket timeouts |
| **Hosting** | Firebase Hosting (Frontend), Render (Backend) | Static asset CDN delivery (`teamsync-ffda5.web.app`) and Python ASGI service hosting (`teamsync-backend-g94o.onrender.com`) |

---

## System Architecture

```mermaid
flowchart LR
    User["User Browser"] -->|"HTTPS static assets"| FB["Firebase Hosting (frontend/)"]
    User -->|"REST JSON + Bearer JWT"| API["FastAPI Backend on Render (backend/main.py)"]
    API -->|"SQLAlchemy ORM + psycopg3"| PG[("PostgreSQL Database")]
    API -->|"BackgroundTasks + pg_try_advisory_lock"| Worker["Async Calendar Sync Workers"]
    Worker -->|"Decrypt Fernet tokens"| PG
    Worker -->|"Google Calendar v3 (5s timeout)"| GCal["Google Calendar API"]
    User -->|"OAuth 2.0 PKCE Consent"| GOAuth["Google OAuth 2.0"]
    GOAuth -->|"GET /auth/google/callback"| API
```

### Request & Integration Flow

1. **API Authentication:** On login/signup, the FastAPI backend issues an `HS256` JWT stored in browser `localStorage` (`authToken`). Every protected frontend `fetch()` sends `Authorization: Bearer <token>` via `getAuthHeaders()` in [`frontend/script.js`](frontend/script.js). FastAPI's `get_current_user` dependency decodes the JWT, verifies the user record in PostgreSQL, and enforces group membership (`403`) or ownership before returning data.
2. **Database Access:** [`backend/database.py`](backend/database.py) configures SQLAlchemy's `SessionLocal` (`autocommit=False`, `autoflush=False`). HTTP routes receive a scoped session via `Depends(get_db)`, while background tasks open isolated `SessionLocal()` sessions so DB transactions never stay open during external Google HTTP requests.
3. **Google Calendar Authorization:** Clicking **Connect Google Calendar** calls `GET /auth/google/connect`. The backend generates a 128-character PKCE `code_verifier`, encrypts it with Fernet inside a signed `itsdangerous` `state` token (and caches it in an in-memory TTL store), and returns Google's consent URL. Google redirects to `GET /auth/google/callback`, which validates `state`, exchanges the authorization code, encrypts `access_token` and `refresh_token` with Fernet, and stores them in `google_credentials`.
4. **Calendar Synchronization:** Creating, updating, or deleting a study session persists the change in PostgreSQL first, then enqueues a FastAPI `BackgroundTask` (`bg_sync_create_calendar_event`, `bg_sync_update_calendar_event`, or `bg_sync_delete_calendar_event`). Each worker atomically claims the row with a UUID `calendar_sync_attempt_id`, acquires a per-session PostgreSQL advisory lock (`session_calendar_mutex`), calls Google Calendar v3, and logs the outcome to `calendar_sync_logs`.

---

## Project Directory Structure

```text
teamSync-project/
├── .firebaserc                                  # Default Firebase project alias in repo (currently teamsync-7d0c8; active prod is teamsync-ffda5)
├── .gitignore                                   # Excludes .env, Python caches, and virtual environments
├── .vscode/
│   └── settings.json                            # Editor Python interpreter and extra analysis paths
├── README.md                                    # Project documentation
├── firebase.json                                # Firebase Hosting config (public: frontend, SPA rewrites, no-cache)
├── backend/
│   ├── __init__.py                              # Marks backend as a Python package
│   ├── database.py                              # PostgreSQL engine, SessionLocal factory, and startup connectivity check
│   ├── main.py                                  # FastAPI app, CORS, auth/crypto helpers, API routes, and sync workers
│   ├── models.py                                # SQLAlchemy ORM models (8 tables)
│   └── requirements.txt                         # Backend Python dependencies
├── frontend/
│   ├── index.html                               # Single-page UI (Landing, Dashboard subviews, Group Details, 11 modals)
│   ├── privacy.html                             # Responsive Privacy Policy & Google API Limited Use disclosure page
│   ├── script.js                                # Client state, JWT auth, API calls, DOM rendering, and event delegation
│   └── style.css                                # Theme tokens (light/dark), layouts, components, and responsive rules
└── tests/
    ├── __init__.py
    ├── backend/
    │   ├── __init__.py
    │   ├── test_dynamic_data_backend.py         # Integration tests for /api/platform/stats
    │   ├── test_phase5_advisory_locks.py        # Concurrency & PostgreSQL advisory lock serialization tests
    │   ├── test_phase5_final_fixes.py           # Worker fencing, HTTP 409 conflict & tombstone recovery tests
    │   ├── test_phase5_reliability_corrections.py # Stale sync recovery, calendar_owner_id & cancellation log tests
    │   ├── test_phase5_step_5b1.py              # 5s socket timeouts, HTTP 429/503/401/403 classification & no-retry tests
    │   ├── test_phase5_step_5bc.py              # Session sync lifecycle, retry endpoint & background deletion tests
    │   ├── test_phase5_step_a.py                # Google Calendar disconnect, status & user isolation tests
    │   └── test_session_filtering.py            # Chronological & timezone-aware session filtering tests
    └── frontend/
        ├── test_auth_buttons.js                 # Node VM tests for logged-in/out/expired navigation state
        ├── test_dynamic_data_frontend.js        # Node VM & HTML static tests for dynamic landing/dashboard data
        └── test_sidebar_navigation.js           # Node VM tests for dashboard subviews, hash sync & data views
```

*(Note: No `.env.example`, `render.yaml`, `Procfile`, or `LICENSE` file is currently present in the repository.)*

---

## Prerequisites

### Basic Local Development (Required)
* **Python:** 3.10+ (verified locally on **Python 3.13.17**)
* **PostgreSQL:** Running local PostgreSQL server (or accessible remote PostgreSQL instance)
* **Git:** For cloning and version control

### Optional Tooling (Testing, Hosting & Google Calendar)
* **Node.js:** Required to run the frontend test suites (`tests/frontend/*.js`) and `npx firebase-tools` (verified on **Node.js v26.13.1**)
* **Google Cloud Project with OAuth 2.0 Client ID:** Required only if testing the Google Calendar OAuth connection and event synchronization locally

---

## Installation and Local Setup

### 1. Clone the Repository

**Windows (PowerShell):**
```powershell
git clone https://github.com/helloakansha/teamSync-project.git
cd teamSync-project
```

**macOS / Linux (Bash/Zsh):**
```bash
git clone https://github.com/helloakansha/teamSync-project.git
cd teamSync-project
```

### 2. Create and Activate a Python Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Backend Dependencies

```powershell
pip install -r backend/requirements.txt
```

### 4. Configure the Database

Ensure PostgreSQL is running and create a database (for example, `teamsync_db`):

```sql
CREATE DATABASE teamsync_db;
```

Database tables (`users`, `groups`, `group_members`, `tasks`, `sessions`, `invitations`, `google_credentials`, `calendar_sync_logs`) are created automatically by SQLAlchemy (`Base.metadata.create_all(bind=engine)`) and `run_sessions_table_migration()` when the backend starts.

### 5. Create and Configure `backend/.env`

[`backend/database.py`](backend/database.py) and [`backend/main.py`](backend/main.py) load environment variables from `backend/.env` (with a fallback check for a root `.env` in `database.py`). Create `backend/.env` and **never commit it to Git** (it is ignored by [`.gitignore`](.gitignore)).

Generate a secure `JWT_SECRET` and a valid Fernet `GOOGLE_TOKEN_ENCRYPTION_KEY`:

```powershell
python -c "import secrets; print('JWT_SECRET=' + secrets.token_urlsafe(32))"
python -c "from cryptography.fernet import Fernet; print('GOOGLE_TOKEN_ENCRYPTION_KEY=' + Fernet.generate_key().decode())"
```

Example `backend/.env` (replace placeholders with your values):

```env
DATABASE_URL=postgresql+psycopg://postgres:YOUR_DB_PASSWORD@localhost:5432/teamsync_db
JWT_SECRET=REPLACE_WITH_GENERATED_SECRET
GOOGLE_TOKEN_ENCRYPTION_KEY=REPLACE_WITH_GENERATED_FERNET_KEY

# Optional unless testing Google Calendar OAuth locally:
GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET
GOOGLE_REDIRECT_URI=http://127.0.0.1:8000/auth/google/callback
FRONTEND_URL=http://127.0.0.1:5500/index.html
```

> **Important:** `GOOGLE_TOKEN_ENCRYPTION_KEY` is validated unconditionally at backend startup (`backend/main.py`), even if you do not use Google Calendar yet, so it must always be set to a valid Fernet key.

### 6. Start the Backend Server

Navigate into `backend/` (required because `main.py` uses direct local imports `from database import ...` and `import models`):

```powershell
cd backend
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

### 7. Serve the Frontend Locally

There is no frontend build step. Open a second terminal and serve `frontend/` on port `5500`:

```powershell
cd frontend
python -m http.server 5500
```

Open **`http://127.0.0.1:5500/index.html`** in your browser.

### How the Frontend Selects the Backend URL

In [`frontend/script.js`](frontend/script.js), `API_BASE_URL` automatically selects the local backend when accessed on `localhost` or `127.0.0.1`, and routes to the Render backend otherwise:

```javascript
const API_BASE_URL =
    window.location.hostname === "localhost" ||
    window.location.hostname === "127.0.0.1"
        ? "http://127.0.0.1:8000"
        : "https://teamsync-backend-g94o.onrender.com";
```

---

## Environment Variables

All environment variables below were verified directly against `os.getenv(...)` calls in [`backend/database.py`](backend/database.py) and [`backend/main.py`](backend/main.py):

| Variable | Required? | Purpose | Example / Format |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | **Yes** | PostgreSQL connection URI consumed by SQLAlchemy + `psycopg` | `postgresql+psycopg://user:password@host:5432/teamsync_db` |
| `JWT_SECRET` | **Yes** | Signs/verifies `HS256` user JWTs and signs OAuth `state` tokens via `itsdangerous` | 32+ byte random URL-safe string |
| `GOOGLE_TOKEN_ENCRYPTION_KEY` | **Yes** | Symmetric Fernet key encrypting Google OAuth tokens & PKCE verifiers | 44-char URL-safe base64 key from `Fernet.generate_key()` |
| `GOOGLE_CLIENT_ID` | For Google Calendar | Google Cloud OAuth 2.0 Client ID (checked at `/auth/google/connect`) | `<id>.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | For Google Calendar | Google Cloud OAuth 2.0 Client Secret | `GOCSPX-...` |
| `GOOGLE_REDIRECT_URI` | Optional | OAuth callback URL; defaults to `http://127.0.0.1:8000/auth/google/callback` | `https://teamsync-backend-g94o.onrender.com/auth/google/callback` |
| `FRONTEND_URL` | Optional | Default post-OAuth redirect fallback & auto-added to CORS origins; defaults to `http://127.0.0.1:5500/frontend/index.html` | `https://teamsync-ffda5.web.app` |
| `ALLOWED_ORIGINS` / `CORS_ALLOWED_ORIGINS` | Optional | Comma-separated extra origins appended to FastAPI `CORSMiddleware` | `https://teamsync-ffda5.web.app,https://teamsync-ffda5.firebaseapp.com` |

---

## Database Documentation

### Database Environments and Setup
* **Technology:** PostgreSQL accessed via SQLAlchemy (`postgresql+psycopg` driver).
* **Local Development vs. Production:**
  * **Local Development:** Uses a local PostgreSQL instance configured in `backend/.env` via `DATABASE_URL` (e.g., `localhost:5432`).
  * **Production (Render):** Uses a remote/managed PostgreSQL database configured through Render's `DATABASE_URL` environment variable. *(Note: No provider-specific driver or Neon host config is stored in the repository; any PostgreSQL-compatible `DATABASE_URL` works.)*
* **Connection:** [`backend/database.py`](backend/database.py) loads `DATABASE_URL`, initializes the SQLAlchemy `engine` and `SessionLocal`, and tests connectivity on import.
* **Table Creation & Startup Migrations:** [`backend/main.py`](backend/main.py) calls `Base.metadata.create_all(bind=engine)`, runs `run_sessions_table_migration()` (`ALTER TABLE ... ADD COLUMN IF NOT EXISTS` + status/owner backfills + `calendar_sync_logs` table creation), and runs `reconcile_interrupted_sync_operations()` to mark orphaned `pending`/`syncing` operations older than 5 minutes as `failed`.

### Entity-Relationship Diagram

```mermaid
erDiagram
    users ||--o{ group_members : "joins"
    groups ||--o{ group_members : "contains"
    groups ||--o{ tasks : "owns"
    users ||--o{ tasks : "assigned_to"
    groups ||--o{ sessions : "schedules"
    users ||--o{ sessions : "created_by"
    users ||--o{ sessions : "calendar_owner_id"
    groups ||--o{ invitations : "generates"
    users ||--o| google_credentials : "links"
    users ||--o{ calendar_sync_logs : "logs"

    users {
        int id PK
        varchar name
        varchar email UK
        varchar password_hash
    }
    groups {
        int id PK
        varchar name
        varchar description
        varchar subject
    }
    group_members {
        int id PK
        int group_id FK
        int user_id FK
        varchar role
        timestamptz joined_at
    }
    tasks {
        int id PK
        int group_id FK
        int assigned_to FK
        varchar title
        text description
        timestamptz due_date
        varchar status
    }
    sessions {
        int id PK
        int group_id FK
        int created_by FK
        int calendar_owner_id FK
        varchar title
        text description
        timestamptz start_time
        timestamptz end_time
        varchar google_event_id
        varchar calendar_id
        varchar calendar_sync_status
        text calendar_sync_error
        timestamptz calendar_synced_at
        timestamptz calendar_sync_started_at
        varchar calendar_sync_attempt_id
        int calendar_event_version
        timestamptz created_at
        timestamptz updated_at
    }
    invitations {
        int id PK
        int group_id FK
        int created_by FK
        varchar invite_code UK
        timestamptz expires_at
    }
    google_credentials {
        int id PK
        int user_id FK
        text access_token
        text refresh_token
        timestamptz token_expiry
        text scopes
        timestamptz created_at
        timestamptz updated_at
    }
    calendar_sync_logs {
        int id PK
        int user_id FK
        int session_id
        int calendar_owner_id
        varchar session_title
        varchar google_event_id
        varchar operation
        varchar status
        text error
        timestamptz created_at
        timestamptz updated_at
    }
```

### Core Relationships (`backend/models.py`)
* **User ↔ Group (`group_members`):** Many-to-many via `GroupMember`, enforcing `UniqueConstraint("group_id", "user_id")` and storing `role` (`"owner"` or `"member"`).
* **Group → Tasks (`tasks`):** Group-scoped tasks with optional `assigned_to` foreign key referencing `users.id` (validated on create/update to ensure the assignee belongs to that group).
* **Group → Study Sessions (`sessions`):** Tracks `created_by` and `calendar_owner_id` (`ondelete="SET NULL"`) alongside calendar sync state, `calendar_sync_attempt_id` fencing UUID, and `calendar_event_version`.
* **User ↔ Google Credential (`google_credentials`):** One-to-one (`unique=True` on `user_id`, `cascade="all, delete-orphan"`) storing Fernet-encrypted OAuth tokens.

---

## Authentication and Security

* **Password Hashing:** [`hash_password()`](backend/main.py) generates a per-user 16-byte cryptographic salt (`secrets.token_hex(16)`) and computes 100,000 iterations of `PBKDF2-HMAC-SHA256`, stored as `salt:hash`. [`verify_password()`](backend/main.py) validates passwords using `secrets.compare_digest` for constant-time comparison.
* **JWT Session Tokens:** [`create_access_token()`](backend/main.py) signs an `HS256` JWT containing `sub` (stringified `user.id`) and a 30-day `exp` timestamp.
* **Frontend Token Handling:** Tokens are saved in `localStorage` (`authToken` and `currentUser`) and sent via `Authorization: Bearer <token>` headers. [`getAuthToken()`](frontend/script.js) decodes the JWT `exp` claim client-side to purge expired sessions before requests are made.
* **User & Group Isolation:** Every `/api/groups*`, `/api/tasks`, `/api/sessions`, and `/api/users/me` route depends on `get_current_user`. Group-scoped endpoints check `GroupMember` for `(group_id, current_user.id)` and return HTTP `403` for non-members. Group `PUT`/`DELETE` require `role == "owner"`, while session `PUT`/`DELETE`/manual sync require either session creator or group owner.
* **OAuth & Token Protection:** Google `access_token` and `refresh_token` are encrypted with `Fernet` (128-bit AES-CBC + HMAC-SHA256) before being committed to PostgreSQL. PKCE `code_verifier` values are bound to `user_id` inside a 15-minute `itsdangerous` signed `state` token (both in server memory and Fernet-encrypted in `state` for restart resilience).
* **Security Considerations / Limitations:**
  * Storing JWTs in `localStorage` exposes tokens to any XSS vulnerability if untrusted scripts were ever injected; all user-generated strings rendered via `innerHTML` in `script.js` are escaped through `escapeHtml()`.
  * Tokens are stateless 30-day JWTs without a server-side token revocation blocklist on logout.

---

## Google Calendar Integration

### OAuth Scopes Requested
Defined in `GOOGLE_SCOPES` inside [`backend/main.py`](backend/main.py):
* `https://www.googleapis.com/auth/calendar.events`
* `https://www.googleapis.com/auth/calendar`

*(TeamSync does **not** request `openid`, `profile`, or `email` scopes and does not read unrelated personal calendar events via `events().list()`.)*

### Synchronization Lifecycle & Concurrency Protection
1. **Connecting:** User clicks **Connect Google Calendar** → frontend requests `GET /auth/google/connect?return_url=<page>` → redirects to Google OAuth consent → Google calls `GET /auth/google/callback` → backend exchanges code with PKCE verifier, encrypts tokens with Fernet, stores in `google_credentials`, and redirects back with `?calendar_status=connected`.
2. **Creating Events:** Scheduling a session saves it to PostgreSQL first. If the creator has valid credentials, `calendar_owner_id` is bound to `current_user.id` and `bg_sync_create_calendar_event` runs in the background. It generates a base32hex (`[0-9a-v]`) deterministic event ID (`tsess{id:08d}v{version}{md5_prefix}`) and calls `events().insert(..., calendarId="primary")` with `num_retries=0` and a 5.0-second socket timeout.
3. **Conflict & Tombstone Recovery:** If Google returns HTTP `409`, `create_google_calendar_event` calls `events().get()` to verify `extendedProperties.private.teamsync_session_id` ownership. If the event was externally deleted (`status == "cancelled"`), it raises `EventCancelledOnGoogleError`, prompting the worker to increment `calendar_event_version` so the next retry generates a fresh event ID.
4. **Updates, Deletions & Concurrency Safety:**
   * All background mutations (`create`, `update`, `delete`, `reconcile`) acquire an atomic SQL claim (`calendar_sync_attempt_id = <uuid>`) before acquiring a per-session PostgreSQL advisory lock (`session_calendar_mutex` using `pg_try_advisory_lock`).
   * After external Google I/O finishes, database writes are conditionally fenced (`WHERE calendar_sync_attempt_id == worker_attempt_id`); superseded workers trigger `reconcile_stale_external_operation` against fresh PostgreSQL state.
   * Updates and manual retries strictly use `calendar_owner_id`'s credentials (never falling back to another group member's calendar).
   * If a session is deleted while creation is in flight, the worker detects the missing row and deletes the orphaned Google event immediately.
5. **Disconnecting:** Clicking **Disconnect** calls `POST /auth/google/disconnect`, permanently deleting the user's `google_credentials` row while preserving TeamSync study sessions.

### Required Google Cloud Console Configuration
Under **APIs & Services → OAuth consent screen & Credentials**:
* **Enabled API:** Google Calendar API
* **Authorized JavaScript origins:**
  * Local: `http://127.0.0.1:5500`, `http://localhost:5500`
  * Production: `https://teamsync-ffda5.web.app`, `https://teamsync-ffda5.firebaseapp.com`, `https://teamsync-backend-g94o.onrender.com`
* **Authorized redirect URIs:**
  * Local: `http://127.0.0.1:8000/auth/google/callback`
  * Production: `https://teamsync-backend-g94o.onrender.com/auth/google/callback`
* **OAuth Consent Screen (if in Testing mode):** Add developer/tester Google accounts under **Test users**, and configure the hosted Privacy Policy link (`https://teamsync-ffda5.web.app/privacy.html`) before verification.

---

## API Documentation

Interactive Swagger UI is automatically served by FastAPI at `/docs` (`http://127.0.0.1:8000/docs` locally). Protected routes expect `Authorization: Bearer <jwt_token>`.

> **Response Convention Note:** Most endpoints raise standard `HTTPException` (`400`/`401`/`403`/`404`) on errors. Three routes—`/api/signup`, `/api/login`, and `already_member` on `/api/groups/join`—return HTTP `200` with `{"success": false, "message": "..."}` for inline form messaging.

### Health & Platform Statistics
| Method | Endpoint | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | Backend health-check message |
| `GET` | `/api/platform/stats` | Public | Aggregate user, group, and session counts for the landing page |

### Authentication & User Profile
| Method | Endpoint | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/signup` | Public | Register a new user (`UserSignup`: `name`, `email`, `password`) and return JWT |
| `POST` | `/api/login` | Public | Authenticate user (`UserLogin`: `email`, `password`) and return JWT |
| `GET` | `/api/users/me` | Bearer JWT | Get current user profile, group count, and calendar connection status |
| `PUT` | `/api/users/me` | Bearer JWT | Update current user's display name (`UserProfileUpdate`: `name`) |
| `PATCH` | `/api/users/me` | Bearer JWT | Partially update current user's display name (`UserProfileUpdate`: `name`) |

### Study Groups, Memberships & Invitations
| Method | Endpoint | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/groups` | Bearer JWT | Create study group (`GroupCreate`) and assign creator as `owner` |
| `GET` | `/api/groups` | Bearer JWT | List groups the user belongs to with member, task, pending task, and upcoming session counts |
| `GET` | `/api/groups/{group_id}` | Bearer JWT (Member) | Fetch full group details, members, upcoming sessions, tasks, and task stats |
| `PUT` | `/api/groups/{group_id}` | Bearer JWT (Owner) | Update group name, subject, and description |
| `DELETE` | `/api/groups/{group_id}` | Bearer JWT (Owner) | Delete group and its invitations, memberships, tasks, and sessions |
| `POST` | `/api/groups/{group_id}/invitations` | Bearer JWT (Member) | Generate a 7-day `TS-XXXXXX` invite code |
| `POST` | `/api/groups/join` | Bearer JWT | Join a group using `JoinGroupRequest` (`invite_code`) |
| `GET` | `/api/groups/{group_id}/members` | Bearer JWT (Member) | List members and roles in the group |

### Tasks
| Method | Endpoint | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tasks` | Bearer JWT | List tasks across all joined groups (optional `?status=pending\|in_progress\|completed\|all`) |
| `GET` | `/api/groups/{group_id}/tasks` | Bearer JWT (Member) | List tasks and completion statistics for a group |
| `POST` | `/api/groups/{group_id}/tasks` | Bearer JWT (Member) | Create a task (`TaskCreate`), validating assignee membership |
| `PUT` | `/api/groups/{group_id}/tasks/{task_id}` | Bearer JWT (Member) | Update task fields (`TaskCreate`) |
| `PATCH` | `/api/groups/{group_id}/tasks/{task_id}/status` | Bearer JWT (Member) | Update task status (`TaskStatusUpdate`) and return recalculated stats |
| `DELETE` | `/api/groups/{group_id}/tasks/{task_id}` | Bearer JWT (Member) | Delete task and return recalculated stats |

### Study Sessions & Calendar Sync
| Method | Endpoint | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/sessions` | Bearer JWT | List sessions across all joined groups (`?filter=upcoming\|past\|all`) |
| `POST` | `/api/groups/{group_id}/sessions` | Bearer JWT (Member) | Create session (`SessionCreate`) and queue background Google Calendar creation |
| `GET` | `/api/groups/{group_id}/sessions` | Bearer JWT (Member) | List group sessions (optional `?upcoming_only=true`) |
| `PUT` | `/api/groups/{group_id}/sessions/{session_id}` | Bearer JWT (Creator/Owner) | Update session (`SessionUpdate`) and queue Google Calendar update |
| `DELETE` | `/api/groups/{group_id}/sessions/{session_id}` | Bearer JWT (Creator/Owner) | Delete session and queue Google Calendar event removal |
| `POST` | `/api/groups/{group_id}/sessions/{session_id}/sync` | Bearer JWT (Creator/Owner) | Manually queue/retry Google Calendar sync for a session |
| `GET` | `/api/groups/{group_id}/sessions/{session_id}/sync-status` | Bearer JWT (Member) | Query current `calendar_sync_status`, error message, and timestamps |

### Google OAuth & Calendar Integration
| Method | Endpoint | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/auth/google/connect` | Bearer JWT | Generate Google OAuth 2.0 PKCE authorization URL (`?return_url=...`) |
| `GET` | `/auth/google/callback` | Signed OAuth `state` | Exchange Google auth code, encrypt & store tokens, redirect to frontend |
| `GET` | `/auth/google/status` | Bearer JWT | Check connection status (`connected`, `disconnected`, `requires_reconnect`) |
| `POST` | `/auth/google/disconnect` | Bearer JWT | Delete stored `GoogleCredential` record for the current user |

### Example Authenticated Request (`POST /api/groups`)
```bash
curl -X POST "http://127.0.0.1:8000/api/groups" \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"name":"Algorithms Prep","subject":"CS 301","description":"Weekly problem solving"}'
```

---

## Running the Application

1. **Start Backend (Terminal 1):**
   ```powershell
   cd teamSync-project\backend
   python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
   ```
   Verify health check at `http://127.0.0.1:8000/` (`{"message": "TeamSync backend is running!"}`) and interactive API docs at `http://127.0.0.1:8000/docs`.

2. **Start Frontend (Terminal 2):**
   ```powershell
   cd teamSync-project\frontend
   python -m http.server 5500
   ```
   Open `http://127.0.0.1:5500/index.html` (or use VS Code Live Server).

3. **Verify Local Communication:** Because the browser host is `127.0.0.1`, [`frontend/script.js`](frontend/script.js) automatically targets `http://127.0.0.1:8000`, which is pre-listed in `allowed_origins` inside [`backend/main.py`](backend/main.py).

---

## Testing

### Frontend Tests (Node.js — Mocked DOM & VM Runtime)

No running backend or database is needed for the frontend tests:

```powershell
# Syntax check
node --check frontend/script.js

# Run frontend test suites
node tests/frontend/test_auth_buttons.js
node tests/frontend/test_dynamic_data_frontend.js
node tests/frontend/test_sidebar_navigation.js
```

### Backend Tests (Standalone Python Integration Scripts)

> **Important:** The backend test files in `tests/backend/` are **standalone procedural Python scripts** (not `pytest`-collected `test_*` functions). Running `pytest` directly reports `0 collected items` (or catches `SystemExit(0)` during collection on scripts with top-level exits). Execute each script directly with `python` instead.

**Prerequisites for backend tests:** A running PostgreSQL database configured in `backend/.env` (`DATABASE_URL`, `JWT_SECRET`, `GOOGLE_TOKEN_ENCRYPTION_KEY`). Google Calendar API calls are mocked internally by the Phase 5 suites, while database reads/writes execute against PostgreSQL and clean up their test records afterward.

```powershell
python tests/backend/test_dynamic_data_backend.py
python tests/backend/test_session_filtering.py
python tests/backend/test_phase5_step_a.py
python tests/backend/test_phase5_step_5b1.py
python tests/backend/test_phase5_step_5bc.py
python tests/backend/test_phase5_reliability_corrections.py
python tests/backend/test_phase5_advisory_locks.py
python tests/backend/test_phase5_final_fixes.py
```

---

## Deployment Documentation

### Frontend (Firebase Hosting)
* **Configuration Files:** [`firebase.json`](firebase.json) (`"public": "frontend"`, SPA rewrite `"**" -> "/index.html"`, and `Cache-Control: no-cache, no-store, must-revalidate` headers) and [`.firebaserc`](.firebaserc).
  * *Note:* The current production Firebase project is **`teamsync-ffda5`** (`.firebaserc` in the repository currently lists `teamsync-7d0c8`; target `teamsync-ffda5` with `--project teamsync-ffda5` or update the alias locally before deploying).
* **Production URLs:** `https://teamsync-ffda5.web.app` and `https://teamsync-ffda5.firebaseapp.com`
* **Deploy Command:**
  ```powershell
  npx firebase-tools login
  npx firebase-tools deploy --only hosting --project teamsync-ffda5
  ```

### Backend (Render)
* **Production Service URL (referenced in `frontend/script.js`):** `https://teamsync-backend-g94o.onrender.com`
* **Start Command (Render Web Service):** Run from `backend/` directory:
  ```bash
  uvicorn main:app --host 0.0.0.0 --port $PORT
  ```
* **Required Render Environment Variables:**
  * `DATABASE_URL` (production PostgreSQL URI)
  * `JWT_SECRET`
  * `GOOGLE_TOKEN_ENCRYPTION_KEY`
  * `GOOGLE_CLIENT_ID` & `GOOGLE_CLIENT_SECRET`
  * `GOOGLE_REDIRECT_URI=https://teamsync-backend-g94o.onrender.com/auth/google/callback`
  * `FRONTEND_URL=https://teamsync-ffda5.web.app`
  * `ALLOWED_ORIGINS=https://teamsync-ffda5.web.app,https://teamsync-ffda5.firebaseapp.com`

### Recommended Deployment Order & Verification
1. Deploy/update the **Render backend** with all required environment variables (especially `ALLOWED_ORIGINS`, `FRONTEND_URL`, and `GOOGLE_REDIRECT_URI`).
2. Verify `https://teamsync-backend-g94o.onrender.com/` returns `{"message": "TeamSync backend is running!"}` and `/docs` loads.
3. Update **Google Cloud Console** Authorized JavaScript Origins and Authorized Redirect URIs.
4. Deploy the **Firebase Hosting frontend** (`npx firebase-tools deploy --only hosting --project teamsync-ffda5`).
5. Smoke-test signup/login, group creation, task updates, `privacy.html`, and Google Calendar OAuth round-trip on `https://teamsync-ffda5.web.app`.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| `RuntimeError: DATABASE_URL is missing` or `GOOGLE_TOKEN_ENCRYPTION_KEY is missing` | Missing `backend/.env` or empty required env variable | Create `backend/.env` with `DATABASE_URL`, `JWT_SECRET`, and a valid `Fernet` key. |
| `psycopg.OperationalError: connection ... port 5432 failed` | Local PostgreSQL service is stopped or wrong credentials in `DATABASE_URL` | Start PostgreSQL service and verify username, password, host, port, and database name. |
| `ModuleNotFoundError: No module named 'database'` | Running `uvicorn` from project root instead of `backend/` | `cd backend` first before running `python -m uvicorn main:app ...`. |
| Frontend alerts *"Unable to connect to the backend server"* | Backend not running on port `8000`, or CORS blocked origin | Ensure Uvicorn is running on `127.0.0.1:8000`; in production, verify `ALLOWED_ORIGINS` includes the Firebase origin. |
| CORS error on Firebase Hosting | `teamsync-ffda5.web.app` / `.firebaseapp.com` missing from `ALLOWED_ORIGINS` | Set `ALLOWED_ORIGINS` on Render and restart the backend service. |
| `redirect_uri_mismatch` during Google OAuth | `GOOGLE_REDIRECT_URI` env var doesn't match Google Cloud Console | Ensure `GOOGLE_REDIRECT_URI` matches the exact `/auth/google/callback` URI registered in Google Cloud Console. |
| Calendar badge shows `⚠️ Reconnect Google Calendar` | Google refresh token missing/revoked or decryption key changed | Click the button to re-authorize Google Calendar, and ensure `GOOGLE_TOKEN_ENCRYPTION_KEY` did not change between deploys. |
| `401 Session expired or invalid` | Expired 30-day JWT or `JWT_SECRET` rotated on server | Log out and log back in to obtain a fresh JWT. |
| Port `8000` or `5500` already in use | Previous dev server still bound to port | Stop the existing process or run on an alternate port (update `FRONTEND_URL`/`ALLOWED_ORIGINS` if changing frontend port). |

---

## Limitations and Future Improvements

### Current Limitations
* **Monolithic Code Files:** [`backend/main.py`](backend/main.py) (6,300+ lines) and [`frontend/script.js`](frontend/script.js) (7,600+ lines) combine multiple concerns in single files.
* **No Automated Migration History:** Database schema updates rely on startup `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE` scripts rather than versioned migrations (e.g., Alembic).
* **Query Efficiency:** `GET /api/groups` executes per-group `.count()` queries in a loop, and task/session serializers lazy-load related user/group objects.
* **No Self-Service Account Deletion or Notification Delivery:** Documented as unimplemented in Settings and handled manually via support email in [`frontend/privacy.html`](frontend/privacy.html).
* **Standalone Test Scripts:** Backend tests must be invoked individually with `python` rather than discovered automatically by `pytest`.
* **In-Memory PKCE Cache:** `_oauth_pkce_store` is process-local (though an encrypted fallback inside the signed `state` payload mitigates server restarts).

### Possible Future Improvements
* Refactor `backend/main.py` into FastAPI `APIRouter` modules and service helpers, and eliminate N+1 queries with SQLAlchemy `joinedload` and grouped aggregates.
* Introduce Alembic migrations for repeatable schema evolution.
* Refactor `frontend/script.js` into modular scripts with a shared `apiRequest` wrapper and deduplicated card/task renderers.
* Convert `tests/backend/*.py` to standard `pytest` fixtures and `test_*` functions.
* Implement self-service account deletion (`DELETE /api/users/me`) and notification/reminder scheduling.

---

## Contributing Guidelines

1. **Fork & Clone** the repository:
   ```powershell
   git clone https://github.com/helloakansha/teamSync-project.git
   cd teamSync-project
   ```
2. **Create a Feature Branch:**
   ```powershell
   git checkout -b feat/your-feature-name
   ```
3. **Make Focused Changes** while preserving existing API contracts, test markers, and documentation.
4. **Run Verification Checks:**
   * Frontend syntax & VM suites (`node --check frontend/script.js` + all `tests/frontend/*.js`).
   * All backend standalone integration scripts (`tests/backend/*.py`).
5. **Pre-PR Checklist:**
   * [ ] `.env` and credentials are **not** staged or committed.
   * [ ] All frontend and backend tests pass locally.
   * [ ] New endpoints, env vars, or UI flows are documented in `README.md`.
6. **Open a Pull Request** targeting `main` with a clear summary of changes and test results.

---

## License and Credits

* **License:** No `LICENSE` file is currently included in this repository. All rights remain with the repository author unless a license is added later.
* **Author & Support Contact:** Akansha (`akanshainsan01@gmail.com`)
* **Built With:** FastAPI, SQLAlchemy, PostgreSQL, Firebase Hosting, Render, and Google Calendar API.
