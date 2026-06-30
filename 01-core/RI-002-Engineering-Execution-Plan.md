# RI-002 — Engineering Execution Plan
## OBA Reference Implementation (`oba-ri`)

**Document type:** Engineering Execution Plan
**Status:** Active — Engineering Phase
**Assumes:** OBA-005 v1.0-patch1, OBS-001 v1.0, RI-001 v1.0 (all frozen)
**Team:** 2–4 senior Python engineers
**Target:** `oba test-conformance` exits 0 on v1.0.0 release

---

## Section 1 — Engineering Principles

These govern every implementation decision. They are not design goals — they are operating constraints.

1. **Ship the simplest thing that passes conformance, then add convenience.** No convenience APIs, no ergonomic wrappers, no helper utilities until the conformance tests they relate to are green. The spec is the customer.

2. **No feature is done until its conformance test passes.** `status: implemented` in CONFORMANCE.md is not done. `status: tested` is done. A module that has no green conformance test does not appear in a release.

3. **`main` is always releasable.** Every merge to `main` must pass the full CI suite. `dev` is the integration branch where work is assembled. `feat/*` branches are where work happens. Nothing with a red CI check touches `main`.

4. **Parallelism is a first-class design constraint.** The sprint plan is written so two engineers can work simultaneously without blocking each other. Before starting a task, check whether it blocks your partner. If it does, finish it first or hand it off.

5. **Test coverage is a conformance artifact, not a metric.** The 95% coverage floor exists to catch untested paths, not to optimize the number. A conformance test that exercises a single code path counts. A unit test that tests an internal helper to hit a coverage number does not.

6. **Nothing ships without a CONFORMANCE.md entry.** If an OBA-005 or OBS-001 requirement is implemented but not in CONFORMANCE.md, it does not exist. The nightly CI workflow enforces this automatically.

7. **When the spec is silent, do nothing.** If an input combination is not covered by OBA-005 or OBS-001, open a spec clarification issue and implement the stricter interpretation. Never invent behavior.

---

## Section 2 — Repository Bootstrap (Day 0–2)

Complete these steps before any implementation work begins. Both engineers should be present for Day 0.

### GitHub Repository

```
Repository name: oba-ri
Visibility: Public
License: MIT
Initialize with: README.md (minimal), .gitignore (Python template)
Default branch: main
```

Branch strategy:
- `main` — protected; requires 1 review + all CI green; no force push; stale reviews dismissed on new commits
- `dev` — integration; CI required; no review required; merges to `main` via PR only
- `feat/{name}` — work branches; merge to `dev`; short-lived (delete after merge)

### Directory Structure (Day 0 shell commands)

```bash
mkdir -p src/oba/{cli,domain,gate,schema,storage/{git,sql,graph},verify,exchange,hash,migrate,plugin,errors}
mkdir -p tests/{unit/{domain,gate,schema,storage,verify,hash},integration/{adapters},conformance,property,fixtures/{kos/{valid,invalid},brains/{minimal,conformance},sources}}
mkdir -p reference-datasets/{minimal-brain/{_governance,_raw,_index,_extensions,engineering/{entity,claim,relationship}},conformance-brain,invalid-brains/{missing-manifest,hash-mismatch,broken-reference,duplicate-ko-id,missing-required-field,circular-supersession,missing-steward}}
mkdir -p docs .github/workflows

touch src/oba/__init__.py
for d in cli domain gate schema verify exchange hash migrate plugin errors; do
  touch src/oba/$d/__init__.py
done
for d in git sql graph; do
  touch src/oba/storage/$d/__init__.py
done
touch src/oba/storage/__init__.py src/oba/storage/base.py
touch tests/__init__.py tests/unit/__init__.py tests/integration/__init__.py
touch tests/conformance/__init__.py tests/property/__init__.py
touch tests/unit/conftest.py tests/integration/conftest.py
touch tests/conformance/conftest.py tests/property/conftest.py
touch CONFORMANCE.md CHANGELOG.md Makefile .pre-commit-config.yaml
```

### `pyproject.toml`

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "oba-ri"
version = "0.1.0-alpha"
description = "OBA Reference Implementation — canonical executable specification for Organizational Brain Architecture"
requires-python = ">=3.11"
license = {text = "MIT"}
dependencies = [
    "pydantic>=2.0",
    "click>=8.0",
    "ruamel.yaml>=0.18",
    "gitpython>=3.1",
    "structlog>=24.0",
]

[project.optional-dependencies]
sql = ["sqlalchemy>=2.0", "psycopg2-binary"]
graph = ["neo4j>=5.0"]
dev = [
    "pytest>=8.0",
    "pytest-cov>=4.0",
    "hypothesis>=6.0",
    "ruff>=0.4",
    "mypy>=1.0",
    "click[testing]",
    "pre-commit",
]

[project.scripts]
oba = "oba.cli.main:cli"

[tool.hatch.build.targets.wheel]
packages = ["src/oba"]

[tool.ruff]
target-version = "py311"
line-length = 100
select = ["E", "F", "I", "N", "UP", "ANN", "S", "B", "A", "C4", "DTZ", "T20", "PT"]
ignore = ["ANN101", "ANN102"]

[tool.ruff.per-file-ignores]
"tests/**" = ["S101", "ANN"]

[tool.mypy]
strict = true
python_version = "3.11"
exclude = ["tests/"]

[tool.pytest.ini_options]
markers = [
    "requirement: OBA-005 or OBS-001 requirement ID covered by this test",
    "spec: specification document (OBA-005 or OBS-001)",
    "slow: mark test as slow (excluded from default CI run)",
]
testpaths = ["tests"]

[tool.coverage.run]
source = ["src/oba"]
omit = ["src/oba/cli/*"]

[tool.coverage.report]
fail_under = 95
```

### Makefile

```makefile
.PHONY: test-unit test-integration test-conformance test-property lint typecheck build publish-test publish

test-unit:
	pytest tests/unit/ --cov=src/oba --cov-fail-under=95 -q

test-integration:
	pytest tests/integration/ -m "not slow" -q

test-conformance:
	pytest tests/conformance/ -v --tb=short

test-property:
	pytest tests/property/ --hypothesis-seed=0 -q

lint:
	ruff check . && ruff format --check .

typecheck:
	mypy src/

build:
	python -m build

publish-test:
	twine upload --repository testpypi dist/*

publish:
	twine upload dist/*
```

### `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.9.0
    hooks:
      - id: mypy
        args: [--strict]
        additional_dependencies: [pydantic>=2.0, click>=8.0]
  - repo: local
    hooks:
      - id: test-unit
        name: Unit tests
        entry: pytest tests/unit/ -q --no-header
        language: system
        pass_filenames: false
        stages: [pre-push]
```

**Day 1 action**: Publish `0.0.1-alpha` placeholder to PyPI to reserve the `oba-ri` name. Check availability first with `pip index versions oba-ri`.

---

## Section 3 — Module Dependency Graph

Implement bottom-up. A module is not started until all its dependencies are implemented and have passing unit tests.

```
Layer 0 (no internal deps — implement in parallel on Day 1)
├── oba.errors              exception hierarchy, exit codes
├── oba.domain.ko_id        KoId value object, slug generation
└── oba.hash.ko_hash        SHA-256 canonical hash

Layer 1 (depends on Layer 0 only)
├── oba.domain.ko           KnowledgeObject + 5 subtypes
├── oba.domain.brain        Brain, BrainManifest
├── oba.domain.governance   AuthorityRegistry, DomainRegistry, AgentRegistry
├── oba.domain.source       RawSource, SourceRef
└── oba.domain.batch        PipelineBatch, BatchId

Layer 2 (depends on Layer 1)
├── oba.schema.ko_schema    Pydantic models for all 5 KO types
├── oba.schema.manifest     Pydantic models for all manifest files
└── oba.schema.validators   cross-field validators, KoValue enforcement

Layer 3 (depends on Layers 1+2)
├── oba.storage.base        StorageAdapter ABC
└── oba.gate.context        WriteGateContext dependency bundle

Layer 4 (depends on Layer 3 — implement in parallel)
├── oba.storage.git.*       Git/filesystem adapter
└── oba.gate.step{1-7}.*   Write Gate steps (each independent of each other)

Layer 5 (depends on Layer 4)
├── oba.gate.__init__       WriteGate orchestrator
├── oba.verify.engine       VerificationEngine + all 20 checks
└── oba.exchange.*          exporter, importer

Layer 6 (depends on Layer 5 — all CLI is here)
└── oba.cli.*               all Click commands
```

**Dependency table:**

| Module | Direct internal deps | Implement in sprint |
|--------|---------------------|-------------------|
| `oba.errors` | none | 1 |
| `oba.domain.ko_id` | `oba.errors` | 1 |
| `oba.hash.ko_hash` | `oba.errors` | 1 |
| `oba.domain.ko` | `oba.errors`, `oba.domain.ko_id` | 1 |
| `oba.domain.brain` | `oba.domain.ko_id`, `oba.errors` | 1 |
| `oba.domain.governance` | `oba.errors` | 1 |
| `oba.schema.ko_schema` | `oba.domain.ko` | 2 |
| `oba.schema.manifest` | `oba.domain.brain`, `oba.domain.governance` | 2 |
| `oba.schema.validators` | `oba.schema.ko_schema` | 2 |
| `oba.storage.base` | `oba.domain.*`, `oba.schema.*` | 2 |
| `oba.gate.context` | `oba.storage.base`, `oba.domain.governance` | 2 |
| `oba.gate.step{1-7}` | `oba.gate.context`, `oba.hash.ko_hash` | 2 |
| `oba.storage.git` | `oba.storage.base` | 3 |
| `oba.gate.__init__` | all `gate.step*` | 3 |
| `oba.verify.engine` | `oba.storage.base`, `oba.hash.ko_hash` | 4 |
| `oba.exchange.*` | `oba.storage.base`, `oba.verify.engine` | 4 |
| `oba.storage.sql` | `oba.storage.base` | 4 |
| `oba.cli.*` | everything above | 3–5 (per command) |
| `oba.migrate.*` | `oba.storage.base`, `oba.verify.engine` | 6 |
| `oba.plugin.*` | `oba.errors` | 6 |

---

## Section 4 — Sprint Plan

Six 2-week sprints. Engineer A and Engineer B tracks are independent unless noted. Cross-track reviews happen on Day 3 and Day 9 of each sprint.

---

### Sprint 1 (Week 1–2): Foundation

**Goal:** Repository live, Layer 0–1 implemented and unit-tested, CI green, PyPI name reserved.

| Track | Engineer A | Engineer B |
|-------|-----------|-----------|
| Day 1–2 | `oba.errors`, `oba.domain.ko_id`, `oba.hash.ko_hash` | Repo setup, branch protection, CI skeleton, Makefile, pre-commit |
| Day 3 | Cross-review. A reviews B's CI; B reviews A's domain modules | |
| Day 4–7 | `oba.domain.ko` (all 5 KO subtypes), `oba.domain.brain` | `tests/unit/domain/`, `tests/unit/hash/`, fixture scaffolding for `tests/fixtures/kos/` |
| Day 8–9 | `oba.domain.governance`, `oba.domain.source`, `oba.domain.batch` | CI fully wired: lint + typecheck + test-unit jobs running |
| Day 10 | Cross-review. Fix CI failures. Cut v0.1.0-alpha. | |

**Tests that must be green by Sprint 1 end:**
- `tests/unit/domain/` — all Layer 0–1 modules
- `tests/unit/hash/` — SHA-256 round-trip with checked-in test vector
- `make lint` exits 0
- `make typecheck` exits 0

**CONFORMANCE.md additions:** R1–R10 (KO required fields, ko_type enumeration, ko_id format)

**DoD:**
- [ ] `pip install -e ".[dev]"` succeeds from clean venv
- [ ] `make test-unit` exits 0 with ≥95% coverage on implemented modules
- [ ] `make lint` exits 0
- [ ] `make typecheck` exits 0
- [ ] All Layer 0–1 modules have full `mypy --strict` coverage
- [ ] CONFORMANCE.md exists; R1–R10 at `status: implemented`
- [ ] v0.1.0-alpha published to PyPI (name reserved)
- [ ] GitHub repo has branch protection configured on `main`

---

### Sprint 2 (Week 3–4): Schema + Write Gate

**Goal:** Write Gate fully implemented, all 7 steps unit-tested against a mock adapter.

| Track | Engineer A | Engineer B |
|-------|-----------|-----------|
| Day 1–3 | `oba.schema.ko_schema`, `oba.schema.manifest`, `oba.schema.validators` | `oba.storage.base` (StorageAdapter ABC), `oba.gate.context` |
| Day 3 | Cross-review. A reviews base/context; B reviews schema models | |
| Day 4–7 | `oba.gate.step1_intent`, `step2_dedup`, `step3_conflict`, `step4_action` | `oba.gate.step5_schema`, `step6_relationship`, `step7_commit` |
| Day 8–9 | `oba.gate.__init__` (orchestrator), Hypothesis determinism test | `tests/fixtures/kos/valid/` and `tests/fixtures/kos/invalid/` (one fixture per validation failure mode) |
| Day 10 | Cross-review. All gate steps green. Cut v0.2.0-alpha. | |

**Tests that must be green by Sprint 2 end:**
- `tests/unit/gate/test_step{1..7}.py` — every step with mock adapter
- Write Gate rejects every KO in `tests/fixtures/kos/invalid/`
- Write Gate passes every KO in `tests/fixtures/kos/valid/`
- Hypothesis: gate determinism (1,000 examples)

**CONFORMANCE.md additions:** R11–R60 (Write Gate steps R20–R35, schema validation R36–R60)

**DoD:**
- [ ] All 7 Write Gate step modules exist with mypy --strict passing
- [ ] Write Gate rejects all invalid/ fixtures with correct error codes
- [ ] Write Gate accepts all valid/ fixtures
- [ ] Hypothesis determinism test passes with `--hypothesis-seed=0`
- [ ] CONFORMANCE.md: R11–R60 at `status: tested`
- [ ] v0.2.0-alpha tagged and installable

---

### Sprint 3 (Week 5–6): Git Adapter + Core CLI

**Goal:** Full Brain lifecycle on Git adapter. `oba brain init` and `oba ko create/get` working end-to-end.

| Track | Engineer A | Engineer B |
|-------|-----------|-----------|
| Day 1–5 | `oba.storage.git`: write_ko, read_ko, find_by_slug, find_claims_by_predicate, sequence counter (fcntl.flock), write lock, index management | `oba.cli.brain` (`init`, `status`), `oba.cli.ko` (`create`, `get`, `list`, `history`), `oba.cli.gate` (`run` dry-run) |
| Day 5 | Integration sync: wire CLI commands to git adapter | |
| Day 6–9 | `tests/integration/adapters/test_contract.py` — StorageAdapter contract tests (parametrized; Git adapter only for now), `tests/integration/test_brain_lifecycle.py` | `reference-datasets/minimal-brain/` (all OBS files, verify-deep compliant) |
| Day 10 | Cross-review. End-to-end smoke test. Cut v0.3.0-alpha. | |

**Tests that must be green by Sprint 3 end:**
- `tests/integration/adapters/test_contract.py[git]` — all contract tests
- `tests/integration/test_brain_lifecycle.py` — init → create → get → list → history
- `oba brain verify --level=fast` exits 0 on minimal-brain

**CONFORMANCE.md additions:** OBS-001 Sections 1–6 (directory structure, KO file format, naming, `_obs` block, mandatory root files, relationship storage)

**DoD:**
- [ ] `oba brain init --path /tmp/test-brain` creates fully OBS-001 compliant tree
- [ ] `oba ko create` submits through Write Gate and commits; prints committed ko_id
- [ ] `oba ko get {ko_id}` returns correct KO content; strips `_obs` by default
- [ ] `oba brain verify --level=fast` exits 0 on initialized Brain
- [ ] StorageAdapter contract tests pass for Git adapter (all methods)
- [ ] CONFORMANCE.md: OBS-001 Sections 1–6 at `status: tested`
- [ ] v0.3.0-alpha tagged

---

### Sprint 4 (Week 7–8): Verify + Export/Import + SQL Adapter

**Goal:** Full integrity verification at all three levels, export/import round-trip working, SQL adapter conforming.

| Track | Engineer A | Engineer B |
|-------|-----------|-----------|
| Day 1–5 | `oba.verify.engine` + all 20 checks (fast/full/deep). `oba.cli.brain verify`. `reference-datasets/invalid-brains/` (one per violation type). | `oba.exchange.exporter`, `oba.exchange.importer`. `oba.cli.brain export/import`. |
| Day 5 | Integration sync: wire verify into export (post-import verify) | |
| Day 6–9 | `oba.storage.sql`: write_ko, read_ko, find_by_slug, sequence counter (SELECT FOR UPDATE), all contract tests. `tests/integration/test_export_import.py`. | `tests/conformance/test_obs001.py` — OBS-001 Sections 7–14. `reference-datasets/conformance-brain/` (all 5 KO types, all valid statuses, cross-domain relationships). |
| Day 10 | Cross-review. Export-from-git import-to-sql smoke test. Cut v0.4.0-beta. | |

**Tests that must be green by Sprint 4 end:**
- `tests/unit/verify/` — each of 20 checks has passing + failing fixture
- `tests/integration/test_export_import.py` — export git → import sql → export sql; compare all content hashes
- `tests/integration/adapters/test_contract.py[sql]` — SQL adapter contract tests
- `tests/conformance/test_obs001.py` — Sections 7–14

**CONFORMANCE.md additions:** OBS-001 Sections 7–14 (versioning, identifiers, metadata conventions, attachments, import/export, backup layout, federation readiness)

**DoD:**
- [ ] `oba brain verify --level=deep` exits 0 on conformance-brain
- [ ] Every invalid-brain fixture causes `verify` to exit 2 with the correct violation type in the report
- [ ] Export → import round-trip: all KO `content_hash` values identical before and after
- [ ] SQL adapter passes all StorageAdapter contract tests
- [ ] CONFORMANCE.md: OBS-001 Sections 7–14 at `status: tested`
- [ ] v0.4.0-beta tagged

---

### Sprint 5 (Week 9–10): Governance + Full Conformance Suite

**Goal:** All `oba gov` commands working. `oba test-conformance` exits 0.

| Track | Engineer A | Engineer B |
|-------|-----------|-----------|
| Day 1–4 | `oba.cli.governance`: `gov domain`, `gov authority`, `gov agent`, `gov steward`, `gov health-check` (all 8 metrics). `oba.cli.pipeline`: `gate batch`. | `tests/conformance/test_oba005.py` — R61–R161. This is the primary deliverable for Sprint 5. Write in blocks of 20 requirements per day. |
| Day 4 | Integration sync: gov health-check runs against conformance-brain | |
| Day 5–8 | `oba test-conformance` command (`oba.cli.main` group entry, runs pytest programmatically, produces conformance-report.yaml). Fix any failures uncovered by R61–R161 tests. | Continue R61–R161. Add pytest plugin for `--requirement-report` flag. Update conformance-brain to exercise R61–R161 scenarios. |
| Day 9–10 | Joint: run `oba test-conformance` to zero failures. Fix whatever breaks. | |

**Tests that must be green by Sprint 5 end:**
- `oba test-conformance` exits 0
- `make test-conformance` exits 0 in CI
- `oba gov health-check` produces all 8 metrics on conformance-brain

**CONFORMANCE.md additions:** R61–R161 all at `status: tested`; OBS-001 Sections 15–20 at `status: tested`

**DoD:**
- [ ] `oba test-conformance` exits 0
- [ ] `make test-conformance` exits 0 in CI on all Python matrix versions
- [ ] CONFORMANCE.md: all 161 OBA-005 requirements at `status: tested`
- [ ] CONFORMANCE.md: all OBS-001 section requirements at `status: tested`
- [ ] Zero entries with `status: implemented` remain (all promoted to `tested`)
- [ ] `oba gov health-check` outputs all 8 metrics correctly
- [ ] v0.5.0-beta tagged

---

### Sprint 6 (Week 11–12): Migration + Extensions + v1.0.0

**Goal:** Migration engine working. Plugin loading working. v1.0.0 shipped to PyPI.

| Track | Engineer A | Engineer B |
|-------|-----------|-----------|
| Day 1–4 | `oba.migrate.engine`, identity migration (OBS 1.0 → 1.0), `oba.cli.brain migrate`. `oba.plugin.loader`, `oba.plugin.sandbox`, test extension. | Release engineering: `CHANGELOG.md` complete, `CONFORMANCE.md` audit (all requirements tested, ri_version = 1.0.0), `docs/cli-reference.md`, `docs/adapter-guide.md`. |
| Day 5 | Integration sync: migration idempotency Hypothesis test | |
| Day 6–8 | `tests/integration/test_migration.py`. Fix any issues. Finalize `reference-datasets/minimal-brain/`. | `README.md` quickstart end-to-end test (clean venv → install → brain init → ko create → verify → oba test-conformance). GitHub Actions `release.yml` wired. |
| Day 9–10 | Joint: full release sequence. Smoke test from PyPI install. | |

**Tests that must be green by Sprint 6 end:**
- `tests/integration/test_migration.py` — identity migration round-trip
- Hypothesis: migration is idempotent
- All four test layers in CI: unit, integration, conformance, property

**DoD:**
- [ ] `oba brain migrate` runs identity migration without error
- [ ] Migration idempotency: Hypothesis passes 500 examples
- [ ] A test plugin loads without breaking any conformance tests
- [ ] All four test layers green in CI on Python 3.11 and 3.12
- [ ] `CHANGELOG.md` complete for v1.0.0
- [ ] `README.md` quickstart works end-to-end from `pip install oba-ri`
- [ ] `docs/cli-reference.md` covers every command
- [ ] `docs/adapter-guide.md` covers StorageAdapter interface
- [ ] v1.0.0 tagged, published to PyPI
- [ ] GitHub Release created with CHANGELOG section and `conformance-report.yaml` attached
- [ ] `oba test-conformance` exits 0 when run against the published PyPI package (not dev install)

---

## Section 5 — Parallelizable Work

The following table shows work items that can run simultaneously. Use it to avoid blocking.

| Work item | Unblocks after | Can run in parallel with |
|-----------|---------------|-------------------------|
| CI/CD setup | Day 0 (repo created) | All Layer 0 implementation |
| `oba.storage.git` | `oba.storage.base` (Layer 3) | `oba.gate.step{1-7}` (also Layer 4) |
| `oba.storage.sql` | `oba.storage.base` (Layer 3) | `oba.storage.git`, gate steps |
| Gate steps 1–4 | `oba.gate.context` | Gate steps 5–7 (independent of each other) |
| Gate steps 5–7 | `oba.gate.context` | Gate steps 1–4 |
| `oba.cli.brain init/status` | `oba.storage.git` | `oba.cli.ko` |
| `oba.cli.ko create/get` | `oba.gate.__init__`, `oba.storage.git` | `oba.cli.brain verify` |
| `tests/conformance/test_oba005.py` (R1–R60) | `oba.gate.__init__` + `oba.storage.git` | `tests/conformance/test_obs001.py` |
| `tests/conformance/test_oba005.py` (R61–R161) | R1–R60 green | `oba.cli.governance` implementation |
| Reference datasets | `oba.storage.git` | Documentation writing |
| Documentation | `oba.cli.*` interface defined | Reference dataset construction |
| `oba.migrate.*` | `oba.verify.engine` | `oba.plugin.*` |
| Release engineering | v0.5.0-beta tagged | `oba.migrate.*` implementation |

**Critical path:** `errors` → `domain.ko_id` → `domain.ko` → `schema.ko_schema` → `gate.context` → `gate.step{1-7}` → `gate.__init__` → `storage.git` → `brain init/ko create` → `verify` → `test-conformance`. Everything else is parallel to this chain.

---

## Section 6 — CI/CD Pipeline

### `.github/workflows/ci.yml`

```yaml
name: CI
on:
  pull_request:
    branches: [main, dev]
  push:
    branches: [dev]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.11"}
      - run: pip install ruff
      - run: ruff check . && ruff format --check .

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.11"}
      - run: pip install -e ".[dev]"
      - run: mypy src/

  test-unit:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "${{ matrix.python-version }}"}
      - run: pip install -e ".[dev]"
      - run: pytest tests/unit/ --cov=src/oba --cov-fail-under=95 -q

  test-integration:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: oba_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "${{ matrix.python-version }}"}
      - run: pip install -e ".[dev,sql]"
      - run: pytest tests/integration/ -m "not slow" -q
        env:
          OBA_TEST_PG_URL: "postgresql://postgres:test@localhost/oba_test"

  test-conformance:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "${{ matrix.python-version }}"}
      - run: pip install -e ".[dev]"
      - run: pytest tests/conformance/ -v --tb=short

  test-property:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.11"}
      - run: pip install -e ".[dev]"
      - run: pytest tests/property/ --hypothesis-seed=0 -q
```

### `.github/workflows/release.yml`

```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.11"}
      - run: pip install build
      - run: python -m build
      - uses: actions/upload-artifact@v4
        with: {name: dist, path: dist/}

  test-pypi:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: {name: dist, path: dist/}
      - uses: pypa/gh-action-pypi-publish@release/v1
        with:
          repository-url: https://test.pypi.org/legacy/
          password: ${{ secrets.TEST_PYPI_TOKEN }}
      - run: |
          pip install --index-url https://test.pypi.org/simple/ oba-ri
          oba --version
          oba brain init --path /tmp/smoke-brain
          oba brain verify --path /tmp/smoke-brain --level=fast

  pypi:
    needs: test-pypi
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: {name: dist, path: dist/}
      - uses: pypa/gh-action-pypi-publish@release/v1
        with:
          password: ${{ secrets.PYPI_TOKEN }}

  github-release:
    needs: pypi
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Extract CHANGELOG section
        run: |
          VERSION=${GITHUB_REF_NAME#v}
          sed -n "/^## \[$VERSION\]/,/^## \[/p" CHANGELOG.md | head -n -1 > release-notes.md
      - uses: softprops/action-gh-release@v2
        with:
          body_path: release-notes.md
          files: dist/*
```

### `.github/workflows/conformance-nightly.yml`

```yaml
name: Conformance Nightly
on:
  schedule:
    - cron: "0 0 * * *"

jobs:
  conformance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.11"}
      - run: pip install -e ".[dev]"
      - id: conformance
        run: |
          pytest tests/conformance/ -v --tb=short \
            --requirement-report=conformance-report.yaml
          echo "exit_code=$?" >> $GITHUB_OUTPUT
        continue-on-error: true
      - name: Open issue on regression
        if: steps.conformance.outputs.exit_code != '0'
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `Conformance regression — ${new Date().toISOString().split('T')[0]}`,
              body: 'Nightly conformance run failed. See workflow run for details.',
              labels: ['conformance', 'regression']
            })
```

---

## Section 7 — Coding Standards

### Style and Formatting

`ruff` for all linting and formatting. Config in `pyproject.toml` (shown in Section 2). No exceptions. All PRs must pass `make lint` before review.

`mypy --strict` on `src/` only. Tests are excluded from type checking (fixtures require flexibility). No `Any` except in adapter internals where it is unavoidable — every `Any` usage must have a `# type: ignore[assignment]  # reason: ...` comment explaining why.

### Docstrings

Public functions: Google-style docstrings. Single summary sentence. `Args:` and `Returns:` sections only when the signature is non-obvious.

```python
def compute_hash(ko_dict: dict[str, object]) -> str:
    """Compute SHA-256 of a KO's canonical form, excluding the content_hash field.

    Args:
        ko_dict: KO fields as a plain dict. The _obs.content_hash key is excluded
            before hashing to avoid circularity.

    Returns:
        Hash string in the form 'sha256:{hex_digest}'.
    """
```

### Spec Traceability

Every Write Gate step module: module-level docstring citing requirements.

```python
"""Step 2: Deduplication Search.

Implements OBA-005 R20–R27 (entity slug deduplication, alias resolution,
claim predicate deduplication) and OBS-001 Section 5 (slug generation rules).
"""
```

Every conformance test: `@pytest.mark.requirement` and `@pytest.mark.spec`.

```python
@pytest.mark.spec("OBA-005")
@pytest.mark.requirement("R81")
def test_r81_write_serialization(conformance_brain: Brain) -> None:
    """R81: Within a single Brain, OBA provides write serialization."""
```

### Comments

No comments explaining what the code does. Only WHY:

```python
# OBA-005 R81: lock must be acquired before Step 2, not Step 1.
# Intent classification (Step 1) is read-only and does not require serialization.
with adapter.acquire_write_lock(timeout_seconds=30.0):
    ...
```

### Immutability

All domain objects: `frozen=True` Pydantic models or `@dataclass(frozen=True)`. No mutation after construction. Adapter methods: `write_*` / `update_*` for writes; `read_*` / `find_*` / `list_*` / `get_*` for reads. Never mix.

---

## Section 8 — Testing Strategy

### Test File Naming

`tests/{layer}/{module}/test_{component}.py`

Examples:
- `tests/unit/gate/test_step2_dedup.py`
- `tests/unit/hash/test_ko_hash.py`
- `tests/integration/adapters/test_contract.py`
- `tests/conformance/test_oba005.py`
- `tests/property/test_gate_invariants.py`

### Fixture Strategy

All fixtures checked in to `tests/fixtures/`. Never generated at test time.

```
tests/fixtures/
├── kos/
│   ├── valid/
│   │   ├── entity_active.ko.yaml
│   │   ├── entity_superseded.ko.yaml
│   │   ├── claim_active.ko.yaml
│   │   ├── claim_disputed.ko.yaml
│   │   ├── relationship_active.ko.yaml
│   │   ├── evidence_active.ko.yaml
│   │   └── inference_active.ko.yaml
│   └── invalid/
│       ├── missing_ko_type.ko.yaml
│       ├── invalid_confidence_over_1.ko.yaml
│       ├── invalid_confidence_string.ko.yaml
│       ├── missing_required_field_owner.ko.yaml
│       ├── ko_value_is_object.ko.yaml       # rejects JSON object KoValue
│       ├── ko_value_is_array.ko.yaml
│       ├── valid_to_before_valid_from.ko.yaml
│       └── unknown_classification.ko.yaml
└── brains/
    ├── minimal/                              # built in Sprint 3
    └── conformance/                          # built in Sprint 4
```

One `conftest.py` per test layer. The integration `conftest.py` provides the `adapter` fixture parametrized over `["git", "sql"]`. The conformance `conftest.py` provides `conformance_brain` — a Brain instance backed by the `reference-datasets/conformance-brain/` snapshot.

### Unit Test Structure (Write Gate steps)

```python
# tests/unit/gate/test_step2_dedup.py
import pytest
from unittest.mock import MagicMock
from oba.gate.step2_dedup import run_step2
from oba.gate.context import WriteGateContext

@pytest.mark.requirement("R20")
class TestStep2DedupEntitySlug:
    def test_new_entity_slug_passes(self, mock_context, valid_entity_ko): ...
    def test_existing_entity_slug_flagged_as_duplicate(self, mock_context, existing_entity): ...
    def test_alias_match_detected(self, mock_context, aliased_entity): ...
    def test_cross_domain_slug_collision_detected(self, mock_context): ...

@pytest.mark.requirement("R25")
class TestStep2DedupClaimPredicate:
    def test_new_claim_passes(self, mock_context, valid_claim_ko): ...
    def test_duplicate_predicate_subject_pair_detected(self, mock_context): ...
```

### Integration Test Structure (StorageAdapter contract)

```python
# tests/integration/adapters/test_contract.py
import pytest
from oba.storage.base import StorageAdapter

@pytest.fixture(params=["git", "sql"])
def adapter(request, tmp_path, pg_url):
    if request.param == "git":
        from oba.storage.git.adapter import GitStorageAdapter
        return GitStorageAdapter(tmp_path / "brain")
    else:
        from oba.storage.sql.adapter import SqlStorageAdapter
        return SqlStorageAdapter(pg_url)

class TestStorageAdapterContract:
    """Every method in StorageAdapter ABC. Same tests, both adapters."""

    def test_write_and_read_ko_roundtrip(self, adapter: StorageAdapter, valid_entity_ko): ...
    def test_sequence_counter_monotonic(self, adapter: StorageAdapter): ...
    def test_write_lock_exclusive(self, adapter: StorageAdapter): ...
    def test_find_by_slug_returns_match(self, adapter: StorageAdapter): ...
    def test_ko_exists_true_after_write(self, adapter: StorageAdapter): ...
    # ... one test per StorageAdapter method
```

### Property Tests

```python
# tests/property/test_gate_invariants.py
from hypothesis import given, settings
from hypothesis import strategies as st

@given(st.from_type(ValidEntityKO))
@settings(max_examples=1000)
def test_gate_determinism(ko: ValidEntityKO) -> None:
    """OBA-005 R81 corollary: gate output is deterministic for fixed input + Brain state."""
    brain = fresh_brain()
    result1 = write_gate.run(ko, make_context(brain))
    result2 = write_gate.run(ko, make_context(brain))
    assert result1 == result2

@given(st.from_type(AnyKO))
def test_hash_round_trip(ko: AnyKO) -> None:
    """OBS-001 Section 10: content_hash survives YAML serialization round-trip."""
    original_hash = compute_hash(ko.model_dump())
    serialized = yaml_dump(ko)
    restored = yaml_load(serialized)
    assert compute_hash(restored) == original_hash

@given(st.from_type(ValidKO))
def test_committed_ko_no_action_on_resubmit(ko: ValidKO) -> None:
    """Write Gate step 1: committed unchanged KO returns NO_ACTION."""
    brain = fresh_brain()
    write_gate.run(ko, make_context(brain))
    result = write_gate.run(ko, make_context(brain))
    assert result.action == Action.NO_ACTION
```

### `oba test-conformance` Implementation

The command is implemented in `oba.cli.main` and runs pytest programmatically:

```python
@cli.command("test-conformance")
@click.option("--report", default="conformance-report.yaml", help="Output report path")
@click.option("--brain", envvar="OBA_BRAIN_PATH", default=None)
def test_conformance(report: str, brain: str | None) -> None:
    """Run the full OBA and OBS conformance test suite and produce a report."""
    import pytest
    exit_code = pytest.main([
        "tests/conformance/",
        "-v", "--tb=short",
        f"--requirement-report={report}",
    ])
    sys.exit(exit_code)
```

---

## Section 9 — `CONFORMANCE.md` Strategy

`CONFORMANCE.md` is a YAML-frontmatter file that doubles as a Markdown table. The YAML frontmatter is machine-readable; the Markdown table is auto-generated from it.

```yaml
---
oba_version: "1.0-patch1"
obs_version: "1.0"
ri_version: "0.1.0-alpha"
last_updated: "2026-06-25"
requirements:
  - id: "R1"
    spec: "OBA-005"
    description: "All KOs MUST have a ko_type field set to one of the 5 valid types."
    status: "tested"
    test_file: "tests/conformance/test_oba005.py::test_r1_ko_type_required"
    notes: ""
  - id: "R81"
    spec: "OBA-005"
    description: "Write serialization: every committed write visible before next gate Step 2."
    status: "tested"
    test_file: "tests/conformance/test_oba005.py::test_r81_write_serialization"
    notes: "Tested via sequential write pair; concurrent simulation in property tests."
  - id: "OBS-S3"
    spec: "OBS-001"
    description: "Section 3: Canonical directory structure with all invariants."
    status: "tested"
    test_file: "tests/conformance/test_obs001.py::test_section3_directory_structure"
    notes: ""
---

# OBA Reference Implementation — Conformance Report

| ID | Spec | Status | Test |
|----|------|--------|------|
| R1 | OBA-005 | ✓ tested | test_r1_ko_type_required |
| R81 | OBA-005 | ✓ tested | test_r81_write_serialization |
```

**Lifecycle of a requirement entry:**

1. When module implementation begins: add entry with `status: implemented`, `test_file: ""`
2. When conformance test is written and passing: update to `status: tested`, add `test_file`
3. Before any release: zero entries with `status: implemented` allowed

**Enforcement in CI:**

The nightly conformance workflow checks for `status: implemented` entries with no corresponding passing test. Any such entry opens a GitHub issue labeled `conformance-gap`.

The release workflow blocks tagging if any requirement is not `status: tested`.

---

## Section 10 — CLI Implementation Order

Each command follows this pattern before it is considered done:
1. Write the Click command with `--help` text
2. Write the domain function it calls (non-CLI module)
3. Write the unit test for the domain function
4. Write the integration test using `CliRunner`
5. Update `CONFORMANCE.md`
6. Update `docs/cli-reference.md`

**Week 5–6 (Sprint 3):**
- `oba brain init` — creates OBS directory tree from templates
- `oba brain status` — reads manifest, counts KOs by type and domain
- `oba ko create --brain PATH --file KO.yaml` — gate submission
- `oba ko get --brain PATH KO_ID` — returns YAML (strips `_obs` by default)
- `oba gate run --brain PATH --file KO.yaml` — dry-run, prints result without committing

**Week 7–8 (Sprint 4):**
- `oba brain verify --brain PATH --level fast|full|deep` — integrity check
- `oba ko list --brain PATH [--domain D] [--type T] [--status S]`
- `oba ko history --brain PATH KO_ID` — supersession chain
- `oba brain export --brain PATH --output FILE [--domain D]`
- `oba brain import --brain PATH --source FILE [--dry-run]`

**Week 9–10 (Sprint 5):**
- `oba gov domain add|list|remove`
- `oba gov authority add|list|remove`
- `oba gov agent register|list|deactivate`
- `oba gov steward set|get`
- `oba gov health-check` — computes and logs all 8 OBA health metrics
- `oba gate batch --brain PATH --batch-file FILE`
- `oba test-conformance [--report FILE]`

**Week 11–12 (Sprint 6):**
- `oba brain migrate --brain PATH --from-obs FROM --to-obs TO`

---

## Section 11 — Reference Dataset Strategy

Reference datasets are test fixtures AND documentation. They ship with the package and are the OBA equivalent of the Python test suite.

**`reference-datasets/minimal-brain/`** — smallest valid OBS Brain. Built in Sprint 3.
- 1 domain: `engineering`
- KOs: 1 Entity, 1 Claim, 1 Relationship (Entity → Claim relationship)
- All governance files: `brain.manifest.yaml`, `authority-registry.yaml`, `domain-registry.yaml`, `agent-registry.yaml`, `oba-manifest.md`, `health-log.md`, `stewards/engineering.steward.yaml`
- `brain verify --level=deep` must pass
- Used as: base fixture for all integration tests; README quickstart reference

**`reference-datasets/conformance-brain/`** — conformance reference. Built in Sprint 4.
- 2 domains: `engineering`, `product`
- All 5 KO types represented
- KOs in all valid statuses: `active`, `superseded`, `deprecated`, `erased`
- 1 supersession chain: Entity A superseded by Entity B
- 1 erased KO (content fields redacted, metadata preserved)
- Cross-domain Relationship KO (engineering → product)
- 1 inference chain (depth ≥ 2)
- All governance files populated; both domains have stewards
- `brain verify --level=deep` must pass
- Used as: target brain for all conformance tests

**`reference-datasets/invalid-brains/`** — one per violation type. Built in Sprint 4.

| Subdirectory | Violation | Expected `brain verify` exit code |
|---|---|---|
| `missing-manifest/` | `brain.manifest.yaml` absent | 2 — `MANIFEST_EXISTS` |
| `hash-mismatch/` | `_obs.content_hash` corrupted on one KO | 2 — `CONTENT_HASH_VALID` |
| `broken-reference/` | `related[]` pointer to non-existent KO | 2 — `RELATED_REFS_RESOLVE` |
| `duplicate-ko-id/` | Two `.ko.yaml` files with same `ko_id` | 2 — `DUPLICATE_KO_ID` |
| `missing-required-field/` | `ko_type` absent from one KO | 2 — `KO_REQUIRED_FIELDS` |
| `circular-supersession/` | A supersedes B, B supersedes A | 2 — `NO_CIRCULAR_SUPERSESSION` |
| `missing-steward/` | Domain has no `.steward.yaml` | 2 — `STEWARD_FILES_EXIST` |

**Dataset maintenance rule:** Any PR implementing a new OBA-005 or OBS-001 requirement must update `conformance-brain/` to exercise that requirement. Checked in CI: if `CONFORMANCE.md` shows a new `status: tested` entry and `conformance-brain/` has no new or modified files, the PR is blocked.

---

## Section 12 — Release Strategy

### Version Scheme

`{major}.{minor}.{patch}[-{pre}]`

| Segment | Triggers |
|---------|---------|
| `major` | OBA or OBS major version change |
| `minor` | New adapter, new conformance tests added, new CLI commands |
| `patch` | Bug fixes, doc improvements, conformance test fixes |
| `-alpha` | No stability guarantee; API may change |
| `-beta` | API stable; behavior may have edge-case issues |
| `-rc{N}` | Release candidate; only blocking bugs delay release |

### Release Gates

All must be true before tagging. CI enforces these on the `release/*` branch:

- [ ] `make test-unit` exits 0 (≥95% coverage)
- [ ] `make test-integration` exits 0
- [ ] `make test-conformance` exits 0
- [ ] `make test-property` exits 0
- [ ] `make typecheck` exits 0
- [ ] `make lint` exits 0
- [ ] CONFORMANCE.md: zero `status: implemented` entries
- [ ] CONFORMANCE.md: `ri_version` matches `pyproject.toml` version
- [ ] `CHANGELOG.md` has section for this version
- [ ] `docs/cli-reference.md` covers all commands in this release

### Release Sequence

```
1. git checkout dev && git pull
2. git checkout -b release/v{version}
3. # Bump version in pyproject.toml and src/oba/__init__.py
4. # Update CONFORMANCE.md: ri_version, last_updated
5. # Update CHANGELOG.md: add release section
6. git push -u origin release/v{version}
7. # Open PR: release/v{version} → main
8. # Requires 2 reviews for production releases (v*.*.0), 1 for patches
9. # Merge PR
10. git tag v{version} main
11. git push origin v{version}
12. # GitHub Actions release.yml runs automatically
13. # Monitor PyPI publish and TestPyPI smoke test
```

### Release Schedule

| Version | Sprint end | Contents |
|---------|-----------|---------|
| `0.1.0-alpha` | Sprint 1 | Domain model, errors, hash — no CLI |
| `0.2.0-alpha` | Sprint 2 | Write Gate unit-tested — no adapter |
| `0.3.0-alpha` | Sprint 3 | Git adapter, `brain init`, `ko create/get` |
| `0.4.0-beta` | Sprint 4 | Full verify, export/import, SQL adapter |
| `0.5.0-beta` | Sprint 5 | Full governance, `oba test-conformance` passing |
| `1.0.0` | Sprint 6 | Migration, plugins, full release |

---

## Section 13 — Documentation Strategy

Write documentation in the same sprint as the feature. A command that appears in code but not in `docs/cli-reference.md` is not done.

**`README.md`** — 5-minute quickstart only:
```bash
pip install oba-ri
oba brain init --path ./my-brain --name "My Brain" --org "Acme Corp"
oba ko create --brain ./my-brain --file entity.ko.yaml
oba ko get --brain ./my-brain entity-acme-corp-20260625-0001
oba brain verify --brain ./my-brain --level=fast
oba test-conformance
```
No concept explanations. Link to OBA-005, OBS-001, RI-001 for concepts.

**`docs/cli-reference.md`** — auto-generated from Click decorators using `click-man` or `sphinx-click`. Every flag documented. Generated in the release workflow; checked in.

**`docs/adapter-guide.md`** — how to implement a custom StorageAdapter:
- The full StorageAdapter ABC with type signatures
- The StorageAdapter contract test suite (how to run it against a custom adapter)
- The `extensions.manifest.yaml` entry required to register a custom adapter

**`docs/conformance-guide.md`** — how to read CONFORMANCE.md:
- The three statuses: `implemented`, `tested`, `deferred`
- How to run `oba test-conformance`
- How to interpret the conformance report YAML

**Not documented during implementation phase:** OBA concepts, architecture decisions, tutorials beyond the quickstart.

---

## Section 14 — Risk Register

| # | Risk | Probability | Impact | Detection | Mitigation |
|---|------|-------------|--------|-----------|------------|
| R1 | Write Gate behavior undefined for some input combinations | Medium | High | Conformance test cites no requirement | Implement only what the spec says. Open clarification issue for gaps. Document the gap in CONFORMANCE.md `notes` field and implement the stricter interpretation. |
| R2 | `ruamel.yaml` serialization non-deterministic on certain inputs | Low | High | Hypothesis hash round-trip fails | Use canonical serializer with sorted keys from Day 1. Add hash round-trip Hypothesis test in Sprint 1 before any KO serialization code exists. |
| R3 | Sequence counter race condition on Git adapter under concurrent writes | Low | High | Concurrent-write integration test fails | Implement `fcntl.flock` in Sprint 3. Add explicit concurrent-write integration test: two threads submit simultaneously; verify sequence numbers are distinct. |
| R4 | SQL-specific behavior leaking into domain or gate logic | Medium | Medium | `mypy` or `ruff` import check fails | CI lint rule: `ruff --select=T20` bans print; add custom rule banning `sqlalchemy` imports in `oba/domain/` and `oba/gate/`. |
| R5 | Conformance tests test RI implementation rather than spec behavior | Medium | Medium | A clean-room implementation passes the spec but fails our tests | Each conformance test must cite a specific requirement. Sprint 5 Day 9: joint audit of all conformance tests for requirement citation completeness. |
| R6 | Write Gate serialization (R81) not provably equivalent across Git and SQL adapters | Medium | High | Contract test passes git, fails sql | Write lock strategy is adapter-specific. Contract test for `acquire_write_lock` must include a concurrent-submission test. Run on both adapters in Sprint 4. |
| R7 | PyPI name `oba-ri` is unavailable | Low | Low | `pip index versions oba-ri` returns results | Check and reserve on Day 1 of Sprint 1 by publishing `0.0.1-alpha` placeholder. |
| R8 | OBA-005 requirement ambiguity blocks implementation | Medium | Medium | Implementer cannot write conformance test without making an arbitrary choice | Raise spec clarification issue immediately. Implement stricter interpretation. Mark the test as `# SPEC-AMBIGUITY: see issue #{N}` pending resolution. |

---

## Section 15 — Effort Estimates

**Assumptions:** 2 engineers, 5 working days/week, 6 productive coding hours/day. Standups: 15 min/day. Sprint reviews: 1 hour per sprint. No other meetings.

### Sprint-Level Estimates

| Sprint | Engineer A (days) | Engineer B (days) | Total (person-days) | +20% buffer |
|--------|-------------------|-------------------|---------------------|-------------|
| 1 — Foundation | 10 | 10 | 20 | 24 |
| 2 — Schema + Gate | 10 | 10 | 20 | 24 |
| 3 — Git Adapter + CLI | 10 | 10 | 20 | 24 |
| 4 — Verify + Export | 10 | 10 | 20 | 24 |
| 5 — Governance + Conformance | 10 | 10 | 20 | 24 |
| 6 — Migration + Release | 10 | 10 | 20 | 24 |
| **Total** | **60** | **60** | **120** | **144** |

### Module-Level Estimates

| Module / Deliverable | Person-days |
|----------------------|-------------|
| `oba.errors` | 0.5 |
| `oba.domain.*` (all 5 submodules) | 3.0 |
| `oba.hash.ko_hash` | 1.0 |
| `oba.schema.*` (3 modules) | 4.0 |
| `oba.storage.base` (ABC) | 1.0 |
| `oba.gate.context` | 0.5 |
| `oba.gate.step{1-7}` + orchestrator | 8.0 |
| `oba.storage.git` (full adapter) | 8.0 |
| `oba.storage.sql` (adapter) | 6.0 |
| `oba.verify.*` (engine + 20 checks) | 6.0 |
| `oba.exchange.*` (exporter + importer) | 5.0 |
| `oba.cli.*` (all commands) | 8.0 |
| `oba.migrate.*` | 4.0 |
| `oba.plugin.*` | 3.0 |
| `tests/conformance/*` (161 req) | 10.0 |
| `tests/unit/*` | 8.0 |
| `tests/integration/*` | 6.0 |
| `tests/property/*` | 3.0 |
| Reference datasets (all 3) | 4.0 |
| CI/CD setup | 3.0 |
| Documentation | 4.0 |
| Release engineering | 3.0 |
| **Total** | **~107 days** |

107 days fits within the 120-day envelope (2 engineers × 60 days). The 13-day margin absorbs the 20% risk buffer per sprint.

---

## Section 16 — Binary Definition of Done

Checkboxes are the only DoD format. Prose descriptions are not DoD.

### Sprint 1 — Foundation
- [ ] `oba-ri` GitHub repository exists with branch protection on `main`
- [ ] `pip install -e ".[dev]"` succeeds from a clean Python 3.11 venv
- [ ] `make lint` exits 0
- [ ] `make typecheck` exits 0
- [ ] `make test-unit` exits 0 with ≥95% line coverage on all implemented modules
- [ ] All Layer 0–1 modules (`errors`, `domain.*`, `hash`) exist with `mypy --strict` passing
- [ ] `tests/unit/hash/` includes a SHA-256 test vector file (checked in, never modified)
- [ ] CONFORMANCE.md exists with R1–R10 at `status: implemented`
- [ ] `v0.1.0-alpha` published to PyPI (name reserved)
- [ ] CI pipeline runs on every PR (lint + typecheck + test-unit green)

### Sprint 2 — Write Gate
- [ ] All 7 Write Gate step modules exist with `mypy --strict` passing
- [ ] `make test-unit` exits 0 including all `tests/unit/gate/` tests
- [ ] Write Gate rejects every KO in `tests/fixtures/kos/invalid/`
- [ ] Write Gate accepts every KO in `tests/fixtures/kos/valid/`
- [ ] Hypothesis determinism test (`test_gate_determinism`) passes 1,000 examples with `--hypothesis-seed=0`
- [ ] CONFORMANCE.md: R11–R60 at `status: tested`
- [ ] `v0.2.0-alpha` tagged and installable from TestPyPI

### Sprint 3 — Git Adapter + Core CLI
- [ ] `oba brain init --path /tmp/test-brain` creates a fully OBS-001 compliant directory tree (all mandatory files present, `brain verify --level=fast` exits 0)
- [ ] `oba ko create --brain /tmp/test-brain --file entity.ko.yaml` submits through all 7 gate steps and commits; prints `committed: {ko_id}`
- [ ] `oba ko get --brain /tmp/test-brain {ko_id}` returns correct KO content with `_obs` stripped
- [ ] `oba brain verify --brain /tmp/test-brain --level=fast` exits 0
- [ ] `tests/integration/adapters/test_contract.py[git]` — all contract methods pass
- [ ] `tests/integration/test_brain_lifecycle.py` — full init → create → get → list → history round-trip
- [ ] CONFORMANCE.md: OBS-001 Sections 1–6 at `status: tested`
- [ ] `v0.3.0-alpha` tagged

### Sprint 4 — Verify + Export
- [ ] `oba brain verify --level=deep` exits 0 on `reference-datasets/conformance-brain/`
- [ ] Every subdirectory in `reference-datasets/invalid-brains/` causes `verify` to exit 2 with the correct violation type name in the report
- [ ] Export from git adapter → import to sql adapter → export from sql adapter: all KO `content_hash` values identical before and after (zero hash mismatches)
- [ ] `tests/integration/adapters/test_contract.py[sql]` — all contract methods pass
- [ ] `tests/conformance/test_obs001.py` — OBS-001 Sections 7–14 all pass
- [ ] CONFORMANCE.md: OBS-001 Sections 7–14 at `status: tested`
- [ ] `v0.4.0-beta` tagged

### Sprint 5 — Governance + Conformance Suite
- [ ] `oba gov health-check --brain reference-datasets/conformance-brain/` prints all 8 OBA health metrics with non-zero values
- [ ] `oba test-conformance` exits 0 (run against the conformance-brain)
- [ ] `make test-conformance` exits 0 in CI on Python 3.11 and 3.12
- [ ] CONFORMANCE.md: all 161 OBA-005 requirements at `status: tested`
- [ ] CONFORMANCE.md: all OBS-001 section requirements at `status: tested`
- [ ] CONFORMANCE.md: zero entries with `status: implemented`
- [ ] `v0.5.0-beta` tagged

### Sprint 6 — v1.0.0 Release
- [ ] `oba brain migrate --brain PATH --from-obs 1.0 --to-obs 1.0` (identity migration) completes without error
- [ ] Hypothesis: migration idempotency test passes 500 examples
- [ ] A test extension (`oba_ext_test`) loads via `oba.plugin.loader` without breaking any conformance test
- [ ] `make test-unit` exits 0 (Python 3.11 + 3.12)
- [ ] `make test-integration` exits 0 (Python 3.11 + 3.12)
- [ ] `make test-conformance` exits 0 (Python 3.11 + 3.12)
- [ ] `make test-property` exits 0
- [ ] `CHANGELOG.md` has a complete `[1.0.0]` section
- [ ] `README.md` 5-minute quickstart works end-to-end from `pip install oba-ri` in a clean venv
- [ ] `docs/cli-reference.md` covers every CLI command
- [ ] `docs/adapter-guide.md` covers the full StorageAdapter interface
- [ ] `v1.0.0` published to PyPI via GitHub Actions `release.yml`
- [ ] GitHub Release created with `conformance-report.yaml` artifact attached
- [ ] `oba test-conformance` exits 0 when run after `pip install oba-ri==1.0.0` (not dev install)

---

*RI-002 — Engineering Execution Plan
Version 1.0 — Status: Active*
