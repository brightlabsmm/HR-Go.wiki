# Branch Protection Rules

Repository Rulesets are configured on `brightlabsmm/HR-Go` under **Settings → Rules → Rulesets** (`Protect dev, staging, prod`).

## Active Ruleset Configuration

- **Protected branches:** `dev`, `staging`, `prod`, `main`
- **Bypass list:** `Repository admin` (`Always allow`) — the repository owner (`brightlabsmm`) can bypass when needed; collaborators cannot push directly.
- **Rules enabled:**
  - Restrict deletions
  - Block force pushes
  - Require a pull request before merging (`0` required approvals)
  - Require status checks to pass:
    - `Server CI / Format, vet, test, and build`
    - `Server CI / Docker build check`

## Notes

- **GitHub Plan:** On GitHub Free, Repository Rulesets require the repository to be **Public**. Switching the repository to Private disables ruleset enforcement unless upgraded to GitHub Pro / Team.
- **Future Frontend / Docs PRs:** `main.yaml` currently filters triggers by `paths: ["backend/**", ".github/workflows/**"]`. When frontend or docs-only PRs are introduced, either remove the `paths:` filter or add a path-aware check job so non-backend PRs are not blocked waiting for `Server CI`.

## Changed Logs

| Date | Time | Author | Change |
|---|---|---|---|
| 2026-11-12 | 17:44 | thanthtooaung-coding | Documented the active GitHub branch ruleset, required checks, and plan/path notes. |
