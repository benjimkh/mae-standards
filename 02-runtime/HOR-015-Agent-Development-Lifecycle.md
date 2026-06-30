# HOR-015 — Agent Development Lifecycle (ADL)

**Document type:** Normative Engineering Methodology Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Engineering

## Abstract

This document defines the Agent Development Lifecycle (ADL), the canonical
engineering lifecycle for designing, implementing, validating, deploying,
operating, evolving, and retiring Hermes specialist profiles in the HOR
ecosystem. ADL is the specialist SDLC. It ensures that future specialists are
developed through a consistent, gated, evidence-based process rather than ad hoc
prompting or isolated implementation effort. ADL applies to every future Hermes
specialist profile and provides lifecycle phases, quality gates, templates, and
metrics without prescribing implementation code or vendor-specific mechanics.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

No specialist profile claiming HOR conformance SHOULD bypass this lifecycle.
Any exception MUST be explicitly approved and documented by the organization's
runtime governance authority.

## Normative References

- IETF RFC 2119 — key words for requirement levels
- HOR-001 — runtime foundation
- HOR-002 — profile architecture
- HOR-003 — collaboration and delegation
- HOR-004 — memory architecture
- HOR-005 — tool architecture
- HOR-006 — organization governance
- HOR-012 — specialist capability matrix
- HOR-013 — specialist knowledge acquisition framework
- HOR-014 — skill architecture specification
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage and Workspace structure

## Scope

This document defines the engineering lifecycle for Hermes specialists.

In scope:

- specialist creation lifecycle
- architecture and knowledge design phases
- implementation preparation phases
- verification and certification gates
- deployment and operations methodology
- retirement and archival methodology
- reusable lifecycle templates
- lifecycle metrics

Out of scope:

- implementation code
- prompts
- SOUL text
- SKILL text
- organization-specific staffing processes

## Problem Statement

Without a formal lifecycle, specialist profiles are likely to be:

- designed without clear business need
- implemented before boundaries are stable
- deployed before knowledge maturity is sufficient
- operated without regression and health discipline
- retired without knowledge transfer

ADL solves this by creating the mandatory engineering path from idea to
retirement for every specialist.

## Lifecycle Overview

The ADL phases are:

Idea  
↓  
Capability Analysis  
↓  
Architecture  
↓  
Knowledge Design  
↓  
Implementation  
↓  
Verification  
↓  
Certification  
↓  
Deployment  
↓  
Operations  
↓  
Retirement

No specialist SHOULD skip a phase. A phase MAY be iterated, but its mandatory
outputs MUST exist before the next phase is considered complete.

## 1. Idea

The Idea phase defines why the specialist should exist.

### 1.1 Mandatory outputs

The Idea phase MUST define:

- business need
- problem definition
- ROI hypothesis
- stakeholders
- success criteria

### 1.2 Business need

The specialist MUST solve a real organizational need, not merely demonstrate
technical possibility.

### 1.3 Problem definition

The target problem MUST be explicit and bounded. A specialist proposal with an
open-ended or vague problem definition MUST NOT proceed.

### 1.4 ROI

The expected organizational value SHOULD be stated in terms such as:

- decision quality
- operational speed
- risk reduction
- knowledge retention
- specialist leverage

### 1.5 Stakeholders

The phase MUST identify:

- who requests the specialist
- who will use its outputs
- who governs its authority
- who is harmed if it behaves incorrectly

### 1.6 Success criteria

Success criteria MUST be objective enough to support later certification.

## 2. Capability Analysis

Capability Analysis defines what the specialist owns and what it does not own.

### 2.1 Mandatory outputs

This phase MUST define:

- responsibilities
- boundaries
- authority
- inputs
- outputs
- dependencies
- delegation posture

### 2.2 Role purity

Capability Analysis MUST apply HOR-012 and reject capabilities that belong to
other specialists.

### 2.3 Dependency rule

Hidden dependencies discovered later SHOULD be treated as a defect in this
phase.

## 3. Architecture

The Architecture phase defines the specialist as a runtime and organizational
system.

### 3.1 Mandatory outputs

The Architecture phase MUST define:

- specialist specification
- knowledge scope
- skills
- memory posture
- tool model
- MCP model
- security posture

### 3.2 Architecture rule

No implementation work SHOULD begin until architectural boundaries are stable
enough to avoid rework-driven authority drift.

## 4. Knowledge Design

Knowledge Design defines how the specialist becomes expert enough to be useful.

### 4.1 Mandatory outputs

This phase MUST define:

- required knowledge
- knowledge acquisition method
- knowledge gaps
- learning strategy
- Brain integration

### 4.2 OBA rule

Knowledge Design MUST align with HOR-013 and the OBA Workspace model. Durable
specialist knowledge MUST be expected to flow through governed Brain integration.

## 5. Implementation

Implementation turns the architectural design into a deployable specialist
package.

### 5.1 Mandatory outputs

The Implementation phase MUST define or produce:

- SOUL
- USER
- Skills
- configuration
- MCP integration plan
- evaluation assets
- deployment assets

### 5.2 Implementation rule

Implementation artifacts MUST remain traceable to architecture decisions.
Implementation MUST NOT silently expand the role beyond approved scope.

## 6. Verification

Verification determines whether the built specialist satisfies design
expectations before certification review.

### 6.1 Mandatory verification classes

The specialist MUST undergo:

- functional verification
- knowledge verification
- safety verification
- tool verification
- security verification
- performance verification

### 6.2 Verification rule

A specialist failing any mandatory verification class MUST NOT advance to
certification.

## 7. Certification

Certification determines whether the specialist is ready for production use.

### 7.1 Mandatory outputs

Certification MUST define:

- readiness checklist
- quality gates
- production approval

### 7.2 Certification rule

Production approval MUST be binary. Partial readiness MAY justify pilot use but
MUST NOT be treated as full production certification.

## 8. Deployment

Deployment introduces the specialist into a live runtime.

### 8.1 Mandatory deployment stages

Deployment SHOULD distinguish:

- pilot
- production
- monitoring
- rollback
- versioning
- migration

### 8.2 Pilot rule

Where risk is non-trivial, a specialist SHOULD enter a pilot stage before broad
production use.

### 8.3 Rollback rule

Deployment architecture MUST include rollback and migration strategy before
production release.

## 9. Operations

Operations governs the living specialist after deployment.

### 9.1 Mandatory operational concerns

Operations MUST define:

- monitoring
- learning
- continuous improvement
- skill evolution
- Brain evolution interaction
- incident handling
- maintenance

### 9.2 Continuous improvement

Operations SHOULD incorporate evaluation feedback, new knowledge, and role
refinements without violating certified boundaries.

## 10. Retirement

Retirement defines how a specialist leaves service safely.

### 10.1 Mandatory retirement outputs

Retirement MUST define:

- deprecation
- replacement
- migration
- knowledge transfer
- archival

### 10.2 Retirement rule

No specialist SHOULD be removed without preserving relevant knowledge,
dependencies, and replacement posture where needed.

## 11. Templates

ADL MUST provide reusable templates for each lifecycle phase.

### 11.1 Idea Template

Every specialist proposal SHOULD begin with:

- business need
- problem statement
- ROI
- stakeholders
- success criteria

### 11.2 Capability Analysis Template

Every specialist SHOULD document:

- owned responsibilities
- excluded responsibilities
- authority
- dependencies
- delegation map

### 11.3 Architecture Template

Every specialist SHOULD document:

- runtime architecture
- knowledge scope
- skills
- memory
- tools
- security posture

### 11.4 Knowledge Design Template

Every specialist SHOULD document:

- knowledge sources
- acquisition method
- gap model
- Brain integration path

### 11.5 Verification and Certification Templates

Every specialist SHOULD document:

- verification classes
- pass/fail criteria
- certification checklist
- production approval record

### 11.6 Operations and Retirement Templates

Every specialist SHOULD document:

- monitoring plan
- update plan
- incident handling path
- retirement and archival plan

## 12. Metrics

ADL MUST define lifecycle metrics that help govern specialist engineering.

Recommended metrics include:

- development velocity
- knowledge maturity
- coverage
- quality
- deployment readiness
- operational health

### 12.1 Development velocity

Measures how efficiently the specialist moves through ADL phases without hiding
rework or governance bypass.

### 12.2 Knowledge maturity

Measures whether domain understanding is strong enough for the specialist's
intended authority level.

### 12.3 Coverage

Measures whether required capability and knowledge areas are sufficiently
implemented.

### 12.4 Quality

Measures correctness, traceability, safety, and boundary discipline.

### 12.5 Deployment readiness

Measures whether certification and rollback requirements are satisfied.

### 12.6 Operational health

Measures runtime stability, learning drift, regression, and maintenance burden.

## Security Considerations

ADL reduces specialist risk by forcing early boundary definition, explicit tool
and authority analysis, verification, and production gating. Security MUST be
considered from Capability Analysis onward, not only during deployment.

## Operational Impact

Organizations adopting HOR-015 MUST standardize specialist development as an
engineering discipline. Informal specialist creation is non-conformant with this
lifecycle.

## Conformance Impact

Future specialists such as PA, PM, Architect, QA, DevOps, Security, HR,
Finance, Legal, or Executive Assistant SHOULD be considered incomplete if they
cannot be mapped cleanly onto the ADL phases defined here.

## Closing Position

HOR-015 is the SDLC for Hermes specialists. It is the canonical lifecycle that
every future specialist MUST follow from conception to retirement.
