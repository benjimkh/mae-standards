# HOR-014 — Skill Architecture Specification

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Skills

## Abstract

This document defines the canonical architecture for reusable Skills in the
Hermes Organization Runtime. It specifies what a Skill is, how Skills are
classified, how they are described, discovered, matched, loaded, composed,
tested, governed, versioned, certified, published, evolved, and retired. HOR-014
builds on the Hermes on-demand Skills System and its progressive-disclosure
loading model rather than redefining it. The purpose of this specification is to
ensure that Skills remain reusable capability modules rather than informal
specialist-specific prompt fragments, while preserving least privilege, explicit
tool contracts, clear ownership, and long-term maintainability.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

Any runtime, profile, or marketplace claiming Skill conformance MUST satisfy the
relevant normative requirements in this document together with HOR-001, HOR-002,
HOR-005, HOR-006, HOR-012, and the Hermes Skills System loading model.

## Normative References

- IETF RFC 2119 — key words for requirement levels
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage and Workspace structure
- HOR-001 — runtime foundation
- HOR-002 — profile architecture
- HOR-004 — memory architecture
- HOR-005 — tool architecture
- HOR-006 — organization governance
- HOR-012 — specialist capability matrix
- Hermes Skills System documentation — on-demand skill loading, progressive
  disclosure, and metadata-driven skill discovery:  
  https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/skills.md

## Scope

This document specifies the universal architecture of reusable Skills in a HOR
organization.

In scope:

- Skill definition and boundaries
- Skill taxonomy
- Skill anatomy and metadata
- discovery, matching, and loading
- composition and progressive disclosure
- tool contracts
- quality model
- governance
- runtime behavior
- testing
- marketplace interaction
- specialist interaction
- maturity and certification

Out of scope:

- Hermes internal implementation details
- specialist role design
- prompt text
- concrete `SKILL.md` examples
- vendor-specific packaging or signing mechanics

## Problem Statement

Profiles in HOR rely on reusable Skills for progressive capability activation.
Without a formal Skill architecture, organizations risk:

- treating Skills as ad hoc prompt fragments
- embedding specialist-specific assumptions into reusable modules
- loading excessive skill content unnecessarily
- hiding tool requirements inside skill prose
- weak governance for publishing and retirement
- low trust in reusable capability modules

HOR-014 defines the missing standard so that any future Skill can be designed,
reviewed, certified, and evolved consistently across organizations and
specialists.

## 1. What Is a Skill?

A **Skill** is an on-demand capability module that a Hermes Profile MAY discover
and load progressively when relevant to a task.

A Skill MUST be:

- reusable
- bounded in scope
- metadata-described
- discoverable
- composable
- independently governable
- separable from profile identity

### 1.1 Purpose

The purpose of a Skill is to package reusable operational knowledge, workflow
guidance, tool usage rules, or domain procedures in a form that can be loaded
only when needed.

### 1.2 Boundaries

A Skill MUST NOT become a shadow profile. It MUST NOT own long-term authority,
organizational identity, or specialist role semantics. Those belong to Profiles.

### 1.3 Lifecycle

A Skill MUST have a lifecycle distinct from any profile lifecycle. At minimum,
it MUST support creation, publishing, active use, deprecation, and retirement.

### 1.4 Ownership

Every Skill MUST have an owner. Ownership MAY belong to:

- an organization
- a working group
- a platform team
- a specialist domain owner

Ownerless Skills are non-conformant.

### 1.5 Scope

Every Skill MUST declare a bounded scope. Scope creep that turns one Skill into
a loosely related bundle of unrelated capabilities is non-conformant.

### 1.6 Responsibilities

A Skill MAY own:

- capability instructions
- workflow guidance
- tool usage constraints
- acceptance criteria
- failure guidance

A Skill MUST NOT own:

- specialist identity
- organizational authority
- unrestricted memory policy
- hidden dependencies

## 2. Skill Taxonomy

Skills SHOULD be classifiable into one or more of the following taxonomy
classes:

- Reasoning Skills
- Analysis Skills
- Tool Skills
- Workflow Skills
- Communication Skills
- Domain Skills
- Compliance Skills
- Integration Skills
- Validation Skills
- Planning Skills
- Learning Skills

### 2.1 Taxonomy rule

Taxonomy aids discovery and governance. It MUST NOT be mistaken for role
authority. A profile uses a Skill; a Skill does not become a profile.

## 3. Skill Anatomy

Every Skill MUST declare the following architectural elements:

- identity
- metadata
- triggers
- dependencies
- inputs
- outputs
- context requirements
- required tools
- required permissions
- acceptance criteria
- quality rules
- failure handling
- version
- compatibility

### 3.1 Identity

A Skill MUST have a stable identifier and SHOULD have a human-readable name and
short description suitable for discovery.

### 3.2 Metadata

Metadata MUST be sufficient for discovery, compatibility checks, and governance.

### 3.3 Triggers

A Skill MUST declare when it is relevant. Triggers MAY be task, domain, tool,
or context based.

### 3.4 Dependencies

A Skill MUST declare dependencies on:

- other Skills
- toolsets
- runtime capabilities
- environment assumptions

Hidden dependencies are non-conformant.

### 3.5 Inputs and outputs

A Skill SHOULD define what inputs it expects and what output classes it
contributes to.

### 3.6 Context requirements

A Skill MUST declare the minimum context needed for safe and effective use.

### 3.7 Acceptance criteria

Every Skill SHOULD define what successful use looks like.

### 3.8 Failure handling

A Skill MUST define known failure classes, recovery posture, and when escalation
or refusal is preferred.

### 3.9 Version and compatibility

Every Skill MUST be versioned and MUST declare compatibility expectations with
runtime, tool, and dependent Skill surfaces.

## 4. Skill Loading Model

HOR adopts the Hermes Skills System loading model based on progressive
disclosure.

The canonical loading lifecycle is:

Discovery  
↓  
Matching  
↓  
Selection  
↓  
Loading  
↓  
Activation  
↓  
Composition  
↓  
Conflict resolution  
↓  
Caching  
↓  
Eviction

### 4.1 Discovery

Skills MUST be discoverable through metadata rather than only through full
content loading.

### 4.2 Matching

Matching SHOULD use task relevance, context fit, policy fit, and dependency fit.

### 4.3 Selection

Selection MUST prefer the smallest sufficient set of Skills rather than the
largest available set.

### 4.4 Loading

Loading SHOULD follow progressive disclosure. The runtime SHOULD load only the
minimum necessary skill content until deeper detail is justified.

### 4.5 Activation

A loaded Skill becomes active only when chosen for task contribution. Discovery
alone MUST NOT imply activation.

### 4.6 Composition

Multiple Skills MAY be loaded and composed if they are compatible and jointly
necessary.

### 4.7 Conflict resolution

If two Skills conflict, the runtime MUST resolve by policy, compatibility
metadata, priority, or explicit selection logic. Silent conflict masking is
non-conformant.

### 4.8 Progressive disclosure

The runtime SHOULD prefer summary metadata first, then full skill content, then
deeper references only as needed. This aligns with Hermes’ documented skill
loading model.

### 4.9 Caching and eviction

Loaded Skill state MAY be cached for efficiency. Cached skill state MUST respect
version, compatibility, and invalidation boundaries. Eviction SHOULD occur when
context relevance ends or when policy requires unloading.

## 5. Skill Composition

Skills MAY be used in the following composition forms:

- Single Skill
- Multi Skill
- Nested Skills
- Skill Chains
- Pipelines

### 5.1 Single Skill

A single Skill MAY satisfy a bounded task when no other capability module is
needed.

### 5.2 Multi Skill

Multiple Skills MAY be active simultaneously if their responsibilities are
complementary.

### 5.3 Nested Skills

A Skill MAY reference deeper resources or dependent Skills, but nesting MUST
remain explicit and bounded.

### 5.4 Skill chains and pipelines

Skills MAY be executed as ordered chains or pipelines when sequence matters.

### 5.5 Shared context and state propagation

Composed Skills MAY share bounded task context. They MUST NOT share hidden
authority or undeclared memory assumptions.

## 6. Tool Contracts

Every Skill MUST explicitly declare tool contracts.

### 6.1 Required tools

Required tools MUST be listed explicitly. A Skill MUST NOT assume unspecified
tool access.

### 6.2 Optional tools

Optional tools MAY improve performance or completeness but MUST NOT be necessary
for baseline correctness unless the Skill declares degraded behavior clearly.

### 6.3 Forbidden tools

Forbidden tools MUST be explicitly declared when relevant to safety, role
purity, or compliance.

### 6.4 Permissions

Permissions MUST be part of the tool contract. A Skill MUST state whether tools
are:

- read-only
- read/write
- execute

### 6.5 Execution contracts

Execution contracts SHOULD specify side-effect expectations, failure behavior,
and safety boundaries.

### 6.6 Safety boundaries

Skills MUST respect least privilege and MUST NOT widen a profile's effective
authority beyond declared runtime policy.

## 7. Quality Model

Every Skill MUST be evaluated against:

- correctness
- reuse
- determinism
- reliability
- observability
- maintainability
- performance
- security

### 7.1 Correctness

The Skill performs the intended capability without violating its declared
contract.

### 7.2 Reuse

The Skill remains broadly usable across profiles and organizations without
specialist-specific hardcoding.

### 7.3 Determinism

The Skill SHOULD produce behaviorally stable outcomes under materially similar
conditions.

### 7.4 Reliability

The Skill SHOULD fail predictably and recover clearly.

### 7.5 Observability

The runtime SHOULD be able to observe that the Skill was discovered, loaded,
activated, failed, or retired.

### 7.6 Maintainability

The Skill SHOULD remain understandable and evolvable by its owner or successors.

### 7.7 Performance

The Skill SHOULD justify its load and execution cost relative to task value.

### 7.8 Security

The Skill MUST NOT smuggle extra authority or unsafe tool assumptions into the
runtime.

## 8. Governance

Skills MUST be governed through:

- approval
- publishing
- certification
- deprecation
- retirement
- ownership transfer
- breaking-change control

### 8.1 Approval

Organizations SHOULD define who may approve production Skill use.

### 8.2 Publishing

Published Skills MUST carry ownership, version, and compatibility metadata.

### 8.3 Certification

Reusable production Skills SHOULD be certified under objective criteria.

### 8.4 Deprecation and retirement

Deprecated Skills MUST remain identifiable. Retired Skills MUST NOT be silently
reintroduced as active capabilities.

### 8.5 Ownership transfer

Ownership transfer MUST preserve provenance and accountability.

### 8.6 Breaking changes

Breaking Skill changes MUST be explicit, versioned, and migration-aware.

## 9. Runtime Behavior

Skill runtime behavior MUST define:

- loading order
- conflict resolution
- priority
- isolation
- state behavior
- memory interaction
- recovery
- timeouts
- cancellation

### 9.1 Loading order

The runtime SHOULD prefer the smallest sufficient activation sequence.

### 9.2 Priority

If multiple applicable Skills exist, priority SHOULD be determined by policy,
specificity, compatibility, or certification status.

### 9.3 Isolation

Skill activation MUST NOT silently merge unrelated capability state.

### 9.4 Recovery, timeouts, and cancellation

Skills MUST define how they degrade, timeout, or cancel. A hung or failing Skill
MUST NOT implicitly stall all unrelated runtime work without policy.

## 10. Testing

Every reusable Skill SHOULD be testable through:

- unit testing
- integration testing
- conformance testing
- regression testing
- safety testing
- performance testing

### 10.1 Unit testing

Unit testing validates bounded skill behavior in isolation.

### 10.2 Integration testing

Integration testing validates collaboration with tools, runtime surfaces, or
other Skills.

### 10.3 Conformance testing

Conformance testing validates metadata completeness, contract declaration,
permission correctness, and governance posture.

### 10.4 Regression, safety, and performance testing

Skills SHOULD be tested for breaking changes, unsafe behavior, and unreasonable
runtime cost.

## 11. Marketplace

If a Skill marketplace or catalog exists, it SHOULD support:

- discovery
- trust
- signing
- certification
- dependencies
- compatibility
- installation
- updates

### 11.1 Trust and signing

Marketplace trust SHOULD include origin and integrity validation where feasible.

### 11.2 Dependencies and compatibility

Marketplace entries MUST express dependency and compatibility constraints.

### 11.3 Installation and updates

Installation and update flows MUST preserve ownership and compatibility
constraints.

## 12. Specialist Interaction

Specialists use Skills, but Skills MUST remain reusable.

### 12.1 Reusability rule

Skills MUST avoid becoming specialist-specific unless their scope is explicitly
specialist-scoped and declared as such.

### 12.2 Extension rule

Specialists MAY extend reusable Skills through composition, constrained overlays,
or additional specialized Skills. They SHOULD NOT fork shared Skills casually
when composition suffices.

### 12.3 Specialist boundary rule

A specialist MUST NOT treat a Skill as authority delegation. Skills provide
capability guidance; profiles retain responsibility.

## 13. Skill Maturity Model

Every Skill SHOULD declare one of the following maturity states:

- Experimental
- Beta
- Production
- Certified
- Deprecated
- Retired

### 13.1 Maturity rule

Maturity state MUST influence trust, default load preference, and governance
requirements.

## 14. Certification

Every reusable production Skill SHOULD satisfy objective production
requirements.

Certification SHOULD assess at minimum:

- metadata completeness
- explicit triggers
- dependency correctness
- tool and permission declaration accuracy
- safety boundary clarity
- test coverage appropriate to scope
- reuse quality
- compatibility clarity
- failure handling quality

## 15. Security Considerations

Skills are a major runtime extension surface. Their primary security risk is
unbounded capability introduction. Therefore Skills MUST remain metadata-driven,
permission-aware, and least-privilege constrained.

## 16. Operational Impact

Organizations adopting HOR-014 MUST formalize Skill ownership, review,
certification, and retirement processes. Unreviewed reusable Skills are an
organizational risk surface.

## 17. Conformance Impact

No reusable Skill SHOULD be considered production-grade in the HOR ecosystem if
it lacks explicit metadata, tool contracts, compatibility posture, governance
state, and testing discipline as defined here.

## 18. Closing Position

HOR-014 is the canonical architecture for reusable Hermes Skills. It ensures
Skills remain progressive, governable, reusable capability modules rather than
hidden prompt fragments or specialist-specific shortcuts.
