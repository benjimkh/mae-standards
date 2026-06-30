# OBA Phase 5 — Reference Implementations

**Status:** Stub (to be expanded per implementation)  
**Purpose:** Define how organizations instantiate OBA. Each implementation inherits from OBA rather than modifying it. Nothing organization-specific belongs in OBA core.

---

## What a Reference Implementation Is

A Reference Implementation is a concrete, organization-specific instance of OBA. It consists of:

1. **An OBA inheritance declaration** — which OBA version is adopted
2. **Extension declarations** — which ontology, schema, and compliance extensions are active
3. **A Brain instantiation** — the actual Knowledge Store (folder structure, git repo, initial KOs)
4. **Agent configurations** — the specific agents deployed and their capabilities
5. **Integration adapters** — connections to the organization's data sources

Reference implementations do NOT modify OBA core. They extend it.

---

## Implementation 1: Filmnet (Software/SVOD)

**Status:** Active (v1 based on CAOS; OBA migration in planning)  
**Industry overlay:** Software/SaaS  
**Scale:** ~20 people, ~500–2,000 KOs projected  
**Storage level:** Level 1 (Git + Markdown) initially; Level 2 (+ vector search) at > 500 KOs

**Inherited:** OBA Core v1.0 + Software/SaaS Overlay

**Extensions active:**
- `filmnet-ontology-v1`: ContentTitle, Episode, Channel, CDNEdge, SubscriptionPlan
- `caos-v1-compat`: Backward compatibility for existing Brain documents

**Agents:**
- PA Agent (Hermes): stream-aligned, serves CTO, domains: all-read, episodic-write
- PM Agent: stream-aligned, serves CTO/PM, domains: projects-write, intelligence-write (when triggered)
- BI Agent: stream-aligned, serves CTO, domains: intelligence-write (when data sources connected)

**Authority Registry:**
- CTO: technology, architecture, product, people (L1)
- Backend Lead: engineering (L2, delegated from CTO)
- KB Steward: governance (L2)

**Domain Stewards:**
- Engineering: Masih Akbari
- Mobile: Hossein Tahmasebi + Benyamin Mokhtarpour
- DevOps/Infrastructure: Mohammad Ziaee
- Content: (TBD)
- Finance: (TBD — currently no agent coverage)

**Migration path from CAOS v1:**
1. Declare OBA v1.0 inheritance in `_governance/oba-manifest.md`
2. Retrofit existing Brain documents with required OBA fields (`ko_type`, `confidence`, `domain`, `classification`)
3. Convert untyped `related` links to typed relationship declarations
4. Add provenance blocks to high-confidence claims
5. Register Domain Stewards in `_governance/stewards.md`
6. Activate Write Gate validation

---

## Implementation 2: Bank (Sketch)

**Industry overlay:** Financial Services  
**Scale:** ~500 people, ~50,000 KOs projected  
**Storage level:** Level 3 (Git + Vector + Graph DB)

**Key design decisions:**
- Three-Brain federation: Retail, Corporate, Treasury operate as separate Brains with federated entity resolution for shared entities (Regulation, RegulatoryBody)
- Compliance plugins: Basel III, MiFID II, SOX, GDPR (all active)
- Security classification elevated: no `public` documents; minimum classification is `internal`; most KOs are `confidential` or `restricted`
- Domain Stewards: one per regulatory domain, one per business line, one per technology domain

**Extension additions:**
- `banking:Account`, `banking:Transaction`, `banking:Regulation`, `banking:AuditFinding`
- `banking:RegulatoryReport` (schema extension with filing deadline, jurisdiction, regulator fields)
- `banking:LimitFramework` (risk limits with threshold, breach trigger, escalation chain)

---

## Implementation 3: Hospital (Sketch)

**Industry overlay:** Healthcare  
**Scale:** ~2,000 clinical and administrative staff, ~200,000 KOs projected  
**Storage level:** Level 4 (Full stack)

**Key design decisions:**
- Patient entities exist but contain ONLY anonymized reference IDs — never PII in the Brain. Patient data lives in the clinical system; OBA captures clinical protocols, quality events, and operational knowledge.
- HIPAA compliance plugin active: all KOs containing clinical references are `restricted`; access logged
- Three-Brain federation: Clinical (protocols, quality), Administrative (operations, HR), Research (anonymized data, publications)
- HL7 FHIR integration adapter: clinical protocols synchronized from the EMR system
- High refresh cadence: clinical protocol KOs have 30-day TTL (protocols change frequently due to evidence evolution)

---

## Implementation 4: University (Sketch)

**Industry overlay:** Education/Research  
**Scale:** ~10,000 faculty, staff, and graduate students (scoped to administration and research operations)  
**Storage level:** Level 2 (Git + Markdown + Vector DB)

**Key design decisions:**
- Faculty-facing Brain (research and academic operations) is `internal`; student-facing knowledge is `public`
- Research publication tracking: OBA captures decisions, grants, and findings; publications themselves live in external repositories (references to them as Evidence objects)
- Federated by faculty: each department Brain is independent; university Brain federates for cross-cutting strategic knowledge
- Temporal alignment: academic year is the primary temporal context (not fiscal year or calendar year)

---

## How to Add a New Reference Implementation

New implementations follow the Onboarding Protocol:

1. **Declare:** Create `_governance/oba-manifest.md` declaring OBA version, overlays, and extensions
2. **Configure:** Set up domain stewards, authority registry, and agent specifications
3. **Seed:** Initialize required `_brain/` structure and create seed KOs for core entities
4. **Validate:** Run Write Gate validation against all seed KOs; fix schema errors
5. **Pilot:** Deploy one agent in PILOTING state; evaluate for 30 days
6. **Expand:** Add agents according to the Agent Creation Framework
7. **Govern:** Establish quarterly governance cadence

---

*OBA Phase 5 — Reference Implementations  
Status: Stub — expanded per implementation*
