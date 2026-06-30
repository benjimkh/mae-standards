# HOR-003 — Collaboration & Delegation Specification

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0

## Abstract

This document defines how Hermes Profiles collaborate in a HOR organization. It
specifies delegation, handoffs, task ownership, authority boundaries,
escalation, negotiation, conflict resolution, parallel work, deadlines,
cancellation, retries, shared context, and recovery behavior. The objective is
to enable specialist cooperation without collapsing bounded responsibility.

## 1. Collaboration Principles

Profiles MUST collaborate without surrendering role purity. Collaboration MUST:

- preserve task ownership
- preserve authority boundaries
- preserve auditability
- minimize context leakage
- support failure recovery

## 2. Delegation

Delegation is the act of transferring execution responsibility for a bounded
task to another profile.

Delegation MUST include:

- delegating profile
- receiving profile
- task statement
- expected output
- deadline or urgency
- authority assumptions
- evidence or context package

Delegation MUST NOT transfer authority the delegating profile does not possess.

## 3. Handoffs

A handoff is a structured transfer of work context. Handoffs MUST be explicit.
Every handoff SHOULD include:

- reason for handoff
- current state
- known constraints
- open questions
- required decision owner

## 4. Task Ownership

At any moment, a task MUST have exactly one current owner, even if multiple
profiles contribute. Parallel work MAY occur, but one owner MUST remain
responsible for completion state.

## 5. Responsibility Boundaries

Profiles MUST NOT silently absorb tasks outside their declared role. When a task
crosses boundaries, the current owner MUST either:

- delegate
- escalate
- refuse
- decompose into properly owned subtasks

## 6. Authority

A collaborator MAY contribute expertise without owning the decision. Authority
MUST be distinguished from knowledge contribution.

## 7. Escalation

Escalation MUST occur when:

- the owner lacks authority
- evidence is insufficient
- conflict cannot be resolved laterally
- the issue is high impact

Escalation targets MUST be role-appropriate.

## 8. Negotiation and Conflict Resolution

Profiles MAY disagree. Conflicts SHOULD be resolved by:

1. clarifying scope
2. comparing evidence
3. checking authority ownership
4. escalating when unresolved

Consensus MUST NOT override explicit authority boundaries.

## 9. Long-Running Tasks

Long-running tasks MUST have:

- persisted ownership state
- progress visibility
- cancellation semantics
- retry semantics

## 10. Parallel Work

Parallel work MAY be used when subtasks are separable. Parallel execution MUST
NOT create ambiguity about final assembly ownership.

## 11. Cancellation and Retries

Cancellation MUST be explicit. Retries SHOULD preserve prior failure context.
Blind retry loops are non-conformant.

## 12. Priority and Deadlines

Task metadata SHOULD include priority and deadline class. Collaborators MUST NOT
invent deadlines without an authority source.

## 13. Shared Context

Shared context MUST be the minimum necessary package for the receiving profile.
Private memory SHOULD NOT be copied wholesale across profiles.

## 14. Cross-Profile Memory

Profiles MUST NOT rely on hidden shared memory. Durable shared context belongs in
OBA or governed runtime state, not accidental prompt inheritance.

## 15. Failure Recovery

If a collaborator fails, the owning profile MUST either:

- retry through policy
- reassign
- degrade gracefully
- escalate

## 16. Communication Contracts

Collaboration contracts MUST be structured enough to preserve:

- who asked
- what was asked
- why it matters
- what evidence was supplied
- who now owns the next step

## 17. Collaboration Patterns

Recommended patterns include:

- orchestrator → specialist
- specialist → specialist lateral handoff
- specialist → steward escalation
- parallel specialist investigation with single assembler

## 18. Closing Position

HOR collaboration is structured cooperation among specialists, not free-form
chat among agents.
