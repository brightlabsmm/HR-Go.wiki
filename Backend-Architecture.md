# Backend Architecture

The backend is built with **Go (1.26)**, **Gin**, **GORM**, and **PostgreSQL**, following a feature-oriented layered monolith architecture.

## Current Layout

Production code lives under `cmd/` and `internal/`, while all tests live under `test/` (Spring Boot–style; no `*_test.go` files are placed beside production files).

```text
backend/
├── cmd/
│   └── server/                  # HTTP server entrypoint and graceful shutdown
├── internal/
│   ├── bootstrap/               # Gin engine wiring, middleware chain, probes, /ping
│   ├── config/                  # Environment configuration loader
│   ├── database/                # GORM PostgreSQL connection pool, Ping, Close
│   ├── logging/                 # Structured log/slog logger (text in dev, JSON in prod)
│   ├── middleware/              # RequestID, Recovery, Logger, SecurityHeaders, MaxBodySize, CORS
│   └── shared/
│       ├── errors/              # Transport-safe application Error type
│       └── responses/           # Standard JSON envelopes (OK, Created, NoContent, Page, Fail)
├── test/
│   └── unit/                    # External *_test packages mirroring internal/
├── .env.example
├── docker-compose.yml
└── Dockerfile
```

## Middleware Stack

Requests pass through the shared Gin middleware chain in `internal/bootstrap/app.go`:

1. `RequestID` — Reads `X-Request-ID` or generates a UUID, echoes it on the response, and stores it in context.
2. `Recovery` — Catches panics, logs stack traces internally via `slog`, and returns a generic `500` JSON envelope without leaking internal details.
3. `Logger` — Logs `request_id`, `method`, `path`, `status`, `latency_ms`, and `client_ip` (skipping `/health` and `/ready`).
4. `SecurityHeaders` — Sets `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, and `Permissions-Policy`.
5. `MaxBodySize` — Limits request bodies using `http.MaxBytesReader` (default `1 MiB`).
6. `CORS` — Enforces the `CORS_ALLOWED_ORIGINS` allow-list.

## Standard JSON Envelopes

Responses use `internal/shared/responses`:

```json
// Success
{
  "success": true,
  "data": { ... }
}

// Error
{
  "success": false,
  "error": {
    "code": "BAD_REQUEST",
    "message": "..."
  }
}
```

## Feature Module Convention

When feature modules are added under `internal/modules/<module_name>/`, each module separates layers as follows (creating only packages the module actually needs):

```text
internal/modules/<module_name>/
├── handler/
├── mapper/
├── models/
├── repository/
├── request/
├── response/
├── routes/
└── service/
```

Dependency flow: `Routes -> Handler -> Service -> Repository -> GORM/PostgreSQL`.

## Changed Logs

| Date | Time | Author | Change |
|---|---|---|---|
| 2026-11-12 | 17:44 | thanthtooaung-coding | Documented the backend architecture, middleware stack, envelopes, and module conventions. |
