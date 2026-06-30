# OBA-006-D — Standards Readiness Assessment

**Document type:** Standards Body Submission Evaluation  
**Purpose:** Evaluate OBA as submitted to ISO, OMG, OASIS, or The Open Group. Assess readiness for open standard publication.  
**Status:** Draft — submitted to TSC for triage

---

## Evaluation Framework

This evaluation uses the submission criteria of the four named standards bodies:
- **ISO/IEC JTC1** — Requires formal specification structure, terminology definitions, normative requirements, and test assertions
- **OMG** (Object Management Group) — Requires structured metamodel specification, formally defined abstract syntax, and concrete compliance test suites
- **OASIS** — Requires committee process, public review, IPR policy, interoperability testing
- **The Open Group** — Requires architecture framework with verifiable conformance model, published test methodology

Each criterion is evaluated as: ✓ Satisfied / △ Partially satisfied / ✗ Not satisfied

---

## Criterion 1 — Document Structure and Format

| Sub-criterion | Status | Evidence |
|--------------|--------|---------|
| Abstract summarizing the standard's purpose | ✓ | OBA-005 has an abstract |
| Statement of scope and applicability | △ | Scope is implied but not formally stated as a Scope section |
| Normative references | ✓ | RFC 2119, ISO 8601, IEEE 754, SHA-256 |
| Terms and definitions | △ | 8 terms defined; many used terms (KoValue, inference_depth base, conformance classes) undefined |
| Formal use of RFC 2119 key words | ✓ | Present throughout |
| Numbered requirements | ✓ | 157 [Rn] requirements |
| Appendices for non-normative content | △ | Has appendices; normative/informative status not always clear |
| Revision history | ✗ | Not present |
| Document metadata (date, version, editors) | △ | Partial; no editor names, no formal document number |

**Verdict:** △ Partially satisfies document structure requirements.

---

## Criterion 2 — Terminology Completeness

ISO requires all defined terms to be used consistently and all used technical terms to be defined.

**Defined in Terms and Definitions:** Brain, CallerContext, Knowledge Object, Knowledge Store, KSPort, Write Gate, Domain, Principal — 8 terms.

**Used but not defined anywhere in OBA-005:**

| Undefined term | Where used |
|---------------|-----------|
| `KoValue` | §1.4, §1.7 — object and conclusion_value fields |
| `inference_depth` base case | §1.7 — implied 0 for non-Inference KOs |
| `WriteAction` | §6.1 WriteResult |
| `HandoffStatus` | §1.8.3 — states listed but not as a defined type |
| `DecisionType` | §1.8.2 — `binding` / `advisory` enumeration |
| `GapSource` | §1.8.1 — `declared` / `inferred_rejection` |
| `ReasoningType` | §1.7 — `deductive` / `inductive` |
| `EvidenceType` | §1.6 — listed inline, not as a separate definition |
| `SearchLevel` | §6.4 — referenced but defined only in Phase 3 (informative) |
| `AgentType` | §14.1 — `stream-aligned | platform | enabling | specialist` |
| `AgentStatus` | §14.1 — states listed but not typed |
| `SessionOutcome` | §14.5 — `completed | failed | abandoned` |
| `TransactionMode` | §6.9 — `best_effort | atomic_or_fail` |
| `ConflictMode` | §6.9 — `skip | replace | raise` |
| `ToolId` | §14.1 Agent Spec, `executes: [ToolId]` |
| `KoTypeDomainPair` | §14.1 Agent Spec, `reads/writes: [KoTypeDomainPair]` |

**16 undefined types used in normative schema definitions.**

**Verdict:** ✗ Does not satisfy ISO/OMG terminology completeness requirements.

---

## Criterion 3 — Normative Requirements Testability

Per RFC 2119 and OMG specification guidelines, every MUST/SHALL requirement must be objectively testable by a third party.

**Untestable normative requirements identified:**

| Req | Requirement text | Why untestable |
|-----|-----------------|---------------|
| R129 | Domain Steward MUST resolve or escalate within 48 hours | Human actor; no machine-verifiable evidence of compliance |
| R127 | Global Brain Steward MUST designate replacement within 7 days | Human actor; no machine-verifiable evidence |
| R146 | SOUL.md MUST NOT exceed 1500 tokens (as measured by the agent's underlying tokenizer) | Tokenizer varies by implementation; no portable measurement |
| R69 | MUST include representative cross-section when truncated | "Representative" is undefined; no objective test criterion |
| R155 | MUST commit to `_governance/health-log.md` or equivalent | "Equivalent" undefined; no portable test for alternate locations |
| R47 | Authentication mechanism MUST be declared in manifest | `oba-manifest.md` format is not specified; a test cannot parse it |

**6 untestable MUST requirements.**

Per OMG specification process rules, a MUST requirement that cannot be independently verified is not a valid normative requirement and must be either converted to informative text or strengthened with a machine-verifiable proxy.

**Verdict:** ✗ Does not satisfy testability requirements for MUST statements.

---

## Criterion 4 — No Contradictory Requirements

Standards bodies require internal consistency verification. Requirements that directly contradict each other cannot coexist in a normative specification.

**Contradictions found:**

| Pair | Contradiction |
|------|--------------|
| R18 vs R121-122 | Evidence immutability vs Erasure Protocol |
| R81 vs R97 | Eventual consistency vs write-gate conflict detection |
| R52 (as written) vs intent | Grammatically inverted MUST |

**3 direct normative contradictions.**

**Verdict:** ✗ Does not satisfy internal consistency requirements.

---

## Criterion 5 — Conformance Classes

OMG requires a structured conformance model. OASIS requires defined conformance levels. Both require that an implementation can be tested and certified.

OBA-005 defines:
- "OBA-conformant" — satisfies all MUST requirements
- "OBA-fully-conformant" — satisfies all MUST and SHOULD requirements

OBA-005 does NOT define:
- Tiered conformance classes (Core, Governance, Intelligence, etc. referenced but undefined)
- A test corpus
- Certification procedure
- Who administers certification
- What constitutes a passing run
- Whether self-declaration is acceptable

The absence of a conformance test suite means "OBA-conformant" is unverifiable. For any standards body, unverifiable conformance claims invalidate the standard's value.

**Verdict:** ✗ Does not satisfy conformance class requirements for standards body submission.

---

## Criterion 6 — Abstract Syntax Completeness (OMG-specific)

OMG specifications require a formally specified abstract syntax — typically expressed in a metamodel language (e.g., MOF, OCL, or formal EBNF).

OBA-005 defines schemas in prose tables and YAML examples. This is appropriate for readability but not for formal abstract syntax specification. Specifically:

- The QueryFilter grammar is specified in EBNF-like notation (Appendix B) — this is good and satisfies OMG's syntactic specification requirement for this one element
- The Universal KO Schema is specified in a YAML example (Appendix A) — this is not a formal abstract syntax; it is an example. An OMG metamodel requires formal class definitions with cardinality constraints, inheritance relationships, and OCL constraints.
- The KSPort is specified in code-block notation that resembles a programming language API but is not a formal IDL (CORBA IDL, OpenAPI, or gRPC .proto)

**Verdict:** △ Partially satisfies OMG abstract syntax requirements (QueryFilter is good; everything else is informal).

---

## Criterion 7 — Intellectual Property Policy

OASIS, Open Group, and ISO all require a defined IPR (Intellectual Property Rights) policy for contributions to the specification.

OBA-005 has no IPR policy. No copyright notice, no patent license (FRAND or royalty-free), no contributor license agreement (CLA) reference. Without an IPR policy, organizations evaluating OBA adoption face legal risk: if a patent is asserted over an OBA-required implementation technique, there is no FRAND commitment to protect implementors.

**Verdict:** ✗ Does not satisfy IPR requirements.

---

## Criterion 8 — Normative vs. Informative Distinction

All four standards bodies require clear delineation between normative content (what implementations MUST do) and informative content (background, examples, guidance).

OBA-005 makes this distinction in its abstract ("prior design documents are informative references only") and through the [Rn] numbering. However:

- The narrative prose surrounding requirements contains guidance that could be read as normative but isn't numbered: e.g., §7.2 "Consult the Domain Glossary" appears in prose before R86 which makes it normative — but a reader who only looks at the prose tables may miss the normative requirement
- Section descriptions (§2.1 Organizational, §2.2 Operational, etc.) are not labeled as normative or informative
- The "Note" mechanism is not used; guidance is embedded in normative prose sections

**Verdict:** △ Partially satisfies normative/informative distinction requirements.

---

## Criterion 9 — Referenced Standards Completeness

OBA-005 normative references: RFC 2119, ISO 8601, IEEE 754, SHA-256.

Missing normative references that are implicitly required:
- A formal encoding of GDPR Article 17 obligation (Right to Erasure) is referenced but GDPR is not listed as a normative reference
- The "at-least-once delivery semantics" in R66 references a distributed systems delivery guarantee that should cite a specific standard or protocol (e.g., AMQP, MQTT) rather than using the term informally
- `Observable<T>` in §6.7 is a reactive programming type; no normative reference to the ReactiveX standard or equivalent is provided

**Verdict:** △ Partially satisfies normative references requirements.

---

## Criterion 10 — Migration Path for Prior Versions

OMG, OASIS, and ISO require that a standard's publication include a migration guide for implementations of prior versions.

OBA-005 supersedes Phase 3 but provides no migration guide. See IOR-004 (OBA-006-C) for the specific breaking changes. This is a blocking gap for standards body submission.

**Verdict:** ✗ Not satisfied.

---

## Summary Assessment Table

| Criterion | ISO/JTC1 | OMG | OASIS | Open Group |
|-----------|----------|-----|-------|-----------|
| 1. Document structure | △ | △ | △ | △ |
| 2. Terminology completeness | ✗ | ✗ | ✗ | ✗ |
| 3. Requirements testability | ✗ | ✗ | ✗ | ✗ |
| 4. Internal consistency | ✗ | ✗ | ✗ | ✗ |
| 5. Conformance classes | ✗ | ✗ | ✗ | ✗ |
| 6. Abstract syntax | N/A | △ | N/A | △ |
| 7. IPR policy | ✗ | ✗ | ✗ | ✗ |
| 8. Normative/informative | △ | △ | △ | △ |
| 9. Normative references | △ | △ | △ | △ |
| 10. Migration guide | ✗ | ✗ | ✗ | ✗ |

✓ = 0 / △ = 4 / ✗ = 6 per body

---

## Comparative Positioning

**Against mature standards:**

| Standard | Scope comparable to OBA | Relevant OBA gaps |
|----------|-------------------------|-------------------|
| OMG UML 2.5 | Metamodel specification | OBA needs formal abstract syntax (OCL constraints) |
| OASIS OData 4.0 | Protocol + data model specification | OBA needs HTTP binding, wire format |
| Dublin Core Metadata | Vocabulary specification | OBA needs formal namespace and term registry |
| W3C RDF 1.1 | Knowledge representation | OBA could adopt W3C namespace conventions |
| IEEE POSIX | Interface specification | OBA KSPort needs formal IDL |
| IETF JWT (RFC 7519) | Token format specification | OBA AuthContext needs token format spec |

OBA most closely resembles a combination of OMG's domain-specific metamodel standards and IETF protocol specifications. The philosophical rigor of Phase 2 is at the level of mature standards. The technical specification of OBA-005 is at the level of a well-written internal architecture document — not yet a public standard.

---

## What Would Make OBA Ready for Open Standard Submission

Required (blocking):
1. Define all 16 undefined types in Terms and Definitions
2. Resolve 3 normative contradictions (R18 vs R121; R81 vs R97; R52 wording)
3. Convert or strengthen 6 untestable MUST requirements
4. Define conformance classes explicitly with requirement sets
5. Publish an IPR policy (royalty-free recommended)
6. Add a migration guide for Phase 3 implementations

Strongly recommended (not blocking but expected by all four bodies):
7. Add a formal HTTP/JSON binding for KSPort
8. Add OCL or EBNF-style formal constraints for the schema
9. Separate normative/informative sections with explicit labels
10. Add a conformance test suite (even a minimal one)

---

*OBA-006-D — Standards Readiness Assessment  
Version 1.0 — Status: Draft*
