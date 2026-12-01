# New-machine setup and project status

How to run PBIP (Finora) on a fresh machine, and the state of the project for anyone (person or AI
agent) picking it up after the final release.

## Project status (read this first)

| Item | State |
|---|---|
| Release | **v1.2.3 is the final project release.** `main` is the released code. |
| Live site | https://pbip.duckdns.org on an Oracle Cloud Arm (Always Free) host, running v1.2.2 images. v1.2.3 changes no app code. |
| Deploys | **Off.** The repository variable `DEPLOY_ENABLED` is `false`, and the deploy credentials have been removed from GitHub, so pushing a tag does not deploy. |
| Dependencies | Dependabot version updates are paused (`open-pull-requests-limit: 0`). Security alerts and security updates stay on. |
| Collaborators | Owner only. |

**Rules for agents:** do not push, merge, tag, release, deploy, or change any server or repository
settings (variables, secrets, branch rules, collaborators) without the owner's explicit approval
for that specific action. Approval for one action does not carry over to the next. Engineering rules
are in [AGENTS.md](../../AGENTS.md).

## Run it locally from scratch (fresh seed)

No backup is needed. This builds a fresh local database with the standard demo data.

Prerequisites: Git, Docker with Compose v2, [uv](https://docs.astral.sh/uv/) 0.11.x, Node.js 22 LTS,
Python 3.12 (uv installs it), and the GitHub CLI. Ports 5432, 6379, 8000-8003, 8080 and 8443 must be
free. Per-OS details, including native Windows: [setup guide](../SETUP_GUIDE.md).

```bash
gh repo clone rachitst/pbip
cd pbip
make setup        # .env with generated local secrets, Python and Node dependencies, git hooks
make infra-up     # local dev CA and certificates, PostgreSQL and Redis in Docker
make migrate      # create the schema
make seed         # demo customers, funded accounts and MFA-enrolled staff (local database only)
make up           # build and start the whole stack
```

Open **https://localhost:8443**. The browser warns once about the local development CA
(`infra/certs/ca.crt`). The API docs are at http://localhost:8000/docs.

- **Demo accounts:** see the table in the [README](../../README.md#2-demo-accounts). The password
  is the `PBIP_DEMO_PASSWORD` you set for `make seed`, or otherwise (local only) the `DEMO_PASSWORD`
  constant in `scripts/seed_dev.py`. It is never printed.
- **MFA codes:** `uv run python scripts/totp.py <email>` (add `--unused` if a code was just used).
  It reads the secret from the local database only.
- **Models (optional):** `make fraud-model-release` installs the pinned fraud model, and
  `make recommendation-model` trains the recommendation ranker. Without them the stack serves its
  rule-based fallbacks.
- **Check it:** `make check` runs lint, types, boundaries, security and all tests.
- **Start over:** `docker compose down -v` deletes the local database volume. Then repeat from
  `make infra-up`.

The owner keeps an encrypted backup of the local demo data in a separate private repository.

## Where the key documents are

| Document | Path |
|---|---|
| High-level design | [docs/architecture/HLD.md](../architecture/HLD.md) |
| Low-level design | [docs/architecture/LLD.md](../architecture/LLD.md) |
| Test strategy and report | [docs/testing/test-strategy-and-report.md](../testing/test-strategy-and-report.md) |
| Runbook (deploy, roll back, secrets, backup and restore, incidents) | [docs/operations/runbook.md](runbook.md) |
| Oracle Cloud deploy guide | [docs/operations/deploy-oracle-cloud-arm.md](deploy-oracle-cloud-arm.md) |
| Deployment guide | [docs/operations/deployment-guide.md](deployment-guide.md) |
| Engineering rules | [AGENTS.md](../../AGENTS.md) |
| Every other document, indexed | [docs/README.md](../README.md) |
