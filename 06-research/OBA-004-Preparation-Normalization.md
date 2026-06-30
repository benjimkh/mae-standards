# OBA-004 — Architecture Normalization Pass

**Document type:** Pre-Metamodel Normalization  
**Status:** Complete  
**Inputs reviewed:** Phase 0–5, OBA-001, OBA-002, OBA-003  
**Purpose:** Resolve conceptual overlap, correct abstraction level violations, identify what to freeze as Core Primitives before writing the formal OBA Metamodel.

---

## Preamble

This document is not an architecture review and not an addition of capabilities. It is a normalization pass — the final architectural checkpoint before the conceptual vocabulary is frozen and the formal metamodel is written.

A metamodel written on top of an unnormalized vocabulary will encode the ambiguities into the standard. Those ambiguities then propagate into every conformance test, every reference implementation, and every adopter's tooling. The cost of normalization is proportional to how early it is done.

Six categories of normalization problem were found across the corpus:

1. The same concept appears under different names in different documents
2. Concepts that are philosophically distinct are merged into a single field or type
3. Implementation details have migrated into the core model
4. Core concepts are expressed only in an implementation-specific layer
5. A type or mechanism is partially in the right layer, partially in the wrong one
6. The principle set is fragmented across three documents without a canonical reference

Each finding is stated as: **what the problem is → where it appears → the canonical resolution**.

---

## Section 1 — Conceptual Overlaps

*The same underlying idea expressed under two or more names or forms.*

---

### O1 — Confidence (write-time) and Trust (retrieval-time) are distinct concepts merged into one field

**The problem:**

Phase 2 §5 and §6 distinguish two separate concepts:

- **Trust** is a retrieval-time composite score computed as `f(authority × 0.30, evidence_quality × 0.35, freshness × 0.20, consistency × 0.15)`. It answers: "How much should I rely on this claim right now, given everything I know about its source, its age, and its consistency with related claims?"

- **Confidence** is a write-time epistemic certainty score set by the author based on derivation path and evidence quality. It answers: "How certain am I that this claim correctly represents reality, based on how I obtained it?"

These are fundamentally different measurements at fundamentally different points in the knowledge lifecycle.

**Where the problem appears:**

Phase 3 §1.1 implements a single `confidence: 0.0–1.0` field on every KO, which carries the semantic weight of both. The retrieval scoring formula in Phase 3 §5.3 (`retrieval_score = relevance × 0.60 + confidence × 0.40`) treats the stored `confidence` as a proxy for trust. Phase 3 §3.1 uses "confidence ≥ 0.75" as a lifecycle transition criterion — which is a trust threshold, not just an epistemic certainty score.

**Canonical resolution:**

Confidence and Trust are DISTINCT. Neither is eliminated.

- `confidence` (stored field on KO) is the **write-time epistemic certainty score**. It is set at creation based on: derivation type (direct observation vs. inference) and evidence quality of supporting Evidence KOs. Range: 0.0–1.0.
- `trust` is a **retrieval-time computation** that takes `confidence` as one input alongside freshness, source authority, and contextual consistency. It is never stored; it is always computed at query time using the Phase 2 formula.
- `retrieval_score` is the **search ranking score** that combines semantic/keyword relevance with trust. It is neither stored nor equal to trust.

These three must be distinguished in the vocabulary and in any agent that retrieves knowledge. Conflating them causes agents to treat stale high-confidence claims as reliably authoritative — which is the failure mode the trust formula exists to prevent.

---

### O2 — "Write Validator" and "Write Gate" refer to the same mechanism

**The problem:**

Phase 1 (CAOS Gap Analysis) introduces the concept as "Write Validator." Phase 3 implements it as the "Write Gate." Both refer to the same 7-step pre-write protocol. The name divergence is an artifact of OBA's design history.

**Canonical resolution:**

**Write Gate** is the canonical name. "Write Validator" is deprecated and should not appear in the metamodel or any new document.

---

### O3 — "OBA Standards Council" and "Technical Steering Committee (TSC)" refer to the same governance body

**The problem:**

Phase 3 §1.4 ("Ontology changes require review by the OBA Standards Council") and Phase 4 ("Extensions are organizational assets... unless formally adopted by the OBA Standards Council") use the name "OBA Standards Council." OBA-002 designs this body in detail under the name "Technical Steering Committee (TSC)" with six Working Groups.

**Canonical resolution:**

**Technical Steering Committee (TSC)** is the canonical name, as fully specified in OBA-002. All references to "OBA Standards Council" in Phase 3 and Phase 4 are superseded by the TSC definition in OBA-002. The two names refer to the same body; the TSC specification fills the gap (OBA-001 G6) that Phase 3/4 left open.

---

### O4 — KO Types and Core Entity Types have an ambiguous overlap

**The problem:**

Phase 3 §1.1 defines five KO Types: Entity, Claim, Relationship, Evidence, Inference.

Phase 3 §1.2 defines a Core Entity Type tree with five categories. Under the KNOWLEDGE category, it lists: Claim, Evidence, Inference, KnowledgeGap.

Claim, Evidence, and Inference appear in BOTH taxonomies — as structural KO types AND as entity types within the ontology. This creates a recursive ambiguity: "Is an Evidence KO an entity I can query about? Or is it a structural container?"

**The distinction that resolves this:**

The KO Type taxonomy (Entity, Claim, Relationship, Evidence, Inference) is a **structural taxonomy** — it defines the schema and lifecycle rules that govern a KO's behavior.

The Core Entity Type tree (Organizational, Operational, Decisional, Temporal, Knowledge) is an **ontological taxonomy** — it defines what kinds of things in the organization's world can be subjects of Claims and nodes in the knowledge graph.

These are orthogonal axes. An Entity KO (structural type) about a Meeting (ontological type: Temporal/Event) is different from an Entity KO about a Decision (Decisional). The structural type tells you how to validate and govern it; the ontological type tells you what it is about.

**Canonical resolution:**

The KNOWLEDGE category in the Core Entity Type tree should contain **only KnowledgeGap** — because a knowledge gap is a real organizational entity (an acknowledged absence) that can be the subject of Claims and a node in the graph. It is NOT a KO structural type.

Claim, Evidence, and Inference should be **removed from the Core Entity Type tree**. They are structural KO types, not ontological entity types. You cannot write a Claim "about" another Claim in the ontological sense — you can only relate Claims via Relationship KOs or via the provenance fields (`derived_from`, `evidence_refs`).

---

### O5 — Handoff Object is described as a "first-class Knowledge Object" but lacks a KO type

**The problem:**

Phase 3 §4.4 introduces the Handoff Object with the declaration "a first-class Knowledge Object" and provides a schema with `ko_type: handoff`. But `handoff` is not one of the five KO types defined in §1.1. The schema is defined in Layer 4 (Agent Layer) rather than Layer 1 (Knowledge Core), and the type appears nowhere in the KO type taxonomy.

This creates a sixth KO type that exists in one document but is invisible to the core model.

**Canonical resolution:**

A Handoff Object is a **specialized Claim** — specifically, a task-assignment Claim directed at a target agent. Its structural type is `ko_type: claim`; its ontological type is a new Decisional entity subtype: `OBA:Task`.

The Handoff schema fields (`requesting_agent`, `target_agent`, `task_description`, `required_context`, `deadline`, `status`) become Claim-specific fields on Task Claims. This keeps the KO type taxonomy stable at five types and moves Handoff Objects into Layer 1 where they belong.

---

### O6 — Phase 0 Timeless Principles and Phase 2 Axioms overlap without reconciliation

**The problem:**

Phase 0 ends with "15 Timeless Principles." Phase 2 ends with "10 Axioms." At least five of these are direct equivalents:

| Phase 0 Principle | Phase 2 Axiom | Overlap |
|------------------|--------------|---------|
| P3: Every claim must carry its evidence chain | Axiom 3: Provenance is Required | Identical |
| P5: Knowledge has temporal validity | Axiom 1: Knowledge is Bounded (temporally) | Same |
| P4: Authority is explicit and hierarchical | Axiom 8: Authority is Role-Based | Same |
| P7: The audit trail is inviolable | Axiom 5: Reasoning is Public | Partial overlap |
| P10: Shared vocabulary is a prerequisite | — | Unique to Phase 0 |

Having two partially overlapping principle sets means: (a) there is no single canonical reference for OBA's principles; (b) the authoritative statement of any given principle is ambiguous; (c) a practitioner must read both documents to be certain they've seen all principles.

**Canonical resolution:**

The formal OBA Metamodel must contain a **single canonical Principles section** that reconciles Phase 0's 15 principles and Phase 2's 10 axioms into one non-redundant set. Neither document is superseded — they are both inputs. The output is a merged, numbered set of ~16–18 principles (the five overlapping pairs become five principles; the remaining 20 unique principles remain). This reconciliation is a metamodel authoring task, not a normalization change to existing documents.

---

### O7 — `authority_source` field name does not reflect its semantic

**The problem:**

The Universal KO field `authority_source` stores the ID of the **role** that has the organizational right to make binding claims about this KO's subject matter. "Source" implies origin or provenance — but this field is about authority, not provenance. The author (provenance) is in `created_by`. The authority holder is a different concept.

This causes confusion in reading: `authority_source: "cto"` looks like it's saying "the CTO is where this came from" — but it means "the CTO's role confers binding authority over this claim."

**Canonical resolution:**

Rename `authority_source` → `authoritative_role`. The new name makes clear: (a) it's a role reference, not a source; (b) it's about authority, not provenance. No schema change other than the field name. All three identity fields then read clearly:

| Field | What it means | Mutability |
|-------|--------------|-----------|
| `created_by` | Who authored this KO (Authorship) | Immutable |
| `owner` | Who is currently responsible for its accuracy (Ownership) | Mutable |
| `authoritative_role` | Which role has the organizational right to make binding claims (Authority) | Governed-mutable |

---

## Section 2 — Abstraction Level Violations

*Concepts at the wrong layer: implementation details in the core, or core concepts expressed only in an adapter.*

---

### L1 — Memory Type is a Layer 1 concept expressed only in a Layer 2 artifact

**The problem:**

Phase 2 §2 defines three types of organizational memory — Semantic, Episodic, and Procedural — and states: "OBA does not have 'documents.' It has three distinct memory types, each with distinct schemas, lifecycle rules, and retrieval patterns."

This is a core conceptual distinction. But the universal KO schema in Phase 3 §1.1 has no `memory_type` field. The only expression of this distinction is the **folder structure** in the Level 1 Storage Adapter (`_brain/` for semantic, `_events/` for episodic, `_procedures/` for procedural).

The folder structure is a Layer 2 (Storage Layer) implementation artifact. A Level 2+ implementation with a vector database has no folders — it must infer memory type from some other signal. Without a `memory_type` field, the distinction exists in the Level 1 implementation but nowhere else.

**Canonical resolution:**

Add `memory_type` as a required field in the Universal KO schema (Layer 1). Three values:
- `semantic` — factual knowledge about entities, properties, and relationships
- `episodic` — records of specific occurrences, events, meetings, incidents
- `procedural` — how-to knowledge: processes, runbooks, agent skills

`memory_type` and `tier` are ORTHOGONAL dimensions: a meeting summary is `memory_type: episodic, tier: 1`. A founding principle is `memory_type: semantic, tier: 4`. Both are required and independent.

---

### L2 — Git+Markdown implementation details appear in Phase 3 (the Core Architecture document)

**The problem:**

Phase 3 §2.3 includes:
- The complete folder structure for the Level 1 adapter (`_brain/`, `_events/`, `_procedures/`, `_governance/`, `_agents/`, `_archive/`)
- The specific commit protocol format (`[actor]/ko: [action] [ko_type] [entity-slug]`)
- References to specific tools (ripgrep for search)

Phase 3 is titled "Core Architecture" and is introduced with: "Nothing in this document is specific to any organization, industry, or technology vendor."

The inclusion of Git-specific artifacts contradicts this stated scope. A framework adopter using a Level 3 graph database implementation has no folders, no git commits, and no ripgrep. These details are irrelevant to the core model.

**Canonical resolution:**

Phase 3 §2.3 (the Git+Markdown Adapter section) should be **moved out of Phase 3** into a standalone document: "OBA Level 1 Storage Adapter Specification." Phase 3 should retain only: (a) the abstract Knowledge Store Port definition, (b) the Level 1–4 capability table, (c) a reference to the Level 1 Adapter Specification.

The commit protocol (`[actor]/ko: action type slug`) is an implementation convention for the Level 1 adapter, not a core requirement. It belongs in the Level 1 spec alongside the folder structure.

---

### L3 — Knowledge Events are defined in Layer 7 but triggered in Layer 3

**The problem:**

Phase 3 §7.2 defines 10 Knowledge Events in the Operational Layer (Layer 7). These events are triggered by: the Write Gate (Layer 3), lifecycle transition authorities (Layer 3), and TTL expiration (Layer 3).

The standard layering contract implies higher layers depend on lower layers — not the reverse. Layer 7 defining events that Layer 3 emits creates a downward dependency from Layer 3 to Layer 7 (Layer 3 must know about the event types defined in Layer 7 to emit them).

**Canonical resolution:**

Knowledge Events are a **cross-cutting concern**, not strictly a Layer 7 concern. The event model should be defined at the **Knowledge Store Port level (Layer 2)** as part of the `event_stream()` operation's return type. The event definitions, payloads, and emission triggers belong in the core KO lifecycle specification. Layer 7 (Operational) subscribes to events and defines response behaviors — it does not define the events themselves.

---

### L4 — Handoff Object schema is defined in Layer 4 but belongs in Layer 1

**The problem:**

Phase 3 §4.4 defines the Handoff Object schema in the Agent Layer (Layer 4) while describing it as "a first-class Knowledge Object." Knowledge Objects are Layer 1 artifacts. Their schemas belong in Layer 1.

**Canonical resolution:**

Per O5 above: Handoff Objects are Claim KOs of ontological type `OBA:Task`. Their schema belongs in Layer 1 as a specialized Claim schema. The Agent Layer (Layer 4) defines the behavioral rules for agents creating and consuming Task Claims — not the KO schema itself.

---

### L5 — Agent Clearance is declared in Layer 4 but enforced in Layer 3 — this split is correct but unstated

**The problem:**

Agent clearance levels (`clearance: internal|confidential|restricted`) are declared in the Agent Specification (Layer 4 §4.1). Clearance enforcement happens in the Read Gate (Layer 3 §3.4). This is correct layering: the specification (Layer 4) declares; the governance (Layer 3) enforces.

However, the framework never states this split explicitly. A reader who finds the clearance declaration in Layer 4 and the enforcement in Layer 3 must infer the architectural intent. For a public standard, the read-path policy (Layer 4 declares → Layer 3 enforces) should be a named architectural pattern, not an implicit one.

**Canonical resolution:**

State explicitly in the metamodel: "Agent specifications DECLARE access permissions; the Governance Layer ENFORCES them. A permission that exists in an agent spec but is not enforced by the Governance Layer does not exist for governance purposes."

---

## Section 3 — Primitive vs. Implementation Detail

*What belongs in the frozen core vs. what belongs in a specific adapter or implementation guide.*

---

### P1 — These are PRIMITIVES currently missing from the Universal KO schema

These concepts are established in the philosophical foundation (Phase 2) or identified as essential in OBA-001/003 but are absent from the Universal KO schema in Phase 3:

| Missing Primitive | Status | Canonical home |
|------------------|--------|---------------|
| `memory_type` (semantic / episodic / procedural) | In Phase 2 conceptually; only in Level 1 folder structure | Universal KO schema field |
| `committed_at` (transaction timestamp, system-managed) | Named in OBA-001 M3; absent from schema | Universal KO schema field — system-set, never user-specified |
| `primary_identifier` (persistent entity identifier beyond slug) | Named in OBA-001 M2; absent from schema | Entity KO field |

These three fields must be added to the Universal KO schema before the metamodel is written.

---

### P2 — These are IMPLEMENTATION DETAILS currently in the core model

| Detail | Current location | Should move to |
|--------|----------------|---------------|
| Folder structure (`_brain/`, `_events/`, `_procedures/`) | Phase 3 §2.3 | Level 1 Adapter Specification |
| Git commit protocol format | Phase 3 §2.3 | Level 1 Adapter Specification |
| Ripgrep for keyword search | Phase 3 §2.2 (implied in L1 description) | Level 1 Adapter Specification |
| `soul.md` file path convention (`_agents/[id]/soul.md`) | Phase 3 §4.5 | Level 1 Adapter Specification |

---

### P3 — These are PRIMITIVES that should be clarified as such (currently treated as detail)

| Primitive | Current treatment | Required clarification |
|-----------|------------------|----------------------|
| Write Gate (7 steps) | Fully specified in Phase 3 §3.2 | Designate as frozen Core Protocol. No RFC may change the step ordering or omit a step without MAJOR version increment. |
| Knowledge Store Port (7 operations) | Defined in Phase 3 §2.1 | Designate as frozen Interface Contract. Signature changes require MAJOR version increment. |
| 5-state lifecycle (DRAFT→ACTIVE→SUPERSEDED/DISPUTED→ARCHIVED) | Defined in Phase 3 §3.1 | Designate as frozen. New states require TSC review; state removal is a breaking change. |
| 4-level security classification | Defined in Phase 3 §3.4 | Designate as frozen. Extensions may not add classification levels; they may only MAP their schemes onto these four. |
| Core Relationship Vocabulary (16 types) | Defined in Phase 3 §1.3 | Designate as frozen. New types added via RFC-01xx (core); removed types require MAJOR increment. |

---

### P4 — KnowledgeGap is a PRIMITIVE but is currently underspecified as both an entity type and an operational output

**The problem:**

KnowledgeGap appears in two places:
1. Phase 3 §1.2 Core Entity Types (KNOWLEDGE category) — as an entity type representing "an acknowledged absence of knowledge"
2. Phase 3 §5.4 Inference Engine — as the output when confidence drops below 0.40 ("flag as KnowledgeGap instead")

These are two different kinds of KnowledgeGap:
- **Declared gap**: a Domain Steward explicitly records "we do not know X about entity Y" — a human-authored acknowledgment
- **Inferred gap**: the Inference Engine could not produce a sufficiently confident Inference — an automatically generated placeholder

Both are valid, but they have different authors, different confidences, different review requirements, and different resolution paths.

**Canonical resolution:**

KnowledgeGap remains in the entity type tree (KNOWLEDGE category) as the only entity there. It is a specialized Claim subtype with `object: null` and a required `gap_description` field. The `source_type` provenance field distinguishes declared gaps (`expert_testimony` or `human`) from inferred gaps (`system_trace` or `inference_engine_rejection`). No new KO type is needed.

---

## Section 4 — Merge / Rename / Move Summary

This section collects all normalization actions into a single decision table.

### Renames

| Current name | Canonical name | Scope |
|-------------|---------------|-------|
| `authority_source` | `authoritative_role` | Universal KO schema field |
| "Write Validator" | "Write Gate" | All documents |
| "OBA Standards Council" | "Technical Steering Committee (TSC)" | Phase 3 §1.4, Phase 4, all future documents |
| `ko_type: handoff` | `ko_type: claim` (subtype: `OBA:Task`) | Handoff Object schema |
| Claim/Evidence/Inference in entity type tree | Remove from entity tree (they're KO types, not entity types) | Phase 3 §1.2 KNOWLEDGE category |

### Additions to the Universal KO Schema

| New field | Type | Mutability | Rationale |
|-----------|------|-----------|-----------|
| `memory_type` | `semantic \| episodic \| procedural` | Immutable after creation | Core concept from Phase 2; currently implicit in Level 1 folder structure only |
| `committed_at` | ISO-8601 datetime, system-managed | Immutable (system sets) | Required for bi-temporal model (OBA-001 M3); distinct from `created_at` |
| `primary_identifier` | string (optional on non-Entity KOs) | Mutable with governance | Required for entity identity resolution (OBA-001 M2); distinct from `ko_id` |

### Moves

| Concept | From | To |
|---------|------|----|
| Git folder structure | Phase 3 §2.3 | Level 1 Adapter Specification |
| Git commit protocol | Phase 3 §2.3 | Level 1 Adapter Specification |
| Handoff Object schema | Phase 3 §4.4 (Agent Layer) | Layer 1 KO taxonomy (as Claim subtype) |
| Knowledge Event definitions | Phase 3 §7.2 (Operational Layer) | Knowledge Store Port / Layer 2 interface |
| Memory type classification | Level 1 folder structure only | Universal KO schema field `memory_type` |

### Merges / Reconciliations

| Subject | Action |
|---------|--------|
| Phase 0 Timeless Principles + Phase 2 Axioms | Merge into one canonical Principles list in the OBA Metamodel. Neither document is changed; the metamodel provides the authoritative synthesis. |
| Health Metrics (Phase 3 §3.6) + Knowledge Quality Framework (OBA-001 G12) | Reorganize as a 6-dimension Knowledge Quality Framework. Existing metrics are remapped to: Completeness, Accuracy, Consistency, Timeliness, Uniqueness, Lineage Coverage. No metrics removed; reorganized and supplemented. |
| Trust formula (Phase 2 §5) + Confidence field (Phase 3 §1.1) | Distinguish explicitly: `confidence` is a stored write-time score; `trust` is a retrieval-time computation (not stored). The Phase 2 trust formula defines how trust is computed from `confidence` as input. |

---

## Section 5 — Normalized Conceptual Vocabulary

*The canonical definition of every significant term in the OBA core model. These definitions govern the metamodel. Where a prior document uses a different formulation, this vocabulary is authoritative.*

---

**Architecture Normalization principle:** Identical concepts have one name. Different concepts have different names. No term has two meanings.

---

**Authorship** — The identity of who created a Knowledge Object. Immutable after creation. Stored in `created_by`.

**Authority** — The organizational right to make a binding claim about a specific entity within a specific domain. Conferred by role, not expertise. Declared in the Authority Registry and stored per-KO in `authoritative_role`.

**Authority Registry** — The governance artifact declaring which roles have authority over which knowledge domains, at what level. Stored in `_governance/authority-registry.md`. The precedence mechanism when Claims conflict.

**Authoritative Role** — The `authoritative_role` field on a KO. Stores the role ID that confers binding claim authority over this KO's subject matter. Previously named `authority_source` — that name is deprecated.

**Brain** — A specific OBA instance: one organization's instantiation of the Knowledge Store, Governance Layer, Agent Model, and Extension Framework. Brains are owned by a Principal and governed by a Global Brain Steward.

**Claim** — A governed assertion about an entity or relationship, at a point in time. One of the five KO types. Carries a provenance block (source, evidence, confidence). Subtypes include KnowledgeGap (null object), Task (handoff), and Decision (binding choice).

**Classification** — The security access level of a KO. Four levels: `public`, `internal`, `confidential`, `restricted`. A Layer 1 field; enforcement is a Layer 3 (Governance) responsibility. Extensions may not add levels; they may map industry schemes onto these four.

**Committed_at** — The system-managed timestamp recording when a KO was written to the Knowledge Store. Set by the Write Gate; never user-modifiable. Distinct from `created_at` (when the author produced the content) and `valid_from` (when the claim became true in the world).

**Confidence** — The write-time epistemic certainty score (0.0–1.0) that the author assigns to a KO based on its derivation path and evidence quality. NOT the same as Trust (which is computed at retrieval time). Confidence is an input to the Trust formula; it is not the output.

**Context** — The bounded set of conditions under which a Knowledge Object is valid. Five dimensions: Temporal (valid_from/valid_to), Organizational (domain), Classification (access level), Geographic, and Temporal Resolution (the tier).

**Core Entity Type Tree** — The ontological taxonomy of entity types present in every OBA instance. Five categories: Organizational, Operational, Decisional, Temporal, Knowledge. The Knowledge category contains only KnowledgeGap (not Claim, Evidence, or Inference — those are KO structural types, not ontological entity types).

**Domain** — A bounded knowledge area with a named steward and a defined vocabulary. Analogous to a DDD Bounded Context. Each KO belongs to a primary domain. Cross-domain KOs declare a `domain` (primary) and may declare secondary domains.

**Domain Steward** — The human responsible for knowledge quality within a specific domain. Resolves disputes, archives stale KOs, reviews health metrics weekly, and reports to the Global Brain Steward. Not the same as the Authority holder (who has the right to make binding claims) — a Domain Steward may govern a domain they are not the authority for.

**Entity** — A significant, named thing in the organization's world. One of the five KO types. Always the subject of Claims; never itself a claim. Has a `primary_identifier` (persistent, human-assigned) distinct from `ko_id` (system-assigned).

**Evidence** — A traceable observation that supports or refutes a Claim. One of the five KO types. Content-addressed via `content_hash`. Immutable once created. Referenced by Claims via `evidence_refs[]` in the provenance block.

**Extension** — An addition to OBA that does not modify the Core. Four extension points: Ontology Extensions (new entity/relationship types), Schema Extensions (new KO subtypes), Compliance Policy Plugins (regulatory rule sets), Integration Adapters (external data connectors). Extensions use namespaced types (`[ns]:[type]`); core types have no namespace.

**Freshness** — The proportion of a KO's expected validity window that remains unconsumed. Computed dynamically at query time: `1.0 - (elapsed_time / expected_validity_window)`. Not the same as Accuracy or Trust. A fresh document may be wrong; a stale document may be accurate.

**Global Brain Steward** — The human with strategic governance responsibility for the entire Brain. Coordinates across Domain Stewards, handles cross-domain conflicts, chairs the quarterly governance review.

**Governance Layer** — The set of protocols that govern all writes (Write Gate), all reads (Read Gate), lifecycle transitions, stewardship assignments, and dispute resolution. Architecturally, it is a cross-cutting concern, not strictly a single horizontal layer in the stack — it governs all other layers.

**Handoff Object** — See: Task Claim. The term "Handoff Object" is colloquial; the formal model term is Task Claim.

**Inference** — A derived Claim produced from existing Claims using a named reasoning pattern, with a committed reasoning chain. One of the five KO types. Carries a full premise list (`derived_from[]`), reasoning type, and computed confidence. Inference chains are limited to 5 hops.

**Knowledge Event** — A typed notification of a significant state change in the Brain. Part of the Knowledge Store Port interface (`event_stream()` operation). Not a Layer 7 artifact — events are emitted by the Knowledge Store at layers 1–3 and consumed by any subscriber, including agents in Layer 4 and operational monitors in Layer 7.

**Knowledge Gap** — An acknowledged absence of knowledge about a specific entity and predicate. A specialized Claim with `object: null`. Distinguished by source: Declared gaps (human-authored) vs. Inferred gaps (Inference Engine output below confidence threshold). Lives in the KNOWLEDGE category of the Core Entity Type tree.

**Knowledge Object (KO)** — The fundamental, atomic, governed unit of knowledge in OBA. Always one of five structural types. Always carries the Universal KO fields. The only way to store knowledge in an OBA Brain.

**Knowledge Quality** — A six-dimensional assessment of a KO or domain: Completeness (required fields present), Accuracy (confidence weighted by evidence quality), Consistency (no active contradictions), Timeliness (freshness score), Uniqueness (no duplicate active claims on same entity+predicate), Lineage Coverage (provenance completeness rate). The health metrics in Phase 3 §3.6 are an implementation of this quality framework.

**Knowledge Store Port** — The single, technology-agnostic interface through which all operations on the Brain are performed. Seven operations: `write`, `read`, `query`, `search`, `traverse`, `history`, `event_stream`. All storage adapters implement this port. Higher layers interact only with the port — never with storage directly.

**Knowledge Tier** — The expected durability of a KO's content. Five levels (0 = ephemeral to 4 = permanent). Governs TTL assignment and lifecycle rules. ORTHOGONAL to memory_type: both fields are required and independent.

**Memory Type** — The nature of the knowledge recorded in a KO. Three values: `semantic` (factual knowledge about entities and their relationships), `episodic` (records of specific occurrences: meetings, incidents, events), `procedural` (how-to knowledge: processes, runbooks, agent skills). A Layer 1 field on every KO; NOT a storage adapter concept.

**Ontology** — The OBA Core Ontology defines the valid entity types, relationship types, and their property schemas. Versioned independently of the KO schema (MAJOR.MINOR.PATCH). Governed by the TSC's WG-Core.

**Ownership** — The ongoing responsibility to maintain and vouch for a KO's continued accuracy. Stored in `owner`. Distinct from Authorship (`created_by`) and Authority (`authoritative_role`). Transferable. When an owner leaves, an `OwnershipOrphaned` event is emitted.

**Principal** — The individual (or role) who has ultimate responsibility for a Brain. Held by the CTO in small organizations; may be a committee or governance board in larger ones. Has authority level 1 across all domains.

**Primary Identifier** — A persistent, human-assigned identifier for Entity KOs, distinct from `ko_id`. Used for entity resolution in the Write Gate's deduplication step. Survives organizational renaming and restructuring. Not present on non-Entity KOs (or present but optional).

**Provenance** — The complete, traceable chain from raw observation to current claim. Stored per-KO as a structured block with: `level` (L1–L4), `source`, `source_type`, `extracted_at`, `evidence_refs[]`, `derived_from[]`. Provenance at the KO level is the atomic unit. Lineage across multiple KOs (impact chain analysis) is a query operation on the graph.

**Read Gate** — The access control check performed before any `read()` or `query()` operation on the Knowledge Store Port. Verifies the requester's clearance against the KO's classification. Enforces the classification model at Layer 3.

**Relationship** — A typed connection between two entities. One of the five KO structural types. Two forms: (1) **Inline Relation Reference** — a typed entry in the `related` field of another KO, used when the relationship carries no properties beyond its type; (2) **Standalone Relationship KO** — a full KO with its own `ko_id`, used when the relationship itself carries properties (e.g., a `MANAGES` relationship with a `start_date` and `delegation_scope`). Use the inline form by default; use the standalone form when the relationship has properties worth governing independently.

**Retrieval Score** — The search ranking score for a KO returned by the Intelligence Layer. Computed as: `f(relevance(ko, query), trust(ko, context))`. Not stored. Not the same as Confidence or Trust.

**Source of Truth** — The rule that for any combination of entity + predicate + domain + time period, there is exactly one ACTIVE Claim. Conflict resolution follows: (1) steward classification decision, (2) authority level, (3) evidence quality, (4) recency.

**Task Claim** — A specialized Claim directing a specific agent to perform a task. Formal type: `ko_type: claim`, ontological type: `OBA:Task`. Previously called "Handoff Object." Required additional fields: `target_agent`, `task_description`, `required_context[]`, `deadline`, `handoff_status` (pending/accepted/completed/rejected).

**Technical Steering Committee (TSC)** — The governing body responsible for the OBA standard's evolution. Six Working Groups. Specified in OBA-002. Canonical name for what Phase 3/4 called "OBA Standards Council."

**Trust** — A retrieval-time composite score answering: "How much should I rely on this claim right now?" Computed as: `f(authority(source) × 0.30, evidence_quality × 0.35, freshness × 0.20, consistency(related_claims) × 0.15)`. Takes stored `confidence` as one input. Never stored on a KO. Distinct from Confidence (write-time) and Retrieval Score (relevance+trust combined).

**Write Gate** — The required 7-step pre-write validation protocol that every Knowledge Store write must pass. Canonical name. "Write Validator" is deprecated. No write may bypass the Write Gate. Steps: (1) Intent Classification, (2) Deduplication Search, (3) Conflict Detection, (4) Action Classification, (5) Schema Validation, (6) Relationship Validation, (7) Write + Commit.

---

## Section 6 — Frozen Core Primitive Set

*These primitives are proposed for freeze before the formal metamodel is written. "Frozen" means: no RFC changes a frozen primitive without a MAJOR version increment and TSC supermajority vote. They are the invariant ground on which everything else is built.*

---

### Tier 0 — The Knowledge Object Model

| Primitive | Current location | Freeze status |
|-----------|----------------|--------------|
| 5 KO types: Entity, Claim, Relationship, Evidence, Inference | Phase 3 §1.1 | **Freeze** |
| Universal KO schema fields (with normalized additions) | Phase 3 §1.1 + Section 4 above | **Freeze after additions** |
| Claim-specific provenance block | Phase 3 §1.1 | **Freeze** |
| Evidence-specific fields + `content_hash` | Phase 3 §1.1 | **Freeze** |
| Inference-specific fields (premises, reasoning_type, confidence) | Phase 3 §1.1 | **Freeze** |

**Required additions before freeze:** `memory_type`, `committed_at`, `primary_identifier` (Entity only)

---

### Tier 1 — The Ontology Primitives

| Primitive | Current location | Freeze status |
|-----------|----------------|--------------|
| Core entity type tree (5 categories) | Phase 3 §1.2 | **Freeze after removing Claim/Evidence/Inference from KNOWLEDGE category** |
| Core relationship vocabulary (16 types) | Phase 3 §1.3 | **Freeze** |
| Extension namespace mechanism (`[ns]:[type]`) | Phase 4 | **Freeze** |
| Ontology semantic versioning (MAJOR.MINOR.PATCH) | Phase 3 §1.4 | **Freeze** |

---

### Tier 2 — The Protocol Primitives

| Primitive | Current location | Freeze status |
|-----------|----------------|--------------|
| Write Gate (7 steps, in order) | Phase 3 §3.2 | **Freeze** |
| Knowledge Lifecycle (5 states + transition authority table) | Phase 3 §3.1 | **Freeze** |
| Source of Truth (3 rules) | Phase 3 §Source of Truth | **Freeze** |
| Security classification (4 levels) | Phase 3 §3.4 | **Freeze** |
| Extension governance rules (cannot redefine core, cannot bypass Write Gate) | Phase 4 | **Freeze** |

---

### Tier 3 — The Interface Primitives

| Primitive | Current location | Freeze status |
|-----------|----------------|--------------|
| Knowledge Store Port (7 operations + signatures) | Phase 3 §2.1 | **Freeze** |
| Storage Adapter capability levels (Level 1–4 definitions) | Phase 3 §2.2 | **Freeze** |
| Core Knowledge Events (10 events + payloads) | Phase 3 §7.2 | **Freeze after moving to Layer 2/KSPort** |
| Agent Capability declarations (9 capabilities) | Phase 3 §4.2 | **Freeze** |

---

### Tier 4 — The Governance Primitives

| Primitive | Current location | Freeze status |
|-----------|----------------|--------------|
| Authority Registry structure (role → domain → level) | Phase 3 §3.3 | **Freeze** |
| Stewardship hierarchy (Principal → Global → Domain) | Phase 3 §3.5 | **Freeze** |
| Agent Specification schema (core fields) | Phase 3 §4.1 | **Freeze** |
| SOUL.md contract (max tokens: 1,500; required sections) | Phase 3 §4.5 | **Freeze** |
| Agent Lifecycle (5 states: PROPOSED → PILOTING → ACTIVE → DEPRECATED → RETIRED) | Phase 3 §4.3 | **Freeze** |
| Core Health Metrics (8 metrics + thresholds) | Phase 3 §3.6 | **Freeze with reorganization into quality framework** |

---

### Deferred Primitives — Required Before Freeze is Complete

These primitives are essential for the metamodel but are not yet designed in the corpus (identified in OBA-003). The Frozen Core Primitive Set above is incomplete until these are addressed. They are listed here as a gate: the metamodel cannot be written until each has a resolution (either a designed primitive or an explicit architectural decision to defer with documented rationale).

| Primitive | Priority | Reason blocked |
|-----------|----------|---------------|
| Authentication primitive | Blocking | The Write Gate and Read Gate assume caller identity is known. How? This must be declared. |
| Pagination interface | Blocking | `query()` returns unbounded list. Every large-scale implementation invents its own. |
| Consistency model declaration | Blocking | A public standard must declare its consistency semantics. CAP/eventual/strong? |
| Right to Erasure vs. Append-Only resolution | Blocking | GDPR conflict with the Core Knowledge Lifecycle. Must be resolved at model level. |
| Subgraph operation | Blocking | Agents cannot efficiently build entity context without it. `query()` alone is insufficient. |
| Bulk write operation | Blocking | Initial seeding and migration are blocked without it. |
| Agent Session primitive | Important | Required for EU AI Act compliance and session-level audit tracing. |
| Motivation Architecture entity types (Vision, Mission, Value, Driver, Assumption) | Important | The WHY behind decisions is not representable in the current entity type tree. |

---

## Normalization Verdict

OBA's conceptual model has seven normalization problems: two name duplications, one two-concepts-in-one-field confusion, one abstraction level violation for implementation details in the core, one primitive missing from the core schema, one KO type taxonomy confusion, and one principle set fragmentation. None of these invalidate the architecture; all are correctable before the metamodel is written.

The Core Primitive Set spans four tiers (Object Model, Ontology, Protocol, Governance) and is substantially ready to freeze. Three fields must be added to the Universal KO schema before freeze (`memory_type`, `committed_at`, `primary_identifier`). Eight deferred primitives (identified in OBA-003) must be resolved before the freeze can be declared complete.

The normalized vocabulary in Section 5 is the proposed dictionary for the formal OBA Metamodel. Terms defined there supersede equivalent terms in prior documents where they differ.

---

*OBA-004 — Architecture Normalization Pass  
Status: Complete  
Date: 2026-06-25*
