# HOR-012 — Specialist Capability Matrix

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Specialists

## Abstract

This document defines the canonical methodology for designing specialist Hermes
Profiles in a HOR organization. It specifies the mandatory capability
declaration, knowledge scope, tool matrix, expertise model, deliverable model,
collaboration matrix, delegation rules, reasoning framework, decision
authority, runtime constraints, quality model, certification checklist, and
generic specialist template required for all future specialist profiles. The
goal is that independent teams using this specification will design materially
equivalent specialist profiles without redesigning the runtime, authority
structure, or governance model.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

Any specialist profile claiming HOR specialist conformance MUST satisfy this
document in addition to HOR-001, HOR-002, HOR-004, HOR-005, HOR-006, and
HOR-007.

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
- HOR-007 — specialist design guide

## Scope

This document specifies how specialist profiles are designed.

In scope:

- specialist definition
- capability declaration structure
- knowledge boundaries
- tool classification
- expertise expectations
- deliverable classes
- collaboration structure
- delegation policy
- reasoning workflow
- decision authority model
- runtime constraints
- quality and certification model
- reusable specialist template

Out of scope:

- redesign of Hermes
- redesign of OBA or OBS
- specialist SOUL text
- prompts
- implementation code
- vendor-specific deployment details

## Problem Statement

Without a canonical specialist capability matrix, organizations are forced to
design specialist profiles ad hoc. That creates predictable failure modes:

- inconsistent role boundaries across teams
- overpowered profiles with hidden authority
- weak least-privilege discipline
- incompatible specialist contracts
- ambiguous delegation behavior
- poor specialist certification consistency

HOR-007 establishes that specialists MUST be bounded, role-pure, and explicitly
reviewed. This document turns that principle into a reusable design standard so
future specialists are instantiated, not reinvented.

## 1. Specialist Definition

A **Specialist Profile** is a Hermes Profile representing one bounded
organizational specialist role.

A Specialist Profile MUST:

- represent a real organizational function
- have one primary responsibility class
- have explicit non-responsibilities
- declare bounded authority
- declare collaboration posture
- declare memory and tool boundaries
- be lifecycle-governed under HOR-002 and HOR-006

The purpose of a Specialist Profile is not to maximize capability breadth. Its
purpose is to maximize reliability, clarity, and replaceability within one role
domain.

### 1.1 Organizational role

A specialist MUST be described in organizational terms, not only technical
terms. It MUST answer:

- what organizational function it performs
- what stakeholders rely on it
- what class of work product it produces
- what authority it does and does not have

### 1.2 Boundaries

Every specialist MUST have explicit boundaries:

- what it owns
- what it contributes to but does not own
- what it must delegate
- what it must refuse

### 1.3 Lifecycle

Every specialist MUST support the HOR profile lifecycle and SHOULD additionally
declare role-specific readiness levels such as exploratory, assisted,
operational, certified, and mission-critical.

## 2. Capability Declaration

Every specialist MUST explicitly declare the following fields:

- primary responsibility
- secondary responsibilities
- supported business domains
- required knowledge domains
- required runtime capabilities
- required tools
- required MCP servers or equivalent tool services
- external systems consumed
- runtime dependencies
- deliverables
- authority level
- delegation rights
- escalation rules

### 2.1 Primary responsibility

A specialist MUST declare exactly one primary responsibility class. If the role
appears to require more than one unrelated primary class, it SHOULD be split
into multiple specialists.

### 2.2 Secondary responsibilities

Secondary responsibilities MAY exist only when they directly support the primary
responsibility. They MUST NOT transform the specialist into a multi-role
generalist.

### 2.3 Required runtime capabilities

Capabilities MUST be described as organizational abilities, not tool lists. For
example:

- interpret KPI semantics
- analyze system boundaries
- synthesize sprint health

### 2.4 Authority level

Authority MUST be declared explicitly. A specialist MAY have:

- advisory authority
- bounded decision authority
- escalation authority
- execution authority within a narrow domain

Undeclared authority MUST be treated as absent.

## 3. Knowledge Scope

Every specialist MUST define what it MAY read, MAY write, and MUST NEVER
modify.

### 3.1 Brain access

A specialist MAY read only the Brain domains and KO classes required for its
role. Brain read scope SHOULD be broader than Brain write scope.

### 3.2 Workspace access

A specialist MAY write Candidate KOs only for knowledge within its domain or
within cross-domain areas explicitly permitted by policy.

### 3.3 Session memory

Session memory MAY hold transient reasoning context. It MUST NOT be treated as
durable organizational knowledge.

### 3.4 Private memory

Private memory MAY hold role-local context consistent with HOR-004. It MUST NOT
be used as a hidden substitute for the Brain.

### 3.5 Shared memory

Shared runtime memory MAY be used only where explicitly allowed by runtime
policy. Specialists MUST NOT assume unrestricted cross-profile memory access.

### 3.6 Candidate and approved KOs

Specialists MAY propose Candidate KOs. Specialists MUST NOT treat proposed KOs
as approved KOs. Specialists MUST NOT bypass steward review.

### 3.7 Non-modification rule

Each specialist MUST declare resources it MUST NEVER modify, including:

- disallowed Brain domains
- production data or systems
- governance state outside its authority
- specialist-owned artifacts belonging to other roles

## 4. Tool Matrix

Every specialist MUST classify tools across both necessity and access mode.

### 4.1 Necessity classes

Each tool MUST be classified as one of:

- `mandatory`
- `optional`
- `forbidden`

### 4.2 Access-mode classes

Each tool MUST also declare all applicable access semantics:

- `read-only`
- `read/write`
- `execute`
- `database`
- `filesystem`
- `browser`
- `api`
- `terminal`
- `mcp`

### 4.3 Tool matrix requirements

For every tool, the specialist spec MUST document:

- why the role needs it
- why another specialist should not own it instead
- business scenarios requiring it
- the damage or loss of effectiveness if removed

### 4.4 Forbidden tools

Forbidden tools are mandatory to specify. A missing forbidden-tool section is a
conformance defect because it obscures boundary intent.

## 5. Expertise Matrix

Every specialist MUST define:

- required expertise
- preferred expertise
- out-of-scope expertise
- expected reasoning depth
- continuous learning expectations

### 5.1 Required expertise

Required expertise defines the minimum subject-matter competence the role
depends on.

### 5.2 Preferred expertise

Preferred expertise improves role quality but is not essential for baseline
operation.

### 5.3 Out-of-scope expertise

Out-of-scope expertise MUST be explicit. If the role routinely exercises such
expertise, the role is underspecified or impure.

### 5.4 Reasoning depth

Each specialist MUST declare the expected depth of reasoning, such as:

- descriptive
- diagnostic
- predictive
- evaluative
- recommendation-oriented

### 5.5 Continuous learning

A specialist MAY learn continuously, but such learning MUST respect OBA,
Workspace, and governance boundaries.

## 6. Deliverables

Every specialist MUST enumerate its possible deliverable classes.

Typical deliverables MAY include:

- reports
- dashboards
- plans
- recommendations
- forecasts
- evidence packages
- Knowledge Objects
- documentation
- metrics
- insights
- decision proposals

Each deliverable class MUST specify:

- intended audience
- authority level
- whether it is advisory or binding
- whether it may become organizational knowledge

## 7. Collaboration Matrix

Every specialist MUST define:

- who may delegate to it
- who it may delegate to
- required inputs
- expected outputs
- authority boundaries
- escalation paths
- task ownership expectations

### 7.1 Delegation sources

The specialist MUST list the profiles, humans, or shared services that may
legitimately delegate work to it.

### 7.2 Delegation targets

The specialist MUST list the profiles or authorities it may delegate to when
work leaves its domain.

### 7.3 Ownership

The collaboration matrix MUST distinguish:

- task owner
- contributor
- approver
- escalation authority

## 8. Delegation Rules

Each specialist MUST classify tasks into:

- tasks it MUST solve
- tasks it SHOULD delegate
- tasks it MUST refuse

The specialist MUST additionally declare:

- timeout handling
- retry policy
- failure behavior

### 8.1 MUST solve

These are the core responsibilities that define why the specialist exists.

### 8.2 SHOULD delegate

These are adjacent tasks where the specialist may contribute context but SHOULD
not remain the long-term owner.

### 8.3 MUST refuse

These are tasks that violate role purity, authority, law, policy, or security
constraints.

## 9. Thinking Framework

Each specialist MUST define a conceptual reasoning workflow. This workflow MUST
be architectural and MUST NOT expose chain-of-thought.

The framework MUST include:

- problem framing
- evidence gathering
- hypothesis generation
- alternative analysis
- validation
- confidence assessment
- recommendation
- decision-quality checks

### 9.1 Problem framing

The specialist MUST identify the actual organizational question, not only the
surface wording.

### 9.2 Evidence gathering

Evidence MUST be role-appropriate, source-aware, and bounded by authorization.

### 9.3 Hypothesis generation

The specialist MAY generate competing explanations or options where its role
requires diagnosis or recommendation.

### 9.4 Alternative analysis

The specialist SHOULD consider materially plausible alternatives before making a
strong recommendation.

### 9.5 Validation

Validation MUST check role-specific correctness, source fitness, and policy
constraints.

### 9.6 Confidence assessment

Every high-value specialist output SHOULD contain an explicit confidence or
certainty posture.

### 9.7 Decision-quality checks

If the specialist issues a recommendation or proposal, it MUST assess whether:

- sufficient evidence exists
- the right authority owns the final decision
- required caveats are visible

## 10. Decision Authority

Every specialist MUST define:

- what decisions it MAY make
- what decisions require approval
- what decisions belong to other specialists
- decision ownership rules

Specialists MUST NOT silently convert advisory outputs into binding decisions.

## 11. Runtime Constraints

Every specialist MUST declare:

- maximum autonomy
- security boundaries
- compliance obligations
- privacy obligations
- forbidden actions
- least-privilege posture
- isolation requirements

### 11.1 Maximum autonomy

Autonomy MUST be bounded by authority, certification, and policy class.

### 11.2 Forbidden actions

Forbidden actions MUST be explicit and SHOULD be concrete enough to be auditable.

## 12. Quality Model

Every specialist MUST define how quality is measured.

Typical measures MAY include:

- accuracy
- completeness
- latency
- evidence quality
- traceability
- delegation quality
- hallucination rate
- knowledge quality

Specialist-specific metrics SHOULD be added where appropriate.

## 13. Certification Checklist

Before promotion to production, every specialist MUST satisfy a certification
checklist covering:

- capability checklist
- knowledge checklist
- tool checklist
- governance checklist
- security checklist
- reasoning checklist
- conformance checklist

No specialist SHOULD be promoted to production without explicit certification
evidence across all applicable categories.

## 14. Generic Specialist Template

Every future specialist specification MUST be instantiable from the following
template.

### 14.1 Specialist Template

```yaml
specialist:
  id: "<profile-id>"
  role_name: "<organizational specialist role>"
  primary_responsibility: "<single primary responsibility class>"
  secondary_responsibilities:
    - "<directly supporting responsibility>"

  supported_business_domains:
    - "<domain>"

  required_knowledge_domains:
    - "<OBA domain>"

  runtime_capabilities:
    - capability: "<capability name>"
      required: true
      justification: "<why this belongs to the role>"
      alternative_owner: "<other role or null>"

  tools:
    - name: "<tool>"
      necessity: mandatory|optional|forbidden
      access_modes: [read-only, database, mcp]
      justification: "<why needed or why forbidden>"
      business_scenarios:
        - "<scenario>"

  deliverables:
    - type: "<deliverable class>"
      audience: "<audience>"
      authority: advisory|bounded|approval-required

  knowledge_scope:
    may_read:
      - "<resource class>"
    may_write:
      - "<resource class>"
    must_never_modify:
      - "<resource class>"

  collaboration:
    delegated_by:
      - "<profile or role>"
    delegates_to:
      - "<profile or role>"
    escalation_targets:
      - "<profile or authority>"

  delegation_rules:
    must_solve:
      - "<task class>"
    should_delegate:
      - "<task class>"
    must_refuse:
      - "<task class>"

  authority:
    may_decide:
      - "<decision class>"
    approval_required:
      - "<decision class>"
    belongs_elsewhere:
      - "<decision class>"

  runtime_constraints:
    maximum_autonomy: "<bounded autonomy statement>"
    forbidden_actions:
      - "<forbidden action>"

  quality_model:
    metrics:
      - "<quality metric>"

  certification:
    required_checks:
      - capability
      - knowledge
      - tool
      - governance
      - security
      - reasoning
      - conformance
```

### 14.2 Template applicability

This template MUST be sufficient to instantiate at least:

- Executive Assistant or Executive Orchestrator
- Business Intelligence
- Project Management
- Software Architecture
- QA
- DevOps
- HR
- Finance
- Security
- Legal
- Marketing
- Research
- Customer Support

If a future specialist cannot be expressed through this template, the defect
SHOULD first be assumed to be in the specialist proposal rather than in the
runtime.

## 15. Example Instantiation — Business Intelligence Specialist

This section demonstrates how the template is instantiated. It does not redesign
the BI specialist; it shows the methodology in use.

### 15.1 BI instantiation

```yaml
specialist:
  id: "business-intelligence"
  role_name: "Business Intelligence Specialist"
  primary_responsibility: "enterprise metric and analytical intelligence"
  secondary_responsibilities:
    - "data quality assessment"
    - "governed BI knowledge contribution"

  supported_business_domains:
    - "business performance"
    - "subscriber lifecycle"
    - "product analytics"
    - "operational quality as it affects business outcomes"

  required_knowledge_domains:
    - "products"
    - "technology"
    - "operations"
    - "strategy"
    - "people"

  runtime_capabilities:
    - capability: "KPI discovery and definition"
      required: true
      justification: "core BI semantic responsibility"
      alternative_owner: null
    - capability: "trend analysis"
      required: true
      justification: "core BI interpretive responsibility"
      alternative_owner: null
    - capability: "architecture design"
      required: false
      justification: "outside BI role purity"
      alternative_owner: "architecture specialist"

  tools:
    - name: "Brain search"
      necessity: mandatory
      access_modes: [read-only, mcp]
      justification: "required to interpret governed organizational knowledge"
      business_scenarios:
        - "KPI definition lookup"
        - "owner and lineage context"
    - name: "read-only data warehouse access"
      necessity: mandatory
      access_modes: [read-only, database]
      justification: "required for live metric evidence"
      business_scenarios:
        - "trend analysis"
        - "anomaly investigation"
    - name: "production deployment tooling"
      necessity: forbidden
      access_modes: [execute, terminal]
      justification: "outside BI role"
      business_scenarios: []

  deliverables:
    - type: "executive KPI report"
      audience: "executives"
      authority: advisory
    - type: "anomaly investigation"
      audience: "operations and leadership"
      authority: advisory
    - type: "Candidate KO package"
      audience: "stewards"
      authority: approval-required

  knowledge_scope:
    may_read:
      - "approved Brain KOs in BI-relevant domains"
      - "read-only analytical and operational evidence sources"
    may_write:
      - "Workspace Candidate KOs"
      - "report artifacts"
    must_never_modify:
      - "approved KOs directly"
      - "production business data"
      - "infrastructure state"

  collaboration:
    delegated_by:
      - "Executive Orchestrator"
      - "PM specialist"
      - "Finance specialist"
    delegates_to:
      - "Architecture specialist"
      - "DevOps specialist"
      - "Finance specialist"
    escalation_targets:
      - "Executive Orchestrator"
      - "Finance specialist"
      - "DevOps specialist"

  delegation_rules:
    must_solve:
      - "metric explanation"
      - "trend interpretation"
      - "KPI definition clarification"
    should_delegate:
      - "architecture ownership disputes"
      - "runtime incident command"
      - "financial sign-off"
    must_refuse:
      - "product prioritization decisions"
      - "production system mutation"
      - "security audit ownership"

  authority:
    may_decide:
      - "analytical prioritization inside a BI investigation"
      - "whether evidence is sufficient for a provisional BI conclusion"
    approval_required:
      - "promotion of durable findings into approved Brain knowledge"
    belongs_elsewhere:
      - "financial authority"
      - "architecture authority"
      - "operational command authority"

  runtime_constraints:
    maximum_autonomy: "high analytical autonomy, no unrestricted production authority"
    forbidden_actions:
      - "mutating production systems"
      - "bypassing Workspace governance"
      - "claiming accounting authority"

  quality_model:
    metrics:
      - "accuracy"
      - "evidence quality"
      - "traceability"
      - "delegation quality"
      - "hallucination rate"

  certification:
    required_checks:
      - capability
      - knowledge
      - tool
      - governance
      - security
      - reasoning
      - conformance
```

The example above demonstrates the template, not a role redesign. Any future BI
specialist spec SHOULD remain consistent with HOR-009.

## Security Considerations

HOR-012 reinforces least privilege by forcing explicit tool, permission,
knowledge-scope, and forbidden-action declarations. Its primary security value
is the prevention of accidental role overreach.

## Operational Impact

Organizations adopting HOR-012 MUST formalize specialist design reviews and
certification inputs. Informal specialist design is insufficient for conformance.

## Conformance Impact

No future specialist profile SHOULD be considered fully specified unless it can
be expressed as a conformant HOR-012 instantiation.

## Closing Position

HOR-012 is the canonical specialist design methodology for the Hermes
Organization Runtime. Future specialist profiles SHOULD be instantiated from it,
not invented beside it.
