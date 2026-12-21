# AGENTS.md — Overreach

## Project Summary

Overreach is an authorized API authorization-testing tool. It detects
IDOR/BOLA (Insecure Direct Object Reference / Broken Object Level
Authorization) vulnerabilities by running the same request as multiple
users, diffing the responses, and checking the observed access against an
explicit expected-access policy file. It ships a Typer CLI, an HTTPX-based
request engine, Pydantic data models, and a FastAPI "lab" (vulnerable +
secure sample APIs) used only for local testing and CI. Overreach must only
ever be pointed at targets explicitly listed in its allowlist.

## Folder Structure

```
src/overreach/        # library + CLI source
  cli.py               # Typer entrypoints
  config.py            # policy/config loading (Pydantic models)
  engine.py            # HTTP request engine (HTTPX), rate limiting, safe mode
  generator.py         # ID-substitution test case generator
  diff.py              # response normalization + JSON diffing
  verdict.py           # verdict engine / false-positive reduction
  reports/             # JSON, Markdown, SARIF report writers
  openapi.py           # OpenAPI spec ingestion
lab/                   # FastAPI lab apps (vulnerable + secure), seed data
tests/                 # pytest suite, mirrors src/overreach/ layout
docs/                  # design docs, demo instructions
plan.md                # phased task plan with checkboxes + progress table
AGENTS.md              # this file
```

Keep each module focused on one responsibility. Do not add new top-level
folders without updating this section.

## Coding Conventions

- Python 3.12. Use type hints on all public functions and class attributes.
- Use Pydantic models for every structured data shape (config, policy,
  requests, responses, findings, reports). Do not pass around raw dicts for
  these.
- Format/lint with `ruff` (`ruff check .` and `ruff format .`). Fix all
  warnings before committing; do not add `# noqa` to silence real issues.
- Keep functions small and single-purpose (prefer < 40 lines). Extract
  helpers rather than nesting deeply.
- Public functions/classes get short docstrings describing intent, not
  behavior that's obvious from the name.
- No bare `except:`. Catch specific exceptions.
- No network calls or side effects at import time.

## Running Tests and Lint

```bash
pip install -e ".[dev]"      # once, or after dependency changes
ruff check .
ruff format --check .
pytest -q
```

All three commands must pass with zero errors before any commit. Add/adjust
tests for every behavior change; tests live under `tests/` and mirror the
module they cover (e.g. `tests/test_engine.py` for `src/overreach/engine.py`).

## Core Rules for AI Agents

- **Small diffs only.** Implement exactly one task from `plan.md` per
  session. Do not bundle unrelated fixes, refactors, or formatting-only
  changes into the same commit.
- **Tests first.** Write or update the pytest acceptance tests for a task
  before/alongside the implementation, not after, and never skip them.
- **Allowlist enforcement is sacred.** Overreach must never send a request
  to a host/path not explicitly present in the active config's target
  allowlist. Any code touching the engine must preserve and test this.
- **Safe mode by default.** Unless a config explicitly enables mutating
  methods, the engine only issues `GET`/`HEAD`/`OPTIONS` requests. Never
  default to allowing `POST`/`PUT`/`PATCH`/`DELETE`.
- **No scope creep.** Only build what the current `plan.md` task describes.
  If you notice unrelated issues, note them in your final report instead of
  fixing them.
- **Long output rule.** When writing or editing large files, do it in
  chunks of roughly 150 lines per tool call — never attempt to write a
  whole large file in one giant call.

## Commit Style

Format: `task X.Y: <short imperative summary>` (e.g.
`task 4.2: add rate limiter to request engine`). Use `docs: <summary>` for
documentation-only changes outside the task plan. One logical change per
commit.

## Mandatory End-of-Task Workflow

After implementing a task, an agent must, in order:

1. Run the full test suite and linter (`pytest -q`, `ruff check .`,
   `ruff format --check .`). If anything fails, fix it before continuing.
2. Tick the task's checkbox in `plan.md` (`- [ ]` → `- [x]`) and update the
   "Progress" table at the top of `plan.md` to reflect the new status.
3. Commit with the message `task X.Y: <summary>`.
4. `git pull --rebase origin main`, then `git push origin main`.
5. Never push failing tests. Never force-push. Never rewrite history
   (no `git commit --amend`, no `git rebase -i` on pushed commits).
6. Stop after completing one task and report what changed.

Do not start a second task in the same session, even if time/budget remain.
