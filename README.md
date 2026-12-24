# Vivek Kudande Portfolio Platform

A monorepo for Vivek Kudande's portfolio and internship platform. Phase 1 provides the Next.js/TypeScript frontend, FastAPI backend, PostgreSQL configuration, SQLAlchemy models, Alembic migration, and local Docker Compose setup.

## Repository layout

```text
frontend/       Next.js App Router, TypeScript, Tailwind CSS, Framer Motion
backend/        FastAPI, Pydantic Settings, SQLAlchemy, Alembic
docker-compose.yml
.env.example
```

## Prerequisites

- Node.js 20.9 or newer and npm
- Python 3.11 or newer
- Docker Desktop with the Compose plugin (for the full local stack)

## Run the full stack with Docker Compose

1. Copy `.env.example` to `.env` and set a local PostgreSQL password.
2. From the repository root, run:

   ```powershell
   docker compose up --build
   ```

3. Open the frontend at <http://localhost:3000>. The API health endpoint is <http://localhost:8000/api/v1/health>; interactive API docs are at <http://localhost:8000/docs>.
4. Apply the initial schema in another terminal:

   ```powershell
   docker compose exec api alembic upgrade head
   ```

The database health check runs before the API starts. PostgreSQL data is stored in the `postgres_data` named volume. Use `docker compose down` to stop services; `docker compose down -v` also removes the local database volume.

## Run frontend and API directly

Start PostgreSQL with Compose, then create a Python environment and install backend dependencies:

```powershell
python -m venv backend/.venv
backend/.venv/Scripts/python.exe -m pip install -r backend/requirements.txt
Copy-Item .env.example .env
```

Run the migration and API from the repository root:

```powershell
backend/.venv/Scripts/python.exe -m alembic -c backend/alembic.ini upgrade head
backend/.venv/Scripts/python.exe -m uvicorn app.main:app --app-dir backend/src --reload --host 0.0.0.0 --port 8000
```

In a second terminal:

```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```

For direct host development, `.env`'s `DATABASE_URL` and `API_INTERNAL_URL` should point to `localhost`.

## Initial data model

- `users`: UUID identity, unique email, password hash, role, verification timestamp, and audit timestamps.
- `internship_applications`: applicant and academic details, selected domain, resume object key, application status, and audit timestamps.

The initial migration is deliberately explicit. Apply future schema changes through new Alembic revisions rather than creating tables at application startup.

## Configuration and security

All settings are read from environment variables. `.env` is ignored by Git; never commit real secrets. The example values are for local setup only. Authentication, rate limiting, Supabase Storage, Resend, and role-protected operations are planned for later phases and are not implemented by this infrastructure phase.

## Phase 1 verification

The API exposes a database-aware health check. A healthy response confirms the API can execute `SELECT 1` against PostgreSQL. Compose startup and the database check require Docker Desktop, which must be running on the machine that executes the commands.

