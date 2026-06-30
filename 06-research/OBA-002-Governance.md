# OBA-002 — Standards Committee & Governance

**Document type:** Governance Specification  
**Status:** Ratified  
**Version:** 1.0  
**Applies to:** OBA Framework — all versions  
**Purpose:** Define how OBA evolves. The architecture changes; the process by which it changes does not — except by following this process itself.

---

## Preamble

OBA is an open architectural framework. No single organization owns it. No individual contributor is indispensable to it. Its governance model must survive the departure of any contributor, the obsolescence of any technology, and the passage of any reasonable amount of time.

This document defines three things: who governs OBA, how changes are proposed and ratified, and how OBA's evolution is managed across time. It is deliberately modeled on the governance practices of long-lived technical standards — Kubernetes, Rust, Python, TOGAF — adapted for an architectural framework rather than a programming language or platform.

The goal is not perfect governance. The goal is predictable, auditable, contestable governance that any implementor can trust.

---

## Part 1 — The OBA Standards Committee

### 1.1 Purpose

The OBA Standards Committee (OSC) is the governing body for the OBA framework specification. It holds release authority, approves RFC proposals, resolves architectural disputes, and is responsible for the long-term coherence of the framework.

The OSC does not own implementations. Organizations implement OBA independently. The OSC governs only the specification.

### 1.2 Structure

The OSC has three tiers:

```
┌──────────────────────────────────────────────────┐
│  TECHNICAL STEERING COMMITTEE (TSC)              │
│  5–7 members — strategic authority               │
├──────────────────────────────────────────────────┤
│  WORKING GROUPS (WGs)                            │
│  Domain-specific — specification work            │
├──────────────────────────────────────────────────┤
│  COMMUNITY CONTRIBUTORS                          │
│  Anyone — RFC authorship, discussion, review     │
└──────────────────────────────────────────────────┘
```

---

### 1.3 Technical Steering Committee (TSC)

#### Composition

- **Minimum:** 5 members. **Maximum:** 7 members.
- Odd numbers are required to prevent tie votes. 5 or 7 only.
- **Diversity constraint (v1.1+):** No single organization may hold more than 2 TSC seats simultaneously.
- **Founding TSC:** 5 members appointed by the framework authors at initial ratification. Staggered initial terms (see §1.3.4).

#### Roles

| Role | Holder | Responsibilities |
|------|--------|-----------------|
| **Chair** | Elected by TSC | Convenes meetings, runs votes, represents OSC externally, breaks procedural ties |
| **Specification Editor** | Appointed by Chair | Maintains the canonical specification document, applies ratified RFC changes, ensures internal consistency |
| **Release Manager** | Appointed by Chair | Manages release branches, version tagging, conformance test coordination |
| **WG Liaison** | One per WG, selected by that WG | Communicates WG status to TSC; brings WG recommendations forward |
| **Member** | Any TSC seat holder | Participates in RFC review and TSC votes |

One person may hold at most one named role in addition to Member. The Chair may not simultaneously be the Specification Editor or Release Manager.

#### Responsibilities

The TSC collectively is responsible for:

1. Ratifying or rejecting RFCs that have passed WG review
2. Approving release versions and their change content
3. Resolving conflicts between Working Groups
4. Maintaining the conformance test suite standards
5. Appointing and dissolving Working Groups
6. Maintaining this governance document
7. Publishing an annual transparency report (open questions addressed, RFCs processed, versions released)

#### Terms and Elections

- **Term length:** 2 years
- **Term limit:** No more than 2 consecutive terms. After 2 consecutive terms, a minimum 1-term (2-year) gap before re-election.
- **Staggered terms:** At any time, no more than 3 seats expire simultaneously. The founding TSC is initialized with terms of 1, 1, 2, 2, 2 years to establish staggering.
- **Election process:**
  1. Nomination period: 3 weeks. Any contributor may self-nominate or nominate another with written consent.
  2. Candidate statements: 1 week for candidates to publish a 500-word statement.
  3. Community vote: 2-week voting window. Eligible voters: anyone who has submitted, reviewed, or commented on an RFC in the preceding 12 months.
  4. Top vote-getter(s) fill available seats.
  5. In the event of a tie, the existing TSC votes to break it.
- **Seat vacancy:** If a TSC seat becomes vacant mid-term, the TSC appoints an interim member to serve until the next scheduled election cycle.

#### Removal

A TSC member may be removed by:
1. **Voluntary resignation** — written notice to the TSC Chair; seat becomes vacant
2. **Inactivity** — absence from 3 consecutive TSC votes without documented excuse triggers a removal vote (simple majority of remaining members)
3. **Conduct** — a supermajority vote (⅔ of remaining members) for violation of the Code of Conduct or governance rules. The affected member does not vote on their own removal.

#### Decision-Making

The TSC uses the following voting thresholds:

| Change type | Required threshold | Minimum participation |
|-------------|-------------------|-----------------------|
| Patch (clarification/example) | WG Lead approval — no TSC vote | N/A |
| Minor (additive specification change) | Simple majority (≥ 50% + 1) | ≥ 4 members |
| Major (core schema/model change) | Supermajority (≥ ⅔) | All members |
| Breaking change (removes/renames existing) | Supermajority + 30-day public comment | All members |
| Core Principle change | Unanimous | All members |
| Governance document change | Supermajority | All members |

**Lazy consensus:** For Patch changes, silence after a 5-business-day comment window is treated as approval. Any TSC member may request an explicit vote.

**Veto:** Any TSC member may block a vote with a written veto. The veto must state specific, technical grounds. A veto may be overridden by a supermajority of the remaining members within 14 days. A veto that is not overridden within 14 days stands and the RFC returns to REVIEW status.

**Quorum:** No binding vote is valid without ≥ 4 members participating.

---

### 1.4 Working Groups

Working Groups (WGs) are the primary sites of specification work. Each WG owns one or more areas of the OBA specification.

#### Permanent Working Groups

| Working Group | Specification areas owned |
|---------------|--------------------------|
| **WG-Core** | Knowledge Model, Core Ontology, Knowledge Lifecycle, Source of Truth, First Principles, Versioning |
| **WG-Governance** | Write Gate, Authority Registry, Domain Stewardship, Security Model, Audit Model |
| **WG-Intelligence** | Intelligence Layer, Inference Engine, Search, RAG, Agent Model, Capability Registry |
| **WG-Extensions** | Extension Framework, Industry Overlays, Compliance Plugins, Integration Adapters |
| **WG-Conformance** | Conformance Test Suite, Certification Process, Reference Implementations |
| **WG-Operations** | Operational Layer, Health Metrics, Event Model, Lifecycle Automation |

#### WG Membership and Leadership

- Any contributor may join a WG by participating in two or more of its sessions.
- Each WG has a **WG Lead** elected by WG members annually by simple majority.
- WG Leads serve as TSC liaisons for their WG.
- A minimum of 3 active members is required for a WG to remain active.
- The TSC may dissolve a WG that has fewer than 3 active members for 3+ months, merging its scope into an adjacent WG.

#### WG Responsibilities

1. Review RFCs assigned to their area of the specification
2. Produce WG recommendations (ACCEPT / REJECT / REVISE) with written rationale
3. Maintain the relevant specification sections in collaboration with the Specification Editor
4. Identify gaps and open questions within their area
5. Produce and maintain conformance tests for their specification area (in collaboration with WG-Conformance)
6. Report status to the TSC at each quarterly meeting

#### Ad-hoc Working Groups

The TSC may create a time-bounded ad-hoc WG for a specific problem (e.g., "WG-Federation" to design the Knowledge Federation Model). Ad-hoc WGs have a defined mandate, a defined end date, and produce a specific deliverable. They dissolve on completion.

---

### 1.5 Industry Advisory Board

The Industry Advisory Board (IAB) is a non-voting advisory body that provides industry-specific input to the TSC and Working Groups.

- **Composition:** One representative per industry vertical with an active OBA extension (Healthcare, Financial Services, Government, etc.)
- **Appointment:** IAB members are nominated by organizations that have deployed OBA and approved by TSC simple majority
- **Role:** Review RFCs that affect their industry; flag industry-specific compliance implications; advocate for industry needs without controlling specification decisions
- **Non-voting:** IAB members participate in RFC Discussion periods and may submit written positions, but do not hold votes

---

### 1.6 Code of Conduct

All OBA governance participants are bound by a Code of Conduct. Key provisions:

- Technical disagreements are argued on merits; personal attacks are prohibited
- Decisions are made transparently and publicly recorded
- No participant may use their governance role to advantage their organization's commercial interests over the framework's long-term health
- Violations are reported to the TSC; the TSC investigates and determines remedy
- The TSC Chair is recused from investigations involving themselves; in that case, the longest-tenured remaining TSC member presides

---

## Part 2 — The RFC Process

### 2.1 What Requires an RFC

An RFC is required for any change to the OBA specification that:
- Modifies the Knowledge Object schema (any field, type, or required status)
- Adds or removes entity or relationship types from the core ontology
- Changes the Knowledge Store Port interface
- Modifies the Write Gate protocol steps
- Changes the Agent specification format
- Adds or removes core capabilities
- Modifies the Knowledge Event model
- Changes the versioning, conformance, or governance model
- Adds or removes layers from the architecture

**Does not require an RFC:**
- Fixing typos or grammatical errors (PR directly to the Specification Editor)
- Adding or improving examples within existing sections (PR with WG Lead approval)
- Updating the Reference Implementation to match an already-ratified spec change (PR with Release Manager approval)
- Adding a new industry extension that does not modify OBA Core (Extension registration process, not RFC)

---

### 2.2 RFC Numbering

RFCs use a categorized numbering scheme that makes the subject visible from the identifier:

| Range | Category |
|-------|---------|
| RFC-000x | Meta (governance, process, versioning) |
| RFC-01xx | Core Knowledge Model and Ontology |
| RFC-02xx | Storage Layer |
| RFC-03xx | Governance Layer (Write Gate, Authority, Stewardship) |
| RFC-04xx | Agent Layer |
| RFC-05xx | Intelligence Layer |
| RFC-06xx | Extension Framework |
| RFC-07xx | Operational Layer (Events, Health, Lifecycle) |
| RFC-08xx | Conformance and Certification |
| RFC-09xx | Knowledge Federation |
| RFC-10xx | (Reserved for future categories) |

Numbers within a category are assigned sequentially by the Specification Editor when an RFC enters the DRAFT stage.

---

### 2.3 RFC Lifecycle

```
                    ┌─────────────────────────────────────────────┐
                    │                                             │
          ┌─────────▼──────┐                            ┌────────▼────────┐
  Author  │                │                            │                 │
 ──────►  │    DRAFT       │                            │   ARCHIVED      │
          │                │                            │  (12mo inact.)  │
          └────────┬───────┘                            └─────────────────┘
                   │ author declares ready
                   ▼
          ┌────────────────┐
          │                │                            ┌─────────────────┐
          │   DISCUSSION   ├──── no progress 12mo ─────►    ARCHIVED      │
          │                │                            └─────────────────┘
          └────────┬───────┘
                   │ WG Lead closes discussion
                   ▼
          ┌────────────────┐
          │                │          ┌─────────────────────┐
          │    REVIEW      ├──────────►     REJECTED         │
          │                │  TSC vote└─────────────────────┘
          └────────┬───────┘
                   │ TSC ACCEPTED vote
                   ▼
          ┌────────────────┐
          │                │
          │    ACCEPTED    │
          │                │
          └────────┬───────┘
                   │ ref. impl. + conformance tests pass
                   ▼
          ┌────────────────┐
          │                │          ┌─────────────────────┐
          │  IMPLEMENTED   ├──────────►     SUPERSEDED       │
          │                │ newer RFC└─────────────────────┘
          └────────────────┘
                   │ newer major RFC supersedes this area
                   ▼
          ┌────────────────┐
          │                │
          │   DEPRECATED   │
          │                │
          └────────────────┘
```

---

### 2.4 Stage Definitions

#### DRAFT

**Entry criteria:**
- Author creates an RFC file using the RFC template (RFC-0000-template.md)
- All required sections in the template are completed (open questions and decision sections may be incomplete)
- RFC is submitted as a PR to the OBA repository
- Specification Editor assigns RFC number

**Exit criteria:**
- Author declares the RFC ready for community discussion
- All required template sections are substantively complete
- The RFC clearly states its scope (which specification section it modifies)

**Required reviewers:** None (author only; community may comment informally)

**Approval:** Author declaration (RFC status changed to DISCUSSION)

**Time limit:** None. RFCs may remain in DRAFT indefinitely. After 12 months of no activity, the WG Lead may archive.

---

#### DISCUSSION

**Entry criteria:**
- RFC in DRAFT with author declaration of readiness
- RFC is posted to the OBA discussion forum for community visibility
- Relevant WG is notified

**Exit criteria:**
- Minimum discussion period has elapsed (see below)
- All major objections have been either resolved or formally documented as unresolved
- WG Lead closes the discussion period with a written summary

**Discussion period minimums:**
- Patch RFC: 5 business days
- Minor RFC: 2 calendar weeks
- Major RFC: 4 calendar weeks
- Breaking or Core RFC: 8 calendar weeks

**Required reviewers:** All WG members in the relevant WG; IAB members for industry-specific RFCs

**Approval:** WG Lead closes the period with a DISCUSSION-COMPLETE declaration

**Time limit:** 12 months. If a DISCUSSION period is open for 12 months without progress to exit criteria, the WG Lead archives the RFC. Archived RFCs may be revived by any contributor.

---

#### REVIEW

**Entry criteria:**
- DISCUSSION period closed with WG Lead DISCUSSION-COMPLETE declaration
- WG Lead assigns an RFC Shepherd (a TSC or WG member who is not the RFC author)
- Shepherd may not have a declared conflict of interest with the RFC

**Exit criteria:**
- Shepherd produces a written REVIEW recommendation: ACCEPT, REJECT, or REVISE-AND-REOPEN
- Minimum 3 reviewers have documented their position (WG members or TSC members)
- Shepherd submits recommendation to TSC

**Required reviewers:** RFC Shepherd + at least 2 additional WG members. For Major and Breaking RFCs: Shepherd + at least 3 additional reviewers including at least 1 TSC member.

**Approval:** Shepherd recommendation submitted; TSC vote scheduled

**Time limit:** 4 weeks for Shepherd to produce recommendation after assignment. If no recommendation in 4 weeks, TSC Chair assigns a new Shepherd.

---

#### ACCEPTED

**Entry criteria:**
- TSC vote passes at the required threshold (see §1.3.4)
- Written vote record published with each member's vote and any dissenting notes

**Exit criteria:**
- Reference Implementation updated to reflect the RFC
- Conformance tests written and passing for the new behavior
- Specification document updated by the Specification Editor

**Required reviewers:** TSC (full quorum required for Major and Breaking)

**Approval:** TSC vote at required threshold

**Time limit:** None. ACCEPTED RFCs wait in queue for their target release version. Release Manager assigns to a specific version milestone.

---

#### IMPLEMENTED

**Entry criteria:**
- Reference Implementation updated and passing existing conformance tests
- New conformance tests written for this RFC's behavior and passing
- Specification Editor has applied the RFC change to the specification document
- Release Manager has assigned RFC to a release version

**Exit criteria:** This is a terminal state unless superseded. RFC is locked — no further changes to this RFC. Amendments require a new RFC.

**Required approval:** Release Manager + one TSC member

---

#### DEPRECATED

**Entry criteria:**
- A newer RFC has been accepted that supersedes the behavior defined in this RFC
- The superseding RFC references this RFC number

**Process:**
- DEPRECATED status is maintained for the duration of the deprecation window defined in the versioning policy
- After the deprecation window closes, the RFC transitions to SUPERSEDED

**Time limit:** Deprecation window per §4.4

---

#### REJECTED

**Entry criteria:** TSC vote fails to reach required threshold

**Required:** Written rejection rationale documenting the specific technical grounds for rejection

**Notes:** Rejection is not permanent. An author may address the rejection rationale and resubmit as a new RFC number. The new RFC should reference the rejected RFC and explain how the concerns are addressed.

---

#### SUPERSEDED

**Entry criteria:**
- A newer RFC has been IMPLEMENTED that replaces the behavior defined in this RFC, AND the deprecation window has closed

**Notes:** Terminal state. The RFC remains readable as historical record. The SUPERSEDED RFC's specification section points to the superseding RFC.

---

#### ARCHIVED

**Entry criteria:**
- RFC in DRAFT or DISCUSSION for ≥ 12 months with no author activity

**Process:**
- WG Lead sends a 2-week notice to the author
- If no response, WG Lead changes status to ARCHIVED
- Any contributor may revive an ARCHIVED RFC by adopting it and returning it to DRAFT

---

### 2.5 RFC Shepherd Responsibilities

The RFC Shepherd is the single most important role in the RFC process. The Shepherd:

1. Reads the RFC completely before accepting the assignment
2. Identifies whether the RFC is in the right WG category; if not, routes it
3. Identifies and invites relevant reviewers beyond the WG (IAB, other WG Leads if cross-cutting)
4. Facilitates the review process — ensures reviewers respond, synthesizes feedback for the author
5. Works with the author if REVISE is needed — the Shepherd's job is to help the RFC become acceptable, not just to judge it
6. Produces the written REVIEW recommendation with: (a) summary of the RFC's purpose, (b) summary of major concerns raised, (c) summary of how concerns were addressed or why they were accepted despite concerns, (d) clear recommendation
7. Presents the recommendation to the TSC

A Shepherd who cannot complete their assignment within 4 weeks must notify the WG Lead so a replacement can be assigned.

---

### 2.6 Conflict of Interest

A participant has a declared conflict of interest when:
- They are employed by an organization with a direct commercial interest in the RFC outcome
- They have authored the RFC (they may not serve as Shepherd on their own RFC)
- They have a personal relationship with the RFC author that could impair objective review

Conflicts of interest must be declared in writing before participating in REVIEW or voting on an RFC. Declared conflicts do not disqualify participation — they are disclosed for transparency. A TSC member with a declared conflict may not cast a deciding vote on that RFC (i.e., if their vote would be the deciding margin, they must abstain).

---

## Part 3 — (See RFC-0000-template.md)

The RFC template is maintained as a separate file: `RFC-0000-template.md`. This separation allows the template to evolve independently of the governance document.

---

## Part 4 — OBA Versioning Strategy

### 4.1 Version Format

OBA uses semantic versioning: `MAJOR.MINOR.PATCH`

- `MAJOR` — breaking changes
- `MINOR` — backward-compatible additions
- `PATCH` — backward-compatible clarifications and fixes

All released OBA versions are identified by this scheme. Pre-release versions carry a suffix: `1.1.0-rc.1`, `2.0.0-beta.2`.

Every Knowledge Object carries an `oba_version` field that records which schema version it was created under. This field is immutable after creation.

### 4.2 MAJOR Version

**What triggers a MAJOR bump:**

- Removing a required field from any Knowledge Object schema
- Removing or renaming a core entity type
- Removing or renaming a core relationship type
- Removing a Knowledge Store Port operation
- Removing a required step from the Write Gate
- Changing the `ko_id` format in a way that makes existing IDs invalid
- Any change that makes a conformant v(N-1) Knowledge Object non-valid under v(N)

**Process:**
1. RFC must be categorized as MAJOR (author declares; Shepherd verifies)
2. 8-week community comment period
3. TSC supermajority vote
4. If accepted: migration guide is a mandatory RFC deliverable
5. Minimum 24-month notice between ACCEPTED vote and the MAJOR version's GA release
6. Previous MAJOR version enters Long-Term Support on the day the new MAJOR is released

**Backward compatibility guarantee:** A MAJOR release MUST ship with a migration tool or migration guide that enables implementors to migrate conformant v(N-1) KOs to v(N) without data loss.

### 4.3 MINOR Version

**What triggers a MINOR bump:**

- Adding a new optional field to any Knowledge Object schema
- Adding a new entity type to the core ontology
- Adding a new relationship type to the core vocabulary
- Adding a new operation to the Knowledge Store Port
- Adding a new Knowledge Event
- Adding a new capability to the Capability Registry
- Adding a new storage level definition
- Formalizing a previously informal or implied behavior

**Process:**
1. RFC must be categorized as MINOR
2. Standard discussion period (2 weeks)
3. TSC simple majority vote
4. No migration required for existing KOs (new optional fields have defaults)
5. Implementing organizations have 12 months to adopt MINOR changes before their conformance declaration may be marked as version-lagged

**Backward compatibility guarantee:** A MINOR release MUST NOT invalidate any KO that was valid under the immediately preceding version.

### 4.4 PATCH Version

**What triggers a PATCH bump:**

- Correcting a specification error or ambiguity that does not change the intended behavior
- Adding examples to existing sections
- Fixing cross-references or broken links
- Clarifying language that was ambiguous but meant one thing
- Updating the reference implementation to match an already-ratified behavior

**Process:**
1. PR directly to the specification, approved by the relevant WG Lead
2. No TSC vote required unless the WG Lead believes the change has broader implications
3. Released on a rolling basis (no fixed release window)

### 4.5 Long-Term Support (LTS)

- Every MAJOR release is an LTS release.
- LTS releases are maintained for a minimum of **3 years** after the next MAJOR release.
- During the LTS window:
  - Security-relevant clarifications and critical specification fixes are backported as PATCH versions
  - No new MINOR features are added
  - Conformance tests continue to be maintained
- After the LTS window, the version enters **End of Life (EoL)**:
  - No further changes
  - Conformance tests archived but not maintained
  - New conformance certifications against EoL versions are not issued

**Current LTS schedule:**

| Version | GA Date | LTS Until |
|---------|---------|-----------|
| 1.0 | 2026-06-25 | 3 years after v2.0 GA |

### 4.6 Deprecation Window

Features deprecated in a MINOR version are removed in the next MAJOR version. The minimum deprecation window is:

- From deprecation announcement to MAJOR release: minimum 24 months
- From MAJOR release to EoL of the previous MAJOR: minimum 36 months

This means an implementor who adopts a feature at its introduction has at least 24 months of notice before it's removed, and at least 36 months before the version they implemented is unsupported.

### 4.7 Pre-release Versions

- `alpha` — internal working draft; may change without notice; not for production use
- `beta` — feature-complete, seeking feedback; may have minor breaking changes; suitable for testing
- `rc` (release candidate) — feature-frozen; only critical bug fixes; suitable for pre-production validation
- `GA` (general availability) — stable; full versioning commitments apply

---

## Part 5 — Conformance Model

### 5.1 Purpose

Conformance allows an OBA implementation to make a verifiable, specific claim about which parts of the OBA specification it correctly implements. "OBA-conformant" without qualification is not a valid claim — the specific level and version must be stated.

### 5.2 Conformance Levels

#### Level 0 — Experimental

**Claim:** "This implementation explores OBA concepts but makes no conformance guarantees."

**Requirement:** Must declare `conformance_level: experimental` and list all deviations from the specification.

**Use:** Early-stage implementations, proof-of-concept Brains, student projects.

**Conformance tests:** None required; self-declared.

---

#### Level 1 — Core Conformant

**Claim:** "This implementation correctly implements OBA Core v{VERSION} at Storage Level 1."

**Requirements:**
- All Knowledge Object types implemented (Entity, Claim, Relationship, Evidence, Inference)
- Universal KO schema fields all present and correctly typed
- Write Gate all 7 steps implemented
- 5-state lifecycle with correct transition authorities
- Core entity type tree implemented (all 5 categories)
- Core relationship vocabulary (all 16 types) recognized
- Source of Truth model enforced (one active claim per entity+predicate+domain+period)
- Security classification read gate implemented
- Level 1 storage adapter (Git + Markdown) with canonical folder structure

**Conformance tests:** WG-Conformance maintains the Core test suite. Tests are versioned with the specification.

**Self-certification:** Organizations self-certify by running the conformance test suite and publishing their results. No third-party audit required at Level 1.

---

#### Level 2 — Governance Conformant

**Claim:** "This implementation correctly implements OBA Core v{VERSION} at Level 1, plus the full Governance specification."

**Requirements:** All Level 1 requirements, plus:
- Authority Registry specification implemented
- Domain Stewardship hierarchy enforced
- All 8 core health metrics computed and exposed
- Event Model: all 10 core events emitted with correct payloads
- Agent Lifecycle: all 5 states with correct transitions
- SOUL.md governance constraints enforced
- Agent Specification schema validated on agent registration

**Conformance tests:** Governance test suite (WG-Conformance + WG-Governance).

---

#### Level 3 — Intelligence Conformant

**Claim:** "This implementation correctly implements OBA Governance Conformant at Level 2, plus the Intelligence specification."

**Requirements:** All Level 2 requirements, plus:
- Hybrid search (Level 2 storage adapter: keyword + vector)
- Confidence-aware retrieval scoring
- Inference Engine with circular reasoning detection
- Inference validity constraints enforced (premises must be ACTIVE; depth ≤ 5)
- Confidence propagation rules for inference chains
- All 5 extended health metrics computed

**Conformance tests:** Intelligence test suite (WG-Conformance + WG-Intelligence).

---

#### Level 4 — Enterprise Conformant

**Claim:** "This implementation correctly implements OBA Intelligence Conformant at Level 3, plus federation and full operational specification."

**Requirements:** All Level 3 requirements, plus:
- Knowledge Federation: federated entity identity and cross-Brain read permissions
- Level 3 storage adapter: typed relationship traversal
- Temporal query model: `history_at` and `query_at` operations
- Event subscription model implemented
- Lifecycle automation: TTLExceeded → ReviewRequest; ownership orphan → notification
- Dispute Resolution Protocol implemented

**Conformance tests:** Enterprise test suite (WG-Conformance + all WGs).

---

#### Level 5 — Extension Conformant

**Claim:** "This implementation correctly implements the {EXTENSION-NAME} extension for OBA v{VERSION}."

This is orthogonal to Levels 1–4. An implementation can be Level 2 Governance Conformant AND Healthcare Extension Conformant. Extension conformance is always declared alongside a core conformance level.

**Requirements:** The extension's own specification defines its conformance requirements. Each official OBA extension has a companion conformance test suite maintained by the relevant industry WG or IAB representative.

---

### 5.3 Conformance Declaration Format

Every conforming implementation MUST publish a conformance declaration:

```yaml
oba_conformance:
  spec_version: "1.0"
  conformance_level: "core"       # core | governance | intelligence | enterprise
  storage_level: 1                # 1 | 2 | 3 | 4
  extensions_active: []           # ["healthcare-v1", "gdpr-v2018"] or []
  deviations: []                  # List of known deviations with rationale
  test_suite_version: "1.0.0"
  last_verified: "2026-06-25"
  verified_by: "self"             # self | third-party | oba-certified-auditor
  result_url: ""                  # URL to published test results
```

Conformance declarations are versioned. When the spec version or test suite version changes, the declaration must be re-run and re-published.

### 5.4 Reference Implementation

The OBA Reference Implementation is maintained by the OSC (specifically the Release Manager and WG-Conformance). It:

- Always implements the latest released version of OBA
- Achieves Level 1 Core Conformance as its minimum
- Serves as the canonical example against which ambiguous specification questions are resolved
- Is publicly available under an open license
- Is the implementation against which the conformance test suite is validated

**Policy:** If the Reference Implementation and the specification disagree, the specification is authoritative (the Reference Implementation has a bug). If the specification is ambiguous, the Reference Implementation's behavior is the reference point until the ambiguity is resolved via RFC.

### 5.5 Certified Auditor Program (v2.0+)

Organizations seeking Enterprise Conformance (Level 4) or Extension Conformance for regulated industries may request third-party audit by an OSC-certified auditor. The Certified Auditor program is defined in a future RFC and planned for v2.0.

---

## Part 6 — Reference Architecture vs. Implementation

OBA distinguishes seven separable artifacts. These are different things, governed differently, and must not be confused.

### 6.1 The Seven Artifacts

---

#### A1 — The Specification

**What it is:** The normative document that defines OBA. Contains all normative statements marked with RFC 2119 language (MUST, SHOULD, MAY, MUST NOT, SHOULD NOT).

**What it is not:** Code, tooling, examples, tutorials.

**Governed by:** TSC via RFC process. Only changes that pass an RFC become part of the Specification.

**Location:** `/specification/` in the OBA repository. The Specification Editor is the sole committer; all changes go through RFC → Specification Editor → commit.

**Format:** Markdown documents, one per major section. A machine-readable schema file accompanies the textual specification.

**Versioned as:** MAJOR.MINOR.PATCH

---

#### A2 — The Reference Implementation

**What it is:** A single, maintained implementation of the OBA specification that proves the specification is implementable and serves as the canonical reference for ambiguous cases.

**What it is not:** The production implementation organizations are expected to use. It is an existence proof and reference point.

**Governed by:** Release Manager, with WG-Conformance oversight.

**Location:** `/reference-implementation/` in the OBA repository.

**Language:** The reference implementation language is chosen for readability and accessibility, not performance. Python is the current choice for the Level 1 (Git + Markdown) reference.

**Relationship to Specification:** The Reference Implementation always implements the latest released Specification version. It is updated after each release, not before.

---

#### A3 — The Conformance Test Suite

**What it is:** A versioned set of automated tests that verify whether an implementation correctly implements a given conformance level.

**What it is not:** A performance test suite, a load test suite, or a user acceptance test suite.

**Governed by:** WG-Conformance. Each WG produces the tests for their specification area; WG-Conformance integrates and releases.

**Location:** `/conformance/` in the OBA repository.

**Versioned as:** MAJOR.MINOR.PATCH (versioned independently from the Specification; a conformance test suite update that adds tests without changing pass/fail criteria is a MINOR version)

**Policy:** An RFC is not IMPLEMENTED until the conformance tests for its behavior are written, reviewed, and passing against the Reference Implementation.

---

#### A4 — SDK and Libraries

**What they are:** Language-specific libraries that implement the Knowledge Store Port and related interfaces for common programming languages. SDKs reduce the implementation burden for organizations adopting OBA.

**What they are not:** Normative. An SDK is a convenience layer, not the source of truth. The Specification is always authoritative over the SDK.

**Governed by:** SDK maintainers (may be OSC-managed or community-managed). SDKs must declare which Specification version they implement and which conformance level they target.

**Naming convention:** `oba-sdk-{language}-{version}` (e.g., `oba-sdk-python-1.0`, `oba-sdk-go-1.1`)

**Relationship to Reference Implementation:** The Reference Implementation is not an SDK. The SDK is built by consuming the Reference Implementation's behavior, not by forking it.

---

#### A5 — Templates

**What they are:** Starter files for common OBA governance artifacts: Brain folder structure, SOUL.md template, Authority Registry template, Health Log template, RFC template, Domain Steward onboarding checklist.

**What they are not:** Normative. Templates are guidance documents. Organizations may adapt them.

**Governed by:** WG-Operations and WG-Governance. Templates are updated when the Specification changes the format of the relevant artifacts.

**Location:** `/templates/` in the OBA repository.

---

#### A6 — Tooling

**What it is:** Standalone tools that help organizations work with OBA Brains: a Brain linter (validates schema compliance), a health metrics calculator, a freshness scanner, a relationship visualizer, a Write Gate validator.

**What it is not:** Part of the OBA specification. Tooling is built on the specification; it does not define it.

**Governed by:** Community-maintained, with OSC oversight to ensure tools accurately reflect the Specification.

**Policy:** Tools that claim to validate OBA conformance MUST use the official Conformance Test Suite, not a custom validator. Custom validators may supplement but not substitute the official tests.

---

#### A7 — Certification

**What it is:** The process by which an organization's OBA implementation is verified as conformant by a third party. Distinct from self-certification (which is always available) and from OSC-certified auditor review (Level 4+).

**What it is not:** A requirement. Self-certification is sufficient for all conformance levels up to Level 3. Certification adds assurance value for regulated industries and enterprise procurement decisions.

**Governed by:** WG-Conformance. The Certified Auditor Program is defined in a future RFC (see Open Questions OQ-016).

---

### 6.2 The Separation Principle

The key rule governing these artifacts:

**The Specification defines. The Reference Implementation demonstrates. The Conformance Tests verify. The SDK simplifies. Templates guide. Tooling assists. Certification assures.**

If these artifacts conflict, the resolution order is:
1. Specification (authoritative)
2. Conformance Test Suite (second authority — if a test exists for behavior X, it is normative)
3. Reference Implementation (reference for ambiguity)
4. SDK (inherits from above)
5. Templates and Tooling (guidance only)

An SDK that implements behavior differently from the Specification has a bug. A Specification that is ambiguous should be clarified via PATCH RFC before the Reference Implementation's behavior is used as resolution.

---

## Part 7 — Governance Calendar

The OSC operates on a quarterly rhythm:

| Quarter | Activity |
|---------|---------|
| Q1 | Annual Transparency Report published; TSC elections (if any seats expire in H1) |
| Q2 | MINOR release window (if RFCs are ready) |
| Q3 | TSC elections (if any seats expire in H2) |
| Q4 | MINOR or MAJOR release window; following-year roadmap published |

TSC meetings: minimum monthly, open and recorded. WG meetings: minimum bi-weekly per WG, open and recorded.

A meeting record (agenda, attendees, decisions) is published within 5 business days of every TSC meeting.

---

## Part 8 — Amendments to This Document

This governance document is itself governed by OBA's governance process. Changes require:

1. An RFC in the RFC-000x (Meta) category
2. TSC supermajority vote
3. 4-week community comment period (regardless of change size)

The governance document version is tracked in the OBA repository alongside the Specification.

---

*OBA-002 — Standards Committee & Governance  
Version 1.0  
Ratified: 2026-06-25*
