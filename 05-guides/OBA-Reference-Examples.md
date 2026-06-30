# OBA Reference Examples
## Six Organizational Archetypes

**Document type:** Reference Specification  
**Status:** Normative guidance  
**Version:** 1.0  
**Scope:** Applicable to any organization implementing an OBA Brain

---

## How to Use This Document

Each archetype below describes how an OBA Brain is configured, populated, and operated for a specific organizational context. These are not tutorials — they are reference specifications. Use them to calibrate your own Brain's domain structure, interview priorities, and operational targets before beginning population.

---

## Archetype 1: Tech Startup

### Profile
15–50 people. Fast-moving. Minimal formal process. High domain overlap — the same person may be CTO, backend lead, and product owner. Engineering-heavy with shallow management structure. Knowledge is concentrated in 3–5 senior individuals. High attrition risk.

### Domains

| Domain | Description |
|--------|-------------|
| `company` | Legal entity, investors, cap table, mission, strategy |
| `people` | Founders, early employees, roles, informal decision authority |
| `products` | Features, roadmap, customer segments, pricing |
| `technology` | Stack, architecture decisions, technical debt, deployment |
| `operations` | Sales process, customer success, vendor contracts |

### Primary Agents

- **PA Agent** — daily decision capture and meeting summarization
- **Knowledge Engineer** — quarterly deep interviews with founders and leads

### Key Interviews (priority order)

1. **Founder/CEO** — company identity, strategy, investor commitments, major bets
2. **CTO** — architecture decisions, tech debt, hiring plan, vendor relationships
3. **Lead Engineer** — actual system architecture, known risks, process gaps
4. **Head of Product (or founder)** — roadmap, customer insights, prioritization decisions

### Expected KO Count at Operational Readiness
60–120 KOs

### Expected Relationship Count
40–80

### Population Order
1. `company` — establishes entity anchor for all other KOs
2. `people` — small roster; captures decision authority before it's assumed
3. `technology` — highest attrition risk; capture before engineers leave
4. `products` — roadmap changes fast; capture current state, not plans
5. `operations` — lowest priority; vendors and contracts change frequently

### Special Considerations
- Governance is lightweight: Global Steward is typically a founder or senior engineer; domain stewards may be the same person across 2–3 domains
- No DRM on knowledge: startups often have no confidentiality culture; the steward must establish what is Brain-safe vs. board-only
- KO lifetime is short: startup knowledge expires fast; set aggressive TTLs (3–6 months) and schedule quarterly freshness reviews
- Avoid over-structuring: 5 domains is usually right; adding more creates maintenance overhead the org cannot support

### Sample KO

```yaml
ko_id: "claim-api-gateway-decision-20260601-001"
ko_type: claim
domain: technology
subject_ko_id: "entity-acme-api-gateway-20260601-001"
predicate: "WAS_SELECTED_BECAUSE"
statement: >
  Kong was selected as the API gateway in March 2025 because the CTO evaluated
  AWS API Gateway and found its per-request pricing would exceed $8k/month at
  projected Q3 volume. Kong self-hosted on the existing k8s cluster costs ~$200/month
  in infra. Traefik was also evaluated but lacked the rate-limiting plugin needed
  for the freemium tier.
confidence: 0.92
owner: "sarah.kim@acme.io"
```

### Typical Risks

1. **Founder departure wipes half the Brain's provenance** — founders are often the sole source for strategic claims; their departure leaves KOs with no one to validate or update them. Mitigation: identify a second confirmer for every founder-sourced claim during population.
2. **Stack rewrites invalidate technology domain** — startups replatform frequently; a Brain populated at Series A may be 40% stale by Series B. Mitigation: technology domain TTLs ≤6 months; trigger re-harvest on every major architecture decision.
3. **No steward continuity** — startup employees are busy; steward reviews get skipped; workspace candidates accumulate. Mitigation: build steward review into the weekly all-hands as a 15-minute block.

---

## Archetype 2: Enterprise (Large Corporation)

### Profile
1,000+ people. Complex hierarchy. Formal processes. Multiple business units, each with its own sub-culture. Compliance requirements (SOX, GDPR, HIPAA, or sector-specific). Slow-moving governance. High process maturity but institutional knowledge is fragmented across silos. High volume of meetings and decisions that are never formally recorded.

### Domains

| Domain | Description |
|--------|-------------|
| `company` | Legal entities, subsidiaries, brand portfolio, regulatory posture |
| `people` | Org chart, leadership, decision authority, RACI matrices |
| `products` | Product lines, customer segments, revenue streams, roadmaps |
| `technology` | Systems landscape, enterprise architecture, vendors, integrations |
| `strategy` | Strategic objectives, OKRs, board commitments, M&A pipeline |
| `operations` | Business processes, approval workflows, procurement, compliance |
| `risks` | Regulatory risks, operational risks, technical debt, audit findings |

### Primary Agents

- **PA Agent** — per-department, not company-wide; each BU steward has their own PA
- **Knowledge Engineer** — dedicated role; runs interview cycles quarterly
- **Compliance Agent** — reads `risks` and `operations` domains; flags policy violations

### Key Interviews (priority order)

1. **CTO / Chief Architect** — enterprise architecture, system landscape, vendor strategy
2. **CISO** — security posture, compliance obligations, data classification
3. **Head of Engineering per BU** — actual system state, technical debt, cross-BU dependencies
4. **Chief of Staff / EA to CEO** — decision patterns, escalation paths, undocumented authority
5. **Compliance Officer** — regulatory obligations, audit history, known gaps

### Expected KO Count at Operational Readiness
400–800 KOs (per business unit Brain; enterprise federation multiplies this)

### Expected Relationship Count
250–500

### Population Order
1. `company` — establishes legal entity graph; critical for compliance domains
2. `technology` — largest domain; highest ROI for agent queries
3. `operations` — process knowledge has highest freshness risk
4. `risks` — audit findings and compliance obligations must be current
5. `people` — large; populate leadership first, individual contributors later
6. `strategy` — populated last; requires synthesis of operational knowledge
7. `products` — populated per-BU in parallel with technology

### Special Considerations
- **Federation is mandatory at scale**: each BU maintains its own Brain; a global Brain federates across BUs. `brain_id` namespacing is essential.
- **Authority registry is complex**: the same role may have different authority in different domains (a BU CFO has high authority over BU financials but low authority over enterprise-level technology claims)
- **Stewardship is a formal role**: in enterprises, the Domain Steward should be a named position with job description, not a side responsibility
- **Compliance gating**: the `risks` domain requires legal review before any KO is committed; agent-registry.yaml should reflect this

### Sample KO

```yaml
ko_id: "entity-sap-erp-instance-20260301-001"
ko_type: entity
domain: technology
name: "SAP S/4HANA Production Instance"
entity_type: system
subtype: erp
description: >
  Primary ERP system for EMEA operations. Manages GL, AP, AR, fixed assets,
  and HR for 14 legal entities across 8 countries. Hosted on Azure (West Europe).
  Managed by a 6-person internal SAP Center of Excellence plus SI partner Deloitte
  (contract expires 2027-03-31).
attributes:
  version: "SAP S/4HANA 2023"
  hosting: "Azure West Europe"
  owner_team: "Enterprise Applications"
  si_partner: "Deloitte"
  contract_expiry: "2027-03-31"
```

### Typical Risks

1. **BU Brain drift** — each BU populates independently; after 12 months, cross-BU relationship accuracy degrades. Mitigation: quarterly cross-BU relationship validation pass; federation health metrics.
2. **Compliance KOs become stale silently** — regulatory obligations change; a Brain that was compliant at audit time may be non-compliant 6 months later. Mitigation: `risks` domain KOs have 90-day maximum TTL with mandatory freshness review.
3. **Enterprise Brain becomes a documentation project** — large orgs have many stakeholders who want to add to the Brain but few who want to steward it. Without steward accountability, approval rate collapses. Mitigation: stewardship is a KPI; monthly approval rate is reported to CTO.

---

## Archetype 3: Hospital / Healthcare

### Profile
200–5,000 staff. Dual knowledge structure: clinical (slow-changing, high-stakes) and operational (fast-changing, high-volume). Strict regulatory environment (HIPAA in US, GDPR in EU, local health regulations). Patient safety is the overriding constraint on all knowledge governance. Multiple professional hierarchies (clinical, administrative, technical) with different authority structures.

### Domains

| Domain | Description |
|--------|-------------|
| `clinical` | Protocols, procedures, clinical guidelines, formulary, care pathways |
| `operations` | Scheduling, bed management, supply chain, vendor contracts |
| `technology` | EHR systems, medical devices, integrations, security posture |
| `people` | Clinical staff, administrative staff, credentials, privileges |
| `compliance` | Regulatory obligations, audit findings, accreditation status |
| `risks` | Patient safety events, near-misses, known process gaps |

### Primary Agents

- **Clinical Protocol Agent** — read-only; surfaces relevant protocols for clinical queries
- **Compliance Agent** — monitors `compliance` and `risks` domains; flags expiring accreditations
- **Knowledge Engineer** — runs structured interviews with department heads

### Key Interviews (priority order)

1. **Chief Medical Officer** — clinical governance, protocol authority, quality priorities
2. **CIO / CMIO** — EHR architecture, integration landscape, clinical informatics
3. **Chief Nursing Officer** — operational knowledge, shift handover, near-miss culture
4. **Compliance Officer** — accreditation status, audit history, current gaps
5. **Department Head (highest-risk)** — domain-specific clinical protocol knowledge

### Expected KO Count at Operational Readiness
300–600 KOs

### Expected Relationship Count
200–400

### Population Order
1. `compliance` — establish regulatory baseline before anything else; determines what can be in the Brain
2. `people` — clinical credential and privilege knowledge is a patient safety requirement
3. `technology` — EHR and medical device knowledge; high integration complexity
4. `clinical` — populated slowly and carefully; every KO requires clinical authority sign-off
5. `operations` — high volume but lower stakes than clinical
6. `risks` — populated continuously; every patient safety event generates new KOs

### Special Considerations
- **Patient data is never in the Brain** — the Brain contains organizational knowledge (protocols, processes, decisions), never patient records or PHI
- **Clinical KOs require dual authority** — every clinical claim requires sign-off from both the clinical subject matter expert AND the Chief Medical Officer or delegate
- **Deprecation is safety-critical** — outdated clinical protocols that remain in the Brain as active KOs are a patient safety risk; `SUPERSEDES` relationships must be verified on every protocol update
- **The `decides: []` invariant is non-negotiable** — no agent may make clinical decisions; the Brain informs clinicians, never substitutes for them

### Sample KO

```yaml
ko_id: "claim-sepsis-protocol-version-20260401-001"
ko_type: claim
domain: clinical
subject_ko_id: "entity-sepsis-3-bundle-protocol-20260401-001"
predicate: "IS_CURRENT_VERSION"
statement: >
  The Sepsis-3 Hour Bundle protocol (version 4.2, approved 2026-03-15) is the
  current mandatory protocol for suspected sepsis presentation in ED and ICU.
  Version 4.1 was superseded due to updated antibiotic selection guidance
  following the 2025 formulary revision.
confidence: 0.99
owner: "dr.chen@hospital.org"
steward: "dr.chen@hospital.org"
valid_until: "2027-03-15"
```

### Typical Risks

1. **Superseded clinical protocols remain queryable** — if a protocol is updated but the old KO is not superseded, agents may surface outdated guidance. Mitigation: protocol updates trigger mandatory `oba verify --level=deep` to check for orphaned supersessions.
2. **Clinical authority bottleneck** — if the CMO is the sole approver for clinical KOs, the workspace fills with unapproved candidates during busy periods. Mitigation: delegated clinical stewards per department, with CMO reviewing only cross-departmental or high-risk KOs.
3. **Regulatory change lag** — new regulations may invalidate existing compliance KOs before the steward team is aware. Mitigation: `compliance` domain subscribes to regulatory update feeds; all KOs have explicit `valid_until` dates.

---

## Archetype 4: Government Agency

### Profile
50–10,000 staff. High process formality. Public accountability. Politically sensitive. Knowledge tenure is long (institutional knowledge survives decades) but access is fragmented by security classification, department silos, and political boundaries. Leadership changes with each government cycle, creating recurring institutional memory loss. Procurement knowledge is especially critical and especially lost.

### Domains

| Domain | Description |
|--------|-------------|
| `policy` | Legislation, regulations, policy decisions, ministerial commitments |
| `operations` | Service delivery processes, approval workflows, inter-agency protocols |
| `people` | Roles, responsibilities, delegations, security clearances |
| `technology` | Systems, integrations, legacy platforms, procurement contracts |
| `compliance` | Audit findings, FOI obligations, data retention, security classification |
| `risks` | Operational risks, legacy system risks, known service gaps |

### Primary Agents

- **Policy Agent** — reads `policy` domain; surfaces relevant legislation and decisions for policy staff
- **Procurement Agent** — reads `technology` and `operations`; tracks contract expiries and vendor obligations

### Key Interviews (priority order)

1. **Permanent Secretary / Deputy Secretary** — institutional memory spanning multiple government cycles
2. **Chief Information Officer** — technology landscape, legacy system risks, contract commitments
3. **Director of Operations** — service delivery processes, inter-agency dependencies
4. **Senior Legal Counsel** — legislative obligations, FOI posture, compliance history
5. **Head of Procurement** — vendor relationships, contract terms, renewal schedules

### Expected KO Count at Operational Readiness
200–500 KOs

### Expected Relationship Count
150–350

### Population Order
1. `policy` — the legislative and policy foundation that everything else references
2. `people` — decision authority and delegation structures; critical before operations
3. `operations` — service delivery processes; highest value for operational continuity
4. `technology` — systems landscape; contract knowledge is time-sensitive
5. `compliance` — audit findings and obligations
6. `risks` — populated from compliance and operations findings

### Special Considerations
- **Security classification governs everything** — KOs must be classified at the point of creation; unclassified Brains cannot contain classified claims; separate Brains per classification tier is the recommended pattern
- **Transition-proofing is the primary value proposition** — the Brain's highest-ROI use case is government transitions; the incoming minister's team should be able to query the Brain for institutional context within 48 hours of appointment
- **FOI implications** — KOs may be discoverable under Freedom of Information legislation; stewards must tag sensitive KOs appropriately
- **The elected/appointed distinction** — elected officials make decisions; appointed officials implement them. The Brain captures both but must distinguish between political decisions (high volatility) and operational decisions (high stability)

### Sample KO

```yaml
ko_id: "claim-legacy-mainframe-risk-20260501-001"
ko_type: claim
domain: risks
subject_ko_id: "entity-ibm-z16-mainframe-20260501-001"
predicate: "POSES_RISK"
statement: >
  The IBM z16 mainframe running the social services payments system (installed 2003)
  has no vendor support contract as of 2025-12-01. The sole engineer with COBOL
  maintenance expertise is retiring in 2026-08. A replacement programme was
  approved in 2023 but defunded in the 2025 budget revision. Current replacement
  ETA is unknown.
confidence: 0.97
owner: "james.wellington@agency.gov"
```

### Typical Risks

1. **Political decisions override institutional knowledge** — a new minister may make decisions that contradict established policy KOs; if the Brain is not updated, it creates a false picture of current policy. Mitigation: high-volatility policy KOs have 30-day TTLs and are reviewed after every ministerial transition.
2. **Classification creep** — over time, staff apply conservative classifications to avoid risk, making the Brain progressively less accessible and less useful. Mitigation: annual declassification review; steward authority to downgrade.
3. **The Brain becomes a compliance exercise** — government teams may populate the Brain to satisfy an audit requirement without genuine stewardship intent. Mitigation: Brain health metrics are reported to the CIO quarterly; low approval rates and stale workspaces trigger governance review.

---

## Archetype 5: Manufacturing

### Profile
100–2,000 people. Physical operations-heavy. Shift-based work patterns. Knowledge is procedural (how to run a machine, how to handle a failure) and relational (supplier terms, equipment history). High cost of knowledge gaps — a missed maintenance procedure can halt production. Institutional knowledge is embedded in long-tenure workers who are approaching retirement.

### Domains

| Domain | Description |
|--------|-------------|
| `equipment` | Machines, lines, tools, maintenance history, specifications |
| `processes` | Production procedures, quality controls, safety protocols |
| `suppliers` | Vendor relationships, contract terms, lead times, quality history |
| `people` | Operators, technicians, certifications, shift patterns |
| `quality` | QA procedures, defect classifications, corrective actions, audit results |
| `risks` | Equipment failure risks, supplier risks, safety incidents, compliance gaps |

### Primary Agents

- **Maintenance Agent** — reads `equipment` domain; surfaces maintenance schedules and failure history
- **Safety Agent** — reads `processes` and `risks`; flags overdue safety reviews
- **Shift Handover Agent** — reads `operations`; generates shift handover briefs from Brain state

### Key Interviews (priority order)

1. **Plant Manager** — operational structure, production goals, known risks, investment decisions
2. **Maintenance Lead** — equipment knowledge, failure patterns, maintenance procedures
3. **Quality Manager** — QA processes, defect history, supplier quality, regulatory requirements
4. **Senior Operators (2–3)** — tacit operational knowledge; the people who know "how it actually works"
5. **Procurement Manager** — supplier relationships, contract terms, alternative sourcing

### Expected KO Count at Operational Readiness
250–500 KOs

### Expected Relationship Count
180–400

### Population Order
1. `equipment` — the physical asset registry; anchor for all procedural and risk KOs
2. `processes` — production and safety procedures; highest safety impact
3. `people` — operator certifications and authorizations; safety-critical
4. `suppliers` — contract knowledge before it expires or is renegotiated
5. `quality` — QA process documentation; often scattered across paper records
6. `risks` — synthesized from equipment, process, and supplier knowledge

### Special Considerations
- **Shift handover is a primary use case** — the Brain's highest-frequency query is "what do I need to know before my shift?" Agent output for shift handover must be concise, current, and equipment-specific
- **Paper knowledge is the primary source** — manufacturing orgs have extensive paper-based knowledge (machine manuals, maintenance logs, SOPs). Stage 0 includes physical document digitization before structured interviews
- **Long-tenure knowledge holders** — key tacit knowledge lives in people with 15–30 years of tenure. Interview them first; their knowledge cannot be harvested from public sources or documents
- **Safety KOs are non-negotiable** — any KO touching safety procedures requires the Safety Officer's approval before workspace release

### Sample KO

```yaml
ko_id: "claim-cnc-mill-4-maintenance-interval-20260601-001"
ko_type: claim
domain: equipment
subject_ko_id: "entity-cnc-mill-4-20260601-001"
predicate: "REQUIRES_MAINTENANCE_EVERY"
statement: >
  CNC Mill #4 (Mazak Integrex i-400, installed 2018) requires spindle bearing
  inspection every 2,000 operating hours. Last inspection: 2026-04-10 at 18,440
  hours. Current reading: ~18,900 hours. Next inspection due at approximately
  20,440 hours (est. 2026-09-15 at current utilization rate).
confidence: 0.95
owner: "maintenance.lead@plant.com"
```

### Typical Risks

1. **Tacit knowledge is never extracted** — long-tenure operators hold critical knowledge but resist structured interviews ("I've been doing it this way for 20 years, it just works"). Mitigation: use show-don't-tell interviews; observe and capture, then reflect back for confirmation.
2. **Equipment domain grows stale faster than review cadence** — machine hours accumulate; a maintenance schedule that was current at population becomes incorrect as utilization changes. Mitigation: equipment KOs with numeric attributes (hours, dates) have maximum 90-day TTL.
3. **Supplier knowledge gaps at contract renewal** — contracts renew quietly; the Brain may show outdated terms. Mitigation: `suppliers` domain KOs include `valid_until` fields tied to contract expiry; 60-day renewal alert.

---

## Archetype 6: Media / Entertainment — Filmnet Reference Implementation

### Profile
~20 engineers. Persian-language SVOD (subscription video-on-demand) platform. Operates at filmnet.ir serving Iranian audiences. Majority-owned by Golrang Industrial Group. CEO: Ali Sartipi (film producer). CTO/CPO: Farzan Dalaee (combined role). Engineering team covers backend, frontend (web + TV), mobile (Android + iOS), DevOps, infrastructure, QA. No dedicated product team. Single manual QA engineer. This is the first production OBA Brain — the reference implementation for all future OBA deployments.

### Domains

| Domain | Description |
|--------|-------------|
| `company` | Legal entity (Pars Filmnet), ownership, leadership, market position |
| `people` | Engineering team, roles, responsibilities, decision authority |
| `products` | Client apps (Camila, Carla, Android, iOS), features, revenue streams, payment gateways |
| `technology` | Backend services, infrastructure, architecture, integrations, CI/CD |
| `strategy` | Strategic objectives, 2026 priorities, competitive positioning |
| `operations` | Sprint cadence, release process, incident response, content publishing workflow |
| `risks` | Technical debt, DRM gap, single points of failure, QA bottleneck, key-person dependencies |

### Primary Agents

- **Filmnet PA Agent** — Telegram-based; daily standup capture, decision logging, incident summarization
- **Knowledge Engineer** — population phase; structured interviews with all 8+ team leads

### Key Interviews (priority order)

1. **CTO/CPO (Farzan Dalaee)** — company strategy, technology decisions, product roadmap, known risks
2. **Backend Lead (Masih Akbari)** — service architecture, auth/entitlement, API design, technical debt
3. **Mobile Lead (Hossein Tahmasebi)** — Android/iOS architecture, KMP rewrite, mobile-specific challenges
4. **DevOps (Mohammad Ziaee)** — CDN operations, deployment process, infrastructure state
5. **iOS Engineer/KMP Owner (Benyamin Mokhtarpour)** — iOS architecture, KMP progress, TestFlight status

### Expected KO Count at Operational Readiness
150–250 KOs (Phase 1 target: 200)

### Expected Relationship Count
80–140 (Phase 1 target: 120)

### Population Order
1. `company` — legal entity and ownership (already bootstrapped)
2. `people` — team roster already in legacy Brain; convert to KOs
3. `products` — platform overview already documented; convert and validate
4. `technology` — highest intelligence value; architecture decisions critical
5. `operations` — sprint and release processes
6. `risks` — synthesize from technology and operations interviews
7. `strategy` — last; requires synthesis of all prior domains

### Special Considerations
- **Stage 0 is particularly valuable for Filmnet**: App Store listings, GitHub (if public), filmnet.ir about page, LinkedIn profiles for team leads, and press mentions of Golrang Group can pre-populate 30–40% of company and product domain KOs before any interview
- **DRM gap is a high-priority risk KO**: no Widevine/FairPlay/PlayReady implementation — this single fact has significant commercial and legal implications and must be captured with high confidence
- **CTO/CPO is single-person bottleneck**: all product and architecture authority routes through Farzan Dalaee; this is itself a `risks` domain KO
- **Bilingual operation**: the Brain is English-primary for KO content; display and agent output supports Farsi (RTL) via the PA agent

### Sample KO

```yaml
ko_id: "claim-filmnet-no-drm-20260624-001"
ko_type: claim
domain: risks
subject_ko_id: "entity-pars-filmnet-20260625-001"
predicate: "LACKS_IMPLEMENTATION"
statement: >
  Filmnet has no DRM implemented as of 2026-06-24. Content is served via
  JWT-authenticated HLS without Widevine, FairPlay, or PlayReady. Zero DRM
  configuration found across the entire backend codebase. This exposes content
  to unprotected download and redistribution. Premium content partners and
  studio agreements may require DRM before licensing premium titles.
confidence: 0.98
owner: "Benyamin Mokhtarpour"
steward: "Benyamin Mokhtarpour"
```

### Typical Risks

1. **CTO/CPO single-point-of-knowledge** — all strategic and product decisions are owned by one person; their departure would leave ~40% of the Brain's claim provenance unverifiable. Mitigation: every CTO-sourced claim gets a second confirmer during interview; flag in governance.
2. **Legacy markdown Brain creates migration debt** — pre-OBS documents exist in numbered directories; without explicit migration, agents may query inconsistent sources. Mitigation: formal migration sprint after Phase 1 population; legacy docs converted to KOs or archived.
3. **Fast-moving codebase outpaces Brain** — a 20-engineer team ships frequently; technology domain KOs about specific services become stale within weeks. Mitigation: technology KOs have 90-day TTL maximum; PA agent captures architecture decisions at decision time, not retrospectively.

---

*OBA-Reference-Examples v1.0 — Reference only. Adapt domain names, interview sequences, and KO targets to your organization's actual structure.*
