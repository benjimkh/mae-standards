# OBA-006-E — Required Corrections Before v1.0 Freeze

**Document type:** Correction Register  
**Purpose:** The minimum set of changes to OBA-005 that must be made before declaring v1.0 as a frozen open standard. Each correction is minimal — fixes the defect without redesigning architecture.  
**Priority:** P0 (specification defects that create incompatible implementations) → P1 (security vulnerabilities) → P2 (untestable requirements) → P3 (missing definitions)  
**Status:** Draft — submitted to TSC for triage

---

## Correction Protocol

Each correction is an RFC candidate. The TSC MUST accept or reject each correction before v1.0 freeze. The "Minimal Correction" for each finding is the text of the proposed RFC change. Larger redesign suggestions from OBA-006-A are not included here — only the minimum text needed to fix the defect.

---

## P0 — Specification Defects (Incompatible Implementations)

### C-001 [Severity: Critical] — inference_depth Base Case
**Source finding:** OBA-006-A Finding 1.1, OBA-006-B CA-001

**Defect:** `inference_depth` for non-Inference KOs is undefined. Write Gate formula `max(depth of premises) + 1` has undefined behavior when premises are Claim KOs.

**Correction:** Add the following sentence to §1.7, immediately after the `inference_depth` row in the Inference KO schema table:

> "For the purposes of this formula, all KO types that are not `inference` have an implicit `inference_depth` of 0."

**Impact:** No schema change. No migration required. Single sentence addition.

---

### C-002 [Severity: Critical] — R52 Grammatical Inversion
**Source finding:** OBA-006-A Finding 1.6

**Defect:** R52 as written grants permission for direct store access rather than forbidding it.

**Correction:** Replace R52 with:

> `[R52]` All components MUST interact with the Knowledge Store exclusively through the KSPort. Direct access to the underlying storage medium, bypassing the KSPort, is prohibited.

**Impact:** No schema change. No migration required. One sentence replacement.

---

### C-003 [Severity: Critical] — Classification Ordering
**Source finding:** OBA-006-A Finding 4.2, OBA-006-B CA-011, OBA-006-C IOR-009

**Defect:** The Classification enum has no normatively defined ordering. R49 ("filter out any KO whose classification exceeds") cannot be interpreted consistently.

**Correction:** Add to §5.1 CallerContext, immediately after the CallerContext attributes table:

> "The `Classification` enum is totally ordered as follows (from lowest to highest): `public` (0) < `internal` (1) < `confidential` (2) < `restricted` (3). In R49 and all other requirements that compare classification levels, the `>` operator MUST use this ordering. A caller with `clearance: C` may access any KO whose `classification` level is ≤ C."

**Impact:** No schema change. No migration required. Single paragraph addition.

---

### C-004 [Severity: Critical] — KoValue Type Definition
**Source finding:** OBA-006-A Finding 1.7

**Defect:** The type `KoValue` used in §1.4 and §1.7 is undefined.

**Correction:** Add to §1.2 Type definitions (after the Duration definition):

> "`KoValue` — A scalar value representing the asserted object of a Claim or conclusion of an Inference. MUST be one of: `string` (UTF-8), `integer` (64-bit signed), `float` (IEEE 754 double-precision), `boolean` (`true` or `false`), ISO 8601 date string, ISO 8601 datetime string. `KoValue` MUST NOT be a JSON object, array, or nested structure. When an asserted value requires a structured representation, use a KoId reference to an Entity KO instead."

**Impact:** Schema clarification. Implementations that currently accept JSON objects as `KoValue` will reject them. Migration needed for any Brain with object-valued Claims.

---

### C-005 [Severity: Critical] — OBA:Agent Entity Type
**Source finding:** OBA-006-A Finding 1.8

**Defect:** R28 requires a Task Claim's subject_entity to reference "the Entity KO representing the requesting agent," but no `OBA:Agent` entity type exists in the Core Entity Type Taxonomy.

**Correction:** Add to §2.1 Organizational:

> | `OBA:Agent` | An autonomous software agent registered in an OBA Brain with a defined capability set, domain scope, and lifecycle managed via an Agent Specification (§14.1). |

Add to §1.8.3 Task Claim constraints:

> `[R28a]` The Entity KO referenced by `subject_entity` in a Task Claim MUST have `entity_type: OBA:Agent`.

**Impact:** Agents now require an Entity KO of type `OBA:Agent`. Existing Brains that used `OBA:System` or `OBA:Person` for agents must migrate agent entity records.

---

### C-006 [Severity: Critical] — Write Gate No-Action Path
**Source finding:** OBA-006-A Finding 2.1

**Defect:** Duplicate writes (identical KO already active) have no defined Write Gate outcome. The "no action" path from Phase 3 was removed without a replacement.

**Correction:** Amend §7.1 Step 1 output:

> "Output: `intent: create | update_existing | no_action`"

Add to §7.4 Step 4 Action Classification table:

> | Same entity + same period + same claim object + same confidence | No action — `no_action` |

Add to §7.4:

> "When intent is `no_action`, the Write Gate MUST return a WriteResult with `action: no_action` and `ko_id` set to the existing KO's identifier. No write is performed and no event is emitted."

Add `no_action` to the WriteAction enum in §6.1.

**Impact:** No schema change. Callers that check for `action: created` after every write may need to handle `action: no_action`.

---

### C-007 [Severity: Critical] — R97 vs R81 Concurrency Contradiction
**Source finding:** OBA-006-A Finding 1.3

**Defect:** R97 requires conflict detection in concurrent writes; R81 permits eventual consistency where concurrent writes may not be visible. These cannot both hold.

**Correction:** Replace R81 with a scoped consistency declaration:

> `[R81]` Within a single Brain, OBA provides **write serialization**: every committed write MUST be visible to all subsequent Write Gate operations before those Write Gates reach Step 2 (Deduplication). Read operations (read(), query(), search(), traverse(), history(), subgraph()) MAY be eventually consistent with a maximum lag declared in the Brain's `_governance/oba-manifest.md`. The maximum read lag MUST NOT exceed 30 seconds.

Amend R97 to clarify it applies only within the write serialization guarantee:

> `[R97]` Within the write serialization guarantee established by R81, when two Write Gate executions attempt to write conflicting Claims, the implementation MUST ensure exactly one of the stated outcomes. Write implementations MAY use locking, optimistic concurrency control, or any other mechanism that satisfies R81's write serialization constraint.

**Impact:** Implementations that used fully eventual consistency (write lag permitted) must change their write path to serialize. Implementations that already serialize writes are unaffected. This is a behavioral constraint change.

---

### C-008 [Severity: Critical] — Erasure vs Evidence Immutability
**Source finding:** OBA-006-A Finding 1.4

**Defect:** R18 (Evidence immutability) directly conflicts with R121 (Erasure Protocol) for Evidence KOs containing PII.

**Correction:** Add to §1.6 Evidence KO after R18:

> `[R18a]` The immutability constraint in R18 is suspended for Evidence KOs where: (1) the Brain has a Compliance Plugin declaring PII handling requirements, AND (2) a valid erasure request has been processed per the Erasure Protocol (§11.4). In this case, the fields `content_hash`, `raw_ref`, `captured_at`, and `captured_by` MAY be replaced with the string `"[ERASED]"`. After erasure, `content_hash` MUST be set to the SHA-256 of the UTF-8 encoding of the string `[ERASED]` (hex: `f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8`). The `evidence_type` and `default_weight` fields are preserved.

Add to §11.4 Erasure Protocol step 3: "For Evidence KOs, the erasure scope is limited to the PII-bearing fields as defined in R18a. Other structural fields are preserved."

**Impact:** No schema change. Adds a carve-out to an existing immutability rule. No migration required.

---

### C-009 [Severity: High] — Trust Formula for Entity KOs
**Source finding:** OBA-006-A Finding 1.5

**Defect:** The trust formula uses `evidence_quality(ko.provenance)` but Entity KOs are prohibited from having a provenance block.

**Correction:** Replace §10.2 trust formula with two separate formulas:

**For Claim and Inference KOs:**
```
trust(ko) = authority(ko.authoritative_role)  × 0.30 +
            evidence_quality(ko.provenance)   × 0.35 +
            freshness(ko, context.query_date) × 0.20 +
            consistency(ko, context)          × 0.15
```

**For Entity, Relationship, and Evidence KOs:**
```
trust(ko) = authority(ko.authoritative_role)  × 0.45 +
            freshness(ko, context.query_date) × 0.30 +
            consistency(ko, context)          × 0.25
```

Add: "The split formula maintains the relative weighting of the remaining components and ensures trust is defined for all KO types."

**Impact:** No schema change. No migration required. Changes retrieval scoring for Entity KOs.

---

### C-010 [Severity: High] — Write Gate Step 5 Must List R15, R22, R23
**Source finding:** OBA-006-A Finding 1.9, 1.10

**Defect:** Write Gate Step 5 (Schema Validation) doesn't list all constraints it enforces. R23's auto-creation behavior doesn't fit the Write Gate's linear protocol.

**Correction, Part A:** Amend §7.5 Step 5 process list to add:
> "- R15 compliance: Claim confidence is consistent with provenance.level (L1: ≥ 0.80; L2: ≥ 0.60; L4: ≤ 0.65)
> - R22 compliance: Inference confidence follows the product formula (deductive) or declared ceiling (inductive)"

**Correction, Part B:** Replace R23 with:

> `[R23]` If the `ko_type` is `inference` and the Write Gate computes `confidence < 0.40` at Step 5, the Write Gate MUST NOT commit the Inference KO. Instead, the Write Gate MUST emit a `KnowledgeGapSuggested` event (see §9.1) containing: `{ agent_id: ko.inferred_by, subject_entity: ko.subject_entity, predicate: ko.predicate_implied_from_premises, rejected_premises: ko.premises }`. The creation of a KnowledgeGap Claim from this event is the responsibility of the Brain's operational monitoring tooling or the triggering agent. The Write Gate returns `WriteGateRejection` with `reason: "inference_confidence_below_floor"` and `suggestions: ["Consider creating a KnowledgeGap Claim with gap_source: inferred_rejection"]`.

Add `KnowledgeGapSuggested` to the Core Knowledge Events table (§9.1).

**Impact:** Changes R23 from auto-creation (recursive write) to event emission (cleaner protocol). Implementations that relied on auto-created KnowledgeGap Claims must now handle the event.

---

### C-011 [Severity: High] — Predicate Must Reference Glossary (MUST, not SHOULD)
**Source finding:** OBA-006-A Finding 1.12, OBA-006-B CA-003

**Defect:** Predicate is a free-text field, making R118 (one active Claim per subject+predicate) unenforceable.

**Correction:** Change §1.4 Claim schema predicate constraint from:
> "SHOULD reference a registered predicate in the Domain Glossary"

to:
> "MUST reference a registered predicate in the Domain Glossary of the KO's declared domain. The Write Gate MUST reject a Claim whose `predicate` value is not a registered Glossary entry. To register a new predicate, create a Glossary entry first."

Add to §7.5 Step 5:
> "- Predicate registration: for Claim KOs, `predicate` MUST match a registered Domain Glossary term."

**Impact:** Significant operational impact. All existing Claims with free-text predicates must have their predicates registered in the Domain Glossary before the Brain is migrated to OBA-005. Migration tooling required.

---

## P1 — Security Vulnerabilities

### C-012 [Severity: High] — Authority Registry Write Protection
**Source finding:** OBA-006-A Finding 4.1

**Defect:** No requirement restricts Authority Registry write access, enabling privilege escalation via a two-write attack.

**Correction:** Add R115a:

> `[R115a]` The Authority Registry (`_governance/authority-registry.md` or equivalent) MUST be assigned `classification: restricted`. Write access to the Authority Registry is reserved exclusively for callers with `authoritative_role` in the Principal or Global Brain Steward tier (authority_level ≤ 1). The Write Gate MUST reject any write to the Authority Registry from a caller whose `authoritative_role` has authority_level > 1. No agent MAY write to the Authority Registry regardless of its declared write_domains.

**Impact:** No schema change. Restricts write access to a specific governance document.

---

### C-013 [Severity: High] — Agent Impersonation of Human Decisions
**Source finding:** OBA-006-A Finding 6.3

**Defect:** An agent can write a binding Decision Claim using a high-authority human role as `authoritative_role`, impersonating a human decision-maker.

**Correction:** Add R27a:

> `[R27a]` For Decision Claims with `decision_type: binding`, the Write Gate MUST verify that the caller's `context.identity` is authorized to act on behalf of the declared `authoritative_role`. Specifically: if `context.identity` is an Agent identity (agent spec exists with agent_id matching), the `authoritative_role` MUST have authority_level ≥ 3. An agent MUST NOT write a binding Decision Claim with `authoritative_role` at authority_level 1 or 2.

**Impact:** Agents can continue to write advisory decisions and to record human decisions (with the human as `created_by`). Agents cannot write binding decisions attributed to Principal-level authority.

---

### C-014 [Severity: Medium] — Replay Attack Protection
**Source finding:** OBA-006-A Finding 4.4

**Defect:** R47 permits authentication mechanisms without replay protection.

**Correction:** Add to R47:

> "Authentication mechanisms that use cryptographic signatures MUST include either a nonce or a timestamp in the signed payload. When using timestamps, the implementation MUST reject requests where the signed timestamp differs from the server's current time by more than 60 seconds."

**Impact:** Implementations using timeless HMAC signatures must add timestamp validation.

---

### C-015 [Severity: Medium] — Event Stream Timing Oracle
**Source finding:** OBA-006-A Finding 2.4

**Defect:** Withheld events are detectable through sequence ID gaps.

**Correction:** Add to R65:

> "The event stream MUST NOT reveal the existence of withheld events through sequence numbering, timestamp gaps, or delivery latency patterns. When events are withheld from a subscriber, the stream MUST present as if those events were never emitted. Implementations using sequence IDs MUST assign subscriber-specific sequence IDs that exclude withheld events."

**Impact:** Implementations that use global sequence IDs must switch to per-subscriber sequence IDs or omit sequence IDs for filtered streams.

---

## P2 — Untestable Requirements

### C-016 [Severity: High] — SOUL.md Token Limit
**Source finding:** OBA-006-A Finding 6.1, OBA-006-D Criterion 3

**Defect:** R146's 1500-token limit is tokenizer-relative and cannot be measured by external conformance testing.

**Correction:** Replace R146 with:

> `[R146]` SOUL.md MUST NOT exceed 6000 Unicode code points. An implementation MAY additionally enforce a token limit relative to its underlying model's tokenizer. The character limit is the normative constraint for conformance testing. The 6000-character limit corresponds to approximately 1500–2000 tokens across most LLM tokenizers for English prose.

**Impact:** Organizations with SOUL.md files between 1500 tokens (in their tokenizer) and 6000 characters are unaffected. Organizations with SOUL.md files between 6000 characters and 1500 tokens (if their tokenizer is very efficient) may need to trim.

---

### C-017 [Severity: Medium] — Health Log Location
**Source finding:** OBA-006-A Finding 1.14, OBA-006-D Criterion 3

**Defect:** R155's "or equivalent" makes the health log location untestable.

**Correction:** Replace the parenthetical in R155 with an explicit alternative specification:

> `[R155]` Every OBA implementation MUST compute all eight Core Health Metrics at least weekly and commit the results to the Brain's health log. The health log location MUST be declared in the Brain's `_governance/oba-manifest.md` under the key `health_log_path`. If `health_log_path` is absent in the manifest, the default location is `_governance/health-log.md`. A conformance test MUST retrieve the `health_log_path` from the manifest and verify the health log's existence and content format at that location.

**Impact:** Implementations must add `health_log_path` to their manifest, or use the default. No behavioral change required.

---

## P3 — Missing Definitions

### C-018 [Severity: High] — 16 Undefined Types
**Source finding:** OBA-006-D Criterion 2

**Defect:** 16 types are used in normative schema definitions but never defined in OBA-005.

**Correction:** Add the following type definitions to §1.2 or a new §1.9 "Type Reference":

| Type | Definition |
|------|-----------|
| `WriteAction` | Enum: `created`, `updated`, `superseded`, `disputed`, `no_action` |
| `HandoffStatus` | Enum: `pending`, `accepted`, `completed`, `rejected` |
| `DecisionType` | Enum: `binding`, `advisory` |
| `GapSource` | Enum: `declared`, `inferred_rejection` |
| `ReasoningType` | Enum: `deductive`, `inductive` |
| `EvidenceType` | Enum: `system_trace`, `document`, `testimony`, `measurement` |
| `SearchLevel` | Enum: `L1`, `L2`, `L3`, `L4` (as defined in §6.4 SearchOptions context) |
| `AgentType` | Enum: `stream-aligned`, `platform`, `enabling`, `specialist` |
| `AgentStatus` | Enum: `proposed`, `piloting`, `active`, `deprecated`, `retired` |
| `SessionOutcome` | Enum: `completed`, `failed`, `abandoned` |
| `TransactionMode` | Enum: `best_effort`, `atomic_or_fail` |
| `ConflictMode` | Enum: `skip` (omit conflicting KO from batch), `replace` (force-update existing KO), `raise` (add to `failed`, continue batch) |
| `ToolId` | String: an identifier for a registered tool in the Brain's tool registry. Format: `[namespace]:[tool-slug]` |
| `KoTypeDomainPair` | String: `[ko_type]/[domain]` — e.g., `claim/engineering` |
| `ProvenanceLevel` | Enum: `L1` (direct observation), `L2` (human report), `L3` (inference), `L4` (assumption) |
| `SourceType` | Enum: `system_trace`, `artifact`, `expert_testimony`, `peer_testimony`, `secondary_report`, `assumption` |

**Impact:** No schema change. Documentation-only addition.

---

### C-019 [Severity: High] — Conformance Classes Definition
**Source finding:** OBA-006-A Finding 1.11, OBA-006-D Criterion 5

**Defect:** Conformance classes referenced in Appendix C are never defined.

**Correction:** Replace the first two paragraphs of the Conformance section with:

> An OBA implementation may conform at one or more of the following conformance levels:
>
> **Level 1 — Core Conformance:** Satisfies all requirements marked `[Rn]` in Part I (Object Model) and Part II (Ontology). Minimum viable conformance. A Core-conformant implementation can read, write, and validate Knowledge Objects.
>
> **Level 2 — Protocol Conformance:** Satisfies Level 1 and all requirements in Part III (Protocol). A Protocol-conformant implementation provides the full KSPort interface including pagination, subgraph, bulk write, and authentication.
>
> **Level 3 — Governance Conformance:** Satisfies Level 2 and all requirements in Part IV (Governance). A Governance-conformant implementation maintains the Authority Registry, Domain Stewardship, Agent Model, and Brain Health metrics.
>
> **Full Conformance:** Satisfies all 157 normative requirements. An implementation claiming "OBA-conformant" without qualification is assumed to be fully conformant.
>
> An implementation that satisfies all requirements at its declared level and all SHOULD recommendations is **[level]-fully-conformant**.

Add a column to Appendix C mapping each [Rn] to its conformance level.

**Impact:** Additive. Enables partial conformance claims, which is required for incremental adoption.

---

### C-020 [Severity: Medium] — Normalization Decision O6: Canonical Axiom List
**Source finding:** OBA-006-A Finding 1.15

**Defect:** OBA-004 required merging Phase 0 principles and Phase 2 axioms into a canonical normative list. Not done.

**Correction:** Add Appendix D — OBA Foundational Axioms (Normative):

> The following axioms govern the design of the OBA metamodel. These axioms are normative in the sense that RFC proposals that contradict them SHOULD be rejected by the TSC unless a compelling architectural argument for deviation is provided.
>
> **A1 — Knowledge is Bounded.** Every Claim has a defined scope (domain), time boundary (valid_from, valid_to), and context of applicability. Claims without explicit boundaries are not organizational knowledge.
>
> **A2 — Trust is Computed.** Trust in a Claim is derived from evidence quality, source authority, temporal freshness, and internal consistency. Trust is not conferred by assertion.
>
> **A3 — Provenance is Non-Optional.** A Claim that cannot trace its origin cannot be audited, corrected, or improved. Provenance is an integrity requirement, not a documentation courtesy.
>
> **A4 — Memory is Typed.** Semantic, episodic, and procedural knowledge require different governance, lifecycle, and retrieval strategies.
>
> **A5 — Reasoning is Public.** Inference chains must be explicit, committed, and auditable. Hidden reasoning is assertion.
>
> **A6 — Ownership is Responsibility.** Every KO has a named human responsible for its continued accuracy. Orphaned ownership is a governance defect.
>
> **A7 — Authority is Role-Based.** Organizational authority derives from role, not expertise. Both matter; neither is sufficient alone.
>
> **A8 — Human Primacy.** Agents inform; humans decide. No agent may hold binding decision authority in an OBA Brain.

**Impact:** Additive. No existing requirement changes.

---

## Corrections Summary

| ID | Priority | Finding | Action Required | Complexity |
|----|---------|---------|----------------|-----------|
| C-001 | P0 | inference_depth base case | One sentence addition | Trivial |
| C-002 | P0 | R52 grammatical inversion | One sentence replacement | Trivial |
| C-003 | P0 | Classification ordering | One paragraph addition | Trivial |
| C-004 | P0 | KoValue undefined | Type definition addition | Small |
| C-005 | P0 | OBA:Agent missing | One table row + one requirement | Small |
| C-006 | P0 | No-action path removed | Three additions to §7 | Small |
| C-007 | P0 | R97 vs R81 contradiction | Two requirement replacements | Medium |
| C-008 | P0 | Erasure vs immutability | One requirement addition + protocol amendment | Small |
| C-009 | P0 | Trust formula for entities | Formula replacement in §10.2 | Small |
| C-010 | P0 | Write Gate Step 5 incomplete + R23 recursion | Step 5 list + R23 replacement | Medium |
| C-011 | P0 | Predicate must reference Glossary | SHOULD → MUST, Write Gate Step 5 | Medium (migration impact) |
| C-012 | P1 | Authority Registry write protection | One requirement addition | Trivial |
| C-013 | P1 | Agent impersonation of decisions | One requirement addition | Small |
| C-014 | P1 | Replay attack protection | R47 amendment | Trivial |
| C-015 | P1 | Event stream timing oracle | R65 amendment | Small |
| C-016 | P2 | SOUL.md token limit portability | R146 replacement | Trivial |
| C-017 | P2 | Health log location testability | R155 amendment | Small |
| C-018 | P3 | 16 undefined types | Type definitions section | Small |
| C-019 | P3 | Conformance classes | Conformance section rewrite | Medium |
| C-020 | P3 | Canonical axiom list | Appendix addition | Small |

**Total corrections: 20**
**P0 (incompatible implementations): 11**
**P1 (security): 4**
**P2 (untestability): 2**
**P3 (missing definitions): 3**

---

## Corrections NOT Included

The following findings from OBA-006-A and OBA-006-B were reviewed and excluded from this correction register because they require either architectural redesign (outside the "minimal correction" scope) or are deferred to future RFCs:

| Finding | Reason for Exclusion |
|---------|---------------------|
| Federation / multi-Brain interoperability (IOR-001–IOR-012) | Requires new protocol specification — not a correction to existing text |
| Relationship cardinality (3.1) | Requires ontology extension — future RFC |
| No formal abstract syntax (D-Criterion 6) | Requires formal metamodel language — future deliverable |
| HTTP binding for KSPort | Separate specification deliverable |
| Conformance test suite | Separate deliverable |
| IPR policy | Legal/organizational requirement, not technical |
| Migration guide (IOR-004, C-008) | Separate deliverable |
| DRAFT state maximum duration | Future governance RFC |
| Knowledge utilization metrics | Future RFC |
| Agent versioning protocol | Future RFC |
| Brain health log format | Future RFC |

These are real gaps but not blockers for v1.0 freeze, given that OBA-005 v1.0 is a normative foundation to be extended via RFCs. The P0–P1 corrections in this register ARE blockers: they represent cases where independent implementations will be incompatible or insecure even if both parties intend to conform.

---

*OBA-006-E — Required Corrections Before v1.0 Freeze  
Version 1.0 — Status: Draft  
20 corrections identified: 11 P0, 4 P1, 2 P2, 3 P3*
