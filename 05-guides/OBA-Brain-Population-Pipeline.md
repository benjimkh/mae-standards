# OBA Brain Population Pipeline
## Specification v1.0

**Document type:** Production Pipeline Specification  
**Status:** Normative  
**Scope:** Applicable to any organization implementing an OBA Brain  
**Version:** 1.0

---

## Preamble

### What This Pipeline Is

The OBA Brain Population Pipeline is the formal process by which raw organizational knowledge — interviews, documents, system observations — is transformed into validated Knowledge Objects committed to an OBA Brain. It is a twelve-stage, multi-actor process with defined inputs, outputs, validation rules, and handoff criteria at each stage.

Stage 0 (Public Knowledge Harvest) is mandatory before every human interview. It produces a Draft Profile of Candidate KOs from public sources, which the human interview then validates, enriches, and extends with knowledge that cannot be obtained publicly.

Stage 4a (Candidate KO Workspace) is the mandatory quality gate between automated extraction and Brain commit. Every proposed KO sits in the workspace as a mutable `.cko.yaml` file until a steward approves, rejects, merges, splits, edits, or defers it. Nothing enters the Brain without passing through this stage.

The pipeline is not a suggestion. It is the quality assurance mechanism that makes a Brain trustworthy. Any KO in a compliant OBA Brain was produced by this pipeline. Any KO entered through ad hoc means — direct write, manual import, bulk copy — is a governance defect.

### Why a Formal Pipeline Is Required

Organizational knowledge is inherently noisy. People contradict each other. The same fact is described in three different ways. Context that seems obvious to the speaker is lost in transcription. Documents age silently. Interviews produce confident claims about things the interviewee doesn't actually know.

Without a formal pipeline, a Brain accumulates noise at the same rate it accumulates knowledge. Contradictions compound. Duplicates proliferate. Provenance disappears. By the time the Brain is large enough to be useful, it is also large enough to be unreliable — and the two properties are indistinguishable from the outside.

The pipeline enforces a single invariant: **every KO that enters the Brain is sourced, reviewed, and validated**. This invariant is what makes the Brain's memory worth querying.

### Core Principle

The pipeline is the quality assurance layer between raw organizational knowledge and the Brain. It does not produce knowledge — the organization already possesses the knowledge. It produces **faithful, structured, governed representations** of that knowledge.

The pipeline's output quality ceiling is the organization's actual knowledge quality. The pipeline's job is to approach that ceiling, not exceed it.

### How to Use This Document

This specification defines the canonical pipeline. Organizations implementing OBA should adopt it verbatim for their first Brain population cycle. Deviations are permitted only after at least one complete cycle, only when documented as pipeline variants, and only when the deviation does not violate any Pipeline Invariant defined in §12.

Two stages warrant particular attention as non-negotiable quality gates:

**Stage 0 (Public Knowledge Harvest)** must run before every human interview. It is not optional and cannot be substituted by asking the interviewee for publicly available information. Skipping it wastes human interview time and produces a lower-quality Brain.

**Stage 4a (Candidate KO Workspace)** is the mandatory checkpoint between automated extraction and Brain commit. Every proposed KO — whether extracted from an interview, a document, or a public harvest — must pass through the workspace and receive explicit steward approval before it enters the Brain. The workspace is the mechanism that keeps the Brain trustworthy at any scale. Bypassing it, even for a single KO, is a governance defect.

---

## Stage 0 — Public Knowledge Harvest

### Overview

Public Knowledge Harvest is a mandatory pre-interview stage executed by the extraction agent before any human interview session. Its purpose is to gather all publicly available information about the organization, convert it into Candidate KOs with provenance and confidence scores, and produce a **Draft Profile** that the human interviewer presents at the start of every interview.

This stage exists because human interview time is the scarcest resource in the population process. Every minute spent asking a human for a fact that a machine can harvest is a minute not spent on organizational intelligence — the institutional memory, undocumented trade-offs, internal decisions, and tacit context that exist nowhere but in people's minds.

The outcome is a shift in the interview model: from **data collection** to **intelligence extraction**.

Instead of asking: *"What is your legal company name?"*
The interviewer presents: *"I found: legal name Pars Filmnet, CEO Ali Sartipi, parent Golrang Group. What is correct? What is outdated? What is confidential? What is missing?"*

The human interview then focuses exclusively on what the harvest could not find.

### Principle

The harvest does not replace the interview. It front-loads the knowable so the interview can go deeper. A well-executed Stage 0 makes Stage 1 an intelligence session, not a data entry session.

### Mandatory Trigger

Stage 0 is triggered once per interview subject (role + domain scope). It must complete and its outputs must be reviewed before Stage 1 begins. There are no exceptions. Conducting a human interview without a completed Draft Profile is a pipeline violation.

### Source Categories

| Priority | Source | What It Reveals |
|----------|--------|----------------|
| P1 | Official website (about, products, team, careers) | Company identity, products, team structure, tech stack hints |
| P1 | App Store / Google Play listings | Product descriptions, ratings, feature set, update cadence |
| P1 | LinkedIn — company page + employee profiles | Org chart, team sizes, role titles, tenure, tech stack |
| P1 | GitHub — public repositories | Actual tech stack, architecture patterns, coding standards, activity |
| P2 | Press releases and news coverage | Funding, partnerships, product launches, leadership changes |
| P2 | Job postings (active and archived) | Team gaps, planned investments, tech stack, hiring volume |
| P2 | API documentation | Integration surface, external capabilities, partner exposure |
| P2 | Help center / user documentation | Feature set, subscription model, user-facing processes |
| P3 | Public talks and conference presentations | Architecture decisions, engineering culture, known challenges |
| P3 | Product review sites (App Store reviews, forums) | User pain points, missing features, real-world performance |
| P3 | Regulatory filings | Legal structure, financial obligations, compliance posture |
| P3 | Architecture blogs and engineering posts | Technical decisions, migrations, trade-offs |

### Outputs

**1. Draft Profile**

A structured document organized by the interview's domain scope, containing:
- Candidate KOs (Entity, Claim) with full provenance: source URL, captured date, confidence tier
- Confidence tiers: `HIGH` (≥2 independent corroborating sources), `MEDIUM` (single source), `LOW` (inferred from indirect evidence)
- Explicit unknown fields: facts the harvest actively tried but failed to find, listed as open questions for the interview
- Conflict flags: where two public sources contradict each other — the interview resolves these

**2. Harvest Log**

Per-session record: sources searched, sources yielding data, sources exhausted, total candidate KOs, harvest duration, agent ID.

**3. Pre-Interview Briefing**

A one-page summary for the human interviewer: what the agent found, what it could not find, what conflicts exist, and which questions the interview must resolve.

### Responsible Actor

**Extraction Agent (AI)** — fully automated. No human input is required during Stage 0. The agent searches, reads, extracts, scores confidence, and produces the Draft Profile without human intervention. The human interviewer reviews the Draft Profile output before the interview begins but does not participate in the harvest itself.

### Interview Integration Protocol

At the start of every Stage 1 interview, the interviewer presents the Draft Profile and asks the following four validation questions before any topic-specific questions:

1. **Correctness:** "I found the following information. What here is factually correct as of today?"
2. **Outdated:** "What here was true in the past but is no longer accurate?"
3. **Confidential:** "What here is correct but should not be in the Brain because it is sensitive or confidential?"
4. **Missing:** "What important information about this topic did I fail to find that you would add?"

Only after these four questions are answered does the interview proceed to the knowledge-gap questions — topics the harvest could not cover.

### Failure Modes

| Failure | Description | Mitigation |
|--------|-------------|-----------|
| **Source unavailability** | Key sources are paywalled, geo-blocked, or removed | Log the attempt; note gap in harvest log; use alternate sources |
| **Stale public data** | Public sources reflect a prior state of the organization | Use publication date as confidence modifier; flag for interview validation |
| **Over-harvesting** | Agent captures speculative or unverified content with false confidence | Enforce source-tier rules; `LOW` confidence for inferred facts |
| **Under-harvesting** | Agent stops too early and misses available sources | Require all P1 sources to be searched before declaring harvest complete |
| **Confidentiality leak** | Draft Profile contains information the organization considers sensitive | The four validation questions explicitly surface this; steward reviews before storage |

### Validation Rules

- [ ] All P1 sources searched (each must be explicitly logged as searched or unavailable)
- [ ] Draft Profile contains at least one Candidate KO per domain-scope area of the planned interview
- [ ] All Candidate KOs have provenance: source URL + captured date + confidence tier
- [ ] Conflict flags are identified and listed
- [ ] Open questions list is non-empty (harvest never answers everything)
- [ ] Human interviewer has reviewed Draft Profile before Stage 1 begins
- [ ] Harvest log is complete

### Quality Metrics

- **Source coverage:** % of P1+P2 sources successfully searched
- **Candidate KO yield:** number of Candidate KOs produced per hour of harvest
- **Validation rate:** % of Candidate KOs confirmed as accurate in Stage 1
- **Conflict discovery rate:** number of source contradictions found per harvest
- **Gap quality:** % of open questions that the interview successfully resolves

### Handoff Criteria to Stage 1

Stage 0 is complete and Stage 1 may begin when ALL of the following are true:
- Draft Profile document exists and is versioned
- All P1 sources have been searched (not necessarily yielded — searched)
- At least 80% of planned interview topics have ≥1 Candidate KO
- Human interviewer has confirmed receipt and review of Draft Profile
- Pre-interview briefing delivered to interviewer

---

## Stage 1 — Knowledge Acquisition

### Overview

Knowledge Acquisition is the process of eliciting and capturing raw organizational knowledge from human sources and existing documents. It is the entry point of the pipeline for human-derived knowledge. The quality ceiling of every downstream stage is set here: poor acquisition produces poor KOs regardless of extraction quality.

This stage encompasses interview scheduling, recording infrastructure setup, consent collection, the interview session itself, and document collection. It ends when raw artifacts — recordings, transcripts-in-progress, collected documents — are ready for storage.

### Inputs

- **Human sources:** Organizational members scheduled for interview per the Brain Population Interview Framework
- **Document sources:** Runbooks, wikis, PRDs, architecture diagrams, incident reports, decision logs, meeting notes — any existing artifact that encodes organizational knowledge
- **Interview guides:** Role-specific question banks and interview frameworks (per OBA Interview Framework document)

**Preconditions:** Interview guide for this role exists. Recording consent obtained and logged. Interview session scheduled with ≥ 24h notice. Interviewer has reviewed prior Brain state for this domain.

### Outputs

- **Raw recordings:** Audio or video files, named `src-[YYYYMMDD]-[interviewee-slug]-[seq].[ext]`, with duration and file size logged
- **Raw documents:** Collected artifacts with metadata envelope: `{ source_id, collected_at, collected_by, document_type, original_filename, domain_hint }`
- **Acquisition log:** Per-session record of: participant, duration, topics covered vs. planned, quality notes (audio issues, off-topic periods), interviewer observations

### Responsible Actor

**Human Interviewer** — knowledge elicitation requires human judgment to probe, redirect, follow threads, and recognize when an answer reveals something more important than the question asked. No agent can substitute for this role. The PA may assist with scheduling, timer management, and real-time transcription monitoring but does not conduct the interview.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Silent recording failure** | Recording stops mid-session without alert; interviewer discovers the loss only after the session ends. Recovery requires re-interview, which produces different answers. |
| **Leading questions** | Interviewer's framing causes the interviewee to confirm rather than assert, producing claims that reflect the interviewer's assumptions rather than the interviewee's knowledge. |
| **Context collapse** | Interviewee uses internal shorthand, acronyms, or implicit references that are not captured in the recording; the extraction agent will not have the context to decode them. |
| **Scope drift** | Interview covers adjacent territory not in the question guide; produces rich material for domains not yet ready for population, creating extraction debt. |
| **Authority conflation** | Interviewer treats secondhand knowledge ("I think the payments team uses Redis") as firsthand ("the payments team uses Redis"), inflating confidence at the source. |

### Validation Rules

- [ ] Recording file exists and is playable
- [ ] Recording duration is within ±20% of scheduled duration
- [ ] Acquisition log is complete (all fields filled)
- [ ] Consent is on file for this session
- [ ] Document metadata envelope is present for every collected document

### Quality Metrics

| Metric | Target |
|--------|--------|
| Recording completion rate | 100% of scheduled sessions |
| Topic coverage rate | ≥ 80% of planned question areas covered |
| Audio quality pass rate | ≥ 95% of sessions usable without re-interview |

### Handoff Criteria

All raw artifacts are named per convention, logged in the acquisition log, and physically present in the intake directory. No session proceeds to Stage 2 until its acquisition log is complete.

---

## Stage 2 — Raw Source Storage

### Overview

Raw Source Storage converts raw artifacts into a durable, queryable, provenance-preserving source archive. Audio is transcribed. Documents are parsed into plain text. Every source receives a globally unique `source_id`. The archive is the permanent record of the organization's raw knowledge; it is never modified after ingestion.

Sources are stored in the `_raw/` domain, which is a reserved OBA domain separate from all knowledge domains. The `_raw/` domain is not queried by agents doing knowledge retrieval; it is queried only by extraction agents and for provenance audit.

### Inputs

- Raw recordings and documents from Stage 1
- Acquisition log entries

**Preconditions:** Stage 1 handoff criteria met. STT service available. Parsing tools available for all document formats in batch.

### Outputs

- **Source records:** One record per artifact: `{ source_id, source_type, ingested_at, ingested_by, transcript_path | document_path, quality_flags, acquisition_log_ref }`
- **Transcripts:** Plain-text transcripts with speaker labels (where diarization is possible) and timestamps at ≤ 30-second intervals
- **Normalized documents:** Plain text with metadata preserved; original file retained unchanged

### Responsible Actor

**PA Agent** — transcription and document parsing are deterministic, repeatable tasks suited to automated processing. The PA runs STT, applies diarization, parses documents, assigns source IDs, and writes source records. Humans are not involved in this stage except to review quality flags raised by the PA.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Speaker confusion** | Diarization assigns statements to the wrong speaker; extraction agent attributes knowledge to wrong authority source. |
| **Technical jargon misrecognition** | STT transcribes domain-specific terms incorrectly; extraction agent extracts incorrect entity names or claims. |
| **Silent encoding corruption** | Document parses without error but produces garbled text for certain sections (e.g., embedded tables, special characters); extraction agent works on corrupted input. |
| **Source ID collision** | ID generation produces duplicate IDs for concurrent ingestion jobs; provenance chains break. |

### Validation Rules

- [ ] Every artifact has exactly one source record with a unique `source_id`
- [ ] Transcript exists for every audio/video source
- [ ] Transcript contains speaker labels and timestamps
- [ ] Original files are unmodified (checksum matches)
- [ ] Source records are written to `_raw/` domain, not to any knowledge domain

### Quality Metrics

| Metric | Target |
|--------|--------|
| STT word error rate (estimated via spot check) | < 8% on domain vocabulary |
| Source record completeness | 100% of fields populated |
| Ingestion latency | < 4 hours from Stage 1 handoff |

### Handoff Criteria

All source records written. All transcripts and normalized documents present and checksummed. Quality flags reviewed and either cleared or escalated. No artifact proceeds to Stage 3 without a valid `source_id`.

---

## Stage 3 — Candidate KO Extraction

### Overview

A Specialist Extraction Agent reads normalized sources and proposes Candidate Knowledge Objects. Each candidate has all required OBA fields provisionally filled, a `source_ref` pointing to the specific source and timestamp or page range, and a `pipeline_state: PROPOSED`. Candidates exist in a staging area, not in the Brain.

This stage produces volume; Stage 7 produces quality. The extraction agent is instructed to err on the side of inclusion: it is better to propose a KO that a Steward rejects than to miss a KO that no one notices is absent.

### Inputs

- Source records from Stage 2 (`source_id`, transcript or document path)
- Current Brain state (read-only) — used to infer domain context and avoid extracting what is already known
- Domain Glossary (read-only) — used to normalize entity names and predicate registration

**Preconditions:** Source records present and checksummed. Extraction agent has read access to Brain and Glossary.

### Outputs

- **Candidate KO list:** Each candidate contains:
  - All mandatory OBA schema fields (provisionally filled)
  - `source_ref: { source_id, timestamp_range | page_range }`
  - `pipeline_state: PROPOSED`
  - `extraction_confidence: float` — the agent's confidence that this is a real, distinct KO worth proposing
  - `extraction_notes: string` — agent's reasoning for the proposal

### Responsible Actor

**Specialist Extraction Agent** — extraction requires reading comprehension across large source documents, pattern recognition for OBA KO types, and judgment about what constitutes a meaningful Knowledge Object vs. conversational filler. This is an agent task, not a PA task, because it requires structured reasoning about knowledge type classification. Human Interviewers do not perform extraction; their involvement in Stage 1 ends at handoff.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Type misclassification** | Agent extracts a Claim as an Entity or an Inference as a Claim, causing downstream schema validation failures and Steward confusion during review. |
| **Hallucinated entities** | Agent proposes an entity that was not actually mentioned, synthesizing from implied context; produces KOs with no valid source_ref timestamp. |
| **Provenance gap** | Agent proposes a KO but the source_ref timestamp points to a section where the claim is not actually made; provenance audit fails. |
| **Scope explosion** | Agent proposes candidates for every factual assertion in the source, including trivial ones (e.g., "the meeting was on Tuesday"), producing a review queue that overwhelms Stewards. |
| **Predicate free text** | Agent writes Claim predicates in natural language that doesn't match any registered predicate in the Domain Glossary, causing Write Gate failures later. |

### Validation Rules

- [ ] Every candidate has a valid `source_ref` with timestamp/page within the source document bounds
- [ ] Every candidate has `ko_type` set to a valid OBA type
- [ ] Every candidate has `extraction_confidence` in [0, 1]
- [ ] No candidate references entities or KoIds that do not exist in the Brain or in the same candidate batch
- [ ] Claim predicates are flagged if not found in Domain Glossary

### Quality Metrics

| Metric | Target |
|--------|--------|
| Candidates per interview hour | 15–40 (below 15 suggests under-extraction; above 40 suggests scope explosion) |
| Type distribution | At least 3 KO types represented per batch |
| Provenance gap rate | < 5% of candidates |

### Handoff Criteria

Candidate list is complete. Every candidate has `pipeline_state: PROPOSED`. Extraction run is logged with source IDs processed and candidate count. Provenance gap rate is within threshold or flagged for Steward awareness.

---

## Stage 4 — Duplicate Detection

### Overview

Duplicate Detection compares each candidate against the existing Brain state and against other candidates in the same batch. It runs a pre-flight simulation of Write Gate Step 2 before human review, so Stewards do not waste review time on duplicates.

Each candidate receives a tag: `NEW`, `PROBABLE_DUPLICATE`, `SUPERSEDES`, or `CONFLICTS_WITH`. Tagged candidates are not removed — they are presented to Stewards with their tag and the matching KO, enabling informed disposition.

### Inputs

- Candidate KO list (pipeline_state: PROPOSED)
- Current Brain state (read-only)
- Domain Glossary aliases

**Preconditions:** Candidate list is complete. Brain read access is available.

### Outputs

- Candidate list with `dedup_tag` added to each candidate:
  - `NEW` — no match found
  - `PROBABLE_DUPLICATE: { ko_id, similarity_score }` — likely already in Brain
  - `SUPERSEDES: { ko_id }` — candidate is a newer version of an existing KO
  - `CONFLICTS_WITH: { ko_id, conflict_description }` — candidate contradicts an existing KO
- Within-batch dedup: candidates that duplicate each other are linked with `intra_batch_duplicate_of`

### Responsible Actor

**PA Agent** — deduplication is algorithmic: entity slug matching, alias expansion, semantic similarity on Claim objects using registered predicates. The PA runs this without human input. Results are presented to Stewards in Stage 7; this stage does not make disposition decisions.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Synonym blindness** | Different phrasings for the same entity escape alias matching (e.g., "payments service" vs. "payment-svc"); genuine duplicates tagged NEW. |
| **Over-deduplication** | Two semantically similar but genuinely distinct Claims are tagged PROBABLE_DUPLICATE; Steward approves both but must explicitly override the tag. |
| **Stale Brain comparison** | Brain state changes between Stage 3 extraction and Stage 4 dedup; comparison runs against an intermediate state. |
| **Intra-batch blind spot** | Two candidates in the same batch duplicate each other but the dedup check only compares against Brain state, not the batch itself. |

### Validation Rules

- [ ] Every candidate has a `dedup_tag` set
- [ ] PROBABLE_DUPLICATE tags include the matching `ko_id` and similarity score
- [ ] CONFLICTS_WITH tags include a human-readable `conflict_description`
- [ ] Intra-batch duplicate check was run (logged)

### Quality Metrics

| Metric | Target |
|--------|--------|
| Dedup detection rate (estimated via Steward override tracking) | > 90% of true duplicates tagged |
| False positive rate (Steward overrides of PROBABLE_DUPLICATE) | < 15% |

### Handoff Criteria

Every candidate has a `dedup_tag`. Intra-batch duplicate check is logged as complete.

---

## Stage 4a — Candidate KO Workspace

### Overview

The Candidate KO Workspace is a structured staging area that sits between Duplicate Detection (Stage 4) and Relationship Discovery (Stage 5). Every KO proposed by an extraction agent is written to the workspace as a Candidate KO (`.cko.yaml` file) before any Brain interaction occurs. The workspace is not the Brain. KOs in the workspace are mutable, unindexed, and carry no trust weight until approved.

The workspace enforces a hard invariant: **no KO enters the Brain without steward approval**.

Placing the workspace after Stage 4 (Duplicate Detection) means algorithmic dedup runs first as a cheap filter — stewards only review candidates that are genuinely novel or whose duplicate status requires human judgment. Placing it before Stage 5 (Relationship Discovery) means relationship graph work only happens on approved candidates, not on candidates that may be rejected, halving the wasted computation at scale.

### Why This Architecture Is Superior at Scale

At small Brain size (< 1,000 KOs) a direct-commit pipeline is workable. At 100,000+ KOs with many concurrent agents, direct commit produces three compounding failure modes:

**1. Noise accumulation.** Agents extract at machine speed. Without a workspace gate, every extraction error — wrong inference, misattributed claim, stale data, hallucinated relationship — enters the Brain and is immediately indexed. Removing it later requires identifying it, superseding it, and repairing all downstream KOs that referenced it. At scale, this becomes impossible.

**2. Trust collapse.** Brain trust scores are computed against committed KOs. A batch of low-quality agent commits immediately lowers the composite trust score of every domain they touch. In a 1M-KO Brain, a single rogue agent batch can corrupt the trust signal for thousands of downstream queries before the error is detected.

**3. Concurrent agent conflicts.** With N agents writing simultaneously, two agents can extract contradictory Claims from different sources. Without a workspace, both enter the Brain, the dispute is detected only at query time, and the conflict resolution protocol runs under pressure. The workspace is a natural serialization point: conflicting candidates are visible side-by-side before either is committed.

The workspace inverts the problem: agents produce candidates at machine speed, candidates accumulate in a mutable staging area, and the Brain only grows through deliberate steward decisions. Scale is absorbed by the workspace, not by the Brain.

### Storage Representation

File-based, in the `_workspace/` reserved directory at the Brain root:

```
{brain-root}/
└── _workspace/
    ├── _pending/
    │   └── {batch-id}/
    │       └── {cko-id}.cko.yaml
    ├── _rejected/
    │   └── {cko-id}.cko.yaml
    └── _deferred/
        └── {cko-id}.cko.yaml
```

**Why file-based and not a database:** OBS-001 is file-first and Git-backed. Workspace files must be inspectable without tooling, portable across environments, and auditable without infrastructure. A steward must be able to open any `.cko.yaml` in a text editor and make a decision. Database-backed workspaces require running infrastructure; file-based workspaces require only a filesystem. At the scale where a database becomes necessary, the RI-001 StorageAdapter abstraction provides the migration path without changing the workspace contract.

### Candidate KO Schema (.cko.yaml)

```yaml
candidate_id: "cko-{YYYYMMDD}-{seq}"
status: pending  # pending | approved | rejected | merged | split | deferred
batch_id: "batch-{YYYYMMDD}-{seq}"
created_at: "ISO-8601"

proposed_ko:
  ko_type: entity | claim | relationship | evidence | inference
  domain: string
  # all fields that would appear in the committed .ko.yaml

extraction:
  source_ref: string           # interview session, document, harvest batch
  extracted_by: string         # agent ID or "knowledge-engineer"
  extracted_at: "ISO-8601"
  rationale: string            # why this KO was extracted
  transcript_ref: string       # timestamp or page ref in source

evidence:
  - string                     # quoted evidence supporting this KO

proposed_relationships:
  - type: string
    target_ko_id: string
    direction: from | to

confidence:
  raw: float
  source_authority: float
  evidence_quality: float
  consistency: float
  composite: float

dedup_tag: NEW | PROBABLE_DUPLICATE | SUPERSEDES | CONFLICTS_WITH
dedup_match: string | null     # ko_id of matched Brain KO, if any

similar_kos:
  - ko_id: string
    similarity_score: float
    reason: string

duplicate_probability: float   # 0.0–1.0
merge_candidate: string | null # ko_id of existing KO to merge into
split_suggestion: string | null

steward:
  action: null | approve | reject | merge | split | edit | defer
  notes: string | null
  reviewed_by: string | null
  reviewed_at: string | null
  edit_applied: boolean
```

### Steward Actions

| Action | Effect |
|--------|--------|
| **Approve** | `.cko.yaml` promoted to `.ko.yaml`, moved to domain path, enters Stage 5 (Relationship Discovery) |
| **Reject** | `.cko.yaml` archived to `_rejected/` with mandatory written rationale; logged in dispute-log |
| **Merge** | Candidate merged with existing Brain KO or another candidate; supersession chain created |
| **Split** | Candidate split into two or more candidates; each re-enters workspace separately |
| **Edit** | Steward modifies proposed KO fields before approval; all edits logged in the file |
| **Defer** | `.cko.yaml` moved to `_deferred/`; revisited in next review cycle; max deferral age: 14 days |

### Batch Review Protocol

Stewards review candidates in batch, not one at a time. Review cadence: daily during active population, weekly during maintenance. A review session produces:
- A decision (approve / reject / merge / split / edit / defer) for every pending candidate
- Written rationale for every rejection (required; empty rationale is a validation failure)
- Merge instructions for all detected duplicates

### Rejected Candidate Archive

Rejected candidates are **never deleted**. They are archived to `_rejected/` with full provenance. The rejection archive is **negative knowledge** — it records what was proposed and found incorrect, outdated, confidential, or already known. At scale this prevents re-extraction of the same wrong information by future agents or new team members running fresh harvests.

The Write Gate checks the rejection archive during Step 2 (Dedup Detection). A new candidate whose content hash is within 15% similarity of a rejected candidate is automatically flagged for steward attention before it re-enters the workspace.

### Inputs

- Candidate KO list from Stage 4, each with a `dedup_tag`
- Current Brain state (read-only, for context during review)
- Rejection archive (read-only)

### Outputs

- Approved candidates: `.cko.yaml` files with `status: approved`, ready for Stage 5
- Rejected candidates: archived to `_rejected/` with rationale
- Deferred candidates: moved to `_deferred/`
- Workspace review entry in health-log.md

### Responsible Actor

**Domain Steward** — workspace review is a human judgment task. The steward reads each candidate, checks its evidence, evaluates its rationale, compares it against similar KOs, and makes a disposition decision. No agent may approve candidates autonomously. The PA Agent may surface summary statistics and sort candidates by priority (highest duplicate probability first) but the disposition decision belongs to the steward.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Workspace bypass** | Agent writes directly to Brain domain path; governance violation; detected by `oba verify --level=fast` |
| **Approval without review** | Steward bulk-approves without reading; indistinguishable from a no-workspace pipeline |
| **Rejection without rationale** | Rejected candidate has no written reason; institutional memory is lost; validation failure |
| **Workspace accumulation** | Candidates pile up faster than steward can review; increase review cadence or add steward capacity |
| **Stale deferred candidates** | Deferred candidates age past 14 days without decision; alert fires; global steward escalates |
| **Edit not logged** | Steward edits candidate fields but `edit_applied` is not set; audit trail gap |

### Validation Rules

- [ ] All candidates from this batch have `status` ≠ `pending` before handoff to Stage 5
- [ ] Every candidate has a `candidate_id`, `batch_id`, `rationale`, and at least one `evidence` entry
- [ ] No `.cko.yaml` file exists in any Brain domain path (workspace files must stay in `_workspace/`)
- [ ] All rejected candidates have non-empty `steward.notes`
- [ ] No deferred candidate is older than 14 days
- [ ] Review session is logged in health-log.md

### Quality Metrics

| Metric | Target | Alert Condition |
|--------|--------|----------------|
| Approval rate (no edit) | > 70% | < 50% → extraction quality problem |
| Edit rate | informational | > 40% → extraction prompt needs improvement |
| Rejection rate | < 20% | > 30% sustained → extraction quality problem |
| Duplicate detection rate | > 90% of true duplicates flagged | track via steward override rate |
| Deferral age (median) | < 7 days | any candidate > 14 days → P2 alert |
| Review velocity | ≥ 20 candidates/steward-hour | < 10 → review tooling problem |

### Handoff Criteria to Stage 5

Stage 4a is complete when ALL of the following are true:
- No candidate has `status: pending` in `_workspace/_pending/`
- All approved candidates have valid `.cko.yaml` with all required fields populated
- All rejections have non-empty `steward.notes`
- Workspace review session logged in `_governance/health-log.md`

---

## Stage 5 — Relationship Discovery

### Overview

Relationship Discovery reads the candidate batch and the current Brain subgraph to propose Relationship KOs and `related[]` additions. Where Stage 3 extracts individual KOs, Stage 5 constructs the graph structure connecting them.

A Brain without relationships is a flat list of facts. Relationships are what enable agents to traverse from a question to a context to an answer across domain boundaries. This stage is as important as extraction.

### Inputs

- Candidate KO list (dedup-tagged)
- Current Brain subgraph (read-only) — the full graph of existing KOs and their relationships, not just the domains covered in this batch

**Preconditions:** Stage 4 complete. Brain read access available.

### Outputs

- **Proposed Relationship KOs:** Each with `subject_entity`, `predicate` (from approved taxonomy), `object_entity`, `source_ref`, `pipeline_state: PROPOSED`
- **`related[]` additions:** For existing KOs that should gain pointers to new candidates or to other existing KOs discovered during this session
- **Relationship rationale log:** For each proposed relationship, the reasoning from the source that supports it

### Responsible Actor

**Specialist Relationship Agent** — relationship discovery requires reading across multiple KOs simultaneously, understanding the semantic connections between them, and applying the OBA relationship type taxonomy correctly. This is a distinct specialist from the Extraction Agent because the reasoning pattern is different: extraction reads linearly through a source; relationship discovery reads laterally across the whole candidate batch and Brain.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Phantom relationship** | Agent proposes a DEPENDS_ON relationship between two systems that are mentioned in proximity but not actually dependent; source_ref does not support the claim. |
| **Wrong relationship type** | Agent uses MANAGES where OWNS is correct, or USES where DEPENDS_ON is correct; Steward must catch during review. |
| **Missing cross-domain edges** | Agent only discovers relationships within the batch's primary domain, missing connections to existing Brain KOs in other domains. |
| **Relationship explosion** | Agent proposes a relationship between every pair of entities in the batch; signal-to-noise collapses. |

### Validation Rules

- [ ] Every proposed Relationship KO has both endpoints present (in Brain or in candidate batch)
- [ ] All relationship predicates are drawn from the approved OBA relationship type taxonomy
- [ ] Every proposed relationship has a `source_ref` or an explicit `inferred_from: [source_ko_ids]`
- [ ] Relationship rationale log is complete

### Quality Metrics

| Metric | Target |
|--------|--------|
| Relationships proposed per 10 entity candidates | 4–12 |
| Cross-domain relationships as % of total | ≥ 20% |
| Steward rejection rate of proposed relationships | < 25% |

### Handoff Criteria

Relationship proposal list is complete. Rationale log is complete. No proposed relationship has a missing endpoint.

---

## Stage 6 — Confidence Scoring

### Overview

Every candidate KO is assigned a `confidence` score using the OBA split trust formula. Scoring is deterministic given the inputs; the scoring agent applies the formula and logs each component value. Candidates that fall below the minimum confidence floor are flagged with `recommend: REJECT`.

Confidence scoring is not a subjective rating. It is an evidence-based computation. The scoring rationale is a permanent record that enables future recalculation when formula components change.

### Inputs

- Candidate KO list (with relationships attached)
- Authority Registry (to look up authority levels for `authoritative_role` values)
- Source record quality assessments from Stage 2

**Preconditions:** Stages 3–5 complete. Authority Registry accessible.

### Outputs

- Candidate KOs with `confidence` set and `confidence_rationale: { authority_score, evidence_score, freshness_score, consistency_score, formula_version }` attached
- Candidates below threshold (< 0.40 for Claims, < 0.55 for Entities) flagged with `recommend: REJECT`

**Formulas applied:**
- Claims and Inferences: `confidence = authority×0.30 + evidence_quality×0.35 + freshness×0.20 + consistency×0.15`
- Entities, Relationships, Evidence: `confidence = authority×0.45 + freshness×0.30 + consistency×0.25`

### Responsible Actor

**PA Agent** — confidence scoring is a formula application. The PA looks up authority levels, assesses source freshness from the acquisition timestamp, applies the formula, and logs rationale. No human judgment is required for scoring; human judgment is applied in Stage 7 where Stewards can override recommendations.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Unregistered role** | `authoritative_role` value is not in the Authority Registry; authority score cannot be computed; PA defaults to 0.0, severely understating confidence. |
| **Freshness anchor error** | PA uses ingestion date instead of knowledge date for freshness calculation; a claim about a 2-year-old decision appears fresh. |
| **Evidence score inflation** | PA rates source quality based on document length or production value rather than evidential weight; slides from an all-hands meeting score higher than they should. |
| **Formula version mismatch** | Scoring agent applies an outdated formula version; scored confidence values are not comparable to existing Brain KOs. |

### Validation Rules

- [ ] Every candidate has `confidence` in [0, 1]
- [ ] Every candidate has `confidence_rationale` with all four component scores
- [ ] `formula_version` is recorded and matches the current pipeline version
- [ ] Candidates with unregistered `authoritative_role` are flagged (not silently defaulted)

### Quality Metrics

| Metric | Target |
|--------|--------|
| % of candidates with complete confidence rationale | 100% |
| % of candidates flagged recommend:REJECT | < 20% per batch (higher suggests extraction scope problems) |
| Avg confidence score by KO type | Monitored for drift across batches |

### Handoff Criteria

All candidates have `confidence` and `confidence_rationale` set. Flagged candidates are identified. Formula version matches pipeline version.

---

## Stage 7 — Human Review

### Overview

Domain Stewards review every candidate in their domain and assign a disposition. This is the primary quality gate of the pipeline. No KO enters the Brain without passing through a human who is accountable for that domain.

Stewards receive candidates grouped by domain, sorted by dedup tag (CONFLICTS_WITH first, then PROBABLE_DUPLICATE, then SUPERSEDES, then NEW), with their confidence scores and relationships attached.

### Inputs

- Candidate KO list (scored, relationship-tagged, dedup-tagged)
- Current Brain state for their domain (for context during review)
- Domain Glossary

**Preconditions:** Stages 3–6 complete. Domain Steward availability confirmed before batch is submitted for review.

### Outputs

- Each candidate has disposition:
  - `APPROVE` — accept as proposed
  - `REJECT: { reason }` — do not insert; reason logged
  - `REVISE: { field, corrected_value, reason }` — insert with specified corrections
  - `DEFER: { reason, review_by_date }` — hold for later batch; must have a future date

### Responsible Actor

**Domain Steward** — only the person accountable for a domain's accuracy has the authority to approve knowledge about that domain. The Steward cannot delegate this to the PA. The Steward can request additional context from the PA (e.g., "show me the source_ref transcript for this claim") but makes all disposition decisions personally.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Rubber-stamping** | Steward approves all candidates without meaningful review; Brain accumulates noise at full extraction rate. Signal: near-zero rejection/revision rate over multiple batches. |
| **Overcautious rejection** | Steward rejects correct candidates due to unfamiliarity with the domain boundary; Brain under-populates. Signal: rejection rate > 40% on a domain. |
| **Correction without source** | Steward revises a candidate to a different value without citing a source; the corrected value has no provenance. |
| **Deferred and forgotten** | Steward defers candidates with no realistic plan to review; deferred queue grows indefinitely. |
| **Domain boundary dispute** | Two Stewards both claim or both disclaim responsibility for a candidate; candidate stalls without a resolution path. |

### Validation Rules

- [ ] Every candidate in the batch has a disposition set
- [ ] Every REJECT has a `reason` string (minimum 10 characters)
- [ ] Every REVISE has `field`, `corrected_value`, and `reason` all set
- [ ] Every DEFER has a `review_by_date` in the future
- [ ] Steward identity is logged against each disposition (not just "Steward approved the batch")

### Quality Metrics

| Metric | Target |
|--------|--------|
| Review throughput | ≥ 20 candidates/hour per Steward |
| Rejection rate | 5–30% (outside range indicates calibration issue) |
| Revision rate | 10–25% |
| Steward review lag | < 72 hours from batch submission |

### Handoff Criteria

All candidates have dispositions. All REVISE corrections have been applied to the candidate. Steward identity logged per candidate. Deferred candidates removed from batch and queued separately.

---

## Stage 8 — Approval Workflow

### Overview

The Brain Steward reviews the full batch as a single unit before authorizing Write Gate submission. Where Domain Stewards check domain accuracy, the Brain Steward checks cross-domain consistency: do the approved candidates contradict each other across domain boundaries? Do the proposed relationships create unexpected graph structures? Is the batch internally coherent?

This stage is a cross-domain consistency check, not a re-review of individual KOs.

### Inputs

- APPROVE-dispositioned candidates from Stage 7
- Proposed Relationship KOs from Stage 5 (Steward-approved)
- Current Brain state (full, read-only)

**Preconditions:** Stage 7 complete. Brain Steward availability confirmed.

### Outputs

- `batch_approved: true | false`
- If false: list of specific concerns with candidates identified by provisional KoId
- If true: `batch_authorization: { authorized_by, authorized_at, batch_id, pipeline_version }`

### Responsible Actor

**Brain Steward** — the Brain Steward is the sole authority over the Brain's overall coherence. Domain Stewards cannot authorize Write Gate submission; only the Brain Steward can. This separation ensures that cross-domain conflicts are caught before insertion rather than after.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Batch rubber-stamping** | Brain Steward approves without reviewing cross-domain relationships; inter-domain contradictions enter the Brain. |
| **Brain Steward bottleneck** | Brain Steward is unavailable; batches queue; Stewards become frustrated and begin seeking workarounds. |
| **Retroactive approval** | Batch is inserted first, approved nominally after; the approval record is fabricated. |
| **Stale batch** | Batch sits in approval queue for > 7 days while Brain continues to receive other writes; approved candidates may now conflict with more recent Brain state. |

### Validation Rules

- [ ] Brain Steward has reviewed the cross-domain relationship proposals specifically
- [ ] `authorized_at` timestamp is ≤ 7 days from Stage 7 completion
- [ ] `batch_id` is unique
- [ ] No candidates with `REJECT` or `DEFER` disposition are included in the authorized batch

### Quality Metrics

| Metric | Target |
|--------|--------|
| Brain Steward authorization lag | < 24 hours from Stage 7 completion |
| Batch rejection rate at this stage | < 5% (higher indicates Stage 7 review quality issues) |

### Handoff Criteria

`batch_authorization` record exists. Batch contains only APPROVE-dispositioned candidates. Batch age is < 7 days.

---

## Stage 9 — Brain Insertion

### Overview

The authorized batch is submitted to the OBA Write Gate. Every KO in the batch passes through all seven Write Gate steps independently. Rejections produce structured error reports. Failures feed back to Stage 7 for re-review, not to the extraction stages — the source material has not changed; the KO formulation needs correction.

This stage is the only point at which KOs are actually written to the Brain.

### Inputs

- Authorized batch from Stage 8
- Write Gate (OBA-compliant implementation)

**Preconditions:** `batch_authorization` record present. Write Gate is available. Brain is not in maintenance mode.

### Outputs

- Committed KOs (in Brain, `status: active`, `committed_at` set)
- Write Gate rejection reports: `{ ko_provisional_id, failed_step, reason, actionable_correction }`
- Insertion log: `{ batch_id, submitted_at, committed_count, rejected_count, rejection_refs }`

### Responsible Actor

**Write Gate (automated)** for the actual insertion. **PA Agent** for submission orchestration, retry logic, and failure report routing. Rejected KOs are routed back to the Domain Steward who approved them, with the Write Gate rejection reason attached.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Schema drift rejection** | Write Gate enforces a newer schema version than the pipeline used during extraction; fields that were valid in Stage 3 are now invalid. |
| **Relationship pointer breakage** | A Relationship KO approved in Stage 7 references an entity whose KoId was changed by a concurrent write between Stage 7 and Stage 9. |
| **Write serialization timeout** | Brain is under write load; batch submission serialization lock times out; partial batch may commit. |
| **Silent partial success** | Batch submission reports success but only a subset of KOs were committed; insertion log is incomplete. |

### Validation Rules

- [ ] Insertion log shows `committed_count + rejected_count = submitted_count`
- [ ] Every rejection has an `actionable_correction` field
- [ ] No KO is marked committed without a `committed_at` timestamp
- [ ] Rejected KOs are re-queued for Stage 7 review (not silently dropped)

### Quality Metrics

| Metric | Target |
|--------|--------|
| First-pass commit rate | ≥ 85% |
| Rejection category: schema error | < 5% |
| Rejection category: relationship pointer | < 3% |

### Handoff Criteria

Insertion log is complete. Committed KOs are present in Brain with `committed_at` set. Rejected KOs are re-queued with rejection reasons.

---

## Stage 10 — Post-Write Validation

### Overview

After a batch commits, an automated validation run checks the Brain's health in the affected domains. This is a regression check: does the committed batch leave the Brain in a better state than it was in before? Unexpected regressions — a sudden drop in freshness score, a spike in orphan rate — indicate a pipeline failure that must be investigated before the next batch runs.

### Inputs

- Committed KO list from Stage 9
- Pre-batch Brain health snapshot (taken before Stage 9 ran)
- Current Brain state (post-commit)

**Preconditions:** Stage 9 complete. Brain Health monitoring available.

### Outputs

- **Validation report:** `{ batch_id, validated_at, health_delta, orphan_check, freshness_delta, coverage_delta, alerts }`
- **Alerts:** Any metric that regressed beyond tolerance triggers an alert to the Brain Steward
- **Domain coverage update:** Coverage Matrix updated for affected domains

### Responsible Actor

**PA Agent** for the automated validation run. **Brain Steward** reviews the report and signs off. Alerts require Brain Steward acknowledgment before the next batch can be submitted.

### Failure Modes

| Failure | Description |
|--------|-------------|
| **Orphan creation** | Committed Relationship KOs reference entities that were not committed (Write Gate rejected them in Stage 9); graph has dangling edges. |
| **Health score regression ignored** | PA runs validation and produces a report showing regression; Brain Steward does not review; next batch runs on a degraded Brain. |
| **Coverage delta mismatch** | Committed KOs are in a domain not reflected in the Coverage Matrix; coverage tracking is incomplete. |
| **Validation runs but doesn't block** | Alerts are generated but no mechanism prevents the next batch from running; alerts accumulate and lose urgency. |

### Validation Rules

- [ ] All `related[]` KoId references in committed KOs resolve to existing Brain KOs
- [ ] Orphan rate has not increased by more than 2% from pre-batch baseline
- [ ] Brain Health score has not decreased (any decrease requires investigation)
- [ ] Coverage Matrix is updated for all affected domains
- [ ] Validation report is signed by Brain Steward before next batch is authorized

### Quality Metrics

| Metric | Target |
|--------|--------|
| Orphan rate post-batch | < 2% |
| Brain health score delta | ≥ 0 (regression triggers alert) |
| Domain coverage delta | > 0 for all domains in batch |
| Validation report sign-off lag | < 24 hours |

### Handoff Criteria

Validation report is complete and signed. No unacknowledged alerts. Coverage Matrix is updated. Next batch may proceed.

---

## §11 — Pipeline State Machine

A single candidate KO moves through the following states:

```
PROPOSED        (Stage 3 output)
    ↓
DEDUPED         (Stage 4 complete — dedup_tag assigned)
    ↓
RELATIONSHIP_TAGGED  (Stage 5 complete — relationships proposed)
    ↓
SCORED          (Stage 6 complete — confidence assigned)
    ↓
UNDER_REVIEW    (Stage 7 in progress)
    ↓
APPROVED        → Stage 8 → Stage 9 → INSERTED → VALIDATED
REJECTED        → logged, not reprocessed
DEFERRED        → held, re-enters at Stage 7 in future batch
REVISE          → corrections applied → back to UNDER_REVIEW
    ↓ (if Stage 9 rejects)
INSERTION_FAILED  → error report → back to UNDER_REVIEW with Write Gate reason
```

State transitions are logged. A KO may not skip states. A KO in DEFERRED state for > 30 days without a scheduled review date is escalated to Brain Steward.

---

## §12 — Pipeline Invariants

These rules apply across all stages. They may not be overridden by pipeline variants.

1. **Provenance is preserved end-to-end.** Every committed KO can be traced to a specific source document and timestamp via its `source_ref`. A KO without traceable provenance may not be committed.

2. **Source documents are immutable after ingestion.** Files stored in Stage 2 are never edited, re-transcribed (replacing the original), or deleted. A corrected transcript is stored as a new source record with a `supersedes` reference.

3. **No KO enters the Brain without Stage 7 disposition.** The Write Gate may not be submitted to directly, bypassing the review pipeline. Emergency insertions require Brain Steward written authorization and a retroactive Stage 7 review within 48 hours.

4. **The Brain Steward is the sole Write Gate submission authority.** Domain Stewards approve individual KOs. The Brain Steward authorizes the batch. This separation cannot be collapsed.

5. **Rejected KOs are never silently dropped.** Every rejected candidate — whether rejected by a Domain Steward (Stage 7) or by the Write Gate (Stage 9) — is logged with a reason and retained in the pipeline record indefinitely.

6. **Pipeline version is recorded on every batch.** A batch processed under pipeline v1.0 and a batch processed under pipeline v1.1 are not directly comparable. Version skew must be documented.

7. **Alerts block the next batch.** An unacknowledged Stage 10 alert prevents the Brain Steward from authorizing the next batch. This prevents alert fatigue from becoming silent Brain degradation.

---

## §13 — Actor Responsibilities Summary

| Actor | Stages | Decision Authority | Escalation Path |
|-------|--------|-------------------|-----------------|
| Human Interviewer | 1 | Elicitation scope and depth | Brain Steward (scope disputes) |
| PA Agent | 2, 4, 6, 9, 10 | Automated processing only; no dispositions | Domain Steward (flagged anomalies) |
| Specialist Extraction Agent | 3 | Candidate proposal only | PA Agent (tool failures) |
| Specialist Relationship Agent | 5 | Relationship proposal only | Domain Steward (taxonomy disputes) |
| Domain Steward | 7 | Disposition of candidates in their domain | Brain Steward (boundary disputes) |
| Brain Steward | 8, 10 (sign-off) | Batch authorization; alert acknowledgment | Organizational leadership |
| Write Gate | 9 | Schema enforcement only | PA Agent (error report routing) |

---

## §14 — Pipeline Metrics Dashboard

Track these metrics across all pipeline runs to detect systemic degradation:

| Metric | Computation | Healthy Range | Alert Threshold |
|--------|-------------|---------------|-----------------|
| End-to-end throughput | Committed KOs / interview hours consumed | 8–25 KOs/hr | < 5 or > 40 |
| First-pass commit rate | Committed / submitted to Write Gate | ≥ 85% | < 70% |
| Steward review lag | Stage 8 auth date − Stage 6 completion date | < 72h | > 7 days |
| Duplicate detection rate | (Steward-confirmed duplicates) / (tagged PROBABLE_DUPLICATE) | > 85% | < 70% |
| Rejection rate | Stage 7 REJECT / total candidates | 5–30% | > 40% or < 2% |
| Relationship density | Relationship KOs / Entity KOs per batch | 0.4–1.2 | < 0.2 |
| Brain health delta | Post-batch score − pre-batch score | ≥ 0 | < −0.05 |
| Interview-to-commit lag | committed_at − session_date | < 14 days | > 30 days |

---

## §15 — Common Systemic Failure Patterns

### 15.1 Rubber-Stamp Review Syndrome

**Description:** Domain Stewards approve all or nearly all candidates without meaningful review, typically because the review queue is large and the cognitive overhead is high.

**Detection signals:** Rejection rate < 2% over two consecutive batches; Steward throughput exceeds 60 candidates/hour (impossible for genuine review); revision rate near zero.

**Remedy:** Reduce batch size (cap at 30 candidates per domain per Steward session); introduce a mandatory minimum review time (e.g., 90 seconds per candidate enforced by UI); Brain Steward spot-audits 10% of approved candidates before Stage 8 authorization.

### 15.2 Interview-to-Extraction Lag

**Description:** Recordings are not processed promptly; Stage 2 and Stage 3 fall behind the interview schedule. Context that the interviewer holds in working memory — the subtext, the hesitations, the corrections — is unavailable during extraction.

**Detection signals:** Interview-to-commit lag > 21 days; Steward revisions frequently note "this doesn't match what was said" without being able to cite a different source_ref.

**Remedy:** Enforce a 48-hour SLA from interview completion to Stage 3 output. Schedule extraction runs as fixed recurring jobs, not as reactive tasks.

### 15.3 Scope Creep in Extraction

**Description:** The Extraction Agent proposes candidates for peripheral content — organizational social dynamics, meeting logistics, opinions not held by the speaker — leading to noisy batches that overwhelm Steward review.

**Detection signals:** Candidates/interview-hour > 40; rejection rate > 40%; Stewards report that most candidates are "not real knowledge."

**Remedy:** Tighten extraction agent instructions with explicit exclusion criteria (no procedural statements, no social observations, no self-referential statements about the interview itself). Add a pre-review filter stage where the PA removes candidates with `extraction_confidence < 0.3`.

### 15.4 Steward Bottleneck

**Description:** A single domain has a single Steward who is unavailable (travel, illness, departure); that domain's entire batch stalls and blocks downstream stages.

**Detection signals:** Steward review lag > 7 days for one domain; Brain Steward authorization held up across unrelated domains because one domain is incomplete.

**Remedy:** Every domain must have a designated backup Steward. Domains with no backup are a governance defect. Deferred candidates from a stalled domain can be separated from the batch and the rest submitted independently.

### 15.5 Provenance Decay

**Description:** Source references are present in Stage 3 candidates but are not validated; by the time a committed KO's provenance is audited, the timestamp or page reference no longer locates the claim in the source.

**Detection signals:** Provenance audits fail at > 10% rate; `source_ref` timestamps consistently point to sections adjacent to the actual claim.

**Remedy:** Stage 3 validation must include automated verification that the source_ref timestamp/page contains text consistent with the proposed KO. Implement a provenance spot-check in Stage 10 post-write validation.

---

## §16 — Pipeline Versioning and Evolution

### Version Recording

Every batch carries a `pipeline_version` field set at Stage 8 authorization. This field is immutable; it records the pipeline version under which the batch was processed, not the current pipeline version at time of reading.

### Versioning Policy

Pipeline changes fall into three categories:

| Category | Example | Version Increment | Existing KOs Affected |
|----------|---------|-------------------|----------------------|
| Patch | Clarification of a validation rule | v1.0 → v1.0.1 | None |
| Minor | New quality metric added | v1.0 → v1.1 | None |
| Major | Change to trust formula, stage added or removed | v1.0 → v2.0 | May require re-scoring |

### Major Version Migration

A major version change requires:
1. Existing KOs produced under the prior version retain their `confidence_rationale.formula_version` and are not automatically re-scored
2. A migration specification document (following OBA-006-F format) is produced, identifying which KOs are affected and what recalculation is required
3. Re-scored KOs are treated as REVISE candidates and pass through Stage 7 before update

A Brain may contain KOs produced under multiple pipeline versions simultaneously. The `confidence_rationale.formula_version` field enables version-aware querying.

---

*OBA Brain Population Pipeline — Specification v1.0*  
*Status: Normative — applicable to all OBA Brain implementations*
