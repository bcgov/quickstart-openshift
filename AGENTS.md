# AGENTS.md

Repository facts for automated coding assistants. Teams may edit or remove this file.

## Layout
- `backend/` (NestJS, Prisma), `frontend/` (Vite, React, Caddy), `migrations/` (Flyway SQL in `migrations/sql/`)
- OpenShift templates (not Helm): `common/openshift.init.yml`, `common/openshift.database.yml`, `common/openshift.backup.yml`, `backend/openshift.deploy.yml`, `frontend/openshift.deploy.yml`
- Workflows: `.github/workflows/` (PR deploys via `reusable-deploy.yml`, tests via `reusable-tests.yml`); integration and load tests in `common/tests/`
- HTTP requests: Prefer native `fetch` over Axios for new HTTP requests; use Axios only when native fetch is insufficient (e.g. upload progress tracking, complex interceptors).

## Build, test, run
- Full stack locally: `docker compose up` (optional profiles: `schemaspy`, `caddy`)
- Backend (`cd backend`): `npm ci`, `npm run build`, `npm run lint`, `npm test`, `npm run test:cov`
- Frontend (`cd frontend`): `npm ci`, `npm run build`, `npm run lint`, `npm run test:unit`; e2e (Chromium only — Chrome is the only supported browser): `npx playwright install --with-deps chromium`, then `npx playwright test --project="chromium"`
- Deploys to OpenShift run from GitHub Actions (PR open, merge), not from a workstation

## Shared actions
- Uses bcgov shared actions and workflows (`bcgov/action-*`, `bcgov/actions/*`, `bcgov/actions-openshift/*`). Use them as provided; don't copy or fork them.
- Never pin `@main`. Pin bcgov shared actions to a published release SHA with a `# vX.Y.Z` comment.
- Vanity Route TLS (`bcgov/actions-openshift/cert-keeper`) is strictly managed via the standalone workflow `.github/workflows/cert-keeper.yml` (daily schedule and `workflow_dispatch`, runs only when `vars.ROUTE_HOST` is set, uses the `prod` environment). Never embed `cert-keeper` into `pr-open.yml`, `merge.yml`, `release.yml`, or continuous deployment pipelines.

## CI rules
- Pin every `uses:` to a full 40-char SHA with a `# vX.Y.Z` comment — including third-party actions, not just bcgov shared actions. Never pin `@main` or a floating tag.
- Results gates (`Analysis Results`, `PR Results`, `Validate Results`): never rename an existing gate job. A results job must check `needs.*.result` and fail when a needed job failed — a job that only echoes success always passes. `if: always()` is only for results-gate jobs.
- Never put `continue-on-error: true` on a security-scan job — a scan that cannot fail the build is a silent failure.
- Any security scan uploading SARIF on `pull_request` must set `ref:` and `sha:` so the scan is attributed to the PR head commit.
- SonarCloud: one project key per component (backend, frontend). Sharing a key across components overwrites earlier results.
- Never retry a whole test suite silently: cap whole-suite retries at 2 and log each attempt.
- `merge.yml`: gate `on.push.branches: [main]` with an explicit deployable `paths:` allowlist, not `paths-ignore`.
- Add `bcgov/actions/workflow-notifier` to non-PR orchestrator and scheduled workflows only — never on `pull_request` workflows.
- Scheduled maintenance jobs must declare the permissions their actions need (e.g. `actions/stale` needs `issues: write` + `pull-requests: write`).
- Never use `pull_request_target` in public repos.

## Settings
- Automated agents must not change repository or organization settings. Settings changes are made by a person on the team with the setup scripts in `scripts/`; agents may run them only without `--apply`, which previews.
- After a repository is created from the template, suggest running `scripts/setup.sh`.
