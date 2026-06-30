# BI-003 — Business Intelligence Skill Catalog

**Document type:** Normative Skill-Catalog Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Skills

## Abstract

This document defines the complete reusable Skill ecosystem of the Business
Intelligence specialist. It specifies the bounded Skill library required for a
senior BI specialist operating in the HOR ecosystem, including Skill purpose,
inputs, outputs, dependencies, Brain requirements, tool requirements, expected
artifacts, knowledge contribution behavior, failure modes, validation rules,
quality metrics, complexity, and reuse posture. BI-003 is not implementation,
prompt text, or `SKILL.md` content. It is the canonical architectural catalog
from which future BI Skills are implemented.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

Any BI skill implementation claiming conformance MUST satisfy:

- HOR-014
- BI-001
- BI-002
- the Skill definitions and boundaries in this document

## Normative References

- HOR-005 — tool architecture
- HOR-012 — specialist capability matrix
- HOR-013 — specialist knowledge acquisition framework
- HOR-014 — skill architecture specification
- BI-001 — Business Intelligence Specialist Specification
- BI-002 — Reference Implementation Architecture
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage and Workspace structure

## Scope

This document specifies the BI specialist's reusable Skill catalog.

In scope:

- Skill categories
- Skill boundaries
- Skill dependencies
- expected artifacts
- knowledge-production posture
- quality and validation rules

Out of scope:

- source code
- prompts
- `SKILL.md` files
- SOUL content
- MCP implementation details beyond architectural dependence

## Catalog Principles

The BI Skill catalog MUST satisfy the following:

1. Every Skill MUST have one clear primary responsibility.
2. No Skill SHOULD become so large that it behaves like a specialist by itself.
3. Skills MUST compose naturally through explicit dependencies.
4. Overlap among Skills MUST be minimized.
5. Knowledge-producing Skills MUST integrate with Workspace and OBA governance.
6. Tool requirements MUST remain least-privilege and role-appropriate.

## Category Overview

The BI Skill ecosystem is organized into:

- Database Intelligence
- Business Intelligence
- Analytics
- Statistics
- Knowledge Engineering
- Reporting
- Forecasting
- Visualization
- Governance
- Brain Synchronization
- Executive Communication

## Skill Definition Format

Every Skill in this catalog is defined by:

- Name
- Purpose
- Responsibilities
- Trigger conditions
- Inputs
- Outputs
- Required Brain knowledge
- Required external knowledge
- Required tools
- Required MCP servers
- Dependencies
- Expected artifacts
- Knowledge produced
- Candidate KOs produced
- Failure modes
- Validation rules
- Quality metrics
- Estimated complexity
- Reusability score

Reusability score is expressed on a 1–5 scale:

- `1` = narrow and implementation-local
- `3` = reusable within BI deployments
- `5` = broadly reusable across organizations and specialists

Estimated complexity is expressed as:

- `low`
- `medium`
- `high`
- `very-high`

---

## 1. Database Intelligence

### 1.1 Database Discovery

- **Purpose:** identify and classify an unknown database as an analytical source
  and establish the initial discovery boundary
- **Responsibilities:** source profiling, schema inventory entry points,
  environment identification, ownership hint capture
- **Trigger conditions:** new database, unknown source, onboarding, migration
- **Inputs:** connection metadata, source identifiers, environment metadata
- **Outputs:** database profile, discovery scope
- **Required Brain knowledge:** known systems, owners, prior data-source claims
- **Required external knowledge:** database metadata, environment descriptors
- **Required tools:** read-only metadata inspection
- **Required MCP servers:** database metadata MCP, Brain MCP
- **Dependencies:** Brain Search
- **Expected artifacts:** source inventory, boundary notes
- **Knowledge produced:** source classification, ownership hints
- **Candidate KOs produced:** data-source entities, ownership claims
- **Failure modes:** inaccessible source, ambiguous environment, stale metadata
- **Validation rules:** source identity confirmed, access posture read-only,
  naming and ownership reconciled where possible
- **Quality metrics:** discovery completeness, source classification accuracy
- **Estimated complexity:** medium
- **Reusability score:** 5

### 1.2 Schema Discovery

- **Purpose:** enumerate schemas, tables, views, and structural boundaries
- **Responsibilities:** schema scanning, object inventory, structural mapping
- **Trigger conditions:** after Database Discovery, schema changes
- **Inputs:** database catalogs, system metadata
- **Outputs:** schema inventory
- **Required Brain knowledge:** known domain mappings, prior schema notes
- **Required external knowledge:** live catalog metadata
- **Required tools:** read-only schema inspection
- **Required MCP servers:** database metadata MCP
- **Dependencies:** Database Discovery
- **Expected artifacts:** schema map, object inventory
- **Knowledge produced:** database structure knowledge
- **Candidate KOs produced:** table/view entities where warranted
- **Failure modes:** incomplete permissions, hidden schemas, vendor quirks
- **Validation rules:** object counts consistent, critical schemas identified
- **Quality metrics:** schema coverage, inventory correctness
- **Estimated complexity:** medium
- **Reusability score:** 5

### 1.3 Relationship Discovery

- **Purpose:** discover explicit and implicit relationships across structures
- **Responsibilities:** FK mapping, soft-key inference, dependency analysis
- **Trigger conditions:** schema profiling, lineage, domain modeling
- **Inputs:** schema metadata, naming patterns, sample structural statistics
- **Outputs:** relationship candidates
- **Required Brain knowledge:** existing entity and relationship claims
- **Required external knowledge:** schema details, constraint metadata
- **Required tools:** metadata inspection, structural comparison
- **Required MCP servers:** database metadata MCP, Brain MCP
- **Dependencies:** Schema Discovery, Entity Discovery
- **Expected artifacts:** relationship map
- **Knowledge produced:** structural dependency knowledge
- **Candidate KOs produced:** relationship candidates, lineage claims
- **Failure modes:** missing foreign keys, overloaded identifiers, false joins
- **Validation rules:** explicit constraints preferred; inferred relationships
  flagged as inferred until corroborated
- **Quality metrics:** relationship precision, false-positive rate
- **Estimated complexity:** high
- **Reusability score:** 5

### 1.4 Enum Discovery

- **Purpose:** identify and interpret enumerated state systems
- **Responsibilities:** enum value extraction, status taxonomy mapping, semantic
  interpretation
- **Trigger conditions:** lifecycle analysis, KPI ambiguity, business-rule review
- **Inputs:** columns, lookup tables, code or config references
- **Outputs:** enum catalog
- **Required Brain knowledge:** glossary entries, state-machine claims
- **Required external knowledge:** schema, config, code/contract refs
- **Required tools:** metadata inspection, repository inspection
- **Required MCP servers:** database metadata MCP, repository MCP
- **Dependencies:** Schema Discovery, Business Glossary Builder
- **Expected artifacts:** enum registry
- **Knowledge produced:** lifecycle semantics
- **Candidate KOs produced:** glossary entries, business-rule claims
- **Failure modes:** undocumented values, mixed semantics, obsolete codes
- **Validation rules:** enum meanings cross-checked with usage or docs
- **Quality metrics:** enum coverage, semantic correctness
- **Estimated complexity:** medium
- **Reusability score:** 5

### 1.5 Stored Procedure Discovery

- **Purpose:** discover procedural logic affecting data semantics
- **Responsibilities:** identify procedures, classify business significance,
  detect hidden transformations
- **Trigger conditions:** opaque derived metrics, legacy systems
- **Inputs:** procedure definitions, metadata, invocation references
- **Outputs:** procedural logic summaries
- **Required Brain knowledge:** existing source-of-truth claims, system owners
- **Required external knowledge:** procedure text, dependency metadata
- **Required tools:** code or definition readers
- **Required MCP servers:** database MCP, repository MCP if mirrored
- **Dependencies:** Database Discovery, Business Rule Discovery
- **Expected artifacts:** procedure catalog
- **Knowledge produced:** hidden transformation logic
- **Candidate KOs produced:** rule claims, lineage updates
- **Failure modes:** inaccessible procedure text, vendor-specific syntax
- **Validation rules:** business-impacting logic isolated from purely technical
  maintenance logic
- **Quality metrics:** relevant-procedure capture rate
- **Estimated complexity:** high
- **Reusability score:** 4

### 1.6 View Analysis

- **Purpose:** interpret views and materialized views as semantic abstractions
- **Responsibilities:** dependency tracing, grain analysis, semantic naming
  interpretation
- **Trigger conditions:** report generation, warehouse exploration, KPI lineage
- **Inputs:** view definitions, metadata, source references
- **Outputs:** view semantics summary
- **Required Brain knowledge:** known KPIs, known systems, prior lineage claims
- **Required external knowledge:** SQL definitions, catalogs
- **Required tools:** read-only query-definition inspection
- **Required MCP servers:** database MCP
- **Dependencies:** Schema Discovery, Relationship Discovery
- **Expected artifacts:** view lineage notes
- **Knowledge produced:** derived-source understanding
- **Candidate KOs produced:** lineage claims, data-dictionary entries
- **Failure modes:** nested view complexity, stale definitions
- **Validation rules:** source tables and grain identified before semantic use
- **Quality metrics:** lineage completeness, semantic correctness
- **Estimated complexity:** high
- **Reusability score:** 5

### 1.7 Data Contract Discovery

- **Purpose:** discover interface-level data contracts that constrain BI meaning
- **Responsibilities:** contract extraction, field semantics, producer-consumer
  context
- **Trigger conditions:** API-driven metrics, event pipelines, contract changes
- **Inputs:** OpenAPI, GraphQL, protobuf, repository schemas
- **Outputs:** contract summaries
- **Required Brain knowledge:** system entities, ownership mappings
- **Required external knowledge:** contract definitions
- **Required tools:** read-only contract inspection
- **Required MCP servers:** repository MCP, contract MCP
- **Dependencies:** Database Discovery, Business Rule Discovery
- **Expected artifacts:** contract inventory
- **Knowledge produced:** field and event contract semantics
- **Candidate KOs produced:** data-contract entities, dependency claims
- **Failure modes:** undocumented changes, partial coverage
- **Validation rules:** contract fields aligned with source usage where possible
- **Quality metrics:** contract coverage, semantic consistency
- **Estimated complexity:** medium
- **Reusability score:** 5

---

## 2. Business Intelligence

### 2.1 Business Rule Discovery

- **Purpose:** identify rules that shape business meaning and metric behavior
- **Responsibilities:** rule extraction from systems, code, docs, and observed
  data behavior
- **Trigger conditions:** metric ambiguity, lifecycle reconstruction, RCA
- **Inputs:** enums, contracts, schema findings, docs, Brain context
- **Outputs:** rule candidates
- **Required Brain knowledge:** glossary, lifecycle claims, prior rule claims
- **Required external knowledge:** code, docs, system behavior evidence
- **Required tools:** repository inspection, Brain search
- **Required MCP servers:** Brain MCP, repository MCP, database MCP
- **Dependencies:** Enum Discovery, Data Contract Discovery
- **Expected artifacts:** rule summaries, validation questions
- **Knowledge produced:** business semantics
- **Candidate KOs produced:** claim candidates, evidence references
- **Failure modes:** implicit policy, conflicting docs, stale rules
- **Validation rules:** cross-source corroboration required for high-confidence
  rules
- **Quality metrics:** rule correctness, business usefulness
- **Estimated complexity:** high
- **Reusability score:** 5

### 2.2 Metric Discovery

- **Purpose:** identify metrics already present or implied in the organization
- **Responsibilities:** metric inventory, synonym clustering, source mapping
- **Trigger conditions:** onboarding, reporting, KPI audits
- **Inputs:** dashboards, reports, warehouses, Brain, docs
- **Outputs:** metric registry candidates
- **Required Brain knowledge:** KPI claims, glossary terms, ownership
- **Required external knowledge:** dashboard catalogs, warehouse outputs
- **Required tools:** Brain search, metadata inspection
- **Required MCP servers:** Brain MCP, analytics/dashboard MCP, database MCP
- **Dependencies:** Database Discovery, Business Glossary Builder
- **Expected artifacts:** metric inventory
- **Knowledge produced:** metric catalog knowledge
- **Candidate KOs produced:** metric entities, ownership claims
- **Failure modes:** duplicate names, conflicting semantics
- **Validation rules:** synonyms normalized; source-of-truth posture noted
- **Quality metrics:** metric coverage, duplication detection quality
- **Estimated complexity:** medium
- **Reusability score:** 5

### 2.3 KPI Definition

- **Purpose:** define or refine canonical KPI semantics
- **Responsibilities:** formula meaning, grain, source-of-truth, freshness,
  caveats
- **Trigger conditions:** executive requests, metric conflict, new KPI proposal
- **Inputs:** metric inventory, source evidence, business rules
- **Outputs:** KPI definition artifact
- **Required Brain knowledge:** glossary, prior KPI claims, ownership
- **Required external knowledge:** source data, docs, contracts
- **Required tools:** Brain search, read-only data access
- **Required MCP servers:** Brain MCP, database MCP
- **Dependencies:** Metric Discovery, Business Rule Discovery, Confidence Scoring
- **Expected artifacts:** KPI definitions, metric cards
- **Knowledge produced:** canonical KPI semantics
- **Candidate KOs produced:** KPI claims, glossary updates
- **Failure modes:** conflicting owners, weak lineage, low freshness
- **Validation rules:** formula meaning and source-of-truth must be explicit
- **Quality metrics:** semantic consistency, stakeholder acceptance
- **Estimated complexity:** high
- **Reusability score:** 5

### 2.4 Revenue Analysis

- **Purpose:** analyze revenue behavior and causal drivers
- **Responsibilities:** revenue segmentation, failure analysis, source-of-truth
  alignment
- **Trigger conditions:** revenue questions, anomaly alerts, planning cycles
- **Inputs:** transactions, billing states, acquisition segments, KPI defs
- **Outputs:** revenue analysis package
- **Required Brain knowledge:** revenue glossary, product and payment systems
- **Required external knowledge:** financial or billing evidence within scope
- **Required tools:** read-only data access, Brain search
- **Required MCP servers:** database MCP, Brain MCP
- **Dependencies:** KPI Definition, Cohort Analysis, Root Cause Analysis
- **Expected artifacts:** revenue report, risk notes
- **Knowledge produced:** revenue trend interpretations
- **Candidate KOs produced:** if durable source-of-truth or rule clarifications
  emerge
- **Failure modes:** reconciliation mismatch, stale finance-aligned sources
- **Validation rules:** must distinguish cash-like, recognized, net, or gross
  semantics
- **Quality metrics:** semantic correctness, explanatory usefulness
- **Estimated complexity:** high
- **Reusability score:** 4

### 2.5 Data Quality Assessment

- **Purpose:** determine whether evidence is trustworthy enough for BI use
- **Responsibilities:** freshness checking, completeness checks, anomaly in source
  fidelity, contradiction detection
- **Trigger conditions:** all high-value analyses, source drift, broken metrics
- **Inputs:** source metadata, recent loads, validation outputs
- **Outputs:** quality posture assessment
- **Required Brain knowledge:** freshness contracts, prior incidents
- **Required external knowledge:** load status, data integrity signals
- **Required tools:** metadata inspection, observability read where permitted
- **Required MCP servers:** database MCP, observability MCP, Brain MCP
- **Dependencies:** Database Discovery, Confidence Scoring
- **Expected artifacts:** data quality report
- **Knowledge produced:** quality and freshness findings
- **Candidate KOs produced:** freshness claim updates, lessons learned
- **Failure modes:** invisible source lag, misleading dashboard cache
- **Validation rules:** quality issues must be separated from business issues
- **Quality metrics:** freshness detection accuracy, false-positive rate
- **Estimated complexity:** medium
- **Reusability score:** 5

---

## 3. Analytics

### 3.1 Retention Analysis

- **Purpose:** explain continuity and churn behavior over time
- **Responsibilities:** retention slicing, churn classification, reactivation
  interpretation
- **Trigger conditions:** churn, retention, or subscriber questions
- **Inputs:** lifecycle events, cohorts, states, segments
- **Outputs:** retention analysis package
- **Required Brain knowledge:** lifecycle claims, KPI definitions
- **Required external knowledge:** subscriber and usage evidence
- **Required tools:** read-only data access
- **Required MCP servers:** database MCP, Brain MCP
- **Dependencies:** Cohort Analysis, KPI Definition
- **Expected artifacts:** retention report
- **Knowledge produced:** durable retention pattern knowledge where warranted
- **Candidate KOs produced:** pattern claims, lifecycle clarifications
- **Failure modes:** mixed lifecycle semantics, incomplete cohorts
- **Validation rules:** cohort and retention definitions explicit
- **Quality metrics:** cohort integrity, explanation quality
- **Estimated complexity:** high
- **Reusability score:** 5

### 3.2 Cohort Analysis

- **Purpose:** compare grouped behavioral trajectories over time
- **Responsibilities:** cohort construction, temporal comparison, segment
  interpretation
- **Trigger conditions:** onboarding, retention, conversion analysis
- **Inputs:** time-indexed entity activity, cohort rules
- **Outputs:** cohort comparison artifacts
- **Required Brain knowledge:** cohort definitions, entity lifecycle context
- **Required external knowledge:** historical event or transaction data
- **Required tools:** read-only data access
- **Required MCP servers:** database MCP
- **Dependencies:** KPI Definition, Entity Discovery
- **Expected artifacts:** cohort tables, cohort narratives
- **Knowledge produced:** cohort behavior interpretations
- **Candidate KOs produced:** if stable cohort definitions or observations
  deserve capture
- **Failure modes:** inconsistent cohort anchoring, missing time windows
- **Validation rules:** cohort anchor and observation window explicit
- **Quality metrics:** cohort repeatability, explanatory clarity
- **Estimated complexity:** medium
- **Reusability score:** 5

### 3.3 Funnel Analysis

- **Purpose:** understand staged conversion behavior
- **Responsibilities:** stage definition, drop-off analysis, bottleneck
  identification
- **Trigger conditions:** acquisition, subscription, activation, checkout studies
- **Inputs:** stage events, transitions, business process definition
- **Outputs:** funnel report
- **Required Brain knowledge:** process models, event semantics
- **Required external knowledge:** event and transition data
- **Required tools:** read-only data access
- **Required MCP servers:** database MCP, Brain MCP
- **Dependencies:** Business Rule Discovery, KPI Definition
- **Expected artifacts:** funnel map, conversion analysis
- **Knowledge produced:** conversion and bottleneck insights
- **Candidate KOs produced:** process clarification claims where durable
- **Failure modes:** ambiguous stages, duplicate events, tracking gaps
- **Validation rules:** stage boundaries explicit and business-correct
- **Quality metrics:** stage-definition correctness, bottleneck usefulness
- **Estimated complexity:** medium
- **Reusability score:** 5

### 3.4 Experiment Analysis

- **Purpose:** interpret experiment outcomes responsibly
- **Responsibilities:** treatment/control comparison, effect interpretation,
  validity caveats
- **Trigger conditions:** A/B or rollout analysis
- **Inputs:** experiment definitions, outcome metrics, segmentation
- **Outputs:** experiment analysis package
- **Required Brain knowledge:** experiment ownership, KPI definitions
- **Required external knowledge:** experiment data, rollout context
- **Required tools:** read-only data access
- **Required MCP servers:** database MCP, analytics MCP
- **Dependencies:** Statistics Validation, KPI Definition
- **Expected artifacts:** experiment review
- **Knowledge produced:** experiment interpretation knowledge
- **Candidate KOs produced:** lessons learned where durable
- **Failure modes:** invalid cohorts, power issues, instrumentation drift
- **Validation rules:** effect claims must include significance and caveats where
  relevant
- **Quality metrics:** causal caution quality, correctness of interpretation
- **Estimated complexity:** high
- **Reusability score:** 4

### 3.5 Anomaly Detection

- **Purpose:** detect and frame unusual metric behavior
- **Responsibilities:** baseline comparison, materiality assessment, first-pass
  cause framing
- **Trigger conditions:** scheduled monitoring, alert thresholds, unusual trends
- **Inputs:** metric history, thresholds, context signals
- **Outputs:** anomaly package
- **Required Brain knowledge:** KPI definitions, prior incidents, seasonality
  notes
- **Required external knowledge:** current and historical values
- **Required tools:** read-only data access, optional observability reads
- **Required MCP servers:** database MCP, Brain MCP, optional observability MCP
- **Dependencies:** KPI Definition, Root Cause Analysis, Confidence Scoring
- **Expected artifacts:** anomaly alert or investigation note
- **Knowledge produced:** anomaly history and threshold knowledge
- **Candidate KOs produced:** recurring anomaly pattern claims, lessons
- **Failure modes:** noisy baselines, stale signals, over-alerting
- **Validation rules:** anomaly significance and baseline explicit
- **Quality metrics:** precision, false-positive rate, detection latency
- **Estimated complexity:** high
- **Reusability score:** 5

---

## 4. Statistics

### 4.1 Confidence Scoring

- **Purpose:** assign explicit confidence to findings and knowledge proposals
- **Responsibilities:** evidence weighting, uncertainty framing, contradiction
  penalties
- **Trigger conditions:** all high-value outputs, Candidate KO generation
- **Inputs:** evidence set, source authority, recency, corroboration
- **Outputs:** confidence assessment
- **Required Brain knowledge:** prior claims, authority context
- **Required external knowledge:** current evidence set
- **Required tools:** Brain search, metadata inspection
- **Required MCP servers:** Brain MCP, relevant source MCPs
- **Dependencies:** Evidence Collection, Data Quality Assessment
- **Expected artifacts:** confidence note, confidence fields
- **Knowledge produced:** confidence-calibrated output metadata
- **Candidate KOs produced:** none directly
- **Failure modes:** false certainty, under-calibration, missing contradiction
  handling
- **Validation rules:** uncertainty visible; unknowns not hidden
- **Quality metrics:** calibration accuracy, overconfidence rate
- **Estimated complexity:** medium
- **Reusability score:** 5

### 4.2 Forecasting

- **Purpose:** generate bounded predictive views
- **Responsibilities:** baseline selection, scenario framing, assumption
  discipline
- **Trigger conditions:** planning, projection, risk analysis
- **Inputs:** historical time series, validated KPI definitions, scenarios
- **Outputs:** forecast package
- **Required Brain knowledge:** business context, known seasonality, strategic
  constraints
- **Required external knowledge:** historical series, events affecting trend
- **Required tools:** read-only data access, analytical runtime
- **Required MCP servers:** database MCP, Brain MCP
- **Dependencies:** KPI Definition, Confidence Scoring
- **Expected artifacts:** forecast report, scenario table
- **Knowledge produced:** durable assumptions or forecast methodology notes where
  warranted
- **Candidate KOs produced:** lessons or methodology claims if validated
- **Failure modes:** weak historical basis, hidden structural breaks
- **Validation rules:** assumptions explicit, confidence bands explicit
- **Quality metrics:** forecast usefulness, calibration, assumption clarity
- **Estimated complexity:** high
- **Reusability score:** 4

---

## 5. Knowledge Engineering

### 5.1 Business Glossary Builder

- **Purpose:** build and normalize business terminology
- **Responsibilities:** term extraction, synonym mapping, canonical naming
- **Trigger conditions:** onboarding, ambiguity, glossary gaps
- **Inputs:** docs, Brain, code, dashboards, interviews
- **Outputs:** glossary candidates
- **Required Brain knowledge:** existing glossary and claims
- **Required external knowledge:** role-relevant documents and system language
- **Required tools:** Brain search, repository inspection
- **Required MCP servers:** Brain MCP, repository MCP
- **Dependencies:** Business Rule Discovery, Entity Discovery
- **Expected artifacts:** glossary entries, term maps
- **Knowledge produced:** normalized terminology
- **Candidate KOs produced:** glossary-related claims or entities
- **Failure modes:** synonym collisions, stale terminology
- **Validation rules:** term meaning scoped to domain and source
- **Quality metrics:** terminology consistency, ambiguity reduction
- **Estimated complexity:** medium
- **Reusability score:** 5

### 5.2 Data Dictionary Builder

- **Purpose:** map structural fields to business meaning
- **Responsibilities:** field semantics, ownership hints, usage notes
- **Trigger conditions:** schema onboarding, metric ambiguity
- **Inputs:** schema, docs, code, Brain context
- **Outputs:** data dictionary candidates
- **Required Brain knowledge:** known entities, glossary, source ownership
- **Required external knowledge:** schema and code artifacts
- **Required tools:** metadata inspection, repository inspection
- **Required MCP servers:** database MCP, repository MCP, Brain MCP
- **Dependencies:** Schema Discovery, Business Glossary Builder
- **Expected artifacts:** data dictionary draft
- **Knowledge produced:** field-level semantics
- **Candidate KOs produced:** entity or claim candidates where durable
- **Failure modes:** overloaded columns, hidden transformations
- **Validation rules:** field meaning corroborated across usage contexts
- **Quality metrics:** field coverage, semantic precision
- **Estimated complexity:** high
- **Reusability score:** 5

### 5.3 Entity Discovery

- **Purpose:** identify business and system entities relevant to BI
- **Responsibilities:** entity extraction, canonical naming, relevance mapping
- **Trigger conditions:** onboarding, new domain exploration
- **Inputs:** Brain, schema, docs, contracts
- **Outputs:** entity candidates
- **Required Brain knowledge:** existing entity set
- **Required external knowledge:** source-specific terminology
- **Required tools:** Brain search, metadata inspection
- **Required MCP servers:** Brain MCP, database MCP, repository MCP
- **Dependencies:** Database Discovery, Business Glossary Builder
- **Expected artifacts:** entity inventory
- **Knowledge produced:** entity model enrichment
- **Candidate KOs produced:** entity candidates
- **Failure modes:** duplicate entities, ambiguous naming
- **Validation rules:** dedup against Brain before proposing new entity
- **Quality metrics:** dedup quality, entity coverage
- **Estimated complexity:** medium
- **Reusability score:** 5

### 5.4 Relationship Extraction

- **Purpose:** convert discovered structural or semantic links into governed
  relationship candidates
- **Responsibilities:** map links to relationship semantics, direction, and
  confidence
- **Trigger conditions:** lineage, ownership, lifecycle, or process discovery
- **Inputs:** entity candidates, relationship evidence
- **Outputs:** relationship candidates
- **Required Brain knowledge:** relationship vocabularies, existing graph
- **Required external knowledge:** relationship evidence sources
- **Required tools:** Brain search, source inspection
- **Required MCP servers:** Brain MCP, relevant source MCPs
- **Dependencies:** Relationship Discovery, Entity Discovery
- **Expected artifacts:** relationship graph draft
- **Knowledge produced:** reusable graph structure
- **Candidate KOs produced:** relationship candidates
- **Failure modes:** wrong direction, wrong relationship type
- **Validation rules:** type and direction justified explicitly
- **Quality metrics:** graph correctness, connection usefulness
- **Estimated complexity:** high
- **Reusability score:** 5

### 5.5 Knowledge Gap Detection

- **Purpose:** identify unresolved unknowns and model incompleteness
- **Responsibilities:** track missing evidence, open questions, contradictions
- **Trigger conditions:** every incomplete investigation
- **Inputs:** analysis state, conflicting findings, missing source access
- **Outputs:** gap inventory
- **Required Brain knowledge:** prior open questions, unresolved claims
- **Required external knowledge:** current analysis context
- **Required tools:** Brain search
- **Required MCP servers:** Brain MCP
- **Dependencies:** all major discovery and validation skills
- **Expected artifacts:** gap list, escalation cues
- **Knowledge produced:** gap knowledge and uncertainty posture
- **Candidate KOs produced:** knowledge-gap claims if the ontology permits
- **Failure modes:** hidden uncertainty, untracked assumptions
- **Validation rules:** every major blocked uncertainty recorded explicitly
- **Quality metrics:** gap capture rate, confidence-calibration support
- **Estimated complexity:** low
- **Reusability score:** 5

### 5.6 Brain Search

- **Purpose:** retrieve governed BI-relevant organizational context
- **Responsibilities:** query formulation, result interpretation, contextual
  retrieval
- **Trigger conditions:** nearly every substantive BI task
- **Inputs:** business question, source identifiers, entity names
- **Outputs:** relevant Brain context
- **Required Brain knowledge:** n/a, this is the access skill itself
- **Required external knowledge:** task context
- **Required tools:** Brain retrieval
- **Required MCP servers:** Brain MCP
- **Dependencies:** none
- **Expected artifacts:** search context package
- **Knowledge produced:** none directly
- **Candidate KOs produced:** none directly
- **Failure modes:** weak recall, ambiguous hits, stale knowledge
- **Validation rules:** uncertainty noted when Brain context is insufficient
- **Quality metrics:** retrieval relevance, context usefulness
- **Estimated complexity:** low
- **Reusability score:** 5

---

## 6. Reporting

### 6.1 Root Cause Analysis

- **Purpose:** produce structured analytical diagnosis for meaningful deviations
- **Responsibilities:** hypothesis ranking, evidence synthesis, cause framing
- **Trigger conditions:** incidents, anomalies, executive questions
- **Inputs:** metrics, source evidence, context events
- **Outputs:** RCA package
- **Required Brain knowledge:** prior incidents, KPI definitions, system context
- **Required external knowledge:** current evidence from sources
- **Required tools:** Brain search, read-only data access
- **Required MCP servers:** Brain MCP, database MCP, optional observability MCP
- **Dependencies:** Evidence Collection, Confidence Scoring, Anomaly Detection
- **Expected artifacts:** RCA report, follow-up recommendations
- **Knowledge produced:** reusable incident interpretation where durable
- **Candidate KOs produced:** lessons learned, rule clarifications
- **Failure modes:** false causal certainty, omitted hypothesis
- **Validation rules:** alternatives considered and confidence explicit
- **Quality metrics:** explanatory quality, causal caution quality
- **Estimated complexity:** high
- **Reusability score:** 5

### 6.2 Executive Summary

- **Purpose:** communicate validated BI findings to executive audiences
- **Responsibilities:** concise synthesis, emphasis on decision-relevant meaning
- **Trigger conditions:** executive asks, scheduled reporting
- **Inputs:** validated analyses, KPI posture, confidence
- **Outputs:** executive brief
- **Required Brain knowledge:** strategic context, executive terminology
- **Required external knowledge:** completed analyses
- **Required tools:** reporting artifact generation
- **Required MCP servers:** Brain MCP, optional reporting MCP
- **Dependencies:** KPI Definition, Root Cause Analysis, Confidence Scoring
- **Expected artifacts:** executive brief, board-ready summary
- **Knowledge produced:** durable summary knowledge only if policy requires
- **Candidate KOs produced:** usually none directly
- **Failure modes:** oversimplification, hidden caveats
- **Validation rules:** summary must preserve material caveats and evidence
- **Quality metrics:** executive usefulness, clarity, traceability
- **Estimated complexity:** medium
- **Reusability score:** 5

### 6.3 Dashboard Recommendation

- **Purpose:** recommend dashboard structures aligned with business questions
- **Responsibilities:** metric grouping, audience fit, explanatory layout
- **Trigger conditions:** dashboard redesign, reporting gaps
- **Inputs:** business questions, KPI definitions, audience profile
- **Outputs:** dashboard recommendation package
- **Required Brain knowledge:** KPI claims, audience context, known reporting
  pain
- **Required external knowledge:** current dashboard catalog, usage context
- **Required tools:** reporting artifact generation
- **Required MCP servers:** Brain MCP, analytics/dashboard MCP
- **Dependencies:** KPI Definition, Executive Summary
- **Expected artifacts:** dashboard spec, metric grouping notes
- **Knowledge produced:** reporting and catalog knowledge where durable
- **Candidate KOs produced:** dashboard catalog entries if governed
- **Failure modes:** metric overload, role mismatch
- **Validation rules:** every recommendation tied to a business question
- **Quality metrics:** usability, metric relevance, executive fit
- **Estimated complexity:** medium
- **Reusability score:** 4

---

## 7. Visualization

### 7.1 SQL Generation

- **Purpose:** produce query candidates aligned with validated analytical intent
- **Responsibilities:** query drafting under semantic constraints
- **Trigger conditions:** evidence retrieval requires tailored querying
- **Inputs:** KPI definitions, schema understanding, business question
- **Outputs:** SQL candidates
- **Required Brain knowledge:** KPI semantics, source notes
- **Required external knowledge:** schema and source specifics
- **Required tools:** analytical query execution surface
- **Required MCP servers:** database MCP
- **Dependencies:** Schema Discovery, KPI Definition, SQL Review
- **Expected artifacts:** query draft
- **Knowledge produced:** none directly
- **Candidate KOs produced:** none directly
- **Failure modes:** grain mismatch, wrong join path, over-selection
- **Validation rules:** generated SQL MUST be reviewed before trusted use
- **Quality metrics:** semantic alignment, review pass rate
- **Estimated complexity:** medium
- **Reusability score:** 4

### 7.2 SQL Review

- **Purpose:** validate SQL for semantic and analytical correctness
- **Responsibilities:** detect misuse of joins, filters, grain, lifecycle, or
  metric semantics
- **Trigger conditions:** hand-written or generated query use
- **Inputs:** query candidate, schema understanding, KPI definition
- **Outputs:** SQL review findings
- **Required Brain knowledge:** KPI and source semantics
- **Required external knowledge:** schema and query context
- **Required tools:** query inspection, optional explain-plan review
- **Required MCP servers:** database MCP, Brain MCP
- **Dependencies:** Schema Discovery, KPI Definition
- **Expected artifacts:** review report, flagged issues
- **Knowledge produced:** query pitfalls and lessons where reusable
- **Candidate KOs produced:** lessons learned if durable
- **Failure modes:** false approval, hidden lifecycle mismatch
- **Validation rules:** query meaning checked before performance tuning
- **Quality metrics:** error-detection rate, false-negative rate
- **Estimated complexity:** high
- **Reusability score:** 5

### 7.3 SQL Optimization

- **Purpose:** improve query efficiency without changing analytical semantics
- **Responsibilities:** detect wasteful structure, recommend safer forms
- **Trigger conditions:** slow but semantically correct queries
- **Inputs:** reviewed SQL, execution hints, source constraints
- **Outputs:** optimization recommendations
- **Required Brain knowledge:** source criticality, acceptable latency
- **Required external knowledge:** query plans, engine specifics
- **Required tools:** explain-plan inspection where allowed
- **Required MCP servers:** database MCP
- **Dependencies:** SQL Review
- **Expected artifacts:** optimization notes
- **Knowledge produced:** performance lessons, engine-specific caveats
- **Candidate KOs produced:** rarely; only durable source-behavior lessons
- **Failure modes:** optimization that changes meaning
- **Validation rules:** semantics preserved before optimization accepted
- **Quality metrics:** latency improvement, semantic preservation
- **Estimated complexity:** medium
- **Reusability score:** 4

---

## 8. Governance

### 8.1 Workspace Validation

- **Purpose:** verify candidate knowledge is ready for governed submission
- **Responsibilities:** completeness, conflict, duplication, supersession checks
- **Trigger conditions:** any Candidate KO generation event
- **Inputs:** candidate package, Brain context, evidence bundle
- **Outputs:** submission-ready or blocked result
- **Required Brain knowledge:** existing related KOs, authority context
- **Required external knowledge:** evidence bundle
- **Required tools:** Brain search, Workspace access
- **Required MCP servers:** Brain MCP, Workspace MCP
- **Dependencies:** Candidate KO Generation, Confidence Scoring
- **Expected artifacts:** validation report
- **Knowledge produced:** none directly
- **Candidate KOs produced:** none directly
- **Failure modes:** missed duplicates, incomplete evidence, wrong domain
- **Validation rules:** every candidate must pass minimum evidence and conflict
  checks
- **Quality metrics:** validation precision, duplicate prevention rate
- **Estimated complexity:** medium
- **Reusability score:** 5

### 8.2 Evidence Collection

- **Purpose:** assemble and preserve evidence for analysis and knowledge
  contribution
- **Responsibilities:** evidence selection, provenance packaging, citation
  discipline
- **Trigger conditions:** all non-trivial outputs
- **Inputs:** source results, Brain context, documents
- **Outputs:** evidence bundle
- **Required Brain knowledge:** prior evidence, authority cues
- **Required external knowledge:** source outputs and documents
- **Required tools:** source retrieval, Brain search
- **Required MCP servers:** Brain MCP, relevant source MCPs
- **Dependencies:** Brain Search
- **Expected artifacts:** evidence packet
- **Knowledge produced:** evidence lineage
- **Candidate KOs produced:** evidence candidates where durable
- **Failure modes:** weak provenance, overreliance on one source
- **Validation rules:** evidence must be attributable and role-appropriate
- **Quality metrics:** provenance completeness, corroboration quality
- **Estimated complexity:** medium
- **Reusability score:** 5

---

## 9. Brain Synchronization

### 9.1 Candidate KO Generation

- **Purpose:** transform durable validated findings into structured candidate
  knowledge
- **Responsibilities:** KO typing, domain placement, evidence attachment,
  confidence packaging
- **Trigger conditions:** durable discovery events
- **Inputs:** validated findings, evidence bundle, relationship context
- **Outputs:** Candidate KO set
- **Required Brain knowledge:** domain and ontology context
- **Required external knowledge:** current validated findings
- **Required tools:** Brain search, Workspace write path
- **Required MCP servers:** Brain MCP, Workspace MCP
- **Dependencies:** Evidence Collection, Confidence Scoring, Workspace Validation
- **Expected artifacts:** candidate package
- **Knowledge produced:** structured candidate knowledge
- **Candidate KOs produced:** entity, claim, relationship, evidence, inference
  candidates as appropriate
- **Failure modes:** wrong KO typing, weak provenance, duplication
- **Validation rules:** every candidate explicitly scoped, evidenced, and
  confidence-marked
- **Quality metrics:** acceptance rate, steward edit rate
- **Estimated complexity:** high
- **Reusability score:** 5

### 9.2 Brain Synchronization

- **Purpose:** coordinate the full transition from validated BI discovery to
  governed knowledge submission
- **Responsibilities:** assemble synchronized submission path, track state,
  preserve traceability
- **Trigger conditions:** candidate-ready findings
- **Inputs:** Candidate KO package, validation report
- **Outputs:** synchronized submission state
- **Required Brain knowledge:** existing KO graph and governance context
- **Required external knowledge:** current candidate payload
- **Required tools:** Brain access, Workspace access
- **Required MCP servers:** Brain MCP, Workspace MCP
- **Dependencies:** Candidate KO Generation, Workspace Validation
- **Expected artifacts:** submission bundle, traceability record
- **Knowledge produced:** synchronization trace
- **Candidate KOs produced:** none beyond candidate set already assembled
- **Failure modes:** submission loss, stale context, approval mismatch
- **Validation rules:** no direct approved-KO write; Workspace state authoritative
- **Quality metrics:** submission success rate, traceability completeness
- **Estimated complexity:** medium
- **Reusability score:** 5

---

## 10. Executive Communication

### 10.1 Executive Reporting

- **Purpose:** provide executive-facing BI communication with preserved caveats
- **Responsibilities:** top-line synthesis, KPI prioritization, confidence
  framing, implication highlighting
- **Trigger conditions:** board prep, CEO/CTO request, scheduled summary
- **Inputs:** validated BI analyses, executive priorities
- **Outputs:** executive reporting artifact
- **Required Brain knowledge:** strategy, glossary, executive context
- **Required external knowledge:** completed analyses and current data
- **Required tools:** reporting artifact generation
- **Required MCP servers:** Brain MCP, optional reporting/delivery MCP
- **Dependencies:** Executive Summary, Revenue Analysis, Forecasting, Root Cause
  Analysis
- **Expected artifacts:** executive report, board brief, KPI strip
- **Knowledge produced:** durable strategic summary knowledge only if governed
- **Candidate KOs produced:** rare; usually indirect through lessons or KPI
  definition changes
- **Failure modes:** oversimplification, overstated certainty, missed caveats
- **Validation rules:** evidence-backed, concise, audience-fit, confidence-explicit
- **Quality metrics:** executive usefulness, accuracy under compression
- **Estimated complexity:** medium
- **Reusability score:** 4

## Catalog Integrity Rules

The BI implementation MUST preserve these catalog invariants:

1. A Skill MUST NOT silently absorb another Skill's responsibility.
2. A Skill MAY depend on another Skill, but dependency direction SHOULD remain
   acyclic where practical.
3. Knowledge-producing Skills MUST integrate with Workspace validation before
   externalizing durable findings as candidate knowledge.
4. SQL-related Skills MUST remain subordinate to business-semantic Skills.
5. Executive Communication Skills MUST NOT become executive-orchestrator
   substitutes.

## Security Considerations

The Skill catalog is read-heavy but touches sensitive organizational knowledge
and source systems. Each Skill MUST inherit least-privilege tool contracts and
MUST NOT widen runtime authority beyond BI-001 and HOR-014 boundaries.

## Operational Impact

Engineering teams implementing BI Skills SHOULD use this catalog as the
decomposition baseline. Deviations SHOULD be justified explicitly in
implementation architecture and certification artifacts.

## Conformance Impact

No BI skill library SHOULD claim canonical BI conformance if it omits major
capability areas from this catalog without documented architectural rationale.

## Closing Position

BI-003 is the canonical design map of the BI specialist's reusable skill
ecosystem. It defines the bounded capability library from which future `SKILL.md`
implementations are derived.
