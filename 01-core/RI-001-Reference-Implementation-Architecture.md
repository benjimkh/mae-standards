# RI-001 — OBA Reference Implementation Architecture

**Document type:** Implementation Architecture  
**Status:** Draft v1.0  
**Implements:** OBA-005 v1.0-patch1, OBS-001 v1.0  
**Package:** `oba-ri` (PyPI) · CLI entry point: `oba`

---

## Section 1 — Design Principles

Seven principles govern every architectural decision in RI-001. A change that violates any of these is not a valid change.

**1. Specification fidelity over convenience.** Every behavior must trace to a specific OBA-005 or OBS-001 requirement. When the specification is silent, RI-001 does nothing — it does not fill gaps with reasonable defaults that might conflict with a future clarification. The cost of occasional awkwardness is lower than the cost of implementations diverging from the standard.

**2. Adapter-first architecture.** All storage operations go through the `StorageAdapter` abstract interface. Core domain logic — the Write Gate, schema validators, the hash engine — has no imports from `oba.storage`. A developer writing a new storage backend should be able to do so without reading any gate or schema code.

**3. Immutability as a physical constraint.** `KnowledgeObject` and its subtypes are frozen Pydantic models. Committed KOs cannot be modified in memory. The Git adapter uses atomic write-then-rename, making partial writes physically impossible. The `_obs.committed_at_utc` field is set once and never accepted as an input from callers. Immutability is enforced at the type level, not by convention.

**4. Failure is explicit.** All errors are typed subclasses of `ObaError`. No bare `raise Exception(...)` anywhere. Every error carries an `error_code: str` for machine consumption and a `context: dict` for debugging. Ambiguous states — a KO that partially committed, a lock that may or may not be held — are not permitted. Either the operation succeeded completely or it failed completely.

**5. Testability at every layer.** The Write Gate is a pipeline of pure functions that accept a `WriteGateContext` injection bundle. Substituting an in-memory adapter for the Git adapter requires no changes to gate code. Every module can be tested in isolation. The conformance test suite (`tests/conformance/`) is the executable definition of what OBS-conformant means.

**6. Plugin isolation.** A malformed extension crashes the extension, not the Brain. Extensions are loaded with exception boundaries at every call site. Extensions cannot import from internal modules (`oba.gate`, `oba.domain`, `oba.storage`) — only from the public API. The Brain remains fully operational when all extensions are disabled.

**7. Determinism.** Given identical inputs and identical Brain state, RI-001 produces identical outputs. Timestamps, random IDs, and other non-deterministic inputs are injected via `WriteGateContext.now` — never called directly inside domain logic. This makes the Write Gate fully reproducible for testing, auditing, and replay.

---

## Section 2 — Technology Selection

**Primary language: Python 3.11+**

Rationale:
- Python has the widest adoption across the target implementor audience (enterprise developers, government IT, research institutions, startups). A reference implementation in Python has the highest probability of being read and understood.
- `pydantic` v2 provides compile-time schema enforcement with first-class frozen model support — directly matching the KO immutability requirement.
- `ruamel.yaml` provides round-trip YAML parsing that preserves comments and ordering, which is necessary for governance files that humans also edit.
- The CPython analogy is deliberate: Python is the language of CPython, the reference implementation of the Python language specification. RI-001 occupies the same role for OBA.

**Key dependencies:**

| Package | Role |
|---|---|
| `pydantic` v2 | KO schema models, manifest validation, frozen model enforcement |
| `click` | CLI framework — declarative command groups, type coercion, help generation |
| `ruamel.yaml` | Round-trip YAML I/O for governance files; `pyyaml` for KO reads |
| `gitpython` | Git adapter — commit, log, diff |
| `sqlalchemy` 2.x | SQL adapter — ORM-free, Core API only |
| `structlog` | Structured JSON logging |
| `cryptography` / `hashlib` | SHA-256 content hashing (stdlib `hashlib` preferred; `cryptography` for FIPS environments) |
| `pytest` | Test runner |
| `hypothesis` | Property-based testing for Write Gate invariants |

**Build and distribution:** `pyproject.toml` with `hatchling` build backend. `ruff` for linting. `mypy` in strict mode for type checking. Published to PyPI as `oba-ri`. CLI entry point registered as `oba`.

---

## Section 3 — Repository Layout

```
oba-ri/
├── pyproject.toml                  # Package metadata, dependencies, entry points, tool config
├── README.md                       # Installation, quickstart, 5-minute Brain demo
├── CHANGELOG.md                    # Version history, breaking changes
├── CONFORMANCE.md                  # Machine-readable OBA-005/OBS-001 requirement coverage
├── src/
│   └── oba/
│       ├── __init__.py             # __version__, public API re-exports
│       ├── cli/                    # Thin CLI layer — no business logic
│       │   ├── main.py             # click group: `oba`; global flags; error formatting
│       │   ├── brain.py            # `oba brain init|verify|export|import|migrate|status`
│       │   ├── ko.py               # `oba ko create|get|list|history`
│       │   ├── gate.py             # `oba gate run|batch`
│       │   ├── governance.py       # `oba gov domain|authority|agent|steward|health-check`
│       │   └── pipeline.py         # `oba pipeline batch|status|flush`
│       ├── domain/                 # Core model — zero I/O, zero external dependencies
│       │   ├── brain.py            # Brain aggregate root, BrainManifest
│       │   ├── ko.py               # KnowledgeObject base + 5 subtypes
│       │   ├── ko_id.py            # KoId value object: parse, generate, qualify
│       │   ├── governance.py       # AuthorityRegistry, DomainRegistry, AgentRegistry, DomainGlossary
│       │   ├── source.py           # RawSource, SourceId, SourceRef
│       │   └── batch.py            # PipelineBatch, BatchId, CandidateKO, disposition enum
│       ├── gate/                   # Write Gate — pure functions, injected context
│       │   ├── __init__.py         # WriteGate.run() orchestrator
│       │   ├── context.py          # WriteGateContext dependency bundle
│       │   ├── result.py           # WriteGateResult, WriteGateRejection, StepResult
│       │   ├── step1_intent.py     # Intent classification
│       │   ├── step2_dedup.py      # Deduplication search
│       │   ├── step3_conflict.py   # Conflict detection
│       │   ├── step4_action.py     # Action classification decision table
│       │   ├── step5_schema.py     # Schema validation (calls oba.schema)
│       │   ├── step6_relationship.py  # Reference resolution, circular chain detection
│       │   └── step7_commit.py     # Atomic write + hash + event emit
│       ├── schema/                 # Pydantic models for KOs and all governance files
│       │   ├── ko_schema.py        # KnowledgeObjectBase, EntityKO, ClaimKO, etc.
│       │   ├── manifest.py         # BrainManifest, DomainManifest, ExportManifest
│       │   └── validators.py       # Cross-field validators, KoValue type guard
│       ├── storage/                # Adapter abstraction + implementations
│       │   ├── base.py             # StorageAdapter ABC
│       │   ├── git/
│       │   │   ├── adapter.py      # GitAdapter: StorageAdapter implementation
│       │   │   ├── writer.py       # Atomic write-then-rename, lock management
│       │   │   ├── reader.py       # KO file reads, YAML parse, _obs strip
│       │   │   └── index.py        # _index/ read/write/rebuild
│       │   ├── sql/
│       │   │   ├── adapter.py      # SqlAdapter: StorageAdapter implementation
│       │   │   └── schema.sql      # CREATE TABLE statements (SQLite + PostgreSQL compatible)
│       │   └── graph/
│       │       └── adapter.py      # GraphAdapter: abstract interface, not implemented in Phase 1
│       ├── verify/
│       │   ├── engine.py           # VerificationEngine: runs Check list, collects violations
│       │   ├── checks.py           # All Check implementations, organized by level
│       │   └── report.py           # VerificationReport, Violation, Warning Pydantic models
│       ├── migrate/
│       │   ├── engine.py           # MigrationEngine: path resolution, snapshot, rollback
│       │   └── migrations/
│       │       └── obs_1_0_to_1_1.py   # Example migration (placeholder until OBS 1.1)
│       ├── exchange/
│       │   ├── exporter.py         # Brain → .brain.tar.gz
│       │   └── importer.py         # .brain.tar.gz → Brain (via Write Gate import mode)
│       ├── hash/
│       │   └── ko_hash.py          # compute_hash(), verify_hash() — canonical YAML SHA-256
│       ├── plugin/
│       │   ├── loader.py           # Extension discovery and registration
│       │   └── sandbox.py          # Exception boundary wrappers for plugin calls
│       └── errors/
│           ├── __init__.py         # ObaError hierarchy
│           └── codes.py            # Exit code constants
├── tests/
│   ├── unit/
│   │   ├── gate/                   # test_step1.py … test_step7.py; test_orchestrator.py
│   │   ├── schema/                 # test_ko_schema.py; test_manifest.py; test_validators.py
│   │   ├── storage/                # test_git_writer.py; test_index.py; test_sql_adapter.py
│   │   └── verify/                 # test_checks.py (one test function per Check)
│   ├── integration/
│   │   ├── test_git_adapter.py     # Full gate pipeline against temp dir
│   │   └── test_sql_adapter.py     # Full gate pipeline against SQLite
│   ├── conformance/
│   │   ├── test_oba005.py          # @pytest.mark.requirement("R1") … ("R161")
│   │   └── test_obs001.py          # @pytest.mark.requirement("OBS-S1") … ("OBS-S20")
│   ├── property/
│   │   └── test_gate_invariants.py # Hypothesis strategies + invariant assertions
│   └── fixtures/
│       ├── brains/                 # Minimal and conformance Brain snapshots
│       ├── kos/                    # valid/*.ko.yaml and invalid/*.ko.yaml
│       └── hash_vectors.yaml       # Known KO YAML → expected SHA-256 test vectors
├── reference-datasets/
│   ├── minimal-brain/              # Smallest OBS-valid Brain: 1 domain, 1 entity KO
│   ├── conformance-brain/          # All 5 KO types, all statuses, all conformance paths
│   └── invalid-brains/             # One directory per violation type for verify testing
└── docs/
    ├── cli-reference.md            # Every command, flag, example, exit code
    └── adapter-guide.md            # How to implement a custom StorageAdapter
```

---

## Section 4 — Domain Model

**`KnowledgeObject`** — abstract frozen Pydantic `BaseModel`. Fields map 1:1 to the OBA-005 Universal KO Schema (19 fields: `oba_version`, `obs_version`, `ko_type`, `ko_id`, `brain_id`, `created_by`, `committed_at`, `owner`, `authoritative_role`, `status`, `tier`, `memory_type`, `classification`, `domain`, `confidence`, `valid_from`, `valid_to`, `ttl`, `tags`, `related`). `model_config = ConfigDict(frozen=True)`. Has no mutating methods. Subtypes: `EntityKO`, `ClaimKO`, `RelationshipKO`, `EvidenceKO`, `InferenceKO` — each extends with type-specific fields and validators. Discriminated union on `ko_type`.

**`KoId`** — immutable value object (`@dataclass(frozen=True)`). Wraps `{ko_type}-{slug}-{YYYYMMDD}-{seq}`. Class methods: `KoId.parse(s: str) -> KoId` (raises `InvalidKoIdError` on malformed input), `KoId.generate(ko_type, slug, date, seq) -> KoId` (deterministic — callers supply all inputs including seq from the adapter), `qualified(brain_id: str) -> str` (returns `{brain_slug}#{uuid}::{ko_id}` for cross-Brain references). `__str__` returns the short form.

**`Brain`** — aggregate root. Fields: `manifest: BrainManifest`, `adapter: StorageAdapter`. Does NOT hold KO objects in memory. High-level operations: `submit_to_gate(candidate: KnowledgeObject, context: WriteGateContext) -> WriteGateResult`, `verify(level: VerificationLevel) -> VerificationReport`, `export(output: Path, domain: str | None) -> ExportManifest`. All reads and writes are delegated to `self.adapter`. `Brain` cannot be constructed directly if `brain.manifest.yaml` does not exist at the path — `Brain.open(path: Path) -> Brain` is the only factory.

**`BrainManifest`** — frozen Pydantic model mapping to `brain.manifest.yaml`. All OBS-001 Section 6 required fields. Constructed by `Brain.open()` and by `oba brain init`. Every write to `_governance/` files re-validates the relevant manifest model before writing.

**`WriteGateContext`** — dependency injection bundle consumed by all 7 gate steps. Fields: `adapter: StorageAdapter` (read-only; the gate never writes — writing is step 7's responsibility via a write-only interface passed separately), `authority_registry: AuthorityRegistry`, `domain_registry: DomainRegistry`, `caller: CallerContext` (agent_id, role, classification_clearance), `now: Callable[[], datetime]` (always UTC). Tests inject `now=lambda: datetime(2026, 6, 25, tzinfo=UTC)` to make timing deterministic.

**`PipelineBatch`** — represents a group of candidate KOs transiting the Population Pipeline together (OBA-Brain-Population-Pipeline §Stage 8). Fields: `batch_id: BatchId`, `candidates: list[CandidateKO]`, `status: BatchStatus`. `BatchStatus` is an enum: `OPEN | UNDER_REVIEW | APPROVED | SUBMITTED | COMMITTED | FAILED`. `CandidateKO` wraps a `KnowledgeObject` with a `disposition: Disposition` enum: `PENDING | APPROVE | REJECT | REVISE | DEFER`. The Brain Steward's approval of a batch transitions its status from `APPROVED` to `SUBMITTED`, authorizing Write Gate submission.

---

## Section 5 — CLI Architecture

The CLI layer contains zero business logic. Every command resolves its arguments, constructs the appropriate domain objects, calls a domain function, and formats the result. The test suite for CLI commands is integration tests that invoke commands via `click.testing.CliRunner` — there are no unit tests of CLI code because there is nothing to unit-test.

**Command tree:**

```
oba
├── brain
│   ├── init      --path --name --org
│   ├── verify    --path --level [fast|full|deep]
│   ├── export    --path --output --domain
│   ├── import    --path --source --dry-run --no-merge-check
│   ├── migrate   --path --from-obs --to-obs
│   └── status    --path
├── ko
│   ├── create    --brain --type --domain --file
│   ├── get       --brain --raw      KO_ID
│   ├── list      --brain --domain --type --status
│   └── history   --brain            KO_ID
├── gov
│   ├── domain    add|list|remove
│   ├── authority add|list|remove
│   ├── agent     register|list|deactivate
│   ├── steward   set|get
│   └── health-check --brain
├── gate
│   ├── run       --brain --file
│   └── batch     --brain --batch-file
├── workspace
│   ├── list      --brain [--batch BATCH_ID] [--status pending|rejected|deferred]
│   ├── show      --brain CANDIDATE_ID
│   ├── approve   --brain CANDIDATE_ID [--notes TEXT]
│   ├── reject    --brain CANDIDATE_ID --notes TEXT
│   ├── merge     --brain CANDIDATE_ID --into KO_ID [--notes TEXT]
│   ├── split     --brain CANDIDATE_ID --file SPLITS_YAML [--notes TEXT]
│   ├── defer     --brain CANDIDATE_ID [--notes TEXT]
│   ├── review    --brain [--batch BATCH_ID]   # interactive batch review TUI
│   └── stats     --brain [--batch BATCH_ID]   # approval/rejection/deferral rates
└── pipeline
    ├── batch     --brain --file
    ├── status    --brain --batch-id
    └── flush     --brain --batch-id
```

**`oba workspace review`** is the primary steward workflow. It opens an interactive review session: for each pending candidate, it displays the proposed KO, similar KOs, duplicate probability, evidence, and transcript reference. The steward enters `a` (approve), `r` (reject + note), `m` (merge + target), `d` (defer), or `e` (edit fields then approve). The session logs each decision in real time so a crash does not lose completed reviews.

**Global flags** (inherited by all subcommands via the `oba` group):
- `--brain PATH` — Brain root directory. Precedence: flag > `OBA_BRAIN_PATH` env var > current directory.
- `--output [json|yaml|text]` — default `text` for human use, `json` or `yaml` for scripting.
- `--quiet` — suppress progress lines; print only the final result.
- `--verbose` — emit DEBUG-level structured log to stderr.

**Output conventions:** Machine-readable output (KO YAML, verification report, export manifest) goes to stdout as valid YAML or JSON. Progress messages (`Committing KO entity-payments-20260625-0001…`) go to stderr. Error messages go to stderr. Exit code always reflects the operation outcome per Section 18.

**Error formatting:** The `oba` group installs a global exception handler that catches `ObaError` subclasses, formats them for stderr using the exception's `error_code` and `message`, and exits with the appropriate code. Uncaught exceptions produce exit code 8 (`SPECIFICATION_ERROR`) and a full traceback on stderr — this indicates an RI-001 bug.

---

## Section 6 — Write Gate Implementation

The Write Gate (`oba.gate`) is the executable implementation of OBA-005 §6 (the Write Gate protocol). It is a sequential pipeline of 7 pure functions. "Pure" means: given `(WriteGateContext, KnowledgeObject)`, the output is fully determined by these inputs. No global state. No side effects except in Step 7, which is explicitly the side-effecting step.

**Orchestrator** (`gate/__init__.py`):

```python
def run(candidate: KnowledgeObject, ctx: WriteGateContext) -> WriteGateResult:
    with ctx.adapter.acquire_write_lock(timeout_seconds=30):   # OBA-005 R81
        steps = [step1, step2, step3, step4, step5, step6]
        ko = candidate
        for step in steps:
            result = step.run(ko, ctx)
            if not result.ok:
                return WriteGateResult.rejection(result.reason, step=step.__name__)
            ko = result.ko
        return step7.run(ko, ctx)  # step7 performs the actual write
```

**Step contracts:**

| Step | Reads from Brain | Writes to Brain | Short-circuits on |
|------|-----------------|-----------------|-------------------|
| 1 Intent | slug index | — | ALREADY_PRESENT + identical |
| 2 Dedup | slug index, alias registry, glossary | — | — |
| 3 Conflict | active Claims by predicate | — | — |
| 4 Action | — (pure decision table) | — | — |
| 5 Schema | domain glossary (predicate check) | — | Validation failure |
| 6 Relationship | KO existence by ID | — | Unresolvable reference |
| 7 Commit | — | KO file, index, manifest | Storage write failure |

**Step 4 decision table** (OBA-005 §6 action classification, R48–R55):

| Intent | Dedup | Conflict | Action |
|--------|-------|----------|--------|
| NEW | NONE | NONE | CREATE |
| NEW | NONE | CONFLICT | DISPUTE |
| NEW | NONE | SUPERSEDES | SUPERSEDE |
| UPDATE | NONE | NONE | UPDATE |
| UPDATE | NONE | CONFLICT | DISPUTE |
| UPDATE | DUPLICATE | — | NO_ACTION |
| ALREADY_PRESENT | — | — | NO_ACTION (short-circuited in Step 1) |

This table is exhaustive and deterministic (OBA-005 R48). Any (intent, dedup, conflict) tuple not in this table is a `SpecificationError` — it means the step logic produced an impossible combination.

**Step 7 write sequence** (atomic under write lock):
1. Call `ctx.adapter.next_sequence(date)` → seq int. Construct `ko_id`.
2. Build the `_obs` block: `committed_at_utc = ctx.now()`, `pipeline_batch`, `source_ref`.
3. Set `_obs.content_hash = ko_hash.compute_hash(ko_dict_without_hash)`.
4. If `action == SUPERSEDE`: call `adapter.update_ko_status(old_id, "superseded", superseded_by=new_id)`.
5. Call `adapter.write_ko(ko, batch_id)` — atomic write via the adapter.
6. Emit `KnowledgeObjectCommitted` event to the event bus (in-process, synchronous in RI-001).
7. Adapter updates `_index/` files and `brain.index.yaml`.

If step 5 raises `StorageWriteError`, the sequence number is consumed (there is a gap — this is logged as a health-log warning, not an integrity violation per OBS-001 Section 17).

---

## Section 7 — Schema Validation Layer

Schema validation is the executable implementation of OBA-005 §1 (Universal KO Schema) plus all corrections in OBA-006-F.

**Class hierarchy:**

```python
class KnowledgeObjectBase(BaseModel, frozen=True):
    oba_version: str
    obs_version: str
    ko_type: Literal["entity", "claim", "relationship", "evidence", "inference"]
    ko_id: str          # Validated as KoId format
    brain_id: str
    created_by: str     # Agent ID — must exist in AgentRegistry (checked at gate Step 5)
    committed_at: str   # ISO 8601 UTC — set by gate, not accepted from caller input
    owner: str
    authoritative_role: str  # Must exist in AuthorityRegistry (gate Step 5)
    status: StatusEnum
    tier: TierEnum
    memory_type: MemoryTypeEnum
    classification: ClassificationEnum  # public(0) < internal(1) < confidential(2) < restricted(3)
    domain: str
    confidence: float   # [0.0, 1.0]
    valid_from: date | None = None
    valid_to: date | None = None
    ttl: int | None = None
    tags: list[str] = []
    related: list[str] = []  # KoId strings

class EntityKO(KnowledgeObjectBase):
    ko_type: Literal["entity"] = "entity"
    entity_type: str        # OBA:Agent, OBA:System, OBA:Team, OBA:Decision, etc.
    name: str
    aliases: list[str] = []
    description: str | None = None

class ClaimKO(KnowledgeObjectBase):
    ko_type: Literal["claim"] = "claim"
    subject_entity: str     # KoId of an EntityKO
    predicate: str          # Must be registered in domain glossary (OBA-005 C-011)
    object: KoValue         # str | int | float | bool | date | datetime
    claim_type: ClaimTypeEnum
    evidence_refs: list[str] = []  # KoId list of EvidenceKOs

class RelationshipKO(KnowledgeObjectBase):
    ko_type: Literal["relationship"] = "relationship"
    subject_entity: str
    relationship_type: str
    object_entity: str
    is_directed: bool = True

class EvidenceKO(KnowledgeObjectBase):
    ko_type: Literal["evidence"] = "evidence"
    evidence_type: EvidenceTypeEnum
    source_ref: str         # source_id:position
    content_hash: str       # sha256: of original artifact
    content_summary: str | None = None

class InferenceKO(KnowledgeObjectBase):
    ko_type: Literal["inference"] = "inference"
    reasoning_type: ReasoningTypeEnum
    reasoning_chain: list[str]  # KoId list — the evidence chain
    conclusion_value: KoValue
    inference_depth: int        # >= 1 (OBA-005 C-002)
    confidence_formula: str | None = None
```

---

## Section 7a — Candidate KO Data Model

The `CandidateKO` model represents a proposed Knowledge Object in the `_workspace/` staging area. It is mutable, unindexed, and carries no trust weight until a steward approves it. It is stored as a `.cko.yaml` file, never a `.ko.yaml` file.

```python
class CandidateStatus(str, Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"
    MERGED = "merged"
    SPLIT = "split"
    DEFERRED = "deferred"

class StewardAction(str, Enum):
    APPROVE = "approve"
    REJECT = "reject"
    MERGE = "merge"
    SPLIT = "split"
    EDIT = "edit"
    DEFER = "defer"

class ExtractionMeta(BaseModel):
    source_ref: str             # e.g. "interview/company-identity-session-1-20260625"
    extracted_by: str           # agent ID or "knowledge-engineer"
    extracted_at: datetime
    rationale: str              # why this KO was extracted (required, non-empty)
    transcript_ref: str | None  # timestamp or page reference in source artifact

class ProposedRelationship(BaseModel):
    relationship_type: str
    target_ko_id: str           # KoId of existing Brain KO or other candidate
    direction: Literal["from", "to"]

class SimilarKO(BaseModel):
    ko_id: str
    similarity_score: float     # 0.0–1.0
    reason: str                 # why this was flagged (slug match, alias match, etc.)

class StewardDecision(BaseModel):
    action: StewardAction | None = None
    notes: str | None = None    # required (non-empty) when action is REJECT
    reviewed_by: str | None = None
    reviewed_at: datetime | None = None
    edit_applied: bool = False

class BatchReviewSummary(BaseModel):
    batch_id: str
    total: int
    approved: int
    rejected: int
    merged: int
    deferred: int
    approval_rate: float        # approved / total
    rejection_rate: float       # rejected / total
    reviewed_by: str
    reviewed_at: datetime

class CandidateKO(BaseModel):
    """Mutable workspace record — NOT a committed Brain KO."""
    candidate_id: str           # "cko-{YYYYMMDD}-{seq}"
    status: CandidateStatus = CandidateStatus.PENDING
    batch_id: str               # "batch-{YYYYMMDD}-{seq}"
    created_at: datetime

    proposed_ko: KnowledgeObjectBase    # full proposed KO content (not yet validated by Write Gate)
    extraction: ExtractionMeta
    evidence: list[str]                 # quoted passages from source supporting this KO
    proposed_relationships: list[ProposedRelationship] = []

    confidence: TrustScore              # same structure as .ko.yaml trust block
    similar_kos: list[SimilarKO] = []
    duplicate_probability: float = 0.0  # 0.0–1.0
    merge_candidate: str | None = None  # KoId of Brain KO to merge into
    split_suggestion: str | None = None # free text if KO should be split before approval

    steward: StewardDecision = StewardDecision()

    @model_validator(mode='after')
    def rejection_requires_notes(self) -> 'CandidateKO':
        if (self.steward.action == StewardAction.REJECT
                and not self.steward.notes):
            raise ValueError("Rejection requires non-empty steward.notes")
        return self
```

**`CandidateKO` is explicitly NOT a subclass of `KnowledgeObjectBase`.** It wraps a proposed KO, but it is not itself a Knowledge Object. It does not receive a `ko_id`, does not appear in any index, and is never passed to the Write Gate until `WorkspaceAdapter.approve()` is called.

---

**`KoValue` type guard** (OBA-005 C-004 correction): `KoValue = str | int | float | bool`. For date/datetime, `KoValue` accepts ISO 8601 strings that parse as `date` or `datetime` — these are stored as strings in YAML. JSON objects, lists, and nested structures are rejected at model construction time with `InvalidFieldError`.

**`ClassificationEnum`**: `Literal["public", "internal", "confidential", "restricted"]`. Ordering enforced via `CLASSIFICATION_ORDER = {"public": 0, "internal": 1, "confidential": 2, "restricted": 3}` (OBA-005 C-003).

**Cross-field validators** (Pydantic `@model_validator(mode='after')`):
- `valid_from <= valid_to` if both non-null
- `confidence` in `[0.0, 1.0]` (redundant with field type but explicit for error message quality)
- `InferenceKO.inference_depth >= 1`
- `ClaimKO`: `claim_type == "binding"` requires `authoritative_role` with `authority_level >= 3` (gate Step 5 checks this against the live registry)

---

## Section 8 — Storage Adapter Abstraction

`StorageAdapter` is the single seam between domain logic and storage. It is defined in `oba/storage/base.py` as a Python ABC. No concrete storage code appears anywhere outside `oba/storage/{git,sql,graph}/`.

```python
class StorageAdapter(ABC):
    # ── KO operations ──────────────────────────────────────────────
    @abstractmethod
    def write_ko(self, ko: KnowledgeObject, batch_id: BatchId) -> None: ...
    @abstractmethod
    def read_ko(self, ko_id: KoId) -> KnowledgeObject | None: ...
    @abstractmethod
    def update_ko_status(self, ko_id: KoId, status: str,
                         superseded_by: KoId | None = None) -> None: ...
    @abstractmethod
    def list_kos(self, *, domain: str | None = None,
                 ko_type: str | None = None,
                 status: str | None = None) -> list[KoId]: ...
    @abstractmethod
    def ko_exists(self, ko_id: KoId) -> bool: ...
    @abstractmethod
    def ko_history(self, ko_id: KoId) -> list[KnowledgeObject]: ...

    # ── Search (Write Gate dedup + conflict) ───────────────────────
    @abstractmethod
    def find_by_slug(self, slug: str, domain: str | None = None) -> list[KoId]: ...
    @abstractmethod
    def find_claims_by_predicate(self, subject_id: KoId, predicate: str) -> list[KoId]: ...
    @abstractmethod
    def find_by_alias(self, alias: str, domain: str) -> list[KoId]: ...

    # ── Governance ─────────────────────────────────────────────────
    @abstractmethod
    def read_manifest(self) -> BrainManifest: ...
    @abstractmethod
    def write_manifest(self, manifest: BrainManifest) -> None: ...
    @abstractmethod
    def read_authority_registry(self) -> AuthorityRegistry: ...
    @abstractmethod
    def read_domain_registry(self) -> DomainRegistry: ...
    @abstractmethod
    def read_agent_registry(self) -> AgentRegistry: ...
    @abstractmethod
    def read_domain_glossary(self, domain: str) -> DomainGlossary: ...

    # ── Sequence (KoId generation) ─────────────────────────────────
    @abstractmethod
    def next_sequence(self, date: date) -> int: ...  # Atomic, durable, monotonic

    # ── Locking (Write Gate R81 serialization) ─────────────────────
    @abstractmethod
    def acquire_write_lock(self, timeout_seconds: float) -> AbstractContextManager: ...

    # ── Raw sources ────────────────────────────────────────────────
    @abstractmethod
    def write_source(self, source: RawSource, content: bytes) -> SourceId: ...
    @abstractmethod
    def read_source_meta(self, source_id: SourceId) -> RawSourceMeta: ...

    # ── Index ──────────────────────────────────────────────────────
    @abstractmethod
    def rebuild_index(self) -> None: ...

    # ── Exchange ───────────────────────────────────────────────────
    @abstractmethod
    def export_brain(self, output: Path, domain: str | None = None) -> ExportManifest: ...
    @abstractmethod
    def import_brain(self, archive: Path, dry_run: bool = False) -> ImportReport: ...

    # ── Integrity ──────────────────────────────────────────────────
    @abstractmethod
    def verify(self, level: VerificationLevel) -> VerificationReport: ...
```

Adapters MUST NOT raise Python built-in exceptions. Every exception must be a subclass of `ObaError`. The contract for each method specifies exactly which `ObaError` subclass is raised on each failure condition, documented in `adapter-guide.md`.

---

## Section 8a — WorkspaceAdapter Abstraction

`WorkspaceAdapter` is the seam between domain logic and the `_workspace/` staging area. Defined in `oba/workspace/base.py`. The sole concrete implementation for Phase 1b is `FileWorkspaceAdapter` (file-based, `.cko.yaml` files in the OBS `_workspace/` directory).

`WorkspaceAdapter` is separate from `StorageAdapter` by design: the workspace is mutable and pre-commit; the Brain storage is immutable-on-commit and post-gate. Mixing the two abstractions would allow callers to bypass the workspace and write directly to Brain storage — the exact defect this layer prevents.

```python
class WorkspaceAdapter(ABC):
    """Abstract interface for the Candidate KO Workspace (_workspace/ directory)."""

    # ── Write ──────────────────────────────────────────────────────────
    @abstractmethod
    def write_candidate(self, candidate: CandidateKO) -> str:
        """Write a CandidateKO to _workspace/_pending/{batch_id}/.
        Returns candidate_id. Raises CandidateDuplicateError if candidate_id already exists."""

    # ── Read ───────────────────────────────────────────────────────────
    @abstractmethod
    def get_candidate(self, candidate_id: str) -> CandidateKO:
        """Read a CandidateKO by ID from any workspace subdirectory.
        Raises CandidateNotFound if not found."""

    @abstractmethod
    def list_pending(self, batch_id: str | None = None) -> list[CandidateKO]:
        """List all pending candidates. If batch_id given, filter to that batch."""

    @abstractmethod
    def list_rejected(self) -> list[CandidateKO]:
        """List rejected candidates (the negative knowledge archive). Never empty after first rejection."""

    @abstractmethod
    def list_deferred(self) -> list[CandidateKO]:
        """List deferred candidates."""

    # ── Steward actions ────────────────────────────────────────────────
    @abstractmethod
    def approve(self, candidate_id: str, reviewed_by: str,
                notes: str | None = None) -> KnowledgeObjectBase:
        """Approve a candidate: pass proposed_ko through Write Gate; on gate pass,
        commit to Brain via StorageAdapter; move .cko.yaml to _rejected/ on gate fail
        (gate failure = structural rejection, not steward rejection).
        Returns the committed KnowledgeObject. Raises WorkspaceBypass if Write Gate is not
        configured. Raises GateRejection if the Write Gate rejects the proposed KO."""

    @abstractmethod
    def reject(self, candidate_id: str, reviewed_by: str, notes: str) -> None:
        """Reject a candidate: archive .cko.yaml to _workspace/_rejected/ with
        steward decision stamped. notes is required and enforced non-empty."""

    @abstractmethod
    def merge(self, candidate_id: str, target_ko_id: str,
              reviewed_by: str, notes: str) -> None:
        """Merge this candidate into an existing Brain KO: the existing KO is updated
        via a Write Gate UPDATE, the candidate is archived to _rejected/ with
        action=MERGED and the target ko_id logged in notes."""

    @abstractmethod
    def split(self, candidate_id: str, splits: list[CandidateKO],
              reviewed_by: str, notes: str) -> list[str]:
        """Split this candidate into multiple candidates: original is archived with
        action=SPLIT; new candidates are written to _pending/. Returns new candidate_ids."""

    @abstractmethod
    def defer(self, candidate_id: str, reviewed_by: str,
              notes: str | None = None) -> None:
        """Move candidate to _workspace/_deferred/. Sets status=DEFERRED."""

    # ── Similarity ─────────────────────────────────────────────────────
    @abstractmethod
    def check_similarity(self, candidate: CandidateKO) -> list[SimilarKO]:
        """Search Brain entity index and pending workspace for KOs similar to this candidate.
        Returns ranked list of SimilarKO (descending similarity_score). Used to populate
        candidate.similar_kos and candidate.duplicate_probability before steward review."""

    # ── Review session ─────────────────────────────────────────────────
    @abstractmethod
    def batch_review_summary(self, batch_id: str) -> BatchReviewSummary:
        """Aggregate review statistics for a batch: counts by status, approval/rejection rates."""
```

**`approve()` is the only path from workspace to Brain.** It calls the Write Gate internally. If the Write Gate rejects the proposed KO (schema error, duplicate, conflict), the candidate moves to `_rejected/` automatically with the gate rejection reason logged — this is a gate rejection, not a steward rejection. The steward is notified.

**`FileWorkspaceAdapter`** (the Phase 1b concrete implementation):
- Reads and writes `.cko.yaml` files using `ruamel.yaml` (same as `GitAdapter`)
- `write_candidate()` creates `_workspace/_pending/{batch_id}/{candidate_id}.cko.yaml`
- `approve()` calls `WriteGate.run(context, candidate.proposed_ko)` then `StorageAdapter.write_ko()` then `os.remove(_pending/...)` (not archived — the Brain commit is the record)
- `reject()` moves the file: `_pending/... → _rejected/{candidate_id}.cko.yaml` with steward fields stamped
- `check_similarity()` reads the entity index and performs slug + alias matching (O(n) scan; acceptable for Phase 1b; replace with vector search at scale)

---

## Section 9 — Git Adapter

The Git adapter is the primary RI-001 adapter. It stores KOs as `.ko.yaml` files in an OBS directory tree and optionally wraps that tree in a Git repository.

**KO file path:** `{brain_root}/{domain}/{ko_type}/{ko_id}.ko.yaml`. The adapter derives the path from the KO's `domain` and `ko_type` fields — it never accepts a caller-supplied path.

**Atomic write protocol:** `writer.py` performs:
```
1. Ensure {domain}/{ko_type}/ exists (makedirs, no-op if exists)
2. Write content to {ko_id}.ko.yaml.tmp
3. os.rename({ko_id}.ko.yaml.tmp, {ko_id}.ko.yaml)   # POSIX atomic
4. fsync the parent directory fd
```
Step 3 is atomic on all POSIX systems. On Windows, `os.replace()` is used (atomic within same volume). Partial writes are physically impossible — the old file (if any) is replaced atomically.

**Sequence counter:** `_governance/.sequence` — a JSON file `{"date": "YYYYMMDD", "seq": N}`. Updated inside the write lock. Reset to 1 when date changes. If the lock is held, reads and writes to this file are safe from races.

**Write lock:** `_governance/.write.lock`. Acquired via `fcntl.flock(fd, LOCK_EX | LOCK_NB)` on POSIX; `msvcrt.locking` on Windows. `acquire_write_lock(timeout)` polls with exponential backoff up to `timeout` seconds, then raises `WriteLockTimeout`. The lock fd is held for the duration of the Write Gate run and released on context manager exit (including on exception).

**Git integration** (activated when `OBA_ADAPTER=git` and `.git/` exists at brain root):
- After each batch commit, the adapter calls `repo.index.add([...changed_files...])` and `repo.index.commit(f"batch: {batch_id}")`.
- `ko_history()` uses `git log --follow` on the KO file to reconstruct the full history including pre-supersession versions.
- `acquire_write_lock` is still used — Git itself is not a concurrency primitive for our purposes.
- Export includes `EXPORT.gitlog.txt` (`git log --oneline`).

**Index management:** After `write_ko()` and `update_ko_status()`, `index.py` appends to `_index/ko-by-type.yaml`, `_index/ko-by-domain.yaml`, `_index/ko-by-status.yaml`, and updates `_index/relationship-graph.yaml` (for Relationship KOs). `rebuild_index()` deletes and regenerates all four files from scratch by scanning every `.ko.yaml` file. This is the recovery operation — it is safe to run at any time; `_index/` is never authoritative (OBS-001 §3).

---

## Section 10 — SQL Adapter Interface

The SQL adapter stores KOs in a relational database using SQLAlchemy Core (not ORM). It is the second adapter implemented (Phase 2). It must pass the same integration test suite as the Git adapter.

**Table design:**

| Table | Purpose |
|---|---|
| `knowledge_objects` | One row per KO version. PK: `ko_id`. Includes `full_yaml TEXT` — the canonical KO representation. Indexed on `(domain, ko_type, status)`, `slug`. |
| `relationships` | Denormalized edge table derived from RelationshipKOs. Columns: `from_ko_id`, `to_ko_id`, `via_ko_id`, `relationship_type`. Updated on every RelationshipKO write. |
| `ko_aliases` | `(ko_id, alias, domain)`. Populated from `EntityKO.aliases`. Used by `find_by_alias()`. |
| `governance_files` | Key-value: `(file_key TEXT PK, content TEXT, updated_at TIMESTAMP)`. Stores all governance YAML files by their OBS path (e.g., `_governance/authority-registry.yaml`). |
| `sequence_counter` | `(brain_id TEXT PK, date TEXT, seq INTEGER)`. Single row per Brain, updated atomically. |
| `write_lock` | `(brain_id TEXT PK, locked_at TIMESTAMP, locked_by TEXT)`. Advisory lock — used when not in a SERIALIZABLE transaction. |

**Sequence counter:** `SELECT seq FROM sequence_counter WHERE brain_id=? AND date=? FOR UPDATE` inside a SERIALIZABLE transaction. If the date changed, `UPDATE` resets seq to 1. Increment and return. This is safe under concurrent writers.

**Canonical YAML storage:** The `full_yaml` column stores the exact YAML that would appear in a `.ko.yaml` file. `export_brain()` reads `full_yaml` for every KO and writes it directly to the export archive — no serialization round-trip that could alter field ordering.

**SQLite compatibility:** The SQL adapter targets SQLite (for development/single-node) and PostgreSQL (for production). `FOR UPDATE` is emulated on SQLite using `BEGIN IMMEDIATE` transactions. The DDL in `schema.sql` is compatible with both (no PostgreSQL-specific types).

---

## Section 11 — Graph Adapter Interface

The Graph adapter (`storage/graph/adapter.py`) defines the interface for Neo4j, Amazon Neptune, and compatible graph databases. It is specified in Phase 1 but implemented in Phase 4.

**Node model:** Every KO is a node with compound label `:KnowledgeObject:Entity` (or Claim, Relationship, etc.). `ko_id` is the unique node identifier. All 19 Universal KO Schema fields are node properties. The `_obs` block is stored as a nested property map `_obs: {...}`.

**Edge model:** Each `RelationshipKO` creates two graph artifacts:
1. A node `:KnowledgeObject:Relationship` (carries the full KO metadata including `relationship_type`, `confidence`, etc.)
2. A directed edge `(subject)-[:RELATIONSHIP_TYPE {via: ko_id}]->(object)` between the subject and object Entity nodes.

The edge exists for traversal efficiency; the node is the authoritative KO record.

**Traversal capability:** The graph adapter implements `subgraph(ko_id: KoId, hops: int) -> list[KnowledgeObject]` — returns all KOs within `hops` relationship steps of the given KO. This operation is not efficiently expressible in the Git or SQL adapters and is exposed as an optional extension to `StorageAdapter` (via a `GraphCapable` mixin protocol).

**Export:** `export_brain()` iterates all KO nodes, reconstructs each as a `KnowledgeObject`, serializes to YAML, and produces an OBS-conformant `.brain.tar.gz`. The graph structure is a derived view — the YAML files are the canonical representation (OBS-001 §11).

---

## Section 12 — Integrity Verification Engine

The `VerificationEngine` (`verify/engine.py`) is the executable implementation of OBS-001 §18.

**Architecture:** A list of `Check` dataclasses registered in `checks.py`. Each `Check` has `check_id: str`, `level: VerificationLevel`, and `run(adapter: StorageAdapter) -> list[Violation]`. The engine filters by level (FAST includes only FAST checks; FULL includes FAST + FULL; DEEP includes all). Checks run sequentially; a check that raises `ObaError` produces a violation rather than crashing the engine.

**Check registry:**

*Fast (8 checks):*
`MANIFEST_EXISTS`, `MANIFEST_FIELDS`, `DOMAIN_DIRS_MATCH`, `GOVERNANCE_FILES_EXIST`, `KO_FILENAME_FORMAT`, `KO_REQUIRED_FIELDS`, `KO_TYPE_VALID`, `STEWARD_FILES_EXIST`

*Full (adds 5 checks):*
`CONTENT_HASH_VALID`, `OBS_BLOCK_PRESENT`, `COMMITTED_AT_FORMAT`, `CONFIDENCE_BOUNDS`, `SOURCE_INDEX_CONSISTENT`

*Deep (adds 7 checks, 1 warning):*
`RELATED_REFS_RESOLVE`, `SUPERSESSION_CHAIN`, `NO_CIRCULAR_SUPERSESSION`, `RELATIONSHIP_ENDPOINTS_EXIST`, `AUTHORITY_REGISTRY_COMPLETE`, `AGENT_REGISTRY_COMPLETE`, `INFERENCE_DEPTH_VALID`, and warning `SEQUENCE_NO_GAPS`

**`CONTENT_HASH_VALID` implementation:** For each KO, call `ko_hash.verify_hash(raw_yaml_dict)`. If it returns `False`, emit `Violation(check_id="CONTENT_HASH_VALID", ko_id=ko_id, field="_obs.content_hash", message="SHA-256 mismatch — KO may have been modified after commit")`.

**`NO_CIRCULAR_SUPERSESSION` implementation:** Build a directed graph of `supersedes` edges. Run DFS cycle detection. Any cycle is a `Violation` — it means a chain of superseded KOs loops back to itself, which is physically impossible under correct gate operation and indicates manual corruption.

**`VerificationReport`** (Pydantic model): `verified_at: datetime`, `brain_id: str`, `level: str`, `pass_: bool`, `ko_count_checked: int`, `violations: list[Violation]`, `warnings: list[Warning]`. Serializes to YAML or JSON via `--output` flag. CLI exits 0 if `pass_` is true, 2 if any violations exist.

---

## Section 13 — Hash Verification

The hash module (`oba/hash/ko_hash.py`) is the executable implementation of OBS-001 §10 content hash protocol.

**Public API (only two functions):**
```python
def compute_hash(ko_dict: dict) -> str:
    """Return 'sha256:{hex}' for the canonical form of ko_dict."""

def verify_hash(ko_dict: dict) -> bool:
    """Return True iff ko_dict['_obs']['content_hash'] matches compute_hash(ko_dict)."""
```

**Canonical form algorithm** (must produce byte-for-byte identical output on all platforms):
1. Deep-copy `ko_dict` to avoid mutating the caller's dict.
2. Remove `ko_dict["_obs"]["content_hash"]` if present (avoids circularity).
3. Recursively sort all dict keys (including nested dicts) into lexicographic order.
4. Serialize using `yaml.dump(sorted_dict, default_flow_style=False, allow_unicode=True, sort_keys=True, Dumper=yaml.SafeDumper)`. `sort_keys=True` is explicit insurance on top of step 3.
5. Encode the resulting string as UTF-8 bytes (`'utf-8'` encoding, no BOM).
6. Apply `hashlib.sha256(bytes).hexdigest()`.
7. Return `f"sha256:{hex_digest}"`.

**Test vector requirement:** `tests/fixtures/hash_vectors.yaml` contains at least one entry: `{ko_yaml: "...", expected_hash: "sha256:..."}`. This file is checked in and must never change across RI-001 versions. Any change to the canonical form algorithm that changes the output for this vector is a breaking change requiring a MAJOR version bump.

---

## Section 14 — Import/Export Engine

**Export** (`exchange/exporter.py`):

The exporter reconstructs the OBS directory tree in a temp directory, then tarballs it deterministically (fixed mtime `1970-01-01T00:00:00Z`, files sorted lexicographically — ensures identical archives for identical content).

Steps:
1. Create `tempdir`.
2. Copy all `.ko.yaml` files from the adapter (preserving `{domain}/{ko_type}/` structure).
3. Copy `_governance/` and `_raw/` verbatim.
4. Skip `_index/` (regenerable on import).
5. Generate `EXPORT.yaml`: `exported_at`, `brain_id`, `brain_version`, `ko_count`, `source_count`, `oba_version`, `obs_version`, `sha256_manifest: [{path, sha256}]` — one entry per `.ko.yaml` file.
6. Optionally write `EXPORT.gitlog.txt` if Git is available.
7. Create `.brain.tar.gz` with `tarfile.open(mode='w:gz')`, adding files in sorted order with fixed mtime.

**Import** (`exchange/importer.py`):

The importer is deliberately conservative — it fails loudly on any anomaly rather than silently ignoring it.

Steps:
1. Extract archive to `tempdir`.
2. Assert `EXPORT.yaml` exists and parses as a valid `ExportManifest`.
3. Check `obs_version`: if the export's OBS version is newer than RI-001's supported version, raise `VersionIncompatibleError`. Older minor versions are accepted.
4. For every entry in `sha256_manifest`: verify the file exists in `tempdir` and its SHA-256 matches. Any mismatch raises `ChecksumMismatchError` immediately — the import stops.
5. Scan for KO ID collisions with the target Brain. Collisions are logged as warnings by default; `--reject-on-collision` makes them errors.
6. If `--dry-run`: print the import plan (counts, collision list) and exit 0.
7. Submit each KO through the Write Gate in import mode. Import mode: schema validation and relationship validation run; dedup and conflict detection against the target Brain run unless `--no-merge-check`.
8. Write `_raw/` sources via `adapter.write_source()`.
9. Call `adapter.rebuild_index()`.
10. Run `verify --level=fast` on the result. If it fails, log violations but do not roll back (the KOs are already committed — rollback would require a transaction that spans the entire import, which is not feasible for the Git adapter).

---

## Section 15 — Migration Engine

**Architecture** (`migrate/engine.py`): A registry dict `{(from_version, to_version): Migration}`. `MigrationEngine.run(adapter, from_obs, to_obs)` finds the shortest path through the registry (graph shortest path on the version DAG), executes each migration in sequence.

**Migration lifecycle:**
1. `adapter.export_brain(output=snapshot_path)` — pre-migration snapshot.
2. For each migration in the path: `migration.run(adapter)` → `MigrationReport`.
3. `adapter.verify(level=VerificationLevel.FULL)` — post-migration check.
4. If verify fails: `adapter.import_brain(snapshot_path)` — restore. Log failure. Raise `MigrationError`.
5. If verify passes: append migration record to `_governance/health-log.md`.

**Migration script interface:**
```python
class Migration(Protocol):
    from_version: str   # e.g., "1.0"
    to_version: str     # e.g., "1.1"
    description: str

    def run(self, adapter: StorageAdapter) -> MigrationReport: ...
```

**Idempotency requirement:** `migration.run()` called twice on the same Brain must produce the same result as calling it once. Implementations achieve this by checking whether each KO already has the new field before writing. This is tested in the conformance suite.

**Field addition migrations:** New required fields introduced by OBS minor versions receive a `migration_default` value documented in the OBS changelog. The migration script backfills this value on all existing KOs that lack the field. The backfill is a new KO version (supersession) — it does not mutate the original KO file.

---

## Section 16 — Plugin Architecture

**Plugin types and registration hooks:**

| Plugin type | Hook | Restriction |
|---|---|---|
| `StoragePlugin` | Registers a new `StorageAdapter` subclass | Must implement full `StorageAdapter` ABC |
| `GatePlugin` | Adds a pre-Step-1 or post-Step-7 hook | Cannot insert between Steps 1–7 |
| `ValidatorPlugin` | Adds `@field_validator` to a specific KO subtype | Only additive — cannot remove existing validators |
| `ExporterPlugin` | Registers a new export format | Cannot override `.brain.tar.gz` |

**Plugin loading** (`plugin/loader.py`):
```python
for ext in extensions_manifest.extensions:
    try:
        module = importlib.import_module(f"oba_ext_{ext.name}")
        module.register(registry)
    except Exception as e:
        log.warning("plugin_load_failed", extension=ext.name, error=str(e))
        # Brain continues normally — OBS-001 §15
```

**Plugin isolation** (`plugin/sandbox.py`): Every plugin call site is wrapped in:
```python
def call_plugin(fn, *args, **kwargs):
    try:
        return fn(*args, **kwargs)
    except Exception as e:
        raise PluginExecutionError(plugin=fn.__module__, cause=e)
```

Plugins receive only the public API objects — `KnowledgeObject`, `WriteGateResult`, `BrainManifest`. They cannot receive `StorageAdapter` instances or `WriteGateContext`. If a `GatePlugin` raises, the gate's behavior is determined by a configurable `plugin_failure_mode`: `"skip"` (default — log and continue) or `"reject"` (treat plugin failure as gate rejection).

**Plugin package convention:** Plugin packages are named `oba_ext_{name}` and declare `oba_ri` in their `install_requires`. They declare compatibility in `pyproject.toml` metadata: `[tool.oba-ri] oba_version = ">=1.0" obs_version = ">=1.0"`.

---

## Section 17 — Error Model

```
ObaError
├── SpecificationError              # RI bug — the spec was violated by RI-001 itself
├── BrainError
│   ├── BrainNotFoundError          # No brain.manifest.yaml at path
│   ├── BrainAlreadyExistsError     # brain init on existing Brain
│   ├── BrainCorruptError           # verify returned violations
│   └── BrainVersionError           # obs_version mismatch between Brain and RI
├── KoError
│   ├── InvalidKoIdError            # Malformed ko_id string
│   ├── KoNotFoundError             # ko_id does not exist in Brain
│   ├── KoImmutableError            # Caller attempted to mutate immutable field
│   └── KoHashMismatchError         # content_hash verification failed
├── WriteGateError
│   ├── WriteGateRejection          # step: str, reason: str, field: str | None
│   ├── WriteLockTimeout            # Could not acquire lock within timeout
│   └── ConflictError               # DISPUTE action — routed to dispute protocol
├── SchemaError
│   ├── InvalidFieldError           # field: str, value: Any, constraint: str
│   └── MissingRequiredFieldError   # field: str
├── StorageError
│   ├── StorageReadError
│   ├── StorageWriteError
│   └── StorageLockError
├── ExchangeError
│   ├── ChecksumMismatchError       # path: str, expected: str, actual: str
│   └── VersionIncompatibleError    # from_version: str, to_version: str
├── WorkspaceError
│   ├── CandidateNotFound           # candidate_id: str
│   ├── CandidateDuplicateError     # candidate_id: str (already exists in workspace)
│   ├── WorkspaceBypass             # raised when Write Gate is invoked without workspace context
│   ├── ApprovalWithoutReview       # raised when batch-approve attempted with no review log entry
│   └── StaleDeferred               # candidate_id: str, deferred_days: int (>14 day alert)
└── PluginError
    ├── PluginLoadError             # extension: str, cause: Exception
    └── PluginExecutionError        # extension: str, cause: Exception
```

**`WorkspaceBypass`** is the most important workspace exception. It is raised by `StorageAdapter.write_ko()` when called without a prior `WorkspaceAdapter.approve()` in the call stack. This is the enforcement mechanism that makes the workspace mandatory — direct Brain writes become a runtime error, not just a policy violation.

All exceptions have: `message: str`, `error_code: str` (screaming snake case, e.g., `"KO_HASH_MISMATCH"`), `context: dict` (structured details for logging and programmatic consumption). The `error_code` is stable across RI-001 versions — third-party tools may match on it.

---

## Section 18 — Exit Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 0 | `EXIT_OK` | Success |
| 1 | `EXIT_FAILURE` | Operation failed (gate rejection, import error, validation error) |
| 2 | `EXIT_INTEGRITY` | Brain integrity violation — verify found blocking violations |
| 3 | `EXIT_BRAIN_NOT_FOUND` | Brain not found or unreadable at path |
| 4 | `EXIT_SCHEMA_ERROR` | Malformed input (invalid YAML, missing required field) |
| 5 | `EXIT_STORAGE_ERROR` | Storage write failed or lock timeout |
| 6 | `EXIT_VERSION_ERROR` | OBS version incompatibility |
| 7 | `EXIT_PLUGIN_ERROR` | Extension load or execution failure |
| 8 | `EXIT_SPEC_ERROR` | RI-001 bug — specification violated internally |
| 64 | `EXIT_USAGE` | Invalid CLI arguments (click convention) |

Codes 0–8 and 64 are frozen. New exit codes may be added in minor versions. No existing code will be renumbered in a MAJOR release.

---

## Section 19 — Logging Strategy

**Structured logging via `structlog`:** All log calls produce JSON events to stderr. Fields: `timestamp` (ISO 8601 UTC), `level`, `event`, `brain_id` (when applicable), `ko_id`, `batch_id`, `step` (for gate logs), plus any exception context. Human-readable rendering is applied in development mode (`OBA_LOG_FORMAT=pretty`).

**Level policy:**
- `ERROR` — gate rejections (with KO ID and step name), integrity violations, storage write failures.
- `WARNING` — stale `_index/`, missing domain steward, deprecated field in KO, sequence gap detected, plugin load failure.
- `INFO` — KO committed (ko_id, action, batch_id), batch submitted, verify completed (pass/fail, counts), migration applied.
- `DEBUG` — each Write Gate step result, `next_sequence()` call, hash computation duration, index update.

**Audit vs. debug log separation:** `structlog` output is the operational/debug log. The OBA health log (`_governance/health-log.md`) is the audit log. Only `oba gov health-check` and `oba brain migrate` write to the health log — never the Python logging infrastructure. This separation ensures the health log is a durable, human-readable governance artifact, not a firehose.

---

## Section 20 — Test Strategy

**Four layers, all mandatory for release:**

**1. Unit tests** (`tests/unit/`): All adapters are replaced with `InMemoryAdapter` (a complete `StorageAdapter` implementation backed by Python dicts, provided in `tests/fixtures/`). Tests: every gate step for every decision-table path, all Pydantic validators for valid and invalid inputs, `KoId.parse()` for valid/invalid strings, `ko_hash.compute_hash()` against known vectors, all error constructors.

**2. Integration tests** (`tests/integration/`): Tests run against real adapters — `GitAdapter` against a `tmp_path` fixture, `SqlAdapter` against SQLite in-memory. Cover: full Write Gate pipeline (CREATE, UPDATE, SUPERSEDE, DISPUTE, NO_ACTION), export/import round-trip (export from Git, import into SQL, verify FULL passes), verify at all three levels, migration end-to-end with rollback.

**3. Conformance tests** (`tests/conformance/`): Every OBA-005 normative requirement has a test annotated `@pytest.mark.requirement("R{N}")`. Every OBS-001 section has tests annotated `@pytest.mark.requirement("OBS-S{N}")`. `CONFORMANCE.md` is generated from this annotation — a requirement without a passing test is listed as `status: deferred`. Release gate: all 161 OBA-005 requirements and all OBS-001 section requirements must be `status: tested`.

**4. Property tests** (`tests/property/`): Hypothesis strategies generate arbitrary valid `KnowledgeObject` instances. Invariants:
- *Idempotency*: submit a KO, receive `COMMITTED`; re-submit the same KO unchanged → receive `NO_ACTION`.
- *Hash stability*: compute hash, serialize KO, deserialize, compute hash again → identical.
- *Determinism*: same KO + same Brain state + same frozen `now` → same `WriteGateResult`.
- *No circular supersession*: randomly chain supersessions; verify never finds a cycle.
- *Monotonic sequence*: call `next_sequence()` N times; all results are distinct and monotonically increasing within a date.

**CI pipeline:** Unit → Integration → Conformance → Property. All must pass. Conformance tests also run nightly as a standalone job against the current `OBA-005-Core-Metamodel-Specification.md` and `OBS-001-Brain-Storage-Specification.md` — a parsing script extracts requirements and asserts every `[Rn]` has a `@pytest.mark.requirement("Rn")` in the test suite.

---

## Section 21 — Implementation Phases

**Phase 1 — Core (weeks 1–4)**

Deliverables: `oba.domain`, `oba.gate` (all 7 steps), `oba.schema`, `oba.hash`, `oba.storage.git` (write/read/lock/sequence), `oba.errors`, `oba brain init`, `oba ko create`, `oba ko get`.

Tests: unit for all gate steps and schema validators; integration against Git adapter; conformance for OBA-005 R1–R60.

Milestone exit criterion: A `ClaimKO` can be submitted to a new Brain via `oba ko create`, committed to disk, retrieved via `oba ko get`, and `brain verify --level=fast` returns exit code 0.

**Phase 1b — Workspace (weeks 3–4, parallel with Phase 1 completion)**

Deliverables: `oba.workspace` module, `FileWorkspaceAdapter` (full implementation), `CandidateKO` read/write/list, `approve()` with Write Gate integration, `reject()` with mandatory notes enforcement, `defer()`, `split()`, `merge()`, `check_similarity()` (index scan), `oba workspace` CLI command group (all 9 subcommands), `oba workspace review` interactive TUI, OBS verify check (no `.cko.yaml` outside `_workspace/`), `WorkspaceBypass` enforcement in `StorageAdapter.write_ko()`.

Tests: unit tests for all `WorkspaceAdapter` operations against `InMemoryWorkspaceAdapter` fixture; integration test: write candidate → `oba workspace approve` → verify KO exists in Brain + no `.cko.yaml` in `_pending/`; integration test: `oba workspace reject --notes "outdated"` → `.cko.yaml` moves to `_rejected/` with notes stamped; integration test: direct `StorageAdapter.write_ko()` without workspace context → raises `WorkspaceBypass`.

Milestone exit criterion: `oba workspace list --status pending` shows candidates written by `write_candidate()`; `oba workspace approve` passes proposed KO through Write Gate and commits to Brain; `oba workspace reject --notes "..."` archives to `_rejected/`; `oba brain verify --level=fast` passes after approval; a direct `StorageAdapter.write_ko()` call raises `WorkspaceBypass(error_code="WORKSPACE_BYPASS")`.

**Phase 2 — Verification + Exchange (weeks 5–7)**

Deliverables: `oba.verify` (all checks at all levels), `oba.exchange` (export + import), `oba.storage.sql` (full implementation), `oba brain verify`, `oba brain export`, `oba brain import`, `oba ko list`, `oba ko history`.

Tests: integration round-trip (Git export → SQL import → verify full); verify tests against `invalid-brains/` reference dataset; conformance for OBA-005 R61–R120, OBS-001 Sections 1–10.

Milestone exit criterion: A Brain exported from Git passes `verify --level=full` after import into SQLite. All `invalid-brains/` fixtures are correctly detected as invalid.

**Phase 3 — Governance + Pipeline (weeks 8–10)**

Deliverables: `oba.governance` operations, `oba gov` command group, `oba gate run` (dry-run), `oba pipeline` batch support, health-check metrics computation.

Tests: governance integration tests; pipeline batch workflow end-to-end; conformance for OBA-005 R121–R161, OBS-001 Sections 11–20.

Milestone exit criterion: All 161 OBA-005 requirements have `status: tested` in `CONFORMANCE.md`. Full governance workflow (add domain, register agent, set steward, run health-check) completes via CLI.

**Phase 4 — Migration + Extensions (weeks 11–12)**

Deliverables: `oba.migrate` engine and placeholder `obs_1_0_to_1_1.py`, `oba.plugin` loader and sandbox, `oba brain migrate`, `oba.storage.graph` interface, Hypothesis property tests, `reference-datasets/` finalized, `CONFORMANCE.md` complete.

Tests: property test suite; migration idempotency tests; plugin isolation tests (bad plugin does not crash Brain).

Milestone exit criterion: `oba-ri 1.0.0` published to PyPI. `CONFORMANCE.md` shows 100% `status: tested` for all OBA-005 and OBS-001 requirements. The `conformance-brain/` reference dataset passes `verify --level=deep` with exit code 0.

---

## Section 22 — Packaging and Distribution

**PyPI package:** `oba-ri`. Installed as `pip install oba-ri`. CLI available immediately as `oba`.

**Dependency groups:**
```toml
[project.optional-dependencies]
git   = ["gitpython>=3.1"]            # Included in default install
sql   = ["sqlalchemy>=2.0", "psycopg2-binary"]
graph = ["neo4j>=5.0"]
dev   = ["pytest", "hypothesis", "ruff", "mypy", "pytest-cov"]
```
Default install (`pip install oba-ri`) includes `gitpython`. SQL and graph adapters require explicit extras. `dev` is for contributors only.

**Environment variables:**

| Variable | Default | Description |
|---|---|---|
| `OBA_BRAIN_PATH` | `.` | Default Brain root |
| `OBA_ADAPTER` | `git` | Storage adapter: `git`, `sql`, `graph` |
| `OBA_DB_URL` | — | SQLAlchemy URL (required if `OBA_ADAPTER=sql`) |
| `OBA_LOG_LEVEL` | `INFO` | Logging level |
| `OBA_LOG_FILE` | — | Log file path (default: stderr) |
| `OBA_LOG_FORMAT` | `json` | `json` or `pretty` |

No config files. All configuration is via environment variables or CLI flags.

**Version string format:** `oba.__version__` returns `"1.0.0 [OBA-005 v1.0-patch1, OBS-001 v1.0]"`. The bracketed section is the specification version pinned in this RI release. Consumers can parse it to verify specification compatibility.

**`CONFORMANCE.md` format (machine-readable YAML front-matter):**
```yaml
---
ri_version: "1.0.0"
oba_version: "1.0-patch1"
obs_version: "1.0"
requirements:
  - id: "R1"
    spec: "OBA-005"
    status: tested         # implemented | tested | deferred
    test_file: "tests/conformance/test_oba005.py"
    test_function: "test_r1_oba_version_required"
  - id: "OBS-S3"
    spec: "OBS-001"
    status: tested
    test_file: "tests/conformance/test_obs001.py"
    test_function: "test_obs_s3_canonical_directory_structure"
---
```

The nightly CI job parses this file and fails if any requirement has `status: deferred`. This ensures the conformance claim is always current.

---

*RI-001 — OBA Reference Implementation Architecture  
Version 1.0 — Status: Draft*
