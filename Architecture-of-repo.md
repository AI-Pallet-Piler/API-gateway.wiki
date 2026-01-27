# Architecture

Overview:
- Single FastAPI app providing a small gateway demo.
- External calls performed with `httpx`.
- JSON logs written to `logs/` using a rotating file handler.

Components:
- `gateway/main.py` — app entrypoint and routes.
- `gateway/loggers/logger.py` — JSON formatter and logging setup.
- `gateway/loggers/Middelware.py` — request/response middleware.

Design goals:
- Readable, testable code.
- JSON logs for structured ingestion.
- Minimal middleware for observability without heavy dependencies.
