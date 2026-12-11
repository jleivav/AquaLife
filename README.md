# AquaLife

An aquarium community platform with a discussion forum, fish records, species information, tank rankings, and in-app notifications. Built by **Joaquín Leiva and Kenneth Qian** for the Web and Mobile Development course at Universidad Andrés Bello.

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React, TypeScript, Vite, pnpm, CSS, and SVG. |
| Backend | Python 3.13, Django 5.2.18, and Django REST Framework 3.16.1. |
| Database | PostgreSQL 17 (verified on 17.11), with psycopg 3.3.6. |
| Project coordination | GitHub pull requests and Taiga. |

See [`package.json`](package.json) and [`backend/requirements.txt`](backend/requirements.txt) for the dependencies.

## Features

| Module | Backend features in C2 |
| --- | --- |
| Forum · HU1–HU3 | Create posts and comments; search post content without case sensitivity. |
| Fish · HU4–HU6 | Register fish, look up species, and edit your own fish records. |
| Ranking · HU7–HU9 | Register tanks, enter them by category, vote, and view rankings with ties. |
| Notifications · HU10–HU12 | Receive replies and ranking-change alerts with per-user preferences. |

The backend rejects empty content, enforces ownership, and prevents self-votes and duplicate votes. Transactions keep updates and notifications consistent; ranking updates use a category lock to handle concurrent changes.

The original C1 interface includes home, simulation, and community views. Its local simulation and demo data are illustrative, not scientific calculations or persisted records. The C3 integration connects the forum and session flow to the backend.

## Quick start

### Current integrated setup (C3)

Follow the [C3 session and posts guide](docs/C3_HU1.md) to run React and Django together with PostgreSQL. It covers JWT authentication and persistent forum posts.

C3 reference material: [report](docs/C3_INFORME.md), [JWT mapping](docs/C3_MAPEO_JWT.md), [presentation script](docs/C3_GUION_VIDEO.md), and [verification for the twelve user stories](docs/C3_VERIFICACION.md).

### Clone the repository

```powershell
git clone https://github.com/jleivav/AquaLife.git
cd AquaLife
```

### Run the frontend

Install Node.js and pnpm, then run:

```sh
pnpm install
pnpm dev
```

Open the local address printed by Vite. If PowerShell blocks `pnpm.ps1`, use `pnpm.cmd install` and `pnpm.cmd dev`.

| Command | Purpose |
| --- | --- |
| `pnpm lint` | Lint the frontend. |
| `pnpm build` | Check TypeScript and build into `dist/`. |
| `pnpm preview` | Serve the build locally. |

### Run the historical C2 backend

The following standalone backend workflow documents the **C2 milestone** and its local HTTP Basic configuration. For the current JWT setup, use the C3 guide above. C2 requires Python 3.13 and local PostgreSQL 17 on port `5432`. Run the commands from the repository root.

Create a virtual environment and install dependencies in Windows PowerShell:

```powershell
py -3.13 -m venv .venv
& "./.venv/Scripts/python.exe" -m pip install -r backend/requirements.txt
```

Enter your PostgreSQL administrator password in the credential prompt to initialize the development database:

```powershell
$adminAqua = Get-Credential -UserName postgres -Message "Contraseña de PostgreSQL"
try {
    $env:AQUALIFE_ADMIN_PASSWORD = $adminAqua.GetNetworkCredential().Password
    & "./.venv/Scripts/python.exe" backend/scripts/bootstrap_local.py
}
finally {
    Remove-Item Env:AQUALIFE_ADMIN_PASSWORD -ErrorAction SilentlyContinue
    $adminAqua = $null
}
```

The bootstrapper configures only the `aqualife` database and `aqualife_dev` role. It stores local configuration in `.aqualife-backend.local`. The role has `CREATEDB` so that Django can create and remove a temporary test database.

Apply migrations, seed demo data, and start the API:

```powershell
& "./.venv/Scripts/python.exe" backend/manage.py migrate --noinput
& "./.venv/Scripts/python.exe" backend/manage.py preparar_demo
& "./.venv/Scripts/python.exe" backend/manage.py runserver 127.0.0.1:8000
```

The API is available at `http://127.0.0.1:8000/api/v1/`. The seed command creates the local demo accounts `joaquin_demo` and `kenneth_demo`, with passwords stored in `.aqualife-demo.local`. In C2, API calls used local HTTP Basic.

These commands call the virtual environment's Python directly. If you get `No module named 'django'`, use the full executable path shown above.

For an existing C2 setup, use a clean working tree. Reinstall dependencies only when `backend/requirements.txt` changes:

```powershell
git switch main
git pull --ff-only origin main
& "./.venv/Scripts/python.exe" backend/manage.py migrate --noinput
& "./.venv/Scripts/python.exe" backend/manage.py runserver 127.0.0.1:8000
```

For more details and troubleshooting, see the [backend guide](backend/README.md).

## Project structure

```text
src/                      Interfaz React de C1
  components/             Elementos visuales reutilizables
  pages/                  Inicio, Simulación y Comunidad
  data/                   Datos de demostración del frontend
public/                   Recursos estáticos
backend/
  public_api/             Capa pública: HTTP, serializers y errores
  aggregation/            Capa de agregación: coordinación y composición
  domain/                 Capa privada: reglas, modelos y persistencia
    foro/
    usuarios/
    peces/
    ranking/
    avisos/
  config/                 Configuración y rutas principales
  scripts/                Preparación local y comprobación HTTP
  tests/                  Pruebas automatizadas
  requirements.txt        Dependencias fijadas del backend
docs/
  api/                    Contratos OpenAPI
```

Request flow: **HTTP client → public layer → aggregation layer → domain layer → PostgreSQL**. The aggregation layer is a logical façade in the Django process, not a separate gateway server. Public classes delegate use cases rather than querying the ORM directly.

## Tests

With PostgreSQL running and the backend configured:

```powershell
& "./.venv/Scripts/python.exe" backend/manage.py test tests --noinput --verbosity 1
& "./.venv/Scripts/python.exe" backend/manage.py makemigrations --check --dry-run
```

The C2 milestone passed **84 tests** against PostgreSQL. Django creates and removes the temporary `test_aqualife` database. Tests cover happy paths, invalid input, ownership, pagination, notification isolation, tied rankings, concurrent votes, and rollbacks. Messages such as `Bad Request`, `Unauthorized`, `Forbidden`, `Not Found`, or `Conflict` can be expected rejection cases; look for an overall `OK`.

For a real HTTP server and a separate SQL connection, run the C2 smoke test after `preparar_demo`:

```powershell
& "./.venv/Scripts/python.exe" backend/scripts/smoke_http.py
```

The script starts and stops its own server and leaves a demo post in the local database. It covers HU1; the main suite covers the other backend features.

## API reference

The historical [C2 OpenAPI contract](docs/api/c2.openapi.json) documents **15 routes and 21 operations** under `/api/v1`.

| Resource | Main operations |
| --- | --- |
| `/publicaciones`, `/publicaciones/{id}` | Create, list, search by `tema`, or fetch a post. |
| `/publicaciones/{publicacion_id}/comentarios` | Create or list comments; fetch a comment by `comentario_id`. |
| `/especies`, `/especies/{id}` | Search and view species records. |
| `/peces`, `/peces/{id}` | Create, list, view, or edit your own fish. |
| `/peceras`, `/categorias` | Create and list your own tanks or view categories. |
| `/inscripciones`, `/inscripciones/{id}/votos` | Enter tanks in a category and cast votes. |
| `/ranking` | View rankings; for example, `/ranking?categoria=1`. |
| `/preferencias-notificaciones`, `/notificaciones` | View or update notification preferences and list alerts. |

The API contract covers request bodies, parameters, responses, and errors. The `C2_P*_REVISION.md` and `C2_P*_TRASPASO.md` files under `docs/` record each increment.

## Team contributions

The integrated C2 milestone corresponds to merge [`b0f08a6`](https://github.com/jleivav/AquaLife/commit/b0f08a6): 12 implemented user stories, 84 passing tests, and eight merged pull requests.

| Contributor | User stories | Merged C2 pull requests |
| --- | --- | --- |
| Joaquín Leiva | HU1, HU3, HU6, HU8 | [#19](https://github.com/jleivav/AquaLife/pull/19), [#20](https://github.com/jleivav/AquaLife/pull/20), [#22](https://github.com/jleivav/AquaLife/pull/22), [#24](https://github.com/jleivav/AquaLife/pull/24) |
| Kenneth Qian | HU2, HU4, HU5, HU7, HU9, HU10–HU12 | [#21](https://github.com/jleivav/AquaLife/pull/21), [#23](https://github.com/jleivav/AquaLife/pull/23), [#25](https://github.com/jleivav/AquaLife/pull/25), [#26](https://github.com/jleivav/AquaLife/pull/26) |

Each contributor merged four of the eight C2 implementation blocks. See [project planning on Taiga](https://tree.taiga.io/project/jleivav-aqua-life/timeline).

## Scope and local configuration

- The historical C2 HTTP Basic setup was limited to development with `DEBUG=true` and loopback connections. It is not a production deployment configuration.
- The demo command seeds synthetic species and categories, not verified biological data.
- Notifications are available in the app and API; there is no email or push delivery.
- Keep `.venv`, local configuration, `.env`, passwords, and authorization headers out of Git.
