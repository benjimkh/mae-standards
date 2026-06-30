# OBA-ECOSYSTEM-ROADMAP-001

**Document type:** Strategic Roadmap  
**Status:** Active Planning Baseline  
**Horizon:** 36 months  
**Audience:** Product, engineering, research, operations, community, and ecosystem partners

---

## Overview

This document is the master roadmap for the OBA ecosystem. It translates the
completed architectural foundation into a coordinated three-year plan covering
standards, implementations, specialist systems, tooling, open source
development, commercial options, research, and ecosystem growth.

This document is not a specification. It is a strategic planning artifact. Its
purpose is to align what gets built, in what order, why that order matters, and
how the ecosystem matures from a strong architecture into a durable platform.

The roadmap assumes the following foundation is stable:

- OBA
- OBS
- RI
- HOR
- HOR-012
- HOR-013
- HOR-014
- HOR-015
- HOR-016
- BI-001
- BI-002
- BI-003
- BI-004
- OBA-CLI-001

---

## 1. Vision

### 1.1 What OBA Ultimately Becomes

OBA becomes the standard architecture for organizational intelligence in
AI-native companies. It evolves from a document set into a full ecosystem of
standards, tooling, specialist profiles, certification, and operational
platforms that allow organizations to build durable digital knowledge systems
without turning knowledge into opaque prompt state.

At maturity, OBA is expected to function as:

- the canonical architecture for governed organizational memory
- the interoperability layer between specialist AI profiles
- the knowledge substrate for long-lived AI-native organizations
- the operating model for replacing ad hoc “AI assistants” with bounded,
  auditable, role-based specialists

### 1.2 How It Changes Organizations

OBA changes organizations by shifting knowledge from scattered documents,
chatlogs, dashboards, and tribal memory into governed, reusable, machine- and
human-readable organizational intelligence.

If executed well, OBA will allow organizations to:

- preserve knowledge despite employee turnover
- make AI specialists context-rich without making them omniscient
- reduce repeated discovery work across teams
- improve decision quality through evidence and traceability
- standardize role boundaries across digital workers
- create cumulative organizational memory rather than ephemeral AI sessions

### 1.3 Target Audience

Primary audiences:

- engineering-led companies building AI-native operating models
- platform teams building internal knowledge systems
- CTOs and technical founders standardizing digital workforce architecture
- research and infrastructure teams exploring multi-agent organizational systems

Secondary audiences:

- consultancies implementing organizational intelligence systems
- enterprise architecture teams
- data and BI organizations
- governance and compliance teams evaluating auditable AI operations

### 1.4 Long-Term Impact

Within three years, the intended impact is:

- OBA becomes the default reference architecture for governed AI organization
  design
- Hermes-based specialist organizations become reproducible rather than bespoke
- Filmnet demonstrates a first complete OBA-powered reference organization
- the ecosystem supports standards, open source tools, implementation services,
  and certification programs

---

## 2. Product Family

OBA should evolve as a family of mutually reinforcing products rather than a
single monolithic offering.

### 2.1 Standards and Core Specifications

- **OBA Standard**
  The canonical knowledge architecture and metamodel.
- **OBS**
  The canonical storage and layout specification.
- **HOR**
  The canonical runtime and specialist governance architecture.

### 2.2 Implementation Products

- **Reference Implementation**
  The first end-to-end implementation of Brain, Workspace, verification, and
  core workflows.
- **CLI**
  The universal operator surface for all compliant Brains.
- **Verifier**
  A standalone or embeddable conformance and integrity validator.
- **Migration Toolkit**
  Tools for Brain upgrades, layout changes, import, export, and repair.
- **Certification Suite**
  Test packs and harnesses for Brain, specialist, and skill certification.

### 2.3 Operator and Analyst Tools

- **Desktop**
  A local-first operator application for Brain management and review.
- **Dashboard**
  A web-facing control plane for Brain health, Workspace status, and specialist
  operations.
- **Workspace Manager**
  A review and approval application focused on Candidate KOs.
- **Knowledge Explorer**
  A structured browser for KOs, lineage, and evidence.
- **Knowledge Graph Viewer**
  A graph-native visualization and traversal tool.

### 2.4 Developer Tools

- **SDKs**
  Language SDKs for Brain access, Workspace operations, and verification.
- **VS Code Extension**
  Developer productivity tooling for KO authoring, validation, and graph
  navigation.
- **JetBrains Plugin**
  Equivalent workflow support for JetBrains-based teams.
- **Profile Factory**
  Specialist generation and scaffolding system built on HOR-016.

### 2.5 Ecosystem Platforms

- **Marketplace**
  Distribution for certified skills, templates, specialist packs, and
  extensions.
- **Cloud Platform**
  Hosted services for managed Brains, specialist runtimes, governance, and
  operations.

---

## 3. Implementation Roadmap

The roadmap is organized into twelve quarters across three years.

### Year 1

#### Q1 — Foundation Hardening

Focus:

- stabilize the current standards set
- align document set naming, indexing, and conformance language
- establish the implementation repository structure
- define the first engineering backlog for RI and BI

Dependencies:

- completed architecture corpus

Expected outcomes:

- frozen baseline for OBA, HOR, BI, and CLI
- implementation backlogs for RI and BI
- repo structure ready for active engineering

#### Q2 — Core RI and CLI Bootstrap

Focus:

- implement Brain bootstrap path
- implement verification core
- implement initial CLI surface
- implement Workspace primitives

Dependencies:

- Q1 backlog and repository structure

Expected outcomes:

- first usable local Brain lifecycle
- first usable `oba` CLI commands
- first end-to-end Candidate KO path in local development

#### Q3 — BI Reference Specialist MVP

Focus:

- implement BI profile skeleton
- implement Brain integration
- implement Workspace integration
- implement foundational database discovery skills
- implement evaluation harness baseline

Dependencies:

- Q2 CLI and RI core
- BI-implementation backlog

Expected outcomes:

- first runnable BI specialist in a controlled environment
- Brain read path and Candidate KO write path proven
- initial benchmark suite for BI

#### Q4 — Filmnet Alpha Organization

Focus:

- connect Filmnet Brain
- connect first Filmnet data sources
- run initial knowledge acquisition
- validate Workspace and approval workflows
- produce initial operator dashboards

Dependencies:

- Q3 BI MVP

Expected outcomes:

- first OBA-powered specialist operating on a real organization
- first production-like learning cycle
- first lessons about data quality, authority, and operational readiness

### Year 2

#### Q5 — Specialist Expansion Wave 1

Focus:

- Executive Assistant reference specialist
- Project Management specialist
- Software Architecture specialist
- shared skill reuse model across specialists

Dependencies:

- validated BI pattern
- HOR-012 to HOR-016 operationalized

Expected outcomes:

- reference specialist family beyond BI
- proof that the factory model works across roles

#### Q6 — Tooling Expansion

Focus:

- Desktop alpha
- Knowledge Explorer
- Graph Viewer
- Verifier packaging
- SDK v1

Dependencies:

- Q2 through Q5 stable data and command surfaces

Expected outcomes:

- operators can inspect and review Brains without raw file workflows
- developers can integrate with Brain services programmatically

#### Q7 — Collaboration Platform

Focus:

- multi-specialist runtime coordination
- cross-specialist handoffs and evaluation
- shared governance dashboards
- profile factory alpha

Dependencies:

- at least four reference specialists
- stable HOR patterns in practice

Expected outcomes:

- first usable AI organization control plane
- measurable collaboration quality between specialists

#### Q8 — Filmnet Beta Organization

Focus:

- scale Filmnet from pilot to broader organizational usage
- extend domain coverage
- add second and third specialists in live workflows
- begin managed operational practices

Dependencies:

- Q7 collaboration layer

Expected outcomes:

- Filmnet functioning as the first credible OBA reference organization
- documented operational playbooks and failure cases

### Year 3

#### Q9 — Specialist Expansion Wave 2

Focus:

- QA
- DevOps
- Security
- Finance
- Legal

Dependencies:

- mature factory and evaluation workflows

Expected outcomes:

- broader portfolio of production-grade specialists
- clearer governance boundaries for high-risk domains

#### Q10 — Ecosystem and Marketplace

Focus:

- skill marketplace
- extension registry
- specialist certification workflows
- community contribution process

Dependencies:

- stable packaging, skill architecture, and conformance tooling

Expected outcomes:

- external teams can build on OBA without direct core-team intervention
- ecosystem growth becomes self-reinforcing

#### Q11 — Cloud Platform and Enterprise Operations

Focus:

- hosted Brain services
- managed Brain offerings
- enterprise governance features
- tenancy, federation, audit, and policy controls

Dependencies:

- marketplace and certification maturity

Expected outcomes:

- viable enterprise distribution model
- organizations can adopt OBA with lower operational burden

#### Q12 — Ecosystem Maturity and Standardization

Focus:

- multi-company deployments
- federation patterns
- standards stabilization
- third-party certification
- ecosystem governance board

Dependencies:

- platform, product, and community maturity

Expected outcomes:

- OBA recognized as a stable ecosystem rather than a single project
- roadmap transitions from foundation building to broad adoption and refinement

---

## 4. Specialist Roadmap

The order of reference specialists matters because later specialists depend on
earlier knowledge, runtime patterns, and governance learnings.

### 4.1 Recommended Sequence

1. **Business Intelligence**
   Chosen first because BI is strongly read-oriented, evidence-heavy, and
   relatively bounded. It is the safest proving ground for specialist design.
2. **Executive Assistant**
   Built next because orchestration becomes valuable only after at least one
   strong specialist exists.
3. **Project Management**
   Added early because it tests planning, delegation, and workflow continuity.
4. **Software Architecture**
   Added next because it exercises code and system reasoning without yet taking
   direct operational control.
5. **QA**
   Useful once engineering and PM specialists exist.
6. **DevOps**
   Higher risk due to operational reach; should follow stronger governance and
   tool controls.
7. **Security**
   Also high risk; requires mature least-privilege and audit patterns.
8. **Finance**
   Valuable but requires careful authority boundaries and confidentiality
   handling.
9. **Legal**
   High sensitivity; depends on strong governance and review.
10. **Research**
    Strong candidate once knowledge acquisition and synthesis patterns mature.
11. **Marketing**
    Benefits from BI, PM, and executive coordination already being mature.
12. **Customer Support**
    Valuable for operational leverage, but should be introduced after stronger
    knowledge quality and workflow safety are proven.
13. **HR**
    Last among core references because it carries high sensitivity and requires
    mature privacy, governance, and policy controls.

### 4.2 Sequencing Rationale

The roadmap intentionally moves:

- from read-heavy to more operational specialists
- from lower-risk to higher-risk authority domains
- from evidence-centric reasoning to action-centric coordination
- from internal technical roles to sensitive human and legal domains

---

## 5. Tooling Roadmap

### Year 1 Priorities

- CLI v1
- Verifier v1
- Workspace Manager alpha
- basic Dashboard
- GitHub integration

### Year 2 Priorities

- Desktop alpha
- Knowledge Explorer
- Graph Viewer
- VS Code Extension
- JetBrains Plugin
- Jira integration
- Confluence integration
- Notion integration

### Year 3 Priorities

- Slack integration
- Telegram integration
- Discord integration
- GitLab integration
- Azure DevOps integration
- richer plugin ecosystem

### Tooling Sequencing Logic

The tooling roadmap should prioritize:

1. tools required to operate Brains safely
2. tools required to build specialists efficiently
3. tools required for organizational adoption
4. tools required for ecosystem scale and commercial reach

---

## 6. Reference Organization Roadmap

Filmnet is the first reference organization and should evolve in stages.

### Stage 1 — Brain Foundation

Milestones:

- Brain structure aligned with the adapted OBA model
- governance artifacts established
- initial domain coverage created

Success criteria:

- Filmnet Brain is stable, navigable, and verifiable

### Stage 2 — BI Pilot

Milestones:

- BI specialist connected to Filmnet Brain
- BI specialist connected to core data sources
- first Candidate KO batches reviewed and approved

Success criteria:

- BI can produce useful, evidence-backed outputs in a real environment

### Stage 3 — Multi-Specialist Pilot

Milestones:

- Executive Assistant added
- PM and Architect added
- first real delegation loops observed

Success criteria:

- specialists can collaborate without role confusion or unsafe authority overlap

### Stage 4 — Operational Organization

Milestones:

- Filmnet uses OBA-powered specialists in recurring workflows
- governance and review practices become routine
- operator tooling supports day-to-day use

Success criteria:

- Filmnet becomes the first credible full-stack OBA reference organization

### Stage 5 — Public Reference Case

Milestones:

- selected patterns documented publicly
- migration and onboarding playbooks published
- measurable lessons captured

Success criteria:

- Filmnet demonstrates that OBA works beyond theory and isolated demos

### Lessons Expected from Filmnet

- Brain quality is constrained more by governance and evidence than by storage
- specialist usefulness depends on narrow role definition
- Candidate KO discipline is critical to long-term trust
- tool sprawl is a larger risk than model quality in early deployments

---

## 7. Open Source Strategy

### 7.1 Repository Structure

The ecosystem should evolve toward a multi-repository or mono-repo-with-clear
product-boundaries model containing:

- standards docs
- RI core
- CLI
- specialist implementations
- shared skills
- evaluation datasets
- certification tooling
- SDKs
- plugins and integrations

### 7.2 Licensing

Recommended posture:

- standards and most tooling under permissive licenses where possible
- certification marks and conformance branding controlled centrally
- enterprise-only hosted features evaluated separately if commercialized

### 7.3 Community Governance

The project should move from founder-led development to working-group-based
governance.

Suggested bodies:

- Technical Steering Committee
- Runtime Working Group
- Knowledge and Governance Working Group
- Specialist Working Group
- Tooling and SDK Working Group

### 7.4 Contribution Model

Contributions should support:

- documentation improvements
- reference specialist improvements
- skills and plugins
- integrations
- evaluation assets
- benchmark organizations

### 7.5 RFC Workflow

All significant changes should move through an RFC workflow with:

- problem statement
- proposal
- alternatives considered
- compatibility analysis
- rollout plan

### 7.6 Certification

Open source participation should be broad, but conformance claims should require
formal certification processes for Brains, specialists, skills, and tools.

---

## 8. Commercial Strategy

OBA can remain open while also supporting enterprise offerings.

### 8.1 Potential Enterprise Products

- Hosted Brain
- Managed Brain
- Specialist runtime hosting
- enterprise Workspace and governance tooling
- policy and audit modules
- multi-tenant cloud platform
- premium evaluation and certification tooling

### 8.2 Services

- implementation support
- Brain migration services
- specialist design and onboarding
- training programs
- operational audits
- certification preparation

### 8.3 Marketplace and Ecosystem Revenue

Potential revenue surfaces:

- certified specialist packs
- premium integrations
- managed support
- training and certification
- hosted graph and observability services

### 8.4 Commercial Guardrails

Commercial offerings should not undermine the open standard. The open ecosystem
must remain strong enough that OBA is credible as a standard rather than merely
a proprietary product wrapper.

---

## 9. Research Roadmap

The ecosystem should maintain an active research agenda alongside engineering.

### Near-Term Research

- confidence calibration
- evidence weighting
- Candidate KO quality prediction
- reverse engineering of unknown systems
- specialist evaluation methodologies

### Mid-Term Research

- graph-native reasoning over organizational knowledge
- specialist collaboration quality
- delegation and escalation optimization
- semantic drift detection
- autonomous knowledge maintenance

### Long-Term Research

- multi-Brain federation
- cross-organization interoperability
- autonomous but governed specialist learning
- explainable organizational inference chains
- self-improving specialist factories

### Research Output Expectations

Research should produce:

- design corrections
- benchmark datasets
- conformance tests
- reusable evaluation methods
- publishable insights where appropriate

---

## 10. Risk Register

### 10.1 Technical Risks

- architecture is stronger than implementation velocity
- Brain quality may degrade under weak stewardship
- specialist complexity may grow faster than governance maturity
- CLI, RI, and runtime may diverge if ownership is fragmented

### 10.2 Organizational Risks

- teams may treat specialists as general-purpose agents
- authority boundaries may be ignored under delivery pressure
- governance work may be seen as overhead rather than safety

### 10.3 Adoption Risks

- initial learning curve is high
- buyers may want shortcuts that violate OBA principles
- organizations may underinvest in evidence and stewardship

### 10.4 Operational Risks

- stale knowledge may create false confidence
- poor Candidate KO review throughput may block scaling
- over-privileged integrations may create safety problems

### 10.5 Community Risks

- inconsistent contributions may fragment standards
- poor certification discipline may dilute trust
- ecosystem may become too founder-dependent

### 10.6 Mitigation Themes

- keep core standards stable
- prioritize conformance tooling early
- make stewardship visible and measurable
- keep specialists narrow
- maintain strong certification and RFC discipline

---

## 11. Success Metrics

Success should be tracked across engineering, product, ecosystem, and adoption.

### Engineering Metrics

- RI conformance coverage
- CLI command coverage
- verifier pass rate
- migration reliability
- benchmark execution stability

### Specialist Metrics

- number of certified reference specialists
- specialist evaluation pass rates
- delegation quality
- hallucination rate
- knowledge contribution quality

### Brain Metrics

- Brain count
- approved KO growth
- Candidate KO approval rate
- freshness coverage
- conflict density
- evidence completeness

### Community Metrics

- contributor count
- accepted RFC count
- third-party integrations
- certified plugins and skills
- external reference implementations

### Adoption Metrics

- pilot organizations
- production organizations
- managed deployments
- time-to-first-value for a new Brain
- time-to-certification for a new specialist

### Commercial Metrics

- enterprise engagements
- training enrollments
- certification revenue
- marketplace activity
- cloud platform retention

---

## 12. Three-Year Deliverable

At the end of the three-year horizon, the target state is:

- OBA is a recognized architecture for organizational intelligence
- OBS and HOR are stable and widely reusable
- the RI, CLI, verifier, and core operator tooling are production-capable
- Filmnet is a functioning reference organization
- multiple reference specialists are certified and reusable
- the ecosystem has a working open source governance model
- a specialist factory and marketplace exist
- commercial deployment paths are viable without compromising the open standard

The strategic objective is not merely to ship tools. It is to establish OBA as
the durable foundation for AI-native organizations that treat knowledge,
governance, specialists, and runtime operations as one coherent system.
