# Fixer Upper 🔧

An agent skill for fixing up a repo you just met.

Drop **Fixer Upper** into any repository and it will survey the place first —
stack, package manager, tests, existing CI, lockfiles — then hand you a ranked
list of upgrades and apply the ones you approve. Every change lands as a pull
request. Everything runs on **free tooling only**.

## How to use it

1. Add this skill to your agent (e.g. copy `SKILL.md` into your agent's skills
   folder, or point your agent at this repo).
2. Open your repo with the agent and say: **"Fix up this repo."**
3. Fixer Upper surveys the repo, reports what it found, and proposes a ranked
   upgrade list. Approve what you like; it opens PRs for each item and verifies
   them before calling anything done.

## What it does

**Phase 1 — CI/CD pipeline.** A GitHub Actions pipeline (install → lint → test
→ build) matched to your stack, with dependency caching, pinned action
versions, least-privilege permissions, and a gitleaks secrets-scan job. Free
for public repos, free-tier minutes for private ones. A deploy stage is
available only as an explicit opt-in — never enabled by default.

**Phase 2 — Linting & formatting.** The standard free linter/formatter for your
stack (ESLint + Prettier for JS/TS, Ruff for Python, the ecosystem equivalent
elsewhere) plus an `.editorconfig`, wired into CI as a gate. Config matches
your repo's existing style where one exists. An initial auto-fix pass is
offered as its own PR — your whole repo is never reformatted uninvited.

**Phase 3 — Security.** Dependabot config for dependency updates, CodeQL
scanning (free for public repos), the gitleaks secrets scan in CI, and a
dependency audit (`npm audit` / `pip-audit`) triaged like a real audit:
reachable and critical first, dev-only noise separated out. Findings come back
as a ranked list; fixes land via PR.

**Later, as proposals:** branch-protection checklist, README badges, release
automation — Fixer Upper will suggest them, and build them only when you ask.

## The rules it works by

- **Free only.** No paid services, no paid tiers, nothing that needs a credit
  card to be useful. If it can't be done for free, Fixer Upper says so and
  stops there.
- **PRs, never direct pushes.** No force-pushes, no commits to your default
  branch.
- **No secrets in the repo.** Ever. Workflows read from GitHub's secret store.
- **Verified, not hopeful.** A pipeline counts as set up when its own PR runs
  green — and you get the run to prove it.

## Repo contents

- `SKILL.md` — the skill itself.
- `templates/` — ready-to-adapt GitHub Actions workflows (`node.yml`,
  `python.yml`, `generic.yml`, `codeql.yml`) and a `dependabot.yml`.

## License

MIT — see [LICENSE](LICENSE).
