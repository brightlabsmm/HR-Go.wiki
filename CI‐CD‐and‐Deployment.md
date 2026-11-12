# CI/CD & Deployment

All workflows live directly in `.github/workflows/` and are scoped to the **backend** (`backend/**` and `.github/workflows/**`).

## Branching Flow

```text
feature branch (ft/*) ──PR──▶ dev ──PR──▶ staging ──PR──▶ prod
```

- **Pull Requests** targeting `dev`, `staging`, or `prod` run **CI only** (`push: false`). They never push to GHCR or deploy.
- **Merges / Pushes** to `dev`, `staging`, or `prod` run:
  1. **Server CI** (`server-ci.yaml`)
  2. **Push GHCR Image** (`ghcr-push.yaml`)
  3. **Render Deploy** (`deploy-dev.yaml` / `deploy-staging.yaml` / `deploy-prod.yaml` → `render-deploy.yaml`)

## Workflow Files

| File | Role |
|---|---|
| `main.yaml` | Top-level orchestrator triggered on `push` / `pull_request` (`dev`, `staging`, `prod`) and `workflow_dispatch` |
| `server-ci.yaml` | Runs `gofmt -l .`, `go vet ./...`, `go test -race ./test/unit/...`, `go build ./cmd/server`, and Docker build check (`push: false`) |
| `ghcr-push.yaml` | Builds `backend/Dockerfile` and pushes `ghcr.io/brightlabsmm/hr-go/backend` |
| `deploy-dev.yaml` | Triggers Render Dev deploy using `RENDER_DEPLOY_HOOK_DEV` |
| `deploy-staging.yaml` | Triggers Render Staging deploy using `RENDER_DEPLOY_HOOK_STAGING` |
| `deploy-prod.yaml` | Triggers Render Prod deploy using `RENDER_DEPLOY_HOOK_PROD` |
| `render-deploy.yaml` | Shared reusable workflow that `POST`s to the Render deploy hook |

## GHCR Image Tags

- `dev`: `:dev`, `:sha-<short>`
- `staging`: `:staging`, `:sha-<short>`
- `prod`: `:prod`, `:sha-<short>`, `:latest`

## Required GitHub Secrets

Configure under **Settings → Secrets and variables → Actions**:

- `RENDER_DEPLOY_HOOK_DEV`
- `RENDER_DEPLOY_HOOK_STAGING`
- `RENDER_DEPLOY_HOOK_PROD`

## Changed Logs

| Date | Time | Author | Change |
|---|---|---|---|
| 2026-11-12 | 17:44 | thanthtooaung-coding | Documented the backend CI/CD workflows, GHCR image tags, and Render deploy secrets. |
