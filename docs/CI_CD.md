# CI/CD — Team Tasks & Pipeline Documentation

## 1. Team roles (who does what)

| Member | Role | Deliverables |
|---|---|---|
| Teammate 1 | Git & repository initialization | Repo init, `.gitignore`, default `main` branch, branch protection, PR workflow |
| Teammate 2 | Docker | `Dockerfile`, `docker-compose.yml`, `docs/DOCKER.md`, image build on port 5000 |
| Me | CI/CD | `.github/workflows/ci.yml`, pipeline documentation, PR/merge coordination |

## 2. Branch strategy

- `main` is protected: nobody commits directly to it, changes go through a **Pull Request**.
- Each member works on their own branch: `git-setup`, `docker`, `cicd`.
- A PR can only be merged when the CI check passes (green ✅).
- Merge order: `docker → main` first (adds `Dockerfile`), then `cicd → main`.
- If someone branched from an old `main`, they pull/merge `main` into their branch first to avoid conflicts.
- Conflict hotspot: `README.md` — solved by keeping the root README as the master document and putting the Docker instructions in `docs/DOCKER.md`.

My branch commands:

```bash
git switch main
git pull
git switch -c cicd
git add .github/workflows/ci.yml README.md docs/CI_CD.md docs/DOCKER.md
git commit -m "Add GitHub Actions CI/CD pipeline and docs"
git push -u origin cicd
```

Then open a PR: `cicd → main`.

## 3. Our pipeline (`.github/workflows/ci.yml`)

**Trigger:** `push` and `pull_request` — so CI runs on every PR before it is merged.

**Job 1 — `test`** (runs on `ubuntu-latest`):
1. `actions/checkout@v4` — download the code.
2. `actions/setup-python@v5` — install Python 3.11 with pip cache.
3. `python -m venv venv` — create an isolated environment.
4. `source venv/bin/activate` + `pip install -r requirements.txt` — install Flask and pytest.
5. `pytest` — run the 4 tests.

**Job 2 — `docker-build`** (runs on `ubuntu-latest`):
- `needs: test` → only runs if the tests passed.
- The **Build Docker image** step uses `if: hashFiles('Dockerfile') != ''` → the build only runs if the Dockerfile exists (prevents failure while the Docker teammate's work is still on a separate branch). `hashFiles()` must be on a **step**, not a job.
- Step: `docker build -t annuaire-contacts:latest .` → builds the Docker teammate's image.

## 4. What each task proves to the teacher

- **Git:** branch/PR history shows exactly who committed what (accountability).
- **Docker:** the image builds and the app runs on port 5000; `docker compose ps` shows a healthy container.
- **CI/CD:** a green check on the PR proves tests **and** the Docker image build pass automatically; a failed test blocks the merge.

## 5. Local proof (no push needed)

The workflow only *executes* on GitHub, so locally we run the same sequence:

```bash
python -m venv venv
.\venv\Scripts\Activate.ps1     # Windows PowerShell
pip install -r requirements.txt
pytest                          # expected: 4 passed
```

Result obtained locally: **4 passed in 0.55s**.

## 6. Q&A cheat sheet

### CI/CD (my part — know these)

- **CI vs CD:** CI = automatically test/integrate every change; CD = automatically prepare/release (here: build the Docker image).
- **GitHub Actions:** GitHub's automation tool; YAML files in `.github/workflows/`.
- **Workflow / job / step / runner:** workflow = the whole `.yml`; job = group of steps on one machine (`test`, `docker-build`); step = one command/action; runner = the GitHub-hosted Ubuntu machine.
- **Trigger:** `on: [push, pull_request]`.
- **Why venv:** isolates dependencies so CI and local machines install exactly `requirements.txt` — reproducible results.
- **Why `requirements.txt`:** single source of truth for dependencies (Flask, pytest).
- **How the roles connect:** `needs: test` makes the Docker build wait for tests to pass — CI verifies everyone's work before merge.
- **Green check ✅ / red ❌:** passed / failed check on a PR.

### Git awareness (teammate 1)

- `init` create repo · `clone` copy it · `add` stage · `commit` save snapshot · `push` upload · `pull` download.
- `branch` independent work line · `merge`/PR combine work · `.gitignore` excludes venv/, __pycache__/, .pytest_cache/.

### Docker awareness (teammate 2)

- `Dockerfile` recipe · image read-only template · container running instance.
- `docker build -t name .` build · `docker run -p 5000:5000 name` run with port mapping.
- `.dockerignore` excludes files from build context (like `.gitignore`).
- Our app listens on port **5000** (`app.run(host="0.0.0.0", port=5000)`).

## 7. Project facts

- Flask contact app: `/` list, `/ajouter` add (POST), `/supprimer/<id>` delete (POST).
- Data: `contacts.csv` with columns `id, nom, prenom, telephone, email`.
- 4 pytest tests: home reads CSV, add persists, incomplete form → 400, delete updates CSV.
