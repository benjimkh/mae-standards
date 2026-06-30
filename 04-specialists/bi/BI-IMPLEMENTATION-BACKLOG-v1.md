# BI-IMPLEMENTATION-BACKLOG-v1

**Document type:** Engineering Backlog  
**Status:** Active Planning Baseline  
**Scope:** First implementation of the Business Intelligence Specialist

This backlog translates the frozen BI architecture set into executable
engineering work. It is implementation-first. It does not redesign the
specifications.

## Effort Scale

- `S` — 2 to 4 hours
- `M` — 4 to 8 hours
- `L` — 1 to 2 engineering days

## Epic 1 — Profile Skeleton

### BI-IMPL-001 — Create BI profile root structure

- **Description:** Create the canonical profile directory layout for the BI
  specialist implementation, including placeholders for profile metadata,
  skills, config, memory, logs, eval, tests, and local workspace staging.
- **Dependencies:** None
- **Estimated effort:** `S`
- **Acceptance criteria:** Directory layout exists and matches BI-002 profile
  layout categories.
- **Deliverables:** Profile root tree, placeholder files, README for structure.
- **Blocking risks:** Unclear repository target location.

### BI-IMPL-002 — Define profile metadata contract

- **Description:** Create the runtime-facing profile metadata schema and local
  artifact contract for profile identity, version, maturity, dependencies, and
  gateway declarations.
- **Dependencies:** BI-IMPL-001
- **Estimated effort:** `S`
- **Acceptance criteria:** Metadata contract is documented and consumable by the
  runtime bootstrap path.
- **Deliverables:** Profile metadata document, example metadata file.
- **Blocking risks:** Drift from HOR-002 profile architecture.

### BI-IMPL-003 — Establish config layering model

- **Description:** Define how runtime config, tool config, gateway config,
  policy config, and environment overrides are separated for the BI profile.
- **Dependencies:** BI-IMPL-001
- **Estimated effort:** `S`
- **Acceptance criteria:** Config layers are documented; no secrets are embedded
  in profile or skill artifacts.
- **Deliverables:** Config layout doc, config file placeholders.
- **Blocking risks:** Secret-management path not decided.

### BI-IMPL-004 — Define logging and audit event model

- **Description:** Define the structured log categories and audit events for
  runtime, evaluation, Workspace submission, and MCP access.
- **Dependencies:** BI-IMPL-002
- **Estimated effort:** `S`
- **Acceptance criteria:** Log event classes and required fields are documented.
- **Deliverables:** Logging schema doc, log directory structure.
- **Blocking risks:** Runtime logging conventions unclear.

### BI-IMPL-005 — Define gateway surface contract

- **Description:** Define the initial gateway interaction contract for internal,
  CLI, or executive-facing invocation paths without implementing final gateway
  behavior.
- **Dependencies:** BI-IMPL-002
- **Estimated effort:** `S`
- **Acceptance criteria:** Gateway input/output contract documented and bounded
  by BI-001 authority.
- **Deliverables:** Gateway contract doc.
- **Blocking risks:** No decision on first invocation channel.

## Epic 2 — Brain Integration

### BI-IMPL-006 — Define Brain access abstraction

- **Description:** Define the internal abstraction used by BI skills to query
  Brain context, entities, claims, relationships, and evidence.
- **Dependencies:** BI-IMPL-002
- **Estimated effort:** `M`
- **Acceptance criteria:** Read-only Brain access contract documented and
  reusable by multiple skills.
- **Deliverables:** Brain access interface spec, usage notes.
- **Blocking risks:** Brain MCP contract not finalized.

### BI-IMPL-007 — Implement Brain context assembly flow

- **Description:** Build the runtime step that assembles relevant Brain context
  at session start from task metadata and known entities.
- **Dependencies:** BI-IMPL-006
- **Estimated effort:** `M`
- **Acceptance criteria:** Session startup can request and package Brain context
  deterministically.
- **Deliverables:** Context assembly module, test scenarios.
- **Blocking risks:** Weak entity resolution inputs.

### BI-IMPL-008 — Implement Brain search skill scaffolding

- **Description:** Scaffold the reusable Brain Search skill from BI-003 with
  trigger conditions, inputs, outputs, and artifact contract.
- **Dependencies:** BI-IMPL-006
- **Estimated effort:** `S`
- **Acceptance criteria:** Skill can be discovered, loaded, and invoked by the
  runtime.
- **Deliverables:** Skill skeleton, registration entry, unit tests.
- **Blocking risks:** Skill loader not ready.

## Epic 3 — Workspace

### BI-IMPL-009 — Define local-to-Workspace candidate staging model

- **Description:** Define how local draft findings become Workspace-ready
  candidate artifacts without direct Brain writes.
- **Dependencies:** BI-IMPL-003
- **Estimated effort:** `S`
- **Acceptance criteria:** Local staging flow and state transitions documented.
- **Deliverables:** Workspace staging flow doc.
- **Blocking risks:** Workspace MCP behavior unclear.

### BI-IMPL-010 — Implement Candidate KO package schema

- **Description:** Define the implementation-side structure for Candidate KO
  packages, including evidence, confidence, relationships, and traceability.
- **Dependencies:** BI-IMPL-009
- **Estimated effort:** `M`
- **Acceptance criteria:** Candidate package schema supports all KO classes
  required by BI-003.
- **Deliverables:** Candidate package schema, examples, validation tests.
- **Blocking risks:** Misalignment with OBA/OBS Candidate KO expectations.

### BI-IMPL-011 — Implement Workspace validation skeleton

- **Description:** Build the validation pipeline that checks candidate
  completeness, duplicate risk, conflict risk, and supersession requirements
  before Workspace submission.
- **Dependencies:** BI-IMPL-010, BI-IMPL-006
- **Estimated effort:** `M`
- **Acceptance criteria:** Validation returns ready, blocked, or incomplete with
  reason codes.
- **Deliverables:** Workspace validation module, rule tests.
- **Blocking risks:** Missing Brain context for conflict checks.

### BI-IMPL-012 — Implement Workspace submission adapter

- **Description:** Build the adapter that submits validated candidate packages to
  the approved Workspace path and records submission outcomes.
- **Dependencies:** BI-IMPL-011
- **Estimated effort:** `M`
- **Acceptance criteria:** Valid packages are submitted through the approved path
  with traceability; failures do not claim success.
- **Deliverables:** Submission adapter, audit logging, failure tests.
- **Blocking risks:** Workspace endpoint unavailable or unstable.

## Epic 4 — Database Discovery

### BI-IMPL-013 — Implement database source inventory

- **Description:** Build the source inventory step for identifying authorized BI
  data sources and classifying them by role.
- **Dependencies:** BI-IMPL-003
- **Estimated effort:** `M`
- **Acceptance criteria:** Data sources can be enumerated and tagged as OLTP,
  warehouse, analytics, or unknown.
- **Deliverables:** Source inventory module, classification tests.
- **Blocking risks:** Missing credentials or source metadata.

### BI-IMPL-014 — Implement schema discovery skill

- **Description:** Implement the Schema Discovery skill from BI-003, including
  schema, table, view, and object enumeration.
- **Dependencies:** BI-IMPL-013
- **Estimated effort:** `M`
- **Acceptance criteria:** Unknown databases can be scanned into structured
  inventories.
- **Deliverables:** Schema Discovery skill, tests, artifact schema.
- **Blocking risks:** Vendor-specific metadata differences.

### BI-IMPL-015 — Implement relationship discovery skill

- **Description:** Implement explicit and implicit relationship discovery based
  on keys, naming, and structural patterns.
- **Dependencies:** BI-IMPL-014
- **Estimated effort:** `L`
- **Acceptance criteria:** The system produces reviewable relationship candidates
  with confidence markers.
- **Deliverables:** Relationship Discovery skill, validation tests.
- **Blocking risks:** False positives from weak implicit joins.

### BI-IMPL-016 — Implement enum discovery skill

- **Description:** Implement enum and status taxonomy discovery from schema,
  lookup tables, and code or contract hints.
- **Dependencies:** BI-IMPL-014
- **Estimated effort:** `M`
- **Acceptance criteria:** Enum catalogs can be produced for target sources with
  semantic notes.
- **Deliverables:** Enum Discovery skill, test fixtures.
- **Blocking risks:** Undocumented or mixed-value enums.

### BI-IMPL-017 — Implement stored procedure and view analysis skills

- **Description:** Implement Stored Procedure Discovery and View Analysis skills
  for hidden logic and derived semantics.
- **Dependencies:** BI-IMPL-014
- **Estimated effort:** `L`
- **Acceptance criteria:** Procedures and views can be cataloged and summarized
  for business relevance.
- **Deliverables:** Two skills, artifact schemas, tests.
- **Blocking risks:** Source engines with inaccessible definitions.

### BI-IMPL-018 — Implement data contract discovery skill

- **Description:** Implement contract discovery from repository artifacts, API
  schemas, or structured contracts.
- **Dependencies:** BI-IMPL-013, BI-IMPL-024
- **Estimated effort:** `M`
- **Acceptance criteria:** Contracts can be retrieved and mapped to source
  entities or flows.
- **Deliverables:** Data Contract Discovery skill, contract artifact tests.
- **Blocking risks:** Contract sources fragmented or missing.

## Epic 5 — Knowledge Extraction

### BI-IMPL-019 — Implement business glossary builder skill

- **Description:** Implement the glossary builder for term extraction, synonym
  normalization, and canonical naming.
- **Dependencies:** BI-IMPL-008, BI-IMPL-016
- **Estimated effort:** `M`
- **Acceptance criteria:** Terms can be extracted and normalized into glossary
  candidate artifacts.
- **Deliverables:** Glossary Builder skill, glossary artifact tests.
- **Blocking risks:** Ambiguous terms without authoritative context.

### BI-IMPL-020 — Implement entity discovery skill

- **Description:** Implement discovery of business and system entities from Brain
  context, schemas, contracts, and docs.
- **Dependencies:** BI-IMPL-019, BI-IMPL-014
- **Estimated effort:** `M`
- **Acceptance criteria:** Entity candidates are deduplicated and categorized.
- **Deliverables:** Entity Discovery skill, candidate tests.
- **Blocking risks:** Duplicate or aliased entity naming.

### BI-IMPL-021 — Implement business rule discovery skill

- **Description:** Implement rule extraction from enums, code, contracts, views,
  procedures, and observed patterns.
- **Dependencies:** BI-IMPL-016, BI-IMPL-017, BI-IMPL-018, BI-IMPL-024
- **Estimated effort:** `L`
- **Acceptance criteria:** Rule candidates include evidence and confidence, not
  just prose summaries.
- **Deliverables:** Business Rule Discovery skill, rule artifact tests.
- **Blocking risks:** High false-inference risk from implicit behavior.

### BI-IMPL-022 — Implement data dictionary builder skill

- **Description:** Implement field- and object-level semantic mapping from schema
  structures into dictionary artifacts.
- **Dependencies:** BI-IMPL-014, BI-IMPL-019
- **Estimated effort:** `M`
- **Acceptance criteria:** Data dictionary drafts can be produced from unknown
  sources with coverage metrics.
- **Deliverables:** Data Dictionary Builder skill, tests.
- **Blocking risks:** Weak field descriptions or overloaded columns.

### BI-IMPL-023 — Implement knowledge gap detection skill

- **Description:** Implement gap detection for unknowns, missing evidence,
  contradictions, and blocked interpretations.
- **Dependencies:** BI-IMPL-008
- **Estimated effort:** `S`
- **Acceptance criteria:** Every incomplete analysis can emit explicit knowledge
  gap artifacts.
- **Deliverables:** Knowledge Gap Detection skill, tests.
- **Blocking risks:** Gaps not linked to owning workflow.

## Epic 6 — Candidate KO Generation

### BI-IMPL-024 — Implement evidence collection skill

- **Description:** Implement evidence collection and provenance packaging for all
  high-value analytical outputs and candidate knowledge.
- **Dependencies:** BI-IMPL-008, BI-IMPL-014
- **Estimated effort:** `M`
- **Acceptance criteria:** Evidence bundles include source attribution,
  timestamps, and supporting references.
- **Deliverables:** Evidence Collection skill, bundle schema, tests.
- **Blocking risks:** Weak source attribution across mixed inputs.

### BI-IMPL-025 — Implement confidence scoring skill

- **Description:** Implement reusable confidence scoring based on evidence,
  corroboration, recency, contradictions, and authority.
- **Dependencies:** BI-IMPL-024, BI-IMPL-023
- **Estimated effort:** `M`
- **Acceptance criteria:** Outputs include structured confidence posture and
  uncertainty notes.
- **Deliverables:** Confidence Scoring skill, scoring tests.
- **Blocking risks:** Overconfidence under sparse evidence.

### BI-IMPL-026 — Implement relationship extraction skill

- **Description:** Implement the governed relationship extraction layer that
  converts discovered links into relationship candidates fit for OBA.
- **Dependencies:** BI-IMPL-015, BI-IMPL-020, BI-IMPL-024
- **Estimated effort:** `M`
- **Acceptance criteria:** Relationship candidates include type, direction,
  evidence, and confidence.
- **Deliverables:** Relationship Extraction skill, tests.
- **Blocking risks:** Wrong relationship typing.

### BI-IMPL-027 — Implement candidate KO generation skill

- **Description:** Implement conversion of validated findings into typed
  Candidate KO artifacts with domain, evidence, and traceability.
- **Dependencies:** BI-IMPL-020, BI-IMPL-021, BI-IMPL-024, BI-IMPL-025,
  BI-IMPL-026
- **Estimated effort:** `L`
- **Acceptance criteria:** Entity, claim, relationship, and evidence candidate
  packages can be generated consistently.
- **Deliverables:** Candidate KO Generation skill, tests.
- **Blocking risks:** KO typing or domain mapping errors.

## Epic 7 — Skill Implementation

### BI-IMPL-028 — Implement skill registry and metadata validation

- **Description:** Build the BI-local skill registry and metadata validator for
  all BI-003 skills.
- **Dependencies:** BI-IMPL-002
- **Estimated effort:** `M`
- **Acceptance criteria:** Skills cannot register without required metadata and
  dependency declarations.
- **Deliverables:** Skill registry, metadata validator, tests.
- **Blocking risks:** Registry shape diverges from HOR-014.

### BI-IMPL-029 — Implement progressive skill loader

- **Description:** Implement the loader that discovers, selects, and activates
  only the minimum necessary skill set per task.
- **Dependencies:** BI-IMPL-028
- **Estimated effort:** `L`
- **Acceptance criteria:** Skill loading is progressive, dependency-aware, and
  auditable.
- **Deliverables:** Loader module, load-trace logs, tests.
- **Blocking risks:** Overloading too many skills at once.

### BI-IMPL-030 — Implement skill composition runtime

- **Description:** Implement explicit skill chaining and shared-context passing
  for multi-skill workflows.
- **Dependencies:** BI-IMPL-029
- **Estimated effort:** `M`
- **Acceptance criteria:** Multi-skill analytical workflows can execute with
  preserved ownership and artifacts.
- **Deliverables:** Composition framework, integration tests.
- **Blocking risks:** Hidden context coupling between skills.

## Epic 8 — MCP Integration

### BI-IMPL-031 — Implement Brain MCP adapter

- **Description:** Build the adapter for Brain read access under least-privilege
  constraints.
- **Dependencies:** BI-IMPL-006
- **Estimated effort:** `M`
- **Acceptance criteria:** Brain entity, claim, evidence, and context retrieval
  works through the adapter only.
- **Deliverables:** Brain MCP adapter, tests.
- **Blocking risks:** MCP contract instability.

### BI-IMPL-032 — Implement Workspace MCP adapter

- **Description:** Build the adapter for candidate submission and status
  retrieval.
- **Dependencies:** BI-IMPL-012
- **Estimated effort:** `M`
- **Acceptance criteria:** Workspace submission and status polling work with
  traceability and failure handling.
- **Deliverables:** Workspace adapter, tests.
- **Blocking risks:** Queue semantics not finalized.

### BI-IMPL-033 — Implement database MCP adapter

- **Description:** Build the read-only database metadata and query adapter used
  by discovery and analytics skills.
- **Dependencies:** BI-IMPL-013
- **Estimated effort:** `L`
- **Acceptance criteria:** Adapter supports metadata access and controlled query
  execution for authorized sources.
- **Deliverables:** Database MCP adapter, adapter tests.
- **Blocking risks:** Different database engines require multiple implementations.

### BI-IMPL-034 — Implement repository and contract MCP adapter

- **Description:** Build the adapter for code, contract, and schema artifact
  inspection.
- **Dependencies:** BI-IMPL-018
- **Estimated effort:** `M`
- **Acceptance criteria:** Repository and contract reads are available to
  authorized skills without write access.
- **Deliverables:** Repository/contract adapter, tests.
- **Blocking risks:** Source repositories too large or fragmented.

## Epic 9 — Evaluation

### BI-IMPL-035 — Define benchmark corpus layout

- **Description:** Create the canonical file and dataset layout for BI-004
  evaluation scenarios, golden datasets, replay inputs, and scoring artifacts.
- **Dependencies:** BI-IMPL-001
- **Estimated effort:** `S`
- **Acceptance criteria:** Benchmark corpus structure exists and maps to BI-004
  categories.
- **Deliverables:** Eval corpus structure, manifest doc.
- **Blocking risks:** No agreement on storage location.

### BI-IMPL-036 — Implement functional benchmark harness

- **Description:** Implement the harness for running benchmark tasks such as
  unknown database discovery, KPI definition, RCA, and executive briefing.
- **Dependencies:** BI-IMPL-035, BI-IMPL-029
- **Estimated effort:** `L`
- **Acceptance criteria:** Benchmarks can be executed repeatably with stored
  outputs and scoreable artifacts.
- **Deliverables:** Benchmark runner, scenarios, test docs.
- **Blocking risks:** Non-deterministic runtime behavior.

### BI-IMPL-037 — Implement scoring rubric engine

- **Description:** Implement the scoring and evidence-capture flow for accuracy,
  completeness, business correctness, traceability, and confidence calibration.
- **Dependencies:** BI-IMPL-036
- **Estimated effort:** `M`
- **Acceptance criteria:** Benchmark runs produce structured rubric scores.
- **Deliverables:** Scoring engine, rubric schema, tests.
- **Blocking risks:** Rubric too subjective or inconsistently applied.

### BI-IMPL-038 — Implement regression replay suite

- **Description:** Implement replay and comparison for golden datasets, Brain
  snapshots, and benchmark runs across versions.
- **Dependencies:** BI-IMPL-036, BI-IMPL-037
- **Estimated effort:** `L`
- **Acceptance criteria:** A new version can be compared against the certified
  baseline with pass/fail regressions.
- **Deliverables:** Regression suite, diff reports, tests.
- **Blocking risks:** Baseline instability.

### BI-IMPL-039 — Implement certification report generator

- **Description:** Generate certification evidence packets from benchmark and
  regression results.
- **Dependencies:** BI-IMPL-037, BI-IMPL-038
- **Estimated effort:** `M`
- **Acceptance criteria:** Certification package can be generated automatically
  for a candidate release.
- **Deliverables:** Certification report artifacts.
- **Blocking risks:** Missing benchmark coverage.

## Epic 10 — Filmnet Deployment

### BI-IMPL-040 — Map Filmnet Brain integration surfaces

- **Description:** Define the concrete Brain paths, domains, and entity classes
  the BI profile will use first in Filmnet.
- **Dependencies:** BI-IMPL-031
- **Estimated effort:** `S`
- **Acceptance criteria:** Initial Filmnet Brain scope is documented and
  approved.
- **Deliverables:** Filmnet Brain integration map.
- **Blocking risks:** Brain content gaps.

### BI-IMPL-041 — Inventory Filmnet data sources

- **Description:** Identify the initial Filmnet-authorized databases, analytics,
  and contract surfaces for rollout.
- **Dependencies:** BI-IMPL-033
- **Estimated effort:** `M`
- **Acceptance criteria:** First-wave Filmnet sources are listed with access
  class and owner.
- **Deliverables:** Filmnet source inventory.
- **Blocking risks:** Access approvals delayed.

### BI-IMPL-042 — Run initial Filmnet discovery pass

- **Description:** Execute the discovery pipeline against first-wave Filmnet
  sources and collect schema, relationship, enum, glossary, and gap artifacts.
- **Dependencies:** BI-IMPL-014, BI-IMPL-015, BI-IMPL-016, BI-IMPL-018,
  BI-IMPL-019, BI-IMPL-020, BI-IMPL-023, BI-IMPL-041
- **Estimated effort:** `L`
- **Acceptance criteria:** Initial Filmnet discovery artifacts exist and are
  reviewable.
- **Deliverables:** Discovery artifact bundle, gap report.
- **Blocking risks:** Legacy source complexity too high for first pass.

### BI-IMPL-043 — Generate first Filmnet Candidate KO batch

- **Description:** Convert validated Filmnet discovery findings into the first
  governed Candidate KO submission set.
- **Dependencies:** BI-IMPL-027, BI-IMPL-032, BI-IMPL-042
- **Estimated effort:** `M`
- **Acceptance criteria:** First Filmnet candidate batch is submitted through
  Workspace with traceability and validation results.
- **Deliverables:** Candidate KO batch, submission report.
- **Blocking risks:** High duplicate/conflict rate with existing Brain content.

### BI-IMPL-044 — Validate Filmnet benchmark behavior

- **Description:** Run the certified BI benchmark set against Filmnet-specific
  scenarios and review business correctness with domain stakeholders.
- **Dependencies:** BI-IMPL-039, BI-IMPL-042
- **Estimated effort:** `L`
- **Acceptance criteria:** Filmnet benchmark pass/fail outcome documented with
  blockers and remediation if any.
- **Deliverables:** Filmnet validation report.
- **Blocking risks:** Domain stakeholders unavailable for semantic validation.

## Dependency Graph

### Foundational chain

- BI-IMPL-001 -> BI-IMPL-002 -> BI-IMPL-006 -> BI-IMPL-007
- BI-IMPL-001 -> BI-IMPL-003 -> BI-IMPL-009 -> BI-IMPL-010 -> BI-IMPL-011 -> BI-IMPL-012
- BI-IMPL-002 -> BI-IMPL-028 -> BI-IMPL-029 -> BI-IMPL-030
- BI-IMPL-013 -> BI-IMPL-014 -> BI-IMPL-015 / BI-IMPL-016 / BI-IMPL-017
- BI-IMPL-018 depends on BI-IMPL-013 and BI-IMPL-024
- BI-IMPL-019 -> BI-IMPL-020 -> BI-IMPL-027
- BI-IMPL-021 depends on BI-IMPL-016, BI-IMPL-017, BI-IMPL-018, BI-IMPL-024
- BI-IMPL-024 -> BI-IMPL-025 -> BI-IMPL-027
- BI-IMPL-026 depends on BI-IMPL-015, BI-IMPL-020, BI-IMPL-024
- BI-IMPL-027 + BI-IMPL-011 -> BI-IMPL-012
- BI-IMPL-035 -> BI-IMPL-036 -> BI-IMPL-037 -> BI-IMPL-038 -> BI-IMPL-039
- BI-IMPL-031/032/033/034 support operational skill execution and deployment
- BI-IMPL-040 + BI-IMPL-041 -> BI-IMPL-042 -> BI-IMPL-043 / BI-IMPL-044

## Critical Path

The initial critical path for MVP is:

1. BI-IMPL-001
2. BI-IMPL-002
3. BI-IMPL-028
4. BI-IMPL-029
5. BI-IMPL-006
6. BI-IMPL-031
7. BI-IMPL-013
8. BI-IMPL-014
9. BI-IMPL-016
10. BI-IMPL-019
11. BI-IMPL-020
12. BI-IMPL-024
13. BI-IMPL-025
14. BI-IMPL-027
15. BI-IMPL-010
16. BI-IMPL-011
17. BI-IMPL-012
18. BI-IMPL-035
19. BI-IMPL-036
20. BI-IMPL-037

The production critical path extends with:

21. BI-IMPL-038
22. BI-IMPL-039
23. BI-IMPL-041
24. BI-IMPL-042
25. BI-IMPL-043
26. BI-IMPL-044

## Parallelizable Tasks

### Workstream A — Profile and runtime scaffolding

- BI-IMPL-001, 002, 003, 004, 005

### Workstream B — Brain and Workspace

- BI-IMPL-006, 007, 008, 009, 010, 011, 012

### Workstream C — Skill infrastructure

- BI-IMPL-028, 029, 030

### Workstream D — MCP adapters

- BI-IMPL-031, 032, 033, 034

### Workstream E — Source discovery

- BI-IMPL-013, 014, 015, 016, 017, 018

### Workstream F — Knowledge extraction

- BI-IMPL-019, 020, 021, 022, 023, 024, 025, 026, 027

### Workstream G — Evaluation

- BI-IMPL-035, 036, 037, 038, 039

### Workstream H — Filmnet rollout

- BI-IMPL-040, 041, 042, 043, 044

## Milestone Plan

### Milestone M1 — Runnable Skeleton

- Tasks: BI-IMPL-001 to BI-IMPL-005, BI-IMPL-028
- Outcome: runnable profile shell with config, logs, gateway contract, and skill
  registry baseline

### Milestone M2 — Brain/Workspace Safe Core

- Tasks: BI-IMPL-006 to BI-IMPL-012, BI-IMPL-031, BI-IMPL-032
- Outcome: read-only Brain access and governed Candidate KO submission path

### Milestone M3 — Discovery Engine

- Tasks: BI-IMPL-013 to BI-IMPL-018, BI-IMPL-033, BI-IMPL-034
- Outcome: unknown source discovery and contract/schema intelligence

### Milestone M4 — Knowledge Extraction Core

- Tasks: BI-IMPL-019 to BI-IMPL-027
- Outcome: glossary, entity, rule, evidence, confidence, relationship, and
  candidate KO generation pipeline

### Milestone M5 — Skill Runtime Composition

- Tasks: BI-IMPL-029, BI-IMPL-030 integrated with prior skills
- Outcome: progressive skill loading and multi-skill execution

### Milestone M6 — Evaluation and Certification Harness

- Tasks: BI-IMPL-035 to BI-IMPL-039
- Outcome: benchmark execution, rubric scoring, regression, certification packet

### Milestone M7 — Filmnet Pilot

- Tasks: BI-IMPL-040 to BI-IMPL-044
- Outcome: first Filmnet-connected BI pilot with governed knowledge outputs

## Definition of Done for MVP

The BI MVP is done when:

- the profile boots in Hermes with correct structure and config layering
- progressive skill loading works for the core discovery and knowledge skills
- read-only Brain access works
- read-only database discovery works on unknown sources
- glossary, entity, and rule discovery produce structured artifacts
- evidence and confidence scoring exist
- Candidate KO packages can be validated and submitted to Workspace
- the functional benchmark harness can run core scenarios
- no direct Brain writes or production data writes occur

## Definition of Done for Production

The BI production release is done when:

- all MVP criteria are satisfied
- regression suite and certification artifacts are operational
- benchmark scores meet BI-004 production thresholds
- MCP adapters are stable and least-privilege reviewed
- Filmnet source inventory and Brain integration are validated
- first Filmnet discovery pass is complete
- first Filmnet Candidate KO batch is successfully submitted
- Filmnet benchmark validation passes with stakeholder review
- rollback paths are tested and documented
- operational logging, auditability, and maintenance ownership are in place
