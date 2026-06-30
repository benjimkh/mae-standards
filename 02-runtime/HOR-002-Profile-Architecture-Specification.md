# HOR-002 — Profile Architecture Specification

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0

## Normative References

- IETF RFC 2119 — key words for requirement levels
- HOR-001 — organization runtime foundation
- HOR-004 — memory architecture
- HOR-005 — tool architecture
- HOR-006 — governance and certification controls

## Abstract

This document defines the normative architecture of a Hermes Profile in a HOR
organization. It specifies profile anatomy, identity, metadata, lifecycle,
capability declaration, packaging, versioning, contracts, dependencies,
certification, maturity, and compatibility. A Profile is the atomic unit of
runtime organizational work. It represents one bounded role with explicit
authority, declared capabilities, policy-scoped memory behavior, governed tool
access, and lifecycle controls independent of any specific implementation.

## Scope

This document specifies the architecture of a Profile as a runtime role unit.

In scope:

- profile anatomy
- identity
- capabilities
- lifecycle
- contracts
- packaging
- certification
- compatibility

Out of scope:

- specialist-specific role content
- Hermes internal execution engine design
- Brain semantics already governed by OBA

## Problem Statement

Hermes provides runtime primitives, but an organization needs a stable,
implementation-independent definition of what a Profile is. Without a Profile
architecture specification, organizations risk:

- unstable role identities
- hidden capability drift
- packaging without contract semantics
- uncertified production activation
- weak lifecycle and replacement discipline

This document defines the minimal stable contract of a Profile in a HOR
organization.

## 1. What Is a Profile

A Profile is a runtime identity representing one organizational role. A Profile
MUST be role-bounded, authority-scoped, and policy-governed.

A Profile MUST NOT be defined as a generic "helpful assistant." It MUST have:

- one role identity
- one declared purpose
- a bounded capability set
- declared dependencies
- a lifecycle state
- certification status

## 2. Profile Anatomy

A conformant Profile consists conceptually of:

- identity
- SOUL or role behavior constitution
- USER or interaction boundary contract if human-facing
- memory policy
- skill set
- configuration
- capability declaration
- tool access contract
- session behavior
- gateway bindings if any
- packaging metadata
- version metadata
- certification metadata

## 3. Identity

A Profile MUST declare:

- profile identifier
- role name
- organization scope
- owner or governing principal
- maturity state
- authority class

Identity MUST remain stable across minor revisions. A materially different role
MUST become a new profile identity rather than a silent mutation.

## 4. SOUL

SOUL defines role behavior and operating constraints. A Profile MUST have one
canonical SOUL constitution or equivalent behavior definition.

SOUL SHOULD define:

- mission
- role boundaries
- reasoning posture
- escalation rules
- refusal rules
- collaboration posture
- memory discipline
- language policy if relevant

SOUL MUST NOT be treated as organizational knowledge storage.

## 5. USER Boundary

If a profile is user-facing, it MUST define a USER interaction boundary
specifying:

- who may invoke it
- through which gateways
- what interaction types it accepts
- what outputs it may emit

Profiles MAY be internal-only and omit a direct human interaction boundary.

## 6. Memory

Profile memory responsibilities are governed by HOR-004. A Profile MUST declare:

- private memory use
- session memory use
- cache policy
- promotion rules to OBA or Workspace
- retention limits

## 7. Skills

A Profile MUST declare the minimal skill set required for its role.

Every skill MUST:

- support the profile's bounded responsibilities
- have an owner
- have version traceability
- be removable or replaceable without collapsing the entire runtime

## 8. Configuration

Configuration MUST be externalized from the role definition where possible.
A Profile MUST distinguish:

- identity configuration
- runtime configuration
- tool and gateway configuration
- policy configuration
- environment-specific configuration

Secrets MUST NOT be embedded in profile constitutions.

## 9. Capabilities

A Profile MUST publish a capability declaration including:

- what it can do
- what it cannot do
- what authority it requires
- what tools it depends on
- what maturity level it has reached

Undeclared capabilities MUST be treated as unauthorized.

## 10. Gateways

Profiles MAY expose gateways. Each gateway binding MUST declare:

- audience
- invocation type
- output type
- security boundary
- audit requirement

Gateway presence MUST NOT imply widened internal authority.

## 11. Sessions

A session is a bounded execution context of a profile. A Profile MUST define:

- session initiation conditions
- session ownership semantics
- cross-session memory rules
- timeout or retention behavior
- cancellation behavior

## 12. Lifecycle

Every Profile MUST support the following lifecycle states:

- `draft`
- `testing`
- `certification`
- `active`
- `restricted`
- `suspended`
- `retired`
- `archived`

Profiles in `draft`, `testing`, or `certification` MUST NOT be treated as
fully trusted production specialists.

## 13. Versioning

Profiles MUST be versioned. Version changes SHOULD distinguish:

- patch — behavioral clarification with no role contract change
- minor — additive capability change within role boundary
- major — breaking contract or boundary change

## 14. Dependencies

A Profile MUST declare:

- required tools
- required shared services
- required Brain access scope
- required specialist collaboration interfaces

Hidden dependencies are non-conformant.

## 15. Packaging and Distribution

Profile packaging MUST preserve:

- identity
- version
- behavior constitution
- skill set
- metadata
- dependency declarations

Distribution MUST preserve provenance and integrity.

## 16. Testing

Profiles MUST be testable at three layers:

- role-boundary tests
- capability tests
- collaboration contract tests

Specialist domain tests MAY be added by profile type.

## 17. Certification

No production-facing Profile SHOULD be activated without certification.
Certification MUST assess:

- role clarity
- boundary purity
- tool least privilege
- memory discipline
- failure behavior
- collaboration correctness

## 18. Evolution and Backward Compatibility

Profiles SHOULD evolve without breaking upstream collaborators whenever
possible. If a breaking change occurs:

- the contract change MUST be explicit
- affected collaborators MUST be identified
- migration guidance MUST exist

## 19. Profile Contracts

Profiles MUST expose contracts covering:

- invocation
- outputs
- authority limits
- escalation behavior
- handoff expectations

## 20. Resource Ownership

Every Profile MUST declare which resources it owns, consumes, or must never own.
Ownership ambiguity is non-conformant.

## 21. Profile Maturity Model

Profiles SHOULD be classified at maturity levels:

- L0 Concept
- L1 Testable
- L2 Operational
- L3 Certified Specialist
- L4 Mission Critical

## 22. Closing Position

A Profile is the smallest sovereign unit of organizational work in HOR. It is a
role, not a personality bundle.

## Security Considerations

Profiles are security-relevant runtime identities. Capability declaration,
resource ownership, tool contracts, and configuration externalization are part
of the security boundary. Secrets MUST remain external to constitutions and
packaging.

## Operational Impact

Adopting this document requires profile registries, lifecycle tracking,
certification discipline, and compatibility-aware upgrades. Organizations using
informal profile definitions MUST formalize them to claim conformance.

## Conformance Impact

A runtime that cannot declare profile identity, lifecycle, capability boundary,
and certification state cannot claim HOR profile conformance.
