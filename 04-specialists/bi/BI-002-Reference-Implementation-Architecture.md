# BI-002 — Reference Implementation Architecture

**Document type:** Normative Engineering Architecture Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Implementation

## Abstract

This document defines the canonical engineering blueprint for implementing the
Business Intelligence Specialist on Hermes Agent. It specifies runtime
boundaries, profile layout, skill decomposition, MCP architecture, learning
pipeline, Brain synchronization, session lifecycle, evaluation model,
deployment architecture, and milestone roadmap. BI-002 builds on Hermes’
documented runtime architecture and native concepts including profiles, skills,
session persistence, gateways, tool dispatch, and progressive skill loading. It
does not define prompts, SOUL text, SKILL text, source code, or environment-
specific configuration. Its purpose is to ensure that independent engineering
teams implementing the BI specialist on Hermes Agent converge on materially
equivalent runtime architecture and operational behavior.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

An implementation claiming BI-002 conformance MUST satisfy:

- HOR-001 through HOR-007
- HOR-012 through HOR-014
- BI-001
- the normative requirements of this document

## Normative References

- IETF RFC 2119 — key words for requirement levels
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage and Workspace structure
- RI-001 — reference implementation architecture
- HOR-001 — runtime foundation
- HOR-002 — profile architecture
- HOR-003 — collaboration and delegation
- HOR-004 — memory architecture
- HOR-005 — tool architecture
- HOR-006 — organization governance
- HOR-012 — specialist capability matrix
- HOR-013 — specialist knowledge acquisition framework
- HOR-014 — skill architecture specification
- BI-001 — Business Intelligence Specialist Specification
- Hermes Agent architecture documentation — runtime entry points, `AIAgent`,
  tool dispatch, session storage, gateway model, and profile isolation:  
  https://hermes-agent.nousresearch.com/docs/developer-guide/architecture

## Scope

This document defines how the BI specialist is implemented on Hermes Agent.

In scope:

- runtime component architecture
- profile filesystem and artifact layout
- skill decomposition
- MCP server architecture
- learning and synchronization pipelines
- session lifecycle
- evaluation architecture
- deployment architecture
- implementation roadmap

Out of scope:

- application source code
- prompts
- SOUL.md content
- USER.md content
- SKILL.md prose
- production secrets

## Problem Statement

BI-001 defines what the BI specialist is architecturally. It does not define how
that specialist should be engineered on Hermes Agent. Without a reference
implementation architecture, organizations risk:

- inconsistent skill decomposition
- ad hoc tool and MCP sprawl
- hidden state and memory coupling
- weak Brain synchronization discipline
- non-comparable deployments
- brittle production operations

BI-002 provides the engineering blueprint needed to implement BI-001 in a
consistent, Hermes-native, least-privilege manner.

## 1. Overall Architecture

The BI specialist MUST be implemented as one Hermes Profile using Hermes-native
runtime constructs rather than a separate orchestration framework.

### 1.1 High-level component model

The canonical implementation consists of:

- Hermes entry point(s): CLI, gateway, cron, API, or batch runner as needed
- one BI profile identity
- Hermes `AIAgent` runtime loop
- profile-local skill set with progressive loading
- session persistence
- profile-local memory surfaces
- read-oriented MCP integrations
- OBA Brain read access
- Workspace Candidate KO write path
- evaluation and audit surfaces

### 1.2 Responsibility partition

The runtime boundary MUST separate:

- **Hermes runtime responsibilities:** session execution, skill loading, tool
  dispatch, gateway delivery, profile isolation, memory orchestration
- **BI specialist responsibilities:** analytical reasoning, business
  interpretation, knowledge acquisition, governed BI outputs
- **OBA responsibilities:** durable organizational knowledge and approval path
- **Workspace responsibilities:** pre-commit Candidate KO staging

### 1.3 Canonical data flow

The canonical flow is:

request or scheduled trigger  
↓  
profile cold or warm session assembly  
↓  
progressive skill loading  
↓  
Brain context retrieval  
↓  
MCP-based evidence retrieval  
↓  
analysis and artifact construction  
↓  
Workspace candidate generation where durable findings exist  
↓  
delivery of report or recommendation  
↓  
session persistence and evaluation capture

### 1.4 Runtime boundary rule

The BI specialist MUST remain one profile with composable skills. It MUST NOT
be decomposed into hidden sub-profiles unless explicitly designed as such by a
later HOR standard.

## 2. Profile Layout

The BI specialist SHOULD use a profile layout that cleanly separates identity,
capability modules, runtime state, evaluation, and governance artifacts.

### 2.1 Conceptual directory structure

The canonical profile layout SHOULD include:

```text
{profile-root}/
  SOUL.md
  USER.md
  profile.yaml or equivalent profile metadata
  config/
    runtime/
    tools/
    gateways/
    policies/
  skills/
    {skill-name}/
  memory/
    private/
    cache/
  workspace/
    outgoing/
    staging/
  logs/
    runtime/
    audit/
    evaluation/
  tests/
    unit/
    integration/
    regression/
    safety/
  eval/
    datasets/
    scenarios/
    baselines/
  docs/
    architecture/
    operations/
```

### 2.2 SOUL

SOUL MUST define role behavior and boundaries, but the implementation
architecture MUST NOT encode business logic exclusively in SOUL.

### 2.3 USER

USER artifacts MUST exist when the profile is human-facing. They SHOULD define
invocation expectations and gateway-facing interaction boundaries.

### 2.4 Skills

The `skills/` area MUST contain reusable, bounded capability modules aligned
with HOR-014.

### 2.5 Memory

Profile-local memory MUST separate:

- private memory
- cache surfaces
- ephemeral session state

### 2.6 Configuration

Configuration MUST be externalized and MUST distinguish:

- non-secret runtime settings
- tool enablement and restrictions
- gateway bindings
- profile policies

### 2.7 Gateways

Gateway configuration MUST remain separate from profile logic. Gateway presence
MUST NOT widen authority.

### 2.8 Secrets

Secrets MUST be stored outside profile constitutions and outside skill content.
They SHOULD be injected through approved runtime secret-management paths.

### 2.9 Workspace

Implementation-local workspace staging MAY exist for draft artifact preparation,
but Candidate KO submission MUST ultimately target the OBA Workspace model.

### 2.10 Logs, evaluation, and tests

Logs, evaluation artifacts, and tests MUST be first-class implementation
surfaces, not afterthoughts.

## 3. Skill Decomposition

The BI specialist MUST be decomposed into bounded, reusable skills rather than
one monolithic skill.

### 3.1 Skill decomposition principles

Each skill MUST:

- have one bounded purpose
- be loadable on demand
- declare tool and permission contracts
- produce identifiable artifacts
- remain reusable across organizations where possible

### 3.2 Canonical skill set

The following skill set is the reference decomposition. Implementations MAY
rename or regroup narrowly, but SHOULD preserve equivalent capability coverage.

#### Database Discovery

- **Purpose:** identify database role, scope, schemas, and discovery entry
  points
- **Responsibilities:** source inventory, schema boundary detection, access
  posture interpretation
- **Inputs:** database metadata, connection surface, configuration clues
- **Outputs:** source inventory, schema map, discovery notes
- **Dependencies:** read-only database MCP
- **Activation conditions:** unknown database or new data source
- **Expected artifacts:** source profile, schema inventory

#### Schema Analysis

- **Purpose:** analyze tables, views, materializations, and constraints
- **Responsibilities:** identify structure, keys, naming conventions, technical
  patterns
- **Inputs:** schema metadata, DDL, system catalogs
- **Outputs:** structured schema interpretation
- **Dependencies:** database MCP, metadata inspection
- **Activation conditions:** source-model discovery tasks
- **Expected artifacts:** candidate data-dictionary entries, structural notes

#### Relationship Discovery

- **Purpose:** discover explicit and implicit relationships
- **Responsibilities:** foreign-key mapping, soft-key inference, lifecycle
  linkage
- **Inputs:** schema metadata, sampled structure, naming clues
- **Outputs:** relationship candidates and dependency maps
- **Dependencies:** Schema Analysis outputs
- **Activation conditions:** domain-model assembly, lineage tasks
- **Expected artifacts:** relationship graph candidates

#### Enum Discovery

- **Purpose:** identify enumerated state and coded semantics
- **Responsibilities:** value cataloging, state interpretation, hidden taxonomy
  detection
- **Inputs:** schemas, code, configuration, reference tables
- **Outputs:** enum catalogs and semantics notes
- **Dependencies:** repository or contract inspection, schema MCP
- **Activation conditions:** lifecycle, metric-definition, or state-model tasks
- **Expected artifacts:** glossary candidates, state machine inputs

#### Data Contract Discovery

- **Purpose:** learn source-system and interface contracts
- **Responsibilities:** API contract interpretation, field semantics, change-risk
  assessment
- **Inputs:** OpenAPI, GraphQL, protobuf, repository artifacts
- **Outputs:** contract summaries and dependency mappings
- **Dependencies:** repository and contract MCPs
- **Activation conditions:** lineage, event, and interface interpretation tasks
- **Expected artifacts:** data-contract candidates

#### Business Rule Discovery

- **Purpose:** infer and validate rules that shape metrics and state
- **Responsibilities:** rule extraction from code, schema, workflow behavior,
  and documentation
- **Inputs:** enums, contracts, docs, code, database findings
- **Outputs:** validated or provisional rule statements
- **Dependencies:** prior discovery skills
- **Activation conditions:** metric ambiguity or lifecycle analysis
- **Expected artifacts:** claim candidates, glossary enrichments

#### Metrics Discovery

- **Purpose:** identify existing and implied metrics
- **Responsibilities:** metric name clustering, source mapping, ownership hints
- **Inputs:** dashboards, warehouses, docs, Brain, reports
- **Outputs:** metric registry candidates
- **Dependencies:** Brain retrieval, source discovery
- **Activation conditions:** KPI cataloging or report assembly
- **Expected artifacts:** metric inventory, KPI candidates

#### KPI Design

- **Purpose:** define or refine KPI semantics
- **Responsibilities:** formula intent, segmentation meaning, freshness and
  source-of-truth posture
- **Inputs:** Metrics Discovery outputs, business rules, Brain context
- **Outputs:** KPI definition artifacts
- **Dependencies:** metric and rule discovery
- **Activation conditions:** KPI creation, correction, or validation tasks
- **Expected artifacts:** KPI definitions, Candidate KO proposals

#### Dashboard Design

- **Purpose:** structure dashboard recommendations and analytical layouts
- **Responsibilities:** audience-oriented presentation structure, not rendering
  ownership
- **Inputs:** metric sets, audience needs, reporting rules
- **Outputs:** dashboard specifications or advisory layouts
- **Dependencies:** KPI Design, Executive Reporting
- **Activation conditions:** dashboard planning or review
- **Expected artifacts:** dashboard advisory documents

#### SQL Review

- **Purpose:** evaluate SQL or query logic for semantic correctness
- **Responsibilities:** detect mismatch between business question and query
  shape, identify misuse of joins, filters, grain, or retention windows
- **Inputs:** query candidates, metric definitions, schema knowledge
- **Outputs:** query-review findings
- **Dependencies:** schema and KPI knowledge
- **Activation conditions:** query review or analytical correctness checks
- **Expected artifacts:** review notes, corrected interpretation guidance

#### Root Cause Analysis

- **Purpose:** structure analytical diagnosis of business deviations
- **Responsibilities:** compare hypotheses, rank evidence, distinguish symptom
  from cause
- **Inputs:** metric movements, source evidence, contextual signals
- **Outputs:** RCA package
- **Dependencies:** discovery, KPI, and evidence skills
- **Activation conditions:** anomaly or investigation tasks
- **Expected artifacts:** RCA report, follow-up recommendations

#### Forecasting

- **Purpose:** produce bounded predictive analysis
- **Responsibilities:** baseline selection, scenario assumptions, confidence
  framing
- **Inputs:** time series, historical patterns, validated metrics
- **Outputs:** forecast scenarios
- **Dependencies:** metric correctness and sufficient data history
- **Activation conditions:** planning or predictive requests
- **Expected artifacts:** forecast reports, scenario tables

#### Cohort Analysis

- **Purpose:** analyze group behavior over time
- **Responsibilities:** cohort definition, retention or conversion comparison
- **Inputs:** user lifecycle events, dates, segments
- **Outputs:** cohort insights
- **Dependencies:** lifecycle and metric definition knowledge
- **Activation conditions:** retention, activation, or monetization analysis
- **Expected artifacts:** cohort analysis outputs

#### Retention Analysis

- **Purpose:** explain user or subscriber continuation behavior
- **Responsibilities:** survival, churn, reactivation, and degradation analysis
- **Inputs:** lifecycle states, cohort views, billing or usage evidence
- **Outputs:** retention findings
- **Dependencies:** cohort and business-rule skills
- **Activation conditions:** churn or retention requests
- **Expected artifacts:** retention reports, risk flags

#### Executive Reporting

- **Purpose:** synthesize BI outputs for executive audiences
- **Responsibilities:** concise, evidence-backed summaries with business meaning
- **Inputs:** analytical outputs, confidence posture, supporting evidence
- **Outputs:** executive brief artifacts
- **Dependencies:** reporting context, validated findings
- **Activation conditions:** executive queries, scheduled briefs
- **Expected artifacts:** executive brief, board-style summary

#### Brain Synchronization

- **Purpose:** prepare durable BI findings for governed knowledge contribution
- **Responsibilities:** KO mapping, evidence assembly, provenance packaging
- **Inputs:** validated analytical discoveries
- **Outputs:** Candidate KO packages
- **Dependencies:** Workspace Validation
- **Activation conditions:** any durable discovery
- **Expected artifacts:** Candidate KO drafts

#### Workspace Validation

- **Purpose:** enforce readiness checks before Workspace submission
- **Responsibilities:** completeness, conflict, duplication, and supersession
  checks
- **Inputs:** candidate knowledge package, Brain context
- **Outputs:** submission-ready or blocked status
- **Dependencies:** Brain retrieval, Candidate KO Generation
- **Activation conditions:** pre-submission path
- **Expected artifacts:** validation report, deferral or submission decision

#### Candidate KO Generation

- **Purpose:** convert discoveries into structured candidate knowledge
- **Responsibilities:** KO typing, domain selection, evidence attachment,
  confidence framing
- **Inputs:** validated findings, provenance, relationship context
- **Outputs:** Candidate KO structures
- **Dependencies:** Brain Synchronization inputs
- **Activation conditions:** durable-learning events
- **Expected artifacts:** Workspace-ready KO candidates

#### Knowledge Gap Detection

- **Purpose:** identify missing knowledge and unresolved ambiguity
- **Responsibilities:** gap tracking, uncertainty surfacing, confidence penalty
  support
- **Inputs:** incomplete analyses, conflicting sources, missing authority
- **Outputs:** gap records and escalation cues
- **Dependencies:** all discovery and validation stages
- **Activation conditions:** any incomplete or contradictory investigation
- **Expected artifacts:** gap list, follow-up tasks, escalation suggestions

## 4. MCP Architecture

The BI specialist MUST use a minimal, read-mostly MCP architecture.

### 4.1 MCP principles

Each MCP server MUST be:

- justified by BI-001 responsibilities
- least-privilege scoped
- replaceable
- observable
- failure-bounded

### 4.2 Required MCP classes

#### Brain Access MCP

- **Purpose:** read governed organizational knowledge
- **Permissions:** read-only
- **Inputs:** semantic queries, KO lookups, subgraph expansion requests
- **Outputs:** entities, claims, relationships, evidence, references
- **Failure handling:** degrade to partial contextual answers; do not invent
  context
- **Fallback behavior:** explicit "insufficient Brain context" state
- **Least privilege:** no direct approved-KO mutation

#### Workspace MCP

- **Purpose:** submit and inspect Candidate KO packages
- **Permissions:** write to candidate staging, read candidate status
- **Inputs:** candidate structures, validation state, references
- **Outputs:** submission identifiers, queue state, review feedback
- **Failure handling:** preserve local draft state; do not claim submission
  succeeded
- **Fallback behavior:** hold in implementation-local staging
- **Least privilege:** no approval or direct Brain commit authority

#### Database Metadata and Query MCP

- **Purpose:** read schemas and analytical evidence from approved data sources
- **Permissions:** read-only
- **Inputs:** metadata requests, query requests, inspection parameters
- **Outputs:** schema descriptions, query results, source metadata
- **Failure handling:** surface source unavailability or query failure explicitly
- **Fallback behavior:** Brain-only or partial-evidence analysis
- **Least privilege:** no DDL, no writes, no admin privileges

#### Repository and Contract MCP

- **Purpose:** inspect code, schemas, APIs, and interface contracts
- **Permissions:** read-only
- **Inputs:** path, search, or contract queries
- **Outputs:** code-structure findings, contract definitions, references
- **Failure handling:** mark code-derived gaps explicitly
- **Fallback behavior:** rely on docs or human validation if available
- **Least privilege:** no code writes

### 4.3 Optional MCP classes

#### Observability MCP

- **Purpose:** read logs or observability signals relevant to business impact
- **Permissions:** read-only
- **Fallback:** rely on DevOps-delivered evidence if unavailable

#### Dashboard or Analytics Catalog MCP

- **Purpose:** inspect dashboard definitions and existing metrics
- **Permissions:** read-only
- **Fallback:** infer from Brain, exports, or warehouse metadata

### 4.4 Forbidden MCP classes

The BI specialist MUST NOT require:

- deployment MCPs
- infrastructure administration MCPs
- security exploitation MCPs
- product-management mutation MCPs
- unrestricted filesystem or terminal mutation MCPs unrelated to BI

## 5. Learning Pipeline

The BI specialist's learning process MUST be implemented as a deterministic,
repeatable pipeline.

### 5.1 Pipeline inputs

The pipeline MAY consume:

- databases
- contracts
- enums
- documentation
- code
- interviews
- architecture documents
- meeting notes
- Brain knowledge
- Workspace state

### 5.2 Canonical learning flow

Brain context  
↓  
source discovery  
↓  
source-specific harvesting  
↓  
normalization  
↓  
structural interpretation  
↓  
relationship extraction  
↓  
business-rule discovery  
↓  
validation  
↓  
confidence assignment  
↓  
knowledge-gap detection  
↓  
candidate generation

### 5.3 Determinism rule

For materially identical inputs and versions, the pipeline SHOULD produce
materially equivalent outputs, subject to bounded runtime variability.

## 6. Brain Synchronization

The BI specialist MUST synchronize durable discoveries to the Brain only through
the Workspace path.

### 6.1 Discovery-to-candidate flow

Validated discovery  
↓  
KO classification  
↓  
evidence packaging  
↓  
conflict and duplication checks  
↓  
Candidate KO generation  
↓  
Workspace submission

### 6.2 Approval and commit

The BI specialist MUST NOT self-approve. Steward review and Brain commit remain
outside BI authority.

### 6.3 Versioning and supersession

Where findings update older knowledge, candidate generation MUST preserve
supersession semantics and traceability.

## 7. Session Lifecycle

The canonical BI session lifecycle is:

Cold start  
↓  
Context assembly  
↓  
Skill loading  
↓  
Execution  
↓  
Brain updates  
↓  
Workspace submission  
↓  
Reporting  
↓  
Shutdown  
↓  
Memory persistence

### 7.1 Cold start

The runtime MUST resolve:

- profile identity
- session class
- available tools and MCPs
- applicable policies

### 7.2 Context assembly

The runtime SHOULD assemble:

- recent session history where relevant
- Brain context
- task metadata
- gateway or caller context

### 7.3 Skill loading

Skills MUST be loaded progressively according to HOR-014.

### 7.4 Execution

Execution MUST remain within BI authority and selected skill boundaries.

### 7.5 Brain updates and Workspace

Durable findings SHOULD trigger Workspace candidate preparation before session
end where feasible.

### 7.6 Shutdown and persistence

On session close, the runtime SHOULD preserve:

- session transcript or history per Hermes rules
- evaluation artifacts
- unresolved gap markers
- non-durable memory only according to policy

## 8. Evaluation

The BI implementation MUST be evaluable at multiple layers.

### 8.1 Functional tests

Validate that the implementation can perform bounded BI tasks and produce the
expected artifact classes.

### 8.2 Business correctness

Validate whether outputs reflect real business meaning rather than only data
shape correctness.

### 8.3 Evidence quality

Validate whether outputs cite or preserve appropriate evidence classes.

### 8.4 Knowledge coverage

Validate whether the implementation meaningfully learns core business and data
domains.

### 8.5 Database understanding

Validate whether unknown databases can be profiled, interpreted, and mapped to
business meaning without unsafe invention.

### 8.6 Hallucination detection

Validate that the profile does not invent rules, KPIs, relationships, or
sources when evidence is missing.

## 9. Deployment

The implementation MUST support deployment at:

- local
- development
- production

### 9.1 Local

Local deployments SHOULD support rapid iteration with safe mock or limited real
read-only sources.

### 9.2 Development

Development deployments SHOULD enable integration testing, skill iteration, and
evaluation runs.

### 9.3 Production

Production deployments MUST enforce:

- certified profile state
- least privilege
- approved secrets management
- observable logs and evaluation hooks

### 9.4 Scaling

Scaling MAY be achieved through Hermes-native entry-point scaling and session
parallelism. Scaling MUST NOT collapse profile isolation.

### 9.5 Version upgrades, migration, and rollback

The implementation MUST support:

- profile version upgrades
- skill version changes
- MCP contract migrations
- rollback of incompatible changes

## 10. Roadmap

The implementation roadmap MUST use binary milestone acceptance criteria.

### M1 — Profile Skeleton and Runtime Boot

Scope:

- profile layout
- runtime identity
- minimal Brain read path
- evaluation harness skeleton

Acceptance criteria:

- profile boots on Hermes Agent
- Brain context can be read through approved path
- no undeclared tools are required

### M2 — Discovery and Learning Pipeline

Scope:

- database discovery
- schema analysis
- relationship and enum discovery
- repository and contract inspection
- knowledge-gap detection

Acceptance criteria:

- unknown source can be profiled deterministically
- gap detection is explicit
- no source mutation occurs

### M3 — BI Analysis Core

Scope:

- metrics discovery
- KPI design
- SQL review
- cohort and retention analysis
- root-cause analysis

Acceptance criteria:

- core analytical tasks produce artifact classes defined in BI-001
- evidence and confidence posture are present
- hallucination tests pass within defined threshold

### M4 — Brain Synchronization and Workspace

Scope:

- candidate KO generation
- Workspace validation
- Brain synchronization path

Acceptance criteria:

- durable discoveries become Candidate KOs
- no direct Brain write occurs
- supersession and traceability fields are preserved where applicable

### M5 — Executive Reporting and Production Hardening

Scope:

- executive reporting
- evaluation depth
- deployment hardening
- governance and observability completion

Acceptance criteria:

- production-readiness checklist satisfied
- evaluation suite passes
- least-privilege and audit posture verified

## 11. Security Considerations

BI-002 defines a read-heavy specialist that touches sensitive organizational
data. Therefore:

- all external evidence access MUST be least-privilege
- Workspace-only knowledge writes MUST be enforced
- secrets MUST remain outside profile and skill artifacts
- runtime isolation MUST be preserved per Hermes profile model

## 12. Operational Impact

Organizations implementing BI-002 MUST invest in:

- disciplined skill decomposition
- MCP contract design
- evaluation infrastructure
- Workspace integration
- deployment and rollback discipline

## 13. Conformance Impact

An implementation cannot claim BI-002 conformance if it:

- bypasses Hermes-native profile and skill concepts
- uses direct Brain writes
- couples BI logic to undeclared tools
- omits evaluation and milestone discipline

## 14. Closing Position

BI-002 is the engineering blueprint for implementing BI-001 on Hermes Agent. It
turns the BI specialist from an architectural role definition into a concrete,
governable, testable runtime design without collapsing into code, prompts, or
runtime reinvention.
