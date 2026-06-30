# OBA Open Questions Register

**Document type:** Living Register  
**Maintained by:** TSC + Working Groups  
**Purpose:** A formal registry of unresolved architectural questions. Each entry is a question that the framework has not yet answered, should not answer prematurely, or requires broader input before answering. This register exists so that open questions are visible, owned, and resolved in order of priority — not discovered by accident during implementation.

**How to use this register:**
- When a new open question is identified (in an RFC, review, or implementation), add an entry following the format below.
- When a question is resolved (by an RFC, by a TSC decision, or by consensus), update its status to DECIDED and link to the resolution.
- Questions in this register should generate RFCs, not the reverse. An RFC should exist because a question in this register is ready to be answered, not because someone had an idea.

**Format key:**  
Status: `OPEN` | `UNDER-DISCUSSION` | `DECIDED` | `DEFERRED` | `ARCHIVED`  
Priority: `P1-Critical` | `P2-Major` | `P3-Moderate` | `P4-Minor`  
Blocking: What cannot move forward until this is resolved.

---

## OQ-001 — Knowledge Federation Architecture

**Status:** OPEN  
**Priority:** P1-Critical  
**Owner:** WG-Core (to be created as ad-hoc WG-Federation)  
**Identified in:** OBA-001 Gap G1

**Background:**

OBA Phase 1 correctly identifies the single-organization assumption as a fundamental weakness. Phase 3's engineering constraints table lists "multiple companies" as a requirement that the Brain Federation Model addresses. However, no Federation Model has been designed. The term "federated Brains" appears in three separate places in Phase 3 without definition.

**The question:**

How do multiple OBA Brains interact? Specifically:

1. **Entity identity across Brains:** If Brain A and Brain B both have a Person entity for "Masih Akbari," how does each Brain know these refer to the same person? Is there a global identity registry, or is entity resolution done at federation query time?

2. **Cross-Brain reads:** Can Agent X in Brain A read KOs from Brain B? Under what permissions? Does Brain B's classification model apply, or does Brain A's classification model override?

3. **Conflict resolution across Brains:** If Brain A has a Claim with `confidence: 0.85` about Entity X, and Brain B has a Claim with `confidence: 0.80` about the same entity-predicate, and they contradict each other — which wins? Is there a federation authority hierarchy?

4. **Event propagation:** When Brain A updates an Entity, should Brain B (which references that entity) be notified? What is the subscription model across Brain boundaries?

5. **Classification transfer:** A KO in Brain A classified `confidential`. When it is federated to Brain B, does it retain its classification or is it re-classified by Brain B's policies?

**Current options:**

**Option A — Federated Identity Registry:** A global, centrally maintained entity identity registry that all Brains consult. Federated entities have globally unique IDs.

- Pro: Strong entity identity guarantee; clean cross-Brain entity resolution
- Con: Central dependency undermines the distributed nature of OBA; single point of failure; governance complexity

**Option B — Pair-wise Trust Agreements:** Each Brain defines trust agreements with specific other Brains. Cross-Brain reads are governed by bilateral agreements.

- Pro: No central dependency; each organization controls its trust boundaries
- Con: Complexity grows quadratically with the number of Brains; no transitive federation

**Option C — Content-Addressed Entity Identity:** Entities are identified by a deterministic hash of their canonical properties (name + org + role). Two Brains with the same hash have high confidence they refer to the same entity.

- Pro: No central registry; works offline; simple to implement
- Con: Names and roles change; hash collisions; doesn't handle disambiguating identical names

**Option D — Federation Coordinator Pattern:** A dedicated Federation Coordinator Brain (not an implementation Brain) manages entity identity mapping and cross-Brain query routing.

- Pro: Separates federation concern from implementation Brain; allows centralized governance without affecting individual Brains
- Con: Adds a new Brain type that needs its own specification

**Recommended direction:** Option D with Option B as the fallback for bilateral-only deployments. The Federation Coordinator handles multi-Brain federation; a lighter bilateral agreement handles two-Brain federation without the coordinator. This preserves simplicity at small scale.

**Blocking impact:**
- Enterprise Conformance (Level 4) cannot be defined without federation
- Multi-company and holding-company use cases are blocked
- OBA-001 OQ entries for regulated industries are partially blocked

**Target RFC:** RFC-0901 (Knowledge Federation — Core Model)

---

## OQ-002 — Dispute Resolution Protocol

**Status:** OPEN  
**Priority:** P1-Critical  
**Owner:** WG-Governance  
**Identified in:** OBA-001 Gap G2

**Background:**

Phase 3 §3.1 defines dispute resolution as: "DISPUTED → ACTIVE: Domain Steward or Principal." The 48-hour SLA is set. But the process the Domain Steward follows is not defined. What does the steward examine? What documentation do they produce? What resolution outcomes are possible beyond "pick one claim"?

**The question:**

What is the complete dispute resolution protocol? Specifically:

1. When a dispute is raised, what information must be gathered before the steward reviews?
2. What are the resolution outcomes? (Promote A, Archive B? Promote both with different scopes? Mark both as low-confidence?)
3. When the steward cannot determine which claim is authoritative, what is the escalation path?
4. How is the resolution documented — what fields on what KO?
5. Can a dispute be resolved "pending evidence" — a provisional resolution that expires when new evidence is sought?

**Current options:**

**Option A — Simple Precedence Resolution:** The steward applies the precedence rules (Authority > Evidence Quality > Recency) and picks the winner. Documented in a `dispute_resolution_note` field added to the promoted Claim.

- Pro: Simple; deterministic; no new KO types
- Con: Doesn't handle cases where both claims are partially valid in different contexts; doesn't handle the "can't decide" case

**Option B — Dispute Resolution KO:** A new KO type (DisputeResolution) that records: claims compared, evidence reviewed, precedence rule applied, outcome, resolving authority, resolution confidence.

- Pro: Full audit trail; first-class governance artifact; queryable
- Con: Adds new KO type; steward must create an additional KO per dispute

**Option C — Contextual Scoping:** When two claims conflict, they can both be promoted as ACTIVE if they apply to different contexts (temporal, organizational, geographic). The dispute is resolved by narrowing the scope of each claim rather than picking one.

- Pro: Most accurate representation of organizational reality; preserves both claims
- Con: Requires context model to be precise; increases complexity of source-of-truth enforcement

**Recommended direction:** Option B with Option C as a resolution outcome. A DisputeResolution KO documents the process; contextual scoping is one of the possible outcomes alongside simple precedence.

**Blocking impact:**
- DISPUTED state is effectively a dead-end without a defined resolution process
- Health metric "Dispute Age < 7 days" cannot be enforced without a resolution protocol
- Governance conformance (Level 2) tests cannot be written for dispute resolution

**Target RFC:** RFC-0301 (Dispute Resolution Protocol)

---

## OQ-003 — QueryFilter Specification

**Status:** OPEN  
**Priority:** P1-Critical  
**Owner:** WG-Core  
**Identified in:** OBA-001 Gap G3

**Background:**

Phase 3 §2.1 defines the Knowledge Store Port as: `query(filter: QueryFilter) → [KnowledgeObject]`. `QueryFilter` is a named type with no specification. Every operation that retrieves KOs structurally depends on this — health metric computation, governance queries, agent retrieval. Without a specification, every OBA implementation will invent a different query language.

**The question:**

What are the fields, operators, and combinators of the QueryFilter type?

Minimum requirements identified:
- Filter by `ko_type` (exact match)
- Filter by `domain` (exact match, wildcard)
- Filter by `status` (exact match, set membership)
- Filter by `classification` (exact match, less-than-or-equal for clearance-based queries)
- Filter by `confidence` (range: min, max)
- Filter by `valid_from` and `valid_to` (range, point-in-time)
- Filter by `owner` (exact match)
- Filter by `authority_source` (exact match, hierarchy traversal)
- Filter by `tier` (exact match, range)
- Combine with AND, OR, NOT

**Current options:**

**Option A — Simple Key-Value Filter:** A YAML/JSON object where keys are field names and values are match criteria. Simple, easy to implement, limited expressiveness.

**Option B — Structured Query Object:** A typed query object with a defined AST (abstract syntax tree) for conditions, supporting AND/OR/NOT combinators and range operators. More expressive, more complex to implement.

**Option C — SQL Subset:** A constrained subset of SQL WHERE clause syntax. Familiar to most developers; slightly awkward for YAML-native environments.

**Recommended direction:** Option B — a Structured Query Object. The expressiveness is needed (governance queries require range + AND combinations), and the implementation complexity is manageable. A JSON Schema for the QueryFilter object makes it implementable without an AST parser.

**Blocking impact:**
- Level 1 conformance tests cannot be fully specified without QueryFilter
- Health metrics computation protocol cannot be specified
- Agent retrieval patterns cannot be standardized

**Target RFC:** RFC-0101 (Knowledge Store Port — QueryFilter Specification)

---

## OQ-004 — Relationship KO vs. Relationship Field

**Status:** OPEN  
**Priority:** P1-Critical  
**Owner:** WG-Core  
**Identified in:** OBA-001 Gap G4

**Background:**

Phase 3 defines "Relationship" as one of five KO types (§1.1) and separately defines a Typed Relationship Vocabulary expressed in the `related` field (§1.3). These are two different mechanisms for modeling relationships. The framework does not specify when to use which. Implementors will diverge.

**The question:**

When should a relationship between two entities be expressed as:
- A) A Relationship KO (a full Knowledge Object with ko_id, schema, lifecycle, provenance)
- B) A typed entry in the `related` field of one of the entities

**Current options:**

**Option A — Relationship KOs only:** All relationships are first-class KOs. The `related` field stores references to Relationship KOs, not direct typed references.

- Pro: Consistent model; every relationship is governed; relationships can have their own properties
- Con: Significant overhead for simple relationships; increases Brain size substantially

**Option B — Related field only, enhanced:** Remove Relationship as a standalone KO type. The `related` field is enhanced to carry all necessary metadata (type, properties, confidence, valid_from/valid_to).

- Pro: Simpler model; relationships are always co-located with one of the entities they connect
- Con: Relationships cannot have their own lifecycle; no relationship-level provenance

**Option C — Dual model with explicit decision criteria:** Both mechanisms exist with defined criteria for choosing:
- Use a typed `related` field entry for lightweight relationships (no properties needed, lifecycle follows the owning entity)
- Use a Relationship KO when the relationship itself carries data (start_date, delegation_scope, confidence of its own) or when the relationship needs its own lifecycle

- Pro: Most accurate model; appropriate complexity for each use case
- Con: More to explain; implementors must understand both mechanisms

**Recommended direction:** Option C with a decision tree: "Does this relationship carry its own properties? Does it need its own lifecycle? Does it need to be retrievable by ko_id? If any yes → Relationship KO. Otherwise → typed related field."

**Blocking impact:**
- Knowledge graph traversal cannot be specified without knowing the relationship model
- Level 3 (Graph DB) adapter specification is blocked
- Conformance tests for relationship integrity cannot be written

**Target RFC:** RFC-0102 (Knowledge Object Model — Relationship Representation)

---

## OQ-005 — Temporal Query Model

**Status:** OPEN  
**Priority:** P2-Major  
**Owner:** WG-Core  
**Identified in:** OBA-001 Gap G5

**Background:**

"What did we know on date X?" is identified as a required OBA capability in Phase 0 (auditability section) and Phase 1 (W6). The Knowledge Store Port has a `history(ko_id)` operation but no temporal query operation. For compliance-critical industries, temporal queries are mandatory.

**The question:**

OBA has two time dimensions on every KO: `valid_from/valid_to` (when the fact is true in the world) and `created_at` / git commit timestamp (when the KO was committed to the Brain). "What did we know on date X?" is ambiguous across these dimensions — do you want what was valid in the world on date X, or what had been committed to the Brain by date X?

Does OBA need bi-temporal modeling (both dimensions independently queryable), and if so, how?

**Current options:**

**Option A — Valid-time only:** `valid_from/valid_to` is the only temporal dimension. KOs committed after a fact was already true can backfill the valid_from date. Simple but loses transaction-time audit capability.

**Option B — Transaction-time only:** Query by `committed_at` (derived from git timestamp). No valid-time query. Simpler but cannot represent "this fact was true before we committed it."

**Option C — Bi-temporal:** Both dimensions are queryable. `valid_from/valid_to` = valid time (when true in the world). `committed_at` = transaction time (when committed to the Brain). `query_at(filter, timestamp, time_dimension)` allows querying either dimension.

**Recommended direction:** Option C for Level 3+; Option A is sufficient for Level 1. Bi-temporal semantics are complex to implement but necessary for regulated industries. They should be a Level 3 capability, not a Level 1 requirement.

**Blocking impact:**
- Regulated industry adoption is blocked (HIPAA audit trail, SOX reporting require temporal queries)
- Operational Layer specification for "what did we know when" is incomplete

**Target RFC:** RFC-0103 (Temporal Model — Bi-temporal Query Support)

---

## OQ-006 — OBA Standards Committee Bootstrap

**Status:** UNDER-DISCUSSION  
**Priority:** P2-Major  
**Owner:** Framework authors (bootstrap committee)  
**Identified in:** OBA-001 Gap G6

**Background:**

The OSC is defined in OBA-002-Governance.md. It has not yet been established. The framework has a governance process but no governing body to operate it. This is the bootstrapping problem — who forms the first TSC?

**The question:**

How is the founding TSC appointed? Who has the legitimacy to make that appointment?

**Current options:**

**Option A — Framework Author Appointment:** The framework authors (Filmnet team) appoint the founding 5-member TSC. Members may be internal or external. After 2 years, all seats come up for election under the community election process.

- Pro: Fast; resolves the bootstrapping problem immediately
- Con: Perceived conflict of interest; TSC may not represent diverse implementation experience

**Option B — Open Founding Process:** A founding period where any interested party can nominate TSC candidates. A founding election is held before the first TSC convenes.

- Pro: More legitimate; diverse from the start
- Con: Slower; requires an independent election administrator before there is a TSC to administer it

**Option C — Hybrid:** Framework authors appoint 3 founding members; a founding election fills the remaining 2 seats. The 3 appointed members serve 1-year terms; the 2 elected members serve 2-year terms. After year 1, all seats follow the election process.

**Recommended direction:** Option C. It resolves the bootstrapping problem while introducing elected diversity from the start. The asymmetric initial terms establish staggering naturally.

**Blocking impact:**
- No RFCs can be formally ratified without a TSC
- OBA v1.1 cannot be released without a TSC

**Target RFC:** RFC-0001 (Standards Committee Bootstrap and Initial TSC Formation)

---

## OQ-007 — Event Subscription Protocol

**Status:** OPEN  
**Priority:** P2-Major  
**Owner:** WG-Operations  
**Identified in:** OBA-001 Gap G7

**Background:**

Phase 3 §7.2 defines 10 Knowledge Events with required payloads. The Knowledge Store Port returns `Observable[KnowledgeEvent]` from `event_stream()`. No subscription model is specified — how agents subscribe, what filters they use, what delivery semantics apply.

**The question:**

1. How does an agent subscribe to events? (Registration call, configuration, or implicit subscription based on agent spec?)
2. What filter dimensions are available? (event type, domain, ko_type, entity, classification)
3. What delivery semantics apply? (at-least-once, at-most-once, exactly-once?)
4. How are undelivered events handled? (dead letter queue, retry policy?)
5. How do subscriptions work in Level 1 (Git + Markdown)? (Git hooks? Polling? Cron?)

**Current options:**

**Option A — Git Hook Native (Level 1):** Subscriptions are implemented as Git post-commit hooks at Level 1. Event payload is extracted from the commit message and fed to registered handlers. Simple, Git-native.

- Pro: No additional infrastructure for Level 1
- Con: Hooks are process-local; doesn't work for remote subscribers; fragile

**Option B — Event Log File (Level 1):** Events are appended to `_events/event-log.jsonl` as the primary event store. Subscribers poll or tail this file.

- Pro: Simple; human-readable; portable
- Con: Polling is inefficient; no push delivery; file can grow unbounded

**Option C — Pluggable Event Bus (Level 2+):** At Level 1, events are written to an event log. At Level 2+, an event bus (Redis Streams, NATS, Kafka) is an optional adapter. Subscriptions are handled by the event bus.

- Pro: Scales to enterprise; Level 1 falls back gracefully; well-understood patterns
- Con: Adds infrastructure dependency at Level 2+; subscription model changes between levels

**Recommended direction:** Option C with a clear Level 1 fallback (event log file + polling). Level 1 implementations that use the event log file approach are conformant even without push delivery.

**Blocking impact:**
- Lifecycle automation (OQ-010) cannot be specified without the event subscription model
- Governance conformance (Level 2) event requirements cannot be tested end-to-end

**Target RFC:** RFC-0701 (Event Subscription Protocol)

---

## OQ-008 — Metadata Registry / Business Glossary

**Status:** OPEN  
**Priority:** P2-Major  
**Owner:** WG-Governance  
**Identified in:** OBA-001 Gap G8, M1

**Background:**

Phase 0 research (Metadata Governance section) explicitly requires a Business Glossary: "OBA must maintain a canonical entity registry: the authoritative definition of every significant entity type." Phase 3 does not implement this. Agents have no mechanism to resolve term ambiguity, and the Write Gate deduplication step cannot match synonyms.

**The question:**

What is the format, location, governance, and query behavior of the OBA Metadata Registry?

1. Is the Metadata Registry a KO type (a first-class governed Knowledge Object) or a governance document?
2. Does the registry cover only entity type definitions, or also field definitions, relationship type definitions, and controlled vocabularies?
3. How does the Write Gate consult the registry? Is term matching during deduplication hard-coded or configurable?
4. How is the registry bootstrapped when a new organization adopts OBA?

**Current options:**

**Option A — Governance Document (YAML file):** The Metadata Registry is a YAML file at `_governance/glossary.yaml`. Simple format: `term → definition → canonical_ko_type → aliases → authority`. Updated by Domain Stewards.

**Option B — Registry KO Type:** Introduce a new KO type `OBA:TermDefinition`. Terms are Knowledge Objects with full lifecycle, provenance, and governance. Governable, searchable, and traversable.

**Option C — Hybrid:** Core entity types and their definitions live in the governance document (bootstrapped from the OBA ontology). Organization-specific terms and domain vocabularies are TermDefinition KOs.

**Recommended direction:** Option C. The OBA core ontology bootstraps the registry; organization-specific vocabulary is governed as KOs.

**Blocking impact:**
- Write Gate deduplication for entity slug matching is incomplete
- Synonym proliferation will occur without a glossary
- Knowledge Quality dimension "Uniqueness" cannot be measured without it

**Target RFC:** RFC-0302 (Metadata Registry and Business Glossary Specification)

---

## OQ-009 — Knowledge Identity Model

**Status:** OPEN  
**Priority:** P2-Major  
**Owner:** WG-Core  
**Identified in:** OBA-001, M2

**Background:**

The current ko_id format is `[type]-[slug]-[YYYYMMDD]`. Two agents on the same day creating a Person entity for the same individual will produce the same ko_id — a collision. Additionally, there is no formal model for determining when two KOs refer to the same real-world entity (entity resolution).

**The question:**

1. Should the ko_id format be changed to guarantee uniqueness?
2. Should Entity KOs have a separate `primary_identifier` field for stable, persistent identity?
3. What is the entity resolution algorithm in the Write Gate?

**Current options:**

**Option A — UUID suffix:** Append a UUID to the ko_id: `person-masih-akbari-20260601-{uuid4}`. Unique but long and not human-readable.

**Option B — Sequential counter:** Append a per-type sequential counter: `person-0047`. Short, unique, meaningful in scale.

**Option C — Content-addressed ID:** Hash the canonical properties (ko_type + slug + created_at microseconds). Deterministic but requires microsecond precision.

**Option D — Keep current format with uniqueness enforcement:** Keep `[type]-[slug]-[YYYYMMDD]` but enforce uniqueness at write time — if a collision is detected, append a disambiguation suffix (`-2`, `-3`).

**Recommended direction:** Option D for the ko_id (minimal change, preserves readability). Separately, add a `primary_identifier` field to Entity KOs for external stable identity (HR ID, email, domain-specific code). The primary_identifier is used for entity resolution in the Write Gate, independent of ko_id.

**Blocking impact:**
- Concurrent multi-agent Brains risk write collisions
- Federation entity resolution (OQ-001) depends on a stable identity model

**Target RFC:** RFC-0104 (Knowledge Identity — Primary Identifier and ko_id Uniqueness)

---

## OQ-010 — Lifecycle Automation Minimum Specification

**Status:** OPEN  
**Priority:** P2-Major  
**Owner:** WG-Operations  
**Identified in:** OBA-001 Gap G10

**Background:**

All lifecycle transitions in OBA currently require manual human action. The `TTLExceeded` event is defined (Phase 3 §7.2) but no automated response is specified. At scale, manual lifecycle management is a governance bottleneck.

**The question:**

What is the minimum lifecycle automation contract that all OBA implementations MUST support, and which automation is optional?

**Current options:**

**Option A — No automation in core:** Lifecycle automation is entirely the responsibility of implementors. Core defines events; implementations decide what to do with them.

- Pro: Maximum flexibility; no mandated infrastructure
- Con: Every implementation reinvents automation; behavior diverges

**Option B — Automation playbook (non-normative):** Recommended automation behaviors are documented as guidance but not required for conformance.

- Pro: Guidance without mandate; simple
- Con: No interoperability; governance quality varies

**Option C — Minimum automation in core spec:** Specify a minimum automation contract — specific events MUST trigger specific automated responses (ReviewRequest creation on TTLExceeded; notification on OwnershipOrphaned). Implementations MUST comply. Additional automation is optional.

**Recommended direction:** Option C with a narrow initial set. Three automations are required at Level 2 (Governance Conformant): (1) TTLExceeded → create ReviewRequest KO assigned to KO owner; (2) OwnershipOrphaned → notify Domain Steward; (3) DRAFT age > 14 days → notify writing agent's owner. All other automation is optional.

**Blocking impact:**
- Health metrics for Freshness Score rely on review requests being created
- Governance Conformant (Level 2) steward duties cannot be automated without this

**Target RFC:** RFC-0702 (Lifecycle Automation — Minimum Contract)

---

## OQ-011 — Capability Contract Specification

**Status:** OPEN  
**Priority:** P3-Moderate  
**Owner:** WG-Intelligence  
**Identified in:** OBA-001 Capability Model score, Deliverable 1 §11

**Background:**

Phase 3 §4.2 defines 9 agent capabilities by name and description. No capability has a formal contract (precondition, postcondition, failure modes). Two implementations of `CanWriteBrain` will behave differently under failure conditions.

**The question:**

Should capabilities have formal contracts, and if so, at what level of formality?

**Options:**

**Option A — Informal descriptions:** Keep the current description-only format. Implementations are responsible for sensible behavior under failure.

**Option B — Formal contracts:** Each capability has a precondition, postcondition, and failure contract. These are normative and tested by the conformance test suite.

**Option C — Interface specification:** Capabilities are expressed as method signatures in a formal interface definition language (IDL). The IDL is the normative source; descriptions are derived.

**Recommended direction:** Option B. Formal but not IDL-level. Preconditions and postconditions in English with specific scenarios. IDL is over-engineering for a specification document.

**Blocking impact:**
- Agent portability (stated design goal) cannot be verified without capability contracts
- Conformance tests for agent behavior are incomplete

**Target RFC:** RFC-0401 (Agent Capability Contracts)

---

## OQ-012 — Inference Engine Interface

**Status:** OPEN  
**Priority:** P3-Moderate  
**Owner:** WG-Intelligence  
**Identified in:** OBA-001 Reasoning score, Deliverable 1 §16

**Background:**

Phase 3 §5.4 describes the Inference Engine as a concept but provides no invocation interface. There is no API, no reasoning pattern registry, and the inductive reasoning confidence formula is stated as "f(…)" without definition.

**The question:**

What is the interface contract for the Inference Engine? How do agents invoke it, and how are reasoning patterns registered?

**Options:**

**Option A — Agent-internal:** The Inference Engine is not an OBA component — it is an agent implementation concern. Each agent implements its own inference logic. OBA only governs the output (Inference KOs).

- Pro: Maximum flexibility; no required infrastructure
- Con: No interoperability; confidence propagation varies by agent

**Option B — Shared service:** The Inference Engine is a shared service on the Knowledge Store Port: `infer(premises: [KoId], reasoning_type: deductive|inductive, claim: string) → InferenceKO`. All agents use the same engine.

- Pro: Consistent confidence propagation; one implementation to test
- Con: Performance bottleneck; may not be appropriate for all reasoning types

**Option C — Protocol:** The Inference Engine is defined as a protocol. Any agent may implement inference; OBA requires that the output Inference KO follows the defined schema and confidence propagation rules. No shared service required.

**Recommended direction:** Option C. The protocol governs the output, not the mechanism. An agent that produces a non-circular, correctly confidence-propagated Inference KO using its internal reasoning is conformant.

**Blocking impact:**
- Intelligence Conformance (Level 3) cannot be fully specified without inference interface
- Circular reasoning detection conformance test cannot be written

**Target RFC:** RFC-0501 (Inference Engine Protocol)

---

## OQ-013 — ko_id Collision Resolution

**Status:** UNDER-DISCUSSION  
**Priority:** P2-Major  
**Owner:** WG-Core  
**Identified in:** OBA-001 Gap G11

*(See OQ-009 — closely related. Resolution of OQ-009 (Knowledge Identity Model) will resolve this question simultaneously.)*

**Target RFC:** RFC-0104 (same as OQ-009)

---

## OQ-014 — Agent Versioning Protocol

**Status:** OPEN  
**Priority:** P3-Moderate  
**Owner:** WG-Intelligence  
**Identified in:** OBA-001 Agent Model score, Deliverable 1 §10

**Background:**

The agent spec has a `version: MAJOR.MINOR.PATCH` field. When an agent's SOUL.md or capabilities change, the protocol is undefined. What happens to Handoff Objects created by an older agent version when that agent is updated? When does a capability change require a new `agent_id` vs. a version bump?

**The question:**

What constitutes a MAJOR, MINOR, or PATCH change to an agent specification? What backward compatibility guarantees exist between agent versions?

**Options:**

**Option A — Agent version mirrors spec versioning:** MAJOR = capability added/removed; MINOR = SOUL.md change; PATCH = metadata only.

**Option B — Semantic versioning with explicit rules:** Define the same precision as OBA spec versioning. MAJOR = any change to `domain.reads`, `domain.writes`, `domain.executes`; MINOR = SOUL.md content change; PATCH = metadata change.

**Recommended direction:** Option B. The agent spec should have the same versioning precision as the OBA spec. Capability boundary changes (reads/writes/executes) are MAJOR; they change what the agent can do and may invalidate its clearance. SOUL.md changes are MINOR; they change behavior but not capability boundaries.

**Blocking impact:**
- Multi-version Brain environments (agents at different versions) are unspecified
- Handoff Object compatibility across agent versions is unknown

**Target RFC:** RFC-0402 (Agent Specification — Versioning and Compatibility)

---

## OQ-015 — Human Contribution Interface

**Status:** OPEN  
**Priority:** P2-Major  
**Owner:** WG-Governance  
**Identified in:** OBA-001, M10

**Background:**

OBA is agent-centric. All specification examples, the Write Gate, and the commit protocol assume agent authorship. In practice, humans will author the majority of KOs in most organizations. The human authoring path has no specification equivalent to the agent authoring path.

**The question:**

What does the OBA specification require for human-authored KOs? Is there a Human Contribution Interface that ensures Write Gate compliance for human authors?

**Options:**

**Option A — Human authors follow the same Write Gate:** No distinction. Humans use the same Write Gate protocol as agents. The tooling that assists humans (forms, templates) is implementation-specific.

**Option B — Simplified Human Contribution Protocol:** A simplified version of the Write Gate for human contributors: fewer required fields, more defaults, more forgiving validation. Agents convert to full OBA schema on review.

**Option C — Human Contribution Interface as a separate specification:** A full specification for human-authored KO creation, parallel to the agent Write Gate, with the same rigor but different tooling assumptions.

**Recommended direction:** Option A with a mandatory tooling template. Humans follow the same Write Gate — no simplified version; that way lies schema divergence. But the OBA Templates artifact must include a human-friendly form or template that enforces the Write Gate fields without requiring users to understand the full schema.

**Blocking impact:**
- Most organizations' primary contribution path is unspecified
- Write Gate conformance tests assume agent authorship; human authorship path is untested

**Target RFC:** RFC-0303 (Human Contribution Interface and Tooling Requirements)

---

## OQ-016 — Certified Auditor Program

**Status:** DEFERRED  
**Priority:** P4-Minor  
**Owner:** WG-Conformance  
**Identified in:** OBA-002-Governance.md §5.5

**Background:**

The governance document mentions a Certified Auditor Program for Level 4 (Enterprise) conformance and regulated-industry certification. This program requires the OSC to be established and operational before it can be designed.

**Deferred until:** TSC is constituted (OQ-006 resolved) and Level 3 conformance tests are in place.

**Target RFC:** RFC-0801 (Certified Auditor Program)

---

## OQ-017 — Language / Internationalization Model

**Status:** OPEN  
**Priority:** P3-Moderate  
**Owner:** WG-Core  
**Identified in:** OBA-001 Gap G13

**Background:**

All OBA schemas, vocabulary, and examples are English-only. For a framework claiming universal applicability, non-English-primary organizations face a translation barrier at every level of the schema.

**The question:**

At what level should OBA support multiple languages? Machine-readable field names (English-only is acceptable for machine processing)? Human-readable labels (should be localizable)? Entity slugs in non-ASCII scripts? Business glossary definitions in multiple languages?

**Options:**

**Option A — English-only core, localization optional:** Field names stay English. Organizations may create locale files mapping field names to display labels in their language. Entity slugs may be in any Unicode character set.

**Option B — Localization layer built into spec:** Each field in the schema has a canonical English name (machine-readable) and an optional `labels` map for human-readable names in any language.

**Recommended direction:** Option B for field labels; Option A for entity slugs (let them be any Unicode). This adds minimal overhead to the schema while enabling non-English organizations to interact with their Brain in their language.

**Blocking impact:**
- Non-English-primary organizations are second-class adopters
- Global adoption is constrained

**Target RFC:** RFC-0105 (Internationalization — Schema Localization Model)

---

## Open Questions Summary

| ID | Title | Status | Priority | WG | Target RFC |
|----|-------|--------|----------|----|-----------|
| OQ-001 | Knowledge Federation Architecture | OPEN | P1 | WG-Core (ad-hoc WG-Federation) | RFC-0901 |
| OQ-002 | Dispute Resolution Protocol | OPEN | P1 | WG-Governance | RFC-0301 |
| OQ-003 | QueryFilter Specification | OPEN | P1 | WG-Core | RFC-0101 |
| OQ-004 | Relationship KO vs. Relationship Field | OPEN | P1 | WG-Core | RFC-0102 |
| OQ-005 | Temporal Query Model | OPEN | P2 | WG-Core | RFC-0103 |
| OQ-006 | OSC Bootstrap | UNDER-DISCUSSION | P2 | Framework authors | RFC-0001 |
| OQ-007 | Event Subscription Protocol | OPEN | P2 | WG-Operations | RFC-0701 |
| OQ-008 | Metadata Registry / Business Glossary | OPEN | P2 | WG-Governance | RFC-0302 |
| OQ-009 | Knowledge Identity Model | OPEN | P2 | WG-Core | RFC-0104 |
| OQ-010 | Lifecycle Automation Minimum | OPEN | P2 | WG-Operations | RFC-0702 |
| OQ-011 | Capability Contract Specification | OPEN | P3 | WG-Intelligence | RFC-0401 |
| OQ-012 | Inference Engine Interface | OPEN | P3 | WG-Intelligence | RFC-0501 |
| OQ-013 | ko_id Collision Resolution | UNDER-DISCUSSION | P2 | WG-Core | RFC-0104 (merged) |
| OQ-014 | Agent Versioning Protocol | OPEN | P3 | WG-Intelligence | RFC-0402 |
| OQ-015 | Human Contribution Interface | OPEN | P2 | WG-Governance | RFC-0303 |
| OQ-016 | Certified Auditor Program | DEFERRED | P4 | WG-Conformance | RFC-0801 |
| OQ-017 | Language / Internationalization Model | OPEN | P3 | WG-Core | RFC-0105 |

---

**P1 items (4) are the blocking gates for v1.1 release.**  
**P2 items (8) are the blocking gates for v1.2 release.**  
**P3 items (4) target v2.0 and later.**  
**P4 items (1) are deferred pending OSC formation.**

---

*OBA Open Questions Register  
Version 1.0 — Initial seeding from OBA-001 Architecture Review  
Maintained by: OBA Standards Committee*
