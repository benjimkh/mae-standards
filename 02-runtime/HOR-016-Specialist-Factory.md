# HOR-016 — Specialist Factory

**Document type:** Normative Engineering Architecture Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Factory

## Abstract

This document defines the Specialist Factory, the engineering system used to
produce Hermes specialist profiles in a repeatable, governed, and quality-gated
manner. It specifies the factory architecture, templates, reusable assets,
generation pipeline, automation opportunities, quality gates, artifact catalog,
versioning model, and factory metrics required to turn specialist creation into
a deterministic engineering process rather than an ad hoc design exercise. The
Specialist Factory is not a specialist, not a runtime profile, and not a code
generator implementation. It is the architecture of the production system that
manufactures specialists.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

Any organization claiming Specialist Factory conformance MUST satisfy this
document together with HOR-012, HOR-013, HOR-014, and HOR-015.

## Normative References

- IETF RFC 2119 — key words for requirement levels
- HOR-001 — runtime foundation
- HOR-002 — profile architecture
- HOR-005 — tool architecture
- HOR-006 — organization governance
- HOR-012 — specialist capability matrix
- HOR-013 — specialist knowledge acquisition framework
- HOR-014 — skill architecture specification
- HOR-015 — agent development lifecycle
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage and Workspace structure

## Scope

This document defines the engineering architecture for specialist production.

In scope:

- factory workflow
- templates
- reusable assets
- generation pipeline
- automation boundaries
- quality gates
- artifact catalog
- versioning model
- factory metrics

Out of scope:

- implementation code
- prompt text
- concrete SOUL or USER files
- organization-specific staffing models

## Problem Statement

Even with a complete specialist methodology, organizations can still create
specialists inconsistently if every new specialist is treated as a fresh design
project. Without a factory architecture, organizations risk:

- duplicated design effort
- uneven quality
- weak asset reuse
- inconsistent certification and governance
- specialist proliferation without engineering discipline

HOR-016 defines the production system that standardizes how specialists are
manufactured from shared methods, templates, assets, and gates.

## 1. Factory Architecture

The Specialist Factory is the engineering system that transforms specialist
requirements into certified Hermes specialist artifacts.

### 1.1 Overall workflow

The canonical factory workflow is:

specialist request  
↓  
capability framing  
↓  
template instantiation  
↓  
shared asset selection  
↓  
artifact generation  
↓  
evaluation and certification  
↓  
deployment packaging  
↓  
operational handoff

### 1.2 Inputs

The factory MUST accept inputs including:

- business need
- target specialist role
- required business domains
- governance constraints
- tool and access constraints
- deployment target requirements

### 1.3 Outputs

The factory MUST produce:

- specialist specifications
- profile artifacts
- skill plans
- evaluation plans
- certification packages
- deployment packages
- operational handoff artifacts

### 1.4 Pipelines

The factory MUST contain at minimum:

- specification pipeline
- knowledge-design pipeline
- skill-selection and skill-creation pipeline
- evaluation and certification pipeline
- deployment packaging pipeline

### 1.5 Artifacts

Every pipeline stage MUST emit artifacts with traceable provenance.

### 1.6 Roles and responsibilities

The factory MUST define roles including:

- specialist requester
- factory engineer or owner
- domain reviewer
- steward or governance reviewer
- security reviewer where needed
- certification approver

Ownerless factory stages are non-conformant.

## 2. Factory Templates

The Specialist Factory MUST maintain reusable templates for all standard
specialist-production artifacts.

### 2.1 Required template classes

The factory MUST provide at least:

- SOUL template
- USER template
- Skill template
- Knowledge template
- Evaluation template
- Deployment template
- Certification template

### 2.2 Template rule

Templates MUST encode structure and required fields, not specialist-specific
substantive content.

### 2.3 Evolution rule

Template changes MUST be versioned and governed, because template changes affect
every future specialist produced by the factory.

## 3. Reusable Assets

The factory MUST manage reusable specialist-building assets.

### 3.1 Asset classes

The factory SHOULD maintain:

- shared Skills
- shared prompts where a runtime uses prompts as subordinate implementation
  assets
- shared evaluation datasets
- shared MCP integrations
- shared governance materials
- shared policies
- shared memory patterns

### 3.2 Asset rule

Reusable assets MUST be cataloged, versioned, and owned. Hidden reusable assets
are non-conformant.

### 3.3 Reuse rule

The factory SHOULD maximize safe reuse before creating new specialist-specific
assets.

## 4. Generation Pipeline

The Specialist Factory MUST implement the following canonical generation flow:

Business Need  
↓  
Capability Analysis  
↓  
Knowledge Requirements  
↓  
Tool Requirements  
↓  
Skill Selection  
↓  
Skill Creation  
↓  
SOUL Generation  
↓  
USER Generation  
↓  
Evaluation  
↓  
Certification  
↓  
Deployment

### 4.1 Business Need

The pipeline MUST begin with a justified organizational need, not with
implementation enthusiasm.

### 4.2 Capability Analysis

The pipeline MUST apply HOR-012 role-boundary analysis before any artifact
generation.

### 4.3 Knowledge Requirements

The pipeline MUST derive knowledge requirements using HOR-013.

### 4.4 Tool Requirements

The pipeline MUST derive least-privilege tool and MCP needs using HOR-014 and
specialist constraints.

### 4.5 Skill Selection

The pipeline SHOULD prefer existing reusable Skills before designing new ones.

### 4.6 Skill Creation

When new Skills are required, they MUST be produced as governed reusable
artifacts, not hidden specialist hacks.

### 4.7 SOUL and USER Generation

SOUL and USER artifacts MAY be generated or scaffolded from templates, but MUST
remain reviewable and governed.

### 4.8 Evaluation, Certification, Deployment

No specialist SHOULD advance to deployment without passing through explicit
evaluation and certification.

## 5. Automation Opportunities

The factory SHOULD distinguish clearly between automatable, human-reviewed, and
approval-bound stages.

### 5.1 Stages that MAY be automated

The following MAY be partially or fully automated:

- template instantiation
- artifact scaffolding
- dependency resolution
- shared asset lookup
- baseline evaluation generation
- conformance completeness checks
- packaging assembly

### 5.2 Stages that SHOULD require humans

The following SHOULD involve human review:

- business-need approval
- role-boundary validation
- knowledge-scope validation
- major quality-gate review
- certification decision

### 5.3 Stages requiring stewards

Stewards SHOULD review artifacts that materially affect Brain integration,
governance, or knowledge authority assumptions.

### 5.4 Stages requiring executive approval

Executive approval MAY be required for:

- mission-critical specialists
- high-risk authority profiles
- specialists with broad organizational impact

## 6. Quality Gates

The factory MUST enforce objective pass/fail quality gates across:

- coverage
- knowledge
- security
- governance
- tool permissions
- performance
- evaluation

### 6.1 Coverage gate

Required artifact and capability coverage MUST be complete before promotion to
later lifecycle phases.

### 6.2 Knowledge gate

Knowledge requirements and acquisition posture MUST be defined and adequate for
the specialist's intended authority level.

### 6.3 Security gate

Least-privilege posture, secret handling, and forbidden-action clarity MUST
pass review.

### 6.4 Governance gate

The specialist MUST satisfy Workspace, Brain, delegation, and certification
governance requirements.

### 6.5 Tool-permission gate

All required tools MUST be justified and all forbidden tools MUST be explicit.

### 6.6 Performance gate

Where applicable, the specialist and its supporting assets MUST meet acceptable
runtime and maintainability criteria.

### 6.7 Evaluation gate

The specialist MUST have a complete evaluation and certification path before
production approval.

## 7. Artifact Catalog

The factory MUST define exactly which artifacts it can produce.

### 7.1 Artifact classes

The factory SHOULD produce:

- specifications
- SOUL artifacts
- USER artifacts
- Skills
- evaluations
- configurations
- deployment artifacts
- runbooks
- dashboards

### 7.2 Artifact traceability

Every artifact SHOULD be traceable back to:

- the business need
- the specialist role
- the template or asset source
- the version that produced it

## 8. Versioning

The factory MUST manage:

- specialist versions
- Skill versions
- knowledge versions
- compatibility
- migration
- rollback

### 8.1 Specialist versions

The produced specialist artifact set MUST have a stable version identity.

### 8.2 Skill versions

Skills selected or generated by the factory MUST preserve their own independent
versioning.

### 8.3 Knowledge versions

Knowledge models, taxonomies, and assumptions SHOULD be versioned where they
affect specialist behavior materially.

### 8.4 Compatibility and migration

The factory MUST define how version incompatibilities are detected and how
migration or regeneration is performed safely.

### 8.5 Rollback

The factory MUST preserve rollback capability for produced specialists and
shared assets.

## 9. Factory Metrics

The Specialist Factory SHOULD measure:

- specialist creation time
- knowledge reuse
- skill reuse
- evaluation pass rate
- deployment success
- maintenance effort
- operational quality

### 9.1 Metric purpose

Factory metrics SHOULD optimize the production system, not merely the final
specialists.

### 9.2 Reuse metrics

Knowledge and Skill reuse SHOULD be monitored because the factory's value
depends heavily on deterministic reuse rather than repeated reinvention.

## 10. Security Considerations

The factory creates production specialists and therefore represents a privileged
engineering surface. It MUST preserve least privilege, traceability, and review
discipline. Automation MUST NOT bypass human approvals required by governance.

## 11. Operational Impact

Organizations adopting HOR-016 MUST treat specialist production as a managed
engineering capability. Specialist creation SHOULD move from artisanal design to
factory discipline.

## 12. Conformance Impact

After HOR-016, future specialists SHOULD be considered incomplete if they cannot
be shown to have been produced through a conformant factory lifecycle or
equivalent governed process.

## 13. Closing Position

HOR-016 is the production architecture for manufacturing specialists. It turns
specialist creation into a deterministic engineering process built from
templates, reusable assets, gates, and governance.
