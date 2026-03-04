# API Gateway Endpoints

Complete reference for API Gateway endpoints and routing.

---

## Overview

The API Gateway serves as the single entry point for all client requests. It routes requests to appropriate backend services and provides observability endpoints.

**Base URL:** `http://localhost:8000`

---

## Gateway Management Endpoints

### Health Check

```
GET /health
```

**Purpose:** Basic health check for load balancers and monitoring systems.

**Description:** Returns a simple status check to verify the gateway is responding. This endpoint is lightweight and does not check dependencies.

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

**Purpose:** Kubernetes liveness probe - verifies if the service is responsive.

**Description:** A lightweight check that confirms the service is running. Should respond quickly without checking any dependencies. Used by container orchestrators to determine if the container needs to be restarted.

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

**Purpose:** Kubernetes readiness probe - verifies if the service is ready to accept traffic.

**Description:** Checks if the gateway can accept traffic by verifying connectivity to upstream services (Backend and Security API). Returns 503 if upstream services are unavailable.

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

**Purpose:** Prometheus-compatible metrics endpoint for monitoring and observability.

**Description:** Exposes gateway metrics in Prometheus text format for collection by monitoring systems.

**Response (200):** Prometheus text format

**Metrics include:**
- Request count by endpoint
- Request latency (percentiles)
- Upstream service health
- Gateway errors

---

## Service Routing

All requests are routed based on path prefix:

| Path Prefix | Destination Service |
|-------------|---------------------|
| `/api/v1/*` | Backend Service (`http://backend:8000`) |
| `/auth/v1/*` | Security API (`http://security-api:8000`) |
| `/health`, `/live`, `/ready` | Gateway (local) |
| `/metrics` | Gateway (local) |

---

## Backend API Routing

The gateway proxies requests to the Backend service. Each endpoint provides detailed functionality:

### Order Management

```
GET    /api/v1/orders
GET    /api/v1/orders/
GET    /api/v1/orders/{order_id}
POST   /api/v1/orders
POST   /api/v1/orders/
PUT    /api/v1/orders/{order_id}
DELETE /api/v1/orders/{order_id}
GET    /api/v1/orders/{order_id}/lines
GET    /api/v1/orders/{order_id}/pallet-instructions
POST   /api/v1/orders/{order_id}/trigger-packing
```

**What each endpoint does:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/orders` | GET | Retrieve all orders with optional filtering by status, priority, and customer name. Supports pagination with `skip` and `limit` parameters. |
| `/orders/{order_id}` | GET | Retrieve a specific order by its ID, including order lines with product details. |
| `/orders` | POST | Create a new order with order number, customer name, priority, and promised ship date. Can include order lines with products and quantities. |
| `/orders/{order_id}` | PUT | Update an existing order's details (customer name, status, priority, promised ship date). |
| `/orders/{order_id}` | DELETE | Delete an order by ID. |
| `/orders/{order_id}/lines` | GET | Retrieve all order lines (products and quantities) for a specific order. |
| `/orders/{order_id}/pallet-instructions` | GET | Get generated pallet building instructions for an order, showing how products should be arranged on pallets. |
| `/orders/{order_id}/trigger-packing` | POST | Trigger the packing process for an order, generating pallet instructions. |

**Query Parameters for GET /orders:**
- `status_filter` - Filter by order status (new, picking, packing, shipped, cancelled)
- `priority` - Filter by priority level (1-5)
- `customer_name` - Filter by customer name
- `skip` - Number of items to skip (pagination)
- `limit` - Maximum number of items to return (default 100, max 500)

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#orders)

---

### Product Management

```
GET    /api/v1/products
GET    /api/v1/products/
GET    /api/v1/products/{product_id}
POST   /api/v1/products
POST   /api/v1/products/
PUT    /api/v1/products/{product_id}
DELETE /api/v1/products/{product_id}
```

**What each endpoint does:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/products` | GET | Retrieve all products with optional search by SKU or name. Supports pagination and sorting by pick frequency. |
| `/products/{product_id}` | GET | Retrieve a specific product by ID, including dimensions and physical properties. |
| `/products` | POST | Create a new product with SKU, name, description, dimensions (length, width, height), weight, and handling properties (fragile, liquid, upright, max stack layers). |
| `/products/{product_id}` | PUT | Update an existing product's details. |
| `/products/{product_id}` | DELETE | Delete a product by ID. |

**Query Parameters for GET /products:**
- `search` - Filter by SKU or product name
- `skip` - Number of items to skip (pagination)
- `limit` - Maximum number of items to return (default 50, max 100)
- `sort_by_pick_frequency` - Sort products by pick frequency

**Product Properties:**
- Dimensions: `length_cm`, `width_cm`, `height_cm`
- Weight: `weight_kg`
- Handling: `is_fragile`, `is_liquid`, `requires_upright`, `max_stack_layers`
- Inventory: `pick_frequency`, `popularity_score`, `initial_quantity`

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#products)

---

### Inventory Tracking

```
GET    /api/v1/inventory
GET    /api/v1/inventory/
GET    /api/v1/inventory/{inventory_id}
POST   /api/v1/inventory
POST   /api/v1/inventory/
PUT    /api/v1/inventory/{inventory_id}
DELETE /api/v1/inventory/{inventory_id}
```

**What each endpoint does:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/inventory` | GET | Retrieve all inventory records with optional filtering by product ID, location ID, or SKU. Supports pagination. |
| `/inventory/{inventory_id}` | GET | Retrieve a specific inventory record by ID, including product and location details. |
| `/inventory` | POST | Create a new inventory record linking a product to a location with a specific quantity. |
| `/inventory/{inventory_id}` | PUT | Update an inventory record's quantity. |
| `/inventory/{inventory_id}` | DELETE | Delete an inventory record by ID. |

**Query Parameters for GET /inventory:**
- `product_id` - Filter by product ID
- `location_id` - Filter by location ID
- `sku` - Filter by product SKU
- `skip` - Number of items to skip (pagination)
- `limit` - Maximum number of items to return (default 100, max 500)

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#inventory)

---

### User Management

```
GET    /api/v1/users
GET    /api/v1/users/
GET    /api/v1/users/{user_id}
POST   /api/v1/users
POST   /api/v1/users/
PUT    /api/v1/users/{user_id}
DELETE /api/v1/users/{user_id}
GET    /api/v1/users/badge/{badge_number}
GET    /api/v1/users/by-email
POST   /api/v1/users/create
PUT    /api/v1/users/create
```

**What each endpoint does:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/users` | GET | Retrieve all users in the system. |
| `/users/{user_id}` | GET | Retrieve a specific user by ID. |
| `/users` | POST | Create a new user with name, email, badge number, and role. |
| `/users/{user_id}` | PUT | Update an existing user's details (name, email, badge number, role). |
| `/users/{user_id}` | DELETE | Delete a user by ID. |
| `/users/badge/{badge_number}` | GET | Retrieve a user by their badge number (for badge login). |
| `/users/by-email` | GET | Retrieve a user by their email address. |
| `/users/create` | POST/PUT | Alternative endpoint for creating/updating users. |

**User Roles:**
- `admin` - Full system access
- `manager` - Management functions
- `picker` - Order picking permissions
- `viewer` - Read-only access

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#users)

---

### Navigation & Warehouse Map

```
GET    /api/v1/navigation/map
GET    /api/v1/navigation/locations
GET    /api/v1/navigation/path/code/{from_code}/{to_code}
GET    /api/v1/navigation/path/{from_shelf_id}/{to_shelf_id}
POST   /api/v1/navigation/generate-and-sync
```

**What each endpoint does:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/navigation/map` | GET | Retrieve the full warehouse map including corridors, shelves, connections, and connection points. Returns geometric data for visualization. |
| `/navigation/locations` | GET | Retrieve all warehouse locations with shelf associations and coordinates. Used for location lookup and mapping. |
| `/navigation/path/code/{from_code}/{to_code}` | GET | Find the shortest navigation path between two locations identified by their codes (e.g., LOC-001). Returns step-by-step instructions. |
| `/navigation/path/{from_shelf_id}/{to_shelf_id}` | GET | Find the shortest navigation path between two shelf IDs. Returns path geometry and instructions. |
| `/navigation/generate-and-sync` | POST | Generate and synchronize the warehouse navigation data. Tracks robot position and syncs with warehouse state. |

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#navigation)

---

### Reporting

```
GET    /api/v1/reports
GET    /api/v1/reports/
GET    /api/v1/reports/{report_id}
POST   /api/v1/reports
POST   /api/v1/reports/
PUT    /api/v1/reports/{report_id}
DELETE /api/v1/reports/{report_id}
```

**What each endpoint does:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/reports` | GET | Retrieve all reports with optional filtering by order ID and issue type. Supports pagination. |
| `/reports/{report_id}` | GET | Retrieve a specific report by ID. |
| `/reports` | POST | Create a new report (e.g., damage reports, issue tracking). |
| `/reports/{report_id}` | PUT | Update an existing report. |
| `/reports/{report_id}` | DELETE | Delete a report by ID. |

**Query Parameters for GET /reports:**
- `order_id` - Filter by order ID
- `issue_type` - Filter by issue type (damage, missing, blocked, other)
- `skip` - Number of items to skip (pagination)
- `limit` - Maximum number of items to return (default 100, max 500)

**See:** [Backend API-Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints#reports)

---

### Backend Health

```
GET    /api/v1/health
GET    /api/v1/
```

**Purpose:** Check backend service health and availability.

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

**What each endpoint does:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/auth/v1/login` | POST | Authenticate user with email/username and password. Returns access and refresh tokens. |
| `/auth/v1/login-badge` | POST | Authenticate user with badge number. Returns access and refresh tokens for badge-based login. |
| `/auth/v1/refresh` | POST | Refresh access token using a valid refresh token. Returns new access and refresh tokens. |
| `/auth/v1/logout` | POST | Invalidate the current session and refresh token. |
| `/auth/v1/validate` | POST | Validate an access token. Returns user information if token is valid. |

**See:** [Security API Endpoints](https://github.com/AI-Pallet-Piler/Security-API/wiki/API-Endpoints)

---

## Request/Response Format

### All Responses

Every response follows this format:

```json
{
  "data": {...},
  "status": "success",
  "code": 200,
  "timestamp": "...",
  "request_id": "..."
}
```

| Field | Type | Description |
|-------|------|-------------|
| `data` | object | Response payload |
| `status` | string | "success" or "error" |
| `code` | integer | HTTP status code |
| `timestamp` | string | ISO 8601 timestamp |
| `request_id` | string | Tracing ID (added by gateway) |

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

| Origin | Status |
|--------|--------|
| `http://localhost:3000` | ✓ (Frontend App) |
| `http://localhost:5173` | ✓ (Frontend Web) |
| `http://localhost:8080` | ✓ (Gateway) |

### Request Validation

- Validates request content type
- Checks request size limits (default 10MB)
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

- [Home](Home.md) - Service overview
- [Gateway Architecture](Architecture-of-repo.md) - Design details
- [Gateway Middleware](Middleware.md) - Request/response processing
- [Architecture API Documentation](https://github.com/AI-Pallet-Piler/Architecture/wiki/API-Documentation) - System-level API reference
