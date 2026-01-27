# Logging

Summary:
- Custom `JsonFormatter` generates JSON objects containing `timestamp`, `level`, `logger`, `module`, `line`, `message`.
- `RotatingFileHandler` is used to bound file size (default 10 MB) and rotate backups.
- Use named loggers (e.g. `api_gateway`, `gateway_endpoints`) and attach handlers per logger.
- Logs written to rotating files (default 10 MB) placed in `logs/`.

Notes & best practices:
- Call `setup_logging()` once at application startup to avoid reconfiguring loggers per-request.
- Use named loggers (for example `api_gateway`, `gateway_endpoints`) and attach file handlers per logger.
- Ensure `logs/` directory exists and is writable by the process.
