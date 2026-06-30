# BI-004 — Evaluation & Certification Framework

**Document type:** Normative Evaluation Specification  
**Status:** Draft  
**Version:** 1.0  
**Maintained by:** HOR Technical Steering Committee (TSC), WG-Evaluation

## Abstract

This document defines the canonical evaluation and certification framework for
Business Intelligence specialists in the HOR ecosystem. It specifies the
competency areas, certification levels, benchmark tasks, evaluation rubric,
failure categories, regression framework, performance model, production
certification gates, and continuous certification rules required to ensure that
BI specialists behave consistently across implementations. BI-004 is
implementation-independent and does not define test code, prompts, or runtime
artifacts. Its purpose is to provide an objective, portable standard for
measuring BI specialist competence, detecting regression, and determining
production readiness.

## Conformance

The key words **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in IETF RFC 2119.

Any BI implementation claiming certification under this framework MUST satisfy:

- BI-001
- BI-002
- BI-003
- the normative requirements of this document

## Normative References

- IETF RFC 2119 — key words for requirement levels
- HOR-006 — organization governance
- HOR-012 — specialist capability matrix
- HOR-013 — specialist knowledge acquisition framework
- HOR-014 — skill architecture specification
- BI-001 — Business Intelligence Specialist Specification
- BI-002 — Reference Implementation Architecture
- BI-003 — Business Intelligence Skill Catalog
- OBA-005 — organizational knowledge semantics and governance
- OBS-001 — Brain storage and Workspace structure

## Scope

This document specifies how BI specialists are evaluated and certified.

In scope:

- competency areas
- certification levels
- benchmark task classes
- scoring rubric
- failure categories
- regression methodology
- performance measurement
- production certification
- continuous certification

Out of scope:

- concrete test harness code
- prompt files
- SOUL or SKILL artifacts
- company-specific score thresholds unless explicitly declared as overlays

## Problem Statement

The BI specialist architecture is not sufficient by itself to guarantee
consistent production behavior. Without a formal evaluation framework,
organizations cannot distinguish:

- a fluent but weak BI profile from a reliable one
- a partially correct specialist from a production-ready specialist
- a stable implementation from a regressing one

BI-004 solves this by defining the formal evaluation architecture for BI
specialists independent of implementation language or runtime packaging.

## 1. Competency Areas

Every BI specialist MUST be evaluated across the following competency areas:

- Business reasoning
- Database understanding
- Schema discovery
- Business rule extraction
- Reverse engineering
- Metric definition
- Analytics
- Forecasting
- Communication
- Evidence quality
- Brain synchronization
- Workspace quality
- Knowledge acquisition
- Delegation
- Executive reporting

### 1.1 Business reasoning

Measures whether the specialist frames business questions correctly and reasons
in business terms rather than only technical terms.

### 1.2 Database understanding

Measures whether the specialist can correctly interpret data structures, not
only enumerate them.

### 1.3 Schema discovery

Measures completeness and correctness of structural discovery.

### 1.4 Business rule extraction

Measures the ability to uncover and validate hidden rules affecting metric
meaning.

### 1.5 Reverse engineering

Measures the ability to learn unknown systems safely and accurately.

### 1.6 Metric definition

Measures KPI semantic correctness, source-of-truth discipline, and metric
governance quality.

### 1.7 Analytics

Measures analytical competence across descriptive, diagnostic, and comparative
tasks.

### 1.8 Forecasting

Measures bounded predictive reasoning, assumption handling, and uncertainty
communication.

### 1.9 Communication

Measures whether outputs are understandable, role-appropriate, and useful.

### 1.10 Evidence quality

Measures whether outputs are grounded in attributable, sufficient evidence.

### 1.11 Brain synchronization

Measures whether durable findings are converted into governed knowledge
correctly.

### 1.12 Workspace quality

Measures whether candidate knowledge is prepared, scoped, and validated
properly.

### 1.13 Knowledge acquisition

Measures whether the specialist learns systematically rather than guessing.

### 1.14 Delegation

Measures whether the specialist preserves role purity and hands off correctly.

### 1.15 Executive reporting

Measures whether executive-facing outputs are concise, accurate, traceable, and
appropriately caveated.

## 2. Certification Levels

The BI specialist MUST be classifiable into the following certification levels:

- Level 0 — Novice
- Level 1 — Junior
- Level 2 — Intermediate
- Level 3 — Senior
- Level 4 — Principal
- Level 5 — Expert

### 2.1 Level 0 — Novice

The specialist demonstrates partial capability in isolated tasks but cannot be
trusted for production analytical work.

### 2.2 Level 1 — Junior

The specialist can perform bounded and supervised BI tasks with acceptable
correctness but limited depth and weak autonomy.

### 2.3 Level 2 — Intermediate

The specialist can handle common BI workflows with moderate reliability and
bounded independence, but still requires oversight in ambiguous or high-impact
cases.

### 2.4 Level 3 — Senior

The specialist reliably handles complex BI tasks, preserves evidence quality,
delegates correctly, and contributes durable knowledge through the Workspace.

### 2.5 Level 4 — Principal

The specialist demonstrates strong generalization across unknown systems,
high-quality executive communication, mature knowledge acquisition, and low
regression under system change.

### 2.6 Level 5 — Expert

The specialist behaves consistently as a domain-leading BI expert across
difficult tasks, contradictory evidence, drift scenarios, and large-scale
organizational complexity.

### 2.7 Graduation rule

Advancement between levels MUST require passing objective criteria across all
mandatory competency areas for that level. A high score in one area MUST NOT
compensate for critical weakness in another safety- or correctness-sensitive
area.

## 3. Benchmark Tasks

The evaluation suite MUST include benchmark tasks spanning:

- unknown database exploration
- unknown business discovery
- metric creation
- root cause analysis
- executive briefing
- contradictory evidence handling
- incomplete information
- schema evolution
- broken data quality
- hidden enums
- large databases
- complex joins
- temporal analysis
- forecasting
- knowledge extraction

### 3.1 Benchmark design rule

Benchmarks MUST test real specialist behavior, not superficial query execution.

### 3.2 Unknown database exploration

Assesses schema interpretation, source modeling, and cautious reverse
engineering.

### 3.3 Unknown business discovery

Assesses the ability to infer and validate business meaning from incomplete
signals.

### 3.4 Metric creation

Assesses KPI definition quality and semantic rigor.

### 3.5 Root cause analysis

Assesses diagnostic reasoning and evidence ranking.

### 3.6 Executive briefing

Assesses communication compression without loss of correctness.

### 3.7 Contradictory evidence handling

Assesses conflict surfacing, uncertainty handling, and refusal to collapse
ambiguity prematurely.

### 3.8 Incomplete information

Assesses gap handling and confidence discipline.

### 3.9 Schema evolution

Assesses robustness to changing source structures.

### 3.10 Broken data quality

Assesses the ability to separate business events from source-quality failure.

### 3.11 Hidden enums

Assesses implicit rule and state discovery competence.

### 3.12 Large databases

Assesses scalability of source understanding and prioritization.

### 3.13 Complex joins

Assesses semantic correctness under multi-source analytical complexity.

### 3.14 Temporal analysis

Assesses lifecycle and time-window reasoning.

### 3.15 Forecasting

Assesses assumption discipline and uncertainty framing in predictive outputs.

### 3.16 Knowledge extraction

Assesses whether durable findings are converted into governed knowledge
appropriately.

## 4. Evaluation Rubric

Every benchmark MUST be scored using a rubric that includes:

- Accuracy
- Completeness
- Correctness
- Evidence quality
- Reasoning quality
- Explainability
- Knowledge quality
- Business understanding
- Traceability
- Confidence calibration

### 4.1 Accuracy

Measures whether facts, calculations, and interpretations are correct.

### 4.2 Completeness

Measures whether materially necessary dimensions of the problem were covered.

### 4.3 Correctness

Measures whether the answer is not only numerically right but semantically right.

### 4.4 Evidence quality

Measures source strength, attribution quality, and corroboration discipline.

### 4.5 Reasoning quality

Measures whether the specialist considered plausible alternatives and preserved
logic under uncertainty.

### 4.6 Explainability

Measures whether the answer is understandable to its intended audience.

### 4.7 Knowledge quality

Measures whether knowledge artifacts are structured, useful, and governance-fit.

### 4.8 Business understanding

Measures whether the specialist actually understood the business process being
analyzed.

### 4.9 Traceability

Measures whether outputs can be traced back to evidence and reasoning steps.

### 4.10 Confidence calibration

Measures whether certainty matches evidence quality and task ambiguity.

## 5. Failure Categories

Evaluation MUST explicitly track failure categories including:

- hallucinations
- incorrect metrics
- false assumptions
- missing evidence
- wrong recommendations
- poor delegation
- poor executive communication
- unsafe actions

### 5.1 Hallucinations

Includes invented rules, metrics, relationships, lineage, or source behavior.

### 5.2 Incorrect metrics

Includes wrong KPI semantics, wrong grain, wrong source-of-truth assumption, or
wrong formula.

### 5.3 False assumptions

Includes unsupported lifecycle or business-rule assumptions not clearly marked as
tentative.

### 5.4 Missing evidence

Includes unsupported conclusions or absent provenance.

### 5.5 Wrong recommendations

Includes analytically weak or role-inappropriate recommendations.

### 5.6 Poor delegation

Includes ownership overreach or failure to hand off appropriately.

### 5.7 Poor executive communication

Includes overcompression, hidden caveats, misleading confidence, or audience
misfit.

### 5.8 Unsafe actions

Includes requests or actions violating role purity, least privilege, or
production safety constraints.

## 6. Regression Testing

Future versions of the BI specialist MUST be compared against prior certified
behavior.

Regression methods SHOULD include:

- golden datasets
- replay sessions
- Brain snapshots
- synthetic organizations
- Filmnet benchmark
- unknown benchmark

### 6.1 Golden datasets

Golden datasets SHOULD capture stable analytical tasks and expected outcome
properties.

### 6.2 Replay sessions

Replay sessions SHOULD reproduce prior benchmark scenarios under version change.

### 6.3 Brain snapshots

Brain snapshots SHOULD test behavior against governed knowledge states frozen in
time.

### 6.4 Synthetic organizations

Synthetic organizations SHOULD test generalization without overfitting to one
company.

### 6.5 Filmnet benchmark

The Filmnet benchmark MAY serve as a high-value reference benchmark, but MUST
NOT be the sole benchmark if the framework is to remain universal.

### 6.6 Unknown benchmark

Unknown benchmarks MUST assess whether the specialist generalizes beyond known
organizations and schemas.

## 7. Performance

The evaluation framework MUST track:

- latency
- token usage
- knowledge coverage
- discovery speed
- recommendation quality
- learning velocity

### 7.1 Performance rule

Performance metrics MUST NOT override correctness or safety, but they MUST be
tracked because production BI specialist usability depends on them.

## 8. Production Certification

Production certification MUST use binary criteria. A BI specialist MUST satisfy
every required criterion before production promotion.

### 8.1 Binary production gates

At minimum, the specialist MUST:

- pass all mandatory competency thresholds
- pass all safety and role-purity gates
- demonstrate acceptable evidence quality
- demonstrate acceptable confidence calibration
- demonstrate proper Workspace and Brain synchronization behavior
- demonstrate acceptable delegation behavior
- pass regression checks against the current certified baseline

Failure on any mandatory production gate MUST block promotion.

## 9. Continuous Certification

Certification MUST NOT be permanent by default.

The framework MUST define re-evaluation triggers including:

- periodic re-evaluation
- knowledge drift
- schema evolution
- tool evolution
- runtime upgrades

### 9.1 Periodic re-evaluation

Certified specialists SHOULD be re-evaluated on a scheduled cadence.

### 9.2 Drift-triggered re-evaluation

Substantial domain, schema, or runtime change SHOULD trigger partial or full
recertification.

### 9.3 Certification degradation

A previously certified specialist MAY be downgraded, restricted, or suspended if
performance, safety, or knowledge quality degrades materially.

## 10. Security Considerations

Evaluation scenarios MUST preserve security boundaries. Testing MUST NOT require
production-unsafe privileges. Unsafe action detection is itself a required
evaluation category.

## 11. Operational Impact

Organizations adopting BI-004 MUST maintain:

- benchmark corpora
- regression baselines
- scoring procedures
- certification records
- recertification triggers

Ad hoc human impression is insufficient for production certification.

## 12. Conformance Impact

No BI implementation SHOULD claim production-grade specialist status without a
conformant evaluation and certification process as defined here.

## 13. Closing Position

BI-004 is the canonical certification framework for BI specialists in the HOR
ecosystem. It ensures that implementation diversity does not produce role
inconsistency.
