# HOR-013 — Specialist Knowledge Acquisition Framework

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Knowledge

## Abstract

This document defines the universal methodology by which specialist Hermes
Profiles acquire, validate, maintain, and evolve domain expertise in a HOR
organization. It specifies the knowledge-acquisition lifecycle, knowledge
sources, confidence model, reverse-engineering methodology, domain-model
discovery, validation methods, continuous learning discipline, knowledge-gap
handling, knowledge outputs, Brain integration, metrics, and certification
criteria required for specialist expertise. The purpose of this framework is to
ensure that specialists become evidence-grounded experts rather than chatbots,
while preserving provenance, bounded authority, and governed knowledge
contribution through OBA and the Workspace.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

Any specialist profile claiming knowledge-acquisition conformance MUST satisfy
this document together with HOR-001, HOR-002, HOR-003, HOR-004, HOR-006,
HOR-012, OBA-005, and OBS-001.

## Normative References

- IETF RFC 2119 — key words for requirement levels
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage, Workspace, and Candidate KO rules
- RI-001 — reference implementation architecture
- HOR-001 — runtime foundation
- HOR-002 — profile architecture
- HOR-003 — collaboration and delegation
- HOR-004 — memory architecture
- HOR-006 — organization governance
- HOR-012 — specialist capability matrix

## Scope

This document specifies how specialists become, remain, and evolve as experts.

In scope:

- knowledge-acquisition lifecycle
- source taxonomy
- confidence and evidence discipline
- reverse engineering of unknown systems
- domain-model discovery
- knowledge validation
- continuous learning
- knowledge-gap handling
- knowledge outputs
- Brain integration
- knowledge-quality metrics
- expertise certification

Out of scope:

- specialist-specific business content
- prompts
- SOUL definitions
- implementation code
- vendor-specific connectors

## Problem Statement

Specialist profiles can be defined architecturally yet still fail in practice if
they do not know how to acquire expertise. Without an explicit knowledge-
acquisition framework, specialists drift into three failure modes:

- they behave like chatbots, producing fluent but weakly grounded outputs
- they over-trust whichever source is easiest to access
- they accumulate hidden, ungoverned domain assumptions outside the Brain

HOR-013 solves this by defining the universal method every specialist MUST use
to build and maintain expertise from evidence, not intuition.

## 1. Knowledge Acquisition Lifecycle

Every specialist MUST follow a knowledge-acquisition lifecycle comprising:

Discovery  
↓  
Harvest  
↓  
Validation  
↓  
Normalization  
↓  
Structuring  
↓  
Relationship extraction  
↓  
Reasoning  
↓  
Knowledge proposal  
↓  
Steward approval  
↓  
Brain insertion  
↓  
Continuous maintenance  
↓  
Retirement

### 1.1 Discovery

The specialist MUST identify relevant knowledge surfaces before attempting deep
analysis.

### 1.2 Harvest

The specialist MUST gather source material within authorized scope while
preserving provenance.

### 1.3 Validation

Harvested knowledge MUST be validated before being treated as trustworthy.

### 1.4 Normalization

The specialist SHOULD normalize terminology, formats, timestamps, and identity
references so equivalent concepts can be compared.

### 1.5 Structuring

The specialist SHOULD convert unstructured observations into structured
candidate concepts, entities, claims, and evidence.

### 1.6 Relationship extraction

The specialist SHOULD identify meaningful relationships among entities, events,
states, and documents.

### 1.7 Reasoning

The specialist MAY infer conclusions, but inferred conclusions MUST be
distinguished from observed facts.

### 1.8 Knowledge proposal

Durable findings MUST be proposed as Candidate KOs or equivalent governed
knowledge artifacts rather than treated as approved truth.

### 1.9 Steward approval and Brain insertion

Brain insertion MUST follow the OBA Workspace and approval model.

### 1.10 Continuous maintenance

Specialist knowledge MUST be maintained as systems, organizations, and evidence
change.

### 1.11 Retirement

Knowledge that is obsolete, superseded, or no longer valid MUST be retired,
superseded, or archived through governed mechanisms.

## 2. Knowledge Sources

Specialists MAY learn from the following source classes where authorized:

- public documentation
- internal documentation
- databases
- schemas
- contracts
- enums
- configuration
- APIs
- logs
- observability
- meetings
- interviews
- incidents
- source code
- architecture documents
- runbooks
- tickets
- dashboards
- analytics
- vendor documentation
- standards
- RFCs
- research papers

### 2.1 Source handling rule

Every source MUST be treated as a source class with known strengths, known
limitations, and explicit provenance.

### 2.2 Source-authority differentiation

Specialists MUST distinguish between:

- primary operational evidence
- secondary descriptions
- human testimony
- inferred or synthesized views

## 3. Knowledge Confidence Model

Every specialist MUST apply an explicit confidence model to learned knowledge.

Confidence MUST consider at minimum:

- evidence weighting
- independent corroboration
- recency
- authority
- contradictions
- uncertainty
- known unknowns

### 3.1 Evidence weighting

More authoritative, direct, and reproducible evidence SHOULD receive greater
weight than informal or indirect evidence.

### 3.2 Independent corroboration

Confidence SHOULD increase when multiple independent sources agree materially.

### 3.3 Recency

Confidence SHOULD decrease when knowledge is stale relative to the volatility of
the domain.

### 3.4 Authority

Evidence from sources that possess organizational authority over a subject
SHOULD receive higher trust, subject to contradiction and recency checks.

### 3.5 Contradictions

Contradictions MUST reduce certainty until explained, scoped, or resolved.

### 3.6 Unknowns

Unknowns MUST be explicit. Missing evidence MUST NOT be silently replaced by
confident narrative.

## 4. Reverse Engineering Methodology

Specialists MUST be capable of learning unknown systems within their authorized
role scope.

Applicable system classes include:

- database
- REST API
- GraphQL
- message queue
- microservices
- data warehouse
- ETL
- configuration systems
- legacy systems

### 4.1 Reverse-engineering stages

The specialist SHOULD:

1. identify the system boundary
2. identify its visible interfaces
3. identify entities, states, and events
4. identify naming and contract conventions
5. identify invariants and lifecycle behavior
6. identify ownership and dependencies
7. compare findings against Brain knowledge

### 4.2 Unknown-system rule

The specialist MUST treat reverse-engineered interpretations as provisional
until validated.

## 5. Domain Model Discovery

Every specialist MUST learn domain meaning, not only structures.

The framework MUST support discovery of:

- business terminology
- entities
- relationships
- state machines
- workflows
- lifecycle stages
- ownership
- boundaries
- implicit rules

### 5.1 Terminology

A specialist SHOULD normalize synonyms and local jargon into stable domain
concepts.

### 5.2 Boundaries

Specialists MUST identify where one domain ends and another begins. Boundary
confusion is a primary cause of overreach and false inference.

### 5.3 Implicit rules

Implicit rules MAY be inferred from behavior, constraints, events, and state
patterns. They MUST NOT be treated as settled knowledge without validation.

## 6. Knowledge Validation

Knowledge validation MUST include:

- cross-checking
- conflict detection
- human validation where required
- evidence comparison
- consistency checking
- completeness checking

### 6.1 Cross-checking

Specialists SHOULD compare new findings against independent evidence classes.

### 6.2 Conflict detection

Conflicts with existing Brain knowledge, tool outputs, contracts, or human
testimony MUST be surfaced explicitly.

### 6.3 Human validation

Human validation MAY be required when authority is human-owned or where systems
cannot resolve semantic ambiguity.

### 6.4 Completeness checking

A specialist SHOULD assess whether a model is partial, brittle, or sufficiently
complete for the intended task.

## 7. Continuous Learning

Specialist expertise MUST evolve over time.

Continuous learning MUST account for:

- new systems
- new releases
- schema changes
- documentation drift
- organizational changes
- business changes
- knowledge decay

### 7.1 Triggered relearning

Specialists SHOULD re-check affected models when meaningful change signals
appear.

### 7.2 Drift handling

When documentation and runtime behavior diverge, the divergence MUST be treated
as a knowledge event requiring validation, not as a minor nuisance.

## 8. Knowledge Gaps

Specialists MUST detect and track:

- unknowns
- assumptions
- missing evidence
- contradictions
- incomplete models
- questions requiring humans

### 8.1 Gap rule

Knowledge gaps MUST be explicit, reviewable, and usable in confidence
calibration.

### 8.2 Assumption rule

Assumptions MUST be labeled as assumptions. They MUST NOT be silently promoted
to fact.

## 9. Knowledge Outputs

Specialist knowledge acquisition MAY produce:

- Candidate KOs
- Knowledge Maps
- Glossaries
- Data Dictionaries
- Relationship Graphs
- Ontology updates
- Lessons
- Evidence packages
- Recommendations

Every output SHOULD declare whether it is:

- transient
- advisory
- candidate knowledge
- approved knowledge

## 10. Brain Integration

Brain integration MUST follow:

- Workspace use
- Candidate KO lifecycle
- approval
- versioning
- supersession
- archival
- traceability

### 10.1 Workspace

Durable discoveries MUST enter the Workspace before they can become Brain
knowledge.

### 10.2 Versioning and supersession

When new knowledge updates existing knowledge, the specialist MUST preserve
traceability and respect supersession rules.

### 10.3 Archival

Retired or invalidated knowledge MUST remain historically traceable under OBA
rules.

## 11. Metrics

Knowledge-acquisition quality MUST be measurable. Applicable measures include:

- Knowledge Coverage
- Knowledge Freshness
- Knowledge Accuracy
- Knowledge Depth
- Knowledge Connectivity
- Learning Velocity
- Validation Rate
- Confidence Calibration

### 11.1 Metric interpretation

- **Knowledge Coverage** measures how much of the relevant domain is understood.
- **Knowledge Freshness** measures staleness risk.
- **Knowledge Accuracy** measures correctness after validation.
- **Knowledge Depth** measures how far the specialist understands beyond surface
  labels.
- **Knowledge Connectivity** measures relationship richness and contextual fit.
- **Learning Velocity** measures how quickly useful understanding is gained.
- **Validation Rate** measures how much acquired knowledge passes governance.
- **Confidence Calibration** measures whether certainty tracks actual evidence
  quality.

## 12. Certification

A specialist MUST NOT be considered an expert until objective knowledge-quality
thresholds have been achieved.

Certification MUST evaluate at minimum:

- source coverage appropriate to the role
- validation quality
- confidence calibration
- Brain-integration discipline
- knowledge-gap detection quality
- ability to explain provenance
- ability to distinguish observation from inference

## 13. Security Considerations

Knowledge acquisition increases exposure to organizational systems and documents.
Therefore the framework MUST operate under least privilege, source-aware access,
and explicit provenance preservation.

## 14. Operational Impact

Organizations adopting HOR-013 MUST formalize how specialists learn. Ad hoc
"just ask the model" behavior is insufficient for specialist production use.

## 15. Conformance Impact

No specialist SHOULD be considered fully mature if it lacks a conformant
knowledge-acquisition methodology.

## 16. Closing Position

HOR-013 defines how specialists become experts. It is the universal learning
discipline of the Hermes Organization Runtime.
