# OBA-006-G — Post-Correction Adversarial Review

**Document type:** Post-Correction Adversarial Review  
**Purpose:** Re-run the complete OBA-006 adversarial review against OBA-005 v1.0-patch1, after all 20 corrections from OBA-006-E have been applied. Determine whether the corrected specification achieves `READY FOR OPEN STANDARD` or `READY AFTER MINOR CORRECTIONS`.  
**Methodology:** Same 9-dimension methodology as OBA-006-A through OBA-006-E. Same adversarial stance. No softening.  
**Status:** Final

---

## Introduction

OBA-005 v1.0 was reviewed in OBA-006-A through OBA-006-E. The verdict was `NOT READY — READY AFTER MAJOR CORRECTIONS`. Twenty corrections were identified: 11 P0 (incompatible implementations), 4 P1 (security), 2 P2 (untestability), 3 P3 (missing definitions).

All 20 corrections have been applied to produce OBA-005 v1.0-patch1. This document re-examines the specification adversarially to determine:
1. Which findings are now resolved.
2. Whether any corrections introduced new defects.
3. Whether the corrected specification meets the bar for open standard submission.

This review does NOT re-examine deferred items (IOR-001 brain namespace, HTTP binding, conformance test suite, IPR policy, migration guide, federation) because those were explicitly excluded from the correction register as future RFC deliverables. They are noted in the verdict section but are not used to score the corrected spec's technical readiness.

---

## Dimension 1 — Internal Consistency

### F1.1 — inference_depth Base Case
**Status: RESOLVED**
C-001 added to the `inference_depth` table row: "For the purposes of this formula, all KO types that are not `inference` have an implicit `inference_depth` of 0." Both implementations now have a single specified behavior: Claim KOs are depth 0; an Inference from two Claims has depth max(0,0)+1=1.

### F1.2 — Deductive Confidence Formula Conflict (Phase 2 vs OBA-005)
**Status: RESOLVED (as specification defect, not corrected)**
R22 (product formula) is authoritative per the Abstract. Phase 2 (min formula) is informative only. OBA-006-F documents this as a deliberate departure. No implementation divergence survives: OBA-005 is the single normative reference.

### F1.3 — R97 vs R81 Concurrency Contradiction
**Status: RESOLVED**
C-007 replaced R81 with a write serialization guarantee. R97 is now explicitly scoped to operate "within the write serialization guarantee established by R81." The contradiction is eliminated: reads may be eventually consistent (max 30s lag); writes are serialized; the Write Gate's conflict detection is guaranteed to see all prior writes at Step 2.

**Residual concern (NEW-001, see §12):** The 30-second read lag is implementation-declared, not bounded by a testable mechanism. This is a partial untestability issue — see Dimension 5.

### F1.4 — Erasure vs Evidence Immutability
**Status: RESOLVED**
R18a creates a PII-scoped carve-out from R18's immutability requirement, conditioned on: (a) active Compliance Plugin, and (b) valid erasure request per §11.4. The SHA-256 of `[ERASED]` is specified (not "set to null" — content-addressed tombstone). No contradiction survives.

**Residual tension (CA-010 still open):** `history()` after erasure still conflicts with GDPR. R64 requires full version history. A pre-erasure version in `history()` contains the PII that was supposed to be erased. This is a real defect in the corrected spec — see NEW-002 in §12.

### F1.5 — Trust Formula for Entity KOs
**Status: RESOLVED**
C-009 split the trust formula into two paths: Claim/Inference KOs use the 4-component formula (including `evidence_quality`); Entity, Relationship, and Evidence KOs use a 3-component formula (authority×0.45, freshness×0.30, consistency×0.25). Trust is now defined for all KO types.

### F1.6 — R52 Grammatical Inversion
**Status: RESOLVED**
C-002 replaced "No component MUST interact with the Knowledge Store directly, bypassing the KSPort" with "All components MUST interact with the Knowledge Store exclusively through the KSPort. Direct access to the underlying storage medium, bypassing the KSPort, is prohibited." The prohibition is now unambiguous.

### F1.7 — KoValue Undefined
**Status: RESOLVED**
C-004 added a `KoValue` type definition to §1.2: scalar-only (string, integer, float, boolean, ISO 8601 date/datetime). MUST NOT be a JSON object, array, or nested structure. Two implementations now have a single conformant behavior.

### F1.8 — OBA:Agent Missing from Taxonomy
**Status: RESOLVED**
C-005 added `OBA:Agent` to §2.1 Organizational taxonomy. R28a added: Task Claim `subject_entity` MUST have `entity_type: OBA:Agent`. The R28 reference to "the Entity KO representing the requesting agent" is now closed.

### F1.9/F1.10 — Write Gate Step 5 Incomplete; R23 Recursive Write
**Status: RESOLVED**
C-010 added R15, R22, and predicate-registration checks to Write Gate Step 5. R23 is replaced: instead of a recursive write (Write Gate creating a KnowledgeGap Claim during validation — a protocol violation), it now emits a `KnowledgeGapSuggested` event. No recursive write occurs.

### F1.11 — Conformance Classes Undefined
**Status: RESOLVED**
C-019 replaced the two-class conformance section with four levels: Core (Part I + Part II), Protocol (+ Part III), Governance (+ Part IV), Full (all 161 requirements). Appendix C now maps each requirement to its conformance level.

### F1.12 — Predicate Free Text / R118 Unenforceability
**Status: RESOLVED (with operational risk — see NEW-003)**
C-011 changed `predicate` from SHOULD to MUST reference a registered Glossary term. Write Gate Step 5 now rejects Claims with unregistered predicates. R118 (one active Claim per subject+predicate+domain+period) is now enforceable because the predicate set is closed.

---

## Dimension 2 — Protocol Completeness

### Write Gate No-Action Path
**Status: RESOLVED**
C-006 added the `no_action` path. §7.1 output is `intent: create | update_existing | no_action`. The Step 4 table has the no-action row. The WriteAction enum includes `no_action`. The §7.4 prose states: "no write is performed and no event is emitted." Implementations have a single specified behavior for duplicate writes.

### Event Stream Timing Oracle
**Status: RESOLVED**
C-015 extended R65: "The event stream MUST NOT reveal the existence of withheld events through sequence numbering, timestamp gaps, or delivery latency patterns." Per-subscriber sequence IDs are required. The side-channel attack via sequence gaps is prohibited.

### Write Gate Concurrency
**Status: RESOLVED (with residual — NEW-001)**
R81's write serialization guarantee and R97's clarified scope close the contradiction. The residual issue (the 30-second lag is implementation-declared, making "max read lag" untestable by a third party) is flagged as NEW-001.

### KnowledgeGapSuggested Event
**Status: ADDED — verify completeness**
C-010 added `KnowledgeGapSuggested` to the Core Knowledge Events table (§9.1). The event is now normatively defined. Implementations that relied on R23's auto-created KnowledgeGap Claims must now handle the event. This is a behavioral change, not a spec defect — but implementations that do not handle this event will silently lose inference rejection signals.

---

## Dimension 3 — Ontology

### Entity Type Taxonomy
**Status: SUBSTANTIALLY IMPROVED**
`OBA:Agent` is added. All 5 KO types remain closed. No new defects introduced.

**Surviving issue:** OBA:Agent's relationship to OBA:Person is unspecified. Can an agent be assigned organizational roles? Does an OBA:Agent have a Manager (MANAGES relationship) or Owner? The taxonomy describes what an agent IS but not how it fits into the organizational ontology. This is a medium-severity gap — not a blocking defect but implementors will diverge. **(NEW-004, medium)**

### Relationship Vocabulary
**Status: UNCHANGED — open items survive**
C-011 (predicate MUST reference Glossary) closes the predicate free-text gap for Claims, but the Relationship Vocabulary (§3.3) still has no cardinality constraints. `MANAGES` allows many-to-many without restriction. `OWNS` allows a Team to be owned by unlimited people. Two implementations will enforce different cardinality assumptions.

**Finding from OBA-006-A §3.1 (relationship cardinality):** Still open. Medium severity. Explicitly deferred; not a v1.0 blocker per the correction register.

---

## Dimension 4 — Security

### Classification Ordering
**Status: RESOLVED**
C-003 added a normative total ordering: `public (0) < internal (1) < confidential (2) < restricted (3)`. R49 and all comparison operators now have a single canonical interpretation. The inverted security model (CA-011) cannot arise.

### Authority Registry Write Protection
**Status: RESOLVED**
R115a adds: Authority Registry MUST be `classification: restricted`. Write access reserved for authority_level ≤ 1 only. No agent MAY write it regardless of `write_domains`. The two-write privilege escalation attack (modify Authority Registry, then write as elevated role) is blocked.

**Residual:** R115a prohibits agents from writing the Authority Registry but doesn't specify what happens when a human with authority_level 1 credentials is compromised. This is out of scope for the specification (it's an operational security concern) — not a spec defect.

### Agent Impersonation of Binding Decisions
**Status: RESOLVED**
R27a: For binding Decision Claims, if `context.identity` matches an agent spec, `authoritative_role` MUST have authority_level ≥ 3. An agent cannot impersonate a Principal or Domain Authority in a binding decision. R27 (authority_level ≤ 2 for all Decision Claims) and R27a (agents restricted to authority_level ≥ 3 for binding decisions) are now consistent.

### Replay Attacks
**Status: RESOLVED**
R47 now requires: cryptographic signatures MUST include a nonce or timestamp; timestamps older than 60 seconds MUST be rejected. The 60-second window is specific and testable.

### Event Stream Timing Oracle
**Status: RESOLVED** (see Dimension 2)

### Classification Ordering in Federation Context
**Status: PARTIALLY RESOLVED**
Within a single Brain, the ordering is now normative and unambiguous. In a federation context (multiple Brains), the ordering applies to each Brain independently. Since federation is out of scope for v1.0, this is not a spec defect in the corrected document — but the spec still makes no statement about cross-Brain classification equivalence. This will become a defect when federation is specified.

---

## Dimension 5 — Distributed Systems

### Concurrency Model
**Status: RESOLVED (with residual — NEW-001)**
The write serialization guarantee (R81) eliminates the R81 vs R97 contradiction. All implementations must serialize writes. Read operations remain eventually consistent with a declared maximum lag.

**NEW-001 — Read Lag Untestability (Medium)**
*Evidence:* R81 states: "The maximum read lag MUST NOT exceed 30 seconds." This is a MUST requirement. However, R81 also says the lag is "declared in the Brain's `_governance/oba-manifest.md`." If an implementation declares a 25-second lag in the manifest, this satisfies the MUST textually — but a conformance test cannot independently verify that the implementation actually achieves 25-second lag without a timing test harness. The requirement is partially testable (presence in manifest) but the claimed performance is untestable without operational testing.
*Severity:* Medium.
*Type:* Specification defect (untestable MUST in non-manifest-validated dimension).
*Interoperability impact:* Two implementations may declare different lags (10s vs 29s) and both claim conformance. Read-time caching strategies diverge.

### Ko_id Collision in Distributed Deployments
**Status: OPEN — Explicitly Deferred**
IOR-001 is not addressed in this correction cycle. Ko_id uniqueness is scoped to a single Brain. The format `[type]-[slug]-[YYYYMMDD]-[seq]` has no Brain namespace component. Cross-Brain exchange will produce collisions. This is deferred to the OBA Federation Protocol RFC. The corrected OBA-005 is explicitly a single-Brain specification.

### Clock Assumptions
**Status: OPEN — Not Addressed**
R81's 30-second lag and R47's 60-second timestamp window both assume clock synchronization between clients and servers. No NTP/PTP requirement is stated. A client with a 2-minute clock drift will have all signed requests rejected by the 60-second window. This is a real operational gap but was not in the correction register. **(Deferred — medium severity)**

---

## Dimension 6 — AI Governance

### SOUL.md Token Limit Portability
**Status: RESOLVED**
C-016 replaced the 1500-token limit (tokenizer-relative) with a 6000 Unicode code point limit (portable). Any conformance test can count code points. The implementation MAY additionally enforce a tokenizer-specific limit. The normative constraint is now machine-verifiable by any external auditor.

### Agent Impersonation
**Status: RESOLVED** (see Dimension 4 — R27a)

### Agent Lifecycle Timing (CA-015)
**Status: OPEN — Not Addressed**
The "30–90 days" piloting window in §14.3 is still expressed as guidance, not a MUST. Two implementations will enforce different interpretations (SHOULD vs MUST for the minimum duration). This is a medium-severity conformance ambiguity.

**NEW-005 — OBA:Agent Entity Required but Agent Registry Not Specified (Medium)**
*Evidence:* C-005 added R28a: Task Claim `subject_entity` MUST be an `OBA:Agent` entity. This requires every agent to have a committed Entity KO before it can create Task Claims. However, no Write Gate step validates that the requesting agent's `context.identity` matches an existing `OBA:Agent` Entity KO. R91 validates that `authoritative_role` exists in the Authority Registry, but there is no equivalent requirement that `context.identity` resolves to an `OBA:Agent` Entity KO. An agent can authenticate (R46), receive a CallerContext, and write Task Claims with a `subject_entity` pointing to any Entity KO — the MUST in R28a checks the subject_entity's entity_type but does not enforce that subject_entity corresponds to the *actual* calling agent.
*Severity:* Medium (agent identity spoofing in Task Claims).
*Type:* Specification defect.
*Interoperability impact:* Implementations that enforce the mapping (context.identity == subject_entity KO) vs. implementations that only check entity_type will diverge.

---

## Dimension 7 — Standards Readiness

Re-evaluating OBA-006-D's 10 criteria against the corrected specification:

| Criterion | Previous | Now | Change |
|-----------|----------|-----|--------|
| 1. Document structure | △ | △ | No change — revision history still absent; document metadata incomplete |
| 2. Terminology completeness | ✗ | ✓ | §1.9 defines all 16 missing types; KoValue defined in §1.2 |
| 3. Requirements testability | ✗ | △ | R146 (SOUL.md) fixed; R155 (health log) fixed; R81 lag partially untestable (NEW-001); R129, R127 still human-actor MUSTs |
| 4. Internal consistency | ✗ | ✓ | All 3 contradictions resolved |
| 5. Conformance classes | ✗ | ✓ | 4 levels defined with requirement mappings in Appendix C |
| 6. Abstract syntax (OMG) | △ | △ | QueryFilter grammar remains; everything else still informal |
| 7. IPR policy | ✗ | ✗ | Not addressed — organizational requirement |
| 8. Normative/informative | △ | △ | Appendix D added; but inline guidance/prose still not consistently labeled |
| 9. Normative references | △ | △ | GDPR still not listed as normative reference despite R121; ReactiveX still uncited |
| 10. Migration guide | ✗ | ✗ | Not addressed — deferred to separate deliverable |

**Score change:** From 0✓/4△/6✗ to 3✓/4△/3✗ per body.

**Two previously blocking technical criteria (2, 4, 5) are now satisfied.** Three organizational/process criteria (7, 10) and two structural criteria (1, abstract syntax) remain unsatisfied — but criteria 7 and 10 are not technical defects in the specification itself; they are pre-publication process requirements.

**Untestable MUST requirements remaining:**

| Req | Issue | Severity |
|-----|-------|----------|
| R129 | Domain Steward MUST resolve within 48 hours — human actor, no machine-verifiable evidence | Medium |
| R127 | Global Brain Steward MUST designate replacement within 7 days — human actor | Medium |
| R81 | Maximum read lag ≤ 30 seconds — declared in manifest but performance not independently testable | Medium |
| R69 | "representative cross-section" when truncated — still undefined | Low |

---

## Dimension 8 — Interoperability

Re-evaluating OBA-006-C's 12 IOR risks:

| Risk | Previous | Now | Reason |
|------|----------|-----|--------|
| IOR-001 — ko_id collision | Critical | Critical | Deferred — no brain namespace added |
| IOR-002 — confidence divergence | High | Low | C-001 (base case) and R22 canonical formula reduce divergence; product formula is now the single authoritative formula |
| IOR-003 — predicate free text | High | Resolved | C-011 — predicate MUST reference Glossary; deduplication is now tractable |
| IOR-004 — authority_source migration | Critical | Critical | Deferred — no migration guide |
| IOR-005 — KoValue incompatibility | High | Resolved | C-004 — KoValue is scalar-only, fully specified |
| IOR-006 — no standard serialization | High | High | Not addressed |
| IOR-007 — no HTTP binding | High | High | Not addressed — deferred |
| IOR-008 — event stream protocol | Medium | Medium | Not addressed |
| IOR-009 — classification ordering | Critical | Resolved | C-003 — total ordering normative |
| IOR-010 — Authority Registry equivalence | High | High | Not addressed — cross-Brain role resolution still undefined |
| IOR-011 — domain name registry | Medium | Medium | Not addressed — deferred |
| IOR-012 — cross-Brain provenance | High | High | Not addressed |

**Critical risks: 2 (both deferred). High risks: 4 (all deferred or out of scope for v1.0 single-Brain spec). 4 risks resolved.**

The remaining IOR risks are all federation/multi-Brain concerns. Since OBA-005 is explicitly scoped to a single Brain, these are appropriate deferred items, not defects in the v1.0 spec.

---

## Dimension 9 — Conformance Ambiguities

Re-evaluating OBA-006-B's 15 CA findings:

| ID | Previous | Now | Reason |
|----|----------|-----|--------|
| CA-001 — inference_depth base case | Critical | Resolved | C-001 |
| CA-002 — deductive confidence formula | High | Resolved | R22 canonical; Phase 2 informative only |
| CA-003 — trust formula for entities | High | Resolved | C-009 split formula |
| CA-004 — Write Gate Step 5 vs R15/R22 | High | Resolved | C-010 — Step 5 now lists R15, R22 |
| CA-005 — inline vs standalone relationship | High | Open | Not addressed; R17 "carries no properties" vs "requires governance" still ambiguous |
| CA-006 — query() without page parameter | Medium | Resolved | R56 is clear; the confusion was created by the undefined no-action behavior in bulk_write; R56 is unchanged but the spec is cleaner overall |
| CA-007 — source_type vs evidence_type vocab | Medium | Open | Not addressed; two vocabularies with overlapping terms |
| CA-008 — R15 lower bound vs §10.1 range | Medium | Resolved | R15 is normative; §10.1 is advisory — the corrected spec now consistently uses this framing |
| CA-009 — Domain Steward 48-hour enforcement | Medium | Open | R129 still applies to human actor; machine enforcement undefined |
| CA-010 — history() after erasure | Critical (legal) | Open | R64 vs GDPR tension survives; R18a covers Evidence KO field erasure but history() still returns pre-erasure snapshots |
| CA-011 — classification ordering | Critical | Resolved | C-003 |
| CA-012 — bulk_write on_conflict: skip | Medium | Open | ConflictMode added to §1.9 Type Reference but `skip` behavior (silent vs. succeeded) still not precisely defined |
| CA-013 — SUPERSEDES relationship required | Medium | Open | Not addressed |
| CA-014 — query() without total_count | Low | Open | Not addressed; permitted behavior |
| CA-015 — agent pilot duration | Low | Open | "30–90 days" still advisory in prose |

**6 of 15 CA findings resolved. 9 remain open.**

---

## Section 11 — Remaining Issues After Corrections

### Critical (Specification Defects)

None survive as specification defects within the single-Brain scope. The three previously-critical internal contradictions (R18 vs R121, R81 vs R97, R52 inversion) are all resolved.

### High (Real Defects in the Corrected Spec)

**H-001 — CA-010: history() After Erasure Creates GDPR Liability**
R64 requires full version history. §11.4 Erasure Protocol replaces the KO's body with a tombstone. The pre-erasure version in `history()` still contains the erased PII. Two implementations will diverge: one returns full history (R64-conformant, GDPR-risky); one redacts pre-erasure versions (GDPR-compliant, R64-non-conformant). OBA-005 v1.0-patch1 does not resolve this. A normative decision is required.

**H-002 — CA-005: Inline vs Standalone Relationship Ambiguity**
R17 says inline form "when the relationship carries no properties." §1.5 says standalone "only when the relationship itself carries properties that require governance." "Carries no properties" ≠ "requires governance." A MANAGES relationship with no explicit properties but with lifecycle semantics (start/end dates stored in Claims about the relationship) is unresolvable by two independent implementations. One will use inline; the other, standalone.

### Medium (Conformance Ambiguities Remaining)

**M-001 — CA-012: ConflictMode `skip` Semantics Still Ambiguous**
`ConflictMode` is now defined (C-018, §1.9), but the definition only says `skip` means "omit conflicting KO from batch." It does not specify whether the skipped ko_id appears in `succeeded`, `failed`, or neither. Three implementations will produce different `BulkWriteResult` structures.

**M-002 — CA-007: source_type vs evidence_type Vocabulary Mismatch**
Two distinct vocabularies with overlapping terms (`system_trace` appears in both; `artifact` maps to `document` in some readings). No cross-vocabulary validation rule exists. Implementations that enforce cross-consistency will reject valid KOs from implementations that don't.

**M-003 — NEW-001: R81 Maximum Read Lag Partially Untestable**
(See §12 below)

**M-004 — NEW-005: OBA:Agent Entity Not Bound to context.identity**
(See §12 below)

**M-005 — CA-009: R129 Domain Steward 48-Hour MUST Is Human-Actor**
No machine-enforceable proxy for the 48-hour resolution requirement is specified. One implementation emits an event; another auto-escalates; both claim conformance.

---

## Section 12 — New Issues Introduced by Corrections

### NEW-001 [Medium] — R81 Write Serialization Performance Untestable

**Evidence:** C-007 replaced eventual consistency with write serialization. R81 now states: "every committed write MUST be visible to all subsequent Write Gate operations before those Write Gates reach Step 2" AND "The maximum read lag MUST NOT exceed 30 seconds." The 30-second ceiling is a MUST requirement. But 30 seconds is a performance SLA, not a structural protocol property. A conformance test cannot verify latency without a live testing environment with controlled write volume.

**Severity:** Medium.

**Type:** Specification defect (untestable performance MUST).

**Interoperability impact:** An implementation with a 31-second read lag under load is technically non-conformant but indistinguishable from a conformant one without timing tests. Two implementations with different replication strategies (synchronous two-phase commit vs. fast async replication) will have different worst-case lags. Neither can be excluded by the specification's testable requirements.

**Proposed correction (minimal):** Add: "A conformance test for R81 MAY be conducted by measuring the elapsed time between a `write()` completing successfully and a subsequent `read()` returning the written KO in an otherwise idle Brain. If this time exceeds 30 seconds, the implementation is non-conformant."

---

### NEW-002 [High] — C-008 Does Not Close the history() PII Exposure Gap

**Evidence:** R18a permits PII fields on Evidence KOs to be replaced with `[ERASED]`. This fixes the write-time immutability conflict. But `history()` (R64) returns all prior versions of the KO. Version N-1 (before erasure) contains the full original `raw_ref`, `captured_at`, `captured_by`, and `content_hash`. The erasure tombstone is Version N. Any caller with sufficient clearance can call `history()` and retrieve the pre-erasure content.

C-008 added "For Evidence KOs, the erasure scope is limited to the PII-bearing fields as defined in R18a" to Step 3 of the Erasure Protocol — but this applies only to the current committed state, not to `history()` responses.

**Severity:** High (legal liability under GDPR Article 17, which requires erasure of personal data, not just replacement of the current record).

**Type:** Specification defect (incomplete erasure protocol creates legal non-compliance for any Brain operating in a GDPR jurisdiction).

**Interoperability impact:** Implementations in GDPR-compliant jurisdictions will redact history() responses; implementations elsewhere will not. A Brain migrated from jurisdiction A to jurisdiction B will have history() behavior change.

**Proposed correction (minimal):** Add to §6.6 (history operation) and to the Erasure Protocol: "When an Evidence KO has been erased per §11.4 and R18a, `history()` MUST NOT return any version containing the erased fields in their pre-erasure state. The version history returned MUST begin at the version in which the erasure tombstone was committed, with earlier versions omitted."

---

### NEW-003 [Medium] — C-011 Predicate MUST Creates Operational Bootstrap Problem

**Evidence:** C-011 changed `predicate` from SHOULD to MUST reference a registered Domain Glossary term. The Write Gate now rejects Claims with unregistered predicates. This is correct for ongoing operation.

However: to register a new predicate, a Glossary entry must be created first. To create a Glossary entry, the Domain Steward writes to the Domain Glossary. The Domain Glossary is a governed document. Writing to it passes through the Write Gate. What type of KO is a Glossary entry? The specification does not define the `glossary_entry` as a KO type or subtype — it is described in §12.2 as a "governed document" with a YAML schema.

If Glossary entries are not Claims or other KO types — they are files in `_governance/` — then they are outside the Write Gate entirely, and the bootstrap is operational (administrator writes the file). If they ARE Claims, what is their predicate? (The predicate must be a registered Glossary entry — circular.)

**Severity:** Medium (ambiguity blocks first-time Brain setup and predicate registration workflow for new domains).

**Type:** Specification defect (bootstrap protocol for Domain Glossary is undefined).

**Interoperability impact:** Implementation A treats Glossary entries as flat files outside the Write Gate (administrator-only, no audit trail). Implementation B models them as Decision Claim KOs. The two Brains have incompatible Glossary governance.

---

### NEW-004 [Medium] — OBA:Agent Taxonomy Entry Lacks Governance Semantics

**Evidence:** C-005 added `OBA:Agent` to §2.1 Organizational. The definition is: "An autonomous software agent registered in an OBA Brain with a defined capability set, domain scope, and lifecycle managed via an Agent Specification (§14.1)." No Relationship Vocabulary entries apply to `OBA:Agent`. Specifically: Can a `OBA:Agent` be the `from_entity` in a `MANAGES` relationship? `OBA:Agent` is not in the domain of `MANAGES` (§3.3 lists `Person | Role`). Can an agent OWNS a system? Again, domain is `Team | Person`.

Two implementations will independently extend the Relationship Vocabulary to cover Agent relationships. Their extensions will be incompatible.

**Severity:** Medium.

**Type:** Specification defect (new entity type not integrated into Relationship Vocabulary).

**Interoperability impact:** Organizational charts that include agents (a common AI-governance requirement) cannot be expressed portably.

---

### NEW-005 [Medium] — OBA:Agent Entity Not Bound to context.identity in Write Gate

**(See Dimension 6 above for full analysis.)**

The Write Gate validates that `subject_entity.entity_type == OBA:Agent` (R28a) but does NOT validate that `subject_entity.ko_id` corresponds to the authenticated caller's `context.identity`. An agent can create Task Claims on behalf of another agent by using a different agent's Entity KO as `subject_entity`.

---

### Examination of C-009 — Split Trust Formula Behavioral Divergence

C-009 changed Entity, Relationship, and Evidence KO trust scoring. Before the correction, three implementations diverged (CA-003): two assigned different weights to the absent `evidence_quality` component; one returned entities unscored. After the correction, a single formula is specified. No new behavioral divergence is introduced by the correction itself.

**Residual:** R109 states implementations MAY configure weights, and "any weight configuration MUST sum to 1.0." For the 4-component formula, the sum constraint is clear. For the 3-component formula, the same R109 applies: implementations may customize the 0.45/0.30/0.25 split, as long as it sums to 1.0. This is unchanged from before. No new issue introduced.

---

### Examination of C-007 — Write Serialization Breaking Change

C-007 imposes write serialization where OBA-005 v1.0 permitted eventual consistency. Does this break any existing requirement?

R80 (own-writes are always visible within a session) is now a special case of the general write serialization guarantee. No conflict.

R79 (single write is atomic) is unaffected.

R88 (DISPUTED routing on conflict) is strengthened by write serialization — the second Write Gate is guaranteed to see the first write. No conflict; behavior is tightened.

R97 (both writes complete correctly or one is rejected) is now explicitly scoped to the write serialization guarantee. No conflict.

**Conclusion:** C-007 introduces no new requirement conflicts. It does impose a stronger consistency requirement that some eventually-consistent storage backends (e.g., CRDTs, Cassandra default) cannot satisfy without architectural changes. This is a migration issue for Phase 3 implementations (not a spec defect).

---

## Section 13 — Verdict

### Summary Scorecard

| Category | Before Corrections | After Corrections |
|---------|-------------------|-----------------|
| P0 defects (incompatible implementations) | 11 | 0 (all resolved) |
| P1 defects (security vulnerabilities) | 4 | 0 (all resolved) |
| P2 defects (untestable MUST) | 2 critical | 1 medium (NEW-001: R81 lag) |
| P3 defects (missing definitions) | 3 | 0 (all resolved) |
| New defects introduced | 0 | 5 (2 high, 3 medium) |
| Surviving CA findings | 15 | 9 (6 resolved) |
| IOR risks (single-Brain scope) | N/A | 0 critical within scope |

### Critical Defects Remaining: 0

All 3 internal contradictions are resolved. All 4 security vulnerabilities are patched. All 11 P0 incompatible-implementation defects are resolved.

### High Defects Remaining: 2

**H-001 (CA-010):** `history()` after erasure exposes pre-erasure PII. This is a real defect with legal implications.

**NEW-002:** C-008 does not close the `history()` PII exposure gap (same root cause as H-001 — these are the same finding from two perspectives).

H-001 and NEW-002 are the same defect: the Erasure Protocol does not extend to `history()`. This is one high-severity remaining defect.

### Medium Defects Remaining: 5

M-001 (CA-012: `skip` semantics), M-002 (CA-007: vocabulary mismatch), M-003 (NEW-001: R81 lag), M-004 (NEW-005: Agent identity binding), M-005 (CA-009: human-actor MUST), NEW-003 (predicate bootstrap), NEW-004 (OBA:Agent in Relationship Vocabulary).

That is 7 distinct medium-severity issues. However, of these, 3 (M-001, NEW-003, NEW-004) have minimal proposed corrections that are single-sentence additions to the specification. M-002 and NEW-004 are pre-existing issues not introduced by corrections.

### Verdict

## `READY AFTER MINOR CORRECTIONS`

**Justification:**

The 20 corrections resolved all 11 P0 and 4 P1 blocking defects. The specification no longer contains incompatible-implementation defects or security vulnerabilities within its single-Brain scope.

One high-severity defect remains (H-001/NEW-002: history() after erasure). This is a real defect but it affects only Brains that: (a) contain PII, (b) process erasure requests, and (c) have callers using `history()` on erased KOs. A one-sentence correction to §6.6 and the Erasure Protocol would close it.

Seven medium-severity issues remain. All are either:
- Pre-existing issues explicitly deferred from the correction register (CA-005, CA-007, CA-009, CA-013, CA-015)
- New issues introduced by corrections that have minimal one-sentence fixes (NEW-001, NEW-003, NEW-004, NEW-005)
- Conformance ambiguities with low interoperability impact (M-001, CA-012)

No deferred items (federation, HTTP binding, IPR policy, migration guide) are counted against the technical readiness verdict. Those are pre-publication process requirements that no standards body expects in v1.0 of a core metamodel specification.

**Before open standard submission, the following corrections MUST be applied:**

1. **Mandatory:** Extend the Erasure Protocol to cover `history()` responses — one sentence in §6.6 and §11.4.
2. **Strongly Recommended:** Define `skip` semantics precisely in `BulkWriteResult` — one sentence in §6.9.
3. **Strongly Recommended:** Define the Domain Glossary registration protocol and its relationship to the Write Gate — one paragraph in §12.2.
4. **Strongly Recommended:** Bind `subject_entity.ko_id` in Task Claims to the authenticated caller's identity — one sentence in R28 or Write Gate Step 1.
5. **Recommended:** Add `OBA:Agent` to the Relationship Vocabulary domain/range columns for `MANAGES` and `OWNS` — one table cell update per affected row.

The corrected specification, with these five additional minimal fixes, is ready for submission to an OASIS or Open Group TC for formal review and publication process.

---

*OBA-006-G — Post-Correction Adversarial Review  
Version 1.0 — Status: Final  
Verdict: READY AFTER MINOR CORRECTIONS  
Remaining blocking defect: 1 (history-after-erasure PII exposure)  
Remaining medium defects: 7*
