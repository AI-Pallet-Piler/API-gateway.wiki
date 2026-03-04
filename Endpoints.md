# API Gateway Endpoints

Complete reference for API Gateway endpoints and routing.

---

## Overview

The API Gateway serves as the single entry point for all client requests. It routes requests to appropriate backend services and provides observability endpoints.

**Base URL:** `http://localhost:8080`

---

## Gateway Management Endpoints

### Health Check

```
GET /health
```

**Purpose:** Basic health check for load balancers

**Response (200):**
```json
{
  "status": "healthy",
  "timestamp": "2026-03-04T10:00:00Z"
}
```

---

### Liveness Probe

```
GET /live
```

**Purpose:** Kubernetes liveness probe (is service responsive?)

**Response (200):**
```json
{
  "status": "alive"
}
```

---

### Readiness Probe

```
GET /ready
```

**Purpose:** Kubernetes readiness probe (is service ready for traffic?)

**Response (200):**
```json
{
  "status": "ready",
  "backend": "connected",
  "security_api": "connected"
}
```

**Response (503 - Not Ready):**
```json
{
  "status": "not_ready",
  "reason": "Backend service unavailable"
}
```

---

### Prometheus Metrics

```
GET /metrics
```

**Purpose:** Prometheus-compatible metrics endpoint

**Response (200):** Prometheus text format

**Metrics include:**
- Request count by endpoint
- Request latency (percentiles)
- Upstream service health
- Gateway errors

---

## Service Routing

All requests are routed based on path prefix:

```
/api/v1/*        → Backend Service (http://backend:8000)
/auth/v1/*       → Security API (http://security-api:8000)
/health, /live, /ready → Gateway (local)
/metrics         → Gateway (local)
```

---

## Backend API Routing

### Order Management

```
GET    /api/v1/orders
GET    /api/v1/orders/{id}
POST   /api/v1/orders
PUT    /api/v1/orders/{id}
DELETE /api/v1/orders/{id}
PUT    /api/v1/orders/{id}/status
```

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#orders)

---

### Product Management

```
GET    /api/v1/products
GET    /api/v1/products/{id}
POST   /api/v1/products
PUT    /api/v1/products/{id}
DELETE /api/v1/products/{id}
```

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#products)

---

### Inventory Tracking

```
GET    /api/v1/inventory
GET    /api/v1/inventory/{id}
PUT    /api/v1/inventory/{id}
```

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#inventory)

---

### User Management

```
GET    /api/v1/users
GET    /api/v1/users/{id}
GET    /api/v1/users/by-email
POST   /api/v1/users
PUT    /api/v1/users/{id}
DELETE /api/v1/users/{id}
```

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#users)

---

### Reporting

```
GET    /api/v1/reports/dashboard
GET    /api/v1/reports/orders
GET    /api/v1/reports/inventory
```

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#reports)

---

### Backend Health

```
GET    /api/v1/health
GET    /api/v1/
```

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#health)

---

## Security API Routing

### Authentication

```
POST   /auth/v1/login
POST   /auth/v1/login-badge
POST   /auth/v1/refresh
POST   /auth/v1/logout
POST   /auth/v1/validate
```

**See:** [Security API Endpoints](https://github.com/AI-Pallet-Piler/Security-API/wiki/API-Endpoints)

---

## Request/Response Format

### All Responses

Every response follows this format:

```json
{
  "data": {...},           // Response payload
  "status": "success",     // success | error
  "code": 200,            // HTTP status code
  "timestamp": "...",     // ISO 8601 timestamp
  "request_id": "..."     // Tracing ID (added by gateway)
}
```

---

### Authentication Header

All requests (except login endpoints) require JWT token:

```
Authorization: Bearer <access_token>
Content-Type: application/json
```

---

## Gateway Features

### Request ID Tracing

Every request gets a unique ID for logging:

```
X-Request-ID: 123e4567-e89b-12d3-a456-426614174000
```

This ID is included in:
- All logs
- Response timestamps
- Backend responses

### CORS Support

Configured for local development:

```
Origin: http://localhost:3000     ✓ (Frontend App)
Origin: http://localhost:5173     ✓ (Frontend Web)
Origin: http://localhost:8080     ✓ (Gateway)
```

### Request Validation

- Validates request content type
- Checks request size limits
- Validates JSON structure
- Returns 400 for malformed requests

---

## HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PUT, DELETE |
| 201 | Created | Successful POST |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Missing/invalid token |
| 403 | Forbidden | Valid token but insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource already exists |
| 500 | Server Error | Unexpected error |
| 503 | Unavailable | Upstream service down |

---

## Related Documentation

- [API Gateway Home](Home.md) - Service overview
- [Gateway Architecture](Architecture-of-repo.md) - Design details
- [Gateway Middleware](Middleware.md) - Request/response processing
- [Architecture API Documentation](https://github.com/AI-Pallet-Piler/Architecture/wiki/API-Documentation) - System-level API reference
