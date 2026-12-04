# DevOps Project (2026–2027)

A Python Flask contact-management web application with automated `pytest` unit tests.

## Project Structure

* `app.py` — Main Flask application
* `contacts.csv` — Contact data storage
* `test_app.py` — Automated test suite (`pytest`)
* `requirements.txt` — Python dependencies (`Flask`, `pytest`)
* `.gitignore` — Excludes local virtual environments and cache directories (`venv/`, `__pycache__/`, `.pytest_cache/`)

## Local Setup & Testing

Follow these steps to set up your local environment and run tests without modifying your global system Python:

1. **Clone the repository:**
   ```bash
   git clone git@github.com:djawedch/DevOps_Project_2026-2027.git
   cd DevOps_Project_2026-2027
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
   *(On Windows PowerShell, activate with `.\venv\Scripts\Activate.ps1`.)*

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the test suite:**
   ```bash
   pytest
   ```

5. **Run the application locally:**
   ```bash
   python3 app.py
   ```

6. **Deactivate the virtual environment when finished:**
   ```bash
   deactivate
   ```
