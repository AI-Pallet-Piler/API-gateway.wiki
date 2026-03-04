# Development

Quick start guide for setting up and running the API Gateway locally.

## Quick Start (Windows PowerShell)

1. **Create virtual environment:**
   ```powershell
   python -m venv .venv
   ```

2. **Activate virtual environment:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

3. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

4. **Run the server:**
   ```powershell
   python -m uvicorn gateway.main:app --reload --host 0.0.0.0 --port 8000
   ```

## Quick Start (Linux/macOS)

1. **Create virtual environment:**
   ```bash
   python -m venv .venv
   ```

2. **Activate virtual environment:**
   ```bash
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the server:**
   ```bash
   python -m uvicorn gateway.main:app --reload --host 0.0.0.0 --port 8000
   ```

## Using the Create Venv Script

The project includes a `create_venv.py` script for easier setup:

**Windows (PowerShell):**
```powershell
python .\create_venv.py
.\.venv\Scripts\Activate.ps1
```

**Linux/macOS:**
```bash
python create_venv.py
source ./.venv/bin/activate
```

## Development Tips

### Configure Logging Once at Startup

Call `setup_logging()` once at application startup to avoid reconfiguring loggers per-request:

```python
from gateway.loggers import setup_logging

# In gateway/main.py - call this once at startup
setup_logging()
```

### Add Unit Tests

Add unit tests under `tests/` directory:

```bash
# Run tests
pytest tests/

# Run specific test file
pytest tests/test_gateway.py

# Run with coverage
pytest --cov=gateway tests/
```

### Use Rich for Local Debug Prints

The `rich` library is available for local debug prints:

```python
from rich.console import Console
from rich.table import Table

console = Console()

table = Table(title="API Gateway Routes")
table.add_column("Path", style="cyan")
table.add_column("Methods", style="magenta")

console.print(table)
```

> **Note:** Use `rich` for local debugging only, not in production code.

## Project Structure

```
API-gateway/
├── gateway/
│   ├── __init__.py
│   ├── config.py              # Settings and configuration
│   ├── main.py                # FastAPI app entrypoint
│   ├── loggers/
│   │   ├── __init__.py
│   │   └── logger.py          # JSON logging setup
│   ├── middlewares/
│   │   ├── __init__.py
│   │   ├── exception_handler.py
│   │   ├── log_middelware.py
│   │   ├── request_id.py
│   │   └── size_check_middelware.py
│   ├── other/
│   │   ├── __init__.py
│   │   ├── datadog.py
│   │   └── exceptions.py
│   └── routes/
│       ├── __init__.py
│       ├── auth.py
│       ├── extras.py
│       ├── health.py
│       ├── inventory.py
│       ├── metrics.py
│       ├── navigation.py
│       ├── orders.py
│       ├── products.py
│       ├── reports.py
│       └── users.py
├── tests/
│   ├── __init__.py
│   ├── test_auth.py
│   ├── test_gateway.py
│   └── test_users.py
├── wiki/                       # Documentation
├── compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

## Running Tests

```bash
# Install test dependencies
pip install pytest pytest-asyncio pytest-cov

# Run all tests
pytest

# Run with verbose output
pytest -v

# Run specific test
pytest tests/test_gateway.py::test_health_check
```

## Docker Development

```bash
# Build the Docker image
docker build -t api-gateway .

# Run the container
docker run -d -p 8000:8000 --name api-gateway api-gateway

# View logs
docker logs -f api-gateway

# Stop the container
docker stop api-gateway
```

## Environment Variables

Configure the gateway using environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `URL_BACKEND` | `""` | Backend service URL |
| `CHECK_UPSTREAM_SERVICES` | `false` | Enable upstream health checks |
| `GRACEFUL_SHUTDOWN_TIMEOUT` | `30` | Shutdown timeout in seconds |

## Code Style

- Follow PEP 8 guidelines
- Use type hints where appropriate
- Keep functions small and focused
- Write docstrings for public APIs

## Related Documentation

- [Home](Home.md) - Main documentation page
- [Architecture](Architecture-of-repo.md) - Gateway architecture
- [Configuration](Configuration.md) - Configuration settings
- [Logging](Logging.md) - Logging configuration
- [Troubleshooting](Troubleshooting.md) - Common issues and solutions
