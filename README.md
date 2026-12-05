# DevOps Project (2026–2027)

[![CI](https://github.com/djawedch/DevOps_Project_2026-2027/actions/workflows/ci.yml/badge.svg)](https://github.com/djawedch/DevOps_Project_2026-2027/actions/workflows/ci.yml)

A Python Flask contact-management web application with automated `pytest` unit tests.

## Project Structure

* `app.py` — Main Flask application
* `contacts.csv` — Contact data storage
* `test_app.py` — Automated test suite (`pytest`)
* `requirements.txt` — Python dependencies (`Flask`, `pytest`)
* `.gitignore` — Excludes local virtual environments and cache directories (`venv/`, `__pycache__/`, `.pytest_cache/`)
* `.github/workflows/ci.yml` — GitHub Actions CI pipeline
* `Dockerfile`, `docker-compose.yml`, `.dockerignore` — Docker build and run configuration
* `docs/PROJECT_REPORT.md` — **Complete report: all details, who did what, problems and fixes, Q&A**
* `docs/CI_CD.md` — Team roles, branches, pipeline and Q&A documentation
* `docs/DOCKER.md` — Docker setup documentation

## Prerequisites (What we need)

Before starting, make sure the following are installed:

* **Python 3.10 or newer** — check with `python --version` (Windows) or `python3 --version` (Linux/macOS)
* **pip** — comes with Python; check with `pip --version`
* **Git** — check with `git --version`
* **A GitHub account** and access to the repository
* **A terminal** — PowerShell (Windows) or bash (Linux/macOS)

Python dependencies are listed in `requirements.txt`:

* `Flask>=3.0.0` — the web framework that runs the app
* `pytest>=8.0.0` — the tool that runs the automated tests

> Note: A virtual environment (`venv`) is built into Python, so no extra install is needed.
> Docker is handled by another teammate and is **not** required to run the app locally.

## Local Installation & Testing

Follow these steps to set up the project locally without modifying your global Python installation.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/djawedch/DevOps_Project_2026-2027.git
   cd DevOps_Project_2026-2027
   ```
   *(If you use SSH keys instead: `git clone git@github.com:djawedch/DevOps_Project_2026-2027.git`)*

2. **Create a virtual environment:**
   ```powershell
   python -m venv venv
   ```
   *(On Linux/macOS: `python3 -m venv venv`)*

3. **Activate the virtual environment:**
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
   *(On Linux/macOS: `source venv/bin/activate`)*
   *You should see `(venv)` at the start of your prompt.*

4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run the test suite:**
   ```bash
   pytest
   ```
   *Expected result: `4 passed`.*

6. **Run the application locally:**
   ```bash
   python app.py
   ```
   *Open http://127.0.0.1:5000 in your browser.*

7. **Deactivate when finished:**
   ```bash
   deactivate
   ```

## Docker (teammate's part)

The application can be containerized with Docker. Full instructions are in `docs/DOCKER.md`, and the complete line-by-line explanation is in `docs/PROJECT_REPORT.md`.

Quick start with Docker Compose:

```bash
docker compose up -d --build
```

Then open http://localhost:5000.

## CI/CD (GitHub Actions)

The continuous integration pipeline is defined in `.github/workflows/ci.yml`. Full team documentation is in `docs/CI_CD.md`.

* **When it runs:** automatically on every `push` and every `pull request` to the repository.
* **Where it runs:** on a GitHub-hosted `ubuntu-latest` runner (a fresh Linux machine provided by GitHub).
* **What it does:**
  * Job `test`: checks out the code, installs Python, creates a virtual environment, installs the dependencies from `requirements.txt`, then runs `pytest`.
  * Job `docker-build`: after `test` passes (`needs: test`), it builds the Docker image with `docker build -t annuaire-contacts:latest .` (only when a `Dockerfile` exists).
* **Why it matters:** if any test fails, the pipeline fails and the team is notified, so broken code cannot be merged silently.
* **Connection to Docker:** the second job builds the Docker teammate's image automatically — this is the "continuous delivery" part.

> Local proof (since we are not pushing): run steps 2–5 above and confirm `4 passed` locally.
