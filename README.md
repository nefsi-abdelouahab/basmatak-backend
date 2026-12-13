# Basmatak Tatatoua — Backend

![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-22C55E)

NestJS/TypeScript API for **Basmatak Tatatoua (بصمتك تطوع)**, a volunteer
marketplace where organizations publish volunteering opportunities, volunteers
apply and submit evidence of completed tasks, and verified experiences turn
into a public **trust layer** that can be checked and shared.

The API is a modular monolith designed to run comfortably on free-tier
infrastructure: one Node process, one MongoDB instance, in-memory rate
limiting, and server-side-only AI provider keys.

> **Frontend repository:** [nefsi-abdelouahab/basmatak-frontend](https://github.com/nefsi-abdelouahab/basmatak-frontend)

---

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [API overview](#api-overview)
- [Scripts](#scripts)
- [Seeding](#seeding)
- [Testing](#testing)
- [AI assistant](#ai-assistant)
- [Deployment](#deployment)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Deferred features](#deferred-features)
- [Contributing](#contributing)
- [License](#license)

---

## Features

### Accounts & security

- JWT authentication with short-lived access tokens and opaque, hashed refresh
  tokens that are **rotated on every refresh**; reuse of a rotated token is
  detected and rejected.
- Email/password registration, login, logout, email verification, and password
  reset/change.
- Role-based access for **volunteer**, **organization**, and **admin**
  accounts.
- Global guards for identity, account suspension, email verification, roles,
  maintenance mode, and rate limiting — applied in that order.
- Strict input validation, Helmet, CORS allowlisting, and a uniform error body.

### Core volunteer loop

1. Organizations create and publish opportunities.
2. Volunteers browse, save, and apply.
3. Organizations accept applicants, creating participations.
4. Volunteers submit evidence (text + media) for completed work.
5. Organizations approve submissions, which mint **verified experiences**.
6. Verified experiences power public profiles, portfolio entries, reviews, and
   downloadable attestations.

### Organization workspace

- Guided onboarding and fact-sheet/profile completion.
- Opportunity lifecycle: draft → published → in progress → completed, plus
  close and cancel paths.
- Applicant inbox with accept/reject and status history.
- Participant roster with aggregates and an organization activity feed.
- Submission review inbox (approve or request changes).
- Experience records with CSV export.
- Verification dossier submission.
- Public organization profile, reliability signal, and public opportunity
  listings.

### Volunteer workspace

- Profile with skills, availability, location, portfolio, and media.
- Opt-out public talent profile and a print-ready CV surface.
- Favorites (bookmarks) with live card state.
- Applications, tasks, participation details, and evidence submission.
- Verified experience list with streamed PDF attestation + QR verification.
- Reviews, notifications, and per-user notification preferences.

### Trust layer

- Public verification by code (`GET /api/v1/verify/:verificationCode`).
- Public talent directory and volunteer profiles with visibility controls.
- Organization reliability score and publish gate.
- Registry IDs on volunteers, organizations, opportunities, and experiences
  (`VOL-…`, `ORG-…`, `OPP-…`, `EXP-…`) — display-only, never route keys.

### Administration

- Platform analytics and counters.
- Filterable/CSV-exportable lists for volunteers, organizations,
  opportunities, and verifications.
- Moderation actions (suspend, reactivate, remove content) with status
  histories and atomic transitions.
- Participant dossiers, reports queue, audit logs, system notices, and
  platform settings.
- System status/maintenance surface.

### Communication & media

- In-app notifications with per-user preferences.
- Email through SMTP (Brevo/Gmail); when unset, mail is rendered to the logger
  (`LogMailService`) for safe local development.
- Media storage via local disk (development) or Supabase Storage (production).
- Streamed CSV exports and PDF attestations.

### AI assistant

- Server-side assistant grounded in platform data and a bilingual knowledge
  base, streamed over SSE.
- Read-only tools for opportunities, organizations, reference data, platform
  stats, and knowledge search.
- Hard in-memory budgets: per-IP and global RPM/RPD, concurrency, token budget,
  tool rounds, and output caps.
- Kill switch, degraded modes, and deterministic retrieval fallback when the
  provider quota is exhausted.
- Provider keys never leave the server.

---

## Tech stack

| Layer | Choice |
|---|---|
| Framework | [NestJS 10](https://nestjs.com) + TypeScript (strict) |
| Database | MongoDB via [Mongoose 8](https://mongoosejs.com) |
| Auth | JWT access/refresh, Passport, bcrypt, hashed rotated sessions |
| API docs | [Swagger/OpenAPI 3](https://docs.nestjs.com/openapi/introduction) |
| Validation | `class-validator` + `class-transformer` |
| Security | Helmet, CORS allowlist, throttling, global guards |
| Mail | Nodemailer (SMTP) with a logger fallback |
| Files | Local disk (dev) or Supabase Storage |
| Exports | `csv-stringify`, PDFKit, `qrcode` |
| AI | Google Gemini / Groq (server-side), SSE streaming |
| Tests | Jest + Supertest + `mongodb-memory-server` |
| Runtime | Node.js 20+ |

---

## Architecture

```text
HTTP request
   │
   ├─ Helmet / CORS / body limits
   ├─ Global validation pipe
   ├─ Guards: JWT identity → suspension → email verified → roles
   │           → maintenance → throttler
   ├─ Controller (route + DTO validation)
   ├─ Service (business rules, transactions, events)
   ├─ Mongoose model
   └─ MongoDB
```

- **Modular monolith.** Each domain has its own module, controller, service,
  schemas, and DTOs under `src/<domain>/`.
- **Global prefix.** Every route is served under `/api/v1`; Swagger UI lives at
  `/api/docs`.
- **Uniform errors.** All failures return
  `{ statusCode, code, message, details? }`; business errors carry a stable
  `code` (for example `AUTH_INVALID_CREDENTIALS`).
- **Cursor pagination.** List endpoints return
  `{ items, nextCursor, limit, total, page, pages }`, so clients can use either
  cursors or page numbers.
- **Single-instance assumptions.** Rate limiting, AI budget counters, and
  in-process events live in memory. Running multiple instances would require a
  shared store (Redis) and a job queue.
- **Reference data.** Wilayas, municipalities, skill categories, and skills are
  seeded idempotently and exposed through public endpoints.
- **Registry IDs.** Human-readable IDs are minted through atomic counters and
  are separate from MongoDB `_id` values.

---

## Project structure

```text
backend/
├── ai-agent/                     # Bilingual knowledge base for the assistant
│   ├── 01-about/ … 09-ai-agent/  # Markdown sources (en/ar)
│   └── _config/
├── src/
│   ├── activity/                 # Organization + volunteer activity feeds
│   ├── admin/                    # Analytics, moderation, lists, dossiers
│   ├── ai-agent/                 # Chat transport, routing, tools, quotas
│   ├── applications/             # Volunteer → opportunity applications
│   ├── auth/                     # Register/login/refresh/reset, guards
│   ├── common/                   # Filters, pipes, guards, counters, pagination
│   ├── core/                     # Settings, maintenance, system status, jobs
│   ├── favorites/                # Bookmarked opportunities
│   ├── health/                   # Liveness endpoint
│   ├── locations/                # Wilayas + municipalities
│   ├── mail/                     # SMTP + logger fallback
│   ├── media/                    # Uploads and storage providers
│   ├── notifications/            # In-app notifications
│   ├── opportunities/            # Opportunity lifecycle and discovery
│   ├── organizations/            # Organization accounts and profiles
│   ├── participations/           # Roster, aggregates, org dashboard
│   ├── portfolio/                # Public portfolio entries
│   ├── reports/                  # User reports and moderation queue
│   ├── reviews/                  # Reviews and ratings
│   ├── scripts/                  # Seeding, backfills, AI eval/regression
│   ├── seed-data/                # Wilayas, municipalities, skills catalogs
│   ├── skills/                   # Skill categories and skills
│   ├── submissions/              # Evidence submissions
│   ├── trust/                    # Reliability + publish gate
│   ├── users/                    # Shared account data
│   ├── verifications/            # Verified experiences + attestations
│   ├── volunteers/               # Volunteer profiles and public talents
│   ├── app.module.ts
│   └── main.ts
├── test/                         # E2E suites + in-memory Mongo test rig
├── .env.example                  # Every environment variable, with comments
├── nest-cli.json
├── tsconfig.json
└── package.json
```

---

## Requirements

- **Node.js >= 20 LTS**, **npm >= 10**
- **MongoDB** for local development: either a local `mongod` or an Atlas
  connection string in `MONGO_URI`.
  - Tests do **not** need MongoDB — they start an in-memory replica set.
- The frontend (optional, for end-to-end manual testing): see the
  [frontend repository](https://github.com/nefsi-abdelouahab/basmatak-frontend).

---

## Getting started

```bash
git clone https://github.com/nefsi-abdelouahab/basmatak-backend.git
cd basmatak-backend
npm install
```

Copy the environment template and fill in at least the JWT secrets:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Minimal local `.env`:

```ini
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/basmatak
JWT_ACCESS_SECRET=replace-with-a-long-random-secret
JWT_REFRESH_SECRET=replace-with-another-long-random-secret
JWT_ACCESS_TTL=15m
JWT_REFRESH_TTL=30d
CORS_ORIGIN=http://localhost:3000
SWAGGER_ENABLED=true
```

Start the development server:

```bash
npm run start:dev
```

Verify it is up:

- Health: `GET http://localhost:5000/api/v1/health`
  → `{ "status": "ok", "version": "0.0.1" }`
- Swagger UI: <http://localhost:5000/api/docs> (requires
  `SWAGGER_ENABLED=true` and `NODE_ENV != production`)

> Run commands from the `backend/` directory. `ConfigModule` loads `./.env`
> relative to the working directory.

### First-time data setup

```bash
npm run seed:locations   # 58 wilayas + 1541 municipalities
npm run seed:skills      # 7 categories + 22 skills
npm run seed:admin       # admin from ADMIN_EMAIL / ADMIN_PASSWORD
```

`npm run seed:demo` adds a demo organization and sample opportunities; use it
only on throwaway databases. `npm run seed:all` runs locations → skills →
admin → demo.

---

## Environment variables

All names are exact. Every variable the app reads is documented, with per-line
comments, in [`.env.example`](./.env.example). The most important ones:

| Variable | Required in production | Default | Meaning |
|---|---|---|---|
| `PORT` | — (injected by the host) | `3000` | HTTP port. Local setups commonly use `5000`. |
| `NODE_ENV` | ✓ | `development` | `production \| development \| test` |
| `MONGO_URI` | ✓ | `mongodb://127.0.0.1:27017/basmatak` | MongoDB connection string. |
| `CORS_ORIGIN` | ✓ | *empty → no cross-origin* | Comma-separated origin allowlist. Wildcards are rejected; unset/empty denies cross-origin requests. |
| `FRONTEND_URL` | — | `http://localhost:3000` | Single frontend origin used for links (for example verification URLs/QR codes). |
| `PUBLIC_BASE_URL` | ✓ | — | Public backend base URL used in emails and absolute links. |
| `TRUST_PROXY` | — | `false` (dev) / `1` (prod) | Express `trust proxy`: hop count, `false` to disable, or `true` only when never directly reachable. |
| `LOG_LEVEL` | — | `log` | `log \| error \| warn \| debug \| verbose` |
| `SWAGGER_ENABLED` | — | `false` | Serves Swagger UI at `/api/docs` when `true` and not production. |
| `THROTTLE_TTL` / `THROTTLE_LIMIT` | — | `60` / `100` | In-memory rate limit per TTL window (seconds / requests). |
| `JOBS_KEY` | ✓ | — | Secret for `POST /api/v1/internal/jobs/run` (`X-Jobs-Key` header). |
| `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | ✓ | **fail-fast at boot** | Token signing secrets. |
| `JWT_ACCESS_TTL` / `JWT_REFRESH_TTL` | — | `15m` / `30d` | Token lifetimes. |
| `EMAIL_VERIFICATION_REQUIRED` | — | `false` | Require a verified email before publishing, applying, or submitting. |
| `MAIL_HOST` … `MAIL_FROM` | ✓ | empty → logger fallback | SMTP settings: `MAIL_PORT`, `MAIL_SECURE`, `MAIL_USER`, `MAIL_PASS`, `MAIL_FROM`. |
| `STORAGE_PROVIDER` | ✓ | `local` | `local` (writes to `./storage`, dev only) or `supabase`. |
| `STORAGE_LOCAL_DIR` | — | `./storage` | Override for local storage. |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_BUCKET` | ✓ (when `supabase`) | — | Supabase Storage credentials. |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | ✓ | — | Admin account created/updated by `npm run seed:admin`. |
| `PUBLISH_GATE_ENABLED` | — | `false` | Hard-locks opportunity publishing until the gate is released. |
| `AI_AGENT_ENABLED` | — | `false` | Kill switch. Only the literal string `true` enables the assistant. |
| `AI_AGENT_PROVIDER` / `AI_AGENT_MODEL` | — | `gemini` / `gemini-3.8-flash` | Provider adapter (`gemini`, `groq`, `mock`, `fake`) and model id. |
| `GEMINI_API_KEY` / `GROQ_API_KEY` | ✓ (when the matching provider is enabled) | — | Server-side provider keys. Never expose them to the frontend or commit them. |
| `AI_AGENT_KNOWLEDGE_DIR` | — | `<backend>/ai-agent` | Knowledge-base root. |
| `AI_AGENT_MAX_*`, `AI_AGENT_*_RPM/RPD`, `AI_AGENT_DAILY_TOKEN_BUDGET` | — | safe defaults | Hard budgets for tokens, history, knowledge, tool rounds, concurrency, and rate limits. |
| `AI_AGENT_RETRIEVAL_FALLBACK` | — | `true` | Use extractive snippets when the LLM budget is exhausted. |

> `MAIL_HOST` empty means no mail is sent: messages are rendered to the logger.
> That is fine for local development and safe (but useless) in production.

---

## API overview

- **Base path:** `/api/v1`
- **Auth:** `Authorization: Bearer <accessToken>`; refresh via
  `POST /api/v1/auth/refresh`.
- **Content type:** JSON. Streamed endpoints return `text/csv` or
  `application/pdf` with `Content-Disposition: attachment`.
- **Swagger UI:** `/api/docs` (development only).

| Group | Path prefix | Purpose |
|---|---|---|
| Health | `/health` | Liveness + version. |
| Auth | `/auth` | Register, login, refresh, logout, verify email, reset password. |
| Users | `/users` | Current account data. |
| Volunteers | `/volunteers` | Profiles, public talents, dashboard. |
| Organizations | `/organizations` | Profiles, onboarding, public profiles, reliability. |
| Opportunities | `/opportunities` | Public discovery + organization CRUD/lifecycle. |
| Applications | `/applications` | Apply, list, accept/reject, withdraw. |
| Participations | `/participations` | Roster, participant details, organization aggregates. |
| Submissions | `/submissions` | Evidence upload, review, approval. |
| Verifications | `/verifications`, `/verify` | Verified experiences, attestation PDF/QR, public code lookup. |
| Reviews | `/reviews` | Reviews and ratings. |
| Favorites | `/favorites` | Saved opportunities. |
| Portfolio | `/portfolio` | Public portfolio entries. |
| Media | `/media` | Upload/confirm/delete media. |
| Notifications | `/notifications` | In-app notifications and preferences. |
| Activity | `/activity` | Organization and volunteer feeds. |
| Admin | `/admin` | Analytics, lists, moderation, dossiers, audit logs, settings. |
| Reports | `/reports` | User reports and moderation queue. |
| Trust | `/trust`, `/organizations/...` | Publish gate and reliability. |
| System | `/system` | Public system status + maintenance state. |
| Jobs | `/internal/jobs` | Protected scheduler entry point (`X-Jobs-Key`). |
| AI | `/ai-agent` | `GET /status`, `POST /chat` (SSE stream). |

Common response shapes:

```jsonc
// Error
{ "statusCode": 400, "code": "VALIDATION_FAILED", "message": "…", "details": [] }

// Cursor/page list
{ "items": [], "nextCursor": null, "limit": 20, "total": 0, "page": 1, "pages": 0 }
```

Refer to Swagger for the exact DTOs, query parameters, and per-route roles.

---

## Scripts

| Command | What it does |
|---|---|
| `npm run build` | Compile to `dist/` (`nest build`). Runs `ai:check` first. |
| `npm run start:dev` | Watch-mode dev server (`nodemon`). |
| `npm run start:prod` | Run the compiled build (`node dist/main`). |
| `npm run lint` | ESLint + Prettier (`--fix`). |
| `npm run format` | Prettier on `src/` and `test/`. |
| `npm test` | Jest unit tests (in-memory MongoDB). |
| `npm run test:watch` | Unit tests in watch mode. |
| `npm run test:cov` | Unit tests with coverage. |
| `npm run test:e2e` | E2E suite (in-memory MongoDB replica set). |
| `npm run ai:check` | Validate the assistant configuration/knowledge base. |
| `npm run ai:eval` | Run the AI evaluation suite. |
| `npm run ai:regression` | Run AI regression scenarios and write baselines. |
| `npm run seed:locations` | Seed wilayas + municipalities. |
| `npm run seed:skills` | Seed skill categories + skills. |
| `npm run seed:admin` | Create/update the admin account. |
| `npm run seed:demo` | Seed a demo organization and opportunities. |
| `npm run seed:dev` | Seed the local development dataset. |
| `npm run seed:backfill-registry-ids` | Mint missing registry IDs on existing rows. |
| `npm run seed:all` | Locations → skills → admin → demo. |

---

## Seeding

Seed scripts are idempotent and driven by `src/scripts/seed.ts`
(`--only <group>` selects a group). They write to whatever `MONGO_URI` points
at, so double-check the target database before running them.

- `locations` — 58 wilayas + 1541 municipalities, upserted by code.
- `skills` — 7 categories + 22 skills, upserted by slug; stale slugs pruned.
- `admin` — upserted from `ADMIN_EMAIL` / `ADMIN_PASSWORD`; an existing
  password is preserved unless `SEED_ADMIN_RESET=true`.
- `backfill-registry-ids` — safe no-op on fresh databases.

Avoid `seed:demo` / `seed:all` on a database that holds real pilot data.

---

## Testing

All automated tests use an in-memory MongoDB replica set, so no external
database is needed or touched:

```bash
npm run lint
npm test
npm run test:e2e
```

- **Unit tests** live next to the code as `*.spec.ts` (100+ files). They cover
  services, guards, pipes, mappers, AI routing/policy, and validation.
- **E2E suites** live in `test/` as `*.e2e-spec.ts` (40+ files). They boot the
  real Nest application and cover the full volunteer loop, admin surfaces,
  public verification, AI orchestration/security/quota behavior, deployment
  configuration, indexes, and throttling.
- The shared database rig is `test/utils/test-db.ts`; mail is captured by
  `test-mail.service.ts` instead of being sent.

The E2E `load-smoke` suite provides a lightweight performance check; the suite
runs sequentially enough to be stable on a laptop and in CI.

---

## AI assistant

The assistant runs entirely on the backend:

- **Transport:** `POST /api/v1/ai-agent/chat` streams `status`, `meta`,
  `token`, `sources`, `cards`, `error`, and `done` SSE events.
- **Grounding:** answers come from a deterministic router, read-only tools, and
  the bilingual Markdown knowledge base in `ai-agent/` (about, concepts, user
  roles, workflows, pages, privacy, FAQ, AI behavior).
- **Providers:** Google Gemini (default) or Groq. `mock`/`fake` adapters support
  tests. Keys are read only on the server.
- **Limits:** input/output tokens, history size, knowledge chunks, tool rounds,
  tool rows, per-IP and global RPM/RPD, concurrency, and a daily token budget.
  When exhausted, the assistant degrades to retrieval-only answers instead of
  failing hard.
- **Privacy:** prompts and answers are not logged; only metrics (tokens, mode,
  latency) are recorded. Provider keys never appear in logs or responses.
- **Kill switch:** omit or set `AI_AGENT_ENABLED=false` to disable chat; the
  API returns `AI_AGENT_DISABLED`.

To customize the knowledge base, edit the Markdown files under `ai-agent/` and
set `AI_AGENT_KNOWLEDGE_DIR` if you keep them elsewhere. Run
`npm run ai:check` after changes.

---

## Deployment

The backend is designed for a free-tier setup: **Render** (web service) +
**MongoDB Atlas M0** + an external scheduler for keep-alive and jobs.

Build and start commands:

```bash
npm ci
npm run build
npm run start:prod
```

Checklist:

1. Create the service with **Node 20**, root directory `backend`, health check
   path `/api/v1/health`.
2. Set every required variable from `.env.example` in the host dashboard.
   At minimum: `NODE_ENV=production`, `MONGO_URI`, `JWT_ACCESS_SECRET`,
   `JWT_REFRESH_SECRET`, `CORS_ORIGIN`, `PUBLIC_BASE_URL`, `JOBS_KEY`,
   `STORAGE_PROVIDER`, and the Supabase/mail values you use.
3. Allow the host to reach MongoDB Atlas (network access rule). The MVP
   convenience rule `0.0.0.0/0` is temporary — restrict it to known IPs before
   production.
4. Point the frontend at `https://<service>/api/v1` and add its origin to
   `CORS_ORIGIN`. Wildcards are rejected.
5. Keep the instance warm and run periodic jobs by calling
   `POST /api/v1/internal/jobs/run` with the `X-Jobs-Key` header from an
   external scheduler.
6. Set `SWAGGER_ENABLED=false` in production; Swagger is never served when
   `NODE_ENV=production`, regardless of the flag.

Free instances sleep after idle periods (cold start around a minute), so the
scheduler doubles as a keep-alive. In-memory rate limits and AI counters reset
on restart.

---

## Security notes

- Keep `.env` out of Git. `.env.example` must contain placeholders only.
- Generate long random values for `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`,
  and `JOBS_KEY` (for example `openssl rand -hex 32`).
- `CORS_ORIGIN` is fail-closed: unset or wildcard entries deny cross-origin
  requests. List exact origins.
- `TRUST_PROXY` defaults to `false` outside production so `X-Forwarded-For`
  cannot be spoofed; set it to the exact hop count behind a proxy.
- Refresh tokens are stored hashed and rotated; reuse revokes the session.
- Provider API keys stay server-side. Never expose them through the frontend,
  SSE, logs, or error messages.
- Rate limiting is in-memory and single-instance; it is not a substitute for a
  WAF or a shared limiter in a multi-instance deployment.
- Media uploads are validated and served with safe headers; local storage is
  for development only.
- Audit logs record administrative actions; do not log credentials or tokens.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Boot fails immediately | `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` missing. |
| API connects to an empty database | `MONGO_URI` unset → silent fallback to `mongodb://127.0.0.1:27017/basmatak`. Check the boot log. |
| Frontend gets CORS errors | Add its exact origin to `CORS_ORIGIN`. Bare `*` is dropped; empty denies all cross-origin. |
| No Swagger UI | Needs `SWAGGER_ENABLED=true` **and** `NODE_ENV != production`. |
| No emails | `MAIL_HOST` is empty → `LogMailService`; check the logs. |
| Uploads disappear after restart | `STORAGE_PROVIDER=local` writes to gitignored `./storage/`. Use Supabase for persistence. |
| `401` right after deploy | Secrets changed between restarts, or the access token expired and refresh failed. Keep secrets stable. |
| AI chat returns `AI_AGENT_DISABLED` | `AI_AGENT_ENABLED` is not the literal `true`. |
| AI chat returns `AI_AGENT_PROVIDER_UNAVAILABLE` | Missing provider key, unknown provider, or malformed model id. |
| AI answers are degraded/limited | Quota mode or budget exhaustion; check the `meta`/`status` events and daily budget variables. |
| Tests cannot start MongoDB | Run `npm test` (in-memory server). On first run it downloads a MongoDB binary; ensure network access. |
| Transactions fail in tests | The in-memory rig must be a replica set; use the shared `test/utils/test-db.ts` setup. |

---

## Deferred features

Out of scope for the MVP by design:

- **Organization team members.** Each organization account is currently a
  single user (`organizations.userId` is unique). Multi-member organizations
  would need an `organization_members` collection, invitation tokens, a
  membership guard, and routes nested under
  `/organizations/:organizationId/...`.

---

## Contributing

1. Branch from `main`: `feat/<topic>`, `fix/<topic>`, or `chore/<topic>`.
2. Keep the module layout: controller → service → schema/DTO, with business
   rules in services.
3. Add or update tests with every behavior change. Do not weaken existing
   guards, validation, or budget limits.
4. Before opening a pull request, run:

   ```bash
   npm run lint
   npm test
   npm run test:e2e
   npm run build
   ```

5. Use conventional commit messages, for example
   `feat(favorites): add organization favorites` or
   `fix(hours): convert stored minutes at display`.
6. Document new environment variables in `.env.example` and in the table above.

---

## License

Released under the [MIT License](./LICENSE).

Copyright (c) 2026 Nefsi Abdelouahab.
