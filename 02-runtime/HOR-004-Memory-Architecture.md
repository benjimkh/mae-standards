# HOR-004 — Memory Architecture

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0

## Abstract

This document defines memory architecture in a HOR organization. It specifies
the distinction between Hermes memory, session memory, private memory, shared
runtime memory, Workspace state, caches, and OBA Brain knowledge. The purpose is
to prevent ambiguity between transient cognition and durable organizational
knowledge.

## 1. Memory Classes

HOR defines the following memory classes:

- Hermes runtime memory
- session memory
- profile-private memory
- shared runtime memory
- cache memory
- Workspace state
- OBA organizational memory

## 2. Hermes Memory

Hermes memory is runtime-oriented. It MAY store:

- short-lived working context
- follow-up markers
- local preferences allowed by policy

Hermes memory MUST NOT be treated as institutional truth.

## 3. Session Memory

Session memory exists only for the bounded lifetime of a session unless
explicitly promoted. Session memory SHOULD be disposable.

## 4. Private Memory

Private memory belongs to one profile. It MUST NOT be assumed readable by other
profiles unless exposed through explicit contracts.

## 5. Shared Runtime Memory

Shared runtime memory MAY exist for coordination state, registries, and task
tracking. It MUST NOT silently become organizational knowledge.

## 6. Workspace

Workspace state is transitional knowledge state governed by OBA workflow. It
MUST be used for Candidate KOs and reviewable pre-commit artifacts.

## 7. OBA Brain

The Brain is the canonical durable organizational memory. Facts that matter
beyond one session or one profile SHOULD be promoted to the Brain through OBA
governance, not left in runtime memory.

## 8. Caching

Caches MAY improve performance. Cached material MUST carry:

- source
- timestamp
- scope
- invalidation policy

Cached data MUST NOT masquerade as authoritative current truth.

## 9. Synchronization

Synchronization between runtime memory and Brain knowledge MUST be explicit.
Promotion to the Brain MUST follow OBA governance. Brain reads into runtime
memory MUST preserve provenance and freshness context.

## 10. Memory Lifecycle

Each memory class MUST define:

- creation
- mutation rules
- retention
- expiration
- archival or deletion behavior

## 11. Ownership

Every memory surface MUST have an owner. Ownership ambiguity is non-conformant.

## 12. Consistency

Memory consistency MUST be scoped by class. Session memory MAY be eventually
discarded. Brain knowledge MUST obey OBA consistency rules.

## 13. Garbage Collection and Retention

Ephemeral memory SHOULD be collectable. Durable memory MUST follow policy and
governance requirements.

## 14. Migration

Runtime memory systems MAY change implementation. Such changes MUST preserve the
boundary between runtime state and organizational knowledge.

## 15. Closing Position

Memory is not one thing in HOR. Confusing runtime memory with organizational
memory is a category error.
