# OBA-006-F — Specification Corrections

**Document type:** RFC Errata / Formal Specification Patch  
**Applies to:** OBA-005 — Core Metamodel Specification, Version 1.0  
**Status:** Adopted — pending TSC ratification  
**Priority classification:** 11 P0 (incompatible implementations) / 4 P1 (security) / 2 P2 (untestability) / 3 P3 (missing definitions)  
**Source documents:** OBA-006-A (adversarial review), OBA-006-B (conformance ambiguities), OBA-006-C (interoperability risk), OBA-006-D (standards readiness), OBA-006-E (correction register)

---

## Introduction

This document is the formal specification patch for OBA-005 v1.0. It records, for each of the 20 corrections identified in OBA-006-E, the exact current normative text, the exact replacement or addition text, the rationale (with source finding reference), backward compatibility impact, and conformance impact.

An editor applying these corrections to OBA-005 MUST make precisely the changes specified in the "Replacement normative text" of each entry, in the order the corrections are numbered. No design decisions are required. Every correction is minimal — it resolves the identified defect without redesigning the architecture.

After all 20 corrections are applied, the total normative requirement count increases from 157 to 165. The new requirements are: R18a, R23 (replacement), R27a, R28a, R115a, and a renumbering-free insertion of the No-Action path guidance (C-006) and one new event (C-010). See §"New and Modified Requirements Summary" at the end of this document.

---

## C-001 — inference_depth Base Case Undefined

**Severity:** Critical (P0)  
**Affected section(s):** §1.7 Inference KO  
**Type:** Addition  
**Source finding:** OBA-006-A Finding 1.1, OBA-006-B CA-001

### Current normative text

NONE — this is a pure addition. The insertion point is the prose immediately following the closing line of the Inference KO schema table (`| \`inference_depth\` | integer | System | Computed by Write Gate: max(depth of premises) + 1. |`) and before `[R20]`.

### Replacement normative text

Insert the following sentence as a new paragraph between the Inference KO schema table and `[R20]`:

> "For the purposes of the `inference_depth` formula, all KO types that are not `inference` have an implicit `inference_depth` of 0."

### Rationale

The formula `max(depth of premises) + 1` is undefined when premises are Claim KOs, which have no `inference_depth` field. Without this base case, two conformant implementations assign different depths to identical Inference chains — one produces depth 1, the other depth 2 — causing an otherwise-valid Inference KO to be rejected under R21 at the fourth chaining level in one implementation but not the other (OBA-006-B CA-001).

### Backward compatibility impact

No schema change. No migration required. Single sentence addition. All existing Brains that computed depth as if Claims have depth 0 are already conformant; those that assumed depth 1 must recompute stored inference_depth values for the first-level Inference KOs only.

### Conformance impact

**Level: Core (Level 1)**. Modifies the normative computation rule for the `inference_depth` field. This correction adds a required constraint; implementations that assumed depth 0 are already conformant. Implementations that assumed depth 1 are no longer conformant without remediation.

---

## C-002 — R52 Grammatical Inversion

**Severity:** Critical (P0)  
**Affected section(s):** §6, R52  
**Type:** Replacement  
**Source finding:** OBA-006-A Finding 1.6

### Current normative text

> `[R52]` No component MUST interact with the Knowledge Store directly, bypassing the KSPort.

### Replacement normative text

Replace R52 in its entirety with:

> `[R52]` All components MUST interact with the Knowledge Store exclusively through the KSPort. Direct access to the underlying storage medium, bypassing the KSPort, is prohibited.

### Rationale

As written, "No component MUST interact..." uses a double-negation structure that, under RFC 2119, means "no component is required to interact" — i.e., it grants permission for direct access. The intent is the opposite: direct access is forbidden. The corrected text is unambiguous (OBA-006-A Finding 1.6).

### Backward compatibility impact

No schema change. No migration required. Conformant implementations that already route all access through KSPort are unaffected. Implementations that relied on the permissive reading to bypass KSPort must change their architecture.

### Conformance impact

**Level: Protocol (Level 2)**. Changes a MUST requirement. Implementations that bypass KSPort are no longer conformant even if they previously claimed compliance under the old wording.

---

## C-003 — Classification Ordering Not Normatively Defined

**Severity:** Critical (P0)  
**Affected section(s):** §5.1 CallerContext  
**Type:** Addition  
**Source finding:** OBA-006-A Finding 4.2, OBA-006-B CA-011, OBA-006-C IOR-009

### Current normative text

NONE — this is a pure addition. The insertion point is the prose immediately following the CallerContext attributes table in §5.1 (after the row for `session_id`) and before the `### §5.2 Authentication Requirement` heading.

### Replacement normative text

Insert the following paragraph as a new unnumbered normative block between the CallerContext attributes table and the §5.2 heading:

> **Classification Ordering (Normative)**
>
> The `Classification` enum is totally ordered as follows, from lowest to highest: `public` (0) < `internal` (1) < `confidential` (2) < `restricted` (3). In R49 and all other requirements that compare classification levels, the `>` operator MUST use this ordering. A caller whose `clearance` is `C` MAY access any KO whose `classification` is at or below `C` in this ordering. A caller with `clearance: internal` MAY access KOs classified `public` or `internal`. A caller with `clearance: confidential` MAY access KOs classified `public`, `internal`, or `confidential`. A caller with `clearance: restricted` MAY access KOs at any classification level.

### Rationale

R49 uses "exceeds" to compare classification values, but does not define the ordering of the Classification enum. This produces an inverted security model in at least one conformant reading: an implementation that orders `restricted` as 0 (the most "restricted" set of readers) yields the opposite access control semantics. The missing ordering is a critical security defect. (OBA-006-B CA-011, OBA-006-C IOR-009).

### Backward compatibility impact

No schema change. No migration required. Implementations that already use the natural ordering (public < internal < confidential < restricted) are already conformant.

### Conformance impact

**Level: Protocol (Level 2)**. Adds a normative ordering definition that all implementations MUST use. Implementations with the inverted ordering must change their access control logic.

---

## C-004 — KoValue Type Undefined

**Severity:** Critical (P0)  
**Affected section(s):** §1.2 Universal KO Schema  
**Type:** Addition  
**Source finding:** OBA-006-A Finding 1.7, OBA-006-D Criterion 2

### Current normative text

The Type definitions block in §1.2 ends with:

> - `Duration` — ISO 8601 duration string (e.g., `P90D`).

### Replacement normative text

Insert the following definition immediately after the `Duration` line in the Type definitions block:

> - `KoValue` — A scalar value representing the asserted object of a Claim or the conclusion value of an Inference. `KoValue` MUST be one of: `string` (UTF-8), `integer` (64-bit signed), `float` (IEEE 754 double-precision), `boolean` (`true` or `false`), ISO 8601 date string, ISO 8601 datetime string. `KoValue` MUST NOT be a JSON object, array, or nested structure. When an asserted value requires a structured representation, the `object` field MUST use a `KoId` reference to an Entity KO instead of a `KoValue`.

### Rationale

`KoValue` is used in normative field definitions in §1.4 (`object: KoValue | KoId | null`) and §1.7 (`conclusion_value: KoValue | KoId | null`) but is never defined. Without a definition, two conformant implementations may accept incompatible value types — one allowing JSON objects, one allowing only scalars — causing KOs that are valid in one Brain to be rejected by another (OBA-006-A Finding 1.7, OBA-006-C IOR-005).

### Backward compatibility impact

Implementations that currently accept JSON objects or arrays as `KoValue` will reject them after this correction. Migration is required for any Brain with KOs whose `object` or `conclusion_value` is a structured value. Those values must be refactored into Entity KOs and referenced by KoId.

### Conformance impact

**Level: Core (Level 1)**. Defines a previously-undefined required type. Narrows the acceptable values for `object` and `conclusion_value` fields. Implementations that accepted objects or arrays are no longer conformant.

---

## C-005 — OBA:Agent Entity Type Missing from Taxonomy

**Severity:** Critical (P0)  
**Affected section(s):** §2.1 Organizational, §1.8.3 Task Claim  
**Type:** Addition (two insertions)  
**Source finding:** OBA-006-A Finding 1.8

### Current normative text

The §2.1 Organizational table ends with:

> | `OBA:Person` | An individual human: employee, contractor, or advisor. |

R28 states:

> `[R28]` The `subject_entity` of a Task Claim MUST reference the Entity KO representing the requesting agent.

### Replacement normative text

**Addition 1:** Insert the following row at the end of the §2.1 Organizational table, after the `OBA:Person` row:

> | `OBA:Agent` | An autonomous software agent registered in an OBA Brain with a defined capability set, domain scope, and lifecycle managed via an Agent Specification (§14.1). |

**Addition 2:** Insert the following requirement immediately after `[R28]` in §1.8.3:

> `[R28a]` The Entity KO referenced by `subject_entity` in a Task Claim MUST have `entity_type: OBA:Agent`. A Task Claim whose `subject_entity` references an Entity KO with any other `entity_type` MUST be rejected by the Write Gate at Step 5.

### Rationale

R28 requires a Task Claim's `subject_entity` to reference "the Entity KO representing the requesting agent," but no `OBA:Agent` entity type exists in the Core Entity Type Taxonomy. An entity type used in a normative requirement must be defined in the taxonomy; without it, the constraint in R28 is unenforceable (OBA-006-A Finding 1.8).

### Backward compatibility impact

Agents currently represented as `OBA:System` or `OBA:Person` entity types must have their Entity KOs migrated to `entity_type: OBA:Agent`. Task Claims whose `subject_entity` references a non-Agent entity type will be rejected after this correction. Migration tooling is required for Brains that used agent proxies of other entity types.

### Conformance impact

**Level: Core (Level 1)** (taxonomy addition) and **Level: Protocol (Level 2)** (R28a adds a new Write Gate constraint). Adds one new core entity type and one new MUST requirement. All Task Claims must satisfy R28a to be conformant.

---

## C-006 — Write Gate No-Action Path Removed Without Replacement

**Severity:** Critical (P0)  
**Affected section(s):** §7.1, §7.4, §6.1  
**Type:** Addition (three insertions)  
**Source finding:** OBA-006-A Finding 2.1

### Current normative text

**§7.1 Step 1 — Intent Classification, Output line:**

> **Output:** `intent: create | update_existing`

**§7.4 Step 4 Action Classification table** (last row):

> | Update to existing ko_id | UPDATE existing KO |

**§6.1 write() WriteResult definition:**

> ```
> action: WriteAction, # one of: created | updated | superseded | disputed
> ```

### Replacement normative text

**Amendment 1:** Replace the §7.1 Output line with:

> **Output:** `intent: create | update_existing | no_action`

**Amendment 2:** Add the following row at the end of the §7.4 Action Classification table, after "Update to existing ko_id":

> | Same entity + same period + same predicate + same object value (within tolerance) + same confidence | NO_ACTION — identical KO already active |

Add the following paragraph immediately after the Action Classification table in §7.4:

> When the action classification is `no_action`, the Write Gate MUST NOT perform any write operation or emit any event. The Write Gate MUST return a WriteResult with `action: no_action` and `ko_id` set to the identifier of the existing, already-active KO. This outcome is distinct from an `updated` action: no version is created and no `KOUpdated` event is emitted.

**Amendment 3:** Replace the `action` comment line in §6.1 WriteResult with:

> ```
> action: WriteAction, # one of: created | updated | superseded | disputed | no_action
> ```

### Rationale

The `no_action` path existed in Phase 3 and was removed in OBA-005 without a replacement. Duplicate writes (an identical KO already active) have no defined Write Gate outcome. Without it, one implementation routes to `updated` (creating a spurious new version), another routes to `created` (duplicate error), and a third returns an error. All three behaviors differ and none are correct for an exact duplicate (OBA-006-A Finding 2.1).

### Backward compatibility impact

Callers that inspect `action: created` after every successful write may receive `action: no_action` when writing a duplicate. Callers should handle `no_action` as a success indicator, not an error. No schema change; no migration required for existing KOs.

### Conformance impact

**Level: Protocol (Level 2)**. Adds a new value to the WriteAction enum and a new Write Gate path. Implementations that currently return any other result for exact-duplicate writes are no longer conformant.

---

## C-007 — R97 vs R81 Concurrency Contradiction

**Severity:** Critical (P0)  
**Affected section(s):** §6.12, R81, R82, §7.9, R97  
**Type:** Replacement (two requirements)  
**Source finding:** OBA-006-A Finding 1.3

### Current normative text

**R81:**

> `[R81]` Across concurrent Agent Sessions, OBA provides **eventual consistency**: a KO written by Agent A may not be immediately visible to Agent B's concurrent `read()` call. The maximum lag between commitment and cross-session visibility is implementation-defined and MUST be declared in the Brain's `_governance/oba-manifest.md`.

**R82:**

> `[R82]` The Write Gate's deduplication and conflict detection steps (§7.2–§7.3) MUST account for the consistency window. When two agents concurrently write conflicting Claims, the second Write Gate to complete MUST detect the conflict and route to the DISPUTED path.

**R97:**

> `[R97]` When two concurrent Write Gate executions attempt to write conflicting Claims (same `subject_entity` + `predicate`), the implementation MUST ensure exactly one of the following outcomes:
> 1. One write succeeds and the other is rejected with a `ConflictDetected` error (optimistic locking).
> 2. Both writes succeed, and Step 3 of the second Write Gate correctly detects the first write and routes to the DISPUTED path.
>
> A silent loss of either write is not permitted.

### Replacement normative text

**Replace R81 in its entirety with:**

> `[R81]` Within a single Brain, OBA provides **write serialization**: every committed write MUST be visible to all subsequent Write Gate executions before those executions reach Step 2 (Deduplication). That is, when Write Gate execution B begins Step 2, any write committed by Write Gate execution A before B started MUST be visible to B's deduplication and conflict detection search. Read operations (`read()`, `query()`, `search()`, `traverse()`, `history()`, `subgraph()`) MAY be eventually consistent. The maximum read lag MUST be bounded and MUST be declared in the Brain's `_governance/oba-manifest.md`. The declared maximum read lag MUST NOT exceed 30 seconds.

**Replace R82 in its entirety with:**

> `[R82]` The write serialization guarantee in R81 applies specifically to Write Gate Steps 2 and 3. An implementation MAY use locking, optimistic concurrency control, serializable transactions, or any other mechanism that ensures Write Gate Step 2 observes all previously committed writes.

**Replace R97 in its entirety with:**

> `[R97]` Under the write serialization guarantee established by R81, when two concurrent Write Gate executions attempt to write conflicting Claims (same `subject_entity` + `predicate`), the second Write Gate MUST observe the first write at Step 2 and MUST route to the DISPUTED path per Step 3. Optimistic locking that rejects the second write with `ConflictDetected` is also acceptable, provided the caller retries. A silent loss of either write is not permitted under any implementation.

### Rationale

R81 (eventual consistency for all operations) and R97 (conflict detection requires the second Write Gate to observe the first write) directly contradict each other: eventual consistency allows the second write to be committed without observing the first, making correct conflict detection impossible. The correction resolves this by scoping eventual consistency to read operations only and requiring write serialization for the Write Gate path specifically (OBA-006-A Finding 1.3).

### Backward compatibility impact

Implementations that used fully eventual consistency for all operations (including Write Gate) must change their write path to serialize writes. Implementations that already use write-serialized databases (e.g., relational databases with `SERIALIZABLE` isolation, or append-only git with serial commits) are unaffected. This is a behavioral constraint change for eventually-consistent distributed storage implementations.

### Conformance impact

**Level: Protocol (Level 2)**. Changes the consistency model from "fully eventual" to "read-eventual, write-serialized." Implementations that permit concurrent, unordered Write Gate executions without a serialization mechanism are no longer conformant.

---

## C-008 — Erasure Protocol Conflicts with Evidence Immutability

**Severity:** Critical (P0)  
**Affected section(s):** §1.6 Evidence KO (R18), §11.4 Erasure Protocol (R121–R124)  
**Type:** Addition (R18a) + Amendment (§11.4 step 3)  
**Source finding:** OBA-006-A Finding 1.4

### Current normative text

**R18:**

> `[R18]` Evidence KOs MUST be treated as immutable after commitment. The Write Gate MUST reject any update that modifies `content_hash`, `raw_ref`, `captured_at`, or `captured_by` on an existing Evidence KO.

**§11.4 Erasure Protocol, Step 3:**

> 3. Replace the body of `X` with an erasure tombstone (all fields except `ko_id`, `ko_type`, `status`, `committed_at`, and `authoritative_role` are replaced with `[ERASED]`).

### Replacement normative text

**Addition 1:** Insert the following requirement immediately after `[R18]` in §1.6:

> `[R18a]` The immutability constraint in R18 is suspended for Evidence KOs when both of the following conditions hold: (1) the Brain has an active Compliance Plugin declaring PII handling requirements (`contains_pii: true`), AND (2) a valid erasure request has been processed per the Erasure Protocol (§11.4). In this case only, the fields `content_hash`, `raw_ref`, `captured_at`, and `captured_by` MAY be replaced with the string `"[ERASED]"`. After erasure, `content_hash` MUST be set to the SHA-256 of the UTF-8 encoding of the string `[ERASED]` (hex value: `f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8`). The `evidence_type` and `default_weight` fields MUST be preserved. Outside of this defined erasure procedure, R18 holds without exception.

**Amendment 2:** Replace §11.4 Erasure Protocol Step 3 with:

> 3. Replace the body of `X` with an erasure tombstone. For non-Evidence KOs: all fields except `ko_id`, `ko_type`, `status`, `committed_at`, and `authoritative_role` are replaced with `[ERASED]`. For Evidence KOs: only the PII-bearing fields (`content_hash`, `raw_ref`, `captured_at`, `captured_by`) are replaced with `[ERASED]` per R18a; `evidence_type` and `default_weight` are preserved.

### Rationale

R18 declares Evidence KOs to be immutable after commitment. §11.4's Erasure Protocol instructs the system to overwrite KO fields with `[ERASED]` tombstones. These two requirements directly contradict each other for Evidence KOs containing PII. The correction introduces R18a as an explicit, narrowly scoped exemption to R18, activated only within the Erasure Protocol and only for PII-designated Brains (OBA-006-A Finding 1.4).

### Backward compatibility impact

No schema change. No migration required. The correction adds a carve-out that legitimizes what the Erasure Protocol already requires. Implementations that previously refused to erase Evidence KOs citing R18 must now comply with the Erasure Protocol when conditions in R18a are met.

### Conformance impact

**Level: Governance (Level 3)**. Modifies the Evidence immutability requirement with a scoped exception. Adds a new MUST requirement (R18a). Implementations with `contains_pii: true` must implement the R18a erasure procedure.

---

## C-009 — Trust Formula Undefined for Entity KOs

**Severity:** High (P0)  
**Affected section(s):** §10.2 Trust Computation  
**Type:** Replacement  
**Source finding:** OBA-006-A Finding 1.5, OBA-006-B CA-003

### Current normative text

The §10.2 trust formula block:

> ```
> trust(ko, context) = (
>   authority(ko.authoritative_role)  × 0.30 +
>   evidence_quality(ko.provenance)   × 0.35 +
>   freshness(ko, context.query_date) × 0.20 +
>   consistency(ko, context)          × 0.15
> )
> ```
>
> Where:
> - `authority()` maps the `authoritative_role`'s authority level to [0.0, 1.0]: level 1 → 1.0; level 5 → 0.2
> - `evidence_quality()` is the mean of the default weights of all referenced Evidence KOs (§1.6)
> - `freshness()` is `max(0, 1.0 - elapsed_time / expected_validity_window)` 
> - `consistency()` is 1.0 if no active CONTRADICTS relationships exist; decremented by 0.2 per active contradiction

### Replacement normative text

Replace the §10.2 trust formula block (the code block and the four bullet points) with the following:

> Trust is computed using one of two formulas depending on the KO type.
>
> **Formula A — for `claim` and `inference` KOs:**
> ```
> trust(ko, context) =
>   authority(ko.authoritative_role)  × 0.30 +
>   evidence_quality(ko.provenance)   × 0.35 +
>   freshness(ko, context.query_date) × 0.20 +
>   consistency(ko, context)          × 0.15
> ```
>
> **Formula B — for `entity`, `relationship`, and `evidence` KOs:**
> ```
> trust(ko, context) =
>   authority(ko.authoritative_role)  × 0.45 +
>   freshness(ko, context.query_date) × 0.30 +
>   consistency(ko, context)          × 0.25
> ```
>
> Where:
> - `authority()` maps the `authoritative_role`'s authority level to [0.0, 1.0]: level 1 → 1.0; level 5 → 0.2
> - `evidence_quality()` is the mean of the `default_weight` values of all Evidence KOs referenced in `provenance.evidence_refs`. When `provenance.evidence_refs` is empty, `evidence_quality()` is 0.0.
> - `freshness()` is `max(0, 1.0 - elapsed_time / expected_validity_window)` where `elapsed_time` is measured from `committed_at` to `context.query_date`
> - `consistency()` is 1.0 if no active CONTRADICTS relationships exist on `ko`; decremented by 0.2 per active CONTRADICTS relationship to a minimum of 0.0
>
> Formula B preserves the relative weighting of the three non-evidence components across the full [0.0, 1.0] range. The `evidence_quality` component is omitted for KO types that are prohibited from carrying a `provenance` block (R10).

### Rationale

The single trust formula uses `evidence_quality(ko.provenance)` but R10 forbids Entity KOs from carrying a `provenance` block. Entity KOs have no `provenance`, so `evidence_quality()` is undefined for them. Three implementations independently converge on three different behaviors for Entity KO trust scoring — resulting in different search rankings for the same entity across conformant implementations (OBA-006-B CA-003).

### Backward compatibility impact

No schema change. No migration required. Changes retrieval scoring for `entity`, `relationship`, and `evidence` KOs. `claim` and `inference` KO scores are unchanged. Systems that previously defaulted `evidence_quality = 0` for Entity KOs will observe slightly higher trust scores for those KOs under Formula B.

### Conformance impact

**Level: Protocol (Level 2)**. Replaces R108's single formula with two typed formulas. All implementations must use the correct formula per KO type.

---

## C-010 — Write Gate Step 5 Incomplete; R23 Creates Recursive Write

**Severity:** High (P0)  
**Affected section(s):** §7.5 Step 5, §1.7 R23, §9.1 Core Knowledge Events  
**Type:** Amendment (Step 5 list) + Replacement (R23) + Addition (new event)  
**Source finding:** OBA-006-A Findings 1.9, 1.10

### Current normative text

**§7.5 Step 5 process list ends with:**

> - Subtype-specific constraints (§1.8) are satisfied.

**R23:**

> `[R23]` An Inference KO MUST NOT be committed if its computed `confidence` is less than 0.40. Instead, the Write Gate MUST produce a KnowledgeGap Claim (§1.8.1) assigned to the inferring agent's Domain Steward.

### Replacement normative text

**Amendment 1:** Add the following two bullet points to the §7.5 Step 5 process list, immediately after "Subtype-specific constraints (§1.8) are satisfied.":

> - R15 compliance: for Claim KOs, `confidence` is within the range permitted for the declared `provenance.level` (L1: ≥ 0.80; L2: ≥ 0.60; L4: ≤ 0.65; L3: follows §10.1 propagation rules).
> - R22 compliance: for Inference KOs, `confidence` follows the formula for the declared `reasoning_type` (`deductive`: product of premise confidence values; `inductive`: ≤ min(premise confidence values) + 0.15).
> - R23 gate: for Inference KOs, `confidence` MUST be ≥ 0.40 (see R23 below for the rejection procedure when this constraint is not satisfied).
> - Predicate registration (see also C-011): for Claim KOs, `predicate` MUST match a registered Domain Glossary entry for `ko.domain`.

**Amendment 2:** Replace R23 in its entirety with:

> `[R23]` If the `ko_type` is `inference` and the Write Gate computes or receives `confidence < 0.40` during Step 5, the Write Gate MUST NOT commit the Inference KO. The Write Gate MUST instead:
> 1. Reject the write with a `WriteGateRejection` containing `step: 5`, `reason: "inference_confidence_below_floor"`, and `suggestions: ["Consider creating a KnowledgeGap Claim with gap_source: inferred_rejection via the claiming agent's next write operation."]`.
> 2. Emit a `KnowledgeGapSuggested` event (see §9.1) with payload: `{ agent_id: ko.inferred_by, subject_entity: ko.subject_entity, premises: ko.premises, rejected_confidence: ko.confidence }`.
>
> The creation of a KnowledgeGap Claim KO from this event is the responsibility of the triggering agent or the Brain's operational monitoring tooling. The Write Gate MUST NOT auto-create any KO as a side effect of a rejection.

**Amendment 3:** Add the following row to the §9.1 Core Knowledge Events table, after the `SessionEnded` row:

> | `KnowledgeGapSuggested` | Inference Write Gate rejection (confidence < 0.40) | `agent_id`, `subject_entity`, `premises: [KoId]`, `rejected_confidence: float` |

### Rationale

Two defects are corrected here. First, Write Gate Step 5 did not enumerate all constraints it was required to enforce (R15 and R22 were not listed), causing Implementor C in CA-004 to omit them entirely (OBA-006-A Finding 1.9). Second, R23's "produce a KnowledgeGap Claim" instruction required the Write Gate to execute an inner `write()` call — a recursive Write Gate invocation with undefined semantics (OBA-006-A Finding 1.10). The replacement routes the auto-creation to an event, preserving the intent without the recursive write.

### Backward compatibility impact

Implementations that relied on the Write Gate auto-creating KnowledgeGap Claims must change to handle the `KnowledgeGapSuggested` event instead. This changes when the KnowledgeGap Claim is created (asynchronously, by the agent, rather than synchronously by the Write Gate) but does not change whether it is created.

### Conformance impact

**Level: Protocol (Level 2)**. Amends the Step 5 validation list (adding three new checks), replaces R23 with an event-based rejection pattern, and adds one new core event. Implementations must implement the `KnowledgeGapSuggested` event and update R23 behavior.

---

## C-011 — Predicate SHOULD → MUST (Glossary Registration Required)

**Severity:** High (P0)  
**Affected section(s):** §1.4 Claim KO, §7.5 Step 5  
**Type:** Replacement (§1.4 predicate constraint) + Addition (§7.5 Step 5)  
**Source finding:** OBA-006-A Finding 1.12, OBA-006-B CA-003, OBA-006-C IOR-003

### Current normative text

**§1.4 Claim KO schema table, `predicate` row:**

> | `predicate` | string | Yes | The predicate (verb phrase) being asserted. SHOULD reference a registered predicate in the Domain Glossary. |

### Replacement normative text

**Amendment 1:** Replace the `predicate` row in the §1.4 Claim KO schema table with:

> | `predicate` | string | Yes | The predicate (verb phrase) being asserted. MUST reference a registered predicate entry in the Domain Glossary for the KO's declared `domain`. The Write Gate MUST reject a Claim KO whose `predicate` value does not match a registered Glossary entry for the KO's domain. To assert a new predicate, the predicate MUST be registered as a Glossary entry before or in the same `bulk_write()` batch as the first Claim that uses it. |

**Amendment 2:** Add the following bullet point to the §7.5 Step 5 process list, immediately after the existing R23 gate bullet (added by C-010):

> - Predicate registration: for Claim KOs (including all subtypes), `predicate` MUST match a registered Domain Glossary entry for `ko.domain`. A Claim with an unregistered predicate MUST be rejected.

### Rationale

Predicate is currently a free-text field. R118 requires at most one active Claim per `(subject_entity, predicate, domain, time_period)` — but deduplication (Step 2) uses lexical matching. Semantically identical predicates with different string representations ("uses Redis" vs. "employs Redis") create two active Claims on the same subject+predicate, violating R118 in practice. Enforcing Glossary registration makes R118 enforceable and closes IOR-003 (OBA-006-C). This is the highest-migration-cost correction in this register; see backward compatibility.

### Backward compatibility impact

**Significant operational impact.** All existing Claim KOs with unregistered free-text predicates will fail Write Gate validation after this correction. Migration procedure: (1) export all distinct `predicate` strings from the Brain; (2) for each, create a Domain Glossary entry mapping the canonical form and any aliases; (3) update Claim KOs with predicate strings that differ from the canonical form to use the canonical Glossary entry term. Migration tooling is required. All new writes after this correction is applied will be blocked until the relevant Glossary entries exist.

### Conformance impact

**Level: Protocol (Level 2)**. Elevates `predicate` from SHOULD to MUST with Write Gate enforcement. Implementations that do not enforce Glossary registration for predicates are no longer conformant.

---

## C-012 — Authority Registry Lacks Write Protection

**Severity:** High (P1 — Security)  
**Affected section(s):** §11.2 Authority Registry, R115  
**Type:** Addition (R115a)  
**Source finding:** OBA-006-A Finding 4.1

### Current normative text

R115:

> `[R115]` Every OBA Brain MUST maintain an Authority Registry in `_governance/authority-registry.md` (or equivalent location for non-Level-1 adapters). The registry MUST be a governed KO subject to the Write Gate.

### Replacement normative text

Insert the following requirement immediately after `[R115]` in §11.2:

> `[R115a]` The Authority Registry MUST be assigned `classification: restricted`. Write access to the Authority Registry is exclusively reserved for callers whose `authoritative_role` has authority_level ≤ 1 (Principal tier) or who hold the Global Brain Steward role. The Write Gate MUST reject any write to the Authority Registry from a caller whose `authoritative_role` has authority_level > 1. No Agent, regardless of its declared `write_domains`, MAY write to the Authority Registry. An attempt by an Agent to write to the Authority Registry MUST be rejected with `AuthorizationError`.

### Rationale

Without access control on the Authority Registry itself, a two-write privilege escalation attack is possible: an agent with write access to the `_governance` domain writes a new entry to the Authority Registry elevating its own role to authority_level 1, then uses that elevated role to write binding Decisions. R115 makes the registry a Write Gate-governed document but does not restrict who may write it. R115a closes this gap (OBA-006-A Finding 4.1).

### Backward compatibility impact

No schema change. No migration required. Implementations that already restrict Authority Registry writes to Principal-level callers are already conformant. Implementations that granted broader write access must update their authorization logic.

### Conformance impact

**Level: Governance (Level 3)**. Adds a new MUST security requirement. All implementations must enforce authority_level ≤ 1 for Authority Registry writes and explicitly block agent writes.

---

## C-013 — Agent Impersonation of Binding Decisions

**Severity:** High (P1 — Security)  
**Affected section(s):** §1.8.2 Decision Claim, R27  
**Type:** Addition (R27a)  
**Source finding:** OBA-006-A Finding 6.3

### Current normative text

R27:

> `[R27]` A Decision Claim MUST have `authoritative_role` set to a role whose authority level is ≤ 2 (i.e., Principal or designated delegate).

### Replacement normative text

Insert the following requirement immediately after `[R27]` in §1.8.2:

> `[R27a]` For Decision Claims with `decision_type: binding`, the Write Gate MUST verify that the caller's `context.identity` is authorized to act on behalf of the declared `authoritative_role`. Specifically: if `context.identity` resolves to an Agent identity (i.e., an Agent Specification exists with `agent_id` matching `context.identity`), the Write Gate MUST reject the write unless the declared `authoritative_role` has authority_level ≥ 3. An Agent MUST NOT write a binding Decision Claim with an `authoritative_role` whose authority_level is 1 or 2. An Agent writing a binding Decision Claim with authority_level 1 or 2 MUST be rejected with `AuthorizationError: agent_cannot_impersonate_binding_authority`.

### Rationale

R27 restricts which roles may be declared on a binding Decision Claim but does not restrict which callers may use those roles. An agent can write a binding Decision Claim with `authoritative_role: principal` (authority_level 1) even though it is an autonomous system. This allows agents to impersonate Principal-level human decisions, violating the foundational OBA principle that agents inform and humans decide (OBA-006-A Finding 6.3, and informing the Foundational Axiom A8 in C-020).

### Backward compatibility impact

Agents currently writing binding Decision Claims attributed to authority_level 1 or 2 roles must change to use authority_level 3+ roles or to record the human decision by having the human as caller. Advisory Decision Claims (`decision_type: advisory`) are unaffected.

### Conformance impact

**Level: Governance (Level 3)**. Adds a new Write Gate constraint for binding Decision Claims. All Write Gate implementations must check caller identity type (agent vs. human) for binding decisions.

---

## C-014 — Authentication Mechanism Permits Replay Attacks

**Severity:** Medium (P1 — Security)  
**Affected section(s):** §5.2, R47  
**Type:** Amendment  
**Source finding:** OBA-006-A Finding 4.4

### Current normative text

R47:

> `[R47]` The mechanism by which a `CallerContext` is established is implementation-defined. Acceptable mechanisms include but are not limited to: OAuth 2.0 bearer tokens, mutual TLS client certificates, API key with HMAC signature, and session tokens issued by a trusted authority. The mechanism MUST be declared in the Brain's `_governance/oba-manifest.md`.

### Replacement normative text

Replace R47 in its entirety with:

> `[R47]` The mechanism by which a `CallerContext` is established is implementation-defined. Acceptable mechanisms include but are not limited to: OAuth 2.0 bearer tokens, mutual TLS client certificates, API key with HMAC signature, and session tokens issued by a trusted authority. The mechanism MUST be declared in the Brain's `_governance/oba-manifest.md`. Authentication mechanisms that use cryptographic signatures MUST include either a nonce or a timestamp in the signed payload. When using timestamps, the implementation MUST reject any request where the signed timestamp differs from the server's current time by more than 60 seconds. Implementations MUST maintain a nonce cache sufficient to detect replays within their authentication token lifetime.

### Rationale

HMAC signatures without replay protection (no nonce, no timestamp) allow a captured request to be replayed indefinitely. A captured Write Gate request could be replayed to commit the same KO multiple times or to keep a session alive past its intended lifetime (OBA-006-A Finding 4.4).

### Backward compatibility impact

Implementations using timeless HMAC signatures (no nonce, no timestamp in the signed payload) must add timestamp or nonce validation. OAuth 2.0 bearer tokens and mTLS certificates are unaffected — they carry their own expiry mechanisms.

### Conformance impact

**Level: Protocol (Level 2)**. Adds anti-replay requirements to the authentication specification. Implementations using timeless signatures must be updated.

---

## C-015 — Event Stream Is a Timing Oracle

**Severity:** Medium (P1 — Security)  
**Affected section(s):** §6.7, R65  
**Type:** Amendment  
**Source finding:** OBA-006-A Finding 2.4

### Current normative text

R65:

> `[R65]` The Read Gate MUST be applied to every event emitted on the stream. Events referencing KOs the subscriber cannot access MUST be withheld.

### Replacement normative text

Replace R65 in its entirety with:

> `[R65]` The Read Gate MUST be applied to every event emitted on the stream. Events referencing KOs the subscriber cannot access MUST be withheld. The event stream MUST NOT reveal the existence of withheld events through sequence numbering gaps, timestamp gaps, or delivery latency patterns. When events are withheld from a subscriber, the stream MUST appear to the subscriber as if those events were never emitted. Implementations that use sequence IDs for at-least-once delivery redelivery tracking MUST assign subscriber-specific sequence IDs that exclude withheld events; global sequence IDs MUST NOT be used in streams where events may be withheld.

### Rationale

When events are withheld due to insufficient clearance, sequence ID gaps in the subscriber's stream are observable. A low-clearance subscriber can count the gaps to infer how many restricted events occurred — a timing oracle that reveals the existence of confidential activity even without exposing its content. Subscriber-specific sequence IDs eliminate this channel (OBA-006-A Finding 2.4).

### Backward compatibility impact

Implementations using global sequence IDs across all subscribers must switch to per-subscriber sequences for filtered streams. Implementations that already use per-subscriber cursors (e.g., timestamp-based `since` parameter without an integer sequence) are unaffected.

### Conformance impact

**Level: Protocol (Level 2)**. Adds anti-timing-oracle requirements to the event stream specification. Global sequence IDs in filtered streams are no longer conformant.

---

## C-016 — SOUL.md Token Limit Is Tokenizer-Relative

**Severity:** High (P2 — Untestability)  
**Affected section(s):** §14.4 SOUL.md Contract, R146  
**Type:** Replacement  
**Source finding:** OBA-006-A Finding 6.1, OBA-006-D Criterion 3

### Current normative text

R146:

> `[R146]` SOUL.md MUST NOT exceed 1500 tokens (as measured by the agent's underlying tokenizer at activation time).

### Replacement normative text

Replace R146 in its entirety with:

> `[R146]` SOUL.md MUST NOT exceed 6000 Unicode code points (scalar values, not bytes). This is the normative constraint for conformance testing and is portable across all implementations and tokenizers. An implementation MAY additionally enforce a token-count limit relative to its underlying model's tokenizer; such a limit is advisory and does not override the normative character limit. The 6000-code-point limit corresponds to approximately 1500–2000 tokens for English prose across common LLM tokenizers. The `soul_max_tokens` field in the Agent Specification (§14.1) is preserved for advisory use; implementations MUST enforce the 6000-code-point limit regardless of the declared `soul_max_tokens` value.

### Rationale

A conformance test cannot verify "1500 tokens as measured by the agent's underlying tokenizer" because tokenization varies by model family — the same text may be 1200 tokens under GPT-4 and 1800 tokens under a smaller model. This makes R146 an untestable MUST, which is a standards defect per OMG and ISO criteria. A Unicode code point count is tokenizer-independent, portable, and exactly testable (OBA-006-A Finding 6.1, OBA-006-D Criterion 3).

### Backward compatibility impact

The character limit (6000 code points ≈ 6000 ASCII characters) is more generous than 1500 tokens for all common LLM tokenizers on English prose. SOUL.md files that were within the old token limit remain within the new character limit in virtually all cases.

### Conformance impact

**Level: Governance (Level 3)**. Replaces a tokenizer-relative measurement with a portable character count. The normative constraint changes from tokens to Unicode code points.

---

## C-017 — Health Log Location Is Untestable

**Severity:** Medium (P2 — Untestability)  
**Affected section(s):** §15.2, R155  
**Type:** Replacement  
**Source finding:** OBA-006-A Finding 1.14, OBA-006-D Criterion 3

### Current normative text

R155:

> `[R155]` Every OBA implementation MUST compute all eight Core Health Metrics at least weekly and commit the results to the Brain's health log (`_governance/health-log.md` or equivalent).

### Replacement normative text

Replace R155 in its entirety with:

> `[R155]` Every OBA implementation MUST compute all eight Core Health Metrics at least weekly and commit the results to the Brain's health log. The health log location MUST be declared in the Brain's `_governance/oba-manifest.md` under the key `health_log_path`. If `health_log_path` is absent from the manifest, the default location is `_governance/health-log.md`. A conformance test for R155 MUST: (1) read `health_log_path` from the manifest (falling back to `_governance/health-log.md` if absent); (2) verify the health log exists at that location; and (3) verify the log contains an entry no older than 8 days.

### Rationale

"Or equivalent" in R155 makes the health log location unknowable to a conformance tester — the tester cannot verify compliance if they cannot locate the log. Requiring declaration in the manifest provides a single, unambiguous lookup point that any tester can use (OBA-006-A Finding 1.14, OBA-006-D Criterion 3).

### Backward compatibility impact

Implementations using `_governance/health-log.md` are unaffected (this is now the explicit default). Implementations using an alternate location must add `health_log_path` to their manifest.

### Conformance impact

**Level: Governance (Level 3)**. Makes R155 testable by requiring the health log location to be declared. Implementations with an alternate location that is not declared in the manifest are no longer conformant.

---

## C-018 — Sixteen Undefined Types in Normative Schemas

**Severity:** High (P3 — Missing Definitions)  
**Affected section(s):** §1.2 (or new §1.9)  
**Type:** Addition (new §1.9 Type Reference section)  
**Source finding:** OBA-006-D Criterion 2

### Current normative text

NONE — this is a pure addition. A new §1.9 section is inserted at the end of §1 (after §1.8.3), before the `# PART II — ONTOLOGY` heading.

### Replacement normative text

Insert the following new section as §1.9:

---

**§1.9 Type Reference**

This section provides normative definitions for all enumerated types referenced in §1–§14 that are not defined elsewhere in this specification. All enumerations are closed unless explicitly stated otherwise.

| Type | Kind | Values |
|------|------|--------|
| `WriteAction` | Enum | `created` — a new KO was committed; `updated` — an existing KO was modified; `superseded` — the write triggered a supersession of an existing KO; `disputed` — the write triggered a dispute on an existing KO; `no_action` — an identical active KO already exists (see C-006). |
| `HandoffStatus` | Enum | `pending` — awaiting acceptance; `accepted` — target has acknowledged; `completed` — target has fulfilled the task; `rejected` — target has declined. |
| `DecisionType` | Enum | `binding` — authoritative and enforced; once committed, all affected parties must comply. `advisory` — recommended, not enforced; compliance is discretionary. |
| `GapSource` | Enum | `declared` — a human explicitly acknowledged this knowledge absence; `inferred_rejection` — an Inference KO was rejected at Step 5 (confidence below floor). |
| `ReasoningType` | Enum | `deductive` — conclusion necessarily follows from premises; confidence is the product of premise confidence values. `inductive` — conclusion is a probable generalization; confidence is agent-declared and MUST NOT exceed min(premises) + 0.15. |
| `EvidenceType` | Enum | `system_trace` — log or telemetry from a running system; `document` — a static artifact (report, spec, contract); `testimony` — a direct first-person statement from a human; `measurement` — a quantitative observation (metric, sensor reading, count). |
| `SearchLevel` | Enum | `L1` — keyword search (exact and prefix); `L2` — hybrid search (keyword + semantic embedding); `L3` — graph-traversal-augmented search; `L4` — combined L2 + L3 with cross-domain synthesis. Each level is a superset of the prior level's capabilities. |
| `AgentType` | Enum | `stream-aligned` — serves a single product or domain value stream; `platform` — provides shared infrastructure to other agents; `enabling` — provides temporary coaching or onboarding capability; `specialist` — handles a specific complex capability for multiple streams. (Inspired by Team Topologies cognitive load model.) |
| `AgentStatus` | Enum | `proposed` — specification committed, awaiting Principal approval; `piloting` — approved for limited operation under evaluation criteria; `active` — all piloting criteria met; fully operational; `deprecated` — retirement trigger satisfied; replacement identified; `retired` — terminal state; no KSPort operations permitted. |
| `SessionOutcome` | Enum | `completed` — agent fulfilled its declared task and closed the session; `failed` — agent encountered an unrecoverable error; `abandoned` — session closed by inactivity timeout or external signal without task completion. |
| `TransactionMode` | Enum | `best_effort` — each KO in a `bulk_write()` batch is written independently; failures are recorded in `failed` but do not stop the batch; `atomic_or_fail` — if any KO fails the Write Gate, the entire batch is rejected and no KOs are persisted. |
| `ConflictMode` | Enum | `skip` — when Write Gate Step 2 finds an exact duplicate, omit the new KO from the write; add its ko_id (or null if unassignable) to `succeeded` with a note; `replace` — force-update the existing KO even if the proposed KO is not strictly newer; `raise` — add the conflicting KO to `failed` with reason `conflict_detected` and continue the batch. |
| `ToolId` | String | An identifier for a registered tool in the Brain's tool registry. Format: `[namespace]:[tool-slug]` where `namespace` is a registered domain slug and `tool-slug` is a kebab-case tool identifier. |
| `KoTypeDomainPair` | String | A colon-separated pair specifying a KO type and domain scope for agent access declarations. Format: `[ko_type]/[domain]`, e.g., `claim/engineering`. The wildcard `*/[domain]` grants access to all KO types in that domain. The wildcard `[ko_type]/*` is not permitted — domain scope must always be explicit. |
| `ProvenanceLevel` | Enum | `L1` — direct observation (system trace or first-hand artifact); `L2` — human report (testimony or secondary artifact); `L3` — inference (derived from other Claims or Inferences); `L4` — assumption (no direct evidence; accepted as a working premise). |
| `SourceType` | Enum | `system_trace` — machine-generated log or telemetry; `artifact` — a document, file, or physical item; `expert_testimony` — first-person report from a recognized domain authority; `peer_testimony` — first-person report from a domain participant (not an authority); `secondary_report` — summary or synthesis of another source; `assumption` — a premise accepted without supporting evidence. |

---

### Rationale

OBA-006-D Criterion 2 identified 16 types used in normative field definitions with no corresponding definition anywhere in OBA-005. An undefined type in a normative schema cannot be tested for conformance and permits incompatible implementations. This correction adds all 16 definitions in a single new section, eliminating all outstanding undefined-type defects.

### Backward compatibility impact

Documentation-only addition. No schema change. No migration required. The definitions formalize what implementations have already independently inferred or assumed; any implementation that matches the definitions is already conformant.

### Conformance impact

**Level: Core (Level 1) through Governance (Level 3)**, depending on which types are used. Adds normative definitions for 16 previously-undefined types. Implementations with incompatible assumptions about any of these types must align with the definitions.

---

## C-019 — Conformance Classes Undefined

**Severity:** High (P3 — Missing Definitions)  
**Affected section(s):** Conformance section  
**Type:** Replacement  
**Source finding:** OBA-006-A Finding 1.11, OBA-006-D Criterion 5

### Current normative text

The full Conformance section:

> The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in IETF RFC 2119.
>
> An implementation is **OBA-conformant** if and only if it satisfies every normative requirement (MUST / MUST NOT / SHALL / SHALL NOT) in this specification.
>
> Normative requirements are numbered `[Rn]` throughout this document and collected in Appendix C.
>
> An implementation that satisfies all normative requirements and all SHOULD recommendations is **OBA-fully-conformant**.

### Replacement normative text

Replace the Conformance section in its entirety with:

---

**Conformance**

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in IETF RFC 2119.

Normative requirements are numbered `[Rn]` throughout this document and collected in Appendix C (which also records each requirement's conformance level). An implementation claiming conformance MUST satisfy all normative requirements at the level(s) it claims.

**Conformance Levels:**

An OBA implementation may conform at one or more of the following levels. Higher levels are supersets of lower levels.

**Level 1 — Core Conformance:** Satisfies all `[Rn]` requirements in Part I (Object Model, §1) and Part II (Ontology, §2–§4). A Core-conformant implementation can read, write, and validate all five Knowledge Object types against their schemas. An implementation claiming Core Conformance MUST NOT claim conformance at Level 2 or Level 3.

**Level 2 — Protocol Conformance:** Satisfies Level 1 and all `[Rn]` requirements in Part III (Protocol, §5–§10). A Protocol-conformant implementation provides the full KSPort interface including all 9 operations, pagination, the Write Gate (all 7 steps), the Knowledge Lifecycle, the Event Model, and the Trust/Confidence computation.

**Level 3 — Governance Conformance:** Satisfies Level 2 and all `[Rn]` requirements in Part IV (Governance, §11–§15). A Governance-conformant implementation maintains the Authority Registry, Domain Stewardship, Agent Model, Agent Lifecycle, SOUL.md contract, and Brain Health metrics.

**Full Conformance:** An implementation is **OBA-conformant** (without qualification) if and only if it satisfies every `[Rn]` requirement in this specification — equivalently, if it achieves Level 3 (Governance Conformance).

**Full Recommendation Compliance:** An implementation is **OBA-fully-conformant** if and only if it satisfies every `[Rn]` requirement and every SHOULD recommendation in this specification.

**Conformance Claims:** An implementation MUST declare its conformance level in its `_governance/oba-manifest.md` under the key `oba_conformance_level` with value `1`, `2`, `3`, or `full`. Claiming a conformance level without satisfying all its requirements is a false conformance claim. Self-declaration is the current mechanism; a certification test suite is a planned future deliverable.

---

### Rationale

The prior Conformance section defined only two levels ("OBA-conformant" and "OBA-fully-conformant") without mapping requirements to levels. Appendix C's summary lines grouped requirements but did not label them by conformance level. This left the conformance model unverifiable and prevented incremental adoption: an organization that implements only the Object Model could not make any valid conformance claim. Tiered levels enable partial adoption, standards body submission, and future test suite design (OBA-006-D Criterion 5).

### Backward compatibility impact

Additive. Implementations that previously claimed "OBA-conformant" must declare `oba_conformance_level: full` in their manifest to preserve the equivalent claim. No existing valid conformant behavior is invalidated.

### Conformance impact

**Cross-level**. Defines the three conformance levels. All implementations must declare their conformance level in the manifest.

---

## C-020 — Foundational Axioms Not Merged into Normative Specification

**Severity:** Medium (P3 — Missing Definitions)  
**Affected section(s):** New Appendix D  
**Type:** Addition  
**Source finding:** OBA-006-A Finding 1.15

### Current normative text

NONE — this is a pure addition. A new Appendix D is appended after Appendix C.

### Replacement normative text

Insert the following as Appendix D at the end of the document, after Appendix C:

---

**# APPENDIX D — OBA Foundational Axioms (Normative)**

The following axioms govern the OBA metamodel design. They are normative in the following sense: RFC proposals that contradict these axioms SHOULD be rejected by the TSC unless a compelling architectural argument for deviation is provided and recorded. These axioms are not `[Rn]` requirements — they cannot be tested by an implementation. They are architectural constraints on the evolution of OBA itself.

**A1 — Knowledge is Bounded.**  
Every Claim has a defined scope (domain), time boundary (`valid_from`, `valid_to`), and context of applicability. Claims without explicit scope and temporal bounds are not organizational knowledge; they are assertions.

**A2 — Trust is Computed.**  
Trust in a Claim derives from evidence quality, source authority, temporal freshness, and internal consistency. Trust is not conferred by assertion alone, regardless of the asserter's authority level.

**A3 — Provenance is Non-Optional.**  
A Claim that cannot trace its origin cannot be audited, corrected, or improved. Provenance is an integrity requirement, not a documentation courtesy. Claims without provenance are claims without accountability.

**A4 — Memory is Typed.**  
Semantic, episodic, and procedural knowledge require different governance, lifecycle, and retrieval strategies. Treating all knowledge as homogeneous text retrieval discards the organizational intelligence contained in structure.

**A5 — Reasoning is Public.**  
Inference chains must be explicit, committed, and auditable. An Inference KO is not a conclusion — it is a committed chain of premises, a declared reasoning type, and a computable confidence score. Hidden reasoning is indistinguishable from assertion.

**A6 — Ownership is Responsibility.**  
Every KO has a named human responsible for its continued accuracy. Orphaned ownership is a governance defect, not an acceptable steady state. Knowledge without an accountable owner degrades silently.

**A7 — Authority is Role-Based.**  
Organizational authority derives from role, not from expertise alone. Both matter; neither is sufficient alone. A Claim by the most expert person in an unauthorized domain carries less authority than one by the designated role.

**A8 — Human Primacy.**  
Agents inform; humans decide. No agent may hold binding decision authority in an OBA Brain. R27a (C-013) is the normative implementation of this axiom.

---

### Rationale

OBA-004 normalization decision O6 required merging Phase 0 principles and Phase 2 axioms into a canonical normative list in OBA-005. This was not done. Without a formal axiom list, RFC authors and TSC reviewers have no stable reference for assessing whether a proposed change is architecturally consistent with OBA's foundational commitments (OBA-006-A Finding 1.15).

### Backward compatibility impact

Additive. No existing requirement changes. No migration required.

### Conformance impact

No change to `[Rn]` requirements. The axioms constrain OBA evolution, not implementation conformance.

---

## New and Modified Requirements Summary

After applying all 20 corrections, the normative requirement count changes as follows:

| Change | Description |
|--------|-------------|
| C-005 adds R28a | The Entity KO referenced by `subject_entity` in a Task Claim MUST have `entity_type: OBA:Agent` |
| C-007 replaces R81 | Write serialization for Write Gate; read-eventual consistency permitted |
| C-007 replaces R82 | Scoped clarification of R81 write serialization mechanism |
| C-007 replaces R97 | Concurrency under write serialization guarantee |
| C-008 adds R18a | Scoped Evidence immutability exemption for Erasure Protocol |
| C-010 replaces R23 | Inference confidence-below-floor: event emission, not recursive write |
| C-012 adds R115a | Authority Registry MUST be `restricted`; agents MUST NOT write to it |
| C-013 adds R27a | Agents MUST NOT write binding Decisions with authority_level 1 or 2 |
| C-014 replaces R47 | Authentication MUST include anti-replay mechanism |
| C-015 replaces R65 | Event stream MUST NOT leak withheld events through sequence gaps |
| C-016 replaces R146 | SOUL.md limit: 6000 Unicode code points (normative), tokens (advisory) |
| C-017 replaces R155 | Health log location MUST be declared in manifest |

**Requirement count: 157 original → 161 after C-005, C-008, C-012, C-013 add four new requirements (R28a, R18a, R115a, R27a). Total: 161.**

No requirements are deleted. R23, R47, R65, R81, R82, R97, R146, R155 are replaced in-place (same requirement number, new text). R28a, R18a, R27a, R115a are inserted adjacent to their parent requirements.

The Appendix C normative requirements index MUST be updated to:
1. Add the `Conformance Level` column per C-019.
2. Add entries for R18a (§1.6), R27a (§1.8.2), R28a (§1.8.3), R115a (§11.2).
3. Update summary lines for R23, R47, R65, R81, R82, R97, R146, R155 to reflect their corrected text.
4. Update the total count to 161.

---

*OBA-006-F — Specification Corrections  
Version 1.0 — Status: Adopted pending TSC ratification  
Applies to: OBA-005 v1.0  
Source: OBA-006-E correction register (20 corrections: 11 P0, 4 P1, 2 P2, 3 P3)*
