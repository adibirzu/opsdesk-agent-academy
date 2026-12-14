# HANDOFF: opsdesk-agent-academy

Updated: 2026-12-14 from `main` at `c8a8125b7190ebf493d5b477d19b6f3aa334311f`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- Six-part practical AI app workshop: three persona workflows, agent harness, security and observability
- Repo: adibirzu/opsdesk-agent-academy (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-11-12 Merge pull request #1 from adibirzu/dependabot/npm_and_yarn/reference-app/npm_and_yarn-32cc76306f
- Recent history:
  - c8a8125 2026-11-12 Merge pull request #1 from adibirzu/dependabot/npm_and_yarn/reference-app/npm_and_yarn-32cc76306f
  - 8394716 2026-11-02 Lead with OCI Enterprise AI and remove site QR codes and portrait
  - c2c6760 2026-11-01 Add presenter portrait, LinkedIn QR and builder tracing checklist
  - ebca4bc 2026-11-01 Add chapter downloads and visible playback fallback
  - e90ca14 2026-11-01 Preserve latest published branding while integrating demo materials

## Next
1. Review and land or close the 1 open PR(s) listed below.

## Branch and PR
- Base: `main` at `c8a8125b7190ebf493d5b477d19b6f3aa334311f`.
- Open PRs:
  - #2 Bump opentelemetry-api from 1.45.1 to 1.45.2 in /examples/codex-opsdesk in the pip group across 1 directory (`dependabot/pip/examples/codex-opsdesk/pip-5b7683a66b`) https://github.com/adibirzu/opsdesk-agent-academy/pull/2
- Open issues (up to 10):
  - none

## Resume
```sh
git clone https://github.com/adibirzu/opsdesk-agent-academy.git && cd opsdesk-agent-academy
npm install
npm run lint
npm run build
# Python tests: the package needs Python 3.12 or newer (pyproject.toml); use a virtual environment
python3.12 -m venv .venv && . .venv/bin/activate
# the tests import `agent_workshop` from src/ and the optional `oci` dependency
python -m pip install -e ".[live]" pytest
python -m pytest tests
```
- Run pytest on `tests` only: a root-level run also collects `workshops/local-ai-studio/harness/contracts/test_agent.py`, which does `import agent` at import time and can stop the whole run with a collection error.
- Run the app with `npm run dev` or `npm run start`; both start the same server in the foreground (`python3 -B app.py`) and run until interrupted, so use them as alternatives, in a separate terminal from the tests.
- CI workflows: pages.yml.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: see `AGENTS.md`.

## Pointers
- Status owner: unknown.
- Other state files present: `AGENTS.md`.
- Re-check with `python3 -I <path to harness-library>/tools/hl-handoff-audit.py --check --repo <path to this checkout>`.
