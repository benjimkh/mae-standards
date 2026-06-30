# OBA Phase 2 — First Principles

**Status:** Complete  
**Purpose:** Define Organizational Brain Architecture from first principles, independent of Filmnet, CAOS, or any specific framework. These answers form the philosophical foundation upon which all architectural decisions rest.

---

## Foreword: Why First Principles Matter

Architecture without philosophy produces systems that are internally consistent but externally incoherent — technically correct answers to the wrong questions. Every significant architectural decision in OBA will derive from one or more of the principles defined in this document. When two architectural options are in tension, the first-principles answer determines which wins.

This is not a philosophical exercise. It is a load-bearing document.

---

## 1. What is Knowledge?

**The naive answer:** Knowledge is information that has been verified.

**The problem with the naive answer:** Who verified it? By what method? As of when? For what purpose? Verification without context is meaningless — a fact "verified" by a biased source, using an outdated method, for a different domain, is not knowledge in any useful sense.

**The OBA answer:**

*Knowledge is a contextually valid claim about an entity or relationship, held by an authorized source, supported by traceable evidence, within a defined scope and time boundary.*

This definition has five components, each of which is architectural:

1. **Contextually valid** — truth is context-dependent. What is true for the backend team may not be true for the mobile team. What was true in Q1 may not be true in Q3.

2. **Claim about an entity or relationship** — knowledge is not freestanding text. It is an assertion about something specific. The entity is the anchor; the claim is the assertion.

3. **Held by an authorized source** — authority is organizational, not epistemic. The CFO's authority on revenue numbers does not derive from their personal brilliance; it derives from their organizational role.

4. **Supported by traceable evidence** — a claim without evidence is an opinion. OBA requires that evidence be explicitly attached, not assumed.

5. **Within a defined scope and time boundary** — knowledge has a domain (this claim applies to engineering, not to finance) and a temporal window (this claim was true from 2026-01-01 to 2026-06-30).

**Architectural implication:** Every knowledge object in OBA carries: entity, claim, authority_source, evidence, scope, valid_from, valid_to, confidence.

---

## 2. What is Organizational Memory?

**The naive answer:** Organizational memory is the sum of what the organization's members know.

**The problem:** Individual members leave. Their knowledge leaves with them unless it has been externalized. An organization whose memory is entirely in its members' heads is not an organization — it is a collection of individuals who happen to share a building.

**The OBA answer:**

*Organizational memory is the accumulated explicit knowledge that the organization maintains independently of any specific individual, accessible to any authorized member, and persistent across organizational change.*

This definition has three consequences:

1. **Explicit, not tacit.** Only knowledge that has been externalized and committed to a persistent store constitutes organizational memory. Knowledge that exists only in someone's head is not organizational memory — it is personal memory borrowed by the organization.

2. **Independent of individuals.** If the CTO leaves tomorrow, the organization's memory of every decision they made, every system they designed, and every strategy they approved must survive. The brain drain problem is a knowledge architecture failure.

3. **Accessible and persistent.** Memory that exists but cannot be retrieved is not operational memory. Memory that degrades without maintenance is not trustworthy memory.

**Three types of organizational memory, each requiring distinct governance:**

| Type | Content | Decays? | OBA home |
|------|---------|---------|---------|
| Semantic | What things are, what they do, what relationships exist | Slowly | Knowledge objects and entity profiles |
| Episodic | What happened, when, and why — events and their consequences | Moderately | Meeting summaries, decision records, incident postmortems |
| Procedural | How to do things — repeatable processes and skills | Slowly if maintained | Agent skills, runbooks, playbooks |

**Architectural implication:** OBA does not have "documents." It has three distinct memory types, each with distinct schemas, lifecycle rules, and retrieval patterns.

---

## 3. What is Truth?

**The naive answer:** Truth is what corresponds to reality.

**The problem:** Organizations operate at a distance from raw reality. They receive reports about reality from instruments, people, and systems — each of which introduces interpretation, delay, and potential error. "Reality" as experienced by an organization is always mediated.

**The OBA answer:**

*In an organizational context, truth is the best available approximation of reality, expressed as a claim with an explicit confidence level, a defined evidence basis, and a time boundary.*

This is not relativism — it is engineering realism. A database schema IS a truth about what fields exist. An engineering decision IS a truth about what direction was chosen. A financial report IS a truth about performance in a specific period. These truths are objective, but they are bounded.

**Three properties of OBA truth:**

1. **Confidence-weighted.** Truth in OBA is expressed as a confidence score (0.0–1.0), not a binary. A high-confidence observation from direct system inspection is `confidence: 0.95`. An inference from two other claims is `confidence: 0.7`. The confidence propagates: a chain of three inferences, each at 0.9, yields `0.9³ = 0.73`.

2. **Temporally bounded.** No claim is permanently true. Every claim has a validity window. The absence of a valid_to date means "currently believed to be true" — not "eternally true."

3. **Evidence-anchored.** An OBA claim that cannot reference its evidence is not a truth claim — it is an assertion. Assertions may be temporarily accepted but must be flagged as requiring evidence.

**Architectural implication:** OBA does not store documents that assert facts. It stores confidence-weighted, evidence-anchored, temporally bounded claims. The document is the container; the claim is the content.

---

## 4. What is Authority?

**The naive answer:** Authority is expertise. The person who knows the most about something is authoritative about it.

**The problem:** Organizational authority is not the same as personal expertise. The CTO may not be the most technically expert person in the organization, but their architectural decisions are binding. The CFO may not understand the nuances of a financial instrument, but their revenue forecast is the official organizational position.

**The OBA answer:**

*Authority is the organizational right to make a binding claim about a specific entity within a specific domain, conferred by role and validated by process.*

Authority in OBA is:

1. **Role-based, not expertise-based.** Authority is conferred by position in the organization, not by personal knowledge. This is how organizations actually function.

2. **Domain-specific.** The CTO has authority over technology claims, not HR claims. Authority does not transfer across domains.

3. **Explicitly declared.** OBA maintains an Authority Registry — a declaration of which roles have authority over which knowledge domains. This registry is a governance artifact, not a technical one.

4. **Hierarchical and delegable.** The CEO has authority over all domains. They delegate domain authority to department heads, who may further delegate to team leads. The chain of delegation must be traceable.

**The distinction between authority and correctness:**

High authority does not imply correctness. The CEO can be wrong. An authority claim with contradicting high-quality evidence should be flagged as a dispute — not silently overridden by deference. OBA acknowledges the tension between organizational authority and empirical accuracy, and provides a dispute mechanism rather than forcing a resolution algorithm.

**Architectural implication:** OBA's Authority Registry maps: Role → Domain → Authority Level. Claims carry their authority source. Conflict resolution uses the authority hierarchy as a tiebreaker when evidence quality is equal.

---

## 5. What is Trust?

**The naive answer:** Trust is confidence in a source.

**The OBA answer:**

*Trust in a knowledge claim is a computed score derived from the authority of the source, the quality of the evidence, the temporal freshness of the claim, and its consistency with related claims.*

Trust is not given — it is computed. The formula:

```
trust(claim) = f(
  authority(source) × 0.30,
  evidence_quality(claim) × 0.35,
  freshness(claim) × 0.20,
  consistency(claim, related_claims) × 0.15
)
```

The weights are defaults — each organization may calibrate them based on their domain's trust requirements (a hospital may weight evidence_quality higher; a startup may weight freshness higher).

**Trust is not binary:** A claim with `trust: 0.85` is more trusted than one with `trust: 0.60` but both can be used — the difference is in how much downstream confidence they contribute and how urgently they require review.

**Trust decays over time:** The freshness component decreases as the claim ages relative to its domain's rate of change. A claim about a software library version decays faster than a claim about a country's geography.

**Architectural implication:** OBA agents compute trust before using any knowledge claim in a response. Claims below a threshold trigger explicit uncertainty disclaimers. Claims at zero trigger knowledge gaps — the system acknowledges it does not know, rather than hallucinating.

---

## 6. What is Confidence?

**Confidence vs. trust:**

Trust is about the *source* and *evidence* of a claim. Confidence is about the claim's *position in the inference chain* and the *certainty of the observer*.

*Confidence is the system's internal assessment of how likely a claim is to accurately represent organizational reality, considering its derivation path and the certainty of its inputs.*

**Confidence propagation rules:**

- Direct observation: `confidence: 0.90–0.95` (not 1.0 — instruments and observers can err)
- Human-reported claim: `confidence: 0.75–0.85` (depends on reporter's domain expertise)
- Single inference from two high-confidence claims: multiply input confidences
- Consensus of independent sources: `min(inputs) + reconciliation_bonus`
- Assumption without evidence: `confidence: 0.40–0.60` (depends on domain stability)

**Confidence vs. status:**

A document can be `status: active` and `confidence: 0.60`. Active means it is the current authoritative record. Confidence means the system is uncertain about its accuracy. Both can be true simultaneously — and the distinction matters enormously for how agents use the claim.

**Architectural implication:** Confidence is a required field on every knowledge claim. It propagates through inference chains. It informs retrieval ranking. It triggers review thresholds.

---

## 7. What is Ownership?

**The naive answer:** Whoever wrote a document owns it.

**The OBA answer:**

*Ownership is the ongoing responsibility to maintain, validate, and vouch for the accuracy of a knowledge claim. It is distinct from authorship (who created it) and from authority (who has the organizational right to make the claim).*

Ownership has three distinct roles in OBA:

1. **Authorship** — who created the document. Immutable once set. Traced via git commit and frontmatter `created_by`.

2. **Ownership** — who is currently responsible for the document's accuracy. Can change as teams evolve. Set via frontmatter `owner`. When an owner leaves, ownership must be explicitly transferred — orphaned ownership is a governance defect.

3. **Authority** — which organizational role confers the claim's binding status. Separate from the person who wrote it or maintains it.

**Why these three must be distinguished:**

An agent (PA) may author a document summarizing the CTO's decision. The CTO's role carries the authority. The CTO or their designated delegate owns the document (is responsible for its continued accuracy). These are three different concepts that must be modeled separately.

**Architectural implication:** Every knowledge object in OBA carries `created_by`, `owner`, and `authority_source` as distinct fields. Orphaned ownership (owner left organization) triggers an ownership transfer workflow.

---

## 8. What is Freshness?

**The naive answer:** Freshness is how recently something was written.

**The problem:** Some knowledge changes slowly (the company's founding date never changes). Some knowledge changes fast (the current deployment environment changes daily). Using a single freshness definition for all knowledge produces false alarms on stable knowledge and false confidence in volatile knowledge.

**The OBA answer:**

*Freshness is the proportion of a knowledge claim's expected validity window that has been consumed. A claim that has consumed 90% of its validity window is stale regardless of when it was written.*

```
freshness(claim) = 1.0 - (elapsed_time / expected_validity_window)
```

Expected validity windows are set by:
1. Knowledge tier (Tier 1 operational: 90 days; Tier 4 permanent: infinite)
2. Domain decay rate (software dependency versions: 30 days; organizational strategy: 1 year)
3. Explicit TTL overrides on individual documents

**Freshness ≠ accuracy:**

A fresh document may be wrong. A stale document may still be accurate. Freshness triggers a review request — it does not trigger automatic invalidation.

**Architectural implication:** OBA computes freshness dynamically at query time, not at write time. A document written 45 days ago with a 90-day TTL has `freshness: 0.50`. At 91 days, `freshness: 0.0` — a flag, not a deletion.

---

## 9. What is Context?

**The naive answer:** Context is the background information needed to understand something.

**The OBA answer:**

*Context is the bounded set of conditions under which a knowledge claim is valid. It defines the claim's scope of applicability across organizational dimensions.*

OBA defines five context dimensions:

| Dimension | Example | Effect on validity |
|-----------|---------|-------------------|
| **Temporal** | Valid 2026-Q1 only | Claim expires when temporal boundary is exceeded |
| **Organizational** | Valid for Engineering team | Claim does not apply to Marketing team's operations |
| **Domain** | Valid for payment systems | Claim does not apply to content management |
| **Classification** | Restricted to executives | Claim is not accessible to general employees |
| **Geographic** | Valid for Iran market | Claim does not apply to international operations |

**Context is inherited:**

When an agent retrieves a knowledge claim, it implicitly filters by context. A claim that is valid for the backend team but is retrieved by an agent operating in the mobile team context must be flagged as "may not apply to your context."

**Architectural implication:** Knowledge retrieval in OBA is always context-aware. The querying agent's context is a first-class input to retrieval.

---

## 10. What is Provenance?

**The naive answer:** Provenance is where something came from.

**The OBA answer:**

*Provenance is the complete, traceable chain of evidence that produced a knowledge claim — from raw observation through all transformations, inferences, and human interpretations, to the current claim.*

OBA's provenance model has four levels:

| Level | Type | Example | Confidence |
|-------|------|---------|-----------|
| L1 | Direct Observation | Agent read config file, found `db_host=10.0.0.1` | 0.90–0.95 |
| L2 | Human Report | CTO said "we're targeting 100K subscribers by Q4" | 0.75–0.85 |
| L3 | Inference | Derived from two L1 observations: "service A calls service B" + "service B owns database C" → "service A indirectly accesses database C" | Product of input confidences |
| L4 | Assumption | "Based on industry norms, the test coverage is probably around 70%" | 0.40–0.60 |

**Provenance enables:**

1. **Error propagation tracing.** When a claim is found to be wrong, follow the provenance chain to find every downstream claim that inherited it.
2. **Trust recalibration.** When a source's reliability changes, all claims from that source can be re-evaluated.
3. **Staleness detection.** When a raw source is updated, all claims derived from it are flagged for review.

**Architectural implication:** Every knowledge claim carries a `provenance` block with: `level`, `source`, `source_type`, `extracted_at`, `evidence_refs[]`, and `derived_from[]` (for inferences).

---

## 11. What is Evidence?

**The naive answer:** Evidence is proof.

**The OBA answer:**

*Evidence is any observation, document, measurement, or testimony that increases or decreases the confidence of a knowledge claim. Evidence is not binary — it has a type, a quality, and a weight.*

**Evidence types and their default weights:**

| Type | Description | Weight |
|------|-------------|--------|
| System trace | Direct machine-generated observation (log file, API response, database query) | 0.95 |
| Artifact | Document, configuration, code that can be independently verified | 0.85 |
| Expert testimony | Statement by a domain authority (CTO on architecture, CFO on financials) | 0.80 |
| Peer testimony | Statement by a knowledgeable participant (engineer describing their system) | 0.70 |
| Secondary report | Summary of another document or conversation | 0.60 |
| Consensus | Agreement among multiple independent sources | Highest of inputs + 0.10 |
| Single source | One person's unverified recollection | 0.50 |

**Evidence is attached, not embedded:**

Claims do not include full evidence text — they reference evidence objects. The evidence objects are separate knowledge records. This allows multiple claims to reference the same evidence, and allows evidence to be updated or invalidated independently.

**Architectural implication:** OBA's knowledge model has two distinct object types: Claims and Evidence. Claims reference Evidence objects. Evidence objects are knowledge records in their own right.

---

## 12. What is Reasoning?

**The naive answer:** Reasoning is thinking.

**The OBA answer:**

*Reasoning is the explicit process by which an agent derives new knowledge claims from existing ones, producing a traceable inference chain that can be audited, challenged, and revised.*

**Two types of reasoning in OBA:**

1. **Deductive:** Certain conclusions from certain premises.
   - "If the payment service is down AND all subscriptions require payment service → then subscriptions are currently unavailable."
   - Confidence of conclusion = min(confidence of premises).

2. **Inductive:** Probable conclusions from empirical patterns.
   - "In the past 6 months, subscription churn has increased every time we have a major UI change. We are about to make a major UI change. Churn will likely increase."
   - Confidence of conclusion = f(strength of historical pattern, recency of pattern, applicability to current context).

**Reasoning traces are knowledge:**

In OBA, the reasoning process itself is a knowledge object. When an agent makes an inference, the inference chain — premises, reasoning type, conclusion, confidence — is committed to the Brain. Future agents can examine the reasoning, challenge premises, and update conclusions.

**This prevents:**
- Circular reasoning (A infers B, B infers A)
- Confidence laundering (low-confidence premises producing high-confidence conclusions)
- Untraceable conclusions (conclusions without committed inference chains)

**Architectural implication:** Inference objects are a first-class knowledge type in OBA. They carry: `premises[]`, `reasoning_type`, `conclusion`, `confidence`, `inference_date`, `inferred_by`.

---

## First Principles Summary: The OBA Philosophical Foundation

From first principles, OBA defines these foundational axioms:

**Axiom 1 — Knowledge is Bounded.** No claim is universally true across all contexts, all time, and all domains. Every claim has a context, a time boundary, and a scope.

**Axiom 2 — Trust is Computed.** Trust in a claim is derived from evidence quality, source authority, temporal freshness, and consistency. It is not given; it is earned through evidence.

**Axiom 3 — Provenance is Required.** Every claim that cannot trace its origin cannot be trusted, cannot be corrected, and cannot be improved. Provenance is not documentation — it is a safety requirement.

**Axiom 4 — Memory is Typed.** Semantic, episodic, and procedural memory are fundamentally different. They require different governance, different lifecycle rules, and different retrieval mechanisms.

**Axiom 5 — Reasoning is Public.** Inference chains must be explicit, committed, and auditable. Hidden reasoning is not reasoning — it is assertion.

**Axiom 6 — Ownership is Responsibility.** Every knowledge claim has a human responsible for its continued accuracy. Orphaned knowledge is ungoverned knowledge, which is unreliable knowledge.

**Axiom 7 — Freshness is Domain-Relative.** Staleness is measured against a claim's expected rate of change, not its absolute age.

**Axiom 8 — Authority is Role-Based.** Organizational authority derives from role, not expertise. Both matter; neither is sufficient alone.

**Axiom 9 — Context Determines Applicability.** A claim is not universally applicable. Its validity is bounded by temporal, organizational, domain, classification, and geographic dimensions.

**Axiom 10 — Evidence is Weighted.** Evidence has types and weights. Not all evidence is equal. A system that treats a log file and a rumor as equivalent evidence is not an intelligence system — it is a rumor aggregator.

---

*OBA Phase 2 — First Principles  
Status: Complete*
