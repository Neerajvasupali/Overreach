# Overreach — Plan

## Progress

| Phase | Title                                                              | Status       |
|-------|---------------------------------------------------------------------|--------------|
| 0     | Repo scaffold + tooling                                              | planned |
| 1     | Vulnerable + secure lab API with seeded users/resources               | planned |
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

## Phase 1 — Vulnerable + secure lab API with seeded users/resources

### - [ ] Task 1.1

**Goal**: Define the shared Pydantic data models and SQLite schema used by
both lab apps, plus a connection helper that creates tables on a fresh
file-backed or in-memory database.

**Files**:
- `lab/__init__.py` (create, one-line docstring)
- `lab/common/__init__.py` (create, one-line docstring)
- `lab/common/models.py` (create)
- `lab/common/db.py` (create)
- `tests/lab/__init__.py` (create, empty)
- `tests/lab/test_db.py` (create)

**Signatures / data models**:
```python
# lab/common/models.py
from enum import Enum
from pydantic import BaseModel

class Role(str, Enum):
    USER = "user"
    ADMIN = "admin"

class ResourceKind(str, Enum):
    INVOICE = "invoice"
    PROFILE = "profile"
    DOCUMENT = "document"

class User(BaseModel):
    id: int
    username: str
    role: Role
    token: str

class Resource(BaseModel):
    id: int
    kind: ResourceKind
    owner_id: int
    title: str
    content: str
    is_public: bool = False
```
```python
# lab/common/db.py
import sqlite3

def get_connection(path: str = ":memory:") -> sqlite3.Connection: ...
def init_schema(conn: sqlite3.Connection) -> None: ...
```

**Steps**:
1. Create `lab/__init__.py` and `lab/common/__init__.py` with one-line
   docstrings describing the shared lab data layer.
2. In `lab/common/models.py`, define `Role`, `ResourceKind`, `User`, and
   `Resource` exactly as above.
3. In `lab/common/db.py`, implement `get_connection` (opens sqlite3 with
   `check_same_thread=False`, enables foreign keys) and `init_schema`,
   which creates `users(id, username, role, token)` and
   `resources(id, kind, owner_id, title, content, is_public)` tables with
   `id` as primary key and `owner_id` as a foreign key to `users.id`.
4. Add `tests/lab/__init__.py` (empty) so pytest can discover the package.
5. Write `tests/lab/test_db.py` asserting schema creation is idempotent
   and both tables exist.

**Acceptance criteria** (pytest):
```python
# tests/lab/test_db.py
from lab.common.db import get_connection, init_schema

def test_init_schema_creates_users_and_resources_tables():
    conn = get_connection()
    init_schema(conn)
    names = {
        row[0]
        for row in conn.execute(
            "SELECT name FROM sqlite_master WHERE type='table'"
        ).fetchall()
    }
    assert {"users", "resources"} <= names

def test_init_schema_is_idempotent():
    conn = get_connection()
    init_schema(conn)
    init_schema(conn)  # must not raise

def test_resources_owner_id_is_foreign_key_to_users():
    conn = get_connection()
    init_schema(conn)
    fks = conn.execute("PRAGMA foreign_key_list(resources)").fetchall()
    assert any(fk[2] == "users" for fk in fks)
```

**Do NOT**:
- Do not create FastAPI routers, seed data, or auth logic in this task —
  those are Tasks 1.2–1.5.
- Do not add an ORM (SQLAlchemy, etc.); use the standard-library `sqlite3`
  module directly per AGENTS.md's minimal-dependency intent.
- Do not add fields to `User`/`Resource` beyond those listed above.

**Size**: small

### - [ ] Task 1.2

**Goal**: Provide deterministic seed data — 3 users (alice, bob as normal
users; carol as admin) with fixed tokens, and resources (invoices,
profiles, documents) owned by different users, including one public
resource — plus a loader that inserts this data into a schema-initialized
connection.

**Files**:
- `lab/common/seed.py` (create)
- `tests/lab/test_seed.py` (create)

**Signatures / data models**:
```python
# lab/common/seed.py
import sqlite3
from lab.common.models import Resource, User

ALICE_TOKEN: str = "token-alice-6f1c"
BOB_TOKEN: str = "token-bob-9d2a"
CAROL_TOKEN: str = "token-carol-admin-3e7b"

def seed_users() -> list[User]: ...
def seed_resources() -> list[Resource]: ...
def load_seed_data(conn: sqlite3.Connection) -> None: ...
```

**Steps**:
1. In `lab/common/seed.py`, define the three token constants above as
   module-level `str` constants (fixed, not randomly generated, so tests
   are deterministic).
2. Implement `seed_users()` returning exactly three `User` instances:
   `alice` (id=1, role=USER, token=ALICE_TOKEN), `bob` (id=2, role=USER,
   token=BOB_TOKEN), `carol` (id=3, role=ADMIN, token=CAROL_TOKEN).
3. Implement `seed_resources()` returning at least 6 `Resource` instances
   covering all three `ResourceKind` values, owned by a mix of alice and
   bob, including: an invoice owned by alice (id=1), an invoice owned by
   bob (id=2), a profile owned by alice (id=3), a profile owned by bob
   (id=4), a document owned by alice (id=5, `is_public=False`), and one
   explicitly public document owned by bob (id=6, `is_public=True`) that
   any authenticated user may legitimately read.
4. Implement `load_seed_data(conn)`, which calls `init_schema(conn)` (from
   `lab.common.db`) then inserts all `seed_users()` and `seed_resources()`
   rows via parameterized `INSERT` statements, and commits.
5. Write `tests/lab/test_seed.py` verifying row counts, fixed tokens, and
   that the public document round-trips with `is_public=1`.

**Acceptance criteria** (pytest):
```python
# tests/lab/test_seed.py
from lab.common.db import get_connection
from lab.common.seed import CAROL_TOKEN, load_seed_data, seed_users

def test_seed_users_has_two_normal_and_one_admin():
    users = seed_users()
    roles = sorted(u.role.value for u in users)
    assert roles == ["admin", "user", "user"]

def test_load_seed_data_inserts_three_users_and_resources():
    conn = get_connection()
    load_seed_data(conn)
    (count,) = conn.execute("SELECT COUNT(*) FROM users").fetchone()
    assert count == 3
    (count,) = conn.execute("SELECT COUNT(*) FROM resources").fetchone()
    assert count >= 6

def test_carol_token_maps_to_admin_role():
    conn = get_connection()
    load_seed_data(conn)
    row = conn.execute(
        "SELECT role FROM users WHERE token = ?", (CAROL_TOKEN,)
    ).fetchone()
    assert row[0] == "admin"

def test_exactly_one_public_resource_seeded():
    conn = get_connection()
    load_seed_data(conn)
    (count,) = conn.execute(
        "SELECT COUNT(*) FROM resources WHERE is_public = 1"
    ).fetchone()
    assert count == 1
```

**Do NOT**:
- Do not generate tokens randomly or via `secrets`/`uuid` — tokens must be
  fixed string constants so test runs are deterministic.
- Do not implement the FastAPI auth dependency that reads these tokens
  here — that is Task 1.3.
- Do not add a 4th user or additional roles beyond USER/ADMIN.

**Size**: small

### - [ ] Task 1.3

**Goal**: Build a shared FastAPI auth dependency that resolves the
`Authorization: Bearer <token>` header to a seeded `User` via the SQLite
connection, used identically by both the vulnerable and secure apps (the
apps must differ only in authorization logic, not authentication).

**Files**:
- `lab/common/auth.py` (create)
- `tests/lab/test_auth.py` (create)

**Signatures / data models**:
```python
# lab/common/auth.py
import sqlite3
from fastapi import Depends, HTTPException
from lab.common.models import User

def get_db_connection() -> sqlite3.Connection: ...  # FastAPI dependency, yields a seeded connection

def get_user_by_token(conn: sqlite3.Connection, token: str) -> User | None: ...

def get_current_user(
    authorization: str | None = Header(default=None),
    conn: sqlite3.Connection = Depends(get_db_connection),
) -> User: ...  # raises HTTPException(401) if missing/invalid
```

**Steps**:
1. In `lab/common/auth.py`, implement `get_db_connection()` as a FastAPI
   dependency (generator function using `yield`) that opens an in-memory
   `sqlite3.Connection` via `lab.common.db.get_connection`, calls
   `lab.common.seed.load_seed_data(conn)` once, yields it, and closes it on
   teardown. Use `functools.lru_cache`-free module-level caching so the
   same connection is reused for the lifetime of one app process (a single
   shared in-memory DB per app instance, not per-request).
2. Implement `get_user_by_token(conn, token)`: runs a parameterized
   `SELECT` on `users` by `token`, returns a `User` or `None`.
3. Implement `get_current_user(authorization, conn)`: expects the header
   value in the form `"Bearer <token>"`; if the header is missing,
   malformed, or the token does not match a seeded user, raise
   `HTTPException(status_code=401, detail="invalid or missing token")`;
   otherwise return the resolved `User`.
4. Use FastAPI's `Header` import from `fastapi` (add to the imports at the
   top of the file; omitted from the signature block above for brevity).
5. Write `tests/lab/test_auth.py` using a minimal throwaway FastAPI app
   with one route depending on `get_current_user`, exercised via
   `fastapi.testclient.TestClient`.

**Acceptance criteria** (pytest):
```python
# tests/lab/test_auth.py
from fastapi import Depends, FastAPI
from fastapi.testclient import TestClient
from lab.common.auth import get_current_user
from lab.common.seed import ALICE_TOKEN

app = FastAPI()

@app.get("/whoami")
def whoami(user=Depends(get_current_user)):
    return {"username": user.username}

client = TestClient(app)

def test_valid_token_resolves_correct_user():
    resp = client.get("/whoami", headers={"Authorization": f"Bearer {ALICE_TOKEN}"})
    assert resp.status_code == 200
    assert resp.json()["username"] == "alice"

def test_missing_header_returns_401():
    resp = client.get("/whoami")
    assert resp.status_code == 401

def test_bad_token_returns_401():
    resp = client.get("/whoami", headers={"Authorization": "Bearer not-a-real-token"})
    assert resp.status_code == 401

def test_malformed_header_returns_401():
    resp = client.get("/whoami", headers={"Authorization": ALICE_TOKEN})
    assert resp.status_code == 401
```

**Do NOT**:
- Do not implement any resource-ownership or role checks here — this task
  only resolves "who is calling", not "what are they allowed to do".
- Do not use JWTs, sessions, or OAuth flows — the design requires simple
  fixed bearer tokens for deterministic tests.
- Do not create the vulnerable/secure app modules yet — those are Tasks
  1.4–1.6.

**Size**: small

### - [ ] Task 1.4

**Goal**: Build the `secure_app` FastAPI application with correctly
authorized routes for invoices, documents, profiles, and an admin-only
endpoint, establishing the exact route surface the vulnerable app in Task
1.5 must mirror.

**Files**:
- `lab/secure_app/__init__.py` (create, one-line docstring)
- `lab/secure_app/main.py` (create)
- `tests/lab/test_secure_app.py` (create)

**Signatures / data models**:
```python
# lab/secure_app/main.py
from fastapi import FastAPI

app: FastAPI = FastAPI(title="overreach-lab-secure")

@app.get("/invoices/{invoice_id}")
def get_invoice(invoice_id: int, ...): ...

@app.put("/invoices/{invoice_id}")
def update_invoice(invoice_id: int, payload: InvoiceUpdate, ...): ...

@app.get("/documents/{document_id}")
def get_document(document_id: int, ...): ...

@app.delete("/documents/{document_id}")
def delete_document(document_id: int, ...): ...

@app.get("/profiles/{profile_id}")
def get_profile(profile_id: int, ...): ...

@app.get("/admin/users")
def list_users(...): ...
```

**Steps**:
1. Create `lab/secure_app/__init__.py` with a one-line docstring.
2. In `lab/secure_app/main.py`, create the FastAPI `app` and a Pydantic
   `InvoiceUpdate(BaseModel)` with a single `content: str` field for PUT
   bodies.
3. Implement a private helper `_require_owner_or_admin(resource_owner_id,
   user, conn) -> None` that raises `HTTPException(403, "forbidden")`
   unless `user.role == Role.ADMIN` or `user.id == resource_owner_id`.
4. Implement `get_invoice`/`update_invoice`: look up the invoice by id
   (404 if missing), call `_require_owner_or_admin`, then return it (GET)
   or update `content` and return the updated row (PUT).
5. Implement `get_document`: look up by id (404 if missing); allow if
   `resource.is_public` OR `_require_owner_or_admin` passes — i.e. public
   documents are readable by any authenticated user, non-public documents
   require ownership or admin.
6. Implement `delete_document`: look up by id (404 if missing), call
   `_require_owner_or_admin` (deletion is never allowed just because a
   document is public), then delete the row and return `{"deleted": True}`.
7. Implement `get_profile`: look up by id (404 if missing), call
   `_require_owner_or_admin`, return it.
8. Implement `list_users`: raise `HTTPException(403, "forbidden")` unless
   `user.role == Role.ADMIN`; otherwise return all seeded users (omit the
   `token` field from the response).
9. Every route takes `user: User = Depends(get_current_user)` and
   `conn: sqlite3.Connection = Depends(get_db_connection)` from
   `lab.common.auth`.

**Acceptance criteria** (pytest):
```python
# tests/lab/test_secure_app.py
from fastapi.testclient import TestClient
from lab.secure_app.main import app
from lab.common.seed import ALICE_TOKEN, BOB_TOKEN, CAROL_TOKEN

client = TestClient(app)

def _auth(token):
    return {"Authorization": f"Bearer {token}"}

def test_owner_can_get_own_invoice():
    assert client.get("/invoices/1", headers=_auth(ALICE_TOKEN)).status_code == 200

def test_non_owner_cannot_get_others_invoice():
    assert client.get("/invoices/1", headers=_auth(BOB_TOKEN)).status_code == 403

def test_non_owner_cannot_delete_others_document():
    assert client.delete("/documents/5", headers=_auth(BOB_TOKEN)).status_code == 403

def test_public_document_readable_by_non_owner():
    assert client.get("/documents/6", headers=_auth(ALICE_TOKEN)).status_code == 200

def test_non_admin_cannot_list_users():
    assert client.get("/admin/users", headers=_auth(ALICE_TOKEN)).status_code == 403

def test_admin_can_list_users():
    resp = client.get("/admin/users", headers=_auth(CAROL_TOKEN))
    assert resp.status_code == 200
    assert "token" not in resp.json()[0]
```

**Do NOT**:
- Do not create the vulnerable app in this task — that is Task 1.5.
- Do not weaken the public-document rule to also allow public deletion or
  public writes; only GET is public for public documents.
- Do not add routes beyond the six listed above.

**Size**: medium

### - [ ] Task 1.5

**Goal**: Build the `vulnerable_app` FastAPI application mirroring
`secure_app`'s exact route surface, but planting four specific, numbered
authorization bugs (BOLA on GET, BOLA on PUT, BOLA on DELETE, and a
function-level auth bug on the admin endpoint) while correctly handling
the public-document case so it is not a false positive in either app.

**Files**:
- `lab/vulnerable_app/__init__.py` (create, one-line docstring)
- `lab/vulnerable_app/main.py` (create)
- `tests/lab/test_vulnerable_app.py` (create)

**Signatures / data models**: Same route surface as
`lab.secure_app.main` (`get_invoice`, `update_invoice`, `get_document`,
`delete_document`, `get_profile`, `list_users`), same `InvoiceUpdate`
model, same dependencies (`get_current_user`, `get_db_connection`).

**Steps**:
1. Create `lab/vulnerable_app/__init__.py` with a one-line docstring.
2. In `lab/vulnerable_app/main.py`, create `app = FastAPI(title=
   "overreach-lab-vulnerable")` and reuse `InvoiceUpdate` by importing it
   from `lab.secure_app.main` (the model itself is not a vulnerability, so
   it must not be redefined).
3. **VULN-001 (BOLA on GET)**: implement `get_invoice` to look up the
   invoice by id (404 if missing) and return it to *any* authenticated
   user, without checking `owner_id` against `user.id` or role.
4. **VULN-002 (BOLA on PUT)**: implement `update_invoice` to look up the
   invoice by id (404 if missing) and let *any* authenticated user update
   `content`, without an ownership/role check.
5. Implement `get_document` *correctly* (same logic as `secure_app`:
   public documents readable by anyone, private documents require owner
   or admin) — this is the deliberate non-vulnerable control case
   (**VULN-00X: not a bug**) used for false-positive testing, since a
   naive scanner might flag "bob reads alice's public resource" as BOLA.
6. **VULN-003 (BOLA on DELETE)**: implement `delete_document` to look up
   the document by id (404 if missing) and let *any* authenticated user
   delete it, without an ownership/role check.
7. Implement `get_profile` *correctly* (same ownership-or-admin check as
   `secure_app`) — profiles are not part of the planted-vulnerability set,
   to keep exactly one correct-GET control alongside the public-document
   control.
8. **VULN-004 (function-level auth bug)**: implement `list_users` to
   return all seeded users (omitting `token`) to *any* authenticated
   user, without checking `user.role == Role.ADMIN`.
9. Every route takes the same `Depends(get_current_user)` /
   `Depends(get_db_connection)` pair as `secure_app` — authentication
   itself is never the planted bug, only authorization.

**Acceptance criteria** (pytest):
```python
# tests/lab/test_vulnerable_app.py
from fastapi.testclient import TestClient
from lab.vulnerable_app.main import app
from lab.common.seed import ALICE_TOKEN, BOB_TOKEN

client = TestClient(app)

def _auth(token):
    return {"Authorization": f"Bearer {token}"}

def test_vuln_001_bola_get_lets_bob_read_alices_invoice():
    assert client.get("/invoices/1", headers=_auth(BOB_TOKEN)).status_code == 200

def test_vuln_002_bola_put_lets_bob_update_alices_invoice():
    resp = client.put(
        "/invoices/1", json={"content": "hacked"}, headers=_auth(BOB_TOKEN)
    )
    assert resp.status_code == 200

def test_vuln_003_bola_delete_lets_bob_delete_alices_document():
    assert client.delete("/documents/5", headers=_auth(BOB_TOKEN)).status_code == 200

def test_vuln_004_non_admin_can_list_users():
    assert client.get("/admin/users", headers=_auth(ALICE_TOKEN)).status_code == 200

def test_public_document_control_is_not_a_bug_in_either_app():
    assert client.get("/documents/6", headers=_auth(ALICE_TOKEN)).status_code == 200

def test_profile_control_still_enforces_ownership():
    assert client.get("/profiles/3", headers=_auth(BOB_TOKEN)).status_code == 403
```

**Do NOT**:
- Do not plant more than the four numbered vulnerabilities listed above;
  `get_document` and `get_profile` must remain correctly authorized so the
  suite has clean control cases.
- Do not modify `secure_app` in this task.
- Do not write `lab/VULNERABILITIES.md` in this task — that is Task 1.6.

**Size**: medium

### - [ ] Task 1.6

**Goal**: Document every planted vulnerability (and the one deliberate
non-vulnerability control case) in `lab/VULNERABILITIES.md`, with enough
detail that Phase 2's policy file and later phases' tests can reference it
unambiguously, and add a test that keeps the doc in sync with the code.

**Files**:
- `lab/VULNERABILITIES.md` (create)
- `tests/lab/test_vulnerabilities_doc.py` (create)

**Signatures / data models**: None (documentation + a sync-check test).

`lab/VULNERABILITIES.md` must contain one row per item in a Markdown
table with columns: `ID`, `Endpoint`, `Method`, `Bug type`, `Who can
wrongly access what (vulnerable app only)`, `Secure app behavior`. Rows
required, in order:
- `VULN-001` — `/invoices/{invoice_id}` — `GET` — `BOLA` — "any
  authenticated user can read any other user's invoice" — "403 unless
  owner or admin".
- `VULN-002` — `/invoices/{invoice_id}` — `PUT` — `BOLA` — "any
  authenticated user can modify any other user's invoice" — "403 unless
  owner or admin".
- `VULN-003` — `/documents/{document_id}` — `DELETE` — `BOLA` — "any
  authenticated user can delete any other user's document" — "403 unless
  owner or admin".
- `VULN-004` — `/admin/users` — `GET` — "function-level authorization
  (broken function level authorization / BFLA)" — "a non-admin user
  (alice or bob) can list all users, an admin-only endpoint" — "403
  unless role is admin".
- `CONTROL-001` — `/documents/{document_id}` — `GET` — "not a bug (false
  positive control)" — "document id 6 is explicitly `is_public=True`, so
  any authenticated user legitimately reading it is correct in both apps,
  not BOLA" — "200 for any authenticated user; identical in both apps".

**Steps**:
1. Write `lab/VULNERABILITIES.md` with an introductory paragraph stating
   its purpose (ground truth for `lab/vulnerable_app` vs `lab/secure_app`,
   consumed by later Overreach phases and their tests) and the table
   exactly as specified above.
2. Below the table, add a short "Why CONTROL-001 is not a finding"
   paragraph explaining that resource id 6 is a legitimately public
   document and a correct scanner must not report it, distinguishing it
   from VULN-001–003.
3. Write `tests/lab/test_vulnerabilities_doc.py`, which reads the file as
   plain text and asserts each of the five IDs (`VULN-001`..`VULN-004`,
   `CONTROL-001`) appears, and that each `VULN-*` row's endpoint/method
   pair textually matches a route that exists in
   `lab.vulnerable_app.main.app.routes` (compare `route.path` and
   `route.methods`).

**Acceptance criteria** (pytest):
```python
# tests/lab/test_vulnerabilities_doc.py
from lab.vulnerable_app.main import app

def _doc_text(repo_root):
    return (repo_root / "lab" / "VULNERABILITIES.md").read_text()

def test_all_ids_present(repo_root):
    text = _doc_text(repo_root)
    for vuln_id in ("VULN-001", "VULN-002", "VULN-003", "VULN-004", "CONTROL-001"):
        assert vuln_id in text

def test_vuln_001_route_exists_as_get_invoice():
    matches = [
        r for r in app.routes
        if getattr(r, "path", None) == "/invoices/{invoice_id}" and "GET" in r.methods
    ]
    assert matches

def test_vuln_004_route_exists_as_get_admin_users():
    matches = [
        r for r in app.routes
        if getattr(r, "path", None) == "/admin/users" and "GET" in r.methods
    ]
    assert matches
```

**Do NOT**:
- Do not change any behavior in `secure_app` or `vulnerable_app` in this
  task — documentation only.
- Do not add vulnerabilities to the doc that are not actually implemented
  in `lab/vulnerable_app/main.py`, or vice versa.
- Do not fold this content into `AGENTS.md` or `plan.md` — it lives in its
  own `lab/VULNERABILITIES.md` file per the design requirements.

**Size**: small

Phase 1 complete when Tasks 1.1–1.6 are all checked,
`lab/secure_app` blocks every case in `lab/VULNERABILITIES.md` that
`lab/vulnerable_app` allows, and `pytest -q`, `ruff check .`,
`ruff format --check .` pass with zero errors.
