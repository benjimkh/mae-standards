# OBA-006-C — Interoperability Risk Assessment

**Document type:** Interoperability Analysis  
**Purpose:** Assess whether two independently implemented OBA Brains can exchange knowledge, compare results, and mutually verify conformance.  
**Status:** Draft — submitted to TSC for triage

---

## Introduction

Interoperability in OBA has two dimensions:
1. **Brain-to-Brain**: Can a KO written in Brain A be imported into Brain B and remain valid?
2. **Tool-to-Brain**: Can a tool written against one OBA implementation interact correctly with a different OBA implementation?

This report assesses both dimensions. Findings are organized by the exchange point: Schema, Protocol, Security, and Governance.

---

## Risk Level Definitions

**IR-CRITICAL**: A KO valid in one implementation is rejected as invalid in another. Data cannot be exchanged.

**IR-HIGH**: KOs can be exchanged but semantic meaning differs. Agents operating on different implementations will draw different conclusions from the same stored knowledge.

**IR-MEDIUM**: Exchange is possible but requires implementation-specific adaptation. Portable clients cannot be written.

**IR-LOW**: Minor behavioral differences that affect UX but not correctness.

---

## SCHEMA EXCHANGE RISKS

### IOR-001 — ko_id Format Collision
**Risk Level:** IR-CRITICAL

Brain A and Brain B use the same ko_id format: `[type]-[slug]-[YYYYMMDD]-[seq]`. Both Brains have a KO for the engineering team created on the same day with the same slug. Both Write Gates independently assign sequence 0001.

Brain A has: `entity-engineering-team-20260625-0001`  
Brain B has: `entity-engineering-team-20260625-0001`

These are different entities (different organizations). When Brain A exports KOs to Brain B (or a federated system), Brain B already has a KO with that ko_id. `read()` returns the wrong entity. `related` pointers that reference this ko_id resolve to the wrong entity.

**Root cause:** ko_id uniqueness is scoped to a single Brain but the format has no Brain namespace component.

**Required fix:** All ko_ids for inter-Brain exchange MUST be prefixed with a Brain namespace: `[brain-id]:[ko-id]`. Within a Brain, the short form is used; externally, the qualified form is required.

---

### IOR-002 — confidence Value Divergence
**Risk Level:** IR-HIGH

As established in CA-001 and CA-002 (OBA-006-B), two implementations will assign different `confidence` values to identical Inference KOs (different deductive formulas and different inference_depth base case assumptions). The `confidence` field is stored immutably (R6 makes `created_at` and `created_by` immutable; confidence is not explicitly immutable, but there is no defined mechanism to update confidence on an existing KO).

An Inference KO created in Brain A with `confidence: 0.729` (product formula) and imported into Brain B will be ranked using Brain B's trust formula (which uses the stored confidence). The same logical inference has different ranking in each Brain.

**Impact:** An agent querying Brain B about an imported claim from Brain A will receive a retrieval_score different from what Brain A would return. Conclusions drawn from search results will differ.

---

### IOR-003 — Predicate Free Text Prevents Exact-Match Deduplication
**Risk Level:** IR-HIGH

Two organizations using OBA each write Claims about the same entity. Organization A writes: `predicate: "uses Redis for caching"`. Organization B writes: `predicate: "employs Redis as primary cache"`. Same logical claim; different predicate strings.

If these organizations share a federated Brain or exchange KOs, the Write Gate's deduplication step will not detect these as duplicates (R86: "consult the Domain Glossary during deduplication" — but predicates are not required to be registered in the Glossary). Two active Claims on the same entity with semantically identical but lexically different predicates will coexist, violating R118 in spirit but not in letter.

**Impact:** The source-of-truth model breaks for exchanged KOs. The same assertion is represented twice in the Brain after exchange.

---

### IOR-004 — Field Names in Phase 3 Brains (authority_source)
**Risk Level:** IR-CRITICAL (for legacy implementations)

Any Brain implemented against Phase 3 (OBA's prior normative document) uses `authority_source` as the field name. OBA-005 renames this to `authoritative_role`. A Phase 3 Brain exporting KOs to an OBA-005 Brain will produce KOs with unrecognized field names.

The Write Gate's Step 5 (Schema Validation) will reject these KOs: "`authoritative_role` is missing (required field)." The import fails.

**Required fix:** A migration tool must rename `authority_source` → `authoritative_role` in all exported KOs before import. No such migration tool is specified in OBA-005.

---

### IOR-005 — KoValue Type Incompatibility
**Risk Level:** IR-HIGH

As established in Finding 1.7 (OBA-006-A), `KoValue` is undefined. Brain A may implement it as: string, integer, float, or boolean. Brain B may implement it as: any valid JSON (including arrays and nested objects). A Claim from Brain B with `object: { "range": [0.1, 0.9] }` (a JSON object KoValue) is imported into Brain A, which only accepts scalar KoValues. Brain A's Write Gate rejects it. The Claim cannot cross the Brain boundary.

---

## PROTOCOL EXCHANGE RISKS

### IOR-006 — No Standard KO Serialization Format
**Risk Level:** IR-HIGH

OBA-005 defines schemas in YAML (Appendix A) and mentions Markdown with YAML frontmatter for the Level 1 adapter. For cross-Brain KO exchange or API responses, the serialization format is unspecified. Is it JSON? YAML? RDF? A custom binary format?

Two OBA implementations will serialize the Universal KO Schema into different formats:
- Implementation A: JSON with camelCase field names (`ko_type` → `koType`)
- Implementation B: YAML with snake_case (as in Appendix A)
- Implementation C: RDF with OWL ontology representation

No OBA-005 requirement specifies the serialization format for KO exchange.

**Impact:** Any KO exchange protocol (migration, federation, export/import) requires bilateral agreement on serialization format. There is no default. Portable tools cannot be written.

**Required fix:** Add a normative wire format specification (RECOMMENDED: JSON-LD with a defined OBA context document). Alternate formats should be permitted only as extensions.

---

### IOR-007 — No Stable KSPort API Contract (HTTP Bindings Absent)
**Risk Level:** IR-HIGH

KSPort is defined as a technology-agnostic interface (§6). No HTTP, gRPC, or other transport binding is defined. Two implementations that want to expose the KSPort over a network use different endpoints, different error codes, different authentication header names, and different response bodies.

A client library written against Implementation A (REST over HTTP) cannot be used with Implementation B (gRPC) without modification. Every client must be implementation-specific.

**Required fix:** Add an Appendix F — KSPort Reference Binding defining at minimum an HTTP/JSON binding for each of the 9 KSPort operations. Alternate bindings (gRPC, GraphQL) should be registered extensions.

---

### IOR-008 — Event Stream Has No Standard Delivery Protocol
**Risk Level:** IR-MEDIUM

`event_stream()` returns `Observable<KnowledgeEvent>`. The observable pattern is language-specific (RxJS in JavaScript, Project Reactor in Java, etc.). No standard delivery protocol (WebSocket, SSE, MQTT, AMQP, Kafka) is specified. Two Brains using different event stream implementations cannot subscribe to each other's events in a federated context.

---

## SECURITY INTEROPERABILITY RISKS

### IOR-009 — Classification Ordering Ambiguity Creates Security Boundary Violations
**Risk Level:** IR-CRITICAL (security)

As established in CA-011 (OBA-006-B), the classification ordering (`public < internal < confidential < restricted`) is not normatively defined. In a federated context:

Brain A (correctly ordered): an agent with `clearance: internal` can read `public` and `internal` KOs.
Brain B (incorrectly ordered): an agent with `clearance: internal` can read only KOs at or below its classification level, but with the inverted ordering, this means `restricted` KOs become the most accessible.

When Brain B exports KOs to Brain A via an intermediary, the intermediary must apply one Brain's clearance model to the other Brain's KOs. Without a normative ordering, this cannot be done safely.

**Impact:** KOs classified as `restricted` (board materials, M&A data) in Brain A may be accessible to lower-clearance callers in Brain B.

---

### IOR-010 — Authority Registry Has No Cross-Brain Equivalence
**Risk Level:** IR-HIGH

Authority Registries are Brain-specific. Role `"cto"` in Brain A and role `"cto"` in Brain B may have different `authority_level` values. A Claim from Brain A with `authoritative_role: cto` (authority_level 1 in Brain A) imported into Brain B where `authority_level` for `"cto"` is 2 will be treated as lower authority in Brain B.

Dispute resolution (R117: "the higher-authority-level Claim MUST be promoted") will produce different outcomes for the same pair of Claims depending on which Brain they're evaluated in.

---

## GOVERNANCE INTEROPERABILITY RISKS

### IOR-011 — Domain Names Have No Global Registry
**Risk Level:** IR-MEDIUM

`domain: DomainRef` references a registered domain slug. Domain slugs are Brain-local. Two Brains may have domain `engineering` with incompatible ontologies, or domain `hr` with different stewards and write access policies.

When a KO from Brain A (domain: `engineering`) is imported into Brain B, the `engineering` domain in Brain B may have entirely different write policies, different stewards, and different Glossary terms. The imported KO's domain assignment is now under different governance than when it was created.

---

### IOR-012 — No Provenance Preservation for Cross-Brain Exchange
**Risk Level:** IR-HIGH

When a Claim KO from Brain A is imported into Brain B, the original `created_by: agent-pa-a-v1` and `committed_at: 2026-06-25T10:00:00Z` are preserved. But Brain B has no registered agent `agent-pa-a-v1` in its Agent Registry. Write Gate Step 5 (R91) validates that `authoritative_role` exists in the Authority Registry — but does not validate that `created_by` exists. An unregistered `created_by` value is not rejected by any requirement.

However, the trust formula uses `authority(ko.authoritative_role)`. If `authoritative_role: "cto-brain-a"` is not in Brain B's Authority Registry, `authority()` is undefined.

**Impact:** The trust score computation is undefined for imported KOs with foreign `authoritative_role` values.

---

## Summary Risk Matrix

| Finding | Risk Level | Correctable Without Architecture Change |
|---------|-----------|----------------------------------------|
| IOR-001 | Critical | No (requires adding Brain namespace to ko_id format) |
| IOR-002 | High | No (confidence formula divergence requires canonical choice) |
| IOR-003 | High | Yes (require Glossary registration for predicates) |
| IOR-004 | Critical | Yes (migration tooling) |
| IOR-005 | High | Yes (define KoValue type) |
| IOR-006 | High | Yes (add reference wire format) |
| IOR-007 | High | Yes (add HTTP binding appendix) |
| IOR-008 | Medium | Yes (specify one reference event delivery protocol) |
| IOR-009 | Critical | Yes (one sentence: define ordering) |
| IOR-010 | High | Yes (define cross-Brain authority resolution rules) |
| IOR-011 | Medium | No (requires a global OBA Domain Registry) |
| IOR-012 | High | Yes (define handling of foreign identity references) |

**Critical risks: 3. High risks: 6. All 3 critical risks are correctable, but 2 require architectural additions (Brain namespace in ko_id, which changes the ko_id format).**

---

## Overall Interoperability Assessment

OBA-005 is a single-Brain specification. The word "interoperability" does not appear in OBA-005. The KSPort is defined as an internal interface, not an external API. The Conformance section defines conformance for a single Brain, not for Brain-to-Brain exchange.

If OBA intends to support multi-Brain enterprise deployments, a separate "OBA Federation Protocol" specification is required. If OBA is intended to be single-Brain only, Phase 3's claims about supporting multiple companies should be formally retracted in OBA-005.

**Without OBA Federation Protocol or formal retraction of multi-Brain claims, OBA-005 is incomplete for its stated scope.**

---

*OBA-006-C — Interoperability Risk Assessment  
Version 1.0 — Status: Draft*
