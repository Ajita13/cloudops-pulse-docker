# CloudOps Pulse — Docker Containerisation Project

**Stack:** Python Flask · PostgreSQL 16 · Docker · Docker Compose · Gunicorn

CloudOps Pulse is a mini operations dashboard that records page visits and recent activity in PostgreSQL. It demonstrates container packaging, service networking, health checks, environment-based configuration and persistent database storage.

## Features
- Responsive operations dashboard with persistent visit counter and recent events.
- `GET /health` returns plain-text `ok` (liveness).
- `GET /ready` checks PostgreSQL connectivity (readiness).
- `GET /api/stats` returns visit totals and recent events as JSON.
- `POST /api/events/demo` adds a sample activity event.
- PostgreSQL named volume survives container removal/recreation.
- Compose waits for the database health check before starting the web service.
- Slim Python image, Gunicorn server and non-root runtime user.

## Architecture
Browser → Flask/Gunicorn web container → private Compose network → PostgreSQL container → named volume `cloudops_pulse_postgres_data`. Only the web container publishes a host port; PostgreSQL is not published to the host.

## Prerequisites
Install Docker Desktop and make sure it is running.

## Run from a fresh clone
1. Clone this public repository and open its folder.
2. Create a local `.env` file:
   - Windows PowerShell: `Copy-Item .env.example .env`
   - macOS/Linux: `cp .env.example .env`
3. Edit `.env` and replace the placeholder password. Do not commit `.env`.
4. Build and start:

```bash
docker compose up --build -d
```

5. Inspect containers:

```bash
docker ps
docker compose ps
```

6. Open `http://localhost:8080`. Check health:

```bash
curl http://localhost:8080/health
```

Expected output: `ok`

PowerShell alternative:

```powershell
Invoke-WebRequest http://localhost:8080/health | Select-Object -ExpandProperty Content
```

Other checks:

```bash
curl http://localhost:8080/ready
curl http://localhost:8080/api/stats
docker compose logs -f web
docker compose logs -f db
```

## Direct Docker build/run requirement
The app needs PostgreSQL to start. Build the image with:

```bash
docker build -t myapp .
```

The complete recommended run is `docker compose up --build -d`, which provides the database, internal DNS name `db`, network and persistent volume. A standalone `docker run` needs a separately reachable PostgreSQL service and a valid `DATABASE_URL`.

## Named-volume persistence test
1. Open the dashboard several times and note the visit total.
2. Run `docker compose down` (without `-v`).
3. Start again using `docker compose up -d`.
4. Refresh the dashboard. The count should continue because the named volume stores PostgreSQL data.

Inspect the volume:

```bash
docker volume ls
docker volume inspect cloudops_pulse_postgres_data
```

**Warning:** `docker compose down -v` deletes the named volume and database data. Do not use it for the persistence test.

## Configuration and security
The database password is read from environment variables, not source code. `.env.example` contains a placeholder; copy it to `.env` for local use. `.env` is ignored by Git and excluded from the Docker build context. PostgreSQL has no host-published port and is accessible only on the private Compose network. The app runs as an unprivileged user. For production, use a secret manager, rotate credentials and apply least-privilege database permissions.

## Screenshots to add before submission
Capture genuine screenshots from your own running setup and save them in `screenshots/`:
- `dashboard.png` — browser at `http://localhost:8080`.
- `health.png` — terminal showing `/health` returns `ok`.
- `docker-ps.png` — `docker ps` showing web and db containers.
- `volume-test.png` — optional evidence before and after the persistence test.

Then add to this README, for example:

```markdown
![CloudOps Pulse dashboard](screenshots/dashboard.png)
![Docker containers](screenshots/docker-ps.png)
```

## Verification status
Source and configuration files are prepared. Run the commands above and update this section with your actual build, health, container and persistence results. Do not claim tests passed until verified locally.

## Stop
`docker compose down` stops/removes containers and preserves the named volume. `docker compose down -v` also deletes the database volume (destructive).
