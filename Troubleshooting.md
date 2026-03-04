# Troubleshooting

Common issues and solutions for the API Gateway.

## Common Issues

### Logs Missing or Duplicated

**Symptoms:** Logs are not appearing or are duplicated

**Solutions:**
1. Ensure `setup_logging()` runs once and that handlers are not re-registered per-request
2. Confirm `logs/` directory exists and is writable by the process

**Prevention:**
- Call `setup_logging()` once at application startup
- Use named loggers (for example `api_gateway`, `gateway_endpoints`) and attach file handlers per logger

### Route Path with Spaces

**Symptoms:** Route not matching or 404 errors

**Solution:**
1. Rename to a URL-safe route
2. Update clients and tests

### Port Already in Use

**Symptoms:** Error message: "Port 8000 is already in use"

**Solution (Windows):**
```powershell
netstat -ano | findstr :8000
taskkill /PID <PID> /F
```

**Solution (Linux/macOS):**
```bash
lsof -i :8000
kill -9 <PID>
```

### Virtual Environment Issues

**Symptoms:** Import errors or package not found

**Solution:**
```bash
# Deactivate existing venv
deactivate 2>/dev/null || true

# Remove and recreate
rm -rf .venv
python -m venv .venv

# Activate
# Windows
.\.venv\Scripts\Activate.ps1
# Linux/macOS
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Import Errors

**Symptoms:** ModuleNotFoundError or ImportError

**Solution:**
```bash
pip install --upgrade -r requirements.txt
```

### No Logs Appearing

**Symptoms:** Log files are not created

**Solutions:**
1. Check the `logs/` directory exists
2. Verify file permissions
3. Ensure `setup_logging()` was called at startup

### Logs Not in JSON Format

**Symptoms:** Logs appear as plain text

**Solutions:**
1. Check for other logging configuration
2. Ensure no other handlers are added after `setup_logging()`
3. Verify the `JsonFormatter` is being used

### Missing Request ID

**Symptoms:** Request ID shows as "N/A" in logs

**Solutions:**
1. Ensure `RequestIDMiddleware` is added
2. Check the request context is active
3. Verify `get_request_id()` is called within a request handler

### Backend Service Unavailable

**Symptoms:** 503 errors when calling backend services

**Solutions:**
1. Verify `URL_BACKEND` environment variable is set correctly
2. Check backend service is running
3. Verify network connectivity between gateway and backend
4. Check backend service health: `curl http://backend:8000/health`

### Authentication Failures

**Symptoms:** 401 Unauthorized errors

**Solutions:**
1. Verify JWT token is included in Authorization header
2. Check token expiration
3. Verify Security API is running: `curl http://security-api:8000/health`

### CORS Errors

**Symptoms:** Browser blocked request due to CORS policy

**Solutions:**
1. Verify CORS middleware is configured in `gateway/main.py`
2. Check allowed origins include your frontend URL
3. Verify `Access-Control-Allow-Origin` header is set

### Large Request Payload Errors

**Symptoms:** 413 Payload Too Large errors

**Solutions:**
1. Check request size against `MAX_SIZE` limit in `size_check_middelware.py`
2. Increase limit if needed: `MAX_SIZE = 10 * 1024 * 1024` (10MB)

## Debugging Tips

### Enable Debug Logging

Modify the log level in `setup_logging()`:

```python
log_config = {
    ...
    "loggers": {
        logger_name: {
            "handlers": ["rotating_file"],
            "level": "DEBUG",  # Change to DEBUG
            "propagate": False,
        },
    },
    ...
}
```

### Check Middleware Order

Verify middleware is added in correct order in `gateway/main.py`:

```python
app.add_middleware(RequestIDMiddleware)
app.add_middleware(CheckSizeMiddelware)
app.add_middleware(LoggingMiddleware)
app.add_middleware(ExceptionHandlingMiddleware)
```

### Verify Configuration

Check environment variables are loaded correctly:

```python
from gateway.config import Settings

settings = Settings()
print(f"URL_BACKEND: {settings.url_backend}")
print(f"CHECK_UPSTREAM_SERVICES: {settings.check_upstream_services}")
```

## Suggested Next Wiki Pages

- `API Reference` - Detailed endpoint documentation
- `Deployment` - Deployment steps and containers
- `Observability` - Log format, retention, and ingestion

## Related Documentation

- [Home](Home.md) - Main documentation page
- [Architecture](Architecture-of-repo.md) - Gateway architecture
- [Development](Development.md) - Development setup
- [Configuration](Configuration.md) - Configuration settings
- [Logging](Logging.md) - Logging configuration
- [Middleware](Middleware.md) - Middleware details
