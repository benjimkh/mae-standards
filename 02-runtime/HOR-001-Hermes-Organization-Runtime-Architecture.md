# HOR-001 — Hermes Organization Runtime Architecture

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Runtime

---

## Abstract

This document defines the Hermes Organization Runtime (HOR), the universal
runtime architecture for AI-native organizations composed of Hermes Profiles
operating over one or more OBA Brains. HOR specifies organizational identity,
lifecycle, topology, runtime boundaries, state model, shared services,
governance responsibilities, failure domains, and scalability constraints. HOR
is the execution-layer complement to OBA: OBA governs organizational knowledge;
HOR governs organizational operation. A conformant HOR organization provides
clear profile boundaries, bounded authority, least-privilege execution, governed
memory behavior, deterministic collaboration contracts, and durable
organizational intelligence independent of any single profile instance.

---

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

An organization claiming HOR conformance MUST satisfy all normative requirements
in this document and in referenced HOR documents for the capabilities it
declares.

## Normative References

- IETF RFC 2119 — key words for requirement levels
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage and portability rules
- RI-001 — reference implementation architecture

## Scope

This document specifies the runtime architecture of a Hermes Organization.

This document is in scope for:

- organization identity
- runtime boundaries
- topology
- lifecycle
- shared services
- runtime invariants
- failure domains
- federation posture

This document is out of scope for:

- Knowledge Object semantics
- Brain storage mechanics already governed by OBS
- specialist role content
- Hermes internal implementation details

## Problem Statement

OBA and OBS define how organizational knowledge is represented, governed, and
stored. They do not define how multiple Hermes Profiles form an operating
organization with stable authority boundaries, shared runtime services,
collaboration contracts, failure isolation, and lifecycle governance.

Without a runtime architecture, organizations risk:

- agent sprawl without role boundaries
- hidden authority expansion
- accidental coupling between profiles
- confusion between runtime state and organizational memory
- weak replacement and retirement discipline

HOR addresses that missing organizational runtime layer.

---

## 1. Runtime Philosophy

HOR is founded on six principles:

1. **Profiles are roles, not chatbots.**
2. **The Brain is organizational memory; the runtime is organizational action.**
3. **Authority MUST be explicit, bounded, and auditable.**
4. **Runtime behavior MUST be specialized, not omniscient.**
5. **Coordination MUST preserve responsibility boundaries.**
6. **Organizational intelligence MUST survive individual profile replacement.**

HOR treats an AI-native organization as an operating system for roles rather
than a pool of undifferentiated agents.

## 2. Definitions

**AI Organization** — A governed organizational system in which digital profiles
perform bounded organizational roles under explicit authority and shared
knowledge constraints.

**Hermes Organization** — An AI Organization whose runtime substrate is Hermes
and whose organizational knowledge substrate is one or more OBA Brains.

**Profile** — A Hermes runtime identity representing one bounded organizational
role.

**Organization Runtime** — The total active execution environment in which
profiles, sessions, tools, gateways, governance controls, and shared services
operate.

**Shared Brain** — One or more OBA Brains accessible to authorized profiles as
the durable organizational knowledge layer.

**Shared Service** — A runtime capability intentionally provided to multiple
profiles under controlled contracts.

## 3. What Is an AI Organization

An AI Organization is not merely a collection of agents. An AI Organization MUST
provide:

- defined role boundaries
- explicit authority
- governed memory behavior
- stable collaboration contracts
- shared but controlled knowledge access
- auditable operational behavior
- lifecycle management for its digital workforce

An agent pool without bounded roles, governed memory, or authority segmentation
MUST NOT be considered an AI Organization under HOR.

## 4. What Is a Hermes Organization

A Hermes Organization is an AI Organization that:

- MUST use Hermes Profiles as the primary runtime unit of identity
- MUST use OBA as the durable organizational knowledge layer
- MUST treat OBS-conformant storage as the Brain persistence substrate
- MUST separate runtime state from organizational knowledge
- MUST provide profile lifecycle and organization governance mechanisms

HOR does not define Hermes internals. HOR defines how Hermes is used at the
organizational level.

## 5. Separation Between Hermes and OBA

The separation of concerns is normative:

- Hermes MUST own runtime execution, sessions, gateways, memory primitives, tool
  invocation, profile identity, and collaboration flow.
- OBA MUST own durable organizational knowledge, provenance, trust, Write Gate
  governance, Candidate KO workflow, and long-term memory structure.
- OBS MUST own Brain storage layout and persistence semantics.

Runtime state MUST NOT be treated as Brain knowledge without Workspace-mediated
knowledge capture. Brain knowledge MUST NOT be treated as mutable runtime
scratch state.

## 6. Organizational Identity

Every HOR organization MUST declare:

- organization identifier
- legal or governance principal
- runtime owner
- Brain or Brain set
- profile registry
- authority model
- boundary policy

An organization MAY operate multiple Brains. It MUST still present one runtime
identity boundary unless explicitly federated.

## 7. Organization Lifecycle

A HOR organization MUST support the following lifecycle states:

- `planned`
- `bootstrapping`
- `operational`
- `degraded`
- `suspended`
- `retiring`
- `archived`

During `bootstrapping`, profiles MAY be uncertified and scope-limited. During
`operational`, only certified production profiles SHOULD hold production-facing
roles. During `degraded`, mandatory safety and governance controls MUST remain
active.

## 8. Organization Topology

A HOR organization MAY be:

- single-profile for minimal pilots
- hub-and-spoke with an executive orchestrator and specialists
- mesh-specialist with bounded peer collaboration
- federated across multiple organizational units or companies

Regardless of topology:

- every profile MUST have a bounded role
- every authority edge MUST be explicit
- every shared service MUST have an owner
- every Brain access path MUST be policy-governed

## 9. Shared Brain Architecture

A HOR organization MUST attach to at least one OBA Brain.

If multiple Brains exist:

- each Brain MUST preserve independent OBA governance
- cross-Brain access MUST be policy-controlled
- profile write authority MUST be scoped per Brain and per domain
- cross-Brain claims MUST carry explicit provenance and scope

HOR does not redefine Brain semantics. It defines runtime access patterns to
Brains.

## 10. Shared Services

HOR organizations SHOULD centralize common runtime services when this reduces
duplication without violating least privilege. Shared services MAY include:

- profile registry
- capability registry
- shared MCP service gateways
- organization-level audit
- policy enforcement
- alert routing
- scheduling
- certification registry

Any shared service MUST declare:

- owner
- contract
- consumers
- failure policy
- audit surface

## 11. Runtime Responsibilities

The runtime MUST provide:

- profile identity and lifecycle management
- session execution
- tool authorization
- collaboration transport
- memory boundary enforcement
- auditability
- escalation routing
- runtime health monitoring
- governance policy enforcement

The runtime MUST NOT redefine business-role semantics that belong to specialist
profiles or knowledge semantics that belong to OBA.

## 12. Organization Boundaries

Every HOR organization MUST define:

- what profiles belong to it
- which Brains it may access
- which tools are shared versus private
- what external systems are in scope
- what legal or security boundary governs data movement

Profiles MUST NOT assume access outside the declared organization boundary.

## 13. Profile Lifecycle

Every production profile MUST support the lifecycle defined in HOR-002. At the
organization level, the runtime MUST be able to:

- create
- certify
- activate
- suspend
- retire
- replace
- archive

Profile retirement MUST preserve organizational continuity. No critical
organizational capability MAY depend on the irreplaceable memory of one profile.

## 14. Runtime State Model

HOR defines four state classes:

- **Ephemeral session state** — execution-local and disposable
- **Profile-private state** — owned by one profile within policy
- **Organization runtime state** — registries, routing, certification, health
- **Organizational knowledge state** — OBA Brain content

These classes MUST remain distinct. Cross-class promotion MUST follow explicit
policy.

## 15. Runtime Invariants

The following invariants are mandatory:

1. A profile MUST have exactly one active runtime identity at a time per
   organization scope.
2. A profile MUST NOT exceed its declared authority boundary.
3. Durable organizational knowledge MUST enter the Brain only through OBA
   governance mechanisms.
4. Cross-profile collaboration MUST preserve task ownership and auditability.
5. Shared services MUST NOT silently widen access.
6. Organization governance MUST remain active in degraded runtime states.

## 16. Failure Domains

HOR defines the following failure domains:

- profile failure
- session failure
- tool failure
- gateway failure
- shared service failure
- Brain access failure
- governance control failure
- organization-wide runtime degradation

Failures SHOULD be isolated whenever possible. A specialist profile failure MUST
NOT automatically become an organization-wide failure unless that profile is a
declared critical dependency.

## 17. Runtime Governance

Runtime governance responsibilities are defined in HOR-006, but every HOR
organization MUST minimally provide:

- certification policy
- suspension policy
- audit policy
- least-privilege enforcement
- upgrade policy
- retirement policy
- incident policy

## 18. Organizational Scalability

HOR MUST scale across:

- increasing profile counts
- increasing tool surface
- increasing Brain size
- increasing collaboration density
- increasing company count in federated deployments

Scalability MUST NOT be achieved by collapsing boundaries. Additional scale
SHOULD be handled through registries, delegation contracts, and explicit
federation.

## 19. Multi-Company Deployment

A runtime MAY host multiple companies. If so:

- each company MUST have an independent organizational identity
- profile authority MUST be company-scoped
- Brain access MUST be company-scoped unless federation is explicit
- audit and policy state MUST preserve tenant separation

Multi-company deployment MUST NOT imply shared organizational memory.

## 20. Multi-Brain Organizations

An organization MAY operate more than one Brain for legal, business, domain, or
geographic reasons. In such cases:

- each Brain MUST declare stewardship and authority independently
- profiles MUST declare which Brain or Brains they can read and write
- runtime federation MUST mediate cross-Brain queries and writes

## 21. Organizational Boundary of Responsibility

HOR defines how profiles operate. HOR does not define:

- specialist business logic
- product strategy
- accounting policy
- HR law
- software architecture specifics

Those belong to specialist profiles and domain governance, not the runtime core.

## 22. Closing Position

HOR is the runtime constitution of an AI-native organization. OBA defines what
the organization knows. HOR defines how the organization acts.

## Security Considerations

HOR changes organizational attack surface by defining profile, tool, memory, and
gateway boundaries. A conformant organization MUST treat authority segmentation,
least privilege, and auditability as mandatory security controls.

## Operational Impact

Organizations adopting HOR MUST maintain explicit runtime registries, profile
lifecycle controls, and governance ownership for shared services. This is an
operational increase in rigor, not only a documentation change.

## Conformance Impact

This document establishes the base conformance surface for all later HOR
documents. No organization may claim higher-order HOR specialist or governance
conformance while violating HOR-001 runtime invariants.
