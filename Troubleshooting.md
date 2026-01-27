# Troubleshooting

Common issues:
- Logs missing or duplicated:
  - Ensure `setup_logging()` runs once and that handlers are not re-registered per-request.
  - Confirm `logs/` directory exists and is writable.
- Route path with spaces:
  - Rename to a URL-safe route and update clients and tests.

Suggested next wiki pages:
- `API Reference` (detailed endpoints)
- `Deployment` (deployment steps/containers)
- `Observability` (log format, retention, ingestion)
