# OBA-005 — Core Metamodel Specification

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0  
**Supersedes:** Phase 3 — Core Architecture (informative reference, not normative)  
**Maintained by:** OBA Technical Steering Committee (TSC), WG-Core

---

## Abstract

This document is the normative definition of the Organizational Brain Architecture (OBA) Core Metamodel. It defines every Core Primitive: the Knowledge Object model, the Core Ontology, the Protocol layer (Knowledge Store Port, Write Gate, Knowledge Lifecycle, Event Model), and the Governance layer (Authority, Stewardship, Agent Model, Classification). An implementation that conforms to this specification is an OBA-conformant implementation, regardless of storage technology, programming language, or deployment environment.

This document incorporates all normalization decisions from OBA-004 and all deferred primitives identified in OBA-003. Prior design documents (Phase 0–5, OBA-001, OBA-002) are informative references only. Where this document and a prior design document conflict, this document is authoritative.

---

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in IETF RFC 2119.

An OBA implementation may conform at one or more of the following conformance levels:

**Level 1 — Core Conformance:** Satisfies all requirements marked `[Rn]` in Part I (Object Model) and Part II (Ontology). Minimum viable conformance. A Core-conformant implementation can read, write, and validate Knowledge Objects.

**Level 2 — Protocol Conformance:** Satisfies Level 1 and all requirements in Part III (Protocol). A Protocol-conformant implementation provides the full KSPort interface including pagination, subgraph, bulk write, and authentication.

**Level 3 — Governance Conformance:** Satisfies Level 2 and all requirements in Part IV (Governance). A Governance-conformant implementation maintains the Authority Registry, Domain Stewardship, Agent Model, and Brain Health metrics.

**Full Conformance:** Satisfies all 161 normative requirements. An implementation claiming "OBA-conformant" without qualification is assumed to be fully conformant.

An implementation that satisfies all requirements at its declared level and all SHOULD recommendations is **[level]-fully-conformant**.

Normative requirements are numbered `[Rn]` throughout this document and collected in Appendix C, which includes a conformance level mapping for each requirement.

---

## Terms and Definitions

**Brain** — A single OBA instance comprising one Knowledge Store, one Authority Registry, one set of Domain Stewards, and one set of registered Agents. A Brain is owned by one Principal.

**CallerContext** — The verified identity and access rights of a caller performing an operation on the Knowledge Store Port.

**Knowledge Object (KO)** — The fundamental unit of knowledge in OBA. An atomic, governed record about the organization's world. Every KO has exactly one structural KO type and zero or one ontological entity type.

**Knowledge Store** — The persistent, versioned, tamper-evident repository of all Knowledge Objects in a Brain.

**Knowledge Store Port (KSPort)** — The technology-agnostic interface through which all operations on the Knowledge Store are performed.

**Write Gate** — The mandatory 7-step pre-write validation protocol that every write operation MUST pass before a KO is persisted.

**Domain** — A bounded area of organizational knowledge with a named steward and a registered vocabulary.

**Principal** — The individual or role with ultimate governing authority over a Brain.

---

## Normative References

- IETF RFC 2119 — Key words for use in RFCs to indicate requirement levels
- ISO 8601 — Date and time format
- IEEE 754 — Floating-point arithmetic (for confidence scores)
- SHA-256 (FIPS PUB 180-4) — Hash function for content addressing

---

# PART I — OBJECT MODEL

---

## §1 Knowledge Object Model

### §1.1 The Knowledge Object (Abstract Base)

**Definition:** A Knowledge Object is the atomic unit of knowledge in OBA. It is an atomic, governed, versioned record that makes or supports an assertion about a named thing in the organization's world. Every entity, claim, relationship, evidence artifact, and inference in the Brain is a Knowledge Object.

**KO Types:** Every KO has exactly one structural type drawn from the following enumeration:

| Type | Description |
|------|-------------|
| `entity` | A significant, named thing in the organization's world |
| `claim` | A governed assertion about an entity or relationship |
| `relationship` | A typed connection between two entities |
| `evidence` | A traceable observation supporting or refuting a Claim |
| `inference` | A derived Claim produced from existing Claims via explicit reasoning |

`[R1]` Every Knowledge Object MUST declare exactly one `ko_type` from the enumeration above.

`[R2]` Every Knowledge Object MUST conform to the Universal KO Schema defined in §1.2.

`[R3]` The set of five KO types is closed. Implementations MUST NOT define additional KO types. Functional extensions (e.g., Decision, Task, KnowledgeGap) are expressed as subtypes of `claim` (see §1.8), not as new KO types.

---

### §1.2 Universal KO Schema

Every KO, regardless of type, MUST carry the following fields. Fields marked **Required** MUST be present and non-null at the time the KO is committed to the Knowledge Store. Fields marked **System** are set by the Write Gate and MUST NOT be supplied or modified by the caller.

| Field | Type | Required | System | Constraints |
|-------|------|----------|--------|-------------|
| `oba_version` | string | Yes | No | MUST match the OBA schema version this KO was authored against (e.g., `"1.0"`) |
| `ko_type` | KoType | Yes | No | MUST be one of: `entity`, `claim`, `relationship`, `evidence`, `inference` |
| `ko_id` | KoId | Yes | Yes | Format: `[type]-[slug]-[YYYYMMDD]-[seq]`. Immutable after creation. Globally unique within a Brain. |
| `created_by` | IdentityRef | Yes | No | The author of this KO (Authorship). Immutable after creation. |
| `created_at` | ISO-8601 datetime | Yes | No | The moment the author produced this content. Set by the caller. |
| `committed_at` | ISO-8601 datetime | — | Yes | The moment the Write Gate persisted this KO. Set by the Write Gate; MUST NOT be supplied by the caller. |
| `owner` | IdentityRef | Yes | No | The identity currently responsible for this KO's accuracy (Ownership). |
| `authoritative_role` | RoleRef | Yes | No | The organizational role conferring binding claim authority over this KO's subject matter (Authority). MUST reference a role in the Authority Registry. |
| `status` | KoStatus | Yes | No | Initial value MUST be `draft`. See §8 for transitions. |
| `tier` | integer (0–4) | Yes | No | Knowledge durability tier. 0 = ephemeral; 4 = permanent. |
| `memory_type` | MemoryType | Yes | No | The nature of the knowledge. MUST be one of: `semantic`, `episodic`, `procedural`. |
| `classification` | Classification | Yes | No | Security classification. MUST be one of: `public`, `internal`, `confidential`, `restricted`. Default: `internal`. |
| `domain` | DomainRef | Yes | No | The primary knowledge domain this KO belongs to. MUST reference a registered domain. |
| `confidence` | float [0.0, 1.0] | Yes | No | Write-time epistemic certainty. See §10.1 for semantics and assignment rules. |
| `valid_from` | ISO-8601 date | Yes | No | The date from which the KO's content is claimed to be valid in the world. |
| `valid_to` | ISO-8601 date \| null | Yes | No | The date after which the KO's content is no longer valid. `null` means currently valid. |
| `ttl` | Duration \| `"permanent"` | Yes | No | Maximum retention window before a review is triggered. |
| `tags` | [string] | No | No | Free-form labels. No semantic guarantee. |
| `related` | [RelationReference] | No | No | Inline typed relationship references. See §3.1. |

**Type definitions:**

- `KoId` — string of the form `[ko_type]-[slug]-[YYYYMMDD]-[sequence]`, where `sequence` is a monotonic integer (minimum 4 digits) assigned by the Write Gate to ensure uniqueness within a given type+slug+date combination.
- `IdentityRef` — string of the form `[agent-id | human-id | role-id]`. References a registered Agent, Person entity, or Role entity.
- `RoleRef` — string matching a `role` field in the Authority Registry.
- `DomainRef` — string matching a registered domain slug.
- `RelationReference` — object `{ type: RelationshipType, target: KoId }`.
- `Duration` — ISO 8601 duration string (e.g., `P90D`).
- `KoValue` — A scalar value representing the asserted object of a Claim or conclusion of an Inference. MUST be one of: `string` (UTF-8), `integer` (64-bit signed), `float` (IEEE 754 double-precision), `boolean` (`true` or `false`), ISO 8601 date string, ISO 8601 datetime string. `KoValue` MUST NOT be a JSON object, array, or nested structure. When an asserted value requires a structured representation, use a KoId reference to an Entity KO instead.

`[R4]` `committed_at` MUST be assigned by the Write Gate. A caller-supplied `committed_at` value MUST be rejected by the Write Gate.

`[R5]` `ko_id` MUST be assigned by the Write Gate on first creation. An update to an existing KO MUST preserve the original `ko_id`.

`[R6]` `created_by` and `created_at` MUST be immutable after first commitment. Any attempt to modify these fields MUST be rejected by the Write Gate.

`[R7]` The `memory_type` of a KO MUST be determined at creation time and is immutable thereafter.

---

### §1.3 Entity KO

**Definition:** An Entity KO represents a significant, named thing in the organization's world. Entities are the primary subjects of Claims and the primary nodes in the knowledge graph.

**Additional required fields (Entity-specific):**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `entity_type` | OBAEntityType | Yes | MUST reference a type in the Core Entity Type Taxonomy (§2) or a registered extension type. |
| `primary_identifier` | string | Recommended | A persistent, human-assigned identifier stable across renames (e.g., HR ID, email). Distinct from `ko_id`. |
| `canonical_name` | string | Yes | The canonical, human-readable name for this entity. |
| `aliases` | [string] | No | Known alternative names or identifiers. Consulted by Write Gate deduplication. |

`[R8]` Every Entity KO MUST declare an `entity_type` that is either a core type from §2 or a registered extension type.

`[R9]` No two Entity KOs in an ACTIVE state within the same Brain SHOULD share the same `primary_identifier` value. The Write Gate MUST flag such collisions for Domain Steward review.

`[R10]` An Entity KO MUST NOT carry a `provenance` block. Entities are named things, not assertions; provenance belongs on Claims about those entities.

---

### §1.4 Claim KO

**Definition:** A Claim KO is a governed assertion about an entity or relationship, at a point in time. Claims are the primary epistemic units in OBA — they assert what is believed to be true about a specific subject.

**Additional required fields (Claim-specific):**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `subject_entity` | KoId | Yes | MUST reference an Entity KO. |
| `predicate` | string | Yes | The predicate (verb phrase) being asserted. MUST reference a registered predicate in the Domain Glossary of the KO's declared domain. The Write Gate MUST reject a Claim whose `predicate` value is not a registered Glossary entry. To register a new predicate, create a Glossary entry first. |
| `object` | KoValue \| KoId \| null | Yes | The asserted value, a reference to another KO, or null (for KnowledgeGap claims). |
| `claim_subtype` | ClaimSubtype \| null | No | Declared subtype for structured claims. See §1.8. |
| `provenance` | ProvenanceBlock | Yes | Required provenance. See below. |

**ProvenanceBlock:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `level` | ProvenanceLevel | Yes | One of: `L1` (direct observation), `L2` (human report), `L3` (inference), `L4` (assumption). |
| `source` | string | Yes | Identifier of the source (system name, person ID, document reference). |
| `source_type` | SourceType | Yes | One of: `system_trace`, `artifact`, `expert_testimony`, `peer_testimony`, `secondary_report`, `assumption`. |
| `extracted_at` | ISO-8601 datetime | Yes | When the observation or report was obtained. |
| `evidence_refs` | [KoId] | No | MUST reference Evidence KOs. |
| `derived_from` | [KoId] | No | MUST reference ACTIVE Claim or Inference KOs. Required when `level` is `L3`. |

`[R11]` The `subject_entity` field of a Claim KO MUST reference a KO whose `ko_type` is `entity`.

`[R12]` When `provenance.level` is `L3` (inference), `provenance.derived_from` MUST contain at least one KoId.

`[R13]` All KoIds in `provenance.evidence_refs` MUST reference KOs whose `ko_type` is `evidence`.

`[R14]` A Claim with `object: null` MUST declare `claim_subtype: "knowledge_gap"`. See §1.8.1.

`[R15]` The `confidence` of a Claim MUST be consistent with its `provenance.level`: L1 observations MUST have confidence ≥ 0.80; L2 reports MUST have confidence ≥ 0.60; L3 inferences follow the propagation rules in §10.1; L4 assumptions MUST have confidence ≤ 0.65.

---

### §1.5 Relationship KO

**Definition:** A Relationship KO is a standalone Knowledge Object that models a typed connection between two Entity KOs. A Relationship KO is used when the relationship itself carries properties that require governance. When the relationship carries no properties beyond its type, the inline `RelationReference` form MUST be used instead (see §3.1).

**Additional required fields (Relationship-specific):**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `from_entity` | KoId | Yes | MUST reference an Entity KO. |
| `to_entity` | KoId | Yes | MUST reference a different Entity KO. |
| `relationship_type` | RelationshipType | Yes | MUST be a type in the Core Relationship Vocabulary (§3.3) or a registered extension type. |
| `properties` | map[string, any] | No | Additional properties of this relationship instance. |

`[R16]` A Relationship KO MUST NOT reference itself (from_entity MUST NOT equal to_entity).

`[R17]` When a relationship between two entities requires no properties beyond its type, the inline `RelationReference` form in the `related` field MUST be used, not a standalone Relationship KO. A standalone Relationship KO is only valid when `properties` contains at least one entry or when the relationship has its own lifecycle (e.g., a `MANAGES` relationship with a `start_date` and `delegation_scope`).

---

### §1.6 Evidence KO

**Definition:** An Evidence KO is a traceable observation, document, measurement, or testimony that supports or refutes one or more Claims. Evidence KOs are content-addressed and immutable once committed.

**Additional required fields (Evidence-specific):**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `evidence_type` | EvidenceType | Yes | One of: `system_trace`, `document`, `testimony`, `measurement`. |
| `raw_ref` | URI \| string | Yes | Reference to the source artifact (URI, file path, or system identifier). |
| `captured_at` | ISO-8601 datetime | Yes | When this observation was obtained. |
| `captured_by` | IdentityRef | Yes | The agent or human who captured this evidence. |
| `content_hash` | SHA-256 hex string | Yes | Hash of the captured content for tamper detection. |
| `default_weight` | float [0.0, 1.0] | No | Default evidential weight for this evidence type. When absent, weights from §10.1 apply. |

`[R18]` Evidence KOs MUST be treated as immutable after commitment. The Write Gate MUST reject any update that modifies `content_hash`, `raw_ref`, `captured_at`, or `captured_by` on an existing Evidence KO.

`[R18a]` The immutability constraint in R18 is suspended for Evidence KOs where: (1) the Brain has a Compliance Plugin declaring PII handling requirements, AND (2) a valid erasure request has been processed per the Erasure Protocol (§11.4). In this case, the fields `content_hash`, `raw_ref`, `captured_at`, and `captured_by` MAY be replaced with the string `"[ERASED]"`. After erasure, `content_hash` MUST be set to the SHA-256 of the UTF-8 encoding of the string `[ERASED]` (hex: `f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8`). The `evidence_type` and `default_weight` fields are preserved.

`[R19]` An Evidence KO MUST carry the `content_hash` of the content at `raw_ref` at the time of capture. If the content at `raw_ref` changes after capture, the Evidence KO remains valid as a record of what was observed at `captured_at`.

---

### §1.7 Inference KO

**Definition:** An Inference KO is a derived Claim produced from existing Claims by applying an explicit reasoning pattern. The full reasoning chain MUST be committed to the Brain alongside the conclusion.

**Additional required fields (Inference-specific):**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `subject_entity` | KoId | Yes | MUST reference an Entity KO. Inherited from Claim semantics. |
| `conclusion` | string | Yes | The human-readable statement of what has been inferred. |
| `conclusion_value` | KoValue \| KoId \| null | Yes | The machine-readable concluded value or entity reference. |
| `premises` | [KoId] | Yes | MUST reference at least two ACTIVE Claim or Inference KOs. |
| `reasoning_type` | ReasoningType | Yes | One of: `deductive`, `inductive`. |
| `inference_depth` | integer | System | Computed by Write Gate: max(depth of premises) + 1. For the purposes of this formula, all KO types that are not `inference` have an implicit `inference_depth` of 0. |
| `inferred_by` | IdentityRef | Yes | The agent that produced this inference. |
| `provenance` | ProvenanceBlock | Yes | `level` MUST be `L3`. `derived_from` MUST equal `premises`. |

`[R20]` All KoIds in `premises` MUST reference KOs whose `status` is `active` at the time the Inference KO is committed.

`[R21]` The `inference_depth` of an Inference KO MUST NOT exceed 5. The Write Gate MUST reject any inference with a computed `inference_depth` greater than 5.

`[R22]` The `confidence` of an Inference KO MUST be computed as follows: for `deductive` reasoning, `confidence = product(confidence of all premises)`; for `inductive` reasoning, the inferred confidence MUST be declared by the inferring agent and MUST NOT exceed `min(confidence of all premises) + 0.15`.

`[R23]` If the `ko_type` is `inference` and the Write Gate computes `confidence < 0.40` at Step 5, the Write Gate MUST NOT commit the Inference KO. Instead, the Write Gate MUST emit a `KnowledgeGapSuggested` event (see §9.1) containing: `{ agent_id: ko.inferred_by, subject_entity: ko.subject_entity, predicate: ko.predicate_implied_from_premises, rejected_premises: ko.premises }`. The creation of a KnowledgeGap Claim from this event is the responsibility of the Brain's operational monitoring tooling or the triggering agent. The Write Gate returns `WriteGateRejection` with `reason: "inference_confidence_below_floor"` and `suggestions: ["Consider creating a KnowledgeGap Claim with gap_source: inferred_rejection"]`.

---

### §1.8 Claim Subtypes

Claim subtypes are structured specializations of the Claim KO type. They are declared via the `claim_subtype` field. All subtype KOs fully conform to the Claim schema (§1.4) and additionally require the fields specified in this section.

`[R24]` A Claim with a declared `claim_subtype` MUST satisfy both the base Claim constraints (§1.4) and the subtype-specific constraints defined below.

#### §1.8.1 KnowledgeGap Claim

**Definition:** A KnowledgeGap Claim asserts that the organization currently lacks knowledge about a specific predicate of a specific entity. It is the formal record of an acknowledged absence.

**Additional required fields:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `claim_subtype` | string | Yes | MUST be `"knowledge_gap"`. |
| `gap_description` | string | Yes | Human-readable description of what is unknown. |
| `gap_source` | GapSource | Yes | One of: `declared` (human-authored), `inferred_rejection` (Inference Engine rejection). |

`[R25]` A KnowledgeGap Claim MUST have `object: null`.

`[R26]` A KnowledgeGap Claim with `gap_source: inferred_rejection` MUST include in `provenance.derived_from` the KoId of the Inference KO that was rejected.

#### §1.8.2 Decision Claim

**Definition:** A Decision Claim records a binding organizational choice. A Decision Claim is a Claim that records not just what was decided, but the alternatives considered and the rationale — making the decision auditable and revisable.

**Additional required fields:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `claim_subtype` | string | Yes | MUST be `"decision"`. |
| `decision_type` | DecisionType | Yes | One of: `binding` (authoritative, enforced), `advisory` (recommended, not enforced). |
| `rationale` | string | Yes | The reasoning behind the decision. |
| `alternatives_considered` | string \| KoId | No | Description or reference to an Evidence KO recording alternatives. |
| `decided_at` | ISO-8601 datetime | Yes | When the decision was made. MAY differ from `committed_at`. |

`[R27]` A Decision Claim MUST have `authoritative_role` set to a role whose authority level is ≤ 2 (i.e., Principal or designated delegate).

`[R27a]` For Decision Claims with `decision_type: binding`, the Write Gate MUST verify that the caller's `context.identity` is authorized to act on behalf of the declared `authoritative_role`. Specifically: if `context.identity` is an Agent identity (an agent spec exists with `agent_id` matching `context.identity`), the `authoritative_role` MUST have authority_level ≥ 3. An agent MUST NOT write a binding Decision Claim with `authoritative_role` at authority_level 1 or 2.

#### §1.8.3 Task Claim

**Definition:** A Task Claim is a directed assignment from one Agent to another Agent (or Role), requesting that the target perform a specified task. It is the formal Handoff Object in OBA. Previously called "Handoff Object" — that name is deprecated.

**Additional required fields:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `claim_subtype` | string | Yes | MUST be `"task"`. |
| `requesting_agent` | IdentityRef | Yes | The Agent creating this task. |
| `target_agent` | IdentityRef \| RoleRef | Yes | The Agent or Role to whom the task is directed. |
| `task_description` | string | Yes | A precise description of what the target must do. |
| `required_context` | [KoId] | No | KOs the target agent will need to complete the task. |
| `deadline` | ISO-8601 datetime \| null | No | Latest time by which the task SHOULD be completed. |
| `handoff_status` | HandoffStatus | Yes | One of: `pending`, `accepted`, `completed`, `rejected`. Initial value: `pending`. |

`[R28]` The `subject_entity` of a Task Claim MUST reference the Entity KO representing the requesting agent.

`[R28a]` The Entity KO referenced by `subject_entity` in a Task Claim MUST have `entity_type: OBA:Agent`.

`[R29]` A Task Claim's `handoff_status` MAY be updated by the `target_agent` only. All other parties MUST NOT update `handoff_status`.

`[R30]` When a Task Claim's `deadline` is past and `handoff_status` remains `pending`, the Brain MUST emit a `TTLExceeded` event for the Task Claim.

---

### §1.9 Type Reference

The following enumerated types are used in normative schema definitions throughout this specification. All are closed enumerations in this version; new values require a MINOR or MAJOR version increment and TSC approval.

| Type | Enumerated Values |
|------|-----------------|
| `WriteAction` | `created`, `updated`, `superseded`, `disputed`, `no_action` |
| `HandoffStatus` | `pending`, `accepted`, `completed`, `rejected` |
| `DecisionType` | `binding`, `advisory` |
| `GapSource` | `declared`, `inferred_rejection` |
| `ReasoningType` | `deductive`, `inductive` |
| `EvidenceType` | `system_trace`, `document`, `testimony`, `measurement` |
| `SearchLevel` | `L1` (keyword), `L2` (hybrid), `L3` (graph-augmented), `L4` (combined semantic+graph) |
| `AgentType` | `stream-aligned`, `platform`, `enabling`, `specialist` |
| `AgentStatus` | `proposed`, `piloting`, `active`, `deprecated`, `retired` |
| `SessionOutcome` | `completed`, `failed`, `abandoned` |
| `TransactionMode` | `best_effort`, `atomic_or_fail` |
| `ConflictMode` | `skip` (omit conflicting KO from batch), `replace` (force-update existing KO), `raise` (add to `failed`, continue batch) |
| `ToolId` | String: an identifier for a registered tool in the Brain's tool registry. Format: `[namespace]:[tool-slug]` |
| `KoTypeDomainPair` | String: `[ko_type]/[domain]` — e.g., `claim/engineering` |
| `ProvenanceLevel` | `L1` (direct observation), `L2` (human report), `L3` (inference), `L4` (assumption) |
| `SourceType` | `system_trace`, `artifact`, `expert_testimony`, `peer_testimony`, `secondary_report`, `assumption` |

---

# PART II — ONTOLOGY

---

## §2 Core Entity Type Taxonomy

The Core Entity Type Taxonomy defines the ontological types of named things that exist in every OBA Brain. These types are distinct from KO structural types (§1.1): they classify what a KO is *about*, not how it is stored.

`[R31]` Every Entity KO MUST declare an `entity_type` from the Core Entity Type Taxonomy or from a registered Ontology Extension.

`[R32]` The Core Entity Type Taxonomy is a closed set in this version. New core types require a MINOR or MAJOR version increment and TSC approval via the RFC process (OBA-002).

### §2.1 Organizational

| Type | Definition |
|------|-----------|
| `OBA:Organization` | A company, institution, or formal organizational unit. The owning entity of the Brain. |
| `OBA:Team` | A group of people with shared purpose and collective accountability. |
| `OBA:Role` | A defined function within the organization, independent of the person filling it. |
| `OBA:Person` | An individual human: employee, contractor, or advisor. |
| `OBA:Agent` | An autonomous software agent registered in an OBA Brain with a defined capability set, domain scope, and lifecycle managed via an Agent Specification (§14.1). |

### §2.2 Operational

| Type | Definition |
|------|-----------|
| `OBA:Product` | A deliverable the organization produces for internal or external consumption. |
| `OBA:Service` | A capability provided to consumers, internal or external. |
| `OBA:System` | A technical system: application, infrastructure component, or platform. |
| `OBA:Process` | A repeatable sequence of activities producing a defined output. |

### §2.3 Decisional

| Type | Definition |
|------|-----------|
| `OBA:Decision` | A binding or advisory organizational choice (see §1.8.2 for the corresponding Claim subtype). |
| `OBA:Risk` | A potential negative future state or event. |
| `OBA:Objective` | A desired measurable future state. |
| `OBA:Constraint` | A limit on the organization's range of possible choices or actions. |
| `OBA:Vision` | A statement of the organization's desired long-horizon future state — the WHY of strategic direction. |
| `OBA:Mission` | A statement of the organization's purpose and primary activities — the WHAT that serves the Vision. |
| `OBA:Value` | A principle that guides organizational behavior and informs decisions. |
| `OBA:Driver` | An external force or internal pressure compelling organizational change or action. |
| `OBA:Assumption` | A premise believed to be true, upon which a decision, strategy, or plan depends. Distinct from Evidence. |

`[R33]` Vision, Mission, Value, Driver, and Assumption entities SHOULD have Claims linking them to the Decisions and Objectives they motivate. The `INFORMS` relationship type (§3.3) is the canonical link.

### §2.4 Temporal

| Type | Definition |
|------|-----------|
| `OBA:Event` | A significant occurrence at a point in time with organizational relevance. |
| `OBA:Meeting` | A scheduled interaction between two or more parties. |
| `OBA:Incident` | An unplanned disruption with organizational impact and a defined impact window. |
| `OBA:Period` | A defined time interval used for work tracking (e.g., sprint, quarter, fiscal year). |

### §2.5 Knowledge

| Type | Definition |
|------|-----------|
| `OBA:KnowledgeGap` | An acknowledged absence of knowledge about a specific entity and predicate. |

`[R34]` The KNOWLEDGE category in the Core Entity Type Taxonomy contains only `OBA:KnowledgeGap`. The types `Claim`, `Evidence`, and `Inference` are KO structural types (§1.1); they MUST NOT appear as entity types in the KNOWLEDGE category.

---

## §3 Core Relationship Vocabulary

### §3.1 Inline Relation References

An inline Relation Reference is an entry in the `related` field of any KO. It is used when the relationship between two KOs requires only a type label — no additional properties.

**Format:** `{ type: RelationshipType, target: KoId }`

`[R35]` Every KoId in a `related` entry MUST resolve to an existing KO in the Brain.

`[R36]` Every `type` in a `related` entry MUST be a type in the Core Relationship Vocabulary (§3.3) or a registered extension type.

`[R37]` Inline Relation References MUST be used when the relationship carries no properties. Standalone Relationship KOs (§1.5) MUST NOT be created for propertyless relationships.

### §3.2 Standalone Relationship KOs

A Standalone Relationship KO is a full KO (with its own `ko_id`, lifecycle, and governance) representing a typed connection between two entities. It is used only when the relationship itself carries properties that require governance — for example, a `MANAGES` relationship with a `start_date` and `delegation_scope`.

`[R38]` A Standalone Relationship KO MUST carry at least one entry in `properties`. A Standalone Relationship KO with an empty `properties` map is a conformance error.

### §3.3 Core Relationship Types

The following 16 relationship types constitute the Core Relationship Vocabulary. This vocabulary is closed in this version; new types are added via RFC-01xx through the TSC.

| Type | Domain | Range | Meaning |
|------|--------|-------|---------|
| `MANAGES` | Person \| Role | Team \| Person | Has organizational authority over |
| `OWNS` | Team \| Person | System \| Product \| Process | Is accountable for quality and operation |
| `DEPENDS_ON` | System \| Product \| Process | System \| Product \| Process | Cannot function correctly without |
| `REALIZES` | System \| Process | Product \| Objective | Implements or measurably achieves |
| `CAUSED_BY` | Incident \| Event | Event \| Claim | This entity was brought about by |
| `RESOLVES` | Decision \| Process | Risk \| Incident \| KnowledgeGap | Closes or directly addresses |
| `INFORMS` | Claim \| Evidence \| Vision \| Mission \| Driver | Claim \| Decision \| Objective | Provides supporting context or motivation |
| `SUPERSEDES` | Claim \| Inference | Claim \| Inference | Replaces as the current authoritative assertion |
| `CONTRADICTS` | Claim | Claim | Asserts the opposite on the same subject+predicate |
| `DERIVED_FROM` | Inference | Claim \| Inference | Was produced by reasoning from |
| `PARTICIPATES_IN` | Person | Meeting \| Event | Was present or engaged |
| `DECIDED_AT` | Decision | Meeting \| Event | Was formally made during |
| `APPLIES_TO` | Constraint \| Value \| Assumption | Domain \| System \| Process | Governs or constrains |
| `PRODUCES` | Process \| Team | Product \| Event | Creates as a primary output |
| `REPORTED_BY` | Claim \| Evidence | Person | Was directly stated or captured by |
| `ESCALATED_TO` | Risk \| Incident | Person \| Role | Was escalated to for resolution authority |

`[R39]` All relationships expressed in a Brain (inline or standalone) MUST use types from this vocabulary or from a registered Ontology Extension. Unlabeled or free-text relationship types are not valid.

---

## §4 Ontology Versioning and Extension

### §4.1 Versioning

The OBA Core Ontology is versioned independently of the KO schema, using semantic versioning: `MAJOR.MINOR.PATCH`.

- **PATCH:** Description or example updated. No structural change. No migration required.
- **MINOR:** New entity type or relationship type added to the core vocabulary. Existing KOs remain valid.
- **MAJOR:** Entity type or relationship type renamed or removed. Migration plan required. All KOs of the affected type must be migrated or archived.

`[R40]` Every OBA instance MUST declare the ontology version it is operating against in its `_governance/oba-manifest.md`.

### §4.2 Extension Rules

Extensions add to the Core Ontology without modifying it. All extension types use a namespaced format: `[namespace]:[type]`.

`[R41]` Extension entity types MUST inherit from a Core Entity type or a previously registered extension type.

`[R42]` Extensions MUST NOT redefine the semantic meaning of any core field.

`[R43]` Extensions MUST NOT remove any required core field from the Universal KO Schema.

`[R44]` Extensions MUST NOT introduce security classification levels beyond `public`, `internal`, `confidential`, `restricted`. Industry-specific classification schemes MUST be mapped onto these four levels.

`[R45]` All extensions MUST be registered in the Brain's Extension Registry (`_governance/extensions.md`).

---

# PART III — PROTOCOL

---

## §5 Caller Identity and Authentication

### §5.1 CallerContext

Every operation on the Knowledge Store Port carries an implicit `CallerContext`. The `CallerContext` is established by the authentication layer before any KSPort operation is invoked.

**CallerContext attributes:**

| Attribute | Type | Description |
|-----------|------|-------------|
| `identity` | IdentityRef | The verified identity of the caller (agent ID or human ID). |
| `clearance` | Classification | The maximum classification level this caller is authorized to access. |
| `domains` | [DomainRef] \| `"*"` | The domains this caller may read. `"*"` indicates all domains up to their clearance level. |
| `write_domains` | [DomainRef] | The domains this caller may write. MUST be a subset of `domains`. |
| `session_id` | SessionId \| null | The active Agent Session identifier, if the caller is an agent (see §14.5). |

The `Classification` enum is totally ordered as follows (from lowest to highest): `public` (0) < `internal` (1) < `confidential` (2) < `restricted` (3). In R49 and all other requirements that compare classification levels, the `>` operator MUST use this ordering. A caller with `clearance: C` may access any KO whose `classification` level is ≤ C.

### §5.2 Authentication Requirement

`[R46]` Every Knowledge Store Port operation MUST authenticate the caller before proceeding. An unauthenticated call MUST be rejected with an `AuthenticationError`.

`[R47]` The mechanism by which a `CallerContext` is established is implementation-defined. Acceptable mechanisms include but are not limited to: OAuth 2.0 bearer tokens, mutual TLS client certificates, API key with HMAC signature, and session tokens issued by a trusted authority. The mechanism MUST be declared in the Brain's `_governance/oba-manifest.md`. Authentication mechanisms that use cryptographic signatures MUST include either a nonce or a timestamp in the signed payload. When using timestamps, the implementation MUST reject requests where the signed timestamp differs from the server's current time by more than 60 seconds.

`[R48]` An Agent's clearance level MUST be declared in its Agent Specification (§14.1) and MUST be validated at the time the Agent is activated. The implementation MUST NOT permit an Agent to operate with a clearance level exceeding what its specification declares.

### §5.3 Read Gate

The Read Gate is the access control check performed before any `read()`, `query()`, `search()`, `traverse()`, `history()`, or `subgraph()` operation returns KOs to the caller.

`[R49]` The Read Gate MUST filter out any KO whose `classification` exceeds the caller's `clearance` level. Such KOs MUST NOT appear in results and MUST NOT be counted in pagination totals.

`[R50]` The Read Gate MUST filter out any KO whose `domain` is not in the caller's `domains` list (unless `domains` is `"*"`).

`[R51]` The Read Gate MUST be applied to all KOs returned by any Knowledge Store Port operation, including traversal intermediate nodes.

---

## §6 Knowledge Store Port

The Knowledge Store Port (KSPort) is the single, technology-agnostic interface through which all operations on the Brain's Knowledge Store are performed. All storage adapters MUST implement this interface. Agents and governance tooling MUST interact with the Brain exclusively through the KSPort.

`[R52]` All components MUST interact with the Knowledge Store exclusively through the KSPort. Direct access to the underlying storage medium, bypassing the KSPort, is prohibited.

Each operation is specified with: signature, preconditions, postconditions, errors, and consistency semantics.

---

### §6.1 `write(ko, context)`

**Purpose:** Commit a new Knowledge Object or update an existing one. All writes MUST pass through the Write Gate (§7).

```
write(
  ko:      KnowledgeObject,
  context: CallerContext
) : WriteResult

raises:
  AuthenticationError    — caller is not authenticated
  AuthorizationError     — caller lacks write access to ko.domain or ko.classification
  WriteGateRejection     — Write Gate rejected the KO (includes reason and step)
  SchemaValidationError  — KO does not conform to its schema
```

**WriteResult:**
```
{
  ko_id:        KoId,              # The assigned or existing ko_id
  action:       WriteAction,       # one of: created | updated | superseded | disputed | no_action
  events_emitted: [KnowledgeEvent] # Events emitted as a result
}
```

`[R53]` Every call to `write()` MUST execute the full Write Gate protocol (§7) before persisting the KO.

`[R54]` `write()` MUST be atomic: either the KO is fully persisted and events are emitted, or no changes occur.

---

### §6.2 `read(ko_id, context)`

**Purpose:** Retrieve a single Knowledge Object by its `ko_id`.

```
read(
  ko_id:   KoId,
  context: CallerContext
) : KnowledgeObject | NotFound

raises:
  AuthenticationError
  AuthorizationError  — ko_id exists but caller's clearance or domain access is insufficient
```

`[R55]` If the KO exists but the Read Gate (§5.3) denies access, the implementation MUST return `NotFound`, not `AuthorizationError`. The existence of restricted KOs MUST NOT be revealed to unauthorized callers.

---

### §6.3 `query(filter, page, context)`

**Purpose:** Retrieve a filtered, paginated set of Knowledge Objects.

```
query(
  filter:  QueryFilter,
  page:    PageRequest | null,
  context: CallerContext
) : PageResult<KnowledgeObject>

raises:
  AuthenticationError
  InvalidFilter  — QueryFilter is malformed
```

**PageRequest:**
```
{
  limit:  integer (1–1000, default: 50),
  cursor: string | null             # Opaque cursor from a prior PageResult
}
```

**PageResult<T>:**
```
{
  items:       [T],
  next_cursor: string | null,       # null if no further pages
  total_count: integer | null,      # MAY be null for performance reasons
  has_more:    boolean
}
```

`[R56]` Implementations MUST support pagination via `PageRequest`. A call to `query()` without a `page` parameter MUST be treated as `page: { limit: 50, cursor: null }`.

`[R57]` An implementation MUST NOT return more than 1000 items per `query()` call, regardless of the `limit` parameter.

`[R58]` The Read Gate MUST be applied before pagination. `total_count`, when present, MUST reflect only KOs accessible to the caller.

**QueryFilter:** See §6.10.

---

### §6.4 `search(text, options, page, context)`

**Purpose:** Retrieve Knowledge Objects matching a natural-language or keyword query, ranked by relevance and trust.

```
search(
  text:    string,
  options: SearchOptions,
  page:    PageRequest | null,
  context: CallerContext
) : PageResult<ScoredKO>

raises:
  AuthenticationError
```

**SearchOptions:**
```
{
  search_level:          SearchLevel,          # L1 (keyword) | L2 (hybrid) | L3 (graph) | L4 (combined)
  domain_filter:         [DomainRef] | null,
  classification_filter: Classification | null, # maximum classification to include
  ko_type_filter:        [KoType] | null,
  min_confidence:        float | null,
  temporal_filter: {
    valid_at:   ISO-8601 date | null,           # return KOs valid on this date
    committed_before: ISO-8601 datetime | null,
    committed_after:  ISO-8601 datetime | null
  } | null
}
```

**ScoredKO:**
```
{
  ko:             KnowledgeObject,
  retrieval_score: float [0.0, 1.0]  # See §10.3
}
```

`[R59]` Implementations operating at Level 1 (keyword search) MUST support at minimum: exact entity slug match, exact field value match. Level 2+ implementations SHOULD support semantic similarity search.

`[R60]` The `retrieval_score` MUST be computed as specified in §10.3. Implementations MUST NOT sort results by `confidence` alone.

---

### §6.5 `traverse(start, relationship_type, depth, context)`

**Purpose:** Follow typed relationship edges from a starting KO, returning all reachable KOs within a given depth.

```
traverse(
  start:             KoId,
  relationship_type: RelationshipType | null,  # null = all types
  depth:             integer (1–10),
  context:           CallerContext
) : [KnowledgeObject]

raises:
  AuthenticationError
  NotFound  — start KoId does not exist or is not accessible
```

`[R61]` `traverse()` MUST apply the Read Gate to every KO in the traversal path. Inaccessible KOs MUST be omitted from results; traversal MUST continue through accessible nodes on other paths.

`[R62]` The implementation MUST prevent cycles in the traversal output. Each KoId MUST appear at most once in the result set.

---

### §6.6 `history(ko_id, context)`

**Purpose:** Retrieve the full version history of a Knowledge Object.

```
history(
  ko_id:   KoId,
  context: CallerContext
) : [KnowledgeObjectVersion]

raises:
  AuthenticationError
  NotFound
```

**KnowledgeObjectVersion:**
```
{
  version_id:   string,          # Implementation-defined (e.g., git SHA)
  committed_at: ISO-8601 datetime,
  committed_by: IdentityRef,
  action:       WriteAction,
  snapshot:     KnowledgeObject  # Full KO content at this version
}
```

`[R63]` `history()` MUST return versions in reverse chronological order (most recent first).

`[R64]` The version history MUST include all states the KO has passed through, including DRAFT, SUPERSEDED, and DISPUTED states.

---

### §6.7 `event_stream(filter, context)`

**Purpose:** Subscribe to a stream of Knowledge Events emitted by the Brain.

```
event_stream(
  filter:  EventFilter | null,
  context: CallerContext
) : Observable<KnowledgeEvent>

raises:
  AuthenticationError
```

**EventFilter:**
```
{
  event_types: [KnowledgeEventType] | null,
  domains:     [DomainRef] | null,
  ko_types:    [KoType] | null,
  since:       ISO-8601 datetime | null   # replay events after this timestamp
}
```

`[R65]` The Read Gate MUST be applied to every event emitted on the stream. Events referencing KOs the subscriber cannot access MUST be withheld. The event stream MUST NOT reveal the existence of withheld events through sequence numbering, timestamp gaps, or delivery latency patterns. When events are withheld from a subscriber, the stream MUST present as if those events were never emitted. Implementations using sequence IDs MUST assign subscriber-specific sequence IDs that exclude withheld events.

`[R66]` Implementations MUST support at-least-once delivery semantics for `event_stream()`. Implementations SHOULD support at-most-once delivery as an optional configuration.

`[R67]` The event stream MUST support `since` for replay, enabling subscribers to recover from downtime by re-reading missed events.

---

### §6.8 `subgraph(center, options, context)`

**Purpose:** Retrieve the knowledge neighborhood of a specified entity — all KOs within N relationship hops, filtered by confidence and relationship type. This operation enables agents to efficiently assemble context around a specific entity.

```
subgraph(
  center:  KoId,
  options: SubgraphOptions,
  context: CallerContext
) : SubgraphResult

raises:
  AuthenticationError
  NotFound  — center KoId does not exist or is not accessible
```

**SubgraphOptions:**
```
{
  max_depth:            integer (1–5, default: 2),
  relationship_types:   [RelationshipType] | null,  # null = all types
  include_claims:       boolean (default: true),
  include_evidence:     boolean (default: false),
  min_confidence:       float (default: 0.0),
  max_nodes:            integer (default: 100)
}
```

**SubgraphResult:**
```
{
  center:    KnowledgeObject,
  nodes:     [KnowledgeObject],   # Entities and Claims in the neighborhood
  edges:     [RelationReference], # Relationships connecting nodes
  truncated: boolean,             # true if max_nodes was reached before full exploration
  depth_reached: integer
}
```

`[R68]` `subgraph()` MUST apply the Read Gate to every node in the result. Inaccessible nodes MUST be omitted, and their edges MUST be omitted.

`[R69]` When `truncated` is `true`, the implementation MUST include a representative cross-section of nodes rather than only the closest nodes. The selection algorithm is implementation-defined.

`[R70]` Implementations at Level 1 (Git+Markdown) MAY implement `subgraph()` via sequential calls to `traverse()`. Level 3+ implementations SHOULD implement it as a native graph query.

---

### §6.9 `bulk_write(kos, options, context)`

**Purpose:** Write multiple Knowledge Objects in a single operation. Used for initial Brain seeding, migrations, and integration adapter syncs. Each KO in the batch passes through the Write Gate individually.

```
bulk_write(
  kos:     [KnowledgeObject],     # Maximum 5000 KOs per call
  options: BulkWriteOptions,
  context: CallerContext
) : BulkWriteResult

raises:
  AuthenticationError
  BulkSizeExceeded  — more than 5000 KOs supplied
```

**BulkWriteOptions:**
```
{
  transaction_mode: TransactionMode,  # best_effort | atomic_or_fail
  on_conflict:      ConflictMode      # skip | replace | raise
}
```

- `best_effort`: Write each KO independently. Failures are recorded in `failed` but do not stop the batch.
- `atomic_or_fail`: If any KO fails the Write Gate, the entire batch is rejected and no KOs are persisted.

**BulkWriteResult:**
```
{
  succeeded:      [KoId],
  failed:         [{ ko_index: integer, ko_id: KoId | null, reason: string }],
  events_emitted: integer
}
```

`[R71]` Every KO in a `bulk_write()` batch MUST pass through the full Write Gate protocol (§7). The Write Gate MUST NOT be abbreviated or bypassed for bulk operations.

`[R72]` With `transaction_mode: atomic_or_fail`, the implementation MUST guarantee that either all KOs in the batch are persisted or none are. Partial writes are not permitted in this mode.

`[R73]` A single `bulk_write()` call MUST NOT contain more than 5000 KOs. Callers with larger datasets MUST split into multiple calls.

---

### §6.10 QueryFilter

A QueryFilter is a structured predicate that selects Knowledge Objects by their fields.

**QueryFilter grammar:**

```
QueryFilter  ::= Condition | And | Or | Not

And          ::= { "and": [QueryFilter, ...] }
Or           ::= { "or": [QueryFilter, ...] }
Not          ::= { "not": QueryFilter }

Condition    ::= {
  field:    FieldPath,
  op:       Operator,
  value:    FilterValue
}

FieldPath    ::= Universal KO field name | "provenance.level" | "entity_type" |
                 "claim_subtype" | "relationship_type" | "properties.[key]"

Operator     ::= "eq" | "neq" | "lt" | "lte" | "gt" | "gte" |
                 "in" | "not_in" | "contains" | "starts_with" |
                 "is_null" | "is_not_null" | "range"

FilterValue  ::= scalar | [scalar] | { "from": scalar, "to": scalar }
```

`[R74]` All KSPort operations that accept a `QueryFilter` MUST support all operators defined in this grammar.

`[R75]` The `range` operator, when applied to date fields, MUST be inclusive on both bounds.

---

### §6.11 Pagination

`[R76]` Pagination MUST be supported on `query()` and `search()`. Cursor-based pagination MUST be used; offset-based pagination MAY also be supported.

`[R77]` A cursor returned in a `PageResult` MUST remain valid for at least 10 minutes. Implementations MAY support longer cursor lifetimes.

`[R78]` The order of results within a paginated sequence MUST be stable across pages for the same query, assuming no writes occur to the result set between pages.

---

### §6.12 Consistency Guarantees

`[R79]` Within a single `write()` call (including all Write Gate steps), the operation MUST be atomic: either the KO is persisted with its `committed_at` timestamp and events emitted, or nothing changes.

`[R80]` Within a single Agent Session (§14.5), an agent MUST observe its own writes: a `read()` or `query()` immediately following a `write()` in the same session MUST return the written KO.

`[R81]` Within a single Brain, OBA provides **write serialization**: every committed write MUST be visible to all subsequent Write Gate operations before those Write Gates reach Step 2 (Deduplication). Read operations (`read()`, `query()`, `search()`, `traverse()`, `history()`, `subgraph()`) MAY be eventually consistent with a maximum lag declared in the Brain's `_governance/oba-manifest.md`. The maximum read lag MUST NOT exceed 30 seconds.

`[R82]` The Write Gate's deduplication and conflict detection steps (§7.2–§7.3) operate under the write serialization guarantee of R81. When two agents concurrently write conflicting Claims, the second Write Gate to reach Step 2 MUST observe the first write and route to the DISPUTED path.

---

## §7 Write Gate Protocol

The Write Gate is the mandatory 7-step protocol that every call to `write()` or `bulk_write()` MUST execute before persisting a Knowledge Object. No KO may enter the Knowledge Store except through the Write Gate.

`[R83]` The Write Gate MUST be executed in the order specified in §7.1–§7.7. Steps MUST NOT be reordered or omitted.

`[R84]` The Write Gate MUST complete within an implementation-defined timeout. If the timeout is exceeded, the write MUST be rejected with a `WriteGateTimeout` error and no KO MUST be persisted.

---

### §7.1 Step 1 — Intent Classification

**Input:** The proposed KO and CallerContext.

**Process:** Determine the intended action: Create a new KO, or Update/Supersede an existing KO.

**Output:** `intent: create | update_existing | no_action`

`[R85]` If a `ko_id` is supplied and matches an existing KO, intent MUST be `update_existing`. If no `ko_id` is supplied, intent MUST be `create`.

---

### §7.2 Step 2 — Deduplication Search

**Input:** The proposed KO.

**Process:** Search for existing KOs that may represent the same knowledge:
1. Exact match: search by entity slug and `ko_type`.
2. Alias match: if `entity_type` is `OBA:Person` or similar, check `aliases` and `primary_identifier`.
3. Semantic match (Level 2+): vector similarity search for Claims on the same subject.
4. Glossary match: consult the Domain Glossary for registered aliases and rejected synonyms.

**Output:** A list of candidate existing KOs `[KnowledgeObject]`.

`[R86]` The Write Gate MUST consult the Domain Glossary (§12.1) during deduplication. A proposed Claim whose `subject_entity` matches an alias of an existing entity MUST be treated as a duplicate candidate.

`[R87]` At Level 1 implementations, deduplication MUST use at minimum: exact entity slug matching and `primary_identifier` matching. Semantic matching is REQUIRED at Level 2+.

---

### §7.3 Step 3 — Conflict Detection

**Input:** The proposed KO and the candidate KO list from Step 2.

**Process:** For each candidate with matching `subject_entity` and `predicate`:
- If candidate's `object` equals proposed `object` within tolerance: same claim → route to UPDATE.
- If candidate's `object` contradicts proposed `object`: DISPUTED condition.
- If candidate covers a different time period: distinct claims → proceed as CREATE.

**Output:** `conflict_type: none | same_claim | contradiction | different_period`

`[R88]` A DISPUTED condition MUST NOT cause the Write Gate to reject the write. Instead, the new Claim is written and the existing Claim's `status` is transitioned to `disputed`, with a dispute record committed alongside.

---

### §7.4 Step 4 — Action Classification

Based on Steps 1–3, the Write Gate classifies the action:

| Condition | Action |
|-----------|--------|
| New entity, no duplicates | CREATE new KO |
| Same entity + same period + compatible claims | UPDATE existing KO |
| Same entity + new time period | CREATE new KO + SUPERSEDE old |
| Same entity + contradiction | CREATE new KO + flag old as DISPUTED |
| Update to existing ko_id | UPDATE existing KO |
| Same entity + same period + same claim object + same confidence | No action — `no_action` |

When intent is `no_action`, the Write Gate MUST return a WriteResult with `action: no_action` and `ko_id` set to the existing KO's identifier. No write is performed and no event is emitted.

`[R89]` The action classification MUST be deterministic given the same inputs. Two implementations MUST classify the same proposed KO with the same action when the Brain state is identical.

---

### §7.5 Step 5 — Schema Validation

**Process:** Validate the proposed KO against the Universal KO Schema (§1.2) and its type-specific schema (§1.3–§1.8):
- All required fields are present and non-null.
- All field types are correct.
- All IdentityRefs and DomainRefs resolve to registered entities.
- `confidence` is within [0.0, 1.0].
- `valid_from` ≤ `valid_to` (when both are present).
- Subtype-specific constraints (§1.8) are satisfied.
- R15 compliance: Claim confidence is consistent with `provenance.level` (L1: ≥ 0.80; L2: ≥ 0.60; L4: ≤ 0.65).
- R22 compliance: Inference confidence follows the product formula (deductive) or declared ceiling (inductive).
- Predicate registration: for Claim KOs, `predicate` MUST match a registered Domain Glossary term.

`[R90]` A Write Gate MUST reject a KO that fails schema validation with a `SchemaValidationError` that names every failing constraint. Partial acceptance is not permitted.

`[R91]` The `authoritative_role` field MUST reference a role present in the Authority Registry. A KO with an unregistered `authoritative_role` MUST be rejected.

---

### §7.6 Step 6 — Relationship Validation

**Process:**
1. Every KoId in `related[].target` MUST resolve to an existing KO.
2. Every relationship type in `related[].type` MUST be in the Core Relationship Vocabulary or a registered extension.
3. For Inference KOs: every KoId in `premises` MUST reference an ACTIVE KO.
4. Circular relationship detection: no KO MAY reference itself (directly or transitively through `related`).

`[R92]` The Write Gate MUST reject a KO if any item in `related` references a KoId that does not exist in the Brain.

`[R93]` The Write Gate MUST reject an Inference KO if any `premises` entry references a KO whose `status` is not `active`.

`[R94]` The Write Gate MUST detect and reject circular inference chains (A derives from B, B derives from A).

---

### §7.7 Step 7 — Write + Commit

**Process:**
1. Set `committed_at` to the current timestamp (system clock; implementation MUST use a monotonically increasing clock).
2. Assign `ko_id` if creating a new KO (format per §1.2).
3. Set `status: draft` on new KOs.
4. Persist the KO in the Knowledge Store.
5. Emit the appropriate `KnowledgeEvent` (§9.1).

`[R95]` Step 7 MUST be atomic: the KO persistence and event emission MUST either both succeed or both fail. A persisted KO without a corresponding event is a conformance error.

---

### §7.8 Write Gate Failure Semantics

When any step rejects the write, the Write Gate MUST return a `WriteGateRejection` containing:
- `step`: the step number (1–7) that rejected the write
- `reason`: a human-readable explanation
- `suggestions`: an optional list of actionable corrections the caller MAY take

`[R96]` A `WriteGateRejection` MUST NOT result in any partial state change to the Knowledge Store.

---

### §7.9 Write Gate Concurrency

`[R97]` Within the write serialization guarantee established by R81, when two Write Gate executions attempt to write conflicting Claims (same `subject_entity` + `predicate`), the implementation MUST ensure exactly one of the following outcomes:
1. One write succeeds and the other is rejected with a `ConflictDetected` error (optimistic locking).
2. Both writes succeed, and Step 3 of the second Write Gate correctly detects the first write and routes to the DISPUTED path.

A silent loss of either write is not permitted. Write implementations MAY use locking, optimistic concurrency control, or any other mechanism that satisfies R81's write serialization constraint.

---

## §8 Knowledge Lifecycle

### §8.1 Lifecycle States

Every KO progresses through the following states:

| State | Meaning |
|-------|---------|
| `draft` | Written but not yet validated or activated. Cannot be returned as a definitive source of truth. |
| `active` | The current authoritative record for this entity+predicate+domain+period combination. |
| `superseded` | Has been replaced by a newer KO. Preserved for historical queries. Not returned by default. |
| `disputed` | The authoritative status of this claim is under review by the Domain Steward. |
| `archived` | Removed from active use. Preserved permanently. Not returned by default. |

`[R98]` For any combination of (`subject_entity`, `predicate`, `domain`, time period), there MUST be at most one KO in `active` status. Additional Claims on the same combination MUST trigger the SUPERSEDED or DISPUTED path.

`[R99]` The `archived` state is terminal. An archived KO MUST NOT be transitioned to any other state except by the Principal, with documented rationale committed to the Brain.

### §8.2 Lifecycle Transitions

```
                    Write Gate
                         │
                         ▼
              ┌──────── DRAFT ────────────────────┐
              │                                    │
              │ (confidence ≥ 0.75 OR Steward      │ (never activated)
              │  approves)                         │
              ▼                                    ▼
           ACTIVE ──── (superseding write) ──► SUPERSEDED ──► ARCHIVED
              │                                                   ▲
              │ (contradiction detected)                          │
              ▼                                                   │
          DISPUTED ──── (Steward resolves) ──► ACTIVE            │
                                          └──► SUPERSEDED ───────┘
```

### §8.3 Transition Authorities

| Transition | Authorized actors |
|-----------|------------------|
| → `draft` | Any authenticated caller with write access to the KO's domain |
| `draft` → `active` | The writing agent (if `confidence` ≥ 0.75) OR the Domain Steward |
| `active` → `superseded` | The Write Gate (when a superseding write is committed) |
| `active` → `disputed` | Any authenticated caller with read access to the domain |
| `disputed` → `active` | The Domain Steward or Principal |
| `disputed` → `superseded` | The Domain Steward or Principal (dispute resolved in favor of another claim) |
| `active` / `superseded` → `archived` | The Domain Steward only |
| `archived` → `active` | The Principal only, with committed rationale |

`[R100]` Transition authorities are enforced by the Write Gate. An unauthorized transition attempt MUST be rejected with an `AuthorizationError` naming the required authority.

---

## §9 Knowledge Event Model

### §9.1 Core Knowledge Events

Every significant Brain state change MUST emit a Knowledge Event through the `event_stream()`. The following 12 events constitute the Core Event Model.

| Event | Trigger | Required Payload Fields |
|-------|---------|------------------------|
| `KOCreated` | New KO committed (status: draft or active) | `ko_id`, `ko_type`, `domain`, `created_by`, `committed_at` |
| `KOUpdated` | KO content modified | `ko_id`, `fields_changed: [string]`, `updated_by`, `committed_at` |
| `KOActivated` | KO status → active | `ko_id`, `activated_by`, `confidence` |
| `KOSuperseded` | KO status → superseded | `ko_id`, `superseded_by: KoId`, `committed_at` |
| `KODisputed` | KO status → disputed | `ko_id`, `dispute_note: string`, `raised_by`, `domain_steward: IdentityRef` |
| `KOArchived` | KO status → archived | `ko_id`, `archived_by`, `reason: string` |
| `TTLExceeded` | `valid_to` < current date | `ko_id`, `owner`, `days_overdue: integer` |
| `DisputeResolved` | disputed → active or superseded | `ko_id`, `resolution: string`, `resolved_by`, `outcome: active | superseded` |
| `HealthThresholdBreached` | Any health metric below alert threshold | `metric: string`, `value: float`, `threshold: float`, `domain: DomainRef | null` |
| `OwnershipOrphaned` | KO owner leaves organization | `ko_id`, `previous_owner: IdentityRef` |
| `SessionStarted` | Agent Session begins | `session_id`, `agent_id`, `started_at` |
| `SessionEnded` | Agent Session ends | `session_id`, `agent_id`, `ended_at`, `kos_read: integer`, `kos_written: integer`, `outcome: SessionOutcome` |
| `KnowledgeGapSuggested` | Write Gate rejects Inference KO with confidence < 0.40 | `agent_id`, `subject_entity: KoId`, `predicate: string`, `rejected_premises: [KoId]` |

`[R101]` The Knowledge Store MUST emit the appropriate core event for every state change listed in this table. Failure to emit an event is a conformance error.

`[R102]` Events MUST be emitted in the order in which the triggering operations were committed. Two events triggered by the same write operation MUST share the same `committed_at` timestamp.

### §9.2 Event Subscription Protocol

`[R103]` Subscribers MUST register subscriptions via the `event_stream()` operation. Direct polling of the Knowledge Store for state changes is discouraged (SHOULD NOT).

`[R104]` Subscription registrations MUST include at minimum: the subscriber's `CallerContext` and an `EventFilter`. An empty `EventFilter` subscribes to all events accessible to the subscriber's clearance and domain access.

`[R105]` The implementation MUST maintain event delivery for at least 24 hours for all active subscribers. Events delivered but not acknowledged within the implementation's acknowledgment window MUST be redelivered.

---

## §10 Confidence and Trust Model

### §10.1 Confidence

Confidence is the write-time epistemic certainty score (0.0–1.0) assigned to a Claim or Inference KO. It quantifies how certain the author is that the claim accurately represents organizational reality, based on how the knowledge was obtained.

**Default confidence assignment by provenance level:**

| Provenance Level | Source Type | Default Range | Notes |
|-----------------|-------------|--------------|-------|
| L1 — Direct Observation | system_trace, artifact | 0.90–0.95 | Maximum observable certainty |
| L2 — Human Report | expert_testimony | 0.80–0.85 | Domain authority |
| L2 — Human Report | peer_testimony | 0.70–0.80 | Domain participant |
| L2 — Human Report | secondary_report | 0.60–0.70 | Summary of another source |
| L3 — Inference (deductive) | (computed) | product(premises) | See §1.7 |
| L3 — Inference (inductive) | (agent-declared) | ≤ min(premises) + 0.15 | See §1.7 |
| L4 — Assumption | assumption | 0.40–0.65 | No direct evidence |

`[R106]` Confidence MUST be assigned by the author at write time, consistent with the default ranges for the declared `provenance.level`. An implementation MAY enforce these ranges via the Write Gate's schema validation step.

`[R107]` Confidence MUST NOT exceed 1.0 or be set below 0.0. Values outside this range MUST be rejected by the Write Gate.

### §10.2 Trust Computation

Trust is a retrieval-time composite score computed by the Intelligence Layer for each KO returned in a query or search result. Trust is NOT stored on the KO.

**For Claim and Inference KOs:**
```
trust(ko, context) = authority(ko.authoritative_role)  × 0.30 +
                     evidence_quality(ko.provenance)   × 0.35 +
                     freshness(ko, context.query_date) × 0.20 +
                     consistency(ko, context)          × 0.15
```

**For Entity, Relationship, and Evidence KOs:**
```
trust(ko, context) = authority(ko.authoritative_role)  × 0.45 +
                     freshness(ko, context.query_date) × 0.30 +
                     consistency(ko, context)          × 0.25
```

Where:
- `authority()` maps the `authoritative_role`'s authority level to [0.0, 1.0]: level 1 → 1.0; level 5 → 0.2
- `evidence_quality()` is the mean of the default weights of all referenced Evidence KOs (§1.6)
- `freshness()` is `max(0, 1.0 - elapsed_time / expected_validity_window)`
- `consistency()` is 1.0 if no active CONTRADICTS relationships exist; decremented by 0.2 per active contradiction

The split formula maintains the relative weighting of the remaining components and ensures trust is defined for all KO types.

`[R108]` Implementations MUST compute trust at retrieval time. Trust MUST NOT be pre-computed and stored on the KO.

`[R109]` Implementations MAY allow organizations to configure trust weights. Any weight configuration MUST sum to 1.0.

### §10.3 Retrieval Scoring

```
retrieval_score(ko, query, context) =
  relevance(ko, query)  × 0.60 +
  trust(ko, context)    × 0.40
```

`[R110]` The `search()` operation MUST rank results by `retrieval_score`, not by `confidence` alone.

`[R111]` An implementation MUST NOT return a KO with `trust(ko, context) < 0.10` unless no other results are available and the caller has explicitly requested low-trust results via `SearchOptions`.

---

# PART IV — GOVERNANCE

---

## §11 Authority and Ownership

### §11.1 Identity Dimensions

Every KO carries three distinct identity dimensions that MUST NOT be conflated:

| Dimension | Field | Meaning | Mutability |
|-----------|-------|---------|-----------|
| Authorship | `created_by` | Who created this KO | Immutable |
| Ownership | `owner` | Who is currently responsible for its accuracy | Mutable |
| Authority | `authoritative_role` | Which organizational role confers binding claim authority | Governed-mutable |

`[R112]` `created_by` MUST be immutable after commitment. Write Gate MUST reject any update that modifies `created_by`.

`[R113]` `owner` MAY be updated by the current owner, the Domain Steward, or the Global Brain Steward. All other callers MUST be rejected.

`[R114]` `authoritative_role` MAY be updated only by the Domain Steward or Principal for the KO's domain.

### §11.2 Authority Registry

The Authority Registry is a governed document declaring which roles have authority over which knowledge domains.

**Authority Registry entry schema:**

```yaml
authority_entry:
  role:          string      # Role identifier
  domains:       [DomainRef] # Domains this role has authority over; "*" = all
  authority_level: integer   # 1 (highest) to 5 (lowest)
  delegated_from: RoleRef | null  # null = direct authority
```

**Authority Levels:**

| Level | Name | Meaning |
|-------|------|---------|
| 1 | Principal | Unconditional authority over all domains |
| 2 | Domain Authority | Binding authority over named domains |
| 3 | Team Lead | Authority within team scope |
| 4 | Contributor | Can assert but not bind |
| 5 | Agent | Lowest — agents summarize; humans bind |

`[R115]` Every OBA Brain MUST maintain an Authority Registry in `_governance/authority-registry.md` (or equivalent location for non-Level-1 adapters). The registry MUST be a governed KO subject to the Write Gate.

`[R115a]` The Authority Registry (`_governance/authority-registry.md` or equivalent) MUST be assigned `classification: restricted`. Write access to the Authority Registry is reserved exclusively for callers with `authoritative_role` in the Principal or Global Brain Steward tier (authority_level ≤ 1). The Write Gate MUST reject any write to the Authority Registry from a caller whose `authoritative_role` has authority_level > 1. No agent MAY write to the Authority Registry regardless of its declared `write_domains`.

`[R116]` The `authoritative_role` on every KO MUST reference a role present in the Authority Registry.

`[R117]` When two Claims conflict and the conflict is not resolved by the Dispute Protocol (§12.3), the higher-authority-level Claim MUST be promoted to ACTIVE and the lower-authority Claim MUST be SUPERSEDED. If authority levels are equal, `confidence` is the tiebreaker. If both authority and confidence are equal, `committed_at` (the more recent) wins.

### §11.3 Source of Truth Rules

`[R118]` **One active claim per (subject_entity, predicate, domain, time_period).** For any combination of these four dimensions, at most one KO MAY be in `active` status.

`[R119]` **No silent overrides.** Every resolution of a conflict between two Claims MUST produce a `status` change on the losing Claim (`superseded` or `archived`) and a committed resolution record. Silent replacement is not permitted.

`[R120]` **Dispute priority over automatic resolution.** When a Domain Steward has an open dispute on a Claim, automatic authority-level resolution MUST be deferred until the Steward resolves or escalates the dispute.

### §11.4 Right to Erasure

`[R121]` An OBA Brain that stores information about identifiable natural persons (`contains_pii: true`, as declared by any active Compliance Plugin) MUST implement the Erasure Protocol defined in this section.

**Erasure Protocol:**

An erasure request for KO `X` is processed as follows:

1. Verify the requester's legal standing to request erasure (implementation-defined; MUST be documented in `_governance/erasure-policy.md`).
2. If `X.status != archived`, transition `X.status → archived` via the normal lifecycle protocol.
3. Replace the body of `X` with an erasure tombstone (all fields except `ko_id`, `ko_type`, `status`, `committed_at`, and `authoritative_role` are replaced with `[ERASED]`). For Evidence KOs, the erasure scope is limited to the PII-bearing fields as defined in R18a; `evidence_type` and `default_weight` are preserved.
4. Commit the tombstone as an update to the KO via the Write Gate.
5. Emit a `KOErased` event (an implementation-specific extension of `KOArchived`) with: `ko_id`, `erased_by`, `erasure_basis`, `erased_at`.
6. Record an `ErasureRecord` KO (a Decision Claim) capturing: the erasure request basis, the requestor identity, the date, and the responsible data controller.

`[R122]` The Erasure Protocol MUST archive the KO and replace its content with a tombstone. Physical deletion of underlying storage records (e.g., git history rewriting) is outside the OBA specification and is the responsibility of the implementation's backup and export tooling.

`[R123]` The fact that an erasure occurred (the tombstone `ko_id` and the `KOErased` event) MUST be preserved. The content that was erased MUST NOT be preserved in any queryable form.

`[R124]` Any Inference KO or Claim KO whose `provenance.evidence_refs` or `provenance.derived_from` references an erased KO MUST be flagged for Domain Steward review via a `TTLExceeded` event on those dependent KOs.

---

## §12 Domain Stewardship

### §12.1 Stewardship Hierarchy

```
Principal
  └── Global Brain Steward
        └── Domain Steward (one per registered domain)
```

**Stewardship roles:**

| Role | Responsibilities |
|------|----------------|
| Principal | Strategic governance; ultimate authority; last escalation point |
| Global Brain Steward | Cross-domain conflict resolution; governance cycle coordination; metrics review |
| Domain Steward | Domain health metrics (weekly); dispute resolution (within 48 hours); archival of stale KOs; approval of domain ontology extensions |

`[R125]` Every registered domain MUST have a named Domain Steward. A domain without a named steward MUST emit a `HealthThresholdBreached` event.

`[R126]` The stewardship hierarchy MUST be recorded in `_governance/stewards.md` as a governed document.

`[R127]` When a Domain Steward departs the organization (detected by `OwnershipOrphaned` event for their stewardship record), the Global Brain Steward MUST designate a replacement within 7 days. Until a replacement is named, the Global Brain Steward assumes the departed steward's responsibilities.

### §12.2 Domain Glossary

Every domain MUST maintain a Domain Glossary — the canonical vocabulary of terms used within that domain.

**Glossary entry schema:**

```yaml
glossary_entry:
  term:             string          # Canonical form
  definition:       string          # Precise definition
  canonical_ko_type: KoType | null  # Which KO type this term maps to
  aliases_accepted: [string]        # Alternative spellings that are treated as this term
  aliases_rejected: [string]        # Terms that MUST NOT be used (Write Gate deduplication check)
  authority_source: RoleRef
```

`[R128]` The Write Gate MUST consult the Domain Glossary for every `create` action during deduplication. A proposed entity whose `canonical_name` or `primary_identifier` matches an `aliases_rejected` entry MUST be rejected with a `WriteGateRejection` naming the canonical term.

### §12.3 Dispute Resolution Protocol

A DISPUTED KO enters the Dispute Resolution Protocol.

**Steps:**

1. **Notification** — The Domain Steward is notified via a `KODisputed` event within the event_stream. Notification MUST occur within 1 hour of the dispute being raised.

2. **Evidence Collection (0–24 hours)** — The Steward reviews: (a) both Claims' provenance blocks; (b) the confidence scores; (c) the authority levels of both `authoritative_role` values; (d) any supporting Evidence KOs referenced.

3. **Resolution Decision (24–48 hours)** — The Steward resolves by one of:
   - **Promote A, Supersede B**: if Claim A is more authoritative or better evidenced.
   - **Promote B, Supersede A**: converse.
   - **Escalate to Global Steward**: if the dispute crosses domain boundaries or exceeds Steward authority.
   - **Escalate to Principal**: if the dispute involves contradicting claims from Level 1 or Level 2 authority roles.

4. **Resolution Record** — The resolving party MUST commit a Decision Claim KO (`claim_subtype: decision`) recording: which claims were compared, the evidence evaluated, the precedence rule applied, the outcome, and the resolution confidence.

`[R129]` A Domain Steward MUST resolve or escalate a DISPUTED KO within 48 hours of the `KODisputed` event. A dispute older than 48 hours without resolution MUST trigger a `HealthThresholdBreached` event.

`[R130]` Every dispute resolution MUST produce a committed Decision Claim KO. An unrecorded dispute resolution is a governance defect.

---

## §13 Security and Classification

### §13.1 Classification Model

| Level | Read access | Write access | Default for |
|-------|-------------|-------------|------------|
| `public` | Any caller, including unauthenticated | Authenticated callers with domain write access | External-facing commitments |
| `internal` | Any authenticated member | Authorized agents and humans | All organizational knowledge |
| `confidential` | Named roles or teams | Named humans and authorized agents | Financial, competitive, sensitive HR |
| `restricted` | Named individuals only | Named humans only; no agents | Board, M&A, compensation |

`[R131]` The default `classification` for a KO created without an explicit `classification` field MUST be `internal`.

`[R132]` An agent's `clearance` level (Agent Specification §14.1) MUST be the highest classification level the agent MAY read. Agents MUST NOT write KOs with a `classification` exceeding their `clearance`.

`[R133]` Field-level classification overrides are permitted in schema extensions: a field within an `internal` KO may be declared `restricted` if the extension schema specifies it. The implementation MUST enforce field-level classification at the `read()` response layer.

### §13.2 Audit Trail

`[R134]` Every write operation MUST produce an immutable audit record containing: `ko_id`, `action`, `committed_at`, `committed_by`, the full KO content before and after the change. This record MUST be non-repudiable.

`[R135]` The audit trail MUST be stored in append-only, tamper-evident storage. In Level 1 implementations, the git commit log satisfies this requirement.

`[R136]` The audit trail for any KO MUST be accessible via the `history()` operation to callers with sufficient clearance for that KO.

---

## §14 Agent Model

### §14.1 Agent Specification

Every Agent operating in an OBA Brain MUST have a registered Agent Specification.

**Agent Specification schema:**

```yaml
agent_spec:
  oba_version:    string
  agent_id:       string               # Unique, kebab-case. Immutable.
  agent_type:     AgentType            # stream-aligned | platform | enabling | specialist
  version:        SemVer               # MAJOR.MINOR.PATCH
  status:         AgentStatus          # proposed | piloting | active | deprecated | retired
  owner:          IdentityRef          # The human accountable for this agent
  created_date:   ISO-8601 date

  identity:
    name:          string
    description:   string              # ≤ 2 sentences
    principal:     IdentityRef         # Who this agent primarily serves

  domain:
    reads:         [KoTypeDomainPair]  # e.g., "claim/engineering"
    writes:        [KoTypeDomainPair]
    executes:      [ToolId]
    decides:       []                  # MUST always be empty. Agents do not decide.

  clearance:       Classification      # Maximum classification this agent may access

  capabilities:
    required:      [CapabilityId]
    optional:      [CapabilityId]

  soul_file:       FilePath
  soul_max_characters: integer         # MUST NOT exceed 6000 Unicode code points (see R146)

  retirement_triggers:
    - string                           # At least one MUST be declared

  success_metric:
    definition:  string
    target:      string
```

`[R137]` The `decides` field of every Agent Specification MUST be an empty list. An agent specification declaring decision authority MUST be rejected by the Brain's governance tooling.

`[R138]` An Agent Specification MUST declare at least one retirement trigger.

`[R139]` An Agent MUST be in `active` status before it is permitted to invoke KSPort operations. Calls from agents in `proposed`, `piloting`, `deprecated`, or `retired` status MUST be rejected unless the Brain administrator has explicitly granted temporary access for piloting purposes.

`[R140]` An agent's SOUL.md MUST NOT exceed 6000 Unicode code points (see R146).

---

### §14.2 Capability Registry

| Capability | Description | Required KSPort operations |
|-----------|-------------|---------------------------|
| `CanReadBrain` | Read KOs from the Brain | `read()` |
| `CanWriteBrain` | Write KOs via the Write Gate | `write()` |
| `CanSearch` | Search the Brain | `search()` |
| `CanTraverseGraph` | Follow typed relationship edges | `traverse()` |
| `CanAssembleSubgraph` | Retrieve knowledge neighborhoods | `subgraph()` |
| `CanBulkWrite` | Bulk-write KOs (seeding, migration) | `bulk_write()` |
| `CanSendNotification` | Send notifications to humans | (external) |
| `CanRequestHandoff` | Create Task Claims for other agents | `write()` (Task Claim) |
| `CanComputeHealth` | Compute Brain health metrics | `query()` |
| `CanResolveDispute` | Transition disputed KOs (requires Domain Steward clearance) | `write()` |
| `CanAccessExternal` | Read from external data sources | (external adapters) |

`[R141]` An agent MUST declare every capability it exercises in its `capabilities.required` or `capabilities.optional` list. Exercising an undeclared capability MUST be rejected by the KSPort.

`[R142]` `CanResolveDispute` MUST NOT be granted to an agent whose clearance is below the `classification` of the disputed KO.

`[R143]` `CanBulkWrite` MUST be explicitly declared. Agents without this capability MUST NOT invoke `bulk_write()`.

---

### §14.3 Agent Lifecycle

```
PROPOSED → PILOTING → ACTIVE → DEPRECATED → RETIRED
```

| State | Entry criteria | Maximum duration |
|-------|---------------|-----------------|
| `proposed` | Agent Specification committed | Until Principal approval |
| `piloting` | Principal approval; evaluation criteria declared | 30–90 days |
| `active` | All piloting evaluation criteria met | Indefinite |
| `deprecated` | Retirement trigger satisfied; replacement identified | 30 days |
| `retired` | Deprecation window elapsed or replacement active | Terminal |

**Piloting evaluation criteria (minimum):**

`[R144]` An agent may not transition from `piloting` to `active` unless all four of the following are satisfied:
1. Write velocity changed in the expected direction.
2. Schema compliance of agent-authored KOs ≥ 98%.
3. Disputes caused by this agent < 2 per month during the pilot period.
4. The agent's owner has reviewed and approved the pilot report.

`[R145]` An agent in `retired` status MUST have its Agent Specification archived in the Brain. The specification MUST NOT be deleted.

---

### §14.4 SOUL.md Contract

Every `active` agent MUST have a SOUL.md file that defines its identity, operating principles, and behavioral constraints. SOUL.md is the agent's always-present identity context.

`[R146]` SOUL.md MUST NOT exceed 6000 Unicode code points. An implementation MAY additionally enforce a token limit relative to its underlying model's tokenizer. The character limit is the normative constraint for conformance testing. The 6000-character limit corresponds to approximately 1500–2000 tokens across most LLM tokenizers for English prose.

`[R147]` SOUL.md MUST declare:
1. The agent's domain (what it reads and writes)
2. What the agent CANNOT do (negative constraints are mandatory)
3. That the agent MUST route all writes through the Write Gate
4. The agent's principal

`[R148]` Changes to SOUL.md MUST be approved by the Domain Steward. An unapproved SOUL.md change MUST be rejected by the Write Gate on the agent's next write operation.

`[R149]` The version of SOUL.md MUST match the agent specification's `version` field. A version mismatch MUST trigger a `HealthThresholdBreached` event.

---

### §14.5 Agent Session

An Agent Session is the bounded record of a single agent invocation from start to finish. Sessions provide the session-level audit trail required for AI governance and regulatory compliance.

**Session record schema:**

```yaml
agent_session:
  session_id:       string               # Generated by the Brain on session start
  agent_id:         IdentityRef
  started_at:       ISO-8601 datetime    # When the agent's first KSPort call was received
  ended_at:         ISO-8601 datetime | null  # null until session ends
  kos_read:         [KoId]              # All KOs read during this session
  kos_written:      [KoId]              # All KOs written during this session
  task_description: string | null       # Optional: the task this session was invoked to perform
  context_summary:  string | null       # Optional: agent-provided summary of reasoning applied
  outcome:          SessionOutcome      # one of: completed | failed | abandoned
```

`[R150]` The Brain MUST automatically create a Session record when an authenticated agent's CallerContext is established for the first time in a call sequence.

`[R151]` Session records MUST be stored in append-only, tamper-evident storage. Session records MUST NOT be modifiable after the session ends.

`[R152]` Session records MUST be retained for a minimum of 90 days. Implementations MAY retain them for longer periods.

`[R153]` Session records MUST be accessible to: the agent's owner, the Domain Steward for any domain the agent wrote to during the session, and the Global Brain Steward. They MUST NOT be accessible to other agents.

`[R154]` A `SessionStarted` event MUST be emitted when a session begins. A `SessionEnded` event MUST be emitted when a session ends or when no KSPort call is received from the agent for a configured inactivity timeout (default: 30 minutes).

---

## §15 Brain Health and Quality

### §15.1 Knowledge Quality Framework

OBA defines six canonical quality dimensions. Every Brain MUST track at least the Core Health Metrics (§15.2), which are mapped to these dimensions.

| Dimension | Definition |
|-----------|-----------|
| **Completeness** | Required fields present and non-null across all active KOs |
| **Accuracy** | Confidence-weighted measure of how well Claims reflect organizational reality |
| **Consistency** | Absence of active CONTRADICTS relationships within a domain |
| **Timeliness** | Proportion of KOs within their TTL window (Freshness Score) |
| **Uniqueness** | Absence of duplicate active Claims on the same entity+predicate |
| **Lineage Coverage** | Proportion of active Claims with a complete provenance block |

### §15.2 Core Health Metrics

The following eight metrics MUST be computed and reported by every OBA implementation on at least a weekly cadence. They are mapped to the Quality Framework above.

| Metric | Formula | Quality Dimension | Healthy | Alert |
|--------|---------|------------------|---------|-------|
| Freshness Score | % of Tier 1–2 KOs updated within their TTL | Timeliness | > 85% | < 70% |
| Schema Compliance | % of active KOs with all required fields valid | Completeness | > 98% | < 95% |
| Orphan Rate | % of active KOs with zero typed relationships | Consistency | < 15% | > 25% |
| Dispute Age | Max age (days) of any open DISPUTED KO | Accuracy | < 7 days | > 14 days |
| Write Velocity | KOs written per week, normalized to baseline | Timeliness | Baseline ±100% | Baseline ×3 or ×0.1 |
| Supersession Integrity | % of SUPERSEDED KOs with a valid `SUPERSEDES` relationship to their replacement | Lineage Coverage | > 99% | < 97% |
| Coverage Gap Count | Count of active KnowledgeGap Claims | Completeness | < 10 | > 25 |
| Orphaned Ownership | Count of KOs whose `owner` is not a registered, active Person | Completeness | 0 | > 0 |

`[R155]` Every OBA implementation MUST compute all eight Core Health Metrics at least weekly and commit the results to the Brain's health log. The health log location MUST be declared in the Brain's `_governance/oba-manifest.md` under the key `health_log_path`. If `health_log_path` is absent in the manifest, the default location is `_governance/health-log.md`. A conformance test MUST retrieve the `health_log_path` from the manifest and verify the health log's existence and content format at that location.

`[R156]` When any Core Health Metric enters the alert threshold, the implementation MUST emit a `HealthThresholdBreached` event within 1 hour of the threshold breach being detected.

`[R157]` Health metrics MUST be computed per-domain in addition to Brain-wide. A domain-level breach MUST be notified to the affected Domain Steward.

---

# APPENDIX A — Complete Universal KO Schema (Normative)

The following YAML schema is the complete, normative definition of the Universal KO fields. Type-specific fields (§1.3–§1.8) are additive; they do not override or remove any field defined here.

```yaml
# Universal KO Schema — OBA v1.0
# All fields not marked optional are required

oba_version:      "1.0"             # string, required
ko_type:          entity            # KoType, required; one of: entity|claim|relationship|evidence|inference
ko_id:            ""                # KoId, system-assigned, immutable
created_by:       ""                # IdentityRef, required, immutable
created_at:       ""                # ISO-8601 datetime, required, immutable
committed_at:     ""                # ISO-8601 datetime, system-set, immutable
owner:            ""                # IdentityRef, required
authoritative_role: ""              # RoleRef, required; MUST exist in Authority Registry
status:           draft             # KoStatus, system-managed; initial value: draft
tier:             1                 # integer 0–4, required
memory_type:      semantic          # MemoryType, required; one of: semantic|episodic|procedural
classification:   internal          # Classification, required; default: internal
domain:           ""                # DomainRef, required
confidence:       0.80              # float [0.0, 1.0], required
valid_from:       ""                # ISO-8601 date, required
valid_to:         null              # ISO-8601 date | null; null = currently valid
ttl:              P90D              # Duration | "permanent", required
tags:             []                # [string], optional
related:          []                # [RelationReference], optional
```

---

# APPENDIX B — QueryFilter Grammar (Normative)

```
QueryFilter  ::= Condition
               | { "and": [QueryFilter+] }
               | { "or":  [QueryFilter+] }
               | { "not": QueryFilter }

Condition    ::= { "field": FieldPath, "op": Operator, "value": FilterValue }

FieldPath    ::= "ko_type" | "ko_id" | "created_by" | "committed_at" | "owner"
               | "authoritative_role" | "status" | "tier" | "memory_type"
               | "classification" | "domain" | "confidence" | "valid_from"
               | "valid_to" | "ttl" | "tags" | "entity_type"
               | "claim_subtype" | "relationship_type"
               | "provenance.level" | "provenance.source_type"
               | "properties." FieldName

Operator     ::= "eq"          # equal
               | "neq"         # not equal
               | "lt"          # less than (numeric and date)
               | "lte"         # less than or equal
               | "gt"          # greater than
               | "gte"         # greater than or equal
               | "in"          # value in list
               | "not_in"      # value not in list
               | "contains"    # string contains substring; list contains element
               | "starts_with" # string prefix match
               | "is_null"     # field is null (value ignored)
               | "is_not_null" # field is not null (value ignored)
               | "range"       # value in { from, to } inclusive

FilterValue  ::= string | integer | float | boolean | null
               | [FilterValue]
               | { "from": FilterValue, "to": FilterValue }
```

---

# APPENDIX C — Normative Requirements Index

All `[Rn]` requirements in this document are listed below, organized by section. The **Level** column indicates the minimum conformance level at which the requirement applies: **C** = Core (Level 1), **P** = Protocol (Level 2), **G** = Governance (Level 3).

| Req | Section | Summary | Level |
|-----|---------|---------|-------|
| R1 | §1.1 | Every KO MUST declare exactly one `ko_type` | C |
| R2 | §1.1 | Every KO MUST conform to the Universal KO Schema | C |
| R3 | §1.1 | The 5 KO types are closed; no additional types | C |
| R4 | §1.2 | `committed_at` MUST be assigned by Write Gate only | C |
| R5 | §1.2 | `ko_id` assigned by Write Gate; updates preserve original | C |
| R6 | §1.2 | `created_by` and `created_at` are immutable | C |
| R7 | §1.2 | `memory_type` is immutable after creation | C |
| R8 | §1.3 | Entity KO MUST declare `entity_type` | C |
| R9 | §1.3 | Two ACTIVE Entity KOs SHOULD NOT share `primary_identifier` | C |
| R10 | §1.3 | Entity KOs MUST NOT carry a `provenance` block | C |
| R11 | §1.4 | `subject_entity` MUST reference an entity KO | C |
| R12 | §1.4 | L3 provenance requires `derived_from` | C |
| R13 | §1.4 | `evidence_refs` MUST reference Evidence KOs | C |
| R14 | §1.4 | `object: null` requires `claim_subtype: knowledge_gap` | C |
| R15 | §1.4 | Confidence MUST be consistent with provenance level | C |
| R16 | §1.5 | Relationship KO MUST NOT self-reference | C |
| R17 | §1.5 | Standalone Relationship KO only when relationship has properties | C |
| R18 | §1.6 | Evidence KOs are immutable after commitment | C |
| R18a | §1.6 | Immutability suspended for PII Evidence KOs under valid erasure | C |
| R19 | §1.6 | Evidence KO preserves observation at capture time | C |
| R20 | §1.7 | Inference premises MUST be ACTIVE KOs | C |
| R21 | §1.7 | `inference_depth` MUST NOT exceed 5 | C |
| R22 | §1.7 | Inference confidence propagation rules | C |
| R23 | §1.7 | Inference with confidence < 0.40: emit KnowledgeGapSuggested event | C |
| R24 | §1.8 | Subtypes satisfy base Claim + subtype constraints | C |
| R25 | §1.8.1 | KnowledgeGap MUST have `object: null` | C |
| R26 | §1.8.1 | Inferred-rejection gap MUST reference rejected inference | C |
| R27 | §1.8.2 | Decision Claim requires authority level ≤ 2 | C |
| R27a | §1.8.2 | Agent MUST NOT write binding Decision Claim with authority_level 1 or 2 | C |
| R28 | §1.8.3 | Task Claim `subject_entity` MUST be requesting agent | C |
| R28a | §1.8.3 | Task Claim `subject_entity` MUST be an `OBA:Agent` entity | C |
| R29 | §1.8.3 | Task Claim `handoff_status` updated by target_agent only | C |
| R30 | §1.8.3 | Expired pending Task Claims emit TTLExceeded | C |
| R31 | §2 | Entity KO MUST declare `entity_type` | C |
| R32 | §2 | Core Entity Type Taxonomy is closed | C |
| R33 | §2.3 | Motivation entities SHOULD be linked to Decisions and Objectives | C |
| R34 | §2.5 | KNOWLEDGE category contains only KnowledgeGap | C |
| R35 | §3.1 | `related` KoIds MUST resolve | C |
| R36 | §3.1 | `related` types MUST be from the vocabulary | C |
| R37 | §3.1 | Inline Relation References MUST be used for propertyless relationships | C |
| R38 | §3.2 | Standalone Relationship KO MUST have non-empty `properties` | C |
| R39 | §3.3 | All relationship types MUST be from the vocabulary | C |
| R40 | §4.1 | Brain MUST declare ontology version in manifest | C |
| R41–R45 | §4.2 | Extension rules | C |
| R46 | §5.2 | All KSPort operations MUST authenticate | P |
| R47 | §5.2 | Authentication mechanism MUST be declared in manifest; replay protection required | P |
| R48 | §5.2 | Agent clearance validated at activation | P |
| R49–R51 | §5.3 | Read Gate enforcement | P |
| R52 | §6 | All access via KSPort only; direct store access prohibited | P |
| R53–R54 | §6.1 | write() passes Write Gate; is atomic | P |
| R55 | §6.2 | Access-denied KOs returned as NotFound | P |
| R56–R58 | §6.3 | query() pagination requirements | P |
| R59–R60 | §6.4 | search() level requirements and scoring | P |
| R61–R62 | §6.5 | traverse() Read Gate and cycle prevention | P |
| R63–R64 | §6.6 | history() ordering and completeness | P |
| R65–R67 | §6.7 | event_stream() delivery, security, and replay requirements | P |
| R68–R70 | §6.8 | subgraph() Read Gate and Level 1 implementation | P |
| R71–R73 | §6.9 | bulk_write() Write Gate and atomicity | P |
| R74–R75 | §6.10 | QueryFilter operator support | P |
| R76–R78 | §6.11 | Pagination requirements | P |
| R79–R82 | §6.12 | Consistency guarantees; write serialization | P |
| R83–R84 | §7 | Write Gate ordering and timeout | P |
| R85 | §7.1 | Intent classification rules | P |
| R86–R87 | §7.2 | Deduplication requirements | P |
| R88 | §7.3 | DISPUTED handling | P |
| R89 | §7.4 | Action classification determinism | P |
| R90–R91 | §7.5 | Schema validation, role verification, predicate registration | P |
| R92–R94 | §7.6 | Relationship validation | P |
| R95 | §7.7 | Write + Commit atomicity | P |
| R96 | §7.8 | Rejection leaves no partial state | P |
| R97 | §7.9 | Concurrency requirements under write serialization | P |
| R98–R100 | §8 | Lifecycle state requirements | P |
| R101–R102 | §9.1 | Event emission requirements (13 core events) | P |
| R103–R105 | §9.2 | Event subscription requirements | P |
| R106–R107 | §10.1 | Confidence assignment constraints | C |
| R108–R109 | §10.2 | Trust computation requirements (split formula) | P |
| R110–R111 | §10.3 | Retrieval scoring requirements | P |
| R112–R117 | §11 | Authority and ownership requirements | G |
| R115a | §11.2 | Authority Registry write-access restriction | G |
| R118–R120 | §11.3 | Source of Truth requirements | G |
| R121–R124 | §11.4 | Right to Erasure requirements | G |
| R125–R130 | §12 | Domain Stewardship requirements | G |
| R131–R136 | §13 | Classification and audit requirements | G |
| R137–R149 | §14.1–§14.4 | Agent Model requirements | G |
| R150–R154 | §14.5 | Agent Session requirements | G |
| R155–R157 | §15.2 | Health metrics requirements | G |

**Total normative requirements: 161**
*(Original: 157; Added by corrections: R18a, R27a, R28a, R115a)*

---

---

# APPENDIX D — OBA Foundational Axioms (Normative)

The following axioms govern the design of the OBA metamodel. These axioms are normative in the sense that RFC proposals that contradict them SHOULD be rejected by the TSC unless a compelling architectural argument for deviation is provided.

**A1 — Knowledge is Bounded.** Every Claim has a defined scope (domain), time boundary (`valid_from`, `valid_to`), and context of applicability. Claims without explicit boundaries are not organizational knowledge.

**A2 — Trust is Computed.** Trust in a Claim is derived from evidence quality, source authority, temporal freshness, and internal consistency. Trust is not conferred by assertion.

**A3 — Provenance is Non-Optional.** A Claim that cannot trace its origin cannot be audited, corrected, or improved. Provenance is an integrity requirement, not a documentation courtesy.

**A4 — Memory is Typed.** Semantic, episodic, and procedural knowledge require different governance, lifecycle, and retrieval strategies.

**A5 — Reasoning is Public.** Inference chains must be explicit, committed, and auditable. Hidden reasoning is assertion.

**A6 — Ownership is Responsibility.** Every KO has a named human responsible for its continued accuracy. Orphaned ownership is a governance defect.

**A7 — Authority is Role-Based.** Organizational authority derives from role, not expertise. Both matter; neither is sufficient alone.

**A8 — Human Primacy.** Agents inform; humans decide. No agent may hold binding decision authority in an OBA Brain.

---

*OBA-005 — Core Metamodel Specification  
Version 1.0-patch1 — Status: Draft  
Technical Steering Committee, WG-Core  
Date: 2026-06-25*
