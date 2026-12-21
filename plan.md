# Overreach — Plan

## Progress

| Phase | Title                                                              | Status       |
|-------|---------------------------------------------------------------------|--------------|
| 0     | Repo scaffold + tooling                                              | planned |
| 1     | Vulnerable + secure lab API with seeded users/resources               | not started |
| 2     | Config and policy file schema (users, roles, resources, access)       | not started |
| 3     | OpenAPI ingestion                                                      | not started |
| 4     | Request engine (auth, scope allowlist, rate limiting, safe mode)      | not started |
| 5     | ID substitution test generator                                        | not started |
| 6     | Response normalization and JSON diffing                               | not started |
| 7     | Verdict engine with false-positive reduction                          | not started |
| 8     | Reports (JSON, Markdown, SARIF) with evidence and redacted tokens      | not started |
| 9     | CLI                                                                    | not started |
| 10    | GitHub Actions CI gate                                                 | not started |
| 11    | README, demo and docs                                                  | not started |

## Task Template

Every task in this plan uses the following fields:

- **Checkbox line**: `- [ ] Task X.Y` — an agent flips this to `- [x]` only
  after the task is fully done (tests + lint passing).
- **Goal**: 1-2 sentences describing the outcome of the task.
- **Files**: exact paths to create or modify. No files outside this list.
- **Signatures / data models**: exact function/class signatures and Pydantic
  models the task must produce, including field names and types.
- **Steps**: ordered, concrete implementation instructions.
- **Acceptance criteria**: concrete pytest test names/bodies that must pass.
- **Do NOT**: an explicit list of things out of scope for this task, to
  prevent scope creep.
- **Size**: `small` or `medium` — must fit one session for a cheap model.

## Phase 0 — Repo scaffold + tooling

### - [ ] Task 0.1

**Goal**: Initialize Python packaging metadata (pyproject.toml) and repo
hygiene files so the project can be installed in editable mode and has a
correct `.gitignore`.

**Files**:
- `pyproject.toml` (create)
- `.gitignore` (create)
- `tests/test_packaging.py` (create)

**Signatures / data models**: None (no Python package code yet).

`pyproject.toml` must contain, at minimum:
- `[build-system]` using `hatchling` as backend.
- `[project]` with `name = "overreach"`, `version = "0.1.0"`,
  `requires-python = ">=3.12"`, and `dependencies` including `typer`,
  `httpx`, `pydantic`.
- `[project.optional-dependencies]` with a `dev` extra including `pytest`,
  `ruff`, `fastapi`, `uvicorn`.
- `[project.scripts]` with `overreach = "overreach.cli:app"`.
- `[tool.hatch.build.targets.wheel]` with `packages = ["src/overreach"]`.
- `[tool.ruff]` with `line-length = 100` and `target-version = "py312"`.
- `[tool.pytest.ini_options]` with `testpaths = ["tests"]`.

**Steps**:
1. Create `pyproject.toml` with the sections and fields listed above.
2. Create `.gitignore` covering: `__pycache__/`, `*.pyc`, `.venv/`,
   `.pytest_cache/`, `*.egg-info/`, `dist/`, `build/`, `.ruff_cache/`,
   `*.db`, `.DS_Store`.
3. Create `tests/test_packaging.py` that parses `pyproject.toml` with the
   standard-library `tomllib` and asserts the required fields exist.
4. Do not run `pip install -e .` yet (the `src/overreach` package does not
   exist until Task 0.2); this task only validates the TOML content.

**Acceptance criteria** (pytest):
```python
# tests/test_packaging.py
import tomllib

def _load():
    with open("pyproject.toml", "rb") as f:
        return tomllib.load(f)

def test_project_name_and_version():
    data = _load()
    assert data["project"]["name"] == "overreach"
    assert data["project"]["version"] == "0.1.0"

def test_required_dependencies_present():
    deps = " ".join(_load()["project"]["dependencies"]).lower()
    for pkg in ("typer", "httpx", "pydantic"):
        assert pkg in deps

def test_dev_extra_has_pytest_and_ruff():
    dev = " ".join(_load()["project"]["optional-dependencies"]["dev"]).lower()
    assert "pytest" in dev and "ruff" in dev

def test_console_script_entrypoint():
    assert _load()["project"]["scripts"]["overreach"] == "overreach.cli:app"
```

**Do NOT**:
- Do not create `src/overreach/` or any Python package code in this task.
- Do not add dependencies beyond those listed (no extra libraries "just in
  case").
- Do not configure CI (GitHub Actions) here — that is Phase 10.

**Size**: small

### - [ ] Task 0.2

**Goal**: Create the installable `overreach` package skeleton with empty
modules per AGENTS.md folder structure, and a minimal Typer CLI that
responds to `--version` and `--help`.

**Files**:
- `src/overreach/__init__.py` (create) — exposes `__version__ = "0.1.0"`
- `src/overreach/cli.py` (create)
- `src/overreach/config.py` (create, empty module with docstring only)
- `src/overreach/engine.py` (create, empty module with docstring only)
- `src/overreach/generator.py` (create, empty module with docstring only)
- `src/overreach/diff.py` (create, empty module with docstring only)
- `src/overreach/verdict.py` (create, empty module with docstring only)
- `src/overreach/openapi.py` (create, empty module with docstring only)
- `src/overreach/reports/__init__.py` (create, empty module with docstring)
- `tests/test_cli.py` (create)

**Signatures / data models**:
```python
# src/overreach/cli.py
import typer

app = typer.Typer(name="overreach", help="Authorized API authorization tester.")

def version_callback(value: bool) -> None: ...

@app.callback()
def main(
    version: bool = typer.Option(False, "--version", callback=version_callback, is_eager=True),
) -> None: ...
```

**Steps**:
1. Create `src/overreach/__init__.py` with `__version__ = "0.1.0"`.
2. Create `src/overreach/cli.py` with a Typer `app`, a `main` callback
   taking `--version`, and `version_callback` which prints
   `f"overreach {__version__}"` and raises `typer.Exit()` when `value` is
   True. Import `__version__` from `overreach`.
3. Create the remaining empty modules listed above, each containing only a
   one-line module docstring describing its future purpose (per AGENTS.md
   folder structure) and nothing else.
4. Run `pip install -e ".[dev]"` locally to verify the package installs and
   the `overreach` console script resolves (not asserted by a test, just a
   manual sanity check).
5. Create `tests/test_cli.py` using `typer.testing.CliRunner` to invoke the
   app.

**Acceptance criteria** (pytest):
```python
# tests/test_cli.py
from typer.testing import CliRunner
from overreach.cli import app
from overreach import __version__

runner = CliRunner()

def test_version_flag_prints_version_and_exits_zero():
    result = runner.invoke(app, ["--version"])
    assert result.exit_code == 0
    assert __version__ in result.stdout

def test_help_flag_exits_zero():
    result = runner.invoke(app, ["--help"])
    assert result.exit_code == 0

def test_package_version_matches_pyproject():
    import tomllib
    with open("pyproject.toml", "rb") as f:
        data = tomllib.load(f)
    assert data["project"]["version"] == __version__
```

**Do NOT**:
- Do not implement any real CLI subcommands (`run`, `report`, etc.) here —
  those belong to Phase 9.
- Do not add logic to the empty placeholder modules beyond a docstring.
- Do not create the `lab/` directory here — that is Phase 1.

**Size**: small

### - [ ] Task 0.3

**Goal**: Finalize ruff lint/format configuration and verify the whole
repo passes `ruff check` and `ruff format --check` cleanly.

**Files**:
- `pyproject.toml` (modify — extend `[tool.ruff]` section only)
- `tests/test_lint_clean.py` (create)

**Signatures / data models**: None.

Extend `[tool.ruff]` in `pyproject.toml` to add:
```toml
[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]

[tool.ruff.lint.isort]
known-first-party = ["overreach"]
```

**Steps**:
1. Add the `[tool.ruff.lint]` and `[tool.ruff.lint.isort]` tables shown
   above to `pyproject.toml`, below the existing `[tool.ruff]` table from
   Task 0.1. Do not remove or change `line-length` or `target-version`.
2. Run `ruff check .` and `ruff format --check .` locally; fix any
   violations in files created in Tasks 0.1–0.2 until both commands exit 0.
3. Create `tests/test_lint_clean.py`, which shells out to `ruff` via
   `subprocess.run` and asserts a zero exit code for both `ruff check .`
   and `ruff format --check .` against the repo root.

**Acceptance criteria** (pytest):
```python
# tests/test_lint_clean.py
import subprocess
import sys

def test_ruff_check_passes():
    result = subprocess.run(
        [sys.executable, "-m", "ruff", "check", "."], capture_output=True, text=True
    )
    assert result.returncode == 0, result.stdout + result.stderr

def test_ruff_format_check_passes():
    result = subprocess.run(
        [sys.executable, "-m", "ruff", "format", "--check", "."],
        capture_output=True,
        text=True,
    )
    assert result.returncode == 0, result.stdout + result.stderr
```

**Do NOT**:
- Do not add `mypy`, `black`, `flake8`, or any other linter/formatter —
  ruff is the single tool for both lint and format per AGENTS.md.
- Do not add per-file `# noqa` suppressions to hide real issues; fix the
  code instead.
- Do not touch `[project]` or `[build-system]` tables in this task.

**Size**: small

### - [ ] Task 0.4

**Goal**: Scaffold the remaining top-level folders (`lab/`, `docs/`) with
placeholder READMEs, and add a shared `tests/conftest.py` with a
`repo_root` fixture so later test files can locate repo files reliably.

**Files**:
- `lab/README.md` (create)
- `docs/README.md` (create)
- `tests/conftest.py` (create)
- `tests/test_repo_structure.py` (create)

**Signatures / data models**:
```python
# tests/conftest.py
from pathlib import Path
import pytest

@pytest.fixture(scope="session")
def repo_root() -> Path: ...
```

**Steps**:
1. Create `lab/README.md` with one paragraph stating this folder will hold
   the vulnerable and secure FastAPI lab apps and seed data (Phase 1).
2. Create `docs/README.md` with one paragraph stating this folder will hold
   design docs and the demo walkthrough (Phase 11).
3. Create `tests/conftest.py` defining `repo_root()`, a session-scoped
   fixture returning `Path(__file__).resolve().parent.parent`.
4. Create `tests/test_repo_structure.py` asserting the folders declared in
   AGENTS.md's "Folder Structure" section exist: `src/overreach`, `lab`,
   `tests`, `docs`.

**Acceptance criteria** (pytest):
```python
# tests/test_repo_structure.py
def test_src_overreach_package_exists(repo_root):
    assert (repo_root / "src" / "overreach" / "__init__.py").is_file()

def test_lab_dir_exists(repo_root):
    assert (repo_root / "lab").is_dir()

def test_docs_dir_exists(repo_root):
    assert (repo_root / "docs").is_dir()

def test_tests_dir_exists(repo_root):
    assert (repo_root / "tests").is_dir()
```

**Do NOT**:
- Do not add any FastAPI app code under `lab/` — that is Phase 1.
- Do not add any design content under `docs/` beyond the one-paragraph
  placeholder — that is Phase 11.
- Do not add fixtures unrelated to locating repo paths in `conftest.py`.

**Size**: small

Phase 0 complete when Tasks 0.1–0.4 are all checked and
`pytest -q`, `ruff check .`, and `ruff format --check .` pass with zero
errors.
