# Docker Setup

This project is containerized using Docker and Docker Compose (`python:3.13-slim`), running `app.py` on port `5000` with persistent CSV storage.

*Documentation provided by the Docker teammate.*

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop)

## Files

- `Dockerfile` — Builds the `python:3.13-slim` image, installs dependencies from `requirements.txt`, copies `app.py` and `contacts.csv`, exposes port `5000`, and configures a health check on `http://127.0.0.1:5000/`.
- `docker-compose.yml` — Defines the `web` service (`annuaire-contacts`), maps port `5000:5000`, mounts `./contacts.csv` into `/app/contacts.csv`, sets `restart: unless-stopped`, and configures the container health check.

## Run with Docker Compose (Recommended)

Build and start the container in the background:

```bash
docker compose up -d --build
```

The application will be available at:

```text
http://localhost:5000
```

### Useful Docker Compose Commands

- View logs:
  ```bash
  docker compose logs -f
  ```
- Check container status and health:
  ```bash
  docker compose ps
  ```
- Stop and remove the container:
  ```bash
  docker compose down
  ```

## Run with Docker CLI (Alternative)

Build the image:

```bash
docker build -t annuaire-contacts:latest .
```

Run the container with `contacts.csv` mounted for persistence:

```bash
docker run -d \
  --name annuaire-contacts \
  -p 5000:5000 \
  -v "$(pwd)/contacts.csv:/app/contacts.csv" \
  --restart unless-stopped \
  annuaire-contacts:latest
```

## Persistence & Health Check

- **Data persistence:** Host `./contacts.csv` is bind-mounted to `/app/contacts.csv` in the container, so contact changes persist across container restarts. Make sure `contacts.csv` exists as a file on the host before starting the container.
- **Health check:** Docker polls `http://127.0.0.1:5000/` every `30s` (with a `5s` timeout, `5s` start period, and `3` retries).
