# Project Omega — Engineering Audit & Stabilization Report

**Date:** 2026-12-14  
**Branch:** `omega-engineering-stabilization` (branched from `main` initial import commit `06133cbdd0675215188063e0c3eedb59c1e60119`)  
**Workspace:** `C:\Users\Asus\.gemini\antigravity\scratch\Project_Omega`  
**Original Backup:** `C:\Users\Asus\.gemini\antigravity\scratch\Project_Omega_Original_Backup`  
**Production Readiness Verdict:** **NOT verified for production on this host** (core logic, security controls, Alembic DDL, frontend Vite dev serving, and API/RBAC flows were stabilized and verified locally, while live `IsolationForest` C-extension execution, `vite build` Rollup native binary, Docker builds, live PostgreSQL 16, and live Redis 7 require a host without Smart App Control blocks and with Docker/PG/Redis installed).

---

## 1. Executive Summary

Project Omega was extracted, backed up unmodified, placed under Git branch `omega-engineering-stabilization`, audited across all 29 original files, and stabilized through surgical bug fixes without rewriting or altering working API contracts.

During verification, several critical reproducible bugs were uncovered and fixed—including a completely non-functional Vite frontend (missing root `index.html`, missing `src/main.jsx`, missing `vite.config.js`, and a non-existent npm version `@types/react-dom@^18.3.12`), broken Alembic configuration (`KeyError: 'qualname'` in `database/alembic.ini` plus relative `script_location`), a `500` crash on `GET /health` when the database is unavailable, `15` failing tests in the original `backend/tests/test_omega_audit.py` due to `email-validator==2.2.0` rejecting `@omega.local`, a Windows crash (`import resource`) in `scripts/benchmark_omega.py`, missing Compose volume mounts for `/app/database` and `/app/scripts`, and a `<UNTRUSTED_TELEMETRY>` delimiter breakout gap in `backend/app/genai_triage.py`.

---

## 2. Phase 1 — Source Code Verification

| Component | Verified Status | Observations |
|---|---|---|
| **22 Threat Patterns** (`backend/app/engine.py`) | Verified (`PAT-01` – `PAT-22`) | All 22 keys in `ATTACK_PATTERNS` map to explicit conditions in `evaluate_rules()`. Confirmed all 22 trigger via parameterized tests. |
| **Isolation Forest** (`backend/app/engine.py`, `main.py`) | Verified in code; blocked natively by host Smart App Control | `StandardScaler` + `IsolationForest(n_estimators=100, contamination=0.08, random_state=42)` fitted at FastAPI `lifespan` startup via `_baseline_training_events()`. Fixed `_featurize()` crash when optional dict keys are omitted. |
| **Auth, JWT Rotation & RBAC** (`security.py`, `main.py`, `schemas.py`) | Verified | SHA-256 pre-hash + `bcrypt` (`rounds=12`), separate access/refresh secrets, `typ` checks, `SELECT ... FOR UPDATE` rotation, family revocation on replay/hash mismatch, `423 Locked` account lockout, `PublicRegisterIn` (`viewer` only), `admin`-only user creation, `analyst`/`admin` ingest/triage/status updates. |
| **Rate Limiting** (`security.py`) | Verified (fallback natively; Redis code-inspected) | Redis `INCR` + `EXPIRE NX` with `InMemoryFallbackLimiter` on `RedisError`. Fixed event-loop affinity bug across async test/worker loops. |
| **AI Triage** (`genai_triage.py`, `schemas.py`) | Verified | `<UNTRUSTED_TELEMETRY>` framing, strict `GenAITriageOut` validation, explicit `"deterministic_fallback"` labeling. Hardened tag redaction and summary length clamping. |
| **Docs Alignment** (`README.md`, `SECURITY_AUDIT.md`, `ARCHITECTURE_AND_DEPLOYMENT.md`) | Verified with gaps fixed | `SECURITY_AUDIT.md` accurately noted no prior live runs. Fixed Compose/Alembic paths so documented `alembic` and `benchmark_omega.py` commands align. |

---

## 3. Phase 2 — Change Log (Confirmed Bug Fixes)

1. **`frontend/package.json`**: Fixed invalid `@types/react-dom` version `^18.3.12` -> `^18.3.1` (`npm install` previously failed with `ETARGET`).
2. **`frontend/index.html`, `frontend/src/main.jsx`, `frontend/vite.config.js`** (and removed duplicate **`frontend/public/index.html`**): Added Vite root entrypoint, React mount entrypoint, and `@vitejs/plugin-react` config so `vite` dev/bundle works.
3. **`frontend/src/App.jsx`, `frontend/src/styles.css`, `frontend/src/main.jsx`**: Surfaced HTTP/auth errors cleanly and upgraded the prototype UI into a dark SOC console with Sign In / Register (Viewer) tabs, live `/health` status pill, operator role badge, KPI cards, Detection Telemetry Breakdown bars, Live Event Ingestion / Threat Simulator (`POST /api/v1/events/ingest`), alert search/status filtering, inline alert status updates (`PATCH /api/v1/alerts/{id}/status`), and saved/re-run triage brief viewing (`POST /api/v1/alerts/{id}/triage`).
4. **`backend/app/main.py`**:
   - Wrapped `check_db_health()` in `GET /health` with `try/except (SQLAlchemyError, OSError)` so DB outages return `503 Service Unavailable` instead of `500`.
   - Caught `IntegrityError` in `public_register` and `admin_create_user` to return `409 Conflict` safely on concurrent races.
   - Added `stored.family_id != family_id` and `str(stored.user_id) != str(claims.get("uid"))` checks to refresh-token replay verification.
   - Normalized naive UTC timestamps (for SQLite test compatibility) before comparing `locked_until` and `expires_at` against `datetime.now(timezone.utc)`.
5. **`backend/app/engine.py`**: Updated `AnomalyDetector._featurize()` to supply a zero `pd.Series` default for `bytes_transferred`, `failed_attempts`, and `port` when omitted from raw event dicts (preventing `AttributeError: 'numpy.int64' object has no attribute 'fillna'`).
6. **`backend/app/genai_triage.py`**:
   - Added `untrusted_telemetry` to `_INJECTION_PATTERNS` XML tag stripping to prevent `<UNTRUSTED_TELEMETRY>` delimiter breakout.
   - Clamped `deterministic_triage_fallback` `summary` to `[:1000]` to satisfy `GenAITriageOut.summary` `max_length=1000`.
7. **`backend/app/security.py`**: Tracked `_redis_loop` in `get_redis_client()` / `close_redis_client()` to avoid reusing a Redis pool across closed/different asyncio loops.
8. **`backend/app/config.py`**: Aligned default `database_url` password (`omega_dev_password`) with `.env.example` and `docker-compose.yml`.
9. **`database/alembic.ini`**:
   - Added missing `qualname = sqlalchemy.engine` and `qualname = alembic` under `[logger_sqlalchemy]` and `[logger_alembic]` (fixing `KeyError: 'qualname'` crash on `alembic` startup).
   - Updated `script_location = %(here)s/migrations`, `prepend_sys_path = %(here)s/../backend %(here)s/..`, and aligned default `sqlalchemy.url` password to `omega_dev_password`.
10. **`database/migrations/versions/0001_initial_omega_schema.py` & `database/schema.sql`**: Aligned `CHECK` constraints (`users.role`, `security_events.bytes_transferred`, `failed_attempts`, `port`, `alerts.detection_source`, `alerts.status`) and indexes across SQL schema and Alembic migration.
11. **`docker-compose.yml`**: Mounted `./database:/app/database:ro`, `./scripts:/app/scripts:ro`, and `./benchmarks:/app/benchmarks:ro` into `backend` to support the documented `docker compose exec` migration and benchmark commands.
12. **`scripts/benchmark_omega.py`, `scripts/db_failure_drill.py`, `benchmarks/benchmark_suite.py`**: Added `backend/` `sys.path` fallback and guarded Unix-only `import resource` in `benchmark_omega.py` with a cross-platform `_get_peak_rss_mb()` helper.
13. **`backend/tests/test_omega_audit.py`**: Fixed `@omega.local` -> `@example.com` in `test_public_registration_lacks_role_field` (`email-validator==2.2.0` rejects `.local` special-use domains).
14. **`backend/tests/test_omega_stabilization.py` & `.gitignore`**: Added comprehensive regression and integration tests (22 patterns, `_featurize`, GenAI delimiter/length checks, weak JWT validation, `DATABASE_URL`/`CORS_ALLOWED_ORIGINS` normalization, FastAPI auth/RBAC/ingest/triage/refresh-replay/`/health` 503 via `aiosqlite`), added `.gitignore`, and removed committed `__pycache__/*.pyc` artifacts.
15. **Production Deployment Readiness (`render.yaml`, `deploy/backend.Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`, `scripts/seed_admin.py`, `backend/app/config.py`, `docker-compose.yml`):**
    - Replaced `frontend/Dockerfile`'s root `vite dev` server with a multi-stage `npm run build` → non-root `nginxinc/nginx-unprivileged:1.27-alpine` container (`frontend/nginx.conf`, security headers, SPA fallback, `VITE_API_BASE` build arg).
    - Bound `docker-compose.yml` PostgreSQL (`5432`) and Redis (`6379`) ports to `127.0.0.1` instead of `0.0.0.0`.
    - Normalized `postgres://` / `postgresql://` URLs to `postgresql+asyncpg://` and added comma-separated/JSON `CORS_ALLOWED_ORIGINS` parsing in `backend/app/config.py`.
    - Added `${PORT:-8000}` support in `backend/Dockerfile`, root-context `deploy/backend.Dockerfile`, `render.yaml` Blueprint (PG 16 + Key Value/Redis + Docker backend + static frontend), and `scripts/seed_admin.py` initial admin bootstrap CLI.

---

## 4. Phase 3 — Security & Infrastructure Audit Findings

| Severity | Finding | Evidence / Location | Status |
|---|---|---|---|
| **High** | Frontend build/runtime completely broken (`index.html`, `src/main.jsx`, `vite.config.js` missing; invalid `@types/react-dom` version) | `frontend/package.json`, `frontend/public/index.html` | **Fixed** |
| **High** | `frontend/Dockerfile` ran Vite dev server (`npm run dev`, port `5173`) as `root` rather than a multi-stage production build served via non-root Nginx | `frontend/Dockerfile`, `frontend/nginx.conf` | **Fixed** |
| **Medium** | Prompt-injection delimiter breakout possible via `</UNTRUSTED_TELEMETRY>` inside untrusted telemetry | `backend/app/genai_triage.py` | **Fixed** |
| **Medium** | `GET /health` raised unhandled `500` instead of `503` on DB outage | `backend/app/main.py` | **Fixed** |
| **Medium** | `db` (`5432`) and `redis` (`6379`) bound to all interfaces in `docker-compose.yml` (mitigated to `127.0.0.1`); Redis still lacks `requirepass`/ACLs locally; TLS relies on reverse proxy/PaaS | `docker-compose.yml`, `render.yaml` | **Partially mitigated** |
| **Medium** | Login timing side-channel: unknown usernames return `401` immediately without dummy `bcrypt` verification; `/auth/register` and `/auth/refresh` lack rate limits | `backend/app/main.py` | **Open (documented)** |
| **Medium** | `request.client.host` rate limiting can collapse behind reverse proxies without trusted `ProxyHeadersMiddleware` | `backend/app/main.py` | **Open (documented)** |
| **Medium** | Schema drift between `database/schema.sql` and `0001_initial_omega_schema.py` + broken `alembic.ini` logger config | `database/alembic.ini`, `database/schema.sql`, `0001_initial_omega_schema.py` | **Fixed** |
| **Low** | No admin bootstrap/seed script; first `admin` must be provisioned directly in DB; `main.py` lacks `X-Content-Type-Options`/`X-Frame-Options` headers; `env.py` requires JWT env vars at migration time | `backend/app/main.py`, `database/migrations/env.py` | **Open (documented)** |

---

## 5. Phase 4 & 5 — Verification Results (Exact Observed Outcomes)

### Environment Constraints on Host (`Windows`, `Smart App Control` Enabled)
- **Windows Smart App Control** (`VerifiedAndReputablePolicyState = 1`) blocked:
  - `uv` `.exe` launcher shims (`os error 4551`), mitigated cleanly by invoking signed `cpython-3.12.14\python.exe` directly with `--target`.
  - `scikit-learn==1.6.0`'s `_gradient_boosting.pyd` DLL during `from sklearn.ensemble import IsolationForest`.
  - Rollup's `@rollup/rollup-win32-x64-msvc/rollup.win32-x64-msvc.node` during `npm run build` (`vite build`).
- **Missing Host Runtimes:** `docker`, `postgresql`, `redis`, and `wsl` are not installed on this host (and `winget` Git/Node installers required UAC elevation). Signed `Node.js v22.14.0` zip and pure-Python `dulwich` + `aiosqlite` were used in scratch storage.

### Observed Check Results

| Check | Outcome | Exact Scope & Conditions |
|---|---|---|
| **Direct `pytest` (`test_omega_audit.py` + `test_omega_stabilization.py`)** | **FAILED collection (`2 errors`)** | Blocked by Windows Smart App Control loading `sklearn\ensemble\_hist_gradient_boosting\_gradient_boosting.pyd` (`os error 4551`). |
| **Unmocked Non-Sklearn Host Tests** (`config`, `schemas`, `security`, `genai_triage`, `InMemoryFallbackLimiter`) | **5 passed in 1.64s** | Real dependencies (`bcrypt`, `PyJWT`, `pydantic`, `email-validator`), no mocks/stubs. |
| **Harnessed Full Pytest Suite** (`test_omega_audit.py` + `test_omega_stabilization.py`) | **171 passed in 21.10s** | `sklearn.ensemble.IsolationForest` stubbed in test harness due to Smart App Control; FastAPI routes backed by real async `aiosqlite` and fallback rate limiter. Covers all 22 patterns, password >72B, JWT type confusion, refresh rotation & replay family revocation, RBAC, `/health` 503, and GenAI fallback. |
| **Live Uvicorn E2E HTTP Verification** (`127.0.0.1:8009`) | **PASSED** | `IsolationForest` harness-stubbed + `aiosqlite`: verified live HTTP `/health` (`200`), `/api/v1/auth/register` (`201`, role=`viewer`), `/api/v1/auth/login` (`200`), `/api/v1/events/ingest` (`202`, `alerts_created=2`), `/api/v1/alerts` (`200`), `/api/v1/alerts/{id}/triage` (`200`, `deterministic_fallback`), `/api/v1/auth/refresh` (`200`), `/api/v1/auth/logout` (`200`). |
| **Alembic Offline SQL Generation** (`alembic -c database/alembic.ini upgrade head --sql` & `downgrade ...:base --sql`) | **PASSED (exit code 0)** | Generated clean PostgreSQL DDL for all 5 tables, `CHECK` constraints, foreign keys, and indexes from repository root. |
| **Benchmark Script (`scripts/benchmark_omega.py --events 5000 --concurrency 200 --sim-requests 1000`)** | **PASSED (exit code 0)** | `IsolationForest` harness-stubbed: `40789.22 events/sec`, `86059.26 sim req/sec`, `p99=2.174ms`. |
| **Frontend `npm install`** | **PASSED (`added 70 packages in 11s`)** | Using signed `Node.js v22.14.0` / `npm 10.9.2` after fixing `@types/react-dom`. |
| **Frontend `vite build` (`npm run build`)** | **FAILED (`ERR_DLOPEN_FAILED`)** | Blocked by Smart App Control on `rollup.win32-x64-msvc.node`. |
| **Frontend Live Vite Dev Server (`http://127.0.0.1:5173`) + `esbuild` Bundle + Live Browser E2E** | **PASSED** | `VITE v6.4.6` served upgraded SOC UI (`200 OK`, zero console/network errors); `esbuild` bundled `src/main.jsx` + `styles.css`; live browser verified Sign In, KPI cards, `PAT-07: SQL Injection` ingest (`202`), status change to `investigating` (`200`), and `deterministic_fallback` triage (`200`). |
| **Docker Build / Compose / Live PostgreSQL 16 / Live Redis 7** | **NOT EXECUTED (Blocked)** | `docker`, `psql`, `redis-server`, and `wsl` are not installed on this host. |

---

## 6. Recommended Next Steps Before Production

1. Run the full CI pipeline (`.github/workflows/ci.yml`) or `docker compose up -d --build` on a Linux/Docker host to verify un-stubbed `IsolationForest`, `vite build`, live PostgreSQL 16 migrations (`alembic -c /app/database/alembic.ini upgrade head`), live Redis 7 rate limiting, and `scripts/db_failure_drill.py`.
2. Replace `frontend/Dockerfile`'s `npm run dev` with a multi-stage `vite build` + non-root Nginx configuration with TLS termination.
3. Add dummy `bcrypt` timing equalization on unknown-user logins, rate limiting on `/auth/register` and `/auth/refresh`, and Redis authentication (`requirepass`).
