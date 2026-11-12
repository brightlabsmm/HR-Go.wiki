# HRGo Wiki

**HR and Payroll Management System for Myanmar Organizations**

HRGo is a cloud-based HR management platform for managing workforce operations, attendance, leave, overtime, and employee records.

## Current Repository Status

| Area | Path | Status |
|---|---|---|
| Backend API | `backend/` | Base Go + Gin server scaffold, unit tests, Dockerfile, Docker Compose |
| CI/CD | `.github/workflows/` | Backend CI, GHCR image push, and Render deploy workflows |
| Rules & Docs | `.cursor/rules/`, `docs/rules/` | Backend, frontend, Myanmar i18n, and documentation rules |
| Web Frontend | `frontend/` | Planned (not yet initialized) |
| Mobile App | `mobile/` | Planned (not yet initialized) |

## Wiki Pages

- **[[Backend Architecture|Backend-Architecture]]** — Backend folder layout, middleware stack, response envelopes, and module conventions.
- **[[Backend Setup|Backend-Setup]]** — Local Go setup, environment variables, Docker Compose, and built-in endpoints.
- **[[CI/CD & Deployment|CI-CD-and-Deployment]]** — Branching flow, GitHub Actions workflows, GHCR publishing, and Render deploy hooks.
- **[[Branch Protection Rules|Branch-Protection-Rules]]** — GitHub Ruleset configuration, bypasses, and required CI checks.
- **[[Coding & Documentation Rules|Coding-and-Documentation-Rules]]** — Project rules in `.cursor/rules/` and `docs/rules/`.

## Changed Logs

| Date | Time | Author | Change |
|---|---|---|---|
| 2026-11-12 | 17:44 | thanthtooaung-coding | Created the initial GitHub Wiki Home page. |