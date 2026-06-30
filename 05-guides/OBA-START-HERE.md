# OBA — Start Here

**Organizational Brain Architecture** is an open standard for organizational memory. Version 1.0-patch1 is frozen.

---

## What Is OBA

An OBA Brain is a structured, governed repository of organizational knowledge. It stores facts — decisions, systems, people, responsibilities, risks, processes — as discrete **Knowledge Objects (KOs)**. Every KO has a source, a trust score, a named owner, and an immutable audit trail. When a person leaves the organization, their knowledge stays.

A Brain is not a document store. It is a queryable knowledge graph where every node carries provenance and every edge is typed. AI agents read and write the Brain using a formal protocol (KSPort). Humans control what enters: nothing is committed without passing a seven-step Write Gate and, in production, a steward review. The Brain grows through structured interviews, document ingestion, and agent-assisted extraction — not through ad hoc writes.

OBA defines the standard. OBS defines the storage format. RI defines the implementation. The Pipeline defines how knowledge moves from people's heads into the Brain. The Methodology defines how to run the process in a real organization.

---

## The Five Components

### OBA-005 — Core Specification
The normative standard. 161 requirements. Defines the five KO types, the trust model, the Write Gate, the governance model, the agent model, and the KSPort protocol. Every conformant Brain and every conformant implementation satisfies all 161 requirements. Conformance is binary: either all MUST requirements pass or the implementation is non-conformant.

**Version:** 1.0-patch1 (frozen)
**File:** `OBA-005-Core-Metamodel-Specification.md`

---

### OBS-001 — Brain Storage Specification
The physical storage layout for a Brain on disk. Defines the directory structure, `brain.manifest.yaml`, the `.ko.yaml` file format, the `.cko.yaml` Candidate KO format, the five index files, all governance files, the `_workspace/` staging area, and the three verification levels (`--level=fast`, `--level=full`, `--level=deep`). An OBS-001 conformant Brain can be read, verified, and written by any OBS-compliant tool — independent of programming language or storage backend.

**Version:** 1.0 (frozen)
**File:** `OBS-001-Brain-Storage-Specification.md`

---

### RI-001 — Reference Implementation Architecture
The architecture specification for `oba-ri`, the official Python 3.11+ reference implementation. Defines the `StorageAdapter` ABC, `WorkspaceAdapter` ABC, `WriteGate` as seven pure functions, Pydantic schema hierarchy, exception hierarchy, the `oba` CLI command tree, and the four implementation phases with binary milestone exit criteria. The reference implementation is the authoritative test of specification completeness: any OBA requirement that cannot be implemented is a defect in the specification.

**Version:** Architecture frozen; implementation in development
**File:** `RI-001-Reference-Implementation-Architecture.md`
**PyPI:** `oba-ri` (planned)

---

### OBA Brain Population Pipeline
The 12-stage process for moving raw organizational knowledge into a Brain. Every KO in a conformant Brain was produced by this pipeline; any KO entered through ad hoc means is a governance defect.

Key stages:
- **Stage 0** — Public Knowledge Harvest: agent gathers all publicly available information before any human interview, producing a Draft Profile of Candidate KOs.
- **Stage 1** — Human Interview: validates the Draft Profile; extracts knowledge that cannot be obtained publicly.
- **Stage 4** — Extraction: raw transcript → structured Candidate KOs.
- **Stage 4a** — Candidate KO Workspace: mandatory steward review; nothing enters the Brain without approval.
- **Stage 5–10** — Dedup, Conflict Detection, Confidence Scoring, Human Review, Brain Commit, Post-Write Validation.

**File:** `OBA-Brain-Population-Pipeline.md`

---

### Methodology (Filmnet Reference)
The first production methodology: how to plan and execute a Brain population project. Covers interview scheduling and sequencing, the question bank (organized by role), the 30-day sprint plan, KO production targets, validation checkpoints, and the Definition of Done. The Filmnet Brain — a Persian-language SVOD streaming platform — is the reference organization for the first production Brain.

**Files:** `Filmnet-Brain-Interview-Framework.md`, `Filmnet-Brain-Question-Bank.md`, `Filmnet-30-Day-Sprint-Plan.md`, `Filmnet-Brain-Execution-Plan.md`

---

## How Everything Connects

```
OBA-005 (What a Brain is)
    │
    ├──▶ OBS-001 (How it is stored on disk)
    │         │
    │         └──▶ RI-001 (How it is implemented in code)
    │                        │
    │                        └──▶ oba CLI (oba init, oba verify, oba workspace ...)
    │
    └──▶ Pipeline (How knowledge enters the Brain)
                   │
                   └──▶ Methodology (How to run the process in an organization)
                                      │
                                      └──▶ Filmnet Brain (First production instance)
```

The specification (OBA-005) defines what is true of every Brain. The storage spec (OBS-001) defines how it lives on disk. The implementation (RI-001) makes it executable. The Pipeline defines the quality assurance process. The Methodology makes the Pipeline operational in a real team.

---

## What to Read, In Order

| # | Document | Time | Why |
|---|----------|------|-----|
| 1 | This document | 10 min | Orientation |
| 2 | `OBA-005` §1–3 | 30 min | KO types, trust model, Write Gate |
| 3 | `OBS-001` §2–4 | 20 min | Directory layout, `.ko.yaml`, `_workspace/` |
| 4 | `Bootstrap-an-OBA-Brain.md` | 20 min | Step-by-step Brain setup |
| 5 | `OBA-Brain-Population-Pipeline.md` | 45 min | Stage 0, Stage 1, Stage 4a in depth |
| 6 | `RI-001` | 60 min | Full implementation architecture |

---

## Quick Concepts Glossary

**Brain** — An OBS-001-conformant directory tree containing governed Knowledge Objects for one organization or unit.

**Knowledge Object (KO)** — An atomic, versioned, governed unit of organizational knowledge stored as a `.ko.yaml` file.

**Entity** — A KO representing a named thing: a person, team, system, product, or process.

**Claim** — A KO representing a governed statement about an Entity at a point in time. Has a subject, predicate, and object.

**Relationship** — A KO representing a typed, directed link between two Entities (e.g., `MANAGES`, `DEPENDS_ON`, `SUPERSEDES`).

**Evidence** — A KO representing an immutable, traceable observation: a log entry, document, measurement, or transcript excerpt.

**Inference** — A KO representing a conclusion derived from existing KOs through explicit reasoning. The full reasoning chain is committed alongside the conclusion.

**Write Gate** — A seven-step validation pipeline that every proposed KO must pass before Brain commit: Intent → Dedup → Conflict → Action → Schema → Relationship → Write+Commit.

**Trust Score** — A composite float (0.0–1.0) computed at retrieval from four factors: source authority × evidence quality × freshness × internal consistency.

**Domain** — A logical partition of the Brain (e.g., `company`, `technology`, `people`). Each domain has a named steward.

**Steward** — A human responsible for approving, rejecting, or deferring Candidate KOs in their domain.

**Brain Steward** — The global steward: final authority on Write Gate overrides, governance policy, and inter-domain disputes.

**Domain Steward** — A steward responsible for one domain; resolves disputes within 48 hours.

**KoId** — The immutable identifier for a committed KO: `{ko_type}-{slug}-{YYYYMMDD}-{seq}` (e.g., `entity-pars-filmnet-20260625-001`).

**Draft Profile** — The structured output of Stage 0: Candidate KOs assembled from public sources before a human interview, with provenance and confidence tiers.

**Candidate KO** — A proposed KO stored as a `.cko.yaml` file in `_workspace/_pending/`. Mutable. Not indexed. Not trusted. Awaiting steward decision.

**Workspace** — The `_workspace/` directory: the mandatory staging area between extraction and Brain commit.

**OBS** — OBA Brain Storage Specification. Defines physical layout and file formats.

**RI** — Reference Implementation. The `oba-ri` Python package implementing OBS and OBA-005.

**KSPort** — The Knowledge Store Port: the formal protocol interface through which agents read and write the Brain.

**Conformance Level** — One of four tiers: Core (L1), Protocol (L2), Governance (L3), Fully Conformant (L4 — all 161 requirements met).

---

## What OBA Is Not

- **Not a database.** A Brain is a file-based, Git-backed knowledge graph. It has no query engine, no transactions, no indexes beyond the five flat YAML index files.
- **Not a wiki.** Wiki pages are unstructured prose. KOs are typed, schematized, versioned, and trust-scored. A wiki accumulates; a Brain governs.
- **Not a chat history or meeting notes store.** Raw transcripts go to `_raw/`. They are source material, not knowledge. Knowledge is what survives extraction, validation, and Write Gate passage.
- **Not a RAG vector store.** OBA does not define or require embeddings, vector search, or semantic similarity. These are valid retrieval layers built on top of a Brain; they are not the Brain itself.
- **Not a project management tool.** Tasks, sprints, and tickets are operational artifacts. A Brain captures the decisions and knowledge behind them, not the artifacts themselves.
- **Not a note-taking app.** Notes are personal and ephemeral. Brain KOs are organizational and permanent.
- **Not AI-generated content.** No KO may be committed on the authority of an agent alone. The `decides` field in every agent specification is always empty.

---

## Status and Maturity

| Component | Status |
|-----------|--------|
| OBA-005 v1.0-patch1 | Frozen |
| OBS-001 v1.0 | Frozen |
| RI-001 architecture | Frozen |
| `oba-ri` implementation | In development |
| Population Pipeline | Frozen (12 stages) |
| Brain Operations Dashboard v1 spec | Complete |
| First production Brain | Filmnet (filmnet.ir) — in population |

OBA is not experimental. The specification is the result of five design phases, a nine-dimension adversarial review, and a formal correction cycle that resolved 20 specification defects. It is ready for production use by any organization willing to follow the Population Pipeline.

---

*OBA v1.0-patch1 — Open Standard — Specification frozen*
