# OBA Brain Storage Specification (OBS)
## Version 1.0

**Document type:** Storage and Organization Standard  
**Companion standard:** OBA-005-Core-Metamodel-Specification v1.0-patch1  
**Status:** Normative — Version 1.0  
**Scope:** All OBA Brain implementations

---

## Section 1 — Scope and Relationship to OBA

### 1.1 What OBS Specifies

OBS defines the physical and logical organization of every OBA Brain: directory layout, file formats, naming conventions, identifier generation, versioning, integrity verification, import/export packaging, backup layout, federation data structures, the extension mechanism, and migration procedures.

OBS does NOT specify: Knowledge Object semantics, the Write Gate protocol, trust scoring formulas, governance role definitions, agent behavior, or conformance certification procedures. Those are defined in OBA-005.

### 1.2 The OBA / OBS / Implementation Stack

Three layers govern every OBA Brain deployment:

| Layer | Document | Governs |
|-------|----------|---------|
| **OBA** | OBA-005 | What knowledge is, how it is validated, trusted, and governed |
| **OBS** | This document | How a Brain is stored, organized, named, and verified |
| **Implementation** | Vendor-specific | The concrete technology (Git, PostgreSQL, Neo4j, vector DB, etc.) |

OBS is to OBA as a POSIX filesystem layout is to an operating system: the OS defines the semantics of processes and files; the filesystem layout defines where `/etc`, `/usr`, and `/var` live and what invariants they maintain. An OBA implementation operates on an OBS-conformant Brain the way an application operates on a POSIX filesystem.

The same OBA Brain MUST be portable across implementations without changing its logical organization. A Brain exported from a Git-backed implementation MUST be importable into a SQL-backed implementation. This portability guarantee is the primary design constraint of OBS.

### 1.3 Conformance

**OBS-conformant Brain**: A Brain whose storage layout, file formats, naming conventions, and governance artifacts satisfy all MUST requirements in this specification and passes `brain verify --level=full` with zero violations.

**OBS-compatible implementation**: A software system that can read, write, verify, import, and export OBS-conformant Brains.

OBS version: **1.0**. Cited as `obs_version: "1.0"` in all governed files.

---

## Section 2 — Logical Brain Model

### 2.1 Brain Identity

A Brain is identified by three coordinates:

**`brain_id`**: A composite identifier in the form `{slug}#{uuid4}`. The slug is a human-readable, stable, lowercase-hyphenated name (e.g., `filmnet-brain`). The UUID4 is generated once at Brain creation and never changes. The slug is the display identifier; the UUID4 is the authoritative machine identifier. If two Brains share the same slug, their UUID4s distinguish them. Format: `^[a-z][a-z0-9-]{1,31}#[0-9a-f-]{36}$`.

**`brain_version`**: Semantic version string (`MAJOR.MINOR.PATCH`) of the Brain's schema and governance model. Incremented on governance changes; NOT incremented on KO writes. A Brain at version 1.2.0 has had its governance model changed twice since initial publication.

**`oba_version`** and **`obs_version`**: The versions of OBA-005 and OBS that this Brain conforms to. Recorded in `brain.manifest.yaml` and in every KO file.

### 2.2 Brain Contents

A Brain contains exactly seven logical partitions:

| Partition | Physical location | Mutability | Authoritative? |
|-----------|------------------|------------|---------------|
| Domains | `{domain}/` | Append-only KOs; governance files mutable | Yes |
| Governance artifacts | `_governance/` | Mutable by authorized actors | Yes |
| Raw sources | `_raw/` | Append-only | Yes |
| Derived indexes | `_index/` | Fully regenerable | No — never authoritative |
| Imported foreign KOs | `_imported/` | Append-only | No — foreign authoritative |
| Extensions | `_extensions/` | Per-extension rules | Extension-defined |
| Candidate KO Workspace | `_workspace/` | Mutable until approved | No — staging only |

**Candidate KO Workspace** is a mandatory staging partition. Every proposed KO extracted from any source MUST reside in `_workspace/` as a `.cko.yaml` file before steward review. No `.cko.yaml` file is a committed Brain KO. Files in `_workspace/` do not appear in Brain indexes and carry no trust weight until approved and converted to `.ko.yaml`.

**Domains** are named knowledge partitions. Each domain is a governed namespace with a named Steward, a write policy, a classification floor, and a registered glossary. Domain slugs are permanent; a domain is never renamed (a new domain may supersede an old one, but the old directory remains).

**Raw sources** are the input documents from which KOs are extracted: interview transcripts, PDFs, system exports. They are stored verbatim and never modified. They are the provenance anchor for every KO.

**Derived indexes** are computed views over primary content. Every file in `_index/` MUST be regenerable by scanning the KO files alone. Implementations MUST NOT use `_index/` as the authoritative source for any query. Index files are an optimization, not a record.

---

## Section 3 — Canonical Directory Structure

Every OBS-conformant Brain MUST conform to the following layout. Paths marked MUST exist before the Brain is considered initialized. Additional files and directories are permitted only within `_extensions/` or within domain subdirectories, subject to Section 15.

```
{brain-root}/
├── brain.manifest.yaml              # MUST. Brain identity, versions, domains, governance.
├── brain.index.yaml                 # MUST. KO counts by type and domain. Derived; kept current.
├── BRAIN.md                         # MUST. Human-readable overview. Informative, not normative.
│
├── _governance/
│   ├── authority-registry.yaml      # MUST. All authoritative roles and levels.
│   ├── domain-registry.yaml         # MUST. All registered domains.
│   ├── agent-registry.yaml          # MUST. All registered agents (OBA-005 §14).
│   ├── oba-manifest.md              # MUST. OBA compliance manifest (OBA-005 R155).
│   ├── health-log.md                # MUST. Append-only weekly health entries.
│   └── stewards/
│       └── {domain}.steward.yaml    # MUST — one per domain.
│
├── _raw/
│   ├── sources.index.yaml           # MUST. Index of all raw sources with metadata.
│   └── {source-id}/                 # One directory per source document.
│       ├── source.meta.yaml         # MUST per source. Type, date, participants, pipeline_batch.
│       └── {original-filename}      # The raw file. Never modified after storage.
│
├── _index/                          # All files here are derived and regenerable.
│   ├── ko-by-type.yaml
│   ├── ko-by-domain.yaml
│   ├── ko-by-status.yaml
│   ├── relationship-graph.yaml
│   └── search-hints.yaml
│
├── _imported/                       # Cross-Brain KOs. Created on first federation import.
│   └── {source-brain-slug}/
│       └── {ko-type}/
│           └── {ko-id}.ko.yaml      # Foreign KO, original content preserved.
│
├── _extensions/
│   ├── extensions.manifest.yaml     # MUST. May contain an empty extensions list.
│   └── {extension-name}/            # One directory per declared extension.
│
├── _workspace/                      # MUST. Candidate KO staging area. Not the Brain.
│   ├── _pending/                    # Candidates awaiting steward review.
│   │   └── {batch-id}/             # One directory per extraction batch.
│   │       └── {cko-id}.cko.yaml   # Candidate KO file. Mutable until decision.
│   ├── _rejected/                   # Archive of rejected candidates. NEVER deleted.
│   │   └── {cko-id}.cko.yaml       # Rejected candidate with steward rationale.
│   └── _deferred/                   # Candidates deferred for future review.
│       └── {cko-id}.cko.yaml
│
└── {domain}/                        # One directory per registered domain.
    ├── domain.manifest.yaml         # MUST per domain.
    ├── domain.glossary.yaml         # MUST per domain. May be empty.
    └── {ko-type}/                   # One subdirectory per KO type present.
        └── {ko-id}.ko.yaml          # One file per Knowledge Object.
```

### 3.1 Directory Invariants

**`_raw/`** is append-only. Files MUST NOT be modified or deleted once written. An implementation that detects a changed hash on a raw source file MUST treat it as a Brain integrity violation.

**`_index/`** is derived. Implementations MUST NOT use any file in `_index/` as an authoritative source for KO content, relationship data, or governance state. All authoritative queries go to KO files and `_governance/` files. Index files MAY be absent; their absence is a warning, not a violation.

**`_governance/`** is the single source of truth for Brain governance state. Modifications to governance files MUST be performed by authorized actors (Brain Steward or Domain Steward for their respective domains) and MUST be logged.

**`_extensions/`** MUST NOT contain any file whose path shadows or overrides an OBS-defined path. An extension MUST NOT create a directory at the Brain root whose name does not begin with `_extensions/`. An implementation that discovers a root-level directory not defined in this specification and not within `_extensions/` MUST log a structural warning.

**`_workspace/`** is the mandatory Candidate KO staging area. Its three subdirectories (`_pending/`, `_rejected/`, `_deferred/`) MUST exist once the Brain has received any extraction batch. `_rejected/` is an append-only archive — rejected candidate files MUST NOT be deleted. Git tracking of `_workspace/` is required; organizations MAY exclude `_pending/` from `main` via `.gitignore` but MUST commit `_rejected/` to `main` for institutional memory. The presence of any `.cko.yaml` file outside `_workspace/`, or any `.ko.yaml` file inside `_workspace/`, is a structural violation.

**`{domain}/`** directories MUST match exactly the slugs registered in `_governance/domain-registry.yaml` and listed in `brain.manifest.yaml`. A directory in the Brain root that is not a registered domain and is not one of the six reserved names (`_governance`, `_raw`, `_index`, `_imported`, `_extensions`, `_workspace`) is a structural violation.

---

## Section 3a — Candidate KO Workspace (`_workspace/`)

### 3a.1 Purpose

The `_workspace/` directory is the mandatory staging area for all proposed Knowledge Objects before steward approval. It enforces the invariant that **nothing enters the Brain without passing through human review**. Files in `_workspace/` are:

- Mutable (unlike committed `.ko.yaml` files, which are immutable)
- Unindexed (they do not appear in `_index/` files)
- Non-authoritative (they carry no trust weight in any Brain query)
- Temporary (they exist only until a steward decision is rendered)

### 3a.2 Physical Layout

```
_workspace/
├── _pending/
│   └── {batch-id}/                  # One directory per extraction batch.
│       └── {cko-id}.cko.yaml        # Candidate KO file awaiting review.
├── _rejected/                       # Permanent archive. Files MUST NOT be deleted.
│   └── {cko-id}.cko.yaml            # Rejected candidate with steward rationale.
└── _deferred/                       # Revisit queue.
    └── {cko-id}.cko.yaml            # Deferred candidate.
```

**Batch ID format:** `batch-{YYYYMMDD}-{seq}` — one batch per extraction session. A single interview or harvest run produces one batch.

**Candidate KO file naming:** `cko-{YYYYMMDD}-{seq}.cko.yaml`. The `.cko.yaml` extension is reserved exclusively for workspace files and MUST NOT be used for committed KOs.

### 3a.3 Candidate KO Schema (`.cko.yaml`)

Every Candidate KO file MUST contain all of the following fields:

```yaml
candidate_id: "cko-{YYYYMMDD}-{seq}"       # MUST. Matches file name prefix.
status: pending                              # MUST. Enum: pending|approved|rejected|merged|split|deferred
batch_id: "batch-{YYYYMMDD}-{seq}"          # MUST.
created_at: "2026-06-25T10:00:00Z"          # MUST. ISO-8601 UTC.

proposed_ko:                                 # MUST. The full proposed KO content.
  ko_type: entity                            # MUST. One of the five OBA KO types.
  domain: company                            # MUST. Registered domain slug.
  # ... all fields appropriate to the ko_type

extraction:
  source_ref: string                         # MUST. Session ID or document ID.
  extracted_by: string                       # MUST. Agent ID or "knowledge-engineer".
  extracted_at: "ISO-8601"                   # MUST.
  rationale: string                          # MUST. Why this KO was extracted.
  transcript_ref: string                     # SHOULD. Timestamp or page reference.

evidence:                                    # MUST. Min 1 entry.
  - "Direct quote or observation supporting this KO"

proposed_relationships:                      # OPTIONAL.
  - type: string
    target_ko_id: string
    direction: from | to

confidence:                                  # MUST.
  raw: 0.0–1.0
  source_authority: 0.0–1.0
  evidence_quality: 0.0–1.0
  consistency: 0.0–1.0
  composite: 0.0–1.0

similar_kos:                                 # MUST. Empty list if none found.
  - ko_id: string
    similarity_score: 0.0–1.0
    reason: string

duplicate_probability: 0.0–1.0              # MUST.
merge_candidate: string | null              # OPTIONAL. ko_id to merge into.

steward:
  action: null                              # MUST be null until reviewed.
  notes: null                              # MUST be non-null on rejection.
  reviewed_by: null
  reviewed_at: null
  edit_applied: false
```

### 3a.4 Steward Actions

| Action | Resulting Status | File Disposition |
|--------|-----------------|------------------|
| **Approve** | `approved` | Converted to `.ko.yaml`, moved to domain path, committed to Brain |
| **Reject** | `rejected` | Archived to `_rejected/` with `steward.notes` required |
| **Merge** | `merged` | Combined with existing KO or another candidate; merged result enters Brain |
| **Split** | `split` | Produces two or more new `.cko.yaml` files in `_pending/`; original archived |
| **Edit** | `approved` | Steward modifies `proposed_ko` fields; edited version committed; edit logged |
| **Defer** | `deferred` | Moved to `_deferred/`; maximum deferral age is 30 days before P3 alert fires |

### 3a.5 Rejection Archive

`_workspace/_rejected/` is an append-only archive of negative knowledge — candidates that were proposed and found incorrect, outdated, confidential, or otherwise unsuitable. This archive:

- MUST be committed to git (not `.gitignore`d)
- MUST NOT have files deleted from it
- MAY be queried by the Write Gate to flag future candidates that are similar to previously rejected ones
- Provides institutional memory: what was considered and why it was excluded

### 3a.6 Git Tracking Policy

| Directory | `main` branch | Notes |
|-----------|--------------|-------|
| `_workspace/_rejected/` | MUST be committed | Institutional memory |
| `_workspace/_deferred/` | SHOULD be committed | Active review queue |
| `_workspace/_pending/` | MAY be excluded via `.gitignore` | Ephemeral staging; approved candidates are committed via their domain path |

Organizations operating a PR-based review workflow MAY keep `_pending/` on a `workspace` branch and merge approved candidates to `main` as pull requests. This is a governance pattern, not an OBS requirement.

### 3a.7 Workspace Lifecycle

```
Extraction Agent
      │
      ▼
_workspace/_pending/{batch-id}/{cko-id}.cko.yaml    ← status: pending
      │
      ├── Approve ──► domain/{ko-type}/{ko-id}.ko.yaml (committed to Brain)
      ├── Reject  ──► _workspace/_rejected/{cko-id}.cko.yaml
      ├── Merge   ──► merged into existing KO (committed) or another candidate
      ├── Split   ──► two new .cko.yaml files back in _pending/
      ├── Edit    ──► proposed_ko modified, then Approve path
      └── Defer   ──► _workspace/_deferred/{cko-id}.cko.yaml
```

---

## Section 4 — Knowledge Object Storage Format

### 4.1 Primary Format

The canonical KO file format is YAML. File extension: `.ko.yaml`. Each file contains exactly one KO. No multi-document YAML (no `---` separators). No binary YAML. UTF-8 encoding. No BOM. LF line endings. 2-space indentation. No tabs.

### 4.2 Canonical KO File Structure

```yaml
oba_version: "1.0-patch1"
obs_version: "1.0"
ko_type: entity
ko_id: entity-payments-service-20260625-0001
brain_id: "filmnet-brain#550e8400-e29b-41d4-a716-446655440000"
created_by: agent-pa-filmnet-v1
committed_at: "2026-06-25T09:00:00Z"
owner: cto
authoritative_role: cto
status: active
tier: 1
memory_type: declarative
classification: internal
domain: engineering
confidence: 0.88
valid_from: "2026-06-25"
tags:
  - payments
  - service
  - backend
related:
  - entity-billing-domain-20260601-0003
  - claim-payments-sla-20260625-0041
# — Entity-specific fields —
entity_type: "OBA:System"
name: Payments Service
description: >
  Core payment processing microservice. Handles all billing transactions,
  subscription lifecycle events, and payment gateway integration.
aliases:
  - pay-svc
  - payments-api
_obs:
  committed_at_utc: "2026-06-25T09:00:00Z"
  source_ref: "src-20260624-001:14:32"
  pipeline_batch: "batch-2026-W26-001"
  content_hash: "sha256:3a7bd3e2360a3d29aa0a60f7694c0f9d3c1e8a55f1b2d6e4c9a8b7f2e1d5c4a"
```

### 4.3 The `_obs` Block

The `_obs` block is OBS-reserved metadata. It MUST be the last top-level key in every KO file. Its fields:

| Field | Type | Immutable | Description |
|-------|------|-----------|-------------|
| `committed_at_utc` | ISO 8601 UTC | Yes | Brain insertion timestamp. Never changes. |
| `source_ref` | String | Yes | `{source_id}:{position}` — references `_raw/`. |
| `pipeline_batch` | String | Yes | The batch ID that produced this KO. |
| `content_hash` | String | Yes | SHA-256 of the file with `content_hash` field value replaced by empty string. Prefix: `sha256:`. |

Tools MUST strip the `_obs` block when displaying KOs to users. Tools MUST strip `_obs.content_hash` (set to empty string) before computing the hash to avoid a circular dependency.

### 4.4 Immutable Fields

The following fields MUST NOT be modified after a KO is committed:

`ko_id`, `ko_type`, `brain_id`, `created_by`, `_obs.committed_at_utc`, `_obs.source_ref`, `_obs.pipeline_batch`, `_obs.content_hash`

When any other field requires correction, the KO is superseded (Section 8), not edited in place.

### 4.5 Alternative Storage

Implementations MAY store KOs in a relational database, graph database, vector store, or any other system. Regardless of internal storage, an implementation MUST be able to export any KO as a conformant `.ko.yaml` file on demand, and MUST produce output byte-for-byte identical in field values (ordering of YAML keys MAY differ) to a natively stored `.ko.yaml` file.

---

## Section 5 — File Naming Conventions

No spaces, no uppercase (except `BRAIN.md`), no special characters other than hyphens and dots in any file or directory name within the Brain.

### 5.1 KO Files

`{ko_id}.ko.yaml` — the file name MUST equal the KO's `ko_id` field with the `.ko.yaml` suffix.

### 5.2 KO ID Format

`{ko_type}-{slug}-{YYYYMMDD}-{seq}`

| Component | Rules |
|-----------|-------|
| `{ko_type}` | One of: `entity`, `claim`, `relationship`, `evidence`, `inference` |
| `{slug}` | Lowercase, hyphens only, 1–40 characters, derived from primary name or predicate. Algorithm: lowercase → replace `[^a-z0-9]+` with `-` → strip leading/trailing hyphens → collapse consecutive hyphens → truncate to 40 chars at word boundary |
| `{YYYYMMDD}` | UTC date of creation. Zero-padded. |
| `{seq}` | Zero-padded 4-digit sequence: `0001`–`9999`. Per-Brain, per-date counter. |

If slug generation produces a collision with an existing KO on the same date, append `-2`, `-3`, etc. to the slug before the date component.

### 5.3 Other Identifier Formats

| Identifier | Format | Counter scope |
|------------|--------|---------------|
| Source ID | `src-{YYYYMMDD}-{NNN}` (3-digit seq) | Per-Brain, per-date |
| Batch ID | `batch-{YYYY}-W{WW}-{NNN}` (ISO week, 3-digit seq) | Per-Brain, per-week |
| Steward file | `{domain-slug}.steward.yaml` | N/A |
| Snapshot | `{brain-slug}-snapshot-{YYYYMMDD}-{HHMMSS}.brain.tar.gz` | N/A |

### 5.4 Domain Directory Names

Lowercase, hyphens only, 1–32 characters. MUST match the `slug` field in `_governance/domain-registry.yaml` exactly.

### 5.5 Cross-Brain KO References

Within a Brain: use short form `{ko_id}`.  
Across Brains: use fully-qualified form `{brain_slug}#{uuid4}::{ko_id}`.  
During export, all cross-Brain `related[]` and `supersedes` references MUST be converted to fully-qualified form.

---

## Section 6 — Mandatory Root Documents

### 6.1 `brain.manifest.yaml`

```yaml
brain_id: "filmnet-brain#550e8400-e29b-41d4-a716-446655440000"
brain_name: "Filmnet Organizational Brain"
brain_version: "1.0.0"
oba_version: "1.0-patch1"
obs_version: "1.0"
created_at: "2026-06-25T09:00:00Z"
organization: "Filmnet"
description: >
  Primary organizational brain for Filmnet. Contains institutional memory
  across all operational domains.
domains:
  - engineering
  - product
  - hr
  - finance
steward:
  name: "Jane Smith"
  role: brain-steward
  contact: "jane@filmnet.io"
health_log_path: "_governance/health-log.md"
conformance_level: Governance
federation:
  enabled: false
  brain_namespace: "filmnet-brain#550e8400-e29b-41d4-a716-446655440000"
  trusted_brains: []
  export_classification_ceiling: "internal"
```

All fields shown are REQUIRED. `domains` MUST list every domain directory present. `health_log_path` satisfies OBA-005 R155.

### 6.2 `_governance/authority-registry.yaml`

```yaml
authority_roles:
  - role: ceo
    authority_level: 5
    description: "Chief Executive Officer. Full organizational authority."
    max_classification: restricted
  - role: cto
    authority_level: 4
    description: "Chief Technology Officer. Technical domain authority."
    max_classification: restricted
  - role: domain-steward
    authority_level: 3
    description: "Domain-level governance authority."
    max_classification: confidential
  - role: engineer
    authority_level: 2
    description: "Individual contributor. Operational knowledge."
    max_classification: internal
  - role: agent
    authority_level: 1
    description: "Automated agent. Observational writes only."
    max_classification: internal
```

`authority_level` is an integer 1–5. Higher values indicate higher authority. This registry is the canonical source for OBA-005 trust formula `authority()` lookups.

### 6.3 `_governance/domain-registry.yaml`

```yaml
domains:
  - slug: engineering
    name: "Engineering"
    steward: "alice@filmnet.io"
    write_policy: steward-approval
    classification_floor: public
  - slug: hr
    name: "Human Resources"
    steward: "bob@filmnet.io"
    write_policy: steward-only
    classification_floor: internal
```

`write_policy`: one of `open` (any registered agent), `steward-approval` (requires Domain Steward review), `steward-only` (Steward writes directly).

### 6.4 `_governance/agent-registry.yaml`

Conforms to OBA-005 §14 Agent Spec. Each agent entry:

```yaml
agents:
  - agent_id: agent-pa-filmnet-v1
    agent_type: stream-aligned
    status: active
    version: "1.0"
    soul_ref: "_extensions/agents/agent-pa-filmnet-v1/SOUL.md"
    reads:
      - "entity:engineering"
      - "claim:engineering"
    writes:
      - "claim:engineering"
    decides: []
    executes: []
```

### 6.5 `_governance/oba-manifest.md`

Markdown file conforming to OBA-005 R155. Required keys (as Markdown headers or key-value pairs):

```markdown
# OBA Compliance Manifest

brain_id: filmnet-brain#550e8400-e29b-41d4-a716-446655440000
oba_version: 1.0-patch1
obs_version: 1.0
conformance_level: Governance
health_log_path: _governance/health-log.md
brain_steward: jane@filmnet.io
last_verified: 2026-06-25
```

### 6.6 `_governance/health-log.md`

Append-only Markdown log. Each weekly entry:

```markdown
## Health Check — 2026-06-25

- freshness_score: 0.91
- schema_compliance: 1.00
- orphan_rate: 0.02
- dispute_age_max_hours: 0
- write_velocity_7d: 47
- supersession_integrity: 1.00
- coverage_gap_count: 12
- orphaned_ownership_count: 1
- brain_steward: jane@filmnet.io
- notes: "Week 1 foundation batch committed."
```

Entries MUST NOT be edited after appending. Past entries are immutable.

### 6.7 `_governance/stewards/{domain}.steward.yaml`

```yaml
domain: engineering
steward_name: "Alice Chen"
steward_role: domain-steward
steward_contact: "alice@filmnet.io"
appointed_at: "2026-06-25T09:00:00Z"
appointed_by: brain-steward
review_cadence: weekly
```

One file per domain. MUST exist for every domain in `domain-registry.yaml`.

### 6.8 `{domain}/domain.manifest.yaml`

```yaml
slug: engineering
name: "Engineering"
description: "All engineering system, service, and architecture knowledge."
steward: "alice@filmnet.io"
created_at: "2026-06-25T09:00:00Z"
ko_count: 142
classification_floor: public
write_policy: steward-approval
```

`ko_count` SHOULD be kept current but is informational; the authoritative count is derived by scanning the domain directory.

### 6.9 `{domain}/domain.glossary.yaml`

```yaml
terms:
  - term: "owns"
    definition: "Has primary operational accountability for."
    synonyms:
      - "is responsible for"
      - "maintains"
    registered_at: "2026-06-25T09:00:00Z"
    registered_by: "alice@filmnet.io"
```

May be an empty list on Brain initialization. Predicate terms used in Claim KOs SHOULD be registered here per OBA-005 (upgraded from SHOULD to MUST in OBA-005 v1.0-patch1).

---

## Section 7 — Relationship Storage Strategy

### 7.1 Primary Storage

Relationship KOs are `.ko.yaml` files stored in `{domain}/relationship/`. This is the authoritative record.

A Relationship KO whose `subject_entity` and `object_entity` belong to the same domain is stored in that domain's `relationship/` directory.

A Relationship KO that spans two domains MUST be stored in `_governance/cross-domain-relationships/` and MUST be indexed in the glossary of both domains with a cross-reference note.

### 7.2 Derived Index

`_index/relationship-graph.yaml` maintains a regenerable adjacency list:

```yaml
generated_at: "2026-06-25T09:00:00Z"
edge_count: 284
edges:
  - from: entity-payments-service-20260625-0001
    to: entity-billing-domain-20260601-0003
    via: relationship-owns-20260625-0042
    type: OWNS
    domain: engineering
  - from: entity-payments-service-20260625-0001
    to: entity-api-gateway-20260601-0008
    via: relationship-depends-on-20260625-0043
    type: DEPENDS_ON
    domain: engineering
```

Implementations MUST regenerate this file after every batch commit.

### 7.3 The `related[]` Field

The `related[]` field in each KO is a denormalized convenience pointer to directly associated KOs. It is NOT the authoritative relationship record — Relationship KOs are. When a Relationship KO is superseded, the `related[]` fields of both endpoints MUST be updated in a new KO version (supersession chain) within the same batch.

---

## Section 8 — Versioning Strategy

### 8.1 KO Immutability

Once a KO is committed to the Brain, the following fields MUST NOT change: `ko_id`, `ko_type`, `brain_id`, `created_by`, `_obs.committed_at_utc`, `_obs.source_ref`, `_obs.pipeline_batch`, `_obs.content_hash`. Any write to a `.ko.yaml` file that modifies these fields is a Brain integrity violation.

### 8.2 KO Supersession

When a KO's content must change, the supersession protocol MUST be followed:

1. The existing KO file is opened and its `status` field is changed to `superseded` and `superseded_by` is set to the new KO's ID.
2. `_obs.content_hash` is recomputed after the status change and updated.
3. A new KO is written with a new `ko_id`, `supersedes: {old_ko_id}`, and the corrected content.
4. Both files coexist indefinitely.

This creates an auditable supersession chain. An implementation that deletes or overwrites the original KO file is not OBS-conformant.

### 8.3 KO Erasure

For GDPR Right to Erasure (OBA-005 R18a, Erasure Protocol): a KO may be set to `status: erased`. Its content fields (subject matter, predicate, object, name, description, etc.) are replaced with the string `[ERASED]`. Its metadata fields (`ko_id`, `ko_type`, `committed_at`, `_obs`) are preserved. The erased KO is retained in the directory tree. A new KO with `supersedes` pointing to the erased KO MUST NOT be written — erasure is terminal.

### 8.4 Brain Version

| Change | Version increment |
|--------|------------------|
| OBA or OBS version change | MAJOR |
| Domain added or removed | MINOR |
| Governance file updated (registry, steward, policy) | PATCH |
| KO committed or superseded | None — brain_version is not a KO counter |

### 8.5 Multi-Version Compatibility

Each KO carries its own `oba_version` and `obs_version`. An implementation MUST be able to read KOs from any prior version of OBA and OBS. Version-specific field semantics are governed by the respective specification version, not the current Brain version.

---

## Section 9 — Identifier Generation Rules

### 9.1 Brain UUID

Generated once at Brain initialization using UUIDv4 (RFC 4122). Stored in `brain.manifest.yaml`. Never changes for the lifetime of the Brain.

### 9.2 KO Sequence Counter

Implementations MUST maintain a per-Brain, per-UTC-date atomic integer counter for KO sequence numbers. Rules:

- Counter scope: per Brain, per UTC date (resets to `0001` each UTC midnight)
- Counter is pre-incremented: the counter is incremented before the KO is written, so the first KO of a day is `0001`
- Counter MUST be durable: it survives process restarts and crashes
- Counter MUST be monotonically increasing with no gaps for successfully committed KOs
- A gap in the committed sequence (e.g., `0001`, `0002`, `0004` — `0003` missing) indicates a failed or aborted write and MUST be logged in `_governance/health-log.md`
- Counter MUST be atomic under concurrent writes (no two KOs may share the same date+seq)

### 9.3 Source ID Counter

Separate per-Brain, per-UTC-date counter for source documents. Format: `src-{YYYYMMDD}-{NNN}` with 3-digit sequence (001–999). Same durability and atomicity requirements as KO counter.

### 9.4 Batch ID Assignment

Batch IDs are assigned by the Brain Steward (human) or Population Pipeline at batch submission time. Format: `batch-{YYYY}-W{WW}-{NNN}` using ISO 8601 week notation. NNN is a per-Brain, per-week counter (001–999). All KOs in a single Write Gate submission share the same batch ID.

### 9.5 Slug Generation Algorithm

```
input: primary_text (string)
1. lowercase(input)
2. replace all characters not in [a-z0-9] with '-'
3. strip leading and trailing '-'
4. collapse consecutive '-' to single '-'
5. if len > 40: truncate at last '-' before position 40
6. if result collides with existing slug on same date:
      append '-2'; if still collides, increment suffix
output: slug
```

---

## Section 10 — Metadata Conventions

### 10.1 YAML Encoding

All YAML files: UTF-8, no BOM, LF line endings, 2-space indentation, no tabs. Strings containing `:`, `#`, `{`, `}`, `[`, `]`, or leading/trailing whitespace MUST be quoted. Timestamps MUST be ISO 8601 in UTC with `Z` suffix.

### 10.2 `_obs` Block Rules

- MUST be the last top-level key in every `.ko.yaml` file
- MUST be stripped before displaying KOs to users
- MUST be stripped (content_hash set to empty string `""`) before computing `content_hash`
- MUST NOT be present in governance files, glossaries, or manifests

### 10.3 Comment Policy

YAML comments (`#` lines) are PERMITTED in governance files (`brain.manifest.yaml`, registry files, `domain.manifest.yaml`, `domain.glossary.yaml`, `source.meta.yaml`) for documentation purposes.

YAML comments are NOT PERMITTED in KO files (`.ko.yaml`). Standard YAML parsers do not preserve comments; comment round-trips cannot be guaranteed. Comments in KO files may also contain sensitive information that persists beyond intended erasure.

### 10.4 Null and Empty Value Handling

Fields with no value MUST be omitted from the YAML entirely. Do not write `field: null` or `field: ""`. An implementation reading a KO file MUST treat a missing field as null/unset. This ensures clean diffs and prevents false schema validation failures on empty strings.

### 10.5 Multi-Value Field Formatting

Fields accepting multiple values (`tags`, `related`, `aliases`, `synonyms`) MUST use YAML block sequence style (one value per line with leading `- `) when the sequence contains 3 or more items. Flow style (`[a, b]`) is permitted only for sequences of 1 or 2 items.

---

## Section 11 — Attachment and Binary Asset Handling

KOs MUST NOT embed binary content. All binary assets are stored in `_raw/` and referenced by KO fields or Evidence KOs.

### 11.1 Storage Location

- **Source documents** (interview audio, PDFs, exports): `_raw/{source-id}/{original-filename}`
- **Brain-specific attachments** not tied to a source (e.g., architecture diagrams produced by the Brain team): `_extensions/{extension-name}/assets/`

### 11.2 Reference Mechanism

A KO references a binary asset via its `_obs.source_ref` field (format: `{source_id}:{position}`, where position is a page number, timestamp in seconds, or byte offset). An Evidence KO references an asset via its `content_ref` field (format: `{source_id}:{position}`) and records the asset's `content_hash`.

### 11.3 Content Addressing

All assets stored in `_raw/` MUST have their SHA-256 hash recorded in `_raw/sources.index.yaml`. Format:

```yaml
sources:
  - source_id: src-20260624-001
    filename: "cto-interview-2026-06-24.mp3"
    mime_type: audio/mpeg
    size_bytes: 48291744
    sha256: "3a7bd3e2360a3d29aa0a60f7694c0f9d..."
    stored_at: "2026-06-24T18:00:00Z"
    pipeline_batch: batch-2026-W26-001
    participants:
      - "CTO"
      - "Interviewer"
```

An asset whose current SHA-256 does not match the recorded hash is a Brain integrity violation (`ASSET_HASH_MISMATCH`).

### 11.4 Size Guidance

OBS does not mandate a maximum asset size. Files exceeding 100 MB SHOULD be stored in a dedicated blob store (S3, GCS, Azure Blob) and referenced by URI in `sources.index.yaml` rather than inlined in the Brain directory tree. The URI MUST be stable and durable.

---

## Section 12 — Import/Export Format

### 12.1 Export Archive

The canonical Brain exchange format is a `.brain.tar.gz` archive (gzip-compressed tar). The archive MUST contain:

- `EXPORT.yaml` at archive root
- The full Brain directory tree beginning at `{brain-root}/`
- All `.ko.yaml` files
- All `_governance/` files
- All `_raw/` files (unless a source-excluded export is declared in `EXPORT.yaml`)

The `_index/` directory SHOULD be excluded from exports. It is regenerable and adds bulk without information.

### 12.2 `EXPORT.yaml`

```yaml
exported_at: "2026-06-25T12:00:00Z"
exported_by: "filmnet-brain#550e8400-e29b-41d4-a716-446655440000"
brain_id: "filmnet-brain#550e8400-e29b-41d4-a716-446655440000"
brain_version: "1.2.0"
ko_count: 847
source_count: 12
oba_version: "1.0-patch1"
obs_version: "1.0"
export_type: full          # full | partial | domain:{domain-slug}
sources_included: true
sha256_manifest:
  - path: "engineering/entity/entity-payments-service-20260625-0001.ko.yaml"
    sha256: "3a7bd3e2360a3d..."
  # ... one entry per KO file ...
```

`sha256_manifest` MUST contain an entry for every KO file in the archive. The SHA-256 is of the raw file bytes.

### 12.3 Import Procedure

An OBS-compatible implementation MUST execute the following steps in order:

1. Validate `EXPORT.yaml` is present and parses without error.
2. Verify `obs_version` is compatible with the target implementation.
3. Verify the SHA-256 of every KO file in the archive against `sha256_manifest`. Abort if any hash fails.
4. Check for `ko_id` collisions with the target Brain. Halt and report all collisions before writing any KOs.
5. Run Write Gate schema validation on each KO (import mode: schema validation only; deduplication against target Brain is optional and MUST be explicitly requested by the operator).
6. Write KOs, preserving original `_obs.committed_at_utc`, `_obs.source_ref`, `_obs.pipeline_batch`, and `_obs.content_hash`.
7. Regenerate `_index/` from the full post-import Brain state.
8. Run `brain verify --level=full`. Report any violations introduced by the import.

### 12.4 Partial Export

An implementation MAY export a single domain by setting `export_type: domain:{slug}` in `EXPORT.yaml`. A partial export MUST include all Relationship KOs that reference any KO in the export, even if the Relationship KO's domain is not the exported domain. During export, all `related[]` and `supersedes` references to KOs NOT in the archive MUST be converted to fully-qualified cross-Brain form.

---

## Section 13 — Backup and Recovery Layout

### 13.1 Snapshot Format

A Brain snapshot is a full export archive (`.brain.tar.gz`) taken at a specific point in time. Snapshots are immutable after creation. The snapshot name encodes when it was taken: `{brain-slug}-snapshot-{YYYYMMDD}-{HHMMSS}.brain.tar.gz`.

### 13.2 Snapshot Schedule

Implementations SHOULD take an automatic snapshot after every batch commit. Implementations MUST take a snapshot at least once per week. Snapshot archives MUST be stored outside the Brain directory tree.

### 13.3 Recovery Procedure

1. Identify the target snapshot archive.
2. Extract to a clean Brain root directory.
3. Run `brain verify --level=full`. Log all violations.
4. Regenerate `_index/` by scanning all `.ko.yaml` files.
5. Verify that the total KO count matches `EXPORT.yaml.ko_count`. A discrepancy indicates archive corruption or partial extraction.
6. Any KO whose `content_hash` does not match the file content MUST be marked `status: integrity_failure` and quarantined to `_governance/quarantine/` pending human review.

### 13.4 Point-in-Time Recovery

Because KOs are immutable and superseded KOs are retained, the Brain state at any prior point in time T can be reconstructed by filtering: include all KOs where `_obs.committed_at_utc ≤ T` and `status` was not `superseded` at time T. `superseded` status is itself versioned via the supersession chain.

### 13.5 Partial Loss Recovery

If KO files are lost but the sequence counter record and `_index/` are intact, lost KOs are identified by gap analysis: scan the counter for each date and identify missing sequence numbers. Each gap corresponds to an irrecoverable KO loss and MUST be logged in `_governance/health-log.md` as an integrity event.

---

## Section 14 — Federation Readiness

OBS 1.0 defines the data structures for federation. The federation exchange protocol is specified in a separate forthcoming document (OBA-Federation-Protocol). This section defines only the data-layer readiness requirements.

### 14.1 Brain Namespace

Each Brain's globally unique namespace is its `brain_id` UUID. All cross-Brain KO references MUST use fully-qualified form: `{brain_slug}#{uuid4}::{ko_id}`.

### 14.2 Federation Configuration

Declared in `brain.manifest.yaml` under the `federation` key:

```yaml
federation:
  enabled: true
  brain_namespace: "filmnet-brain#550e8400-e29b-41d4-a716-446655440000"
  trusted_brains:
    - "partner-brain#661f9511-f30c-52e5-b827-557766551111"
  export_classification_ceiling: "internal"
```

`export_classification_ceiling`: KOs at or above this classification level MUST NOT be included in any export to another Brain. Permitted values: `public`, `internal`, `confidential`, `restricted` (per OBA-005 classification ordering).

### 14.3 Imported KO Storage

A KO imported from another Brain MUST retain its original `ko_id`, `brain_id`, and complete `_obs` block. It MUST be stored in `_imported/{source-brain-slug}/{ko-type}/{ko-id}.ko.yaml` — NOT in any local domain directory. The `brain_id` field in the imported KO file remains the source Brain's ID.

Local KOs MAY reference imported KOs in their `related[]` fields using the fully-qualified ID. Imported KOs MUST NOT be referenced as `owner`, `authoritative_role`, or `created_by` values in local domain policy.

### 14.4 Authority Resolution for Imported KOs

If an imported KO's `authoritative_role` is not registered in the local Authority Registry, the trust formula's authority component for that KO evaluates to `0.0`. The implementation MUST log a `FEDERATION_AUTHORITY_UNRESOLVED` warning for each such KO.

---

## Section 15 — Extension Mechanism

### 15.1 Purpose

OBS extensions allow a Brain to add fields, file types, directory structures, or tooling beyond the OBS baseline without violating OBS conformance. An organization MAY define private extensions. A community MAY publish shared extensions.

### 15.2 Extension Declaration

Every active extension MUST be declared in `_extensions/extensions.manifest.yaml`:

```yaml
extensions:
  - name: filmnet-vector-index
    version: "1.0"
    obs_version_required: "1.0"
    schema_url: null
    description: "Vector embeddings for semantic search."
  - name: filmnet-incident-tracker
    version: "2.1"
    obs_version_required: "1.0"
    schema_url: "https://filmnet.io/obs-extensions/incident-tracker/schema.yaml"
    description: "Incident lifecycle tracking KO extension."
```

An extension referenced in any KO's `_extensions` block but not declared in `extensions.manifest.yaml` is a structural warning.

### 15.3 Extension Rules

Extensions MUST NOT:
- Modify any OBS-defined file
- Add top-level keys to `.ko.yaml` files (custom KO fields MUST be placed under the `_extensions.{extension-name}` key within `_obs` — or under a top-level `_extensions` key that is explicitly defined as reserved for this purpose)
- Create directories at the Brain root other than within `_extensions/`
- Override or shadow any OBS-defined path

An OBS-compatible implementation that does not support a declared extension MUST read the Brain as if the extension does not exist. Unknown `_extensions` keys in KO files MUST be silently ignored, not treated as validation errors.

### 15.4 Custom KO Fields

An extension adding custom fields to KOs places them under a dedicated namespace:

```yaml
# Within a .ko.yaml file
_extensions:
  filmnet-incident-tracker:
    incident_id: "INC-2026-0042"
    severity: P1
    resolution_time_hours: 3.5
```

These fields do not affect OBA-005 schema validation. They are extension-specific and governed by the extension's schema.

---

## Section 16 — Migration Strategy

### 16.1 Backward Compatibility

OBS follows semantic versioning. MINOR version increments (1.0 → 1.1) are backward compatible: an OBS 1.1 implementation MUST be able to read all OBS 1.0 Brains without modification. MAJOR version increments (1.x → 2.0) MAY introduce breaking changes and require migration tooling.

### 16.2 Migration Procedure

Before migrating a Brain to a new OBS version:

1. Take a full snapshot (Section 13.1).
2. Run `brain verify --level=full` on the pre-migration Brain. Do not migrate a Brain with existing violations.
3. Run the OBS migration tool specifying `from_version` and `to_version`.
4. The tool updates `obs_version` in `brain.manifest.yaml` and in all `.ko.yaml` files.
5. New required fields introduced in the target version are backfilled with spec-defined migration defaults. Each backfill MUST be logged.
6. Run `brain verify --level=full` on the post-migration Brain.
7. Take a post-migration snapshot.

### 16.3 Migration Log Entry

Every migration MUST append an entry to `_governance/health-log.md`:

```markdown
## Migration — 2026-09-01

- migration_type: obs-version
- from_version: "1.0"
- to_version: "1.1"
- ko_count_before: 847
- ko_count_after: 847
- backfilled_fields: ["new_field_x: default_value"]
- migrated_by: brain-steward
- verified: true
```

### 16.4 Field Deprecation Policy

OBS MUST NOT remove a field in a MINOR release. Deprecated fields are marked in the OBS specification for removal in the next MAJOR release. Implementations MUST continue reading deprecated fields from older KOs indefinitely.

---

## Section 17 — Validation Rules

A Brain is **OBS-valid** if and only if ALL of the following conditions are satisfied:

### 17.1 Structural Validation

- `brain.manifest.yaml` exists at Brain root and parses as valid YAML with all required fields present
- Every domain slug listed in `brain.manifest.yaml` has a corresponding directory at the Brain root
- Every domain slug in `_governance/domain-registry.yaml` is listed in `brain.manifest.yaml`
- `_governance/authority-registry.yaml`, `_governance/agent-registry.yaml`, `_governance/health-log.md`, and `_governance/oba-manifest.md` all exist
- `_extensions/extensions.manifest.yaml` exists
- `_raw/sources.index.yaml` exists

### 17.2 KO Validation

For each `.ko.yaml` file found in any domain directory:

- File name exactly equals `{ko_id}.ko.yaml`
- `ko_id` field in the file exactly matches the file name prefix
- `ko_type` is one of: `entity`, `claim`, `relationship`, `evidence`, `inference`
- All OBA-005 required fields for the declared `ko_type` are present and non-null
- `confidence` is a float in the closed interval [0.0, 1.0]
- `_obs.committed_at_utc` parses as a valid ISO 8601 UTC timestamp
- `_obs.content_hash` matches `sha256:` + SHA-256 of file content with `_obs.content_hash` replaced by `""`
- All KO IDs in `related[]` either resolve to a file within the Brain or are in valid fully-qualified cross-Brain format
- KO's `domain` field matches the domain directory in which the file is stored

### 17.3 Domain Validation

For each domain directory:

- `domain.manifest.yaml` exists and is valid YAML
- `domain.glossary.yaml` exists (may contain empty `terms: []`)
- KO files are in the correct `{ko_type}/` subdirectory
- A corresponding `{domain}.steward.yaml` exists in `_governance/stewards/`

### 17.4 Governance Validation

- Every `authoritative_role` referenced in any KO exists in `_governance/authority-registry.yaml`
- Every `created_by` agent ID referenced in any KO exists in `_governance/agent-registry.yaml`
- `brain.manifest.yaml.health_log_path` resolves to an existing file

### 17.5 Sequence Validation

- No two KOs in the Brain share the same `ko_id`
- No two source documents in `_raw/` share the same `source_id`

### 17.6 Workspace Validation

- No `.cko.yaml` file exists outside `_workspace/` — if found anywhere in domain paths or `_governance/`, treat as a structural violation
- No `.ko.yaml` file exists inside `_workspace/` — if found, treat as a structural violation
- All `.cko.yaml` files in `_workspace/_pending/` have `status: pending`
- All `.cko.yaml` files in `_workspace/_rejected/` have `status: rejected` and a non-empty `steward.notes` field
- All `.cko.yaml` files in `_workspace/_deferred/` have `status: deferred`
- Every `.cko.yaml` file contains the mandatory fields: `candidate_id`, `status`, `batch_id`, `created_at`, `proposed_ko`, `extraction.source_ref`, `extraction.extracted_by`, `extraction.rationale`, `evidence`, `confidence.composite`
- `candidate_id` matches the file name prefix (format: `cko-{YYYYMMDD}-{seq}`)
- No `.cko.yaml` in `_rejected/` has been deleted or modified after `steward.reviewed_at` was set (hash-check on locked rejected files is RECOMMENDED, not REQUIRED in v1.0)

---

## Section 18 — Brain Integrity Verification

Every OBS-compatible implementation MUST support the `brain verify` command (or equivalent API call) with the following behavior.

### 18.1 Verification Levels

| Level | Checks | Use case |
|-------|--------|----------|
| `--level=fast` | Structural validation (Section 17.1 and 17.3) + workspace boundary checks (Section 17.6 first two rules: no `.cko.yaml` outside `_workspace/`, no `.ko.yaml` inside `_workspace/`). No content hashing. | Routine health checks; CI pre-commit hooks |
| `--level=full` | All Section 17 validation including content hash verification for every KO + full workspace validation (all Section 17.6 rules) | Post-import, post-recovery, weekly scheduled verification |
| `--level=deep` | Full + relationship graph: all `related[]` pointers resolve, no orphaned Relationship KOs, no circular supersession chains + workspace age alert: any `_deferred/` candidate older than 30 days flagged | Quarterly audits; post-large-batch commits |

### 18.2 Verification Output

```yaml
verified_at: "2026-06-25T12:00:00Z"
brain_id: "filmnet-brain#550e8400-e29b-41d4-a716-446655440000"
brain_version: "1.2.0"
ko_count: 847
verification_level: full
duration_ms: 4823
pass: true
violations: []
warnings:
  - ko_id: claim-api-sla-20260601-0017
    type: STALE_KO
    message: "valid_to 2026-06-01 has passed."
```

### 18.3 Violation Types (Blocking — Brain is OBS-invalid)

| Code | Condition |
|------|-----------|
| `HASH_MISMATCH` | `_obs.content_hash` does not match computed SHA-256 |
| `MISSING_REQUIRED_FIELD` | An OBA-005 required field is absent from a KO |
| `BROKEN_REFERENCE` | A `related[]` or `supersedes` KO ID does not resolve |
| `DUPLICATE_KO_ID` | Two files share the same `ko_id` |
| `MISSING_GOVERNANCE_FILE` | A required governance file is absent |
| `ASSET_HASH_MISMATCH` | A raw source file's SHA-256 does not match `sources.index.yaml` |
| `DOMAIN_SLUG_MISMATCH` | KO's `domain` field does not match its directory |
| `UNREGISTERED_ROLE` | KO references an `authoritative_role` not in authority registry |

### 18.4 Warning Types (Non-blocking — Brain is valid but degraded)

| Code | Condition |
|------|-----------|
| `MISSING_STEWARD` | A domain has no steward file in `_governance/stewards/` |
| `STALE_KO` | KO's `valid_to` date has passed |
| `ORPHANED_RELATIONSHIP` | A Relationship KO's subject or object entity has `status: deprecated` |
| `INDEX_STALE` | `_index/` files have an older timestamp than the latest committed KO |
| `FEDERATION_AUTHORITY_UNRESOLVED` | Imported KO's `authoritative_role` not in local authority registry |
| `UNDECLARED_EXTENSION` | KO references an extension not declared in `extensions.manifest.yaml` |

---

## Section 19 — Conformance Requirements

### 19.1 Conformance Claims

**OBS-conformant Brain**: A Brain that satisfies all MUST requirements in this specification and produces a verification report with `pass: true` at `--level=full`.

**OBS-compatible implementation**: A software system that can create, read, write, verify, export, and import OBS-conformant Brains.

Self-declaration is acceptable for OBS Brain conformance. No third-party certification body is required for OBS 1.0.

### 19.2 Implementation Conformance Levels

| Level | Required capabilities |
|-------|----------------------|
| **OBS-Read** | Parse all OBS files, read KO fields, export `.brain.tar.gz`, run `brain verify --level=fast` |
| **OBS-Write** | Read + write conformant `.ko.yaml` (correct naming, `_obs` block, content hashing), update `brain.index.yaml`, regenerate `_index/` |
| **OBS-Full** | Write + `brain verify` at all three levels, import procedure (Section 12.3), snapshot/recovery (Section 13), extension mechanism (Section 15), migration support (Section 16) |

An implementation MUST declare its conformance level in its documentation.

---

## Section 20 — Required Root Documents Summary

| Path | Requirement | Description |
|------|-------------|-------------|
| `brain.manifest.yaml` | MUST | Brain identity, versions, domain list, steward, federation config |
| `brain.index.yaml` | MUST | KO counts by type and domain; derived but kept current |
| `BRAIN.md` | MUST | Human-readable Brain overview; informative, not normative |
| `_governance/authority-registry.yaml` | MUST | All authoritative roles and levels |
| `_governance/domain-registry.yaml` | MUST | All registered domains with steward and write policy |
| `_governance/agent-registry.yaml` | MUST | All registered agents (OBA-005 §14 format) |
| `_governance/oba-manifest.md` | MUST | OBA compliance manifest per OBA-005 R155 |
| `_governance/health-log.md` | MUST | Append-only weekly health metric entries |
| `_governance/stewards/{domain}.steward.yaml` | MUST — one per domain | Named steward, contact, cadence |
| `_raw/sources.index.yaml` | MUST | Source document index with SHA-256 hashes |
| `_extensions/extensions.manifest.yaml` | MUST | Declared extensions; empty list permitted |
| `{domain}/domain.manifest.yaml` | MUST — one per domain | Domain slug, name, steward, write policy |
| `{domain}/domain.glossary.yaml` | MUST — one per domain | Registered predicates and synonyms; empty list permitted |

---

*OBS-001 — OBA Brain Storage Specification  
Version 1.0 — Normative*
