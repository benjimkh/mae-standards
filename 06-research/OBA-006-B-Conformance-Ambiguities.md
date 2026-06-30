# OBA-006-B — Conformance Ambiguities Report

**Document type:** Conformance Analysis  
**Purpose:** Identify every specification point where two independent OBA implementations could diverge while both claiming conformance.  
**Status:** Draft — submitted to TSC for triage

---

## Overview

Two companies — Implementor A and Implementor B — independently implement OBA-005. They each read the specification carefully and in good faith. They pass every testable MUST requirement. This document catalogs every case where they produce incompatible outputs for the same inputs.

Each finding is structured as: **Ambiguity** → **Implementor A behavior** → **Implementor B behavior** → **Divergence type** → **Correction**.

---

## CA-001 — Inference Depth Base Case

**Ambiguity:** §1.7 defines `inference_depth = max(depth of premises) + 1`. Claim KOs have no `inference_depth` field.

**Implementor A:** Treats Claim KOs as having implicit `inference_depth = 0`. An Inference from two Claims has depth = max(0, 0) + 1 = 1.

**Implementor B:** Treats Claim KOs as having implicit `inference_depth = 1` (they are the "first level" of the chain). An Inference from two Claims has depth = max(1, 1) + 1 = 2.

**Divergence type:** Different numeric values for `inference_depth` on identical inputs. R21 enforces max depth 5. Under Implementor B's model, you can only chain 4 Inference levels (depths 2, 3, 4, 5). Under A's model, you can chain 5 (depths 1, 2, 3, 4, 5). A valid Inference KO under A is rejected under B at the fourth level.

**Interoperability break:** Yes. A valid Brain under A is invalid under B.

---

## CA-002 — Deductive Confidence Formula

**Ambiguity:** R22 says "confidence = product(confidence of all premises)" for deductive reasoning. Phase 2 (informative) says "confidence = min(confidence of premises)." The abstract of OBA-005 says prior documents are informative only.

**Implementor A:** Reads only OBA-005. Implements product formula.

**Implementor B:** Reads Phase 2 as authoritative philosophical foundation, uses min formula. Argues OBA-005 introduced an error and the original intent (min) is architecturally correct for deduction.

**Divergence type:** Confidence values differ for all deductive inferences with more than one premise. For three premises at 0.9: A produces 0.729; B produces 0.90.

**Interoperability break:** Yes. An Inference KO from Brain A imported into Brain B will have a `confidence` value that Brain B's formula would compute differently. The `confidence` field is immutable after commitment, so the stored value becomes authoritative — but Brain B's retrieval scoring uses the stored confidence, not recomputed. No divergence at read time; divergence only at write time.

---

## CA-003 — Trust Formula for Entity KOs

**Ambiguity:** §10.2 trust formula uses `evidence_quality(ko.provenance)`. R10 forbids Entity KOs from having `provenance`. Trust is undefined for Entity KOs.

**Implementor A:** Assigns `evidence_quality = 0.0` when provenance is absent. Entity KOs receive a trust score of at most 0.65 (the three other components at their maximum values).

**Implementor B:** Collapses the formula for Entity KOs, treating the evidence component as neutral (0.5). Entity KOs receive a maximum trust of 0.825.

**Implementor C:** Computes trust only for Claim KOs and returns unscored Entity KOs from search, ranked only by relevance.

**Divergence type:** Entity KO search rankings differ across all three implementations. A search for "Engineering team" returns different results, ranked differently.

---

## CA-004 — Write Gate Step 5 vs R15/R22 Enforcement

**Ambiguity:** Step 5 (Schema Validation) lists validation criteria but does not list R15 (confidence vs. provenance level) or R22 (inference confidence formula).

**Implementor A:** Validates R15 and R22 in Step 5, interpreting Step 5 as the appropriate place for all schema-level constraints.

**Implementor B:** Validates R15 in Step 7 just before write (the last possible validation point). Validates R22 only in the Inference Engine, not in the Write Gate.

**Implementor C:** Does not validate R15 at all. Stores a Claim with provenance.level = L4 and confidence = 0.95. This is invalid per R15 (L4 assumptions MUST have confidence ≤ 0.65) but passes through Implementor C's Write Gate.

**Interoperability break:** A KO valid under C is rejected under A. The same claim cannot be shared between Brains on A and C.

---

## CA-005 — Inline RelationReference vs Standalone Relationship KO

**Ambiguity:** R17 says inline RelationReference MUST be used when the relationship "carries no properties." R37 says the same. But §1.5 says a Standalone Relationship KO "is used only when the relationship itself carries properties that require governance." The criterion "carries no properties" and "requires governance" are not equivalent.

Consider a MANAGES relationship between Person and Team with no additional properties. R17/R37 say: must use inline form. But an organization may argue this relationship "requires governance" because the MANAGES relationship has a lifecycle (the person may stop managing the team), so they use a Standalone Relationship KO.

**Implementor A:** Uses inline RelationReference for all MANAGES relationships without custom properties.

**Implementor B:** Uses Standalone Relationship KOs for MANAGES because the relationship has lifecycle semantics (start/end dates), even when no explicit `properties` are supplied.

**Interoperability break:** Brain A stores organizational hierarchy as inline `related` entries on Person KOs. Brain B stores them as Relationship KOs with their own `ko_id`. A query "who manages the engineering team" requires different query strategies on each Brain.

---

## CA-006 — query() Without page Parameter

**Ambiguity:** R56: "A call to `query()` without a `page` parameter MUST be treated as `page: { limit: 50, cursor: null }`."

The `query()` signature is `query(filter, page, context)` where `page: PageRequest | null`. R56 says treating `page = null` as the default PageRequest is required.

**Implementor A:** Returns first 50 results.

**Implementor B:** Interprets `page: null` as "no pagination requested" and returns ALL matching results (up to R57's 1000-item cap).

Implementor B argues that `null` means "absent" (no pagination) vs. "default" (apply default pagination). R56 says `null` MUST be treated as `{ limit: 50, cursor: null }`. Implementor B's interpretation violates R56, but the ambiguity invited the reading.

**Divergence:** Callers expecting 50 results get up to 1000 from Implementor B. Callers expecting the full result set on a single call get only 50 from Implementor A.

---

## CA-007 — source_type vs evidence_type Vocabulary Mismatch

**Ambiguity:** ProvenanceBlock (§1.4) uses `source_type: system_trace | artifact | expert_testimony | peer_testimony | secondary_report | assumption`. Evidence KO (§1.6) uses `evidence_type: system_trace | document | testimony | measurement`. The types partially overlap (`system_trace` appears in both) but are otherwise different vocabularies.

When a Claim has `provenance.source_type: artifact` and `provenance.evidence_refs` pointing to an Evidence KO with `evidence_type: document`, are these semantically compatible? Is an "artifact" source type the same as a "document" evidence type? If so, why do they have different names?

**Implementor A:** Treats the two vocabularies as independent. A Claim with `source_type: artifact` and evidence pointing to a `document` Evidence KO is valid.

**Implementor B:** Validates cross-consistency: `provenance.source_type` and referenced `evidence_type` must be compatible (artifact ↔ document, testimony ↔ expert_testimony/peer_testimony). A Claim with `source_type: artifact` that references a `measurement` Evidence KO is rejected.

**Divergence:** Different Write Gate rejection behaviors for the same input.

---

## CA-008 — R15 Lower Bound vs §10.1 Default Range for L1

**Ambiguity:** R15: "L1 observations MUST have confidence ≥ 0.80." §10.1 default range for L1: "0.90–0.95."

A Claim with `provenance.level: L1` and `confidence: 0.82` satisfies R15 (≥ 0.80) but is below the §10.1 default range (0.90–0.95).

**Implementor A:** Accepts 0.82 as valid (satisfies R15, no MUST requires being within the default range).

**Implementor B:** Rejects 0.82 as inconsistent with the stated default range, treating §10.1 as a narrower constraint than R15.

**Divergence:** Implementor B rejects valid KOs that Implementor A accepts.

**Note:** The correct reading is Implementor A's (R15 is normative; §10.1 default ranges are advisory). But the spec should clarify this explicitly.

---

## CA-009 — Domain Steward 48-Hour Requirement Enforcement

**Ambiguity:** R129: "A Domain Steward MUST resolve or escalate a DISPUTED KO within 48 hours." This is a MUST requirement but it applies to a human actor, not a machine.

**Implementor A:** Emits a `HealthThresholdBreached` event at the 48-hour mark. The technical system has done its part; human non-compliance is a governance failure, not a conformance failure.

**Implementor B:** Automatically escalates to Global Brain Steward (promotes the dispute to global scope) at the 48-hour mark via an automated write. The system enforces the protocol mechanically.

**Divergence:** In Implementor A, a dispute can sit for 72 hours with only an event emitted. In Implementor B, it is automatically escalated after 48 hours. Both claim to satisfy R129.

---

## CA-010 — History() Returns for Erased KOs

**Ambiguity:** §11.4 Erasure Protocol replaces KO content with `[ERASED]`. R64: "history() MUST include all states the KO has passed through."

After erasure, `history()` on the erased KO would return:
- Version N-1: full content
- Version N: `[ERASED]` tombstone

But full content in version N-1 is the PII the erasure was supposed to remove. The historical version contains the erased data.

**Implementor A:** Returns the full history including the pre-erasure version. Argues R64 is normative and supersedes GDPR (which is outside OBA's scope).

**Implementor B:** Returns only post-erasure versions from `history()`, treating erasure as a retroactive redaction. Pre-erasure versions are omitted from the `history()` response. Argues GDPR requires this.

**Divergence:** Implementor A is conformant to R64 but potentially non-compliant with GDPR. Implementor B is GDPR-compliant but violates R64.

**This divergence cannot be resolved without a normative decision — both interpretations are defensible.**

---

## CA-011 — Classification Ordering Not Defined

**Ambiguity:** §5.3 R49: "filter out any KO whose classification exceeds the caller's clearance." `Classification` is an enum. "Exceeds" implies a total ordering, which is not normatively defined.

**Implementor A:** Orders classifications: public < internal < confidential < restricted. A `confidential`-clearance caller can access `public`, `internal`, `confidential`.

**Implementor B:** Orders classifications: restricted < confidential < internal < public. (This could arise from misreading "restricted" as "most restricted access" meaning "fewest readers = highest index.")

**Interoperability break:** Critical. Implementor B allows `restricted`-clearance callers to see `public` KOs only. `internal` KOs are restricted to the highest-clearance callers. This is the inverse of the intended security model.

---

## CA-012 — Bulk Write on_conflict: skip Definition

**Ambiguity:** `on_conflict: skip` in `BulkWriteOptions` is undefined beyond the name.

**Implementor A:** When Write Gate Step 2 finds a duplicate: skip this KO silently, do not add it to `failed`, do not add it to `succeeded`.

**Implementor B:** When Write Gate Step 2 finds a duplicate: skip the write, add the ko_id to `succeeded` (it exists, the desired state is already present).

**Implementor C:** `skip` means skip the entire batch if any conflict is found (treats `skip` as a batch-level mode).

**Divergence:** Callers examining `BulkWriteResult` cannot determine how many KOs were actually written vs. already-existing under A and B. Under C, `skip` behaves identically to early termination.

---

## CA-013 — SUPERSEDES Relationship Required or Not

**Ambiguity:** The `SUPERSEDES` relationship type in the Core Relationship Vocabulary (§3.3) combined with the Supersession Integrity health metric (§15.2: "% of SUPERSEDED KOs with a valid `SUPERSEDES` relationship to their replacement") creates an ambiguity: is the `SUPERSEDES` relationship required or just measured?

**Implementor A:** Write Gate Step 7 does NOT automatically create a `SUPERSEDES` relationship. The health metric detects non-compliance. The metric is a lagging indicator, not a blocking gate.

**Implementor B:** Write Gate Step 7 MUST add a `SUPERSEDES: old_ko_id` entry to the new KO's `related` field. This is treated as an implied requirement from the health metric.

**Divergence:** Implementor A may have Supersession Integrity below 100% immediately after a superseding write. Implementor B always has 100%.

---

## CA-014 — query() Without total_count

**Ambiguity:** PageResult allows `total_count: integer | null` — "MAY be null for performance reasons."

**Implementor A:** Always returns `total_count: null` (for performance). Callers must use `has_more` to detect end of results.

**Implementor B:** Always returns `total_count`. Callers can use `total_count` to determine page count and display progress.

**Divergence:** Not an interoperability break (both behaviors are permitted). But tools that display "page X of Y" will not work with Implementor A. Callers cannot write portable pagination code that works on both implementations without checking for `null`.

---

## CA-015 — Agent Pilot Duration

**Ambiguity:** §14.3 Piloting state: "30–90 days." A required MINIMUM of 30 days and a MAXIMUM of 90 days is implied.

**Implementor A:** Treats 30–90 days as a SHOULD (recommendation), accepting agents that complete piloting in 10 days if all criteria are met.

**Implementor B:** Treats 30–90 days as a MUST. An agent cannot move to ACTIVE before 30 days, even if all criteria are met on day 5.

**Divergence:** Governance timelines differ. An implementation-compliant Brain under A has a 10-day agent. Implementor B rejects this agent spec as non-conformant.

---

## Summary: Divergence Matrix

| ID | Divergence Type | Break Severity |
|----|----------------|---------------|
| CA-001 | Numeric value differs; cross-Brain KOs rejected | Critical |
| CA-002 | Confidence values differ for all deductive inferences | High |
| CA-003 | Search rankings differ for Entity KOs | High |
| CA-004 | Conformant vs rejected for same KO | High |
| CA-005 | Different storage model for relationships | High |
| CA-006 | Different result counts for unpaginated queries | Medium |
| CA-007 | Different rejection behavior for cross-vocabulary references | Medium |
| CA-008 | Different rejection behavior for L1 confidence 0.80–0.89 | Medium |
| CA-009 | Different timing of dispute escalation | Medium |
| CA-010 | History returns different content after erasure | Critical (legal) |
| CA-011 | Inverted security model possible | Critical (security) |
| CA-012 | Different bulk_write result reporting | Medium |
| CA-013 | Different Write Gate Step 7 behavior for supersession | Medium |
| CA-014 | Pagination API behavior differs | Low |
| CA-015 | Different agent lifecycle timing | Low |

**15 conformance ambiguities identified. 4 are Critical, 5 are High. The specification cannot be submitted to a standards body in its current state.**

---

*OBA-006-B — Conformance Ambiguities Report  
Version 1.0 — Status: Draft*
