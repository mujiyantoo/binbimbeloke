# BIN Bimbel — new-student registration (PSB)

Online admission form for a tutoring centre: a FastAPI + SQLAlchemy backend and a React frontend.
Prospective students (or their parents) fill the form, it is validated on the server, and the
submission is stored in PostgreSQL.

## What it does

- Multi-step registration form: student details, parent/guardian details, chosen programme,
  subjects, preferred day and time, referral, and consent.
- Server-side validation with Pydantic — required fields, gender (`L`/`P`), email format, age limits.
- Async SQLAlchemy models with `asyncpg`; PostgreSQL (tested on Neon).
- API for listing and reading submissions, so the admin office can follow up.

## Tech stack

| Layer | Choice |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy 2 (async), Pydantic |
| Database | PostgreSQL (asyncpg) |
| Frontend | React (Create React App + craco), shadcn/ui, React Hook Form + Zod |
| Hosting | Vercel / Netlify (frontend), serverless or Procfile-based Python host (API) |

## API

Base path: `/registrations`

- `POST /registrations` — submit a registration
- `GET /registrations` — list registrations
- `GET /registrations/{id}` — one registration

## Registration model

Student: full name, nickname, gender, place/date of birth, previous school, class, address, phone,
email. Parent: father and mother names, occupations, phones, address. Programme: programme name,
subjects, day, time. Plus referral, consent flag and registration date.

## Getting started

**Backend**

```bash
cd api
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # set DATABASE_URL
uvicorn server:app --reload
```

**Frontend**

```bash
cd frontend
npm install
npm start
```

`.env` for the API:

```env
DATABASE_URL=postgresql://user:password@host:5432/bimbel_db
```

`database.py` rewrites `postgres://` and `postgresql://` to `postgresql+asyncpg://` and falls back
to a local database when nothing is set.

## Project structure

```
api/
  server.py            FastAPI app entry
  database.py          async engine + session factory
  models/registration.py   SQLAlchemy model + Pydantic schemas
  routes/registrations.py   endpoints
frontend/
  src/                 React app (form, components, shadcn/ui)
netlify.toml  vercel.json   deploy configuration
```

> Note: the `api/` and `backend/` folders are duplicates from an earlier deployment attempt; `api/`
> is the one that is wired up.
