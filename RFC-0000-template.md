# RFC-XXXX — {Title}

> **Instructions for authors:** Copy this file. Replace `XXXX` with your assigned RFC number and fill in all sections. Sections marked *(required)* must be complete before an RFC may exit DRAFT. Sections marked *(if applicable)* should be completed when relevant; write "N/A — {reason}" if genuinely not applicable. Delete this instruction block before submitting.

---

## Metadata

```yaml
rfc_number:     XXXX
title:          ""
category:       ""       # core | governance | intelligence | extensions | operations | conformance | federation | meta
change_type:    ""       # patch | minor | major | breaking
status:         draft    # draft | discussion | review | accepted | implemented | deprecated | rejected | superseded | archived
version_target: ""       # Which OBA version this RFC targets (e.g. "1.1", "2.0")

author:
  - name: ""
    org:  ""

shepherd:       ""       # Assigned by WG Lead when RFC enters REVIEW

working_group:  ""       # WG-Core | WG-Governance | WG-Intelligence | WG-Extensions | WG-Conformance | WG-Operations

created:        YYYY-MM-DD
last_updated:   YYYY-MM-DD

supersedes:     []       # RFC numbers this RFC replaces, if any
superseded_by:  null     # RFC number that replaced this RFC, if any

specification_sections:
  - ""                   # List the specification sections this RFC modifies (e.g. "Phase-3 §1.1", "Phase-3 §3.2")
```

---

## Abstract *(required)*

> One paragraph. Maximum 150 words. State the problem, the proposed solution, and the primary benefit. Write this last — it is a summary of the RFC, not an introduction.

---

## Problem Statement *(required)*

> What is the problem? Be specific. Reference the current specification behavior that is inadequate, missing, or incorrect. If the problem was identified in the Architecture Review (OBA-001), reference the gap number (e.g., "This RFC addresses Gap G1 from OBA-001").

### Current Behavior

> What does OBA v{current} specify? Quote or reference the relevant specification section. If the problem is an absence (nothing is specified), state that clearly.

### Why This Is a Problem

> Why does this matter? Who is affected? What failure modes does the current behavior produce? Be concrete — use scenarios or examples.

### Scope

> What is within scope for this RFC? What is explicitly out of scope? Bounding scope prevents RFC sprawl.

---

## Motivation *(required)*

> Why should OBA adopt this change? What becomes possible that is not possible today? Who benefits and how? This section makes the case for the change; the Problem Statement describes what is wrong today.

---

## Background *(if applicable)*

> Context a reviewer needs to understand the RFC. Prior work, relevant prior RFCs, related standards, research, or prior art. Do not repeat the specification here — link to it.

---

## Proposed Solution *(required)*

> The normative content of the change. This section defines WHAT will change. Write it in the same style as the OBA specification: declarative, specific, using RFC 2119 terms (MUST, SHOULD, MAY) for normative statements.

### Specification Changes

> List each change to the specification with the specific section affected. For each change, provide:
> - The section being modified
> - The current text (quote directly)
> - The proposed replacement text

**Example format:**

**Section:** Phase-3 §1.1 (Knowledge Model — Universal KO schema)

**Current:**
```yaml
related: []    # Typed relationship refs (see 1.3)
```

**Proposed:**
```yaml
related: []              # Typed relationship refs (see 1.3)
primary_identifier: ""   # Persistent, human-assigned identifier (optional for non-Entity KOs)
```

---

### Schema Changes *(if applicable)*

> If this RFC modifies the Knowledge Object schema, provide the complete delta. For new fields, specify: name, type, required/optional, default value (if optional), description, example values.

---

### Ontology Changes *(if applicable)*

> If this RFC modifies the core ontology (entity types or relationship types), provide: the exact addition or removal, the inheritance chain (for new types), and any constraints.

---

### Knowledge Store Port Changes *(if applicable)*

> If this RFC modifies the Knowledge Store Port interface, provide the exact method signature change and the semantic change.

---

### Event Model Changes *(if applicable)*

> If this RFC adds, removes, or modifies Knowledge Events, provide the full event payload specification.

---

## Alternatives Considered *(required)*

> At least two alternatives must be considered. For each: describe the alternative, explain why it was not chosen, and describe any partial merits that influenced the final design.

### Alternative A — {Name}

**Description:** {What this alternative would do}

**Rejected because:** {Why this alternative is inferior to the proposed solution}

**Partial merit:** {Any element of this alternative that influenced the final design, if any}

---

### Alternative B — {Name}

**Description:** {What this alternative would do}

**Rejected because:** {Why this alternative is inferior to the proposed solution}

**Partial merit:** {Any element of this alternative that influenced the final design, if any}

---

## Trade-offs *(required)*

> Every change has costs. Be honest about them. Reviewers who discover trade-offs the author didn't mention will lose confidence in the RFC.

| Trade-off | Benefit | Cost | Mitigation |
|-----------|---------|------|-----------|
| {e.g. Added required field} | {e.g. Enables entity resolution} | {e.g. All existing KOs need migration} | {e.g. Migration tool provided; old field accepted for 1 major version} |

---

## Compatibility *(required)*

### Backward Compatibility

> Is this change backward compatible? A change is backward compatible if a KO valid under v(N-1) remains valid under v(N).
>
> If breaking: explicitly state what breaks and why the break is justified.

**Status:** [ ] Fully backward compatible  [ ] Backward compatible with migration  [ ] Breaking change

**Affected implementations:**

> Which conformance levels are affected? Which storage adapter levels are affected?

### Forward Compatibility

> If an organization has already written KOs against the current spec, how do those KOs behave under this change? Are old KOs still valid? Do they gain new default values for new fields?

---

## Migration *(required for Minor and Major changes)*

### Migration Requirement

> Who needs to migrate? Organizations running conformant implementations, or only those using specific features?

### Migration Path

> Step-by-step: what does an implementor do to migrate their Brain from the current behavior to the new behavior? Be specific. Vague migration paths are a rejection criterion.

1. {Step 1}
2. {Step 2}
3. {Step 3 (etc.)}

### Migration Tooling

> Does this RFC require migration tooling to be practical? If yes: what tooling will be provided, who will build it, and by what milestone? An RFC that requires migration tooling but doesn't specify who builds it will not be accepted.

### Migration Timeline

> If this is a Major or Breaking change: when will migration tooling be available relative to the version GA date? The minimum guarantee is that tooling is available at the same time as the GA release — not after.

---

## Security Considerations *(required)*

> Does this change affect the security posture of OBA? Consider:
> - Does it change which agents or users can read or write Knowledge Objects?
> - Does it affect the classification system or access control model?
> - Does it change the audit trail or tamper detection model?
> - Could the change be exploited in a way that was not possible before?
> - Does it introduce new attack surfaces (e.g., a new external integration point)?

**If no security impact:** State "This RFC does not modify access control, classification, audit, or external integration. No security impact."

---

## Operational Impact *(required)*

> What does this change mean for organizations already running OBA? Consider:
> - Does it require changes to their `_governance/` documents?
> - Does it require Domain Steward action?
> - Does it affect the health metrics they monitor?
> - Does it require retraining human staff or AI agents?
> - Does it change the operational cadence (e.g., new review triggers)?

---

## Conformance Impact *(required)*

> At which conformance level does this change apply? Does it add new conformance test requirements? Does it change the pass/fail criteria of existing tests?

**Conformance level affected:** {Core | Governance | Intelligence | Enterprise | Extension-specific}

**New conformance tests required:** [ ] Yes  [ ] No

**Existing tests affected:** [ ] Yes  [ ] No

**If yes:** Specify which tests change and how. Test changes are part of this RFC's deliverable — an RFC is not IMPLEMENTED until the conformance tests are written and passing.

---

## Implementation Notes *(if applicable)*

> Guidance for implementors. Not normative — this section may be removed or revised after the RFC is accepted without changing the normative content. Use this to describe implementation strategies, performance considerations, common mistakes to avoid.

---

## Reference Implementation Plan *(required)*

> How will this change be reflected in the OBA Reference Implementation? Who will implement it? What is the estimated complexity?

**Implementor:** {OSC-maintained | community volunteer | RFC author}

**Estimated complexity:** {trivial | small | medium | large}

**Dependencies:** {Any other RFCs or changes that must land before this one can be implemented}

---

## Open Questions *(required — may be empty)*

> Questions that are not resolved by this RFC but must be resolved before or shortly after it is implemented. Use the format from OBA-002-Open-Questions.md.

| # | Question | Options | Blocking? |
|---|---------|---------|---------|
| OQ-{n} | {Question} | A: {}, B: {} | {Yes/No} |

---

## Decision *(filled in by TSC)*

> This section is completed by the TSC after voting. It is not filled in by the RFC author.

**Vote date:** {YYYY-MM-DD}

**Result:** {ACCEPTED | REJECTED}

**Vote record:**
| TSC Member | Vote | Notes |
|-----------|------|-------|
| {Name} | {Yes/No/Abstain} | {Optional note} |

**Rationale:** {1–2 paragraphs from the TSC on why the RFC was accepted or rejected. If accepted: key design decisions affirmed. If rejected: specific grounds that must be addressed in any resubmission.}

**Conditions:** {Any conditions placed on acceptance, e.g., "Accepted conditional on migration tooling being completed before the v1.1 release window."}

---

## Revision History

| Date | Author | Summary of changes |
|------|--------|-------------------|
| {YYYY-MM-DD} | {Name} | Initial draft |

---

*RFC-XXXX — {Title}  
OBA Standards Committee  
Status: Draft*
