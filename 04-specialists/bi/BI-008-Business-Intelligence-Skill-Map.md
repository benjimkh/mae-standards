# BI-008 — Business Intelligence Skill Map

**Document type:** Skill Inventory Framework  
**Status:** Draft  
**Version:** 1.0  
**Audience:** BI leads, specialist implementers, skill designers, evaluators

---

## Abstract

This document defines the complete reusable skill inventory for the Filmnet BI
specialist. It does not implement the skills and does not contain `SKILL.md`
content. Its purpose is to identify the eventual skill library, organize it by
domain, define each skill's role, and establish the dependency and rollout order
 needed to build a production BI profile systematically.

The skill map assumes the BI specialist already has a defined role, ontology,
knowledge curriculum, and database knowledge framework. This document translates
that architecture into a reusable capability inventory.

---

## 1. Purpose

The BI specialist must not be implemented as one monolithic agent behavior.

It must be decomposed into narrowly scoped, composable skills so that:

- capability boundaries remain clear
- evaluation becomes objective
- reuse across organizations becomes possible
- implementation can proceed incrementally
- specialist behavior remains specialized rather than generic

This skill map is the master catalog and implementation roadmap for those
skills.

---

## 2. Skill Design Principles

The BI skill inventory follows these principles:

1. one skill should solve one coherent class of BI work
2. skills should compose, not overlap excessively
3. skills should depend on business semantics, not only database access
4. skills should remain reusable beyond Filmnet where practical
5. skill rollout must follow dependency order, not convenience order
6. core read-oriented skills precede report-generation or advisory skills

---

## 3. Skill Domains

The BI skill inventory is grouped into:

- Database Intelligence
- Business Intelligence
- Analytics
- Product Analytics
- Reporting
- Brain and Knowledge
- Communication
- Future Advanced Skills

---

## 4. Database Intelligence Skills

### Skill: Schema Discovery

- **Purpose:** Inventory schemas, tables, views, and core structural objects in
  authorized source systems.
- **Inputs:** database metadata access, source inventory, schema catalogs
- **Outputs:** schema inventory artifacts, object catalogs, source summaries
- **Dependencies:** source inventory and database access posture
- **Required MCP tools:** database metadata access, files, Brain search
- **Required Brain access:** prior source-system KOs and ownership KOs
- **Required databases:** production read replicas, warehouse catalogs, metadata
  stores
- **Complexity:** Medium
- **Priority:** Critical
- **Expected implementation order:** 1
- **Estimated effort:** Medium
- **Evaluation strategy:** run against unknown schemas and measure completeness,
  object classification accuracy, and missed-object rate

### Skill: Relationship Discovery

- **Purpose:** Discover explicit and implicit structural relationships among
  database objects.
- **Inputs:** schema catalogs, FK metadata, naming patterns, lineage hints
- **Outputs:** relationship candidates, confidence-ranked links
- **Dependencies:** Schema Discovery
- **Required MCP tools:** database metadata, repository inspection, Brain search
- **Required Brain access:** entity KOs, prior relationship KOs
- **Required databases:** OLTP, warehouse, lineage-supporting sources
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 3
- **Estimated effort:** Large
- **Evaluation strategy:** compare discovered relationships against curated truth
  sets and false-positive tolerance thresholds

### Skill: Enum Discovery

- **Purpose:** Discover and explain status codes, enumerations, flags, and
  lookup-driven state systems.
- **Inputs:** schema metadata, lookup tables, code hints, object descriptions
- **Outputs:** enum catalogs, status meaning artifacts
- **Dependencies:** Schema Discovery
- **Required MCP tools:** database access, repository inspection, files
- **Required Brain access:** ontology concepts, prior glossary KOs
- **Required databases:** OLTP and operational stores
- **Complexity:** Medium
- **Priority:** Critical
- **Expected implementation order:** 2
- **Estimated effort:** Medium
- **Evaluation strategy:** measure enum coverage, semantic correctness, and
  ambiguity detection

### Skill: Stored Procedure Analysis

- **Purpose:** Analyze stored procedures, functions, and triggers for embedded
  business or data movement logic.
- **Inputs:** procedure definitions, dependency metadata, documentation
- **Outputs:** procedure summaries, hidden-rule candidates, dependency artifacts
- **Dependencies:** Schema Discovery, Relationship Discovery
- **Required MCP tools:** database definition access, repository inspection,
  files
- **Required Brain access:** business-rule KOs, workflow KOs
- **Required databases:** OLTP and legacy systems with procedural logic
- **Complexity:** High
- **Priority:** High
- **Expected implementation order:** 6
- **Estimated effort:** Large
- **Evaluation strategy:** validate extracted meanings against human-reviewed
  interpretations of representative procedures

### Skill: Contract Discovery

- **Purpose:** Identify data contracts, schema contracts, and API-linked data
  definitions connected to database semantics.
- **Inputs:** repository artifacts, API schemas, warehouse docs, contract files
- **Outputs:** contract mappings, source-of-truth and dependency artifacts
- **Dependencies:** Schema Discovery
- **Required MCP tools:** repository access, files, API schema access
- **Required Brain access:** system KOs, domain ownership KOs
- **Required databases:** indirectly, for mapping only
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 5
- **Estimated effort:** Medium
- **Evaluation strategy:** compare discovered contracts to known contract sources
  and measure mapping accuracy

### Skill: Data Ownership Mapping

- **Purpose:** Map tables, schemas, and data domains to authoritative business
  and engineering owners.
- **Inputs:** source inventory, documentation, interviews, prior ownership KOs
- **Outputs:** ownership maps, stewardship candidates
- **Dependencies:** Schema Discovery, Contract Discovery
- **Required MCP tools:** files, repository access, Brain search
- **Required Brain access:** org, team, ownership, system KOs
- **Required databases:** metadata-level only
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 7
- **Estimated effort:** Medium
- **Evaluation strategy:** compare against known ownership maps and unresolved
  ambiguity counts

---

## 5. Business Intelligence Skills

### Skill: KPI Discovery

- **Purpose:** Discover all important KPIs used by Filmnet and map them to
  business concepts, systems, and owners.
- **Inputs:** dashboards, reports, metric tables, interviews, existing Brain
  KOs
- **Outputs:** KPI inventory, candidate KPI definitions, ownership maps
- **Dependencies:** ontology, business glossary, source landscape
- **Required MCP tools:** dashboard access, files, Brain search
- **Required Brain access:** business ontology KOs, glossary KOs, executive
  reporting KOs
- **Required databases:** metric warehouse, semantic layer
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 8
- **Estimated effort:** Large
- **Evaluation strategy:** compare discovered KPI catalog against executive and
  BI-owned source catalogs

### Skill: KPI Validation

- **Purpose:** Validate that KPI definitions, owners, formulas, and reporting
  use are internally consistent.
- **Inputs:** KPI candidates, dashboards, reports, lineage, source definitions
- **Outputs:** validated KPI packages, conflict lists, unresolved gaps
- **Dependencies:** KPI Discovery, Metric Lineage
- **Required MCP tools:** dashboard access, Brain search, files
- **Required Brain access:** KPI KOs, finance and product glossary KOs
- **Required databases:** semantic layer, warehouse
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 11
- **Estimated effort:** Large
- **Evaluation strategy:** measure conflict detection quality and consistency
  against steward-reviewed KPI truth

### Skill: KPI Definition

- **Purpose:** Produce canonical KPI definitions in business language with
  ownership, grain, and caveats.
- **Inputs:** validated KPI findings, ontology concepts, business rules
- **Outputs:** KPI definition artifacts, definition candidates for Brain
- **Dependencies:** KPI Discovery, KPI Validation
- **Required MCP tools:** Brain search, files, dashboard access
- **Required Brain access:** ontology, glossary, KPI KOs
- **Required databases:** semantic layer and reference metric tables
- **Complexity:** Medium
- **Priority:** Critical
- **Expected implementation order:** 12
- **Estimated effort:** Medium
- **Evaluation strategy:** executive and BI review of clarity, correctness, and
  ambiguity rate

### Skill: Metric Lineage

- **Purpose:** Trace a metric from executive language down to source events,
  transformations, and business concepts.
- **Inputs:** KPI definitions, warehouse models, source mappings, contracts
- **Outputs:** lineage maps, dependency summaries, risk notes
- **Dependencies:** Schema Discovery, Relationship Discovery, Contract Discovery
- **Required MCP tools:** database access, repository access, files, Brain
  search
- **Required Brain access:** ontology KOs, source-of-truth KOs
- **Required databases:** warehouse, source systems, semantic layer
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 10
- **Estimated effort:** Large
- **Evaluation strategy:** lineage completeness and correctness versus curated
  metric trails

### Skill: Executive Metrics

- **Purpose:** Build the business understanding layer around executive scorecard
  metrics.
- **Inputs:** board packs, executive dashboards, KPI catalog, finance and growth
  definitions
- **Outputs:** executive metric summaries, ambiguity notes, executive-facing
  concept maps
- **Dependencies:** KPI Definition, Executive Reporting
- **Required MCP tools:** dashboard access, files, Brain search
- **Required Brain access:** executive reporting KOs, KPI KOs, finance KOs
- **Required databases:** semantic layer
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 20
- **Estimated effort:** Medium
- **Evaluation strategy:** executive stakeholder review of relevance and
  business correctness

---

## 6. Analytics Skills

### Skill: Funnel Analysis

- **Purpose:** Analyze multi-step conversion behavior across defined customer or
  subscriber journeys.
- **Inputs:** event flows, conversion definitions, segmentation filters
- **Outputs:** funnel summaries, drop-off diagnostics, stage conversion findings
- **Dependencies:** ontology, KPI Definition, event understanding
- **Required MCP tools:** database access, dashboard access, Brain search
- **Required Brain access:** journey KOs, lifecycle KOs, KPI KOs
- **Required databases:** event warehouse, conversion tables
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 14
- **Estimated effort:** Medium
- **Evaluation strategy:** benchmark against known funnel cases and stage
  interpretation accuracy

### Skill: Cohort Analysis

- **Purpose:** Analyze time-based performance of customer, subscriber, or
  behavioral cohorts.
- **Inputs:** cohort definitions, lifecycle data, retention or revenue metrics
- **Outputs:** cohort performance artifacts, comparison summaries
- **Dependencies:** KPI Definition, Retention concepts, Customer Lifecycle
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** retention KOs, lifecycle KOs, KPI KOs
- **Required databases:** warehouse, subscription history, activity tables
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 15
- **Estimated effort:** Medium
- **Evaluation strategy:** measure cohort accuracy and interpretation quality
  against known benchmark analyses

### Skill: Churn Analysis

- **Purpose:** Diagnose the drivers, segments, and patterns of subscriber loss.
- **Inputs:** churn definitions, renewal and cancellation data, engagement
  signals
- **Outputs:** churn driver hypotheses, churn segmentation findings, risk notes
- **Dependencies:** KPI Definition, Cohort Analysis, Customer Lifecycle, Churn
  ontology
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** churn KOs, retention KOs, customer lifecycle KOs
- **Required databases:** subscriptions, payments, engagement warehouse
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 17
- **Estimated effort:** Large
- **Evaluation strategy:** compare root-cause quality and subtype accuracy
  against curated churn investigations

### Skill: LTV Analysis

- **Purpose:** Estimate and explain customer lifetime value at relevant grains.
- **Inputs:** revenue history, retention curves, plan and acquisition segments
- **Outputs:** LTV models, comparative segment findings, confidence notes
- **Dependencies:** Cohort Analysis, Revenue definitions, CAC understanding
- **Required MCP tools:** database access, Brain search
- **Required Brain access:** finance KOs, retention KOs, acquisition KOs
- **Required databases:** revenue warehouse, cohort tables
- **Complexity:** High
- **Priority:** High
- **Expected implementation order:** 22
- **Estimated effort:** Large
- **Evaluation strategy:** compare against finance-aligned reference models and
  calibration tolerances

### Skill: CAC Analysis

- **Purpose:** Estimate and explain acquisition cost by channel, campaign, and
  cohort quality.
- **Inputs:** campaign spend, attribution, signup and conversion data
- **Outputs:** CAC summaries, channel comparisons, attribution caveats
- **Dependencies:** Campaign ontology, KPI Definition, Funnel Analysis
- **Required MCP tools:** dashboard access, database access, Brain search
- **Required Brain access:** acquisition KOs, finance KOs, campaign KOs
- **Required databases:** marketing warehouse, attribution tables, finance spend
  tables
- **Complexity:** High
- **Priority:** High
- **Expected implementation order:** 21
- **Estimated effort:** Large
- **Evaluation strategy:** compare against finance and growth reporting with
  channel-specific caveat accuracy

### Skill: Segmentation

- **Purpose:** Partition customers, subscribers, content, or behaviors into
  decision-useful analytical segments.
- **Inputs:** entity definitions, metrics, filters, business goals
- **Outputs:** segment definitions, segment performance summaries
- **Dependencies:** ontology, KPI Definition
- **Required MCP tools:** database access, Brain search
- **Required Brain access:** customer, subscriber, content, and product KOs
- **Required databases:** warehouse and analytics stores
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 16
- **Estimated effort:** Medium
- **Evaluation strategy:** segment coherence, business usefulness, and overlap
  ambiguity review

### Skill: Forecasting

- **Purpose:** Produce and explain forward-looking expectations for major
  business outcomes.
- **Inputs:** historical KPI data, seasonality, business drivers, known future
  events
- **Outputs:** forecast artifacts, driver trees, confidence bands, scenario
  notes
- **Dependencies:** KPI Definition, Executive Metrics, Revenue and Retention
  understanding
- **Required MCP tools:** database access, files, Brain search
- **Required Brain access:** forecast assumption KOs, KPI KOs, finance KOs
- **Required databases:** KPI warehouse, planning inputs
- **Complexity:** High
- **Priority:** High
- **Expected implementation order:** 24
- **Estimated effort:** Large
- **Evaluation strategy:** historical backtesting, calibration score, and
  scenario quality review

---

## 7. Product Analytics Skills

### Skill: Feature Adoption

- **Purpose:** Measure how new or existing features are discovered, activated,
  and repeatedly used.
- **Inputs:** feature definitions, event instrumentation, user segments
- **Outputs:** adoption curves, segment uptake, activation findings
- **Dependencies:** event understanding, Segmentation, Product ontology
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** product and feature KOs, event taxonomy KOs
- **Required databases:** event warehouse, feature flag logs
- **Complexity:** Medium
- **Priority:** Medium
- **Expected implementation order:** 18
- **Estimated effort:** Medium
- **Evaluation strategy:** compare against curated feature rollout cases and
  activation definition correctness

### Skill: Engagement Analysis

- **Purpose:** Explain how customers and profiles interact with Filmnet over
  time.
- **Inputs:** watch sessions, usage events, profile activity, content
  interactions
- **Outputs:** engagement summaries, intensity patterns, usage-quality notes
- **Dependencies:** Watch Session ontology, Segmentation
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** engagement KOs, watch session KOs, content KOs
- **Required databases:** event warehouse, playback telemetry
- **Complexity:** Medium
- **Priority:** Critical
- **Expected implementation order:** 13
- **Estimated effort:** Medium
- **Evaluation strategy:** assess metric consistency, segment interpretation, and
  link to retention

### Skill: Retention Analysis

- **Purpose:** Analyze product and behavioral drivers of continued usage and
  subscriber persistence.
- **Inputs:** cohort histories, engagement metrics, lifecycle states
- **Outputs:** retention drivers, leading indicators, cohort comparisons
- **Dependencies:** Cohort Analysis, Engagement Analysis
- **Required MCP tools:** database access, Brain search
- **Required Brain access:** retention KOs, lifecycle KOs
- **Required databases:** warehouse, subscription history, usage logs
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 19
- **Estimated effort:** Large
- **Evaluation strategy:** compare identified leading indicators against known
  retention benchmark cases

### Skill: Search Analytics

- **Purpose:** Explain search behavior, search quality, unmet demand, and
  search-to-play conversion.
- **Inputs:** search logs, result interactions, content outcomes
- **Outputs:** query clusters, zero-result insights, search success findings
- **Dependencies:** Search ontology, Funnel Analysis
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** search KOs, content KOs
- **Required databases:** search analytics tables, event warehouse
- **Complexity:** Medium
- **Priority:** Medium
- **Expected implementation order:** 23
- **Estimated effort:** Medium
- **Evaluation strategy:** benchmark against curated search problems and
  zero-result detection quality

### Skill: Playback Analytics

- **Purpose:** Interpret playback quality in business and customer-impact terms.
- **Inputs:** telemetry, device metrics, content types, session outcomes
- **Outputs:** playback quality analyses, failure clusters, business impact notes
- **Dependencies:** Playback ontology, Device ontology, Engagement Analysis
- **Required MCP tools:** observability data access, database access, Brain
  search
- **Required Brain access:** playback KOs, device KOs, operational impact KOs
- **Required databases:** telemetry systems, crash analytics, session logs
- **Complexity:** High
- **Priority:** High
- **Expected implementation order:** 25
- **Estimated effort:** Large
- **Evaluation strategy:** compare incident-linked analyses against known
  playback degradation cases

---

## 8. Reporting Skills

### Skill: Executive Reports

- **Purpose:** Produce concise, business-correct summaries for executive review.
- **Inputs:** KPI definitions, recent performance, anomalies, business context
- **Outputs:** executive report artifacts, summary narratives, risk highlights
- **Dependencies:** Executive Metrics, KPI Definition, Communication skills
- **Required MCP tools:** files, Brain search, dashboards
- **Required Brain access:** executive reporting KOs, KPI KOs, business ontology
- **Required databases:** KPI warehouse and curated reporting layers
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 26
- **Estimated effort:** Medium
- **Evaluation strategy:** stakeholder review of clarity, brevity, and decision
  usefulness

### Skill: Weekly Reports

- **Purpose:** Summarize recurring weekly business and operational performance.
- **Inputs:** weekly metric snapshots, incidents, campaign activity, product
  changes
- **Outputs:** weekly report artifacts, variance notes, follow-up candidates
- **Dependencies:** KPI Definition, Engagement Analysis, Revenue and retention
  analysis
- **Required MCP tools:** files, dashboards, Brain search
- **Required Brain access:** weekly-reporting KOs, KPI KOs
- **Required databases:** KPI warehouse
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 27
- **Estimated effort:** Medium
- **Evaluation strategy:** compare to known weekly report patterns and issue
  detection completeness

### Skill: Board Reports

- **Purpose:** Support high-level board-facing explanation of company health,
  trend, and risk.
- **Inputs:** executive metrics, financial performance, strategic KPI movement
- **Outputs:** board summary artifacts, key narrative points, uncertainty notes
- **Dependencies:** Executive Reports, Forecasting, Revenue definitions
- **Required MCP tools:** files, dashboards, Brain search
- **Required Brain access:** board-reporting KOs, executive KOs, finance KOs
- **Required databases:** KPI warehouse, finance reporting
- **Complexity:** High
- **Priority:** Medium
- **Expected implementation order:** 29
- **Estimated effort:** Large
- **Evaluation strategy:** executive review for strategic relevance and semantic
  precision

### Skill: Incident Reports

- **Purpose:** Explain incidents in terms of business impact, affected metrics,
  and recovery implications.
- **Inputs:** incident records, telemetry, playback and conversion metrics
- **Outputs:** incident business impact reports, root-cause framing, recovery
  notes
- **Dependencies:** Playback Analytics, Operational metrics understanding,
  Executive Presentation
- **Required MCP tools:** observability access, files, Brain search
- **Required Brain access:** incident KOs, playback KOs, revenue impact KOs
- **Required databases:** incident systems, telemetry stores, KPI warehouse
- **Complexity:** High
- **Priority:** Medium
- **Expected implementation order:** 28
- **Estimated effort:** Medium
- **Evaluation strategy:** compare impact framing against historical incident
  reviews

---

## 9. Brain and Knowledge Skills

### Skill: KO Generation

- **Purpose:** Convert validated BI findings into structured Brain-ready
  knowledge packages.
- **Inputs:** validated analytical findings, ontology concepts, evidence
- **Outputs:** Candidate KO packages, KO mappings by type
- **Dependencies:** ontology, Evidence Collection, Knowledge Validation
- **Required MCP tools:** Workspace access, files, Brain search
- **Required Brain access:** full BI domain knowledge, prior KO references
- **Required databases:** indirect only, via upstream findings
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 9
- **Estimated effort:** Large
- **Evaluation strategy:** quality of KO typing, completeness, and provenance

### Skill: Relationship Extraction

- **Purpose:** Convert discovered business and system relationships into explicit
  reusable knowledge.
- **Inputs:** entity candidates, database relationships, ontology mappings
- **Outputs:** relationship candidates, dependency artifacts
- **Dependencies:** Relationship Discovery, ontology
- **Required MCP tools:** Brain search, Workspace access, files
- **Required Brain access:** entity KOs, prior relationship KOs
- **Required databases:** indirectly through upstream skills
- **Complexity:** Medium
- **Priority:** Critical
- **Expected implementation order:** 4
- **Estimated effort:** Medium
- **Evaluation strategy:** precision and recall against curated relationship
  samples

### Skill: Confidence Calibration

- **Purpose:** Assign and justify realistic confidence levels to BI findings and
  knowledge outputs.
- **Inputs:** evidence set, source trust, contradiction signals, finding type
- **Outputs:** confidence scores, rationale notes, uncertainty flags
- **Dependencies:** Evidence Collection
- **Required MCP tools:** Brain search, files
- **Required Brain access:** evidence KOs, trust and freshness KOs
- **Required databases:** none directly
- **Complexity:** Medium
- **Priority:** Critical
- **Expected implementation order:** 30
- **Estimated effort:** Medium
- **Evaluation strategy:** calibration scoring against human-reviewed certainty
  benchmarks

### Skill: Evidence Collection

- **Purpose:** Gather, structure, and attach the evidence necessary to support
  BI claims.
- **Inputs:** findings, source references, dashboards, object definitions,
  interviews
- **Outputs:** evidence bundles, citation sets, supporting artifacts
- **Dependencies:** foundational read skills
- **Required MCP tools:** files, database access, dashboard access, repository
  access, Brain search
- **Required Brain access:** source-of-truth and provenance KOs
- **Required databases:** all relevant sources depending on question
- **Complexity:** Medium
- **Priority:** Critical
- **Expected implementation order:** 8
- **Estimated effort:** Medium
- **Evaluation strategy:** evidence completeness, provenance clarity, and support
  sufficiency review

### Skill: Knowledge Validation

- **Purpose:** Check BI findings for semantic correctness, contradictions,
  missing caveats, and ontology alignment before Brain contribution.
- **Inputs:** KO candidates, evidence bundles, ontology, prior Brain knowledge
- **Outputs:** validated or blocked knowledge packages, issue lists
- **Dependencies:** KO Generation, Confidence Calibration
- **Required MCP tools:** Brain search, Workspace access, files
- **Required Brain access:** ontology KOs, glossary KOs, existing BI KOs
- **Required databases:** none directly
- **Complexity:** High
- **Priority:** Critical
- **Expected implementation order:** 31
- **Estimated effort:** Medium
- **Evaluation strategy:** steward review pass rate and contradiction-detection
  effectiveness

---

## 10. Communication Skills

### Skill: Executive Presentation

- **Purpose:** Translate complex analytical findings into concise
  executive-level communication.
- **Inputs:** validated insights, KPI movement, risks, recommendations
- **Outputs:** executive-ready summaries, slides or briefing structures, talking
  points
- **Dependencies:** Executive Reports, Data Storytelling
- **Required MCP tools:** files, Brain search
- **Required Brain access:** executive reporting KOs, business ontology KOs
- **Required databases:** indirectly through upstream reporting skills
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 32
- **Estimated effort:** Medium
- **Evaluation strategy:** executive review for clarity, signal density, and
  actionability

### Skill: Data Storytelling

- **Purpose:** Structure analytical outputs into coherent narratives with cause,
  evidence, uncertainty, and implication.
- **Inputs:** analyses, evidence, business context, audience
- **Outputs:** narratives, summary structures, insight framing
- **Dependencies:** core BI and analytics skills
- **Required MCP tools:** files, Brain search
- **Required Brain access:** ontology, KPI, and executive-context KOs
- **Required databases:** none directly
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 27
- **Estimated effort:** Medium
- **Evaluation strategy:** readability, factual consistency, and audience-fit
  review

### Skill: Recommendation Writing

- **Purpose:** Convert BI conclusions into bounded, evidence-backed
  recommendations.
- **Inputs:** validated findings, decision context, uncertainty assessment
- **Outputs:** recommendation artifacts, options, caveats, next-step proposals
- **Dependencies:** Data Storytelling, Confidence Calibration
- **Required MCP tools:** files, Brain search
- **Required Brain access:** decision context KOs, executive and product KOs
- **Required databases:** none directly
- **Complexity:** Medium
- **Priority:** High
- **Expected implementation order:** 33
- **Estimated effort:** Medium
- **Evaluation strategy:** business correctness, boundedness, and delegation
  purity review

---

## 11. Future Advanced Skills

### Skill: Anomaly Detection

- **Purpose:** Detect and prioritize unexpected metric movement requiring BI
  attention.
- **Inputs:** KPI histories, thresholds, seasonal patterns, business calendars
- **Outputs:** anomaly candidates, severity classifications, follow-up prompts
- **Dependencies:** KPI Definition, Forecasting, Confidence Calibration
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** KPI KOs, seasonality KOs
- **Required databases:** KPI warehouse
- **Complexity:** High
- **Priority:** Future
- **Expected implementation order:** 34
- **Estimated effort:** Large
- **Evaluation strategy:** precision/recall on historical anomaly cases

### Skill: Experiment Analysis

- **Purpose:** Evaluate experiments with correct causal and business framing.
- **Inputs:** experiment definitions, assignment logs, KPI outcomes
- **Outputs:** experiment impact summaries, validity caveats, recommendation
  notes
- **Dependencies:** Product Analytics foundations, KPI Validation
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** experiment KOs, KPI KOs, ontology
- **Required databases:** experiment logs, event warehouse
- **Complexity:** High
- **Priority:** Future
- **Expected implementation order:** 35
- **Estimated effort:** Large
- **Evaluation strategy:** compare conclusions against curated experiment truth
  sets

### Skill: Pricing and Promotion Impact Analysis

- **Purpose:** Evaluate how pricing, discounting, and promotions affect
  conversion, churn, and revenue quality.
- **Inputs:** plan changes, promotions, cohort performance, revenue outcomes
- **Outputs:** impact assessments, trade-off summaries, quality caveats
- **Dependencies:** Promotion ontology, Revenue, CAC, LTV
- **Required MCP tools:** database access, dashboards, Brain search
- **Required Brain access:** pricing KOs, promotion KOs, revenue KOs
- **Required databases:** billing, promo, cohort, finance data
- **Complexity:** High
- **Priority:** Future
- **Expected implementation order:** 36
- **Estimated effort:** Large
- **Evaluation strategy:** compare against historical pricing decision analyses

---

## 12. Skill Dependency Graph

```text
Schema Discovery
  -> Enum Discovery
  -> Relationship Discovery
  -> Contract Discovery
  -> Metric Lineage

Relationship Discovery
  -> Stored Procedure Analysis
  -> Relationship Extraction
  -> Metric Lineage

Contract Discovery
  -> Data Ownership Mapping
  -> Metric Lineage

Evidence Collection
  -> KO Generation
  -> Confidence Calibration

Relationship Extraction
  -> KO Generation

Metric Lineage
  -> KPI Validation

KPI Discovery
  -> KPI Validation
  -> KPI Definition

KPI Definition
  -> Funnel Analysis
  -> Cohort Analysis
  -> Engagement Analysis
  -> Executive Metrics

Engagement Analysis
  -> Retention Analysis
  -> Playback Analytics

Cohort Analysis
  -> Churn Analysis
  -> LTV Analysis

Funnel Analysis
  -> CAC Analysis
  -> Search Analytics

KO Generation
  -> Knowledge Validation

Confidence Calibration
  -> Knowledge Validation
  -> Recommendation Writing

Executive Metrics
  -> Executive Reports
  -> Forecasting

Executive Reports
  -> Executive Presentation
  -> Board Reports

Data Storytelling
  -> Executive Presentation
  -> Recommendation Writing
```

---

## 13. Skill Implementation Roadmap

### Wave 1 — Foundational Discovery

- Schema Discovery
- Enum Discovery
- Relationship Extraction
- Relationship Discovery
- Contract Discovery
- Data Ownership Mapping

### Wave 2 — Brain and Metric Foundations

- Evidence Collection
- KO Generation
- Metric Lineage
- KPI Discovery
- KPI Validation
- KPI Definition

### Wave 3 — Core Product and Business Analytics

- Engagement Analysis
- Funnel Analysis
- Cohort Analysis
- Segmentation
- Churn Analysis
- Retention Analysis

### Wave 4 — Executive and Advisory Layer

- Executive Metrics
- Weekly Reports
- Data Storytelling
- Executive Reports
- Forecasting
- Board Reports
- Recommendation Writing
- Executive Presentation

### Wave 5 — Advanced Product and Operational Insight

- Feature Adoption
- LTV Analysis
- CAC Analysis
- Search Analytics
- Playback Analytics
- Incident Reports

### Wave 6 — Future Expansion

- Anomaly Detection
- Experiment Analysis
- Pricing and Promotion Impact Analysis

---

## 14. MVP Skills

The minimum viable BI specialist should include:

- Schema Discovery
- Enum Discovery
- Relationship Discovery
- Evidence Collection
- Relationship Extraction
- KO Generation
- Metric Lineage
- KPI Discovery
- KPI Validation
- KPI Definition
- Engagement Analysis
- Funnel Analysis
- Cohort Analysis
- Churn Analysis

These are the minimum set required to understand systems, define metrics, and
answer core BI questions with evidence.

---

## 15. Production Skills

A production-grade Filmnet BI specialist should include:

- all MVP skills
- Contract Discovery
- Data Ownership Mapping
- Segmentation
- Retention Analysis
- Executive Metrics
- Executive Reports
- Weekly Reports
- Data Storytelling
- Recommendation Writing
- Confidence Calibration
- Knowledge Validation
- Forecasting
- Playback Analytics
- Incident Reports

These skills make the specialist operationally credible as a senior BI function
rather than only an analytical helper.

---

## 16. Future Skills

Future-phase skills include:

- Board Reports
- Feature Adoption
- LTV Analysis
- CAC Analysis
- Search Analytics
- Anomaly Detection
- Experiment Analysis
- Pricing and Promotion Impact Analysis

These should follow only after the core business, metric, Brain, and
communication layers are stable.

---

## 17. Summary

BI-008 defines the master skill inventory for the Filmnet BI specialist. It
breaks the specialist into reusable capabilities across database intelligence,
business intelligence, analytics, product analytics, reporting, Brain
integration, and communication. It also defines the dependency order, rollout
waves, MVP set, production set, and future-expansion set.

This document should be treated as the authoritative roadmap for BI skill
implementation and evaluation.
