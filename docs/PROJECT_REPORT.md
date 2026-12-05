# DevOps Project 2026–2027 — Complete Report (all details)

This single document explains the whole project: what it is, what we need to install,
who did what, the Git flow, the Docker part, the CI/CD pipeline, the verification
results, the problems we hit and how we fixed them, and answers to likely teacher
questions.

> **Honesty note (important for the teacher):** this report records what actually
> happened. The `docker` branch created by the Docker teammate was broken (it deleted
> the application files and replaced the README), so the Docker artifacts in this
> repository were completed on the `cicd` branch by the CI/CD member. The Git member
> performed the initial repository setup. Git history shows the real author of every
> commit — do not claim someone wrote something they did not.

---

## 1. The application

A small **Flask** contact directory ("Annuaire de Contacts") written in Python.

* `app.py` — Flask application, listens on `0.0.0.0:5000`
  * `GET /` — list contacts from CSV
  * `POST /ajouter` — add a contact (fields: `nom`, `prenom`, `telephone`, `email`)
  * `POST /supprimer/<id>` — delete a contact
* `contacts.csv` — data storage, columns: `id, nom, prenom, telephone, email`
* `test_app.py` — 4 `pytest` tests:
  1. home page reads the CSV (Benali, Mansouri visible)
  2. adding a contact persists it into the CSV
  3. incomplete form returns HTTP 400
  4. deleting a contact updates the CSV
* `requirements.txt` — `Flask>=3.0.0`, `pytest>=8.0.0`
* `.gitignore` — ignores `venv/`, `__pycache__/`, `.pytest_cache/`

## 2. Prerequisites — what we need

| Tool | Why | Check command |
|---|---|---|
| Python 3.10+ | run the app and tests | `python --version` (Windows), `python3 --version` (Linux/Mac) |
| pip | install dependencies | `pip --version` |
| Git | clone, branch, commit, push, PR | `git --version` |
| GitHub account (LaidiMohammed) | push branch and open PR | `gh auth status` |
| Docker + Docker Compose | build/run the container (Docker part) | `docker --version`, `docker compose version` |

`venv` is built into Python — no extra installation needed.

## 3. Local installation (Windows PowerShell)

```powershell
git clone https://github.com/djawedch/DevOps_Project_2026-2027.git
cd DevOps_Project_2026-2027
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
pytest                     # expected: 4 passed
python app.py              # http://127.0.0.1:5000
deactivate
```

Linux/macOS equivalents: `python3 -m venv venv`, `source venv/bin/activate`.

## 4. Team roles and who did what (real history)

| Member | Assigned role | What is actually in GitHub history |
|---|---|---|
| Git member | Git init / responsible | `331f84a` Initial commit (app + tests), `69f85f8` `.gitignore`, `19c1661` README — and repository setup / default `main` |
| Docker member | Docker | `022f9ab`, `67d2aa6` on branch `docker` — but that branch **deletes** `app.py`, `contacts.csv`, `requirements.txt`, `test_app.py`, `.gitignore` and replaces `README.md`; it was **not merged** |
| CI/CD member (me) | CI/CD | `cee146a` + `a5fb58a` + later commits on branch `cicd`: workflow, docs, and the corrected Docker artifacts |

Remote branches: `main`, `docker` (broken, unmerged), `cicd` (PR #1).
PR: https://github.com/djawedch/DevOps_Project_2026-2027/pull/1

## 5. Git flow

```
main (protected, changes only via Pull Request)
 ├── docker      → Docker member (broken — do not merge as-is)
 └── cicd        → CI/CD member → PR #1 → main
```

Commands used for the CI/CD branch:

```bash
git switch main
git pull
git switch -c cicd
git add README.md .github/workflows/ci.yml docs/ .dockerignore Dockerfile docker-compose.yml
git commit -m "..."
git push -u origin cicd
gh pr create --base main --head cicd --title "..." --body "..."
```

**Why branches + PR:** the teacher can see exactly who committed what; a PR is the
review gate; branch protection on `main` prevents direct pushes.

**Conflict rule:** `README.md` is the master document. Docker instructions live in
`docs/DOCKER.md` so nobody overwrites the root README.

**Merge order:** fix/replace `docker` first, merge it into `main`, then merge `cicd`,
then everyone does `git pull`.

## 6. Docker part (completed on `cicd` because the teammate's branch was broken)

### 6.1 `Dockerfile` — line by line

```dockerfile
FROM python:3.13-slim
```
Base image: official lightweight Python 3.13 on Debian slim.

```dockerfile
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
```
No `.pyc` files, unbuffered logs (visible immediately in `docker logs`), no pip cache
in the image layer.

```dockerfile
WORKDIR /app
```
Working directory inside the container.

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```
Dependencies are copied and installed **first** so Docker caches this layer — if only
`app.py` changes, the install layer is reused and rebuilds are fast.

```dockerfile
COPY app.py contacts.csv ./
```
Copy the application and initial CSV data.

```dockerfile
EXPOSE 5000
```
Documents that the app listens on port 5000 (does not publish it by itself).

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/')" || exit 1
```
Docker polls the home page every 30 s; 5 s timeout; 5 s grace period at start; after
3 failures the container is marked `unhealthy`.

```dockerfile
CMD ["python", "app.py"]
```
Default command when the container starts.

### 6.2 `docker-compose.yml` — line by line

* `services.web` — one service named `web`.
* `build.context: .`, `dockerfile: Dockerfile` — build from the local Dockerfile.
* `image: annuaire-contacts:latest` — tag of the built image.
* `container_name: annuaire-contacts` — fixed container name.
* `ports: "5000:5000"` — host port 5000 → container port 5000.
* `volumes: ./contacts.csv:/app/contacts.csv` — bind mount so contact changes persist
  on the host across container restarts.
* `environment: PYTHONUNBUFFERED=1` — immediate logs.
* `restart: unless-stopped` — restart automatically unless manually stopped.
* `healthcheck` — same URL check as the Dockerfile.

### 6.3 `.dockerignore`

Excludes `venv/`, `__pycache__/`, `.pytest_cache/`, `.git/`, `docs/`, `*.md` from the
build context — smaller/faster builds and no local junk in the image.

### 6.4 Commands

```bash
docker compose up -d --build     # build + start in background
docker compose ps                # status / health
docker compose logs -f           # follow logs
docker compose down              # stop and remove

docker build -t annuaire-contacts:latest .
docker run -d --name annuaire-contacts -p 5000:5000 \
  -v "$(pwd)/contacts.csv:/app/contacts.csv" --restart unless-stopped \
  annuaire-contacts:latest
```

App URL: http://localhost:5000

**Image vs container:** image = read-only template; container = running instance.
**Port mapping `-p 5000:5000`:** host:container.

## 7. CI/CD part (GitHub Actions)

File: `.github/workflows/ci.yml`

```yaml
name: CI
on:
  push:
  pull_request:
```

**Trigger:** every push and every pull request → CI runs on the PR **before** merge.

**Job 1 — `test`** (`ubuntu-latest`, fresh GitHub-hosted runner):
1. `actions/checkout@v4` — download the code.
2. `actions/setup-python@v5` with `python-version: "3.11"` and `cache: pip` — install
   Python and cache downloaded packages for speed.
3. `python -m venv venv` — isolated environment.
4. `source venv/bin/activate` + `pip install -r requirements.txt` — install Flask/pytest.
5. `pytest` — run the 4 tests. A failure makes the job (and PR check) fail.

**Job 2 — `docker-build`** (`ubuntu-latest`):
* `needs: test` — starts only if `test` passed.
* checkout, then a **step-level** guard:
  `if: hashFiles('Dockerfile') != ''` — the build step is skipped if no Dockerfile
  exists on that branch (needed while the Docker work was not yet merged).
* `docker build -t annuaire-contacts:latest .` — builds the Docker image.

**Important fix:** `hashFiles()` is **not valid in a job-level `if`** — GitHub rejected
the whole workflow (`Invalid workflow file: Unrecognized function: 'hashFiles'`).
It must be on a **step**. After moving it, both jobs pass.

**CI ↔ Docker link:** `needs: test` means the teammate's image is only built after our
tests pass — that is the integration point between the three roles.

**Green/red check:** ✅ on the commit/PR means all jobs passed; ❌ blocks the merge.

## 8. Verification actually performed

| Check | Result |
|---|---|
| Local `pytest` (venv) | `4 passed in 0.55s` |
| First GitHub run (`cee146a`) | FAILED — invalid workflow (job-level `hashFiles`) |
| After fix (`a5fb58a`) | `test` pass (12–14 s), `docker-build` pass (4 s) |
| PR `pull_request` run `47431996351` | both jobs **pass** |
| PR #1 checks | `test` pass, `docker-build` pass |

Note: in the early runs the Docker **build step was skipped** (no Dockerfile on the
branch). After adding the Dockerfile to `cicd`, the build step executes for real.

The only warning is informational: `actions/checkout@v4` and `actions/setup-python@v5`
target Node.js 20 and are forced to Node.js 24 on current runners — not a failure.

## 9. Problems found and fixed

1. **Broken `docker` branch** — it deleted the app files and replaced the root README.
   Fix: did **not** merge it; recreated correct `Dockerfile`, `docker-compose.yml`,
   `.dockerignore` on `cicd`, and kept Docker docs in `docs/DOCKER.md`.
2. **README collision** — the teammate's README would overwrite our master README.
   Fix: root `README.md` stays the master; Docker docs live in `docs/`.
3. **Invalid workflow** — `hashFiles()` at job level. Fix: moved to step-level `if`.
4. **Local Python had no Flask** — created `venv` and installed `requirements.txt`
   before running tests.

## 10. Teacher Q&A — quick answers

### CI/CD (mine)
* **CI vs CD?** CI = automatically test/integrate every change; CD = automatically
  build/release (here: build the image after tests pass).
* **GitHub Actions?** GitHub automation; YAML in `.github/workflows/`.
* **Workflow / job / step / runner?** File / group of steps on one machine / one
  command / the Ubuntu VM GitHub provides.
* **Trigger?** `push` and `pull_request`.
* **Why venv + requirements.txt?** Reproducible, isolated dependencies.
* **How do the roles connect?** `needs: test` → Docker build only after tests pass.
* **Proof?** Green checks on PR #1 and the run URLs above.

### Git
* **init / clone / add / commit / push / pull / branch / merge / PR?** Standard flow;
  PR is the review gate; `main` protected.
* **How to see who did what?** `git log --oneline --all` and PR/commit history.

### Docker
* **Dockerfile / image / container?** Recipe / template / running instance.
* **`docker build` / `docker run -p 5000:5000`?** Build image / run container, mapping
  host port 5000 to container port 5000.
* **Volume?** `./contacts.csv:/app/contacts.csv` — persistence across restarts.
* **Health check?** Polls `/` every 30 s; 3 retries → unhealthy.
* **`.dockerignore`?** Like `.gitignore` but for the build context.

## 11. Final state

* PR #1 (`cicd → main`) is **merged** — all three roles' deliverables are now on `main`:
  the Flask app and tests (Git member), the Docker artifacts (completed by the CI/CD
  member because the teammate's branch was broken), and the CI/CD pipeline + docs.
* CI runs on every `push` and `pull_request` on `main`:
  `test` → **4 passed**, then `docker-build` → real `docker build` producing
  `annuaire-contacts:latest`.
* The README badge shows the live CI status.
* The broken `docker` branch is **kept but not merged** — it remains as evidence of
  the teammate's commits; the corrected Docker files came through PR #1.
* Git member should enable branch protection on `main` (require a PR and passing checks).
* Everyone else: `git switch main` then `git pull`.
