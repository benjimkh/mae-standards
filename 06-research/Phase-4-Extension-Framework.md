# OBA Phase 4 — Extension Framework

**Status:** Complete  
**Purpose:** Define how organizations extend OBA without modifying its core. The Extension Framework is the mechanism by which OBA becomes universally applicable while remaining architecturally coherent.

---

## The Extension Principle

**The core does not bend. Extensions do.**

Any organization-specific, industry-specific, or technology-specific concern belongs in an extension. The core OBA schema, ontology, governance model, and agent model are stable. Extensions add alongside the core — they never override it.

A new entity type in an extension is additive. Removing a core entity type is a core change that requires OBA Standards Council review.

This boundary is enforced through naming: core types have no namespace prefix. Extension types use the format `[namespace]:[type]`. Example: `healthcare:Patient`, `banking:Account`, `filmnet:ContentTitle`.

---

## Extension Points

OBA defines four formal extension points — places where implementations may add capability without modifying the core:

### EP-1: Ontology Extensions

Organizations and industries may define additional entity types, relationship types, and property schemas that inherit from core types.

**Rules:**
- Extension entity types must inherit from a core entity type (`OBA:Entity` or a named subtype)
- Extension relationship types must be registered in the local `_governance/ontology.md`
- Extension types cannot redefine core field semantics — they may only add new fields

**Format:**

```yaml
ontology_extension:
  namespace: "filmnet"
  oba_version: "1.0"
  entities:
    - type: "filmnet:ContentTitle"
      inherits_from: "OBA:Product"
      additional_fields:
        - name: "imdb_id"
          type: string
          required: false
        - name: "content_type"
          type: enum[movie, series, documentary, live]
          required: true
        - name: "languages"
          type: [string]
          required: false
    - type: "filmnet:Episode"
      inherits_from: "filmnet:ContentTitle"
      additional_fields:
        - name: "series_id"
          type: ko_id    # Reference to parent filmnet:ContentTitle
          required: true
        - name: "episode_number"
          type: integer
          required: true
  relationships:
    - type: "CONTAINS_EPISODE"
      from: "filmnet:ContentTitle"
      to: "filmnet:Episode"
      cardinality: "one-to-many"
```

### EP-2: Document Schema Extensions

Organizations may define additional document schemas for KO types that the core schema does not cover. These schemas extend the core KO schema, not replace it.

**Format:**

```yaml
schema_extension:
  namespace: "hospital"
  ko_type: "hospital:ClinicalProtocol"
  inherits_from: "OBA:Claim"
  additional_required_fields:
    - clinical_standard: string
    - applicable_conditions: [string]
    - approval_body: string
    - review_interval: duration
  additional_optional_fields:
    - contraindications: [string]
    - last_clinical_review: date
```

### EP-3: Compliance Policy Plugins

Industries with regulatory requirements can define Compliance Policy Plugins — sets of governance rules that apply on top of OBA's core governance without replacing it.

A Compliance Policy Plugin defines:

```yaml
compliance_plugin:
  name: "GDPR"
  version: "2018"
  applies_to: "organizations_operating_in_EU"
  
  additional_fields_required:
    - ko_types: ["*"]
      fields:
        - name: contains_pii
          type: boolean
          default: false
        - name: legal_basis
          type: enum[consent, contract, legal_obligation, vital_interests, public_task, legitimate_interests]
          required_if: "contains_pii: true"
  
  additional_lifecycle_rules:
    - trigger: "KO_contains_pii AND age > 730 days"
      action: "flag_for_erasure_review"
      authority: "data_controller"
  
  additional_access_rules:
    - classification: restricted
      requires: "data_subject_consent OR legal_basis_documented"
  
  audit_requirements:
    - all writes to PII-containing KOs must include requesting_purpose field
    - deletion requests must produce DeletionRequest KOs with approval chain
```

Compliance plugins are declared in `_governance/compliance.md` and enforced by the Write Gate.

### EP-4: Integration Adapters

Organizations connect external data sources to OBA through Integration Adapters. An Integration Adapter reads from an external system and produces Knowledge Objects committed to the Brain.

**Adapter specification:**

```yaml
integration_adapter:
  adapter_id: "jira-project-sync"
  version: "1.0"
  owner: "[agent-id or human-id]"
  
  source:
    system: "Jira Cloud"
    endpoint: "[configured separately — never stored in Brain]"
    data_types: ["Issue", "Sprint", "Epic"]
    
  produces:
    - external_type: "Jira.Sprint"
      oba_type: "OBA:Period"
      mapping:
        ko_id: "sprint-{sprint.id}"
        valid_from: "{sprint.startDate}"
        valid_to: "{sprint.endDate}"
        confidence: 0.95
        provenance.level: L1
        provenance.source_type: system_trace
        
  sync_policy:
    cadence: "every 15 minutes"
    conflict_resolution: "source_wins"    # External system is authoritative
    on_deletion_in_source: "set_status: archived"
    
  required_clearance: internal
```

**Integration adapters never store credentials in the Brain.** They reference external secret management (environment variables, vault, Consul) by key name only.

---

## Industry Overlays

OBA defines reference overlays for common industries. These are starting points — organizations within these industries will further customize for their context.

### Software / SaaS Overlay

**Additional entities:** Repository, Deployment, APIEndpoint, FeatureFlag, TechDebt  
**Additional relationships:** DEPLOYED_TO, EXPOSES, FEATURE_GATED_BY, ACCUMULATED_IN  
**Additional document types:** Architecture Decision Record (ADR), Incident Postmortem, Sprint Retrospective, Tech Debt Register  
**Compliance concerns:** SOC 2, ISO 27001 (optional plugins)

### Healthcare Overlay

**Additional entities:** Patient (anonymized reference only), ClinicalProtocol, Diagnosis, Treatment, Regulation  
**Additional relationships:** GOVERNED_BY, CONTRAINDICATED_WITH, APPROVED_FOR  
**Additional document types:** Clinical Guideline, Regulatory Filing, Patient Safety Event  
**Compliance concerns:** HIPAA, GDPR (EU), HL7 FHIR integration adapter

### Financial Services Overlay

**Additional entities:** Account, Transaction, Regulation, AuditFinding, RegulatoryReport  
**Additional relationships:** REGULATED_BY, SUBJECT_TO, AUDITS  
**Additional document types:** Regulatory Filing, Audit Report, Risk Assessment  
**Compliance concerns:** Basel III/IV, MiFID II, SOX, GDPR, PCI-DSS

### Manufacturing Overlay

**Additional entities:** Product (physical), BOM (Bill of Materials), Supplier, ProductionLine, QualityEvent  
**Additional relationships:** MANUFACTURED_BY, SUPPLIED_BY, COMPOSED_OF, AFFECTS_QUALITY  
**Additional document types:** Design Review, Quality Incident, Supplier Assessment  
**Compliance concerns:** ISO 9001, ISO 14001, industry-specific regulations

### Government / Public Sector Overlay

**Additional entities:** Policy, Legislation, Citizen (anonymized), Program, Jurisdiction  
**Additional relationships:** IMPLEMENTS, GOVERNS, AUTHORIZES  
**Additional document types:** Policy Brief, Impact Assessment, Parliamentary Question  
**Compliance concerns:** Freedom of Information, Data Protection Act, accessibility standards

---

## Department-Level Extensions

Within any organization, individual departments may define department-specific Knowledge Object types. These follow the same extension point mechanism:

```yaml
# Example: HR department extension
namespace: "hr"
entities:
  - type: "hr:Role"
    inherits_from: "OBA:Role"
    note: "OBA:Role is the abstract role; hr:Role adds HR-specific fields"
    additional_fields:
      - name: job_grade
        type: string
      - name: compensation_band
        type: string
        classification: restricted   # Override — this field is restricted even in an internal doc
```

**The classification override pattern:** Extension schemas may define that specific fields carry higher classification than the document they belong to. A document classified as `internal` may carry a `compensation_band` field classified as `restricted`. Access control is applied at field-level when field-level classification is declared.

---

## Extension Governance

Extensions are organizational assets, not community contributions (unless formally adopted by the OBA Standards Council). Each extension is:

1. **Declared** — in `_governance/ontology.md` and `_governance/extensions.md`
2. **Versioned** — extension version is semantic, independent of core OBA version
3. **Owned** — by a named Domain Steward or system owner
4. **Reviewed** — at the same cadence as core governance (quarterly)
5. **Deprecated** — when no KOs use the extension type for > 12 months

Extensions must not:
- Redefine the meaning of a core field
- Remove a required core field
- Override the core Authority Registry structure
- Bypass the Write Gate
- Introduce classification levels not in the core model (public|internal|confidential|restricted)

---

## The Extension Registry

Every OBA instance maintains an Extension Registry in `_governance/extensions.md`:

```yaml
extension_registry:
  instance: "filmnet-brain"
  oba_version: "1.0"
  extensions:
    - id: "filmnet-ontology-v1"
      type: ontology_extension
      namespace: "filmnet"
      version: "1.0"
      owner: "cto"
      status: active
      entities_added: ["filmnet:ContentTitle", "filmnet:Episode", "filmnet:Channel"]
      relationships_added: ["CONTAINS_EPISODE", "BROADCASTS_ON"]
      
    - id: "caos-v1-compat"
      type: document_schema_extension
      description: "Backward compatibility layer for CAOS v1 document types"
      version: "1.0"
      status: active
      owner: "kb-steward"
```

The Extension Registry is a governed document. Changes require Domain Steward approval.

---

*OBA Phase 4 — Extension Framework  
Status: Complete*
