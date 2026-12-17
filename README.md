# ReportaYa

**Maintenance issue reporting and tracking system for a condominium** · Team 5 · TC5062

> **About this repository.** ReportaYa is the project I built with my team in the software development course TC5062 of the Master's in Applied Artificial Intelligence at Tec de Monterrey (fall 2026). I'm uploading it to my profile as part of my portfolio; the team's original repository is [CLA-TC5062-SN2026/TC5062-5](https://github.com/CLA-TC5062-SN2026/TC5062-5), and its full history is preserved here.
>
> **Who built it.** Manuel Medina, Alejandro Arreola, Luis Guerrero and me, Emmanuel Castañeda «Lupus». Alejandro and Luis each wrote a version of the SRS, which we then merged together; Manuel built the backend CRUD services. I was in charge of integrating the frontend (React + Vite), JWT authentication, deployment (Docker Compose and Render), CI and the final fixes to the reporting flow.
>
> **Collaboration with Claude.** I worked with Claude (Anthropic) as an assistant during the project: it helped me propose and review code, documentation and tests, and some commits appear under its name. The decisions, the review of what was integrated and the delivery are mine and the team's. The retrospective ([`S11_A1/retrospectiva_proyecto.md`](S11_A1/retrospectiva_proyecto.md)) describes how we used the agent in each phase.
>
> **Language.** The app's interface, the code identifiers and the course deliverables (SRS, architecture, retrospective) are in Spanish; this README is in English.

![Python](https://img.shields.io/badge/Python-3.13-3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-0.165-009688) ![React](https://img.shields.io/badge/React-19.3-61DAFB) ![Tests](https://img.shields.io/badge/tests-134%2F134-2ea44f) ![Contract](https://img.shields.io/badge/contract-68%2F68_operations-2ea44f)

## The problem it solves

In the condominium, maintenance issues arrive through WhatsApp, phone calls, the gatehouse, email or word of mouth, and get written down in a notebook or a spreadsheet. There is no single record: reports get lost among other messages, two people report the same thing, nobody knows the status of each one, and the Administration has no dated evidence to answer residents or the committee.

**ReportaYa** puts everything in one place:

- The **resident** reports from their phone with photos and location, and checks the status and the scheduled visit without asking.
- **Administration** and **Security** log notices that arrive through other channels, with the real date of the notice.
- **Administration** classifies, assigns and closes. **Maintenance** (in-house staff or a contractor) records progress and photo evidence.
- The resident confirms whether the repair was done right («Ya quedó» / «Sigue fallando», i.e. "It's fixed" / "Still failing"), and nothing is closed without that review.
- Administration measures response time against a target per priority, detects recurring failures and brings the committee a PDF with verifiable figures.

Requirements: [`S03_A1/SRS_equipo.md`](S03_A1/SRS_equipo.md) (27 functional requirements, RF). Traceability: [`S11_A1/matriz_trazabilidad.md`](S11_A1/matriz_trazabilidad.md) (**27 of 27 RF complete**). In the SRS, RF = functional requirement and RNF = non-functional requirement.

## Architecture

```mermaid
flowchart LR
    subgraph Cliente["Browser (phone or computer)"]
        SPA["React 19 + Vite SPA (PWA)<br/>Tailwind · React Router<br/>services/ (apiClient + JWT)"]
        COLA[("IndexedDB · cache<br/>offline submissions (RNF-11)")]
        SPA <--> COLA
    end
    SPA -- "HTTPS /api/v1 (JSON, multipart, Idempotency-Key)" --> PROXY["Proxy<br/>Vite in development · Caddy in production"]
    PROXY --> API
    subgraph API["FastAPI backend (app/)"]
        direction TB
        SEC["security.py<br/>JWT · bcrypt · role permissions"]
        R["routers/<br/>auth · catalogo · usuarios · reportes<br/>flujo · archivos · metricas · avisos"]
        DOM["Domain<br/>visibilidad.py (matrix 2.3) · reglas.py (states)<br/>notificaciones.py (notices) · cuentas.py (links)<br/>reloj.py (RNF-10)"]
        SEC --> R --> DOM
    end
    DOM --> DB[("SQLite<br/>db/esquema_bd.sql<br/>33 tables · insert-only triggers")]
    DOM --> FILES[["almacen.py · AlmacenArchivos (RNF-08)<br/>local disk or S3-compatible"]]
    DOM --> MAIL[["correo.py · ServicioCorreo<br/>simulated (correos/*.txt) or SMTP"]]
    RESP["Daily backup (RNF-14)<br/>scripts/respaldo.py"] --> DB
    TAREA["Periodic task (60 s)<br/>email retries · stalled reports"] --> DOM
```

- **A single collection of reports, scoped by role.** `GET /reports` and `GET /reports/{folio}` return only what the SRS visibility matrix (2.3) allows the requester to see. Someone else's report returns 404, and confidential fields (notes, amount, owner, person in charge) are removed before responding (`app/visibilidad.py`, RNF-05).
- **State transitions are sub-resources created with POST** (`assignments`, `cycles`, `completions`, `resident-responses`, `closures`, `cancellations`, `reopenings`, `merges`). `app/reglas.py` holds the table of allowed transitions (State pattern) and anything else returns 409.
- **Notices are decoupled from the flow** (Observer pattern). Each transition says what happened and `notificaciones.py` decides whom to notify according to the RF-11 table. The notice and the pending email are saved in the same transaction as the change; the email is sent afterwards and retried 3 times every 10 minutes.
- **The clock can be fixed** (`app/reloj.py`): tests fix the time to verify the 72 h, 1 h and 30-day deadlines and the dashboard times (RNF-10).
- **History is immutable:** insert-only triggers in the database and `DELETE` → 403 (RNF-07).
- **Works with poor signal (RNF-11).** The app is a PWA: the service worker caches the interface, queries already made stay cached, and a report or a completion captured offline is saved with its photos in IndexedDB. It is sent automatically when the connection returns, with an `Idempotency-Key`, so a retry never duplicates the report. The user sees each submission as «Pendiente» (pending) or «Enviado» (sent) under «Envíos sin conexión» (offline submissions).
- **Files and email behind an interface** (dependency inversion): `ALMACEN=local|s3` and `CORREO_MODO=simulado|smtp` switch the implementation without touching the rules (RNF-08).

## Tech stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Backend | Python | 3.11+ (tested on 3.13) | API language |
| | FastAPI / Uvicorn | 0.165 / 0.54 | REST API and ASGI server |
| | Pydantic | 2.13 | Strict body validation (`extra="forbid"`) |
| | SQLite | 3.x (bundled with Python) | Database (`db/esquema_bd.sql`) |
| | PyJWT / bcrypt | 2.15 / 5.0 | HS256 JWT sessions and salted password hashes (RNF-06) |
| | ReportLab | 5.0 | Dashboard export to PDF (RF-23) |
| | python-multipart, python-dotenv | — | Forms with photos and `.env` configuration |
| | boto3 | 1.44 | S3-compatible photo storage: AWS S3, Cloudflare R2, MinIO (RNF-08) |
| Frontend | React / React DOM | 19.3 | Interface (SPA) |
| | React Router | 7.18 | Routes and protected routes |
| | Vite | 8.3 | Dev server and build |
| | Tailwind CSS | 4.3 | Responsive styles from 360 px (RNF-01) |
| | oxlint | 1.90 | Frontend static analysis |
| | Service worker + IndexedDB | — | Installable PWA and offline submissions (RNF-11), no extra dependencies |
| Tests | pytest · requests · jsonschema · PyYAML | 8 · 2.31 · 4.20 · 6 | Business rules and contract against the YAML |
| | moto · aiosmtpd | 5.2 · 1.4 | Simulated S3 and SMTP server in tests |
| | Playwright + Chrome · axe-core | 1.63 · 4.14 | E2E, offline mode, upload on a throttled network and WCAG audit |
| | httpx (asyncio) | 0.28 | RNF-03 load test (`scripts/prueba_carga.py`) |
| CI | GitHub Actions | — | flake8, pytest, contract, frontend lint and build, Docker images (`.github/workflows/ci.yml`) |
| Contract | OpenAPI | 3.0.3 · v1.1.0 | [`backend/openapi_equipo.yaml`](backend/openapi_equipo.yaml) |

## Local installation and running

Requirements: **Python 3.11+**, **Node.js 22 LTS** (Vite 8 needs 20.19 or later) with npm, and **Git**.

```bash
# 1. Clone the repository
git clone https://github.com/CLA-TC5062-SN2026/TC5062-5.git
cd TC5062-5

# 2. Backend: environment, dependencies and environment variables
cd backend
python -m venv .venv
source .venv/bin/activate                 # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt        # server + test tools (the image uses requirements.txt)
cp .env.example .env                      # Windows: copy .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(48))"
#    ↳ copy that value into JWT_SECRET in .env (without it, the backend won't start)

# 3. Database: choose ONE option
python scripts/cargar_demo.py             # demo condominium with 16 reports in every state
#   or, for a real installation (empty database + first Administrator, RF-14-AC-4):
python scripts/init_db.py --reset --admin-correo admin@your-condo.mx --admin-nombre "First Last"
#   ↳ the activation link arrives by email (simulated mode: a .txt file in backend/correos/)

# 4. Start the backend (http://127.0.0.1:8000, docs at /docs)
uvicorn app.main:app --port 8000

# 5. Frontend (in another terminal)
cd ../frontend
cp .env.example .env                      # Windows: copy .env.example .env
npm ci
npm run dev                               # http://localhost:5173 (proxies /api/v1 to the backend)
```

With the demo data, **every user has the password `Demo1234!`**:

| Email | Role | What to try |
|---|---|---|
| `admin@reportaya.demo` | Administration · Administrator (Laura Méndez) | Assign, close, reopen, dashboard, users |
| `auxiliar@reportaya.demo` | Administration · Assistant (Sofía Ramírez) | Gets 403 when assigning without delegation (RF-21) |
| `vigilancia@reportaya.demo` | Security (Jorge Salas) | Logs from the gatehouse; sees only what they logged |
| `mantenimiento@reportaya.demo` | Maintenance · in-house staff (Ramón Torres) | Start, notes, pause and complete with evidence |
| `bombas@reportaya.demo` | Maintenance · external contractor (Bombas del Norte) | Contractors section of the dashboard |
| `residente@reportaya.demo` | Resident · tenant of B-502 (Mariana López) | Report, confirm «Ya quedó» / «Sigue fallando» |
| `carlos@reportaya.demo`, `ana@reportaya.demo` | Residents of A-301 and A-402 | Visibility across units |

Quick check: `GET http://127.0.0.1:8000/health` → `{"estado":"ok","tablas":34,"llavesForaneas":true}`.

## Running the tests

From `backend/`, with the environment active:

```bash
# Business rules: one case per SRS acceptance criterion, with the clock fixed; plus simulated S3 storage,
# test SMTP, idempotency and backup/restore (doesn't need the server)
python -m pytest -q                                     # 134 passed

# Contract: checks routes, status codes and schemas of every response against openapi_equipo.yaml
python scripts/init_db.py --reset --demo                # test database
uvicorn app.main:app --port 8000 &                      # in another terminal
python tests/test_contrato.py                           # 68 of 68 operations · 1,058 checks · 0 failures

# Static analysis
flake8 app scripts        # configured in setup.cfg; 0 findings (max complexity 10)
cd ../frontend && npm run lint
```

GitHub Actions runs all of the above, plus the frontend build and the Docker image builds, on every push to `main` ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)).

**Interface and non-functional requirement tests.** They need `pip install playwright && python -m playwright install chromium` and, except for the load test, the backend freshly loaded with `python scripts/cargar_demo.py`:

| Test | How to run it (from `frontend/`, except the load test) | Result on 11/26/2026 |
|---|---|---|
| E2E walkthrough of the four roles | `npm run dev` and `CAPTURAS=../docs/capturas python e2e/flujo_demo.py` | Passes, no JavaScript errors |
| RNF-11 · offline | `npm run build && npm run preview -- --port 4173` and `URL=http://localhost:4173 python e2e/sin_conexion.py` | Offline report goes «Pendiente» → «Enviado» exactly once; Maintenance opens an already-loaded assignment offline |
| RNF-04 · 10 MB photo at 10 Mbit/s | `npm run dev` and `python e2e/subida_10mb.py` | 9.9 MB in 8.5 s (limit: 15 s) |
| RNF-09 and RNF-01 · accessibility and minimum width | `npm run dev` and `python e2e/accesibilidad.py` | 48 screens (4 roles, at 360 px and 1280 px): 0 WCAG 2.1 AA violations with axe-core, 16 px base text and no horizontal scrolling |
| RNF-03 · load | From `backend/`: see the header of [`scripts/prueba_carga.py`](backend/scripts/prueba_carga.py) | 5,000 reports, 20 users, 75 s, API on 1 core: 5,605 requests with no errors; p95 per query from 0.29 to 1.06 s (slowest: the RF-13 dashboard); peak API memory: 207 MB |

## Environment variables

Real values go in `.env`, which is **not committed**. The templates are `backend/.env.example` and `frontend/.env.example`.

**Backend (`backend/.env`)**

| Variable | Required | Example / default | Purpose |
|---|---|---|---|
| `JWT_SECRET` | **Yes** | *(random, 32+ characters)* | Signs the JWTs; the backend won't start without it |
| `JWT_EXPIRATION` | No | `30` | Minutes of inactivity before the session expires (RNF-06) |
| `DATABASE_PATH` | No | `./reportaya.db` | SQLite file |
| `HOST` / `PORT` | No | `127.0.0.1` / `8000` | Server address |
| `API_PREFIX` | No | `/api/v1` | Prefix for every route |
| `TIMEZONE` | No | `America/Mexico_City` | The condominium's time zone: the database stores UTC and the API responds in this zone |
| `UPLOAD_DIR` | No | `./uploads` | Folder for photos and videos |
| `MAX_FOTO_MB` / `MAX_VIDEO_MB` | No | `10` / `50` | RF-05 limits |
| `CORREO_MODO` | No | `simulado` | `simulado` writes each email as a `.txt`; `smtp` really sends it |
| `CORREO_BANDEJA_DIR` | No | `./correos` | Folder for simulated emails (activation links land here) |
| `CORREO_SIMULAR_FALLA` | No | `0` | `1` simulates the mail server not responding (RF-11-AC-4) |
| `CORREO_REINTENTO_MINUTOS` | No | `10` | Minutes between retries of an email |
| `CORREO_REVISION_SEGUNDOS` | No | `60` | How often the periodic task runs (retries and stalled reports) |
| `FRONTEND_URL` | No | `http://localhost:5173` | Base for the links in emails (on Render, the service URL) |
| `ALMACEN` | No | `local` | Where photos and videos are stored: `local` (`UPLOAD_DIR`) or `s3` (RNF-08) |
| `S3_BUCKET` / `S3_PREFIJO` | With `ALMACEN=s3` | `reportaya-fotos` / `reportaya` | Bucket and folder inside the bucket |
| `S3_ENDPOINT_URL` / `S3_REGION` | No | empty = AWS; `https://<account>.r2.cloudflarestorage.com` | S3-compatible provider (R2, MinIO…). Credentials go in `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` |
| `SMTP_HOST` / `SMTP_PUERTO` | With `CORREO_MODO=smtp` | `smtp.gmail.com` / `587` | Real mail server |
| `SMTP_USUARIO` / `SMTP_CONTRASENA` | With `CORREO_MODO=smtp` | — | Credentials of the sending mailbox |
| `SMTP_REMITENTE` / `SMTP_SEGURIDAD` | No | `ReportaYa <avisos@your-condo.mx>` / `starttls` | Sender and encryption (`starttls`, `ssl` or `ninguna`) |
| `RESPALDO_DIR` / `RESPALDO_CONSERVAR` | No | `./respaldos` / `14` | Backup folder and how many backups to keep (RNF-14) |
| `FRONTEND_DIST` | No | empty | Single-container only (Render): folder of the built SPA that the API serves |

**Frontend (`frontend/.env`)**

| Variable | Required | Example | Purpose |
|---|---|---|---|
| `VITE_API_URL` | No | `/api/v1` | Base URL of the API used by the browser |
| `VITE_BACKEND_URL` | No | `http://127.0.0.1:8000` | Development only: where Vite proxies `/api/v1` |

## Live app

> **URL: https://reportaya-6guv.onrender.com** · public demo on Render (free plan). Log in with any user from the table above and the password `Demo1234!`.
>
> It's a demo with fictitious data: the free plan puts the service to sleep after 15 minutes without use (the first visit takes about a minute to wake it up) and its disk is not persistent, so **the demo is reloaded on every start** and anything entered is lost on restart. To run the condominium with real data, use the Docker Compose deployment in the next section.

## Deployment

### Demo on Render (one container)

[`Dockerfile.render`](Dockerfile.render) builds the SPA and copies it next to the API; FastAPI serves it from the same origin (`FRONTEND_DIST`), with the service worker and the React Router routes. [`render-entrypoint.sh`](render-entrypoint.sh) prepares the database on startup and [`render.yaml`](render.yaml) describes the service.

1. On [render.com](https://render.com): **New → Blueprint** and choose this repository (or **New → Web Service → Public Git Repository** with its URL, Docker runtime and `Dockerfile.render`).
2. Render reads `render.yaml`: it creates the `reportaya` service on the free plan, generates `JWT_SECRET` and sets `DEMO_AL_INICIAR=1`.
3. With Blueprint, every push to `main` redeploys. The current demo was created as a Public Git Repository, so it is redeployed from the Render dashboard with **Manual Deploy → Deploy latest commit**. Render provides HTTPS (RNF-06).

Without `DEMO_AL_INICIAR`, startup creates an empty database and, if `ADMIN_CORREO` and `ADMIN_NOMBRE` are set, the first Administrator. For that data to survive a restart you need a Render persistent disk (paid plan) mounted at `/data`.

### Production (Docker Compose)

The topology is the one in [`S05_S06_A1/arquitectura_equipo.md`](S05_S06_A1/arquitectura_equipo.md) (AR-5): **Caddy** (automatic TLS, SPA static files and `/api/v1` proxy), the **API** and the **backup** service, with persistent volumes for the database, photos, emails and backups. The database is SQLite and the periodic task runs inside the API, so the `worker` and `db` containers from that architecture aren't needed.

```bash
# On a server with Docker and a domain pointing to its IP (ports 80 and 443 open):
git clone https://github.com/CLA-TC5062-SN2026/TC5062-5.git && cd TC5062-5
cp backend/.env.example backend/.env       # your own JWT_SECRET; CORREO_MODO=smtp and ALMACEN=s3 if used
DOMINIO=reportaya.your-domain.mx docker compose up -d --build
docker compose exec api python scripts/init_db.py --admin-correo admin@your-condo.mx --admin-nombre "First Last"
docker compose exec api sh -c 'cat /data/correos/*.txt'    # activation link (with simulated email)
# For the demo, instead of a real Administrator:  docker compose exec api python scripts/cargar_demo.py
```

Files: [`docker-compose.yml`](docker-compose.yml), [`backend/Dockerfile`](backend/Dockerfile), [`frontend/Dockerfile`](frontend/Dockerfile) and [`frontend/Caddyfile`](frontend/Caddyfile). Without `DOMINIO`, Caddy serves `https://localhost` with a local certificate.

**Backups (RNF-14).** The `respaldo` service makes a copy on startup and then every 24 h, and keeps the 14 most recent in the `respaldos` volume. Each database copy uses SQLite's backup API, so it's consistent even while the API is writing, and it's verified with `PRAGMA integrity_check`. Photos go into a `.tar.gz`. With `ALMACEN=s3`, photos are protected by enabling bucket versioning. It's a good idea to copy the `respaldos` volume off the server, for example with `rclone` to cheap storage. To restore:

```bash
docker compose run --rm respaldo python scripts/respaldo.py listar
docker compose stop api
docker compose run --rm respaldo python scripts/respaldo.py restaurar /respaldos/AAAAMMDD-HHMMSS
docker compose start api
```

> GitHub Actions builds the Docker Compose images on every push, and Render builds `Dockerfile.render` on every deploy.

## Screenshots of the main views

| | |
|---|---|
| **Resident: new report from a phone, with the SRS validation error** ![New report with error](docs/capturas/02_error_validacion.png) | **Maintenance: assignments by priority** ![Assignments](docs/capturas/06_asignados_mantenimiento.png) |
| **Administration: list and search** ![List](docs/capturas/04_lista_admin.png) | **Administration: dashboard of response times, recurrence and adoption** ![Dashboard](docs/capturas/11_tablero.png) |
| **Closed report detail, with evidence and history** ![Detail](docs/capturas/10_cerrado_con_historial.png) | **Resident: repair confirmation** ![Confirmation](docs/capturas/09_confirmado_residente.png) |
| **No signal: the report stays «Pendiente» on the device** ![Pending](docs/capturas/17_sin_conexion_pendiente.png) | **Maintenance opens an already-loaded assignment with no signal** ![Offline](docs/capturas/19_sin_conexion_mantenimiento.png) |

All the screenshots, one per step of the E2E walkthrough, are in [`docs/capturas/`](docs/capturas/), along with the [dashboard PDF](docs/capturas/tablero.pdf).

## Repository structure

```
backend/                    FastAPI API
  app/                      main · security · visibilidad · reglas · notificaciones · cuentas · correo · almacen
                            idempotencia · reloj
  app/routers/              auth · catalogo · usuarios · reportes · flujo · archivos · metricas · avisos
  db/esquema_bd.sql         SQLite schema (33 tables, views and triggers)
  scripts/                  init_db.py (database and first Administrator) · cargar_demo.py (demo data)
                            respaldo.py (RNF-14) · prueba_carga.py (RNF-03)
  tests/                    test_reglas.py · test_almacen.py · test_correo.py · test_respaldo.py (pytest)
                            test_contrato.py (against the YAML) · conftest.py
  openapi_equipo.yaml       living contract v1.1.0
  requirements.txt          server dependencies · requirements-dev.txt: plus the test ones
frontend/                   React + Vite SPA, installable (PWA)
  public/sw.js              service worker: the interface opens with no signal
  src/pages/                Login · Cuenta (activate/recover) · Inicio · Reportes · NuevoReporte · DetalleReporte
                            Avisos · Tablero · Usuarios · Pendientes (offline submissions)
  src/services/             apiClient (JWT, token refresh, errors, offline cache) and one service per resource
  src/lib/cola.js           submission queue in IndexedDB (RNF-11) · context/ColaContext.jsx processes it
  e2e/                      flujo_demo · sin_conexion · subida_10mb · accesibilidad (Playwright)
S03_A1 … S09_A1/            earlier deliverables (SRS, backlog, contract, architecture, code review)
S11_A1/                     traceability matrix, retrospective and demo
docs/capturas/              interface screenshots
docker-compose.yml          production: Caddy (frontend/Caddyfile) + API + daily backup, with volumes
Dockerfile.render           Render demo: one container (render.yaml, render-entrypoint.sh)
.github/workflows/ci.yml    continuous integration
```

## Known limitations

Details in section 5 of the traceability matrix:

- **SQLite instead of the PostgreSQL in the architecture.** A team decision: a condominium generates up to 100 reports a month and the load test with 5,000 reports meets RNF-03. SQLite allows a single writer, so the API runs in one process; if the system served several condominiums (EX-07), the database would be changed.
- **The public demo doesn't keep data:** Render's free plan has no persistent disk. Production with real data is Docker Compose.
- **Real email and S3 storage are implemented and tested against simulated servers** (aiosmtpd and moto), but not against a real provider: the condominium's credentials are needed.
- **Offline, only new reports and completions are saved for later** (what RNF-11 requires). Other actions need a connection.
- **RNF-01 on real devices:** verified in Chrome at 360 px width (no horizontal scrolling on the 24 screens of the audit), not on iOS Safari or a low-end Android phone.
