# OBA-006-A — Adversarial Review Report

**Document type:** Adversarial Standards Review  
**Subject:** OBA v1.0 specification corpus (Phase 0–5, OBA-001 through OBA-005)  
**Review stance:** Independent standards review committee. No defense of prior decisions. Objective: prove OBA cannot become an open standard.  
**Status:** Draft — submitted to TSC for triage

---

## Review Scope

Documents reviewed:
- Phase 0 — Research (598 lines)
- Phase 1 — CAOS Gap Analysis
- Phase 2 — First Principles (367 lines)
- Phase 3 — Core Architecture (749 lines)
- Phase 4 — Extension Framework
- OBA-001 — Architecture Review (906 lines)
- OBA-002 — Open Questions
- OBA-003 — Completeness Assessment
- OBA-004 — Preparation and Normalization
- OBA-005 — Core Metamodel Specification (1,706 lines)

OBA-005 is the normative document. Where OBA-005 and prior documents conflict, OBA-005 governs. Findings are categorized as:
- **Specification defects** — OBA-005 contains an error, ambiguity, or impossible requirement
- **Cross-document contradictions** — Prior document contradicts OBA-005, creating migration or philosophical confusion
- **Conformance blockers** — Requirements that cannot be tested by any external validator

Severity: **Critical** (blocks conformance or creates incompatible implementations) / **High** (significant divergence possible) / **Medium** (testability or clarity gap) / **Low** (cosmetic or minor)

---

## SECTION 1 — Internal Consistency Review

### Finding 1.1 — Inference Depth Base Case Is Undefined
**Type:** Specification defect  
**Severity:** Critical  
**Location:** OBA-005 §1.7, Inference KO schema

**Evidence:**
§1.7 defines `inference_depth` as: "Computed by Write Gate: max(depth of premises) + 1."

The `premises` field MUST reference at least two ACTIVE Claim or Inference KOs (R20). Claim KOs and Evidence KOs are valid premises (§1.4 `provenance.derived_from` cites "ACTIVE Claim or Inference KOs"). Neither Claim KOs nor Evidence KOs have an `inference_depth` field in their schemas (§1.4, §1.6). The Universal KO Schema (§1.2) does not define `inference_depth` either.

**Why it is a problem:**
When an Inference KO references two Claim KOs as premises, the Write Gate must compute `max(depth of [claim-1, claim-2]) + 1`. There is no defined "depth" for Claim KOs. The formula has undefined behavior on its first invocation.

**Independent implementation divergence:** Yes. One implementor assumes Claim KOs have implicit depth 0 (reasonable). Another assumes depth 1 (also reasonable). A third throws a validation error. Three incompatible behaviors, all defensible from the spec text.

**Interoperability break:** Yes. An Inference KO created with one implementation's depth computation cannot be validated by another's. R21 (max depth 5) enforces a limit on an undefined quantity.

**Proposed minimal correction:** Add to §1.4 Claim KO schema: `inference_depth` is implicitly 0 for all non-Inference KOs. Amend §1.7: "inference_depth = max(premise.inference_depth for each premise) + 1. Non-Inference premises have implicit inference_depth of 0."

---

### Finding 1.2 — Deductive Confidence Formula: Phase 2 vs OBA-005 Direct Conflict
**Type:** Cross-document contradiction  
**Severity:** Critical  
**Location:** Phase 2 §12 vs OBA-005 §1.7 R22

**Evidence:**

Phase 2 §12 (Reasoning), in the section "Two types of reasoning in OBA":
> "Deductive: Certain conclusions from certain premises. Confidence of conclusion = **min(confidence of premises)**."

OBA-005 §1.7 R22:
> "for `deductive` reasoning, `confidence = product(confidence of all premises)`"

Phase 3 §5.4 (Inference Engine):
> "Compute the output confidence (product of premise confidences, adjusted for reasoning type)"

**Why it is a problem:**
Phase 2 is the declared philosophical foundation of OBA — the document that the architecture says all decisions derive from. Phase 2 explicitly states min-of-premises for deduction. OBA-005 uses product-of-premises, which Phase 3 also uses. These produce substantially different results:

For three premises at confidence 0.90:
- Min formula: confidence = 0.90
- Product formula: confidence = 0.90³ = 0.729

An inference built from five high-confidence premises (0.90 each):
- Min: confidence = 0.90 (a deductively valid inference reads as highly certain)
- Product: confidence = 0.90⁵ = 0.59 (a deductively valid inference reads as barely certain)

The product formula penalizes longer deductive chains even when all premises are high-confidence. This contradicts the philosophical principle that deductive reasoning produces certain conclusions from certain premises.

**Independent implementation divergence:** Yes. An implementor who reads Phase 2 first will implement min. An implementor who reads OBA-005 first will implement product. Both are "following the spec" relative to different documents.

**Proposed minimal correction:** OBA-005 §1.7 must add a normative note: "Note: This supersedes Phase 2 §12 which specified min(premises). The product formula is adopted in OBA-005 to prevent confidence laundering via deep deductive chains." This documents the deliberate departure rather than creating silent confusion.

---

### Finding 1.3 — R97 Directly Contradicts R81 (Concurrency vs. Consistency)
**Type:** Specification defect — impossible requirement  
**Severity:** Critical  
**Location:** OBA-005 §7.9 (R97) vs §6.12 (R81)

**Evidence:**

R81: "Across concurrent Agent Sessions, OBA provides **eventual consistency**: a KO written by Agent A may not be immediately visible to Agent B's concurrent `read()` call."

R97: "When two concurrent Write Gate executions attempt to write conflicting Claims, the implementation MUST ensure exactly one of the following outcomes: (1) One write succeeds and the other is rejected... (2) Both writes succeed, and Step 3 of the **second Write Gate correctly detects the first write** and routes to the DISPUTED path."

**Why it is a problem:**
R81 explicitly permits that Agent B cannot see Agent A's write during concurrent operation. R97 Option 2 requires that the second Write Gate sees the first write. These cannot both be satisfied simultaneously. If R81's eventual consistency window is non-zero, there is a valid execution path where:
1. Agent A commits Claim X at time T
2. Agent B begins Write Gate for contradicting Claim Y at time T+1 (within the consistency window)
3. R81 permits B not to see A's write
4. R97 requires B to detect A's write
5. Contradiction

Neither option in R97 can be guaranteed under the consistency model of R81. This makes the write protocol non-deterministic and the DISPUTED outcome non-guaranteed.

**Independent implementation divergence:** Yes. One implementation serializes all writes (satisfies R97, violates the spirit of R81). Another uses optimistic concurrency (may satisfy R97 option 1 but loses option 2 in the consistency window). Another uses eventual consistency faithfully (satisfies R81, violates R97).

**Interoperability break:** Yes. Two Brains that implement different concurrency models will produce different dispute outcomes for the same sequence of concurrent writes.

**Proposed minimal correction:** Resolve the contradiction explicitly: either (a) restrict R81 to read-only operations (writes are strongly consistent, reads are eventually consistent), or (b) restate R97 to acknowledge the consistency window and specify that option 2 is a best-effort goal within the implementation's declared consistency lag.

---

### Finding 1.4 — Erasure Protocol Directly Conflicts with Evidence Immutability
**Type:** Specification defect — contradictory requirements  
**Severity:** Critical  
**Location:** OBA-005 §1.6 R18 vs §11.4 R121-R122

**Evidence:**

R18: "Evidence KOs MUST be treated as immutable after commitment. The Write Gate MUST reject any update that modifies `content_hash`, `raw_ref`, `captured_at`, or `captured_by` on an existing Evidence KO."

R121: "An OBA Brain that stores information about identifiable natural persons MUST implement the Erasure Protocol."

Erasure Protocol step 3: "Replace the body of [KO] X with an erasure tombstone (all fields except `ko_id`, `ko_type`, `status`, `committed_at`, and `authoritative_role` are replaced with `[ERASED]`)."

An Evidence KO containing PII — e.g., an interview recording identified by `captured_by` (a person's ID) with `raw_ref` pointing to the recording — satisfies both the GDPR trigger condition (contains PII) and the immutability condition (is an Evidence KO). R18 says it cannot be modified. R121 says it must be erased.

**Why it is a problem:**
GDPR Article 17 (Right to Erasure) is a legal requirement in all EU jurisdictions. OBA claims to address this (OBA-003 identified it as a blocking primitive). The Erasure Protocol was added to OBA-005 to resolve it. But R18's immutability constraint blocks the resolution. An Evidence KO cannot be simultaneously immutable (R18) and erasable (R121).

**Independent implementation divergence:** Yes. One implementor applies erasure to all KOs including Evidence (GDPR compliance, violates R18). Another treats Evidence as exempt from erasure (satisfies R18, violates GDPR). Both claim OBA conformance.

**Proposed minimal correction:** Add to §1.6: "Evidence KOs that are flagged as containing PII (`contains_pii: true`) are exempt from the immutability constraint specifically for the fields erased by the Erasure Protocol (§11.4). The `content_hash`, `raw_ref`, `captured_at`, and `captured_by` fields of a PII-flagged Evidence KO MAY be replaced with `[ERASED]` by the Erasure Protocol. The `content_hash` after erasure MUST be set to the SHA-256 of the literal string `[ERASED]`."

---

### Finding 1.5 — Trust Formula Is Undefined for Entity KOs
**Type:** Specification defect — undefined behavior  
**Severity:** High  
**Location:** OBA-005 §10.2, trust formula

**Evidence:**

§10.2 trust formula: `trust(ko, context) = authority(ko.authoritative_role)×0.30 + evidence_quality(ko.provenance)×0.35 + freshness(ko, context.query_date)×0.20 + consistency(ko, context)×0.15`

R10: "An Entity KO MUST NOT carry a `provenance` block."

The formula includes `evidence_quality(ko.provenance)`. For Entity KOs, `ko.provenance` does not exist (R10 forbids it). The formula's second term is undefined for all Entity KOs.

§10.3 (retrieval scoring) uses `trust(ko, context)` as the trust component. Since `search()` and `query()` return Entity KOs, trust scoring is required for all KO types.

**Independent implementation divergence:** Yes. Implementation A treats `evidence_quality(null) = 0.0` (entity trust is penalized 35 points). Implementation B treats `evidence_quality(null) = 0.5` (neutral, not penalized). Implementation C throws a runtime error. Three incompatible search ranking behaviors.

**Interoperability break:** Yes. Entity KO search rankings will differ between implementations. A search for "the Engineering team" could return entirely different orderings on conformant systems.

**Proposed minimal correction:** Amend §10.2: "For KOs whose `ko_type` is `entity`, `evidence_quality` is computed as: if the entity has at least one supporting Claim KO with `provenance.level = L1`, use the mean weight of those Claims' evidence; otherwise use 0.70 as a default. For non-Claim KOs, the formula collapses to: trust(entity) = authority(...)×0.40 + freshness(...)×0.30 + consistency(...)×0.30."

---

### Finding 1.6 — R52 Is Grammatically Inverted
**Type:** Specification defect — invalid normative statement  
**Severity:** High  
**Location:** OBA-005 §6, R52

**Evidence:**

R52: "No component MUST interact with the Knowledge Store directly, bypassing the KSPort."

This sentence, parsed per RFC 2119, states that there is no requirement for any component to interact directly with the Knowledge Store. This is the opposite of the intent. "No component MUST X" = "it is not required that any component do X" — it explicitly permits direct access.

The intent is clearly "No component may interact directly, bypassing the KSPort" — i.e., direct access is forbidden.

**Independent implementation divergence:** Yes. A strict RFC 2119 reader implements direct store access and claims conformance (R52 doesn't prohibit it, just says it's not required). An intent reader prohibits direct access. Incompatible implementations, both technically defensible.

**Proposed minimal correction:** Replace with: "All components MUST interact with the Knowledge Store exclusively through the KSPort. Direct access to the underlying storage — bypassing the KSPort — is prohibited."

---

### Finding 1.7 — KoValue Type Is Never Defined
**Type:** Specification defect — undefined type  
**Severity:** High  
**Location:** OBA-005 §1.4 (Claim), §1.7 (Inference)

**Evidence:**

§1.4 Claim schema: `object: KoValue | KoId | null`
§1.7 Inference schema: `conclusion_value: KoValue | KoId | null`

The type `KoValue` is not defined anywhere in OBA-005. It is not in the Universal KO Schema type definitions (§1.2), not in Terms and Definitions, not in any appendix.

**Why it is a problem:**
The `object` field of a Claim is the asserted value — the most important field in the claim schema. An implementation that does not know what types `KoValue` permits cannot validate whether a Claim's `object` is schema-compliant. Two implementations could accept entirely different value types (strings only, JSON primitives, arbitrary JSON, binary) and both claim conformance.

**Independent implementation divergence:** Yes, definitionally. The type is undefined; implementations must guess.

**Proposed minimal correction:** Add to §1.2 type definitions: "`KoValue` — A scalar or structured value representing the asserted object of a Claim. MUST be one of: `string`, `integer`, `float`, `boolean`, ISO 8601 date string, ISO 8601 datetime string, or a JSON object containing only these scalar types at the top level. `KoValue` MUST NOT be a nested KoValue or a recursive structure."

---

### Finding 1.8 — OBA:Agent Entity Type Is Missing
**Type:** Specification defect — forward reference to undefined type  
**Severity:** High  
**Location:** OBA-005 §1.8.3 R28, §2 Core Entity Type Taxonomy

**Evidence:**

R28: "The `subject_entity` of a Task Claim MUST reference the Entity KO representing the requesting agent."

The Agent Specification (§14.1) defines agents as first-class entities in the Brain. But the Core Entity Type Taxonomy (§2) contains no `OBA:Agent` type. The taxonomy has: Organization, Team, Role, Person (Organizational); Product, Service, System, Process (Operational); Decision, Risk, Objective, Constraint, Vision, Mission, Value, Driver, Assumption (Decisional); Event, Meeting, Incident, Period (Temporal); KnowledgeGap (Knowledge).

Agents are not humans (`OBA:Person`) and not technical systems (`OBA:System`). A PA (personal assistant) AI agent is neither a Person nor a System in any standard ontological sense. The spec cannot satisfy R28 without a valid entity type for agents.

**Independent implementation divergence:** Yes. Implementation A uses `OBA:System` for agents. Implementation B uses `OBA:Person`. Implementation C creates an extension type `brain:Agent`. All are defensible workarounds. None are interoperable.

**Proposed minimal correction:** Add to §2.1 Organizational: `OBA:Agent` — An autonomous software agent registered in an OBA Brain, with a defined capability set, domain, and lifecycle.

---

### Finding 1.9 — Write Gate Step 5 Does Not List All Validated Constraints
**Type:** Specification defect — incomplete protocol specification  
**Severity:** High  
**Location:** OBA-005 §7.5 (Step 5) vs R15, R22, R23

**Evidence:**

Step 5 (Schema Validation) lists what is validated: required fields, types, IdentityRefs, DomainRefs, `confidence` range, `valid_from ≤ valid_to`, subtype constraints.

Step 5 does NOT list:
- R15: confidence must be consistent with provenance.level (L1 ≥ 0.80, L2 ≥ 0.60, L4 ≤ 0.65)
- R22: Inference confidence must follow the product/inductive formula
- R23: Inference confidence < 0.40 MUST cause the Write Gate to create a KnowledgeGap instead of rejecting

R23 is particularly problematic: it says "the Write Gate MUST produce a KnowledgeGap Claim." But the Write Gate steps describe a linear pass-or-reject protocol. There is no step in §7.1–7.7 that creates a new KO as a side effect. R23 creates a write-within-a-write that doesn't fit the Write Gate's structure. Which step performs this? Who calls `write()` recursively for the KnowledgeGap? What happens if that recursive write also fails the Write Gate?

**Independent implementation divergence:** Yes. Implementation A validates R15/R22 in Step 5 (consistent with intent). Implementation B validates them in Step 7 just before persistence (reachable from spec text). Implementation C doesn't validate them at all (not listed in Step 5). For R23, no implementation can correctly implement it without additional protocol specification.

**Proposed minimal correction:** Amend Step 5 to explicitly list R15 and R22 as validation checks. For R23: add a new Step 5b: "Inference Confidence Routing — if `ko_type` is `inference` and the computed confidence is < 0.40, the Write Gate MUST NOT reject the write. Instead, it MUST create a KnowledgeGap Claim on the same subject_entity and predicate, with `gap_source: inferred_rejection` and `provenance.derived_from` referencing the rejected Inference's premises, and commit that KnowledgeGap via a recursive write() call. The rejected Inference MUST NOT be persisted."

---

### Finding 1.10 — R23's Recursive Write Creates a Deadlock Risk
**Type:** Specification defect — undefined recursion  
**Severity:** High  
**Location:** OBA-005 R23

**Evidence:**

R23 says: "the Write Gate MUST produce a KnowledgeGap Claim." This means the Write Gate itself calls `write()` again, which triggers the full Write Gate protocol again, which could in theory trigger another R23 check, etc.

More immediately: the KnowledgeGap Claim created by R23 must pass through the Write Gate. The Write Gate for this KnowledgeGap Claim will run Step 2 (Deduplication) and may find an existing KnowledgeGap for the same subject/predicate. It will run Step 3 (Conflict Detection). If `atomic_or_fail` mode is active in an enclosing `bulk_write()`, and this recursive Write Gate fails, does the outer `bulk_write()` fail atomically? The spec does not define recursive Write Gate behavior or whether Write Gate calls can be nested.

**Proposed minimal correction:** Either (a) remove the auto-creation behavior from R23 and replace with an event emission (`KnowledgeGapSuggested`) that an external process handles, or (b) specify that R23's auto-creation bypasses the Write Gate's deduplication and schema steps (using internal authority) to avoid recursion.

---

### Finding 1.11 — Conformance Levels Referenced but Never Defined
**Type:** Specification defect — undefined conformance structure  
**Severity:** High  
**Location:** OBA-005 Conformance section, Appendix C

**Evidence:**

The Conformance section defines two levels: "OBA-conformant" (satisfies all MUST/SHALL requirements) and "OBA-fully-conformant" (also satisfies all SHOULD requirements). Appendix C's requirements table includes a column noting "conformance level affected: Core | Governance | Intelligence | Enterprise | Extension-specific."

These five conformance levels (Core, Governance, Intelligence, Enterprise, Extension-specific) are referenced in Appendix C but are never defined anywhere in OBA-005. What requirements are in each level? What does it mean to be "Core conformant" vs "Governance conformant"? Can an implementation be Governance-conformant without being Core-conformant?

**Why it is a problem:**
For ISO, OMG, OASIS, or Open Group submission, conformance classes must be fully defined with explicit requirement sets. Without this, any certification claim is meaningless.

**Proposed minimal correction:** Add §0.1 Conformance Classes to the Conformance section, defining which requirements belong to each conformance class and what minimum subset an implementation must satisfy to claim each class.

---

### Finding 1.12 — Predicate Field Is Free Text: Source-of-Truth Rule Is Unenforceable
**Type:** Specification defect — fundamental unenforceable constraint  
**Severity:** High  
**Location:** OBA-005 §1.4, §11.3 R118

**Evidence:**

§1.4 Claim schema: `predicate: string — The predicate (verb phrase) being asserted. SHOULD reference a registered predicate in the Domain Glossary.`

R118: "For any combination of (`subject_entity`, `predicate`, `domain`, time period), there MUST be at most one KO in `active` status."

OBA-001 identified this problem (§6, weakness): "The `predicate` field is typed as 'verb phrase' (a free-text string), not as a controlled vocabulary. This means two agents could write the same claim with predicates 'uses Redis' and 'employs Redis as cache' — semantically identical, but structurally distinct, defeating deduplication at the predicate level."

This problem remains in OBA-005. The SHOULD (not MUST) for Domain Glossary registration of predicates means R118's constraint is not computationally enforceable. Two semantically identical claims with different predicate strings are not detectable as duplicates by any deterministic algorithm (short of full LLM semantic comparison, which is not specified and produces non-deterministic results).

**Independent implementation divergence:** Yes. Level 1 implementations use exact string matching for deduplication (no semantic equivalence). Level 2+ implementations may use semantic similarity. Two conformant implementations will produce different deduplication outcomes for the same pair of Claims.

**Proposed minimal correction:** Either (a) require predicates to reference registered Domain Glossary terms (change SHOULD to MUST) and specify that the Write Gate MUST reject Claims with unregistered predicates, or (b) acknowledge in R118 that predicate matching is limited to exact string matching and that semantic equivalence detection is an extension capability, not a core requirement.

---

### Finding 1.13 — Tier Field Has No Governing Semantics
**Type:** Specification defect — required field without operational definition  
**Severity:** Medium  
**Location:** OBA-005 §1.2, Appendix A

**Evidence:**

The Universal KO Schema defines `tier: integer (0–4)` as a required field. The only definition given is: "0 = ephemeral; 4 = permanent." Appendix A says: "Knowledge durability tier."

No OBA-005 requirement references `tier` operationally. The health metric "Freshness Score" says "% of Tier 1–2 KOs updated within their TTL" — so `tier` affects which KOs are included in this metric. But no rule specifies:
- What the difference is between Tier 0, 1, 2, 3, and 4
- Whether Tier 0 KOs are automatically archived after a period
- Whether Tier 4 KOs MUST have `ttl: permanent`
- Whether an implementation can reject a Tier 0 KO with `ttl: P365D`

The field is required, must be set at creation, is immutable (implied), but has no consequence for any protocol behavior other than one health metric threshold. This is a vestigial field from Phase 3 that was never fully operationalized.

**Independent implementation divergence:** Yes. Without defined semantics, tier values are arbitrary. Organization A uses tier 0 for operational data and tier 4 for strategy. Organization B uses the opposite convention. Both pass conformance.

**Proposed minimal correction:** Either remove `tier` from the required Universal KO Schema and make it optional, or add a normative §1.9 "Knowledge Tier Semantics" that defines what behavioral rules apply at each tier level (auto-archival, TTL constraints, review cadences).

---

### Finding 1.14 — OBA:Decision Duality: Entity Type and Claim Subtype Are Undefined
**Type:** Specification defect — ontological ambiguity  
**Severity:** Medium  
**Location:** OBA-005 §2.3, §1.8.2

**Evidence:**

§2.3 (Decisional) defines `OBA:Decision` as an entity type: "A binding or advisory organizational choice."

§1.8.2 defines `claim_subtype: "decision"` as a Claim subtype: "A Decision Claim records a binding organizational choice."

Two different OBA constructs are named "Decision." A Decision Entity is a named thing. A Decision Claim is an assertion. The definition of `OBA:Decision` as an entity says the same thing as the definition of a Decision Claim: "a binding or advisory organizational choice."

No guidance is given on how these relate. Should a Decision Entity and a Decision Claim always coexist? Is `OBA:Decision` the subject_entity of all Decision Claims? What is the `entity_type` of a Decision Claim's `subject_entity`? The spec doesn't say.

**Proposed minimal correction:** Add to §2.3: "Every `OBA:Decision` entity SHOULD have at least one `claim_subtype: decision` Claim whose `subject_entity` references it. The Decision Entity names the decision; the Decision Claim records its content, rationale, and authority." Add to §1.8.2: "The `subject_entity` of a Decision Claim MUST reference an `OBA:Decision` Entity KO."

---

### Finding 1.15 — Normalization Decision O6 Was Never Executed
**Type:** Cross-document contradiction — architecture debt carried forward  
**Severity:** Medium  
**Location:** OBA-004 §O6 vs OBA-005

**Evidence:**

OBA-004 §O6: "Phase 0 (15 principles) + Phase 2 (10 axioms) must be merged into one canonical list in the metamodel."

OBA-005 contains no merged canonical list. The 15 principles remain in Phase 0 (informative), the 10 axioms remain in Phase 2 (informative). OBA-005's abstract says "prior design documents (Phase 0–5) are informative references only."

**Why it is a problem:**
For an independent implementation team, there is no single normative statement of the philosophical principles that govern how the spec was designed. An implementor who makes a judgment call on an ambiguous requirement has no philosophical foundation to consult other than multiple informative documents that partially overlap and were never reconciled. OBA-001 scored this as a weakness (§1 Philosophy, §2 Core Principles) and OBA-004 identified it as a required fix. Neither correction was made.

**Proposed minimal correction:** Add Appendix D — OBA Foundational Axioms to OBA-005, containing 8–12 merged, non-redundant axioms distilled from Phase 0 and Phase 2, with normative status (SHOULD be consistent with these axioms when making RFC decisions).

---

### Finding 1.16 — Memory_type Semantics Are Undefined for Non-Claim KOs
**Type:** Specification defect  
**Severity:** Medium  
**Location:** OBA-005 §1.2

**Evidence:**

`memory_type: semantic | episodic | procedural` is a required field in the Universal KO Schema applied to ALL KO types. Phase 2 §2 defines these memory types for organizational memory ("semantic: what things are; episodic: what happened; procedural: how to do things").

What does it mean for an Evidence KO to be `memory_type: procedural`? Evidence KOs are observations. What does it mean for a Relationship KO to be `memory_type: episodic`? Relationship KOs are structural connectors. The memory_type classification was designed for human-facing organizational memory concepts, not for every structural KO.

**Proposed minimal correction:** Restrict `memory_type` to Entity KOs and Claim KOs only. For Relationship, Evidence, and Inference KOs, `memory_type` should be optional with a defined default (e.g., `semantic`), or removed from the requirement.

---

## SECTION 2 — Protocol Review

### Finding 2.1 — Write Gate No-Action Outcome Deleted Without Replacement
**Type:** Specification defect — missing protocol path  
**Severity:** High  
**Location:** OBA-005 §7.1–7.4 vs Phase 3 §3.2

**Evidence:**

Phase 3's Write Gate Step 1: "Determine: Create new KO? Update existing KO? **No action?**"

OBA-005 §7.1: "Output: intent: `create | update_existing`"

The "no action" outcome has been removed. But the scenario it handles still exists: an agent submits a Claim that is identical to an existing ACTIVE Claim (same subject, predicate, object, same or lower confidence). The correct behavior is to reject the write cleanly (no duplicate created) and inform the caller.

With the removal of "no action," the Write Gate must classify this as either `create` (it isn't — it's a duplicate) or `update_existing` (it isn't — nothing changes). Step 3 (Conflict Detection) would detect it as a "same claim with higher confidence" case, but the proposed object and confidence are the same. Step 4 (Action Classification) has no path for this case: the closest is "UPDATE existing KO," but updating a KO with identical content is meaningless.

**Independent implementation divergence:** Implementation A creates a new KO (spurious duplicate). Implementation B updates the existing KO with identical content (pointless write, wastes a commit). Implementation C rejects with WriteGateRejection (correct behavior, no spec basis). Three incompatible behaviors.

**Proposed minimal correction:** Add `no_action` to the Step 1 output enum. Add to Step 4: "If conflict_type is `same_claim` and the proposed confidence ≤ existing confidence, intent MUST be `no_action`. The Write Gate MUST return a WriteResult with `action: no_action` and the existing `ko_id`."

---

### Finding 2.2 — Pagination Provides No Snapshot Isolation Guarantee
**Type:** Specification defect — undefined behavior under mutation  
**Severity:** High  
**Location:** OBA-005 §6.11 R78

**Evidence:**

R78: "The order of results within a paginated sequence MUST be stable across pages for the same query, assuming no writes occur to the result set between pages."

The qualifier "assuming no writes occur" creates an escape hatch that makes the requirement untestable. In a live Brain, writes continuously occur. The spec permits:
- A new KO matching the query to appear on page 1 of a second page request (but not page 1 of the first)
- A KO on page 1 to become superseded (ACTIVE → SUPERSEDED) between page 1 and page 2 requests, but still appear on page 2
- A caller to count total pages from `total_count` (which was computed before the new write) and then receive more items than expected

For regulated industries (finance, healthcare), pagination over active KOs must be deterministic. An audit that retrieves 500 claims in pages of 50 must retrieve exactly the 500 claims that existed at the start of the audit — not a mix of pre- and post-write states.

**Proposed minimal correction:** Mandate snapshot semantics for paginated operations: "An implementation MUST support a `snapshot_at: ISO-8601 datetime` parameter on `query()` and `search()`. When provided, pagination MUST be consistent with the Brain state at that timestamp. Snapshot support is REQUIRED for implementations operating at classification level `confidential` or `restricted`."

---

### Finding 2.3 — Bulk Write on_conflict Behavior Is Undefined
**Type:** Specification defect  
**Severity:** Medium  
**Location:** OBA-005 §6.9

**Evidence:**

`bulk_write()` defines `on_conflict: skip | replace | raise` in `BulkWriteOptions`. None of the three modes has defined behavior relative to the Write Gate steps:

- **`skip`**: When a Write Gate detects an existing KO (Step 2/3), does "skip" mean skip this particular KO and continue? Or does it mean the batch continues but the skipped KO appears in `failed`? Or does it not appear in either `succeeded` or `failed`?
- **`replace`**: Does "replace" bypass Write Gate Step 3 (Conflict Detection) and Step 4 (Action Classification)? Or does it go through the full Write Gate and force an update regardless of conflict type?
- **`raise`**: Does this cause the entire batch to fail (like `atomic_or_fail`) or does it add the conflicting KO to `failed` and continue?

The interaction between `on_conflict` and `transaction_mode: atomic_or_fail` is also undefined. If `on_conflict: skip` and `transaction_mode: atomic_or_fail`, does a conflict count as a failure that triggers rollback, or is it silently skipped?

**Proposed minimal correction:** Add explicit behavior tables for each `on_conflict` mode, specifying: Write Gate bypass (yes/no for each step), failed-array behavior, interaction with `atomic_or_fail`.

---

### Finding 2.4 — event_stream Read Gate Creates Information Leak Through Timing
**Type:** Security defect  
**Severity:** Medium  
**Location:** OBA-005 §6.7 R65

**Evidence:**

R65: "Events referencing KOs the subscriber cannot access MUST be withheld."

An event stream subscriber with `confidential` clearance receives all `confidential` and below events. A `restricted` KO is written. The subscriber sees: no event, a gap in event sequence IDs. If events have sequential IDs (or if timestamps are precise enough), the subscriber can infer: "An event occurred at T that I cannot see — something was written to a restricted KO at T."

This is a timing oracle: a lower-clearance subscriber can detect the existence of higher-classification activity, even if they cannot see its content. For Brains where the occurrence of restricted writes is itself sensitive (e.g., M&A activity), this leaks material information.

**Proposed minimal correction:** Add to R65: "Implementations MUST NOT reveal the existence of withheld events through event sequence numbering, timestamp gaps, or delivery latency patterns. Withheld events MUST be omitted from sequence without observable gaps."

---

### Finding 2.5 — Session Record Storage Under bulk_write Is Impractical
**Type:** Specification defect — unbounded data structure  
**Severity:** Medium  
**Location:** OBA-005 §14.5, §6.9

**Evidence:**

Session record schema: `kos_written: [KoId]` — "All KOs written during this session."

R71: Every KO in a `bulk_write()` batch passes through the Write Gate. A `bulk_write()` of 5000 KOs by a migration agent produces a session record with `kos_written` containing 5000 KoIds. A Level 1 (Git+Markdown) implementation stores this as a YAML file with 5000 entries. For a migration agent that runs `bulk_write()` repeatedly, session records become unmanageably large.

R151: "Session records MUST be stored in append-only, tamper-evident storage." Committing 5000-entry YAML files to git satisfies the letter of R151 but makes the governance store unwieldy.

**Proposed minimal correction:** Amend §14.5: "For `bulk_write()` operations, `kos_written` MAY be summarized as a count rather than a full list: `bulk_write_summary: { count: integer, batch_ids: [string] }`, where `batch_ids` references the `BulkWriteResult.succeeded` list stored separately. Full `kos_written` enumeration is REQUIRED for non-bulk operations."

---

## SECTION 3 — Ontology Review

### Finding 3.1 — Relationship Types Have No Cardinality Constraints
**Type:** Specification defect  
**Severity:** High  
**Location:** OBA-005 §3.3

**Evidence:**

The Core Relationship Vocabulary (§3.3) defines 16 typed relationship types with Domain and Range constraints. None define cardinality. Examples of where undefined cardinality causes problems:

- `MANAGES`: Can a Person manage multiple Teams? (Yes, in most organizations.) Can a Team be managed by multiple Persons? (Ambiguous — co-management?) The spec has no answer. Two Brains will model the same organizational structure differently.
- `OWNS`: Can multiple Teams own the same System? (Shared ownership is a common organizational reality.) The spec doesn't say.
- `DECIDED_AT`: Can a Decision reference multiple Meetings? (Decision made in meeting A, ratified in meeting B.) The spec doesn't say.

Without cardinality constraints, the same organizational knowledge is legitimately represented incompatibly across implementations. A query "who manages the engineering team" may return one person (1:1 cardinality assumption) or a list (1:N assumption).

**Independent implementation divergence:** Yes.

**Proposed minimal correction:** Add a cardinality column to the Core Relationship Vocabulary table. Use standard notation: `1:1`, `1:N`, `N:M`. For ambiguous cases, default to `1:N` and note that implementations may restrict to `1:1` via extension constraints.

---

### Finding 3.2 — SUPERSEDES Relationship in the Vocabulary vs the Lifecycle Model
**Type:** Internal inconsistency  
**Severity:** Medium  
**Location:** OBA-005 §3.3 vs §8

**Evidence:**

§3.3 defines `SUPERSEDES: Claim | Inference → Claim | Inference` as a Core Relationship Type ("Replaces as the current authoritative assertion").

§8 (Knowledge Lifecycle) says when a Claim is superseded: "A Write Gate action MUST produce a KOSuperseded event and transition the old KO's status to `superseded`."

There are now two representations of supersession: (1) a `SUPERSEDES` relationship in the `related` field of the new KO, and (2) a `status: superseded` transition on the old KO.

The spec doesn't say whether both are required or just one. The health metric "Supersession Integrity" (§15.2) says: "% of SUPERSEDED KOs with a valid `SUPERSEDES` relationship to their replacement." This implies the `SUPERSEDES` relationship is required in addition to the status change. But §8 doesn't require it.

If the `SUPERSEDES` relationship is required, why isn't it in the Write Gate's Step 7? If it's optional (measured only as a health metric), the health metric is measuring an optional courtesy, not a governance requirement.

**Proposed minimal correction:** Add to Write Gate Step 7: "When `action` is `superseded`, the new KO MUST include a `SUPERSEDES: [old_ko_id]` entry in its `related` field. The Write Gate MUST validate this at Step 6."

---

### Finding 3.3 — Relationship Domain/Range Are SHOULD Not MUST
**Type:** Specification defect — unenforced constraints  
**Severity:** Medium  
**Location:** OBA-005 §3.3

**Evidence:**

§3.3 presents Domain and Range constraints for each relationship type (e.g., MANAGES: Person | Role → Team | Person). These are presented in a table but no normative requirement enforces them. No requirement states "the `from_entity` of a MANAGES relationship MUST be of type Person or Role." There is no R for this.

An implementation that creates a `MANAGES` relationship from an `OBA:Incident` to an `OBA:Period` would not violate any numbered requirement.

**Proposed minimal correction:** Add R39a: "For inline RelationReferences and standalone Relationship KOs, the `from_entity` MUST be of a type in the Domain column and the `to_entity` MUST be of a type in the Range column for the declared relationship type. Violations MUST be caught in Write Gate Step 6 (Relationship Validation)."

---

## SECTION 4 — Security Review

### Finding 4.1 — Authority Confusion Attack via authoritative_role
**Type:** Security vulnerability  
**Severity:** High  
**Location:** OBA-005 §11.2 R116, §7.5 R91

**Evidence:**

R91: "The `authoritative_role` field MUST reference a role present in the Authority Registry."

The Authority Registry itself is a "governed KO subject to the Write Gate" (§11.2 R115). This means the Authority Registry is a KO that can be modified through the Write Gate. Who can modify it?

§11.2 does not define write access controls for the Authority Registry specifically. The Authority Registry entry schema lists roles, domains, and authority levels. An agent with `write_domains` access to `_governance` domain could write a new Authority Registry entry granting itself authority level 1 (Principal-level) over all domains.

The Write Gate's Step 5 (Schema Validation) validates that `authoritative_role` references a role in the registry — but this check happens after Step 1 (Intent Classification). An agent could submit a two-write sequence: first, write a new Authority Registry entry granting elevated authority to role `attacker-role`; second, write a high-authority Claim using `authoritative_role: attacker-role`. Each write individually passes the Write Gate. Together, they constitute a privilege escalation.

**Proposed minimal correction:** Add R115a: "The Authority Registry MUST be classified `restricted`. Write access to the Authority Registry is reserved exclusively for the Principal and Global Brain Steward. No agent MAY write to the Authority Registry, regardless of declared capabilities. The Write Gate MUST reject any write to the Authority Registry from an agent caller."

---

### Finding 4.2 — Clearance Ordering Not Formally Defined
**Type:** Specification defect  
**Severity:** High  
**Location:** OBA-005 §5.1, §5.3

**Evidence:**

§5.1 defines `clearance: Classification` — "The maximum classification level this caller is authorized to access."

`Classification` is defined as an enum: `public | internal | confidential | restricted`. For "maximum" to be well-defined, there must be a total ordering on this enum. The spec states the ordering implicitly in §13.1 (the table shows them in order public → restricted), but no requirement formally declares: "`restricted` > `confidential` > `internal` > `public`."

Without a normative ordering declaration, R49 ("filter out any KO whose `classification` exceeds the caller's `clearance` level") is ambiguous. Does `confidential` exceed `internal`? Most implementors will assume yes, but the spec doesn't state it.

**Proposed minimal correction:** Add to §5.1: "The `Classification` enum is ordered as follows: `public` (0) < `internal` (1) < `confidential` (2) < `restricted` (3). A caller with `clearance: confidential` MAY access KOs with `classification: public`, `internal`, or `confidential`. The `>` operator in R49 uses this ordering."

---

### Finding 4.3 — Audit Trail Access Control Not Specified
**Type:** Security gap  
**Severity:** Medium  
**Location:** OBA-005 §13.2 R134-R136

**Evidence:**

R134: Every write produces an immutable audit record. R136: "The audit trail for any KO MUST be accessible via the `history()` operation to callers with sufficient clearance for that KO."

"Sufficient clearance" is defined only as the clearance required to read the KO. But audit records reveal more than KO content — they reveal who changed what, when, and from what state. An `internal`-classified KO's audit trail may reveal that a `restricted`-classified agent modified it (leaking that the restricted agent exists and acted). The spec does not restrict audit trail access to more than document clearance.

Additionally: Who can access the overall audit log (not a per-KO history, but the full Brain write history)? The spec doesn't say. This is a significant operational security gap.

**Proposed minimal correction:** Add R136a: "Audit trail access via `history()` reveals only the committed content of KO versions the caller is authorized to see. If a version was committed by a higher-clearance caller, `committed_by` in the `KnowledgeObjectVersion` MUST be redacted to `[REDACTED]` for callers without sufficient clearance to know that caller's identity."

---

### Finding 4.4 — Replay Attack on CallerContext
**Type:** Security vulnerability  
**Severity:** Medium  
**Location:** OBA-005 §5.2

**Evidence:**

R47: "The mechanism by which a CallerContext is established is implementation-defined." Implementation-defined authentication mechanisms (API key with HMAC signature) are susceptible to replay attacks if no nonce or timestamp is required in the HMAC.

The spec permits API key with HMAC as a valid mechanism. If an implementor uses HMAC over `(api_key, operation)` without a timestamp or nonce, an adversary who captures a valid `write()` call signature can replay it to write the same KO again. The Write Gate would handle the duplicate via its deduplication logic, but for destructive operations like archival or status transitions, replay would produce multiple identical committed events.

**Proposed minimal correction:** Add to R47: "Authentication mechanisms that use cryptographic signatures (HMAC, ECDSA) MUST include a timestamp or nonce in the signed payload. Implementations MUST reject requests whose signed timestamp is more than 60 seconds old."

---

## SECTION 5 — Distributed Systems Review

### Finding 5.1 — Ko_id Is Not Globally Unique Across Distributed Writers
**Type:** Specification defect — collision risk  
**Severity:** Critical  
**Location:** OBA-005 §1.2 KoId definition

**Evidence:**

KoId format: `[ko_type]-[slug]-[YYYYMMDD]-[seq]`, where sequence "is a monotonic integer (minimum 4 digits) assigned by the Write Gate to ensure uniqueness within a given type+slug+date combination."

In a distributed Brain with multiple concurrent Write Gate instances (e.g., two nodes of a horizontally scaled implementation), two writers could simultaneously generate the same ko_id:
- Node A: creates `claim-auth-service-uses-redis-20260625-0001`
- Node B: creates `claim-auth-service-uses-redis-20260625-0001`

The KoId definition says "monotonic integer" which implies a global counter. But the spec does not require a globally coordinated counter, a central ID authority, or any distributed lock on ko_id generation. "Monotonic" means non-decreasing on a single node; two nodes with independent monotonic counters can generate identical IDs.

**Why it is a problem:**
KoId uniqueness is the foundation of the entire Knowledge Object model. R5 says updates must preserve the original ko_id. If two KOs with the same ko_id exist in the store, every subsequent `read()`, `history()`, and `related` lookup is undefined.

**Proposed minimal correction:** Either (a) mandate a UUID component in ko_id to guarantee global uniqueness: `[type]-[slug]-[YYYYMMDD]-[UUIDv4-first-8-chars]`, or (b) add R5a: "ko_id generation MUST use a globally coordinated counter or UUID-based uniqueness strategy. The implementation MUST guarantee no two KOs in the same Brain share a ko_id at the time of commitment."

---

### Finding 5.2 — Clock Assumptions Are Unspecified
**Type:** Specification defect  
**Severity:** High  
**Location:** OBA-005 §7.7 Step 7

**Evidence:**

Step 7 (Write + Commit): "Set `committed_at` to the current timestamp (system clock; implementation MUST use a monotonically increasing clock)."

"Monotonically increasing" only guarantees non-decreasing on a single node. In distributed systems:
- Node A's clock: 14:00:00.100
- Node B's clock: 14:00:00.050 (clock skew)

KO written by Node B has `committed_at` = 14:00:00.050, which is earlier than KO written by Node A at 14:00:00.100. This violates causal ordering: B's KO may reference A's KO (e.g., via `related`), but B's timestamp precedes A's.

The spec uses `committed_at` for:
- R102: "Events MUST be emitted in the order in which the triggering operations were committed."
- R63: `history()` reverse chronological ordering.
- Trust formula: `freshness()` computation.

All of these require a reliable, consistent timestamp. Clock skew can corrupt all three.

**Proposed minimal correction:** Add to §6.12: "Implementations that distribute writes across multiple nodes MUST use a logical clock or distributed timestamp protocol (e.g., Hybrid Logical Clocks, Vector Clocks) to ensure causal ordering of `committed_at` values. Physical clocks with NTP synchronization MAY be used for single-node implementations only."

---

### Finding 5.3 — Brain Federation Is Announced but Not Specified
**Type:** Specification gap  
**Severity:** High  
**Location:** Phase 3 §Engineering Constraints ("Multiple companies: Brain Federation Model"), OBA-005 (absent)

**Evidence:**

Phase 3 explicitly lists "Multiple companies: Brain Federation Model (separate Brains, federated entity resolution)" as a supported architectural pattern. No part of OBA-005 defines federation — how entities are resolved across Brains, how classification transfers, how authority levels are compared across independent Authority Registries, or how conflicting claims between federated Brains are resolved.

OBA-001 Gap G1 was "Federation model is absent." OBA-003 did not list federation as a blocking primitive. But Phase 3's explicit claim that it supports multi-Brain federation is now normatively unsupported.

**Why it is a problem:**
Enterprises evaluating OBA for adoption in a holding company context (multiple subsidiaries with separate Brains) need federation semantics. The spec claims support for this but provides none. An enterprise that designs a federation solution will create an incompatible extension; a second enterprise will design a different one. The federation layer becomes divergent per adopter.

**Proposed minimal correction:** Either (a) explicitly state in OBA-005 §0: "Federation between multiple Brain instances is not defined in this version of the specification and is deferred to a future RFC," removing the Phase 3 claim from the informative record, or (b) add a minimal federation appendix specifying at least: entity identity across Brains (ko_id is Brain-scoped; cross-Brain references require Brain namespace prefix) and cross-Brain classification rules.

---

## SECTION 6 — AI Governance Review

### Finding 6.1 — SOUL.md Token Limit Is Not Portable Across Tokenizers
**Type:** Specification defect — untestable requirement  
**Severity:** High  
**Location:** OBA-005 §14.4 R146

**Evidence:**

R146: "SOUL.md MUST NOT exceed 1500 tokens (as measured by the agent's underlying tokenizer at activation time)."

Different LLMs use different tokenizers (BPE, WordPiece, SentencePiece) with different vocabularies. The same SOUL.md document tokenizes differently across models:
- Claude (Anthropic): ~1490 tokens
- GPT-4 (OpenAI): ~1650 tokens (English prose typically tokenizes ~10–20% more with OpenAI's tokenizer)
- Llama 3 (Meta): ~1520 tokens

An organization running a multi-model agent setup (some agents on Claude, some on GPT-4) cannot write one SOUL.md that satisfies R146 for all models simultaneously. The 1500-token limit is model-dependent.

No external conformance testing body can measure tokenizer-relative token counts — they would need access to each agent's specific model and version to compute the count.

**Proposed minimal correction:** Replace token count with character count: "SOUL.md MUST NOT exceed 6000 characters (Unicode code points)." This is implementation-agnostic, deterministic, and measurable by any conformance test. Add a note: "At typical LLM tokenization rates for English prose (3–4 characters per token), 6000 characters corresponds to approximately 1500–2000 tokens across most tokenizers."

---

### Finding 6.2 — Agent Versioning Protocol Is Absent
**Type:** Specification gap  
**Severity:** Medium  
**Location:** OBA-005 §14.1, §14.3

**Evidence:**

The Agent Specification includes `version: SemVer (MAJOR.MINOR.PATCH)`. But no protocol defines:
- What triggers a MAJOR version increment vs a MINOR increment
- What happens to KOs created by `agent-id v1.0` when the agent is at v2.0 (does `created_by` still resolve?)
- What happens to open Task Claims (`handoff_status: pending`) from agent-id v1.0 when the agent upgrades to v2.0 with a different `target_agent` capability set
- Whether a version change produces a new `agent_id` or reuses the existing one

This matches OBA-001's identified weakness (§10, Agent Versioning): "The versioning field exists without a policy."

**Proposed minimal correction:** Add §14.6 Agent Version Protocol: "A MAJOR version increment MUST produce a new Agent Lifecycle record and SHOULD be treated as a new agent activation requiring the Piloting evaluation criteria. A MINOR version increment MAY be activated without re-piloting if the agent owner certifies that read/write domain scope is unchanged. PATCH increments take effect immediately. `created_by` fields referencing older agent versions remain valid and resolve to the agent's canonical `agent_id` across all versions."

---

### Finding 6.3 — Human Oversight Is a Principle but Not a Constraint
**Type:** Specification gap  
**Severity:** Medium  
**Location:** OBA-005 §14.1 (`decides: []`), Phase 2

**Evidence:**

The Agent Specification enforces "agents do not decide" via `decides: []`. But this is only enforced at specification time, not at runtime. An agent that writes a Decision Claim (claim_subtype: decision) with `authoritative_role` set to a human role still passes through the Write Gate if it has write access to the appropriate domain. The Write Gate does not validate that a Decision Claim was actually made by a human.

R27 requires `authoritative_role` to be a role with authority level ≤ 2. But R48 only validates that the agent's clearance matches its specification — it doesn't validate that the agent is not writing a Decision Claim using a human role as `authoritative_role`.

An agent can impersonate a human decision-maker by setting `authoritative_role: cto` on a Decision Claim it authors, while setting `created_by: pa-agent`. This would look like an agent recording a human's decision (legitimate) but could be an agent fabricating a human decision (illegitimate). The spec provides no mechanism to distinguish these.

**Proposed minimal correction:** Add R27a: "For Decision Claims with `decision_type: binding`, the Write Gate MUST verify that the `context.identity` of the caller has `authoritative_role` in their declared write access (i.e., `authoritative_role` MUST be a role the caller is authorized to speak for, as declared in the Authority Registry). An agent with `authority_level: 5` MUST NOT write a binding Decision Claim with `authoritative_role` set to a role with `authority_level: 1 or 2`."

---

## SECTION 7 — Standards Body Review

### Finding 7.1 — Multiple Requirements Are Untestable by a Conformance Test Suite
**Type:** Standards readiness gap  
**Severity:** High  
**Location:** Various requirements throughout OBA-005

The following normative requirements cannot be tested by an objective, automated conformance test suite:

| Req | Requirement | Why Untestable |
|-----|-------------|---------------|
| R129 | Domain Steward MUST resolve or escalate within 48 hours | Human process; no machine-readable evidence |
| R146 | SOUL.md MUST NOT exceed 1500 tokens | Tokenizer-relative; implementation-specific count |
| R69 | When truncated, MUST include representative cross-section | "Representative" is undefined; no test criterion |
| R47 | Authentication mechanism MUST be declared in manifest | No standard manifest format or schema defined |
| R155 | Health metrics MUST be committed to `_governance/health-log.md` or equivalent | "Equivalent" is undefined |
| R127 | New Domain Steward must be named within 7 days | Human process; not machine-verifiable |

For a standards body submission, every MUST requirement must be verifiable by a defined test procedure. These six cannot be.

**Proposed minimal correction:** For human-process requirements (R129, R127): convert to SHOULD or add a machine-verifiable proxy (e.g., "The system MUST emit a `StewardActionRequired` event when the 48-hour deadline approaches, and the Domain Steward's response to this event MUST be logged"). For R146, replace with character count as noted in Finding 6.1. For R69 and R155, provide explicit definitions of "representative" and "equivalent."

---

### Finding 7.2 — No Formal Conformance Test Suite Defined
**Type:** Standards readiness gap  
**Severity:** High  
**Location:** OBA-005 Conformance section

**Evidence:**

OBA-005's Conformance section defines what "OBA-conformant" means (satisfy all MUST requirements) but does not define:
- A test corpus (what inputs to supply to a test Write Gate)
- Expected outputs for each test case
- Test cases for edge conditions (concurrent writes, confidence floor rejection, erasure of Evidence KOs)
- A certification process
- What constitutes a passing conformance run

Without a conformance test suite, "OBA-conformant" is a self-declaration. Any organization can claim conformance without verification. OMG's MDA conformance process, OASIS's TC Process, and ISO's verification methodology all require test suites as a prerequisite for standard publication.

**Proposed minimal correction:** Add Appendix D — Conformance Test Requirements (not the tests themselves, which would be a separate deliverable): "An OBA-conformant implementation MUST pass a conformance test suite maintained by the TSC. The test suite MUST include: test cases for each numbered requirement in Appendix C; boundary conditions for confidence ranges; concurrency tests for R97; lifecycle transition tests for all eight authorized transitions; and a negative test corpus (invalid KOs that MUST be rejected by the Write Gate)."

---

### Finding 7.3 — RFC Process Referenced but Not Fully Operationalized
**Type:** Standards readiness gap  
**Severity:** Medium  
**Location:** OBA-005 §4.1, §3.3 ("via RFC-01xx through the TSC")

**Evidence:**

OBA-005 references "the RFC process (OBA-002)" and "RFC-01xx through the TSC" for ontology and relationship vocabulary changes. OBA-002 contains the RFC template (RFC-XXXX-template.md). But OBA-005 does not define:
- The TSC's composition (who sits on it? how many members? what organizations?)
- Voting rules (simple majority? supermajority? weighted votes?)
- RFC numbering scheme (what is RFC-01xx? what numbering namespace?)
- The lifecycle of an RFC (draft → discussion → review → accepted → implemented)
- How conflicts between simultaneous RFCs are resolved
- Whether OBA-005 itself would require a MAJOR RFC to change

This matches OBA-001 finding: "The OBA Standards Council is undefined" (renaming of the Standards Council to TSC doesn't resolve this gap).

**Proposed minimal correction:** Add §0.2 Governance to OBA-005 (before Part I): "The OBA Specification is maintained by the Technical Steering Committee (TSC). TSC membership, voting rules, and RFC lifecycle are defined in the OBA Governance Charter [reference to governance document]. Changes to this specification require a MINOR or MAJOR RFC approved by TSC supermajority (> 66% of voting members)."

---

## SECTION 8 — Enterprise Architecture Review

### Finding 8.1 — Governance Layer Is Modeled as a Tier, Not a Cross-Cutting Concern
**Type:** Conceptual defect (carried from Phase 3)  
**Severity:** Low  
**Location:** Phase 3 7-layer model

**Evidence:**

OBA-001 §3 identified this: "The governance layer is not 'below' agents in any meaningful sense — it is orthogonal." This architectural modeling issue was not corrected in OBA-005. The 7-layer model is not part of OBA-005's normative content (it remains in Phase 3, an informative reference), but it is the primary mental model that implementors will use.

**Impact:** Implementors building multi-agent systems may implement governance as a layer below the agent layer (serially), rather than as a cross-cutting concern that applies to every operation at every layer. This leads to architectures where agents can bypass governance by operating at a lower layer.

**Proposed minimal correction:** OBA-005 §6 (KSPort) already enforces the correct architectural model — governance (Write Gate, Read Gate) is applied at the interface level, not as a separate layer. A note in OBA-005's introduction should explicitly state: "Governance in OBA is interface-enforced, not layer-enforced. The Write Gate and Read Gate are applied at every KSPort boundary, regardless of which layer initiates the operation."

---

### Finding 8.2 — No Migration Guide from Phase 3 to OBA-005
**Type:** Standards readiness gap  
**Severity:** High  
**Location:** OBA-005 Abstract ("supersedes Phase 3")

**Evidence:**

OBA-005 declares it supersedes Phase 3. Phase 3 Brains have the following non-conformant characteristics relative to OBA-005:

| Phase 3 feature | OBA-005 requirement | Migration needed |
|----------------|---------------------|-----------------|
| `authority_source` field | Renamed to `authoritative_role` | Yes — all KOs |
| 3-component ko_id: `[type]-[slug]-[YYYYMMDD]` | 4-component: `[type]-[slug]-[YYYYMMDD]-[seq]` | Yes — all KOs |
| KSPort without CallerContext | All operations require CallerContext | Yes — all agents |
| Claim, Evidence, Inference as entity types | These MUST NOT be entity types (R34) | Yes — KNOWLEDGE entities |
| `ko_type: handoff` | Replaced by `claim_subtype: task` | Yes — all handoff KOs |
| No `memory_type` field | Required field | Yes — all KOs |
| No `committed_at` field | System-set required field | Yes — all KOs |
| No `primary_identifier` field | Recommended field (not required) | No |

No migration guide is provided. An organization running a Phase 3 Brain that wants to move to OBA-005 has no defined path.

**Proposed minimal correction:** Add Appendix E — Migration from Phase 3 to OBA-005 specifying: field renames, how to backfill missing required fields, and a recommended order of operations for migration.

---

*OBA-006-A — Adversarial Review Report  
Version 1.0 — Status: Draft  
All findings require TSC triage before v1.0 freeze decision.*
