# Architecture

## Overview

The API Gateway is a FastAPI-based service that acts as the single entry point for all client requests in the AI-Pallet-Piler system.

### Key Components

- **Single FastAPI app** providing a gateway demo
- **External calls** performed with `httpx`
- **JSON logs** written to `logs/` using a rotating file handler

## Architecture Components

### Core Files

| File | Description |
|------|-------------|
| [`gateway/main.py`](gateway/main.py) | App entrypoint and routes |
| [`gateway/loggers/logger.py`](gateway/loggers/logger.py) | JSON formatter and logging setup |
| [`gateway/middlewares/`](gateway/middlewares/) | Request/response middleware |

### Directory Structure

```
gateway/
├── __init__.py
├── config.py              # Settings and configuration
├── main.py                # FastAPI app entrypoint
├── loggers/
│   ├── __init__.py
│   └── logger.py          # JSON logging setup
├── middlewares/
│   ├── __init__.py
│   ├── exception_handler.py
│   ├── log_middelware.py
│   ├── request_id.py
│   └── size_check_middelware.py
├── other/
│   ├── __init__.py
│   ├── datadog.py
│   └── exceptions.py
└── routes/
    ├── __init__.py
    ├── auth.py
    ├── extras.py
    ├── health.py
    ├── inventory.py
    ├── metrics.py
    ├── navigation.py
    ├── orders.py
    ├── products.py
    ├── reports.py
    └── users.py
```

## Design Goals

1. **Readable, testable code** - Clean architecture with separation of concerns
2. **JSON logs** - Structured logging for machine parsing and log aggregation
3. **Minimal middleware** - Observability without heavy dependencies

## Request Flow

```
Client Request
      ↓
[API Gateway]
      ↓
[Request ID Middleware] → Assigns unique request ID
      ↓
[Size Check Middleware] → Validates request size
      ↓
[Logging Middleware] → Records metrics
      ↓
[Exception Handler] → Handles errors
      ↓
[Route Handler] → Routes to backend services
      ↓
[Backend Services]
      ↓
Response
```

## Routing Configuration

The gateway routes requests based on path prefix:

| Path Prefix | Destination Service |
|-------------|---------------------|
| `/api/v1/*` | Backend Service (`http://backend:8000`) |
| `/auth/v1/*` | Security API (`http://security-api:8000`) |
| `/health`, `/live`, `/ready` | Gateway (local) |
| `/metrics` | Gateway (local) |

## Logging Architecture

- **JSON Formatter**: Custom `JsonFormatter` generates JSON objects with:
  - `timestamp` - ISO 8601 timestamp
  - `level` - Log level (DEBUG, INFO, WARNING, ERROR)
  - `logger` - Logger name
  - `module` - Module name
  - `line` - Line number
  - `message` - Log message

- **Rotating File Handler**:
  - Default max file size: 10 MB
  - Default backup count: 10 files
  - Logs stored in `logs/` directory

## Middleware Stack

1. **RequestIDMiddleware** - Assigns unique request ID for tracing
2. **CheckSizeMiddelware** - Validates request size (default 10MB limit)
3. **LoggingMiddleware** - Records request metrics
4. **ExceptionHandlingMiddleware** - Centralized error handling

## Configuration

Configuration is managed through environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `URL_BACKEND` | `""` | Backend service URL |
| `CHECK_UPSTREAM_SERVICES` | `false` | Enable upstream health checks |
| `GRACEFUL_SHUTDOWN_TIMEOUT` | `30` | Shutdown timeout in seconds |

## Dependencies

- **FastAPI** - Web framework
- **httpx** - HTTP client for external calls
- **pydantic-settings** - Configuration management
- **python-json-logger** - JSON log formatting
- **prometheus-client** - Metrics collection

## Related Documentation

- [Home](Home.md) - Main documentation page
- [Endpoints](Endpoints.md) - API endpoint reference
- [Middleware](Middleware.md) - Middleware details
- [Logging](Logging.md) - Logging configuration
- [Development](Development.md) - Development setup
