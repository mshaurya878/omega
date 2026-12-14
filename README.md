# Project Omega

**Project Name:** Project Omega  
**Project Owner:** Shaurya Mishra / Shauryan Kumar

## Repository Layout
* `backend/app/` — FastAPI app, JWT/refresh rotation, Redis rate limiting, `IsolationForest` + rule engine, `httpx` GenAI triage with prompt-injection guards, SQLAlchemy async models & schemas.
* `backend/tests/` — Automated audit & test suite (`test_omega_audit.py`).
* `frontend/` — React security monitoring console (`src/App.jsx`, `public/index.html`, `package.json`, `Dockerfile`).
* `database/` — `schema.sql`, `alembic.ini`, and Alembic migrations (`migrations/env.py`, `migrations/versions/0001_initial_omega_schema.py`).
* `scripts/` & `benchmarks/` — Reproducible 1M-event, 10,000-client concurrency, DB insert, and DB failure-recovery scripts.
* `security/` & `docs/` — Security audit notes and deployment documentation.
* `.github/workflows/ci.yml` — Automated CI pipeline.

See `docs/ARCHITECTURE_AND_DEPLOYMENT.md` and `security/SECURITY_AUDIT.md` for full setup instructions and limitations.
