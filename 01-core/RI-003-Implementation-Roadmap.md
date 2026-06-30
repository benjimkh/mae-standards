# RI-003 — OBA Reference Implementation Roadmap

**Document type:** Implementation Roadmap  
**Package:** `oba-ri` (PyPI)  
**CLI:** `oba`  
**Language:** Python 3.11+  
**License:** Apache 2.0  
**Status:** Pre-alpha  
**Specification basis:** OBA v1.0-patch1 · OBS-001 v1.0  
**Related documents:** RI-001 (Architecture), RI-002 (Engineering Execution Plan)

---

## Purpose

This document is the public-facing milestone roadmap for `oba-ri`, the reference implementation of OBA v1.0-patch1. It defines what each release delivers, its binary Definition of Done, its dependencies on prior milestones, and the engineering effort required.

RI-001 defines the architecture. RI-002 defines the internal engineering execution plan. This document is what contributors, adopters, and evaluators read to understand where `oba-ri` is and where it is going.

Each milestone is **independently releasable** — it produces a working, installable version of `oba-ri` with a stable subset of the full feature set. Organizations that need only Brain initialization and verification can stop at Milestone 1. Those that need the full population pipeline proceed to Milestone 6. Full conformance certification requires Milestone 7.

---

## Dependency Graph

```
M0 (Foundation)
  └─► M1 (Brain Init)
        └─► M2 (Write Gate)
              └─► M3 (Workspace)
                    └─► M4 (Verification)
                          └─► M5 (KSPort)
                                └─► M6 (Population Tooling)
                                      └─► M7 (Conformance)
                                            └─► M8 (v1.0 Stable)
```

The dependency chain is linear. Each milestone requires all prior milestones to be complete. There are no parallel tracks — this is by design: `oba-ri` is a reference implementation, not a production-optimized system, and correctness at each layer must be proven before building the next.

---

## Milestone 0 — Foundation

**Release:** `oba-ri v0.0.1-alpha`  
**Target:** Month 1–2  
**Depends on:** Nothing  

### What It Delivers

The foundation layer: core types, error handling, and the two primitive operations every subsequent milestone depends on — KoId generation and content hashing.

**CLI:**
- `oba --version` — prints package version and exits 0
- `oba doctor` — checks system prerequisites; prints a PASS/FAIL checklist; always exits 0

**KoId Generation:**
- Format: `{ko_type}-{slug}-{YYYYMMDD}-{seq}`
- `ko_type`: entity | claim | relationship | evidence | inference
- `slug`: lowercase alphanumeric, hyphens only, derived from primary name field
- `YYYYMMDD`: commit date in UTC
- `seq`: zero-padded 3-digit sequence within the batch
- Example: `entity-pars-filmnet-20260625-001`

**Content Hashing:**
- SHA-256 of all content fields, excluding the `_obs` block
- Deterministic: same content always produces same hash
- Circular-dependency-safe: `_obs.content_hash` field is excluded before hashing

**Exception Hierarchy:**
- `ObaError` (base)
- `BrainNotFoundError`
- `SchemaValidationError`
- `WriteGateError`
- `StorageError`
- `IntegrityError`
- `VersionMismatchError`
- `ConformanceError`
- `UsageError`

**Pydantic Models:**
- `KnowledgeObjectBase` — shared fields: `ko_id`, `ko_type`, `domain`, `version`, `status`, `owner`, `steward`, `trust`, `_obs`
- `EntityKO(KnowledgeObjectBase)` — `name`, `name_fa?`, `aliases`, `entity_type`, `subtype`, `description`, `attributes`
- `ClaimKO(KnowledgeObjectBase)` — `subject_ko_id`, `predicate`, `object`, `object_ko_id?`, `statement`, `valid_from?`, `valid_until?`, `confidence`
- `RelationshipKO(KnowledgeObjectBase)` — `from_ko_id`, `relationship_type`, `to_ko_id`, `description`
- `EvidenceKO(KnowledgeObjectBase)` — `source_type`, `content`, `content_hash`, `collected_at`, `collected_by`
- `InferenceKO(KnowledgeObjectBase)` — `conclusion`, `premises`, `reasoning_type`, `inference_depth`, `reasoning_chain`

**Exit Code Registry:**

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Operation failed |
| 2 | Integrity violation |
| 3 | Brain not found |
| 4 | Schema error |
| 5 | Storage error |
| 6 | Version mismatch |
| 7 | Plugin error |
| 8 | Spec error (implementation bug) |
| 64 | Usage error (bad arguments) |

### Definition of Done

`oba doctor` exits 0 on a clean Python 3.11+ system with git installed. `oba --version` prints a valid semver string. All Pydantic models validate correct KOs and reject invalid ones in unit tests. KoId generation produces deterministic, correctly-formatted IDs. SHA-256 content hash is stable across invocations for identical inputs.

### Resource Estimate

3–4 engineering weeks (2-person team).

---

## Milestone 1 — Brain Init

**Release:** `oba-ri v0.1.0-alpha`  
**Target:** Month 2–3  
**Depends on:** Milestone 0  

### What It Delivers

The ability to create a new OBA Brain that fully conforms to OBS-001 v1.0, and verify its structural integrity.

**CLI:**
- `oba init <brain-name> [--path PATH] [--domains DOMAIN,...]` — creates full OBS-001 directory structure; generates `brain.manifest.yaml` with a UUID4 `brain_id`; generates governance file templates with `[REQUIRED]` placeholders; runs `oba verify --level=fast` automatically on completion
- `oba verify --level=fast [--brain PATH]` — structure check: required directories exist, `brain.manifest.yaml` is valid YAML with required fields, governance files exist, no `.cko.yaml` files outside `_workspace/`; exits 0 on clean, 1 with violation list, 3 if brain not found
- `oba domain add <name> [--description TEXT] [--steward NAME]` — creates `{domain}/entity/claim/relationship/evidence/inference/` directories; appends domain entry to `_governance/domain-registry.yaml`
- `oba domain list [--brain PATH]` — tabular output: domain name, steward, KO count, status

**Brain Structure Created by `oba init`:**
```
{brain-name}/
├── brain.manifest.yaml
├── .gitignore
├── _governance/
│   ├── steward.yaml
│   ├── domain-registry.yaml
│   ├── authority-registry.yaml
│   ├── agent-registry.yaml
│   ├── health-log.md
│   ├── dispute-log.md
│   └── CONFORMANCE.md
├── _workspace/
│   ├── _pending/
│   ├── _rejected/
│   └── _deferred/
├── _index/
│   ├── entity-index.yaml
│   ├── claim-index.yaml
│   ├── relationship-index.yaml
│   ├── evidence-index.yaml
│   └── inference-index.yaml
├── _raw/
└── _extensions/
```

### Definition of Done

`oba init my-brain && cd my-brain && oba verify --level=fast` exits 0. `oba init` on an existing non-empty directory exits 64. `oba domain add engineering` creates the correct subdirectory tree and updates domain-registry.yaml.

### Resource Estimate

3–4 engineering weeks.

---

## Milestone 2 — Write Gate

**Release:** `oba-ri v0.2.0-alpha`  
**Target:** Month 3–4  
**Depends on:** Milestone 1  

### What It Delivers

The core quality enforcement mechanism. No KO enters the Brain except through the Write Gate. The Write Gate is implemented as seven pure functions with dependency injection via `WriteGateContext`.

**Write Gate Steps:**

| Step | Function | Decision |
|------|----------|----------|
| 1 | `classify_intent(ko, ctx)` | Is this new, update, or already exists? |
| 2 | `check_deduplication(ko, ctx)` | Does a KO with this slug or alias already exist? |
| 3 | `detect_conflicts(ko, ctx)` | Does this contradict existing claims? |
| 4 | `classify_action(ko, ctx)` | CREATE / UPDATE / SUPERSEDE / DISPUTE / NO_ACTION |
| 5 | `validate_schema(ko, ctx)` | All required fields present? Enum values valid? Trust in range? |
| 6 | `validate_relationships(ko, ctx)` | All referenced KoIds resolve? No circular inference chains? |
| 7 | `write_and_emit(ko, ctx)` | Atomic write to domain path; emit WriteEvent |

**`WriteGateContext`** (dependency injection bundle):
- `clock`: callable returning UTC datetime (injectable for testing)
- `brain_path`: Path to Brain root
- `ko_registry`: read-only view of committed KOs
- `domain_registry`: loaded domain-registry.yaml
- `authority_registry`: loaded authority-registry.yaml

**`WriteResult`:**
- `action_taken`: CREATE | UPDATE | SUPERSEDE | DISPUTE | NO_ACTION
- `ko_id`: assigned KoId (if written)
- `warnings`: list of non-fatal issues
- `conflicts`: list of detected conflicts (for DISPUTE action)

### Definition of Done

Write Gate rejects: malformed KOs (missing required fields), duplicate entity slugs, circular inference chains (A → B → A). Write Gate accepts: valid KOs and writes them atomically to the correct domain path. On step failure, no partial write occurs. All seven steps have 100% unit test coverage with both passing and failing cases.

### Resource Estimate

4–5 engineering weeks.

---

## Milestone 3 — Workspace

**Release:** `oba-ri v0.3.0-alpha`  
**Target:** Month 4–5  
**Depends on:** Milestone 2  

### What It Delivers

The mandatory staging layer between extraction and Brain commit. Every proposed KO spends time in the workspace before steward approval.

**`CandidateKO` Model:**
- All fields specified in OBS-001 §3a: `candidate_id`, `status`, `batch_id`, `created_at`, `proposed_ko`, `extraction`, `evidence`, `proposed_relationships`, `confidence`, `similar_kos`, `duplicate_probability`, `steward`
- `CandidateKO` is NOT a subclass of `KnowledgeObjectBase`

**`WorkspaceAdapter` ABC + `FileWorkspaceAdapter`:**
- `write_candidate(candidate)` → `candidate_id`
- `get_candidate(candidate_id)` → `CandidateKO`
- `list_pending(batch_id?)` → `list[CandidateKO]`
- `list_rejected()` → `list[CandidateKO]`
- `list_deferred()` → `list[CandidateKO]`
- `approve(candidate_id, reviewed_by, notes?)` — calls Write Gate internally; on pass, moves `.cko.yaml` to domain path as `.ko.yaml`
- `reject(candidate_id, reviewed_by, notes)` — notes required; archives to `_rejected/`
- `merge(candidate_id, target_ko_id, reviewed_by, notes)` — creates supersession record
- `defer(candidate_id, reviewed_by, notes?)` — moves to `_deferred/`
- `check_similarity(candidate)` → `list[SimilarKO]`
- `batch_review_summary(batch_id)` → `BatchReviewSummary`

**CLI (`oba workspace`):**
- `oba workspace list [--batch BATCH_ID] [--status pending|approved|rejected|deferred|all]`
- `oba workspace show <candidate-id>`
- `oba workspace review [--batch BATCH_ID]` — interactive TUI; keyboard: a=approve, r=reject, m=merge, d=defer, e=edit, ?=help
- `oba workspace approve <candidate-id> [--notes TEXT]`
- `oba workspace reject <candidate-id> --notes TEXT`
- `oba workspace merge <candidate-id> --into <ko-id> [--notes TEXT]`
- `oba workspace defer <candidate-id> [--notes TEXT]`
- `oba workspace stats [--batch BATCH_ID]`

**WorkspaceError subtypes:** `CandidateNotFound`, `WorkspaceBypass`, `ApprovalWithoutReview`, `RejectionWithoutReason`, `StaleDeferred`

### Definition of Done

Full review cycle works end-to-end: `oba workspace approve` triggers Write Gate and on success moves the KO to the correct Brain domain path; the `.cko.yaml` file no longer exists in `_pending/`. `oba workspace reject` without `--notes` exits 64. `oba workspace review` TUI renders all pending candidates and accepts keyboard input for all six actions.

### Resource Estimate

5–6 engineering weeks.

---

## Milestone 4 — Verification

**Release:** `oba-ri v0.4.0-alpha`  
**Target:** Month 5–6  
**Depends on:** Milestone 3  

### What It Delivers

Full Brain integrity verification at three levels, automated index management, and the commit/health workflow.

**`oba verify` — Three Levels:**

| Level | Checks | Target Runtime |
|-------|--------|---------------|
| `--level=fast` | Directory structure, required files, manifest YAML validity, no `.cko.yaml` outside `_workspace/` | <1 second |
| `--level=full` | Fast + Pydantic schema validation of all `.ko.yaml` files + index accuracy (count and entry consistency) | <30 seconds |
| `--level=deep` | Full + relationship graph integrity (all referenced KoIds resolve) + circular reference detection + workspace: no candidates deferred >30 days | <5 minutes |

**Additional CLI:**
- `oba health [--update]` — display current health metrics from health-log.md; with `--update`, runs full measurement and appends new row to health-log.md
- `oba stats` — KO count by type, KO count by domain, relationship count by type, trust score distribution (P5/P25/P50/P75/P95), orphan count, open dispute count
- `oba commit [--message TEXT] [--batch BATCH_ID]` — verifies no `.cko.yaml` files in Brain domain paths; runs `oba verify --level=full`; on pass, runs `git add -A && git commit`; updates health-log.md entry

**Index Management:** Every Write Gate commit atomically updates the five index files (`_index/*.yaml`). Index update is part of Step 7 (write_and_emit). `oba verify --level=full` detects and reports any index/file divergence.

### Definition of Done

`oba verify --level=deep` exits 0 on a freshly initialized Brain with one valid committed KO. `oba verify --level=deep` exits 1 with a specific violation message when: a `.cko.yaml` file exists outside `_workspace/`; a relationship references a non-existent KoId; an index count does not match actual file count. `oba commit` refuses to run if `oba verify --level=full` fails.

### Resource Estimate

4–5 engineering weeks.

---

## Milestone 5 — KSPort

**Release:** `oba-ri v0.5.0-alpha`  
**Target:** Month 6–8  
**Depends on:** Milestone 4  

### What It Delivers

The network-accessible interface for external agents to read and write the Brain. KSPort is the OBA-005 §6 protocol; this milestone implements it as an HTTP/JSON API.

**KSPort Read Interface:**
- `get_ko(ko_id)` → `KnowledgeObjectBase`
- `search(query, filters?, pagination?)` → `SearchResult`
- `traverse_subgraph(ko_id, depth?, relationship_types?)` → `SubgraphResult`
- `list_kos(domain?, ko_type?, pagination?)` → `PaginatedList`

**KSPort Write Interface:**
- `write_ko(proposed_ko, caller_context)` → `WriteResult` — delegates to Write Gate; no write bypasses the gate

**HTTP/JSON Binding (FastAPI):**
- `GET /kos/{ko_id}`
- `POST /kos/search`
- `GET /kos/{ko_id}/subgraph`
- `GET /kos`
- `POST /kos` — write, passes through Write Gate

**Authentication:** API key via `Authorization: Bearer {key}` header. Keys registered in `agent-registry.yaml`. Unauthenticated requests → 401. Agents attempting writes outside their registered domains → 403.

**Observable Event Stream:**
- `oba events [--since TIMESTAMP]` — streams Write Gate commit events as newline-delimited JSON
- `GET /events` — SSE stream

**Additional CLI:**
- `oba export [--format yaml|json|csv] [--domain DOMAIN] [--type TYPE] [--output PATH]`
- `oba backup [--output PATH]` — git bundle + governance snapshot + index snapshot → single `.oba-backup` file

**`StorageAdapter` ABC:** Abstract interface for git/SQL/graph backends. `FileStorageAdapter` is the reference implementation. Enables future backends without changing the Write Gate or KSPort.

### Definition of Done

External Python script can instantiate an `oba-ri` KSPort client, read a KO by ID, and write a valid KO via HTTP. `oba export --format json` produces valid JSON parseable by `json.loads()`. `oba backup` produces a file that can be unpacked to a working Brain.

### Resource Estimate

6–7 engineering weeks.

---

## Milestone 6 — Population Tooling

**Release:** `oba-ri v0.6.0-alpha`  
**Target:** Month 8–10  
**Depends on:** Milestone 5  

### What It Delivers

The automated knowledge extraction tooling: Stage 0 Public Knowledge Harvest and Stage 4 Candidate KO Extraction from transcripts. Requires an LLM API key (defaults to any OpenAI-compatible endpoint).

**`oba interview harvest`:**
- `--role ROLE` — interview role (e.g. cto, backend-lead, pm)
- `--org NAME` — organization name for search context
- `--scope DOMAINS` — comma-separated domain list
- `--output PATH` — output directory for Draft Profile + Harvest Log + Briefing
- Searches P1 sources: official website, LinkedIn, App Store/Play Store, GitHub, press releases, job postings, API docs
- Searches P2 sources: public talks, review sites, architecture blogs
- Produces: `draft-profile.md`, `harvest-log.yaml`, `pre-interview-briefing.md`
- Candidate KOs in Draft Profile are NOT automatically written to workspace; they require explicit extraction after the interview

**`oba populate extract`:**
- `--transcript PATH` — path to interview transcript (text file or directory of text files in `_raw/`)
- `--draft-profile PATH` — path to Draft Profile from Stage 0 (optional but recommended)
- `--output PATH` — writes `.cko.yaml` files here (typically `_workspace/_pending/batch-{date}-{seq}/`)
- `--batch-id ID` — explicit batch ID; auto-generated if omitted
- For each candidate KO: sets `extraction.source_ref`, `extraction.transcript_ref`, `extraction.rationale`, `evidence`, `duplicate_probability`, `similar_kos`
- Similarity check runs against Brain entity index automatically

**Harvest Log schema** (YAML): `session_id`, `harvested_at`, `role`, `sources_searched` (list with status: found/empty/unavailable), `candidate_ko_count`, `duration_seconds`, `agent_id`.

### Definition of Done

Full Stage 0 → Stage 4a → workspace review cycle completes for a real organization without manual intervention between stages. `oba interview harvest --role cto --org acme` produces a Draft Profile with ≥5 Candidate KOs from real public sources. `oba populate extract` from a 2000-word interview transcript produces ≥3 `.cko.yaml` candidates with non-null rationale and evidence. Duplicate probability is non-zero for a candidate that matches an existing Brain entity.

### Resource Estimate

7–9 engineering weeks.

---

## Milestone 7 — Conformance

**Release:** `oba-ri v1.0.0-rc1`  
**Target:** Month 10–12  
**Depends on:** Milestone 6  

### What It Delivers

Machine-verifiable conformance certification against all 161 OBA-005 normative requirements and all OBS-001 structure requirements.

**`oba test-conformance`:**
- Runs all conformance tests against the current Brain
- Reads and updates `_governance/CONFORMANCE.md` with `status: implemented | tested | deferred` per requirement
- Produces: conformance report (terminal + optional JSON/HTML)
- `--ci` flag: suppresses interactive output; exits 0 only if ALL requirements are `status: tested`

**CONFORMANCE.md Machine Format:**
```yaml
requirement_id: "OBA-005-R001"
text: "Every KO MUST have a ko_id in the format {ko_type}-{slug}-{YYYYMMDD}-{seq}"
status: tested       # implemented | tested | deferred
test_ref: "test_conformance.py::test_ko_id_format"
last_verified: "2026-10-01"
```

**Coverage:** All 161 OBA-005 normative requirements (R1–R161, post-patch1). All OBS-001 structure invariants. All Write Gate step contracts. All workspace boundary invariants.

**CI Integration:**
```yaml
# .github/workflows/oba-conformance.yml
- run: oba test-conformance --ci
```

### Definition of Done

`oba test-conformance --ci` exits 0 on the Filmnet Brain (the reference production Brain) with all 161 OBA-005 requirements reporting `status: tested`. Exits 1 with a list of failing requirement IDs on a Brain with a known defect.

### Resource Estimate

5–6 engineering weeks.

---

## Milestone 8 — v1.0 Stable

**Release:** `oba-ri v1.0.0`  
**Target:** Month 12–14  
**Depends on:** Milestone 7  

### What It Delivers

The stable, production-ready release of `oba-ri`. All prior milestone features are stabilized, documented, and packaged for distribution.

**Deliverables:**
- PyPI release: `pip install oba-ri` installs `v1.0.0` with correct classifiers (`Development Status :: 5 - Production/Stable`, `Topic :: Software Development :: Libraries`)
- Docker image: `ghcr.io/oba/oba-ri:1.0.0` and `ghcr.io/oba/oba-ri:latest`
- Full documentation: every CLI command documented with examples
- Migration guide: upgrading from any pre-v1.0 alpha/RC to v1.0.0
- CHANGELOG: complete history of changes per milestone
- Verified on: macOS 14+, Ubuntu 22.04+, Windows 11 (WSL2)

### Definition of Done

`pip install oba-ri` on a clean Python 3.11 virtualenv installs without errors. `oba doctor` exits 0. `oba init test-brain && oba verify --level=fast` exits 0. `oba test-conformance --ci` exits 0. Docker image runs `oba doctor` without errors. No open P0 or P1 bugs.

### Resource Estimate

4–5 engineering weeks (stabilization, documentation, packaging).

---

## Resource Summary

| Milestone | Release | Month | Eng-Weeks (2 seniors) |
|-----------|---------|-------|----------------------|
| 0 — Foundation | v0.0.1-alpha | 1–2 | 3–4 |
| 1 — Brain Init | v0.1.0-alpha | 2–3 | 3–4 |
| 2 — Write Gate | v0.2.0-alpha | 3–4 | 4–5 |
| 3 — Workspace | v0.3.0-alpha | 4–5 | 5–6 |
| 4 — Verification | v0.4.0-alpha | 5–6 | 4–5 |
| 5 — KSPort | v0.5.0-alpha | 6–8 | 6–7 |
| 6 — Population Tooling | v0.6.0-alpha | 8–10 | 7–9 |
| 7 — Conformance | v1.0.0-rc1 | 10–12 | 5–6 |
| 8 — v1.0 Stable | v1.0.0 | 12–14 | 4–5 |
| **Total** | | **14 months** | **41–51 weeks** |

---

## Release Criteria

A milestone is releasable when ALL of the following are true:

1. All unit tests for this milestone's features pass (`pytest -x`)
2. `oba verify --level=fast` exits 0 on the brain-template Brain
3. All CLI commands for this milestone produce correct output on the test fixtures
4. Documentation exists for every new command (help text + at least one example)
5. No open P0 bugs (data corruption, incorrect Write Gate decisions, false conformance reports)
6. CHANGELOG entry exists for this version
7. Prior milestone's DoD is still met (no regression)

---

## What Is NOT in Scope for v1.0

The following capabilities are explicitly deferred. They require either specification extensions (beyond OBA v1.0-patch1) or infrastructure beyond the reference implementation's scope:

| Deferred Feature | Reason |
|-----------------|--------|
| Brain Federation | Requires OBA-005 federation spec (not yet written) |
| Multi-Brain queries | Depends on federation |
| Advanced LLM integrations (agents, reasoning) | Out of scope for reference impl; use KSPort |
| Web UI / dashboard | BOD v1 spec exists; HTML impl is separate product |
| Cloud-hosted Brain service | Infrastructure product, not reference impl |
| Real-time collaboration | Requires CRDT or operational transform layer |
| SQL/Graph storage backends | `StorageAdapter` ABC enables this; not in reference impl |
| Role-based access control (RBAC) | Beyond API key auth; deferred to v1.1 |
| Automated KO expiration | Health tooling exists; automated expiry deferred |

---

## Versioning Policy

`oba-ri` follows [Semantic Versioning 2.0.0](https://semver.org/).

- **Pre-alpha** (`v0.x.x-alpha`): No stability guarantees. `.ko.yaml` schemas may change between minor versions.
- **Release Candidate** (`v1.0.0-rcN`): Brain format is frozen. CLI interface is frozen. Bug fixes only.
- **Stable** (`v1.0.0+`): Full backwards compatibility within the major version. `brain.manifest.yaml` files written by v1.0.0 are readable by all future v1.x.x releases.

The OBA specification (v1.0-patch1) is frozen independently of the `oba-ri` release cycle. Future OBA specification versions produce new `oba-ri` major versions.

---

*RI-003 — OBA Reference Implementation Roadmap  
Version 1.0 — Status: Normative*
