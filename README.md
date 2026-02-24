# Go RBAC – Role-Based Access Control System

[![Go Reference](https://pkg.go.dev/badge/github.com/yourusername/rbac.svg)](https://pkg.go.dev/github.com/yourusername/rbac)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A flexible, reusable Role-Based Access Control (RBAC) library and service written in Go, backed by PostgreSQL. Designed to be embedded in any Go application or run as a standalone microservice, with a REST API ready for frontend consumption (React, Vue, etc.).

---

## Features

- **Core RBAC** – Users, Roles, Permissions.
- **Flexible Permission Format** – `resource:action` (e.g., `article:create`).
- **Role Hierarchies** – Roles can inherit permissions from parent roles.
- **Object‑Level Permissions** – Grant a user permission on a specific resource instance (e.g., user `123` can `edit` article `456`).
- **User Identity** – Works with your existing user IDs (UUID, integer, string); no user details stored.
- **Caching** – Optional Redis caching for high‑performance permission checks.
- **Audit Logging** (optional) – Track changes to roles, permissions, and assignments.
- **HTTP REST API** – Ready‑to‑use endpoints for both user self‑service and admin management.
- **JWT Authentication** – Extracts user ID from JWT claims; you provide the extractor function.
- **Pluggable Storage** – Interface allows adding other databases (MySQL, MongoDB, etc.) or even SpiceDB.
- **Middleware** – Protect your own routes with permission checks using the provided middleware.

---

## Tech Stack

- **Language**: Go 1.18+ (uses generics)
- **Database**: PostgreSQL 12+ (primary)
- **Cache**: Redis 6+ (optional)
- **API Transport**: HTTP/JSON (REST)

---

## Getting Started

### Prerequisites

- Go 1.18 or higher
- PostgreSQL (12+)
- (Optional) Redis 6+

### Installation

```bash
go get github.com/yourusername/rbac
```

### Quick Start (Embedded)

```go
package main

import (
    "net/http"
    "github.com/go-chi/chi/v5"
    "github.com/yourusername/rbac/api"
    "github.com/yourusername/rbac/enforcer"
    "github.com/yourusername/rbac/storage/postgres"
)

func main() {
    // 1. Connect to PostgreSQL
    db, err := postgres.New("postgres://user:pass@localhost/rbac?sslmode=disable")
    if err != nil {
        panic(err)
    }

    // 2. Create enforcer (with or without cache)
    e := enforcer.New(db) // or enforcer.New(db, redisCache)

    // 3. Define a function that extracts user ID from request (e.g., from JWT)
    userIDExtractor := func(r *http.Request) (string, error) {
        // Assuming you have stored userID in context after JWT validation
        return r.Context().Value("userID").(string), nil
    }

    // 4. Mount the RBAC API
    r := chi.NewRouter()
    r.Mount("/rbac", api.Handler(e, userIDExtractor))

    // 5. Your other routes...
    r.Get("/", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("Hello World"))
    })

    http.ListenAndServe(":8080", r)
}
```

### Quick Start (Standalone Service)

Clone the repository and run the provided server:

```bash
git clone https://github.com/yourusername/rbac.git
cd rbac
cp .env.example .env   # edit with your database credentials
go run ./cmd/rbac-server
```

The server will start on port `8080` (configurable). You can then call the API from your applications.

---

## Configuration

When running as a standalone service, use environment variables or a `.env` file:

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | HTTP port | `8080` |
| `DATABASE_URL` | PostgreSQL connection string | `postgres://postgres:postgres@localhost:5432/rbac?sslmode=disable` |
| `REDIS_URL` | Redis connection string (optional) | – |
| `JWT_SECRET` | Secret for validating JWTs (if you want the service to validate tokens) | – |
| `CACHE_TTL` | Time-to-live for cached permissions (seconds) | `300` |

If you embed the library, you configure the storage and cache programmatically.

---

## Database Schema

Below is the complete PostgreSQL schema. Run these migrations before using the system.

```sql
-- Enable UUID extension (if not already enabled)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Roles table
CREATE TABLE roles (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name        VARCHAR(255) NOT NULL UNIQUE,
    description TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Permissions table
CREATE TABLE permissions (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    resource    VARCHAR(255) NOT NULL,
    action      VARCHAR(255) NOT NULL,
    description TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (resource, action)
);

-- Role ↔ Permission (many-to-many)
CREATE TABLE role_permissions (
    role_id       UUID REFERENCES roles(id) ON DELETE CASCADE,
    permission_id UUID REFERENCES permissions(id) ON DELETE CASCADE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (role_id, permission_id)
);

-- User ↔ Role (many-to-many)
-- user_id references an external user table; we don't enforce FK here.
CREATE TABLE user_roles (
    user_id    UUID NOT NULL,
    role_id    UUID REFERENCES roles(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, role_id)
);

-- Role hierarchy (self-referential)
CREATE TABLE role_hierarchy (
    parent_role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
    child_role_id  UUID REFERENCES roles(id) ON DELETE CASCADE,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (parent_role_id, child_role_id),
    CHECK (parent_role_id != child_role_id)
);

-- Object-level permissions (optional)
CREATE TABLE object_permissions (
    id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id      UUID NOT NULL,
    resource     VARCHAR(255) NOT NULL,
    resource_id  VARCHAR(255) NOT NULL,
    permission   VARCHAR(255) NOT NULL,   -- e.g., 'edit' – you may reference permissions.id instead
    granted_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at   TIMESTAMPTZ,
    UNIQUE (user_id, resource, resource_id, permission)
);
```

### Indexes

For optimal performance, create the following indexes:

```sql
-- User lookups
CREATE INDEX idx_user_roles_user_id ON user_roles(user_id);

-- Role permission joins
CREATE INDEX idx_role_permissions_role_id ON role_permissions(role_id);
CREATE INDEX idx_role_permissions_permission_id ON role_permissions(permission_id);

-- Permission searches
CREATE INDEX idx_permissions_resource_action ON permissions(resource, action);

-- Role hierarchy traversals (if using recursive CTEs)
CREATE INDEX idx_role_hierarchy_parent ON role_hierarchy(parent_role_id);
CREATE INDEX idx_role_hierarchy_child ON role_hierarchy(child_role_id);

-- Object permissions lookups
CREATE INDEX idx_object_permissions_user_resource ON object_permissions(user_id, resource, resource_id);
CREATE INDEX idx_object_permissions_expires ON object_permissions(expires_at) WHERE expires_at IS NOT NULL;
```

---

## API Reference

All endpoints are mounted under a configurable base path (default `/rbac`).  
Authentication is required; include a JWT in the `Authorization: Bearer <token>` header.

### Authentication & User ID Extraction

The API does **not** validate JWTs itself – it relies on a user‑provided extractor function that reads the user ID from the request context. This allows you to integrate with your existing authentication middleware.

When using the standalone service, you must configure `JWT_SECRET` and the service will validate tokens and extract the `sub` claim as the user ID.

### Error Responses

All errors return a JSON object with an `error` field:

```json
{
  "error": "Permission denied"
}
```

Status codes: `400` (bad request), `401` (unauthorized), `403` (forbidden), `404` (not found), `500` (internal error).

---

### User Endpoints (for the currently authenticated user)

#### `GET /rbac/user/permissions`

Returns all permissions the current user has (aggregated from roles + object-level).

**Response**:
```json
{
  "permissions": [
    {
      "resource": "article",
      "action": "create"
    },
    {
      "resource": "article",
      "action": "edit"
    }
  ]
}
```

#### `GET /rbac/user/roles`

Returns the roles assigned to the current user.

**Response**:
```json
{
  "roles": [
    {
      "id": "uuid",
      "name": "editor",
      "description": "Can edit articles"
    }
  ]
}
```

#### `POST /rbac/user/check`

Check if the current user has a specific permission.

**Request body**:
```json
{
  "resource": "article",
  "action": "edit"
}
```

**Response** (200 OK if allowed, 403 otherwise):
```json
{
  "allowed": true
}
```

---

### Admin Endpoints (require `rbac:manage` permission)

All admin endpoints are protected: the user must have the permission `rbac:manage` (resource `"rbac"`, action `"manage"`).

#### Roles

- **`GET /rbac/roles`** – List all roles.
  ```json
  {
    "roles": [
      { "id": "uuid", "name": "admin", "description": "...", "created_at": "..." }
    ]
  }
  ```

- **`POST /rbac/roles`** – Create a new role.
  **Body**:
  ```json
  {
    "name": "editor",
    "description": "Can edit articles"
  }
  ```
  **Response**: The created role (with id).

- **`PUT /rbac/roles/{id}`** – Update a role.
  **Body**:
  ```json
  {
    "name": "senior-editor",
    "description": "Can edit and publish articles"
  }
  ```

- **`DELETE /rbac/roles/{id}`** – Delete a role (cascades to role_permissions and user_roles).

#### Permissions

- **`GET /rbac/permissions`** – List all permissions.
  ```json
  {
    "permissions": [
      { "id": "uuid", "resource": "article", "action": "create", "description": "...", "created_at": "..." }
    ]
  }
  ```

- **`POST /rbac/permissions`** – Create a permission.
  **Body**:
  ```json
  {
    "resource": "article",
    "action": "publish",
    "description": "Can publish an article"
  }
  ```

- **`DELETE /rbac/permissions/{id}`** – Delete a permission.

#### Role–Permission Assignments

- **`POST /rbac/roles/{roleId}/permissions`** – Assign a permission to a role.
  **Body**:
  ```json
  {
    "permission_id": "uuid"
  }
  ```

- **`DELETE /rbac/roles/{roleId}/permissions/{permissionId}`** – Remove a permission from a role.

#### User–Role Assignments

- **`POST /rbac/users/{userId}/roles`** – Assign a role to a user.
  **Body**:
  ```json
  {
    "role_id": "uuid"
  }
  ```

- **`DELETE /rbac/users/{userId}/roles/{roleId}`** – Remove a role from a user.

#### Object‑Level Permissions

- **`POST /rbac/object-permissions`** – Grant a user permission on a specific resource.
  **Body**:
  ```json
  {
    "user_id": "uuid",
    "resource": "article",
    "resource_id": "123",
    "permission": "edit",
    "expires_at": "2025-12-31T23:59:59Z"   // optional
  }
  ```

- **`DELETE /rbac/object-permissions/{id}`** – Revoke an object‑level permission.

- **`GET /rbac/object-permissions?user_id=...&resource=...&resource_id=...`** – List object permissions for a user/resource (optional filters).

---

## Usage Examples

### Checking Permissions in Your Go Handlers

Use the provided middleware to protect routes:

```go
import (
    "github.com/yourusername/rbac/api/middleware"
)

r.With(middleware.RequirePermission(e, "article", "create")).
    Post("/articles", createArticleHandler)
```

Or manually check inside a handler:

```go
func updateArticleHandler(w http.ResponseWriter, r *http.Request) {
    userID := r.Context().Value("userID").(string)
    allowed, err := e.Enforce(userID, "article", "edit")
    if err != nil || !allowed {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    // proceed
}
```

### Integrating with React

Example React hook:

```jsx
import { useEffect, useState } from 'react';
import axios from 'axios';

export function useRBAC() {
  const [permissions, setPermissions] = useState([]);

  useEffect(() => {
    axios.get('/rbac/user/permissions')
      .then(res => setPermissions(res.data.permissions))
      .catch(console.error);
  }, []);

  const hasPermission = (resource, action) => {
    return permissions.some(p => p.resource === resource && p.action === action);
  };

  return { permissions, hasPermission };
}
```

Then in a component:

```jsx
const { hasPermission } = useRBAC();
return (
  <div>
    {hasPermission('article', 'create') && <button>New Article</button>}
  </div>
);
```

---

## Development

### Running Migrations

We recommend using [`golang-migrate`](https://github.com/golang-migrate/migrate) to manage schema changes. Migration files are located in `storage/postgres/migrations`.

Example:
```bash
migrate -database "postgres://localhost:5432/rbac?sslmode=disable" -path storage/postgres/migrations up
```

### Running Tests

```bash
go test ./... -v
```

Integration tests require a running PostgreSQL instance. Set `TEST_DATABASE_URL` environment variable.
