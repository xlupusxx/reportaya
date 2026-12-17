# ReportaYa API (backend)

FastAPI · SQLite (`db/esquema_bd.sql`) · JWT (PyJWT) + bcrypt · access control by role **and by record** (SRS matrix 2.3).
Full installation, environment variables and tests are in the [root README](../README.md).

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                   # and set your own JWT_SECRET
python scripts/cargar_demo.py                          # demo data (password Demo1234!)
uvicorn app.main:app --port 8000                       # interactive docs at /docs
python -m pytest tests/test_reglas.py -q               # business rules (122 cases)
```

## Structure

```
app/main.py             application, error handling (Error schema), /health, periodic task, token refresh
app/security.py         bcrypt, JWT, usuario_actual, autorizar and the role permission table (x-roles in the YAML)
app/visibilidad.py      visibility matrix 2.3: which reports, fields, files and history each role sees (RNF-05)
app/reglas.py           allowed transitions (RF-07), history, parameters (RF-27), management and delegation (RF-21)
app/notificaciones.py   RF-11 notices (in-app and email), retries and stalled reports (RF-22)
app/correo.py           ServicioCorreo interface and CorreoSimulado (.txt files in CORREO_BANDEJA_DIR)
app/cuentas.py          single-use activation and recovery links (RF-14); only their hash is stored
app/reloj.py            system time that tests can fix (RNF-10)
app/util.py schemas.py serial.py config.py db.py   errors, validation, serialization, configuration and connection
app/routers/            auth (login, me, activation, recovery) · catalogo · usuarios · reportes (create, query,
                        correction, notes, visit, pauses, costs, persistence) · flujo (assignment,
                        reclassification, cycles, completion, confirmation, closure, cancellation, reopening,
                        duplicates, warranty) · archivos · metricas (dashboard and PDF) · avisos
scripts/init_db.py      creates the database and the RD-01 catalog; --demo (contract-test data); --admin-correo
                        (bootstrap command for the first Administrator, RF-14-AC-4)
scripts/cargar_demo.py  demo condominium created through the real API flow
tests/                  test_reglas.py + conftest.py (pytest, in-process) · test_contrato.py (against the server)
openapi_equipo.yaml     living contract v1.1.0 (changes from 1.0.0 in info.description)
```

Scope: the 68 operations of contract v1.1.0. `POST /auth/register` no longer exists: every account is created by
Administration (RF-02, EX-08).
