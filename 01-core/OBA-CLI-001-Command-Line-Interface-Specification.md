# OBA-CLI-001 — OBA Command Line Interface Specification

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** OBA Technical Steering Committee

---

## Abstract

This document defines the official command-line interface for OBA-compliant
Brains. The `oba` CLI is the universal operator surface for Brain lifecycle
management, Knowledge Object governance, Workspace review, population
pipelines, verification, graph inspection, metrics, stewardship, and
automation.

The CLI MUST provide a stable, implementation-independent contract. It MUST
allow humans, agents, CI pipelines, and governance systems to perform Brain
operations without depending on storage internals. The CLI is to OBA what
`kubectl` is to Kubernetes: a portable control surface over a governed system.

This document defines command semantics, command groups, output contracts,
compatibility rules, exit behavior, extension rules, and operational
constraints. It does not define a programming language implementation.

---

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in RFC 2119.

An implementation claiming conformance to `OBA-CLI-001` MUST implement all
mandatory command groups, global behaviors, output rules, and exit semantics
defined in this document.

---

## Normative References

- RFC 2119 — Key words for use in RFCs
- OBA-005 — Core Metamodel Specification
- OBS-001 — Brain Storage Specification
- RI-001 — Reference Implementation Architecture
- Workspace Architecture
- Candidate KO Workflow
- Population Pipeline

---

## 1. Purpose

The OBA CLI exists to provide a canonical operator interface for every
OBA-compliant Brain.

The CLI MUST:

- expose the full Brain lifecycle through explicit commands
- preserve Brain governance and Write Gate rules
- support both human and machine execution
- produce deterministic exit codes and structured output
- remain portable across compliant implementations
- avoid leaking storage-specific internals into user workflows

The CLI MUST NOT:

- bypass Workspace review rules
- invent Brain semantics not defined by OBA
- depend on any single storage engine or programming language
- permit unsafe direct mutation of approved knowledge outside governed flows

---

## 2. Design Principles

The CLI MUST follow these principles:

1. **Governed by default.** Mutating operations MUST respect Workspace,
   authority, and stewardship constraints.
2. **Readable first.** Operator intent MUST be visible from command naming.
3. **Machine-automatable.** Every important operation MUST support structured
   output and deterministic exit codes.
4. **Portable semantics.** Command meanings MUST remain stable across
   implementations.
5. **Least surprise.** Similar commands MUST share similar flag conventions,
   output patterns, and failure behavior.
6. **Safe failure.** A failed command MUST NOT leave knowledge governance in an
   ambiguous state.
7. **Extensible without fragmentation.** Plugins MAY extend the surface, but
   core behaviors MUST remain uniform.

---

## 3. Global CLI Model

### 3.1 Command Form

The canonical command form is:

```text
oba <group> <verb> [resource] [flags]
```

Single-token top-level commands MAY exist for Brain lifecycle actions where the
operation is globally scoped, for example `oba init` or `oba verify`.

### 3.2 Global Flags

Every conformant implementation MUST support these global flags:

- `--brain <path-or-uri>`
- `--context <name>`
- `--output <text|json|yaml>`
- `--quiet`
- `--verbose`
- `--no-color`
- `--profile <name>`
- `--non-interactive`

Implementations MAY add more global flags, but MUST NOT change the semantics of
the mandatory set.

### 3.3 Target Resolution

If `--brain` is omitted, the CLI MUST resolve the target Brain using the
implementation's standard context mechanism. If no Brain can be resolved, the
command MUST fail with a deterministic usage or target-resolution error.

### 3.4 Mutation Safety

Commands that mutate Brain state, Workspace state, stewardship state, or
ownership state MUST:

- validate authority before execution
- emit a clear mutation summary
- produce an audit event
- fail atomically or report partial completion explicitly

---

## 4. Output Contract

### 4.1 Human Output

Human-readable output SHOULD optimize for operator comprehension. It SHOULD
include the action performed, the target Brain, the result, and any remediation
guidance on failure.

### 4.2 Machine Output

Every command MUST support:

- `--output json`
- `--output yaml`

Machine-readable output MUST:

- be schema-stable within a major CLI version
- include command identity
- include target identity
- include status
- include warnings
- include errors when present
- include result payload

### 4.3 Quiet Mode

`--quiet` MUST suppress non-essential human output. It MUST NOT suppress
machine-readable result bodies when structured output is requested.

---

## 5. Exit Code Model

The CLI MUST implement a stable exit code taxonomy.

| Code | Name | Meaning |
|------|------|---------|
| `0` | `SUCCESS` | Command completed successfully |
| `1` | `GENERAL_FAILURE` | Command failed for a non-classified reason |
| `2` | `USAGE_ERROR` | Invalid syntax, missing argument, or unsupported flag |
| `3` | `TARGET_NOT_FOUND` | Brain, Workspace item, KO, or graph target not found |
| `4` | `VALIDATION_FAILED` | Input or content violated schema or policy |
| `5` | `AUTHORITY_DENIED` | Caller lacks required authority |
| `6` | `CONFLICT_DETECTED` | Command blocked by conflict, supersession, or duplicate |
| `7` | `INTEGRITY_FAILURE` | Brain integrity or graph integrity failure |
| `8` | `DEPENDENCY_FAILURE` | External dependency or plugin failure |
| `9` | `NOT_IMPLEMENTED` | Command declared but unavailable in this installation |
| `10` | `PARTIAL_SUCCESS` | Some requested actions succeeded and some failed |

An implementation MAY define additional implementation-specific codes above
`32`, but core codes `0` through `10` MUST preserve these meanings.

---

## 6. Brain Lifecycle Commands

### 6.1 `oba init`

Initializes a new OBA Brain.

`oba init` MUST:

- create an OBS-compliant Brain structure or the implementation's declared
  equivalent if operating through a remote adapter
- initialize governance scaffolding
- register Brain identity metadata
- refuse to overwrite an existing non-empty target without explicit override

### 6.2 `oba verify`

Validates Brain conformance and integrity.

`oba verify` MUST support:

- `oba verify fast`
- `oba verify full`
- `oba verify deep`

Verification depth semantics:

- `fast` MUST check structure, manifest resolution, and obvious policy
  violations
- `full` MUST add schema and index validation
- `deep` MUST add relationship integrity, reference integrity, freshness checks,
  and governance consistency checks

### 6.3 `oba doctor`

Inspects the operating environment and reports readiness.

`oba doctor` SHOULD assess:

- Brain accessibility
- credential availability
- plugin health
- storage reachability
- extension registration health

### 6.4 `oba stats`

Returns aggregate Brain statistics.

`oba stats` MUST report, at minimum:

- KO counts by type
- KO counts by domain
- candidate counts by Workspace state
- graph density indicators
- freshness indicators

### 6.5 `oba info`

Returns descriptive metadata about the target Brain, including identity,
version, stewarding model, declared extensions, and implementation
compatibility.

### 6.6 `oba upgrade`

Upgrades Brain-managed metadata, indexes, or declared CLI-facing artifacts to a
new compatible version.

`oba upgrade` MUST NOT silently rewrite approved knowledge semantics.

### 6.7 `oba migrate`

Performs explicit migration steps across supported schema or layout versions.

`oba migrate` MUST:

- require target-version intent
- produce a migration plan
- support dry-run mode
- produce rollback metadata where feasible

### 6.8 `oba export`

Exports Brain content or selected subsets into a declared portable format.

### 6.9 `oba import`

Imports Brain content, Candidate KOs, or approved KO bundles under governed
validation rules.

`oba import` MUST NOT bypass validation or stewardship policy.

---

## 7. Knowledge Object Commands

The `ko` command group governs direct KO-oriented workflows.

### 7.1 `oba ko create`

Creates a new KO artifact in a governed creation flow.

Implementations MUST support creation of all OBA core KO types through this
surface, subject to authority and workflow policy.

### 7.2 `oba ko validate`

Validates one or more KOs against schema, governance, and cross-reference rules.

### 7.3 `oba ko diff`

Shows semantic differences between KO versions, candidates, or superseding
proposals.

`oba ko diff` SHOULD prioritize semantic differences over raw file differences.

### 7.4 `oba ko supersede`

Creates a governed supersession relationship from an approved or candidate KO to
its replacement.

### 7.5 `oba ko archive`

Marks a KO as archived according to governance rules without destroying
traceability.

### 7.6 `oba ko history`

Returns the full known lifecycle of a KO, including creation, review,
supersession, disputes, and archival.

### 7.7 `oba ko search`

Searches KOs using identity, type, domain, text, metadata, and relationship
filters.

### 7.8 `oba ko graph`

Returns graph-oriented views anchored on one or more KOs.

`oba ko graph` SHOULD support adjacency, lineage, evidence chain, and
supersession views.

---

## 8. Workspace Commands

The `workspace` group governs Candidate KO review and disposition.

### 8.1 `oba workspace list`

Lists Workspace items by state, steward, domain, submitter, or age.

### 8.2 `oba workspace review`

Displays a review-oriented composite view of a Workspace item, including
candidate payload, evidence, confidence, conflicts, duplicates, and proposed
relationships.

### 8.3 `oba workspace approve`

Approves one or more Workspace items for Brain insertion.

Approval MUST:

- record approving authority
- preserve original candidate provenance
- create or update approved Brain artifacts
- record the approval event in audit history

### 8.4 `oba workspace reject`

Rejects a Workspace item and records the reason.

### 8.5 `oba workspace defer`

Moves a Workspace item into a deferred state when evidence or authority is
insufficient for immediate approval or rejection.

### 8.6 `oba workspace diff`

Shows differences between a Workspace item and existing Brain knowledge.

### 8.7 `oba workspace clean`

Performs governed cleanup of stale, superseded, abandoned, or invalid Workspace
artifacts according to retention policy.

`oba workspace clean` MUST support non-destructive preview mode.

---

## 9. Brain Population Commands

These commands expose the Brain population workflow as explicit operational
steps.

### 9.1 `oba interview`

Supports interview-oriented knowledge capture workflows.

The command MAY expose subcommands such as:

- subject preparation
- transcript ingestion
- post-interview extraction

### 9.2 `oba harvest`

Collects source material from authorized knowledge inputs.

`oba harvest` MUST operate in read-oriented mode and preserve provenance for all
retrieved materials.

### 9.3 `oba extract`

Extracts candidate facts, entities, claims, or relationships from harvested
inputs.

### 9.4 `oba normalize`

Normalizes extracted material into OBA-aligned structures, terminology, and
identity candidates.

### 9.5 `oba relationships`

Discovers, validates, or proposes relationships among extracted or approved
knowledge.

### 9.6 `oba confidence`

Computes or recalculates confidence assessments for candidate or approved
knowledge according to the implementation's conformance model.

### 9.7 `oba candidate`

Packages normalized, evidenced findings into Candidate KO artifacts suitable for
Workspace review.

These population commands MAY be executed individually or composed into
pipelines, but the CLI MUST preserve visibility into each phase.

---

## 10. Verification Commands

Although `oba verify` is a top-level lifecycle command, verification semantics
are important enough to require further standardization.

### 10.1 Verification Profiles

The CLI MUST define at least three verification profiles:

- `fast`
- `full`
- `deep`

### 10.2 Violation Taxonomy

Verification output MUST classify violations into explicit categories, including
at least:

- structure violation
- schema violation
- reference violation
- governance violation
- freshness violation
- integrity violation
- extension violation

### 10.3 Exit Semantics

- no violations: `SUCCESS`
- violations found: `VALIDATION_FAILED` or `INTEGRITY_FAILURE` as applicable
- target unreadable: `TARGET_NOT_FOUND` or `DEPENDENCY_FAILURE`

---

## 11. Graph Commands

The `graph` group provides explicit graph-oriented navigation.

### 11.1 `oba graph entity`

Returns graph information centered on a named or resolved entity.

### 11.2 `oba graph subgraph`

Returns a bounded subgraph for selected anchors, filters, or traversal rules.

### 11.3 `oba graph path`

Finds one or more graph paths between two resolved targets.

### 11.4 `oba graph neighborhood`

Returns the immediate or depth-bounded neighborhood around a target node.

Graph commands SHOULD support output modes appropriate for automation and
inspection, including adjacency lists and structured graph payloads.

---

## 12. Metrics Commands

The `metrics` and related health commands expose Brain quality and operational
signals.

### 12.1 `oba metrics`

Returns aggregated Brain metrics.

### 12.2 `oba health`

Returns an operational health view combining integrity, freshness, Workspace
backlog, and governance signals.

### 12.3 `oba freshness`

Returns recency and staleness indicators by domain, KO type, or source family.

### 12.4 `oba coverage`

Returns declared versus observed coverage information, such as known domains,
mapped entities, steward coverage, or evidence coverage.

### 12.5 `oba quality`

Returns knowledge quality indicators, such as validation pass rates, confidence
distribution, conflict density, or unresolved dispute count.

---

## 13. Governance Commands

Governance operations MUST remain explicit and auditable.

### 13.1 `oba steward`

Manages or inspects steward assignments, responsibilities, and approval
boundaries.

### 13.2 `oba authority`

Manages or inspects authority grants relevant to Brain and Workspace actions.

### 13.3 `oba disputes`

Lists, inspects, or updates disputes regarding knowledge correctness,
ownership, supersession, or governance actions.

### 13.4 `oba ownership`

Returns or manages KO, domain, or artifact ownership assignments according to
governance policy.

Governance commands MUST require elevated authority relative to read-only
inspection commands.

---

## 14. Automation Requirements

The CLI MUST be usable in CI, scheduled jobs, and agent-driven workflows.

### 14.1 Machine-Readable Output

All commands MUST support JSON and YAML output modes.

### 14.2 Deterministic Exit Behavior

Commands executed non-interactively MUST exit with stable codes and MUST NOT
depend on interactive prompts unless explicitly requested.

### 14.3 Non-Interactive Safety

Mutating commands executed with `--non-interactive` MUST fail rather than wait
for confirmation if required inputs or authority confirmations are missing.

### 14.4 CI Integration

The CLI SHOULD support patterns such as:

- verification gating
- Brain health checks
- candidate review readiness checks
- export validation
- migration dry-runs

---

## 15. Plugin System

The CLI MUST define an extension model for command plugins.

### 15.1 Registration

Plugins MUST register:

- plugin identity
- command group or command name
- version
- compatibility declaration
- capability summary

### 15.2 Boundaries

Plugins MUST NOT:

- redefine mandatory core command semantics
- shadow a core command name without explicit override policy
- bypass governance rules
- mutate Brain state outside the same audit and authority model required of core
  commands

### 15.3 Capability Discovery

The CLI SHOULD provide a discoverability surface for installed plugins and their
commands.

### 15.4 Versioning

Plugin compatibility MUST be evaluated against CLI major and minor version
compatibility rules.

---

## 16. Help System

The CLI MUST provide a first-class help experience.

### 16.1 Help Surfaces

At minimum, the CLI MUST support:

- `oba help`
- `oba <command> --help`
- command group help

### 16.2 Help Content

Help output SHOULD include:

- purpose
- syntax
- examples
- required authority
- related commands
- common failure modes
- recovery suggestions

### 16.3 Autocomplete

Implementations SHOULD support shell autocomplete for commands, flags, and
subcommand names.

### 16.4 Error Recovery Guidance

User-facing errors SHOULD include the next likely recovery action when safe and
determinable.

---

## 17. Command Compatibility and Evolution

### 17.1 Stability

Core command names and top-level command groups defined in this document MUST
remain stable within a major version.

### 17.2 Deprecation

Deprecated commands MUST:

- remain available for at least one declared deprecation window
- emit a deprecation warning
- identify the replacement command where one exists

### 17.3 Backwards Compatibility

Implementations SHOULD preserve script compatibility for structured output and
exit behavior across minor versions.

---

## 18. Security and Safety Requirements

The CLI MUST enforce least privilege.

Specifically:

- read-only operations MUST NOT require write authority
- mutating commands MUST verify authority before state changes
- secrets MUST NOT be printed in normal output
- structured output MUST redact secrets and protected credentials
- audit-relevant mutations MUST be attributable

The CLI MUST NOT expose commands that directly bypass Workspace or Write Gate
rules for approved knowledge insertion.

---

## 19. Conformance Profile

An implementation claiming `OBA-CLI-001` conformance MUST:

- implement all lifecycle commands defined in Section 6
- implement all KO commands defined in Section 7
- implement all Workspace commands defined in Section 8
- implement all population commands defined in Section 9
- implement all graph commands defined in Section 11
- implement all metrics commands defined in Section 12
- implement all governance commands defined in Section 13
- support machine-readable output
- support the core exit code taxonomy
- provide help and command discovery
- preserve governance and authority semantics

An implementation MAY add implementation-specific commands, but MUST clearly
distinguish them from the core standard surface.

---

## 20. Canonical Command Surface Summary

The mandatory core command surface is:

```text
oba init
oba verify
oba doctor
oba stats
oba info
oba upgrade
oba migrate
oba export
oba import

oba ko create
oba ko validate
oba ko diff
oba ko supersede
oba ko archive
oba ko history
oba ko search
oba ko graph

oba workspace list
oba workspace review
oba workspace approve
oba workspace reject
oba workspace defer
oba workspace diff
oba workspace clean

oba interview
oba harvest
oba extract
oba normalize
oba relationships
oba confidence
oba candidate

oba verify fast
oba verify full
oba verify deep

oba graph entity
oba graph subgraph
oba graph path
oba graph neighborhood

oba metrics
oba health
oba freshness
oba coverage
oba quality

oba steward
oba authority
oba disputes
oba ownership
```

---

## 21. Rationale

The command surface is intentionally broader than a storage utility and narrower
than an implementation-specific administration shell.

It is broad because OBA is an operational knowledge system, not merely a file
format. Operators need lifecycle management, Workspace review, population,
metrics, and governance in one coherent interface.

It is narrow because domain-specific population adapters, vendor-specific
analytics, and organization-specific workflows SHOULD be added through governed
extensions rather than baked into the universal CLI contract.

---

## 22. Open Extension Points

The following areas MAY be extended by implementations or plugins without
breaking conformance:

- additional population adapters
- richer graph visualization outputs
- organization-specific metrics packs
- remote Brain transport mechanisms
- profile-aware execution contexts
- steward workflow automation helpers

These extensions MUST preserve the core semantics defined by this document.

---

## 23. Summary

`OBA-CLI-001` defines the universal operator interface for OBA-compliant
Brains. It standardizes lifecycle operations, KO workflows, Workspace review,
verification, graph navigation, governance, metrics, automation behavior, and
extension rules. Conformant implementations MUST preserve portability,
governance, machine-automation readiness, and least-privilege safety across the
entire command surface.

The `oba` CLI is therefore the normative command architecture for operating an
Organizational Brain.
