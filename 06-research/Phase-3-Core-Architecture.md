# OBA Phase 3 — Core Architecture

**Status:** Complete  
**Version:** 1.0  
**Scope:** The universal, industry-agnostic architecture that all OBA implementations inherit. Nothing in this document is specific to any organization, industry, or technology vendor.

---

## Architecture Overview

OBA is organized in seven layers. Each layer has a defined interface with the layers above and below it. The layers are:

```
┌──────────────────────────────────────────────────────────────────┐
│  7. OPERATIONAL LAYER   — Health, monitoring, alerting           │
├──────────────────────────────────────────────────────────────────┤
│  6. EXTENSION LAYER     — Industry overlays, compliance plugins  │
├──────────────────────────────────────────────────────────────────┤
│  5. INTELLIGENCE LAYER  — Search, retrieval, reasoning, synthesis│
├──────────────────────────────────────────────────────────────────┤
│  4. AGENT LAYER         — Agent model, communication, lifecycle  │
├──────────────────────────────────────────────────────────────────┤
│  3. GOVERNANCE LAYER    — Lifecycle, access, validation, audit   │
├──────────────────────────────────────────────────────────────────┤
│  2. STORAGE LAYER       — Pluggable adapters (Git, Graph, Vector)│
├──────────────────────────────────────────────────────────────────┤
│  1. KNOWLEDGE CORE      — Entities, claims, relationships,       │
│                            provenance, ontology                   │
└──────────────────────────────────────────────────────────────────┘
```

The Knowledge Core (Layer 1) is the stable center. Everything above it may evolve. The Core must not be broken by changes in higher layers or storage adapters.

---

## Layer 1: Knowledge Core

### 1.1 The Knowledge Model

The fundamental unit of knowledge in OBA is not a document. It is a **Knowledge Object (KO)**.

A Knowledge Object is one of five types:

| Type | Description | Examples |
|------|-------------|---------|
| **Entity** | A significant, named thing in the organization's world | Person, Team, Product, Project, System, Decision, Event |
| **Claim** | An assertion about an entity or relationship, at a point in time | "Service A uses Redis." "CTO decided to migrate auth by Q3." |
| **Relationship** | A typed connection between two entities | Person→manages→Team; Decision→resolves→Incident |
| **Evidence** | A traceable observation that supports or refutes a Claim | Log file excerpt, meeting transcript, configuration file |
| **Inference** | A derived Claim produced from existing Claims + reasoning | Derived from two Claims via a named reasoning pattern |

**Every Knowledge Object has:**

```yaml
# Universal fields (all KO types)
oba_version:    "1.0"        # Schema version — enables forward compatibility
ko_type:        entity|claim|relationship|evidence|inference
ko_id:          "[type]-[slug]-[YYYYMMDD]"   # Immutable after creation
created_at:     ISO-8601 datetime
created_by:     "[agent-id | human-id]"
owner:          "[agent-id | human-id | role-id]"
authority_source: "[role-id | person-id]"    # Who can make binding claims on this
status:         draft|active|superseded|disputed|archived
tier:           0|1|2|3|4               # Knowledge tier (ephemeral→permanent)
classification: public|internal|confidential|restricted
domain:         "[domain-slug]"          # Knowledge domain this belongs to
confidence:     0.0–1.0                  # Current computed confidence
valid_from:     ISO-8601 date
valid_to:       ISO-8601 date | null     # Null = currently valid
ttl:            "[duration | permanent]"
tags:           []
related:        []                       # Typed relationship refs (see 1.3)
```

**Claim-specific fields:**

```yaml
subject_entity: "[ko_id]"      # The entity this claim is about
predicate:      "[verb phrase]" # What is being asserted about the entity
object:         "[value | ko_id]"  # The asserted value or related entity
provenance:
  level:        L1|L2|L3|L4
  source:       "[source identifier]"
  source_type:  system_trace|artifact|expert_testimony|peer_testimony|secondary_report|assumption
  extracted_at: ISO-8601 datetime
  evidence_refs: ["[evidence ko_id]", ...]
  derived_from:  ["[claim ko_id]", ...]  # For inferences
```

**Evidence-specific fields:**

```yaml
evidence_type: system_trace|document|testimony|measurement
raw_ref:       "[URI | file path | conversation ID]"
captured_at:   ISO-8601 datetime
captured_by:   "[agent-id | human-id]"
content_hash:  "[SHA-256 of captured content]"  # Tamper detection
```

### 1.2 Core Entity Types

OBA defines a Core Ontology of entity types. These types are present in every OBA instance regardless of industry.

```
OBA Core Entities
│
├── ORGANIZATIONAL
│   ├── Organization    — The company or org unit the Brain serves
│   ├── Team           — A group of people with shared responsibility
│   ├── Role           — A function within the organization
│   └── Person         — An individual (employee, contractor, advisor)
│
├── OPERATIONAL
│   ├── Product        — An output the organization delivers
│   ├── Service        — An internal or external capability
│   ├── System         — A technical system (application, infrastructure)
│   └── Process        — A repeatable sequence of activities
│
├── DECISIONAL
│   ├── Decision       — A binding organizational choice
│   ├── Risk           — A potential negative future event
│   ├── Objective      — A desired future state
│   └── Constraint     — A limit on possible choices
│
├── TEMPORAL
│   ├── Event          — A significant occurrence at a point in time
│   ├── Meeting        — A scheduled interaction between parties
│   ├── Incident       — An unplanned disruption with organizational impact
│   └── Sprint/Period  — A defined time interval for work tracking
│
└── KNOWLEDGE
    ├── Claim          — An assertion about another entity
    ├── Evidence       — Support for a Claim
    ├── Inference      — A derived Claim
    └── KnowledgeGap   — An acknowledged absence of knowledge
```

Industry extensions add entity types within these categories. A hospital adds Patient, Diagnosis, Treatment. A bank adds Account, Transaction, Regulation. The core types are universal.

### 1.3 Typed Relationship Vocabulary

All relationships between Knowledge Objects are typed. The core vocabulary:

| Relationship | From → To | Meaning |
|-------------|-----------|---------|
| `MANAGES` | Person → Team | Has organizational authority over |
| `OWNS` | Team/Person → System/Product | Is responsible for |
| `DEPENDS_ON` | System/Product → System/Product | Cannot function without |
| `REALIZES` | System → Product/Objective | Implements or achieves |
| `CAUSED_BY` | Incident/Event → Event/Claim | This entity was caused by |
| `RESOLVES` | Decision/Action → Risk/Incident | This entity closes or addresses |
| `INFORMS` | Claim/Evidence → Claim/Decision | Provides evidence or context for |
| `SUPERSEDES` | Claim/Document → Claim/Document | Replaces as the authoritative source |
| `CONTRADICTS` | Claim → Claim | Asserts the opposite of |
| `DERIVED_FROM` | Inference → Claim | Was produced by reasoning from |
| `PARTICIPATES_IN` | Person → Meeting/Event | Was a participant |
| `DECIDED_AT` | Decision → Meeting/Event | Was made during |
| `APPLIES_TO` | Constraint/Policy → Domain/System | Governs |
| `PRODUCES` | Process/Team → Product/Artifact | Creates as output |
| `REPORTED_BY` | Claim/Evidence → Person | Was stated by |
| `ESCALATED_TO` | Risk/Incident → Person/Role | Was escalated to for resolution |

Extensions add domain-specific relationship types. The core vocabulary must be present in every OBA instance.

### 1.4 The OBA Ontology Governance

The OBA ontology — the set of valid entity types, relationship types, and their property schemas — is versioned using semantic versioning (MAJOR.MINOR.PATCH).

- **MAJOR:** Breaking change — entity or relationship type removed or renamed
- **MINOR:** Additive change — new entity or relationship type added
- **PATCH:** Clarification — description, example, or constraint updated without structural change

Ontology changes require review by the OBA Standards Council (the governing body for the OBA framework). Industry extensions operate independently on the extension model (Phase 4).

---

## Layer 2: Storage Layer

### 2.1 The Knowledge Store Port

The Storage Layer exposes a single, technology-agnostic interface: the **Knowledge Store Port**.

```
KnowledgeStorePort:
  write(ko: KnowledgeObject) → WriteResult
  read(ko_id: KoId) → KnowledgeObject | NotFound
  query(filter: QueryFilter) → [KnowledgeObject]
  search(text: string, context: Context) → [KnowledgeObject, score]
  traverse(start: KoId, relationship: RelationshipType, depth: int) → [KnowledgeObject]
  history(ko_id: KoId) → [KnowledgeObjectVersion]
  event_stream() → Observable[KnowledgeEvent]
```

All storage adapters implement this port. Higher layers interact only with the port — never directly with storage.

### 2.2 Storage Adapters (Capability Levels)

| Level | Adapter | Capabilities enabled | Minimum scale |
|-------|---------|---------------------|---------------|
| **Level 1** | Git + Markdown | write, read, history, basic text search | Any scale |
| **Level 2** | Level 1 + Vector DB | Level 1 + semantic search | 500+ KOs |
| **Level 3** | Level 1/2 + Graph DB | Level 1/2 + typed relationship traversal | 2,000+ KOs |
| **Level 4** | Level 1–3 + Relational | All capabilities + complex aggregate queries | 10,000+ KOs |

Every OBA instance starts at Level 1. Upgrade to Level 2+ when the missing capability is demonstrably limiting operations. "Might be useful" is not a trigger; "users are reporting that search is failing to find known relevant content" is a trigger.

**Architectural guarantee:** Upgrading from Level 1 to Level 2 or Level 3 does not require changing any Knowledge Objects. The objects remain in their canonical form; the adapter layers handle indexing and synchronization.

### 2.3 The Git + Markdown Adapter (Level 1 Reference Implementation)

**Storage:** Git repository (any host — GitHub, GitLab, Gitea, self-hosted)  
**Format:** Markdown files with YAML frontmatter  
**Search:** Ripgrep for keyword matching  
**History:** Git log, blame, and diff  
**Events:** Git post-commit hooks  

**Canonical folder structure:**

```
[brain-name]/
│
├── _brain/                  # All knowledge objects
│   ├── entities/            # Entity KOs (Person, Team, Product, etc.)
│   │   ├── person/
│   │   ├── team/
│   │   ├── product/
│   │   └── system/
│   ├── claims/              # Claim KOs
│   ├── relationships/       # Relationship KOs (for named relationships)
│   ├── evidence/            # Evidence KOs
│   ├── inferences/          # Inference KOs
│   └── decisions/           # Decision KOs (high-priority claim subtype)
│
├── _events/                 # Meeting summaries, incident records (Episodic)
│   └── YYYY/
│       └── MM/
│
├── _procedures/             # Runbooks, playbooks, skills (Procedural)
│
├── _governance/             # OBA governance documents
│   ├── ontology.md          # Local ontology extensions
│   ├── authority-registry.md
│   ├── stewards.md
│   └── health-log.md
│
├── _agents/                 # Agent specifications
│   └── [agent-id]/
│       ├── spec.md
│       ├── soul.md
│       └── capabilities.md
│
└── _archive/                # Archived KOs (preserved, not active)
```

**Commit protocol:**

```
[actor]/ko: [action] [ko_type] [entity-slug]
```

Actions: `create`, `update`, `supersede`, `archive`, `dispute`

Examples:
```
pa-agent/ko: create claim auth-service-uses-redis
human/ko: update entity team-backend
pm-agent/ko: supersede claim sprint-velocity-q1
```

---

## Layer 3: Governance Layer

### 3.1 Knowledge Lifecycle

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     KNOWLEDGE OBJECT LIFECYCLE                           │
│                                                                          │
│  [WRITE GATE]                                                            │
│      │                                                                   │
│      ▼                                                                   │
│  DRAFT ──────────────────────────────────────────────────────► ARCHIVED │
│      │                                                          ▲        │
│      │ (validated)                                              │        │
│      ▼                                                          │        │
│  ACTIVE ──── (new period / better evidence) ────► SUPERSEDED   │        │
│      │                                                 │        │        │
│      │ (contradiction found)                           └────────┘        │
│      ▼                                                  (TTL+review)    │
│  DISPUTED ── (KB Steward resolves) ────────────────────► ACTIVE         │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

**State transition authorities:**

| Transition | Authorized actors |
|-----------|-----------------|
| → DRAFT | Any authorized agent or human |
| DRAFT → ACTIVE | Writing agent (if confidence ≥ 0.75) or Domain Steward |
| ACTIVE → SUPERSEDED | Writing agent (when creating replacement) |
| ACTIVE → DISPUTED | Any agent or human (raises a flag) |
| DISPUTED → ACTIVE | Domain Steward or Principal |
| ACTIVE/SUPERSEDED → ARCHIVED | Domain Steward only |
| ARCHIVED → ACTIVE | Principal only, with documented reason |

### 3.2 The Write Gate

**The Write Gate is a required pre-condition for every Knowledge Store write operation.**

```
WRITE GATE PROTOCOL

1. INTENT CLASSIFICATION
   - Determine: Create new KO? Update existing KO? No action?
   - Input: the proposed knowledge + context

2. DEDUPLICATION SEARCH
   - Search by entity slug and ko_type
   - Search by semantic similarity (Level 2+) or keyword (Level 1)
   - Result: list of candidate existing KOs

3. CONFLICT DETECTION
   - For each candidate: compare claim to existing active claim on same subject
   - If direct contradiction found: flag as potential dispute
   - If same claim with higher confidence: proceed as UPDATE

4. ACTION CLASSIFICATION
   → Same entity + same period + compatible: UPDATE existing KO
   → Same entity + new period: CREATE new + SUPERSEDE old
   → Same entity + contradicting: CREATE new + flag old as DISPUTED
   → New entity: CREATE new

5. SCHEMA VALIDATION
   - Required fields present and correctly typed?
   - Provenance block complete?
   - Confidence in valid range?
   - Classification level appropriate to domain?
   - REJECT if schema invalid, with actionable error

6. RELATIONSHIP VALIDATION
   - Every item in `related` resolves to an existing KO?
   - Relationship types are in the core vocabulary?
   - No circular dependencies?

7. WRITE + COMMIT
   - Persist the KO
   - Emit KnowledgeEvent
   - Commit with canonical message
```

### 3.3 Authority Registry

The Authority Registry is a governance document declaring which roles have authority over which knowledge domains.

```yaml
authority_registry:
  version: "1.0"
  entries:
    - role: "cto"
      domains: ["engineering", "technology", "architecture"]
      authority_level: 1
    - role: "cfo"
      domains: ["finance", "revenue", "expenses"]
      authority_level: 1
    - role: "engineering_lead"
      domains: ["engineering"]
      authority_level: 2
      delegated_from: "cto"
    - role: "any_human"
      domains: ["*"]
      authority_level: 4   # Low authority — can assert, not bind
    - role: "pa_agent"
      domains: ["*"]
      authority_level: 5   # Lowest — agents summarize, humans bind
```

Claims carry an `authority_source` field that references a role in this registry. When claims conflict, the higher-authority-level claim wins — unless the lower-authority claim has substantially superior evidence (in which case: DISPUTED, not automatic override).

### 3.4 Security and Access Control

**Classification model:**

| Level | Who can read | Who can write | Examples |
|-------|-------------|---------------|---------|
| `public` | Anyone, including external | Authorized agents and humans | Marketing content, public commitments |
| `internal` | All authenticated members | Authorized agents and humans | Team structure, product roadmaps |
| `confidential` | Named roles or teams | Named humans and authorized agents | Financial projections, competitive intelligence |
| `restricted` | Named individuals only | Named humans only | Board materials, M&A, compensation |

**Read enforcement:**

Every `read()` call on the Knowledge Store Port checks the requester's clearance against the KO's classification. The clearance is part of the agent specification and is validated at agent activation time.

**Write enforcement:**

Every `write()` call checks: Does the requester have write access to this domain? Does the classification match what the requester is cleared to write?

### 3.5 Domain Stewardship

OBA scales governance through domain stewardship:

```
BRAIN PRINCIPAL
  └── GLOBAL BRAIN STEWARD (strategic governance)
        ├── DOMAIN STEWARD: Engineering
        │     ├── Owns: engineering domain KOs
        │     ├── Resolves: engineering disputes within 48h
        │     └── Reports: to Global Brain Steward quarterly
        ├── DOMAIN STEWARD: Finance
        ├── DOMAIN STEWARD: Operations
        └── DOMAIN STEWARD: [custom domains per organization]
```

Each Domain Steward has the following responsibilities:
- Reviewing health metrics for their domain weekly
- Resolving disputes in their domain within 48 hours
- Approving new entity types added to their domain
- Archiving stale documents in their domain
- Reporting domain health to the Global Brain Steward quarterly

### 3.6 Brain Health Metrics

OBA defines two tiers of health metrics: Core (required in all implementations) and Extended (recommended at Level 2+).

**Core Health Metrics:**

| Metric | Definition | Healthy threshold | Alert threshold |
|--------|-----------|-----------------|----------------|
| Freshness Score | % of Tier 1–2 KOs updated within their TTL | > 85% | < 70% |
| Schema Compliance | % of KOs with all required fields valid | > 98% | < 95% |
| Orphan Rate | % of KOs with no valid typed relationships | < 15% | > 25% |
| Dispute Age | Max age (days) of any open DISPUTED KO | < 7 | > 14 |
| Write Velocity | KOs written per week | Baseline ±100% | Baseline ×3 or ×0.1 |
| Supersession Integrity | % of supersession chains with both links present | > 99% | < 97% |
| Coverage Gap Count | Open KnowledgeGap objects | < 10 | > 25 |
| Orphaned Ownership | KOs whose owner has left the org | 0 | > 0 |

**Extended Health Metrics (Level 2+):**

| Metric | Definition |
|--------|-----------|
| Confidence Distribution | Histogram of confidence scores — alert on mean < 0.65 |
| Provenance Completeness | % of Claims with complete provenance blocks |
| Inference Chain Depth | Max inference depth — alert if > 5 hops |
| Retrieval Precision | % of agent search queries that return the intended KO in top-3 results |
| Domain Coverage Balance | Ratio of KOs across domains — alert on extreme imbalance |

---

## Layer 4: Agent Layer

### 4.1 The Agent Model

An OBA agent is a cognitive unit with a defined identity, capability set, knowledge domain, and tool access. Agents may be implemented using any underlying model (LLM-based, rule-based, or hybrid) as long as they conform to the OBA Agent Interface.

**Agent specification (required):**

```yaml
agent_spec:
  oba_version: "1.0"
  agent_id: "[unique-kebab-slug]"
  agent_type: stream-aligned|platform|enabling|specialist
  version: "MAJOR.MINOR.PATCH"
  status: proposed|piloting|active|deprecated|retired
  owner: "[human-id]"
  created_date: ISO-8601
  
  identity:
    name: "..."
    description: "What this agent does in two sentences."
    principal: "[person-id]"    # Who this agent serves
    
  domain:
    reads:   ["[ko_type]/[domain]", ...]    # What this agent may read
    writes:  ["[ko_type]/[domain]", ...]    # What this agent may write
    executes: ["[tool-id]", ...]            # What tools this agent may call
    decides: []                             # OBA agents do not decide — humans do
    
  clearance: internal|confidential|restricted    # Maximum classification this agent may access
  
  capabilities:
    required: ["CanReadBrain", "CanWriteBrain", "CanSearch"]
    optional: ["CanTraversRelationships", "CanSendNotification"]
    
  soul_file: "./_agents/[agent-id]/soul.md"
  soul_max_tokens: 1500
  
  retirement_triggers:
    - "< 5 invocations per month for 2 consecutive months"
    - "owner departure without named successor"
    - "tool dependency decommissioned"
  
  success_metric:
    definition: "..."
    baseline: null    # Measured at 30-day review
    target: "..."
```

### 4.2 Agent Capability Registry

OBA defines a set of standard capabilities. Each agent declares which capabilities it implements. Higher-level capabilities require specific tool access to fulfill.

| Capability | Description | Required tools |
|-----------|-------------|---------------|
| `CanReadBrain` | Read Knowledge Objects from the Brain | knowledge_store.read |
| `CanWriteBrain` | Write Knowledge Objects to the Brain (through Write Gate) | knowledge_store.write |
| `CanSearch` | Search the Brain using the available search level | knowledge_store.search |
| `CanTraverseGraph` | Follow typed relationship edges | knowledge_store.traverse (Level 3+) |
| `CanSendNotification` | Send notifications to humans | notification.send |
| `CanRequestHandoff` | Request another agent to handle a task | handoff.request |
| `CanComputeHealth` | Compute Brain Health Metrics | knowledge_store.query |
| `CanResolveDispute` | Resolve a DISPUTED Knowledge Object | requires Domain Steward clearance |
| `CanAccessExternal` | Read from external data sources | External adapters (domain-specific) |

### 4.3 Agent Lifecycle

```
PROPOSED → PILOTING → ACTIVE → DEPRECATED → RETIRED
```

| State | Description | Duration |
|-------|-------------|---------|
| PROPOSED | Specification drafted, not yet approved | Until Principal approves |
| PILOTING | Running with 30-day evaluation period | 30 days minimum |
| ACTIVE | Approved and operational | Indefinite |
| DEPRECATED | Marked for retirement; usage discouraged | 30-day remediation window |
| RETIRED | Decommissioned; specification archived | Permanent |

**Pilot evaluation criteria:**
- Did write velocity increase as expected?
- Are KB writes schema-compliant (> 98%)?
- Are disputes caused by this agent < 2 per month?
- Is the owner actively maintaining the specification?

### 4.4 The Handoff Protocol

When an agent encounters a task outside its domain or capability, it does not attempt the task. It creates a **Handoff Object** — a first-class Knowledge Object.

```yaml
ko_type: handoff
ko_id: "handoff-[slug]-[YYYYMMDD]"
requesting_agent: "[agent-id]"
target_agent: "[agent-id]"    # Or: target_role: "[role]" if no specific agent is designated
task_description: "..."
required_context: ["[ko_id]", ...]    # KOs the target agent will need
deadline: ISO-8601 datetime | null
status: pending|accepted|completed|rejected
created_at: ISO-8601 datetime
```

Handoff Objects appear in the target agent's task queue at next invocation. They are resolved by the target agent updating the `status` field.

### 4.5 The SOUL.md Contract

Every active agent has a SOUL.md file — a dense, high-quality prompt document that defines the agent's identity, operating principles, and behavioral constraints.

**SOUL.md governance:**

| Constraint | Rationale |
|-----------|-----------|
| Maximum 1,500 tokens | Context economy — SOUL.md is always in the context window |
| Must state domain explicitly | Prevents scope creep |
| Must state what agent CANNOT do | Negative constraints are as important as positive ones |
| Must reference OBA Write Gate | Every agent must know the write protocol |
| Changes require Domain Steward approval | Prevents unilateral behavioral changes |
| SOUL.md version must match agent spec version | Keeps specification and behavior synchronized |

---

## Layer 5: Intelligence Layer

### 5.1 The Intelligence Stack

The Intelligence Layer provides the reasoning and retrieval capabilities that agents use to answer questions and generate insights from the Brain.

```
┌─────────────────────────────────────────────────────┐
│  SYNTHESIS     — Multi-KO reasoning and generation  │
├─────────────────────────────────────────────────────┤
│  INFERENCE     — Deriving new Claims from existing  │
├─────────────────────────────────────────────────────┤
│  RETRIEVAL     — Finding relevant KOs for a query   │
├─────────────────────────────────────────────────────┤
│  SEARCH        — Matching KOs to a query intent     │
├─────────────────────────────────────────────────────┤
│  INDEX         — Maintaining queryable KO indexes   │
└─────────────────────────────────────────────────────┘
```

### 5.2 Search Levels

| Level | Method | Capability | Appropriate when |
|-------|--------|-----------|-----------------|
| L1 | Keyword (ripgrep) | Exact text match | < 500 KOs; exact terminology used consistently |
| L2 | Hybrid (keyword + vector) | Semantic similarity + exact match | 500–5,000 KOs; synonym variation common |
| L3 | Graph traversal | Multi-hop relational queries | 2,000+ KOs; answering relational questions |
| L4 | Combined L2 + L3 | Full semantic + relational | Enterprise scale |

**Query context filtering (required at all levels):**

Every search is filtered by the requester's context:
- Clearance level (classification filter)
- Domain access (domain filter)
- Temporal context (valid_from ≤ query_date ≤ valid_to filter)

### 5.3 Confidence-Aware Retrieval

Retrieval in OBA does not just return matching KOs — it returns KOs ranked by a combined relevance-confidence score:

```
retrieval_score(ko, query) = relevance(ko, query) × 0.60 + confidence(ko) × 0.40
```

A KO with `confidence: 0.40` and perfect keyword match will score lower than a KO with `confidence: 0.90` and partial keyword match. This prevents confident retrieval of uncertain knowledge.

### 5.4 The Inference Engine

When an agent derives new knowledge from existing claims, it uses the Inference Engine to:
1. Validate that premises exist and are active
2. Compute the output confidence (product of premise confidences, adjusted for reasoning type)
3. Detect circular reasoning (A infers B, B infers A)
4. Create an Inference KO with the full chain committed to the Brain

**Inference validity constraints:**
- Premises must be ACTIVE (not DISPUTED, SUPERSEDED, or ARCHIVED)
- Inference chain depth must be ≤ 5 hops (deeper chains are too uncertain to be actionable)
- Confidence must exceed 0.40 to be committed as an Inference (below this, flag as KnowledgeGap instead)

---

## Layer 6: Extension Layer

Extension is addressed fully in Phase 4. The Extension Layer provides:
- Industry Overlays: additional entity types, relationship types, and document schemas
- Compliance Plugins: policy rules specific to regulated industries
- Integration Adapters: connectors to external data sources

The Extension Layer never modifies the Knowledge Core. It adds alongside it.

---

## Layer 7: Operational Layer

### 7.1 Health Monitoring

OBA instances must emit health metrics on a defined cadence. The minimum implementation: a weekly automated health report committed to `_governance/health-log.md`.

At Level 2+, health metrics are available via API query, enabling dashboards and automated alerting.

### 7.2 Knowledge Events

Every significant Brain state change emits a Knowledge Event. The event stream is the mechanism for:
- Triggering notifications when high-priority KOs are created
- Initiating review workflows when TTLs are exceeded
- Propagating dispute flags to domain stewards
- Triggering cascade review when a high-authority KO is updated

**Core Knowledge Events:**

| Event | Trigger | Required payload |
|-------|---------|----------------|
| `KOCreated` | New KO committed | ko_id, ko_type, domain, created_by |
| `KOUpdated` | KO content changed | ko_id, fields_changed, updated_by |
| `KOSuperseded` | KO status set to SUPERSEDED | ko_id, superseded_by |
| `KODisputed` | KO status set to DISPUTED | ko_id, dispute_note, raised_by |
| `KOArchived` | KO status set to ARCHIVED | ko_id, archived_by, reason |
| `TTLExceeded` | KO valid_to < current date | ko_id, owner, days_overdue |
| `DisputeResolved` | DISPUTED → ACTIVE or SUPERSEDED | ko_id, resolution, resolved_by |
| `AgentHandoffRequested` | Handoff KO created | handoff_id, requesting_agent, target_agent |
| `HealthThresholdBreached` | Any health metric below alert threshold | metric, value, threshold |
| `OwnershipOrphaned` | KO owner left organization | ko_id, previous_owner |

---

## The Source of Truth Model

**Rule 1: One Source of Truth per (entity, predicate, domain, time period).**

For any combination of entity + predicate + domain + time period, there is exactly one ACTIVE Claim. All others are SUPERSEDED or DISPUTED.

**Rule 2: Source of truth is determined by:**
1. Classification action (DISPUTED resolution by Steward or Principal)
2. Authority level (higher authority level wins when claims conflict with equal evidence)
3. Evidence quality (superior evidence can override lower-authority claim — triggers DISPUTED, not silent override)
4. Recency (more recent observation supersedes older, when evidence quality is equal)

**Rule 3: No silent overrides.**

Every resolution of a conflict between claims is a governed act that produces a SUPERSEDED or ARCHIVED state on the losing claim, and a documented DISPUTE resolution record.

---

## The Versioning Model

### Schema Versioning

Every KO carries an `oba_version` field indicating which OBA schema version was used to create it. When the schema version changes:
- PATCH: No migration required. Old KOs remain valid.
- MINOR: Old KOs remain valid. New fields have defaults.
- MAJOR: Migration plan required. Old KOs must be migrated or archived.

### Document Versioning

Individual KO versions are tracked via git. The `ko_id` is permanent — it survives content changes, status transitions, and supersessions. The git history is the version history.

### Ontology Versioning

The ontology version is tracked separately from individual KOs. An ontology version change that renames an entity type requires a migration run on all KOs of that type.

---

## Security Model

| Threat | OBA countermeasure |
|--------|------------------|
| Unauthorized knowledge write | Write Gate + Domain access check |
| Unauthorized knowledge read | Classification-level read gate |
| Tampered audit trail | Git content-addressed storage (SHA-based tamper detection) |
| Privilege escalation by agent | Agent spec clearance enforced at activation |
| Knowledge injection (AI hallucination committed) | Write Gate schema validation; confidence floor for auto-commit |
| Orphaned sensitive documents | Ownership orphan detection; Steward notification |
| Schema degradation over time | Health metric: Schema Compliance > 98% |
| Stale knowledge used as current | Freshness check before retrieval; confidence decay |

---

## Engineering Constraints Compliance

| Constraint | OBA Architecture Response |
|-----------|--------------------------|
| 1,000+ employees | Domain Steward model scales governance; hierarchy of Principal → Global Steward → Domain Stewards |
| 100+ AI agents | Capability Registry; agent specification requirements; retirement triggers prevent sprawl |
| Millions of knowledge objects | Storage adapter model (Level 1→4); graph and vector DBs at higher levels |
| Multiple companies | Brain Federation Model (separate Brains, federated entity resolution) |
| Multiple industries | Extension Layer (industry overlays without core modification) |
| Hybrid cloud | Storage adapter is technology-agnostic; Git + Markdown runs on any infrastructure |
| Git-based storage | Level 1 reference implementation — Git IS the canonical store |
| Graph databases | Level 3 Storage Adapter |
| Vector databases | Level 2 Storage Adapter |
| Relational databases | Level 4 Storage Adapter |
| APIs | MCP as the tool protocol; Knowledge Store Port as the adapter interface |
| Future technologies | Hexagonal architecture — new technologies become new adapters, not core changes |

---

*OBA Phase 3 — Core Architecture  
Version 1.0 — Status: Complete*
