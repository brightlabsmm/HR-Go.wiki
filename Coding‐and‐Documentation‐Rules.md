# Coding & Documentation Rules

Project conventions are stored in `.cursor/rules/` (auto-loaded by Cursor) and mirrored in `docs/rules/` for reference.

| Rule File | Scope | Summary |
|---|---|---|
| `backend-code-format.mdc` | `**/*.go` | Go/Gin/GORM feature-module structure (`internal/modules/<name>/`), thin handlers, separate `request`/`response`/`mapper`, `backend/test/` layout |
| `frontend-rule.mdc` | `**/*.ts`, `**/*.tsx` | React + TypeScript + Vite + Tailwind + shadcn/ui + TanStack Query + Zustand + react-i18next conventions |
| `myanmar-translation.mdc` | `frontend/src/locales/my/**/*.json` | Light-mix Burmese UI copy rules (keep common tech loanwords like `account`, `role`, `platform` in English) |
| `documentation.mdc` | `docs/**/*.md`, `README.md`, etc. | Requires a `## Changed Logs` table at the end of matched docs (`Date`, `Time`, `Author`, `Change`), newest row on top |

## Changed Logs

| Date | Time | Author | Change |
|---|---|---|---|
| 2026-11-12 | 17:44 | thanthtooaung-coding | Summarized the project coding, localization, and documentation rules. |
