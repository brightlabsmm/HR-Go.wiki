# Backend Setup

## Prerequisites

- Go `1.26+`
- PostgreSQL *(optional for initial startup; `/health` and `/ping` work without a DB, while `/ready` returns `503` until `DATABASE_URL` is configured)*
- Docker & Docker Compose *(optional, for container runs)*

## Environment Variables

Copy `backend/.env.example` to `backend/.env`:

| Variable | Default | Description |
|---|---|---|
| `APP_ENV` | `development` | Environment (`development`, `test`, `staging`, `production`) |
| `PORT` | `8080` | HTTP listen port |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, or `error` |
| `DATABASE_URL` | *(empty)* | PostgreSQL connection URL |
| `CORS_ALLOWED_ORIGINS` | *(empty)* | Comma-separated allowed origins |
| `MAX_BODY_BYTES` | `1048576` | Max request body size in bytes (`1 MiB`) |

## Run Locally

```bash
cd backend
cp .env.example .env
go run ./cmd/server
```

## Run Tests & Checks

```bash
cd backend
gofmt -l .
go vet ./...
go test ./test/unit/...
go build -o /dev/null ./cmd/server
```

## Run with Docker Compose

From `backend/`:

```bash
cd backend
docker compose up --build
```

## Built-in Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness probe (`200` with `{"status":"UP","timestamp":"..."}`) |
| `GET` | `/ready` | Readiness probe (`200` when DB ping succeeds, `503` otherwise) |
| `GET` | `/ping` | Connectivity check (`200` with `{"success":true,"data":{"message":"pong"}}`) |

## Changed Logs

| Date | Time | Author | Change |
|---|---|---|---|
| 2026-11-12 | 17:44 | thanthtooaung-coding | Documented local Go setup, environment variables, Docker Compose, and built-in endpoints. |
