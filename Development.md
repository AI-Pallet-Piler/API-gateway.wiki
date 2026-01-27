# Development

Quick start (Windows PowerShell):
1. `python -m venv .venv`
2. `.\.venv\Scripts\Activate.ps1`
3. `pip install -r requirements.txt`
4. `python -m uvicorn gateway.main:app --reload --host 0.0.0.0 --port 8000`

Tips:
- Configure logging once at startup.
- Add unit tests under `tests/`.
- Use `rich` for local debug prints only.