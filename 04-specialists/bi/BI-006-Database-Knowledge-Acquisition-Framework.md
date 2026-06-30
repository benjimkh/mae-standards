# BI-006 — Database Knowledge Acquisition Framework

**Document type:** Knowledge Acquisition Framework  
**Status:** Draft  
**Version:** 1.0  
**Audience:** BI engineers, analytics engineers, data stewards, Brain stewards

---

## Abstract

This document defines the methodology by which a Business Intelligence
specialist converts production database reality into structured organizational
knowledge. The objective is not to teach the specialist how to execute SQL or
how to mirror schemas mechanically. The objective is to teach the specialist
how to interpret a database as a business system: what it represents, what it
controls, which objects are authoritative, which rules are hidden inside it, and
how those findings become durable Brain knowledge.

The framework is written using Filmnet as the reference organization but is
designed to be reusable for any future OBA adopter.

---

## 1. Purpose

Production databases contain far more than rows and columns. They encode:

- the operational structure of the business
- domain entities and workflows
- hidden rules and state machines
- ownership and authority boundaries
- lineage and dependency patterns
- evidence for how the organization actually works

The BI specialist must therefore learn databases in the same way a senior data
architect or senior BI engineer would learn them: structurally, semantically,
and organizationally.

This framework defines that learning process.

---

## 2. Framework Principles

The framework follows these principles:

1. inventory precedes interpretation
2. structure precedes semantics
3. semantics precede knowledge generation
4. no object is understood until its business purpose is known
5. no rule is trusted without evidence
6. no durable knowledge enters the Brain without validation
7. schema drift requires continuous synchronization, not one-time discovery

---

## 3. Outputs of the Framework

If executed correctly, the framework produces:

- a database inventory and ownership model
- a structural map of database objects
- a semantic model of those objects in business language
- extracted business rules and workflow logic
- cross-object and cross-system relationship knowledge
- Candidate KOs and approved Brain knowledge
- a repeatable update process for future schema change

---

## 4. Phase 1 — Database Inventory

### Objective

Create the authoritative inventory of all relevant data stores before any deeper
database interpretation begins.

### Scope

The inventory MUST identify:

- servers
- clusters or logical hosts where relevant
- databases
- schemas
- primary owners
- stewarding teams
- system purpose
- business domain served
- operational role

### Questions this phase answers

- which databases exist
- which ones matter to BI
- which ones are OLTP, analytical, operational support, logging, or auxiliary
- which teams own them
- which business domains they represent

### Required findings

- canonical database list
- database purpose statement for each entry
- owner and steward mapping
- access posture classification
- system criticality classification

### Required evidence

- infrastructure inventories
- platform documentation
- ownership registries
- architecture diagrams
- stakeholder confirmation from engineering, data, or operations owners

### Brain outcomes

Expected Brain knowledge includes:

- database system entity KOs
- schema entity KOs where schemas represent durable bounded domains
- ownership relationship KOs
- purpose claim KOs
- criticality claim KOs

### Completion criteria

- all BI-relevant production databases are enumerated
- ownership is known for every inventoried database
- there are no “unknown but important” databases in active scope

---

## 5. Phase 2 — Structural Discovery

### Objective

Discover the formal structural shape of every relevant database.

### Scope

Structural discovery MUST cover:

- tables
- views
- materialized views where applicable
- functions
- stored procedures
- triggers
- indexes
- foreign keys
- constraints

### Questions this phase answers

- what objects exist
- how they are organized
- which objects are central versus peripheral
- which dependencies are explicit
- where the database encodes structural guarantees

### Discovery expectations

For every object class, the BI specialist should determine:

- object name
- object type
- schema location
- creation or lifecycle evidence where available
- dependent objects
- referenced objects

### Structural interpretation guidance

At this phase, names and dependencies are discovered, but business meaning is
not yet assumed. For example:

- a foreign key indicates structural linkage, not necessarily authoritative
  business ownership
- a trigger indicates hidden behavior, not necessarily understood business logic
- an index indicates performance significance, not semantic importance

### Required evidence

- schema metadata
- catalog metadata
- dependency graphs
- DDL or equivalent object definitions where accessible

### Brain outcomes

Expected Brain knowledge includes:

- table entity KOs
- view entity KOs
- procedure or function entity KOs when operationally relevant
- structural dependency relationship KOs
- constraint claim KOs

### Completion criteria

- all high-priority schemas have full object inventories
- explicit dependencies are captured
- hidden object classes such as triggers and stored procedures are not omitted

---

## 6. Phase 3 — Semantic Discovery

### Objective

Translate structural database objects into business meaning.

### Scope

Semantic discovery MUST determine for every important object:

- business purpose
- authoritative owner
- lifecycle role
- primary entities represented
- relationships to upstream and downstream processes
- criticality to operations or reporting

### Questions this phase answers

- why does this table or view exist
- what business process writes to it
- what decisions depend on it
- whether the object is source-of-truth, derived, replicated, temporary, or
  legacy

### Required semantic fields

For every high-value object, the framework should determine:

- business explanation
- authoritative team or steward
- producer systems
- consumer systems
- update frequency
- freshness expectations
- operational criticality
- analytical criticality
- lifecycle status

### Evidence sources

- schema names and object names
- data samples where allowed
- engineering and analytics interviews
- architecture diagrams
- documentation and runbooks
- prior reports and dashboards

### Brain outcomes

Expected Brain knowledge includes:

- business-purpose claim KOs
- owner relationship KOs
- producer-consumer relationship KOs
- lifecycle claim KOs
- criticality claim KOs
- source-of-truth claim KOs

### Completion criteria

- every critical table, view, and key procedure has a business explanation
- authoritative ownership is assigned
- lifecycle status is known
- the BI specialist can explain the object without relying on raw column names

---

## 7. Phase 4 — Business Rule Extraction

### Objective

Extract the hidden business logic embedded inside database design and object
content.

### Scope

Business rule extraction MUST examine:

- status columns
- enums
- flags
- constraints
- contracts
- workflow transitions
- derived fields
- soft delete strategy
- audit strategy

### Questions this phase answers

- which states exist in the business lifecycle
- which states are terminal, transitional, or exceptional
- which flags drive entitlement, eligibility, suppression, or exclusion
- which rules are enforced structurally and which are only implied
- how deletion, restoration, and auditability work

### Discovery expectations

The specialist should identify:

- enumerated value meaning
- default values and their implications
- nullability semantics
- derived field business logic
- composite rules expressed through multiple columns
- workflow state progression hints
- business constraints enforced at schema level

### Rule extraction categories

Rules should be classified into:

- lifecycle rule
- eligibility rule
- financial rule
- entitlement rule
- operational rule
- audit or compliance rule
- reporting rule

### Evidence sources

- column definitions
- check constraints
- lookup tables
- trigger logic
- procedures
- application docs
- owner interviews

### Brain outcomes

Expected Brain knowledge includes:

- status definition claim KOs
- enum claim KOs
- workflow transition relationship KOs
- derived-field claim KOs
- deletion policy claim KOs
- audit-strategy claim KOs

### Completion criteria

- important statuses, flags, and enums are explained in business terms
- workflow transitions are modeled for critical objects
- hidden lifecycle logic is no longer trapped in schema design alone

---

## 8. Phase 5 — Relationship Discovery

### Objective

Discover the operational and semantic relationships that span schemas, systems,
and business processes.

### Scope

Relationship discovery MUST cover:

- cross-schema relationships
- cross-service relationships
- cross-database relationships
- event flows
- ownership relationships
- dependency relationships

### Questions this phase answers

- how customer, subscription, payment, content, and support data connect
- which links are explicit and which are inferred
- which systems hand off events or facts to others
- where duplication and reconciliation problems are likely

### Relationship classes

Relationships should be classified as:

- structural
- lifecycle
- ownership
- producer-consumer
- derivation
- synchronization
- event-flow
- analytical dependency

### Discovery guidance

Relationship discovery must not stop at foreign keys. Many critical enterprise
relationships are implicit:

- shared identifiers across systems
- replicated entities with timing lag
- events materialized in analytical layers
- contract-driven links without direct FK enforcement

### Evidence sources

- FK metadata
- naming conventions
- lineage knowledge
- ETL or sync documentation
- architecture diagrams
- service ownership interviews

### Brain outcomes

Expected Brain knowledge includes:

- cross-object relationship KOs
- cross-system relationship KOs
- event-flow relationship KOs
- ownership relationship KOs
- synchronization claim KOs

### Completion criteria

- critical cross-system joins are understood semantically
- major event and data movement paths are represented in Brain knowledge
- inferred relationships are marked explicitly as inferred, not certain

---

## 9. Phase 6 — Knowledge Object Generation

### Objective

Convert validated database understanding into structured, reusable Brain
knowledge.

### KO generation model

The framework should generate the following KO classes.

### Entity KOs

Typical entity KOs include:

- database systems
- schemas
- tables
- views
- functions or procedures when operationally meaningful
- business entities represented by those structures, such as customer,
  subscription, payment, content item, invoice, campaign, ticket, or event

### Claim KOs

Typical claim KOs include:

- business purpose of objects
- source-of-truth declarations
- lifecycle meanings
- status and enum definitions
- freshness expectations
- criticality
- soft delete policy
- audit strategy
- data quality caveats

### Relationship KOs

Typical relationship KOs include:

- table represents business entity
- object depends on object
- system produces object
- system consumes object
- object derives metric
- workflow transitions between states
- database owned by team

### Evidence KOs

Evidence KOs should capture:

- DDL excerpts or structural metadata
- approved documentation references
- architecture diagrams
- owner interview notes
- dashboard or report evidence
- data lineage references

### Inference KOs

Inference KOs are appropriate when:

- a relationship is strongly implied but not explicit
- object purpose is reconstructed from multiple weak sources
- lifecycle logic is inferred from a combination of statuses, triggers, and
  downstream use

Inferences must remain distinguished from directly evidenced claims.

### Confidence assignment

Confidence should reflect:

- evidence strength
- number of corroborating sources
- recency
- ownership confirmation
- degree of inference required
- presence of contradictory evidence

Suggested confidence pattern:

- high confidence when structural evidence and human confirmation align
- medium confidence when multiple artifacts align but owner confirmation is
  missing
- low confidence when the interpretation depends on implicit naming or indirect
  pattern recognition

### Completion criteria

- KO generation is systematic rather than ad hoc
- every critical database finding is representable in an appropriate KO class
- confidence is explicit and evidence-backed

---

## 10. Phase 7 — Validation

### Objective

Ensure extracted database knowledge is correct, conflict-aware, and safe to
become organizational knowledge.

### Validation dimensions

Validation must address:

- human review
- conflict resolution
- missing knowledge
- confidence calibration

### Human review model

Reviewers typically include:

- BI lead
- data engineering lead
- analytics engineering lead
- system owner
- steward for the relevant domain

### Review questions

Review should determine:

- is the business purpose correct
- is ownership correct
- are statuses and rules interpreted correctly
- are inferred relationships overstated
- are important caveats missing

### Conflict resolution

Conflicts should be classified into:

- documentation conflict
- owner conflict
- structural-versus-semantic conflict
- old-versus-current system conflict
- metric interpretation conflict

Conflicts should not be hidden. They should be represented explicitly until
resolved.

### Missing knowledge handling

Validation must also identify:

- objects whose purpose remains unknown
- relationships that cannot be proven
- orphan tables or unexplained fields
- ambiguous flags and enums
- legacy structures lacking active owners

### Confidence calibration

Confidence should be reviewed against actual certainty, not just apparent
completeness. Dense schema coverage with weak semantics is not high-confidence
knowledge.

### Completion criteria

- critical findings have human-reviewed confirmation or explicit unresolved
  status
- unresolved conflicts are visible
- confidence reflects evidence quality realistically

---

## 11. Phase 8 — Continuous Synchronization

### Objective

Keep Brain knowledge aligned with ongoing database change.

### Scope

Continuous synchronization must address:

- schema change detection
- Brain knowledge updates
- deprecation handling
- versioning

### Change categories

Changes should be classified as:

- additive
- breaking
- renamed
- deprecated
- ownership changed
- semantic meaning changed
- lifecycle changed

### Update expectations

When a schema changes, the framework should determine:

- which Brain objects are affected
- which claims become stale
- whether relationships need supersession
- whether new business rules must be extracted

### Deprecation handling

Deprecated objects should not vanish silently. The framework should record:

- deprecation status
- replacement object if any
- migration notes
- continuing reporting risk if old objects remain in use

### Versioning

Brain knowledge should preserve:

- prior definitions
- supersession lineage
- current authoritative interpretation
- known transition dates when available

### Synchronization cadence

Cadence depends on business criticality:

- critical transactional systems require frequent review
- slower-moving reference systems may be reviewed less often
- legacy systems should still be monitored for semantic impact

### Completion criteria

- schema changes can be traced to knowledge impacts
- deprecated structures remain historically understandable
- the Brain reflects current reality without losing lineage

---

## 12. Framework Deliverables

When applied fully, the framework produces the following deliverables:

- database inventory register
- object structure catalog
- semantic object catalog
- business rule catalog
- relationship map
- source-of-truth matrix
- ownership matrix
- confidence and evidence matrix
- Candidate KO packages
- approved Brain knowledge with supersession lineage

---

## 13. Reusability Beyond Filmnet

Although Filmnet is the reference target, the framework generalizes well to any
organization because most enterprise database discovery problems recur:

- unknown ownership
- implicit lifecycle states
- duplicated entities
- hidden workflow rules
- reporting layers mistaken for truth
- stale documentation
- structural facts with unclear business meaning

What changes company to company is domain vocabulary, not the method.

---

## 14. Summary

BI-006 defines the complete methodology by which a BI specialist transforms
production databases into Brain knowledge. It begins with inventory, proceeds
through structural and semantic discovery, extracts hidden business rules,
discovers cross-system relationships, generates explicit KOs, validates them
through human review, and maintains them through continuous synchronization.

At the end of this process, the database is no longer merely a technical
artifact. It becomes an understood business system represented as durable,
traceable organizational knowledge.
