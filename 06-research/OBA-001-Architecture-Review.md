# OBA-001 — Architecture Review & Gap Analysis

**Type:** External Architecture Review Board Report  
**Subject:** Organizational Brain Architecture (OBA) v1.0  
**Documents reviewed:** Phase 0 (Research), Phase 1 (CAOS Gap Analysis), Phase 2 (First Principles), Phase 3 (Core Architecture), Phase 4 (Extension Framework), Phase 5 (Reference Implementations — Stub)  
**Review stance:** Independent standards committee. No defense of prior decisions. Objective is to make OBA robust enough for multi-industry public adoption across a 10-year horizon.

---

## Preamble

OBA v1.0 is a more rigorous first version than most enterprise architecture frameworks produce at any version. The philosophical foundation in Phase 2 is genuinely sophisticated — the five-component definition of Knowledge, the trust formula, and the distinction between Authority, Confidence, and Trust are production-grade intellectual work. The Phase 3 core architecture shows systems design thinking rather than document design thinking.

That said: a framework claiming to be universal and public-grade must survive questions that a private internal framework never faces. This review is written from that vantage point.

**Summary verdict:** OBA v1.0 is a strong foundation with a clear philosophical core and a well-specified governance layer. Its primary weaknesses are in specification completeness (not conceptual design), missing foundational concepts that are referenced but never designed, and assumptions that are appropriate for Filmnet but need to be made explicit and conditional for universal adoption.

---

## Deliverable 1 — Architecture Review Scorecard

### Scoring Convention

**10** — Production-grade, public-framework quality. Would survive external peer review.  
**8–9** — Strong. Minor gaps that do not threaten the design's integrity.  
**6–7** — Sound intent, incomplete specification. Works for internal use; insufficient for public adoption.  
**4–5** — Concept present but under-specified to the point of being ambiguous in implementation.  
**1–3** — Missing, misconceived, or dangerously incomplete.

---

### 1. Philosophy — Score: 8 / 10

**Strengths:**

Phase 2 is the best section in OBA. The five-component definition of Knowledge ("contextually valid claim about an entity or relationship, held by an authorized source, supported by traceable evidence, within a defined scope and time boundary") is precise, principled, and produces concrete architectural requirements. The treatment of Truth as confidence-weighted and temporally bounded rather than binary is mature. The distinction between Authority (role-based organizational right) and Confidence (epistemic certainty) and Trust (computed composite score) is a triple-distinction most frameworks collapse — correctly keeping them separate.

The acknowledgment that authority and correctness can conflict — and the decision to surface this as a dispute rather than silently resolve it — reflects intellectual honesty about organizational reality.

**Weaknesses:**

There are three overlapping sets of principles across the documents: Phase 0's 15 Timeless Principles, Phase 2's 10 Axioms, and the CAOS Constitution (referenced but not reproduced). There is no normative OBA Principles document that reconciles and unifies these three. For a public framework, practitioners need one canonical reference, not three partially overlapping documents.

The trust formula weights (authority×0.30, evidence×0.35, freshness×0.20, consistency×0.15) have no calibration methodology. Organizations are told they "may calibrate," but there is no guidance on when to recalibrate, what evidence triggers recalibration, or what the acceptable range of weight distributions is. The formula is presented as if the weights are universal defaults — they are not.

The authority-correctness tension is correctly identified but not fully resolved. The architecture says "flag as dispute" when evidence contradicts authority. But who can raise that dispute? Any agent? Any human? Only the Domain Steward? The mechanism is named without being specified.

---

### 2. Core Principles — Score: 7 / 10

**Strengths:**

15 principles from Phase 0 synthesis and 10 axioms from Phase 2 together represent a thoughtful extraction from multiple disciplines. "Shared vocabulary is a prerequisite for shared understanding" and "The audit trail is inviolable" are the kind of short, memorable principles a framework document needs.

**Weaknesses:**

Principle duplication: Phase 0 Principle 3 ("Every claim must carry its evidence chain — provenance is required") and Phase 2 Axiom 3 ("Provenance is required") say the same thing in different words. Phase 0 Principle 1 ("Entities over documents") and Phase 2's entire knowledge model are overlapping. This redundancy is tolerable in a design diary; it is confusing in a public framework.

Several principles are stated without elaboration of their implications for implementors. "The organization's communication structure determines its knowledge structure" is a Conway's Law insight — but what does an implementor do with it? The principle needs an architectural corollary.

There is no explicit principle about human primacy — that OBA agents inform and humans decide. This constraint appears in the agent spec ("decides: []") but is not elevated to a principle. For a framework that will be adopted by regulated industries, this omission is significant.

---

### 3. Layering — Score: 7 / 10

**Strengths:**

The 7-layer model correctly places the Knowledge Core at the bottom as the stable, technology-independent foundation. The hexagonal architecture analogy is correctly applied. The principle that higher layers may evolve without affecting lower layers is architecturally sound.

The Storage Layer adapter model (Level 1–4) is one of the best design decisions in OBA. It correctly separates capability from implementation and provides an upgrade path that doesn't require rearchitecting.

**Weaknesses:**

**Structural dependency problem:** Layer 4 (Agent) sits above Layer 3 (Governance). But agents are subject to governance rules — they read governance artifacts, their writes pass through the Write Gate, and their specifications live in the Brain. The governance layer is not "below" agents in any meaningful sense — it is orthogonal. The layering implies a directionality (higher layers call lower layers) that doesn't hold for governance. A more accurate model would show governance as a cross-cutting concern that spans all layers.

**Cross-layer write path:** An Inference created by Layer 5 (Intelligence) writes a new KO back to Layer 1 (Knowledge Core), passing through Layers 2 and 3. This bidirectional flow is implied but not explicitly modeled. For a public framework, the cross-layer write path needs a sequence diagram, not just an implicit assumption.

**Layer 7 imbalance:** The Operational Layer receives approximately 1.5 pages in Phase 3, while the Governance Layer receives 15 pages. The Operational Layer's coverage of health monitoring and Knowledge Events is good; its absence of disaster recovery, backup policy, and performance specification is not appropriate for a layer that implementors depend on operationally.

---

### 4. Governance — Score: 8 / 10

**Strengths:**

The Write Gate (7-step protocol) is the most operationally useful specification in OBA. It is implementable, testable, and prevents the most common failure modes of knowledge systems (duplicates, orphans, schema drift). The step ordering — deduplication before conflict detection before schema validation before relationship validation — is correct.

The transition authority table is precise and enforceable. The 8 core health metrics are well-chosen. The Domain Stewardship hierarchy scales from startup to enterprise. The 48-hour dispute resolution SLA is practical.

**Weaknesses:**

**The OBA Standards Council is undefined.** It is mentioned in Phase 3 section 1.4 (ontology governance), Phase 4 (extension governance), and implicitly in versioning discussions. For a public framework, this body is the governance of OBA itself — its composition, voting rules, and decision process must be specified. Without it, the framework has no center of gravity for evolution.

**Dispute resolution process is absent.** The framework knows WHEN a dispute is raised and WHO must resolve it, but not HOW. "Domain Steward resolves within 48h" is a SLA without a process. What does the steward examine? What evidence do they weigh? What documentation do they produce? The resolution act must be a governed process, not an unspecified human decision. A dispute resolution template would resolve this.

**Governance failure mode is unspecified.** What happens when a Domain Steward fails to resolve a dispute within 48 hours? What happens when the Global Brain Steward departs? The model specifies the steady state but not the degraded state.

---

### 5. Metadata — Score: 5 / 10

**Strengths:**

The Universal KO schema includes good standard metadata: `created_at`, `created_by`, `owner`, `authority_source`, `status`, `classification`, `domain`, `confidence`, `valid_from`, `valid_to`. These are the fields that governance requires to function.

**Weaknesses:**

**No Metadata Registry.** Phase 0 research identifies the Business Glossary as a required OBA concept — "OBA must maintain a canonical entity registry." Phase 3 does not implement this. There is no specification for where canonical term definitions live, who governs them, how they evolve, or how agents resolve term ambiguity. The core ontology defines entity types but not term definitions.

**Metadata vs. governance data conflation.** `created_by` is provenance metadata (who authored this). `authority_source` is a governance assertion (who has the right to make binding claims). `owner` is responsibility metadata (who maintains this). These three have different governance requirements — different write authorities, different change frequencies, different audit requirements — but they sit as flat peers in the Universal KO schema without differentiation.

**No metadata policy.** Who can update `authority_source` on an existing KO? Who can change `classification`? Who can reassign `owner`? These are high-stakes metadata fields that require explicit write policy. The current schema defines fields without governing their mutability.

---

### 6. Knowledge Model — Score: 7 / 10

**Strengths:**

Five KO types (Entity, Claim, Relationship, Evidence, Inference) is an intellectually clean, minimal model. The YAML schemas are the most detailed and production-ready specifications in the document. The Evidence type with `content_hash` for tamper detection is thoughtful. The separation of Evidence (observations) from Claims (assertions) is architecturally important and correctly done.

**Weaknesses:**

**Critical architectural ambiguity: Relationship-as-KO vs. Relationship-as-field.** Phase 3 §1.1 defines "Relationship" as one of the five KO types ("A typed connection between two entities"). Phase 3 §1.3 defines a Typed Relationship Vocabulary that is expressed as typed entries in the `related` field of the Universal KO schema. These are two different mechanisms for the same concept — and the framework doesn't specify when to use which. Is a `MANAGES` relationship between a Person and a Team expressed as a Relationship KO with its own ko_id, or as a typed entry in the Person KO's `related` field? Both appear valid under the current specification. This ambiguity will produce incompatible implementations across adopters.

**KnowledgeGap as a KO type is underspecified.** KnowledgeGap appears in the Core Entity tree (§1.2) as a KNOWLEDGE-category entity. It represents "an acknowledged absence of knowledge." But no schema is provided for it, no lifecycle is specified, and no retrieval semantics are defined. For a concept that the framework explicitly uses as a mechanism ("flag as KnowledgeGap instead" appears in the Inference Engine), this is a gap in the specification of a gap.

**Subject-Predicate-Object model is partially specified.** Claims use an S-P-O structure (`subject_entity`, `predicate`, `object`), which is the correct foundation for a formal knowledge model. But the `predicate` field is typed as "verb phrase" (a free-text string), not as a controlled vocabulary. This means two agents could write the same claim with predicates "uses Redis" and "employs Redis as cache" — semantically identical, but structurally distinct, defeating deduplication at the predicate level.

---

### 7. Ontology — Score: 6 / 10

**Strengths:**

The five-category core entity tree (Organizational/Operational/Decisional/Temporal/Knowledge) is well-organized and genuinely domain-agnostic. The 16 typed relationship types cover the most common organizational knowledge relationships. The extension namespace mechanism is clean.

**Weaknesses:**

**No ontology validation framework.** Ontology versioning is specified (semantic versioning) but ontology validation is not. How does an implementor test that their extensions are compatible with the core ontology? How does an OBA-conformant validator reject an extension that redefines a core field's semantics?

**No ontology evolution guide.** For MAJOR version changes (entity type removed or renamed), the framework states that migration is required but provides no migration specification. What does a migration look like? How are KOs of the removed type handled? This is the most consequential gap for long-term framework adoption — organizations that built on OBA v1 entities need a clear path when OBA v2 changes them.

**Extension relationship type conflicts are unaddressed.** If extension A (healthcare) and extension B (compliance) both define a relationship type `REQUIRES`, how is this conflict detected and resolved? The extension namespace handles entity conflicts but not relationship type conflicts, since relationship types don't carry a namespace prefix in the current vocabulary format.

**No ontology search or discovery.** An agent starting with a new OBA instance has no way to discover what entity and relationship types are available beyond reading the raw ontology files. There is no ontology introspection API or endpoint defined.

---

### 8. Knowledge Lifecycle — Score: 7 / 10

**Strengths:**

The 5-state lifecycle (DRAFT → ACTIVE → SUPERSEDED/DISPUTED → ARCHIVED) is minimal and correct. The transition authority table is precise. The CAOS v1 insight — that archiving is a positive act of preservation, not deletion — is preserved and elevated.

TTL as a tiered concept (Tier 0: session, Tier 1: operational, Tier 2: analytical, etc.) is the right abstraction. Domain-specific TTL overrides are the right mechanism for customization.

**Weaknesses:**

**All lifecycle transitions are manual.** There is no lifecycle automation specification. The `TTLExceeded` event exists in the Knowledge Events table — but what happens next? Who receives it? How is it processed? The framework emits events and stops, leaving automation as an exercise for each implementor. For a public framework, the minimal automation contract should be specified.

**The DRAFT state has no maximum duration.** A KO can remain in DRAFT indefinitely. This creates a class of ghost KOs — drafted but never validated. The health metrics don't track DRAFT age. A maximum DRAFT duration (with escalation to Domain Steward) should be defined.

**The dormant KO problem is unaddressed.** An ACTIVE KO that has never been read or cited in years is nominally healthy (status: active, freshness: computed) but functionally dead. Knowledge that no one consults is organizational noise. OBA has no concept of Knowledge Utilization — no metric for how often a KO is retrieved, cited, or referenced. This matters at scale.

---

### 9. Source of Truth — Score: 7 / 10

**Strengths:**

Three rules, clearly stated. "No silent overrides" is architecturally strong and correctly prevents the CAOS v1 weakness of agents quietly overwriting existing claims. The precedence order (steward decision > authority > evidence quality > recency) is principled.

**Weaknesses:**

**Temporal source of truth is absent.** The framework acknowledges the need for point-in-time queries ("What did we know about Entity X on date Y?") in Phase 0 and Phase 1, but Phase 3 does not specify how this is implemented. The git log provides the raw data, but no query interface or temporal indexing model is defined. For compliance-critical industries (healthcare, finance, legal), temporal source of truth is not optional.

**Tie resolution is undefined.** The precedence rules say "higher authority level wins when claims conflict with equal evidence." But what if two claims have equal authority level AND equal evidence quality AND equal recency? There is no tiebreaker and no acknowledgment that this case exists. In practice, this will happen.

**The interaction with federation is absent.** When two federated Brains have conflicting claims about the same entity, which Brain's source of truth wins? The federation model isn't specified (see Gap Matrix G1), so this can't be answered — but the gap should be named here.

---

### 10. Agent Model — Score: 8 / 10

**Strengths:**

The Agent Specification YAML is the most complete specification in Phase 3. It covers identity, domain access, clearance, capabilities, SOUL.md governance, retirement triggers, and success metrics. This is implementable. The SOUL.md size constraint (1,500 tokens maximum) is practical engineering. Retirement triggers being defined at agent creation time is a mature operational discipline.

The distinction between reads/writes/executes/decides — and the deliberate emptying of the `decides` field — enforces the "agents inform, humans decide" principle structurally rather than by convention.

**Weaknesses:**

**Agent versioning is unspecified.** The agent spec has a `version: MAJOR.MINOR.PATCH` field, but the version change protocol is not defined. When an agent's SOUL.md or capabilities change, does this produce a new agent_id? What happens to ACTIVE Handoff Objects from the previous agent version? What happens to KOs `created_by` an earlier version of the agent? The versioning field exists without a policy.

**The PROPOSED → PILOTING approval criteria is vague.** "Until Principal approves" is not a governance specification. Against what criteria does the Principal approve? What documentation is required? For a framework intended to prevent ungoverned AI agent sprawl, the entry gate to the piloting state must be specified.

**Agent-to-agent coordination via the Brain is correct in principle but can fail in edge cases.** The blackboard model (all coordination through the Brain) breaks down when an agent writes a Handoff Object and the target agent's invocation frequency is low. If a Handoff has a deadline and the target agent isn't invoked before that deadline, the framework has no escalation mechanism.

---

### 11. Capability Model — Score: 4 / 10

**Strengths:**

9 capabilities are defined. The pattern of "declare what an agent can do" rather than "define the agent by its implementation" is correct. The required-vs-optional split is appropriate.

**Weaknesses:**

**Capability contracts are absent.** For a public framework, a capability is only as useful as its contract. `CanWriteBrain` should specify:
- Precondition: what state must exist before the capability can be exercised
- Postcondition: what is guaranteed to be true after the capability completes successfully
- Failure modes: what happens if the write fails (schema validation error, conflict detected)
- Side effects: what events are emitted, what notifications are triggered

None of this exists. An implementor cannot verify their implementation of `CanWriteBrain` is correct relative to the spec.

**Capability granularity is too coarse.** `CanWriteBrain` doesn't distinguish writing Entities vs. Claims vs. Evidence vs. Inferences. These have different write authorities, different schema requirements, and different governance implications. An agent authorized to write Claims should not necessarily be authorized to write Inferences.

**No capability composition rules.** Some capabilities logically require others (`CanResolveDispute` requires `CanWriteBrain`). These dependencies aren't stated, which means implementors may create agents that declare `CanResolveDispute` without `CanWriteBrain` — a contradictory configuration.

---

### 12. Extension Model — Score: 7 / 10

**Strengths:**

Phase 4 is the most complete specification after Phase 3's Governance Layer. The four extension points have working YAML examples. The "core does not bend" principle is clearly enforced by the namespace mechanism. Industry overlays as starting points (not mandates) is the right approach — it guides without constraining.

**Weaknesses:**

**No extension compatibility testing framework.** An organization deploying an extension has no way to verify it won't conflict with a core upgrade. The extension spec says extensions "cannot redefine core field semantics" but provides no test for detecting redefinitions. A conformance test suite is required for a public framework.

**Extension-to-extension references are undefined.** Can `healthcare:ClinicalProtocol` reference a `banking:Regulation` entity type? Can two extensions from different namespaces define relationship types between their entity types? The framework doesn't address cross-extension relationships, which will arise in conglomerate organizations that have both industry overlays active.

**Extension deprecation lifecycle is vague.** "Deprecated when no KOs use the extension type for > 12 months" is stated, but the deprecation process is unspecified. What triggers the scan? Who performs it? What notification is sent? What happens to KOs that used the type if the type is removed?

---

### 13. Security — Score: 5 / 10

**Strengths:**

8 threats with countermeasures. The classification model (public/internal/confidential/restricted) is appropriate. Security classification as an orthogonal dimension to knowledge tier is architecturally correct. The git SHA tamper detection is elegant.

**Weaknesses:**

**This is a threat list, not a security model.** A formal security model requires: a subject (who), an object (what), an action (do what), and a policy (when is this permitted). OBA names threats and countermeasures without specifying the access control model. Is this RBAC? ABAC? Something custom? The decision is made implicitly (clearance-based) but never stated explicitly.

**Clearance assignment and revocation are absent.** How is clearance assigned to an agent? How is it revoked? Who authorizes clearance elevation? For regulated industries, the answer to "who authorized this agent to read Restricted documents" must be traceable — but the current model has no mechanism for it.

**Audit trail access control is absent.** Who can read the git log? Who can read `_governance/health-log.md`? These are sensitive governance artifacts. The security model protects document content but not governance artifacts.

**No federated security model.** How does classification transfer across Brain boundaries in a federation? A document classified `confidential` in Brain A — when accessed via federation from Brain B — retains what classification? This is unanswered.

---

### 14. Versioning — Score: 7 / 10

**Strengths:**

Three versioning scopes correctly separated: schema (MAJOR.MINOR.PATCH), document (git), ontology (independent semantic versioning). The `oba_version` field on every KO enables forward compatibility. PATCH/MINOR/MAJOR implications for KO migration are stated.

**Weaknesses:**

**Agent specification versioning has no protocol.** The spec has `version: MAJOR.MINOR.PATCH` but the protocol (what changes require a MAJOR increment, what backward compatibility guarantees apply) is absent.

**Extension versioning relative to core versioning is unspecified.** What happens to `filmnet-ontology-v1` (which extends OBA v1.0) when OBA releases v1.1? Does the extension version automatically change? Does the extension need re-validation? The version dependency graph for implementations isn't modeled.

**No deprecation timeline policy.** When OBA v2.0 ships, how long must v1.0 be maintained? Organizations that adopt OBA v1 need to know the support horizon before making the adoption commitment.

---

### 15. Validation — Score: 4 / 10

**Strengths:**

The Write Gate includes schema validation (step 5). The Schema Compliance health metric (> 98%) provides a lagging indicator. Write rejection with "actionable error messages" is the correct UX for a governed write.

**Weaknesses:**

**Validation only happens at write time.** After a KO is written, the Brain can become invalid through:
- A referenced KO being archived (the `related` link now points to an archived object)
- A premise being superseded (an Inference KO's premise is no longer ACTIVE)
- An authority_source role being removed from the organization
- A confidence score decaying below the actionable threshold due to time passage

None of these post-write invalidity scenarios trigger revalidation. A system that validates at write time but not continuously is progressively inconsistent.

**No formal validation test suite.** For a public framework, implementors need a conformance test suite — a set of test cases that verify their Write Gate, their schema enforcement, and their lifecycle transitions behave according to the spec. Without this, "OBA-conformant" is a self-declared label with no verifiable meaning.

---

### 16. Reasoning — Score: 4 / 10

**Strengths:**

Deductive and inductive reasoning types. Confidence propagation for deduction (product of premise confidences). Circular reasoning detection. The commitment that inference chains are first-class knowledge objects (not hidden model reasoning) is architecturally important and correct.

**Weaknesses:**

**No Inference Engine interface specification.** The Inference Engine is described as a concept but not as an implementable interface. There is no:
- API for agents to invoke the Inference Engine
- Protocol for registering new reasoning patterns
- Specification for how premises are identified and validated
- Output format for the resulting Inference KO

Without an interface, two implementations of OBA cannot be said to implement the Inference Engine consistently.

**Inductive reasoning is under-specified.** The deductive path (product of premise confidences) has a formula. The inductive path ("f(strength of historical pattern, recency of pattern, applicability to current context)") does not. "f" is undefined. This is a placeholder, not a specification.

**The 5-hop depth limit lacks rationale.** "Inference chain depth must be ≤ 5 hops" is stated as a constraint. The technical rationale (too uncertain to be actionable below a computable threshold) is sound but is not made explicit. More importantly: there's no guidance on what to do when a valid-looking inference requires 6 hops. Is it always rejected? Can the limit be extended by governance decision?

---

### 17. Event Model — Score: 5 / 10

**Strengths:**

10 core events are well-chosen. The event payload definitions (required fields per event) are specific enough to be useful. The event stream being part of the Knowledge Store Port is correct — events are a first-class capability, not an afterthought.

**Weaknesses:**

**No event subscription model.** `event_stream() → Observable[KnowledgeEvent]` is a typed return value, not a specification. How do agents subscribe? Are subscriptions filtered by event type? By domain? By classification? Can an agent subscribe to events from a different Brain (federation)? None of this is specified.

**No event ordering guarantees.** In a distributed system (Level 3+, with Graph DB adapters), two concurrent writes may emit events out of order. The framework doesn't specify whether event ordering is guaranteed, and if not, how consumers are expected to handle out-of-order delivery.

**No event retention policy.** Events are emitted but their persistence lifecycle is unspecified. Are events stored alongside KOs? In a separate event log? For how long? This has both operational (debugging) and compliance (audit) implications.

---

### 18. Reference Implementations — Score: 4 / 10

Phase 5 is an explicit stub by the author's own declaration. The Filmnet implementation sketch has the right structure. The 7-step Onboarding Protocol is useful but too general.

The other three implementations (Bank, Hospital, University) are too thin to be useful reference points — they name entity types without showing how OBA Core maps to real organizational workflows. A Bank reference implementation that doesn't show how GDPR and MiFID II compliance plugins interact is not actionable for a financial institution evaluating OBA.

This is expected at v1.0 and should be the first area of expansion in v1.1+.

---

### 19. Operational Model — Score: 4 / 10

**Strengths:**

Weekly health report committed to `_governance/health-log.md` is a sensible minimum operational artifact. The commit protocol (`actor/ko: action type slug`) is clean and parseable.

**Weaknesses:**

**No disaster recovery specification.** What happens when the Git repository is corrupted or the hosting service is unavailable? At what point does a Brain fork or diverge between agents, and how is it reconciled? The Level 1 reference implementation (Git + Markdown) inherits Git's disaster recovery model implicitly, but this is not stated.

**No performance requirements.** The Knowledge Store Port defines 7 operations. None have latency requirements. An implementation that takes 45 seconds to respond to a `search()` call is technically conformant under the current spec.

**No runbook template.** Domain Stewards have 5 defined responsibilities, but there are no operational playbooks for carrying them out. "Reviewing health metrics weekly" requires knowing which metrics to run and how — this guidance is absent.

---

### 20. Scalability — Score: 6 / 10

**Strengths:**

The 4-level storage adapter model is the right architectural response to the scalability requirement. Starting at Level 1 and upgrading only when capability is demonstrably missing is the correct principle (avoid premature optimization). The domain stewardship model correctly scales human governance.

**Weaknesses:**

**Upgrade trigger conditions are qualitative.** "Users are reporting that search is failing to find known relevant content" is a qualitative trigger. A public framework should provide quantitative triggers: "When ripgrep search precision (KOs found / KOs known to exist on topic) drops below 70% on a representative query set, upgrade to Level 2."

**No upgrade transition specification.** During an upgrade from Level 1 to Level 2, the Brain must be fully indexed into the vector store. During this transition, the Brain is in a split state. The framework doesn't address:
- Can writes continue during indexing?
- How is indexing progress monitored?
- What happens to queries during the transition?
- How is indexing completeness verified?

---

### 21. Human Governance — Score: 7 / 10

**Strengths:**

The stewardship hierarchy (Principal → Global Brain Steward → Domain Stewards) is the right model. Quarterly governance cadence with defined inputs and outputs is practical. The 8 core health metrics provide an objective governance dashboard.

**Weaknesses:**

**Steward succession is unspecified.** When a Domain Steward leaves the organization, the `OwnershipOrphaned` event fires for KOs they own. But who immediately assumes stewardship of the domain? There is no interim steward protocol.

**Governance failure modes are absent.** What happens when a dispute is not resolved within 48 hours? Does it automatically escalate to the Global Brain Steward? Does it escalate to the Principal? Does the disputed KO get quarantined? The framework's only answer is an implicit "the Steward will perform their duties."

**No steward onboarding guide.** New Domain Stewards have 5 defined responsibilities but no onboarding documentation, no orientation to the health metrics they're responsible for, and no guidance on their first 90 days.

---

### 22. AI Governance — Score: 6 / 10

**Strengths:**

Agent lifecycle (PROPOSED → PILOTING → ACTIVE → DEPRECATED → RETIRED) with explicit retirement triggers is the strongest AI governance element. The `decides: []` field as a structural enforcement of human primacy is elegant. Clearance levels as part of the agent spec correctly scope agent access.

**Weaknesses:**

**No hallucination mitigation protocol.** Phase 3 lists "Knowledge injection (AI hallucination committed)" as a threat with countermeasure "Write Gate schema validation; confidence floor for auto-commit." But the confidence floor is not specified. What is the minimum confidence an agent may auto-commit without human review? Without a defined floor, agents can commit KOs with `confidence: 0.41` (just above the KnowledgeGap threshold) that are essentially unsupported assertions.

**No model version governance.** When the underlying LLM an agent uses is upgraded (e.g., from DeepSeek v2 to v3), does the agent need to be re-piloted? The behavior of the agent may change substantially with a model upgrade, but the framework has no specification for this event.

**No adversarial robustness specification.** What prevents a malicious actor from crafting a meeting summary that, when processed by the PA agent, writes a high-confidence KO with false claims? The Read Gate enforces classification; the Write Gate enforces schema. Neither enforces semantic integrity. This is acknowledged as a known limitation of any AI-first knowledge system, but the framework should acknowledge it explicitly and recommend mitigations.

---

### Summary Scorecard

| Area | Score |
|------|-------|
| Philosophy | 8 |
| Core Principles | 7 |
| Layering | 7 |
| Governance | 8 |
| Metadata | 5 |
| Knowledge Model | 7 |
| Ontology | 6 |
| Knowledge Lifecycle | 7 |
| Source of Truth | 7 |
| Agent Model | 8 |
| Capability Model | 4 |
| Extension Model | 7 |
| Security | 5 |
| Versioning | 7 |
| Validation | 4 |
| Reasoning | 4 |
| Event Model | 5 |
| Reference Implementations | 4 |
| Operational Model | 4 |
| Scalability | 6 |
| Human Governance | 7 |
| AI Governance | 6 |
| **Average** | **5.9** |

**Overall framework grade: 6.5 / 10** (philosophy and governance are 8; implementation completeness drags the average)

---

## Deliverable 2 — Gap Matrix

Severity: **Critical** = blocks public adoption; **Major** = limits industry adoption; **Moderate** = operational risk at scale; **Minor** = quality issue.

---

### G1 — Knowledge Federation Model

**Severity:** Critical  
**Why it matters:** Phase 1 correctly identifies single-organization assumption as a weakness (W10) and names "Brain Federation Model" as the fix. Phase 3 mentions "federated Brains" in the engineering constraints compliance table and the security model. But the federation model is never designed.  
**Risk:** Organizations with subsidiaries, joint ventures, or acquired companies cannot adopt OBA. The multi-industry aspiration requires federation (a hospital system with multiple hospitals). Without it, OBA is a single-entity framework.  
**Long-term consequence:** Adopters build their own incompatible federation mechanisms. OBA loses the ability to specify federation semantics retroactively when each implementor has already invented their own.  
**Recommended solution:** Define a formal Brain Federation Specification as a standalone section: (1) federated entity identity (how the same entity is recognized across Brains), (2) cross-Brain read permissions, (3) conflict resolution between federated claims, (4) classification transfer rules, (5) event propagation across Brain boundaries.  
**Architectural impact:** Moderate — requires additions to Layer 1 (entity identity), Layer 3 (governance across Brains), and Layer 2 (federated query). Does not break existing KO model.  
**Priority:** 1

---

### G2 — Dispute Resolution Protocol

**Severity:** Critical  
**Why it matters:** Disputes are the primary mechanism for managing knowledge conflict — the moment when the system's claim to "one source of truth" is challenged. The framework defines the trigger, the responsibility, and the SLA (48h), but not the process.  
**Risk:** Without a specified process, dispute resolution is inconsistent across organizations. Two implementors will develop different — potentially incompatible — dispute resolution behaviors. Knowledge that should be resolved stays DISPUTED indefinitely.  
**Long-term consequence:** The DISPUTED state becomes a dumping ground rather than a temporary resolution state. Health metric "dispute age > 7 days" fires constantly.  
**Recommended solution:** Define a Dispute Resolution Protocol document with: (1) mandatory fields the resolving steward must complete, (2) what evidence the steward must examine, (3) the specific resolution outcomes (which claim is promoted, which is archived, what rationale is documented), (4) the escalation path when the steward cannot resolve.  
**Architectural impact:** Low — adds documentation; no schema changes.  
**Priority:** 1

---

### G3 — QueryFilter Specification

**Severity:** Critical  
**Why it matters:** The Knowledge Store Port defines `query(filter: QueryFilter) → [KnowledgeObject]`. `QueryFilter` is mentioned but never specified. This is the primary structured query interface that governance operations, health metric computation, and agent retrieval all depend on.  
**Risk:** Every OBA implementation invents its own query syntax. Knowledge queries written for one OBA instance cannot be ported to another. The Agent Model depends on `CanSearch` which depends on `QueryFilter` — the entire retrieval stack rests on an unspecified type.  
**Long-term consequence:** OBA implementations become query-incompatible islands. Cross-implementation agent code is not portable.  
**Recommended solution:** Define a QueryFilter specification: field names, comparison operators, logical combinators (AND/OR/NOT), range queries for numeric and date fields, filtering by domain, classification, status, confidence range, tier, and valid_from/valid_to.  
**Architectural impact:** Moderate — adds a new specification component; may require storage adapters to implement query translation.  
**Priority:** 1

---

### G4 — Relationship KO vs. Relationship Field Duality

**Severity:** Major  
**Why it matters:** Phase 3 §1.1 defines "Relationship" as one of the five KO types. Phase 3 §1.3 defines relationships as typed entries in the `related` field. These are architecturally different things. Implementors will diverge.  
**Risk:** Implementation A uses Relationship KOs for all connections. Implementation B uses typed field references. Neither is wrong — but they're incompatible. Agents from Implementation A cannot traverse the knowledge graph of Implementation B.  
**Long-term consequence:** The knowledge graph traversal capability (one of OBA's core value propositions) becomes implementation-specific.  
**Recommended solution:** Specify the distinction explicitly: (1) the `related` field uses typed references for lightweight, inline relationships; (2) a Relationship KO is used for relationships that need their own properties (e.g., a `MANAGES` relationship that has a `start_date` and `delegation_scope`). Provide decision criteria: use a Relationship KO when the relationship itself carries data; use a typed reference otherwise.  
**Architectural impact:** Low — clarification, not redesign.  
**Priority:** 1

---

### G5 — Temporal Query Model

**Severity:** Major  
**Why it matters:** "What did we know on date X?" is identified in Phase 0 and Phase 1 as a required capability. Phase 3 relies on git history for temporal queries but provides no interface for them.  
**Risk:** For compliance-critical industries (healthcare: audit trail; finance: regulatory reporting; legal: dispute resolution), temporal queries are mandatory. These adopters will be blocked or will build non-interoperable solutions.  
**Long-term consequence:** Regulated industry adoption is blocked until this is specified.  
**Recommended solution:** Add `history_at(ko_id, timestamp) → KnowledgeObject | null` and `query_at(filter, timestamp) → [KnowledgeObject]` to the Knowledge Store Port. Define bi-temporal semantics: valid time (when was the KO valid in the organization's reality) vs. transaction time (when was it committed to the Brain). Specify how git commit timestamps map to transaction time.  
**Architectural impact:** Moderate — adds methods to the Knowledge Store Port; Level 1 (Git) adapter implements via git log traversal.  
**Priority:** 2

---

### G6 — OBA Standards Council Specification

**Severity:** Major  
**Why it matters:** The Standards Council is referenced 4+ times as the governing body for core ontology changes, extension governance review, and framework evolution. It is never defined.  
**Risk:** Without a governing body with defined rules, OBA is a document rather than a framework. Extension authors have no body to submit to. Organizations with conflicting ontology requirements have no arbiter. Core versioning has no process.  
**Long-term consequence:** OBA governance is de facto controlled by whoever has write access to the OBA repository — not by a defined process. This is the failure mode of most open standards.  
**Recommended solution:** Define a Standards Council Specification: composition (industry representatives + founding practitioners), voting rules (consensus, supermajority), review process for core changes (proposal → public comment → vote → ratification), and timeline commitments (how long between proposal and vote).  
**Architectural impact:** None — governance document only.  
**Priority:** 2

---

### G7 — Event Subscription Model

**Severity:** Major  
**Why it matters:** The event model defines 10 Knowledge Events but no subscription mechanism. `event_stream() → Observable[KnowledgeEvent]` is a typed signature, not a protocol.  
**Risk:** Agents cannot react to events because there's no specification for how to subscribe to them. The reactive behaviors described throughout the framework (review when TTL expires, notify when dispute raised) cannot be implemented without a subscription model.  
**Long-term consequence:** Lifecycle automation — one of the most valuable potential features — cannot be built because the event layer is incomplete.  
**Recommended solution:** Define an Event Subscription Protocol: (1) subscription registration (which events, which domains, which classification levels, which entity types), (2) delivery semantics (at-least-once, at-most-once), (3) acknowledgment protocol, (4) dead letter handling for undelivered events, (5) event schema versioning (how event payloads evolve without breaking subscribers).  
**Architectural impact:** Moderate — new subsystem added to Layer 7.  
**Priority:** 2

---

### G8 — Metadata Registry / Business Glossary

**Severity:** Moderate  
**Why it matters:** Phase 0 identifies the Business Glossary as a required concept: "OBA must maintain a canonical entity registry: the authoritative definition of every significant entity type in the organization." Phase 3 does not implement this. Agents have no mechanism to resolve term ambiguity.  
**Risk:** Two agents independently capture KOs about "the subscription" — one means the payment subscription, one means the content subscription. Without a canonical glossary, the deduplication step in the Write Gate cannot detect this collision.  
**Long-term consequence:** The synonym proliferation problem that OBA is designed to solve will occur within the Brain itself, at the entity-type level.  
**Recommended solution:** Define a Metadata Registry as a governance artifact in `_governance/glossary.md`: canonical term → definition → ko_type mapping → authority source → related terms (aliases rejected). The Write Gate's deduplication step should consult the glossary for entity slug matching.  
**Architectural impact:** Low — new governance document type; minor Write Gate enhancement.  
**Priority:** 2

---

### G9 — Capability Contract Specification

**Severity:** Moderate  
**Why it matters:** 9 capabilities are defined by name and description only. No preconditions, postconditions, or failure modes.  
**Risk:** Two implementations of `CanWriteBrain` will behave differently under failure conditions. One retries; one raises an error; one silently drops. This creates non-interoperable agent behavior.  
**Long-term consequence:** Agent portability — a stated OBA design goal — cannot be verified.  
**Recommended solution:** For each capability, define a formal contract: precondition (what state must be true before invocation), postcondition (what is guaranteed to be true after successful completion), failure contract (what exceptions are raised, what state is guaranteed on failure, whether the operation is atomic).  
**Architectural impact:** Low — specification addition only.  
**Priority:** 3

---

### G10 — Lifecycle Automation Specification

**Severity:** Moderate  
**Why it matters:** All lifecycle transitions are manual. The framework emits `TTLExceeded` events but specifies no automated response. "Human governance" is appropriate for high-stakes transitions (DISPUTED → ACTIVE) but not for routine maintenance (auto-flagging for review when TTL expires).  
**Risk:** At scale (1,000+ KOs), manual lifecycle management is a governance bottleneck. The Domain Steward becomes a TTL housekeeper rather than a knowledge strategist.  
**Long-term consequence:** Governance quality degrades as scale increases, defeating the framework's claimed scalability.  
**Recommended solution:** Define minimum automation contracts for the Level 1 implementation: (1) `TTLExceeded` → auto-create a ReviewRequest KO assigned to the KO owner; (2) DRAFT age > 14 days → notify the writing agent's owner; (3) `OwnershipOrphaned` → notify the Domain Steward. These are automatable with simple git-based cron jobs.  
**Architectural impact:** Low — Level 7 additions only.  
**Priority:** 2

---

### G11 — ko_id Collision Risk

**Severity:** Moderate  
**Why it matters:** The ko_id format is `[type]-[slug]-[YYYYMMDD]`. Two KOs of the same type, on the same day, about the same entity will produce the same ko_id. The format has no uniqueness guarantee.  
**Risk:** In a multi-agent Brain where two agents write KOs on the same day about the same entity, the second write will conflict with the first. The framework doesn't specify how this collision is resolved.  
**Long-term consequence:** Write failures under concurrent multi-agent operation. At small scale (one agent at a time), this is unobservable; at medium scale (5+ concurrent agents), it will occur.  
**Recommended solution:** Add a monotonic sequence or UUID suffix to the ko_id: `[type]-[slug]-[YYYYMMDD]-[sequence]` or use a content-addressed identifier (SHA of type + slug + created_at). The current format should be explicitly deprecated from use as a primary key.  
**Architectural impact:** Low — ID format change; backward compatible if old IDs are still valid.  
**Priority:** 2

---

### G12 — Knowledge Quality Model

**Severity:** Moderate  
**Why it matters:** The health metrics cover some quality dimensions (freshness, schema compliance, orphan rate) but there's no formal knowledge quality model with canonical dimensions.  
**Risk:** Different implementations develop different quality definitions and metrics that are incompatible, making cross-implementation quality comparison impossible.  
**Long-term consequence:** "High-quality OBA Brain" has no defined meaning. Organizations cannot claim to meet a quality standard.  
**Recommended solution:** Define a Knowledge Quality Framework with 6 dimensions drawn from MDM practice: (1) Completeness (required fields present), (2) Accuracy (confidence weighted against evidence quality), (3) Consistency (no active contradictions within a domain), (4) Timeliness (freshness score), (5) Uniqueness (no duplicate active claims on same entity+predicate), (6) Lineage Coverage (provenance completeness rate). Map each dimension to existing health metrics where possible; add new metrics where gaps exist.  
**Architectural impact:** Low — extends health metrics framework.  
**Priority:** 3

---

### G13 — Language / Internationalization Model

**Severity:** Moderate  
**Why it matters:** OBA has no language model. All schemas, vocabulary, and examples are English-only. For a framework claiming to be universal, this is a cultural assumption that limits adoption in non-English-primary organizations.  
**Risk:** An organization where working language is Persian, Mandarin, or German must either adopt an English-language knowledge schema (creating a translation layer) or fork the framework to use their language (defeating universality).  
**Long-term consequence:** OBA's universality claim is bounded to English-primary organizations — a significant limitation for global adoption.  
**Recommended solution:** Define an i18n model for the Knowledge Schema: (1) canonical field names remain English (machine-readable), (2) human-readable labels for each field are localizable via a locale file per language, (3) entity slugs may be in any language (no English requirement), (4) term definitions in the Metadata Registry should support multi-language definitions. This is a specification addition, not a redesign.  
**Architectural impact:** Low — additive.  
**Priority:** 3

---

### G14 — Knowledge Discovery Framework

**Severity:** Moderate  
**Why it matters:** OBA specifies how to store, retrieve, and govern knowledge that has been explicitly captured. It does not specify how to discover knowledge that exists in the organization but hasn't been captured: patterns across KOs, emerging entities, implicit relationships.  
**Risk:** OBA Brains grow only through explicit agent writes. The intelligence layer's potential to surface non-obvious insights ("three separate incidents all involved the same downstream service") is never specified.  
**Long-term consequence:** OBA becomes a passive archive rather than an intelligence system. The "AI-native" claim is limited to retrieval, not discovery.  
**Recommended solution:** Define a Knowledge Discovery capability as a Level 3+ intelligence feature: (1) pattern detection (recurring entities across incidents), (2) relationship inference proposals (suggested typed relationships for Domain Steward approval), (3) knowledge gap detection (entities referenced but not profiled). These would be proposed KOs pending steward review — not auto-committed.  
**Architectural impact:** Moderate — new intelligence capability; adds a new knowledge state (PROPOSED, pending steward approval).  
**Priority:** 3

---

## Deliverable 3 — Architectural Assumptions

For each assumption: Is it universally true? Is it Filmnet-specific? Should it move to an extension, or remain in core?

---

| # | Assumption | Where embedded | Universally true? | Filmnet-specific? | Core or Extension? |
|---|-----------|---------------|-------------------|--------------------|-------------------|
| A1 | Git is available as infrastructure | Level 1 reference implementation | No — some industries (air-gapped government, financial regulators) cannot use cloud Git. Even self-hosted Git requires infrastructure. | No | Extension: Git is the Level 1 adapter. Core should specify "append-only, versioned, tamper-evident store" as the requirement; Git is one implementation. |
| A2 | Human governance is superior to automated governance | All lifecycle transitions require human authorization | Mostly true for binding decisions; false for routine maintenance | Partially — a 20-person company can have humans manage all lifecycle; a 10,000-person company cannot | Core for decisions; Extension for automation. The framework should split "human-required transitions" from "automatable transitions" explicitly. |
| A3 | The Principal is a single role | Authority Registry has one L1 holder per domain | False — in partnership organizations, joint ventures, or consensus-driven entities, authority is shared | No | Generalize: the Authority Registry should support co-authority (two roles required to authorize a binding claim in sensitive domains). |
| A4 | LLMs are the primary AI paradigm | Agent spec implicitly assumes LLM-based agents (SOUL.md, context window, etc.) | False — rule-based, symbolic AI, and specialized ML models may serve as agents | No | Core should define an Agent Interface Contract; SOUL.md governance is an extension of the LLM-agent specialization. |
| A5 | All organizational knowledge can eventually be externalized as text | The entire framework rests on Markdown + YAML | Mostly true for explicit knowledge; false for tacit operational knowledge (e.g., surgical skill, musical performance, physical craft) | No | Core acknowledges: "tacit knowledge is not capturable by OBA; OBA captures explicit knowledge." This limitation should be a stated axiom, not an implicit assumption. |
| A6 | Quarterly governance cadence is adequate | Health review cadence | False for high-velocity organizations (daily releases, continuous incidents) | Filmnet-specific — small, medium-velocity company | Core should define cadence as a function of write velocity. Fast-path governance (weekly for high-velocity domains) should be defined alongside the quarterly baseline. |
| A7 | One brain serves one primary principal | Agent specs each have one `principal` | False — large organizations have multiple consumers who are all "principal" in their domain | Filmnet-specific — CTO-as-principal is a startup pattern | Generalize: `principal` should be a list of principals, each with domain scope. |
| A8 | English is the working language of the Brain | All schemas, vocabulary, examples are English | False — see G13 | No | Extension mechanism needed for i18n. See G13. |
| A9 | Confidence can be usefully expressed as a single numeric score | Confidence: 0.0–1.0 on all KO types | Partially — for claims, yes. For entities and evidence, confidence is less meaningful as a scalar. An entity doesn't have a "confidence" in the same sense a claim does. | No | Core should clarify: confidence is mandatory for Claims and Inferences; optional for Entities and Evidence (where it has different semantics). |
| A10 | Domain boundaries are clearly definable | Domain stewardship model requires clean domain assignment | False — in small organizations, knowledge is genuinely cross-domain. In large organizations, domains evolve. | No | Core should allow multi-domain KOs (primary_domain + secondary_domain[]) and define cross-domain steward resolution. |
| A11 | Security classification is a 4-level scale | public / internal / confidential / restricted | This specific 4-level scale is not universal. Healthcare uses HIPAA protection levels. Government uses classification markings. Finance uses material non-public information rules. | No | Core defines the 4 levels as a baseline. Extensions may map industry-specific classification schemes to these levels via the Compliance Policy Plugin. This should be explicitly stated. |
| A12 | Git commit history satisfies compliance audit requirements | Audit model rests on git log | False for regulated industries. SOX requires tamper-evident audit logs with access controls. HIPAA requires audit log access tracking. Git log alone is insufficient. | Filmnet-specific — a consumer tech company without SOX/HIPAA obligations | Extension: Git is adequate for Level 1 non-regulated adoption. A Compliance Audit Adapter for regulated industries should be defined. |
| A13 | Organizations have stable identifiers for people | ko_id for Person entities uses slug (name-based) | False — people change names, roles, and identifiers over time. A slug-based ID is fragile. | No | Core should specify that Person entities require a persistent identifier beyond the name-derived slug (HR system ID, email, or UUID). The slug is a display name; the identifier is permanent. |
| A14 | Knowledge is primarily created by agents | The framework is agent-centric | False for most organizations today — humans directly author knowledge far more than agents. The framework should serve human-authored knowledge as the primary case, with agent-authored as an equal partner. | Filmnet-specific — an AI-native startup | Core should have equal specification for human-authored KOs, with explicit Write Gate flows for direct human contribution (not just agent contribution). |
| A15 | An organization's legal structure is a single entity | No multi-legal-entity model | False — holding companies, subsidiaries, and joint ventures create multi-entity legal structures with information barriers | No | Extension: define a Legal Entity Registry as an extension for multi-entity organizations, with information barrier enforcement rules. |

---

## Deliverable 4 — Missing Foundational Concepts

For each missing concept: what it is, why OBA needs it, and how it should be introduced.

---

### M1 — Metadata Registry / Business Glossary

**What it is:** A governed catalog of canonical term definitions for every significant entity type, relationship type, and domain concept in the organization.  
**Why OBA needs it:** Without it, agents will create KOs using different terms for the same concept (team/squad/group), defeating deduplication. The Metadata Registry is the prerequisite for a functioning Write Gate deduplication step.  
**How to introduce:** `_governance/glossary.md` as a required governance artifact. Format: `term: definition: canonical_ko_type: aliases_rejected: authority_source`. Consulted by Write Gate step 2 (deduplication).

---

### M2 — Knowledge Identity Model

**What it is:** A formal specification for how OBA determines that two KOs refer to the same real-world entity.  
**Why OBA needs it:** The current ko_id scheme is `[type]-[slug]-[YYYYMMDD]`. Two agents can create `person-masih-akbari-20260601` and `person-masih-20260601` — both referring to the same person. Without an identity model, the Brain will develop entity duplicates.  
**How to introduce:** Add a primary_identifier field to Entity KOs (distinct from ko_id): a persistent, human-assigned identifier (e.g., HR ID, email, domain-specific code). The Write Gate deduplication step should match on primary_identifier, not slug. Slug is for display; primary_identifier is for identity.

---

### M3 — Temporal Model (Bi-temporal)

**What it is:** A formal model that distinguishes valid time (when a fact is true in the world) from transaction time (when the fact was committed to the Brain).  
**Why OBA needs it:** OBA uses `valid_from/valid_to` for valid time and git timestamps for transaction time, but never defines the relationship between them. "What did we know on 2026-03-01?" is ambiguous: do you want what was valid in the world on 2026-03-01, or what was committed to the Brain by 2026-03-01? These can differ. A decision made on 2026-03-01 but committed on 2026-03-10 has valid_from=2026-03-01 and committed_at=2026-03-10.  
**How to introduce:** Add `committed_at` as a distinct system-managed field (not user-specified). Specify temporal query semantics: valid-time queries use `valid_from/valid_to`; transaction-time queries use `committed_at`. Add `history_at(ko_id, timestamp, time_dimension)` to the Knowledge Store Port.

---

### M4 — Conflict Resolution Algorithm

**What it is:** A formal, deterministic process for resolving conflicts between two active Claims about the same entity and predicate.  
**Why OBA needs it:** "Domain Steward resolves within 48h" is a responsibility assignment, not an algorithm. The Source of Truth precedence rules (authority > evidence > recency) handle automatic cases, but the 48h dispute process needs a specification.  
**How to introduce:** Define a Dispute Resolution Template: the structured document a Domain Steward completes when resolving a dispute. Required fields: claims compared, evidence evaluated, precedence rule applied (or explicit override rationale), outcome (which claim promoted, which archived), resolution confidence.

---

### M5 — Knowledge Synchronization Model

**What it is:** A specification for keeping multiple storage adapters (Level 2+) consistent with the Level 1 Git store as the master.  
**Why OBA needs it:** At Level 2, vector indexes must stay in sync with Markdown files. At Level 3, graph databases must stay in sync with both. The framework assumes this synchronization happens but doesn't specify the model (eventual consistency? synchronous? event-driven?).  
**How to introduce:** Specify that the Git + Markdown store is the master of record at all levels. Secondary adapters are read-optimized projections that must be eventually consistent with the Git store. Define the synchronization contract: maximum lag (e.g., 5 minutes between Git commit and vector index update), conflict detection (if a KO is updated in Git while the index is processing a previous version), and recovery (how to re-index after a lag breach).

---

### M6 — Knowledge Lineage Graph

**What it is:** A cross-KO lineage structure that shows not just provenance of individual claims but the dependency chain across multiple KOs.  
**Why OBA needs it:** Phase 0 correctly identifies impact chain analysis ("when a claim is found wrong, which downstream claims derived from it?") as a requirement. Phase 3 provides `derived_from[]` on individual Inference KOs. But a multi-hop lineage traversal ("everything downstream of this Evidence") requires a lineage graph query, not just individual KO fields.  
**How to introduce:** At Level 3 (Graph DB), define a lineage traversal query in the Knowledge Store Port: `lineage_downstream(ko_id) → [KnowledgeObject, hop_count]`. At Level 1, this can be approximated by recursively following `derived_from` references, but with O(n) performance.

---

### M7 — Knowledge Utilization Model

**What it is:** A record of how often each KO is retrieved, cited in agent responses, or referenced by other KOs.  
**Why OBA needs it:** Knowledge that is never consulted is organizationally dead, even if it's technically active. Utilization data enables (1) identifying the most valuable KOs, (2) detecting orphaned knowledge before it becomes a health metric problem, (3) prioritizing which KOs to review first during governance cycles.  
**How to introduce:** Add a `CanRecordRetrieval` capability to the Intelligence Layer. The search() and traverse() operations optionally emit a `KORetrieved` event (not in the current event model). Utilization metrics: retrieval frequency, last_retrieved_at, citation_count. These are non-governing fields — they don't affect lifecycle — but inform governance priorities.

---

### M8 — Agent Communication Protocol (Beyond Handoff)

**What it is:** A specification for agent-to-agent coordination beyond the one-directional Handoff Object.  
**Why OBA needs it:** The Handoff Protocol handles task delegation. But some agent coordination patterns require more: collaborative KO authorship (two agents must agree on a claim before committing), peer review (Agent A drafts, Agent B reviews), and escalation (Agent A can't handle, escalates to Agent B with decision authority). These patterns exist in the real multi-agent world but are unspecified.  
**How to introduce:** Extend the Handoff Protocol with coordination types: `request` (current), `collaborate` (two agents co-author), `review` (one agent reviews another's draft), `escalate` (request with decision authority transfer). Each type has different status transitions and resolution requirements.

---

### M9 — Plugin Activation / Deactivation Lifecycle

**What it is:** A formal lifecycle for Extension Framework plugins, beyond the static "active/deprecated" states.  
**Why OBA needs it:** Phase 4's Extension Registry has an `status: active` field for plugins, but no activation or deactivation process. How does an organization enable a compliance plugin for all existing KOs? Do existing KOs retroactively acquire the new required fields? What happens to KOs written before a plugin was active if that plugin is later activated?  
**How to introduce:** Define an Extension Activation Protocol with three stages: (1) Registration (plugin is known to the system), (2) Activation (plugin rules apply to all new writes), (3) Backfill (existing KOs are migrated to include plugin-required fields, with a defined timeline and completion criterion).

---

### M10 — Human Contribution Protocol

**What it is:** A specification for how humans directly add knowledge to the Brain without going through an agent.  
**Why OBA needs it:** The framework is agent-centric. The Write Gate, commit protocol, and schema specifications all assume agent authorship. But in most organizations, humans will directly write meeting notes, decisions, and documents. The framework must specify the human-authoring path with the same rigor as the agent-authoring path — including Write Gate enforcement, schema validation, and provenance tracking for human authors.  
**How to introduce:** Define a Human Contribution Interface: the specification for tooling (a web form, a CLI, or a markdown template) that enforces OBA schema for human-authored KOs. The `created_by` field should accept human IDs with the same schema as agent IDs. The Write Gate must function identically regardless of whether the author is a human or agent.

---

## Deliverable 5 — Disciplinary Comparison

### What OBA Should Adopt (Not Already Adopted)

**From Enterprise Architecture: TOGAF ADM's Architecture Capability Framework**

TOGAF defines not just the architecture but the organizational capability required to do architecture: skills, tools, governance bodies, and maturity assessment. OBA defines what a Brain should contain but not the organizational capability required to operate it. An organization that adopts OBA without the right stewardship skills, tooling, and governance culture will fail regardless of the architecture's quality.

OBA should adopt: an OBA Capability Maturity Model that assesses not just the storage level (Level 1–4) but the organizational capability to govern it. Maturity levels: (0) Ad-hoc, (1) Defined, (2) Managed, (3) Optimized. Organizations at Level 0 capability won't benefit from Level 3 storage.

**From Knowledge Management: Nonaka's Knowledge Creation Theory (SECI Model)**

OBA Phase 0 correctly identifies the SECI cycle (Socialization → Externalization → Combination → Internalization) as a relevant model. But Phase 3 doesn't specify which OBA mechanisms serve each stage. SECI is named and then dropped. A framework that claims to support organizational knowledge creation should map its mechanisms to the SECI stages explicitly.

OBA should adopt: an explicit SECI mapping — showing which OBA agents, which event types, and which KO types support each stage of knowledge creation. This is not a redesign; it's a naming of what already exists.

**From Metadata Governance: The Data Catalog Pattern**

Modern data governance frameworks (Alation, Collibra, DataHub) implement a data catalog — a searchable, browsable interface for discovering what knowledge assets exist. OBA has the governance model and the storage model but no catalog specification. For a Brain to be adopted by humans (not just agents), humans need a way to browse the Brain that doesn't require knowing the exact entity slug.

OBA should adopt: a Brain Catalog specification as a Layer 5 capability — a browsable, faceted index of entities, domains, and recent decisions. This is distinct from search (which requires a query) — it enables serendipitous discovery.

**From Multi-Agent Systems: Organizational Agency Theory**

MAS research distinguishes between agents that are merely reactive (respond to events) and agents that are proactive (pursue goals). OBA agents are currently specified as reactive-only: they respond to invocations and write what they find. There is no concept of agent initiative — an agent that detects a knowledge gap and proactively seeks to fill it.

OBA should adopt: a minimal proactivity specification — an optional `initiative_rules` section in the agent spec that defines conditions under which the agent may create a task for itself without external invocation (e.g., "if a KO I own has TTLExceeded, create a review action for myself"). This is bounded, governed proactivity — not autonomous goal pursuit.

**From Ontology Engineering: Ontology Design Patterns**

The formal ontology engineering discipline (OWL, DOLCE, BFO) has developed reusable ontology design patterns — building blocks for common modeling challenges. OBA's core ontology is well-designed but invented fresh. Several OBA patterns (the Decision/Risk/Objective triad, the Event/Incident distinction, the temporal validity model) have established analogs in ontology design pattern libraries.

OBA should adopt: a formal mapping from the OBA core entity types to established ontology design patterns, noting where OBA diverges and why. This is not about using OWL — it's about grounding OBA's ontology in a heritage that ontology practitioners can read and critique.

---

### What OBA Should Deliberately Avoid

**From Enterprise Architecture: Heavyweight Governance Theatre**

TOGAF's full implementation involves Architecture Review Boards, Architecture Governance Frameworks, Architecture Contracts, and stakeholder engagement matrices. These are necessary for large government programs; they are organizational death for a startup or medium-sized company. OBA should never mandate governance overhead beyond what is necessary for knowledge trustworthiness. The quarterly review cadence is already at the upper bound of what small organizations will sustain.

**From Knowledge Graphs: RDF/OWL Formalism**

The Semantic Web stack (RDF, OWL, SPARQL) provides formal reasoning guarantees but at a complexity cost that has prevented most organizations from adopting it in 25 years of effort. OBA's simplified property graph model (entities, typed relationships, YAML schemas) is the right tradeoff. Adopting OWL would make OBA inaccessible to the human stewards who must maintain it.

**From Master Data Management: "Clean Data Before Use"**

MDM's perfectionist tendency — "we can't use the data until it's clean" — is organizationally toxic. Organizations that wait for perfect master data never act on their knowledge. OBA correctly models imperfect knowledge with confidence scores and disputed states. The framework should resist any governance additions that imply a "data quality gate" before knowledge can be queried or acted upon.

**From Multi-Agent Systems: Emergent Coordination**

Some MAS architectures allow agents to self-organize — dynamically allocating responsibilities based on capability matching. This creates systems that are powerful but ungovernable. OBA's explicit stance (agents operate within defined boundaries; humans draw those boundaries) is the correct choice for organizational knowledge management. Human organizations require predictability and auditability in their AI systems — emergent organization provides neither.

**From Information Governance: Classification Proliferation**

Some governance frameworks add fine-grained classification levels (Sensitive, Highly Sensitive, For Official Use Only, For Official Use Only — Sensitive, etc.) until the classification system becomes too complex to apply consistently. OBA's four-level model (public/internal/confidential/restricted) is the right level of granularity. Extensions that add industry-specific classification handling should map to these four levels, not add new levels.

---

## Deliverable 6 — OBA Roadmap v2

---

### Version 1.1 — Specification Completeness

**Goals:** Close the Critical gaps (G1–G4) that block public adoption. Resolve internal contradictions. Produce the first publicly reviewable version.

**Changes:**
- Specify the Knowledge Federation Model (G1) — federated entity identity, cross-Brain read/write permissions, classification transfer rules
- Define the Dispute Resolution Protocol (G2) — template, process, escalation path
- Specify the QueryFilter interface (G3) — field names, operators, combinators
- Resolve the Relationship KO vs. relationship field duality (G4) — explicit decision criteria
- Define the OBA Standards Council charter (G6)
- Stabilize the ko_id format to eliminate collision risk (G11)

**Breaking changes:** None. All changes are additive or clarificatory. Existing v1.0 KOs remain valid.

**Migration impact:** None required. Organizations already operating v1.0 can adopt v1.1 governance documents without modifying existing KOs.

**Priority:** High — release within 6 months of v1.0

**Expected value:** Makes OBA publicly reviewable. Organizations in regulated industries can begin evaluation.

---

### Version 1.2 — Operational Maturity

**Goals:** Close the Major gaps that limit operational scale. Add the missing foundational concepts most needed for daily operation.

**Changes:**
- Temporal Query Model — bi-temporal model, `history_at` and `query_at` Knowledge Store Port methods (G5, M3)
- Event Subscription Protocol — subscription registration, delivery semantics, dead-letter handling (G7)
- Metadata Registry specification — Business Glossary as a required governance artifact (G8, M1)
- Knowledge Identity Model — primary_identifier field, entity resolution in Write Gate (M2)
- Lifecycle Automation specification — TTL expiry → ReviewRequest, DRAFT age → notification (G10)
- Human Contribution Protocol — explicit human-authoring path with Write Gate enforcement (M10)
- Capability Contracts — preconditions, postconditions, failure modes for all 9 capabilities (G9)

**Breaking changes:** The ko_id stabilization from v1.1 applies. The `primary_identifier` field is additive for new Entity KOs; existing KOs are not required to retrofit it immediately.

**Migration impact:** Low. New required fields for Entity KOs apply only to newly created entities. Existing entities are valid under their creation version (oba_version field handles this).

**Priority:** High — release within 12 months of v1.1

**Expected value:** OBA becomes operationally complete for medium-scale organizations. Domain Stewards can manage their domains with defined tools and processes.

---

### Version 2.0 — Scale and Intelligence

**Goals:** Add the intelligence and scalability capabilities that distinguish OBA from a governed document store. First version suitable for enterprise (1,000+ employee) adoption.

**Changes:**
- Knowledge Synchronization Model — multi-adapter consistency guarantee specification (M5)
- Knowledge Discovery Framework — pattern detection, relationship inference proposals, gap detection (G14)
- Knowledge Quality Model — formal 6-dimension quality framework replacing the current metric list (G12)
- Inference Engine Interface Contract — invocation API, reasoning pattern registry, inductive formula specification (from Reasoning score gap)
- Brain Catalog specification — browsable, faceted entity and domain index (from Disciplinary Comparison)
- OBA Capability Maturity Model — organizational maturity assessment framework
- Knowledge Lineage Graph — cross-KO lineage traversal at Level 3 (M6)
- i18n model — language-agnostic schema names, localizable human labels, multi-language glossary (G13)
- Proactivity specification — `initiative_rules` in agent spec for bounded agent initiative (M8)

**Breaking changes:**
- Inference Engine becomes a mandatory Layer 5 component rather than an optional concept. Implementations that don't implement it must declare `intelligence_level: L1` (retrieval only) vs. `intelligence_level: L2` (retrieval + inference).
- Knowledge Quality Model replaces the informal health metric list. Existing health metrics are remapped to quality dimensions. Implementations must migrate health reporting to the new model.

**Migration impact:** Moderate. Health metric schema change requires updating monitoring tooling. Inference Engine implementation is new work. All KO data and governance documents remain valid.

**Priority:** Medium — release 18–24 months after v1.2

**Expected value:** OBA-native AI agents can perform multi-hop reasoning across the Brain with auditable inference chains. Organizations gain an intelligence layer, not just a retrieval layer. Enterprise adoption becomes practical.

---

### Version 3.0 — Universal Architecture

**Goals:** Remove the remaining assumptions that limit universal adoption. First version suitable for regulated industries, multi-jurisdiction organizations, and cross-organizational collaboration.

**Changes:**
- Compliance Audit Adapter specification — regulated-industry audit trail beyond git log (A12)
- Legal Entity Registry extension — multi-entity organizations, information barrier enforcement (A15)
- Cross-jurisdiction data model — geographic context enforcement, data residency declarations (A8 related)
- Knowledge Utilization Model — retrieval frequency tracking, utilization-based governance prioritization (M7)
- Plugin Activation Protocol — formal lifecycle for Extension Framework plugins (M9)
- Advanced Agent Coordination — collaborate, review, and escalate handoff types (M8)
- Brain Federation v2 — cross-Brain governance, federated dispute resolution, federated entity resolution at scale
- OBA Conformance Test Suite — automated verification of OBA-conformant implementation

**Breaking changes:**
- Conformance Test Suite makes "OBA-conformant" a verifiable claim for the first time. Implementations that pass the test suite can claim conformance; those that don't must declare their level of conformance.
- Legal Entity Registry, if adopted, adds required fields to Person and Organization entity types.

**Migration impact:** High for regulated industries (new compliance adapter required). Low for existing non-regulated implementations (additive only).

**Priority:** Low / Long-term — release 3–5 years after v2.0

**Expected value:** OBA becomes a genuinely universal framework — adoptable by governments, hospitals, banks, multinational corporations, and multi-organization consortia. The Conformance Test Suite enables tooling vendors to build OBA-native products.

---

## Review Board Conclusion

OBA v1.0 is not a typical v1. Its philosophical foundation is more rigorous than most architecture frameworks produce at any version. The governance layer, agent model, and extension framework are production-grade in their current form.

The primary failure mode to correct before public release is specification incompleteness — not conceptual design. Several critical pieces are either named without being designed (Knowledge Federation, Dispute Resolution Protocol) or designed without being fully specified (Inference Engine, Capability Contracts, Event Subscriptions). A framework that claims to be universal and public-grade must specify these completely, because every point of ambiguity is a point where two adopters will build incompatible implementations.

The secondary failure mode is implicit Filmnet-specific assumptions embedded as universal truths. These are identifiable and correctable with the assumption table in Deliverable 3 — most require minor generalizations, not redesigns.

The Critical gaps (G1–G4) must be closed before the framework is positioned as a public standard. The Major gaps (G5–G11) should be closed before regulated-industry adoption is encouraged. The rest can follow on the roadmap above.

OBA has the philosophical DNA to become a lasting standard. The work from here is the engineering discipline of specification completeness — not more architecture.

---

*OBA-001 — Architecture Review & Gap Analysis  
Review Board — External Independent Review  
Date: 2026-06-25*
