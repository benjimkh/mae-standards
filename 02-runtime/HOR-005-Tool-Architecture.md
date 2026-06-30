# HOR-005 — Tool Architecture

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0

## Abstract

This document defines how tools are modeled, owned, discovered, authorized,
audited, versioned, and retired in a HOR organization. It covers shared and
private MCP servers, permission models, least privilege, rate limiting, failure
handling, and capability registry semantics.

## 1. Tool Principles

Tool architecture MUST satisfy:

- least privilege
- explicit ownership
- declared capability mapping
- auditable use
- replaceability
- failure isolation

## 2. Tool Ownership

Every tool MUST have:

- owner
- scope
- consumer set
- permission class
- lifecycle state

Ownerless tools are non-conformant.

## 3. Shared vs Private Tools

Tools MAY be:

- private to one profile
- shared across a bounded profile set
- organization-wide

Shared tools MUST have stricter governance than private tools.

## 4. Shared MCP Servers

A shared MCP server MUST declare:

- exposed tools
- access policy
- consumer profiles
- audit strategy
- failure policy

## 5. Permission Model

Tool permissions MUST be least-privilege by default. Profiles MUST receive only
the minimum tool access required for their declared role.

## 6. Tool Discovery

Discovery MUST be policy-aware. A profile MAY discover only tools it is allowed
to know about or request.

## 7. Capability Registry

The organization SHOULD maintain a capability registry linking:

- profile
- capability
- tools required
- permission class

## 8. Authentication and Authorization

Authentication proves identity. Authorization proves allowed scope. These MUST
remain distinct.

## 9. Audit

Tool invocation SHOULD be auditable at the level required by organizational
policy. Sensitive tools MUST have stronger audit guarantees.

## 10. Rate Limiting and Caching

Shared tools MAY enforce rate limiting and cache behavior. Such controls MUST
NOT silently alter authority or semantics.

## 11. Failure Handling

Tool failures MUST surface as tool failures, not fabricated outputs.

## 12. Tool Contracts

Each tool MUST have a contract describing:

- purpose
- inputs
- outputs
- permission class
- side-effect class

## 13. Versioning and Lifecycle

Tools MUST support identifiable versions and lifecycle states:

- proposed
- testing
- active
- deprecated
- retired

## 14. Dependency Injection

Profiles SHOULD depend on declared tool contracts rather than hidden tool
assumptions.

## 15. Closing Position

Tools in HOR are organizational infrastructure, not ad hoc profile powers.
