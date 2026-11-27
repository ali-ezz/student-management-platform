# Student Management Platform

A team course project with two web apps: a student records system and a task manager called 5★A.

| App | Folders | Stack |
| --- | --- | --- |
| Student management system | `fastapi_backend/`, `5A_Search/`, `infra/` | FastAPI, SQLAlchemy, PostgreSQL, Redis, React and Vite, Prometheus, Grafana |
| 5★A task manager | `task-manager/` | FastAPI, SQLAlchemy, PostgreSQL, Redis, React and Vite, Prometheus, Grafana |

The student system's React frontend is incomplete in this repository and does not build. Its backend is a separate service and can be started without it. See [Limitations](#limitations).

## Architecture

Student management system, as wired in `infra/docker-compose.yml`. This diagram was drawn from the code and configuration; the apps were not run for this README.

```mermaid
flowchart LR
    U[Browser] --> F["React frontend<br/>(does not build yet)"]
    F -->|"REST /api/v1"| B[FastAPI backend]
    B --> P[(PostgreSQL)]
    B --> R[(Redis cache)]
    M[Prometheus] -->|scrapes /metrics| B
    G[Grafana] -->|queries| M
```

## Features

### Student management system

- Registration and login with JWT access tokens and bcrypt password hashes
- Three roles: admin, instructor and student
- Create, read, update and delete student records
- Student search by name or department, with GPA, department and year filters
- Redis caching of student reads
- Audit log of student record changes, readable by admins
- Prometheus metrics at `/metrics` and a Grafana dashboard

### 5★A task manager

The backend has routes for:

- Accounts, password reset and roles
- Projects, tasks with status transitions, bulk operations, comments and attachments
- Friends, team chat and notifications
- Focus sessions, analytics, search, alternative task views, a dashboard summary and data export
- Integrations, including Spotify (needs your own API credentials)

`task-manager/5A_Search/` is a separate React search page that queries public web APIs from the browser.

## Setup and run

You need Git and Docker with Docker Compose. These commands follow the compose files and have not been run for this README.

```bash
git clone https://github.com/ali-ezz/student-management-platform.git
cd student-management-platform
cp .env.example .env
```

Edit `.env` and replace every placeholder. Without a value, the compose files fall back to development defaults that are only suitable for local use.

### Student management system (backend and monitoring)

```bash
docker compose --env-file .env -f infra/docker-compose.yml up --build postgres redis backend prometheus grafana
```

| Service | Address |
| --- | --- |
| API documentation | http://localhost:8000/docs |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

The admin account comes from `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

### 5★A task manager

Stop the other stack first, because both use the same ports.

```bash
docker compose --env-file .env -f task-manager/docker-compose.yml up --build
```

| Service | Address |
| --- | --- |
| Web app | http://localhost |
| API documentation | http://localhost:8000/docs |
| Search page | http://localhost:5173 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

To run this backend outside Docker, copy `task-manager/five_star_a/backend/.env.example` to `.env` in the same folder.

## Tests

| Suite | Location | Test functions |
| --- | --- | --- |
| Student management backend | `fastapi_backend/app/tests/` | 37 |
| 5★A backend | `task-manager/five_star_a/backend/tests/` | 67 |

The counts come from the source files. The tests were not run for this README, so no pass rate or coverage figure is given. To run them, use a virtual environment for each backend:

```bash
cd fastapi_backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest
```

For 5★A, do the same in `task-manager/five_star_a/backend/`.

## What was checked

Checked by reading the code: the features listed above, the test counts, the compose wiring and the local imports of the three frontends.

Not verified: that either app builds or starts, that the tests pass, the shell scripts (`run.sh`), and the Grafana dashboards. The PDF files in `docs/` are the original course documents. Their performance, coverage and security statements have not been verified.

## Limitations

- `5A_Search/` (the student system frontend) imports files that were never committed: `src/main.tsx`, `src/lib/api`, `src/pages/UsersPage`, `src/utils/theme` and `src/utils/security`. It has no Vite or TypeScript configuration either. The `frontend` service in `infra/docker-compose.yml`, and `./run.sh --docker` which starts every service, are therefore expected to fail.
- The student search endpoint (`/api/v1/search/students`) does not require a login and returns student names, email addresses and GPAs.
- Both backends create demo or default accounts with passwords written in the source code (`fastapi_backend/app/main.py` and `task-manager/five_star_a/backend/app/database.py`). Remove them before any real deployment.
- The student system frontend code keeps the access token in `localStorage`.
- Student search uses simple case-insensitive substring matching.
- The student backend's Python dependencies are not pinned to exact versions.
- This is course work and is not ready for production use.

## Project structure

```text
.
├── fastapi_backend/        Student system API and tests
├── 5A_Search/              Student system frontend (incomplete)
├── infra/                  Compose file, Prometheus and Grafana settings
├── task-manager/
│   ├── five_star_a/        5★A backend, frontend and monitoring settings
│   ├── 5A_Search/          Search page
│   └── docker-compose.yml
├── docs/                   Course report and diagram (PDF)
└── .env.example
```

## Team project

Contributors, as recorded in the commit history:

- Ahmed Abd elnaser sayed ([AkomaG7](https://github.com/AkomaG7))
- Ahmed-Heikall
- ahmed-ali-space
- Ahmedbakr78 ([Ahmedbakr78](https://github.com/Ahmedbakr78))
- Ali Alyan ([ali-ezz](https://github.com/ali-ezz))

## License

[MIT](LICENSE)
